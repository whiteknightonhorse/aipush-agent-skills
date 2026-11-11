# Advertise agents in DNS with DNSSEC (DNS-AID)

> AIPUSH agent skill · Category: Agent Discovery · Slug: `dns-aid`

DNS-AID publishes agent entry points as DNS records under the `_agents` label, so they can be found before any HTTP request.

## Why it matters

DNSSEC-validated records cannot be forged in transit, so an agent can trust where they point. This check is informational and does not change the score.

## How to detect

Query over DNS-over-HTTPS: SVCB records at `_index._agents.YOURDOMAIN` and `_mcp._agents.YOURDOMAIN` in ServiceMode (priority 1 or higher), or a TXT record at `_index._agents.YOURDOMAIN`. The check passes only when the resolver also reports the AD (authenticated data) flag.

## How to implement

Add records to your DNS zone and enable DNSSEC for it:

```
_index._agents.YOURDOMAIN. 300 IN SVCB 1 agents.YOURDOMAIN. alpn=h2
_mcp._agents.YOURDOMAIN.   300 IN SVCB 1 mcp.YOURDOMAIN. alpn=h2
```

## How to verify

`curl -s -H "accept: application/dns-json" "https://cloudflare-dns.com/dns-query?name=_mcp._agents.YOURDOMAIN&type=SVCB&do=1"` returns an Answer and `"AD": true`.

## References

- https://www.rfc-editor.org/rfc/rfc9460

---

Part of the [AIPUSH agent skills catalog](https://aipush.app/.well-known/agent-skills/index.json). Scan your site free at https://aipush.app.
