# R-2026.48 automation candidates

Suggested frequency reflects how often each check should run. Risk refers to the customer or business effect of a regression. Stability and maintenance assume controlled QA fixtures. [Day 3 inventory](day03-release-R2026-48.md#regression-inventory-estimated-minutes)

## Automate first

| Rank | Inventory test | Frequency | Risk | Stability | Maintenance effort |
| --- | --- | --- | --- | --- | --- |
| 1 | R01–R03 — Premium by territory, one parameterized API suite | Every PR | High. A wrong rate, deductible, version, cutoff or rounding rule can misprice a quote. | High with pinned rate tables, controlled dates and independent territory and half-cent expectations. | Moderate. Keep a small fixture matrix and version the rates and cutoff expectations. |
| 2 | R25 — Agency A vs agency B data isolation (API) | Every PR | High. An agency could see another agency's records. | High with seeded records and accounts for two agencies. Assert allowed reads and documented denied reads. | Low. Maintain fixed ownership fixtures and documented permission expectations. |
| 3 | R05 — Quote input validation (API) | Every PR | High. Invalid ZIP, coverage, deductible or roommate inputs could create an invalid quote or block a valid one. | High with known valid inputs and one varied field per case. | Low. Update a table of valid boundaries and expected rejections when the contract changes. |
| 4 | R04 — Roommate and pet fees (API) | Every PR | High. Incorrect fees or rounding can change a customer's charge. | High for fixed fee and half-cent cases. Add a rounding-order case once an approved differentiating fixture exists. | Low. Maintain a compact set of inputs and independent amounts. |
| 5 | R08 — Conversion and first premium (API) | Nightly | High. A different first premium can charge customers an amount they were never quoted. | High with fresh open quotes and isolated policy data. | Moderate. Manage state and cleanup, and compare first premiums with independent expectations. |

## Keep manual

Keep the complete R27 and R29 workflows manual. Future automation could check programmatic field labels for R27 or attach a fixture photo for R29. Keep keyboard traversal and label clarity with a person, and exercise the photo picker or camera on a real device.

| Inventory test | Frequency | Risk | Stability | Maintenance effort |
| --- | --- | --- | --- | --- |
| R27 — Quote form accessibility smoke (UI) | On quote form and shared UI changes. | Meaningful. Keyboard-only users may be unable to complete a quote or identify a field. | Focus order, visible focus and label clarity need judgment as form structure changes. | High for automating the complete check. Keep keyboard traversal and label review with a person. |
| R29 — Mobile claim creation with photo (UI) | On mobile claim or attachment changes. | Meaningful. Customers may be blocked from attaching evidence when filing a claim. | The real-device photo workflow depends on the OS picker or camera and device state. | High. Device provisioning and OS-specific interaction make full real-device coverage costly to maintain. Keep the complete flow manual. |
