# 🐳 Docker Interview Guide — L1 Engineer

> Complete Docker study guide for L1 DevOps / Infrastructure Engineer interviews.
> Covers installation, core concepts, architecture, commands, Dockerfile, Compose, networking, volumes, security, troubleshooting, and real interview Q&A.

---

## 📚 Table of Contents

1. [What is Docker?](#1-what-is-docker)
2. [Architecture](#2-docker-architecture)
3. [Installation on Ubuntu](#3-installation-on-ubuntu)
4. [Core Concepts](#4-core-concepts)
5. [Docker CLI — All Commands](#5-docker-cli--all-commands)
6. [Dockerfile — Writing & Best Practices](#6-dockerfile--writing--best-practices)
7. [Docker Networking](#7-docker-networking)
8. [Docker Volumes & Storage](#8-docker-volumes--storage)
9. [Docker Compose](#9-docker-compose)
10. [Docker Security](#10-docker-security)
11. [Monitoring & Logging](#11-monitoring--logging)
12. [Troubleshooting](#12-troubleshooting)
13. [Real-World Scenarios](#13-real-world-scenarios)
14. [Interview Q&A — 60 Questions](#14-interview-qa--60-questions)
15. [Quick Cheat Sheet](#15-quick-cheat-sheet)

---

## 1. What is Docker?

Docker is an open-source **containerization platform** that packages applications and their dependencies into isolated units called containers.

### VM vs Container

| Feature | Virtual Machine | Docker Container |
|---|---|---|
| OS | Full OS per VM | Shares host kernel |
| Boot time | Minutes | Seconds |
| Size | GBs | MBs |
| Isolation | Hardware-level | Process-level (namespaces) |
| Portability | Limited | High |
| Resource usage | Heavy | Lightweight |

### Key Benefits
- **Portability** — "works on my machine" problem solved
- **Consistency** — same environment dev → staging → prod
- **Isolation** — apps don't interfere with each other
- **Scalability** — spin up/down containers in seconds
- **Efficiency** — run more workloads on same hardware

---

## 2. Docker Architecture

```
┌─────────────────────────────────────────┐
│            Docker Client (CLI)          │
│         docker run / build / pull       │
└──────────────────┬──────────────────────┘
                   │ REST API
┌──────────────────▼──────────────────────┐
│           Docker Daemon (dockerd)       │
│   Manages images, containers, networks  │
│   volumes, and communicates with        │
│   container runtime (containerd)        │
└──────────────────┬──────────────────────┘
                   │
┌──────────────────▼──────────────────────┐
│         containerd + runc               │
│   Low-level runtime: creates/runs       │
│   containers using Linux namespaces     │
│   and cgroups                           │
└─────────────────────────────────────────┘

┌─────────────────────────────────────────┐
│         Docker Registry (Hub)           │
│    Stores and distributes images        │
└─────────────────────────────────────────┘
```

### Core Components

| Component | Role |
|---|---|
| **dockerd** | Docker daemon — background service managing everything |
| **Docker CLI** | Client tool you interact with (`docker` command) |
| **containerd** | Container runtime that manages container lifecycle |
| **runc** | Low-level tool that actually creates containers |
| **Docker Hub** | Default public registry for images |
| **Image** | Read-only template to create containers |
| **Container** | Running instance of an image |

### Linux Internals Used by Docker

| Technology | Purpose |
|---|---|
| **Namespaces** | Isolation (PID, NET, MNT, UTS, IPC, USER) |
| **cgroups** | Resource limits (CPU, memory, I/O) |
| **Union filesystem** | Layered image storage (overlay2) |
| **seccomp** | Syscall filtering for security |

---

## 3. Installation on Ubuntu

### Official Method (Recommended)

```bash
# Step 1: Remove old versions
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do
  sudo apt-get remove $pkg
done

# Step 2: Install prerequisites
sudo apt-get update
sudo apt-get install -y ca-certificates curl

# Step 3: Add Docker GPG key
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg \
  -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Step 4: Add repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] \
  https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update

# Step 5: Install Docker Engine
sudo apt-get install -y \
  docker-ce docker-ce-cli containerd.io \
  docker-buildx-plugin docker-compose-plugin

# Step 6: Verify
sudo docker run hello-world

# Step 7: Run without sudo
sudo groupadd docker
sudo usermod -aG docker $USER
newgrp docker

# Step 8: Enable on boot
sudo systemctl enable docker.service
sudo systemctl enable containerd.service
```

### Verify Installation
```bash
docker --version           # Docker version
docker compose version     # Compose version
docker info                # Full system info
docker system df           # Disk usage
```

---

## 4. Core Concepts

### Image Layers

Every Docker image is built from **read-only layers**. Each instruction in a Dockerfile adds a new layer. Layers are cached and shared across images.

```
┌──────────────────┐  ← Your app code (COPY . .)
├──────────────────┤  ← Dependencies (RUN npm install)
├──────────────────┤  ← Config (WORKDIR, ENV)
├──────────────────┤  ← Base image (node:20-alpine)
└──────────────────┘  ← Ubuntu/Alpine base
```

When you run a container, Docker adds a **thin writable layer** on top. Changes in the container don't affect the image.

### Container Lifecycle

```
Created → Running → Paused → Running → Stopped → Removed
              ↑                              |
              └──── Restarted ───────────────┘
```

### Image Naming

```
registry/username/image:tag
docker.io/library/nginx:1.25
         │         │     │
         │         │     └── tag (version)
         │         └──────── image name
         └────────────────── registry (default: docker.io)
```

---

## 5. Docker CLI — All Commands

### Container Commands

```bash
# Run
docker run <image>                    # basic run
docker run -d <image>                 # detached (background)
docker run -it <image> bash           # interactive with TTY
docker run -p 8080:80 <image>         # port mapping host:container
docker run -v myvolume:/data <image>  # mount named volume
docker run -v $(pwd):/app <image>     # bind mount
docker run -e KEY=VALUE <image>       # set env variable
docker run --name myapp <image>       # custom container name
docker run --rm <image>               # auto-delete on exit
docker run --network mynet <image>    # attach to network
docker run --memory 512m <image>      # memory limit
docker run --cpus 1.5 <image>         # CPU limit
docker run --restart always <image>   # restart policy
docker run --user 1000:1000 <image>   # run as specific user

# Inspect
docker ps                             # running containers
docker ps -a                          # all containers
docker ps -q                          # quiet (IDs only)
docker logs <container>               # stdout/stderr logs
docker logs -f <container>            # follow logs live
docker logs --tail 100 <container>    # last 100 lines
docker inspect <container>            # JSON details
docker stats                          # live resource usage
docker stats --no-stream              # one-shot stats
docker top <container>                # running processes
docker diff <container>               # filesystem changes
docker port <container>               # port mappings

# Control
docker stop <container>               # graceful stop (SIGTERM)
docker kill <container>               # force kill (SIGKILL)
docker start <container>              # start stopped container
docker restart <container>            # restart
docker pause <container>              # freeze processes
docker unpause <container>            # unfreeze
docker rm <container>                 # remove stopped container
docker rm -f <container>              # force remove running
docker rm $(docker ps -aq)            # remove all stopped

# Execute
docker exec <container> <command>     # run command
docker exec -it <container> bash      # interactive shell
docker exec -it <container> sh        # for alpine images
docker cp <container>:/path ./local   # copy from container
docker cp ./local <container>:/path   # copy to container

# Export/Import
docker export <container> > app.tar   # export container filesystem
docker import app.tar myimage:v1      # import as image
docker commit <container> myimage:v2  # save container as image
```

### Image Commands

```bash
docker images                         # list images
docker images -a                      # include intermediate
docker pull nginx                     # pull latest
docker pull nginx:1.25                # pull specific tag
docker push username/myapp:1.0        # push to registry
docker rmi nginx                      # remove image
docker rmi $(docker images -q)        # remove all images
docker tag nginx myregistry/nginx:v1  # tag an image
docker history nginx                  # show layer history
docker inspect nginx                  # image metadata
docker save nginx > nginx.tar         # save image to file
docker load < nginx.tar               # load image from file
docker search nginx                   # search Docker Hub
docker build -t myapp:1.0 .           # build from Dockerfile
docker build -t myapp --no-cache .    # build without cache
docker build -f Dockerfile.prod .     # use specific Dockerfile
docker build --build-arg ENV=prod .   # pass build args
```

### Volume Commands

```bash
docker volume create mydata           # create named volume
docker volume ls                      # list volumes
docker volume inspect mydata          # volume details
docker volume rm mydata               # remove volume
docker volume prune                   # remove unused volumes
```

### Network Commands

```bash
docker network create mynet           # create bridge network
docker network create --driver overlay mynet  # overlay (swarm)
docker network ls                     # list networks
docker network inspect mynet          # network details
docker network rm mynet               # remove network
docker network connect mynet myapp    # connect container
docker network disconnect mynet myapp # disconnect container
docker network prune                  # remove unused networks
```

### System Commands

```bash
docker info                           # system information
docker version                        # client/server versions
docker system df                      # disk usage
docker system prune                   # remove unused resources
docker system prune -a                # remove ALL unused
docker system prune -a --volumes      # include volumes too
docker events                         # real-time events stream
docker login                          # login to registry
docker logout                         # logout
```

---

## 6. Dockerfile — Writing & Best Practices

### All Dockerfile Instructions

```dockerfile
FROM node:20-alpine           # Base image (always first)
LABEL maintainer="you@x.com"  # Metadata
ARG NODE_ENV=production       # Build-time variable
ENV PORT=3000                 # Runtime environment variable
WORKDIR /app                  # Set working directory
COPY package*.json ./         # Copy files (uses cache efficiently)
RUN npm ci --only=production  # Run command (creates a layer)
COPY . .                      # Copy source after deps
EXPOSE 3000                   # Document listening port
VOLUME ["/data"]              # Declare volume mount point
USER node                     # Switch to non-root user
HEALTHCHECK --interval=30s \
  CMD curl -f http://localhost:3000/ || exit 1
ENTRYPOINT ["node"]           # Fixed executable
CMD ["server.js"]             # Default args to ENTRYPOINT
```

### FROM instruction
```dockerfile
FROM ubuntu:22.04             # full image
FROM node:20-alpine           # slim alpine-based
FROM scratch                  # empty image (for static binaries)
FROM node:20 AS builder       # named stage (multi-stage)
```

### RUN instruction
```dockerfile
# Bad — creates multiple layers
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y vim

# Good — single layer, clean cache
RUN apt-get update && apt-get install -y \
    curl \
    vim \
  && rm -rf /var/lib/apt/lists/*
```

### COPY vs ADD
```dockerfile
COPY src/ /app/src/           # simple copy (preferred)
ADD archive.tar.gz /app/      # auto-extracts archives
ADD https://example.com/f /   # download URLs (avoid — use curl/wget in RUN)
```

### CMD vs ENTRYPOINT
```dockerfile
# CMD only — command replaceable at runtime
CMD ["nginx", "-g", "daemon off;"]
# docker run myimage           → nginx -g daemon off;
# docker run myimage bash      → bash (CMD replaced)

# ENTRYPOINT only
ENTRYPOINT ["nginx"]
# docker run myimage           → nginx
# docker run myimage -version  → nginx -version (appended)

# Both — ENTRYPOINT fixed, CMD as default args
ENTRYPOINT ["nginx"]
CMD ["-g", "daemon off;"]
# docker run myimage           → nginx -g daemon off;
# docker run myimage -t        → nginx -t (CMD replaced)
```

### Multi-Stage Build (important for interviews!)
```dockerfile
# Stage 1: Build
FROM node:20 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: Production (only copies the build output)
FROM node:20-alpine AS production
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/package*.json ./
RUN npm ci --only=production
EXPOSE 3000
USER node
CMD ["node", "dist/server.js"]
```

**Why multi-stage?** Final image doesn't contain build tools, dev dependencies, or source code → much smaller, more secure.

### .dockerignore
```
node_modules
npm-debug.log
.git
.gitignore
*.md
.env
dist
coverage
.DS_Store
Dockerfile
docker-compose*.yml
```

### Best Practices Summary

| Practice | Why |
|---|---|
| Use specific image tags | Reproducibility (`node:20.11` not `node:latest`) |
| One process per container | Simpler, easier to scale and replace |
| Non-root user | Security |
| Multi-stage builds | Smaller production images |
| .dockerignore | Smaller build context, faster builds |
| Combine RUN commands | Fewer layers |
| COPY package.json before source | Leverage layer caching |
| HEALTHCHECK | Let orchestrators know container health |
| Read-only filesystem | `docker run --read-only` for security |

---

## 7. Docker Networking

### Network Drivers

| Driver | Description | Use Case |
|---|---|---|
| **bridge** | Default. Isolated network on single host | Dev, single-host multi-container |
| **host** | Container shares host network stack | High performance, no port mapping needed |
| **none** | No network access | Isolated batch jobs |
| **overlay** | Multi-host networking (Docker Swarm) | Production clusters |
| **macvlan** | Container gets its own MAC/IP | Legacy apps expecting direct network access |

### Default Bridge vs Custom Bridge

```bash
# Default bridge (docker0) — containers communicate by IP only
docker run -d --name c1 nginx
docker run -d --name c2 nginx
# c2 cannot reach c1 by name, only by IP

# Custom bridge — containers communicate by name (DNS)
docker network create mynet
docker run -d --name c1 --network mynet nginx
docker run -d --name c2 --network mynet nginx
# c2 can reach c1 with: curl http://c1
```

### Port Mapping

```bash
docker run -p 8080:80 nginx          # host 8080 → container 80
docker run -p 127.0.0.1:8080:80 nginx # bind to localhost only
docker run -p 80 nginx               # random host port → 80
docker run -P nginx                  # map all EXPOSE'd ports randomly
docker port <container>              # show mappings
```

### Inter-Container Communication

```bash
# Method 1: Same custom network (recommended)
docker network create appnet
docker run -d --name db --network appnet postgres
docker run -d --name api --network appnet myapi
# api connects to db with hostname "db"

# Method 2: Connect existing container to network
docker network connect appnet mycontainer
```

---

## 8. Docker Volumes & Storage

### Storage Types

| Type | Description | Use Case |
|---|---|---|
| **Named Volume** | Docker-managed, `/var/lib/docker/volumes/` | Databases, persistent app data |
| **Bind Mount** | Host path mapped into container | Dev (live code reload) |
| **tmpfs mount** | In-memory only, not persisted | Secrets, sensitive temp data |

### Named Volumes (recommended for data persistence)

```bash
docker volume create pgdata
docker run -d \
  --name db \
  -v pgdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:15

# Backup a volume
docker run --rm \
  -v pgdata:/data \
  -v $(pwd):/backup \
  ubuntu tar czf /backup/pgdata.tar.gz /data

# Restore a volume
docker run --rm \
  -v pgdata:/data \
  -v $(pwd):/backup \
  ubuntu tar xzf /backup/pgdata.tar.gz -C /
```

### Bind Mounts (development workflow)

```bash
# Mount current directory into container (live reload)
docker run -d \
  -p 3000:3000 \
  -v $(pwd):/app \
  -v /app/node_modules \   # anonymous volume to protect node_modules
  node:20 npm run dev
```

### Storage Drivers

Docker uses **overlay2** by default on Ubuntu. Layers are stacked using Linux union filesystem.

```bash
docker info | grep "Storage Driver"  # check current driver
```

---

## 9. Docker Compose

### docker-compose.yml Structure

```yaml
version: "3.9"   # compose file format version

services:         # define containers
  web:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./html:/usr/share/nginx/html
    depends_on:
      - api
    environment:
      - NGINX_HOST=localhost
    networks:
      - frontend
    restart: unless-stopped
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost"]
      interval: 30s
      timeout: 10s
      retries: 3

  api:
    build:
      context: .
      dockerfile: Dockerfile
      args:
        NODE_ENV: production
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: postgres://user:pass@db:5432/mydb
    depends_on:
      db:
        condition: service_healthy
    networks:
      - frontend
      - backend
    deploy:
      replicas: 2
      resources:
        limits:
          cpus: "0.5"
          memory: 256M

  db:
    image: postgres:15
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql
    networks:
      - backend
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d mydb"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  pgdata:
    driver: local

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true   # no external access
```

### Compose Commands

```bash
docker compose up                     # start all
docker compose up -d                  # detached
docker compose up --build             # rebuild before start
docker compose up --scale api=3       # scale service
docker compose down                   # stop & remove containers
docker compose down -v                # also remove volumes
docker compose down --rmi all         # also remove images
docker compose start                  # start existing containers
docker compose stop                   # stop without removing
docker compose restart api            # restart one service
docker compose ps                     # list services
docker compose logs                   # all logs
docker compose logs -f api            # follow one service
docker compose exec api bash          # shell into service
docker compose run api npm test       # one-off command
docker compose build                  # build all images
docker compose build --no-cache api   # rebuild without cache
docker compose pull                   # pull latest images
docker compose config                 # validate & print config
docker compose top                    # show processes
```

### Environment Variables in Compose

```bash
# Method 1: .env file (auto-loaded)
# .env
POSTGRES_PASSWORD=secret
APP_PORT=3000

# docker-compose.yml uses it
environment:
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
  
# Method 2: env_file directive
env_file:
  - .env
  - .env.production

# Method 3: inline (least secure)
environment:
  - MY_VAR=value
```

---

## 10. Docker Security

### Key Security Practices

#### 1. Run as non-root user
```dockerfile
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser
```

#### 2. Use read-only filesystem
```bash
docker run --read-only \
  --tmpfs /tmp \
  --tmpfs /run \
  myapp
```

#### 3. Drop capabilities
```bash
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx
```

#### 4. Limit resources
```bash
docker run \
  --memory 512m \
  --memory-swap 512m \
  --cpus 1.0 \
  --pids-limit 100 \
  myapp
```

#### 5. Scan images for vulnerabilities
```bash
docker scout cves nginx          # Docker Scout (built-in)
trivy image nginx                # Trivy (popular OSS tool)
```

#### 6. Use secrets (not environment variables for sensitive data)
```bash
# Docker Swarm secrets
echo "mysecretpassword" | docker secret create db_password -
docker service create \
  --name myapp \
  --secret db_password \
  myimage
# Available at /run/secrets/db_password in container
```

#### 7. Avoid privileged containers
```bash
# Never in production unless absolutely required
docker run --privileged myapp   # gives full host access — avoid!
```

#### 8. Content trust
```bash
export DOCKER_CONTENT_TRUST=1   # only run signed images
```

### Security Checklist

- [ ] Use specific image tags (not `latest`)
- [ ] Non-root user in Dockerfile
- [ ] Multi-stage builds to minimize attack surface
- [ ] .dockerignore to exclude sensitive files
- [ ] No secrets in environment variables or image layers
- [ ] Read-only container filesystem where possible
- [ ] Drop unnecessary Linux capabilities
- [ ] Set memory and CPU limits
- [ ] Regularly scan images for CVEs
- [ ] Use official or verified images

---

## 11. Monitoring & Logging

### Built-in Monitoring

```bash
docker stats                          # live CPU, memory, net, I/O
docker stats --format "table {{.Name}}\t{{.CPUPerc}}\t{{.MemUsage}}"
docker events                         # real-time daemon events
docker events --filter event=die      # only container deaths
```

### Logging Drivers

```bash
# Check current log driver
docker info | grep "Logging Driver"

# Use json-file (default)
docker run --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  nginx

# Use syslog
docker run --log-driver syslog nginx

# Available drivers: json-file, syslog, journald, gelf, fluentd, awslogs, splunk
```

### Log Commands

```bash
docker logs <container>               # all logs
docker logs -f <container>            # follow
docker logs --tail 50 <container>     # last 50 lines
docker logs --since 2h <container>    # last 2 hours
docker logs --since "2024-01-01" <c>  # since date
docker logs --until "2024-01-02" <c>  # until date
```

### Common Monitoring Stack

```yaml
# Prometheus + Grafana + cAdvisor
services:
  cadvisor:
    image: gcr.io/cadvisor/cadvisor
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    ports:
      - "8080:8080"

  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml

  grafana:
    image: grafana/grafana
    ports:
      - "3000:3000"
```

---

## 12. Troubleshooting

### Container Won't Start

```bash
docker ps -a                          # check exit status
docker logs <container>               # check error output
docker inspect <container>            # check config, mounts
docker inspect <container> | jq '.[0].State'  # just state
```

### Common Exit Codes

| Exit Code | Meaning |
|---|---|
| 0 | Successful exit |
| 1 | Application error |
| 125 | Docker daemon error |
| 126 | Container command not executable |
| 127 | Container command not found |
| 137 | OOM killed (memory limit) or SIGKILL |
| 139 | Segfault |
| 143 | SIGTERM (graceful stop) |

### Port Already in Use

```bash
sudo lsof -i :8080                    # find what's using port
docker ps | grep 8080                 # find Docker container using it
```

### Disk Space Issues

```bash
docker system df                      # see what's using space
docker system prune -a --volumes      # nuclear cleanup
docker volume ls -f dangling=true     # find orphan volumes
docker image prune -a                 # remove unused images
```

### Container Can't Reach External Network

```bash
# Check DNS in container
docker exec myapp cat /etc/resolv.conf
docker exec myapp nslookup google.com

# Check iptables rules
sudo iptables -L DOCKER-USER

# Restart Docker daemon
sudo systemctl restart docker
```

### Out of Memory

```bash
docker stats myapp                    # check memory usage
dmesg | grep -i "oom"                 # check OOM killer logs
docker run --memory 1g myapp          # increase limit
```

### Debug with Ephemeral Container

```bash
# For distroless/scratch images with no shell
docker debug mycontainer              # Docker Desktop feature
# or
docker run -it --rm \
  --pid container:mycontainer \
  --network container:mycontainer \
  busybox sh
```

---

## 13. Real-World Scenarios

### Scenario 1: Zero-downtime deployment

```bash
# Rolling update with Docker Compose
docker compose up -d --no-deps --build api

# With health checks — wait for new container healthy before switching
```

### Scenario 2: Database migration in CI/CD

```bash
# Run migration before app starts
docker compose run --rm api npm run migrate
docker compose up -d api
```

### Scenario 3: Debug a production container

```bash
# Copy config out to inspect
docker cp prod_container:/etc/app/config.yml ./debug-config.yml

# Run identical image with shell
docker run -it --rm \
  --env-file .env.prod \
  myapp:latest sh
```

### Scenario 4: Multi-architecture builds

```bash
docker buildx create --use
docker buildx build \
  --platform linux/amd64,linux/arm64 \
  -t myapp:latest \
  --push .
```

### Scenario 5: Container health check in Compose

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
  interval: 30s
  timeout: 10s
  retries: 3
  start_period: 40s
```

---

## 14. Interview Q&A — 60 Questions

### Basics (L1)

**Q1. What is the difference between a Docker image and a container?**
> An image is a read-only, static template (like a class). A container is a running instance of an image (like an object) with a writable layer on top.

**Q2. What is a Docker registry?**
> A storage and distribution system for Docker images. Docker Hub is the default public registry. Organizations often run private registries (AWS ECR, GCR, Harbor).

**Q3. Explain Docker's layered filesystem.**
> Images consist of read-only layers stacked on top of each other. Each Dockerfile instruction creates a new layer. When a container runs, a thin writable layer is added on top. Layers are cached and shared across images to save disk space.

**Q4. What is the difference between CMD and ENTRYPOINT?**
> ENTRYPOINT sets the fixed executable (cannot be overridden without `--entrypoint` flag). CMD provides default arguments that can be replaced at runtime. Used together: ENTRYPOINT is the command, CMD is the default args.

**Q5. How do you reduce Docker image size?**
> Use Alpine/slim base images, multi-stage builds, combine RUN commands with `&&`, clean package caches in the same layer, use .dockerignore, and avoid installing unnecessary packages.

**Q6. What is docker-compose and when would you use it?**
> Docker Compose is a tool to define and run multi-container applications via a YAML file. Use it for local development and simple deployments where multiple services (app, database, cache) need to be coordinated.

**Q7. What is the difference between `docker stop` and `docker kill`?**
> `docker stop` sends SIGTERM allowing the process to clean up, then SIGKILL after timeout (default 10s). `docker kill` sends SIGKILL immediately — no cleanup.

**Q8. What is a bind mount vs a named volume?**
> A bind mount maps a specific host path into the container. A named volume is managed by Docker and stored in `/var/lib/docker/volumes/`. Named volumes are preferred for persistence; bind mounts are preferred for development.

**Q9. How do containers communicate with each other?**
> Containers on the same custom Docker network can communicate using container names as hostnames (Docker's built-in DNS). Containers on the default bridge network can only communicate by IP.

**Q10. What does `docker build --no-cache` do?**
> Ignores all cached layers and rebuilds every step from scratch. Useful when you want to ensure fresh package versions or after changing base images.

**Q11. Explain Docker networking modes.**
> Bridge (default, isolated network), Host (shares host network), None (no network), Overlay (multi-host swarm networking), Macvlan (container gets its own MAC address).

**Q12. What is the purpose of EXPOSE in a Dockerfile?**
> EXPOSE is documentation only — it tells users/tools which port the app listens on. It does NOT actually publish the port. You still need `-p` in `docker run` or `ports:` in Compose to make the port accessible.

**Q13. How do you pass environment variables to a container?**
> Use `-e KEY=VALUE` in `docker run`, `--env-file .env`, or `environment:` / `env_file:` in Compose.

**Q14. What is a multi-stage Docker build?**
> A Dockerfile with multiple FROM instructions. Earlier stages compile/build the app; the final stage copies only the artifacts needed to run. Results in a much smaller, cleaner production image.

**Q15. How do you check container resource usage?**
> `docker stats` for live CPU/memory/network/I/O. `docker stats --no-stream` for a one-time snapshot.

**Q16. What happens to data when a container is removed?**
> Data in the container's writable layer is lost. Data in named volumes or bind mounts persists. This is why databases should always use volumes.

**Q17. What is container orchestration?**
> Managing container lifecycle at scale: deployment, scaling, networking, health checking, rolling updates, self-healing. Docker Swarm is Docker's native solution; Kubernetes is the industry standard.

**Q18. What is the `docker exec` command used for?**
> Running commands inside a running container. Most commonly `docker exec -it <container> bash` to get an interactive shell for debugging.

**Q19. What is a Docker context?**
> The set of files sent to the Docker daemon during `docker build`. It's the directory passed as the argument. A large context slows builds — use .dockerignore to exclude unnecessary files.

**Q20. How do you view the layers of a Docker image?**
> `docker history <image>` shows all layers with their size and the command that created them.

### Intermediate

**Q21. What is the difference between overlay2 and other storage drivers?**
> overlay2 uses Linux's OverlayFS to create copy-on-write layers efficiently. It's the recommended driver for modern Linux systems. Others like devicemapper and aufs are legacy or slower.

**Q22. How do you implement health checks?**
> Use HEALTHCHECK in Dockerfile or `healthcheck:` in Compose. The daemon runs the check command and marks the container healthy/unhealthy. Orchestrators use this to route traffic only to healthy containers.

**Q23. What is Docker Content Trust?**
> A security feature using Notary to sign and verify images. Set `DOCKER_CONTENT_TRUST=1` to only pull/run signed images, preventing tampering.

**Q24. How do you handle secrets in Docker?**
> Docker Swarm has native secrets (stored encrypted, accessible at `/run/secrets/`). For Compose, use `.env` files (never commit to git). For production, integrate with HashiCorp Vault, AWS Secrets Manager, or Kubernetes Secrets.

**Q25. Explain the `depends_on` directive in Compose.**
> Controls startup order — a service won't start until its dependencies start. However, it doesn't wait for services to be "ready" (accepting connections). For that, use `condition: service_healthy` with healthchecks.

**Q26. What is Docker Buildx?**
> Extended build capabilities plugin supporting multi-platform builds (amd64, arm64), build caching, and advanced Dockerfile features. Used with `docker buildx build --platform linux/amd64,linux/arm64`.

**Q27. How do you do a rolling update in Docker Swarm?**
> `docker service update --image myapp:2.0 myservice`. Swarm replaces containers one at a time (or in configurable batches) with a delay between each, ensuring availability.

**Q28. What is the difference between `COPY` and `ADD`?**
> COPY simply copies files/directories. ADD additionally auto-extracts tar archives and supports URLs. Best practice: use COPY unless you specifically need ADD's extra features.

**Q29. How do you limit a container's memory usage?**
> `docker run --memory 512m --memory-swap 512m myapp`. Without `--memory-swap`, swap is set to 2x memory. Set them equal to disable swap.

**Q30. What is a dangling image?**
> An image not tagged and not referenced by any container — often leftovers from builds. Clean up with `docker image prune`.

**Q31. How do you share data between containers?**
> Mount the same named volume in both containers: `docker run -v shareddata:/data container1` and `docker run -v shareddata:/data container2`.

**Q32. What is `docker system prune -a`?**
> Removes all stopped containers, all networks not used by containers, all images without at least one container, and build cache. Use carefully in production.

**Q33. What is the PID 1 problem in containers?**
> The first process in a container (PID 1) must handle SIGTERM and reap zombie processes. Shell scripts don't do this well. Use `exec` in entrypoint scripts, or use `tini` as init process: `docker run --init myapp`.

**Q34. How does Docker handle DNS resolution?**
> Docker runs an embedded DNS server at `127.0.0.11`. Containers on custom networks resolve each other by container name. The DNS server forwards unknown queries to the host's configured DNS.

**Q35. What is a Docker plugin?**
> Extensions to Docker functionality for networking, volumes, and logging. Installed via `docker plugin install`. Examples: volume plugins for distributed storage (NFS, Ceph).

### Advanced / Scenario

**Q36. How would you debug a container that exits immediately?**
> Check `docker ps -a` for exit code, then `docker logs <container>` for error output. Override the entrypoint: `docker run --entrypoint sh myimage` to inspect the container manually.

**Q37. A container is using too much memory. How do you diagnose?**
> `docker stats` for current usage, `docker inspect` for configured limits. Inside: `top`, `free -h`, check application metrics. Consider if OOM killer is involved: `dmesg | grep oom`.

**Q38. How would you migrate a database container to a new host?**
> 1. Backup volume data using `docker run --rm -v pgdata:/data -v $(pwd):/backup ubuntu tar czf /backup/pg.tar.gz /data`. 2. Transfer tar to new host. 3. Create volume and restore. 4. Start new container.

**Q39. How do you prevent sensitive data from appearing in `docker inspect` output?**
> Use Docker secrets instead of environment variables. Secrets are stored in memory (tmpfs) and not shown in `inspect`. For Compose without Swarm, use external secret managers.

**Q40. What's the difference between Docker Swarm and Kubernetes?**
> Both are orchestrators. Swarm is simpler, built into Docker, good for smaller deployments. Kubernetes is more complex, more powerful, industry standard for large-scale production. K8s has better autoscaling, ecosystem, and multi-cloud support.

**Q41. How do you implement zero-downtime deployments with Docker?**
> Use health checks so load balancers route only to healthy containers. With Compose: `docker compose up -d --no-deps --build service`. With Swarm: rolling updates. With Kubernetes: rolling deployment strategy.

**Q42. What is a sidecar container pattern?**
> Running a helper container alongside the main app container (in the same pod in K8s, or on the same network in Docker). Examples: log collector, metrics exporter, proxy (Envoy/Nginx).

**Q43. How do you build a CI/CD pipeline with Docker?**
> 1. Developer pushes code → 2. CI (GitHub Actions/Jenkins) runs `docker build` → 3. `docker push` to registry → 4. CD deploys new image tag to staging → 5. Tests pass → 6. Deploy to production.

**Q44. What is Docker layer caching and how do you optimize for it?**
> Docker caches each layer. If a layer's instruction and its inputs haven't changed, it reuses the cache. To optimize: put frequently-changing instructions (COPY source code) after rarely-changing ones (COPY package.json + RUN npm install).

**Q45. How do you handle configuration differences between environments?**
> Use environment variables for config values. Use Docker's `--env-file` or Compose's `env_file`. Never bake environment-specific config into images. Prefer 12-factor app methodology.

**Q46. What would cause `docker pull` to fail?**
> Network issues, wrong image name/tag, authentication failure for private registry, registry down, rate limiting (Docker Hub limits unauthenticated pulls), disk space full.

**Q47. How do containers achieve isolation?**
> Linux namespaces isolate processes (PID), network (NET), filesystem (MNT), hostname (UTS), IPC, and users (USER). cgroups limit resource usage. Together they provide process-level isolation without a hypervisor.

**Q48. What is the difference between `-v` and `--mount` flags?**
> Both mount storage. `--mount` is more explicit with `type=`, `source=`, `target=` syntax and better error messages. `-v` is shorthand. For new scripts, `--mount` is preferred for clarity.

**Q49. How do you handle log rotation for Docker containers?**
> Configure the json-file logging driver: `--log-opt max-size=10m --log-opt max-file=3`. Or use an external logging driver (fluentd, splunk) that handles rotation itself.

**Q50. What is a tmpfs mount and when would you use it?**
> Stores data in host RAM, not on disk. Data is lost on container restart. Use for sensitive data (session tokens, encryption keys) that shouldn't be written to disk.

**Q51. How does overlay2 storage driver work?**
> Uses Linux OverlayFS with a lower directory (image layers, read-only) and upper directory (container layer, read-write). When a file is modified, it's copied from lower to upper (copy-on-write). Reading uses merged view.

**Q52. What is BuildKit and why is it better?**
> BuildKit is the modern build engine replacing legacy builder. Benefits: parallel stage execution, improved caching, secret mounts (never stored in image layers), SSH forwarding, better performance. Enable: `DOCKER_BUILDKIT=1 docker build`.

**Q53. How do you use Docker in a rootless mode?**
> Run Docker daemon as non-root user: `dockerd-rootless-setuptool.sh install`. Improves security as daemon compromise doesn't give root. Trade-offs: some network features limited.

**Q54. How would you set up a private Docker registry?**
> Run Docker's official registry image: `docker run -d -p 5000:5000 -v regdata:/var/lib/registry registry:2`. Push images to `localhost:5000/myimage`. For production, add TLS, authentication (htpasswd), and a UI (Portainer, Harbor).

**Q55. Explain the `--restart` policy options.**
> `no` (default), `always` (restart on any exit, including daemon restart), `unless-stopped` (restart always except manual stop), `on-failure[:N]` (restart only on non-zero exit, up to N times).

**Q56. What is Docker Buildx bake?**
> `docker buildx bake` reads HCL/JSON/Compose files to build multiple images in one command, with shared config and parallel builds. Useful for monorepos with many services.

**Q57. How do you profile Docker container performance?**
> `docker stats` for overview, `docker exec` to run `top`/`htop`/`perf` inside, mount `/proc` for system stats, use cAdvisor for time-series metrics, integrate with Prometheus for alerting.

**Q58. What happens when the Docker daemon dies?**
> With `--live-restore` flag: running containers continue running. Without it: all containers stop when daemon stops. Enable in `/etc/docker/daemon.json`: `{"live-restore": true}`.

**Q59. How do you implement service discovery in Docker?**
> Docker's embedded DNS for custom networks (containers find each other by name). For multi-host: Docker Swarm's overlay network + VIP load balancing. For Kubernetes: Service resources + CoreDNS + kube-proxy.

**Q60. What would you check during a Docker security audit?**
> Running containers as root, privileged containers, excessive capabilities, sensitive data in env vars or image layers, images with known CVEs, open ports, mounted sensitive host paths (Docker socket), resource limits not set, no health checks.

---

## 15. Quick Cheat Sheet

### Container Lifecycle
```bash
docker run -d -p 8080:80 --name web nginx    # start
docker stop web && docker start web          # stop/start
docker rm -f web                             # force remove
docker exec -it web bash                     # shell
docker logs -f web                           # logs
docker stats web                             # resources
```

### Image Workflow
```bash
docker build -t myapp:1.0 .                  # build
docker tag myapp:1.0 registry/myapp:1.0      # tag
docker push registry/myapp:1.0              # push
docker pull registry/myapp:1.0              # pull
docker rmi myapp:1.0                         # delete
```

### Compose Workflow
```bash
docker compose up -d --build                 # start with build
docker compose logs -f                       # logs
docker compose exec api bash                 # shell
docker compose down -v                       # stop + clean volumes
```

### Cleanup
```bash
docker system prune -a --volumes             # remove everything unused
docker container prune                       # stopped containers
docker image prune -a                        # unused images
docker volume prune                          # unused volumes
```

### Useful One-liners
```bash
docker stop $(docker ps -q)                  # stop all running
docker rm $(docker ps -aq)                   # remove all stopped
docker rmi $(docker images -q)               # remove all images
docker inspect -f '{{.IPAddress}}' myapp     # get container IP
docker inspect -f '{{.State.Health.Status}}' myapp  # health status
```

---

## Resources

- [Official Docker Docs](https://docs.docker.com)
- [Docker Hub](https://hub.docker.com)
- [Play with Docker](https://labs.play-with-docker.com) — free browser playground
- [Docker Security Cheat Sheet — OWASP](https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html)
- [Awesome Docker](https://github.com/veggiemonk/awesome-docker)

---

*Good luck with your L1 interview! 🚀*
