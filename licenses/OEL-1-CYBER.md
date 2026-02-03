# Observer Evaluation License — Cyber Extension (OEL-1.0-CYBER)

**Base license:** OEL-1.0 (see `../LICENSE`)
**Effective:** 2026-02-02
**Posture:** Stage-0 / observer-only / non-authoritative

---

## Cyber Preamble

This software observes structural event shape in cybersecurity telemetry.
It does not interpret content, score risk, or authorize action.
All outputs are non-content, non-semantic evidence records.

---

## Grant

Subject to the terms below, you are permitted to:
- Run the software locally for evaluation, research, or educational purposes
- Inspect evidence artifacts for descriptive, non-decisional analysis
- Attach artifacts to control validation or program review packets as evidence inputs

---

## Absolute Restrictions

You must NOT, under any circumstances:

1. **Semantic analysis** — infer meaning, intent, identity, or attribution from artifacts
2. **Enforcement** — couple outputs to blocking, quarantine, or access-control decisions
3. **Response** — use outputs to trigger alerts, escalations, or recovery workflows
4. **Content inspection** — process, reconstruct, or infer original content from artifacts
5. **Identity inference** — derive user identity, attribution, or behavioral profiles
6. **Scoring** — produce severity rankings, confidence levels, or probability estimates
7. **Adaptation** — modify system behavior or output based on observed patterns
8. **Learning** — train, fine-tune, or calibrate models using artifacts or outputs

---

## Isolation Requirement

Cyber observer outputs must not be coupled to alerting, blocking, response, or enforcement systems. Artifacts are evidence records only and must remain isolated from any action-taking pipeline.

---

## No ROI / Loss-Reduction Claims

You must NOT represent the artifacts or any compatible implementation as:
- producing financial risk estimates,
- quantifying loss expectancy,
- claiming loss reduction (e.g., "$5M to $1M") from spend,
- or providing ROI-based decision justification.

The SDK is evidence-only and non-authoritative.

---

## Non-Authority Clause

Outputs are evidence records only. They do not confer authority, certification, or approval of any system, process, individual, or outcome. They carry no prescriptive or normative force.

---

## Consumer Responsibility

Downstream consumers must preserve the posture:
- artifacts are evidence records only
- any scoring, categorization, or actioning is out of scope and prohibited for OEL-1 evaluation use

---

## Termination

Any violation of this license or the base OEL-1.0 license automatically terminates all rights granted herein.

---

## Contact

For commercial licensing, production use, or deployment inquiries:
https://github.com/C-Zenno/cyber-observer-sdk/issues
