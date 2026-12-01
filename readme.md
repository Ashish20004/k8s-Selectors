# Kubernetes Pod Scheduling: Selectors, Affinity & Tolerations

This repo is my set of working YAML examples for controlling **where pods run** in a Kubernetes cluster.

Out of the box, Kubernetes puts a pod on whichever node has enough free resources. That's fine for simple setups, but in real clusters you often want more control. Maybe a pod needs an SSD node, two services should sit together, or replicas should be spread across nodes. These examples cover how to do that:

- **Node Selector:** pick nodes by label
- **Node Affinity:** flexible node rules, with hard and soft preferences
- **Pod Affinity:** run pods close to other pods
- **Pod Anti-Affinity:** keep pods apart
- **Taints and Tolerations:** reserve nodes for specific workloads

## What's Inside

| File | What it does |
|---|---|
| `nodeSelector.yaml` | Runs a pod only on nodes with a specific label |
| `nodeAffinity.yaml` | Node affinity with required and preferred rules |
| `podAffinity.yaml` | Places a pod near other matching pods |
| `podAntiAffinity.yaml` | Spreads pods across nodes |
| `tolerations.yaml` | Lets a pod run on tainted nodes |

## Getting Started

You'll need a running Kubernetes cluster and `kubectl` configured. Some examples work best with 2-3 nodes.

```bash
# Apply an example
kubectl apply -f <file>.yaml

# See which node the pod landed on
kubectl get pods -o wide

# Clean up
kubectl delete -f <file>.yaml
```

Some examples need a label or taint on a node first:

```bash
kubectl label nodes <node-name> disktype=ssd
kubectl taint nodes <node-name> env=prod:NoSchedule
```

## Troubleshooting

If a pod is stuck in `Pending`, check the Events section for the reason:

```bash
kubectl describe pod <pod-name>
```
