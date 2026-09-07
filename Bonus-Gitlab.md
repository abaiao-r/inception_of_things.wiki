# Bonus — GitLab inside the Part 3 cluster

Only evaluated if Parts 1-3 are **flawless**. Add a local GitLab instance
(latest version, likely via Helm) in a new `gitlab` namespace, integrated into
the same cluster from Part 3, without breaking anything from Part 3.

```
   Part 3 cluster (K3d)
   ┌───────────────────────────────────────────────┐
   │  argocd ns   dev ns   gitlab ns (NEW — bonus) │
   │  ┌──────┐   ┌──────┐  ┌──────────────────────┐│
   │  │ArgoCD│   │ app  │  │  GitLab instance     ││
   │  └──────┘   └──────┘  └──────────────────────┘│
   └───────────────────────────────────────────────┘
```

---

Previous: [Part 3 — K3d and Argo CD](Part-3-K3d-and-ArgoCD)
