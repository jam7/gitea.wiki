# This page

This page describes how to reproduce https://github.com/go-gitea/gitea/pull/30392 for future use.

## Install and run gitbucket

Use docker image with following docker-compose.yml.

```yaml
version: "3"

networks:
  gitbucket:
    external: false

services:
  server:
    image: gitbucket/gitbucket:4.38.4
    container_name: gitbucket
    environment:
      - USER_UID=1000
      - USER_GID=1000
    restart: always
    networks:
      - gitbucket
    volumes:
      - ./gitbucket:/gitbucket
    ports:
      - "8080:8080"
```
