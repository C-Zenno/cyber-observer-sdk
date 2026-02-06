# Cyber Observer Telemetry Primitives — Phase-1 (Public)

**Posture:** Stage-0 / Tier-2 / observer-only / non-authoritative
**Outputs:** artifact-only evidence records (non-content)
**Scope:** non-semantic event/interaction shape telemetry
**Non-scope:** detection, interpretation, scoring, enforcement, response, reconstruction

This repository publishes a **docs-first contract surface** for Cyber Observer telemetry:
- **No code**
- **No operational procedures**
- **No thresholds, calibration, tuning**
- **No decision outputs**
- **No "risk reduction" or ROI claims**

It is designed to sit **under** control validation and program review conversations as an **evidence substrate** — without reading content and without taking action.

## What this supports

These artifacts can be used as inputs to:
- ransomware readiness evidence assembly
- phishing exposure reviews (workflow integrity, not content)
- access/process control validation (evidence trails, not decisions)
- audit evidence attachment (non-content telemetry)

**Important:** The SDK does **not** compute risk, maturity, or ROI. It emits evidence records only.

## What this does NOT do

This project must NOT be used to:
- infer meaning, intent, identity, attribution, or threat categories
- produce scores or rankings (risk, severity, confidence, probability)
- trigger alerts or actions, block/allow, or escalate
- provide any detection or prevention claim
- reconstruct original content from artifacts

## Instrument (Public Phase-1)

### `CAM-CYBER-EVENT` — Interaction / event-shape observer (non-content)

**Inputs (shape-only examples):**
- event timing (inter-arrival structure), windowed density, burst structure
- focus/blur and foreground/background transitions
- "paste occurred" as an event (never contents)
- generic system/app event timing (no payloads)

**Outputs:**
- run receipt (declared posture + instruments)
- windowed event-shape records (vectors + minimal structural metadata)
- bundles (receipt + records)

See: `docs/ARTIFACTS.md`

## Reserved

Additional instrument families may exist in non-public lanes; not shipped in this public Phase-1.

## Contracts

Receipt envelope and export discipline specs live in [`C-Zenno/zoa-contracts`](https://github.com/C-Zenno/zoa-contracts) (RE-V0 / ED-V0).

## License

Evaluation-only, observer-only. Outputs are evidence records, not decisions.
See `licenses/OEL-1-CYBER.md`.
