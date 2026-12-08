# Pillar 3: What Happens in the Market (`/market_memory/`)

## Summary
Standardizes dynamic marketplace telemetry across BigQuery (`raw_clean`) and GitHub so **Account Histories**, **Win/Loss Reasons**, and **Competitor Updates** stay structured, queryable, and PHI-free.

## Marketplace Data Model Split
* **Supply (Therapists / B2B Partners):** Tracked individually per account (`HubSpot` + `vw_provider_360`).
* **Demand (Patients):** Tracked strictly as **de-identified aggregate cohorts** grouped by `state_code + specialty + payment_type` (`vw_liquidity_pulse`).

## Files in This Folder
* [`account_and_cohort_history.md`](account_and_cohort_history.md) — Provider Account History Card + Aggregate Patient Cohort Card templates.
* [`win_loss_and_churn_taxonomy.md`](win_loss_and_churn_taxonomy.md) — Fixed HubSpot/Freshdesk dropdown codes for both sides of the marketplace.
* [`competitor_changelog.md`](competitor_changelog.md) — Weekly verified competitor shift log.
