<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/dashboard-en.png?v=2.2" alt="Dependa Home screen" width="720" />
</p>

<h1 align="center">Dependa</h1>

<p align="center">
  Decide if OSS is safe to use — then review, record, and explain your decision.
</p>

<p align="center">
  <a href="https://apps.microsoft.com/detail/9P84RLQQ401D">
    <img alt="Microsoft Store" src="https://img.shields.io/badge/Microsoft_Store-Get_it-0078d4?style=for-the-badge&logo=microsoft" />
  </a>
</p>

<p align="center">
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%2F11-blue" />
  <img alt=".NET 10" src="https://img.shields.io/badge/.NET-10.0-purple" />
  <img alt="Version" src="https://img.shields.io/badge/version-2.2.0.0-brightgreen" />
</p>

<p align="center">
  <a href="docs/README.ja.md">日本語版はこちら</a>
</p>

---

## The Problem

Your team receives an SBOM from a vendor. 140 packages. Which licenses need review? Which have known vulnerabilities? Who approved what, and when?

Currently tracking this in Excel? Manually writing review notes in Word? No audit trail when someone asks "how do you manage OSS?"

You need a tool that **organizes the review** — not just scans.

**Dependa imports your SBOM, classifies risks, supports review decisions, tracks approvals, and generates reports. Final decisions are always made by humans. Online features are optional. The Store version checks Pro ownership through Microsoft Store regardless of settings.**

## Why This Tool Exists

Software is increasingly built on open source components. Organizations are now required to manage SBOMs, track licenses, and address vulnerabilities — not just as best practice, but as compliance obligations.

Most existing tools focus on **detection and scanning**. But in real organizations, the harder part is not detection — it is **review, approval, documentation, and explanation**.

Many teams still manage OSS usage reviews using Excel, emails, and Word documents. There is no standard tool for this workflow. Dependa was created to fill that gap.

> **Product category**: OSS Governance / SBOM Review Management Tool

## v2.2.0.0 (2026-11-28)

- The menu is now organized into five items: Home, Scan, Review, Policies, and Settings, and the screens were redesigned. Policies has three tabs: Decision criteria, License allow and deny list, and Exceptions.
- Fixed some cases where dependencies were not read. Dependa now reads nested dependencies in npm lockfileVersion 1. In lockfileVersion 2 and 3, packages declared under an alias are checked by their real names. When a NuGet version variable cannot be resolved, the dependency is reported as not examined.
- Fixed some displays where items that were not examined looked like "no problems" or zero findings.
- Changed how exceptions apply. An exception with a version applies only to that version. It does not apply to a package with the same name in another ecosystem. A vulnerability exception with an empty advisory ID does not apply. Expiry or extension no longer widens a project-only exception.
- The judgment and the command-line exit code can differ from the previous version for the same input. The exit code is 2 when a `--fail-on` condition (including the default `policy-fail`) is met because more dependencies are read or an exception no longer applies. With `not-assessed`, files such as `yarn.lock`, `pnpm-lock.yaml`, and `.fsproj` are recorded under "Entries that could not be read (not examined)" and can cause exit code 2. When two or more policies are saved and no default is set, the result is a warning.
- Changed the SBOM judgment. A component whose license includes `UNLICENSED`, `Proprietary`, `BUSL-1.1`, `NOASSERTION`, or `NONE` is now High Risk. If you specify `review-high` in `--fail-on` of the `sbom` command, the exit code can differ from the previous version.
- For a CycloneDX SBOM without vulnerability information (`vulnerabilities`), Dependa shows that vulnerabilities were not examined. The result of the `sbom` command is not `pass`; it is `warning` unless a failure condition is met. This change alone does not change the exit code.

## v2.1.2.0 (2026-11-19)

Improved the layout of the "Choose Your Plan" screen shown when you upgrade to Pro. The bundled definition data is the same as in v2.1.1.0 (version 2026.11.08).

## v2.1.1.0 (2026-11-09)

Updated the bundled definition data to the 2026-11-08 version (includes a fix for missed detections). The bundled definition data is version 2026.11.08 (vulnerability records: Python 8233 / NuGet 5354 / Node.js 8363).

## v2.1.0.0

v2.1.0.0 adds the known-exploited check (CISA KEV) and the exploit prediction score (EPSS) (Pro, off by default), adds import of signed definition data, and makes the appearance of buttons consistent. This update also improves the checks. A vulnerability whose severity cannot be read now fails, and a license expression that includes copyleft now needs review, so more scans fail than before.

## v2.0.6.0

v2.0.6.0 refreshes the screen design (colors and keyboard focus indication), adds Policy Builder and Exceptions entries to the navigation, shows a data freshness warning on the dashboard, improves the input file size limit and the display of reasons for items that could not be examined, makes Markdown reports safe against symbols being interpreted as formatting, and updates the third-party license notices. The format of saved data is unchanged.

## v2.0.5.0

v2.0.5.0 is a maintenance update. It migrates Dependa to .NET 10 and refreshes bundled vulnerability data (Python 261 / NuGet 81 / Node.js 135, generated 2026-09-01).

The main review workflow and Free / Pro boundaries are unchanged.

## What Dependa Is — and What It Is Not

Dependa is an **OSS review workflow tool**. It organizes the information you need to make usage decisions, records those decisions, and produces reports you can show to auditors.

Dependa is not a scanner. It is a tool for reviewing, documenting, and explaining OSS usage decisions. Designed for teams that already have scan results or SBOMs, but need to review, approve, record, and explain their decisions.

| Dependa IS | Dependa is NOT |
|---|---|
| A review and approval workflow tool | A vulnerability scanner (use Trivy, Snyk) |
| A tool that classifies risk and organizes judgment | |
| A tool that records decisions and generates audit reports | An auto-decision tool — humans make final calls |
| A local-first desktop tool | A SaaS platform or CI/CD integration |

A folder scan outputs a CycloneDX 1.5 JSON SBOM.

---

## Import & Risk Analysis

Import **CycloneDX** (1.2–1.7) and **SPDX** (2.2–2.3) JSON — auto-detected. Or scan a local folder (Python / NuGet / Node.js).

Every component gets a **Risk Level** (High Risk, Medium risk, or Known / Normal) with Risk Reason, Recommended Action, Evidence, and Confidence.

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/vulnerability-analysis-en.png?v=2.0" alt="Risk classification — High Risk components" width="720" />
  <br><sub>Unknown licenses classified as High Risk — guide panel shows next steps</sub>
</p>

---

## Review & Approval Workflow

Review each component: **Approve**, **Action Required**, or **In Review**. Track progress with review statistics and a completion bar. Non-technical reviewers can follow the built-in guide.

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/review-all-items-en.png?v=2.0" alt="Review screen with component details and review panel" width="720" />
  <br><sub>Full component list with detail panel — license info, risk level, PURL, and review controls</sub>
</p>

Workflow states: **Not Started → In Review → Completed → Pending Approval → Returned**

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/scan-results-en.png?v=2.2" alt="Review screen" width="720" />
  <br><sub>Review screen — next step, risk classification, review progress, and the component list</sub>
</p>

---

## Reports

Executive summary with risk breakdown, review statistics, and action items. Self-contained HTML — no external dependencies, prints cleanly. Show it to auditors, managers, or compliance teams.

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/html-report-en.png?v=2.0" alt="SBOM Review Report" width="720" />
  <br><sub>SBOM Review Report — component count, risk breakdown, review status, license types</sub>
</p>

---

## Policies

Define organization license rules: **Allowed / Need Approval / Prohibited**. Load templates, customize per license.

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/policy-builder-en.png?v=2.0" alt="License allow and deny list in Policies" width="720" />
  <br><sub>24 license rules — GPL prohibited, LGPL needs approval, MIT/Apache allowed</sub>
</p>

---

## Project List on Home

Track multiple SBOM reviews across projects. Each project records owner, last review date, component count, and risk summary.

<!-- TODO re-shoot: projects-en.png is the Projects screen of 2.1 and earlier. Restore after capturing the Home project list of 2.2.0.0
<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/projects-en.png?v=2.0" alt="Project list on Home" width="720" />
  <br><sub>6 projects tracked — review history and risk counts at a glance</sub>
</p>
-->

---

## Home

Home shows the main metrics (Action required, High Risk, Pending approval, and Projects) and the project list. Select All metrics to see the other totals.

<p align="center">
  <img src="https://dependa.sumikkolab.com/manual/images/home-screen-en.png?v=2.2" alt="Home" width="720" />
  <br><sub>Home — the scan button, the four main metrics, and the project list</sub>
</p>

---

## AI Governance (folder scan only)

- **AI BOM** — Inventory AI SDKs, model settings, API keys, endpoints
- **Excessive Agency Detection** — Overly broad permissions, auto-approve patterns
- **Data Sovereignty** — AI service region and data destination checks
- **IaC Support** — Terraform / Bicep / ARM JSON AI resource detection

## Online Features Are Optional

Online features are optional. The Store version checks Pro ownership through Microsoft Store regardless of settings. Risk analysis, license classification, policy checks, AI Governance, reports — all local.

## Free vs Pro

| | Free | Pro |
|---|---|---|
| SBOM Import (CycloneDX / SPDX) | No limit | No limit |
| Risk Analysis (full detail) | All | All |
| Review | Unlimited | Unlimited |
| Approval Workflow | Status display only | Request, return, resume |
| SBOM review report | Watermarked | No watermark |
| SBOM Diff | — | Yes |
| Online Enrichment (PyPI / npm / NuGet) | — | Yes |
| AI Governance Report | In folder scan report | Folder scan report, plus an AI section in the SBOM review report with the AI component list, number of findings, and check items, without finding details (when the review was opened from a folder scan and AI components were found) |
| Projects | 1 | Unlimited |

**Free** answers: *what risks exist in this SBOM?*
**Pro** adds: *request approval, record returns, and export SBOM review reports without a watermark.*

Free is designed to show the value. Pro is designed to complete the workflow.

## Install

**[Microsoft Store](https://apps.microsoft.com/detail/9P84RLQQ401D)** — auto-updates, self-contained, no runtime needed.

## Language

Japanese and English. UI, reports, risk analysis — everything switches with one setting.

## Links

- [Product Website](https://dependa.sumikkolab.com)
- [User Manual](https://dependa.sumikkolab.com/manual/)
- [Pro Features Guide](https://dependa.sumikkolab.com/manual/pro-features.html)
- [Support](https://dependa.sumikkolab.com/support.html)

## Disclaimer

Dependa organizes information for review purposes. It does not provide legal advice, guarantee license compliance, or substitute for professional security assessments. Final usage decisions are the responsibility of the user and their organization.

## Privacy

No telemetry. No analytics. No account. [Privacy Policy](https://dependa.sumikkolab.com/privacy-policy.html).

## License

Proprietary. Free edition at no cost. [Sumikko Lab](https://dependa.sumikkolab.com).
