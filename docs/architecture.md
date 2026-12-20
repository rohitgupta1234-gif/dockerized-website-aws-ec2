# Deployment Architecture

This document describes the architecture and network flow of the **Dockerized Static Website Deployment on AWS EC2** project.

## Architecture Diagram

```mermaid
flowchart LR
    Dev["Developer<br/>(Local Machine)"] -->|git push| GH["GitHub Repository<br/>(Source Code & Dockerfile)"]
    Dev -->|docker build & push| DH["Docker Hub<br/>(rohitgupta2608/my-first-website:v2)"]
    EC2["AWS EC2 Instance<br/>(Amazon Linux 2023, t3.micro)"] -->|sudo docker pull| DH
    subgraph EC2_Host["AWS EC2 (Port 80 Open via Security Group)"]
        EC2 --> Container["Docker Container<br/>(-p 80:80)"]
        Container --> Nginx["Nginx Web Server<br/>(/usr/share/nginx/html/index.html)"]
    end
    Browser["User Browser<br/>(HTTP :80)"] -->|HTTP GET| Nginx
```

> **Note:** Source code is versioned on GitHub and the container image is built and pushed manually by the developer to Docker Hub. GitHub Actions CI/CD deployment is planned as a separate next phase and is not active in this repository.

## Component Breakdown

1. **Developer (Local Machine):** Authors `index.html` and `Dockerfile`, builds the image locally (`my-first-website:v2`), tests it on `http://localhost:8080`, tags it for Docker Hub, and pushes it.
2. **GitHub (`rohitgupta1234-gif/dockerized-website-aws-ec2`):** Stores the `Dockerfile`, `index.html`, and project documentation.
3. **Docker Hub (`rohitgupta2608/my-first-website:v2`):** Hosts the versioned container image built on top of `nginx:latest`.
4. **AWS EC2 (Amazon Linux 2023):** Virtual server in `ap-south-1` (`t3.micro`) with Docker Engine installed and running.
5. **Docker Container & Nginx:** Runs detached (`-d`) with host port `80` mapped to container port `80`. Nginx serves `/usr/share/nginx/html/index.html`.
6. **AWS Security Group:** Allows inbound **HTTP (TCP 80)** from `0.0.0.0/0` for public web access, and restricts **SSH (TCP 22)** to the administrator's IP address only.

## Local Development vs. EC2 Port Mapping

| Environment | Command Flag | Host Port | Container Port | Access URL | Why |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Local Machine** | `-p 8080:80` | `8080` | `80` | `http://localhost:8080` | Avoids conflicts with local services or privileged port `80` restrictions on Windows/macOS/Linux. |
| **AWS EC2** | `-p 80:80` | `80` | `80` | `http://<EC2_PUBLIC_IP>` | Standard HTTP port `80` allows visitors to access the site without specifying a port number. |
