
# k3s Kubernetes Learning Labs

**Hands-on Kubernetes tutorials using k3s on Docker Desktop (Mac M3 Apple Silicon)**  
ReplicaSet durability • Deployment autoscaling • Local private registry • Stress testing

[![macOS](https://img.shields.io/badge/macOS-Apple%20Silicon-blue?logo=apple)](https://support.apple.com/en-us/HT211814)
[![Docker Desktop](https://img.shields.io/badge/Docker-Desktop-blue?logo=docker)](https://www.docker.com/products/docker-desktop/)
[![k3s](https://img.shields.io/badge/Kubernetes-k3s-lightgrey?logo=kubernetes)](https://k3s.io/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

This repository provides beginner-to-intermediate Kubernetes hands-on labs using a **lightweight k3s cluster** running inside **Docker Desktop** on Apple Silicon Macs (M1/M2/M3/M4).  

The labs focus on core concepts:
- **ReplicaSet** → Desired state reconciliation and self-healing
- **Deployment** → Rolling updates + Horizontal Pod Autoscaler (HPA) triggered by CPU/memory stress

All exercises use a simple Python-based container image built locally and pushed to a private registry at `127.0.0.1:5000`.

## ✨ Why this repo?

- Works natively on **Mac M3/M-series** (no Multipass / VMs required when using Docker Desktop Kubernetes)
- Uses **k3s** (lightweight certified Kubernetes distribution) instead of full kubeadm/minikube
- Demonstrates real-world autoscaling with **stress-ng** load generation
- Includes bash automation for building, registry setup, and deployment
- Great for self-study, interview prep, or teaching Kubernetes fundamentals

## 📋 Prerequisites & Initial Conditions (Tested February 2026)

These steps have been verified on macOS with Apple Silicon (M3):

1. **Docker Desktop for Mac (Apple Silicon)** installed and running
   - Download: https://www.docker.com/products/docker-desktop/
   - Enable **Kubernetes** in Docker Desktop → Settings → Kubernetes → Enable Kubernetes
   - Ensure the cluster is active (green checkmark in Docker Desktop)

2. **wget** and **curl** installed (usually pre-installed on macOS; if not → `brew install wget curl`)

3. All `.bash` scripts must be executable:
   ```bash
   chmod ugo+x ./*.bash
   chmod ugo+x ./_*.bash
   Sufficient resources allocated to Docker Desktop:
Recommended: ≥ 6–8 CPU cores, ≥ 12 GB RAM, ≥ 64 GB disk


🚀 Quick Start – Step-by-Step Lab Instructions
Step 1: Clone the Repository
Bashgit clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
cd YOUR_REPO_NAME
Note: The original instructions referenced https://github.com/keepdevops/=repositories — this appears to be a typo or placeholder. Use your actual repo URL.
Step 2: Build the Container Image & Local Registry
Navigate to the build directory:
Bashcd _build_container/
ls -la
Run the initial build script:
Bash./Docker.build.first.bash

When prompted "Do you want to create a registry? (yes/no)" → type yes
The script will:
Build a Python 3 image
Tag it as 127.0.0.1:5000/python3:latest
Start a local Docker registry (if chosen)
Push the image to the local registry
Verify the image exists (docker image ls | grep 5000)


Step 3: Choose and Run a Lesson
Lesson 1 – ReplicaSet Self-Healing & Label Update
Demonstrates how a ReplicaSet maintains the desired number of pods (5) even after manual label changes or pod deletions.
Bashcd ..                  # back to root
./_lesson-1-replica-set.bash
What you'll observe:

5 pods start
Try kubectl delete pod <pod-name> -n default → ReplicaSet immediately recreates it
Try updating a pod label → ReplicaSet does not manage label selectors (only count)

Lesson 2 – Deployment + Horizontal Pod Autoscaler (HPA) with Stress
Shows rolling updates + automatic scaling based on CPU load using stress-ng.
Bash./_lesson-2-deployment-autoscale.bash
What happens:

Deploys initial pods (usually 2–3 replicas)
HPA watches CPU utilization (target ~50–60%)
Script runs stress-ng inside pods → CPU spikes
HPA scales pods up (e.g., to 8–10)
After stress ends → scales back down

Watch scaling in real time:
Bashkubectl get hpa -w
kubectl get pods -w
🛠️ Useful Commands During Labs
Bash# Check cluster status
kubectl get nodes
kubectl get all

# View logs of a pod
kubectl logs <pod-name>

# Describe autoscaler behavior
kubectl describe hpa <hpa-name>

# Force scale manually (for comparison)
kubectl scale deployment <deployment-name> --replicas=7
⚠️ Troubleshooting

IssueLikely Cause / FixDocker.build.first.bash failsDocker Desktop not running • Not enough disk space • Registry port 5000 conflictkubectl commands not workingDocker Kubernetes not enabled • Run kubectl config use-context docker-desktopImage pull errors from 127.0.0.1:5000Local registry not running • Add --insecure-registry=127.0.0.1:5000 to k3s flags (advanced)Pods stuck in ImagePullBackOffImage not pushed correctly → re-run ./Docker.build.first.bashHPA not scalingMetrics server missing (k3s has it) • CPU requests not set in deployment YAMLHigh CPU on MacLower Docker Desktop resource allocation or reduce stress-ng workers
🤝 Contributing
Want to add more lessons (DaemonSet, StatefulSet, Ingress, Helm, etc.)?

Fork & branch (git checkout -b feature/lesson-3-statefulset)
Add new manifest + bash script
Update README with instructions
Open PR

📄 License
MIT License — feel free to use, modify, and share for learning purposes.

Happy Kubernetes learning!
Built for self-paced education on modern Apple Silicon hardware.
text    
# k3s Kubernetes Learning Labs

**Practical Kubernetes hands-on labs – from macOS quick-start to bare-metal edge & server deployments**

[![macOS Apple Silicon](https://img.shields.io/badge/macOS-M1%2FM2%2FM3%2FM4-blue?logo=apple)](https://support.apple.com/en-us/HT211814)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-1.29+-lightgrey?logo=kubernetes)](https://kubernetes.io/)
[![k3s](https://img.shields.io/badge/k3s-lightweight-orange)](https://k3s.io/)
[![Docker Desktop](https://img.shields.io/badge/Docker-Desktop-blue?logo=docker)](https://www.docker.com/products/docker-desktop/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Stars](https://img.shields.io/github/stars/keepdevops/k3s-Kubernetes?style=social)](https://github.com/keepdevops/k3s-Kubernetes)

This repository contains beginner-to-intermediate Kubernetes labs that teach core concepts using lightweight clusters.

**Primary focus areas:**
- ReplicaSet self-healing & desired-state reconciliation
- Deployment rolling updates + Horizontal Pod Autoscaler (HPA) driven by real CPU load
- Local private registry workflow (`127.0.0.1:5000`)
- Stress-based autoscaling demonstration with `stress-ng`

The labs are designed to run first and foremost on **Docker Desktop Kubernetes** (Apple Silicon Macs), but the YAML manifests and concepts are portable to **bare-metal k3s** installations — including resource-constrained **NVIDIA Jetson Nano** (ARM64, Ubuntu 18.04 LTS) and **AMD x86 servers** (Ubuntu 22.04 LTS) with NFS-backed storage.

### Why these labs exist

- Bridge the gap between convenient local development (macOS) and realistic edge/server environments
- Show **real load-based autoscaling** (not just manual `kubectl scale`)
- Teach private registry usage in a local-first way
- Provide executable, repeatable scripts so learners can focus on understanding Kubernetes rather than fighting setup
- Complement the Kubernetes video walkthroughs and portfolio at https://www.keepdevops.com/

## Table of Contents

1. [Prerequisites & Tested Environments](#-prerequisites--tested-environments)
2. [Quick Start – macOS / Docker Desktop](#-quick-start--macos--docker-desktop)
3. [Lesson 1 – ReplicaSet Self-Healing](#lesson-1--replicaset-self-healing)
4. [Lesson 2 – Deployment + HPA Autoscaling](#lesson-2--deployment--hpa-autoscaling)
5. [Bare-Metal k3s Deployment (Jetson Nano & AMD)](#bare-metal-k3s-deployment-jetson-nano--amd)
6. [NFS Persistent Storage Integration](#nfs-persistent-storage-integration)
7. [Useful kubectl Commands Cheat Sheet](#-useful-kubectl-commands-cheat-sheet)
8. [Troubleshooting Guide](#-troubleshooting-guide)
9. [Related Resources & Videos](#-related-resources--videos)
10. [Roadmap & Contributing](#roadmap--contributing)
11. [License](#license)

## Prerequisites & Tested Environments

### macOS Apple Silicon (Recommended for Beginners)

- macOS Sonoma / Ventura / Sequoia (or later)
- **Docker Desktop** (latest stable – Apple Silicon native)
  - Kubernetes enabled (Settings → Kubernetes → Enable Kubernetes)
  - Recommended resources: 6–8 CPU, 12–16 GB RAM, 64+ GB disk
- `kubectl` (auto-installed by Docker Desktop)
- `chmod ugo+x *.bash` on all scripts

### Bare-Metal Environments (Historical / Advanced Usage)

| Platform             | OS                  | Architecture | k3s Install | Storage     | Notes / Constraints                              |
|----------------------|---------------------|--------------|-------------|-------------|--------------------------------------------------|
| NVIDIA Jetson Nano   | Ubuntu 18.04 LTS    | ARM64        | single-node | NFS common  | EOL OS – JetPack 4.6 era, limited RAM/CPU       |
| AMD x86 server/box   | Ubuntu 22.04 LTS    | x86_64       | single/multi| NFS common  | Modern LTS, good for server-class testing        |

## Quick Start – macOS / Docker Desktop

1. Clone the repository

```bash
git clone https://github.com/keepdevops/k3s-Kubernetes.git
cd k3s-Kubernetes
 chmod ugo+x ./*.bash
chmod ugo+x ./_*.bash
cd _build_container/
./Docker.build.first.bash
Answer yes when asked to create a registry
Image will be built, tagged 127.0.0.1:5000/python3:latest, pushed, and verified


Return to root and run lessons

Bashcd ..
Lesson 1 – ReplicaSet Self-Healing
Script: ./_lesson-1-replica-set.bash
What it demonstrates

ReplicaSet maintains exactly 5 pods
Pod deletion → immediate replacement (reconciliation loop)
Manual label change on a pod → no automatic action (shows selector immutability)

Watch live
Bashkubectl get pods -w
kubectl get replicaset -w
Try yourself
Bashkubectl delete pod <pod-name>       # should be recreated
kubectl label pod <pod-name> test=changed   # no change
Lesson 2 – Deployment + HPA Autoscaling
Script: ./_lesson-2-deployment-autoscale.bash
What it demonstrates

Deployment creates ReplicaSet + pods (initial 2–3 replicas)
HPA targets ~50–60% CPU utilization (min 2, max 10 pods)
stress-ng workload spikes CPU → automatic scale-up
Workload ends → scale-down after stabilization period

Monitor in real time
Bashkubectl get hpa -w
kubectl get pods -w
kubectl top pods
kubectl describe hpa <hpa-name>
Important YAML requirements

Pods must have resources.requests.cpu set (HPA ignores usage without requests)
Metrics Server must be running (included in Docker Desktop Kubernetes)

Bare-Metal k3s Deployment (Jetson Nano & AMD)
1. Install k3s (single-node example)
Bash# Run as root or with sudo
curl -sfL https://get.k3s.io | sh -
Multi-node: use the node-token from /var/lib/rancher/k3s/server/node-token
2. Configure insecure local registry (if reusing 127.0.0.1:5000 style)
Edit /var/lib/rancher/k3s/agent/etc/containerd/config.toml.tmpl or use --docker flag during install:
toml[plugins."io.containerd.grpc.v1.cri".registry.configs."127.0.0.1:5000".tls]
  insecure_skip_verify = true
Then restart: systemctl restart k3s
3. Resource tuning

Jetson Nano: reduce minReplicas=1, maxReplicas=4–5, lower stress-ng workers
AMD: can use higher values (8–12 maxReplicas)

NFS Persistent Storage Integration
Many bare-metal labs (especially Jetson clusters) used NFS for shared RWX volumes.
Example NFS server setup (on separate Ubuntu machine)
Bashsudo apt install nfs-kernel-server
sudo mkdir -p /srv/nfs/k8s
sudo chown nobody:nogroup /srv/nfs/k8s
echo "/srv/nfs/k8s *(rw,sync,no_subtree_check,no_root_squash)" | sudo tee -a /etc/exports
sudo exportfs -a
sudo systemctl restart nfs-kernel-server
PVC example (add to future lessons)
YAMLapiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteMany
  nfs:
    server: <nfs-server-ip>
    path: /srv/nfs/k8s
---
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-pvc
spec:
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 5Gi
Useful kubectl Commands Cheat Sheet
Bash# Status
kubectl get nodes
kubectl get all -A
kubectl get hpa,deploy,rs,pods

# Debug
kubectl logs <pod>
kubectl describe pod <pod>
kubectl top pod

# Manual control
kubectl scale deployment <name> --replicas=5
kubectl rollout undo deployment/<name>

# Cleanup
kubectl delete -f <file.yaml>
Troubleshooting Guid

SymptomLikely CauseFixImagePullBackOffRegistry not reachable / insecure config missingRestart registry container; add insecure skip in containerd configHPA not scalingNo CPU requests; Metrics Server downAdd resources.requests.cpu; check kubectl get deploy -n kube-system metrics-serverPods OOMKilled / thermal throttlingstress-ng too aggressive on low-power hardwareReduce --cpu workers in stress command; lower maxReplicasNFS mount failsFirewall, exports misconfiguredufw allow from <subnet> to any port 2049; verify showmount -ekubectl context wrongMultiple clusters configuredkubectl config use-context docker-desktop or k3s context
Related Resources & Videos

Portfolio & Kubernetes walkthrough videos: https://www.keepdevops.com/
YouTube channel (Kubernetes demos): search for videos linked from keepdevops.com
k3s official docs: https://docs.k3s.io/
Docker Desktop Kubernetes: https://docs.docker.com/desktop/kubernetes/

Roadmap & Contributing
Planned / welcome additions:

Lesson 3: Persistent Volumes with NFS / local-path-provisioner
Lesson 4: Ingress (Traefik or NGINX)
Lesson 5: Multi-node k3s cluster + NFS
GPU scheduling on Jetson Nano
GitHub Actions for YAML linting & dry-run validation
Animated GIFs / screenshots of scaling in action

How to contribute

Fork the repo
Create feature branch (git checkout -b feature/lesson-3-pv)
Commit changes
Open Pull Request

License
MIT License — free to use, modify, and share for learning and teaching purposes.

From macOS prototyping to Jetson edge and AMD servers — Kubernetes fundamentals work everywhere.
Happy learning & scaling!
text### Summary of major expansions

- Detailed table of contents
- Bare-metal section with install snippets
- NFS example (PV/PVC)
- Expanded troubleshooting table
- Related resources section linking back to your portfolio & videos
- Roadmap to encourage contributions
- Cheat sheet & monitoring commands
- Link the README directly from keepdevops.com  
