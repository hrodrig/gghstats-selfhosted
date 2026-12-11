# Coolify Compose

← [Back to run/README](../../README.md).

Deploy **gghstats** on **[Coolify](https://coolify.io)** with the published GHCR image. Coolify owns the reverse proxy, TLS, and domain. This stack is **add-only** — it does not replace [`minimal/`](../minimal/) (VPS / bind mount) or [`traefik/`](../traefik/).

**Do not** point Coolify at the Traefik Compose file (double proxy).

---

## Git repository → Docker Compose resource

1. In Coolify: **+ New** → Git repository → this repo (`https://github.com/hrodrig/gghstats-selfhosted`).
2. Build strategy: **Docker Compose**.
3. Set:
   - **Base Directory:** `/run/docker-compose/coolify`
   - **Docker Compose Location:** `/docker-compose.yml`
4. If Coolify warns about relative paths / subdirectory, use **Use … as base directory** so Base Directory is the folder that contains this file.
5. **Load Compose File**, then set environment variables (see below).
6. Assign a **domain** in Coolify (or rely on `SERVICE_URL_GGHSTATS_8080` for a generated URL). Traffic must hit container port **8080**.
7. Deploy.

### Required / recommended environment

| Variable | Notes |
|----------|--------|
| **`GGHSTATS_GITHUB_TOKEN`** | Required for real GitHub sync (mark as secret in Coolify). |
| **`GGHSTATS_VERSION`** | Image tag on GHCR (default in Compose: `v1.7.5`). Pin a [published release](https://github.com/hrodrig/gghstats/releases). |
| **`GGHSTATS_FILTER`** | Optional; default `*` (all repos visible to the token). |
| **`GGHSTATS_PUBLIC_URL`** | Optional override; otherwise follows Coolify’s generated `SERVICE_URL_GGHSTATS_8080`. |
| **`GGHSTATS_TRUSTED_PROXIES`** | Default `172.16.0.0/12` so rate limit / whitelist see the real client behind Coolify. |

Full variable list: [`run/common/.env.example`](../../common/.env.example) and upstream [gghstats `.env.example`](https://github.com/hrodrig/gghstats/blob/main/.env.example).

### Persistence

SQLite lives in the named volume **`gghstats-data`** mounted at **`/data`**. Coolify manages the volume; do not set `GGHSTATS_HOST_DATA` for this path.

### What this file intentionally omits

| Omitted | Why |
|---------|-----|
| `container_name` | Lets Coolify / Compose project name the container (multi-instance safe). |
| Host `ports:` | Coolify docs: published ports bypass domain-based proxy routing. |
| Traefik / observability | Use Coolify’s proxy; add metrics later if you need them. |

---

## Alternative: Docker Image only (no Compose)

If you prefer not to clone this repo in Coolify:

1. New resource → **Docker Image** → `ghcr.io/hrodrig/gghstats:<tag>` (same tag as `GGHSTATS_VERSION`).
2. Port **8080**, volume mount host/Coolify storage → **`/data`**.
3. Set the same env vars (`GGHSTATS_GITHUB_TOKEN`, `GGHSTATS_DB=/data/gghstats.db`, `GGHSTATS_HOST=0.0.0.0`, etc.).

Compose above is preferred when you want the env surface and volume definition versioned in git.

---

## Local smoke (optional)

Not required for Coolify. From the **repository root**:

```bash
docker compose -f run/docker-compose/coolify/docker-compose.yml config
```

---

**[↑ Back to run/README](../../README.md)**
