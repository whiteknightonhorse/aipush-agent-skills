# Support x402 agent payments

> AIPUSH agent skill · Category: Commerce · Slug: `x402`

x402 lets AI agents pay for access to protected routes automatically over HTTP 402 — enabling pay-per-use APIs and content for autonomous agents.

## Why it matters

x402 lets AI agents pay for access to protected routes automatically over HTTP 402 — enabling pay-per-use APIs and content for autonomous agents.

## How to detect

AIPUSH reads declarations only and never calls a paid route. The check passes when the homepage itself answers HTTP 402 with x402 payment requirements, when an operation in `/openapi.json` has `x-payment-info.protocols` naming `x402` and a `402` response, or when `/.well-known/x402` lists `resources`.

## How to implement

Only if you charge agents per request: Add x402 middleware to protected routes with a facilitator URL and wallet address:

```js
import { paymentMiddleware } from '@x402/express';
app.use(paymentMiddleware({
  facilitatorUrl: 'https://facilitator.example',
  address: '0xYourWallet',
  routes: { '/api/premium': { price: '$0.01' } }
}));
```

Unpaid requests get a 402 with payment instructions agents can fulfil and retry.

Then declare the paid routes so agents find them without calling them: in `/openapi.json` give each paid operation `x-payment-info` with `protocols` naming `x402` and a `402` response, or list the route URLs in `/.well-known/x402` as `{ "version": 1, "resources": [...] }`. If your routes already answer 402, this declaration is the only missing part.

## How to verify

`curl -si https://YOURDOMAIN/api/premium` (no payment header) returns `402` with a `PAYMENT-REQUIRED` header (x402 v2); `curl -s https://YOURDOMAIN/openapi.json | grep -c x-payment-info` is at least 1.

## References

- https://www.x402.org/
- https://docs.x402.org/
- https://github.com/Merit-Systems/x402scan/blob/main/docs/DISCOVERY.md

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
