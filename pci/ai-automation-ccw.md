# AI automation compensating control worksheet

**Effective:** 2026-12-18  
**Owner:** Loki HUD (sole proprietor)

## What the requirement requires

The payment page's access-control requirements call for unique user identities,
no shared authentication credentials except on a documented exception basis, and
MFA for access to the cardholder data environment.

## What is not met directly

The owner's AI coding assistant is an authorized automation tool. It accesses
the LokiWebsite repository through the owner's GitHub OAuth token and the lab
server through the owner's SSH key. It therefore uses the owner's credentials
rather than its own separate account, and its automated access is not an
interactive MFA session. The AI is not a separate human user and has no
independent approval authority.

## Compensating controls

- The owner reviews, tests and approves every AI-produced change before it is
  deployed. No AI change is auto-approved.
- The owner's GitHub and Cloudflare accounts use TOTP MFA (Google Authenticator).
  The OAuth token was authorized by the owner and can be revoked at any time.
- The AI's access is limited to the website source and the order API. It has no
  access to cardholder data, the payment gateway, the processor portal, or
  customer card data.
- All AI actions are attributable to the owner's GitHub account and commit
  history and to the owner's SSH sessions. The owner's review provides the
  approval and audit trail.
- The weekly payment-page script monitor and HTML hash detect unapproved changes;
  the owner reviews alerts. The approved script inventory is updated only by the
  owner.
- The owner reviews the AI's access at least every six months in
  `pci/access-review.md`; the OAuth token and SSH access can be revoked
  immediately.
- The AI has no independent approval authority and cannot modify the approved
  script baseline without the owner's review.

This worksheet supports the Requirement 8 answers for shared automation
credentials and for the AI's non-interactive access.

## Portal compensating-control worksheet fields — Q21 (remote access)

**Constraints**

- The AI coding assistant is a non-human automation tool and cannot perform
  interactive MFA; it operates under the owner's GitHub OAuth token and SSH key.
- Authorize.Net's Merchant Interface does not offer TOTP MFA; its portal uses
  the login password plus an email verification PIN.
- The Kurv/PaymentCloud merchant portal login has not yet been issued, so the
  merchant has no remote access there.
- The owner is the sole human user. The merchant creates no third-party/vendor
  remote-access accounts; the TPSPs manage their own access.

**Objective**

The original control requires MFA for all remote network access that could
access or impact the CDE. The objective is to prevent unauthorized remote
access and ensure that only the owner's authenticated, accountable access can
change the payment page, its environment or its gateway settings.

**Identified Risk**

A compromise of the AI's GitHub OAuth token or SSH key could permit changes
without an interactive MFA challenge. A compromise of the Authorize.Net portal
credential could permit changes to gateway settings. Shared automation
credentials could reduce individual accountability if not controlled.

**Definition of Compensating Controls**

The owner's GitHub and Cloudflare accounts use TOTP MFA (Google Authenticator);
the owner is the only human user. The AI is an authorized automation tool under
the owner's control. It has no independent approval authority; the owner
reviews, tests and approves every change; the OAuth token and SSH key are
stored in the owner's protected environment and can be revoked immediately; the
AI is limited to the website source and order API and has no access to card
data, the payment gateway or the processor portal. All actions are attributable
via GitHub commit history and SSH sessions, and the weekly scriptlock/HTML
monitor detects unapproved changes. The Authorize.Net gateway portal is a TPSP
system outside the CDE; the owner uses a strong unique password plus
Authorize.Net's email verification PIN, and the TPSP is responsible for its own
PCI DSS controls. The Kurv/PaymentCloud portal has no merchant access yet. No
third-party/vendor accounts have remote access to the CDE; the TPSPs manage
their own access.

**Validation of Compensating Controls**

The owner confirmed TOTP MFA on GitHub and Cloudflare on 2026-12-18 and reviewed
the access list in `pci/access-review.md`. The payment-page monitor was run on
2026-12-18 with a clean result (4 approved scripts; HTML hash matched). The AI
controls and access are documented in this worksheet; the owner reviews every
change and can revoke the OAuth token and SSH access. The Authorize.Net
verification method was reviewed; Kurv merchant-portal access remains pending.

**Maintenance**

The owner reviews this CCW at least annually and after any change to the AI
tool, accounts, gateway, processor or payment page. The six-month access review
in `pci/access-review.md` revalidates MFA, portal access and unused accounts.
The weekly scriptlock/HTML monitor detects unauthorized changes. The owner can
revoke the OAuth token and SSH access immediately and updates the inventory and
policy when access changes. The owner enables MFA on the Authorize.Net or Kurv
portal if the providers offer it.

## Portal field text (255-character cap)

The portal's Explanation fields cap at 255 characters. The submitted text is:

### Q3 — shared/group credentials

- **Constraints:** The AI coding assistant is a non-human tool and cannot have its own interactive account/MFA; it uses the owner's GitHub OAuth token and SSH key. The owner is the only human user. The automation is ongoing, not a one-time exception.
- **Objective:** The original control requires shared credentials to be used only for a documented, approved, time-limited exception with individual accountability. The objective is to prevent unauthorized shared access and make every action attributable to the owner.
- **Identified Risk:** A shared automation credential can allow actions without a separate individual identity; if the token/SSH key is compromised, an unauthorized person could act as the owner; persistent access can obscure accountability.
- **Definition:** The AI is owner-controlled: owner reviews/approves every change; no independent approval; token/SSH revocable; limited to source/order API; actions attributable via GitHub commits/SSH; weekly monitor; access reviewed every six months.
- **Validation:** On 2026-12-18 the owner confirmed GitHub/Cloudflare TOTP MFA, reviewed the access list, and ran the payment-page monitor clean (4 scripts, HTML hash OK). The AI access/controls are documented and revocable; the owner reviews every change.
- **Maintenance:** The owner reviews this CCW annually and after changes; the six-month access review revalidates MFA and accounts; the weekly monitor detects unauthorized changes; the token/SSH can be revoked immediately; access is removed when no longer needed.

### Q20 — MFA for all access into the CDE

- **Constraints:** The AI coding assistant cannot perform interactive MFA and accesses the website source and order API with the owner's GitHub OAuth token and SSH key. The owner is the only human user; the owner's GitHub/Cloudflare access uses TOTP MFA.
- **Objective:** The original control requires MFA for all access into the CDE. The objective is to prevent unauthorized access to the payment page and its management path and ensure only the owner can make changes.
- **Identified Risk:** If the AI's OAuth token or SSH key is compromised, an unauthorized person could change the website source or order API without an MFA challenge, because the automated access is not an interactive MFA session.
- **Definition:** Owner GitHub/Cloudflare use TOTP MFA. AI is owner-controlled: reviews/approves every change; no independent approval; token/SSH revocable; limited to source/order API; attributable via commits/SSH; weekly monitor; access reviewed every six months.
- **Validation:** On 2026-12-18 the owner confirmed GitHub/Cloudflare TOTP MFA, reviewed the access list, and ran the payment-page monitor clean (4 scripts, HTML hash OK). The AI access/controls are documented and revocable; the owner reviews every change.
- **Maintenance:** The owner reviews this CCW annually and after changes; the six-month access review revalidates MFA and accounts; the weekly monitor detects unauthorized changes; the token/SSH can be revoked immediately; access is removed when no longer needed.

### Q21 — MFA for remote access

- **Constraints:** The AI assistant cannot do interactive MFA and uses the owner's GitHub OAuth token and SSH key. Authorize.Net has no TOTP MFA (password + email PIN); Kurv access is not yet issued. The owner is the only human user; no third-party remote access.
- **Objective:** The original control requires MFA for all remote access that could access or impact the CDE. The objective is to ensure only the owner's authenticated, accountable access can change the payment page or gateway settings.
- **Identified Risk:** A compromised AI token/SSH key could permit changes without an MFA challenge; a compromised Authorize.Net credential could change gateway settings; shared automation credentials could reduce accountability.
- **Definition:** GitHub/Cloudflare use TOTP MFA. AI is owner-controlled: every change reviewed (no independent approval); token/SSH revocable; limited to source/order API; attributable via commits; weekly monitor. Authorize.Net uses a password + email PIN.
- **Validation:** On 2026-12-18 the owner confirmed GitHub/Cloudflare TOTP MFA, reviewed the access list, and ran the payment-page monitor clean (4 scripts, HTML hash OK). Authorize.Net verification was reviewed; Kurv access pending.
- **Maintenance:** The owner reviews this CCW annually and after changes; the six-month access review revalidates MFA and accounts; the weekly monitor detects unauthorized changes; the token/SSH can be revoked immediately; MFA is enabled on provider portals when offered.
