# Job Swiper on the server

**Job Swiper is retired.** It still runs on the server for one reason: so the files of past applications (the
resumes and cover letters it made) stay easy to get at https://swiper.applyflo.me. No new features and no new
applications go through it; ApplyFlow replaced it. Keep it running and patched until those files are kept somewhere
else, then it can be shut down like n8n was.

Job Swiper (frontend, this backend, its Postgres) runs on the server at 194.163.148.222, in its own folders,
independent of anything else there:

| What | Where |
| --- | --- |
| Checkouts | `/opt/old-swiper/server` (this repo), `/opt/old-swiper/frontend` (job-swiper) |
| Compose | `infra/docker-compose.yml` (project `old-swiper`) |
| Secrets | `/etc/old-swiper/{server,frontend,db}.env`, root only |
| Sites | `infra/Caddyfile` → `/etc/caddy/sites/old-swiper.caddy` (swiper.applyflo.me) |
| Deploys | Push to main → GitHub Actions → SSH with the key in `DEPLOY_SSH_KEY`, forced to `infra/ssh-deploy` → `infra/deploy.sh server|frontend <sha>` |

**n8n was removed** (2026-12-08): it generated this backend's resumes and cover letters, and nothing had used it for at
least a week. Its containers, data, settings and n8n.applyflo.me are gone from the server, and so are
`N8N_WEBHOOK_URL` and `N8N_WEBHOOK_SECRET` in `server.env`. A backup (database dumps, compose file, env files) is kept
off the server by the owner; `infra/n8n/docker-compose.yml` is in this repo's history. What that means for this
backend: generating or regenerating documents and adding a job by hand (`POST /custom-job`) no longer work (they log or
return an error). Browsing, the files of past applications, swipes and stage changes do not depend on n8n.

Nothing is backed up. After changing `infra/Caddyfile`:

```bash
cp /opt/old-swiper/server/infra/Caddyfile /etc/caddy/sites/old-swiper.caddy && caddy validate --config /etc/caddy/Caddyfile && systemctl reload caddy
```
