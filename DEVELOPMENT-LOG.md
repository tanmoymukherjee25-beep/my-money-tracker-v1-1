# My Money Tracker V1.2 — Development Log

## 2026-12-13 — Continuity checkpoint and source audit
- Revalidated Vercel deployment, project and GitHub branch.
- Latest deployment is READY and tracks `v1.2-development`.
- Branch HEAD and deployed SHA both verified as `3417e67c2e6372da87967144da1ed40f35f6cbdb` before this documentation update.
- Read `V1.2-STAGE1-TEST-PLAN.md` in full.
- Reviewed `index.html`, `sw.js`, `manifest.webmanifest` and `DEVELOPMENT-HANDOVER.md`.
- Built a source-based feature inventory and test report. Marked runtime/device tests as NOT RUN unless evidence existed.
- Inspected supplied `base-2.apk` ZIP contents. It contains Android browser/WebAPK-style wrapper resources and DEX/signature files; exact package metadata remains unresolved.
- Attempted preview retrieval; browser tool could not access the URL. No visual test completed.
- Confirmed Vercel SSO protection is enabled for non-custom domains.
- No application source code, stable release, deployment setting, or project connection was changed.
- Added `FEATURE-STATUS.md`, `TEST-REPORT.md` and this log as persistent project records.

## Current next action
Continue with user-led preview/device smoke testing using dummy data only. Keep real-data migration blocked until Stage 1 acceptance tests pass and the user explicitly approves. 

## 2026-12-13 — Backup status indicator
- User approved adding a visible Last Successful Backup indicator.
- Updated `index.html` on `v1.2-development` only: dashboard card, Settings status card, local backup-status metadata, confirmed Drive-upload timestamp, JSON-download-start timestamp and a 7-day stale-Drive-backup warning.
- Drive backup still updates the app's single named Drive file; this change does not introduce dated Drive file retention or automatic background sync.
- JSON timestamp is explicitly an initiated-download timestamp, not proof of file save.
- Runtime/device verification is pending. No V1.1 or live V1.2 financial records were touched.


## 2026-12-13 — Opt-in automatic Google Drive sync
- User approved automatic synchronisation after each saved data change, with the explicit constraint that financial data, dashboard and entry UI must not be changed.
- Added an opt-in control and sync status under Settings → Backup Status only. Home dashboard markup and entry form markup were verified unchanged in the source edit.
- Local persistence remains first. After the queued local save succeeds and the recovery mirror is available, an automatic Drive upload is scheduled with a short debounce to coalesce rapid changes.
- Automatic uploads reuse the existing private app-created Drive backup file. Manual Drive backup and restore and JSON/CSV exports remain available.
- Pending uploads are retried when connectivity returns, when the app is resumed, and on app startup. A 24-hour due check is included.
- Google access tokens remain memory-only. If the token is absent/expired, the app marks sync pending and requires the user to reconnect Google Drive; it does not open an unexpected sign-in popup.
- This is app-active sync, not guaranteed background sync while the PWA is closed. The current Drive upload updates the latest named backup file; dated snapshot retention is not implemented.
- JavaScript syntax compilation passed. Source-level checks confirmed Home and entry form markup were unchanged. Google OAuth/Drive runtime tests are still required with dummy data.
- Changes are limited to v1.2-development; no live financial records, stable V1.1, or production deployment were changed.


## 2026-12-23 — Safe to Spend consolidation (dashboard)
- User supplied current Android screenshots and explicitly directed implementation rather than further discussion.
- Updated `renderCommitments()` on `v1.2-home-stage-a` only. The Safe to Spend preview remains the single display of the actual available-after-current-month-commitments amount and daily guide.
- Removed the repeated Overall Available Balance KPI from the expanded breakdown. The breakdown now shows Core funds before Lottery & Trading, Lottery & Trading net gain/loss, unpaid commitments this month, and current-month funding shortfall.
- Merged the future funding gap into the Future Financial Readiness card; removed the separate duplicate gap card. Retained monthly grouped upcoming commitments.
- Shortened the explanatory and planning notes for mobile readability. No formulas, database schema, stored records, backup logic or V1.1 files were changed.
- Added compact inline gap styling and bumped service-worker cache from `mmt-v1-2-ui16` to `mmt-v1-2-ui17`.
- JavaScript syntax compilation: PASS (both inline scripts compiled). Static presence checks: PASS.
- Git commits: index consolidation `4286ae1`, explanatory copy `c9749ad`, service worker `83d5951`.
- Runtime/device verification and deployment READY status remain pending. Do not claim the screenshots are resolved until the user verifies the updated preview.
