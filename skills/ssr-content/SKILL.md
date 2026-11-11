# Serve real content in the initial HTML

> AIPUSH agent skill · Category: Content Structure · Slug: `ssr-content`

Many AI crawlers and agents do not run JavaScript. A page that renders its text client-side looks empty to them.

## Why it matters

Many AI crawlers and agents do not run JavaScript. A page that renders its text client-side looks empty to them.

## How to detect

Fetch the homepage without running JavaScript (`curl -s https://YOURDOMAIN/`). The HTML should contain at least 200 visible words and not be an empty app shell.

## How to implement

Render the page text on the server (SSR, static generation or prerendering) so the first HTML response already contains the headline, body copy and links. Client-side JavaScript may enhance the page but must not be the only source of its content.

## How to verify

Re-scan the page at https://aipush.app; the check reports at least 200 visible words in the server-rendered HTML.

## References

- https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
