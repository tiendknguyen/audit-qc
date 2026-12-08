# Decision Log

Status: **Confirmed** = decided by you. **Assumed** = my default, change any time.

| # | Date | Decision | Rationale | Status |
|---|------|----------|-----------|--------|
| 1 | 2026-12-07 | Single-file HTML app (`index.html`), no build step, no backend | Fast to iterate; open directly in a browser | Assumed |
| 2 | 2026-12-07 | Mock data generated in the browser with a seeded PRNG (60 Workday terminations, 96 account records) | Same results on every run, so demos are repeatable | Assumed |
| 3 | 2026-12-07 | Control ID `ITGC-AC-04`, "Terminated User Access Removal" | Placeholder; rename to match your control library | Assumed |
| 4 | 2026-12-07 | SLA = access removed within **45 business days** of the Workday termination date, configurable in the UI | Your requirement | Confirmed |
| 5 | 2026-12-07 | Business days = Mon-Fri, **no holiday calendar** | Keeps the POC simple | Assumed |
| 6 | 2026-12-07 | Real data upload (CSV) is **out of scope** for now | Your answer: no | Confirmed |
| 7 | 2026-12-07 | Reverse test (active AD accounts with no Workday record) is **out of scope** | Your answer: no | Confirmed |
| 8 | 2026-12-07 | Systems in scope: **Active Directory, Salesforce, AWS** | Your requirement | Confirmed |
| 9 | 2026-12-07 | Preparer / reviewer **sign-off** in the workpaper; reviewer unlocks after preparer; re-running clears sign-offs | Your answer: yes | Confirmed |
| 10 | 2026-12-07 | **Sampling** added as an option (random sample, default 25, seeded); full population is the default | I read "yes" on sign-off/sampling as both; remove if not wanted | Assumed |
| 11 | 2026-12-07 | Match Workday to each system on Employee ID | Cleanest key | Assumed |
| 12 | 2026-12-07 | Results: Pass, Exception - Late, Exception - Still Active, Pending - Within SLA, Not in sample. Pending is excluded from the exception rate | Recent terminations shouldn't count as failures yet | Assumed |
| 13 | 2026-12-07 | Disabled before or on the termination date counts as Pass | Early removal is not a failure | Assumed |
| 14 | 2026-12-07 | Period 2026-06-01 to 2026-11-30; extract as-of 2026-12-07 | A 45-business-day SLA needs a longer window to show breaches | Assumed |
| 15 | 2026-12-07 | Look and feel: charcoal and yellow (EY-style) with green accents (Deloitte-style); left nav, KPI tiles, tabular layouts. No real logos or branding | "Similar to Big 4" request | Assumed |
| 16 | 2026-12-07 | Purpose: demo to **leadership and engineering**. Added an "Approach & Value" tab (value tiles, data flow, rule pseudocode, data contract, roadmap), a staged run log, and a "Reset demo" link | Your requirement | Confirmed |
| 17 | 2026-12-07 | Value figures on the Approach tab are illustrative, not measured | Avoid presenting invented numbers as fact; replace with your baseline | Assumed |
| 18 | 2026-12-07 | Exception status/comments, conclusion and sign-offs saved in browser `localStorage`; exports are CSV and print-to-PDF | Workflow feel without a backend | Assumed |
| 19 | 2026-12-07 | `slides.html`: two slides in the same visual style. Slide 1 leadership (high level), slide 2 engineering (detailed target architecture). Arrow keys to navigate, P to print/save PDF | Your requirement | Confirmed |
| 20 | 2026-12-07 | Leadership slide uses qualitative outcomes only (no invented savings numbers) and ends with a pilot ask; engineering slide marks which parts the POC already demonstrates | Avoid unvalidated claims | Assumed |
| 21 | 2026-12-07 | UI upgrade in `index.html`: animations and component-style widgets (count-up KPIs, donut, animated bars/stacked bars, segmented toggle, slider, toasts, detail drawer with timeline, sortable tables), kept as **vanilla JS in one file** rather than React | Your request. Vanilla keeps it offline-safe with no CDN or build step; can convert to React + Vite later if wanted | Assumed |

## Open questions / next iterations
- Your measured manual baseline (hours, sample size) for the leadership slide.
- Holiday calendar for business-day math?
- Rehires, contractors, service accounts?
- Which audit-log sources give reliable disable dates for each system (AD, Salesforce, AWS CloudTrail)?
- Final naming and branding.
