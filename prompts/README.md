# Modular Claude Workflow Skills (`/prompts/`)

## Summary
Version-controlled prompt specs executed by `app/brain.py` on **Claude (Vertex AI under GCP BAA + ZDR)**. Every prompt outputs strict JSON (logged to `raw_clean.asset_audit_log`) before rendering into native UI formats.

## Universal Prompt Rules (Enforced in All 5 Skills)
1. **Strict Grounding:** Cite exact HubSpot ID, Freshdesk Ticket ID, Call ID, or `/context/*.md` section for every claim.
2. **No Guessing:** Output `UNKNOWN — VERIFY BEFORE SENDING` for any missing rate, policy, or `[TBD — DO NOT GUESS]` item.
3. **Zero PHI:** Inputs are pre-scrubbed by Cloud DLP; outputs fail-closed if outbound DLP flags any HIPAA identifier.

## Skill Index
| Skill File | Trigger | Gate | Target UI |
|---|---|---|---|
| [`skill_01_pre_call_brief.md`](skill_01_pre_call_brief.md) | Meeting booked (15m prior) or `/brief` | Tier 1 Auto | Slack `#gtm-alerts` + HubSpot Pinned Note |
| [`skill_02_post_call_followup.md`](skill_02_post_call_followup.md) | Voice/Twilio call ends or `/draft` | Tier 2 Draft | HubSpot Call Note + Rep Gmail Draft |
| [`skill_03_closed_won_handoff.md`](skill_03_closed_won_handoff.md) | HubSpot Deal → `Closed-Won` | Tier 2 1-Click | Slack Approval → Freshdesk Note |
| [`skill_04_ticket_concierge_triage.md`](skill_04_ticket_concierge_triage.md) | New Freshdesk ticket | Tier 0/2 | Freshdesk Yellow Private Note + Circuit Breaker |
| [`skill_05_weekly_marketplace_pulse.md`](skill_05_weekly_marketplace_pulse.md) | Mon 8:00 AM Cron | Tier 1 / PR | Slack `#gtm-weekly` + Copy-ready GitHub Diffs |
