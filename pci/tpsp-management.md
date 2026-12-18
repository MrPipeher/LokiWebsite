# Loki HUD third-party service provider management

**Effective:** 2026-12-18  
**Owner:** Loki HUD (sole proprietor)

## TPSP list

| TPSP | Service provided | PCI DSS responsibility |
|---|---|---|
| GitHub Pages | Static hosting of the payment page | Platform, physical, network and OS security for its hosting; its AOC |
| Cloudflare | DNS, CDN, TLS and the Cloudflare managed ruleset (WAF) | Network, TLS and WAF security for its platform; its AOC |
| Authorize.Net / CyberSource | Payment gateway and Accept.js tokenization | Card-data handling, gateway security and tokenization; its AOC |
| Kurv / PaymentCloud | Merchant account, acquirer and payment processing | Processing, settlement and its platform controls; its AOC |

## Responsibilities

**Loki HUD:** the SAQ A-EP; payment-page code and secure development; the script
inventory and weekly change/tamper monitoring (11.6.1); access control and MFA;
ASV scans and the annual penetration test; policy, risk assessment and security
awareness; incident response; TPSP management.

**Shared:** the payment-page deployment and configuration; TLS/WAF/DNS settings;
vulnerability and patch management of the merchant's code versus the TPSP
platform; incident response coordination; platform logging and monitoring.

**TPSPs:** the systems and controls covered by their PCI DSS attestations,
including physical security, platform patching, their own access control and
the card-data processing they perform.

## Written agreements

The owner maintains the executed Authorize.Net and Kurv/PaymentCloud merchant
agreements, the GitHub and Cloudflare terms, and the TPSPs' current PCI DSS
Attestations of Compliance. The agreements/terms acknowledge the TPSP's
responsibility for account data it possesses, stores, processes or transmits,
or for its impact on the CDE, as applicable. The AOCs are kept with the
compliance records and reviewed at least annually.

## Due diligence before engagement

Before engaging a new TPSP, the owner identifies the service and any account
data it will handle, verifies its PCI DSS compliance status/AOC, reviews the
agreement and PCI DSS responsibility allocation, documents the responsibilities
in this file and approves the engagement.

## Monitoring

At least once every 12 months the owner obtains and reviews each TPSP's current
PCI DSS AOC, confirms the service and responsibility allocation, and records
the review. The next review is due 2027-12-18. Missing or expired attestations
are followed up with the TPSP.

## Requirement responsibility matrix

| Area | TPSP-managed | Loki HUD-managed | Shared |
|---|---|---|---|
| Hosting, data-center physical security, platform OS | GitHub Pages, Cloudflare | — | Deployment/configuration |
| Network security, DNS, TLS, WAF | Cloudflare | Zone/DNS/TLS/WAF configuration | Content and application |
| Card data handling, tokenization, gateway | Authorize.Net | Checkout integration and page code | Payment flow |
| Processing, settlement, acquirer duties | Kurv/PaymentCloud | Merchant account and order records | Dispute/chargeback process |
| Payment-page code, script integrity, change detection | — | Loki HUD | GitHub Pages/Cloudflare delivery |
| Access control, MFA, access review | TPSP consoles | Loki HUD owner | Account security |
| ASV scans, penetration testing | — | Loki HUD | Hosting evidence |
| Logging, monitoring and incident response | TPSP platform logs | Owner monitoring/response | Incident coordination |
| Policy, risk assessment, awareness, TPSP management | — | Loki HUD | TPSP attestations |
