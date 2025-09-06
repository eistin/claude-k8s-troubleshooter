# Claude K8s Troubleshooting Commands

Quick-access commands for Kubernetes troubleshooting without detailed prompts.

## Available Commands

| Command | Purpose | Usage |
|---------|---------|--------|
| `/k8s-status` | Quick namespace overview | `/k8s-status [namespace]` |
| `/pod-debug` | Deep pod analysis | `/pod-debug <pod-name> [namespace]` |
| `/svc-check` | Service connectivity analysis | `/svc-check <service-name> [namespace]` |
| `/events` | Recent events analysis | `/events [namespace]` |
| `/network-test` | Network connectivity testing | `/network-test <target> [namespace]` |
| `/resources` | Resource usage analysis | `/resources [namespace]` |
| `/full-diag` | Complete diagnostic analysis | `/full-diag <namespace>` |

## Usage Workflow

### Quick Triage
1. Start with `/k8s-status` for namespace overview
2. Check `/events` for recent issues
3. Use targeted commands based on findings

### Pod Issues
1. `/pod-debug <pod-name>` for detailed analysis
2. `/resources` if resource-related
3. `/network-test` if connectivity issues

### Service Issues
1. `/svc-check <service-name>` for endpoint analysis
2. `/network-test <service>` for connectivity
3. `/events` for related warnings

### Complex Issues
1. `/full-diag <namespace>` for comprehensive analysis
2. Combine with targeted commands as needed

## Requirements

- Kubectl configured with appropriate cluster access
- Read-only permissions sufficient for all commands
- Debug pod available for network testing (busybox recommended)

## Safety

All commands use read-only operations and are safe for production environments.