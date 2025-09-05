# RealtyClose — Listing Ingestion & Verification Plan (v1 → v1.2)

## v1 (MVP)
**Data sources**
- Quick Add (UI) with address autocomplete; agent fills core fields.
- CSV import (template); server validates/maps; bulk create.
- Paste a URL (brokerage/public listing): parse schema.org/JSON-LD/OpenGraph to prefill; user confirms.
- Email assist: when threads mention an address or URL, suggest “Create/Link Property”.

**Verification**
- Every fact has `source` + `verified`: `manual|csv|email|url-scan` (later `mls`).
- Drafts show **Verified** (green) or **Needs confirmation** (amber) next to injected facts.

**Matching & de-dupe**
- Fuzzy match on normalized address + optional listing URL; show confidence and quick override.

**UX**
- First-run checklist: Quick Add · Import CSV · Paste URL.
- Gmail sidebar empty state: “Link a property” with the same 3 options.

**Compliance**
- No MLS scraping. Users attest rights to import/use. Keep an audit trail (`who/when/source`).

## v1.1 (QoL)
- Optional Google Sheet sync (read-only pull on demand).
- Light CRM contact linking from the sidebar.

## v1.2 (Official connectors)
- RESO Web API / MLS via approved vendors; brokerage consent; nightly refresh; field restrictions.
- Facts marked `source: "mls"` with elevated confidence.

## Minimal Data Model
- Property: id, structured+normalized address, price, status, beds, baths, sqft, type, photos[], description, `canonical_url`, `created_by`, `updated_at`.
- ListingSource: property_id, source_type, source_id/url, fetched_at, fields[].
- (Optional) Fact versions per field: value, source_id, verified, seen_at.

## Acceptance Criteria
- Add/Import/Paste creates a Property in < 5s with inline validation.
- Correct property suggested ≥ 90% on exact addresses.
- Drafts never assert unverified values (use […] or amber warning).
- All injected facts show verification state and expandable source.
