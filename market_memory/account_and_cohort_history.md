# Account History & Patient Cohort Display Templates

## Summary & Guide
* **Purpose:** Defines exact fields displayed for individual Therapist Accounts (Supply) vs. anonymized Patient Cohorts (Demand).
* **Consumed By:** Slack `/brief`, HubSpot Pinned Notes, and Monday liquidity reviews across all 11 GTM members.
* **Privacy Rule:** Zero individual patient identities ever appear on either card.

---

## 1. Supply — Therapist Account History Card
```text
================================================================================
[THERAPIST ACCOUNT HISTORY] [PLACEHOLDER: Clinician Name, License]
States: [PLACEHOLDER: State Codes] | Specialties: [PLACEHOLDER: Top 3]
Stage: [Prospect / Credentialing / Live / At-Risk / Churned] | Owner: @[sales_rep]
Outreach Status: [CLEAR / PAUSED — Open Payout Ticket]
================================================================================
PERFORMANCE (POSTGRESQL vw_provider_metrics — ZERO PHI)
* Live Since: [YYYY-MM-DD] | Weekly Open Slots: [#]
* Fill Rate (30d): [%] (Target: [%]) | Completed Sessions (30d): [#]
* Provider Late-Cancel (30d): [%] | Patient Rematch Rate (90d): [%]
* Open Tickets: [# + Scrubbed Theme]

RELATIONSHIP TIMELINE (HUBSPOT + calls_clean)
* Source: [Clay NPI / Referral / Inbound] | Desired Caseload: [#/wk]
* Tooling/Payout Notes: [PLACEHOLDER: EHR, schedule blocks, rate expectations]
* Last Touchpoint: [YYYY-MM-DD — 1-line summary — Owner]
* Next Action: [Pulled from playbooks/gtm_playbooks.md]
================================================================================
```

## 2. Demand — Aggregate Patient Cohort Card (Zero PHI)
```text
================================================================================
[AGGREGATE PATIENT COHORT] [State] | [Specialty] | [Insurance / Cash-Pay]
Window: Trailing 7 Days (Suppressed if < 5 intakes)
================================================================================
* Intake Starts: [#] | Booked Conversion: [%]
* Median Time-to-First-Session: [X hrs] | Unmatched Intakes: [#]
* Session 1 No-Show Rate: [%] | Session 2+ Rebook Rate (30d): [%]
* Post-Session 1 Rematch Rate: [%]
* Top 3 Scrubbed Ticket Frictions: 1. [Theme] | 2. [Theme] | 3. [Theme]
================================================================================
```
