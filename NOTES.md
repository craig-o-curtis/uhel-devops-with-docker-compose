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


<!-- Check pid of running container -->
```bash
docker container run -d -p 8000:8000 jwilder/whoami
  # 736ab83847bb12dddd8b09969433f3a02d64d5b0be48f7a5c59a594e3a6a3541
```

take down
```bash
$ docker container stop 736ab83847bb
$ docker container rm 736ab83847bb
```


Note that to use docker-compose it seems like we need to use things on docker hub. 2.03 we had to publish the example frontend and backends with their own Dockerfiles and then tie together with docker-compose



## 3.2 Docke rnetworking

- Connecting services - like server and db
- Docker Compose automatically creates and joins both containers into a network with DNS
- ex `webapp` and `webapp-helper`
- 
