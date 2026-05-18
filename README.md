# health-check-app — Kubernetes Deployment Guide

A Flask-based health checker application deployed on Kubernetes.

---

## Prerequisites

- `kubectl` configured and connected to a running cluster
- Docker image `imransheikh007/health-check-app:v1.0.0` accessible from the cluster

---

## How to Run (Apply in Order)

Apply the manifests in this sequence — ConfigMap and Secret must exist before the Deployment starts.

### 1. Apply the ConfigMap
```bash
kubectl apply -f configmap.yaml
```

### 2. Apply the Secret
```bash
kubectl apply -f secret.yaml
```

### 3. Apply the Deployment
```bash
kubectl apply -f deployment.yaml
```

### 4. Apply the Service
```bash
kubectl apply -f service.yaml
```

### Apply All at Once (shortcut)
```bash
kubectl apply -f configmap.yaml -f secret.yaml -f deployment.yaml -f service.yaml
```

---

## How to Check (Verify in Order)

### 1. Check ConfigMap
```bash
kubectl get configmap health-check-app-config
kubectl describe configmap health-check-app-config
```

### 2. Check Secret
```bash
kubectl get secret health-check-app-secret
```

### 3. Check Deployment & Pods
```bash
kubectl get deployment health-check-app-deploy
kubectl get pods -l app=health-check-app-pod
```

Wait until the pod status shows `Running` and `READY` is `1/1`:
```
NAME                                    READY   STATUS    RESTARTS   AGE
health-check-app-deploy-xxxx-xxxx       1/1     Running   0          30s
```

### 4. Check Pod Logs
```bash
kubectl logs -l app=health-check-app-pod
```

### 5. Check Service
```bash
kubectl get service health-check-app-service
kubectl describe service health-check-app-service
```

### 6. Test the App (Port Forward)
Since the Service type is `ClusterIP`, use port-forward to access it locally:
```bash
kubectl port-forward service/health-check-app-service 8080:80
```
Then open: [http://localhost:8080/api/health](http://localhost:8080)

---

## Teardown

Remove all resources:
```bash
kubectl delete -f service.yaml -f deployment.yaml -f secret.yaml -f configmap.yaml
```
