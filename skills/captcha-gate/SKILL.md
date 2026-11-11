# Know whether a CAPTCHA blocks agents

> AIPUSH agent skill · Category: Agent Discovery · Slug: `captcha-gate`

CAPTCHA and challenge scripts on public pages stop most AI agents from reading content or signing up.

## Why it matters

Agents cannot solve human challenges. Knowing where one sits tells you which flows need an agent-friendly alternative. This check is informational and does not change the score.

## How to detect

Fetch the homepage HTML and look for reCAPTCHA, hCaptcha, Cloudflare Turnstile or Cloudflare challenge script markers.

## How to implement

Keep CAPTCHAs off public content pages. If sign-up needs one, offer an alternative for agents such as an API key, OAuth client credentials or a verified-bot allowlist.

## How to verify

`curl -s https://YOURDOMAIN/ | grep -ciE "recaptcha|hcaptcha|turnstile|challenge-platform"` prints `0` when no gate is present.

## References

- https://developers.cloudflare.com/turnstile/

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
