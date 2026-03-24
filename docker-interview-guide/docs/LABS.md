# Docker Practice Labs — L1 Engineer

## Lab 1: Your First Container
```bash
# 1. Run nginx and visit it in browser
docker run -d -p 8080:80 --name myweb nginx
# Open http://localhost:8080

# 2. View the logs
docker logs myweb

# 3. Get a shell inside it
docker exec -it myweb bash
# Inside: ls /usr/share/nginx/html

# 4. Stop and remove
docker stop myweb && docker rm myweb
```

## Lab 2: Build a Custom Image
```bash
# Create a simple index.html
mkdir mysite && cd mysite
echo "<h1>Hello from Docker!</h1>" > index.html

# Create Dockerfile
cat > Dockerfile << 'EOF'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
EOF

# Build and run
docker build -t mysite:1.0 .
docker run -d -p 8080:80 mysite:1.0
```

## Lab 3: Multi-Container with Compose
```bash
# Create docker-compose.yml
cat > docker-compose.yml << 'EOF'
version: "3.9"
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/share/nginx/html
  
  whoami:
    image: traefik/whoami
    ports:
      - "8081:80"
EOF

mkdir html && echo "<h1>My App</h1>" > html/index.html
docker compose up -d
# Visit http://localhost:8080 and http://localhost:8081
docker compose down
```

## Lab 4: Volumes — Data Persistence
```bash
# Create a volume
docker volume create mydata

# Write to it
docker run --rm -v mydata:/data alpine sh -c "echo 'hello' > /data/test.txt"

# Read from another container
docker run --rm -v mydata:/data alpine cat /data/test.txt
# Output: hello — data persisted!

# Inspect where it lives
docker volume inspect mydata
# Mountpoint: /var/lib/docker/volumes/mydata/_data
```

## Lab 5: Networking
```bash
# Create a network
docker network create mynet

# Run postgres on the network
docker run -d \
  --name db \
  --network mynet \
  -e POSTGRES_PASSWORD=secret \
  postgres:15-alpine

# Connect to postgres from another container using hostname 'db'
docker run -it --rm \
  --network mynet \
  postgres:15-alpine \
  psql -h db -U postgres -c "\l"
# Works! Docker DNS resolves 'db' to the postgres container's IP
```

## Lab 6: Multi-Stage Build
```bash
mkdir myapp && cd myapp

# Create a simple Go app
cat > main.go << 'EOF'
package main
import "fmt"
func main() { fmt.Println("Hello from multi-stage Docker!") }
EOF

# Create multi-stage Dockerfile
cat > Dockerfile << 'EOF'
FROM golang:1.21 AS builder
WORKDIR /src
COPY main.go .
RUN go build -o app main.go

FROM alpine:latest
COPY --from=builder /src/app /app
CMD ["/app"]
EOF

docker build -t mygo:latest .
docker run --rm mygo:latest
# Shows: Hello from multi-stage Docker!

docker images mygo  # Check the small final image size
```

## Lab 7: Health Checks
```bash
# Run a container with a healthcheck
docker run -d \
  --name healthweb \
  --health-cmd "curl -f http://localhost/ || exit 1" \
  --health-interval 10s \
  --health-retries 3 \
  -p 8080:80 \
  nginx

# Watch health status
watch docker inspect --format='{{.State.Health.Status}}' healthweb
```

## Lab 8: Resource Limits
```bash
# Run with memory and CPU limits
docker run -d \
  --name limited \
  --memory 128m \
  --memory-swap 128m \
  --cpus 0.5 \
  nginx

# Check resource usage
docker stats limited

# Inspect configured limits
docker inspect limited | grep -A5 "Memory"
```

## Lab 9: Cleanup Practice
```bash
# Create some mess
docker run --rm alpine echo a
docker run --rm alpine echo b
docker pull busybox
docker pull hello-world

# Check disk usage
docker system df

# Clean up
docker system prune -a
docker system df  # Much less space now
```

## Lab 10: Debugging a Failing Container
```bash
# This container will fail immediately
docker run --name fail alpine cat /nonexistent/file.txt

# Debug it
docker ps -a                    # See exit code 1
docker logs fail                # See the error
docker rm fail

# Debug by overriding entrypoint
docker run -it --rm --entrypoint sh alpine
# Now you have a shell — investigate manually
```
