# Configuration

Credentials, client configuration, the write policy and the HTTP transport.

## Setup

Install dependencies and build the CLI:

```sh
npm install
npm run build
```

Create Severa REST API credentials in Severa UI REST API settings, then set
them in the MCP server environment. The server never accepts credentials as tool
arguments.

```sh
export SEVERA_CLIENT_ID="your-client-id"
export SEVERA_CLIENT_SECRET="your-client-secret"
export SEVERA_SCOPE="customers:read projects:read invoices:read hours:read settings:read"
```

Optional settings:

```sh
export SEVERA_BASE_URL="https://api.severa.visma.com/rest-api"
export SEVERA_TIMEOUT_MS=30000
export SEVERA_AUDIT_LOG="/absolute/path/to/severa-audit.jsonl"
```

If another process manages OAuth tokens, you can provide a bearer token directly:

```sh
export SEVERA_ACCESS_TOKEN="your-access-token"
```

## Claude Or Cursor Config

Use the stdio server for local MCP clients:

```json
{
  "mcpServers": {
    "severa": {
      "command": "node",
      "args": ["/absolute/path/to/mcp-server-severa/dist/transports/stdio.js"],
      "env": {
        "SEVERA_CLIENT_ID": "your-client-id",
        "SEVERA_CLIENT_SECRET": "your-client-secret",
        "SEVERA_SCOPE": "customers:read projects:read invoices:read hours:read settings:read"
      }
    }
  }
}
```

During development:

```json
{
  "mcpServers": {
    "severa": {
      "command": "npm",
      "args": ["run", "dev", "--prefix", "/absolute/path/to/mcp-server-severa"],
      "env": {
        "SEVERA_CLIENT_ID": "your-client-id",
        "SEVERA_CLIENT_SECRET": "your-client-secret"
      }
    }
  }
}
```
## Write Policy

Writes are blocked unless explicitly enabled:

```sh
export SEVERA_ENABLE_WRITES=true
export SEVERA_POLICY_PATH="/absolute/path/to/severa-policy.json"
export SEVERA_AUDIT_LOG="/absolute/path/to/severa-audit.jsonl"
```

Example policy:

```json
{
  "writesEnabled": true,
  "allowedOperations": ["Customers_PostCustomer", "PATCH /v1/customers/{guid}"],
  "allowedMethods": ["POST", "PATCH"],
  "deniedOperationPatterns": ["DELETE", "settings"],
  "allowDeletes": false,
  "maxBodyBytes": 20000
}
```

Write flow:

1. Call `severa_prepare_request` with method, path, query, body, and business
   reason.
2. Inspect the returned `preparedRequest`, `operation`, `operationId`, and
   `operationHash`.
3. Call `severa_commit_prepared_request` with the full prepared request, matching
   `confirmOperationHash`, and an `idempotencyKey`.

Prepared requests are signed with HMAC-SHA256 and expire after 15 minutes. At
commit the server verifies the signature, re-derives the operation,
operationId, scopes, and risk from the OpenAPI catalog using the method and
path, and applies the policy file to those derived values. Set
`SEVERA_PREPARE_SECRET` to share the signing key across server instances or
restarts; when unset, a random per-process key is used.

The idempotency key is stored only as a hash in the audit log. Severa's public
REST documentation does not define a generic idempotency header, so the key is
used for local governance rather than sent upstream.
## HTTP Transport

The default transport is stdio. A Streamable HTTP endpoint (`POST /mcp`) is
available via `npm run dev:http` or `node dist/http.js`.

| Variable | Default | Meaning |
|---|---|---|
| `MCP_HTTP_HOST` / `HOST` | `127.0.0.1` | Bind address. |
| `PORT` | `3000` | Listen port (1-65535). |
| `MCP_HTTP_TOKEN` | - | Bearer token required on `/mcp`; at least 32 printable ASCII characters (e.g. `openssl rand -hex 32`). Required for a non-loopback bind or `MCP_ALLOW_ANY_ORIGIN=true`. |
| `MCP_HTTP_ALLOW_UNAUTHENTICATED` | `false` | Serve `/mcp` without a token on a non-loopback bind or with `MCP_ALLOW_ANY_ORIGIN` (logs a warning). Only when access is restricted by other means. |
| `MCP_MAX_BODY_BYTES` | `10485760` | Largest accepted request body; larger bodies get 413. |
| `MCP_ALLOWED_ORIGINS` | localhost origins | Comma-separated exact `Origin` values allowed. |
| `MCP_ALLOW_ANY_ORIGIN` | `false` | Allow any `Origin`; requires `MCP_HTTP_TOKEN`. |
| `MCP_ALLOWED_HOSTS` | see below | Comma-separated host names accepted in the `Host` header. |
| `MCP_AUTH_FAILURE_LIMIT` | `20` | Failed authentications per client address and window before further failures get 429; `0` disables. |
| `MCP_AUTH_FAILURE_WINDOW_MS` | `60000` | Window for the limit above. |
| `SEVERA_TIMEOUT_MS` | `30000` | Upstream request timeout (1-600000 ms). |

The server refuses to start when it would expose `/mcp` without a token: a
non-loopback bind or `MCP_ALLOW_ANY_ORIGIN=true` without `MCP_HTTP_TOKEN`
(unless `MCP_HTTP_ALLOW_UNAUTHENTICATED=true`). Invalid numbers or booleans in
these variables also stop it at startup instead of being ignored. On a loopback
bind, only `localhost`, `127.0.0.1`, `[::1]` or the bind address are accepted
in the `Host` header (DNS-rebinding protection); set `MCP_ALLOWED_HOSTS` to
change this. `GET /healthz` answers without authentication.
