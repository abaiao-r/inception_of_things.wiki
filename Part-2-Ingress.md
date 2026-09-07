# Part 2 — K3s and 3 apps behind an Ingress

**Goal:** one VM, one K3s server, 3 tiny web apps routed by the `Host` header.

```
                 192.168.56.110  (<login>S)
                        │
                        ▼
                 ┌─────────────┐
   request       │   Ingress   │   Host: app1.com ──► app1 (1 replica)
  Host: app1.com │  (traefik,  │   Host: app2.com ──► app2 (3 replicas)
  ─────────────► │  bundled    │   anything else  ──► app3 (default)
                 │  with K3s)  │
                 └─────────────┘
```

- Test with `curl -H "Host: app1.com" http://192.168.56.110` (or edit
  `/etc/hosts` on your real machine to map `app1.com`/`app2.com` to that IP
  and just use a browser).
- `app2` needs **3 replicas** — that's just `replicas: 3` in its Deployment.
- Anything that isn't `app1.com`/`app2.com` should fall back to `app3` — this
  is the Ingress's "default backend".

---

Previous: [Part 1 — K3s and Vagrant](Part-1-K3s-and-Vagrant) · Next: [Part 3 — K3d and Argo CD](Part-3-K3d-and-ArgoCD)
