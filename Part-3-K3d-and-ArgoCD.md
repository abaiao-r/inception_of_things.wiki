# Part 3 — K3d and Argo CD (GitOps)

**Goal:** no Vagrant. Docker + K3d cluster on your own machine, with Argo CD
auto-deploying an app from a **public** GitHub repo (this one!). New to
GitOps or Argo CD? See [Concepts](Concepts) first.

```
┌─────────────────────────── K3d cluster (Docker containers) ───────────────────────────┐
│                                                                                       │
│   namespace: argocd                          namespace: dev                           │
│   ┌───────────────────┐    watches repo     ┌────────────────────────┐                │
│   │      Argo CD      │ ───────────────────►│  wil42/playground Pod  │                │
│   │  (deploys/syncs)  │   auto-applies      │  image tag: v1 or v2   │                │
│   └───────────────────┘                     └────────────────────────┘                │
└───────────────────────────────────────────────────────────────────────────────────────┘
                     ▲
                     │ polls for changes
              ┌──────┴───────┐
              │ this GitHub  │
              │  repository  │
              │ (public!)    │
              └──────────────┘
```

Steps, in order:
1. Install Docker + K3d (write a `scripts/` install script — you must be able
   to run it live during your defense).
2. Create the cluster with K3d.
3. Create two namespaces: `argocd` and `dev`.
4. Install Argo CD into the `argocd` namespace.
5. Point Argo CD at **this repo** (a path inside `p3/confs/`, typically) so it
   deploys a `deployment.yaml` into the `dev` namespace.
6. Use either `wil42/playground` (Docker Hub, port 8888, tags `v1`/`v2` —
   ready-made, easiest option) or your own app pushed to your own public
   Docker Hub repo with two tagged versions.
7. To "deploy a new version": edit `deployment.yaml` in this repo to change
   the image tag (`v1` → `v2`), `git push`, then watch Argo CD auto-sync and
   confirm with `curl http://localhost:8888/` that the response changed.

---

Previous: [Part 2 — Ingress](Part-2-Ingress) · Next: [Bonus — GitLab](Bonus-Gitlab)
