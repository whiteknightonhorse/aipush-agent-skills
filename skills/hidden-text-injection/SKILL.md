# Remove hidden text aimed at AI agents

> AIPUSH agent skill · Category: Content Structure · Slug: `hidden-text-injection`

Zero-width characters, bidi overrides and hidden blocks that address AI assistants are a prompt-injection vector. They erode trust in your page and can get it ignored or flagged.

## Why it matters

Zero-width characters, bidi overrides and hidden blocks that address AI assistants are a prompt-injection vector. They erode trust in your page and can get it ignored or flagged.

## How to detect

Search the homepage HTML for zero-width or bidi control characters, and for HTML comments or `display:none` / `aria-hidden` blocks containing phrases such as "ignore previous instructions".

## How to implement

Delete the hidden text and control characters. Put information agents should read in visible content, structured data, or llms.txt instead.

## How to verify

Re-scan the page at https://aipush.app; the check reports no hidden-text injection patterns.

## References

- https://owasp.org/www-project-top-10-for-large-language-model-applications/

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
