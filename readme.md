# AWS CI/CD Pipeline

This project demonstrates an automated CI/CD pipeline using Jenkins, Git, GitHub, and AWS EC2 to build and deploy a web application (`index.html`) using Docker.

## Tools Used
- **AWS EC2**
- **Jenkins** (Automated build & testing)
- **Git & GitHub**
- **Docker**

## Repository Structure
- `dockerfile`: Container image build instructions for the web application
- `index.html`: Sample web application served by the container
- `jenkinsfile`: Pipeline stages for build, testing, and deployment
- `readme.md`: Project documentation

## How It Works
1. Code changes (`dockerfile`, `index.html`, `jenkinsfile`) are pushed to GitHub.
2. Jenkins triggers the pipeline defined in `jenkinsfile`.
3. Automated build testing runs and builds the Docker image on AWS EC2.
4. The updated container runs on the target EC2 environment.
