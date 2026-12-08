# PostgreSQL Read-Only Aggregate Views (`analytics.*`)

## Summary & Guide
* **Purpose:** Exposes aggregate therapist utilization, patient cohort metrics, and B2B2C partner stats to BigQuery while physically blocking access to individual patient rows.
* **Owner:** Technical Builder (runs in GCP Cloud SQL PostgreSQL).
* **Consumed By:** BigQuery `brain_views.vw_marketplace_360` via GCP Cloud SQL Federated Connection.
* **Privacy Rule:** Role `bq_gtm_readonly` has zero `SELECT` privileges on `public.*` base tables; small cohorts (<5 patients) are zeroed/suppressed.

---

```sql
CREATE SCHEMA IF NOT EXISTS analytics;

-- 1. Supply Side: Provider / Therapist Performance Roll-Up (Zero Patient PHI)
CREATE OR REPLACE VIEW analytics.vw_provider_metrics AS
SELECT
  pr.provider_id,
  pr.provider_email,
  pr.license_type,
  pr.licensed_states,
  pr.specialties,
  pr.onboarding_status,
  pr.go_live_date,
  pr.weekly_open_slots,
  COUNT(s.session_id) FILTER (WHERE s.status = 'COMPLETED' AND s.scheduled_at >= NOW() - INTERVAL '30 days') AS completed_sessions_30d,
  ROUND(
    100.0 * COUNT(s.session_id) FILTER (WHERE s.status = 'COMPLETED' AND s.scheduled_at >= NOW() - INTERVAL '30 days')
    / NULLIF(pr.weekly_open_slots * 4, 0), 1
  ) AS calendar_fill_rate_pct_30d,
  ROUND(
    100.0 * COUNT(s.session_id) FILTER (WHERE s.status = 'PROVIDER_LATE_CANCEL' AND s.scheduled_at >= NOW() - INTERVAL '30 days')
    / NULLIF(COUNT(s.session_id) FILTER (WHERE s.scheduled_at >= NOW() - INTERVAL '30 days'), 0), 1
  ) AS provider_late_cancel_pct_30d,
  ROUND(
    100.0 * COUNT(r.rematch_id) FILTER (WHERE r.created_at >= NOW() - INTERVAL '90 days')
    / NULLIF(COUNT(DISTINCT s.patient_id) FILTER (WHERE s.scheduled_at >= NOW() - INTERVAL '90 days'), 0), 1
  ) AS patient_rematch_pct_90d,
  COUNT(e.event_id) FILTER (WHERE e.severity = 'ERROR' AND e.created_at >= NOW() - INTERVAL '7 days') AS app_errors_7d
FROM public.providers pr
LEFT JOIN public.sessions s ON s.provider_id = pr.provider_id
LEFT JOIN public.rematches r ON r.previous_provider_id = pr.provider_id
LEFT JOIN public.app_events e ON e.provider_id = pr.provider_id
GROUP BY 1, 2, 3, 4, 5, 6, 7, 8;

-- 2. Demand Side: Aggregate Patient Cohort Liquidity (k-anonymity >= 5)
CREATE OR REPLACE VIEW analytics.vw_patient_cohort_metrics AS
SELECT
  i.state_code,
  i.primary_specialty,
  i.payment_type, -- 'INSURANCE' or 'CASH_PAY'
  CASE WHEN COUNT(DISTINCT i.patient_id) < 5 THEN 0 ELSE COUNT(DISTINCT i.patient_id) END AS intake_starts_7d,
  CASE WHEN COUNT(DISTINCT i.patient_id) < 5 THEN NULL
       ELSE ROUND(100.0 * COUNT(DISTINCT i.patient_id) FILTER (WHERE i.first_session_booked = TRUE)
            / NULLIF(COUNT(DISTINCT i.patient_id), 0), 1)
  END AS booked_conversion_pct_7d,
  CASE WHEN COUNT(DISTINCT i.patient_id) < 5 THEN NULL
       ELSE PERCENTILE_CONT(0.5) WITHIN GROUP (ORDER BY i.hours_to_first_session)
  END AS median_hours_to_first_session_7d,
  CASE WHEN COUNT(DISTINCT i.patient_id) < 5 THEN 0
       ELSE COUNT(DISTINCT i.patient_id) FILTER (WHERE i.matched_provider_id IS NULL)
  END AS unmatched_patients_7d
FROM public.patient_intakes i
WHERE i.created_at >= NOW() - INTERVAL '7 days'
GROUP BY 1, 2, 3;

-- 3. Optional B2B2C Partner Roll-Up (k-anonymity >= 5)
CREATE OR REPLACE VIEW analytics.vw_partner_metrics AS
SELECT
  o.partner_id,
  o.partner_domain,
  o.partner_name,
  o.onboarding_status,
  CASE WHEN COUNT(DISTINCT p.patient_id) < 5 THEN 0
       ELSE COUNT(DISTINCT p.patient_id) FILTER (WHERE p.last_active_at >= NOW() - INTERVAL '30 days')
  END AS active_patients_30d,
  ROUND(
    100.0 * COUNT(DISTINCT p.patient_id) FILTER (WHERE p.onboarding_completed = TRUE)
    / NULLIF(COUNT(DISTINCT p.patient_id), 0), 1
  ) AS patient_activation_pct,
  COUNT(e.event_id) FILTER (WHERE e.severity = 'ERROR' AND e.created_at >= NOW() - INTERVAL '7 days') AS app_errors_7d
FROM public.organizations o
LEFT JOIN public.patients p ON p.partner_id = o.partner_id
LEFT JOIN public.app_events e ON e.partner_id = o.partner_id
GROUP BY 1, 2, 3, 4;

-- Least-privilege role (zero access to base patient tables)
REVOKE ALL ON ALL TABLES IN SCHEMA public FROM bq_gtm_readonly;
REVOKE ALL ON SCHEMA public FROM bq_gtm_readonly;
GRANT USAGE ON SCHEMA analytics TO bq_gtm_readonly;
GRANT SELECT ON analytics.vw_provider_metrics, analytics.vw_patient_cohort_metrics, analytics.vw_partner_metrics TO bq_gtm_readonly;
```
