# Easypanel

← [Back to run/README](../../README.md).

Deploy **gghstats** on **[Easypanel](https://easypanel.io)** with the published GHCR image. Easypanel owns the reverse proxy, TLS, and domain. This stack is **add-only** — it does not replace [`minimal/`](../minimal/) (VPS / bind mount) or [`traefik/`](../traefik/).

**Do not** point Easypanel at the Traefik Compose file (double proxy). **Do not** use [`minimal/`](../minimal/) (`container_name` and host `ports:`).

The image runs as **nonroot UID 65532**. The volume mounted at **`/data`** must be writable by that user.

Keep **replicas at 1** (SQLite). Saving App settings does not apply them until **Deploy**.

---

## App service (Docker Image) — recommended

1. Open a project and select **New Service** → **App**.
2. **Source** → **Docker Image** → `ghcr.io/hrodrig/gghstats:<tag>` (same tag as `GGHSTATS_VERSION`; pin a [published release](https://github.com/hrodrig/gghstats/releases)). The GHCR package is public.
3. **Storage** → **Volume** mounted at **`/data`**.
4. **Environment** (`.env` syntax), at least:

```env
GGHSTATS_GITHUB_TOKEN=
GGHSTATS_HOST=0.0.0.0
GGHSTATS_PORT=8080
GGHSTATS_DB=/data/gghstats.db
GGHSTATS_FILTER=*
GODEBUG=multipathtcp=0
GGHSTATS_PUBLIC_URL=https://$(PRIMARY_DOMAIN)
GGHSTATS_TRUSTED_PROXIES=172.16.0.0/12
```

5. **Domains**: public hostname, HTTPS, target port **8080**. The process listens on `0.0.0.0`.
6. **Deploy**. Review deployment output and logs.

Do not publish host ports under **Advanced → Ports** for the dashboard; use **Domains**.

---

## Compose service (Git)

1. Open a project and select **New Service** → **Compose**.
2. **Source** → **Git**:
   - **Repository URL:** `https://github.com/hrodrig/gghstats-selfhosted`
   - **Branch:** `main` (or the ref you deploy)
   - **Build Path:** `/run/docker-compose/easypanel`
   - **Docker Compose File:** `docker-compose.yml`
3. Set environment variables (see below). Enable **Create .env file** if interpolation needs `GGHSTATS_VERSION`.
4. Add a **domain** to the internal service **`gghstats`**, target port **8080**.
5. **Deploy**.

### Required / recommended environment

| Variable | Notes |
|----------|--------|
| **`GGHSTATS_GITHUB_TOKEN`** | Required for real GitHub sync. |
| **`GGHSTATS_VERSION`** | Image tag on GHCR (default in Compose: `v1.7.3`). Pin a [published release](https://github.com/hrodrig/gghstats/releases). |
| **`GGHSTATS_FILTER`** | Optional; default `*` (all repos visible to the token). |
| **`GGHSTATS_PUBLIC_URL`** | HTTPS URL of the Easypanel domain. |
| **`GGHSTATS_TRUSTED_PROXIES`** | Default `172.16.0.0/12` so rate limit / whitelist see the real client behind Easypanel. |

Full variable list: [`run/common/.env.example`](../../common/.env.example) and upstream [gghstats `.env.example`](https://github.com/hrodrig/gghstats/blob/main/.env.example).

If MCP is enabled behind the proxy, set **`GGHSTATS_MCP_TOKEN`**.

### Persistence

SQLite lives in the named volume **`gghstats-data`** mounted at **`/data`**. Do not set `GGHSTATS_HOST_DATA` for this path.

### What this file intentionally omits

| Omitted | Why |
|---------|-----|
| `container_name` | Easypanel warns that a fixed name can collide with another Compose project. |
| Host `ports:` | Published ports must be unique on the server; HTTP should go through Easypanel domains. |
| Traefik / observability | Use Easypanel’s proxy. |

---

## Local smoke (optional)

Not required for Easypanel. From the **repository root**:

```bash
docker compose -f run/docker-compose/easypanel/docker-compose.yml config
```

---

**[↑ Back to run/README](../../README.md)**
