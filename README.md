# Company Landing Page

A static HTML and CSS website served by Nginx in Docker.

## Files
- index.html, style.css: the website
- Dockerfile: builds the Nginx image
- Jenkinsfile: the CI/CD pipeline

## Pipeline
The build-server agent builds the image and pushes it to Docker Hub.
The deploy-server agent pulls it and runs it on port 9090.
