# docker-kubernetes-demo

A simple demonstration of containerisation using Docker 
and orchestration using Kubernetes.

## Tools Used
- Docker
- Kubernetes
- Ubuntu base image

## What This Project Does
- Builds a Docker container from a custom Dockerfile
- Deploys the containerised app to a Kubernetes cluster
- Exposes the app internally using a Kubernetes Service

## How to Run

### Docker
```bash
docker build -t demo-app .
docker run demo-app
```

### Kubernetes
```bash
kubectl apply -f kubernetes/deployment.yaml
kubectl get pods
kubectl get services
```
