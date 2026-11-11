# Publish an A2A Agent Card

> AIPUSH agent skill · Category: Agent Interfaces · Slug: `a2a-agent-card`

The Agent Card tells other agents who you are, which skills you offer and how to reach you.

## Why it matters

The Agent Card tells other agents who you are, which skills you offer and how to reach you.

## How to detect

Request `https://YOURDOMAIN/.well-known/agent-card.json` (HTTP 200, JSON with `name`, `version` and a non-empty `skills`). AIPUSH scores this check only when the site declares the capability; otherwise it reports not applicable.

## How to implement

Only if you run an A2A agent: serve `/.well-known/agent-card.json` with name, version and a skills[] list that match the running agent. Do not publish a card for an agent that does not exist.

Serve `/.well-known/agent-card.json`:

```json
{ "name": "YOURSITE", "version": "1.0.0", "skills": [ { "id": "search", "name": "Search" } ] }
```

## How to verify

`curl -s https://YOURDOMAIN/.well-known/agent-card.json | jq '.name, .version, (.skills | length)'` returns your values.

## References

- https://a2a-protocol.org/latest/specification/

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
