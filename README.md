# batterydocs

Published product documentation search, page reads and full-text references, rebuilt. batterydocs is a local forwarding client for the hosted MCP service at freebatteryfactory.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`list_products`** — List the Free Battery Factory products whose documentation is hosted here, each with a one-line blurb, current docs version, and canonical URLs.
- **`search_docs`** — Full-text search across the product documentation. Required: `query`.
- **`get_doc`** — Fetch a single documentation page as Markdown, given a product id and a page slug (both come from list_products / search_docs results, or a doc URL like /liteship/overview). Required: `product`, `slug`.
- **`get_llms_full`** — Return a link to the complete, source-linked agent reference (llms-full.txt) for a product — its entire prose, API surface, and examples in one document. Required: `product`.
- **`describe_page_dimensions`** — Describe the adaptive dimensions of this site's pages: each named layout regime, the states it can occupy, and the signal and thresholds it is carved from.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/batterydocs mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "batterydocs": {
      "command": "npx",
      "args": ["-y", "@reneturcios/batterydocs", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/batterydocs
docker run --rm ghcr.io/cloudcorprecords/batterydocs list_products '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
batterydocs list_products '{}'
batterydocs search_docs '{"query":"test query"}'
batterydocs --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `BATTERYDOCS_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://freebatteryfactory.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so batterydocs sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `batterydocs error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
