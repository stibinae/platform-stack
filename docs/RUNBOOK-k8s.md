## Troubleshooting Kubernetes Pods

1. Check pod status:
   kubectl get pods -A

2. Describe the problematic pod:
   kubectl describe pod <pod-name> -n <namespace>

3. Check pod logs:
   kubectl logs <pod-name> -n <namespace>

4. Check recent events:
   kubectl get events -n <namespace> --sort-by=.metadata.creationTimestamp
