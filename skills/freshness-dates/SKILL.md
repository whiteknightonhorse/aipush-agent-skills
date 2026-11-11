# Publish machine-readable dates

> AIPUSH agent skill · Category: Content Structure · Slug: `freshness-dates`

Answer engines prefer current sources. A machine-readable publish or modified date lets them judge how fresh your page is.

## Why it matters

Answer engines prefer current sources. A machine-readable publish or modified date lets them judge how fresh your page is.

## How to detect

Look in the homepage HTML for JSON-LD `datePublished` or `dateModified`, a `meta` tag such as `article:modified_time`, or a `<time datetime>` element.

## How to implement

Add at least one of:

```html
<meta property="article:modified_time" content="2026-01-15T09:00:00Z">
<time datetime="2026-01-15">January 15, 2026</time>
```

or `"dateModified": "2026-01-15"` inside your JSON-LD block. Update the value whenever the content changes.

## How to verify

`curl -s https://YOURDOMAIN/ | grep -iE 'dateModified|datePublished|article:modified_time|<time'` returns a match.

## References

- https://schema.org/dateModified
- https://ogp.me/#type_article

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
