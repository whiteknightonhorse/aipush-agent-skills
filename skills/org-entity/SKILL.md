# Declare your Organization entity in JSON-LD

> AIPUSH agent skill · Category: Structured Data · Slug: `org-entity`

A named Organization entity with a URL or sameAs links tells answer engines who is behind the site and lets them connect it to other profiles.

## Why it matters

A named Organization entity with a URL or sameAs links tells answer engines who is behind the site and lets them connect it to other profiles.

## How to detect

Look for a JSON-LD node of type `Organization` (or a subtype) on the homepage with a `name` and a `url` or `sameAs`.

## How to implement

Add to the homepage:

```html
<script type="application/ld+json">{"@context":"https://schema.org","@type":"Organization","name":"YOURS","url":"https://YOURDOMAIN/","sameAs":["https://www.linkedin.com/company/YOURS"]}</script>
```

## How to verify

Validate the page with https://validator.schema.org and confirm an Organization item with name and url or sameAs.

## References

- https://schema.org/Organization

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
