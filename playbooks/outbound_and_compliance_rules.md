---
asset_id: "playbook_outbound_and_compliance_rules"
owner: "[PLACEHOLDER: Founder / Compliance Lead]"
last_updated: "[YYYY-MM-DD]"
review_cadence: "Immediate on policy change"
---

# Outbound Rules, Hard Red Lines & Healthcare Compliance Guardrails

## Summary & Guide
* **Purpose:** Machine-checked policy file powering Gate 2 automated linting (`app/brain.py`) and Tier 0 crisis bypass.
* **Owner:** Founder / Compliance Lead (changes require Tier 3 GitHub PR approval).
* **Author Rule:** Write every red line as a direct, testable prohibition.

---

## 1. Hard Red Lines ("NEVER SAY / NEVER DO")
1. `[PLACEHOLDER: Never guarantee a therapist X patients/week or $Y/month.]`
2. `[PLACEHOLDER: Never quote an exact insurance copay as final before electronic eligibility verification.]`
3. `[PLACEHOLDER: Never diagnose, interpret symptoms/labs, or recommend clinical treatments in CX/Sales replies.]`
4. `[PLACEHOLDER: Never promise unreleased EHR integrations or roadmap features as live.]`
5. `[PLACEHOLDER: Add company-specific legal/clinical red lines.]`

## 2. Supply Outbound Rules (5 Sales Reps + Supply Marketing)
* **Permitted Channels & Caps:** `[PLACEHOLDER: HubSpot/Gmail cold email, Google Voice, LinkedIn — max X touches/day/rep]`
* **Approved Earnings Boilerplate:** `[PLACEHOLDER: Exact vetted sentence permitted when quoting payouts]`
* **Mandatory Auto-Suppression:**
  * Therapist with open payout/billing Freshdesk ticket (`gtm_pause_outreach = TRUE`).
  * Any opt-out / unsubscribe request (honored immediately).
  * `[PLACEHOLDER: Additional suppression triggers, e.g., credentialing hold]`

## 3. Demand Compliance Wall (Patients — HIPAA / FTC / TCPA / Ethics)
* **HIPAA Marketing Rule:** Never use clinical intake data, diagnoses, or session notes for marketing without signed HIPAA authorization.
* **FTC / OCR Pixel Ban:** Never load third-party ad pixels (Meta, Google Ads, TikTok) on authenticated intake, matching, or booking pages; never upload patient lists for retargeting or lookalike audiences.
* **Clinical Ethics (APA/NASW/AAMFT):** Never solicit public reviews or testimonials from active therapy clients. *Internal feedback policy:* `[PLACEHOLDER: Approved anonymous CSAT / post-graduation feedback policy]`
* **TCPA SMS Rules:** Require express written consent; process `STOP` opt-outs immediately; never put clinical terms, specialties, or therapist names in unauthenticated SMS lock-screen previews.

## 4. Tier 0 Clinical Crisis Bypass (Zero AI Drafting)
* **Trigger Keywords/Signals:** Self-harm, suicidal ideation, intent to harm others, overdose, acute medical/psychiatric emergency.
* **Hard Automated Action:**
  1. **Bypass Claude completely** (no AI draft created).
  2. Flag Freshdesk ticket `URGENT / CLINICAL CRISIS`.
  3. Post red alert to `#gtm-alerts` tagging `@cx-oncall` (Ticket ID + channel only — zero PHI).
  4. **Human Escalation Protocol:** `[PLACEHOLDER: Exact on-call clinical lead, phone/escalation tree, and approved 988/911 crisis script]`
