# Publish security.txt

> AIPUSH agent skill · Category: Identity & Auth · Slug: `security-txt`

security.txt tells researchers and agents where to report vulnerabilities.

## Why it matters

security.txt tells researchers and agents where to report vulnerabilities.

## How to detect

Request `https://YOURDOMAIN/.well-known/security.txt` (HTTP 200, plain text with a `Contact:` field).

## How to implement

Serve `/.well-known/security.txt`:

```
Contact: mailto:security@YOURDOMAIN
Expires: 2027-12-31T23:59:59Z
```

## How to verify

`curl -s https://YOURDOMAIN/.well-known/security.txt | grep -i '^Contact:'` returns your contact.

## References

- https://www.rfc-editor.org/rfc/rfc9116

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
