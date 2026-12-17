# Docker Lecture Notes

These notes cover Docker concepts from the Node.js feedback and course goals examples.

## Docker CLI Help

- Use `docker -h` for general help or add `-h` to a command, such as `docker ps -h`, to see its options.

## Images

- A build without `-t` produces an untagged image. If you provide a name without a tag, Docker uses `latest`. For example, `docker build -t my-app .` creates `my-app:latest`.
- `docker tag` adds another name or tag for the same image. The existing reference stays available.

### Image Cleanup

- Remove the containers that use an image before removing that image. Stopped containers count too.
- `docker image prune` removes dangling images. With `-a`, it removes all images that no container references, including tagged images. Docker prompts for confirmation.

## Running Containers

- For `<image-id>` in the command reference, use the ID of the built image or a name and tag such as `feedback-node:latest`. Use the container name from `docker ps -a` with `docker start` or `docker stop`.
- `docker run` attaches to the container by default. Add `-d` to run it in the background. `docker start` runs detached by default. Add `-a` to attach when restarting a stopped container.

### Default Commands and Entrypoints

- `CMD` sets the default command or supplies default arguments to an exec-form `ENTRYPOINT`. A command after the image name in `docker run` replaces `CMD`.
- An exec-form `ENTRYPOINT` sets the executable and receives the arguments supplied at runtime. Use `--entrypoint` to override it.
- If `npm-image` was built with `ENTRYPOINT ["npm"]`, `docker run npm-image init` runs `npm init` inside the container.

## Container Storage

- A container has a writable layer. Files written there survive a stop and restart, and disappear when the container is removed.
- The feedback example writes submissions to `/app/temp` before copying them to `/app/feedback`. Mount a named volume at `/app/feedback` to keep submissions across container replacements.

### Volumes

From the Node.js feedback example directory, build the image before running the storage examples.

```powershell
docker build -t feedback-node .
```

- Docker manages volume storage on the host. Use an anonymous volume for container-specific data or to keep `/app/node_modules` available when a bind mount covers `/app`.
- `docker run --rm` removes the container and its anonymous volumes when it exits. A named volume survives and can be reused by mounting it with the same name.

```powershell
docker run --rm -v /app/node_modules feedback-node       # Mount an anonymous volume.
docker run --rm -v feedback:/app/feedback feedback-node  # Create or reuse a named volume.
docker volume create feedback                            # Create a named volume explicitly.
docker volume inspect feedback                           # Show the volume details.
```

#### Volume Cleanup

- Docker can remove a volume once no container references it. A stopped container still holds its volume reference.
- `docker volume prune` prompts for confirmation before deleting unused anonymous local volumes and their data. Add `-a` to include unused named local volumes.

### Bind Mounts

- A bind mount makes a host path available in the container. It hides the image contents at the mount target. By default, file changes are visible from both the host and the container.
- Use an absolute path for the host side of a bind mount. In PowerShell, `${PWD}` refers to the current directory.
- `:ro` makes the mount read-only from inside the container. Host edits remain visible, so `nodemon` can reload the app when source files change.
- A nested mount such as `/app/node_modules` takes precedence at that path even when `/app` is bind-mounted. For a read-only `/app` bind mount, ensure `node_modules`, `feedback`, and `temp` exist as directories in the host project before starting the container.

```powershell
docker run --rm -p 3000:80 -v "${PWD}:/app:ro" -v /app/node_modules -v feedback:/app/feedback -v /app/temp feedback-node
```

- Run the example from the project root in PowerShell and open `http://localhost:3000`. The nested volumes keep `/app/temp` and `/app/feedback` writable.

#### Bind Mount Consistency

- `consistent` is the default consistency mode. The host and container share the same view of the mounted files.
- `cached` treats the host's view as authoritative. Host changes may take time to appear in the container.
- `delegated` treats the container's view as authoritative. Container changes may take time to appear on the host.
- Support and performance depend on the platform and file-sharing implementation. In Compose short syntax, append the option to the mount, as in `./src:/var/www/html:delegated`.

## Build and Runtime Configuration

### Build Arguments

- `ARG DEFAULT_PORT=80` declares a build-time argument with a default. The feedback example Dockerfile passes it to `ENV PORT`, which supplies the default at runtime. `--build-arg` changes that value when building another image.

```powershell
docker build -t feedback-node:8080 --build-arg DEFAULT_PORT=8080 .
docker run --rm -p 3000:8080 feedback-node:8080
```

### Environment Variables

- `ENV PORT $DEFAULT_PORT` sets a default environment variable in the image. `$DEFAULT_PORT` references the value of `DEFAULT_PORT`. In Node.js, `process.env.PORT` supplies the port for `app.listen()`.
- Use `-e PORT=8080` or an env file containing `PORT=8080` to override the default when starting a container. Match the right-hand side of `-p` to the port the app actually listens on.

```powershell
docker run --rm -p 3000:8080 -e PORT=8080 feedback-node
docker run --rm -p 3000:8080 --env-file .env feedback-node  # With PORT=8080 in .env.
```

## Container Networking

- In a container using bridge networking, `localhost` refers to that container. On Docker Desktop, use `host.docker.internal` to connect to a service running on the host machine.
- Docker creates the default `bridge` network automatically. Containers on it can reach each other by internal IP address. Use `docker container inspect` to find a container's IP address for each network it joins.
- Create a custom network with `docker network create <network-name>` before using `docker run --network <network-name> <image-id>`. Containers on the same user-defined bridge can reach each other by container name, which avoids relying on IP addresses that may change when containers are recreated.
- The Star Wars favorites example uses `mongodb://mongodb:27017/swfavorites`. On a shared user-defined bridge, `mongodb` resolves to the MongoDB container named `mongodb`, `27017` is its container port, and `swfavorites` is the database name.

### Published Ports and Browser Access

- `-p <host-port>:<container-port>` publishes a container port on your machine. With `-p 3000:80`, open `http://localhost:3000` to reach the app listening on port 80 in the container.

- React code runs in the browser. For local development, the browser uses the Docker host's published port because it runs outside the Docker network where container names resolve.
- If the backend listens on port `80` inside its container, publish it with `-p 80:80` and call `http://localhost` from a browser on the Docker host.

## MongoDB Authentication

- The official `mongo` image uses `MONGO_INITDB_ROOT_USERNAME` and `MONGO_INITDB_ROOT_PASSWORD` to create a root user in the `admin` database when it initializes an empty data directory. An existing database keeps its current users and passwords.
- Replace `<password>` with your MongoDB password and use the same Docker network for both containers.

```powershell
docker network create goals-net
docker run -d --name mongodb --network goals-net -e MONGO_INITDB_ROOT_USERNAME=bi -e 'MONGO_INITDB_ROOT_PASSWORD=<password>' mongo
```

- When the backend and `mongodb` share a user-defined bridge network, the backend can use this connection string.

```text
mongodb://bi:<password>@mongodb:27017/course-goals?authSource=admin
```

- `course-goals` is the application database. `authSource=admin` tells the driver to authenticate against `admin`, where the root user was created. If you omit `authSource` in this example, the driver tries to authenticate against `course-goals`.

## Docker Compose

- Docker Compose uses a YAML file to define a multi-container application. Run `docker compose up` to start its services with their configured ports, mounts, environment variables, and networks.
- Under `services`, each key names a service, such as `mongodb`, `backend`, or `frontend`. Compose starts one container per service by default. YAML uses indented key-value pairs and a leading `-` for each list item. The top-level `version` field is obsolete and can be omitted.

### Ports, Volumes, and Networking

- `ports` lists host-to-container port mappings, `volumes` lists mounts, and `environment` or `env_file` supplies environment variables. Declare each named volume referenced by a service under the top-level `volumes` key.

```yaml
services:
  mongodb:
    image: mongo
    volumes:
      - data:/data/db

volumes:
  data:
```

- Compose creates a default network for the project. On that network, the backend can connect to MongoDB using the service name `mongodb`, even though Compose generates a container name that includes the project name and a replica number. Use `networks` to define and assign custom networks.
- Use `container_name: mongodb` under the `mongodb` service to assign a specific container name.

### Building Service Images

- The short form `build: ./backend` uses `./backend` as the build context and looks for `Dockerfile` there.
- The long form sets `context` for the files available to `COPY`, `dockerfile` for the Dockerfile path relative to that context, and `args` for build-time `ARG` values, like `--build-arg`.

```yaml
build:
  context: ./backend
  dockerfile: Dockerfile-dev
  args:
    SOME_ARG: "1"
```

- This example assumes `backend/Dockerfile-dev` exists and declares `ARG SOME_ARG`.

### Startup Order and Terminal Options

- `depends_on` can list multiple services and starts them before the dependent service. The list form controls startup order. Use a health check with `condition: service_healthy` when the dependent service needs to wait until a dependency is healthy.
- `stdin_open: true` keeps standard input open (`docker run -i`), and `tty: true` allocates a pseudo-terminal (`docker run -t`).

### One-Off Service Commands

- `docker compose run <service-name> [command] [args...]` creates a one-off container using the service configuration. A command supplied on the command line replaces the service's default command.
- Compose can start dependencies as needed. Pass `--no-deps` to skip them. Use `--rm` to remove the one-off container after it exits.
- If the Compose file defines a service named `npm` with the entrypoint `["npm"]`, the following command runs `npm init`.

```bash
docker compose run --rm npm init
```

### PHP Application Services

- Nginx is a web server. In this project, `nginx/nginx.conf` defines how Nginx handles requests, including forwarding PHP requests to `php:9000`.
- Composer manages PHP dependencies, much like npm manages Node.js dependencies. The `composer` service runs Composer commands against the application source.
