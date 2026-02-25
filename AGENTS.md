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
- **E2E tests** require Docker, Kind (Kubernetes-in-Docker), and several container images. They are orchestrated by Ginkgo v2 and are not expected to run in a lightweight cloud VM. See `make e2e-test-local` for the full flow.
- The built binary is `./apisix-ingress-controller` in the repo root. Run `./apisix-ingress-controller version` or `--help` to verify.
