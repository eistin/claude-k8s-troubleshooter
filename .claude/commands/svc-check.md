# /svc-check

Service connectivity and endpoint analysis

## Usage
```
/svc-check <service-name> [namespace]
```

## What it does
Analyzes service connectivity issues:
- Service configuration and selectors
- Endpoint status and pod matching
- Port mapping verification
- Label selector vs pod label comparison
- Network connectivity test from debug pod

## Commands executed
```bash
kubectl describe svc <service-name> -n <namespace>
kubectl describe ep <service-name> -n <namespace>
kubectl get svc <service-name> -n <namespace> -o yaml | grep -A5 selector
kubectl get pods -n <namespace> --show-labels
kubectl exec -n <namespace> -it <debug-pod> -- nslookup <service-name>.<namespace>.svc.cluster.local 2>/dev/null || echo "Debug pod not available"
```

## Use cases
- Service has no endpoints
- Cannot reach service from pods
- Service selector mismatch issues
- Port configuration problems
- DNS resolution failures