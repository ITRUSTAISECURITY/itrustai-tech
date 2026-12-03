# iTrustAI downloadable toolkits — build status (2026-12-01)

**Archive status:** BUILT AND ZIP INTEGRITY CHECKED. **Store status:** NOT READY TO TAKE PAYMENTS; downloads not connected to purchase fulfillment and website not confirmed live.

Private fulfillment sources: Google Drive > `ITRUSTAI-SHARED/Digital Toolkits/`. Do not expose these files with public Drive links before configuring paid delivery.

## Products ($1.99 each; already approved offer price)
- `iTrustAI-web-developer-kit.zip`
- `iTrustAI-digital-creator-kit.zip`
- `iTrustAI-gaming-performance-kit.zip`
- `iTrustAI-cyber-defense-kit.zip`
- `iTrustAI-local-ai-kit.zip`
- `iTrustAI-privacy-security-kit.zip`
- `iTrustAI-automation-kit.zip`

## Complete collection
- `iTrustAI-all-seven-learning-kit-bundle.zip` — 7 kits inside one archive. **No bundle price approved; don't invent one.**

Every individual ZIP includes `START-HERE.md`, `TOOLS-AND-LICENSES.md`, `BEGINNER-WALKTHROUGH.md` and `JOURNEY-WORKSHEET.md`.
- Original text guides, practical exercises, and links to third-party official download sites.
- **No binary applications, OS images, models, or executables included.** This is a guide/link bundle, not preinstalled software. Describe it accurately before selling.
- Text license CC BY 4.0. Software links have independent licenses. Reconfirm links/software license versions and do final editorial proofreading before shipping.
- Archives checked with Python `zipfile.testzip()` on the build date. Manifest with SHA-256 values is stored privately alongside archives in Google Drive.

## Existing Stripe state (read-only discovery)
A live-mode Stripe account named `ItrustAIsecurity` is connected. It currently has 3 different existing products and 4 active payment links; these are **NOT** the 7 new toolkits. Never point new cards to unrelated payment links. Create new products/prices/checkout **only after clarifying sales tax handling** and after installing a verified delivery mechanism.

## Final launch gates (Hermes / ShadowCode)
1. Ensure hosted site is accessible via https://itrustai.tech from desktop/mobile. Site branch `feat/approved-cybersecurity-site` / draft PR #1 is **not yet merged or deployed**.
2. Verify contact form sends to an approved recipient; no invented contact info. Current form does not send.
3. Configure WordPress digital products with **protected** downloadable files and expiry/limits if appropriate. Avoid directly linking public Drive files or raw files from a public GitHub repo.
4. Confirm merchant's sales tax choice with the owner; use appropriate settings with Stripe/WooCommerce and disclose final taxes and refund/digital delivery terms.
5. Run a sandbox/test purchase of each product, verify the intended archive is delivered after payment to a buyer's email/account, verify unauthorized download is blocked and refund behavior is documented.
6. Only then enable live checkout buttons and public marketing claims. Stage changes, show the owner the site, merge, deploy and record proof/rollback procedure.
7. Keep security assessment intake explicitly scoped. A six-point interactive checklist is **not** an automated pentest, security audit or grade.

## Safety
Never commit private customer records, API keys, signed download URLs, confidential client vulnerabilities or unredacted pentest findings to a public repository.
