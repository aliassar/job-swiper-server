# Job Swiper on the server

Job Swiper (frontend, this backend, its Postgres) runs on the server at 194.163.148.222, in its own folders,
independent of anything else there:

| What | Where |
| --- | --- |
| Checkouts | `/opt/old-swiper/server` (this repo), `/opt/old-swiper/frontend` (job-swiper) |
| Compose | `infra/docker-compose.yml` (project `old-swiper`); `infra/n8n/docker-compose.yml` (project `n8n`, retired) |
| Secrets | `/etc/old-swiper/{server,frontend,db,n8n,n8n-db}.env`, root only |
| Sites | `infra/Caddyfile` → `/etc/caddy/sites/old-swiper.caddy` (swiper.applyflo.me) |
| Deploys | Push to main → GitHub Actions → SSH with the key in `DEPLOY_SSH_KEY`, forced to `infra/ssh-deploy` → `infra/deploy.sh server|frontend <sha>` |

**n8n is retired** (2026-12-08): stopped, and n8n.applyflo.me removed from Caddy. Its volumes and a dump stay on the
server (`infra/n8n/docker-compose.yml` says where and how to bring it back). Without it, this backend's n8n features
fail softly: resume and cover-letter generation and regenerate log an error and produce no documents, and
adding a job by hand (`POST /custom-job`) returns an error. Swipes and stage changes do not depend on it.
`N8N_WEBHOOK_URL` is still set in `/etc/old-swiper/server.env`.

Nothing is backed up. After changing `infra/Caddyfile`:

```bash
cp /opt/old-swiper/server/infra/Caddyfile /etc/caddy/sites/old-swiper.caddy && caddy validate --config /etc/caddy/Caddyfile && systemctl reload caddy
```
