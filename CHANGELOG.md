# Changelog

All notable changes to the PPH Risk Scoring Agent are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
Versioning: [Semantic Versioning](https://semver.org/)

---

## [1.0.0] — 2026-03-28

### Added
- LangGraph 8-node risk scoring state machine
  - `intake` — patient clinical data validation and ingestion
  - `evaluate_risk_factors` — AWHONN/ACOG antepartum criteria evaluation
  - `compute_baseline_score` — weighted cumulative score calculation
  - `assess_delivery_context` — intrapartum modifier application
  - `assign_risk_tier` — LOW / MEDIUM / HIGH tier assignment
  - `recommend_intervention` — tier-specific protocol recommendation
  - `trigger_alert` — HIGH tier care team notification
  - `audit_log` — append-only event write on every transition
- AWHONN/ACOG antepartum risk factor scoring (7 factors, weighted)
- Intrapartum modifier set (5 events: prolonged labor, chorioamnionitis, MgSO4, general anesthesia, operative delivery)
- Risk tier assignment: LOW (0–1), MEDIUM (2–3), HIGH (4+)
- Tier-gated alert routing: LOW = no alert; MEDIUM = nursing protocol; HIGH = OB physician immediate notification
- `score_overridden_by_clinician` audit event with `override_reason` field
- Append-only `pph_risk_audit_log` (PostgreSQL + asyncpg) — 11 distinct event types
- Stateful LangGraph thread persistence across intrapartum updates
- `audit/models.py`, `audit/logger.py`, `audit/queries.py`
- `audit/migrations/001_create_pph_risk_audit_log.sql`
- `get_risk_tier_distribution()` and `get_clinician_override_rate()` analytics queries

---

## [Unreleased]

### Planned
- Epic FHIR live patient data integration via `ehr-mcp`
- Continuous post-delivery monitoring agent (4h, 8h, 24h intervals)
- Alert routing to Epic In-Basket via `Task` FHIR write-back
- Model recalibration pipeline using clinician override data
- LangSmith tracing integration for production observability
