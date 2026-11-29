# Public Website Content Boundary

This repository is public. It is for approved public-facing Calitoy website assets only.

## Never publish here

- Investor data-room files, cap tables, valuations, financial statements, bank or tax records.
- Personal identity documents, private contact details, employee or contractor records.
- Credentials, API keys, access tokens, passwords, private keys, session data, environment files or secret URLs.
- Customer, merchant, payment, order or other non-public business records.
- Admin dashboards, internal inventory, private source code, operational runbooks or restricted workspace links.
- Unreleased manuscripts, artwork, recordings or other intellectual property not approved for public disclosure.

## Public portfolio rules

- Describe the portfolio at a level suitable for public discovery.
- Label products conservatively: documented links are not proof of current operation, revenue, payment readiness or fulfillment.
- Distinguish products, internal capabilities, separate businesses, planned offerings and ventures under review.
- Keep independent brands and product boundaries intact.
- Do not list client projects or third-party tools as Calitoy-owned products.
- Do not claim a security control or product capability is live without deployment evidence.
- Keep the legacy `admin/` and `admin-launchpad/` directories out of public deployment. Any future administration system must live in a separate private repository and use server-side authorization.

## Investor diligence

Confidential investor materials must be stored and shared through a separate private system with verified identity, least-privilege access, revocable permissions and auditability. This public repository is not an investor data room.

## Website privacy

The public landing page must not embed advertising pixels, third-party analytics scripts, session replay, or unnecessary third-party widgets. Do not add a form or collect investor information without an approved, secure backend and a reviewed privacy notice.

If a credential has ever been committed to this public repository, treat it as compromised and revoke or rotate it. Deleting a file does not remove the value from Git history.
