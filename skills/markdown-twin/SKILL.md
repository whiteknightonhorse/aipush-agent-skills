# Serve a Markdown twin of your pages

> AIPUSH agent skill · Category: Agent Interfaces · Slug: `markdown-twin`

A Markdown twin gives agents a clean, token-cheap copy of a page without HTML boilerplate.

## Why it matters

A Markdown twin gives agents a clean, token-cheap copy of a page without HTML boilerplate.

## How to detect

Request `https://YOURDOMAIN/index.md` (HTTP 200, `Content-Type: text/markdown`), or look for `<link rel="alternate" type="text/markdown">` in the homepage `<head>`.

## How to implement

Serve `/index.md` as `text/markdown` and advertise it:

```html
<link rel="alternate" type="text/markdown" href="/index.md">
```

## How to verify

`curl -sI https://YOURDOMAIN/index.md` returns `200` and `content-type: text/markdown`.

## References

- https://llmstxt.org/

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
