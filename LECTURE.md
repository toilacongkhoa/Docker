# Docker Lecture Notes

This project uses a small Node.js feedback app to practice Docker.

## Docker CLI Help

- Use `docker -h` for general help or add `-h` to a command, such as `docker ps -h`, to see its options.

## Image Names and Tags

- A build without `-t` produces an untagged image. If you provide a name without a tag, Docker uses `latest`. For example, `docker build -t my-app .` creates `my-app:latest`.
- `docker tag` adds another name or tag for the same image. The existing reference stays available.

## Running Containers

- For `<image-id>` in the command reference, use the ID of the built image or a name and tag such as `feedback-node:latest`. Use the container name from `docker ps -a` with `docker start` or `docker stop`.
- `docker run` attaches to the container by default. Add `-d` to run it in the background. `docker start` runs detached by default. Add `-a` to attach when restarting a stopped container.
- `-p <host-port>:<container-port>` publishes a container port on your machine. With `-p 3000:80`, open `http://localhost:3000` to reach the app listening on port 80 in the container.

## Container Data

- A container has a writable layer. Files written there survive a stop and restart, and disappear when the container is removed.
- This app writes submissions to `/app/temp` before copying them to `/app/feedback`. Mount a named volume at `/app/feedback` to keep submissions across container replacements.

## Volumes

Build the image from the project root before running the examples.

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

## Bind Mounts

- A bind mount makes a host path available in the container. It hides the image contents at the mount target. By default, file changes are visible from both the host and the container.
- Use an absolute path for the host side of a bind mount. In PowerShell, `${PWD}` refers to the current directory.
- `:ro` makes the mount read-only from inside the container. Host edits remain visible, so `nodemon` can reload the app when source files change.
- A nested mount such as `/app/node_modules` takes precedence at that path even when `/app` is bind-mounted. For a read-only `/app` bind mount, ensure `node_modules`, `feedback`, and `temp` exist as directories in the host project before starting the container.

```powershell
docker run --rm -p 3000:80 -v "${PWD}:/app:ro" -v /app/node_modules -v feedback:/app/feedback -v /app/temp feedback-node
```

- Run the example from the project root in PowerShell and open `http://localhost:3000`. The nested volumes keep `/app/temp` and `/app/feedback` writable.

## Environment Variables

- `ENV PORT $DEFAULT_PORT` sets a default environment variable in the image. `$DEFAULT_PORT` references the value of `DEFAULT_PORT`. In Node.js, `process.env.PORT` supplies the port for `app.listen()`.
- Use `-e PORT=8080` or an env file containing `PORT=8080` to override the default when starting a container. Match the right-hand side of `-p` to the port the app actually listens on.

```powershell
docker run --rm -p 3000:8080 -e PORT=8080 feedback-node
docker run --rm -p 3000:8080 --env-file .env feedback-node  # With PORT=8080 in .env.
```

## Build Arguments

- `ARG DEFAULT_PORT=80` declares a build-time argument with a default. This Dockerfile passes it to `ENV PORT`, which supplies the default at runtime. `--build-arg` changes that value when building another image.

```powershell
docker build -t feedback-node:8080 --build-arg DEFAULT_PORT=8080 .
docker run --rm -p 3000:8080 feedback-node:8080
```

## Removing Images and Volumes

- Remove the containers that use an image before removing that image. Stopped containers count too.
- `docker image prune` removes dangling images. With `-a`, it removes all images that no container references, including tagged images. Docker prompts for confirmation.
- Docker can remove a volume once no container references it. A stopped container still holds its volume reference.
- `docker volume prune` prompts for confirmation before deleting unused anonymous local volumes and their data. Add `-a` to include unused named local volumes.

## Container Networking

- In a container using bridge networking, `localhost` refers to that container. On Docker Desktop, use `host.docker.internal` to connect to a service running on the host machine.
- Docker creates the default `bridge` network automatically. Containers on it can reach each other by internal IP address. Use `docker container inspect` to find a container's IP address for each network it joins.
- Create a custom network with `docker network create <network-name>` before using `docker run --network <network-name> <image-id>`. Containers on the same user-defined bridge can reach each other by container name, which avoids relying on IP addresses that may change when containers are recreated.
- This app uses `mongodb://mongodb:27017/swfavorites`. On a shared user-defined bridge, `mongodb` resolves to the MongoDB container named `mongodb`, `27017` is its container port, and `swfavorites` is the database name.
