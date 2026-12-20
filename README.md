\# Dockerized Website Deployment on AWS EC2



\## Project Overview



This project demonstrates how to containerize a static HTML website using Docker and Nginx, publish the Docker image to Docker Hub, and deploy the container on an AWS EC2 instance.



\## Technologies Used



\- AWS EC2

\- Docker

\- Docker Hub

\- Nginx

\- Amazon Linux 2023

\- HTML

\- Linux command line



\## Architecture



Developer → Docker Build → Docker Hub → AWS EC2 → Docker Container → Nginx Website



\## Project Implementation



1\. Created a static HTML website.

2\. Wrote a Dockerfile using the official Nginx image.

3\. Built a Docker image locally.

4\. Tagged and pushed the image to Docker Hub.

5\. Launched an EC2 instance running Amazon Linux 2023.

6\. Installed and started Docker on EC2.

7\. Pulled the Docker image from Docker Hub.

8\. Ran the container with port 80 mapped to the EC2 instance's port 80.

9\. Verified that the website was accessible over HTTP.



\## Docker Hub Image



\[View Docker Image](https://hub.docker.com/r/rohitgupta2608/my-first-website)



Image name:



`rohitgupta2608/my-first-website:v2`



\## Run the Project Locally



Clone this repository:



```bash

git clone YOUR\_GITHUB\_REPOSITORY\_URL

cd YOUR\_REPOSITORY\_NAME

```



Build the Docker image:



```bash

docker build -t my-first-website:v2 .

```



Run the container:



```bash

docker run -d --name my-custom-website -p 8080:80 my-first-website:v2

```



Open the website at:



`http://localhost:8080`



\## Deployment on AWS EC2



Pull the published image:



```bash

sudo docker pull rohitgupta2608/my-first-website:v2

```



Run the container:



```bash

sudo docker run -d --name my-first-website -p 80:80 rohitgupta2608/my-first-website:v2

```



Verify the running container:



```bash

sudo docker ps

```



\## Learning Outcomes



\- Understanding Docker images and containers.

\- Writing a basic Dockerfile.

\- Publishing container images to Docker Hub.

\- Deploying a containerized application on AWS EC2.

\- Using Linux commands to manage Docker.

\- Configuring network access for a public HTTP website.



\## Future Improvements



\- Automate image builds using GitHub Actions.

\- Add a CI/CD pipeline.

\- Configure HTTPS.

\- Add monitoring and logging.



\## Author



Rohit Gupta  

B.Tech Computer Science and Engineering Student  

Interested in AWS Cloud, Docker, and DevOps.

