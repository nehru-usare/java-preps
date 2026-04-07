# 06. DOCKER (Hands-on & Deployment)

## 06.01. Explain Docker Architecture (Engine, Client, Host, Registry).
**Concept Summary:** Docker is a platform that uses OS-level virtualization to deliver software in packages called "Containers". It has a Client-Server architecture.

**Detailed Answer:**
1. **Docker Client:** The CLI tool (e.g., `docker run`) we use to talk to the daemon.
2. **Docker Host (Daemon):** The background service (Dockerd) that listens for API requests and manages Docker objects (Images, Containers, Networks, Volumes).
3. **Registry:** A remote storage for images (Docker Hub, AWS ECR). 
4. **Images:** Read-only templates used to create containers.
5. **Containers:** Runnable instances of an image.

**Internal Working:**
Docker uses Linux "Namespaces" to provide isolation (Process, Network, User, IPC) and "Control Groups" (Cgroups) to limit hardware resources (CPU, RAM). When you run a container, Docker creates a set of namespaces and cgroups for that specific process, isolating it from the host OS.

**Real-Time Project Example / Production Challenges:**
We use Docker to ensure "It works on my machine" truly means it works in Prod. Before Docker, our devs used Java 17 but our prod servers had Java 11, causing `UnsupportedClassVersionError`. With Docker, we package the JVM *inside* the image, so the local and prod environments are identical.

---

## 06.02. What is a Dockerfile? Explain FROM, RUN, CMD, and ENTRYPOINT.
**Concept Summary:** A script containing all the commands a user could call on the command line to assemble a Docker image.

**Detailed Answer:**
- **FROM:** Sets the Base Image (e.g., `openjdk:17-alpine`).
- **RUN:** Executes a command in a new layer (e.g., `apk add curl`, `mvn clean install`).
- **CMD:** Provides defaults for an executing container. Can be overwritten by `docker run`.
- **ENTRYPOINT:** Configures a container that will run as an executable. Hard to overwrite.

**Internal Working:**
Every instruction in a Dockerfile creates a "Layer". Docker uses a "Union File System" to stack these layers. If you change a line at the bottom, Docker re-uses the cached layers above it, making builds extremely fast.

**Real-Time Project Example / Best Practices:**
I always use **ENTRYPOINT** for our Spring Boot apps to ensure the JAR is always the main process.

```dockerfile
FROM openjdk:17-slim
COPY target/app.jar app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

---

## 06.03. Difference between Docker Image and Docker Container.
**Concept Summary:** An Image is a static, read-only template. A Container is a dynamic, living instance of that template.

**Detailed Answer:**
Think of an **Image** as a Java Class and a **Container** as a Java Object. You can create 1,000 containers from 1 single image. The Image is stored on disk; the Container is a process running in RAM.

**Internal Working:**
When a container starts, Docker adds a thin "Writable Layer" on top of the read-only image layers. All changes (logs, temp files) are stored in this writable layer. If the container is deleted, the writable layer is deleted, but the Image remains untouched.

---

## 06.04. Explain Layer Caching and how to optimize Dockerfile builds.
**Concept Summary:** Docker caches the result of each instruction. If the instruction and the files it references haven't changed, Docker reuses the cache.

**Detailed Answer:**
Ordering matters! If you `COPY . .` (copying your entire source code) *before* `RUN mvn install`, every time you change a single Java file, Docker will re-run the entire Maven download/install process.

**Best Practices:**
Always copy your `pom.xml` and run `mvn dependency:go-offline` first. This "caches" your dependencies in their own layer. Then copy your source code. Now, changing a Java file only re-compiles the code, without re-downloading the internet.

```dockerfile
# Optimized Build
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn package
```

---

## 06.05. Docker Networking: Bridge, Host, and None.
**Concept Summary:** How containers communicate with each other and the outside world.

**Detailed Answer:**
1. **Bridge (Default):** Creates a private virtual network. Containers can talk to each other via IP or Container Name (if on a custom bridge).
2. **Host:** Removes network isolation between the container and the Docker host. The container uses the host's IP and ports directly. Very fast but less secure.
3. **None:** Disables all networking. Used for high-security batch processing.

**Real-Time Project Example / Production Challenges:**
We use a **Custom Bridge Network** for our local environment. Our `OrderService` talks to the `Postgres` container simply by using the hostname `db-container`, regardless of what the dynamic IP is. Docker's internal DNS handles the translation.

---

## 06.06. Explain Docker Volumes and Bind Mounts.
**Concept Summary:** Containers are ephemeral (temporary). If a container is deleted, its data is lost. Volumes are the tool for "Persisting" data.

**Detailed Answer:**
1. **Volumes:** Managed by Docker. Best for database data (Postgres/MySQL) because they are decoupled from the host's file system structure.
2. **Bind Mounts:** Maps a specific folder on the host (e.g., `/home/user/logs`) to a folder in the container. Best for sharing source code or logs with the host.

**Production Challenges:**
Never store database data *inside* the container's writable layer. It will be incredibly slow due to the Union File System overhead. Always use a **Volume** for high-performance DB I/O.

---

## 06.07. What is an "Alpha-based" or "Distroless" image?
**Concept Summary:** Using tiny, security-hardened base images to reduce the "Attack Surface" and image size.

**Detailed Answer:**
A standard `ubuntu` image is 200MB and contains 500+ utilities (like `ssh`, `curl`, `python`). A `distroless` image contains ONLY your app and its runtime (JVM), with no shell, no package manager, and no extra binaries.

**Real-Time Project Example / Best Practices:**
We switched from `openjdk:17` (300MB) to `gcr.io/distroless/java17` (120MB). This reduced our image size by 60%, making our CI/CD pipelines faster, and improved security because a "Shell Injection" attack is impossible if there is no `/bin/sh` in the image.

---

## 06.08. Explain Docker Compose.
**Concept Summary:** A tool for defining and running multi-container applications (e.g., App + DB + Redis) using a single YAML file.

**Detailed Answer:**
Instead of running 10 `docker run` commands manually, you define your "Services", "Networks", and "Volumes" in `docker-compose.yml`. You then run `docker-compose up -d`. 

**Real-Time Project Example:**
Every new developer at our company can start the entire project locally (including Kafka, Postgres, and 5 Microservices) with one command: `docker-compose up`. This ensures everyone is testing against the same versions of infrastructure.

---

## 06.09. How to limit CPU and Memory in Docker?
**Concept Summary:** Preventing a "Buggy Container" from eating all the host's resources and crashing other containers.

**Detailed Answer:**
We use the `--memory` and `--cpus` flags (or the `deploy` section in Compose). 

**Production Challenges:**
If a Java app is limited to 512MB RAM in Docker, but you set the JVM `-Xmx` to 1GB, the container will be killed by the Linux Kernel (`OOMKilled`) as soon as it hits 512MB. 
**Best Practice:** Use `-XX:+UseContainerSupport` (default in Java 10+) so the JVM "sees" the Docker limits and adjusts its heap automatically.

---

## 06.10. Docker Multi-Stage Builds.
**Concept Summary:** Using one image to "Build" the code (Maven/JDK) and a second, smaller image to "Run" the code (JRE), resulting in a tiny production image.

**Detailed Answer:**
Traditional builds include the `mvn` binary, the `src` folder, and the local `.m2` repository in the final image. This is a security risk and a waste of space. 

**Code Example:**
```dockerfile
# Stage 1: Build
FROM maven:3.8-openjdk-17 AS build
COPY src .
RUN mvn package

# Stage 2: Runtime
FROM openjdk:17-slim
COPY --from=build target/app.jar app.jar
ENTRYPOINT ["java", "-jar", "app.jar"]
```
Our final image only contains the `app.jar` and the JRE, keeping it under 150MB.

---

## 06.11. What is the difference between CMD and ENTRYPOINT?
**Concept Summary:** `ENTRYPOINT` defines the command that will always run, while `CMD` defines the default arguments passed to that command.

**Detailed Answer:**
If your Dockerfile has `ENTRYPOINT ["ping"]` and `CMD ["localhost"]`:
- `docker run my-image` -> executes `ping localhost`.
- `docker run my-image google.com` -> executes `ping google.com` (`google.com` overwrites `localhost`).

**Best Practices:**
For Spring Boot apps, use `ENTRYPOINT ["java", "-jar", "app.jar"]`. Use `CMD` only if you want to allow users to pass optional JVM flags or application arguments.

---

## 06.12. Explain Docker "System Prune".
**Concept Summary:** Cleaning up unused Docker objects to reclaim disk space.

**Detailed Answer:**
Over time, your host accumulates "Dangling Images" (images with no name, created during failed builds), "Stopped Containers", and "Unused Networks". Running `docker system prune -a` deletes all of these.

**Production Challenges:**
Be careful! `prune -a` also deletes images that are used by stopped containers. We once ran this and accidentally deleted our "last successful build" image, making it harder to roll back quickly.

---

## 06.13. How to check logs and "Shell into" a running container?
**Concept Summary:** Troubleshooting a living container in a dev/staging environment.

**Detailed Answer:**
- `docker logs -f <id>`: Streams the STDOUT/STDERR logs in real-time.
- `docker exec -it <id> /bin/sh`: Opens an interactive shell inside the container.

**Real-Time Project Example:**
When a service starts failing with DB connection errors, I `exec` into the pod and run `nc -zv db-host 5432` to check if the network path to the database is actually open from within the container's namespace.

---

## 06.14. What is a "Dangling" image?
**Concept Summary:** An image that has no relationship to any tagged image.

**Detailed Answer:**
When you build an image with the same name twice (`docker build -t app:v1 .`), the old `app:v1` tag is moved to the new build. The old image becomes `<none>:<none>`. These take up space and should be pruned regularly in CI/CD runners.

---

## 06.15. Docker Port Mapping: `-p 8080:9090`.
**Concept Summary:** Mapping the Host port to the Container port.

**Detailed Answer:**
`-p 8080:9090` means: "Traffic hitting the physical machine on port 8080 should be forwarded to the container's internal port 9090". 

**Production Challenges:**
Port conflicts! You cannot run two containers mapping to the same Host port 8080. We use a **Load Balancer** (Traefik/Nginx) that listens on 80/443 and routes traffic to containers dynamically via their internal names, avoiding host-port management entirely.

---

## 06.16. What is `docker-compose.override.yml`?
**Concept Summary:** A way to change settings (DB passwords, port mappings) for different environments without duplicating the main `docker-compose.yml`.

**Detailed Answer:**
Docker Compose automatically looks for this file and "merges" it with the main one. We use it to map local volumes (for live code reloading) in Dev, which we don't want in Staging.

---

## 06.17. Explain Docker "Stop" vs "Kill".
**Concept Summary:** How Docker shuts down processes.

**Detailed Answer:**
- **Stop (`SIGTERM`):** Sends a polite message to the app: "Please shut down". The app has 10 seconds to close DB connections and finish current requests.
- **Kill (`SIGKILL`):** Forcefully terminates the process immediately. No cleanup.

**Best Practices:**
In Spring Boot, we use `server.shutdown: graceful` so that during a `docker stop`, the app finishes processing 100% of current HTTP requests before the container disappears.

---

## 06.18. How to copy files between Host and Container?
**Concept Summary:** Moving data manually without a volume.

**Detailed Answer:**
`docker cp my_file.txt container_id:/app/data.txt`. This is useful for pulling a specific data file or a heap dump out of a container for local analysis.

---

## 06.19. Docker Registry: Public vs Private.
**Concept Summary:** Security of your image supply chain.

**Detailed Answer:**
- **Public:** Docker Hub. Great for base images (OpenJDK, Postgres).
- **Private:** AWS ECR, Azure ACR, Nexus. Essential for company code.

**Production Challenges:**
**Rate Limiting.** Docker Hub now limits how many images you can pull from an anonymous IP. Our CI/CD pipeline once broke because we hit the pull limit. Now, we mirror all important base images into our private AWS ECR.

---

## 06.20. Explain Docker "Context".
**Concept Summary:** Managing multiple Docker environments (Local, AWS, Stage) from a single CLI.

**Detailed Answer:**
Instead of changing `DOCKER_HOST` env variables, you can create a "Context". 
`docker context use aws-stage`. Now, when I type `docker ps`, it shows me the containers running in my AWS environment, not my local machine.
