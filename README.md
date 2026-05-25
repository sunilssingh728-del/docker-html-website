# Docker HTML Website

## Project Overview

A static HTML website containerized using Docker and served through Nginx.

## Technologies

- Docker
- Nginx
- HTML
- Linux

## Build Docker Image

```bash
docker build -t html-site .
```

## Run Container

```bash
docker run -d -p 8080:80 --name html-container html-site
```

## Verify

Open:

http://localhost:8080

## Features

- Lightweight
- Fast Deployment
- Containerized Architecture
