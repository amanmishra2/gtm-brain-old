# Architecture — Single-Brain Lean v2 & HIPAA Perimeter

## Summary
Single-service GCP architecture replacing enterprise ETL/Reverse-ETL bloat ($0 new SaaS) while enforcing a strict B2C patient privacy wall for an 11-person GTM team (3 Marketing, 5 Sales, 3 CX).

## What Was Cut vs. Lean v2 Replacement
| Cut (Enterprise Bloat) | Lean v2 Replacement | Advantage |
|---|---|---|
| Fivetran / Airbyte / Datastream CDC | BigQuery Federated Query to GCP Cloud SQL + direct webhooks | $0 ETL spend; runs natively inside GCP VPC |
| Census / Hightouch Reverse ETL | Direct REST API calls from Cloud Run to HubSpot & Freshdesk | Updates 4 custom HubSpot properties + Notes only |
| 4-Zone Lake + dbt Cloud + Composer | 2 BigQuery datasets (`raw_clean`, `brain_views`) + Scheduled Queries | SQL versioned in GitHub; zero orchestration overhead |
| Custom CRM/Helpdesk UI iframes | Native HubSpot Pinned Notes, Freshdesk Private Notes, Gmail Drafts | Zero frontend maintenance; instant adoption |
| Standalone Gmail scraper | Native HubSpot–Gmail 2-way sync | Commercial emails log natively to HubSpot |
| Compliance committee & eval SaaS | Cloud DLP API + local claims linter + 1-click Slack approvals | Sub-100ms automated Safe Harbor scrub under GCP BAA |

## System Architecture Diagram
```text
+======================================================================================+
|                 LEAN GTM BRAIN v2 (11-PERSON TEAM: 3 MKTG | 5 SALES | 3 CX)          |
+======================================================================================+

  [ SUPPLY / COMMERCIAL TOOLS ]                 [ DEMAND / CARE PERIMETER (PHI) ]
  * Clay ──(B2B/NPI enrich)──> HubSpot          * Internal App <──> PostgreSQL (GCP)
  * Gmail <──(native sync)───> HubSpot          * Freshdesk (Patient & Provider Tickets)
  * Google Voice ──(calls)───> Cloud Run        * Twilio (Patient SMS & Voice Calls)
                                                * Google Vault (Silent 6-Yr Archive)
               |                                          |
               | (Webhooks + HubSpot API)                 | (Webhooks + Federated SQL)
               v                                          v
+--------------------------------------------------------------------------------------+
|             ONE PYTHON FASTAPI SERVICE ON GOOGLE CLOUD RUN ("gtm-brain")             |
|  1. Webhook & Cron Router  : HubSpot, Freshdesk, Twilio, Voice, Slack, Scheduler     |
|  2. Cloud DLP Scrubber     : 1 API call strips 18 HIPAA IDs (Inbound & Outbound)     |
|  3. Context Loader         : Reads /context/*.md, /playbooks/*.md, /prompts/*.md     |
|  4. Claude on Vertex AI    : GCP BAA + Zero Data Retention (ZDR)                     |
|  5. Gate Enforcer          : DLP -> Claims/Citation Check -> Risk-Tier Router        |
+-----------------------------------------+--------------------------------------------+
                                          |
                                          v
+--------------------------------------------------------------------------------------+
|                       GOOGLE BIGQUERY (2 DATASETS ONLY)                              |
|  1. raw_clean   : DLP-scrubbed tickets, calls, HubSpot mirror, asset_audit_log       |
|  2. brain_views : SQL views joining HubSpot + Freshdesk + Cloud SQL Federated View   |
+-----------------------------------------+--------------------------------------------+
                                          |
                                          v
+--------------------------------------------------------------------------------------+
|                   TEAM SURFACES (ZERO CUSTOM UI — 11 USERS)                          |
|  * Slack (#gtm-alerts, #gtm-weekly) : Briefs, circuit breakers, approvals, digests   |
|  * HubSpot                          : Pinned Notes + 4 custom properties             |
|  * Freshdesk                        : Auto-posted yellow Private Notes               |
|  * Gmail                            : Staged follow-up Drafts (human clicks Send)    |
|  * GitHub                           : Editable Markdown playbooks, rules, prompts    |
+--------------------------------------------------------------------------------------+
```

## Two Ironclad Patient Data Rules (HIPAA / B2B2C)
1. **The Roll-Up Rule (Structured — PostgreSQL → BigQuery):**
   * Dedicated DB role `bq_gtm_readonly` has `SELECT` on **one** aggregate view (`analytics.vw_partner_provider_metrics`) and zero access to base patient tables.
   * Enforces k-anonymity floor (`COUNT(DISTINCT patient_id) >= 5`) on partner/cohort roll-ups so small cohorts never re-identify individuals.
2. **The Scrub Rule (Unstructured — Freshdesk / Twilio / Voice → Cloud Run):**
   * Every inbound text payload passes through `app/dlp.py` (Google Cloud DLP) before BigQuery write or Claude inference, masking all 18 HIPAA Safe Harbor identifiers (`[REDACTED_NAME]`, `[REDACTED_PHONE]`, `[REDACTED_MRN]`, etc.).
   * Attachments (PDFs, images, labs) are dropped at ingress (`has_attachment = true` boolean only).
   * Symmetric outbound DLP scan runs on 100% of Claude outputs before posting to Slack, HubSpot, Freshdesk, or Gmail.

## 14-Tool Role & Boundary Matrix
| Tool | Zone | Exact Lean Role | Hard Boundary (Never Does) |
|---|---|---|---|
| **Google Cloud (GCP)** | Backbone (BAA) | Hosts Cloud Run, Cloud SQL, BigQuery, Cloud DLP, Scheduler, Secret Manager, Vertex AI, Speech-to-Text | No Kubernetes, Composer, or Pub/Sub mesh |
| **PostgreSQL (Cloud SQL)** | Care (PHI) | Production DB; exposes 1 read-only aggregate view to BigQuery | Never exposes patient rows/MRNs to BigQuery |
| **Internal Company App** | Care (PHI) | Care delivery & matching app; CX verifies patient records here | Never connects directly to HubSpot or Slack |
| **BigQuery** | Memory (No PHI) | Stores `raw_clean` + `brain_views` + `asset_audit_log` | Never stores unredacted transcripts/clinical notes |
| **Claude (Vertex AI)** | Reasoning (BAA+ZDR) | Runs all 5 skills using scrubbed JSON + GitHub Markdown | Never called via non-BAA endpoint; never auto-sends |
| **HubSpot** | Commercial (No PHI) | Therapist/partner CRM, campaigns, native Gmail sync, Pinned Notes, 4 sync fields | Never stores B2C patient clinical records |
| **Clay** | Enrichment (No PHI) | Enriches therapist NPIs/directories & B2B domains → HubSpot | Hard wall: zero Freshdesk/Twilio/patient data |
| **Freshdesk** | Care & CX (BAA) | Patient & therapist tickets; webhooks → Cloud Run; receives Private Notes | Never auto-sends AI replies publicly |
| **Twilio** | Care Comms (BAA) | Patient SMS/voice; post-call STT + DLP → BigQuery themes | Raw audio/SMS stays in HIPAA storage/Vault |
| **Google Voice** | Sales/CX (BAA) | Recruiting & partner calls; STT + DLP → HubSpot Note + BigQuery | Raw audio archived in Vault only |
| **Gmail** | Commercial (BAA) | 1:1 sales/recruiting email synced to HubSpot; receives staged Drafts | `messages.send` disabled for Cloud Run |
| **Google Vault** | Compliance (BAA) | Passive 6-year HIPAA archive across Gmail, Voice, Drive | Zero operational workflow involvement |
| **Slack** | Control UI (BAA, No PHI) | `#gtm-alerts`, `#gtm-weekly`, 4 slash commands, approval buttons | Zero raw PHI; outbound DLP blocks leaks |
| **GitHub** | Context-as-Code (No PHI) | Houses `/context`, `/playbooks`, `/prompts`, `/sql`, `/app` | Zero customer/patient data; PR-gated deploys |

## Files in This Folder
* [`workflows_and_interactions.md`](workflows_and_interactions.md) — 12 system-to-system flows + 5 closed-loop workflow diagrams.
* [`team_ux_and_slack_controls.md`](team_ux_and_slack_controls.md) — Daily/weekly UX for 3 Marketing, 5 Sales, 3 CX + Slack control surface.
