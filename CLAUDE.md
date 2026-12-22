# money-money-schwab

## Workflow
- **PR-only.** `main` is protected (admins too, CI `lint-and-test` must pass, conversation resolution required). Branch → commit → `gh pr create`. Direct push fails.
- CodeRabbit reviews every PR (`.coderabbit.yaml`). Unresolved threads block merge: fix, then resolve via GraphQL `resolveReviewThread` (or PR UI). Free plan: summary only, ~1 review/hour.
- Bump `version` in `extension/SchwabPortfolio.lua` whenever the extension changes — MoneyMoney only reloads a changed unsigned extension on a version change.

## Test / lint
- `git config core.hooksPath .githooks` once per clone — the pre-commit hook mirrors CI: luacheck, shellcheck, `tests/test_xlsx2csv.sh`, `tests/test_sync_wait.sh`, Lua self-tests (`lua extension/SchwabPortfolio.lua`), `tests/test_check_personal_data.sh`, personal-data scan. A missing tool prints `SKIPPED: <tool> not installed` (fails under `CI_STRICT=1`).
- The personal-data scan is ONE script, `tools/check_personal_data.sh` (CI: all tracked files; hook: `--staged`). On a hit it prints `file:line` + rule name, never the value. Edit patterns there only.
- `workflow-lint.yml` (actionlint + zizmor) is a separate, non-required check.

## Privacy (public repo)
- Fixtures and docs must be synthetic: ACME, award IDs 100001/123456, prices 12.345/23.456. Scanners reject any other 6-digit number or 3-decimal price.
- Never add real values to a scanner blocklist — that leaks them. Never commit real exports, screenshots, or balances.
- GitHub secret scanning + push protection are enabled (repo settings). Push protection blocks only the subset of supported provider token types GitHub marks push-protected; scanning alerts cover more. No custom patterns are configured, so neither knows Schwab data formats — the custom scanner `tools/check_personal_data.sh` (pre-commit + CI) is the only guard for award IDs, prices, emails, and `/Users/` paths.

## Gotchas
- MoneyMoney re-reads `schwab_eac.csv` only on account refresh; `sync.sh` triggers one via a System Events menu-click (no refresh command in its AppleScript dictionary). Needs Accessibility permission.
- MoneyMoney sandbox: no `io.popen`, no zlib — the `.xlsx` is converted outside the sandbox by `xlsx2csv` (core Perl only, no CPAN).
- Writing into MoneyMoney's container is gated by `kTCCServiceSystemPolicyAppDataDetailed`; macOS denies it for a self-signed app with no dialog even with Full Disk Access and after `tccutil reset` (tested 2026-11-15). Terminal holds the grant, so the sync runs in Terminal via `Schwab Sync.command` (Terminal write into the container confirmed on macOS 27.3, 2026-12-21). Do not rebuild a GUI app for this.
- Real Schwab exports live in `~/Downloads` and the MoneyMoney container — never copy them into the repo or scratch output that gets committed.

## Dependabot

`.github/workflows/dependabot-auto-merge.yml` squash-merges a Dependabot PR once CI has passed on its exact head commit, but only when no bumped dependency is a semver major (it reads the `update-type` trailers; a grouped PR waits if any member is major). It does not rely on the repo's "Allow auto-merge" setting. Major bumps and anything CI rejects stay open for review. It also skips PRs without an `update-type` trailer and PRs with a commit not authored by Dependabot. A merge made with the workflow's token does not start `push` workflows, so CI does not re-run on `main` afterwards; run it by hand if a bump needs it.
