# Development

See also [CONTRIBUTING.md](../CONTRIBUTING.md).

## Live Smoke Tests

The normal test suite uses mocks and catalog checks. With real Severa
credentials in environment variables, you can run live read-only smoke tests:

```sh
npm run smoke:live
npm run smoke:live:broad
```

`smoke:live:broad` uses an in-memory MCP client/server transport, calls the
registered tools across the main Severa domains, and only exercises write
support through dry-run preparation and disabled-commit rejection. It does not
enable writes, does not call live commit operations, and prints shape summaries
instead of raw business records.
