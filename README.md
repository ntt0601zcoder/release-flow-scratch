# release-flow-scratch

A scratch repository for a trial of GitHub behaviours, run on 2026-12-08 before the
Open Streamer release flow (a protected `release` branch, a pull request from `main`
merged with the Merge button, a workflow that tags the merge commit and publishes a
pre-release, promotion by the owner) is built in the real repositories.
Nothing here is used by anything else. **It can be deleted.**

## What was tested

| Item | What |
|---|---|
| T1a | `GITHUB_TOKEN` (`contents: write`) creates the tag and a pre-release with assets on the merge commit at the head of `release` |
| T1b | the same after `main` moved on (README change) during the run |
| T1c | the same after `main` changed a file under `.github/workflows/` during the run; when GitHub refuses such a release (it did only for a target reachable from no branch) |
| T2 | `release-gate` (a `pull_request` workflow) runs on PRs into `release` although `release`'s base commit has no workflow; a red required check blocks the Merge button |
| T3 | branch ruleset on `release`: PR required, merge commits only, no force-push, no deletion, binds the owner |
| T4 | tag ruleset on `v*` blocking update and deletion: the bot still creates tags; the owner cannot delete or move them |
| T5 | parent order and tree of the Merge button's commit; `GITHUB_SHA` of the push run |
| T6 | reusable CI: artifacts across `uses:`, boolean input on PRs, `github.workflow`/`event_name` in the callee, "Re-run all jobs" with nothing to do |
| T7 | drafts: a draft makes no tag; a write token sees and deletes drafts; a read-only token does not see them |
| T8, T9 | promotion (clearing the pre-release flag) starts `on: release: types: [released]`; Latest |
| T10 | immutable releases on: pre-release with assets, no upload after publication, promotion works, a deleted release's tag cannot be reused |
| T11 | a deleted release and tag re-created on a newer commit; the asset URL |
| T12 | `workflow_dispatch` (rehearsal) skips `publish`; `--ref <branch>` runs that branch's file |
| T13 | `actions/checkout` with `fetch-depth: 0`: not shallow, `origin/main`, every tag |
| T14 | `concurrency` with `cancel-in-progress: false`: waiting, replacement, re-runs |
| T15 | deleting the Latest release moves Latest to the next full release |
| T16 | resetting `release` by disabling its ruleset, force-pushing, enabling it again |
| T17 | a tag ruleset restricting creation with the GitHub Actions app as bypass actor (refused on a personal repository) |
| extra | tags pushed by `GITHUB_TOKEN` start no tag workflow; owner pushes do; classic protection with and without "Do not allow bypassing"; half-way publish failures and re-runs; a guard job refusing tagged or lower versions; GitHub Pages deployment from a tag (`github-pages` environment, tag policy `v*`) |

The facts were written down outside this repository. Settings left as they are at the end:
rulesets `main branch` and `release branch` active, `release tags A` disabled; classic
protection on `release2`; immutable releases on; Pages from Actions with the `github-pages`
environment allowing `main` and tags `v*`.
