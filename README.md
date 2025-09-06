# Claude K8s Troubleshooter

A specialized Claude Code configuration for Kubernetes troubleshooting in production environments. This repository provides Claude with expert-level Kubernetes diagnostic capabilities through pre-configured commands and workflows.

## Overview

Claude K8s Troubleshooter transforms Claude Code into a dedicated Kubernetes troubleshooting analyst that can:

- 🔍 **Diagnose** complex Kubernetes issues using structured workflows
- 📊 **Analyze** pod, service, and network connectivity problems  
- 🛡️ **Safe for production** - uses only read-only kubectl commands
- ⚡ **Quick access** - slash commands for common troubleshooting scenarios
- 📋 **Comprehensive reporting** - structured analysis with actionable recommendations

## Key Features

### Production-Safe Operations
- **Read-only commands only** - No `kubectl apply`, `delete`, or `edit` operations
- **Non-intrusive diagnostics** - Safe to run in live production environments
- **Comprehensive analysis** without state changes

### Expert Troubleshooting Workflows
- **Structured diagnostic phases** from initial assessment to solution
- **Root cause analysis** with step-by-step investigation
- **Prevention recommendations** to avoid recurring issues

### Quick-Access Commands
Pre-configured slash commands for immediate troubleshooting:

| Command | Purpose | Usage Example |
|---------|---------|---------------|
| `/k8s-status` | Namespace overview | `/k8s-status production` |
| `/pod-debug` | Deep pod analysis | `/pod-debug web-app-123 production` |
| `/svc-check` | Service connectivity | `/svc-check api-service production` |
| `/events` | Recent events analysis | `/events production` |
| `/network-test` | Network connectivity testing | `/network-test api-service production` |
| `/resources` | Resource usage analysis | `/resources production` |
| `/full-diag` | Complete diagnostic analysis | `/full-diag production` |

## How It Works

### 1. Configuration-Driven Analysis
The `CLAUDE.md` file contains comprehensive Kubernetes troubleshooting knowledge including:
- **Diagnostic command reference** - Categorized kubectl commands for different issue types
- **Troubleshooting workflows** - Structured 4-phase investigation process
- **Response templates** - Consistent reporting format for analysis results

### 2. Slash Commands
The `.claude/commands/` directory contains pre-configured commands that provide:
- **Immediate execution** of common diagnostic scenarios
- **Structured output** with consistent formatting
- **Quick triage** capabilities for rapid issue identification

### 3. Expert System Approach
Claude leverages the configuration to provide:
- **Contextual analysis** based on Kubernetes best practices
- **Pattern recognition** for common failure scenarios  
- **Actionable recommendations** with verification steps

## Getting Started

### Prerequisites
- **kubectl** configured with cluster access
- **Read-only permissions** to target Kubernetes clusters
- **Claude Code** with this repository cloned locally

### Basic Usage

1. **Quick namespace overview:**
   ```
   /k8s-status my-namespace
   ```

2. **Investigate a failing pod:**
   ```
   /pod-debug failing-pod-name my-namespace
   ```

3. **Check service connectivity:**
   ```
   /svc-check my-service my-namespace
   ```

4. **Comprehensive analysis:**
   ```
   /full-diag my-namespace
   ```

### Typical Troubleshooting Workflow

#### Phase 1: Initial Triage
```bash
/k8s-status production          # Get namespace overview
/events production              # Check recent events
```

#### Phase 2: Targeted Analysis
```bash
/pod-debug failing-pod production     # Analyze specific pod
/svc-check api-service production     # Check service issues
```

#### Phase 3: Deep Investigation
```bash
/resources production           # Check resource constraints
/network-test api-service production  # Test connectivity
```

#### Phase 4: Comprehensive Analysis
```bash
/full-diag production          # Complete diagnostic report
```

## Repository Structure

```
claude-k8s-troubleshooter/
├── README.md                  # This file
├── CLAUDE.md                 # Core troubleshooting configuration
└── .claude/
    └── commands/             # Slash command definitions
        ├── README.md         # Command usage guide
        ├── k8s-status.md    # Namespace overview
        ├── pod-debug.md     # Pod analysis
        ├── svc-check.md     # Service diagnostics
        ├── events.md        # Events analysis
        ├── network-test.md  # Network testing
        ├── resources.md     # Resource analysis
        └── full-diag.md     # Complete diagnostics
```

## Troubleshooting Capabilities

### Pod Issues
- **Startup problems** - Pending, ImagePullBackOff, CrashLoopBackOff
- **Resource constraints** - Memory/CPU limits, node capacity
- **Configuration issues** - ConfigMaps, Secrets, volumes
- **Security contexts** - Service accounts, permissions

### Service & Networking  
- **Service connectivity** - Label selectors, endpoints
- **DNS resolution** - Service discovery issues
- **Network policies** - Traffic restrictions
- **Load balancing** - Service routing problems

### Resource Management
- **Resource quotas** - Namespace limits and usage
- **Storage issues** - PVC binding, storage classes
- **Node problems** - Capacity, taints, scheduling
- **Performance** - Resource utilization patterns

## Example Output

When you run `/pod-debug web-app-123 production`, you'll get structured analysis like:

```
## ISSUE SUMMARY
Pod web-app-123 in CrashLoopBackOff state with 5 restarts in last 10 minutes

## DIAGNOSTIC FINDINGS
### Pod Status  
- Exit code: 1, restart count: 5
- Last restart: 2 minutes ago
- Memory usage: 240Mi/256Mi (94% of limit)

### Service Connectivity
- Service labels match pod labels correctly
- Endpoints show pod IP in ready state

### Resource Status
- ConfigMap 'app-config' mounted successfully  
- Secret 'db-credentials' present and valid

### Events Analysis
- OOMKilled events indicate memory exhaustion
- No scheduling or image pull issues

## ROOT CAUSE
Application memory limit (256Mi) insufficient for workload requirements

## RECOMMENDED SOLUTION
### Immediate Fix
1. Increase memory limit to 512Mi
2. Add memory request of 384Mi for better scheduling

### Verification Commands
kubectl top pod web-app-123 -n production
kubectl describe pod web-app-123 -n production | grep -A5 "Limits\|Requests"

## PREVENTION  
- Implement memory usage monitoring and alerting
- Consider horizontal pod autoscaling based on memory metrics
```

## Safety & Best Practices

### Production Safety
- **Read-only operations only** - No cluster state modifications
- **Non-intrusive diagnostics** - Safe for live environments  
- **Comprehensive logging** - All commands are documented

### Security Considerations
- **RBAC compliance** - Works with read-only cluster permissions
- **No credential exposure** - Commands avoid displaying sensitive data
- **Audit trail friendly** - All operations are kubectl standard commands

## Contributing

This repository provides a foundation for Kubernetes troubleshooting. To extend or customize:

1. **Add new commands** in `.claude/commands/` following existing patterns
2. **Extend workflows** in `CLAUDE.md` with additional diagnostic procedures  
3. **Enhance analysis** by adding new troubleshooting scenarios

## License

This configuration is provided as-is for Kubernetes troubleshooting scenarios. Modify and adapt as needed for your environments.