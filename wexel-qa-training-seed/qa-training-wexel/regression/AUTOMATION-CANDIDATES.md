# R-2026.48 automation candidates

Suggested frequency reflects how often each check should run. Risk refers to the customer or business effect of a regression. Stability and maintenance assume controlled QA fixtures. [Day 3 inventory](day03-release-R2026-48.md#regression-inventory-estimated-minutes)

## Automate first

| Rank | Inventory test | Frequency | Risk | Stability | Maintenance effort |
| --- | --- | --- | --- | --- | --- |
| 1 | R02 — T2 quote premiums across deductibles (API) | On pricing/config changes and release candidates. | High. A wrong rate, version or cutoff can misprice every newly eligible T2 quote. | High with controlled creation times and a fixed rate-table fixture. | Moderate. Version the rate data and refresh independently calculated expectations when effective-date rules change. |
| 2 | R04 — Roommate and pet fees (API) | On quote or shared money changes. | High. Incorrect fee amounts or rounding can flow into customer charges. | High once fixtures can distinguish final-only rounding from per-fee rounding. | Low. Maintain a compact set of fee and rounding fixtures with reviewed expected amounts. |
| 3 | R08 — Conversion and first premium (API) | On quote, conversion or money changes and release candidates. | High. A different first premium can charge customers an amount they were not quoted. | High with fresh open quotes and an isolated agency and policy fixture. | Moderate. Manage quote creation and policy cleanup, and reconcile the first premium to a spec-derived quote amount. |
| 4 | R16 — Claims search by cause and ID (API) | On search or claims data changes and release candidates. | High. Customers can miss their claims or see claims outside their scope. | High with fixed claims and credentials for different scopes. | Low to moderate. Maintain the expected claim IDs and scope fixtures. |
| 5 | R12 — Renewal generation and premium (Batch + DB) | On renewal, rate or money changes. | High. A bad offer can misprice an existing policy at renewal or apply the new rate early. | Moderate. Predictable with pinned dates, seeded policies and an isolated job run. | Higher. Maintain batch triggers, rate/date fixtures and database assertions across schema changes. |

## Keep manual

Keep the complete R27 and R29 workflows manual. Future automation could check programmatic field labels for R27 or attach a fixture photo for R29. Keep keyboard traversal and label clarity with a person, and exercise the photo picker or camera on a real device.

| Inventory test | Frequency | Risk | Stability | Maintenance effort |
| --- | --- | --- | --- | --- |
| R27 — Quote form accessibility smoke (UI) | On quote form and shared UI changes. | Meaningful. Keyboard-only users may be unable to complete a quote or identify a field. | Focus order, visible focus and label clarity need judgment as form structure changes. | High for automating the complete check. Keep keyboard traversal and label review with a person. |
| R29 — Mobile claim creation with photo (UI) | On mobile claim or attachment changes. | Meaningful. Customers may be blocked from attaching evidence when filing a claim. | The real-device photo workflow depends on the OS picker or camera and device state. | High. Device provisioning and OS-specific interaction make full real-device coverage costly to maintain. Keep the complete flow manual. |
