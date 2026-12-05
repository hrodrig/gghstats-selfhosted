# Protecting MCP (`/mcp`) on self-hosted gghstats

gghstats can expose a Model Context Protocol endpoint at **`/mcp`** (Streamable HTTP) when **`GGHSTATS_MCP=true`**. Defaults keep it **off**.

App contract: [gghstats README — MCP](https://github.com/hrodrig/gghstats/blob/main/README.md#mcp-server-gghstats-mcp-and-mcp) (requires **gghstats ≥ 1.7.2** for the Traefik/forwarded hardenings below).

This repo forwards the MCP env vars from **`${GGHSTATS_HOST_DATA}/.env`** (Compose) and Helm `env.mcp*` (see [`values.mcp.example.yaml`](../../kubernetes/helm/gghstats/values.mcp.example.yaml)).

## Security rules (short)

| Situation | What you must set |
|-----------|-------------------|
| MCP unused | Leave `GGHSTATS_MCP` unset / `false` (recommended for public demos). |
| Behind Traefik / Ingress / any proxy that sends `X-Forwarded-For` or `Forwarded` | **`GGHSTATS_MCP_TOKEN` required** even for `MODE=ro`. Tokenless `/mcp` rejects forwarded requests. |
| `GGHSTATS_MCP_MODE=rw` | **Token always required** (adds / removes tracked & featured repos). |
| Client call | `Authorization: Bearer <GGHSTATS_MCP_TOKEN>` |
| Defence in depth | Keep `MODE=ro` unless agents must mutate; set `GGHSTATS_TRUSTED_PROXIES`; optional IP whitelist. |

`GGHSTATS_API_TOKEN` does **not** protect `/mcp`. Use **`GGHSTATS_MCP_TOKEN`**.

## Example A — Traefik HTTPS, read-only (typical VPS)

In **`${GGHSTATS_HOST_DATA}/.env`**:

```bash
GGHSTATS_VERSION=v1.7.2

GGHSTATS_MCP=true
GGHSTATS_MCP_MODE=ro
GGHSTATS_MCP_TOKEN=replace-with-long-random-secret

# So rate-limit / whitelist see the real client IP (adjust to your Docker/edge CIDR):
GGHSTATS_TRUSTED_PROXIES=172.16.0.0/12
```

Recreate (not `restart`):

```bash
./run/scripts/compose-stack.sh traefik pull
./run/scripts/compose-stack.sh traefik up -d
```

Smoke test:

```bash
# Without token → should fail (401 / forbidden) when Traefik forwards client headers
curl -sS -o /dev/null -w '%{http_code}\n' https://stats.example.com/mcp

# With Bearer token
curl -sS -o /dev/null -w '%{http_code}\n' \
  -H "Authorization: Bearer replace-with-long-random-secret" \
  https://stats.example.com/mcp
```

Cursor / MCP client config sketch:

```json
{
  "mcpServers": {
    "gghstats": {
      "url": "https://stats.example.com/mcp",
      "headers": {
        "Authorization": "Bearer replace-with-long-random-secret"
      }
    }
  }
}
```

## Example B — Read-write agents

Same as A, but:

```bash
GGHSTATS_MCP=true
GGHSTATS_MCP_MODE=rw
GGHSTATS_MCP_TOKEN=replace-with-long-random-secret
```

Only enable `rw` when an agent must call `add_tracked_repo` / featured mutations. Prefer a **separate** long token from `GGHSTATS_API_TOKEN`.

## Example C — Keep `/mcp` off the public hostname

Leave MCP disabled on the Traefik stack (`GGHSTATS_MCP` unset). Options:

1. **Workstation stdio** against a local or copied DB: `gghstats mcp --transport stdio` (see upstream README).
2. **Internal-only service** on the Docker network (no Traefik router for `/mcp`), still with a token if anything injects forwarded headers.
3. **Helm**: do not set `env.mcp`, or set `env.mcp: "false"`.

## Example D — Helm overlay

```bash
helm upgrade --install gghstats ./run/kubernetes/helm/gghstats \
  -f ./run/kubernetes/helm/gghstats/values.yaml \
  -f ./run/kubernetes/helm/gghstats/values.mcp.example.yaml
```

Edit `env.mcpToken` and `env.trustedProxies` before apply. Never commit real secrets.

## Optional hardening

```bash
# Path-scoped allow-list (still needs MCP token behind a proxy):
GGHSTATS_WHITELIST=10.0.0.0/8,192.168.0.0/16
GGHSTATS_WHITELIST_PATHS=/mcp,/api/

# Cap MCP query windows (empty = app defaults):
GGHSTATS_MCP_MAX_DAYS=90
GGHSTATS_MCP_MAX_ROWS=2000
```

## Checklist after enabling MCP

1. Image **`GGHSTATS_VERSION=v1.7.2`** (or newer) pulled and container **recreated**.
2. `GGHSTATS_MCP_TOKEN` set whenever Traefik/Ingress is in front.
3. Client uses **`Authorization: Bearer …`**.
4. Prefer **`MODE=ro`**; treat `rw` as privileged.
5. Confirm unauthenticated `curl` to `/mcp` fails from the public URL.
