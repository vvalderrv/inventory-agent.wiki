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

Last updated: 2026-12-05.

Done:

- Planning is finished:
  [#34](https://github.com/vvalderrv/inventory-agent/issues/34).
  Eleven decisions are recorded on the planning page.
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

In progress:

- [#6](https://github.com/vvalderrv/inventory-agent/issues/6): the
  security workflows. The owner decided on 2026-12-04 to match
  `lfreleng-actions`: add the six workflows it requires, and make
  those required on `main`. They are `aislop`, `zizmor`,
  `semantic-pull-request`, `sha-pinned-actions`,
  `package-hardening-audit` and `autolabeler`. Research is on the
  issue. Four of the six are on `main` and required since
  2026-12-05: `semantic-pull-request` and `sha-pinned-actions`, from
  pull request
  [#64](https://github.com/vvalderrv/inventory-agent/pull/64), and
  `package-hardening-audit` and `zizmor`, from pull request
  [#75](https://github.com/vvalderrv/inventory-agent/pull/75). Six
  status checks are required on `main`. Two workflows are left:
  `autolabeler`, #66, and `aislop`, #68. The autolabeler is not
  started.
- [#68](https://github.com/vvalderrv/inventory-agent/issues/68): the
  aislop scan. Pull request
  [#76](https://github.com/vvalderrv/inventory-agent/pull/76) adds
  it. All 19 checks pass on its head commit, 41cb1a3, and the Copilot
  review is clean after four rounds and six fixes. It waits for the
  owner to merge it. Then the check "AI Slop Scan" is made required.
- The package hardening audit reports and does not fail yet. It has
  three findings to bring to zero:
  [#65](https://github.com/vvalderrv/inventory-agent/issues/65).
- Every check and workflow this project needs has an issue. The
  index is a comment on #6, dated 2026-12-05. New issues: #65 to #74.

Good to know:

- Working on the Go code needs two tools on the machine: Go that can
  fetch its toolchain (`go env -w GOTOOLCHAIN=auto`), and
  golangci-lint v2.13.0 or newer on the path.
- The "Build/Test" checks run on a pull request. GitHub does not
  require them, by the owner's decision: `lfreleng-actions` does not
  require them either. See decision 9 on the planning page. Wait for
  them to pass before calling a pull request ready.

Next, in the suggested order:

1. The owner merges pull request #76. Then make "AI Slop Scan"
   required. Then #66, the last of the six. Then #70, #73, #71, #69
   and #72. Then the findings in #65.
2. The rules for `main` that are not set yet: the scans, with #6 and
   #37, and the `DCO` check, #57, which is deferred.
3. The rest of the repository setup: #6, #37, and the review
   follow-ups #46, #47, #48 and #49.
4. The design choices, #8 to #12. Each needs research and a recorded
   decision.
5. The agent work, #13 to #20, and the server work, #21 to #26.

## Waiting on the owner

- Review and merge pull request
  [#76](https://github.com/vvalderrv/inventory-agent/pull/76).

- Which labels pull requests should get. See
  [#66](https://github.com/vvalderrv/inventory-agent/issues/66).
- Whether to add a CodeQL scan. See
  [#74](https://github.com/vvalderrv/inventory-agent/issues/74).

- Check the wiki edit setting. See
  [#56](https://github.com/vvalderrv/inventory-agent/issues/56).
- When to install the DCO GitHub App. The owner said on 2026-12-03
  that it is not needed yet. See
  [#57](https://github.com/vvalderrv/inventory-agent/issues/57).
- Whether to pin the outside agent guidelines. See
  [#46](https://github.com/vvalderrv/inventory-agent/issues/46).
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
