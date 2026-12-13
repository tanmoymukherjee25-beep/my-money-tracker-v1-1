# My Money Tracker V1.2 — Feature Status

Audit date: 2026-12-13  
Audited branch: `v1.2-development`  
Audited source commit before this documentation update: `3417e67c2e6372da87967144da1ed40f35f6cbdb`  
Source file: `index.html` (80,759 bytes; inline application JavaScript approximately 48,256 characters)

## Status key
- **Implemented in source**: identifiable implementation exists; runtime behaviour is not thereby proven.
- **Needs functional test**: code exists but device/browser test has not been completed.
- **Not found in audited source**: no corresponding feature found in this source review.

## Core money tracking
| Feature | Status | Evidence / notes |
|---|---|---|
| Opening balance and adjustment history | Implemented in source; needs functional test | `saveOpening`, `renderOpeningHistory`; adjustment history stored in `openingHistory`. |
| Income, expense, savings records | Implemented in source; needs functional test | Dynamic entry form; record edit/delete actions; Bank/Cash/UPI payment medium. |
| Category management | Implemented in source; needs functional test | `addCat`, category activation/inactivation and category rendering. |
| Transaction history search/date/type filters | Implemented in source; needs functional test | Search, date range, type filter, filtered totals and clear-filter action. |
| Lottery records and statement | Implemented in source; needs functional test | Lottery add/edit/delete, spend/winnings/net/win-rate summary. |
| Trading records and statement | Implemented in source; needs functional test | Trading add/edit/delete, gross P/L, charges, net P/L and closed-trade calculations. |
| Light/dark theme | Implemented in source; needs functional test | Theme toggle and persisted `db.theme`. |

## Dashboard and analysis
| Feature | Status | Evidence / notes |
|---|---|---|
| Available balance / income / expenses / savings / extra net P&L | Implemented in source; needs calculation tests | `totals()` and dashboard rendering. |
| Monthly health indicators and score | Implemented in source; needs calculation tests | Net cash flow, savings rate, average daily expense, top category and a rule-based score. |
| Spending intelligence | Implemented in source; needs calculation tests | Current month vs same elapsed days last month, projected month-end spend, top categories. |
| Smart spending alerts | Implemented in source; needs calculation tests | Overall/category budget thresholds and spending-spike comparison. |
| Analysis period filters and breakdowns | Implemented in source; needs calculation tests | Today/week/month/year/all-time selector; daily and monthly summaries. |
| Overall and category-wise budgets | Implemented in source; needs functional test | `saveBudget`, `saveCategoryBudget`, `renderBudget`. |

## Data protection / portability
| Feature | Status | Evidence / notes |
|---|---|---|
| IndexedDB primary persistence | Implemented in source; high-priority functional test pending | DB `MyMoneyTrackerV12`, store `appdata`, key `primary`. |
| V1.1 localStorage migration | Implemented in source; high-priority device test pending | Reads `mmt11`, migrates into IndexedDB; migration workflow validates a V1.1 JSON backup. |
| LocalStorage recovery mirror | Implemented in source; failure-path test pending | `mmt12_mirror` and legacy mirror `mmt11`. |
| Queued asynchronous saves | Implemented in source; durability/failure-path test pending | `writeQueue` serialises IndexedDB writes; UI render is immediate. |
| JSON backup | Implemented in source; download test pending | `backup()`. |
| JSON restore | Implemented in source; restore/validation test pending | `restore()` validates major sections and persists. |
| CSV export | Implemented in source; download/content test pending | `csv()`; exports entries, lottery and trading rows. |
| Google Drive manual backup/restore | Implemented in source; NOT configured or functionally tested | Google Identity Services token flow and Drive API; requires user-provided OAuth Web Client ID and Google Cloud configuration. |
| Reset test data | Implemented in source; not executed | Two-step confirmation; destructive operation. |

## App shell / install
| Feature | Status | Evidence / notes |
|---|---|---|
| PWA manifest | Present | Standalone display, portrait orientation, 192/512 icons. |
| Service worker | Present | Cache key `mmt-v1-2-ui13`; V1.2 cache cleanup is scoped to `mmt-v1-2-` keys. |
| Install prompt handling | Implemented in source; device test pending | beforeinstallprompt/appinstalled handling. |
| Android APK identity/version | Not fully verified | Supplied `base-2.apk` is 127 KB and contains Android WebAPK-style browser wrapper resources/classes; package name, start URL, signing identity and app/version metadata were not decoded. Do not treat it as a native standalone app build or a verified V1.2 package. |

## Important exclusions / gaps
- No dedicated feature explicitly named **Financial Intelligence** was found; dashboard includes monthly health, spending intelligence and smart alerts. Confirm whether “Financial Intelligence” refers to these sections or a separate planned feature.
- Stage 1 browser/device acceptance tests have not been run.
- Live preview could not be opened through the available browser retrieval tool. Vercel reports deployment READY, which is not proof of runtime success.
- Stable release isolation is not fully audited; do not modify stable branches/releases.
- No application source changes were made during this audit.

## Backup status indicator update — 2026-12-13
| Item | Status | Notes |
|---|---|---|
| Dashboard backup status card | Implemented in source; runtime test pending | Displays last confirmed successful Google Drive upload and last JSON download initiation timestamp. |
| Settings backup status | Implemented in source; runtime test pending | Mirrors the same timestamps and backup health message. |
| Google Drive success timestamp | Implemented in source; runtime test pending | Recorded only after Drive upload API returns success. |
| JSON export timestamp | Implemented in source; runtime test pending | Records when the browser download is initiated; it cannot prove the file was actually saved. |
| Stale-backup warning | Implemented in source; runtime test pending | Shows warning when no Drive success is recorded or the recorded Drive backup is older than 7 days. |
| Timestamp storage scope | Known limitation | Status metadata is stored in this browser/app's localStorage. It is not synced to another handset and is not part of the financial-data backup. A fresh handset may initially show no local timestamp until it performs a new backup. |

Source change committed on `v1.2-development`; no live user data was accessed or modified by the code change. Runtime verification remains outstanding.
