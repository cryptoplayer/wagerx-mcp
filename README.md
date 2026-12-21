# WagerX MCP — Casino Evidence & Regulatory Intelligence

A hosted, read-only Model Context Protocol (MCP) service for AI assistants and developers. Retrieve recorded crypto-casino audit evidence, source-linked regulatory research, MCP/A2A directory information and editorial racing data.

[![Smithery listing](https://smithery.ai/badge/wagerxio/Crypto-casinos)](https://smithery.ai/servers/wagerxio/Crypto-casinos)

- **MCP endpoint:** https://wagerx.io/mcp
- **Transport:** Streamable HTTP; public read-only access requires no API key.
- **Documentation:** https://wagerx.io/agent-gateway
- **A2A endpoint:** https://wagerx.io/a2a
- **A2A agent card:** https://wagerx.io/.well-known/agent.json
- **Official MCP Registry name:** `io.github.cryptoplayer/crypto-casinos`

## What this repository contains

This repository provides connection instructions and a Gemini CLI extension for the hosted WagerX service. It is **not the source code of the hosted MCP server**. You do not need to clone it or run a Python server to connect.

WagerX records human-run casino tests where available, including deposits, withdrawals, support interactions and KYC observations. Coverage also includes pending tests and records with missing measurements. **A listing does not mean a completed real-money test, and an unknown measurement is not zero.** The service retrieves recorded evidence; it does not perform a fresh casino test on request.

## Quickstart

### Claude Code

Add the remote server:

```sh
claude mcp add --transport http wagerx https://wagerx.io/mcp
```

Then ask:

> What does the latest recorded Rainbet test show? Include the evidence date, deposit, withdrawal, support, KYC observation and source link. Keep unknown measurements explicit.

### Other MCP clients

In a client that supports remote Streamable HTTP, add `https://wagerx.io/mcp` as a remote MCP server. Authentication is not required for public read-only tools. The exact interface, configuration keys and feature eligibility depend on the client and version.

For clients that accept this URL-based configuration:

```json
{
  "mcpServers": {
    "wagerx": {
      "url": "https://wagerx.io/mcp"
    }
  }
}
```

If your client supports only stdio, a third-party bridge is an option:

```json
{
  "mcpServers": {
    "wagerx": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://wagerx.io/mcp"]
    }
  }
}
```

The bridge requires Node.js/npm and downloads and runs the separate `mcp-remote` package. Review that package before use; native remote HTTP access does not require it.

## Available tools

The live `tools/list` response is the source of truth for current tools and input schemas.

| Tool | Purpose |
| --- | --- |
| `check_casino` | Retrieve one casino's recorded audit findings, evidence dates, status, limitations and review link. |
| `compare_casinos` | Compare recorded evidence for 2–5 casinos. |
| `latest_audits` | Retrieve the latest recorded audit evidence; missing measurements remain unknown. |
| `list_casinos` | Discover casino coverage and audit status. |
| `top_casinos` | Retrieve audit-score rankings restricted to completed real-money tests, subject to returned limitations. |
| `new_casinos` | Retrieve newer additions, including records still mid-audit. |
| `long_running_casinos` | Explore documented launch years and operating-history caveats; not a safety ranking. |
| `best_bonuses` | Retrieve recorded bonus terms, including wagering and cashout restrictions. |
| `regulatory_intelligence` | Find source-linked jurisdiction and enforcement research, with explicit availability limits. |
| `casino_requirements` | Preserve complete country, VPN, KYC and licensing questions; return evidence, unknowns or authority referrals. |
| `country_recommendations` | Screen completed reviews against recorded country restrictions; not proof of local authorization or resident acceptance. |
| `find_agentic_services` | Look up MCP/A2A products, endpoints, provenance and recorded evidence status; does not execute providers' tools. |
| `get_agentic_stats` | Retrieve aggregate catalog, endpoint or activity statistics; request counts are not unique agents. |
| `racing_intelligence` | Retrieve sports-only racing research from an editorial snapshot, not live timing. |

For country questions involving VPNs, KYC or licensing, use `casino_requirements` with the **complete question** rather than dropping constraints. If required local licensing is unclear, seek clarification and refer to the official gambling authority rather than recommending unlicensed play.

## Try the protocol with curl

These are request examples, not cached test results. The public endpoint is stateless; normal MCP clients handle initialization and subsequent calls for you.

### 1. Initialize

```sh
curl -sS https://wagerx.io/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"readme-example","version":"1.0.0"}}}'
```

### 2. Send the initialized notification

```sh
curl -sS https://wagerx.io/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","method":"notifications/initialized"}'
```

### 3. Discover tools

```sh
curl -sS https://wagerx.io/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

### 4. Retrieve recorded casino evidence

```sh
curl -sS https://wagerx.io/mcp \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"check_casino","arguments":{"name":"Duelbits"}}}'
```

## Evidence and signed tool results

- Use the record's test/evidence date. An editorial update or response-generation time is not a new live test.
- Keep deposit amounts, withdrawal amounts, withdrawal processing times and support response times separate.
- Read `evidence_state`, `claims`, `evidence` and all returned limitations. Missing or stale data must stay explicit.
- Personal editorial stars and methodology-based audit scores are different assessments; do not substitute one for the other.
- Successful withdrawals do not guarantee future payouts. An untriggered KYC check is not a permanent no-document policy.

Tool-result envelopes contain `data` and an Ed25519 `proof`. The proof covers the canonical serialization of `data`; protocol discovery responses such as `initialize` and `tools/list` are not signed tool-result envelopes.

Public verification key and serialization notes: https://wagerx.io/.well-known/wagerx-signing.json

A valid signature supports origin and integrity of the signed data. It does **not** establish that a claim is correct, current, safe or independently verified.

## Privacy, access and responsible use

- Public read-only calls require no API key, but rate limits and country restrictions apply.
- Tool arguments are sent to WagerX. Requests may be logged; read-only does not mean private or unlogged.
- Never submit passwords, wallet seed phrases, private keys, account documents or unnecessary personal information.
- These tools do not place bets, execute trades or move funds. A directory lookup does not connect to or authorize another provider.
- Licensing claims, operator availability and completed tests do not establish local authorization. Never use VPN observations as permission to hide a location or bypass restrictions.
- WagerX may earn affiliate commissions. Findings are research, not legal advice or a safety guarantee.
- Gambling research is for adults of legal age. Gambling involves risk and should remain entertainment.

[Responsible gambling](https://wagerx.io/responsible-gambling) · [Evidence methodology](https://wagerx.io/methodology/how-we-score)

## Troubleshooting

- **Cannot connect:** check the HTTPS endpoint and whether your client supports remote Streamable HTTP. Do not configure the endpoint as a local executable.
- **Rate limited:** tool traffic is subject to a 30-request-per-minute per-IP limit plus other service protections. Discovery has separate limits. Reuse capability lists rather than polling continuously, and respect returned retry guidance.
- **HTTP 200 but no usable result:** inspect JSON-RPC `error`, tool `isError` and the returned evidence state. HTTP success alone is not evidence of a successful lookup.
- **Missing record or measurement:** report it as unavailable or unknown; do not invent a value or imply that a new test occurred.
- **Country restriction or access denied:** do not bypass the restriction. Refer to the returned explanation and official sources.

For connection problems, open a [GitHub issue](https://github.com/cryptoplayer/wagerx-mcp/issues). Remove personal information and credentials before posting logs.

## Gemini CLI extension

Install the native remote extension:

```sh
gemini extensions install https://github.com/cryptoplayer/wagerx-mcp
```

Review the extension permissions, restart your Gemini CLI session and inspect `/mcp` to confirm discovery. The extension uses Streamable HTTP directly (`httpUrl`); it does not install a local server, run shell hooks, require an API key or enable automatic tool approval.

Read [GEMINI.md](GEMINI.md) for the research, privacy and licensing boundaries. This is a Gemini CLI extension, not a claim of availability in the consumer Gemini app.

Gallery discovery depends on Google validating and indexing this repository. Installing or tagging it is not a Google endorsement or proof of a completed model-driven test.

## Licensing and data reuse

This documentation update does not add or change a software or content licence. Availability of the hosted endpoint is not a blanket grant to republish its data. For reuse or licensing questions, contact WagerX at wagerxio@gmail.com.

<!-- clauderules-verify:M12fCiaTPlbNcFNfKVsZUESG -->
