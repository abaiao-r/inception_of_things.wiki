# Concepts you need before starting

This page explains the project **as if you've never touched Kubernetes,
Vagrant, or GitOps before**. Read it before touching `p1`. Each part builds
on the previous one, so don't skip ahead.

If a term confuses you, check the [Glossary](Glossary).

## The big picture

The subject wants you to learn Kubernetes (K8s) gradually, using lighter-weight
tools than "real" production Kubernetes:

```
 Part 1              Part 2                Part 3               Bonus
┌─────────┐        ┌─────────┐        ┌───────────────┐   ┌───────────────┐
│ Vagrant │        │  1 VM   │        │  No Vagrant!  │   │  Add GitLab   │
│ 2 VMs   │  --->  │  K3s +  │  --->  │  K3d + ArgoCD │-->│  inside the   │
│ K3s     │        │ Ingress │        │   (GitOps)    │   │  Part 3 setup │
└─────────┘        └─────────┘        └───────────────┘   └───────────────┘
   "how do        "how do apps      "how do I deploy      "extra credit,
  clusters talk    get routed       automatically from    only if 1-3 are
   to each other?"  to the right    my Git repo, with      perfect"
                    container?"      zero manual steps?"
```

Each part is a **separate folder** at the repo root (`p1/`, `p2/`, `p3/`,
`bonus/`), each with its own `Vagrantfile` (if needed), a `scripts/` folder
(setup scripts) and a `confs/` folder (Kubernetes YAML manifests). See
[Repo Layout](Repo-Layout) for the exact structure.

## Virtual Machines & Vagrant

A **VM** is a fake computer running inside your real computer. **Vagrant** is
a tool that reads one config file (`Vagrantfile`) and automatically creates,
configures, and boots VMs for you — so anyone on the team can run
`vagrant up` and get an identical machine. Under the hood it usually drives
VirtualBox (or another "provider").

```
Your laptop
┌──────────────────────────────────────────────┐
│  VirtualBox (the "provider")                 │
│  ┌───────────────┐      ┌───────────────┐    │
│  │   VM: loginS  │      │  VM: loginSW  │    │
│  │ 192.168.56.110│      │192.168.56.111 │    │
│  └───────────────┘      └───────────────┘    │
└──────────────────────────────────────────────┘
```

## Kubernetes (K8s), in one paragraph

Kubernetes runs your applications inside **containers** (lightweight,
isolated processes — think "a tiny VM but way faster and cheaper") and
manages them automatically: restarting crashed ones, load-balancing traffic,
scaling up/down, etc. A Kubernetes "cluster" is made of:
- **Control plane / server / master**: the brain — decides what runs where.
- **Worker / agent node**: the muscle — actually runs your containers.
- **Pod**: the smallest deployable unit — usually one container (or a small
  group that share resources).
- **Deployment**: a rule that says "keep N replicas of this Pod running".
- **Service**: a stable network name/IP in front of a set of Pods (Pods'
  own IPs change all the time, so you never talk to them directly).
- **Ingress**: a rule that routes *external* HTTP traffic to the right
  Service based on hostname/path (like a reverse proxy / nginx rule, but
  Kubernetes-native).
- **Namespace**: a folder-like separation inside one cluster, so you can run
  unrelated things (e.g. `argocd` and `dev`) without them colliding.

`kubectl` (say "kube-control" or "kube-cuttle") is the CLI you use to talk to
a cluster: `kubectl get pods`, `kubectl get ns`, etc. Aliased to `k` in the
subject's examples.

## K3s vs K3d — the actual point of confusion in this project

| | K3s | K3d |
|---|---|---|
| What it is | A **real**, lightweight Kubernetes distribution (a single binary) | A tool that runs **K3s inside Docker containers** |
| Runs on | A VM or bare metal directly | Just needs Docker — no VM required |
| Used in | Part 1 & 2 (with Vagrant VMs) | Part 3 & Bonus (no Vagrant) |
| Analogy | "Kubernetes, but the installer is 1 binary instead of 100" | "K3s, but packaged as Docker containers so you don't even need a VM" |

So Part 1/2 = real VMs running K3s directly. Part 3 = no VMs at all, K3d
spins up your whole cluster as Docker containers on your normal OS.

## GitOps & Argo CD (Part 3's core idea)

Normally you deploy by running `kubectl apply -f my-file.yaml` manually.
**GitOps** flips this: your Git repository is the "source of truth" for what
*should* be running. A tool (**Argo CD**) constantly watches your repo and
automatically applies any change to the cluster — no manual `kubectl apply`
needed. You change a YAML file, `git push`, and the cluster updates itself
within seconds.

```
 You                 GitHub repo              Argo CD (in cluster)         dev namespace
┌─────┐   git push   ┌───────────┐   polls    ┌───────────────┐   applies ┌─────────────┐
│ edit│ ───────────► │deployment │◄────────── │  watches repo │ ─────────►│ Pod v1 → v2 │
│ yaml│              │  .yaml    │            │  for changes  │           └─────────────┘
└─────┘              └───────────┘            └───────────────┘
```

You are NOT running `kubectl apply` yourself in Part 3 — that's the entire
point. Argo CD does it for you because it's watching your public GitHub repo.

## Docker image tags (v1 / v2)

A Docker image can have multiple **tags** — think of them as labeled
snapshots/versions of the same app, e.g. `wil42/playground:v1` and
`wil42/playground:v2`. Changing which tag your `deployment.yaml` references
(and letting Argo CD sync it) is literally "how you deploy a new version" in
this project.

---

Next: [Part 1 — K3s and Vagrant](Part-1-K3s-and-Vagrant)
