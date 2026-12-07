# DevOps with Docker Compose

```bash
docker compose [-f <arg>...] [options] [COMMAND] [ARGS...]
```

Example

- name
- volumens
- container name

```yaml
services:
  yt-dlp-ubuntu:
    image: <username>/<repositoryname>
    build: .
    volumes:
      - .:/mydir
    container_name: yt-dlp

```

Run with

```bash
docker compose run yt-dlp-ubuntu https://www.youtube.com/watch?v=saEpkcVi1d4
```

Example ready images

```yaml
services:
  nginx:
    image: nginx:1.29
  database:
    image: postgres:18
```

Common commmands
```bash
# Start
docker compose up 
# Start in detached mode
docker compose up -d
# Stop
docker compose down
# Logs
docker compose logs
# list all services and current status
docker compose ps
```
