# Workflows & System Interactions

## Summary & Guide
* **Purpose:** Defines all 12 authenticated data pathways across the 14 tools and the 5 closed-loop workflows linking Marketing (3), Sales (5), and CX (3).
* **Owner:** Technical Builder + Sales/CX Leads.
* **Used By:** `app/main.py` webhook handlers and Cloud Scheduler jobs.

---

## 12 Essential Tool-to-Tool Flows
| # | From → To | Method | Payload | PHI Rule | Frequency |
|---|---|---|---|---|---|
| 1 | Clay → HubSpot | Native Sync | Therapist NPI/license/state & B2B firmographics | Zero PHI (public data) | Real-time / weekly |
| 2 | Gmail ↔ HubSpot | Native 2-Way Sync | Commercial & recruiting email threads | Commercial mailboxes only; Vault archives all | Continuous |
| 3 | Cloud SQL → BigQuery | Federated Query | Aggregate `vw_partner_provider_metrics` | Aggregates only (`patient_count >= 5`) | On query |
| 4 | HubSpot → Cloud Run → BigQuery | Webhooks | Meeting booked, Deal Closed-Won, property updates | Cloud DLP scans free-text notes | Real-time |
| 5 | Freshdesk → Cloud Run → BigQuery | Webhooks | Ticket ID, priority, mapped domain/provider, scrubbed body | Mandatory Cloud DLP; attachments dropped | Real-time |
| 6 | Twilio / Voice → Cloud Run → BigQuery | Post-Call Webhook + STT | Call/SMS metadata + DLP-scrubbed transcript | Raw audio in Vault/GCS; scrubbed text only | Post-call |
| 7 | GitHub → Cloud Run | CI/CD on `main` | `/context`, `/playbooks`, `/prompts`, `/app` | Zero customer/patient data | On PR merge |
| 8 | Cloud Run + BigQuery → Claude | Vertex AI SDK | `vw_marketplace_360` JSON + GitHub context/prompt | GCP BAA + Zero Data Retention | Per workflow |
| 9 | Cloud Run → Slack | Slack Bolt Block Kit | Pre-call briefs, approvals, circuit breakers, digests | Outbound Cloud DLP gate | Real-time + Mon 8 AM |
| 10 | Cloud Run → HubSpot | REST API | Pinned Notes + 4 properties (`gtm_pause_outreach`, etc.) | Outbound Cloud DLP gate | Real-time / nightly |
| 11 | Cloud Run → Freshdesk | REST API | Yellow internal Private Notes + Company/Provider Notes | Private notes only; never public reply | Real-time / on click |
| 12 | Cloud Run → Gmail | Gmail Drafts API | Staged follow-up drafts in owning rep's Drafts folder | Draft-only; never auto-sent | Post-call / `/draft` |

## 5 Closed-Loop Workflows
| # | Workflow | Trigger | Output | Routing (11-Person Team) |
|---|---|---|---|---|
| **1** | **Pre-Call Brief** *(Mktg → Sales)* | HubSpot meeting booked (15m prior) or `/brief [id]` | 10-line Brief (ICP, local demand gap, adoption, tickets, discovery Qs) | Tagged to owning Sales rep (1 of 5) in `#gtm-alerts` + HubSpot Pinned Note |
| **2** | **Post-Call Memory & Draft** *(Sales → All)* | Google Voice/Twilio call ends | Structured HubSpot Call Note + staged Gmail Draft | Logged to Deal; Draft placed in owning Sales rep's Gmail |
| **3** | **Closed-Won Handoff** *(Sales → CX)* | HubSpot Deal → `Closed-Won` (signed therapist/partner) | 1-page Onboarding Dossier | Owning Sales rep clicks `[Approve & Push]` in Slack → Freshdesk Note + assigns CX onboarding owner (1 of 3) |
| **4** | **Ticket Triage & Circuit Breaker** *(CX → Sales/Mktg)* | Freshdesk ticket created (P1 or ≥3 tickets/24h per account) | Freshdesk yellow Private Note + auto-pause flag | Private Note for CX (3 reps); P1/spike sets HubSpot `gtm_pause_outreach = TRUE` + pings `#gtm-alerts` |
| **5** | **Weekly Marketplace Pulse** *(All → All)* | Cloud Scheduler Mon 8:00 AM | 1-page VoC, liquidity gaps, objections, 2 GitHub diffs | Posted to `#gtm-weekly` for 11-person standup; Marketing (3) merges approved diffs |

## End-to-End Sequence Diagram
```mermaid
sequenceDiagram
    autonumber
    participant Team as 11-Person GTM Team (3 Mktg / 5 Sales / 3 CX)
    participant Slack as Slack (#gtm-alerts / #gtm-weekly)
    participant CR as Cloud Run (gtm-brain)
    participant DLP as Google Cloud DLP
    participant BQ as BigQuery (brain_views)
    participant Claude as Claude (Vertex AI BAA)
    participant HS as HubSpot
    participant FD as Freshdesk
    participant Gmail as Gmail Drafts

    Note over HS,Gmail: W1 Pre-Call Brief & W2 Post-Call Follow-Up
    HS->>CR: Meeting Booked / Call Completed
    CR->>DLP: Gate 1A Inbound Scrub
    CR->>BQ: Fetch vw_marketplace_360
    CR->>Claude: Synthesize Brief or Summary+Draft
    Claude->>DLP: Gate 1B Outbound Scrub
    CR->>Slack: Post Brief (@owning-rep)
    CR->>HS: Pin Note + Tags
    CR->>Gmail: Stage Draft in Rep's Drafts

    Note over HS,FD: W3 Closed-Won Handoff
    HS->>CR: Deal Closed-Won
    CR->>Claude: Build Handoff Dossier
    CR->>Slack: Post Card [Approve & Push]
    Team->>Slack: Owning Sales Rep Clicks Approve
    CR->>FD: Write Provider/Partner Note (Assign CX)

    Note over FD,HS: W4 Ticket Triage & Circuit Breaker
    FD->>CR: New Ticket Webhook
    CR->>DLP: Gate 1A Scrub + Hash Lookup
    CR->>Claude: Draft Triage Private Note
    CR->>FD: Post Yellow Private Note
    opt P1 Ticket OR >=3 Tickets/24h
        CR->>HS: Set gtm_pause_outreach = TRUE
        CR->>Slack: Alert #gtm-alerts (Outreach Paused)
    end

    Note over CR,Slack: W5 Weekly Marketplace Pulse
    CR->>BQ: Aggregate 7d Signals (Mon 8 AM)
    CR->>Claude: Synthesize Pulse + GitHub Diffs
    CR->>Slack: Post Digest to #gtm-weekly
```
