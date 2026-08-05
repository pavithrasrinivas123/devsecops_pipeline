# 🚀 DevSecOps CI/CD Pipeline for Spring Boot E-Commerce Application

A production-inspired DevSecOps project demonstrating an end-to-end CI/CD pipeline for deploying a Spring Boot application to Kubernetes using GitOps practices.

The project automates application build, testing, code quality analysis, security scanning, containerization, deployment, and monitoring.

---

# 📌 Project Overview

This project showcases a complete DevSecOps workflow using modern cloud-native tools.

Every code change pushed to GitHub automatically triggers:

✅ Maven Build

✅ Unit Tests

✅ SonarQube Code Analysis

✅ Trivy Vulnerability Scan

✅ Docker Image Build

✅ Docker Hub Push

✅ Kubernetes Deployment

✅ ArgoCD GitOps Synchronization

✅ Prometheus Monitoring

✅ Grafana Dashboard

---

# 🏗 Architecture

(Add architecture diagram here)

---

# 🛠 Tech Stack

| Category | Technologies |
|-----------|-------------|
| Language | Java 17 |
| Framework | Spring Boot |
| Build Tool | Maven |
| Database | H2 Database |
| Containerization | Docker |
| Container Registry | Docker Hub |
| CI | Jenkins |
| Code Quality | SonarQube |
| Security Scan | Trivy |
| Orchestration | Kubernetes (Minikube) |
| GitOps | ArgoCD |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Version Control | Git & GitHub |

---

# ✨ Features

- RESTful Product APIs
- Dockerized Spring Boot Application
- Jenkins CI/CD Pipeline
- Automated Docker Image Build
- Vulnerability Scanning using Trivy
- Code Quality Analysis using SonarQube
- Kubernetes Deployment
- GitOps with ArgoCD
- Metrics Collection using Prometheus
- Grafana Monitoring Dashboard
- Rolling Updates
- Production-style Deployment Workflow

---

# 📂 Project Structure

```
ecommerce/

│

├── src/

├── Dockerfile

├── Jenkinsfile

├── pom.xml

├── README.md

│

├── k8s/

│ ├── deployment.yaml

│ └── service.yaml

│

└── screenshots/

```

---

# 🔄 CI/CD Pipeline

Developer pushes code

↓

GitHub

↓

Jenkins Pipeline

↓

Maven Build

↓

Unit Testing

↓

SonarQube Scan

↓

Trivy Scan

↓

Docker Build

↓

Docker Push

↓

ArgoCD

↓

Kubernetes Deployment

↓

Prometheus Monitoring

↓

Grafana Dashboard

---

# ☸ Kubernetes Deployment

Deployment:

- 2 Replicas
- Rolling Updates
- Docker Image from Docker Hub

Service:

- NodePort Service
- Port 80 → 8080

---

# 📊 Monitoring

Prometheus collects:

- JVM Metrics
- HTTP Metrics
- CPU Usage
- Memory Usage

Grafana visualizes:

- Request Rate
- CPU
- Memory
- JVM Heap
- Response Time

---

# 📷 Screenshots

Add screenshots of:

- Jenkins Pipeline
- SonarQube Dashboard
- Trivy Scan
- Docker Hub Repository
- Kubernetes Pods
- ArgoCD Dashboard
- Prometheus
- Grafana
- Application API

---

# 🚀 Running Locally

Clone repository

```
git clone https://github.com/USERNAME/ecommerce.git
```

Build

```
mvn clean package
```

Run

```
java -jar target/ecommerce.jar
```

Docker

```
docker build -t ecommerce .
docker run -p 8080:8080 ecommerce
```

Deploy

```
kubectl apply -f k8s/
```

---

# 📈 Pipeline Stages

✔ Checkout

✔ Build

✔ Unit Test

✔ SonarQube Analysis

✔ Trivy Scan

✔ Docker Build

✔ Docker Push

✔ Kubernetes Deployment

✔ Monitoring

---

# 🔮 Future Enhancements

- MySQL Database
- Helm Charts
- AWS EKS Deployment
- Terraform Infrastructure
- Horizontal Pod Autoscaler
- GitHub Actions Support
- Redis Cache
- JWT Authentication

---

# 👩‍💻 Author

**Pavithra S**

GitHub: https://github.com/pavithrasrinivas123

LinkedIn: (Your LinkedIn)
