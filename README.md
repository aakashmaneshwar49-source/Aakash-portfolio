# Aakash Maneshwar – Portfolio Website

## Project Overview
This project demonstrates containerization and cloud deployment of a personal portfolio website using Docker, Nginx, and AWS EC2.

## Technologies Used
- HTML5
- CSS3
- Docker
- Nginx
- AWS EC2 (Ubuntu)
- Git & GitHub

## Dockerfile

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
```

## Build Docker Image

```bash
sudo docker build -t portfolio-website .
```

## Run Docker Container

```bash
sudo docker run -d --name portfolio-container --restart unless-stopped -p 80:80 portfolio-website
```

## Verify Container

```bash
sudo docker ps
```

## AWS EC2 Deployment
1. Created an Ubuntu EC2 instance on AWS.
2. Installed Docker on the EC2 instance.
3. Cloned the portfolio source code from GitHub.
4. Created the Dockerfile.
5. Built the Docker image.
6. Started the Docker container with port mapping 80:80.
7. Verified the deployment using the public IP address.

## Live Website

http://16.179.115.148

## GitHub Repository

https://github.com/aakashmaneshwar49-source/Aakash-portfolio

## Screenshots
The repository includes:
- Docker container running screenshot.
- Live portfolio website screenshot.

## Learning Outcomes
- Understanding Docker images and containers.
- Creating a basic Dockerfile.
- Building and running Docker containers.
- Deploying a containerized website on AWS EC2.
- Understanding port mapping and cloud deployment.

**Internship:** Maincrafts – Cloud Computing & DevOps Task 2

**Submitted by:** Aakash Maneshwar
