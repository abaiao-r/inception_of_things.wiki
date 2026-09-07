# Glossary

| Term | Meaning |
|---|---|
| **VM** | Virtual Machine — a simulated computer running on your real one |
| **Vagrant** | Tool to script/automate creating & configuring VMs |
| **Provider** | The virtualization backend Vagrant drives (e.g. VirtualBox) |
| **K3s** | Lightweight, real Kubernetes distribution (single binary) |
| **K3d** | Runs K3s inside Docker containers — no VM needed |
| **Cluster** | A set of machines (nodes) working together as one Kubernetes system |
| **Node** | One machine (VM or container) that's part of the cluster |
| **Server / control plane** | The node that makes scheduling decisions |
| **Agent / worker node** | The node that actually runs your app containers |
| **kubectl** | CLI tool to interact with a Kubernetes cluster |
| **Pod** | Smallest deployable unit in K8s; usually 1 container |
| **Deployment** | Manages a set of identical Pod replicas |
| **Replica** | A duplicate running copy of the same Pod, for load/availability |
| **Service** | Stable internal network address in front of a set of Pods |
| **Ingress** | Routes external HTTP traffic to Services based on hostname/path |
| **Namespace** | Logical partition inside a cluster (e.g. `dev`, `argocd`, `gitlab`) |
| **Docker image** | Packaged app + its dependencies, ready to run as a container |
| **Tag** | A version label on a Docker image (e.g. `:v1`, `:v2`) |
| **Docker Hub** | Public registry to store/share Docker images |
| **GitOps** | Practice of using a Git repo as the source of truth for what should run |
| **Argo CD** | Tool that watches a Git repo and auto-syncs the cluster to match it |
| **Helm** | Package manager for Kubernetes (used for the GitLab bonus) |
