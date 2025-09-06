# /events

Recent events analysis for troubleshooting

## Usage
```
/events [namespace] [time-window]
```

## What it does
Analyzes recent Kubernetes events:
- Events sorted by timestamp (most recent first)
- Filtered for Warning and Error events
- Event frequency analysis
- Related resource identification

## Commands executed
```bash
kubectl get events -n <namespace> --sort-by=.lastTimestamp
kubectl get events -n <namespace> --field-selector type=Warning --sort-by=.lastTimestamp
kubectl get events -n <namespace> --field-selector type=Error --sort-by=.lastTimestamp
```

## Use cases
- Understanding recent cluster activity
- Identifying recurring issues
- Timeline analysis for incidents
- Finding error patterns