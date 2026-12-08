# Pre-Merge Quality Checklist ("Claude-Ready" Gate)

## Summary & Guide
* **Purpose:** Mandatory 7-point check before merging `/context/` or `/playbooks/` PRs to `main` so Claude produces accurate, compliant, low-hallucination outputs from day one.
* **Owner:** PR Author + 1 Cross-Functional Reviewer (Tier 3 GitHub PR Gate).

---

- [ ] **1. Zero Ambiguous Placeholders:** Every `[PLACEHOLDER]` is replaced with a verified fact OR explicitly set to `[TBD — DO NOT GUESS]`.
- [ ] **2. Concrete Numbers Over Adjectives:** Vague terms ("fast", "competitive") replaced with actual SLAs (`< 48h`), approved payout ranges, and thresholds.
- [ ] **3. Supply vs. Demand Cleanly Split:** Therapist messaging, battlecards, and playbooks are strictly separated from patient-facing copy.
- [ ] **4. Hard Red Lines Are Testable:** "Never say" claims, clinical exclusions, FTC pixel ban, ethics review ban, and 988/911 crisis bypass are written as direct commands.
- [ ] **5. Zero PHI or Personal PII:** Confirmed zero real patient names, personal phone numbers, MRNs, or clinical anecdotes exist anywhere in the repo.
- [ ] **6. Live Verified URLs Only:** Every link referenced in `pricing_and_economics.md` or `positioning_and_value_prop.md` loads cleanly.
- [ ] **7. Cross-Functional Peer Approval:** At least 1 reviewer from a different GTM squad (Marketing, Sales, or CX) approved the PR before merge.
