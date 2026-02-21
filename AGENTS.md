## Cloud-specific instructions

### Overview

Mattermost is a Go + React collaboration platform. The **server** (Go, port 8065) and **webapp** (React/TypeScript, webpack-dev-server on port 9005) are the two main services.

### Prerequisites (already installed in the VM)

- Go 1.24.13 at `/usr/local/go/bin/go`
- Node.js 24.x via nvm (`.nvmrc` specifies 24.11)
- Docker (needed for PostgreSQL, Redis, Inbucket)

### Starting services

1. **Docker services** (PostgreSQL on 5432, Redis on 6379, Inbucket on 9001):
   ```
   cd server && ENABLED_DOCKER_SERVICES="postgres inbucket redis" make start-docker
   ```
2. **Go server** (port 8065): from `server/`, run `./mattermost server` or `make run-server` (which also builds).
3. **Webapp dev server** (port 9005, proxies API to 8065):
   ```
   cd webapp && npm run dev-server
   ```
   Webpack compilation takes ~90s on first build. The dev server hot-reloads frontend changes.

### Lint

- **Server**: `cd server && go vet ./...` (full lint: `make check-style`, requires `golangci-lint`)
- **Webapp**: `cd webapp && npm run check` (runs ESLint + Stylelint across all workspaces)

### Tests

- **Server quick tests** (no Docker needed): `cd server && go test -short -count=1 ./public/model/...`
- **Server full tests**: `cd server && make test-server` (needs Docker services running)
- **Webapp tests**: `cd webapp && npm run test`

### Key gotchas

- The Go workspace file (`go.work`) must be set up before building: `cd server && make setup-go-work`.
- The server binary expects a `client` symlink pointing to `../webapp/channels/dist`. Run `cd server && ln -nfs ../webapp/channels/dist client` or `make client`.
- Docker socket may need `sudo chmod 666 /var/run/docker.sock` after starting dockerd.
- Use `nvm use` in `webapp/` to ensure the correct Node version before running npm commands.
- The webapp `npm install` postinstall step builds `platform/types`, `platform/client`, `platform/components`, and `platform/shared` automatically.
