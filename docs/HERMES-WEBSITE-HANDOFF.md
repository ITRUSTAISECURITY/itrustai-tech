# Hermes deployment handoff — iTrustAI website
Status: **CODE SAVED ON GITHUB FEATURE BRANCH; NOT DEPLOYED**.
Repository: `ITRUSTAISECURITY/itrustai-tech`
Branch: `feat/approved-cybersecurity-site`
Site files: `site/index.html`, `site/styles.css`, `site/main.js`, `site/assets/it-shield.svg`, `site/assets/itrustai-wordmark.svg`.

## Approved final direction
- Use **Concept #2 IT monogram** as official iTrustAI brand mark. Dark black/charcoal, purple and silver, animated shield/wordmark, accessible on mobile and with reduced motion.
- Website focuses on customer-friendly cybersecurity services and contact intake; local AI / education; seven **$1.99 digital toolkit previews**; Angels Attic community mention after verification.
- **Merchandise is postponed.** No apparel, shirts, hats, merch catalog, mockups, print-on-demand integration, or vendor signups on the public site now. Keep all 4 concept boards privately in Drive for later; do not delete them.
- User approves brand direction, not an untested live deployment.

## Do this first
1. Pull existing feature branch; preserve previous site/main. Verify responsive design, logo, accessibility, animations and links. Commit fixes to feature branch.
2. Configure real business-approved contact address or hosted secure intake before claiming leads are received. The static form currently has NO configured recipient. Never invent email/phone.
3. Produce seven usable, original starter guides + vetted official software links with version/license/OS requirements; protect packaging and scan ZIPs. Do not resell third-party code as proprietary.
4. Connect and TEST secure Stripe $1.99 checkout and fulfilled delivery; no live purchase button until success. No keys or private data in GitHub.
5. Check actual Hostinger/WordPress deployment approach. Backup, staging preview, smoke test, explicit owner approval before deploying to `itrustai.tech`. GitHub code alone does not update live website.
6. Verify Angels Attic contact/permission and donation recipient before adding live donation links.
7. Summarize tested changes in `CURRENT.md`, link commits/PR, record remaining blockers.

## Future backlog — NOT TODAY
- Shirts, hats, stickers, apparel, and print-on-demand vendors. Brand concepts in Google Drive `ITRUSTAI-SHARED/Brand Concepts/`. Do not put merchandising buttons or launch claims on the website yet.

## Safety/workflow
- Scope and written authorization required for any pen test. Do not place third-party vulnerabilities, client assessment files, secrets, passwords or customer details in this PUBLIC repo.
- Commits on separate branch -> reviewed PR -> approved merge/deployment.
- Keep communication simple, minimize tokens, and do not duplicate work.

## Added: public security check and learning journey
- `#security-check` is a **local, interactive educational checklist**, not a scanner or security grade. Never label percentage as actual vulnerability severity or website safety. An authenticated, authorized testing backend and transparent scoring methodology would be needed before any real security grade claim.
- New assessment inquiry path uses existing contact form. **The contact destination is still unconfigured and does NOT send leads.** Fix this before launch.
- `#journey` shows a public high-level learning timeline without private technical evidence. Preserve this and expand only with owner-approved, verifiable lessons.
- Private journey master log should contain dated actions, setup versions, results, screenshots (redacted), commands, costs, failures, fixes and links to evidence. Keep private unless reviewed for publication. Do not publish private client findings or credentials.
- User wants functional, secure and interactive website to demonstrate tonight. Testing and live deployment are still pending; do not claim it is live until visiting `itrustai.tech` confirms current version.

## Production security gate (priority)
- Use an up-to-date supported hosting stack. Apply TLS/HTTPS, redirect HTTP, secure authentication with MFA, least-privilege admin accounts, tested backups and rollback. Keep WordPress/core/plugins/themes patched; remove unused plugins.
- Set security response headers through the **actual host**: a tested, least-privilege Content-Security-Policy (begin Report-Only if necessary), X-Content-Type-Options: nosniff, Referrer-Policy, suitable Permissions-Policy; use HSTS only after confirming HTTPS is fully operational for covered hostnames. Do not add conflicting meta-tag 'security headers' as a substitute for server config.
- No client-side passwords/API keys/Stripe secret keys. Stripe checkout and delivery must use provider-hosted flows or an authenticated backend, enforce CSRF protection where applicable, validate and rate-limit contact/intake requests, add spam protection with privacy-aware defaults, and protect downloadable files against public direct-link bypass.
- Confirm correct robots/sitemap, legal privacy/refund terms and phone/email data before public launch. No fabricated testimonials, certifications, grades or live-service claims.
- Run source/lint tests, mobile and keyboard QA, browser CSP console review, external security-header check and TLS check on **owned domain only**, and verify website manually after deployment. Record proof and rollback plan.
- No arbitrary-domain scanning from the public browser. Authorization requests require ownership/consent and clearly scoped manual review before any active tests.
