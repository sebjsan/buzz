# Local setup and launch

## 1. Create the local relay identity and secrets

From PowerShell in this repository:

```powershell
.\precision-prints\bootstrap-local.ps1
```

This generates the closed-relay owner identity and all service secrets directly into `deploy/compose/.env`. That file is ignored by Git. Back it up securely; recreating it creates a new workspace identity.

## 2. Start Buzz locally

From Git Bash:

```bash
cd deploy/compose
./run.sh start
```

The relay stays on this computer at `ws://127.0.0.1:3100`. It uses Docker Desktop for Postgres, Redis, MinIO, and the relay. No ports are deliberately exposed to the internet.

Verify it:

```bash
curl -fsS http://127.0.0.1:3100/health
./run.sh status
```

## 3. Use it with the signed-in OpenAI subscription

Install and use Buzz Desktop as the local workspace client, pointed at `ws://127.0.0.1:3100`. Continue using Precision Prints Agent HQ for Codex work through the owner’s signed-in OpenAI subscription. No OpenAI API key is required or configured for this setup.

When an Agent HQ task is complete, paste its concise result and source links in the matching Buzz task thread. That gives Buzz the searchable operational record without granting unattended access to outside systems.

## 4. Create channels

Create the eight channels in `OPERATING-MODEL.md` using Buzz Desktop. Start all as private. The owner is automatically the first member; add a human or agent identity only to the channel it actually needs.

## Backup and updates

- Back up `deploy/compose/.env` and the four Docker volumes periodically.
- Run `./run.sh backup-hint` for the complete checklist.
- To update later, review the upstream release, then run `./run.sh upgrade` locally. Do not run an upgrade during active production work without a current backup.
