# Part 1 — K3s and Vagrant (2 VMs)

**Goal:** two VMs talking to each other as a minimal Kubernetes cluster.
Status: **done**. Below is that goal broken into the 3 concrete steps it
took to get there — what each step is, why it's needed, and how you'd test
it yourself, assuming you've never touched any of this before. New to VMs,
K3s, or Vagrant? Read [Concepts](Concepts) first.

```
        192.168.56.110                    192.168.56.111
      ┌──────────────────┐              ┌──────────────────┐
      │   VM: <login>S   │   cluster    │  VM: <login>SW   │
      │  K3s SERVER mode │◄───────────► │  K3s AGENT mode  │
      │  (control plane) │   network    │  (worker node)   │
      └──────────────────┘              └──────────────────┘
        passwordless SSH                   passwordless SSH
```

## Step 1 — Build the two empty VMs

**What:** A `Vagrantfile` (a recipe Vagrant reads) that boots two Debian
VMs on your laptop: `<login>S` on `192.168.56.110`, `<login>SW` on
`192.168.56.111`, each with 1 CPU and 512-1024MB RAM. Nothing Kubernetes
related yet — just two blank machines that can already see each other on
the private network.

```
Your laptop
┌──────────────────────────────────────────────┐
│  VirtualBox                                   │
│  ┌───────────────┐      ┌───────────────┐    │
│  │   VM: loginS  │◄────►│  VM: loginSW  │    │
│  │ 192.168.56.110│      │192.168.56.111 │    │
│  └───────────────┘      └───────────────┘    │
└──────────────────────────────────────────────┘
```

**Why:** you can't install a cluster on machines that don't exist. This is
the "build the two rooms before moving furniture in" step, and it's also
what the subject grades literally: right names, right IPs, right resource
limits.

**How to test:**
```bash
cd p1 && vagrant up
vagrant status                               # both VMs "running"
vagrant ssh <login>S -c "hostname && ip a"   # hostname + IP .110
vagrant ssh <login>SW -c "hostname && ip a"  # hostname + IP .111
```

## Step 2 — Turn VM #1 into the K3s server (the boss)

**What:** a provisioning script that runs automatically the first time the
server VM boots. It installs K3s in **server mode** (the control plane —
the brain that decides what runs where), then writes down a secret
"node-token" that any future worker will need to prove it's allowed to join.

```
1. install curl
2. install K3s in SERVER mode
3. K3s generates a node-token (the "cluster join password")
4. copy that token somewhere the *other* VM can read it too
```

**Why:** the subject requires K3s running in controller mode on the first
machine, plus `kubectl` (the CLI you use to talk to the cluster) available —
which the K3s installer sets up for you automatically. The token matters
because a K3s cluster shouldn't let just *any* machine join it; the token is
how the worker will later prove it belongs to *this specific* server. It's
never committed to Git — it's a secret, generated fresh every time you boot
the VMs.

**How to test:**
```bash
vagrant ssh <login>S
sudo kubectl get nodes   # <login>S, Ready, control-plane/master
```

## Step 3 — Turn VM #2 into a K3s agent, joined to the server

**What:** a second provisioning script, run on the worker VM, that waits
until it can see the token the server wrote down in Step 2, then installs
K3s in **agent mode** (a worker node — it only runs application
containers, it doesn't make cluster-wide decisions), pointing it at the
server's address plus that token.

```
VM #2 boots ──► "is the server's token there yet?" ──► wait, retry
                         │ yes
                         ▼
              install K3s in AGENT mode, using the token
                         │
                         ▼
              "hey server, let me in!" (token matches) ──► ✅ joined
```

**Why:** the subject requires the second VM to run K3s in agent mode,
joined to the first — this is what actually turns "two separate VMs" into
"one real Kubernetes cluster". The wait step exists because the server
might still be booting when the worker starts provisioning — without it,
the worker could try to join before the token even exists yet and fail.

**How to test:**
```bash
vagrant destroy -f && vagrant up   # full run, both VMs from scratch
vagrant ssh <login>S
sudo kubectl get nodes
# expect both:
#   <login>S    Ready   control-plane,master
#   <login>SW   Ready   <none>
```

## Requirements checklist

- [x] Vagrantfile defines 2 VMs, minimal resources (1 CPU / 512-1024MB RAM).
- [x] Hostnames: `<login>S` (server) and `<login>SW` (agent).
- [x] Static IPs: `.110` (server) and `.111` (agent) on the same private network.
- [x] Passwordless SSH into both (comes for free from Vagrant's own SSH setup).
- [x] K3s installed in **server** mode on `<login>S`.
- [x] K3s installed in **agent** mode on `<login>SW`, joined to the server.
- [x] `kubectl` available and working — `kubectl get nodes` should show both
  machines.

---

Next: [Part 2 — K3s and 3 apps behind an Ingress](Part-2-Ingress)
