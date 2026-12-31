![Veriseal: Page Approval Seal for Confluence](assets/marketplace-banner-1120x548.png)

# Veriseal: Page Approval Seal for Confluence

**Zero-Egress Cryptographic Page Approval Workflow, 21 CFR Part 11-Aligned Electronic Signature Controls, Four-Eyes Review & 1-Click Comala Migration — 100% Runs on Atlassian.**

- **Marketplace App Key:** `io.veriseallabs.confluence.seal`
- **Production Release:** `v5.2.0` (Build `5001010`) — **100% Runs on Atlassian Eligible**
- **Vendor:** Veriseal Labs (Atlassian Marketplace Partner ID: `553426617`)

> **Public Documentation & Trust Center Repository Only:** This repository hosts the public static Trust Center, documentation, legal policies, and support issue tracker for **Veriseal: Page Approval Seal for Confluence**. No proprietary application source code is stored here.

---

## Quick Links

- [Trust Center Home](https://veriseal-labs.github.io/confluence-seal/)
- [Documentation, Screenshots & Quickstart Guide](https://veriseal-labs.github.io/confluence-seal/docs.html)
- [Privacy Policy & Zero-Egress Security Statement](https://veriseal-labs.github.io/confluence-seal/privacy.html)
- [End-User License Agreement (EULA) & Support SLA](https://veriseal-labs.github.io/confluence-seal/terms.html)
- [Watch 2.5-Minute Live Cloud Walkthrough (1080p) ↗](https://youtu.be/7443L2H1b-8)
- [Open a Support Ticket (GitHub Issues)](https://github.com/veriseal-labs/confluence-seal/issues)

---

## Key Security & Architecture Highlights (v5.2.0)

- **100% Runs on Atlassian (Zero External Egress):** Zero external `remotes`, zero `permissions.external.*` egress domains, zero third-party sub-processors, and automatic Data Residency inheritance.
- **Strict Per-User Authorization (`api.asUser()`):** Every user-invoked UI resolver runs exclusively under `api.asUser()`; zero `api.asApp()` calls exist in the UI resolver call graph.
- **Verified Clean Scans:** Official Atlassian **FSRT** (`0` findings across all 7 scanners) and `pnpm audit` (`0` vulnerabilities).
- **Tamper-Evident SHA-256 Hash-Chained Audit Ledger:** Stored in tenant-isolated Forge SQL with zero raw page XHTML persistence and CWE-1236 formula-safe RFC-4180 CSV & JSON exports.
- **1-Click Zero-Destructive Comala & Appfire Page Approval Importer:** Background cursor-paginated migration (50 pages per batch) that never alters source page `body.storage` XHTML.

---

## Support & Security Contact

- **Support & Issue Tracker:** [github.com/veriseal-labs/confluence-seal/issues](https://github.com/veriseal-labs/confluence-seal/issues)
- **Confidential Security Disclosures:** [rustmev789@gmail.com](mailto:rustmev789@gmail.com)
