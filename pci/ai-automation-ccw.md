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
