# Governance — 3-Gate Validation, Safety & Audit Trail

## Summary
Fail-closed validation architecture guaranteeing zero PHI leakage, zero unauthorized clinical claims, and human accountability across an 11-person GTM team without enterprise bureaucracy.

## 3-Gate Validation Pipeline
```text
[ Trigger: HubSpot / Freshdesk / Twilio / Voice / Slack / Cron ]
                               |
                               v
+----------------------------------------------------------------------+
| GATE 1A (INBOUND — FAIL-CLOSED): CLOUD DLP PHI SCRUBBER              |
| * Strips 18 HIPAA Safe Harbor IDs; drops attachments                 |
| * Maps B2C patient -> provider/partner via hashed lookup only        |
| * FAIL (DLP error/timeout) -> HARD STOP + Alert #gtm-alerts          |
+------------------------------+---------------------------------------+
                               | PASS
                               v
        [ Claude on Vertex AI (GCP BAA + ZDR) + GitHub Context ]
                               |
                               v
+----------------------------------------------------------------------+
| GATE 1B (OUTBOUND — FAIL-CLOSED): CLOUD DLP OUTPUT FIREWALL          |
| * Scans 100% of Claude output for leaked PHI/PII/secrets             |
| * FAIL (Any match) -> HARD BLOCK (Do not post) + Alert #gtm-alerts   |
+------------------------------+---------------------------------------+
                               | PASS
                               v
+----------------------------------------------------------------------+
| GATE 2 (AUTOMATED): GROUNDING, CLAIMS & CLINICAL EMERGENCY CHECK     |
| * Validates JSON schema & BigQuery numeric match                     |
| * Enforces "UNKNOWN — VERIFY BEFORE SENDING" for missing facts       |
| * Lints against playbooks/outbound_and_compliance_rules.md           |
| * Deterministic crisis detector (988/911 bypass)                     |
| * FAIL -> 1 Retry -> Deterministic Raw Fact Card Fallback            |
+------------------------------+---------------------------------------+
                               | PASS
                               v
+----------------------------------------------------------------------+
| GATE 3 (HUMAN-IN-THE-LOOP): RISK-TIERED ROUTER                       |
| * Tier 0 (Clinical Crisis)   -> Bypass AI; urgent human escalation   |
| * Tier 1 (Internal Read)     -> Auto-post + Slack [👍/👎] audit      |
| * Tier 2 (External/Handoff)  -> Draft-Only OR 1-Click Slack Approve  |
| * Tier 3 (Context/Code/SQL)  -> GitHub PR (1 Peer Approval + CI)     |
+----------------------------------------------------------------------+
```

## Failure Modes & Fallbacks
* **Cloud DLP Outage / Timeout (>2s):** **Fail-closed.** Drop payload, log to Cloud Logging, post `"DLP unavailable — Workflow [X] skipped for safety"` to `#gtm-alerts`. Never pass unredacted text.
* **Claude / Grounding Failure (After 1 Retry):** Render a deterministic **Raw Fact Card** directly from `brain_views.vw_marketplace_360` (verified numbers only, zero AI prose).
* **Clinical Emergency (Tier 0 Bypass):** Deterministic keyword/classifier scan intercepts self-harm, suicidal ideation, overdose, or acute medical crisis before Claude runs. Suppresses all AI drafting, flags Freshdesk `URGENT / CLINICAL CRISIS`, and pings `@cx-oncall` in `#gtm-alerts` (Ticket ID only, zero PHI).
* **Single-Table Audit Log (`raw_clean.asset_audit_log`):** Logs `asset_id`, `workflow_name`, `prompt_git_sha`, `model_id`, `inbound_dlp_pass`, `outbound_dlp_pass`, `grounding_pass`, `claims_lint_pass`, `human_gate_status`, `approved_by`, and `feedback_vote` for HIPAA/SOC 2 audits.

## Files in This Folder
* [`approval_gate_matrix.md`](approval_gate_matrix.md) — Exhaustive 10-row approval, timeout, and rollback matrix for every asset and system action.
