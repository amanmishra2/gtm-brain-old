---
asset_id: "playbook_gtm_execution"
owner: "[PLACEHOLDER: Sales Lead + Marketing Lead + CX Lead]"
last_updated: "[YYYY-MM-DD]"
review_cadence: "Monthly"
---

# Two-Sided GTM Execution Playbooks

## Summary & Guide
* **Purpose:** Defines repeatable lifecycle plays, SLAs, and supply-vs-demand liquidity balancing triggers across 3 Marketing, 5 Sales, and 3 CX members.
* **Consumed By:** Skill 01 (Next Best Action), Skill 04 (Liquidity Alerts), and HubSpot/Freshdesk task routing.
* **Author Rule:** Assign every stage to a specific sub-team and numeric SLA.

---

## 1. Supply Playbook: Therapist Recruiting → Activation → Retention
| Stage | Entry Trigger | Owner (11-Person Team) | Playbook Steps | SLA / Target |
|---|---|---|---|---|
| **1. Sourcing** | `[PLACEHOLDER: State/specialty supply gap alert]` | Supply Mktg (1 of 3) + Sales Lead | `[PLACEHOLDER: Clay NPI/directory filter -> HubSpot territory assignment across 5 Sales reps]` | `[PLACEHOLDER: X leads/wk]` |
| **2. Outbound & Screening** | `[PLACEHOLDER: Tier 1 therapist enriched]` | Assigned Sales Rep (1 of 5) | `[PLACEHOLDER: Email/Voice cadence + 15-min screening call]` | `[PLACEHOLDER: Reply <24h]` |
| **3. Credentialing & Setup** | `[PLACEHOLDER: Agreement signed]` | CX Onboarding (1 of 3) | `[PLACEHOLDER: License/CAQH verify, calendar sync, profile QA]` | `[PLACEHOLDER: Live in X days]` |
| **4. First 3 Sessions Sprint** | `[PLACEHOLDER: Profile live]` | CX Onboarding + Matching | `[PLACEHOLDER: Priority routing, booking check-in]` | `[PLACEHOLDER: 1st session <X days]` |
| **5. Low-Fill-Rate Save** | `[PLACEHOLDER: fill_rate < X% for 14d]` | Assigned Sales Rep + CX | `[PLACEHOLDER: Bio/slot audit + local demand boost]` | `[PLACEHOLDER: Outreach <48h]` |

## 2. Demand Playbook: Patient Intake → Booking → Retention
| Stage | Entry Trigger | Owner (11-Person Team) | Playbook Steps (HIPAA/TCPA Safe) | SLA / Target |
|---|---|---|---|---|
| **1. Intake Recovery** | `[PLACEHOLDER: Abandoned intake > X hrs]` | Lifecycle Mktg (1 of 3) | `[PLACEHOLDER: Opt-in email/SMS reminder; zero clinical terms in preview]` | `[PLACEHOLDER: Send at X hrs]` |
| **2. No-Show Prevention** | `[PLACEHOLDER: Session 1 booked]` | CX Concierge (1 of 3) | `[PLACEHOLDER: Twilio SMS reminders 24h & 1h + tech check link]` | `[PLACEHOLDER: No-show <X%]` |
| **3. Instant Rematch** | `[PLACEHOLDER: Poor fit flagged]` | CX Concierge (1 of 3) | `[PLACEHOLDER: Issue policy credit + present alternative matches]` | `[PLACEHOLDER: Rematch <24h]` |
| **4. Retention Check** | `[PLACEHOLDER: No session 2 after X days]` | Lifecycle Mktg / CX | `[PLACEHOLDER: Non-clinical opt-in check-in offering rematch/help]` | `[PLACEHOLDER: Rebook >X%]` |

## 3. Liquidity Balancing Triggers (BigQuery `vw_liquidity_pulse`)
* **Supply-Starved Market:**
  * *Trigger:* `[PLACEHOLDER: Median wait > 48h OR > X unmatched intakes in state/specialty]`
  * *Action:* Slack `#gtm-alerts` → Supply Mktg launches Clay NPI sprint + Demand Mktg trims ad spend in that state.
* **Idle-Supply Market:**
  * *Trigger:* `[PLACEHOLDER: > X% of live therapists in state at < 30% fill rate for 14d]`
  * *Action:* Slack `#gtm-alerts` → Demand Mktg shifts spend to that state/specialty + CX audits open evening/weekend slots.
