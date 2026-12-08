# Approval Gate Matrix (All Assets & Actions)

## Summary & Guide
* **Purpose:** Definitive governance lookup defining required automated checks, human approvals, timeout behaviors, and rollback steps for every GTM Brain output and state change.
* **Owner:** Founder / Compliance Lead + Sales/Marketing/CX Leads.
* **Used By:** `app/brain.py` risk router and GitHub branch protection rules.

---

## Master Approval Gate Matrix
| # | Output / System Action | Risk Tier | Gate 1 (DLP In/Out) | Gate 2 (Grounding & Claims) | Gate 3 (Human Approval) | Timeout / Non-Response | Rollback / Undo |
|---|---|---|---|---|---|---|---|
| **1** | **Pre-Call Brief** *(Slack + HubSpot Note)* | Tier 1 (Internal) | Mandatory In & Out | Schema + BigQuery fact match + citations | Auto-published; post-publish `[👍/👎 Flag]` | N/A | Delete/overwrite HubSpot Note; log issue |
| **2** | **Post-Call Summary Note** *(HubSpot)* | Tier 1 (Internal) | Mandatory In & Out | Transcript citations + `UNKNOWN` rule | Auto-logged; owning Sales rep edits inline | N/A | Edit/delete Note in HubSpot |
| **3** | **Weekly Marketplace Pulse** *(Slack `#gtm-weekly`)* | Tier 1 (Internal) | Mandatory In & Out | Aggregate counts verified against BigQuery | Auto-published Mon 8 AM; 11-person review | N/A | N/A (read-only internal digest) |
| **4** | **Outreach Circuit Breaker** *(`gtm_pause_outreach = TRUE`)* | Tier 1B (Safety) | Mandatory Inbound | Deterministic SQL (`P1 open` OR `>=3 tickets/24h`) | Auto-enforced immediately; CX/Sales can `[Override & Resume]` | Stays paused until ticket closes + 7d cooldown or `/resume` | 1-click `[Override & Resume]` or `/resume` |
| **5** | **Gmail Follow-Up Draft** *(Therapist / Partner)* | Tier 2 (External 1:1) | Mandatory In & Out | `outbound_and_compliance_rules.md` + `pricing_and_economics.md` | **Draft-Only Gate:** Saved in owning Sales rep's Drafts; rep MUST review & click Send | Never auto-sent; expires harmlessly in Drafts | Delete draft in Gmail |
| **6** | **Freshdesk Triage Reply Draft** *(Patient / Provider)* | Tier 2 (Care-Adjacent) | Mandatory In & Out | `outbound_and_compliance_rules.md` + Emergency Detector | **Private-Note-Only Gate:** Yellow internal note; CX rep verifies patient in Internal App, edits & sends | Never auto-sent; stays in normal CX SLA queue | Ignore/delete Private Note |
| **7** | **Closed-Won Handoff Dossier** *(Push to Freshdesk)* | Tier 2 (Operational) | Mandatory In & Out | Deal ID + call citations verified | **1-Click Slack Gate:** Owning Sales rep clicks `[Approve & Push]` or `[Edit]` | Reminder ping after 4 business hrs; never pushes unapproved | Edit/update Freshdesk Note |
| **8** | **Clinical Emergency Signal** *(Self-harm / Acute Crisis)* | Tier 0 (Emergency) | Inbound intercept | Deterministic crisis keyword/classifier trigger | **Hard AI Suppression:** Claude NEVER drafts; immediate red alert in `#gtm-alerts` + Freshdesk Urgent | Escalates via Freshdesk/Twilio on-call rules | Human clinical triage protocol |
| **9** | **Edits to `/context/*.md` or `/playbooks/*.md`** | Tier 3 (System Truth) | GitHub Actions PHI/secret scan | Markdown lint + placeholder check | **GitHub PR Gate:** 1 peer approval (cross-functional lead) before merge | Stays in PR branch; live brain unchanged | `git revert` (< 2 mins) |
| **10** | **Edits to `/prompts/*.md`, `/sql/`, `/app/`** | Tier 3 (Code/Logic) | GitHub Actions PHI/secret scan | `pytest` 10-case sanity & DLP regression suite | **GitHub PR Gate:** 1 peer review + passing CI before Cloud Run deploy | Deploy blocked until fixed | Cloud Run 1-click revision rollback |
