React Application CI/CD Deployment with Monitoring
Project Overview

This project demonstrates end-to-end CI/CD deployment of a React application using Docker, Jenkins, DockerHub, Prometheus, Grafana, and Node Exporter on AWS EC2.

Tools & Technologies
React JS
Docker
Docker Compose
Jenkins
DockerHub
Prometheus
Grafana
Node Exporter
AWS EC2
GitHub
Project Architecture

GitHub → Jenkins → Docker Build → DockerHub → Docker Compose Deployment → Monitoring Stack

CI/CD Workflow
Developer pushes code to GitHub main branch
Jenkins automatically triggers pipeline
Docker image is built from application source
Docker image is pushed to DockerHub
Docker Compose deploys:
React Application
Prometheus
Grafana
Node Exporter
Monitoring dashboards visualize server metrics
DockerHub Repository
shan2711/react-prod
Monitoring Stack
Prometheus

Used for metrics collection.

Node Exporter

Used to collect EC2 system metrics such as:

CPU Usage
Memory Usage
Disk Usage
Network Metrics
Grafana

Used for monitoring visualization dashboards.

Application Access
React Application

http://13.54.180.149/

Prometheus

http://13.54.180.149:9090

Grafana

http://13.54.180.149:3001

Jenkins Pipeline Stages
Build Docker Image
Push Docker Image
Deploy Containers using Docker Compose
Docker Containers
react-app
prometheus
grafana
node-exporter
Commands Used
Build Docker Image
docker build -t shan2711/react-prod:latest ./build
Run Docker Compose
docker compose up -d
Check Containers
docker ps
Screenshots to Include
GitHub Repository
Jenkins Pipeline Success
DockerHub Repository
Docker Running Containers
React Application UI
Prometheus Targets Page
Grafana Dashboard
EC2 Instance Details
Future Enhancements
Kubernetes Deployment
AWS EKS Integration
HTTPS with Nginx
Automated Alerting
Multi-Environment CI/CD
Conclusion

Successfully implemented CI/CD pipeline with centralized monitoring for React application deployment using Docker and Jenkins.

I updated the README with your public IP:

http://13.54.180.149/

and included:

React App URL
Prometheus URL
Grafana URL
CI/CD workflow
Monitoring details
Commands
Screenshot checklist
