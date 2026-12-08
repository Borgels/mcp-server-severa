# Tools

TypeScript MCP server for the Visma Severa REST API. It is intentionally boring
good: typed, documented, read-first, policy-aware, credential-sane, and
audit-friendly.
## Scope

The server exposes Severa through three layers:

- Curated MCP tools for customers, projects, invoices, hours, fees, travel,
  resource allocations, users, activities, files, organization data, and
  settings/reference data.
- Discovery tools backed by Severa OpenAPI v1.0, currently indexing 534
  operations and 384 schemas.
- A guarded REST read tool and a dry-run + commit flow for governed writes.

Default install mode is read-first. Write commits require explicit environment
opt-in, a prepared request hash, a business reason, an idempotency key for the
audit trail, and optional policy-file approval. DELETE operations additionally
require `allowDeletes=true` in the policy file.
## Start Here

Ask the MCP client to call:

- `severa_search_capabilities` to find tools, OpenAPI operations, scopes, and
  schemas.
- `severa_check_connection` to verify credentials.
- `severa_auth_context` to see auth method and token metadata.
- `severa_get_schema` to inspect a request/response model before preparing a
  write.

## Main Tools

Discovery:

- `severa_search_capabilities`
- `severa_get_capability`
- `severa_get_schema`
- `severa_check_connection`
- `severa_auth_context`

Curated reads:

- `severa_search_customers`, `severa_get_customer`, `severa_search_contacts`
- `severa_search_projects`, `severa_get_project`, `severa_project_overview`
- `severa_search_invoices`
- `severa_search_workhours`, `severa_search_time_entries`
- `severa_search_fees`, `severa_search_travel_expenses`
- `severa_search_resource_allocations`
- `severa_search_users`, `severa_search_activities`
- `severa_search_files`
- `severa_search_settings`
- `severa_get_organization`

Long-tail coverage:

- `severa_rest_read`

Governed writes:

- `severa_prepare_request`
- `severa_commit_prepared_request`

`severa_rest_read` is not arbitrary HTTP. It only calls read operations from the
generated Severa OpenAPI catalog. Documented read-style `POST` endpoints, such
as resource allocation criteria search, are allowed; normal writes are rejected.
