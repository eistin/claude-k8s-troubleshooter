# /resources

Resource usage and constraints analysis

## Usage
```
/resources [namespace]
```

## What it does
Analyzes resource consumption and limits:
- Pod resource usage vs requests/limits
- Node capacity and availability
- Resource quotas and limit ranges
- PVC storage usage and capacity
- Resource pressure indicators

## Commands executed
```bash
kubectl top pods -n <namespace>
kubectl top nodes
kubectl describe quota -n <namespace>
kubectl describe limitrange -n <namespace>
kubectl get pvc -n <namespace> -o custom-columns="NAME:.metadata.name,STATUS:.status.phase,CAPACITY:.status.capacity.storage,ACCESS:.status.accessModes"
kubectl describe nodes | grep -A5 -B5 "Resource\|Pressure"
```

## Use cases
- Pod eviction troubleshooting
- Out of memory/CPU issues
- Storage capacity planning
- Resource quota violations
- Node resource exhaustion