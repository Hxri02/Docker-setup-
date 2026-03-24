# Docker Commands Cheat Sheet — L1 Engineer

## Container Operations

| Command | Description |
|---|---|
| `docker run -d -p 8080:80 --name web nginx` | Run nginx in background, map port 8080→80 |
| `docker run -it ubuntu bash` | Interactive shell |
| `docker run --rm alpine echo hello` | Auto-delete after exit |
| `docker run -e KEY=VAL myapp` | Set env variable |
| `docker run -v mydata:/app/data myapp` | Mount named volume |
| `docker run --memory 512m --cpus 1 myapp` | Resource limits |
| `docker run --restart unless-stopped myapp` | Auto-restart |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker stop <id>` | Graceful stop (SIGTERM) |
| `docker kill <id>` | Force kill (SIGKILL) |
| `docker rm <id>` | Remove stopped container |
| `docker rm -f <id>` | Force remove running |
| `docker exec -it <id> bash` | Shell into container |
| `docker logs -f <id>` | Follow logs |
| `docker stats` | Live resource usage |
| `docker inspect <id>` | Full container details |
| `docker cp <id>:/path ./local` | Copy from container |
| `docker top <id>` | Processes inside container |

## Image Operations

| Command | Description |
|---|---|
| `docker pull nginx:alpine` | Pull image |
| `docker push user/myapp:1.0` | Push to registry |
| `docker images` | List local images |
| `docker rmi nginx` | Remove image |
| `docker build -t myapp:1.0 .` | Build from Dockerfile |
| `docker build --no-cache -t myapp .` | Build without cache |
| `docker history nginx` | Show image layers |
| `docker tag nginx myregistry/nginx` | Tag image |
| `docker save nginx > nginx.tar` | Export image to file |
| `docker load < nginx.tar` | Import image from file |

## Volume Operations

| Command | Description |
|---|---|
| `docker volume create mydata` | Create named volume |
| `docker volume ls` | List volumes |
| `docker volume inspect mydata` | Volume details |
| `docker volume rm mydata` | Remove volume |
| `docker volume prune` | Remove unused volumes |

## Network Operations

| Command | Description |
|---|---|
| `docker network create mynet` | Create bridge network |
| `docker network ls` | List networks |
| `docker network inspect mynet` | Network details |
| `docker network rm mynet` | Remove network |
| `docker network connect mynet c1` | Connect container |
| `docker network disconnect mynet c1` | Disconnect container |

## Docker Compose

| Command | Description |
|---|---|
| `docker compose up -d` | Start all (background) |
| `docker compose up --build` | Build then start |
| `docker compose down` | Stop & remove |
| `docker compose down -v` | Also remove volumes |
| `docker compose logs -f` | Follow all logs |
| `docker compose exec api bash` | Shell into service |
| `docker compose ps` | List service status |
| `docker compose restart api` | Restart service |
| `docker compose build --no-cache` | Rebuild images |
| `docker compose config` | Validate config |
| `docker compose run --rm api npm test` | One-off command |

## System & Cleanup

| Command | Description |
|---|---|
| `docker system df` | Disk usage |
| `docker system prune` | Remove unused resources |
| `docker system prune -a` | Remove all unused |
| `docker system prune -a --volumes` | Include volumes |
| `docker info` | System information |
| `docker events` | Real-time event stream |
| `docker login` | Login to registry |

## Useful One-liners

```bash
# Stop all running containers
docker stop $(docker ps -q)

# Remove all stopped containers
docker rm $(docker ps -aq)

# Remove all images
docker rmi $(docker images -q)

# Get container IP
docker inspect -f '{{range.NetworkSettings.Networks}}{{.IPAddress}}{{end}}' myapp

# Get container health status
docker inspect -f '{{.State.Health.Status}}' myapp

# Show container's environment variables
docker inspect -f '{{range .Config.Env}}{{.}}\n{{end}}' myapp

# Run container and remove after (for testing)
docker run --rm -it alpine sh

# Watch docker stats refresh every second
watch -n1 docker stats --no-stream

# Follow logs since 1 hour ago
docker logs --since 1h -f myapp

# Backup named volume
docker run --rm -v pgdata:/data -v $(pwd):/backup \
  ubuntu tar czf /backup/pgdata-backup.tar.gz /data

# Build for multiple architectures
docker buildx build --platform linux/amd64,linux/arm64 \
  -t myapp:latest --push .
```

## Run Flags Quick Reference

| Flag | Example | Meaning |
|---|---|---|
| `-d` | `docker run -d nginx` | Detached (background) |
| `-it` | `docker run -it ubuntu` | Interactive + TTY |
| `-p` | `-p 8080:80` | Port: host:container |
| `-P` | `docker run -P nginx` | Map all EXPOSE'd ports randomly |
| `-v` | `-v mydata:/data` | Named volume mount |
| `-v` | `-v $(pwd):/app` | Bind mount |
| `-e` | `-e KEY=val` | Environment variable |
| `--env-file` | `--env-file .env` | Load from file |
| `--name` | `--name myapp` | Container name |
| `--rm` | `--rm` | Delete on exit |
| `--network` | `--network mynet` | Attach to network |
| `--memory` | `--memory 512m` | Memory limit |
| `--cpus` | `--cpus 1.5` | CPU limit |
| `--restart` | `--restart always` | Restart policy |
| `--user` | `--user 1000` | Run as user |
| `--read-only` | `--read-only` | Read-only filesystem |
| `--privileged` | `--privileged` | Full host access (avoid!) |
| `--cap-drop` | `--cap-drop ALL` | Drop capabilities |
| `--tmpfs` | `--tmpfs /tmp` | In-memory mount |

## Exit Codes Reference

| Code | Meaning |
|---|---|
| 0 | Success |
| 1 | App error |
| 125 | Docker daemon error |
| 126 | Command not executable |
| 127 | Command not found |
| 137 | OOM killed or SIGKILL |
| 143 | SIGTERM (graceful stop) |
