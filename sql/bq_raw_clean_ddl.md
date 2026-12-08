# BigQuery `raw_clean` Dataset DDL

## Summary & Guide
* **Purpose:** Stores all DLP-scrubbed inbound signals, HubSpot account mirrors, standardized win/loss tags, and the immutable AI/HIPAA audit log.
* **Owner:** Technical Builder.
* **Privacy Rule:** Zero unredacted patient PHI ever enters `raw_clean`; every text column passes `app/dlp.py` first.

---

```sql
CREATE SCHEMA IF NOT EXISTS raw_clean OPTIONS (location = 'us');

-- 1. HubSpot Mirror (Therapist Supply Accounts & Optional B2B2C Partners)
CREATE OR REPLACE TABLE raw_clean.hubspot_accounts (
  account_key STRING OPTIONS(description="provider_email or partner_domain"),
  account_type STRING OPTIONS(description="THERAPIST_SUPPLY or B2B_PARTNER"),
  hubspot_record_id STRING,
  display_name STRING,
  owner_email STRING OPTIONS(description="Owning rep among 5 Sales members"),
  lifecycle_stage STRING,
  state_codes ARRAY<STRING>,
  specialties ARRAY<STRING>,
  icp_tier STRING,
  arr_or_target_caseload NUMERIC,
  pause_outreach BOOLEAN,
  updated_at TIMESTAMP
)
PARTITION BY DATE(updated_at)
CLUSTER BY account_type, account_key;

-- 2. DLP-Scrubbed Freshdesk Tickets (Patient & Provider)
CREATE OR REPLACE TABLE raw_clean.freshdesk_tickets_clean (
  ticket_id STRING,
  account_key STRING OPTIONS(description="Mapped provider_email or partner_domain via hash lookup"),
  ticket_type STRING OPTIONS(description="B2C_PATIENT, THERAPIST_SUPPLY, or B2B_PARTNER"),
  state_code STRING,
  priority STRING,
  status STRING,
  dlp_scrubbed_subject STRING,
  dlp_scrubbed_summary STRING,
  theme_tag STRING,
  csat_score INT64,
  has_attachment BOOLEAN,
  created_at TIMESTAMP,
  resolved_at TIMESTAMP
)
PARTITION BY DATE(created_at)
CLUSTER BY ticket_type, account_key, priority;

-- 3. DLP-Scrubbed Calls (Google Voice & Twilio)
CREATE OR REPLACE TABLE raw_clean.calls_clean (
  call_id STRING,
  source STRING OPTIONS(description="GOOGLE_VOICE or TWILIO"),
  account_key STRING,
  call_type STRING OPTIONS(description="THERAPIST_RECRUITING, ONBOARDING, RETENTION, PARTNER_SALES, CX"),
  owner_email STRING,
  dlp_scrubbed_summary STRING,
  objections_array ARRAY<STRING>,
  competitors_array ARRAY<STRING>,
  feature_requests_array ARRAY<STRING>,
  promised_items_array ARRAY<STRING>,
  sentiment STRING,
  called_at TIMESTAMP
)
PARTITION BY DATE(called_at)
CLUSTER BY call_type, account_key;

-- 4. Two-Sided Win / Loss / Churn Reason Log
CREATE OR REPLACE TABLE raw_clean.win_loss_churn_log (
  event_id STRING,
  side STRING OPTIONS(description="SUPPLY_THERAPIST or DEMAND_PATIENT_DEID"),
  account_key STRING OPTIONS(description="provider_email for Supply; state_specialty_bucket for Demand"),
  outcome_type STRING OPTIONS(description="WON, CLOSED_LOST, CHURNED, DROP_OFF, REMATCH"),
  reason_code STRING OPTIONS(description="Standardized code from market_memory/win_loss_and_churn_taxonomy.md"),
  competitor_name STRING,
  dlp_scrubbed_note STRING,
  recorded_at TIMESTAMP
)
PARTITION BY DATE(recorded_at)
CLUSTER BY side, outcome_type, reason_code;

-- 5. Single-Table AI & HIPAA Audit Log
CREATE OR REPLACE TABLE raw_clean.asset_audit_log (
  asset_id STRING,
  workflow_name STRING,
  account_key STRING,
  risk_tier STRING,
  prompt_git_sha STRING,
  model_id STRING,
  inbound_dlp_pass BOOLEAN,
  outbound_dlp_pass BOOLEAN,
  grounding_pass BOOLEAN,
  claims_lint_pass BOOLEAN,
  human_gate_status STRING OPTIONS(description="AUTO_PUBLISHED, PENDING, APPROVED, EDITED, REJECTED, BLOCKED, CRISIS_BYPASS"),
  approved_by STRING,
  feedback_vote STRING OPTIONS(description="HELPFUL, FLAG_ISSUE, or NULL"),
  feedback_notes STRING,
  created_at TIMESTAMP,
  resolved_at TIMESTAMP
)
PARTITION BY DATE(created_at)
CLUSTER BY workflow_name, human_gate_status;
```
