# SQL & Data Boundary Contract

## Summary
Defines the entire warehouse layer with **zero ETL SaaS**: 1 read-only aggregate view in GCP Cloud SQL PostgreSQL, 2 datasets in BigQuery (`raw_clean` + `brain_views`), and 1 hashed B2C-to-account lookup function inside Cloud Run.

## B2C Patient Identity Lookup (No PHI Leakage)
When a B2C patient emails Freshdesk from a personal Gmail or texts Twilio from a personal phone:
1. Cloud Run hashes `LOWER(email)` or E.164 `phone` in transient memory (never written to disk/logs).
2. Executes an exact-match read-only lookup against Cloud SQL returning **only** `partner_domain` / `assigned_provider_id` + `state` + `specialty` (never patient name, DOB, or clinical notes).
3. Immediately discards raw email/phone from memory, runs Cloud DLP on the message body, and writes the de-identified row to `raw_clean.freshdesk_tickets_clean`.

## Files in This Folder
* [`postgres_vw_partner_provider_metrics.md`](postgres_vw_partner_provider_metrics.md) — Cloud SQL PostgreSQL read-only aggregate views + least-privilege role.
* [`bq_raw_clean_ddl.md`](bq_raw_clean_ddl.md) — BigQuery `raw_clean` tables (`hubspot_accounts`, `freshdesk_tickets_clean`, `calls_clean`, `win_loss_churn_log`, `asset_audit_log`).
* [`bq_vw_marketplace_360.md`](bq_vw_marketplace_360.md) — BigQuery `brain_views` federated views powering all 5 Claude workflows.
