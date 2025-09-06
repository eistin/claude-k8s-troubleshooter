# /k8s-status

Quick overview of Kubernetes namespace status

## Usage
```
/k8s-status [namespace]
```

## What it does
Provides immediate status overview of:
- All pods with their status and restart counts
- Services and their endpoints
- PVCs and binding status
- Recent critical events (last 30 minutes)
- Resource quotas if present

## Commands executed
```bash
kubectl get pods,svc,ep,pvc -n <namespace> -o wide
kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -10
kubectl describe quota -n <namespace> 2>/dev/null || echo "No resource quotas"
```

## Use cases
- First look at a problematic namespace
- Quick health check during incidents
- Before starting detailed troubleshooting