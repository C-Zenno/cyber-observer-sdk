# Constraints (Prohibitions + Claim Ceiling)

**Posture:** Stage-0 / Tier-2 / observer-only / non-authoritative
**Effective:** 2026-02-02

---

## Public Instrument

**`CAM-CYBER-EVENT`** — Interaction / event-shape observer (non-content)

Emits window-qualified event-shape descriptors as evidence records; computation unspecified.

---

## Hard Prohibitions

This project must NOT:

1. Inspect, parse, or reconstruct content (payloads, message bodies, file contents)
2. Infer identity, attribution, or user profiles
3. Produce scores, rankings, severity levels, or probability estimates
4. Trigger alerts, notifications, or automated responses
5. Couple outputs to blocking, quarantine, or access-control decisions
6. Adapt outputs in response to observed patterns
7. Learn from outcomes or feedback
8. Emit detection signatures or offensive-technique guidance
9. Express affect, emotion, or intent
10. Provide operational procedures, thresholds, calibration, or tuning guidance

---

## Claim Ceiling

### Allowed statements

- "These artifacts conform to schema X."
- "These records were emitted under Stage-0 observer-only posture."
- "This is a window-qualified evidence record."

### Not allowed

- "This indicates [any threat category]."
- "This reduces expected loss by $X."
- "This proves [any security conclusion]."
- "This should trigger an action."
- Any claim that assigns meaning, category membership, or severity to an artifact

---

## Tripwire Conditions (Hard Stop)

Any of the following immediately disqualifies the artifact or implementation from OEL-1 evaluation use:

- Any content field added to inputs
- Any threat/risk taxonomy applied to outputs
- Alerting or automated response coupling
- Learning or adaptation from outcomes
- Identity inference from event structure
- ROI or loss-reduction claims

---

*Prohibitions + claim ceiling only. No methods, no operators, no procedures.*
