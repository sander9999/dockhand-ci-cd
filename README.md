# Hello World stack

A minimal Docker Compose stack that builds an NGINX container and serves a
static Hello World webpage on port 8080.

Deploy it with:

```sh
docker compose up -d --build
```

Open [http://localhost:8080](http://localhost:8080) to view the page. Stop the
stack with `docker compose down`.
