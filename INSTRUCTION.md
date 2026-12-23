# ToDo App Kubernetes Deployment with Services

## Prerequisites
- Kubernetes cluster (Kind, minikube, Docker Desktop, etc.)
- `kubectl` configured

## Apply Manifests

```bash
kubectl apply -f .infrastructure/namespace.yml
kubectl apply -f .infrastructure/busybox.yml
kubectl apply -f .infrastructure/todoapp-pod-1.yml
kubectl apply -f .infrastructure/todoapp-pod-2.yml
kubectl apply -f .infrastructure/todoapp-clusterip-service.yml
kubectl apply -f .infrastructure/todoapp-nodeport-service.yml
