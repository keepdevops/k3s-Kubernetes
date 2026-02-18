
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

  
