# Loki HUD secure development, vulnerability and change-control procedure

**Effective:** 2026-12-18  
**Owner:** Loki HUD (sole proprietor)  
**Review:** annually and after any material change to the payment page or its stack

## Scope and roles

This procedure covers the custom code that makes up the Loki HUD payment page
(`checkout.html` and its inline checkout logic) and the related order/payment API
where it handles the payment nonce. The cardholder data environment is the
payment page; card data is entered in the customer's browser, tokenized by
Authorize.Net Accept.js and sent directly to Authorize.Net. Merchant systems do
not receive account data.

The Loki HUD owner is the sole developer, reviewer and approver. Authorized
automation (the owner's AI coding assistant) may draft changes, but the owner
reviews, tests and approves every change. No other person has write access to
the website, the script inventory or the production systems.

## Secure development standard

Loki HUD develops its payment-page code using the OWASP Top 10 and OWASP ASVS
as the reference practices, the vendor guidance for Authorize.Net Accept.js, and
GitHub/Cloudflare security guidance. The standard below applies to all custom
code in scope.

- **Card data:** never store, log, transmit or display PAN or sensitive
  authentication data in merchant code. Card data goes to Accept.js; the order
  API receives only the opaque payment token and never account data. No card
  data in browser storage, cookies, logs, analytics or error messages.
- **Input and output:** treat all query parameters, API responses and user
  input as untrusted. Validate and encode output; prefer safe DOM APIs
  (`textContent`, element creation) over `innerHTML`; avoid `eval` and
  `new Function`; review every place values enter the DOM.
- **Data structures:** validate array/object sizes and types; avoid unsafe
  deserialization, prototype pollution and unbounded processing.
- **Cryptography:** no custom cryptography. Use HTTPS/TLS 1.2 or later and the
  TPSP's certificate validation; never invent encryption or key management.
- **Business logic:** never trust client-supplied prices or amounts. Prices and
  order decisions are calculated server-side; payment attempts and nonces are
  validated; the order API checks origin/CSRF protections and applies rate
  limits. XSS and CSRF are treated as business-logic and access-control issues.
- **Access control:** the owner is the only administrative user; MFA is enabled
  on GitHub and Cloudflare; least privilege is used; secrets live only in the
  protected server `.env`, never in client code or the repository.
- **Third-party scripts:** every script on the payment page is listed in
  `scriptlock.lock.yaml`. The owner approves additions and changes; unnecessary
  scripts are removed. The weekly scriptlock scan and the page HTML hash detect
  unapproved changes; the Cloudflare WAF runs in front of the site.
- **AI assistance:** the owner reviews all AI-generated code before it is
  deployed and remains responsible for it. The assistant is not a person and has
  no independent approval authority.
- **Review and testing:** every change is reviewed by the owner, tested through
  the checkout flow, and checked with the scriptlock inventory/hash before or
  immediately after deployment. Integration branches are not used for production
  deployment; the reviewed commit is what goes to `main`.

## Common software attacks (PCI DSS 6.2.4)

The standard above covers, at a minimum:

1. **Injection** — parameterized database access on the backend; input
   validation; no SQL or command construction from untrusted input in the
   payment page.
2. **Data and data-structure attacks** — validation of sizes/types; no unsafe
   deserialization; bounds on client-side and API processing.
3. **Cryptography misuse** — no custom crypto; TLS 1.2+; gateway tokenization.
4. **Business-logic attacks** — server-side price calculation; payment-attempt
   and nonce validation; origin/CSRF checks; XSS-safe rendering.
5. **Access-control attacks** — owner-only access; MFA; unique credentials;
   secrets management; least privilege.
6. **High-risk vulnerabilities** — reviewed through the vulnerability
   management process below; critical/high issues are remediated within one
   month.

## Training

The owner completes the secure-development training in `pci/training.md` at
least once every 12 months and after significant changes to the stack. The
training covers secure design/coding, the development tools, the payment-page
script controls, vulnerability management and change control. The training
record is kept with that document. Any future developer must complete the
training before making production changes.

## Vulnerability management (6.3.1, 6.3.2, 6.3.3)

- **Sources:** the owner monitors CISA/CERT alerts, OWASP guidance, GitHub and
  Cloudflare security announcements, Authorize.Net/CyberSource advisories, and
  the maintainers of any script or component on the payment page (for example
  Phosphor/unpkg). Reviews happen at least monthly and when an alert arrives.
- **Risk ranking:** vulnerabilities are ranked high/critical when they are
  remotely exploitable, could affect account data or the payment page, or have
  a public exploit; otherwise medium/low. The ranking and any remediation
  decision are recorded in the change or advisory note.
- **Remediation:** critical/high updates are applied within one month of
  release. TPSPs patch their hosting, WAF and gateway; Loki HUD patches or
  removes its own custom code and scripts, retests the checkout, and updates the
  inventory and baseline.
- **Inventory:** `pci/software-inventory.md` lists custom software and the
  third-party components incorporated into it; `scriptlock.lock.yaml` is the
  authoritative inventory of payment-page scripts and their justifications.
- **System components:** no merchant-managed server or database is in the
  payment-page CDE. The TPSPs (GitHub Pages, Cloudflare, Authorize.Net,
  Kurv/PaymentCloud) are responsible for patching their systems; the owner
  reviews their attestations at least annually.

## Change control (6.5.1) and post-change confirmation (6.5.2)

Every production change to the payment page or related custom code follows
these steps:

1. The change has a reason and description in the commit message.
2. The owner documents the security impact (including any effect on scripts,
   card-data handling, TLS, WAF or access).
3. The owner approves the change; AI-drafted changes are reviewed first.
4. The change is tested: functional checkout flow, scriptlock diff against the
   approved inventory, and verification that no card data is handled by merchant
   code.
5. Custom-code changes are reviewed against the secure-development standard
   above (PCI DSS 6.2.4).
6. If a change fails, the commit is reverted and the prior script inventory and
   HTML hash baseline are restored; the incident is documented.
7. After a significant change, the owner confirms that all applicable PCI DSS
   requirements are still in place (script inventory/hash, TLS, WAF, monitoring,
   access controls) and updates the policy and documentation.

The owner is the authorized approver. The repository history records the
description and approval; the scriptlock manifest and HTML hash record the
script/page baseline. The weekly payment-page monitor provides ongoing change
detection after deployment.
