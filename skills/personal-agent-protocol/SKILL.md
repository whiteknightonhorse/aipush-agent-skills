# Publish a Personal Agent Protocol manifest

> AIPUSH agent skill · Category: Identity & Auth · Slug: `personal-agent-protocol`

The manifest lets personal agents discover how to act on behalf of a user with your organization.

## Why it matters

The manifest lets personal agents discover how to act on behalf of a user with your organization.

## How to detect

Request `https://YOURDOMAIN/.well-known/poppy.json` (HTTP 200, JSON with `protocol_version` and `organization.domain` equal to your host).

## How to implement

Serve `/.well-known/poppy.json`:

```json
{ "protocol_version": "1.0", "organization": { "domain": "YOURDOMAIN" } }
```

## How to verify

`curl -s https://YOURDOMAIN/.well-known/poppy.json | jq .organization.domain` returns your host.

## References

- https://github.com/personal-agent-protocol/personal-agent-protocol

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
