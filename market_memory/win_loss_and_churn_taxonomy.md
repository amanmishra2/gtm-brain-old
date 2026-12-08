# Two-Sided Win/Loss & Churn Taxonomy

## Summary & Guide
* **Purpose:** Standardized picklist codes preventing messy free-text reporting in HubSpot (Supply) and Freshdesk/BigQuery (Demand).
* **Owner:** Sales Lead (Supply codes) + CX Lead (Demand codes).
* **Consumed By:** `raw_clean.win_loss_churn_log` and Skill 05 (Weekly Marketplace Pulse).

---

## 1. Supply Side — Therapist Outcome Picklist (HubSpot Dropdown)
| Outcome | Standardized Code | Definition / Threshold | Linked Action |
|---|---|---|---|
| Won | `WON_PAYOUT_ECONOMICS` | Signed primarily for payout/fee structure | Standard onboarding |
| Won | `WON_REFERRAL_VELOCITY` | Signed to fill open calendar slots fast | Priority matching sprint |
| Won | `WON_ADMIN_RELIEF` | Signed to offload billing/claims/intake | Share EHR/billing quick-start |
| Closed-Lost | `LOST_PAYOUT_TOO_LOW` | Expected `> [PLACEHOLDER: $ rate]` | Log delta in `competitor_changelog.md` |
| Closed-Lost | `LOST_PREFERS_OWN_CONTRACTS` | Unwilling to bill under platform contracts | Tag for cash-pay / future model |
| Closed-Lost | `LOST_CREDENTIALING_DELAY` | Timeline exceeded `[PLACEHOLDER: X wks]` | Audit credentialing queue |
| Closed-Lost | `LOST_COMPETITOR_CHOSEN` | Chose `[PLACEHOLDER: Competitor]` | Update `playbooks/battlecards.md` |
| Churned | `CHURN_LOW_FILL_RATE` | Below `[PLACEHOLDER: X sessions/wk]` | Review local demand & bio QA |
| Churned | `CHURN_EHR_FRICTION` | Left over notes/calendar/video workflow | Escalate to Product backlog |
| Churned | `CHURN_PAYOUT_ISSUES` | Left over payout delays or billing disputes | Finance & CX post-mortem |

## 2. Demand Side — De-Identified Patient Funnel Tags (Freshdesk / BigQuery)
| Funnel Stage | Standardized Tag | Definition / Threshold | Linked Action |
|---|---|---|---|
| Drop-Off | `DROP_PRICE_OR_COPAY_SHOCK` | Abandoned at price/copay reveal | Refine upfront pricing copy |
| Drop-Off | `DROP_INSURANCE_NOT_ACCEPTED` | Carrier not in-network | Rank carrier for paneling roadmap |
| Drop-Off | `DROP_WAIT_TIME_TOO_LONG` | Next slot `> [PLACEHOLDER: X hrs]` | Fire supply-starved Clay alert |
| Drop-Off | `DROP_NO_SPECIALTY_MATCH` | Zero clinicians matching specialty/state | Add specialty to Clay target list |
| Rematch | `REMATCH_THERAPIST_FIT` | Requested switch on clinical style/fit | Issue credit + rematch `<24h` |
| Rematch | `REMATCH_SCHEDULING_CONFLICT` | Provider hours changed / mismatch | Audit provider calendar sync |
| Churn | `CHURN_TECH_VIDEO_ISSUE` | Dropped after video/audio failure | Engineering alert + CX tech check |
| Churn | `CHURN_GRADUATED_SUCCESS` | Completed care goals | Close loop positively |
| Exclusion | `EXCLUDED_HIGHER_LEVEL_OF_CARE` | Clinical scope exceeds telehealth | Execute care-referral protocol |
