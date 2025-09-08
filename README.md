## 📘 Docker Notes in Short

# Roadmap

1. **Part 1 – Basics & Foundations**

   * What is Docker? Why use it?
   * Virtual Machines vs Containers
   * Docker architecture (Client, Daemon, Images, Containers, Registries)
   * Install Docker (Linux, Windows, Mac)
   * Basic Docker commands (`docker run`, `docker ps`, `docker stop`, etc. with detailed explanation of flags like `-d`, `-t`, `--name`)
   * Lifecycle of a container
   * Hands-on example: Running Nginx

2. **Part 2 – Images & Containers in Depth**

   * Difference between images and containers
   * Docker Hub and registries
   * `docker pull`, `docker push`, `docker commit`, `docker rmi`
   * Building images with Dockerfile (detailed explanation of each instruction: `FROM`, `RUN`, `COPY`, `CMD`, etc.)
   * Tagging and versioning images (`-t`)
   * Layers and caching in Docker

3. **Part 3 – Networking & Storage**

   * Container networking basics (bridge, host, none, overlay)
   * Exposing and publishing ports (`-p`, `-P`)
   * Connecting multiple containers (`docker network create`, `docker network connect`)
   * Volumes and bind mounts (`-v`)
   * Data persistence in Docker

4. **Part 4 – Docker Compose**

   * Why use Compose?
   * `docker-compose.yml` explained line by line
   * Running multi-container apps
   * Example: WordPress + MySQL with Compose

5. **Part 5 – Advanced Concepts**

   * Docker logs and debugging (`docker logs`, `docker exec`, `docker inspect`)
   * Healthchecks
   * Environment variables (`-e`, `--env-file`)
   * Resource limits (`--cpus`, `--memory`)
   * Security best practices

6. **Part 6 – Docker in Production**

   * Best practices for production images (small size, security, multi-stage builds)
   * Orchestration: Docker Swarm vs Kubernetes
   * CI/CD with Docker
   * Monitoring and logging in production
   * Common interview questions

---

# 📘 Docker Notes – Part 1: Basics & Foundations

---

## 🔹 1. What is Docker?

Docker is an **open platform** for **developing, shipping, and running applications** inside **containers**.

* **Containers** are lightweight, isolated environments that package an application with its dependencies (libraries, configs, binaries).
* Unlike **Virtual Machines (VMs)**, containers do not need a full OS inside; they share the host OS kernel → much faster and lightweight.

---

## 🔹 2. Why Docker?

* Consistent environment (works the same on developer laptop, staging, and production).
* Faster than VMs.
* Easy scaling and microservices.
* Large ecosystem (Docker Hub, Compose, Kubernetes).

---

## 🔹 3. Virtual Machines vs Containers

| Feature      | Virtual Machine (VM)   | Container (Docker)   |
| ------------ | ---------------------- | -------------------- |
| Size         | GBs                    | MBs                  |
| Startup time | Minutes                | Seconds              |
| Isolation    | Hardware-level         | Process-level        |
| OS           | Each VM has its own OS | Share host OS kernel |
| Performance  | Slower                 | Faster               |

---

## 🔹 4. Docker Architecture

* **Docker Client** → CLI tool (`docker run`, `docker ps`) to talk to daemon.
* **Docker Daemon (`dockerd`)** → Runs on host, manages images, containers.
* **Images** → Blueprint for containers.
* **Containers** → Running instance of an image.
* **Registry** → Stores Docker images (Docker Hub, AWS ECR, GCP Artifact Registry).

---

## 🔹 5. Installing Docker

* **Linux** → Install using package manager (`apt`, `yum`).
* **Windows/Mac** → Install Docker Desktop.
* Verify installation:

  ```bash
  docker --version
  docker info
  ```

---

## 🔹 6. Basic Docker Commands

### 🟢 Run a container

```bash
docker run hello-world
```

* `run` → create and start a new container.
* `hello-world` → image name.

---

### 🟢 Run in interactive mode

```bash
docker run -it ubuntu
```

* `-i` → interactive (keeps STDIN open).
* `-t` → allocate a pseudo-TTY (terminal).
* `ubuntu` → base OS image.

---

### 🟢 Run in background (detached mode)

```bash
docker run -d --name my-nginx -p 8080:80 nginx
```

* `-d` → detached (runs in background).
* `--name my-nginx` → gives container a custom name.
* `-p 8080:80` → maps **host port 8080** to **container port 80**.
* `nginx` → image to run.

Now open `http://localhost:8080` → Nginx welcome page.

---

### 🟢 List running containers

```bash
docker ps
```

* Shows container ID, image, status, ports.

For all containers (including stopped):

```bash
docker ps -a
```

---

### 🟢 Stop & Remove containers

```bash
docker stop my-nginx
docker rm my-nginx
```

* `stop` → stops the container.
* `rm` → removes the container.

Remove all stopped containers:

```bash
docker container prune
```

---

### 🟢 View container logs

```bash
docker logs my-nginx
```

---

### 🟢 Execute a command inside container

```bash
docker exec -it my-nginx bash
```

* `exec` → run a new command in a running container.
* `bash` → open shell inside container.

---

## 🔹 7. Lifecycle of a Container

1. Pull image (`docker pull`)
2. Run container (`docker run`)
3. Start/stop container (`docker start`, `docker stop`)
4. Restart container (`docker restart`)
5. Remove container (`docker rm`)
6. Remove image (`docker rmi`)

---

# 📘 Docker Notes – Part 2: Images & Containers in Depth

---

## 🔹 1. Difference Between Image & Container

* **Image** → Blueprint / recipe. It’s a snapshot (read-only) with application + dependencies.
* **Container** → Running instance of an image (read-write layer on top of image).

👉 Example:

* `nginx` image = recipe of Nginx web server.
* Running `docker run nginx` = creates a **container** from the recipe.

---

## 🔹 2. Working with Images

### 🟢 Pull an image from Docker Hub

```bash
docker pull ubuntu:20.04
```

* `ubuntu` → image name.
* `20.04` → tag (version).
* If no tag is given, `latest` is used.

---

### 🟢 List downloaded images

```bash
docker images
```

---

### 🟢 Remove image

```bash
docker rmi ubuntu:20.04
```

Remove **all unused images**:

```bash
docker image prune -a
```

---

### 🟢 Tagging images

```bash
docker build -t myapp:1.0 .
```

* `-t` → tag name for the image.
* `myapp:1.0` → repository name `myapp` and tag `1.0`.
* `.` → path to Dockerfile (current directory).

👉 Now you can run:

```bash
docker run -d --name mycontainer myapp:1.0
```

---

## 🔹 3. Creating Images – Dockerfile

A **Dockerfile** is a text file with instructions for building an image.

### 🟢 Example Dockerfile

```dockerfile
# Use base image
FROM python:3.9-slim

# Set working directory
WORKDIR /app

# Copy local files into container
COPY . /app

# Install dependencies
RUN pip install -r requirements.txt

# Expose port
EXPOSE 5000

# Run application
CMD ["python", "app.py"]
```

---

### 🟢 Explanation of instructions

* `FROM` → base image (starting point).
* `WORKDIR` → sets working directory inside container.
* `COPY` → copies files from host → container.
* `RUN` → executes command while building image.
* `EXPOSE` → documents the port app runs on.
* `CMD` → default command when container starts.

👉 Difference between **CMD vs RUN**:

* `RUN` → executed while building image (bakes into image).
* `CMD` → executed when container runs.

---

## 🔹 4. Build an Image

```bash
docker build -t flask-app:latest .
```

* `build` → builds image.
* `-t flask-app:latest` → names it `flask-app` with tag `latest`.
* `.` → Dockerfile is in current directory.

---

## 🔹 5. Layers & Caching in Docker

* Each Dockerfile instruction creates a **layer**.
* Layers are cached → rebuild is faster if earlier layers unchanged.
* Best practice: put **less frequently changing instructions first** (e.g., `FROM`, `RUN apt-get`) and **frequently changing instructions last** (like `COPY . .`).

---

## 🔹 6. Save & Load Images

### 🟢 Save image to a tar file

```bash
docker save -o myapp.tar myapp:1.0
```

### 🟢 Load image from tar file

```bash
docker load -i myapp.tar
```

👉 Useful for offline sharing.

---

## 🔹 7. Push Images to Registry

### 🟢 Login to Docker Hub

```bash
docker login
```

### 🟢 Tag image for Docker Hub

```bash
docker tag myapp:1.0 mydockerhubusername/myapp:1.0
```

### 🟢 Push to Docker Hub

```bash
docker push mydockerhubusername/myapp:1.0
```

Now others can pull your image:

```bash
docker pull mydockerhubusername/myapp:1.0
```

---

# 📘 Docker Notes – Part 3: Networking & Storage

---

## 🔹 1. Container Networking Basics

By default, Docker gives every container its own **network namespace**. Containers can talk to each other using **networks**.

### Docker Networking Modes

1. **Bridge (default)**

   * Containers get private IP addresses.
   * Need port mapping (`-p`) to be accessible from host.

2. **Host**

   * Shares host’s network directly.
   * No port mapping needed (faster, but less isolated).

3. **None**

   * No networking (completely isolated).

4. **Overlay**

   * Used in Swarm/Kubernetes for multi-host networking.

---

### 🟢 List networks

```bash
docker network ls
```

### 🟢 Inspect a network

```bash
docker network inspect bridge
```

### 🟢 Create a custom network

```bash
docker network create mynet
```

### 🟢 Run containers in a network

```bash
docker run -d --name db --network mynet mysql
docker run -d --name app --network mynet myapp
```

👉 Both `db` and `app` can now talk using **container name** (`db`, `app`) instead of IP.

---

## 🔹 2. Exposing & Publishing Ports

* **Expose** → declares which port container listens to (for documentation).
* **Publish (-p)** → maps container port to host port.

### 🟢 Example

```bash
docker run -d -p 8080:80 nginx
```

* `8080:80` → host\:container.
* Access with `http://localhost:8080`.

If you use `-P` (capital P):

```bash
docker run -d -P nginx
```

👉 Docker assigns **random host ports**.

---

## 🔹 3. Volumes & Storage

Containers are **ephemeral** (data is lost when container stops). To persist data, use **volumes**.

### Types of Storage

1. **Volumes (Recommended)**

   * Managed by Docker.
   * Stored in `/var/lib/docker/volumes`.

2. **Bind Mounts**

   * Mounts host directory → container.
   * Useful for development.

---

### 🟢 Create a volume

```bash
docker volume create mydata
```

### 🟢 Run container with volume

```bash
docker run -d --name mysql -v mydata:/var/lib/mysql mysql
```

👉 Data persists even if container is removed.

---

### 🟢 Bind mount example

```bash
docker run -d -v /home/user/app:/app myapp
```

* Maps host folder `/home/user/app` → `/app` inside container.

---

### 🟢 List & inspect volumes

```bash
docker volume ls
docker volume inspect mydata
```

### 🟢 Remove unused volumes

```bash
docker volume prune
```

---

## 🔹 4. Sharing Data Between Containers

Two containers can share same volume:

```bash
docker run -d --name db -v shared-data:/data busybox
docker run -d --name app -v shared-data:/data busybox
```

👉 Both `db` and `app` see `/data` folder.

---

## 🔹 5. Real-World Production Notes

* Always use **named volumes** (not anonymous `-v /path`).
* For databases (MySQL, Postgres, Mongo), use **volumes** for persistence.
* Use **bind mounts** only in development (so code changes reflect immediately).
* For production, prefer **dedicated storage solutions** (AWS EBS, NFS, Ceph).
* Keep port mappings minimal (avoid exposing unnecessary ports).
* Use **custom networks** instead of default bridge for security.

---

## 🔹 6. Interview/Work Tips

* **Q:** What happens if you don’t use a volume with MySQL container?

  * **A:** Data will be lost if container stops.

* **Q:** Difference between volume & bind mount?

  * **A:** Volumes are managed by Docker, bind mounts map host directories.

* **Q:** Can two containers communicate without `-p`?

  * **A:** Yes, if they are in the same Docker network.

---

# 📘 Docker Notes – Part 4: Docker Compose

---

## 🔹 1. Why Docker Compose?

* Managing multiple containers manually with `docker run` is messy.
* Example: WordPress needs **2 containers** (WordPress + MySQL).
* With Compose, you define everything in **one YAML file** → `docker-compose.yml`.
* Then run:

  ```bash
  docker-compose up -d
  ```

---

## 🔹 2. Installing Docker Compose

* On Linux:

  ```bash
  sudo apt install docker-compose -y
  ```
* On Docker Desktop (Windows/Mac) → already included.

Check version:

```bash
docker-compose --version
```

---

## 🔹 3. Basic `docker-compose.yml` Structure

```yaml
version: "3.9"   # Compose file format

services:        # Define services (containers)

  web:           # Service name
    image: nginx
    ports:
      - "8080:80"

  db:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mydb
```

---

### 🟢 Explanation

* `version` → Compose file format (3.9 = latest stable).
* `services` → each service = one container.
* `image` → Docker image to use.
* `ports` → maps host\:container ports.
* `environment` → sets environment variables (e.g., DB password).

---

## 🔹 4. Running Compose

```bash
docker-compose up
```

* Starts containers (foreground).

```bash
docker-compose up -d
```

* Detached (background).

```bash
docker-compose down
```

* Stops & removes containers, network, volumes.

```bash
docker-compose ps
```

* Show running containers from Compose.

---

## 🔹 5. Build Images with Compose

```yaml
version: "3.9"

services:
  app:
    build: .
    ports:
      - "5000:5000"
```

👉 `build: .` → will look for Dockerfile in current directory.

Run:

```bash
docker-compose up --build
```

---

## 🔹 6. Volumes in Compose

```yaml
version: "3.9"

services:
  db:
    image: postgres:14
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  pgdata: {}
```

👉 Keeps Postgres data persistent.

---

## 🔹 7. Networks in Compose

```yaml
version: "3.9"

services:
  backend:
    image: mybackend
    networks:
      - appnet

  frontend:
    image: myfrontend
    ports:
      - "3000:3000"
    networks:
      - appnet

networks:
  appnet:
```

👉 Both services share `appnet` → can talk by service names.

---

## 🔹 8. Real-World Example: WordPress + MySQL

```yaml
version: "3.9"

services:
  db:
    image: mysql:5.7
    volumes:
      - db_data:/var/lib/mysql
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppass

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    ports:
      - "8080:80"
    restart: always
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppass
      WORDPRESS_DB_NAME: wordpress

volumes:
  db_data: {}
```

👉 Run:

```bash
docker-compose up -d
```

* Access WordPress at `http://localhost:8080`.

---

## 🔹 9. Real-World Production Notes

* Always use **`.env` file** for secrets (don’t hardcode passwords in YAML).
* Use **`depends_on`** for startup order, but for production → use healthchecks.
* Add `restart: always` to auto-restart containers after crash.
* Split services into multiple Compose files (`docker-compose.override.yml` for dev).
* Use **Docker Swarm or Kubernetes** if scaling across multiple servers.

---

## 🔹 10. Interview/Work Tips

* **Q:** What is difference between Docker Compose & Dockerfile?

  * **A:** Dockerfile builds **images**, Compose runs **multi-container apps**.

* **Q:** Can Compose work in production?

  * **A:** Yes for small setups, but for large-scale → use Swarm/K8s.

* **Q:** What happens if one container fails in Compose?

  * **A:** It only affects that container unless dependent services rely on it. Use `restart` policies.

---

# 📘 Docker Notes – Part 5: Advanced Concepts

---

## 🔹 1. Viewing Logs

### 🟢 Container logs

```bash
docker logs mycontainer
```

* Shows stdout/stderr of the container.

### 🟢 Follow logs (like `tail -f`)

```bash
docker logs -f mycontainer
```

### 🟢 Show last 100 lines

```bash
docker logs --tail 100 mycontainer
```

---

## 🔹 2. Debugging Containers

### 🟢 Start shell inside container

```bash
docker exec -it mycontainer bash
```

👉 If `bash` not available, use `sh`.

### 🟢 Inspect container details

```bash
docker inspect mycontainer
```

👉 Returns JSON with container configuration, network, volumes, etc.

### 🟢 Copy files between host & container

```bash
docker cp mycontainer:/app/log.txt ./log.txt
docker cp ./config.yaml mycontainer:/app/config.yaml
```

---

## 🔹 3. Healthchecks

You can define a **healthcheck** in Dockerfile or Compose.

### 🟢 In Dockerfile

```dockerfile
HEALTHCHECK --interval=30s --timeout=10s --retries=3 CMD curl -f http://localhost:5000/ || exit 1
```

* Runs every 30s, fails after 3 retries.
* Container status becomes `healthy` or `unhealthy`.

### 🟢 In Compose

```yaml
services:
  web:
    image: myapp
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:5000/"]
      interval: 30s
      retries: 3
```

---

## 🔹 4. Environment Variables

### 🟢 Pass env vars directly

```bash
docker run -e APP_ENV=prod myapp
```

### 🟢 Use env file

```bash
docker run --env-file .env myapp
```

👉 `.env` file format:

```
APP_ENV=prod
DB_USER=admin
DB_PASS=secret
```

---

## 🔹 5. Resource Limits

In production, always **limit CPU & memory** per container.

### 🟢 Limit memory

```bash
docker run -m 512m myapp
```

* Restricts container to **512 MB RAM**.

### 🟢 Limit CPU

```bash
docker run --cpus="1.5" myapp
```

* Restricts container to **1.5 CPU cores**.

👉 Prevents a single container from exhausting host resources.

---

## 🔹 6. Restart Policies

Containers can auto-restart:

```bash
docker run --restart always myapp
```

Options:

* `no` (default) – don’t restart.
* `always` – always restart if stopped.
* `unless-stopped` – restart unless stopped manually.
* `on-failure` – restart only if exit code ≠ 0.

---

## 🔹 7. Security Best Practices

* Use **official images** from Docker Hub.
* Use **minimal base images** (`alpine`, `distroless`).
* Don’t run as **root** inside container (use `USER` in Dockerfile).
* Scan images for vulnerabilities:

  ```bash
  docker scan myimage
  ```
* Keep Docker & images updated.
* Use **secrets manager** instead of hardcoding passwords.

---

## 🔹 8. Real-World Example – Secure Flask App

**Dockerfile**

```dockerfile
FROM python:3.9-alpine

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
USER nobody

EXPOSE 5000
CMD ["python", "app.py"]
```

* Uses **Alpine** (small image).
* `--no-cache-dir` reduces size.
* Runs as `nobody` (not root).

---

## 🔹 9. Real-World Production Notes

* Use **multi-stage builds** to reduce image size.
* Use **healthchecks** to detect failing containers.
* Always set **resource limits** in production.
* Centralize logs (e.g., ELK stack, AWS CloudWatch, Grafana Loki).
* Use **restart policies** to auto-heal containers.

---

## 🔹 10. Interview/Work Tips

* **Q:** Difference between `CMD` and `ENTRYPOINT`?

  * **A:** `CMD` provides default args, `ENTRYPOINT` makes container behave like a command.

* **Q:** How do you secure Docker in production?

  * **A:** Use non-root user, minimal base images, secrets manager, resource limits, regular scanning.

* **Q:** What happens if you don’t set restart policy?

  * **A:** If container crashes, it stays stopped until restarted manually.

---

# 📘 Docker Notes – Part 6: Docker in Production & Orchestration

---

## 🔹 1. Docker in Production – Best Practices

1. **Use small images**

   * Prefer `alpine`, `distroless`.
   * Example:

     ```dockerfile
     FROM node:18-alpine
     ```

2. **Multi-stage builds**

   * Build dependencies in one stage → copy only required files.

   ```dockerfile
   FROM golang:1.20 as builder
   WORKDIR /app
   COPY . .
   RUN go build -o main .

   FROM alpine:latest
   WORKDIR /app
   COPY --from=builder /app/main .
   CMD ["./main"]
   ```

3. **Don’t run as root**

   ```dockerfile
   USER appuser
   ```

4. **Use volumes for data persistence**

   * Databases should never store data inside container.

5. **Set resource limits**

   * `--memory`, `--cpus` → avoid noisy neighbor issues.

6. **Externalize config/secrets**

   * Use env vars (`--env-file`), or secret managers (Vault, AWS Secrets Manager).

---

## 🔹 2. Orchestration Basics

When you run **many containers**, you need orchestration for:

* Scaling up/down.
* Load balancing.
* Self-healing (restart failed containers).
* Service discovery.
* Rolling updates.

---

## 🔹 3. Docker Swarm (Built-in Orchestrator)

* Native to Docker, easier than Kubernetes.
* Provides **clustering + service orchestration**.

### 🟢 Initialize Swarm

```bash
docker swarm init
```

### 🟢 Deploy a service

```bash
docker service create --name web -p 80:80 nginx
```

### 🟢 Scale services

```bash
docker service scale web=5
```

👉 Runs 5 replicas of Nginx.

### 🟢 List services

```bash
docker service ls
```

### 🟢 Stack deploy (Compose in Swarm)

```bash
docker stack deploy -c docker-compose.yml mystack
```

---

## 🔹 4. Kubernetes (K8s) – Quick Intro

* Industry-standard orchestrator.
* Provides **Pods (smallest unit)**, **Deployments (scaling)**, **Services (networking)**, **Ingress (routing)**.

Basic workflow:

1. Build Docker image.
2. Push to registry.
3. Create Kubernetes YAML (Deployment, Service).
4. Apply with `kubectl apply -f app.yaml`.

👉 Kubernetes is huge (we’ll do a separate handbook if you want).

---

## 🔹 5. CI/CD with Docker

* **CI/CD** automates build, test, deploy.

### Example GitHub Actions Workflow

```yaml
name: CI/CD

on:
  push:
    branches: [ "main" ]

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v2

    - name: Build Docker image
      run: docker build -t myapp:${{ github.sha }} .

    - name: Push to Docker Hub
      run: |
        echo "${{ secrets.DOCKER_PASSWORD }}" | docker login -u ${{ secrets.DOCKER_USERNAME }} --password-stdin
        docker tag myapp:${{ github.sha }} myuser/myapp:latest
        docker push myuser/myapp:latest
```

👉 Automates: build → tag → push to registry.

---

## 🔹 6. Monitoring & Logging in Production

1. **Centralized Logging**

   * Use ELK stack (Elasticsearch, Logstash, Kibana).
   * Or Grafana Loki.

2. **Metrics Monitoring**

   * Prometheus + Grafana → monitor CPU, memory, network.

3. **Container Health**

   * Use Docker healthchecks.
   * Or orchestration self-healing (Swarm/K8s).

---

## 🔹 7. Common Interview Questions (with Short Answers)

**Q:** Difference between Docker image and container?

* **A:** Image = blueprint (read-only), Container = running instance (read-write).

**Q:** Difference between VM & Docker container?

* **A:** VMs have full OS, containers share host kernel → lighter & faster.

**Q:** How do you persist data in Docker?

* **A:** Use volumes or external storage.

**Q:** How do containers communicate?

* **A:** Via Docker networks (bridge, host, overlay).

**Q:** How do you secure Docker containers?

* **A:** Use non-root users, minimal images, scan for vulnerabilities, secrets manager, resource limits.

**Q:** Docker Compose vs Docker Swarm vs Kubernetes?

* **Compose:** Local multi-container apps.
* **Swarm:** Native Docker clustering.
* **K8s:** Enterprise-grade orchestration (scaling, auto-healing, load balancing).

---

## 🔹 8. Final Production Notes

* Keep images small (multi-stage builds).
* Use tags properly (`:latest` is risky in prod).
* Externalize configs/secrets.
* Always use **restart policies**.
* Use orchestration (Swarm/K8s) for scaling.
* Monitor everything (logs + metrics).

---
