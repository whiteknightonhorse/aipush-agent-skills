# Publish an ARD AI catalog manifest

> AIPUSH agent skill · Category: Agent Discovery · Slug: `ard`

An ARD (Agent Resource Discovery) manifest is one JSON file that lists the agents, MCP servers and APIs your site offers.

## Why it matters

Agents that find the manifest learn every machine-readable entry point without crawling pages or guessing paths.

## How to detect

Request `https://YOURDOMAIN/.well-known/ai-catalog.json`. It must be JSON with `specVersion`, `host.displayName`, `host.identifier` and a non-empty `entries[]` where each entry has a `type` and exactly one of `url` or `data`. The manifest may also be advertised by an `Agentmap:` line in robots.txt, a `<link rel="ai-catalog">` element on the homepage, or a TXT record at `_catalog._agents.YOURDOMAIN`.

## How to implement

Serve `/.well-known/ai-catalog.json` as `application/json`:

```json
{
  "specVersion": "1.0",
  "host": { "displayName": "YOURSITE", "identifier": "YOURDOMAIN" },
  "entries": [
    { "type": "mcp", "url": "https://YOURDOMAIN/mcp" },
    { "type": "openapi", "url": "https://YOURDOMAIN/openapi.json" }
  ]
}
```

Optionally add `<link rel="ai-catalog" href="/.well-known/ai-catalog.json">` to the homepage head.

## How to verify

`curl -s https://YOURDOMAIN/.well-known/ai-catalog.json | jq ".specVersion, .host, (.entries | length)"` prints the three values.

## References

- https://github.com/ards-project/ard-spec

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
