# Kubernetes Nginx Deployment Project

## Project Overview

This project demonstrates deployment of an Nginx application on Kubernetes using Docker Desktop Kubernetes cluster.

The goal of this project was to understand Kubernetes core concepts such as Pods, Deployments, Services, scaling, and self-healing.

---

## Technologies Used

* Kubernetes
* Docker Desktop
* Nginx
* YAML
* Kubectl
* VS Code
* Git Bash

---

## Project Architecture

Browser → Kubernetes Service → Deployment → Pods → Nginx Container

---

## Features

* Kubernetes Deployment
* Replica management
* NodePort Service exposure
* Pod scaling
* Self-healing
* Port forwarding
* Kubernetes troubleshooting

---

## Kubernetes Resources Used

### Deployment

The deployment.yaml file was used to create and manage multiple replicas of Nginx pods.

### Service

The service.yaml file was used to expose the application externally using NodePort service type.

---

## Commands Used

### Deploy Application

```bash id="kng5"
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

### Verify Pods

```bash id="kng6"
kubectl get pods
```

### Verify Service

```bash id="kng7"
kubectl get service
```

### Scale Deployment

```bash id="kng8"
kubectl scale deployment nginx-deployment --replicas=4
```

### Delete Pod

```bash id="kng9"
kubectl delete pod <pod-name>
```

### Watch Self-Healing

```bash id="kng10"
kubectl get pods -w
```

### Delete Resources

```bash id="kng11"
kubectl delete -f deployment.yaml -f service.yaml
```

---

## Learning Outcome

This project helped me gain practical understanding of Kubernetes architecture, container orchestration, deployments, services, scaling, networking, and troubleshooting.
