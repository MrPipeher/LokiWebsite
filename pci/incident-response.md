# Loki HUD incident response plan

**Effective:** 2026-12-18  
**Owner:** Loki HUD (sole proprietor)  
**Review:** annually and after a material change

## Scope

This plan covers the payment page/CDE and the systems that can affect it: the
GitHub Pages host and Cloudflare zone, the Authorize.Net gateway, the
Kurv/PaymentCloud processor, the order API on the lab server, and the owner's
administrative accounts and authorized AI tool.

## Roles and contacts

The Loki HUD owner is the incident response lead and the only incident
responder, available 24/7. The owner's contact details are held privately in the
TPSP account records and the owner's contact list; they are not published in
this repository. The TPSP support contacts are GitHub, Cloudflare, Authorize.Net
and Kurv/PaymentCloud. The acquirer is Kurv/PaymentCloud; payment-brand
notification is made through the acquirer.

## Detection

- Weekly scriptlock/HTML monitor alerts.
- Cloudflare security events and WAF logs.
- GitHub audit logs and account notifications.
- TPSP security notices.
- Customer reports.

## Response phases

1. **Identify:** confirm the incident, affected component, timeframe and
   whether account data or the payment page are involved.
2. **Contain:** stop the exposure; for a payment-page change, disable or revert
   the page; rotate credentials; revoke tokens.
3. **Eradicate:** remove the cause, patch the code/configuration and revoke
   unauthorized access.
4. **Recover:** restore service from the reviewed repository history and TPSP
   configuration; verify the payment flow and monitor.
5. **Lessons learned:** document the incident, update the policy, script
   baseline, access review and controls.

## Incident-specific containment

- **Unauthorized payment-page change:** contact GitHub Pages/Cloudflare if
  needed, revert the commit, disable the page if required, rotate GitHub and
  Cloudflare credentials, revoke the AI OAuth token and SSH key, inspect the
  monitor report and logs, and update the approved baseline after review.
- **GitHub or Cloudflare account compromise:** reset the password, revoke
  sessions/OAuth apps, re-enroll MFA, review audit logs, revert changes and
  notify the TPSP.
- **Authorize.Net or Kurv/PaymentCloud compromise:** contact the TPSP
  immediately, follow its instructions, suspend or disable processing if
  directed, and notify the acquirer.
- **AI credential compromise:** revoke the GitHub OAuth token, remove the SSH
  key, rotate server credentials, review commits and server logs.
- **TPSP outage/incident:** contact the TPSP, rely on its incident response and
  AOC, and restore service from the static-site repository.
- **Suspected card-data breach:** no card data is stored by Loki HUD; contact
  Authorize.Net and Kurv/PaymentCloud immediately, preserve logs/reports, follow
  the payment brands' and acquirer's incident response procedures, and consult
  legal counsel on notification duties.

## Notification and legal

The owner notifies the affected TPSPs and the acquirer (Kurv/PaymentCloud);
the acquirer handles payment-brand notification under the card-brand rules.
The owner analyzes applicable legal reporting requirements with counsel,
including state breach-notification laws, and documents the analysis. The
payment brands' incident response procedures are referenced through the
acquirer.

## Recovery, continuity and backups

The payment page is static and can be restored from the reviewed LokiWebsite
GitHub history. Cloudflare settings can be recreated from the recorded
configuration. The order API can be restarted on the lab server. Loki HUD does
not store cardholder data, so there are no cardholder-data backups; the website
source is versioned in GitHub and the order/licence database follows the
server's backup process.

## Critical components

The payment page, GitHub Pages, Cloudflare zone, Authorize.Net gateway,
Kurv/PaymentCloud processor, order API, and the owner's GitHub, Cloudflare,
Authorize.Net, Kurv and server accounts.

## Testing and maintenance

The owner reviews this plan at least annually and after any material change,
tests it at least annually (for example by walking through a payment-page
tampering scenario and the TPSP notification steps), and records the test and
any corrective actions.
