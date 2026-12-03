# Scenario 3 - Kubernetes Microservices Platform

## Project Overview
Kubernetes microservices deployment with autoscaling,
Ingress TLS, Helm, Prometheus and Grafana.

## Application Services
- Frontend
- Product Service
- Order Service

## Kubernetes Features
- Deployments and ClusterIP Services
- NGINX Ingress Controller
- TLS configuration
- Horizontal Pod Autoscaler
- Helm deployment and management

## Monitoring
- Prometheus
- Grafana
- Kubernetes pod CPU and memory metrics

## Namespaces
- microservices
- monitoring

## HPA Configuration
- Minimum replicas: 2
- Maximum replicas: 5
- CPU target: 60%
- Memory target: 75%

## Verification
kubectl get nodes
kubectl get deployments,pods,services,hpa -n microservices
kubectl get ingress -n microservices
helm list -n microservices
kubectl get pods -n monitoring
