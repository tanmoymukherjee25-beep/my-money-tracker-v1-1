# My Money Tracker V1.2 — Test & Audit Report

Audit date: 2026-12-13  
Branch: `v1.2-development`  
Audited source baseline: `3417e67c2e6372da87967144da1ed40f35f6cbdb`

## Environment / deployment verification
- Vercel project: `my-money-tracker-v1-2-preview`
- Latest deployment state: **READY**
- Deployment ID: `dpl_8pyxtV6xqCGiFQqEgX3LgVstjwSK`
- Alias supplied by user is attached to this deployment.
- Deployed Git branch: `v1.2-development`
- Deployed Git SHA: `3417e67c2e6372da87967144da1ed40f35f6cbdb`
- GitHub branch HEAD matched the deployed SHA at audit time.
- Source repository reported by Vercel: `tanmoymukherjee25-beep/my-money-tracker-v1-1`.
- Vercel project name and repository name differ. This is an observed configuration, not necessarily an error; no settings were changed.
- Vercel SSO protection is enabled for non-custom domains. This may affect external automated preview access.
- Direct browser retrieval of the preview URL failed in the available browser tool; no visual or interaction test was completed.

## Source review
- `index.html`: 80,759 bytes; main inline application JavaScript approximately 48,256 characters.
- `sw.js`: cache name `mmt-v1-2-ui13`; app shell includes root, index, manifest and two icons.
- `manifest.webmanifest`: valid-looking JSON; standalone display and portrait orientation declared.
- `V1.2-STAGE1-TEST-PLAN.md`: reviewed in full.
- Source contains implementations for core transactions, lottery/trading records, dashboard, analysis, budgets, JSON/CSV backup, restore, V1.1 migration, IndexedDB and Google Drive backup/restore.
- Presence in source is not a functional pass.

## Test case results
| Test | Result | Notes |
|---|---|---|
| Vercel deployment status | PASS (metadata only) | Deployment state READY. |
| Deployed SHA vs branch HEAD | PASS | Both `3417e67c2e6372da87967144da1ed40f35f6cbdb`. |
| Read Stage 1 test plan | PASS | All 10 required cases and device acceptance notes reviewed. |
| Inspect main application source | PASS (static review) | Feature inventory recorded separately. |
| IndexedDB fresh migration | NOT RUN | Requires disposable browser profile and test data. |
| Repeat launch / no duplicates | NOT RUN | Device/browser test required. |
| Existing V1.2 data wins over mirror | NOT RUN | Requires controlled browser storage setup. |
| Empty storage startup | NOT RUN | Requires controlled browser storage setup. |
| Malformed legacy JSON handling | NOT RUN | Requires controlled browser storage setup. |
| IndexedDB unavailable fallback | NOT RUN | Requires controlled browser environment. |
| IndexedDB write failure handling | NOT RUN | Requires failure simulation. |
| JSON backup/restore completeness | NOT RUN | Must include all data groups and verify counts/totals. |
| Restore then reload / no duplication | NOT RUN | Device/browser test required. |
| V1.1 isolation | PARTIAL | Stage 1 plan states V1.1 main source/cache were checked unchanged at an earlier checkpoint; this audit did not independently compare the full current stable source. |
| Google Drive backup/restore | NOT RUN | OAuth Client ID/API configuration and actual account test required. |
| CSV download/content | NOT RUN | Browser download test required. |
| Transaction edit/delete | NOT RUN | Source implementation exists; interaction test required. |
| APK package identity | PARTIAL | ZIP structure shows WebAPK/browser-wrapper-style contents; exact package metadata not decoded. |
| Preview visual/interaction test | BLOCKED | Browser retrieval tool could not access preview URL. |

## Risks / unresolved issues
1. **Real-data migration must remain blocked** until the Stage 1 device acceptance tests pass and the user explicitly approves migration.
2. **IndexedDB durability:** writes are asynchronous; the app queues them and maintains localStorage mirrors. Failure-path behaviour still needs simulation and review.
3. **Google Drive is not ready to call operational:** implementation exists but OAuth/API configuration and backup/restore were not tested.
4. **Preview access:** Vercel metadata says READY, but runtime/browser access remains unverified. SSO protection may explain automated access failure.
5. **APK identity:** no reliable package name, start URL, signing certificate identity or app version extracted yet.
6. **Financial Intelligence scope:** no separately named feature found in code; clarify whether this means existing dashboard insight sections or an additional feature.

## Next test sequence
1. User opens the supplied preview URL directly on Android and reports whether it loads; do not use real data.
2. Confirm app version shown is V1.2 and inspect Settings > Storage status.
3. Use dummy records only to test add/edit/delete, dashboard totals, budgets, JSON backup, CSV export and JSON restore.
4. Run the full Stage 1 storage/migration cases in a disposable browser profile. Do not clear V1.1 browser storage or uninstall the existing V1.1 app.
5. Configure and test Google Drive only after OAuth configuration is confirmed.
6. Only after tests pass, discuss production migration separately and obtain explicit approval. 

## 2026-12-13 — Backup status indicator source update
- Added a dashboard Backup status card and matching Settings status card.
- Added device-local timestamp storage for confirmed successful Google Drive uploads and JSON download initiation.
- Drive timestamp is written only after the upload API returns a successful response.
- JSON timestamp deliberately says “download started”; browser code cannot prove that the file was actually saved to the device.
- Added a 7-day warning threshold for the last recorded Drive backup.
- Static source inspection only; dashboard rendering, timestamp persistence after reload, Drive success/failure handling and JSON download behavior have NOT yet been runtime-tested.
- Timestamp metadata is local to the current browser/app storage and is not a replacement for financial-data backups or a cross-device sync mechanism.
- No live financial data was imported, reset, restored or modified.


## 2026-12-25 — Money Unmasked Home experience checkpoint
- Implemented on `v1.2-home-stage-a` only. Stable V1.1 main and other stable releases were not changed.
- Removed the Recent Transactions block from Home. The full History page, its filters, records and menu navigation remain intact.
- Relocated the existing Money Stories carousel into the freed Home position and renamed the experience **Money Unmasked**, with the approved discovery-focused tagline. Existing data-driven story-generation rules and all story categories remain in place; no additional cards were fabricated.
- Added four optional reactions to each discovery: “I never noticed this”, “That’s absolutely true”, “I want to improve this”, and “Show me how”. Reactions are stored locally on the current browser/app installation under `mmt12_money_unmasked_reactions_v1`; they are not uploaded or synced and do not yet drive automated model training.
- Removed the three-day rotating story-voice copy so the same discovery wording does not change merely because the calendar advances. Story amounts and evidence remain generated from recorded transactions.
- Verification: both inline JavaScript blocks passed syntax compilation; static checks confirm one Money Unmasked section, no Home Recent Transactions section, no Recent Transactions renderer/call, and the reaction storage key/options. This is source verification only; visual, interaction, local-storage persistence and real-device tests remain pending.
- Vercel preview deployment: READY, deployment `dpl_14Y7Gg2aPnLvAPy92T96AajKXncR`, commit `9ec1c8af5f17e66dce2bbd6af25f079b4e3010af`.
- Both approved preview aliases now point to this same deployment: `my-money-tracker-v1-2-preview-git-v12-dev-682e72-lottery-genius.vercel.app` and `my-money-tracker-v1-2-preview-git-v12-hom-4d5170-lottery-genius.vercel.app`.
- No financial records, data schema, calculations, backups, Drive sync, Lottery/Trading logic or APK were intentionally changed.
- Next: user opens the updated preview on Android, confirms existing data and all ten currently available story cards, tests each reaction and reload persistence, and checks Home/History navigation. Do not rebuild or replace APK until preview acceptance.
