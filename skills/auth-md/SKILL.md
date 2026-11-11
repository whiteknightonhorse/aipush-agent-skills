# Publish auth.md

> AIPUSH agent skill · Category: Identity & Auth · Slug: `auth-md`

auth.md gives agents a readable description of how to authenticate with your service.

## Why it matters

auth.md gives agents a readable description of how to authenticate with your service.

## How to detect

Request `https://YOURDOMAIN/auth.md` (HTTP 200, Markdown, not HTML, with an H1 containing `auth.md`).

## How to implement

Serve `/auth.md` as Markdown:

```markdown
# auth.md

Describe how agents obtain and present credentials.
```

## How to verify

`curl -s https://YOURDOMAIN/auth.md | head -1` prints a heading containing `auth.md`.

## References

- https://github.com/workos/auth.md

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
