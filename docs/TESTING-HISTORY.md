# games-t99-cloud: testing history, 18 Oct to 17 Dec 2026

Last updated 17 Dec 2026.

## 1. Scope and sources

- **Repository:** `FChecklist/games-t99-cloud`, default branch `main`, not archived. It is the cloud lane for the live-game sampling of the Corporate Games 99 programme (Tambola, Bingo, Snakes and Ladders, Luck by Chance, Lucky Draw, Tic Tac Toe). It runs plain scripts on GitHub-hosted machines and calls no AI model. It is a test runner, not a product.
- **Window:** 18 Oct 2026 to 17 Dec 2026. GitHub run dates are UTC dates. Registry dates are used as written.
- **Master note (source of truth for the group):** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md (this repository is in its section 6, "Games").
- **Registry:** `tests.csv` was searched for this repository name on 17 Dec 2026. No row names this repository.
- **CI source:** the GitHub Actions run list for this repository, collated on 17 Dec 2026. The run list was not re-fetched for this document.
- **Ledgers:** each sampling run uploads its ledger as an artifact named `ledger-cloudN`. The ledgers were not opened for this document.
- **Test commands:** section 6 lists the workflow inputs from the workflow files. No run was started to write this document.

## 2. Dated test and check runs

| Date (UTC) | Layer | What | Count or result | Commit | Source |
|---|---|---|---|---|---|
| 8 Nov 2026 to 17 Nov 2026 | Live smoke (cloud sampling of live games) | Workflow `t99 cloud sampling` (186 runs, all in window) | 179 success, 2 failure, 5 cancelled. Number of games sampled per run and test-case counts `unverified` | Latest: `845fe098b2578b9e9a8595f4d7f2425c8c44a2b4` | CI run list for this repo |
| 9 Nov 2026 | Live smoke (home and console sites) | Workflow `t99 sites (home + console)` (2 runs, all in window) | 2 success, 0 failure, 0 cancelled. Check counts `unverified` | Latest: `ccb3bc08df40674619b46c61124e7685b1a1ca35` | CI run list for this repo |
| 18 Oct 2026 to 17 Dec 2026 | Unit, integration, e2e, browser/UI, API, security, performance, audit | No registry row, no audit row | 0 rows | n/a | `tests.csv`, `audits.csv` (search on repository name, 17 Dec 2026) |

Notes:

- The two failed `t99 cloud sampling` runs and the five cancelled runs are not identified by date, run ID or cause in the run list summary. Their details are `unverified`.
- No run for this repository is dated after 17 Nov 2026 in the run list used here.
- The live-game results that these runs produced are in the ledgers. The master note (section 6) records the total of 186 runs only.

## 3. CI run counts in window, per workflow

One hundred and eighty-eight runs were fetched in total; all 188 fall in the window.

| Workflow | In window | Success | Failure | Cancelled or skipped | Oldest to newest (UTC) |
|---|---|---|---|---|---|
| t99 cloud sampling | 186 | 179 | 2 | 5 | 8 Nov 2026 to 17 Nov 2026 |
| t99 sites (home + console) | 2 | 2 | 0 | 0 | 9 Nov 2026 to 9 Nov 2026 |

## 4. Latest run per workflow

| Workflow | Date and time (UTC) | Commit | Branch | Result | URL |
|---|---|---|---|---|---|
| t99 cloud sampling | 17 Nov 2026 06:32 | `845fe098b2578b9e9a8595f4d7f2425c8c44a2b4` | `main` | success | https://github.com/FChecklist/games-t99-cloud/actions/runs/44031917311 |
| t99 sites (home + console) | 9 Nov 2026 04:33 | `ccb3bc08df40674619b46c61124e7685b1a1ca35` | `main` | success | https://github.com/FChecklist/games-t99-cloud/actions/runs/42562520435 |

## 5. Known failures and flaky results

- **Known failures in window:** 2 `t99 cloud sampling` runs failed and 5 were cancelled. Their run IDs and causes are not in the run list summary, so they are `unverified`.
- **Owner-named failures (master note, section 15):** none names this repository.
- **Flaky results:** none recorded in the registry or in the run list. GitHub re-run history is not exposed by the run list, so reruns are not counted.

## 6. How to run each suite (not run for this document)

| Suite or check | How to start | Source |
|---|---|---|
| Live-game sampling on cloud machines | GitHub Actions, workflow `t99 cloud sampling`, "Run workflow". Inputs by description: game types (comma-separated), number of cloud machines (1 to 20), hours each machine samples (1 to 5), parallel games per machine, maximum parallel games per site per machine, player counts to sample (comma-separated), organizer test sign-in spread (0 or 1), and share of runs that also exercise the host and co-host | `.github/workflows/t99.yml` |
| Home and console site sampling | GitHub Actions, workflow `t99 sites (home + console)`, "Run workflow". Inputs by description: site (`home` or `console`), hours (1 to 5), canary minutes (0 means the full run), and seconds between trials | `.github/workflows/t99-sites.yml` |
| Ledger check, local | Not documented in the README | `live/` and `sites/` folders (no `package.json` at the root) |

The README lists the repository secrets the workflows need by name (for example `X_RUNNER_KEY`, `CLOUDFLARE_D1_TOKEN`, `CLOUDFLARE_ACCOUNT_ID`, and optional `OWNER_KEY_<GAME>`). Their values are not stored in the repository and are not recorded here.

The files `live/t99-eid.test.mjs` and `live/t99-unpaid.test.mjs` exist. The command that runs them is `unverified`.

## 7. Gaps and open owner steps

- **Never tested in this window (as far as the sources show):**
  - No registry row or audit row names this repository.
  - The two failed and five cancelled `t99 cloud sampling` runs have no recorded cause.
  - Test-case and check counts per run are `unverified`.
  - No security (static analysis or penetration test), performance or load record exists. Master note, section 20, says none exists for any product.
  - No CI run is recorded after 17 Nov 2026 in the run list used here.
- **Owner test steps still open (master note, section 19):** none names this repository.
- **Master note:** https://github.com/FChecklist/ops-register/blob/docs/testing-60-days-2026-12-17/portfolio/TESTING-COMMON-2026-12-17.md
