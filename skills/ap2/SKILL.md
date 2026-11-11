# Declare the AP2 extension on your Agent Card

> AIPUSH agent skill · Category: Commerce · Slug: `ap2`

AP2 (Agent Payments Protocol) lets agents pay your store with verifiable user authorization.

## Why it matters

AP2 (Agent Payments Protocol) lets agents pay your store with verifiable user authorization.

## How to detect

Request `https://YOURDOMAIN/.well-known/agent-card.json` and look for an AP2 entry in `capabilities.extensions[]` with a role. Without an Agent Card AIPUSH reports this check as not applicable.

## How to implement

Only if you run an A2A agent that takes payments. Do not publish an Agent Card just to declare AP2. Add the extension to your A2A Agent Card:

```json
{ "capabilities": { "extensions": [ { "uri": "https://github.com/google-agentic-commerce/ap2/tree/v0.1", "params": { "roles": ["merchant"] } } ] } }
```

## How to verify

`curl -s https://YOURDOMAIN/.well-known/agent-card.json | jq '.capabilities.extensions'` lists the AP2 extension.

## References

- https://github.com/google-agentic-commerce/AP2

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
