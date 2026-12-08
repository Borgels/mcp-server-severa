# Security

Report vulnerabilities as described in [SECURITY.md](../SECURITY.md).

## Security And Audit

- The MCP server reads credentials from environment variables only; an
  embedded gateway takes them only from its options (see
  [Embedding](embedding.md#embedding-gateway)).
- `SEVERA_BASE_URL` must be `https://`; loopback `http://` is allowed for local
  mocks.
- Errors are our own texts with the HTTP status; Severa's response bodies,
  messages and request ids are never read into an error. Formatted errors also
  redact Authorization, client secrets, access tokens, refresh tokens, and
  token-like material.
- A successful answer that is not JSON (`application/json` or a `+json` type)
  is refused with a fixed text instead of being passed on as text.
- Optional JSONL audit logging stores hashed targets and hashed idempotency
  keys, not raw request bodies.
- The Streamable HTTP transport binds to `127.0.0.1` by default.
- The HTTP transport requires `MCP_HTTP_TOKEN` (bearer auth, compared in
  constant time) for any non-loopback bind; see [HTTP Transport](configuration.md#http-transport).
- GUID inputs are validated and URL-encoded before they are placed in request
  paths; raw request paths with query/fragment delimiters, percent-encoding,
  backslashes, or dot segments are rejected.
- Set `MCP_ALLOWED_ORIGINS` for browser-based local clients. Without it,
  loopback origins are allowed and other origins are rejected.
- `MCP_MAX_BODY_BYTES` defaults to `10485760` (10 MiB).

Security reports: security@borgels.com.
## Security model

- This server uses one shared upstream identity: every caller acts with the
  Severa client credentials or access token configured in the environment. It
  does not authenticate or distinguish end users itself.
- Per-user authentication and authorization belong in an identity-aware gateway
  in front of the HTTP transport, which holds `MCP_HTTP_TOKEN`.
- Tool access is not data access control: anyone who can call the tools can
  reach whatever the configured Severa credentials can reach. Use credentials
  with the narrowest scope that works.
- Upstream requests never follow redirects, so credentials are only sent to the
  configured API origin.
- The HTTP server does not terminate TLS. Put it behind a TLS-terminating proxy
  or keep it on a private network.
