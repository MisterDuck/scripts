# OpenCode – Docker Container

## Container Information

- **Container name:** `OpenCode`
- **Docker image:** `node:latest`
- **Port:** `1445`
- **Windows workspace:** `$HOME\agent-workspace`
- **Docker workspace:** `/workspace`

## Access Existing Container

Run in Windows PowerShell:

```powershell
docker exec -it OpenCode bash
```

Inside the container, launch OpenCode:

```bash
opencode
```

## Start Container If Stopped

```powershell
docker start OpenCode
docker exec -it OpenCode bash
```

## Start Homepage

Run in Windows PowerShell while the container is running:

```powershell
docker exec -it -w /workspace/local_homepage OpenCode node src/server.js
```

The server runs in the foreground. Press Ctrl+C to stop the server.

## Useful Docker Commands

| Command | Description |
|---|---|
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker start OpenCode` | Start container |
| `docker stop OpenCode` | Stop container |
| `docker restart OpenCode` | Restart container |
| `docker exec -it OpenCode bash` | Enter container |
| `docker logs OpenCode` | View container logs |
| `exit` | Exit shell without stopping the container |

## Container Creation Command

Only needed when creating a new container. The token value below is intentionally blank; do not commit a real token to GitHub.

```powershell
docker run --name OpenCode -d `
  -p 1445:1445 `
  -e "GITHUB_PERSONAL_ACCESS_TOKEN=" `
  --mount "type=bind,source=$HOME\agent-workspace,target=/workspace" `
  --workdir /workspace `
  node:latest sleep infinity
```

## Install or Update OpenCode

Run inside the container:

```bash
npm install -g opencode-ai@latest
opencode --version
```

## Important Notes

- Files in `/workspace` are shared with the Windows `agent-workspace` folder.
- Installed applications and configurations persist when stopping or restarting the container.
- Exiting the shell does not stop the container.
- Do not recreate the container unless necessary.
- Removing the container may delete applications and configurations stored outside the mounted workspace.
- Do not commit personal access tokens or other secrets to this repository.

## Quick Reference – Daily Usage

```powershell
docker start OpenCode
docker exec -it OpenCode bash
```

Then, inside Docker:

```bash
opencode
```
