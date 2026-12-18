# Loki HUD secure development training

**Audience:** the Loki HUD owner (the only software development person)  
**Frequency:** at least once every 12 months and after a material change to the payment page or its stack  
**Reference:** `pci/secure-development.md`, OWASP Top 10 / ASVS, Authorize.Net Accept.js guidance

## Training content

1. **Architecture and scope.** The payment page is a self-hosted Accept.js form
   (SAQ A-EP). Card data is entered in the customer's browser, tokenized by
   Accept.js and sent directly to Authorize.Net. Merchant servers never receive
   account data. The TPSPs are GitHub Pages, Cloudflare, Authorize.Net and
   Kurv/PaymentCloud.
2. **Secure design and coding.** Treat input as untrusted; validate and encode
   output; use safe DOM APIs; avoid `eval` and unsafe HTML injection; do not
   trust client-side prices or order decisions; validate payment attempts and
   nonces; keep secrets out of client code; use least privilege and MFA.
3. **Common attacks.** Injection, data-structure attacks, cryptography misuse,
   business-logic abuse (including XSS/CSRF), access-control bypass and
   high-risk vulnerabilities — and how the standard in
   `pci/secure-development.md` addresses each.
4. **Payment-page script controls.** Every script is in `scriptlock.lock.yaml`
   with an owner and justification. Unnecessary scripts are removed. The weekly
   scriptlock scan and page HTML hash alert on unapproved changes. The Cloudflare
   WAF runs in front of the site. The Cloudflare Web Analytics beacon was removed
   on 2026-12-18.
5. **Vulnerability management.** Monitor CISA/CERT, OWASP, GitHub, Cloudflare,
   Authorize.Net and script-maintainer advisories at least monthly; rank by risk;
   apply critical/high fixes within one month; update the inventory and baseline.
6. **Change control.** Every production change records reason/description,
   security impact, owner approval, testing, the 6.2.4 review for custom code,
   rollback procedure and post-change PCI confirmation.
7. **Incident response.** On an alert or suspected compromise: review the
   monitoring report, revert any unauthorized change, preserve logs/reports,
   contact the affected TPSPs, and document the incident.
8. **AI assistance.** The owner reviews and approves any AI-generated code and
   remains responsible for it.

## Completion record

I have read and completed this training. I understand the secure-development,
vulnerability-management and change-control requirements above and will apply
them to the Loki HUD payment page.

**Completed by:** Loki HUD owner  
**Date:** __________________  
**Next due:** 12 months after the completion date
