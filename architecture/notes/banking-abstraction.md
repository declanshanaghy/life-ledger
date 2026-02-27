# Architecture Note: Banking Aggregator Abstraction Layer

**Logged by:** Freya (Product Owner) on behalf of engineering requirement
**Date:** 2026-02-26
**Status:** Pre-design — to be resolved before Sprint 1 implementation

---

## Context

The product brief establishes a dual-aggregator model: Plaid as primary (US/Canada/EU) and Salt Edge as secondary (UK/EU Open Banking). The product requirement is that users see a single unified account-linking experience regardless of which aggregator serves their institution.

As the product expands geographically, additional aggregators or direct Open Banking connections may be introduced (e.g. Truelayer for UK/EU, MX for North America, Basiq for Australia/NZ). Routing decisions will be based on the user's detected region and the institution selected.

---

## Engineering Note (from Freya, product-side input)

An abstraction layer must be designed for all banking aggregator interfaces so that:

1. **Routing is hidden from the product layer.** The product brief defines a unified account-linking UX. The implementation must not bleed aggregator-specific details (auth flows, data shapes, error codes) into the user-facing product.

2. **Aggregator selection is geolocation-driven.** The routing decision — which aggregator to use for a given institution — must be made by configuration, not by hardcoded product logic. This allows new regions and aggregators to be added without product or UX changes.

3. **Data normalisation happens at the abstraction boundary.** Both Plaid and Salt Edge return different field names, data structures, and error codes. The abstraction layer normalises these into a single internal schema before the data reaches the product or UI layers.

4. **The aggregated-vs-raw decision is made at the abstraction layer.** The product requires aggregated statistics endpoints to be preferred over raw transaction feeds (see Section 7 of the product brief). The abstraction layer is responsible for selecting the appropriate endpoint for each institution and aggregator combination, and for flagging to the UI whether a given account is served by aggregated or raw data.

5. **BYOK routing.** If the BYOK (Bring Your Own Key) feature is implemented, the encryption-at-rest decision for an account's synced data must be made at or below the abstraction layer, not above it.

---

## Decision Required

FiremanDecko to design and document the abstraction layer architecture (ADR recommended) before implementation of account linking begins. The abstraction layer is a foundational dependency for:

- Account linking (Sprint 1 candidate)
- Automated Ledger / cash flow aggregation
- Aggregated statistics vs. raw transaction routing
- Any future aggregator additions

---

## Open Questions for FiremanDecko

- Should the abstraction layer be a separate internal service, or a well-defined module boundary within the monolith?
- How are aggregator credentials and API keys managed across environments (dev, staging, production)?
- What is the fallback behaviour if the primary aggregator (Plaid) is unavailable for a US user — does Salt Edge cover any US institutions as a fallback, or is the fallback always manual entry?
- How does the abstraction layer handle institutions that are available on both aggregators (e.g. large EU banks on both Plaid and Salt Edge)?
