# BigQuery `brain_views` Federated Views

## Summary & Guide
* **Purpose:** Joins HubSpot CRM data, Freshdesk de-identified ticket signals, and live Cloud SQL aggregate metrics into unified query views for Claude skills and circuit breakers.
* **Owner:** Technical Builder.
* **Consumed By:** `app/brain.py` (Workflows 1–5) and `POST /cron/sync-hubspot`.

---

```sql
CREATE SCHEMA IF NOT EXISTS brain_views OPTIONS (location = 'us');

-- Master Supply / Provider 360 View
CREATE OR REPLACE VIEW brain_views.vw_provider_360 AS
WITH pg_prov AS (
  SELECT * FROM EXTERNAL_QUERY(
    '[PLACEHOLDER: gcp-project.us.postgres-gtm-conn]',
    'SELECT * FROM analytics.vw_provider_metrics;'
  )
),
support_30d AS (
  SELECT
    account_key,
    COUNT(*) AS tickets_30d,
    COUNTIF(priority IN ('URGENT', 'HIGH') AND status NOT IN ('Resolved', 'Closed')) AS open_p1_p2_count,
    COUNTIF(created_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 24 HOUR)) AS tickets_24h,
    AVG(csat_score) AS avg_csat_30d,
    ARRAY_AGG(DISTINCT theme_tag IGNORE NULLS LIMIT 5) AS top_support_themes
  FROM raw_clean.freshdesk_tickets_clean
  WHERE created_at >= TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 30 DAY)
  GROUP BY 1
)
SELECT
  h.account_key AS provider_email,
  h.hubspot_record_id,
  h.display_name,
  h.owner_email,
  h.lifecycle_stage,
  h.icp_tier,
  p.license_type,
  p.licensed_states,
  p.specialties,
  p.onboarding_status,
  p.weekly_open_slots,
  COALESCE(p.completed_sessions_30d, 0) AS completed_sessions_30d,
  p.calendar_fill_rate_pct_30d,
  p.provider_late_cancel_pct_30d,
  p.patient_rematch_pct_90d,
  COALESCE(p.app_errors_7d, 0) AS app_errors_7d,
  COALESCE(s.tickets_30d, 0) AS tickets_30d,
  COALESCE(s.open_p1_p2_count, 0) AS open_p1_p2_count,
  COALESCE(s.tickets_24h, 0) AS tickets_24h,
  s.avg_csat_30d,
  COALESCE(s.top_support_themes, ARRAY<STRING>[]) AS top_support_themes,
  (
    h.pause_outreach = TRUE
    OR COALESCE(s.open_p1_p2_count, 0) > 0
    OR COALESCE(s.tickets_24h, 0) >= 3
    OR COALESCE(s.avg_csat_30d, 5.0) <= 2.5
  ) AS should_pause_outreach
FROM raw_clean.hubspot_accounts h
LEFT JOIN pg_prov p ON LOWER(h.account_key) = LOWER(p.provider_email)
LEFT JOIN support_30d s ON LOWER(h.account_key) = LOWER(s.account_key)
WHERE h.account_type = 'THERAPIST_SUPPLY';

-- Live State/Specialty Liquidity View (Triggers Supply/Demand Alerts)
CREATE OR REPLACE VIEW brain_views.vw_liquidity_pulse AS
SELECT * FROM EXTERNAL_QUERY(
  '[PLACEHOLDER: gcp-project.us.postgres-gtm-conn]',
  'SELECT * FROM analytics.vw_patient_cohort_metrics;'
);
```
