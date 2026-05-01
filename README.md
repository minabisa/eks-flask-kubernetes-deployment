# 🚀 DevOps Project 3: Kubernetes Deployment on AWS EKS (Docker + Flask)

---

## 📌 Overview

This project demonstrates deploying a containerized application to a production-grade Kubernetes cluster using Amazon EKS.

The workflow includes building a Docker image, pushing it to DockerHub, and deploying it to Kubernetes using Deployment and Service resources. The application is exposed externally using an AWS LoadBalancer.

---

## 🛠️ Tools & Technologies

* AWS EKS (Elastic Kubernetes Service)
* Kubernetes (kubectl)
* Docker & DockerHub
* Python Flask
* AWS CLI
* eksctl

---

## 🧠 Architecture

This project follows a modern cloud-native deployment architecture:

```text
Developer → Docker Build → DockerHub → EKS Cluster → Kubernetes Deployment → LoadBalancer → Public Access
```

---

## 📂 Project Structure

```text
eks-flask-kubernetes-deployment/
│
├── app/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
│
├── k8s/
│   ├── deployment.yaml
│   └── service.yaml
│
├── images/
│   ├── dockerhub.png
│   ├── eks-cluster.png
│   ├── nodes.png
│   ├── pods.png
│   ├── service.png
│   └── app-browser.png
│
└── README.md
```

---

## ⚙️ Deployment Steps

### 1️⃣ Build & Push Docker Image

```bash
cd app
docker buildx build \
  --platform linux/amd64 \
  -t minabisa90/ks-flask-app:latest \
  --push .
```

---

### 2️⃣ Create EKS Cluster

```bash
eksctl create cluster \
  --name devops-eks-cluster \
  --region us-east-1 \
  --nodegroup-name devops-nodes \
  --node-type t3.small \
  --nodes 2 \
  --managed
```

---

### 3️⃣ Configure kubectl

```bash
aws eks update-kubeconfig \
  --region us-east-1 \
  --name devops-eks-cluster
```

---

### 4️⃣ Verify Cluster

```bash
kubectl get nodes
```

---

### 5️⃣ Deploy Application

```bash
kubectl apply -f k8s/
```

---

### 6️⃣ Verify Deployment

```bash
kubectl get pods
kubectl get svc
```

---

### 7️⃣ Access Application

```text
http://<EXTERNAL-IP>
```

---

## 📸 Project Screenshots

### 🐳 Docker Image on DockerHub

![DockerHub Image](images/dockerhub.png)

---

### ☁️ EKS Cluster Created

![EKS Cluster](images/eks-cluster.png)

---

### ⚙️ Kubernetes Nodes Ready

![Nodes](images/nodes.png)

---

### 📦 Pods Running Successfully

![Pods](images/pods.png)

---

### 🌐 LoadBalancer Service

![Service](images/service.png)

---

### 🚀 Application Running on AWS

![Application](images/app-browser.png)

---

## 🔐 Security & Best Practices

* Docker image built for `linux/amd64` (EKS compatible)
* No credentials stored in repository
* AWS authentication handled via AWS CLI
* Kubernetes manifests separated for clean structure

---

## 🧪 Useful Commands

### Get Pods

```bash
kubectl get pods
```

### Describe Pod

```bash
kubectl describe pod <pod-name>
```

### Get Services

```bash
kubectl get svc
```

### Delete Kubernetes Resources

```bash
kubectl delete -f k8s/
```

### Delete EKS Cluster (Important to avoid charges)

```bash
eksctl delete cluster \
  --name devops-eks-cluster \
  --region us-east-1
```

---

## 🎯 Key Learnings

* Deploying applications on Kubernetes using AWS EKS
* Managing containerized workloads in Kubernetes
* Building and pushing multi-platform Docker images
* Exposing services using LoadBalancer
* Understanding real-world DevOps workflows

---

## 🚀 Future Improvements

* Use Helm for application deployment
* Add NGINX Ingress Controller
* Integrate CI/CD (GitHub Actions / Jenkins)
* Add monitoring (Prometheus & Grafana)

---

## 👨‍💻 Author

**Mina Bisa**

* GitHub: https://github.com/minabisa
* LinkedIn: https://linkedin.com/in/mina-bisa

---

## ⭐ Support

If you like this project, consider giving it a ⭐ on GitHub!

