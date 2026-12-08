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


### Manual network definition

- Can connect contianers from different compose files


Examples - same docker-compose file:
```yaml
services:
  db:
    image: postgres:18.1-alpine
    networks:
      - database-network # Name in this Docker Compose file

networks:
  database-network: # Name in this Docker Compose file
    name: the-database-network # Name that will be the actual name of the network
```

Example - different docker-compose files:

```yaml
services:
  db:
    image: postgres:18.1-alpine
    networks:
      - database-network

networks:
  database-network:
    external:
      name: the-database-network # Must match the actual name of the network
```

- by default services added to a network called `default`

```yaml
services:
  db:
    image: postgres:18.1-alpine

networks:
  default:
    external:
      name: the-database-network # Must match the actual name of the network
```


## Scaling

Example 
```yaml
services:
  whoami:
    image: jwilder/whoami
    ports:
      - 8000
```

Spin up 3
```bash
docker compose up --scale whoami=3
docker compose port --index 1 whoami 8000
docker compose port --index 2 whoami 8000
docker compose port --index 3 whoami 8000
```

Check ports
```bash
curl 127.0.0.1:32769
curl 127.0.0.1:32770
curl 127.0.0.1:32771
```

### Load Balancer 

- Nginx Proxy [https://github.com/nginx-proxy/nginx-proxy](https://github.com/nginx-proxy/nginx-proxy)
- Docker Sock [https://stackoverflow.com/questions/35110146/what-is-the-purpose-of-the-file-docker-sock](https://stackoverflow.com/questions/35110146/what-is-the-purpose-of-the-file-docker-sock) - socket on host machine to communicate with Docker Demon

Setup:

- Note the colasloth is setup so all subdomains tpoin to 127.0.0.1 (simple DNS hack)
- Other tsimilar ones are localtest.me, lvh.me, vcap.me

```yaml
services:
  whoami:
    image: jwilder/whoami
    environment:
      - VIRTUAL_HOST=whoami.colasloth.com
  proxy:
    image: jwilder/nginx-proxy
    volumes:
      - /var/run/docker.sock:/tmp/docker.sock:ro
    ports:
      - 80:80
```

Test with

```bash
docker compose up -d --scale whoami=3
curl whoami.colasloth.com
```

Nginx Proxy to serve up static pages
```yaml
...
  hello:
    image: nginx:1.19-alpine
    volumes:
     - ./hello.html:/usr/share/nginx/html/index.html:ro
    environment:
      - VIRTUAL_HOST=hello.colasloth.com
  world:
    image: nginx:1.19-alpine
    volumes:
     - ./world.html:/usr/share/nginx/html/index.html:ro
    environment:
      - VIRTUAL_HOST=world.colasloth.com
```






