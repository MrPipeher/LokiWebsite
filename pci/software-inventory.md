# Loki HUD payment page software inventory

**Effective:** 2026-12-18  
**Owner:** Loki HUD (sole proprietor)

## Custom software

| Component | Purpose | Location / notes |
|---|---|---|
| `checkout.html` | Payment page: plan summary, billing form, Accept.js tokenization, order submission | `~/loki-website`; the page does not receive account data |
| Inline checkout script | Renders the plan, fetches gateway configuration, calls Accept.js, submits the opaque token | Inline in `checkout.html`; inventoried as an inline script in `scriptlock.lock.yaml` |
| LokiWebsite static site | Main site, success/manage/legal pages | `~/loki-website`; not the payment page and does not receive account data |
| Loki order/payment API | Receives the payment nonce from the checkout and submits it to Authorize.Net; calculates prices server-side | `~/loki-server`; does not store or process cardholder data or SAD |

## Third-party scripts on the payment page

| Script | Provider | Purpose |
|---|---|---|
| `https://js.authorize.net/v1/Accept.js` | Authorize.Net / CyberSource | Payment tokenization |
| `https://js.authorize.net/v1/AcceptCore.js` | Authorize.Net / CyberSource | Core library loaded by Accept.js |
| `https://unpkg.com/@phosphor-icons/web` | Unpkg / Phosphor | Checkout UI icons |

`scriptlock.lock.yaml` is the authoritative script inventory. Each entry records
the owner, justification, integrity policy, approver and approval date. A
Cloudflare Web Analytics beacon previously injected into the page was disabled
and removed on 2026-12-18.

## Third-party services

| Service | Role |
|---|---|
| GitHub Pages | Static web hosting for the payment page |
| Cloudflare | DNS, TLS, CDN and the Cloudflare managed ruleset (WAF) |
| Authorize.Net / CyberSource | Payment gateway and card-data tokenization |
| Kurv / PaymentCloud | Merchant account and payment processing |

These TPSPs are responsible for the controls they provide. The owner reviews
their PCI DSS attestations at least annually. No merchant-managed server or
database is in the payment-page cardholder data environment.
