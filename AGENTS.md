# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

Apache APISIX Ingress Controller — a Go-based Kubernetes Ingress Controller that uses Apache APISIX as its data plane. It watches Kubernetes resources (CRDs, Ingress, Gateway API) and syncs them to APISIX via its Admin API.

### Development commands

All key commands are in the `Makefile`. The most important ones:

| Command | Purpose |
|---|---|
| `make build` | Build the `apisix-ingress-controller` binary |
| `make lint` | Run `golangci-lint run` (config in `.golangci.yml`) |
| `make unit-test` | Run `go test -cover ./...` |
| `make build-image` | Build Docker image |
| `make e2e-test-local` | Full e2e: Kind cluster + images + tests (requires Docker + Kind) |

### Environment notes

- **Go version**: The project specifies `go 1.20` in `go.mod`, but builds and tests cleanly with Go 1.22+.
- **golangci-lint**: Must be on `$PATH`. Installed to `$(go env GOPATH)/bin`. Ensure `$GOPATH/bin` is in `$PATH` when running `make lint`.
- **Unit tests** run without any external services (no Kubernetes cluster, Docker, or APISIX needed).
- **E2E tests** require Docker, Kind (Kubernetes-in-Docker), and several container images. They are orchestrated by Ginkgo v2. See `make e2e-test-local` for the full flow.
- The built binary is `./apisix-ingress-controller` in the repo root. Run `./apisix-ingress-controller version` or `--help` to verify.

### Running the controller locally (without full K8s cluster)

To run the ingress controller locally against a real K8s API + APISIX:

1. **Start Docker** (needed for etcd + APISIX containers): `sudo dockerd &` (configure `fuse-overlayfs` storage driver if overlay2 is unsupported).
2. **Start K8s API**: Use `k3s server --disable-agent --disable=traefik --write-kubeconfig-mode=644` (works without systemd; `--disable-agent` avoids cgroup issues in constrained environments).
3. **Start etcd**: `docker run -d --name etcd --network host quay.io/coreos/etcd:v3.5.9 /usr/local/bin/etcd --advertise-client-urls http://127.0.0.1:2379 --listen-client-urls http://0.0.0.0:2379`
4. **Start APISIX**: `docker run -d --name apisix --network host apache/apisix:3.4.1-centos`
5. **Install CRDs**: `kubectl apply -k samples/deploy/crd`
6. **Run controller**: `./apisix-ingress-controller ingress --kubeconfig ~/.kube/config --default-apisix-cluster-base-url http://127.0.0.1:9180/apisix/admin --default-apisix-cluster-admin-key edd1c9f034335f136f87ad84b625c8f1 --apisix-admin-api-version v3`

### Cloud VM caveats

- **No systemd**: The Cloud VM doesn't run systemd (PID 1 is not systemd). Kind clusters and k3s systemd service won't work; use `k3s server` directly with `--disable-agent`.
- **Kernel overlay limitations**: The kernel does not support standard overlay2. Docker must use `fuse-overlayfs` storage driver (set in `/etc/docker/daemon.json`). Also set `iptables-legacy` as default (no nftables support).
- **IPv6**: Disable IPv6 in Docker daemon config (`"ipv6": false, "ip6tables": false`) to avoid ip6tables raw table errors.
- **k3s kubeconfig**: Written to `/etc/rancher/k3s/k3s.yaml`. Copy to `~/.kube/config` for kubectl and the controller.
