
# DevOps Training Portal

My first end-to-end DevOps project, built as part of my hands-on DevOps training.

## Project Overview

A simple web application deployed using Docker and Nginx, with Jenkins used to automate Git checkout and Docker image building.

## Technologies Used

- Linux (Ubuntu)
- Git and GitHub
- Docker
- Docker Hub
- Nginx
- Jenkins
- Kubernetes
- Ansible
- AWS (planned deployment)

## Docker Image

`enochv/devops-portal:v2`

## Build Docker Image

```bash
docker build -t devops-portal:v2 ./app
```

## Run Docker Container

```bash
docker run -d --name devops-portal-readme -p 8088:80 enochv/devops-portal:v2
```

Open in your browser:

`http://localhost:8088`

## Project Progress

- [x] Application created
- [x] GitHub repository created
- [x] Docker image built
- [x] Jenkins Git checkout configured
- [x] Jenkins Docker image build successful
- [x] Docker image pushed to Docker Hub
- [x] Image pulled and deployed locally
- [ ] Automated GitHub-triggered Jenkins build
- [ ] Ansible deployment automation
- [ ] AWS deployment
Day 27 CI testing
Jenkins automatic polling test - December 19, 2026
Jenkins automatic build trigger test
Webhook test - Day 27
Day 27: Testing Jenkins automatic Git polling.
