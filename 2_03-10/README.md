# 2_03-2_10

## 2_03

First i need to build out the images and push them up to my docker hub

```bash
docker login
```

Build fro respective example projects
```bash
cd example-app/backend
docker buildx build --platform linux/amd64 --push -t craigocurtis/example-backend:latest .
```

```bash
cd ../frontend
docker buildx build --platform linux/amd64 --push -t craigocurtis/example-frontend:latest .
```