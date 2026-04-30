# Automated-CICD-pipeline-deployment
CI/CD Pipeline with Jenkins, SonarQube, Docker & Kubernetes

This project demonstrates a complete end-to-end CI/CD pipeline that automates building, testing, code quality analysis, containerization, and deployment of a Node.js application using modern DevOps tools.

Project Overview

The goal of this project is to simulate a real-world DevOps workflow where every code change is automatically:

Built and tested
Scanned for code quality
Packaged into a Docker container
Deployed to a Kubernetes cluster

The pipeline is fully automated using Jenkins and triggered via GitHub webhooks.

Tech Stack
1. CI/CD Tool: Jenkins
2. Code Repository: GitHub
3. Code Quality: SonarQube
4. Containerization: Docker
5. Orchestration: Kubernetes
6. Local Cluster: Minikube
7. Runtime: Node.js

CI/CD Pipeline Flow
Developer → GitHub → Jenkins Pipeline → SonarQube → Docker → Kubernetes (Minikube)

Pipeline Stages:
Code Checkout from GitHub, Install Dependencies, SonarQube Scan for code quality, Quality Gate Check (fails pipeline if issues found), Build Docker Image, Push Image to DockerHub, Deploy to Kubernetes (Minikube)
