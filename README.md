<div align="center">

# VulnManager — Product Showcase

### Continuous Threat Exposure Management (CTEM) for enterprise security teams

*From scanner noise to prioritized, owned, verified remediation — with the business context that says what to fix first.*

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-4.2_LTS-092E20?logo=django&logoColor=white)
![API](https://img.shields.io/badge/API-REST_%2B_OpenAPI-a30000)
![Tests](https://img.shields.io/badge/tests-430%2B-success)
![Source](https://img.shields.io/badge/source-proprietary-lightgrey)

</div>

> **This is a public showcase of a commercial, closed-source product.** It contains no source code or customer data — only architecture, capabilities, screenshots and sanitized sample reports. For a live demo or evaluation access, see [Contact](#contact).

---

## The problem

Security teams drown in scanner output. A single environment produces tens of thousands of findings across Nessus, OpenVAS, Trivy and more — duplicated, un-prioritized, and stripped of the business context needed to decide what actually matters. The result: the wrong things get fixed, SLAs slip, and leadership has no trustworthy view of whether exposure is going up or down.

## The solution

VulnManager implements Gartner's **Continuous Threat Exposure Management (CTEM)** lifecycle end to end:

> **Scope → Discover → Prioritize → Validate → Mobilize**

It unifies every scanner into one finding model, enriches each finding with threat intelligence and business risk, decides what to act on with an explainable model, assigns an owner, tracks it to an SLA, and shows leadership the trend.

---

## Capabilities

### 🔭 Discover — know your full exposure
- **Multi-scanner intake** — Nessus, OpenVAS, Trivy and Nuclei normalized into one model.
- **Cross-scanner correlation** — the same vulnerability seen by two tools is counted once and flagged *corroborated* (higher confidence), not double-counted.
- **External attack-surface discovery (EASM)** — passive, lawful discovery via certificate-transparency logs and DNS, reconciled against inventory to surface **shadow exposure**: public hosts the organization didn't know it owned.

### 🎯 Prioritize — fix what matters first
- **SSVC decisions** — Act / Attend / Track\* / Track, using the CISA deployer model.
- **Explainable risk score** — every score shows its itemized inputs; no black box.
- **Business-risk scoring** — asset criticality (1–5) and exposure multipliers roll technical severity into business impact, with business-unit rollups.
- **Threat intelligence** — CISA KEV (including the ransomware-linked subset), EPSS probability, and exploit maturity.
- **Reachability & attack paths** — highlights findings that are both internet-reachable and exploitable, and traces paths toward crown-jewel assets.

### 🛠️ Mobilize — drive remediation to done
- **Owner auto-assignment** — findings routed to the responsible team automatically, with coverage reporting.
- **SLA policies & compliance** — severity-based due dates and compliance tracking.
- **Ticketing** — ServiceNow 2-way sync: push incidents, pull state back so remediation closes the loop automatically.
- **Remediation guidance** — deterministic, provenance-backed fix plans (KEV action / vendor patch / EOL / NVD), plus optional **AI-generated step-by-step guidance**.

### 📊 Measure — prove it's working
- **Posture trending** — daily snapshots of open-by-severity, KEV exposure, MTTR, SLA compliance and coverage.
- **Reporting** — executive and technical PDF/Excel reports, a custom report builder, and KPI dashboards.

---

## 🖼️ Screenshots

> _Place images in `docs/screenshots/` and link them here._

| Executive dashboard | Prioritized findings | Vulnerability detail (SSVC + risk) |
|---|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![Findings](docs/screenshots/findings.png) | ![Detail](docs/screenshots/detail.png) |

| Posture trend | Attack surface / EASM | Executive report |
|---|---|---|
| ![Posture](docs/screenshots/posture.png) | ![EASM](docs/screenshots/easm.png) | ![Report](docs/screenshots/report.png) |

## 📄 Sample reports

Sanitized examples of the output VulnManager generates (no real client data):

- [Sample vulnerability report (PDF)](docs/sample-vulnerability-report.pdf)
- [Sample security-testing report (PDF)](docs/sample-security-testing-report.pdf)

---

## 🏗️ Architecture at a glance

```
Scanner exports ─┐
                 ├─► Intake & normalization ─► Enrichment & scoring ─► Remediation lifecycle ─► Dashboards · REST API · Reports
CT logs + DNS  ──┘   (dedup, correlation)      (KEV·EPSS·SSVC·risk·     (owners·SLA·tickets·
                                                reachability)            AI guidance)
```

**Built on:** Python 3.11 · Django 4.2 LTS · Django REST Framework + OpenAPI 3 · MySQL · django-q2 (async jobs) · Docker / gunicorn.
**Engineering:** 430+ automated tests, CI pipeline, versioned REST API, and enterprise hardening (MFA, brute-force lockout, audited admin impersonation).

---

## Why it stands out

- **Decision-grade, not data-grade.** Most tools show you findings; VulnManager tells you what to do and whether it got done.
- **Explainable by design.** Every risk score and SSVC decision exposes its inputs — defensible to auditors and engineers alike.
- **Business-aware.** Risk is expressed in terms leadership understands, with business-unit rollups.
- **Lawful and safe.** External discovery is strictly passive; no probing of discovered hosts, no client data in this repository.

---

## About the author

Built by **Antony Msafiri Mutegi** — Cybersecurity & Digital Forensics Leader (VAPT · SOC/IR · GRC), Nairobi, Kenya. Founder & CEO of CyberVault Africa.
[GitHub](https://github.com/DetectiveAntoine) · [LinkedIn](https://www.linkedin.com/in/antony-msafiri-41675b252/) · [Portfolio](https://DetectiveAntoine.github.io)

## Contact

VulnManager is proprietary. For a guided demo, evaluation license, or commercial discussion:

- 📧 Email: **antonymsafiri16@gmail.com**
- 💼 LinkedIn: **https://www.linkedin.com/in/antony-msafiri-41675b252/**
- 🌐 Portfolio: **https://DetectiveAntoine.github.io**
- 💻 GitHub: **https://github.com/DetectiveAntoine**

<div align="center"><sub>© 2026 Antony Msafiri Mutegi. All rights reserved. Showcase content only.</sub></div>
