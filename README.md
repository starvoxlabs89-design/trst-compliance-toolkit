<div align="center">

# 🛡️ Trst Compliance Toolkit

### Free, open-source reference for SOC 2, ISO 27001, India's DPDP Act & 7 more frameworks

The published requirement catalogs, a cross-framework control crosswalk, ready-to-edit policy templates, and a DPDP readiness checklist — everything an Indian (or global) startup needs to get oriented for an audit.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Frameworks](https://img.shields.io/badge/frameworks-10-5b8cff.svg)](./frameworks)
[![Requirements](https://img.shields.io/badge/requirements-259-5b8cff.svg)](./data/frameworks.json)
[![Made in India](https://img.shields.io/badge/made%20in-India%20🇮🇳-success.svg)](https://trst.tech)

**Maintained by [Trst](https://trst.tech) — autonomous compliance, monitored 24/7, hosted in India.**

</div>

---

## Why this exists

Getting SOC 2 / ISO 27001 / DPDP-ready is mostly a knowledge problem before it's a tooling problem: *what are the actual requirements, which controls satisfy them, and what policies do I need?* This toolkit answers that — for free — so you can start today.

It's the same authoritative catalog that powers [Trst](https://trst.tech). The toolkit gives you the **map**; Trst automates the **journey** (continuous evidence collection, monitoring, and audit prep).

## What's inside

| | |
| --- | --- |
| 📚 **[Frameworks](./frameworks)** | The published requirements for **10 frameworks**, grouped by family — SOC 2, SOC 1, ISO 27001:2022, ISO 27701, ISO 42001, **DPDP Act 2023**, GDPR, HIPAA, PCI DSS v4.0, NIST CSF 2.0. |
| 🔗 **[Cross-framework crosswalk](./crosswalk.md)** | One control → the clauses it satisfies across *every* framework. Collect evidence once, satisfy many. |
| 📄 **[Policy templates](./policies)** | 12 editable starter policies (InfoSec, Access Control, Incident Response, Data Protection, BCDR, Vendor, Risk, and more). |
| ✅ **[DPDP readiness checklist](./checklists/dpdp-readiness.md)** | A plain-English checklist for India's DPDP Act 2023 (core obligations enforce **13 May 2027**). |
| 🗂️ **[Machine-readable data](./data/frameworks.json)** | All 259 requirements as JSON, for your own tools. |

## Quick start

- **Browse a framework** → open [`frameworks/`](./frameworks) and pick one (e.g. [ISO 27001](./frameworks/iso27001.md), 93 controls).
- **See the cross-mapping** → [`crosswalk.md`](./crosswalk.md).
- **Grab a policy** → copy any file in [`policies/`](./policies), fill in the blanks, get it reviewed by counsel.
- **DPDP** → start with the [readiness checklist](./checklists/dpdp-readiness.md).

## The honest boundary

This toolkit is **reference material and templates** — a starting point, not legal advice, and not a substitute for an audit. A licensed CPA firm (SOC 2) or accredited body (ISO) issues the actual report/certificate. Have policies reviewed by qualified counsel before relying on them.

## Want this automated?

Mapping requirements by hand is the easy part. The hard part is **continuously collecting evidence** from AWS / GitHub / Okta / Google Workspace, keeping it audit-ready, and handing your auditor clean, dated proof.

👉 **That's [Trst](https://trst.tech)** — SOC 2, ISO 27001 & DPDP, monitored 24/7, India-hosted, one transparent price. [Start free →](https://trst.tech/signup)

## Contributing

Spotted an error or want to add a framework/template? PRs welcome — open an issue or a pull request. Sources are kept aligned with the official standards.

## License

[MIT](./LICENSE) — use it freely, a link back to [trst.tech](https://trst.tech) is appreciated. 🙏
