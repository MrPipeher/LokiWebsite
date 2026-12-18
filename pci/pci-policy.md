# Loki HUD Payment Card Data Security Policy

**Effective:** 2026-12-18  
**Owner:** Loki HUD (sole proprietor)  
**Review:** annually, and whenever the payment environment changes

## 1. Purpose and scope

This policy covers Loki HUD's e-commerce payment page at
https://loki.live/checkout.html and the third-party services that support it.
Loki HUD uses the self-hosted Authorize.Net Accept.js payment form (SAQ A-EP).
The payment page is a static site hosted by GitHub Pages behind Cloudflare.
The customer enters card data in their browser; Accept.js tokenizes it and
sends it directly to Authorize.Net. Card data never reaches Loki HUD servers.

Loki HUD does not store, process, or transmit account data (cardholder data or
sensitive authentication data) electronically or on paper. Order and licence
records are not account data.

TPSPs: GitHub Pages (web hosting), Cloudflare (CDN/DNS/TLS), Authorize.Net /
CyberSource (payment gateway), and Kurv / PaymentCloud (merchant processor).
The owner reviews the TPSP PCI DSS attestations at least annually and before
material changes. The TPSPs are responsible for the controls they provide.

## 2. Network security

Loki HUD does not operate network security controls, internal networks,
wireless networks, or CDE-connected devices; those controls are provided by
GitHub Pages and Cloudflare. No merchant-managed network components are in the
SAQ A-EP scope. The website is static; the owner makes no network connection
changes to the CDE.

## 3. Secure configuration

Loki HUD does not manage operating systems, services, daemons, vendor accounts,
or system configurations for the CDE; these are TPSP responsibilities. The
owner manages only the static site source. Default accounts on TPSP services
are not used by Loki HUD; the owner's service accounts use unique credentials
and MFA.

## 4. Stored account data

No account data or sensitive authentication data is stored on Loki HUD systems,
premises, or paper. Accept.js sends card data directly to Authorize.Net; the
merchant server receives only an opaque payment token, not account data. Loki
HUD retains no cardholder data or SAD.

## 5. Cryptography in transit

The payment page and all payment scripts are delivered over HTTPS (TLS 1.2 or
later). Browsers validate the TPSP certificates; GitHub Pages, Cloudflare, and
Authorize.Net maintain valid certificates and disable insecure protocol
versions. Card data is transmitted by Accept.js from the customer's browser to
Authorize.Net over HTTPS. Loki HUD does not send PAN or SAD by email, chat,
SMS, or other end-user messaging. The owner reviews TPSP attestations and the
payment page's TLS configuration at least annually.

## 6. Malicious software

The CDE is hosted by TPSPs; Loki HUD does not operate servers in the CDE. The
owner's administrative endpoints are kept on supported operating systems with
automatic updates and built-in anti-malware/firewall protection. Administrative
access is limited to the owner. No card data is stored on these endpoints.

## 7. Secure development and change control

Loki HUD follows `pci/secure-development.md` for its secure-development
standard, vulnerability-management process, change-control procedure and
post-change PCI confirmation. `pci/software-inventory.md` is the bespoke and
third-party software inventory, and `pci/training.md` records the owner's
annual secure-development training.

Website changes are committed to the LokiWebsite repository. Changes that
affect the payment page (`checkout.html`), its scripts, or the script inventory
are reviewed by the owner. The payment-page script inventory and HTML hash
baseline are updated in the same change as any approved modification. The
weekly payment page monitor (`pci/README.md`) detects unapproved script,
header, or HTML changes and alerts the server-alerts Discord webhook. The owner
monitors CISA/CERT, OWASP and vendor advisories at least monthly and applies
critical/high updates within one month; vulnerabilities in TPSP services are
addressed by the TPSP.

## 8. Access control

Only the owner has administrative access to the LokiWebsite repository and
Cloudflare zone, which are the CDE management path. Access is unique to the
owner. MFA is enabled on the owner's GitHub and Cloudflare accounts using TOTP
(Google Authenticator); the owner is the only authorized user. Strong, unique
passwords/passphrases are used and are not reused; authentication factors are
not shared; if a factor is suspected of compromise it is changed immediately
and reported. The owner uses a password manager to generate and protect
authentication factors. Access is revoked if a credential or device is lost.
No shared user accounts are used.

The Authorize.Net and Kurv/PaymentCloud portals are TPSP systems outside the
CDE. Their authentication is managed by those providers; Authorize.Net uses
login plus an email verification PIN, and Kurv merchant-portal access is being
arranged. The owner uses the verification offered and enables MFA where the
provider supports it.

The owner's AI assistant is an authorized automation tool, not a separate user.
It uses the owner's GitHub OAuth token and SSH key under the compensating
control in `pci/ai-automation-ccw.md`: the owner reviews and approves every
change, the tool has no independent approval authority, the token and SSH key
are revocable, and all actions are attributable to the owner. The owner reviews
all user, application, system and third-party/vendor accounts and their
privileges at least every six months and records the review in
`pci/access-review.md`. Automation credentials are limited to the owner's
authorized tools and are stored only in the protected server environment.

## 9. Physical security

The CDE is the payment page hosted by GitHub Pages and served through
Cloudflare. The merchant operates no facility housing CDE systems; the TPSPs
control physical entry to their data centers under their PCI DSS attestations.
Loki HUD stores no account data on paper or electronic media at its premises.
Card data is tokenized in the customer's browser by Authorize.Net Accept.js and
never stored by the merchant. No merchant physical media containing account
data exists, so media classification, courier/offsite transfer, backup,
approval and hard-copy destruction procedures do not apply.

## 10. Logging and monitoring

The CDE is the payment page hosted by GitHub Pages and served through
Cloudflare. Loki HUD does not operate system components in the CDE; the TPSPs
provide audit logging, log protection, retention, time synchronization and
review for their systems under their PCI DSS attestations. No account data is
logged by Loki HUD.

The weekly payment-page monitor records scripts, security headers and the HTML
hash on the monitoring host and alerts the server-alerts Discord webhook when it
detects a change or failure; the owner reviews alerts. That monitor is a
separate change-detection control under Requirement 11.6.1, not an audit-log
review.

## 11. Testing

The payment page is monitored at least weekly for script and tamper changes
(Requirements 11.5.2 and 11.6.1). Loki HUD obtains external vulnerability scans
of the payment page from a PCI SSC Approved Scanning Vendor at least quarterly
and after significant changes, resolves vulnerabilities scored 4.0 or higher,
rescans and retains the reports. Loki HUD conducts external penetration testing
of the CDE at least annually and after significant changes by a qualified
independent tester using a documented methodology covering the CDE perimeter,
the application layer (the Requirement 6.2.4 techniques) and any segmentation;
findings are risk-ranked, remediated and retested, and results are retained for
at least 12 months. The owner reviews the results and the annual TPSP
attestations.

## 12. Information security program

The owner performs an annual risk assessment of the payment page and TPSP
relationships, reviews this policy at least annually or after a material
change, assigns responsibility for information security to the owner (the
executive for this sole proprietorship), and maintains the supporting programs.

- **Incident response:** the plan is `pci/incident-response.md`. The owner is
  the incident response lead and is available 24/7; the plan covers roles,
  containment, notification of the TPSPs and the acquirer, business recovery,
  backups, legal reporting and the payment brands' procedures.
- **Security awareness:** the program is `pci/security-awareness.md`; the owner
  completes annual training covering phishing, social engineering, credential
  protection, payment-page tampering and incident reporting. The owner also
  completes the secure development training in `pci/training.md` annually.
- **TPSP management:** `pci/tpsp-management.md` contains the TPSP list, written
  agreements, due-diligence process, annual PCI DSS attestation review and the
  requirement responsibility matrix. The owner obtains and reviews each TPSP's
  current AOC at least annually.

No PCI DSS requirement with a flexible frequency currently applies to the
merchant's in-scope controls: the payment-page change-detection monitor uses
the fixed at-least-weekly option, and the TPSP-managed controls are not operated
by Loki HUD. If a flexible option is used in the future, the owner will prepare
a targeted risk analysis under Requirement 12.3.1. The owner is responsible for
all roles in this policy.

## 13. Policy review

This policy is effective on the date above. The owner reviews it at least
annually and after any significant change to the payment page, hosting,
gateway, or TPSP relationships. The current version is kept in the LokiWebsite
repository at `pci/pci-policy.md`.
