# # Welcome to the DockerCommands wiki!

Certainly, here's a Docker commands cheat sheet for some of the most commonly used Docker commands:

**Managing Containers:**
- `docker run [options] <image>`: Run a new container based on an image.
- `docker ps`: List running containers.
- `docker ps -a`: List all containers (including stopped ones).
- `docker start <container>`: Start a stopped container.
- `docker stop <container>`: Stop a running container.
- `docker restart <container>`: Restart a container.
- `docker rm <container>`: Remove a stopped container.
- `docker exec -it <container> <command>`: Run a command inside a running container.

**Managing Images:**
- `docker images`: List local images.
- `docker pull <image>`: Pull an image from a registry.
- `docker build -t <image_name> <path_to_Dockerfile>`: Build an image from a Dockerfile.
- `docker rmi <image>`: Remove an image.
- `docker image prune`: Remove dangling images.

**Managing Volumes:**
- `docker volume ls`: List Docker volumes.
- `docker volume create <volume_name>`: Create a Docker volume.
- `docker run -v <volume_name>:<container_path>`: Mount a volume into a container.
- `docker volume rm <volume_name>`: Remove a volume.

**Managing Networks:**
- `docker network ls`: List Docker networks.
- `docker network create <network_name>`: Create a Docker network.
- `docker network connect <network_name> <container>`: Connect a container to a network.
- `docker network disconnect <network_name> <container>`: Disconnect a container from a network.

**Docker Compose:**
- `docker-compose up`: Start services defined in a `docker-compose.yml` file.
- `docker-compose down`: Stop and remove containers defined in a `docker-compose.yml` file.
- `docker-compose ps`: List services in a `docker-compose.yml` file.

**Docker Registry:**
- `docker login`: Log in to a Docker registry.
- `docker push <image>`: Push an image to a registry.
- `docker pull <image>`: Pull an image from a registry.

These commands should help you get started with Docker, but remember to refer to the Docker documentation for more detailed information on each command and its options.