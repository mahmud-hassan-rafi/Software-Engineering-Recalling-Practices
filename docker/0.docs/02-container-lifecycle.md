# Docker Container Lifecycle

## 1. What is Container Lifecycle?

A Docker container has a lifecycle that describes how it is created, started, stopped, restarted, and removed.

Understanding this lifecycle helps us manage containers during development and production.

## 2. Container Lifecycle Commands

### Create a Container

```bash
docker create --name my-container nginx
```

Creates a container without starting it.

### Run a Container

```bash
docker run -d --name my-container nginx
```

Creates and starts a new container.

- `-d`: Runs the container in detached mode (background).

### Start a Container

```bash
docker start my-container
```

Starts an existing stopped container.

### Stop a Container

```bash
docker stop my-container
```

Gracefully stops a running container.

By default, Docker sends `SIGTERM` to the main process and waits for a grace period (usually 10 seconds). If the process does not stop, Docker sends `SIGKILL`.

The container remains available with the `Exited` status.

### Restart a Container

```bash
docker restart my-container
```

Stops and starts the same container again.

### Kill a Container

```bash
docker kill my-container
```

Immediately sends `SIGKILL` by default instead of waiting for a graceful shutdown.

### Remove a Container

```bash
docker rm my-container
```

Removes a stopped container.

To remove a running container forcefully:

```bash
docker rm -f my-container
```

### Remove an Image

```bash
docker rmi nginx
```

Removes an image, not a container.

A container and its image are separate Docker resources.

## 3. Container Lifecycle Overview

```text
       docker create
              |
              v
          Created
              |
         docker start
              |
              v
          Running
          /      \
 docker stop    docker kill
        |           |
        v           v
      Exited      Exited
        |
    docker start
        |
        v
     Running

Exited --docker rm--> Removed
```

`docker run` combines container creation and startup.

## 4. Inspecting Containers

### List Running Containers

```bash
docker ps
```

### List All Containers

```bash
docker ps -a
```

Includes running, stopped, and created containers.

### View Container Logs

```bash
docker logs my-container
```

Follow live logs:

```bash
docker logs -f my-container
```

Press `Ctrl + C` to stop following logs. This does not stop the container.

### Execute Commands Inside a Running Container

```bash
docker exec -it my-container bash
```

- `exec`: Executes a command inside an existing running container.
- `-i`: Keeps standard input open.
- `-t`: Allocates a terminal.
- `bash`: Opens a Bash shell.

If Bash is unavailable, use:

```bash
docker exec -it my-container sh
```

Exit the shell:

```bash
exit
```

Exiting the shell does not stop the container.

### Inspect Container Details

```bash
docker inspect my-container
```

Get only the current status:

```bash
docker inspect --format='{{.State.Status}}' my-container
```

### Monitor Container Resources

```bash
docker stats
```

Monitor a specific container:

```bash
docker stats my-container
```

Get a single snapshot:

```bash
docker stats --no-stream
```

Important metrics:

- CPU %: CPU usage.
- MEM USAGE / LIMIT: Memory currently used and its limit.
- NET I/O: Network traffic.
- BLOCK I/O: Storage read/write activity.
- PIDS: Number of processes.

## 5. Important Differences

| Command          | Purpose                                      |
| ---------------- | -------------------------------------------- |
| `docker run`     | Create and start a new container             |
| `docker create`  | Create without starting                      |
| `docker start`   | Start an existing container                  |
| `docker stop`    | Gracefully stop a container                  |
| `docker restart` | Stop and start the same container            |
| `docker kill`    | Forcefully terminate a container             |
| `docker rm`      | Remove a container                           |
| `docker rmi`     | Remove an image                              |
| `docker exec`    | Execute a command inside a running container |
| `docker logs`    | View container logs                          |
| `docker inspect` | Inspect container configuration and state    |
| `docker stats`   | Monitor resource usage                       |

## 6. Key Takeaways

1. A stopped container is not automatically deleted.
2. `docker ps` shows only running containers.
3. `docker ps -a` shows all containers, including stopped ones.
4. `docker stop` gracefully stops a container.
5. `docker rm` removes a container, but does not automatically remove its image.
6. `docker exec` runs commands inside an existing running container.
7. `docker logs`, `docker inspect`, and `docker stats` help with debugging and monitoring.

## 7. Practice Checklist

- [x] Create a container using `docker create`.
- [x] Start it using `docker start`.
- [x] Stop it using `docker stop`.
- [x] Check its status using `docker ps -a`.
- [x] Restart it using `docker restart`.
- [x] Read its logs using `docker logs`.
- [x] Enter it using `docker exec`.
- [x] Inspect it using `docker inspect`.
- [x] Monitor it using `docker stats`.
- [x] Remove it using `docker rm`.

---

**Next Topic:** Docker Images & Dockerfile
