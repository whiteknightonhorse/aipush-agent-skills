# Publish llms-full.txt

> AIPUSH agent skill · Category: Agent Discovery · Slug: `llms-full-txt`

llms-full.txt is the companion file that carries the full Markdown text of the pages listed in llms.txt.

## Why it matters

An agent can load your documentation in a single request instead of crawling many pages, which saves tokens and avoids partial reads.

## How to detect

Request `https://YOURDOMAIN/llms-full.txt`: HTTP 200 with a non-empty text body that is not an HTML page. This check is informational and does not change the score.

## How to implement

Serve `/llms-full.txt` as `text/plain` or `text/markdown`. Concatenate the Markdown of the pages linked from `/llms.txt`, each starting with its own heading. Keep the file to roughly 1 MB so it is not truncated by crawlers.

## How to verify

`curl -si https://YOURDOMAIN/llms-full.txt | head` shows HTTP 200 and Markdown text, not `<!doctype html>`.

## References

- https://llmstxt.org/

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
