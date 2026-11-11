# Publish a valid llms.txt

> AIPUSH agent skill · Category: Agent Discovery · Slug: `llms-txt`

llms.txt is a Markdown file at the site root that gives language models a curated map of the pages worth reading.

## Why it matters

Without it a model has to guess which pages matter. A short, accurate map improves what assistants quote and link.

## How to detect

Request `https://YOURDOMAIN/llms.txt`: HTTP 200, not an HTML page, an H1 title on a `# ` line, and at least one Markdown link `[title](url)`.

## How to implement

Serve `/llms.txt` as `text/plain` or `text/markdown`:

```markdown
# YOURSITE

> One-sentence summary of what the site is for.

## Docs

- [Getting started](https://YOURDOMAIN/docs/start): Install and first steps
- [API reference](https://YOURDOMAIN/docs/api): Endpoints and errors
```

Use absolute URLs on your own origin, one `- [title](url): description` line per page, and no duplicate URLs.

## How to verify

`curl -si https://YOURDOMAIN/llms.txt | head -20` shows HTTP 200, a text content type and the H1 on the first line.

## References

- https://llmstxt.org/

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
