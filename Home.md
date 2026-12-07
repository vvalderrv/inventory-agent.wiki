# inventory-agent

A lightweight agent that runs on each host and reports inventory to a
central server. Open source, Apache-2.0.

The first version tracks:

- whether a host is up or down
- the OS name and version
- TLS certificates and their details, such as the expiration date

## Start here

Starting a new chat, or new to the project? Read these in order.

1. [`AGENTS.md`](https://github.com/vvalderrv/inventory-agent/blob/main/AGENTS.md)
   in the code repository. It holds the rules for AI agents.
2. This page. It says where the project stands today.
3. The [planning page](https://github.com/vvalderrv/inventory-agent/wiki/Planning-Phase:-inventory%E2%80%90agent).
   It holds the requirements, the working rules, the scope, and every
   decision with its sources.
4. The [open issues](https://github.com/vvalderrv/inventory-agent/issues).
   Look first at the ones labeled
   [`in progress`](https://github.com/vvalderrv/inventory-agent/issues?q=is%3Aissue+is%3Aopen+label%3A%22in+progress%22).

Do not start work from memory or from guesses. The wiki and the issues
are the record.

## Current status

Last updated: 2026-12-07.

Work paused for the day on 2026-12-07. The next step is under
"Next", item 1: find out why no check ran on pull request #98.

Done:

- Planning is finished:
  [#34](https://github.com/vvalderrv/inventory-agent/issues/34).
  Eighteen decisions are recorded on the planning page.
- The working rules are set:
  [#33](https://github.com/vvalderrv/inventory-agent/issues/33).
- Every task found so far has an issue.
- The code repository has its first commit on `main`: the license,
  `REUSE.toml` and `README.md`.
- Pull request
  [#41](https://github.com/vvalderrv/inventory-agent/pull/41) was
  merged on 2026-12-03. On `main` now: the commit and hook settings,
  `AGENTS.md` with its "Trust boundaries" section, and `llms.txt`.
  That finished #39, #40, #43, #53, #54 and #55.
- The repository was started again from a clean state on 2026-12-03:
  [#36](https://github.com/vvalderrv/inventory-agent/issues/36). The
  issues kept their numbers. This wiki was restored.
- The owner's review of pull request #41 was checked:
  [#42](https://github.com/vvalderrv/inventory-agent/issues/42). All
  ten findings are valid. Nine have new issues, #43 to #51. One was
  already tracked in #5.
- The owner's second review of pull request #41 was checked:
  [#52](https://github.com/vvalderrv/inventory-agent/issues/52). All
  three findings are valid. They have new issues, #53 to #55.
- The branch `main` is protected since 2026-12-03, by the ruleset
  "Base Protections":
  [#44](https://github.com/vvalderrv/inventory-agent/issues/44). It
  follows the rules that `lfreleng-actions` uses, with one difference:
  zero approvals, because there is one maintainer. See decision 9 on
  the planning page. A direct push to `main` is refused. Every change
  goes through a pull request. Copilot reviews every push by itself.
- Secret detection is on `main` since 2026-12-03:
  [#45](https://github.com/vvalderrv/inventory-agent/issues/45), in
  pull request
  [#59](https://github.com/vvalderrv/inventory-agent/pull/59). The
  hooks `gitleaks` and `detect-private-key` refuse a commit that
  holds a secret.

- The basic repository setup is finished:
  [#4](https://github.com/vvalderrv/inventory-agent/issues/4).
  `SECURITY.md` is deferred until the project is ready for consumers:
  [#60](https://github.com/vvalderrv/inventory-agent/issues/60). See
  decision 10 on the planning page.
- The first Go code is on `main` since 2026-12-04, from pull request
  [#61](https://github.com/vvalderrv/inventory-agent/pull/61): one Go
  module with two programs, `inventory-agent` and `inventory-server`,
  the lint settings, and four Go hooks that run before each commit.
  It builds with Go 1.27, see decision 11 on the planning page. That
  finished [#51](https://github.com/vvalderrv/inventory-agent/issues/51).
- The Go checks run in the repository since 2026-12-04, from pull
  request [#62](https://github.com/vvalderrv/inventory-agent/pull/62).
  The workflow "Build/Test" runs on every pull request to `main`:
  build, tests with the race detector, lint, govulncheck, and a scan
  of the dependencies. It calls the reusable Go workflow from
  `lfreleng-actions`. That finished
  [#5](https://github.com/vvalderrv/inventory-agent/issues/5).
- Dependabot keeps the pinned actions and the Go packages current,
  since 2026-12-05:
  [#70](https://github.com/vvalderrv/inventory-agent/issues/70).
  `.github/dependabot.yml` checks weekly, with a wait of 7 days for
  new releases. Dependabot alerts and security updates are on. Its
  first two pull requests, #80 and #81, passed the eight required
  checks and were merged.
- The workflow "Build/Test" also runs on every push to `main`, since
  2026-12-05:
  [#73](https://github.com/vvalderrv/inventory-agent/issues/73), in
  pull request
  [#82](https://github.com/vvalderrv/inventory-agent/pull/82), merge
  commit e3c7703. A run on `main` never waits and is never cancelled,
  so every merge gets its own result. The first run on `main`
  started by itself after the merge, and it passed.
- The pre-commit hooks run in CI on every pull request, since
  2026-12-06:
  [#71](https://github.com/vvalderrv/inventory-agent/issues/71), in
  pull request
  [#86](https://github.com/vvalderrv/inventory-agent/pull/86), merge
  commit faeb3c5. The workflow is "Linting". The choices are in
  decision 12 on the planning page. Proven: the hooks run in CI, and
  a failing hook fails the check. The test was draft pull request
  #88, closed without a merge. Seven hooks are left out of the
  workflow, each for a stated reason. By the owner's decision of
  2026-12-06 the check is not a required check for now. Follow-up
  issues:
  [#83](https://github.com/vvalderrv/inventory-agent/issues/83),
  `go mod tidy` in CI.
  [#84](https://github.com/vvalderrv/inventory-agent/issues/84),
  gitlint in CI.
  [#85](https://github.com/vvalderrv/inventory-agent/issues/85),
  block network egress in the linting workflow.
  [#87](https://github.com/vvalderrv/inventory-agent/issues/87), scan
  for secrets in CI.
- A rule from the owner, 2026-12-06: what `lfreleng-actions` requires
  is the minimum, not the limit. This project adds every other
  workflow and action its own code needs. See decision 8 on the
  planning page.
- The OpenSSF Scorecard grades the repository's security practices,
  since 2026-12-06:
  [#69](https://github.com/vvalderrv/inventory-agent/issues/69), in
  pull request
  [#89](https://github.com/vvalderrv/inventory-agent/pull/89), merge
  commit 63d8b9a. It runs on every push to `main`, once a week, and
  when the branch rules change. The results are published, by the
  owner's decision: see decision 13 on the planning page. The first
  run passed and reported a first score: 5.6 of 10. The low results
  are listed, each with the issue that tracks it, in
  [#90](https://github.com/vvalderrv/inventory-agent/issues/90).
- A draft of the next release notes is kept up to date, since
  2026-12-07:
  [#72](https://github.com/vvalderrv/inventory-agent/issues/72), in
  pull request
  [#91](https://github.com/vvalderrv/inventory-agent/pull/91), merge
  commit 8349231. The workflow "Release Drafter" runs on every push
  to `main`. Its first run passed and made a draft release that
  lists the 15 merged pull requests. A draft is not a release:
  nothing is published. Releases are tracked in
  [#7](https://github.com/vvalderrv/inventory-agent/issues/7), which
  also holds one to-do from this work.
- The Go module files are checked on every pull request, since
  2026-12-07:
  [#83](https://github.com/vvalderrv/inventory-agent/issues/83), in
  pull request
  [#92](https://github.com/vvalderrv/inventory-agent/pull/92), merge
  commit 70271bd. The workflow "Go Module Checks" fails when `go.mod`
  or `go.sum` is not tidy, then downloads the dependencies and
  verifies them. By the owner's decision it is not a required check
  for now. See decision 14 on the planning page.
- The commit message rules are checked in CI, since 2026-12-07:
  [#84](https://github.com/vvalderrv/inventory-agent/issues/84), in
  pull request
  [#93](https://github.com/vvalderrv/inventory-agent/pull/93), merge
  commit 5ea5798. The check "Linting" runs gitlint once for each
  commit of a pull request. Commits by `dependabot[bot]` are free of
  the two length rules, by the owner's decision: see decision 15 on
  the planning page. Not seen yet: a real Dependabot pull request
  with this check. The next one has to be looked at.
- The linting workflow blocks outgoing network traffic, except for
  an allow-list, since 2026-12-07:
  [#85](https://github.com/vvalderrv/inventory-agent/issues/85), in
  pull request
  [#94](https://github.com/vvalderrv/inventory-agent/pull/94), merge
  commit e20310d. Both of its jobs passed that way, from empty
  caches. See decision 12, choice 4, on the planning page. A hook
  that needs a new host fails the check until the host is added.
- The two exceptions to the body length rule in `.gitlint` stay as
  they are, by the owner's decision of 2026-12-07:
  [#49](https://github.com/vvalderrv/inventory-agent/issues/49). See
  decision 16 on the planning page.
- `AGENTS.md` keeps following the outside agent guidelines on their
  branch `main`, on purpose, by the owner's decision of 2026-12-07:
  [#46](https://github.com/vvalderrv/inventory-agent/issues/46). See
  decision 17 on the planning page.
- Only collaborators can edit this wiki. The owner checked the
  setting on 2026-12-07:
  [#56](https://github.com/vvalderrv/inventory-agent/issues/56). An
  agent cannot see this setting, only the owner can.
- Commits are scanned for secrets in CI, since 2026-12-07:
  [#87](https://github.com/vvalderrv/inventory-agent/issues/87), in
  pull request
  [#95](https://github.com/vvalderrv/inventory-agent/pull/95), merge
  commit 20fb124. The workflow "Secret Scan" scans the commits of
  every pull request, and the whole history once a week, on
  Tuesdays. Each run first tests itself with made-up keys. See
  decision 18 on the planning page. A manual run on `main` scanned
  the whole history, 45 commits, and found no secret. It is a
  required check since 2026-12-07, by the owner's decision.

In progress:

- [#97](https://github.com/vvalderrv/inventory-agent/issues/97):
  make "Build/Test" a required check. The issue records the owner's
  decision of 2026-12-07: "Build/Test" has to pass before a merge.
  Pull request
  [#98](https://github.com/vvalderrv/inventory-agent/pull/98) is
  open, from the branch `require-build-test`. It adds one job,
  "Build/Test Result", that the ruleset can require. Still to do:
  prove that the job passes and that it fails, change the ruleset
  with the owner's yes, and update decision 9 on the planning page.
  Until then "Build/Test" is not required.
- Pull request #98 is stuck. Read on 2026-12-07 at 21:20 UTC: no
  workflow run was created for it, so no check has reported a result
  since it was opened at 19:23 UTC. The only run is the Copilot
  review, run 47900339014. It is still queued, and the review itself
  ended with an error at 20:46 UTC. The cause is not known. Nothing
  has been tried yet.
- [#99](https://github.com/vvalderrv/inventory-agent/issues/99):
  adopt test-driven development, asked for by the owner on
  2026-12-07. The issue lists what is known and what is to do. No
  rule is written yet, and no decision is recorded yet.
- [#6](https://github.com/vvalderrv/inventory-agent/issues/6): the
  index of every check and workflow. The six workflows that
  `lfreleng-actions` requires are all on `main` since 2026-12-05,
  and their checks are required: `semantic-pull-request`,
  `sha-pinned-actions`, `package-hardening-audit`, `zizmor`, `aislop`
  and `autolabeler`. Nine status checks are required on `main`: the
  eight of those six workflows, and "Secret Scan". The
  list is in decision 9 on the planning page. The autolabeler runs
  on the `pull_request` trigger only, by the owner's decision. Pull
  requests from forks are tracked in
  [#77](https://github.com/vvalderrv/inventory-agent/issues/77).
  The issue stays open as the index for the workflows still to do.
- Every check and workflow this project needs has an issue. The
  index is a comment on #6, dated 2026-12-05. New issues: #65 to #74.

Blocked:

- [#65](https://github.com/vvalderrv/inventory-agent/issues/65): the
  package hardening audit reports and does not fail yet. One finding
  is left, `go.lockfile`. It asks for a file `go.sum`, and Go creates
  that file only with the first dependency. By the owner's decision
  of 2026-12-07 no empty file is added, see decision 14 on the
  planning page. So this waits for the first dependency, which comes
  with the agent or the server work. The to-do list for that moment
  is in the last comment on #65.

Good to know:

- Working on the Go code needs two tools on the machine: Go that can
  fetch its toolchain (`go env -w GOTOOLCHAIN=auto`), and
  golangci-lint v2.13.0 or newer on the path.
- The "Build/Test" checks run on a pull request, and again on every
  push to `main`. GitHub does not require them today. That was the
  owner's decision of 2026-12-04: `lfreleng-actions` does not require
  them either. See decision 9 on the planning page. This is being
  changed in #97, see "In progress". Wait for them to pass before
  calling a pull request ready.

Next, in the suggested order:

1. The work in progress: #97 and #99. For #97, first find out why
   no check ran on pull request #98. #99 comes before the agent and
   the server work: by its to-do list, each of those issues gets a
   list of tests before any code is written.
2. The checks and workflows still to do, one at a time, asking the
   owner before each: #90, the Scorecard findings. Then #96, checks
   that fail at random when the network guard of a runner cannot
   look up a host.
3. The rules for `main` that are not set yet: the scans, with #6 and
   #37, and the `DCO` check, #57, which is deferred.
4. The rest of the repository setup: #6, #7, #37, #63, and the
   review follow-ups #47 and #48.
5. The design choices, #8 to #12. Each needs research and a recorded
   decision.
6. The agent work, #13 to #20, and the server work, #21 to #26.
7. The install and usage guide, #27, and the test of the whole path
   from agent to web page, #28.

## Waiting on the owner

- Whether to add a CodeQL scan. See
  [#74](https://github.com/vvalderrv/inventory-agent/issues/74).
- When to install the DCO GitHub App. The owner said on 2026-12-03
  that it is not needed yet. See
  [#57](https://github.com/vvalderrv/inventory-agent/issues/57).
- How to install the `aislop` tool. See
  [#37](https://github.com/vvalderrv/inventory-agent/issues/37).

## The rules, in short

The full rules are on the planning page, under "Working rules".

- An issue exists before any action. Its status is kept up to date.
- Every issue has labels.
- Only checked facts, with the source named. Judgements are labeled.
  No guessing.
- Every decision is recorded on the planning page with its sources.
- This page's "Current status" is updated at the end of every work
  session.

## How to edit this wiki

The wiki is a git repository.

- Clone: `git clone https://github.com/vvalderrv/inventory-agent.wiki.git`
- Branch: `master`
- Commits are signed and carry a sign-off: `git commit -S -s`
- An AI-assisted commit names the assistant in a `Co-authored-by`
  line.
