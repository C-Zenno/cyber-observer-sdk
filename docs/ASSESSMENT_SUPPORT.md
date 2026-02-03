# Assessment Support (Evidence-Only)

**Posture:** Stage-0 / observer-only / non-authoritative

This document describes how artifacts may be used as evidence inputs in control validation, evidence attachment, and program review workflows. It does not define methods, procedures, or operational guidance.

**Categories are external labels; artifacts do not assert category membership.**

---

## What "support" means here

Support means:
- producing non-content evidence records that can be attached to a review packet
- enabling repeatable, window-qualified evidence trails
- helping distinguish "checkbox assertions" from "observed evidence"

Support does NOT mean:
- risk scoring
- loss/ROI quantification
- detection claims
- response guidance

---

## Evidence primitives (what you get)

Public Phase-1 emits:
- **Run receipts**: what was declared (posture + instrument labels + schema versions)
- **Windowed event-shape records**: vectors describing event inter-arrival structure and density over windows
- **Bundles**: containers for receipts + records

All artifacts are:
- non-content
- non-semantic
- non-authoritative

---

## Example evidence attachment patterns (non-operational)

The following are *attachment patterns*, not prescriptions.

### Ransomware readiness
- evidence of regular operational event continuity (windowed, non-content)
- evidence trails showing stability/instability of event structure over time
- read-only attestations can be paired externally (not produced here)

### Phishing exposure (workflow integrity)
- evidence of unusual event-shape shifts at the interaction layer (no content, no meaning)
- evidence of session boundary changes (focus/blur, foreground timing) as structure only

### Data loss / exfiltration posture
- evidence of topology/volume shape when available as non-content counts/timing
- evidence of channel shift as "new event path appears" (no payload)

---

## Claim ceiling (allowed statements)

Allowed:
- "These artifacts conform to schema X."
- "These records were emitted under Stage-0 observer-only posture."
- "This is a window-qualified evidence record."

Not allowed:
- "This indicates phishing/ransomware/exfiltration."
- "This reduces expected loss by $X."
- "This proves a security conclusion."
- "This should trigger an action."

---

## Consumer responsibility

Downstream consumers must preserve the posture:
- artifacts are evidence records only
- any scoring, categorization, or actioning is out of scope and prohibited for OEL-1 evaluation use
