# System Output Templates (`/outputs/`)

## Summary
Exact UI formats rendered from Claude's JSON outputs into Slack Block Kit, HubSpot Notes, Freshdesk Private Notes, and Gmail Drafts. Every output carries DLP verification and Git prompt SHA metadata.

## Files in This Folder
* [`output_01_pre_call_brief.md`](output_01_pre_call_brief.md) — Slack `#gtm-alerts` card + HubSpot Pinned Note.
* [`output_02_post_call_summary_and_draft.md`](output_02_post_call_summary_and_draft.md) — HubSpot Call Takeaway Note + Staged Gmail Draft.
* [`output_03_closed_won_handoff_dossier.md`](output_03_closed_won_handoff_dossier.md) — Slack Approval Card → Freshdesk Onboarding Note.
* [`output_04_freshdesk_triage_and_breaker.md`](output_04_freshdesk_triage_and_breaker.md) — Freshdesk Yellow Private Note + Slack Outreach Circuit-Breaker Card.
* [`output_05_weekly_marketplace_pulse.md`](output_05_weekly_marketplace_pulse.md) — Monday 8 AM Slack `#gtm-weekly` Digest.
