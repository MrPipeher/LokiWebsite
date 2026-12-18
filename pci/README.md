# Payment page script monitoring (SAQ A-EP support)

This folder supports the PCI DSS controls for the payment page at
https://loki.live/checkout.html while the checkout uses the self-hosted
Accept.js form (SAQ A-EP). The overall policy is in `pci/pci-policy.md`;
secure development, the software inventory and training are in
`pci/secure-development.md`, `pci/software-inventory.md` and `pci/training.md`.

## Scope

- Payment page: `checkout.html` (currently scanned as `?plan=basic&program=TFD`;
  the same script set applies to the other plan variants).
- Site hosting/CDN: GitHub Pages behind Cloudflare.
- Payment scripts: Authorize.Net `Accept.js` and the `AcceptCore.js` it loads.
- Other scripts on the page: Phosphor icons from unpkg. A Cloudflare Web
  Analytics beacon was disabled and removed on 2026-12-18.
- The authoritative inventory is `scriptlock.lock.yaml` in the repository root.
  Every entry records an owner, business/technical justification, integrity
  method, approver and date.

## Automated checks

The payment page monitor runs as a weekly cron job on the Loki HUD monitoring
host:

- Weekly, Monday 12:00 UTC (at least every seven days, PCI DSS 11.6.1).
- Uses scriptlock 0.4.0 with the approved manifest in this repository to
  inventory every script and security header loaded by the payment page,
  compare it with the approved inventory, and detect additions, content
  changes and removals.
- Fetches the payment page HTML and compares its SHA-256 with
  `pci/checkout-page.sha256`.
- Sends an alert to the Loki HUD server-alerts Discord webhook on any finding
  or monitor failure. The alert path was tested when the monitor was set up.
  The webhook URL is kept only on the monitoring host, not in this repository.
- Keeps the run report, HTML snapshot, scriptlock history and log on the
  monitoring host. This repository holds the reviewed baseline and this
  written procedure; the monitoring host has the operating copy.

The scanner is a synthetic weekly sample. It is a detection mechanism, not a
guarantee and not a substitute for preventing and responding to an incident.

## Change and response procedure

1. On an alert, review the run report, the HTML snapshot and the scriptlock
   history on the monitoring host.
2. Decide whether the change is authorized (vendor update, approved page
   change) or unexpected.
3. If unexpected: disable or revert the page change, investigate the GitHub
   account, Cloudflare zone, hosting and any credentials that could have been
   exposed, and document the incident.
4. If authorized: update the manifest for the new script/version with
   `scriptlock approve`, update `pci/checkout-page.sha256` to the new
   SHA-256, commit both in the same change as the page edit, and copy the
   updated baseline files to the monitoring host.
5. Only the Loki HUD account owner approves payment-page script changes.

## Limitations

- The weekly scan can miss code present for six days out of seven.
- A headless scan can be defeated by bot detections, geography or session-based
  targeting; a clean run is not proof that nothing is wrong.
- This is a self-assessment support control, not a PCI-validated product. An
  assessor may ask for more evidence.
- Switching the card form to Authorize.Net's hosted form would move the payment
  page into Authorize.Net's scope and change the applicable SAQ to SAQ A.
