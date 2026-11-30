# Serve AI crawlers the same homepage

> AIPUSH agent skill · Category: Agent Discovery · Slug: `ai-ua-parity`

A CDN or WAF rule can block or challenge AI crawler user-agents while ordinary visitors get the page.

## Why it matters

If GPTBot or ClaudeBot receive an error or a challenge page, AI assistants cannot read your site and will not cite it.

## How to detect

Request the homepage with a GPTBot user-agent and a ClaudeBot user-agent and compare with a default request: the HTTP status class must match and the body must not be a bot-challenge page. A spoofed user-agent is not a verified bot; a WAF may treat real bots differently.

The analyzer also sends one control request to the same URL with the user-agent `AIPUSH-Probe/1.0 (+https://aipush.app/methodology)`, which is on no verified-bot list, and states one `edge_cause` per bot:

- `none`: the bot request received the page.
- `ai_named`: the bot request was refused and the control and browser requests received the page. A rule keyed to the bot name decides this: look for AI-bot or user-agent rules in your firewall or CDN and search your server logs for the bot name.
- `generic_bot`: the bot request and the control request were both refused and the browser request received the page. This is general bot protection, not a rule against AI bots; only your server logs show whether verified AI crawlers pass. It is a note, not a failed finding.
- `unknown`: the control request failed for a network reason.

## How to implement

In your WAF or bot-management product, allow the AI crawlers you want to be cited by. Verify real bots by published IP ranges or signed requests, not by the user-agent string, and exclude them from CAPTCHA and JavaScript challenges.

## How to verify

`curl -s -o /dev/null -w "%{http_code}\n" -A "Mozilla/5.0 (compatible; GPTBot/1.1; +https://openai.com/gptbot)" https://YOURDOMAIN/` returns the same status class as a plain `curl`.

## References

- https://platform.openai.com/docs/bots
- https://developers.cloudflare.com/bots/concepts/bot/verified-bots/

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
