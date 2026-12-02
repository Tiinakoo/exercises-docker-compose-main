# Containerized development environment for hello-project

## The project

`hello` is a small static web page that I created in the first part of the course. It has a styled card with a button, and pressing the button shows a "Success!" message. The page is a single `index.html` file with the CSS inside it, and it is served by nginx.

## What I did

I added a `docker-compose.yaml` file so that the page can be developed and viewed in a container, without installing a web server on my own computer. The only requirement is Docker.

## Configuration

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
```

- `image: nginx:alpine` is the same small nginx base image that the published Docker Hub image uses.
- `ports: "8080:80"` publishes the container's port 80 on port 8080 of the computer
- `volumes` is a bind mount. It connects the local `index.html` to the folder from which nginx serves files. `:ro` makes it read-only inside the container, because the container only needs to read the file.

## How to run it

In the directory that contains `docker-compose.yaml` and `index.html`:

```bash
docker compose up
```

Then open http://localhost:8080 in a browser. After editing `index.html`, refresh the page to see the changes (a hard refresh, `Cmd+Shift+R`, if the browser has cached the old version).

Stop it with `Ctrl+C`, and remove the container with:

```bash
docker compose down
```
