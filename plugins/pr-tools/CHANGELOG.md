# Changelog

All notable changes to the `pr-tools` plugin are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.5.0] - 2026-12-14

Brings in upstream `pr-tools` 0.3.0 (2026-12-10), leaving out its public-repo safeguard changes, which this fork removed in 0.3.0.

### Changed

- `create-pr` — runs each git and gh step as its own command, and splits a chained command that a permission rule denies instead of giving up. Permission rules match words anywhere in a command line, so a chained push and PR create could be refused for words in the other half.
- `create-pr` — the rules are stated once each, in plain words, and the anti-patterns table no longer repeats them.

### Fixed

- `create-pr` — works in worktrees and narrow-refspec clones: the diff check fetches and compares against the remote base branch (no more "no merge base"), and `gh pr create` names the pushed branch with `--head` (no more "you must first push the current branch").
- The PR watchers no longer misread responses or report API errors when `gh` 2.105 or later prints its "use `gh event listen` instead of polling" hint on stderr.
- A subagent compacting its context no longer clears the main session's record that `create-pr` is loaded, and one subagent's compaction no longer clears another's. Records are now fully removed when the session ends.
- The `gh pr create` guard no longer starts `jq` and Python on Bash commands that can't be a `gh pr create`.

## [0.4.0] - 2026-11-25

### Changed

- `watch-pr-comments.sh` — skips CodeRabbit's walkthrough comment and the status notices it rewrites in place, so its edits no longer wake the agent; skips empty review wrappers; waits a short settle period (`WATCH_SETTLE`, default 30s) after the first new item so a review and its inline comments arrive together; and trims every body (HTML, images and collapsed sections removed, with the `gh api` call to read the full text). Inline comments now show `path:line`. On a real CodeRabbit review this cut the output by about 70%.
- `create-pr` — says review-bot feedback arrives through the comments watcher and must never be polled in context.

## [0.3.0] - 2026-10-31

### Removed

- `create-pr` — the public-repo safeguards: the PUBLIC warning and confirmation before `gh pr create`, sanitizing internal details out of titles and descriptions, and the branch-name and commit-message checks. Public repos now follow the same flow as private ones.

## [0.2.0] - 2026-09-17

### Added

- `attach-github-assets` — `--post-to <pr|issue>:<number>` posts one comment with all the files attached, using `gh`'s native `--attach` where available and uploading and composing the body itself where it is not. Ships a bats suite covering both paths.
- `create-pr` — a hard length budget for the description, a plain-words requirement with worked good and bad examples, a rule keeping reviewer-directed rationale out of the body (a decision made during the work is not a request to publish it), and a single-attribution-line rule.

### Fixed

- `create-pr` — `check-pr-context.sh` now names the repo when asking `gh` for visibility and the default branch, and falls back to the local clone's `origin/HEAD` before assuming `main`.

## [0.1.0] - 2026-07-07

### Added

- Initial release of the `pr-tools` plugin.
- `create-pr` skill — opens or updates a well-formed GitHub pull request for the current branch, with intent-gathering, diff validation, and public-repo safeguards.
- `attach-github-assets` skill — uploads local screenshots and recordings to GitHub and returns markdown-ready URLs.
