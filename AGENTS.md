## Cloud-specific instructions

### Architecture

Mattermost is a monorepo with a Go backend (`server/`) and React/TypeScript frontend (`webapp/`). The server listens on port **8065** and serves both the API and the static webapp assets.

### Prerequisites

- **Go 1.24.13** — required by `server/.go-version`; installed to `/usr/local/go`
- **Node.js 22+** — compatible with `"^20 || ^22 || ^24"` in `webapp/package.json`
- **npm 10+** — used for the webapp npm-workspaces monorepo
- **Docker** — needed for backing services (PostgreSQL, Redis, MinIO, Inbucket)

### Starting backing services

From `server/`:

```
ENABLED_DOCKER_SERVICES="postgres inbucket redis minio" make start-docker
```

Only these 4 services are required for core development. The `make start-docker` target uses `docker-compose.makefile.yml` and a Go-based compose generator.

Before starting Docker, ensure the daemon is running: `sudo dockerd &>/tmp/dockerd.log &` and fix socket permissions with `sudo chmod 666 /var/run/docker.sock` if needed.

### Building and running

1. **Webapp build**: `cd webapp && npm run build` — outputs to `webapp/channels/dist/`
2. **Server symlink**: `cd server && ln -nfs ../webapp/channels/dist client && mkdir -p ../webapp/channels/dist/files`
3. **Go workspace**: `cd server && make setup-go-work` — creates `go.work` for the multi-module repo
4. **Run server**: `cd server && go run -ldflags '-X "github.com/mattermost/mattermost/server/public/model.BuildNumber=dev"' ./cmd/mattermost`

The server runs on `http://localhost:8065`. Default DB credentials: `mmuser/mostest` on `mattermost_test` database (matching Docker Compose config).

### Lint and test commands

| Scope | Command | Working directory |
|-------|---------|-------------------|
| Webapp ESLint + Stylelint | `npm run check` | `webapp/` |
| Webapp TypeScript | `npm run check-types` | `webapp/` |
| Webapp Jest tests | `npx cross-env TZ=Etc/UTC jest --maxWorkers=2` | `webapp/channels/` |
| Server Go vet | `go vet ./cmd/mattermost/...` | `server/` |
| Server Go tests | `go test ./public/model/... -count=1 -short` | `server/` |
| Server full lint | `make check-style` | `server/` |

### Gotchas

- **Jest 30**: The `--testPathPattern` option was replaced by `--testPathPatterns` (plural). Use `npx jest` directly in `webapp/channels/` with `--testPathPatterns` for filtering.
- **Go PATH**: Ensure `/usr/local/go/bin` is on `$PATH` for the correct Go version.
- **Docker in Docker**: This cloud environment requires `fuse-overlayfs` storage driver and `iptables-legacy`. These are configured in `/etc/docker/daemon.json` and via `update-alternatives`.
- **Enterprise build**: By default `BUILD_ENTERPRISE=true` but `BUILD_ENTERPRISE_READY=false` (no enterprise directory). The server builds as "team" edition.
- **Webapp `npm run test`** at the root delegates to workspaces. Not all workspaces have a `test` script; run tests from `webapp/channels/` for the main frontend tests.
