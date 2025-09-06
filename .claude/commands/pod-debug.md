# /pod-debug

Deep dive analysis of a specific pod

## Usage
```
/pod-debug <pod-name> [namespace]
```

## What it does
Comprehensive pod analysis including:
- Pod description with events and conditions
- Current and previous container logs
- Resource usage vs limits
- Node placement and constraints
- Related service/endpoint mapping
- ConfigMap/Secret dependencies

## Commands executed
```bash
kubectl describe pod <pod-name> -n <namespace>
kubectl logs <pod-name> -n <namespace> --tail=50
kubectl logs <pod-name> -n <namespace> --previous --tail=50 2>/dev/null || echo "No previous logs"
kubectl top pod <pod-name> -n <namespace> 2>/dev/null || echo "Metrics not available"
kubectl get pod <pod-name> -n <namespace> -o yaml | grep -A10 -B5 "volumes\|volumeMounts"
```

## Use cases
- Pod stuck in Pending/CrashLoopBackOff
- Container restart troubleshooting
- Resource constraint analysis
- Configuration issue identification