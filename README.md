# 🚀 Automated CI/CD Pipeline for NestJS (Jenkins, Docker, AWS EC2)

A fully automated Continuous Integration and Continuous Deployment (CI/CD) pipeline for a Node.js/NestJS backend application. This project demonstrates modern DevOps practices by automatically testing, containerizing, and deploying code changes to an AWS EC2 instance using Jenkins and Docker.

## 🏗️ Architecture & Workflow

1. **Code Commit:** Developer pushes code to the `main` branch of this GitHub repository.
2. **Trigger:** A GitHub Webhook detects the push and instantly triggers the Jenkins pipeline.
3. **Continuous Integration (CI):** Jenkins pulls the latest code and uses Docker to build a new container image of the NestJS application.
4. **Continuous Deployment (CD):** Jenkins automatically stops and removes the legacy container, then spins up the new Docker container on the AWS EC2 instance, mapping the application to port `3000`.
5. **Notification:** Upon a successful deployment, Jenkins utilizes the `emailext` plugin via SMTP to send an automated success email to the administrator.

## 🛠️ Tech Stack

* **Application Framework:** NestJS (Node.js)
* **CI/CD Server:** Jenkins (Declarative Pipeline)
* **Containerization:** Docker
* **Cloud Infrastructure:** AWS EC2 (Ubuntu AMI)
* **Version Control:** Git & GitHub
* **Notifications:** Jenkins Email Extension Plugin (SMTP)

## 📋 Prerequisites

To replicate this environment, you will need:
* An **AWS EC2 Instance** (Ubuntu) with ports `8080` (Jenkins) and `3000` (Application) open in the inbound security rules.
* **Java Development Kit (JDK 21)** installed on the EC2 instance (required for Jenkins).
* **Jenkins** installed and configured.
* **Docker** installed and added to the `jenkins` user group to allow pipeline execution without `sudo`.

## ⚙️ Pipeline Stages (Jenkinsfile)

The `Jenkinsfile` in this repository dictates the automated workflow using the following stages:

1. **Checkout SCM:** Clones the latest revision from the GitHub repository.
2. **Build Docker Image:** Executes `docker build` using the provided `Dockerfile` (built on a `node:18-alpine` base image).
3. **Stop & Remove Previous Container:** Prevents port conflicts by stopping and tearing down the currently running application container.
4. **Docker Container Run:** Deploys the freshly built image in detached mode (`-d`) and binds it to host port `3000`.
5. **Send Email Notification:** Triggers an SMTP email to notify the team that the new version is live and healthy.
