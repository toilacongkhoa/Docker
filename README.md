# Docker Learning Project

This repository contains a small Node.js application built while learning Docker.

## Command Help

```bash
docker -h     # Show general Docker help(-h)
docker ps -h  # Show help(-h) for a specific command
```

## Build the Image

```bash
docker build .
docker build -t <image-name>:<tag> .       # Assign a name and tag(-t) to the image
docker build --build-arg <name>=<value> .  # Set a build argument(--build-arg) for the image
```

## Tag an Image

```bash
docker tag <old-name>:<old-tag> <new-name>:<new-tag>  # Add a new name and tag to an existing image
```

## Docker Hub Authentication

```bash
docker login   # Log in to Docker Hub
docker logout  # Log out of Docker Hub
```

## Pull an Image

```bash
docker pull <image-name>:<tag>  # Download an image from Docker Hub to your machine
```

## Run Containers

```powershell
docker run <image-name>                                              # Run a container from an image
docker run <image-name> <command>                                    # Override the image's default command
docker run -p 3000:80 <image-id>                                     # publish(-p) container port 80 on port 3000 of your machine
docker run -d <image-id>                                             # Run in detached(-d) mode in the background
docker run -it <image-id>                                            # Accept terminal input with interactive(-i) mode and allocate a pseudo-terminal with tty(-t)
docker run --rm <image-id>                                           # Automatically remove(--rm) the container when it exits
docker run --name <container-name> <image-id>                        # Assign a name(--name) to the container
docker run -v <container-path> <image-id>                            # Create an anonymous volume(-v) at the container path
docker run -v <volume-name>:<container-path> <image-id>              # Create or reuse a named volume(-v) at the container path
docker run -v "<absolute-host-path>:<container-path>" <image-id>     # Use the volume(-v) option to bind mount a local directory into the container
docker run -v "<absolute-host-path>:<container-path>:ro" <image-id>  # Bind mount a local directory as read-only inside the container
docker run -e <key>=<value> <image-id>                               # Set an environment variable(-e) in the container
docker run --env-file <env-path> <image-id>                          # Load environment variables from a file(--env-file)
docker run --network <network-name> <image-id>                       # Connect the container to a network(--network) at startup
```

## List Containers

```bash
docker ps     # Running containers
docker ps -a  # all(-a) containers, including stopped ones
```

## Inspect a Container

```bash
docker container inspect <container-name>  # Show detailed information about a container
```

## Stop the Container

```bash
docker stop <container-name>  # Stop a running container
```

## Start a Stopped Container

```bash
docker start <container-name>     # Start an existing stopped container
docker start -a <container-name>  # Start the container and attach(-a) to display its output in your terminal
```

## Attach to a Running Container

```bash
docker attach <container-name>  # Attach your terminal to the running container's input and output streams
```

## Run Commands in a Running Container

```bash
docker exec <container-name> <command>     # Run a command in a running container
docker exec -i <container-name> <command>  # Keep standard input open(-i)
docker exec -t <container-name> <command>  # Allocate a pseudo-terminal(-t)
```

## View Container Logs

```bash
docker logs <container-name>     # Show the container's available recorded logs
docker logs -f <container-name>  # Show recorded logs and follow(-f) new output as it appears
```

## Remove Stopped Containers

```bash
docker rm <container-name> [<container-name> ...]  # Remove one or more stopped containers
```

## Copy Files Between Your Machine and a Container

```bash
docker cp <local-path> <container-name>:/<destination-path>         # Copy files from your machine into the container
docker cp <container-name>:/<source-path> <local-destination-path>  # Copy files from the container to your machine
```

## List Images

```bash
docker images  # List locally available images
```

## Inspect an Image

```bash
docker image inspect <image-id>  # Show detailed information about an image
```

## Remove Images

```bash
docker rmi <image-id> [<image-id> ...]  # Remove one or more images that are not used by any containers
```

## Prune Unused Images

```bash
docker image prune     # Remove dangling images that are untagged and not referenced by any container
docker image prune -a  # Remove all(-a) images not referenced by any container, including tagged images
```

## Create, List, and Inspect Volumes

```bash
docker volume create <volume-name>   # Create a named volume
docker volume ls                     # List local volumes
docker volume inspect <volume-name>  # Show details for a volume
```

## Remove a Volume

```bash
docker volume rm <volume-name>  # Remove a volume that is not used by any container
```

## Prune Unused Volumes

```bash
docker volume prune     # Remove unused anonymous volumes
docker volume prune -a  # Remove all(-a) unused volumes, including named volumes
```

## Create and List Networks

```bash
docker network create <network-name>  # Create a named network
docker network ls                     # List Docker networks
```

## Start Compose Services

```bash
docker compose up          # Start the project services
docker compose up -d       # Start the services in detached(-d) mode
docker compose up --build  # Build images(--build) before starting the services
```

## Stop Compose Services

```bash
docker compose down     # Stop and remove the project's containers and networks
docker compose down -v  # Also remove project named volumes and attached anonymous volumes(-v)
```

## Build Compose Images

```bash
docker compose build  # Build service images without starting containers
```

## Run One-Off Compose Commands

```bash
docker compose run <service-name>                 # Run a one-off container using the service configuration
```
