# Docker Web Server 

## Project Overview

This project demonstrates how to deploy a static website using Docker and the Nginx web server.

The website runs inside a Docker container, making it easy to build, start, stop, restart, and monitor.

## Technologies Used

- Docker
- Docker Desktop
- Nginx
- HTML
- CSS

## Project Structure

```text
DockerWebServer/
│
├── index.html
├── style.css
├── Dockerfile
├── .dockerignore
└── README.md
```

## Features

- Custom static website using HTML and CSS.
- Nginx web server running inside a Docker container.
- Custom Docker image built using a Dockerfile.
- Port mapping to access the website through a browser.
- Container health monitoring using Docker HEALTHCHECK.
- Container logs and resource monitoring.

## How to Run the Project

### 1. Build the Docker Image

Open a terminal in the project directory and run:

```bash
docker build -t dockerwebserver .
```

### 2. Run the Container

```bash
docker run -d -p 8080:80 --name my-website dockerwebserver
```

### 3. Open the Website

Open your browser and visit:

```text
http://localhost:8080
```

## Docker Commands Used

| Command | Purpose |
|---|---|
| `docker images` | List available images |
| `docker ps` | Show running containers |
| `docker ps -a` | Show all containers |
| `docker stop my-website` | Stop the container |
| `docker start my-website` | Start the container |
| `docker restart my-website` | Restart the container |
| `docker logs my-website` | View container logs |
| `docker stats --no-stream my-website` | Monitor resource usage |
| `docker rm my-website` | Remove the container |

## Health Monitoring

A Docker HEALTHCHECK instruction is configured in the Dockerfile.

It checks whether the Nginx web server is responding. Docker reports the container health status as `healthy` when the check succeeds.

## Resource Monitoring

The following command displays CPU, memory, network and disk I/O usage:

```bash
docker stats --no-stream my-website
```

## Learning Outcomes

Through this project, I learned:

- Docker images and containers.
- Building custom Docker images.
- Deploying a web server using Nginx.
- Managing the container lifecycle.
- Monitoring container health and resource usage.
- Viewing logs and performing basic troubleshooting.

 