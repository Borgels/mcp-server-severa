# mcp-server-severa

A [Model Context Protocol](https://modelcontextprotocol.io) server for the Visma Severa REST API. It lets Claude, or any other MCP-capable assistant, answer questions about customers, projects, hours, fees, travel expenses, invoices and resource allocations in Severa, and, when writes are turned on, make changes through a prepare-and-commit flow.

This is an independent, unofficial project. It is not developed, endorsed or supported by Visma or Visma Severa.

> "Visma" and "Severa" are referenced only to describe what this server talks
> to. You need your own Severa REST API credentials, and use of the API is
> subject to Visma's own terms.

- **Reads by default.** Changes require explicit opt-in, a prepared and signed request, a business reason and, optionally, a policy file.
- **The whole API within reach.** Curated tools cover daily work, and every other read operation in Severa's OpenAPI catalog can be found and called.
- **Built to be run for others.** Credentials come only from the environment or the host, never from tool arguments, and are kept out of errors, logs and results.

## What you can ask

The answers below are shortened. The company, projects and numbers are made up.

**"How is the Harbour Website project doing?"**
> 412 of 520 budgeted hours used, 268,000.00 invoiced of 340,000.00. Two phases are open: Testing and Launch.

Uses `severa_project_overview`.

**"How many hours did the design team log last week, per project?"**
> 186 hours in total: Harbour Website 74, Nordic Rail app 61, internal 51.

Uses `severa_search_workhours`.

**"Which invoices are still unpaid?"**
> 7 invoices for 412,350.00 in total. The oldest, to Fjord Logistics, is 38 days past due.

Uses `severa_search_invoices`.

**"Who is booked on what next week?"**
> 9 people have allocations. Anna and Jonas are both booked at 100 % on Nordic Rail app; Mikkel has nothing booked.

Uses `severa_search_resource_allocations`.

**"Update the phone number of the customer Westside Dental."**
> Prepared: a change of the phone number on Westside Dental. Committed after the hash was confirmed.

Uses `severa_prepare_request` and `severa_commit_prepared_request`.

## What it covers

| Area | What the assistant can do |
|---|---|
| Customers and contacts | Search and read |
| Projects | Search and read, with an overview of phases, members, hours, fees, invoices, travel and files |
| Hours, fees and travel | Search work hours, time entries, fees and travel expenses |
| Invoices | Search invoices |
| People and resources | Users, activities and resource allocations |
| Files, settings and organization | Search files, settings and reference data; read the organization |
| Everything else | Find any operation in the OpenAPI catalog and read it; prepare and commit governed writes |

Every tool and the write flow are in [docs/tools.md](docs/tools.md) and [docs/configuration.md](docs/configuration.md#write-policy).

## Quick start

Requires Node.js 22 or later and Severa REST API credentials (created in Severa under the REST API settings). Build from source:

```bash
git clone https://github.com/borgels/mcp-server-severa.git
cd mcp-server-severa
npm ci
npm run build
# the stdio server is then: node dist/transports/stdio.js
```

Claude Code:

```bash
claude mcp add severa \
  --env SEVERA_CLIENT_ID=<client id> --env SEVERA_CLIENT_SECRET=<client secret> \
  --env SEVERA_SCOPE="customers:read projects:read invoices:read hours:read settings:read" \
  -- node /path/to/mcp-server-severa/dist/transports/stdio.js
```

For Claude Desktop, Cursor and other clients, the optional settings, writes and the HTTP transport, see [docs/configuration.md](docs/configuration.md).

## Security in short

- Every caller acts with the configured Severa credentials. Use the narrowest scope that works, and put per-user access control in a gateway in front of the server.
- Credentials are only sent to the configured Severa address (redirects are never followed) and are redacted from errors.
- Writes are off unless enabled, and every commit needs a signed, unexpired prepared request with a matching hash.
- Text from Severa is treated as data. Customers, users and hours contain personal data, which reaches the language model your client uses.

More in [docs/security.md](docs/security.md). Report vulnerabilities as described in [SECURITY.md](SECURITY.md).

## Documentation

- [docs/tools.md](docs/tools.md): scope and every tool.
- [docs/configuration.md](docs/configuration.md): credentials, client configuration, the write policy and the HTTP transport.
- [docs/security.md](docs/security.md): security, audit and the security model.
- [docs/embedding.md](docs/embedding.md): running the tools inside your own application (`./gateway`).
- [docs/development.md](docs/development.md): live smoke tests.
- [CHANGELOG.md](CHANGELOG.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## License

The code is source-available under the [Functional Source License, Version 1.1, ALv2 Future License](LICENSE) (FSL-1.1-ALv2).

In plain words:

- **Allowed:** reading the code, running it, changing it, using it inside your own organisation (also commercially), using it for non-commercial education and research, and contributing changes back.
- **Not allowed:** making it, or something built from it, available to others as a commercial product or service that competes with it, for example a hosted service with the same functionality.
- **Becomes Apache-2.0:** each version is also licensed under the Apache License 2.0 from two years after it is released.
- **Earlier versions:** versions released before 0.5.0 were licensed under Apache-2.0 and remain so.

The terms in [LICENSE](LICENSE) are what apply; this summary does not replace them. See also [NOTICE](NOTICE).
