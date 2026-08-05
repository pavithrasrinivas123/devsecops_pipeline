# 🚀 DevSecOps CI/CD Pipeline for Spring Boot E-Commerce Application

## 📌 Project Overview

## 🏗️ Architecture Diagram

## 🛠️ Tech Stack

## 📁 Project Structure

## ✨ Features

## 📋 Prerequisites

- Java 17
- Maven
- Docker Desktop
- Minikube
- kubectl
- Helm
- Git
- Jenkins
- SonarQube
- Trivy

---

# 🚀 Complete Setup Guide

## Step 1 - Clone Repository

```bash
git clone https://github.com/pavithrasrinivas123/devsecops_pipeline.git
cd devsecops_pipeline
```

## Step 2 - Build Application

```bash
mvn clean package
If the above didn't work use below one
.\mvnw.cmd clean package -DskipTests 
```

## Step 3 - Run Locally

```bash
java -jar target/ecommerce.jar
```

## Step 4 - Build Docker Image

```bash
docker build -t username/ecommerce-app:1.0 .
```

## Step 5 - Push Docker Image

```bash
docker login
docker push username/ecommerce-app:1.0
```

## Step 6 - Start Minikube

```bash
minikube start --driver=docker
```

## Step 7 - Deploy to Kubernetes

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Verify

```bash
kubectl get deployments
kubectl get pods
kubectl get svc
```

Open application

```bash
minikube service ecommerce-service --url
```

## Step 8 - Configure Jenkins

- Install Suggested Plugins
- Configure Maven
- Configure Docker
- Configure DockerHub Credentials
- Configure SonarQube Token
- Create Pipeline Job
- Add Jenkinsfile
- Run Pipeline

## Step 9 - SonarQube

```bash
docker start sonarqube
```

Open

```
http://localhost:9000
```

## Step 10 - Trivy Scan

```bash
trivy image username/ecommerce-app:1.0
```

## Step 11 - Install ArgoCD

```bash
kubectl create namespace argocd
```

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Get Password

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}"
```

PowerShell Decode

```powershell
[System.Text.Encoding]::UTF8.GetString(
[System.Convert]::FromBase64String(
(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}")
))
```

Port Forward

```bash
kubectl port-forward svc/argocd-server 8081:443 -n argocd
```

Open

```
https://localhost:8081
```

Username

```
admin
```

## Step 12 - Install Prometheus

```bash
helm install prometheus prometheus-community/prometheus -n monitoring --create-namespace
```

Open

```bash
kubectl port-forward svc/prometheus-server 9090:80 -n monitoring
```

```
http://localhost:9090
```

## Step 13 - Install Grafana

```bash
helm install grafana grafana/grafana -n monitoring
```

Get Password

```powershell
[System.Text.Encoding]::UTF8.GetString(
[System.Convert]::FromBase64String(
(kubectl get secret grafana -n monitoring -o jsonpath="{.data.admin-password}")
))
```

Open

```bash
kubectl port-forward svc/grafana 3000:80 -n monitoring
```

```
http://localhost:3000
```

Username

```
admin
```

---

# 📋 Daily Startup Commands

```bash
# Start Docker Desktop

minikube start

kubectl get nodes

kubectl get pods

kubectl get svc

minikube service ecommerce-service --url

kubectl port-forward svc/prometheus-server 9090:80 -n monitoring

kubectl port-forward svc/grafana 3000:80 -n monitoring

kubectl port-forward svc/argocd-server 8081:443 -n argocd
```

---

# 🌐 Service URLs

| Service | URL |
|---------|-----|
| Spring Boot | `minikube service ecommerce-service --url` |
| Jenkins | http://localhost:8080 |
| SonarQube | http://localhost:9000 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| ArgoCD | https://localhost:8081 |

---

# 🔧 Troubleshooting

- Docker Desktop not running
- Minikube not starting
- CrashLoopBackOff
- ImagePullBackOff
- H2 Driver Missing
- Port 8080 Already in Use
- Jenkins Pipeline Failed
- SonarQube Connection Error
- Trivy Scan Failed
- ArgoCD Sync Failed
- Prometheus Not Accessible
- Grafana Login Failed

---

# 📸 Screenshots

- Jenkins Pipeline Success
- SonarQube Analysis
- Docker Hub Image
- Kubernetes Pods
- ArgoCD Synced Application
- Prometheus Targets
- Grafana Dashboard
- Application API Response

---

# 👨‍💻 Author

Pavithra Srinivas


# 📋 Daily Commands

## Start Docker Desktop

Start Docker Desktop before running any commands.

---

## Start Minikube

```bash
minikube start
```

---

## Check Cluster

```bash
kubectl get nodes
kubectl get pods
kubectl get svc
```

---

## Open Application

```bash
minikube service ecommerce-service --url
```

---

## Open Grafana

```bash
kubectl port-forward svc/grafana 3000:80 -n monitoring
```

---

## Open ArgoCD

```bash
kubectl port-forward svc/argocd-server 8081:443 -n argocd
```

---

## Stop Minikube

```bash
minikube stop
```

✔ Grafana
