# 🚀 Project Workflow

## Step 1 - Clone the Repository

```bash
git clone https://github.com/pavithrasrinivas123/ecommerce.git
cd ecommerce
```

---

## Step 2 - Build the Application

```bash
mvn clean package
```

---

## Step 3 - Run Locally

```bash
java -jar target/ecommerce.jar
```

Visit:

```
http://localhost:8080/products
```

---

## Step 4 - Build Docker Image

```bash
docker build -t palluu123/ecommerce-app:1.0 .
```

---

## Step 5 - Push Image

```bash
docker login
docker push palluu123/ecommerce-app:1.0
```

---

## Step 6 - Start Minikube

```bash
minikube start --driver=docker
```

Verify:

```bash
kubectl get nodes
```

---

## Step 7 - Deploy Application

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Verify:

```bash
kubectl get deployments
kubectl get pods
kubectl get svc
```

Open:

```bash
minikube service ecommerce-service --url
```

---

## Step 8 - Configure Jenkins

- Install required plugins
- Create Pipeline Job
- Connect GitHub Repository
- Configure SonarQube Token
- Configure Docker Hub Credentials

Run Build.

---

## Step 9 - SonarQube

Start SonarQube

```bash
docker start sonarqube
```

Open:

```
http://localhost:9000
```

---

## Step 10 - Trivy

```bash
trivy image palluu123/ecommerce-app:1.0
```

---

## Step 11 - Install ArgoCD

```bash
kubectl create namespace argocd
```

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Port Forward

```bash
kubectl port-forward svc/argocd-server -n argocd 8081:443
```

Open

```
https://localhost:8081
```

---

## Step 12 - Install Prometheus

```bash
helm install prometheus prometheus-community/prometheus -n monitoring --create-namespace
```

---

## Step 13 - Install Grafana

```bash
helm install grafana grafana/grafana -n monitoring
```

Open:

```
http://localhost:3000
```

---

## Step 14 - Verify Everything

✔ Jenkins

✔ SonarQube

✔ Docker Hub

✔ Kubernetes

✔ ArgoCD

✔ Prometheus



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
