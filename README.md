# Hermes WebUI

[Hermes WebUI](https://github.com/nesquena/hermes-webui) is a lightweight web interface for [Hermes Agent](https://hermes-agent.nousresearch.com/).

Deployed on **Dokploy** via this repo. Auto-deploys on push.

## Domains
- **hermes.simanga.dev** → WebUI

## Setup in Dokploy

1. In your Dokploy project, create a new **Compose** service
2. Set **Source** to this GitHub repo
3. Set the **docker-compose.yml** path
4. Add environment variable: `HERMES_WEBUI_PASSWORD=your...ssword`
5. Add domain mapping: hermes.simanga.dev → port 8787
6. Deploy

## Env Vars

| Variable | Required | Default | Description |
|---|---|---|---|
| `HERMES_WEBUI_PASSWORD` | Yes | - | Password to protect your WebUI |
| `WANTED_UID` | No | 1000 | Host user UID for file permissions |
| `WANTED_GID` | No | 1000 | Host user GID for file permissions |
| `HERMES_WORKSPACE` | No | /workspace | Directory to browse files from |
