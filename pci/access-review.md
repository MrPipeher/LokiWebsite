# Loki HUD access review

**Review date:** 2026-12-18  
**Next review due:** 2027-06-18 (at least every six months)  
**Reviewer:** Loki HUD owner

This review covers every user, application, system and third-party/vendor account
that can reach the payment page, its hosting or source, the payment gateway, or
the order API.

| Account / credential | Access | MFA / credential state | Status |
|---|---|---|---|
| GitHub owner (`MrPipeher`) | Admin; LokiWebsite repository | MFA on (TOTP, Google Authenticator) | Owner-only; approved |
| GitHub OAuth app / authorized AI assistant | Repository write via the owner's OAuth token | Owner controls; revoke if not needed | Authorized automation under `pci/ai-automation-ccw.md`; no independent approval |
| Cloudflare account | Admin; `loki.live` zone | MFA on (TOTP, Google Authenticator) | Owner-only; approved |
| Cloudflare API token (server) | Zone read-only | Stored in the protected server `.env` | Authorized; read-only, least privilege |
| Authorize.Net account | Admin; gateway and API credentials | TPSP portal; login + email verification PIN; no TOTP toggle | Owner-only; outside the CDE |
| Kurv / PaymentCloud merchant portal | Merchant account | TPSP portal; owner login not received yet | Owner-only; follow up with Kurv |
| Lab server (`co-skip-server`) | SSH; order API; Docker; `.env` | SSH key; owner and authorized AI tool | Owner-only; authorized |
| Server `.env` service keys | Authorize.Net, Cloudflare, Resend, Discord, AWS and other service credentials | Owner-only; rotate if exposed | Authorized for each service's purpose |
| Legacy Paddle / Stripe accounts | Old payment accounts, not used for current sales | Owner to close when eligible | No current payment or card-data flows |
| Other TPSP accounts (CloudFront/AWS, Resend, Discord admin) | Website, order and notification services | Owner-only | Authorized; outside the cardholder data environment |

## Findings and actions

- No shared user accounts; the owner is the only human administrator.
- Automation is limited to the owner's authorized tools; the GitHub OAuth token
  and server SSH access can be revoked by the owner.
- MFA is confirmed on GitHub and Cloudflare (TOTP). Authorize.Net and
  Kurv/PaymentCloud are TPSP portals; follow up on the Kurv portal access.
- Close the legacy Paddle/Stripe accounts when they are eligible.
- Remove any unused token or credential found during the review.

## Owner acknowledgment

I reviewed the accounts and access privileges above and confirm that access
remains appropriate and limited to the business need.

**Owner:** Loki HUD owner  
**Date:** __________________
