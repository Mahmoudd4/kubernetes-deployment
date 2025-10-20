# Kubernetes Production Deployment

![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

## 📋 Overview

Production-ready Kubernetes deployment manifests demonstrating best practices for containerized applications. Includes deployment, service, ConfigMaps, horizontal pod autoscaling, resource quotas, and health checks.

## ✨ Features

- 🚀 **Multi-replica deployment** (3 replicas)
- 🔄 **Rolling updates** with zero downtime
- 📊 **Horizontal Pod Autoscaling** (3-10 pods)
- ❤️ **Liveness & Readiness probes**
- 📦 **Resource requests & limits**
- 🌐 **LoadBalancer service**
- ⚙️ **ConfigMap** for configuration
- 🎯 **Namespace isolation**
- 📏 **Resource quotas & limits**

## 🏗️ Architecture

```
                    Internet
                        │
                        ▼
                 LoadBalancer Service
                        │
           ┌────────────┼────────────┐
           ▼            ▼            ▼
         Pod 1        Pod 2        Pod 3
       (Nginx)      (Nginx)      (Nginx)
```

## 📁 Project Structure

```
kubernetes-deployment/
├── namespace.yaml      # Namespace with quotas
├── configmap.yaml      # Nginx config & HTML content
├── deployment.yaml     # Main deployment
├── service.yaml        # LoadBalancer service
├── hpa.yaml           # Horizontal Pod Autoscaler
├── .gitignore         # Git ignore file
├── LICENSE            # MIT License
└── README.md          # This file
```

## 🚀 Quick Start

### Prerequisites

- Kubernetes cluster (minikube, kind, or cloud provider)
- kubectl installed and configured
- Metrics Server installed (for HPA)

### Deploy the Application

```bash
# Clone the repository
git clone https://github.com/Mahmoudd4/kubernetes-deployment.git
cd kubernetes-deployment

# Create namespace and resource quotas
kubectl apply -f namespace.yaml

# Create ConfigMaps
kubectl apply -f configmap.yaml

# Deploy the application
kubectl apply -f deployment.yaml

# Create the service
kubectl apply -f service.yaml

# Enable autoscaling
kubectl apply -f hpa.yaml
```

### Quick Deploy (All at once)

```bash
kubectl apply -f .
```

## 🔍 Verify Deployment

### Check all resources

```bash
kubectl get all -n production
```

### Check pods

```bash
kubectl get pods -n production
```

### Check service

```bash
kubectl get svc -n production
```

### Check HPA status

```bash
kubectl get hpa -n production
```

### View logs

```bash
kubectl logs -f deployment/nginx-deployment -n production
```

## 🌐 Access the Application

### For cloud providers (AWS, GCP, Azure)

```bash
# Get the LoadBalancer external IP
kubectl get svc nginx-service -n production

# Access via browser
# http://<EXTERNAL-IP>
```

### For Minikube

```bash
minikube service nginx-service -n production
```

### For port forwarding (local testing)

```bash
kubectl port-forward svc/nginx-service 8080:80 -n production

# Access at http://localhost:8080
```

## 📊 Monitoring

### Watch pods scaling

```bash
kubectl get hpa nginx-hpa -n production --watch
```

### Describe HPA

```bash
kubectl describe hpa nginx-hpa -n production
```

### Check resource usage

```bash
kubectl top pods -n production
kubectl top nodes
```

## 🧪 Testing

### Test health endpoint

```bash
# Get a pod name
POD=$(kubectl get pod -n production -l app=nginx -o jsonpath="{.items[0].metadata.name}")

# Test health check
kubectl exec -n production $POD -- curl localhost/health
```

### Test scaling

```bash
# Generate load (requires hey or similar tool)
hey -z 60s -c 50 http://<SERVICE-IP>

# Watch pods scale up
kubectl get hpa -n production --watch
```

## 🔄 Updates

### Rolling update (change image)

```bash
kubectl set image deployment/nginx-deployment \
  nginx=nginx:1.26-alpine \
  -n production

# Watch rollout
kubectl rollout status deployment/nginx-deployment -n production
```

### Rollback deployment

```bash
kubectl rollout undo deployment/nginx-deployment -n production
```

### Check rollout history

```bash
kubectl rollout history deployment/nginx-deployment -n production
```

## ⚙️ Configuration

### Deployment Settings

| Setting | Value | Description |
|---------|-------|-------------|
| Replicas | 3 | Initial pod count |
| CPU Request | 100m | Minimum CPU |
| CPU Limit | 250m | Maximum CPU |
| Memory Request | 64Mi | Minimum memory |
| Memory Limit | 128Mi | Maximum memory |

### HPA Settings

| Setting | Value | Description |
|---------|-------|-------------|
| Min Replicas | 3 | Minimum pods |
| Max Replicas | 10 | Maximum pods |
| CPU Target | 70% | Scale at 70% CPU |
| Memory Target | 80% | Scale at 80% memory |

### Resource Quota (Namespace)

| Resource | Limit | Description |
|----------|-------|-------------|
| CPU Requests | 4 | Total CPU requests |
| CPU Limits | 8 | Total CPU limits |
| Memory Requests | 8Gi | Total memory requests |
| Memory Limits | 16Gi | Total memory limits |
| Pods | 50 | Maximum pods |

## 🔒 Security Features

✅ **Resource limits** prevent resource exhaustion
✅ **Namespace isolation** separates environments
✅ **Resource quotas** control resource usage
✅ **Health checks** ensure pod health
✅ **Non-privileged containers** by default
✅ **Read-only root filesystem** (can be enabled)

## 📈 Best Practices Implemented

✅ **Rolling updates** for zero downtime
✅ **Multiple replicas** for high availability
✅ **Liveness probes** to restart unhealthy pods
✅ **Readiness probes** to control traffic
✅ **Resource requests & limits** for stability
✅ **Horizontal autoscaling** for elasticity
✅ **ConfigMaps** for configuration management
✅ **Proper labels** for organization
✅ **Namespace isolation** for environment separation

## 🧹 Cleanup

### Delete all resources

```bash
kubectl delete -f .
```

### Delete namespace (removes everything)

```bash
kubectl delete namespace production
```

## 📚 Kubernetes Concepts Demonstrated

- **Deployments**: Manage replica sets and pods
- **Services**: Expose applications
- **ConfigMaps**: Externalize configuration
- **HPA**: Automatic scaling based on metrics
- **Namespaces**: Logical resource isolation
- **Resource Quotas**: Limit resource consumption
- **Limit Ranges**: Set default resource values
- **Probes**: Health and readiness checks

## 🎓 Learning Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/)
- [Kubectl Cheat Sheet](https://kubernetes.io/docs/reference/kubectl/cheatsheet/)
- [Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)

## 🤝 Contributing

Contributions welcome! Please submit a pull request.

## 📄 License

MIT License - see LICENSE file for details.

## 👤 Author

**Mahmoud Hossam**
- LinkedIn: [linkedin.com/in/mah-hossam](https://linkedin.com/in/mah-hossam/)
- GitHub: [@Mahmoudd4](https://github.com/Mahmoudd4)
- Email: Mahmoudhossam1101@gmail.com

## 🙏 Acknowledgments

- Kubernetes Community
- Cloud Native Computing Foundation (CNCF)
- DevOps Community

---

⭐ **If you find this helpful, please star the repository!**

🚀 **Production-ready Kubernetes deployment example for your portfolio!**
