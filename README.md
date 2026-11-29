# GitOps Deployment with Argo CD on kind

![CI](https://github.com/Bobo-ops01/GitOps-Deployment-with-Argo-CD-on-kind/actions/workflows/ci.yaml/badge.svg)

![Argo CD dashboard](docs/images/argocd-dashboard.png)

Deploy a Flask app to a local kind cluster using Argo CD, where a Git repository is the source of truth and changes to the Helm chart sync to the cluster automatically.

## Architecture

```
GitHub repo (Helm chart) <--- watched by --- Argo CD (in the cluster)
                                                 |
                                                 v
                              kind cluster: Deployment + Service (Flask app)
```

Git is the source of truth. Nothing is deployed with `helm install` or `kubectl apply`; Argo CD pulls the chart from this repo and keeps the cluster matching it.

## What this project demonstrates

- Installing Argo CD on a local kind cluster with Helm
- A declarative Argo CD `Application` with automated sync, pruning and self-healing
- Auto-sync: a commit to the chart changes the running cluster
- Self-heal: manual changes made with `kubectl` are reverted to match Git
- A Flask app packaged with Docker and deployed through a Helm chart

## Prerequisites

Docker, kind, kubectl and Helm.

## Setup

```bash
kind create cluster --name gitops-demo --config kind-config.yaml
kubectl wait --for=condition=Ready nodes --all --timeout=180s

docker build -t flask-app:0.1.0 ./app
kind load docker-image flask-app:0.1.0 --name gitops-demo

helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd --namespace argocd --create-namespace --wait --timeout 300s

kubectl apply -f argocd/application.yaml
```

Argo CD chart version used: `argo/argo-cd` 10.20.0 (Argo CD v3.6.3).

Open the UI:

```bash
kubectl port-forward svc/argocd-server -n argocd 8081:443
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
```

Then go to `https://localhost:8081` and log in as `admin`.

## The Application

`argocd/application.yaml` points Argo CD at `charts/flask-app` on the `main` branch, with `automated` sync, `prune: true` and `selfHeal: true`.

![Resource tree](docs/images/argocd-resource-tree.png)

## Demo 1: auto-sync

Change `replicaCount` from 2 to 3 in `charts/flask-app/values.yaml`, commit and push. Argo CD detects the change and starts a third pod, with no `helm` or `kubectl apply` from me.

## Demo 2: self-heal

```bash
kubectl scale deployment flask-app --replicas=5
```

Within seconds Argo CD reverts the deployment to the 3 replicas defined in Git, and the extra pods terminate.

![Self-heal](docs/images/self-heal.png)

## Clean up

```bash
kind delete cluster --name gitops-demo
```

## Project structure

```
.
├── app/                    Flask app and Dockerfile
├── charts/flask-app/       Helm chart watched by Argo CD
├── argocd/                 Argo CD Application manifest
├── docs/images/            Screenshots
└── kind-config.yaml        Two-node kind cluster
```

## Key lessons

- kind nodes can't pull from the local Docker daemon, so the image is loaded with `kind load docker-image` and the chart uses `imagePullPolicy: IfNotPresent`
- Argo CD polls Git about every three minutes; a manual refresh speeds up a demo
- With `selfHeal` on, Git always wins: manual cluster changes don't persist
