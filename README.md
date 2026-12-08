# seeddraw

Seeded fair randomness: dice, coin flips, random integers, list picks and shuffles, reproducible. seeddraw is a local forwarding client for the hosted MCP service at tools.intoperson.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`roll_dice`** — Roll 1 to 100 dice with 2 to 1000 sides each (default one six-sided die).
- **`flip_coin`** — Flip a fair coin 1 to 100 times.
- **`random_integer`** — Integers from min to max inclusive, 1 to 1000 of them, with or without repeats. Required: `min`, `max`.
- **`pick_from_list`** — Pick 1 or more items from a list of up to 1000, each equally likely. Required: `items`.
- **`shuffle_list`** — Put up to 1000 items in a random order; every order is equally likely. Required: `items`.
- **`prismtect_number`** — A personal two-digit number from the Prismtect glass prism, for a user who asks for a lucky number, a number of their own or a number for today.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/seeddraw mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "seeddraw": {
      "command": "npx",
      "args": ["-y", "@reneturcios/seeddraw", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/seeddraw
docker run --rm ghcr.io/cloudcorprecords/seeddraw roll_dice '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
seeddraw roll_dice '{}'
seeddraw flip_coin '{}'
seeddraw --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://tools.intoperson.com/mcp/random`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so seeddraw sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `seeddraw error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 6 tools.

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
