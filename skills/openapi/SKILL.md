# Publish an OpenAPI document

> AIPUSH agent skill · Category: Agent Interfaces · Slug: `openapi`

An OpenAPI description lets agents discover and call your API operations without guessing.

## Why it matters

An OpenAPI description lets agents discover and call your API operations without guessing.

## How to detect

Request `https://YOURDOMAIN/openapi.json` (HTTP 200, JSON with an `openapi` or `swagger` version and a non-empty `paths`).

## How to implement

Serve `/openapi.json`:

```json
{ "openapi": "3.1.0", "info": { "title": "YOURSITE", "version": "1.0.0" }, "paths": { "/api/items": { "get": { "responses": { "200": { "description": "OK" } } } } } }
```

## How to verify

`curl -s https://YOURDOMAIN/openapi.json | jq '.openapi, (.paths | keys)'` returns the version and your paths.

## References

- https://spec.openapis.org/oas/latest.html

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
