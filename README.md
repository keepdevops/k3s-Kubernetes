# k3s-Kubernetes

Hands-on Kubernetes lab scripts and manifests for ReplicaSet behavior and Deployment CPU autoscaling (HPA), plus a local Ubuntu lab image with `stress-ng` and small Python/ZeroMQ helpers.

**Part of [Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/)** · Author: Bret Kuhne, Coficube LLC

## What it does

This repository is a set of **bash-driven Kubernetes demos**, not a Go service or library.

| Area | Contents |
|------|----------|
| Lab image | `_build_container/` — `Dockerfile` (Ubuntu + `stress-ng`, `cloc`, Python 3, `python3-zmq`, networking tools) and helper scripts (`*.py`, `*.dogk`) |
| Build helper | `Docker.build.first.bash` (repo root) and `_build_container/Docker.build.first.bash` — optionally start a local Docker registry on port 5000, build/tag/push `127.0.0.1:5000/python3` |
| Lesson 1 | `run_replicaset_autoscale/` — apply front-tier pods + a 5-replica ReplicaSet (`frontend.yaml`), then back-tier pods; metrics watch loop |
| Lesson 2 | `run_deployment_autoscale/` — apply metrics-server manifests, Deployment `shiba` (`deploy1.yaml`), HPA `general-hpa` (autoscaling/v2), run `stress-ng` in pods |

Lesson orchestrators (`_lesson-*.bash`) drive step scripts by opening **`xterm`** windows. Step scripts (`s*.bash`) call `kubectl apply` / `kubectl get` / `kubectl exec`; wrappers (`r*.bash`) only launch those steps in xterm.

There is a second copy of the lab image sources under `run_deployment_autoscale/_build_container/` (same files as `_build_container/` except it has no `Docker.build.first.bash`).

## How it fits in Cofiswarm

[Cofiswarm](https://keepdevops.github.io/cofiswarm-desktop/) is a larger project whose Go repositories are self-supporting modules of a larger Go application. **This repo is not a Go module.** It is a standalone Kubernetes learning / demo tree (YAML + bash + a Docker image) kept alongside that work.

## Requirements

- Docker (daemon running)
- `kubectl` pointed at a working cluster
- `wget` and `curl` (used by the build script)
- `xterm` (required by `_lesson-*.bash` and all `r*.bash` wrappers)
- A cluster that can pull images tagged `localhost:5000/python3` and/or `127.0.0.1:5000/python3:latest` (local registry or equivalent)
- For Lesson 2 HPA: a working metrics pipeline (`kubectl top`); Lesson 2 applies `metrics-server-components.yaml` (includes `--kubelet-insecure-tls`)

Verified in this rewrite environment: Docker Engine + `kubectl` client on Linux. A nested k3s/k3d cluster could not be kept healthy here (CNI/vxlan limitations), so live `kubectl apply` against a real API server was not completed.

## Install / build

Clone and enter the repo:

```bash
git clone https://github.com/keepdevops/k3s-Kubernetes.git
cd k3s-Kubernetes
```

Build the lab image from the directory that contains the `Dockerfile`:

```bash
cd _build_container
printf 'yes\n' | ./Docker.build.first.bash
```

**Current result (verified):** the script starts `registry:2` on port 5000 when you answer `yes`, then `docker build` **fails** on:

```dockerfile
COPY *.dogk *.py *.log .
```

Reasons observed:

1. With multiple source globs, the legacy Docker builder requires a directory destination ending in `/` (e.g. `./`).
2. There are **no** `*.log` files in `_build_container/`, so that glob does not match anything useful in-tree.

Because the image never builds, later `docker tag` / `docker push` / `docker pull` / `docker run` steps in the same script also fail (or no-op on a missing tag). The script still prints `DONE` (it does not `set -e`).

Notes:

- Running `./Docker.build.first.bash` from the **repo root** fails earlier: there is no `Dockerfile` in that directory (`unable to prepare context ... lstat .../Dockerfile`).
- The root copy of the build script tags `localhost:5000/phyon3:latest` (typo). The copy under `_build_container/` tags `localhost:5000/python3:latest`.

Manifest YAML in this tree parses cleanly (checked with Python `yaml.safe_load_all`). All `*.bash` scripts pass `bash -n`.

## Usage

### Lesson orchestrators (need `xterm` + cluster + built image)

```bash
cd run_replicaset_autoscale
./_lesson-1-replica-set.bash

cd ../run_deployment_autoscale
./_lesson-2-deployment-autoscale.bash
```

Verified without `xterm`: wrappers fail immediately with `xterm: command not found`.

### Lesson 1 steps (what the scripts actually apply)

From `run_replicaset_autoscale/`, with `$HERE` = that directory:

```bash
# s3-start-replicaset.bash
kubectl apply -f "$HERE/pods-rs.yaml"      # pods pod1/pod2, label tier=front-1, sleep 120
kubectl apply -f "$HERE/frontend.yaml"     # ReplicaSet frontend, replicas: 5, image localhost:5000/python3

# s6-pods-tier-back.bash
kubectl apply -f "$HERE/pods-ns.yaml"      # pods with tier=back-1

# cleanup (s10-cleanup.bash)
kubectl delete -f "$HERE/frontend.yaml"
kubectl delete -f "$HERE/hpa-v2.yaml"              # file is missing in the repo
kubectl delete -f "$HERE/controllers-hpa-rs.yaml"  # present, but never applied by the lesson start path
kubectl delete -f "$HERE/pods-ns.yaml"
kubectl delete -f "$HERE/pods-rs.yaml"
```

`controllers-hpa-rs.yaml` defines an autoscaling/v1 HPA targeting ReplicaSet `frontend` (min 3 / max 10 / 50% CPU) but Lesson 1 never applies it.

### Lesson 2 steps (what the scripts actually apply)

From `run_deployment_autoscale/`:

```bash
# s1-initial-conditions.bash (uses relative ./ path, not $1)
kubectl apply -f ./metrics-server-components.yaml

# s3-start-deployment.bash
kubectl apply -f "$HERE/deploy1.yaml"
# Deployment shiba, 3 replicas, image 127.0.0.1:5000/python3:latest
# CPU request 20m / limit 25m, command /DEVOPS/talk.dogk

# s4-hpa-v2.bash
kubectl apply -f "$HERE/general-hpa.yaml"
# HPA general-hpa → Deployment/shiba, min 1 / max 30, avg CPU 50%

# s7-pod-stress.bash
kubectl exec <pod> -- sh -c "stress-ng --cpu 8 --timeout 30"
```

Verified without a live API server: the step scripts start and call `kubectl`, which fails with connection refused to the configured cluster.

### Useful inspection commands (once a cluster is up)

These are the same checks the metrics / status loops use:

```bash
kubectl get rs,pods --show-labels
kubectl get deploy,hpa
kubectl top pods
kubectl describe hpa general-hpa
```

## Configuration

There is no separate config file. Behavior is fixed in manifests and scripts:

| Item | Where | Value |
|------|--------|--------|
| Registry host | build scripts | `127.0.0.1:5000` (also tags under `localhost:5000/...`) |
| Primary image | manifests / build | `python3` (also retagged as `ubuntu`, `php-redis` — same image) |
| ReplicaSet size | `frontend.yaml` | `replicas: 5`, selector `tier: front-1` |
| Deployment | `deploy1.yaml` | name `shiba`, label `app: akita`, 3 replicas, port 5555 |
| HPA (lesson 2) | `general-hpa.yaml` | min 1, max 30, CPU 50%, aggressive scale policies |
| Stress load | `s7-pod-stress.bash` | `stress-ng --cpu 8 --timeout 30` per Running pod |
| Metrics server | `metrics-server-components.yaml` | includes `--kubelet-insecure-tls` |

## Status / limitations

Honest status as of this README rewrite:

- **Image build is broken as checked in** (`COPY *.dogk *.py *.log .` in `_build_container/Dockerfile`).
- **Lesson runners require `xterm`**; they are not headless CI-friendly.
- Many `s*.bash` scripts enter infinite refresh loops (`while :`) intended for xterm `-hold` windows.
- Lesson 1 cleanup references **`hpa-v2.yaml`, which does not exist**.
- **`controllers-hpa-rs.yaml` is unused** by the lesson start path.
- Deployment command `/DEVOPS/talk.dogk` is a ZeroMQ **REQ client** connecting to `tcp://127.0.0.1:5555` inside the pod; nothing in `deploy1.yaml` starts a matching REP server, so the process does not provide CPU load by itself — Lesson 2 relies on `stress-ng` via `kubectl exec` for load.
- Root vs `_build_container` build scripts differ (prompt text, `phyon3` typo).
- Duplicate lab sources under `run_deployment_autoscale/_build_container/`.
- Older README material about NFS PVs, Jetson Nano install flows, and MIT licensing is **not backed by files in this repo**.

## License

Apache License 2.0. See [`LICENSE`](./LICENSE).

Copyright 2026 Bret Kuhne, Coficube LLC
