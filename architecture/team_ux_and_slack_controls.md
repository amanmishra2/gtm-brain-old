# Team UX & Slack Control Surface (11-Person GTM Team)

## Summary & Guide
* **Purpose:** Defines exact daily/weekly interactions for **3 Marketing, 5 Sales, and 3 CX** team members with zero custom UIs and zero alert fatigue.
* **Owner:** Functional Leads (1 Marketing, 1 Sales, 1 CX).
* **Routing Rule:** At 11 people, every alert must tag an explicit owner (`@rep` via HubSpot Owner ID or Freshdesk Agent Group) so alerts don't get ignored via bystander effect.

---

## Functional UX by Team
| Team (Headcount) | Primary Tools | Passive (Push) Intelligence | Active (Pull & Click) Controls |
|---|---|---|---|
| **Marketing (3)**<br>• Demand/Patient Growth<br>• Supply/Therapist Mktg<br>• Content & Lifecycle | HubSpot Marketing, Clay, Slack `#gtm-weekly`, GitHub | Monday 8 AM Marketplace Pulse; liquidity gap alerts (pause/shift ad spend); HubSpot global `gtm_pause_outreach != TRUE` suppression | Merge weekly FAQ/battlecard diffs via GitHub PR; trigger targeted Clay sourcing on supply-starved alerts; update `/context/` |
| **Sales (5)**<br>• 1 Sales Lead<br>• 4 Territory/State AEs & Therapist Recruiters | HubSpot CRM, Gmail, Google Voice, Clay, Slack `#gtm-alerts` | Pre-Call Briefs 15m before meetings (tagged `@owner`); pinned HubSpot call recaps; follow-up drafts waiting in Gmail 5m post-call; instant pause alerts on active deals/accounts | Run `/brief [id]` before impromptu calls; `/draft [id] [goal]`; click `[Approve & Push]` on Closed-Won handoffs; click 👍/👎 to tune prompts |
| **CX / Care Ops (3)**<br>• Patient Concierge<br>• Therapist Onboarding<br>• Escalations & QA | Freshdesk, Internal App, Twilio, Slack `#gtm-alerts` | Yellow Private Note auto-posted on every new Freshdesk ticket (account attribution + error telemetry + policy draft); approved Closed-Won dossiers in Freshdesk Notes | Verify patient records strictly in Internal App; edit & send Freshdesk replies; click `[Override & Resume]` or `/resume` once crisis clears; log recurring Q&As to GitHub |

## Daily & Weekly Operating Rhythm
| Window | Team | Trigger | Action |
|---|---|---|---|
| **Mon 08:00 AM** | All 11 | Cron fires `#gtm-weekly` Pulse | 15-min standup: review top 3 patient frictions, top 3 therapist objections, state liquidity gaps |
| **Mon 08:30 AM** | Marketing (3) | Pulse includes 2 GitHub diffs | Open 1 PR updating `context/pricing_and_economics.md`, `positioning`, or `battlecards.md` |
| **09:45 AM** | Sales (5) | Calendar event 15m out | `@owner` reads Slack Pre-Call Brief + HubSpot Pinned Note |
| **10:35 AM** | Sales (5) | Google Voice call ends | Summary logs to HubSpot; rep edits & sends staged Gmail Draft |
| **11:15 AM** | CX (3) | Freshdesk ticket arrives | Agent reads yellow Private Note, checks Internal App, replies |
| **01:30 PM** | CX + Sales | P1 or ≥3 tickets/24h spike | Auto-sets HubSpot `gtm_pause_outreach = TRUE`; pings `@cx-oncall` + `@sales-owner` |
| **03:30 PM** | Sales → CX | Deal marked `Closed-Won` | Sales rep clicks `[Approve & Push]` → Freshdesk Note created → CX onboarding begins |

## Slack Control Surface (2 Channels, 4 Commands, 6 Buttons)
* **Channels:**
  * `#gtm-alerts` — Actionable real-time items only (always tags `@owner` or `@group`: briefs, handoff approvals, circuit breakers, DLP/crisis alerts).
  * `#gtm-weekly` — Monday 8 AM Marketplace Pulse + weekly audit/cost summary.
* **Slash Commands:**
  * `/brief [domain_or_email]` — Instant Pre-Call Brief (ephemeral to caller or posted to `#gtm-alerts`).
  * `/draft [domain_or_email] [goal]` — Stages a policy-checked Gmail Draft in requester's mailbox.
  * `/pause [domain_or_email] [reason]` — Sets HubSpot `gtm_pause_outreach = TRUE` immediately.
  * `/resume [domain_or_email]` — Clears `gtm_pause_outreach = FALSE` (logged in `asset_audit_log`).
* **Interactive Buttons:**
  * `[✅ Approve & Push]` / `[✏️ Edit in Modal]` / `[❌ Reject & Regenerate]` (Closed-Won Handoffs)
  * `[🛑 Keep Paused]` / `[🟢 Override & Resume]` (Circuit Breakers)
  * `[👍 Helpful]` / `[👎 Flag Issue]` (Opens 1-field feedback modal writing straight to `raw_clean.asset_audit_log`)
