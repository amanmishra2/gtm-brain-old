# Operations — Engineering Blueprint, 10-Day Sprint & Cost (11-Person Scale)

## Summary
Practical implementation guide for deploying the single Cloud Run service (`gtm-brain`), wiring all 7 FastAPI endpoints, shipping in 10 working days, and running at **~$75–$220/month** ($0 new SaaS) for an 11-person team (3 Marketing, 5 Sales, 3 CX).

## FastAPI Endpoints (`app/main.py`)
| Route | Source | Workflow / Action | Auth & Gate |
|---|---|---|---|
| `POST /webhooks/hubspot` | HubSpot | Meeting booked → W1 Brief; Closed-Won → W3 Handoff; Account sync | Signature verify + Cloud DLP |
| `POST /webhooks/freshdesk` | Freshdesk | New ticket → Hash lookup + Tier 0 Crisis check + W4 Triage + Circuit Breaker | Webhook token + Cloud DLP |
| `POST /webhooks/calls` | Twilio / Google Voice | Post-call STT + DLP → W2 HubSpot Note + Gmail Draft | Signature verify + Cloud DLP |
| `POST /slack/events` | Slack Bolt | `/brief`, `/draft`, `/pause`, `/resume` + Approve/Edit/Feedback buttons | Signing secret + Outbound DLP |
| `POST /cron/weekly-voc` | Cloud Scheduler (Mon 8 AM) | W5 Weekly Marketplace Pulse → `#gtm-weekly` | GCP OIDC IAM token |
| `POST /cron/sync-hubspot` | Cloud Scheduler (Nightly) | Syncs `vw_provider_360` → 4 HubSpot custom properties | GCP OIDC IAM token |
| `GET /health` | Cloud Run | Liveness probe (zero infra metadata exposed) | Health check |

## 10-Day Build Plan (1 Technical Builder)
| Days | Deliverable |
|---|---|
| **Days 1–2** | Deploy PostgreSQL aggregate views + `bq_gtm_readonly`; create BigQuery `raw_clean` & `brain_views`; build fail-closed `dlp.py` + `lookup.py` + `pytest` PHI traps |
| **Days 3–4** | Merge completed `/context/` & `/playbooks/` PR; build `brain.py` (Vertex AI Claude + Gate 2 verifier); deploy `main.py` to Cloud Run via GitHub Actions |
| **Days 5–6** | Ship **W4** (Freshdesk Private Notes + HubSpot `gtm_pause_outreach` Circuit Breaker) & **W3** (Closed-Won Slack Approval → Freshdesk Note) |
| **Days 7–8** | Ship **W1** (Pre-Call Briefs tagged `@owner` across 5 Sales reps) & **W2** (Voice/Twilio STT → HubSpot Note + Gmail Drafts) |
| **Days 9–10** | Ship **W5** (Monday `#gtm-weekly` Pulse); run 10 synthetic PHI/claims/crisis tests; 30-min live onboarding with all 11 team members |

## Monthly Operating Cost (Scaled for 11-Person GTM Team)
| Component | Estimated Monthly Workload (3 Mktg / 5 Sales / 3 CX) | Est. Monthly Cost |
|---|---|---|
| Incremental SaaS (Fivetran, Census, etc.) | Eliminated (100% existing stack) | **$0** |
| GCP Cloud Run (`gtm-brain`) | ~15k–25k webhook/cron requests (scales to zero) | $0 – $15 |
| BigQuery (`raw_clean` + `brain_views`) | <150 GB queried/month | $5 – $20 |
| Google Cloud DLP | ~6k–10k scrubbed tickets, calls & outputs | $10 – $35 |
| Google Cloud Speech-to-Text (Chirp 2) | ~2,500–4,500 call mins/month across 5 Sales + 3 CX | $40 – $75 |
| Claude on GCP Vertex AI (Sonnet + Haiku) | ~250 briefs, ~800 triages, ~200 call summaries/drafts | $25 – $80 |
| **Total Incremental Run-Rate** | **HIPAA-compliant under existing GCP BAA** | **~$80 – $225 / mo** |

* **Ongoing Maintenance:** ~1–2 hrs/week (reviewing `👎 Flag Issue` rows in `asset_audit_log` + merging weekly `/context/` PRs).

## Files in This Folder
* [`fill_in_workshop_11_person.md`](fill_in_workshop_11_person.md) — 60-minute fill-in sprint dividing all templates across 3 Marketing, 5 Sales, and 3 CX.
* [`pre_merge_quality_checklist.md`](pre_merge_quality_checklist.md) — 7-point "Claude-Ready" verification checklist before merging to `main`.
