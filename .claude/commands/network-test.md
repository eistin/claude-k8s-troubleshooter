# /network-test

Network connectivity testing and DNS resolution

## Usage
```
/network-test <target-service> [namespace] [from-pod]
```

## What it does
Tests network connectivity and DNS:
- DNS resolution from debug pod
- HTTP connectivity testing
- Network policy impact analysis
- Port accessibility verification
- Cross-namespace connectivity

## Commands executed
```bash
kubectl exec -n <namespace> -it <debug-pod> -- nslookup <target-service>.<namespace>.svc.cluster.local
kubectl exec -n <namespace> -it <debug-pod> -- wget -qO- --timeout=5 <target-service>.<namespace>.svc.cluster.local
kubectl exec -n <namespace> -it <debug-pod> -- curl -I --connect-timeout 5 <target-service>.<namespace>.svc.cluster.local
kubectl get networkpolicy -n <namespace>
```

## Use cases
- Service unreachable from pods
- DNS resolution issues
- Network policy blocking traffic
- Cross-service communication problems
- Timeout and connectivity testing