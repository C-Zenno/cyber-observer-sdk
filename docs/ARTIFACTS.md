# Artifacts (CAM-CYBER-EVENT)

**Posture:** Stage-0 / observer-only / non-authoritative
**Instrument:** `CAM-CYBER-EVENT` (interaction / event-shape observer)

---

## Overview

Phase-1 emits three artifact types. All are non-content, non-semantic, non-authoritative, non-invertible, and time-bounded.

No JSON schema files are published in Phase-1. This document describes artifact structure at the docs level only.

---

## 1. Run Receipt

A declaration of what was observed and under what posture.

**Required fields:**
- instrument label (`CAM-CYBER-EVENT`)
- posture declaration (Stage-0, observer-only, non-authoritative)
- schema version
- window bounds (start, end)
- emission timestamp

**Prohibited fields:**
- scores, rankings, severity, confidence
- identity or attribution
- decisions or recommended actions
- content or payload

---

## 2. Windowed Event-Shape Records

Vectors describing event inter-arrival structure and temporal density over declared windows.

**Required fields:**
- window bounds (start, end)
- event-shape vector (structural descriptor)
- minimal structural metadata (event count, window duration)
- provenance (instrument label, schema version)

**Prohibited fields:**
- content, payload, or message bodies
- identity, user attribution, or behavioral profiles
- scores, rankings, or severity labels
- semantic labels or category assignments

**Non-invertibility requirement:** It must not be possible to reconstruct original events, content, or identity from the artifact.

---

## 3. Bundles

Containers for receipts + records. A bundle groups a run receipt with its associated event-shape records.

**Required fields:**
- bundle identifier
- run receipt (embedded or referenced)
- record list
- emission timestamp

**Prohibited fields:**
- Same as individual records (no content, identity, scores, decisions)

---

## Properties (All Artifacts)

| Property | Requirement |
|----------|-------------|
| Non-content | Must not contain or reconstruct original content |
| Non-semantic | Must not assign meaning, intent, or category |
| Non-authoritative | Must not confer authority, certification, or approval |
| Non-invertible | Must not enable reconstruction of source events |
| Time-bounded | Must declare explicit window bounds |
| Evidence-only | Must be usable as evidence attachment, not as decision input |

---

*Docs-only artifact description. No JSON schemas in Phase-1.*
