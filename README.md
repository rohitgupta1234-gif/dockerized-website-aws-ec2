# Dockerized Website Deployment on AWS EC2

Containerizing a static HTML website with **Docker** and **Nginx**, publishing a versioned image to **Docker Hub**, and deploying it on an **AWS EC2** instance running **Amazon Linux 2023**.

---

## 1. Overview

This project demonstrates an end-to-end containerization and cloud deployment workflow: packaging a static HTML page into a lightweight Nginx Docker image, pushing the versioned image (`v2`) to Docker Hub, and running it on an AWS EC2 virtual server with public HTTP access.

## 2. Problem Statement & Objective

- **Problem:** Serving a web application directly on a host machine can lead to environment differences and manual server configuration overhead.
- **Objective:** Package the website and web server together in a portable Docker container so the exact same artifact tested locally runs consistently on AWS EC2.

## 3. Features

- Minimal, single-purpose `Dockerfile` based on `nginx:latest`
- Versioned container image (`rohitgupta2608/my-first-website:v2`) published to Docker Hub
- Local container testing on port `8080` and production-style HTTP serving on EC2 port `80`
- Clear separation of local development and cloud deployment workflows

## 4. Technologies Used

- **Containerization:** Docker, Docker Hub
- **Web Server:** Nginx (`nginx:latest`)
- **Cloud Compute:** AWS EC2 (`t3.micro`, `ap-south-1`)
- **Operating System:** Amazon Linux 2023
- **Frontend:** HTML5
- **Source Control:** Git & GitHub

## 5. Architecture Diagram

```mermaid
flowchart LR
    Dev["Developer<br/>(Local Machine)"] -->|git push| GH["GitHub Repository<br/>(Source Code & Dockerfile)"]
    Dev -->|docker build & push| DH["Docker Hub<br/>(rohitgupta2608/my-first-website:v2)"]
    EC2["AWS EC2 Instance<br/>(Amazon Linux 2023, t3.micro)"] -->|sudo docker pull| DH
    subgraph EC2_Host["AWS EC2 (Security Group: TCP 80)"]
        EC2 --> Container["Docker Container<br/>(-p 80:80)"]
        Container --> Nginx["Nginx Web Server<br/>(/usr/share/nginx/html/index.html)"]
    end
    Browser["User Browser<br/>(HTTP :80)"] -->|HTTP GET| Nginx
```

See [docs/architecture.md](docs/architecture.md) for the full component breakdown.

## 6. Deployment Architecture Explanation

1. The developer writes `index.html` and `Dockerfile` locally, builds `my-first-website:v2`, and verifies it on `http://localhost:8080`.
2. The developer tags and pushes the image to Docker Hub (`rohitgupta2608/my-first-website:v2`).
3. On an AWS EC2 instance running Amazon Linux 2023 with Docker installed, the developer pulls the image from Docker Hub and runs it with `-p 80:80`.
4. Inbound traffic on port `80` (allowed by the EC2 Security Group) reaches the Docker container, where Nginx serves `/usr/share/nginx/html/index.html`.

> **Note:** Deployment is performed manually via Docker CLI on EC2. Automated CI/CD deployment with GitHub Actions is not yet active in this repository.

## 7. Repository Structure

```text
dockerized-website-aws-ec2/
├── README.md
├── Dockerfile
├── index.html
├── .dockerignore
├── .gitignore
├── screenshots/
│   └── website-preview.png
└── docs/
    └── architecture.md
```

## 8. Prerequisites

- **Local:** Docker Desktop (or Docker Engine) and Git
- **Registry:** A [Docker Hub](https://hub.docker.com/) account
- **Cloud:** An AWS account with permissions to launch an EC2 instance (Free Tier eligible `t3.micro` with Amazon Linux 2023)

## 9. Local Docker Setup & Image Build

Clone the repository:

```bash
git clone https://github.com/rohitgupta1234-gif/dockerized-website-aws-ec2.git
cd dockerized-website-aws-ec2
```

Build the Docker image:

```bash
docker build -t my-first-website:v2 .
```

Run the container locally on port `8080`:

```bash
docker run -d --name my-first-website -p 8080:80 my-first-website:v2
```

> **Local vs. EC2 Port Mapping:** Locally we map `-p 8080:80` so the container is reachable at `http://localhost:8080` without conflicting with other local services or requiring root privileges for port `80`. On EC2 we map `-p 80:80` so visitors can access the site over standard HTTP without specifying a port.

Verify locally:

```bash
docker ps
docker logs my-first-website
curl http://localhost:8080
```

## 10. Docker Hub Push Instructions

Log in to Docker Hub (never commit credentials to Git):

```bash
docker login
```

Tag the local image with your Docker Hub repository and version tag, then push:

```bash
docker tag my-first-website:v2 rohitgupta2608/my-first-website:v2
docker push rohitgupta2608/my-first-website:v2
```

## 11. AWS EC2 Deployment Steps

1. Launch an EC2 instance in AWS (`Amazon Linux 2023`, `t3.micro`) with a key pair for SSH.
2. Connect via SSH from your local terminal (replace `<KEY_PATH>` and `<EC2_PUBLIC_IP>`):
   ```bash
   ssh -i <KEY_PATH> ec2-user@<EC2_PUBLIC_IP>
   ```
3. Install and start Docker on Amazon Linux 2023:
   ```bash
   sudo dnf update -y
   sudo dnf install -y docker
   sudo systemctl start docker
   sudo systemctl enable docker
   ```
4. Pull the published image from Docker Hub and run the container on port `80`:
   ```bash
   sudo docker pull rohitgupta2608/my-first-website:v2
   sudo docker run -d --name my-first-website -p 80:80 rohitgupta2608/my-first-website:v2
   ```

## 12. Security Group Configuration

Configure the EC2 Security Group inbound rules as follows:

| Type | Protocol | Port Range | Source | Purpose |
| :--- | :--- | :--- | :--- | :--- |
| **HTTP** | TCP | `80` | `0.0.0.0/0` | Public web access to the Nginx container |
| **SSH** | TCP | `22` | Your IP (`<YOUR_IP>/32`) | Administrative SSH access (never leave `0.0.0.0/0` open in production) |

## 13. Verification Commands

Run these commands on the EC2 instance after starting the container:

```bash
sudo docker ps
sudo docker logs my-first-website
curl http://localhost
```

From your local machine or browser, visit `http://<EC2_PUBLIC_IP>` (replace with your current instance IP).

### Website Preview

![Website Preview](screenshots/website-preview.png)

> *Local container preview captured from `rohitgupta2608/my-first-website:v2` (Nginx serving `index.html`). EC2 public IPs are ephemeral unless an Elastic IP is attached, and instances should be stopped/terminated when idle.*

## 14. Troubleshooting

- **Website unreachable in browser:**
  - Confirm the EC2 Security Group allows inbound **TCP 80** from `0.0.0.0/0`.
  - Confirm the container is running (`sudo docker ps`) and mapped with `-p 80:80`.
  - Verify you are using `http://` (not `https://`), since TLS/SSL is not configured yet.
- **Port already in use:**
  - Stop any existing container or web server using port `80` (`sudo docker stop <container_id>`).
- **Docker permission denied on EC2:**
  - Prefix commands with `sudo` or add `ec2-user` to the `docker` group (`sudo usermod -aG docker ec2-user` and re-login).

## 15. Cleanup Instructions (Prevent AWS Charges)

To avoid ongoing EC2 or EBS charges after testing:

1. Stop and remove the container on EC2:
   ```bash
   sudo docker stop my-first-website
   sudo docker rm my-first-website
   ```
2. In the **AWS EC2 Console**, **Stop** or **Terminate** the EC2 instance if no longer needed, and verify no unattached Elastic IPs or unused EBS volumes remain.

## 16. Future Improvements

- Automate Docker image builds and EC2 deployments using **GitHub Actions**
- Configure **HTTPS** using a custom domain, Nginx reverse proxy, and Let's Encrypt
- Add container health checks and centralized logging/monitoring

## 17. Project Author & Links

- **Author:** Rohit Gupta — B.Tech CSE Student (ABES Engineering College, Ghaziabad)
- **GitHub Repository:** [rohitgupta1234-gif/dockerized-website-aws-ec2](https://github.com/rohitgupta1234-gif/dockerized-website-aws-ec2)
- **Docker Hub Image:** [rohitgupta2608/my-first-website:v2](https://hub.docker.com/r/rohitgupta2608/my-first-website)
- **GitHub Profile:** [rohitgupta1234-gif](https://github.com/rohitgupta1234-gif)
