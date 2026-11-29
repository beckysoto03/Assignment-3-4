# MakerTally — Evidence-based changelog

Compiled November 28, 2026 from dated development findings and recent activity. This is a selected history, not a claim to list every change. No Git history, exact release numbers or historical source hashes were available in the local app project. Dates below are activity/test dates. Assignment-repository upload commits must not be presented as app implementation commits.

## Added

- **November 2:** Manual Entry implemented: required sale fields, optional photo, positive-value validation, unfinished drafts and persistent sale/catalog storage. Source: MANUAL_ENTRY_PREVIEW.md. Its original note that other screens were pending describes that date, not the current app.
- **November 3:** Insights implemented: period selection, top products, sales-by-product/category views, bar detail and sales aggregation. Source: INSIGHTS_PREVIEW.md. Later November 6 and 28 evidence covers complete flows.
- **November 11:** Optional Event field added in Record Details; Update record saves/clears it and older records without it remain usable. Browser checks passed. Source: verification/record-details/event-field/2026-11-11-FINDINGS.md. That file's pending iPhone note is historical; owner later stated in conversation that Event was approved, exact approval date/test evidence not retained there. Do not infer Event grouping on other screens.
- **November 28:** Standalone MakerTally tutorial assembled with screenshots, GIF examples, troubleshooting and an approved silent practice walkthrough. This is documentation, not a new app feature. Sources: verification/getting-started/ dated findings and the tutorial in this repository.

## Improved

- **November 6:** Partial-item identity separated from quantity/completeness. Accept confirms catalog identity without filling incomplete quantity or automatically selecting the card; Reject opens the unmatched path. Selected invalid fields now show visible red borders/messages, expand affected cards and focus the first error. Controlled browser checks and one saved live response are distinguished in the source findings. Sources: verification/review-matches/2026-11-06-CHANGES-AND-CHECKS.md and 2026-11-06-LIVE-PARTIAL-FINDINGS.md.
- **November 23:** Manual Entry now explains reuse of a saved product name and creation of a new catalog product when a different name is entered. The note was refined to red at the owner's request. Browser layout checks passed; saving behavior was not changed or exercised for this text-only revision. It does not automatically prevent duplicates. Source: verification/manual-entry/2026-11-23-product-name-note/FINDINGS.md. Before/after screenshots are included in this package.

## Fixed / corrected

- **November 2:** Record Details product name restored to a fixed heading at the owner's request. Updates preserve identity and ignore obsolete name-edit drafts; other editable sale fields remain. Isolated storage checks and browser appearance/cancel-delete/reopen checks passed. No migration or retroactive renaming. Source: verification/record-details/fixed-name/FINDINGS.md.
- **November 5:** Matching payload builder normalized a missing optional catalog photo instead of calling a string method on null. Regression used the real payload builder with mocked upstream response and passed. This corrects that specific backend failure; it does not fix all matching/network failures. Source: verification/review-matches/2026-11-05-IPHONE-FIX.md.

## Known issues / limitations

- **November 11; still open in reviewed evidence:** intermittent iPhone Home/navigation/address inconsistency and connection failures. Root cause not established; no verified fix. Source: verification/home/2026-11-11-refresh-investigation/FINDINGS.md.
- **November 23; still open in reviewed evidence:** matching body 35,206,010 bytes exceeded the 32 MiB request limit and was rejected before recognition. Outgoing image compression is a proposed change only. Source: verification/review-matches/2026-11-23-request-size/FINDINGS.md.
- **Ongoing:** AI identity/quantity may be wrong; cropped or separated earrings require review. Browser-local records do not automatically synchronize. Desktop/replayed passes do not establish universal iPhone/network reliability.

## Verification / documentation activity

- **November 6:** controlled photo-save/edit/delete/Insights regression passed; actual UI and IndexedDB, simulated matching response. No app change was made to address the test's currency-format assertion.
- **November 28:** agent-operated practice session showed photo review, edit, manual entry and final $97 Insights; matching replayed a saved result, no new inference. The owner supplied the recording, and selected a silent derivative for sharing.
- **November 28:** Part 4 report assembled from retained evidence. No new app tests, bug fixes, AI calls or business-record changes performed during compilation.

## November 29 — Actual iPhone verification

AI agent operated Chrome 158.0.8127.86 on the owner’s iPhone (iOS 27.2.1) through iPhone Mirroring. Source fingerprint: MakerTally-2026-11-29-07846746a27b. Manual creation, filtered Items and Today Insights passed for Verification Nov29, 2 × $3.50 = $7. All Time increased $7. Reload persistence was not completed: owner clarified that moving the Mac away from the iPhone caused Mirroring to disconnect. That interruption is not an app failure; earlier slow startup is a separate observation. This is verification activity, not an app fix. One actual practice sale and its normal catalog product remain. No paid recognition or existing-sale changes. Evidence: evidence/iphone-manual-results.json and the three current iPhone screenshots. Owner recording received and sampled; original retained privately. Fresh photo-upload test is now documented in the entry below.

## November 29 — Actual iPhone photo verification

AI agent operated the real photo-upload/review/save/Items/Insights workflow with owner assistance for scrolling/reconnection and sunflower Auto-generate activation. Live recognition returned separate incomplete flower detections for one owner-confirmed pair; extra detection was excluded and quantity corrected explicitly. Three test sales ($65) were saved once. Owner then requested and explicitly confirmed deletion of the $20 sunflower sale; two photo sales remain ($45). Fall Ghost Event was submitted as Fall Market. Today Insights showed $52 including the earlier manual $7; Seasonal chart filtering and Fall Ghost bar detail passed. No app source changed, no original business sales edited. Five successful recognition endpoint responses logged (restarted take and repeated sunflower-stage responses included); exact charges not captured. Owner recording pending receipt. This is test/documentation activity, not a new feature or navigation fix. Evidence: evidence/iphone-photo-results.json, photo screenshots and sanitized HTTP results.

- **November 29, report clarification:** updated Failures, limitations and remaining checks to reflect both actual-iPhone tests, owner-assisted operation, the distance-related manual-test interruption, pair-grouping correction, request accounting and checks not performed. Historical startup/request-size issues remain unverified as fixed. This is a documentation update; no further app development is promised.

- **November 29, environment clarification:** owner selected Chrome as a workaround after oversized Safari matching requests. Report distinguishes that reason from a proven browser fix and identifies the recorded rejection as app-server-side before OpenRouter. No app code changed.
