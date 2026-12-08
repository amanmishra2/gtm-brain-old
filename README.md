# GTM Brain v2 — Lean Healthcare Marketplace Blueprint

Lean, HIPAA-compliant, warehouse-native GTM intelligence layer for a **two-sided mental health marketplace** (connecting therapists and patients, with optional B2B2C channels) operated by an **11-person GTM team: 3 Marketing, 5 Sales, 3 CX**.

Built entirely on your **14 existing tools** ($0 new SaaS): Google Cloud, BigQuery, Cloud SQL PostgreSQL, Internal Company App, Claude (Vertex AI), HubSpot, Clay, Freshdesk, Twilio, Google Voice, Gmail, Google Vault, Slack, and GitHub.

## Core Design Contract
* **1 Deployable Service:** Single Python FastAPI app on GCP Cloud Run (scales to zero, deploys on `main` merge).
* **2 BigQuery Datasets:** `raw_clean` (DLP-scrubbed logs + audit trail) and `brain_views` (federated SQL joins).
* **0 Custom UIs:** Native write-backs to Slack, HubSpot Notes/Properties, Freshdesk Private Notes, and Gmail Drafts.
* **0 Unattended External Sends:** All external emails/replies are draft-only or 1-click Slack gated.
* **B2C Privacy Wall:** Individual patient records stay inside the Care Perimeter (PostgreSQL, Internal App, Freshdesk, Twilio, Vault). GTM Brain ingests **aggregate roll-ups** and **Cloud DLP-scrubbed text** only.

## Team Ownership (11-Person GTM Org)
| Function | Headcount | Primary Tools | Primary Repo Ownership |
|---|---|---|---|
| **Marketing** | 3 | HubSpot, Clay, Slack `#gtm-weekly`, GitHub | `context/positioning_and_value_prop.md`, Demand personas, VoC diff PRs, suppression lists |
| **Sales** | 5 | HubSpot, Clay, Gmail, Google Voice, Slack `#gtm-alerts` | `context/icp_and_personas.md` (Supply), `playbooks/battlecards.md`, pre/post-call briefs, Closed-Won approvals |
| **CX / Care Ops** | 3 | Freshdesk, Internal App, Twilio, Slack `#gtm-alerts` | `context/product_and_matching.md`, `context/pricing_and_economics.md`, `playbooks/outbound_and_compliance_rules.md`, ticket triage & rematching |

## Repository Structure
| Directory | Contents | Purpose |
|---|---|---|
| [`architecture/`](architecture/README.md) | System diagram, 14-tool roles, 12 flows, 5 workflows, 11-person UX | How data moves and how the team interacts daily |
| [`governance/`](governance/README.md) | 3-Gate validation pipeline, 10-row approval matrix, failure fallbacks | HIPAA safety, clinical crisis bypass, quality control |
| [`sql/`](sql/README.md) | Cloud SQL aggregate view + BigQuery `raw_clean` & `brain_views` DDL | Copy-ready database schemas and B2C hash lookup |
| [`context/`](context/README.md) | Pillar 1 templates (`icp_and_personas`, `positioning`, `pricing`, `product`) | Static source of truth on who and what you sell |
| [`playbooks/`](playbooks/README.md) | Pillar 2 templates (`gtm_playbooks`, `outbound_and_compliance_rules`, `battlecards`) | Execution rules, liquidity triggers, hard red lines |
| [`prompts/`](prompts/README.md) | 5 modular Claude skill templates | Exact prompt specs driving Cloud Run workflows |
| [`outputs/`](outputs/README.md) | 5 native output templates (Slack, HubSpot, Freshdesk, Gmail) | Exact formatting rendered to the 11-person team |
| [`market_memory/`](market_memory/README.md) | Pillar 3 templates (Account/Cohort cards, Win/Loss taxonomy, Competitor log) | Live market reality tracked in BigQuery & GitHub |
| [`ops/`](ops/README.md) | FastAPI endpoints, 10-day sprint, cost model, 60-min workshop, PR checklist | Implementation, rollout, and ongoing maintenance |

## Quickstart Sequence
1. Run the **60-minute fill-in workshop** (`ops/fill_in_workshop_11_person.md`) to replace `[PLACEHOLDER]` fields across `context/` and `playbooks/`.
2. Verify all files against `ops/pre_merge_quality_checklist.md`.
3. Deploy database views and tables from `sql/`.
4. Stand up the Cloud Run FastAPI service per `ops/README.md` (10-day build plan).
