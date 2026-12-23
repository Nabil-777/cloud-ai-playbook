# 05 - Kubernetes (CKA) & Monitoring Cheat-Sheet

## Fast kubectl Aliases (Essential for CKA)
```bash
alias k=kubectl
export do="--dry-run=client -o yaml"
export now="--force --grace-period 0"
```

## Core Commands
```bash
k get pods,svc,deploy,ing -A
k describe pod <pod-name>
k logs -f <pod-name> -c <container>
k exec -it <pod-name> -- sh
k rollout status deploy/<name>
k rollout undo deploy/<name>
```

## Helm & Monitoring (Prometheus / Grafana)
- *(Add Helm chart notes, HPA autoscaling, RBAC, and PromQL queries here)*
