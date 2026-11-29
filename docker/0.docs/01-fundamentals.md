# Docker Fundamentals

> Learning Docker from the ground up — understanding its architecture, core concepts, and practical workflow.

## 1. What is Docker?

Docker is a platform that allows developers to package an application and its dependencies into standardized units called **containers**.

A container provides a consistent environment to run an application across different machines.

### Why do we need Docker?

Imagine this scenario:

- An application works perfectly on a developer's laptop.
- Another developer clones the same project but gets dependency errors.
- The application works locally but fails on the production server.

This is commonly known as the **"It works on my machine" problem.**

Docker helps solve this problem by packaging the application environment into a reproducible container.

### Benefits of Docker

- Consistent development and production environments.
- Easier application deployment.
- Isolation between applications.
- Lightweight compared to traditional virtual machines.
- Easier scaling and application management.
- Reproducible development environments.

---

## 2. Docker Architecture

Docker uses a client-server architecture.

The main components are:

1. Docker Client
2. Docker Daemon
3. Docker Registry
4. Docker Images
5. Docker Containers

### 2.1 Docker Client

The Docker Client is the interface through which developers communicate with Docker.

For example:

```bash
docker run hello-world
docker ps
docker images
```

When we execute these commands, the Docker Client sends requests to the Docker Daemon through the Docker API.

### 2.2 Docker Daemon

The Docker Daemon (`dockerd`) is the background service responsible for managing Docker resources.

It handles tasks such as:

- Building images.
- Pulling images.
- Creating containers.
- Starting and stopping containers.
- Managing networks and volumes.

The Docker Client sends instructions, while the Docker Daemon performs the actual work.

### 2.3 Docker Registry

A Docker Registry stores and distributes Docker images.

**Docker Hub** is the most commonly used public Docker Registry.

For example, when we execute:

```bash
docker run hello-world
```

Docker may download the `hello-world` image from Docker Hub if it is not already available locally.

Other registries include private and cloud-hosted registries.

---

## 3. Docker Image vs Container

These are two of the most important Docker concepts.

### 3.1 Docker Image

A Docker Image is an immutable template used to create containers.

It contains the application and the filesystem layers and dependencies required to run it.

Think of an image as a blueprint.

Examples:

- `node`
- `nginx`
- `mongo`
- `redis`

### 3.2 Docker Container

A Docker Container is a running or stopped instance created from an image.

Think of an image as a blueprint and a container as the actual instance created from that blueprint.

One image can create multiple containers.

```text
          Docker Image
          (Node.js)
               |
       -----------------
       |       |       |
   Container Container Container
       1       2       3
```

### Important differences

| Docker Image                    | Docker Container               |
| ------------------------------- | ------------------------------ |
| Template or blueprint           | Instance created from an image |
| Used to create containers       | Executes the application       |
| Stored locally or in a registry | Has its own lifecycle          |
| Immutable image layers          | Writable container layer       |

**Important:** Stopping or removing a container does not automatically remove its image.

---

## 4. Docker Execution Flow

Let's understand what happens when we execute:

```bash
docker run hello-world
```

The process:

1. Docker Client receives the command.
2. Docker Client communicates with Docker Daemon.
3. Docker Daemon checks whether the image exists locally.
4. If necessary, Docker downloads the image from Docker Hub.
5. Docker Daemon creates a container from the image.
6. The container executes the application.
7. The output is displayed in the terminal.

### Architecture overview

```text
Developer
    |
    v
Docker Client (CLI)
    |
    v
Docker API
    |
    v
Docker Daemon (dockerd)
    |
    |------> Docker Hub (Pull Image)
    |
    |------> Docker Image
                  |
                  v
             Container
                  |
                  v
            Application
```

---

## 5. Installing and Verifying Docker

The following commands help verify the Docker installation.

### Check Docker version

```bash
docker --version
```

### Check Docker Compose version

```bash
docker compose version
```

### Test Docker installation

```bash
docker run hello-world
```

If the installation is working correctly, Docker displays:

```text
Hello from Docker!

This message shows that your installation
appears to be working correctly.
```

This confirms that the Docker Client can communicate with the Daemon and run a container.

---

## 6. Inspecting Docker Images and Containers

### 6.1 List Docker Images

```bash
docker images
```

This command displays images available locally.

Common columns:

| Column     | Meaning                 |
| ---------- | ----------------------- |
| REPOSITORY | Image name              |
| TAG        | Image version or tag    |
| IMAGE ID   | Unique image identifier |
| CREATED    | Image creation time     |
| SIZE       | Image size              |

### 6.2 List Running Containers

```bash
docker ps
```

Displays only currently running containers.

### 6.3 List All Containers

```bash
docker ps -a
```

The `-a` flag means `--all`.

Both commands are equivalent:

```bash
docker ps -a
docker ps --all
```

This displays all containers, including:

- Running containers
- Stopped containers
- Exited containers

### Common Container Statuses

| Status     | Meaning                                    |
| ---------- | ------------------------------------------ |
| Up         | Container is running                       |
| Exited (0) | Container exited successfully              |
| Exited (1) | Container exited with an error             |
| Created    | Container has been created but not started |

### Understanding Exit Codes

When a container's main process finishes, the container stops.

An exit code of `0` generally indicates successful execution.

A non-zero exit code generally indicates an error or unsuccessful execution.

For example, the `hello-world` container prints its message and finishes. Therefore, it normally appears as:

```text
Exited (0)
```

**Important:** An exited container is not necessarily a failed container. Its main process may simply have completed successfully.

---

## 7. Key Takeaways

- Docker packages applications and their dependencies into containers.
- Docker Client communicates with Docker Daemon.
- Docker Daemon manages Docker resources.
- Docker Hub is a registry that stores and distributes images.
- An image is a template; a container is an instance created from it.
- One image can create multiple containers.
- A container can stop while its image remains available.
- `docker ps` lists running containers.
- `docker ps -a` lists all containers.
- Exit code `0` generally means successful execution.

---

## 8. Knowledge Check

Before moving forward, make sure you can answer these questions:

1. What problem does Docker solve?
2. What is the difference between Docker Client and Docker Daemon?
3. What is the difference between an image and a container?
4. Can one image create multiple containers?
5. What happens when we execute `docker run hello-world`?
6. What is the difference between `docker ps` and `docker ps -a`?
7. What does `Exited (0)` mean?
8. Does removing a container automatically remove its image?

---

## Next Topic

**Docker Container Lifecycle & Basic Commands**

We will explore how to create, start, stop, restart, inspect, and remove containers using practical commands.
