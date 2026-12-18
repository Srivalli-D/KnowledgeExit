# KnowledgeExit

A browser-based knowledge continuity and handover planning prototype for HR, operations, business analysts and engineering teams.

## Problem

When a process owner leaves, implicit expertise, undocumented procedures, missing backup ownership and cross-team dependencies can interrupt business operations. KnowledgeExit helps teams structure a transition assessment and make knowledge-transfer work visible.

## Features

- Editable exit assessments with synthetic sample employees.
- Explainable 0–100 continuity score with four weighted factors.
- Department risk summaries, filters and dependency mapping.
- Deterministic handover checklist generator with owners and target dates.
- Task completion tracking, CSV and JSON exports, and print-friendly reports.
- Browser-local persistence and a reset-to-demo action.

## Run locally

No packages or API keys are required. From this repository:

```bash
python -m http.server 8000 --directory dist
```

Open http://localhost:8000 in your browser. Use GitHub Pages or any static host to deploy the files inside `dist/`.

## Test

Requires Node.js 18 or newer:

```bash
node --test tests/risk-engine.test.js
```

The tests cover the minimum and maximum scores, the time pressure clamp, documentation impact, threshold behavior, critical-process rehearsal and plan deadlines.

## Design and architecture

```mermaid
flowchart TD
  A[Assessment form] --> B[Risk engine]
  B --> C[Explainable factor breakdown]
  B --> D[Risk summaries]
  A --> E[Rule based plan generator]
  E --> F[Task checklist]
  F --> G[Browser local storage]
  A --> G
  G --> H[Reports and exports]
```

- `dist/index.html`: accessible UI and native forms/dialogs.
- `dist/styles.css`: responsive interface.
- `dist/risk-engine.js`: pure reusable scoring and checklist logic.
- `dist/app.js`: view rendering, events, browser persistence and CSV/JSON generation.
- `tests/risk-engine.test.js`: independent unit tests.

## Risk model

Risk = 30 × (criticality − 1)/4 + 25 × (1 − documentation/100) + 25 × (1 − backup/100) + 20 × (1 − clamped days remaining/30). The score is rounded to the nearest integer. Criticality is 1–5, documentation and backup coverage are 0–100%, and time remaining is clamped to 0–30 days.

High: 70–100. Medium: 40–69. Low: 0–39.

The score measures estimated process continuity risk, not employee performance. These weights and thresholds are illustrative and not scientifically validated. This implementation uses rule-based plan generation, not an LLM.

## Data and limitations

All included names and assessments are synthetic. This is a single-user prototype using localStorage; it has no multi-user authentication, database, server-side AI, or enterprise security controls. Do not enter confidential employee data. Exports must be handled appropriately. Organizational managers should verify the input data, scores and handover plans before relying on them.

Future enhancements: authenticated role-based collaboration, encrypted backend storage, auditable approvals, structured file attachments and optional human-reviewed LLM assistance.
