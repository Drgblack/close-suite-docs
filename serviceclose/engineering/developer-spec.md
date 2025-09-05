# ServiceClose — Developer Specification (v0.1)

## 1) Architecture
- Extension (MV3) panel + web app.
- API surfaces: /drafts (generate), /entities (domain objects), /telemetry (events).

## 2) Data Model (minimal)
- Core entities for ServiceClose, relationships, and verification flags.

## 3) Onboarding Instrumentation
- Events: open_panel, challenge_viewed, draft_generated, insert_clicked, personalize_used, trial_prompt_shown, trial_started.
- KPIs: activation rate, TTFI, draft acceptance, trial start rate.

## 4) Compliance & Safety
- Domain guardrails, disclaimers, forbidden claims, fact-verification badges.

## 5) Performance Targets
- First draft P50 < 2s, P95 < 4s (stubbed in dev, gated in prod).

## 6) Roadmap Hooks
- v1.1: QoL (sheet sync, light CRM link) if applicable.
- v1.2: Official connectors (e.g., MLS/RESO or domain equivalent) with consent.
