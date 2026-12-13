# Docker Mastery --- Learning Roadmap & Reference

A practical, hands-on guide to learning Docker from first principles
through production-ready container workflows.

> **Goal:** Become confident designing, building, running, debugging,
> securing, and deploying containerized applications.

## How to use this guide

1.  Work through the phases in order.
2.  Type the commands yourself; do not just copy and paste.
3.  Complete each lab and write down what you observed.
4.  Keep your examples in a GitLab repository so you can revisit them.
5.  Use the checkpoints to decide when you are ready to move on.

## Learning roadmap

  -----------------------------------------------------------------------
  Phase                   Topics                  You should be able
                                                  to...
  ----------------------- ----------------------- -----------------------
  1\. Foundations         Containers vs. virtual  Explain the Docker
                          machines, images,       architecture and run
                          containers, registries, containers
                          Docker Engine, CLI      

  2\. Daily commands      `run`, `ps`, `logs`,    Operate and
                          `exec`, `inspect`,      troubleshoot containers
                          `stop`, `rm`, `pull`,   
                          `push`                  

  3\. Images              Dockerfiles, layers,    Build small, repeatable
                          build context, cache,   images
                          tags, `.dockerignore`   

  4\. Storage &           Volumes, bind mounts,   Persist data and
  networking              bridge networks, ports, connect services
                          DNS                     

  5\. Docker Compose      Compose YAML, services, Run a multi-service
                          networks, volumes,      local environment
                          health checks, profiles 

  6\. Application         Environment variables,  Containerize a real
  workflows               secrets, development    application
                          vs. production images   

  7\. Production          Multi-stage builds,     Build safer and smaller
  practices               non-root users, image   images
                          scanning, resource      
                          limits, logging         

  8\. CI/CD & registries  GitLab CI, image tags,  Build and publish
                          registry                images automatically
                          authentication,         
                          deployment              

  9\. Advanced topics     BuildKit, buildx,       Diagnose complex
                          multi-platform images,  container issues and
                          debugging,              understand when to use
                          orchestration concepts  Kubernetes
  -----------------------------------------------------------------------

## Phase 1 --- Understand the model

-   **Image:** An immutable template made of filesystem layers and
    metadata.
-   **Container:** A running (or stopped) instance of an image, with its
    own writable layer.
-   **Registry:** A service that stores and distributes images.
-   **Dockerfile:** Instructions used to build an image.
-   **Volume:** Docker-managed persistent storage.
-   **Bind mount:** A host path mounted into a container.
-   **Network:** A way for containers to communicate.
-   **Compose:** A declarative way to define and run multiple
    containers.

A container is not a lightweight virtual machine. Containers share the
host kernel and use isolation mechanisms provided by the operating
system.

### First commands

``` bash
docker version
docker info
docker run --rm hello-world
docker run -d --name web-demo -p 8080:80 nginx
docker ps
docker logs web-demo
docker exec -it web-demo sh
docker stop web-demo
docker rm web-demo
```

Open `http://localhost:8080` while the Nginx container is running.

### Checkpoint

Explain in your own words: - What is the difference between an image and
a container? - What does `-d` do? - What does `-p 8080:80` mean? - Why
does `--rm` remove the container after it exits?

## Phase 2 --- Essential CLI reference

``` bash
# Images
docker image ls
docker pull nginx:latest
docker image inspect nginx:latest
docker image rm IMAGE

# Containers
docker ps
docker ps -a
docker run --name demo nginx
docker start demo
docker stop demo
docker restart demo
docker rm demo
docker logs -f demo
docker exec -it demo sh
docker inspect demo
docker stats

# Cleanup — inspect before pruning
docker container prune
docker image prune
docker system df
```

Use `docker COMMAND --help` to inspect command options. Avoid broad
prune commands until you understand what data they remove.

## Phase 3 --- Build your first image

Create this structure:

``` text
docker-learning/
├── app/
│   └── index.html
├── Dockerfile
└── .dockerignore
```

`app/index.html`:

``` html
<!doctype html>
<html>
  <body>
    <h1>Hello from my Docker image!</h1>
  </body>
</html>
```

`Dockerfile`:

``` dockerfile
FROM nginx:alpine
COPY app/index.html /usr/share/nginx/html/index.html
EXPOSE 80
```

`.dockerignore`:

``` text
.git
.gitlab
*.log
.env
```

Build and run:

``` bash
docker build -t docker-learning-web:1.0 .
docker run --rm -d --name docker-learning-web -p 8080:80 docker-learning-web:1.0
```

Visit `http://localhost:8080`, then stop the container:

``` bash
docker stop docker-learning-web
```

Important ideas: - `FROM` selects the base image. - `COPY` adds files to
the image. - `EXPOSE` documents the intended container port; it does not
publish the port on the host. - The final `.` is the build context. -
Each build instruction can affect the layer cache.

## Phase 4 --- Storage and networking

### Bind mount

``` bash
docker run --rm -it \
  --mount type=bind,source="$PWD",target=/workspace \
  alpine sh
```

A bind mount connects a host directory to a container path. Changes can
be visible on both sides.

### Named volume

``` bash
docker volume create app-data
docker run -d --name data-demo \
  --mount source=app-data,target=/data \
  alpine sleep 1d
docker volume inspect app-data
docker rm -f data-demo
```

A named volume can outlive the container that used it.

### Container networking

``` bash
docker network create app-net
docker run -d --name web --network app-net nginx
docker run --rm --network app-net alpine \
  sh -c "wget -qO- http://web"
docker network inspect app-net
docker rm -f web
docker network rm app-net
```

On a user-defined bridge network, containers can generally discover each
other by container name. Publish a port with
`-p HOST_PORT:CONTAINER_PORT` when a service must be reachable from the
host.

## Phase 5 --- Docker Compose

Create `compose.yaml`:

``` yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./app/index.html:/usr/share/nginx/html/index.html:ro
    restart: unless-stopped
```

Run it:

``` bash
docker compose up -d
docker compose ps
docker compose logs -f
docker compose down
```

Compose is useful for defining an application's services, networks, and
volumes together. Add a database only when you are ready to learn
service dependencies, persistent database volumes, health checks, and
credentials.

## Phase 6 --- Production-minded Dockerfiles

A good production image is reproducible, small, understandable, and runs
with the least privilege practical.

Example pattern for a compiled application:

``` dockerfile
# Build stage
FROM golang:1.24-alpine AS build
WORKDIR /src
COPY go.mod go.sum ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 go build -o /out/app .

# Runtime stage
FROM alpine:3.21
RUN addgroup -S app && adduser -S app -G app
WORKDIR /app
COPY --from=build /out/app ./app
USER app
EXPOSE 8080
ENTRYPOINT ["./app"]
```

This is an illustrative pattern; choose base-image versions that are
supported and appropriate for your application.

Best practices: - Prefer trusted, maintained base images and pin
versions deliberately. - Use multi-stage builds to keep build tools out
of runtime images. - Run as a non-root user where possible. - Use
`.dockerignore` to keep build context small and avoid copying secrets. -
Do not bake credentials into images or source control. - Pass
configuration at runtime; use an appropriate secrets mechanism for
sensitive values. - Add health checks when they meaningfully represent
application health. - Scan images and keep dependencies updated. - Set
resource limits appropriate to the workload. - Log to standard
output/error so the platform can collect logs.

## Phase 7 --- GitLab CI example

This example builds an image and pushes it to the GitLab Container
Registry. Configure the project/container registry and use the registry
variables supplied by GitLab. The runner must support Docker builds
using the chosen executor and builder configuration.

``` yaml
stages:
  - build

build-image:
  stage: build
  image: docker:cli
  services:
    - name: docker:dind
      command: ["--tls=false"]
  variables:
    DOCKER_HOST: tcp://docker:2375
    DOCKER_TLS_CERTDIR: ""
  script:
    - echo "$CI_REGISTRY_PASSWORD" | docker login "$CI_REGISTRY" -u "$CI_REGISTRY_USER" --password-stdin
    - docker build -t "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA" .
    - docker push "$CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA"
  rules:
    - if: '$CI_COMMIT_BRANCH'
```

Runner configuration and privileged-mode requirements vary. For
production, prefer a hardened builder approach supported by your GitLab
runner rather than enabling broad privileges without review. Never print
secrets in CI logs.

## Phase 8 --- Debugging checklist

When a container does not work, investigate in this order:

1.  `docker ps -a` --- is it running or exiting?
2.  `docker logs CONTAINER` --- what did the application report?
3.  `docker inspect CONTAINER` --- what configuration and exit status
    are present?
4.  `docker exec -it CONTAINER sh` --- can you inspect the running
    environment?
5.  `docker port CONTAINER` --- is the port published?
6.  `docker network inspect NETWORK` --- can services reach each other?
7.  `docker volume inspect VOLUME` --- is persistent storage attached?
8.  Check environment variables, file permissions, DNS, resource use,
    and application configuration.

Common misconceptions: - `EXPOSE` does not publish a host port. -
Container writable layers are not durable storage. - A container's
`localhost` refers to that same container. - `docker compose down`
normally keeps named volumes; `docker compose down -v` removes them. - A
successful image build does not prove the application works at runtime.

## Portfolio projects

Complete these in order and commit each project to GitLab:

1.  **Static website:** Build and serve a custom Nginx image.
2.  **Persistent service:** Run an application with a named volume and
    prove data survives container replacement.
3.  **Multi-service app:** Use Compose for a web app and database, with
    health checks and persistent storage.
4.  **Production image:** Create a multi-stage, non-root image and
    compare its size with a simple build.
5.  **CI pipeline:** Build, tag, and push an image to GitLab Container
    Registry.
6.  **Deployment exercise:** Deploy to a test server, configure
    environment variables, logs, restart behavior, and a rollback plan.

For each project, document the architecture, commands, configuration,
troubleshooting, and lessons learned.

## Readiness checklist

-   [ ] I can explain images, containers, layers, registries, and the
    Docker Engine.
-   [ ] I can run, inspect, debug, stop, and remove containers.
-   [ ] I can write a Dockerfile and explain build context and cache.
-   [ ] I can choose between a bind mount and a named volume.
-   [ ] I can connect containers using a user-defined network.
-   [ ] I can define and operate a multi-service Compose application.
-   [ ] I can build a multi-stage image and run it as a non-root user.
-   [ ] I can explain how ports, DNS, logs, health checks, and secrets
    work.
-   [ ] I can publish an image through a GitLab CI pipeline.
-   [ ] I can diagnose a broken container using logs, inspect, exec, and
    network tools.

## Command cheat sheet

  Task                      Command
  ------------------------- --------------------------------
  Run a container           `docker run IMAGE`
  Run in background         `docker run -d IMAGE`
  Publish a port            `docker run -p 8080:80 IMAGE`
  List running containers   `docker ps`
  List all containers       `docker ps -a`
  View logs                 `docker logs -f CONTAINER`
  Open a shell              `docker exec -it CONTAINER sh`
  Build an image            `docker build -t NAME:TAG .`
  List images               `docker image ls`
  Show disk usage           `docker system df`
  Start Compose stack       `docker compose up -d`
  Stop Compose stack        `docker compose down`

## Suggested study rhythm

Aim for 30--60 minutes of practice per session. Spend roughly one-third
of the time learning a concept and two-thirds using it. Revisit
difficult labs until you can explain the result without relying on the
guide.

**Next step:** Start with Phase 1. Tell your instructor (ChatGPT) your
operating system (Windows, macOS, or Linux) and whether Docker is
already installed, so the labs can be adapted to your machine.

