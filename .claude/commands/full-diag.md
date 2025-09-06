# /full-diag

Complete namespace diagnostic analysis

## Usage
```
/full-diag <namespace>
```

## What it does
Comprehensive troubleshooting analysis combining all diagnostic tools:
- Complete resource inventory
- All pod detailed analysis
- Service connectivity matrix
- Recent events timeline
- Resource usage patterns
- Storage and configuration status
- Network policy impact

If no namespace is provided, shows available namespaces to choose from.

## Commands executed
```bash
# If namespace not provided:
kubectl get namespaces

# If namespace provided:
kubectl get all -n <namespace> -o wide
kubectl describe pods -n <namespace>
kubectl get events -n <namespace> --sort-by=.lastTimestamp | tail -20
kubectl get pvc,cm,secrets -n <namespace>
kubectl get networkpolicy -n <namespace>
kubectl top pods -n <namespace>
```

## Use cases
- Major incident investigation
- Pre-deployment environment validation
- Complete health assessment
- Root cause analysis for complex issues
- Documentation for support escalation

## Note
This command generates extensive output. Use for thorough investigation when other targeted commands don't reveal the issue.