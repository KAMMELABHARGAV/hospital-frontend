# Kubernetes Deployment Guide

This directory contains Kubernetes manifests for deploying the hospital-frontend application.

## Prerequisites

1. Docker installed and running
2. Kubernetes cluster running (minikube, kind, or cloud provider)
3. kubectl configured to connect to your cluster
4. Docker image built and available in your cluster

## Deployment Steps

### 1. Build Docker Image

First, build the Docker image:

```bash
cd hospital-frontend-main
docker build -t hospital-frontend:latest .
```

### 2. Load Image to Kubernetes (for local clusters)

If using minikube:
```bash
minikube image load hospital-frontend:latest
```

If using kind:
```bash
kind load docker-image hospital-frontend:latest
```

### 3. Deploy to Kubernetes

Deploy all resources:
```bash
kubectl apply -f k8s/
```

Or deploy individually:
```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
kubectl apply -f k8s/ingress.yaml  # Optional, only if you have ingress controller
```

### 4. Check Deployment Status

```bash
# Check pods
kubectl get pods -l app=hospital-frontend

# Check services
kubectl get svc hospital-frontend-service

# Check deployment
kubectl get deployment hospital-frontend

# View logs
kubectl logs -l app=hospital-frontend
```

### 5. Access the Application

**Using Port Forward (for testing):**
```bash
kubectl port-forward svc/hospital-frontend-service 8080:80
```
Then access at http://localhost:8080

**Using Ingress (if configured):**
- Ensure you have an ingress controller installed (e.g., NGINX Ingress Controller)
- Add the host to your `/etc/hosts` file: `127.0.0.1 hospital-frontend.local`
- Access at http://hospital-frontend.local

**Using NodePort (alternative):**
If you want to expose via NodePort, modify `service.yaml`:
```yaml
spec:
  type: NodePort
```

### 6. Update Deployment

After making changes:
```bash
# Rebuild image
docker build -t hospital-frontend:latest .

# Reload image to cluster (for local)
minikube image load hospital-frontend:latest  # or kind load docker-image

# Restart deployment
kubectl rollout restart deployment/hospital-frontend
```

### 7. Scale Deployment

```bash
kubectl scale deployment hospital-frontend --replicas=5
```

### 8. Delete Deployment

```bash
kubectl delete -f k8s/
```

## Configuration

- **Replicas**: Default is 3. Modify in `deployment.yaml`
- **Resources**: Adjust CPU/memory limits in `deployment.yaml`
- **Port**: Default is 80. Modify in both `deployment.yaml` and `service.yaml`

## Production Considerations

1. Use a container registry (Docker Hub, ECR, GCR, etc.) instead of loading images locally
2. Update `imagePullPolicy` to `Always` in production
3. Configure proper ingress with TLS/SSL certificates
4. Set up resource quotas and limits
5. Configure horizontal pod autoscaling
6. Set up monitoring and logging
7. Use ConfigMaps/Secrets for environment-specific configurations

