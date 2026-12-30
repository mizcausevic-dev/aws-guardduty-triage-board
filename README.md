# aws-guardduty-triage-board

> **Prototype, no longer maintained. Uses synthetic data and a custom input format. It does not read native AWS GuardDuty exports and must not be used for security decisions.**

[![CI](https://github.com/mizcausevic-dev/aws-guardduty-triage-board/actions/workflows/ci.yml/badge.svg)](https://github.com/mizcausevic-dev/aws-guardduty-triage-board/actions/workflows/ci.yml)
[![License: AGPL v3](https://img.shields.io/badge/License-AGPL_v3-blue.svg)](./LICENSE)
[![Deploy](https://github.com/mizcausevic-dev/aws-guardduty-triage-board/actions/workflows/pages.yml/badge.svg)](https://github.com/mizcausevic-dev/aws-guardduty-triage-board/actions/workflows/pages.yml)

Prototype dashboard and CLI that model GuardDuty-style detectors, findings and response sequencing with synthetic data.

## Why this exists

- Detector coverage, credential abuse, runtime compromise, and exfiltration posture need to stay visible together before incidents, audits, or release windows drift.
- Recruiters looking for `AWS / GuardDuty / incident response / cloud security` proof can see a prototype threat-operations dashboard built on synthetic data.
- This repo turns synthetic, GuardDuty-style records into a sample view of detector gaps, high-severity findings, stale triage, and response packet sequencing.

## Why this matters (KG Embedded tie-back)

This repo demonstrates the AWS managed-threat-detection control-plane primitive for cloud operations: detector health, compromise findings, exfiltration posture, and remediation packets in one operator surface. Kinetic Gain Embedded extends this pattern into productized in-app dashboards where platform, SOC, and security teams need evidence-rich surfaces without exposing raw admin backends or cloud credentials. See [kineticgain.com/embedded](https://kineticgain.com/embedded).

## What it shows

- `detector-lane` visibility for active and disabled detectors, data-source coverage, and response ownership in one dashboard
- `finding-risks` detection for credential exfiltration, crypto-mining/runtime compromise, anomalous API behavior, and S3 exfiltration posture
- hardcoded sample response packets (scores and deadlines included) for detector restoration, credential containment, workload isolation, and finance-bucket containment
- offline analysis of synthetic records in this repo's own JSON format
- recruiter-facing AWS threat-detection / incident-response proof that complements the Microsoft, GCP, and broader cloud-admin lanes

## Product depth

AWS GuardDuty Triage Board is a prototype of a leadership-readable threat-operations surface. With synthetic data, it illustrates how platform, SOC, compliance, and cloud-finance teams could see which detectors are healthy, which findings are material, which owners need to act, and what response packet should move before risk becomes board-visible.

- **Buyer value:** illustrates a single containment queue for credential abuse, runtime compromise, exfiltration risk, and detector coverage gaps.
- **Technical proof:** turns synthetic detector and finding records into detector lanes, finding-risk rows, response posture cards, verification packets, CLI output, and prerendered routes.
- **GTM story:** positions AWS threat detection as an operator-grade control plane that complements IAM Access Analyzer, GCP IAM drift, Microsoft Entra governance, and broader cloud-security readiness.

## What these repos have in common

These operator surfaces share one presentation pattern: show risk, owner, evidence and next action together, using sample data.

- **Risk signal:** disabled detectors, stale findings, credential abuse, runtime compromise, and exfiltration posture are modeled explicitly.
- **Owner context:** every lane ties the finding to a cloud, SOC, platform, or response owner.
- **Evidence packet:** sample JSON, screenshots, docs, and CLI output are available for demos.
- **Next action:** each route names the corrective move so the page is operational, not just descriptive.

## Operating workflow

1. Load an included synthetic fixture, or a file written in the custom input format below.
2. Score detector coverage, high-severity findings, stale finding pressure, malware/runtime signals, and exfiltration posture.
3. Show the hardcoded sample response packets with owner, blocker, readiness score, and next checkpoint.
4. Prerender the static sample pages.

## Routes

- `/`
- `/detector-lane`
- `/finding-risks`
- `/response-posture`
- `/verification`
- `/docs`

## Screenshots

![Overview](./screenshots/01-overview-proof.png)
![Detector lane](./screenshots/02-detector-lane-proof.png)
![Finding risks](./screenshots/03-finding-risks-proof.png)
![Response posture](./screenshots/04-response-posture-proof.png)

## CLI

The CLI is not published to npm. Run it from a local clone:

```powershell
git clone https://github.com/mizcausevic-dev/aws-guardduty-triage-board.git
cd aws-guardduty-triage-board
npm ci
npm run build
node dist/cli.js fixtures/guardduty.json --format summary --now 2026-05-30T00:00:00Z
```

Options: `--format json|markdown|summary`, `--now <iso>`, `--stale-finding-after-hours <n>`, `--fail-on-high`, `--out <file>`.

Custom input shape (not the AWS export format; `severity` is a string and `status` is required):

```json
{
  "detectors": [ ... ],
  "findings": [ ... ]
}
```

## Local Development

```powershell
cd aws-guardduty-triage-board
npm install
npm run dev
```

Open:
- [http://127.0.0.1:5520/](http://127.0.0.1:5520/)
- [http://127.0.0.1:5520/detector-lane](http://127.0.0.1:5520/detector-lane)
- [http://127.0.0.1:5520/finding-risks](http://127.0.0.1:5520/finding-risks)
- [http://127.0.0.1:5520/response-posture](http://127.0.0.1:5520/response-posture)
- [http://127.0.0.1:5520/verification](http://127.0.0.1:5520/verification)

## Validation

- `npm run lint`
- `npm run typecheck`
- `npm run coverage`
- `npm run build`
- `npm run demo`
- `npm run smoke`
- `npm run prerender`
- `npm run render:assets`

## Production status

| Aspect | Status |
|--------|--------|
| CI | Node 20 + 22 matrix — lint · typecheck · coverage · build · demo · smoke · prerender · `npm audit` |
| License | [AGPL-3.0-or-later](./LICENSE) |
| Deploy | Static prerender -> **https://guardduty.kineticgain.com/** |
| Data posture | Synthetic sample data only; no live AWS credentials, account tokens, or production GuardDuty exports |
| Suite | Part of the [Kinetic Gain Protocol Suite](https://suite.kineticgain.com/) operator portfolio · apex: [kineticgain.com](https://kineticgain.com) |

## Docs

- [Kinetic Gain Embedded tie-back](./docs/KINETIC_GAIN_EMBEDDED.md)
- [Changelog](./CHANGELOG.md)

## Composes with

- [**`entra-access-review-control-plane`**](https://github.com/mizcausevic-dev/entra-access-review-control-plane) — Microsoft Entra access reviews
- [**`aws-iam-access-analyzer-console`**](https://github.com/mizcausevic-dev/aws-iam-access-analyzer-console) — AWS IAM analyzer posture
- [**`gcp-iam-policy-diff-lab`**](https://github.com/mizcausevic-dev/gcp-iam-policy-diff-lab) — GCP IAM drift and guardrail posture

Together they form a broader recruiter-facing cloud admin lane: Microsoft tenant governance plus AWS identity, threat-detection, and GCP admin proof.
