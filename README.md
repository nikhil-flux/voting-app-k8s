# Voting App on Kubernetes

![k8s-validate](https://github.com/nikhil-flux/voting-app-k8s/actions/workflows/k8s-validate.yml/badge.svg)

A multi-service voting application deployed on Kubernetes using Deployments, Services, a Secret and a PersistentVolumeClaim (`kubectl` only, no Helm).

Users vote between two options on the **vote** page, and the results appear live on the **result** page.

## What's new

- Bare Pods replaced with **Deployments** (self-healing, 2 replicas of `vote`)
- Postgres credentials moved into a **Secret**
- **PersistentVolumeClaim** so votes survive a Postgres restart
- **Readiness and liveness probes** and **resource requests/limits**
- **CI**: GitHub Actions validates every manifest with `kubeconform`

## Architecture

| Component | Image | Role | Service type | Port |
|-----------|-------|------|--------------|------|
| `vote` | `dockersamples/examplevotingapp_vote` | Voting web UI (2 replicas) | NodePort | 8080 → 80 (nodePort `31000`) |
| `redis` | `redis:alpine` | Temporary store for incoming votes | ClusterIP | 6379 |
| `worker` | `dockersamples/examplevotingapp_worker` | Moves votes from Redis to Postgres | None | n/a |
| `db` | `postgres:15-alpine` | Permanent vote storage (PVC-backed) | ClusterIP | 5432 |
| `result` | `dockersamples/examplevotingapp_result` | Results web UI | NodePort | 8081 → 80 (nodePort `31001`) |

### Data flow

```
vote  ──►  redis  ──►  worker  ──►  db  ──►  result
(UI)      (queue)    (processor)  (storage)   (UI)
```

## Repository Structure

```
.
├── .github/workflows/k8s-validate.yml   # CI: kubeconform manifest validation
└── k8s/
    ├── vote.yaml             # vote Deployment (2 replicas, probes, limits)
    ├── voting-service.yaml   # vote Service (NodePort 31000)
    ├── redis.yaml            # redis Deployment
    ├── redis-service.yaml    # redis Service (ClusterIP)
    ├── worker.yaml           # worker Deployment
    ├── db.yaml               # Secret + PVC + postgres Deployment
    ├── db-service.yaml       # db Service (ClusterIP)
    ├── result.yaml           # result Deployment
    └── result-service.yaml   # result Service (NodePort 31001)
```

## Prerequisites

- A running Kubernetes cluster (Minikube, kind, Docker Desktop, or any other)
- `kubectl` installed and configured to talk to the cluster

```bash
kubectl cluster-info
kubectl get nodes
```

## Deployment

```bash
git clone https://github.com/nikhil-flux/voting-app-k8s.git
cd voting-app-k8s
kubectl apply -f k8s/
```

## Verify

```bash
kubectl get pods
kubectl get pvc
kubectl rollout status deploy/vote
```

All pods (`vote` x2, `redis`, `worker`, `db`, `result`) should reach `1/1 Running`.

## Accessing the App

**Minikube:**

```bash
minikube service vote
minikube service result
```

**Any cluster (port-forward):**

```bash
kubectl port-forward deploy/vote 8080:80
kubectl port-forward deploy/result 8081:80
```

Then open `http://localhost:8080` (vote) and `http://localhost:8081` (result).

## Self-healing demo

```bash
kubectl delete pod -l app=vote
kubectl get pods -w
```

The Deployment recreates the deleted pods automatically.

## Troubleshooting

```bash
kubectl describe pod <pod-name>
kubectl logs deploy/worker
kubectl logs deploy/result
```

If `kubectl` times out on a low-memory machine, restart minikube with more resources:

```bash
minikube start --cpus=2 --memory=3072
```

## Cleanup

```bash
kubectl delete -f k8s/
```

## Notes

- Postgres credentials live in a Kubernetes Secret (`db-credentials`), but the values are still the demo defaults (`postgres` / `postgres`). Use real secrets for anything beyond a demo.
- Postgres runs as a single replica with a PVC, so data survives pod restarts.
- The Services are named `redis` and `db` so the app components can reach them by DNS name inside the cluster.

## Tech Stack

Kubernetes · Docker · Redis · PostgreSQL · GitHub Actions

## Author

[nikhil-flux](https://github.com/nikhil-flux)