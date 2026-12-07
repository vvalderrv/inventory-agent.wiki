Planning Phase: Inventory Agent

This page is the record of the plan: the goal, the requirements, the
working rules, the scope, and every decision with its sources.

For where the project stands today and what to do next, see the
[Home page](https://github.com/vvalderrv/inventory-agent/wiki).

## Goal

Keep an inventory of hosts up to date without manual work. An agent
runs on each host and reports to a central server.

## Requirements

- The agent is lightweight. It uses few resources on the host.
- Scale: about 100 hosts to start. It must scale for other users.
- Security first: every security choice names the standard it
  follows, and the source is checked before it is written down.
- The project is open source, for anyone to use.

## Working rules

Tracked in [#33](https://github.com/vvalderrv/inventory-agent/issues/33)
and [#35](https://github.com/vvalderrv/inventory-agent/issues/35).

1. When we find an actionable task, we create an issue for it.
2. Before any action, an issue for it must be open. If there is none,
   create it first.
3. Every issue has labels:
   - an area: `setup`, `design`, `agent`, `server` or `documentation`
   - `future` if it is not in the first version
4. The status of an issue is kept up to date:
   - add `in progress` when work starts
   - add `blocked` when work is stuck, with a comment that says why
   - comment with what was done
   - close the issue when it is done
5. Only checked facts. Every claim is checked against a source, and
   the source is named. A judgement is labeled as a judgement. If
   something cannot be checked, say so. No guessing.
6. Every decision is recorded on this page, with its sources.
7. At the end of every work session, update "Current status" on the
   Home page.

## Scope

### First version

- Host state: up or down.
- OS name and version.
- TLS certificates, from two places:
  - certificate files stored on the host
  - certificates the host serves on its network ports
- For each certificate:
  - type: self-signed or issued by an authority (priority)
  - type: wildcard or one name only
  - type: server, client or authority (CA) certificate
  - key type and size
  - signature algorithm
  - expiration date

The Go standard library reads the expiration date, key type, public
key, signature algorithm, issuer, names, and the CA and usage flags.
Source: https://pkg.go.dev/crypto/x509

### Later

- Installed packages.
- Running services.

## Decisions

### 1. Platform: Linux first

Windows and macOS may come later.

### 2. Language: Go

Decided 2026-12-03. Reasons, each checked against a source:

- 8 of 12 open source agents checked on GitHub are mostly Go:
  Datadog Agent, Telegraf, node_exporter, OpenTelemetry Collector,
  Beats, Alloy, Amazon SSM Agent, Fleet.
- The Go standard library includes TLS, X.509, HTTP and JSON.
  Source: https://pkg.go.dev/std
- Go builds statically linked binaries by default.
  Source: https://go.dev/doc/faq
- CISA lists Go as a memory safe language.
  Source: https://www.cisa.gov/resources-tools/resources/case-memory-safe-roadmaps

Trade-off: Rust blocks data races at build time. Go finds them
with its race detector during tests.
Source: https://go.dev/doc/security/best-practices

### 3. Reporting: push

Decided 2026-12-03. The agent calls out to a central server. The
server does not call the agent.

Reasons, each checked against a source:

- "Each service added to a host increases the risk of compromise for
  that host because each service is another possible avenue of access
  for an attacker." Pull needs a listening service on every host.
  Source: NIST SP 800-123, section 4.2.1
  https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-123.pdf
- "Deny by default policies should be used for incoming TCP and UDP
  traffic."
  Source: NIST SP 800-41 Rev. 1
  https://nvlpubs.nist.gov/nistpubs/Legacy/SP/nistspecialpublication800-41r1.pdf
- Datadog Agent: "Traffic is always initiated by the Agent to Datadog.
  No sessions are ever initiated from Datadog back to the Agent."
  Source: https://docs.datadoghq.com/agent/configuration/network/
- AWS Session Manager "helps you improve your security posture by
  letting you close these inbound ports".
  Source: https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager.html
- osquery reports to `https://` endpoints and enrolls each node with a
  secret.
  Source: https://osquery.readthedocs.io/en/stable/deployment/remote/
- GLPI Agent communicates directly with a GLPI server.
  Source: https://github.com/glpi-project/glpi-agent

Requirement that follows: all traffic between agent and server is
encrypted, and identity is checked before any data is accepted.
"All communication is secured regardless of network location." "All
resource authentication and authorization are dynamic and strictly
enforced before access is allowed."
Source: NIST SP 800-207, tenets 2 and 6
https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-207.pdf

Not proven: no source was found that measures the load on hosts for
push against pull.

### 4. Storage: swappable

Decided 2026-12-03. Storage is a part that can be swapped. SQL
databases come first. Other database types can be added later as
plug-ins.

The Go standard library "provides a generic interface around SQL (or
SQL-like) databases" and is used with a driver for each database.
Source: https://pkg.go.dev/database/sql

### 5. First interface: a web page

Decided 2026-12-03. The first version shows the inventory on a web
page. This keeps the first version small.

Future items:

- A read API: [#1](https://github.com/vvalderrv/inventory-agent/issues/1)
- A command line tool: [#2](https://github.com/vvalderrv/inventory-agent/issues/2)
- Alerts: [#3](https://github.com/vvalderrv/inventory-agent/issues/3)

### 6. License: Apache-2.0

Decided 2026-12-03.

Software with no license "generally means you have no permission from
the creators of the software to use, modify, or share the software".
Source: https://choosealicense.com/no-permission/

### 7. Copyright line

Decided 2026-12-03. Every new file carries:

```
SPDX-FileCopyrightText: 2026 The inventory-agent Authors
SPDX-License-Identifier: Apache-2.0
```

What was checked:

- "Copyright notice is optional for works published on or after
  March 1, 1989". So the law does not require a notice.
  Source: US Copyright Office, Circular 3
  https://www.copyright.gov/circs/circ03.pdf
- The REUSE tool does require one. "The comment header MUST contain
  one or more Copyright Notices". "The Copyright Notice MUST contain
  the name of the copyright holder." The model repository uses REUSE.
  Source: https://reuse.software/spec-3.3/
- A group name is an accepted form for the holder. The REUSE FAQ
  gives this example: "SPDX-FileCopyrightText: Contributors to Example
  Project".
  Source: https://reuse.software/faq/

There is no single standard. This line fits these sources.

### 8. Repository model: lfreleng-actions/.github

Decided 2026-12-03. The repository setup follows
https://github.com/lfreleng-actions/.github

- Every commit is signed and carries a sign-off.
- This project writes its own files. They apply the model's settings.
  Files are not copied from other repositories.
- Workflows use an action from `lfreleng-actions` wherever one fits
  the job. The catalogue:
  https://github.com/lfreleng-actions/.github/blob/main/profile/README.md
- `AGENTS.md` uses the model's repository stub template, tailored to
  this project:
  [#39](https://github.com/vvalderrv/inventory-agent/issues/39).
- `llms.txt` uses the model's file as the template, in the format from
  https://llmstxt.org/ :
  [#40](https://github.com/vvalderrv/inventory-agent/issues/40).
- Gap: the model has Python checks and no Go checks. See
  [#5](https://github.com/vvalderrv/inventory-agent/issues/5).
- `SECURITY.md` is deferred. See decision 10.

Added on 2026-12-06, by the owner: what `lfreleng-actions` requires
is the minimum, not the limit. This project has every check that
`lfreleng-actions` requires. On top of that it adds every other
workflow and action its own code needs. The linting workflow of
decision 12 is one example: `lfreleng-actions` does not require it,
and this project runs it.

Added on 2026-12-07, by the owner, in the owner's words: "we need to
have required checks that lfreleng-actions has that's not all the
checks we need. we also need checks that are specific to our code
and run to ensure our code is high quality, bug free, and has the
best security possible". So there are two groups of checks: the ones
`lfreleng-actions` requires, which are required here too, and the
ones this project adds for its own code. Whether a check of the
second group is required is the owner's decision, check by check.
The first one that is required is "Secret Scan", see decision 9.

### 9. Rules for the branch `main`

Decided 2026-12-03. Tracked in
[#44](https://github.com/vvalderrv/inventory-agent/issues/44).

Requirement from the owner: the rules for `main` align with the rules
that `lfreleng-actions` uses.

What `lfreleng-actions` uses, checked with the GitHub API on the
default branch of `lfreleng-actions/.github`:

- The branch cannot be deleted. Force pushes are blocked.
- Commits must be signed.
- A pull request is required. Merge method: `merge` only. One
  approval, from a named team, and not from the last person to push.
  Stale reviews are dismissed on push. Review threads must be
  resolved.
- The `DCO` check must pass. It comes from the DCO GitHub App.
- Copilot reviews every push.
- Six workflows must pass: `aislop`, `zizmor`,
  `semantic-pull-request`, `sha-pinned-actions`,
  `package-hardening-audit` and `autolabeler`. This was corrected on
  2026-12-04. The first check, on `lfreleng-actions/.github` itself,
  showed two. Its other repositories have six.
- The Go build, test, lint and audit checks are not required checks
  in its Go repositories.
- Nobody can bypass the rules.

Sources: `gh api repos/lfreleng-actions/.github/rules/branches/main`,
`gh api repos/lfreleng-actions/build-metadata-action/rules/branches/main`
and `gh api repos/lfreleng-actions/.github/rulesets/<id>`

What is set here, in the ruleset "Base Protections" (id 28692159):

- The branch cannot be deleted. Force pushes are blocked.
- Commits must be signed.
- A pull request is required. Merge method: `merge` only. Stale
  reviews are dismissed on push. Review threads must be resolved.
- Copilot reviews every push, and draft pull requests too. Checked on
  pull request #59: a review started by itself, with no request.
- Nine status checks must pass. Eight since 2026-12-05:
  `Semantic Pull Request / Semantic Pull Request`,
  `Check SHA pinned actions / Audit action pins`,
  `Check SHA pinned actions / Validate Workflow Inputs`,
  `Audit package manager hardening / Audit package manager hardening`,
  `Audit package manager hardening / Validate Workflow Inputs`,
  `Audit Workflows`, which is zizmor, `AI Slop Scan` and
  `Label PR / Label PR`, which is the autolabeler. A repository
  owned by a user account cannot use organisation rulesets, so these
  are required status checks from workflows in this repository.
  They cover all six workflows `lfreleng-actions` requires.
  The ninth, since 2026-12-07, is `Secret Scan`, this project's own
  scan for secrets, see decision 18. `lfreleng-actions` has no such
  check. The owner decided that it is required. Source for the list:
  `gh api repos/vvalderrv/inventory-agent/rules/branches/main`, read
  on 2026-12-07.
- Nobody can bypass the rules.

One difference, chosen by the owner: zero approvals are required, not
one. This repository has one maintainer, and "GitHub blocks
self-approval". A Copilot review does not count as an approval. Raise
the number to one when a second person joins:
[#58](https://github.com/vvalderrv/inventory-agent/issues/58).
Sources:
https://github.com/lfreleng-actions/.github/blob/main/AGENTS.md
section 10.4, and
https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/available-rules-for-rulesets

Not set yet:

- The `DCO` check. It needs the DCO GitHub App on this repository.
  Deferred by the owner on 2026-12-03:
  [#57](https://github.com/vvalderrv/inventory-agent/issues/57).
- Labels for pull requests from forks. The autolabeler runs on the
  `pull_request` trigger only, by the owner's decision on
  2026-12-05. `lfreleng-actions` also uses `pull_request_target`:
  [#77](https://github.com/vvalderrv/inventory-agent/issues/77).
  The index of all checks is on
  [#6](https://github.com/vvalderrv/inventory-agent/issues/6).
- The package hardening audit is required, but it reports and does
  not fail yet:
  [#65](https://github.com/vvalderrv/inventory-agent/issues/65).

Decided by the owner on 2026-12-04: match `lfreleng-actions`. The
"Build/Test" checks run on every pull request, and they are not
required checks.

Decided by the owner on 2026-12-06: the check "Linting" of decision
12 runs on every pull request, and it is not a required check for
now. `lfreleng-actions` does not require a linting check. The
ruleset of its repository `build-metadata-action` lists six
workflows, and linting is not one of them. Its pull request 236 has
no "Linting" check. Source:
`gh api repos/lfreleng-actions/build-metadata-action/rules/branches/main`
and the check runs of that pull request, read on 2026-12-06.

### 10. Security reports: GitHub private vulnerability reporting

Decided 2026-12-03. Tracked in
[#60](https://github.com/vvalderrv/inventory-agent/issues/60).

- People report a security problem through GitHub's private
  vulnerability reporting.
- It is turned on when the project is ready for consumers. Today only
  the owner works on the project.
- `SECURITY.md` is written at the same time. A file that points to a
  feature that is turned off would mislead people.

What was checked:

- The `SECURITY.md` of `lfreleng-actions/.github` names GitHub private
  vulnerability reporting as the preferred way to report.
  Source: https://github.com/lfreleng-actions/.github/blob/main/SECURITY.md
- Private vulnerability reporting is disabled on this repository
  today. Source: the GitHub API.

### 11. Go version: 1.27

Decided 2026-12-03. Tracked in
[#5](https://github.com/vvalderrv/inventory-agent/issues/5).

The project builds with Go 1.27, the newest supported release. It is
a new project with no old code, so it starts on the release with the
most support time left.

What was checked:

- Stable Go releases on 2026-12-03: go1.27.4 and go1.26.11.
  Source: https://go.dev/dl/?mode=json
- "Each major Go release is supported until there are two newer major
  releases." So Go 1.25 is no longer supported.
  Source: https://go.dev/doc/devel/release
- The `lfreleng-actions` Go actions read the Go version from `go.mod`
  by default. Its sample Go project uses Go 1.26.
  Sources: the `action.yaml` of `go-build-action`, and
  https://github.com/lfreleng-actions/test-go-project/blob/main/go.mod
- The golangci-lint changelog lists "go1.27 support".
  Source: https://github.com/golangci/golangci-lint/blob/main/CHANGELOG.md

Checked on 2026-12-04, in the first workflow runs: govulncheck v1.5.0
works with Go 1.27.4. gosec v2.27.1 and staticcheck v0.7.0, the
versions the reusable workflow installs, do not. Both checks run
inside golangci-lint v2.15.0, which does work. See
[#63](https://github.com/vvalderrv/inventory-agent/issues/63).

### 12. The hooks in CI: the linting workflow

Decided 2026-12-05, by the owner. Tracked in
[#71](https://github.com/vvalderrv/inventory-agent/issues/71). The
workflow is on `main` since 2026-12-06, from pull request
[#86](https://github.com/vvalderrv/inventory-agent/pull/86), merge
commit faeb3c5.

The pre-commit hooks run on GitHub for every pull request. The
workflow `.github/workflows/linting.yaml` calls the reusable linting
workflow of `lfreleng-actions/generic-workflows`, pinned to commit
7b57200, which is v0.8.2. That workflow runs the hooks with prek.

The choices:

1. The four Go hooks are left out: `go-fmt`, `go-mod-tidy`, `go-vet`
   and `golangci-lint`. The reusable workflow prepares Rust and
   Node.js only, not Go. "Build/Test" covers format, vet and lint.
   `go mod tidy` was not covered when this was decided. Since
   2026-12-07 the workflow of decision 14 covers it:
   [#83](https://github.com/vvalderrv/inventory-agent/issues/83).
2. `gitlint` was left out when this was decided. The reusable
   workflow runs a hook
   for commit messages only with the input `commit_range`, and the
   caller in `lfreleng-actions/.github` does not set it. gitlint in
   CI would also judge Dependabot's commits: the commit of pull
   request #80 has a subject of 61 characters, over the limit of 50.
   Since 2026-12-07 gitlint runs in this workflow, see decision 15:
   [#84](https://github.com/vvalderrv/inventory-agent/issues/84).
3. The workflow runs on pull requests only, as the caller in
   `lfreleng-actions/.github` does. Every change reaches `main`
   through a pull request.
4. The network mode was `audit` at first, the default: it records
   where the hooks connect and blocks nothing. `lfreleng-actions`
   keeps that default. Since 2026-12-07 the mode is `block`, from
   pull request #94, merge commit e20310d:
   [#85](https://github.com/vvalderrv/inventory-agent/issues/85).
   The hosts the hooks need were read from the record of a run and
   compared with the allow-list of the reusable workflow. Both jobs
   then passed in `block` mode, from empty caches:
   https://github.com/vvalderrv/inventory-agent/actions/runs/47864936023
   The standard: NIST SP 800-53 Rev. 5, control SC-7(5), "Deny
   network communications traffic by default and allow network
   communications traffic by exception", which "applies to inbound
   and outbound network communications traffic". Source:
   https://nvlpubs.nist.gov/nistpubs/SpecialPublications/NIST.SP.800-53r5.pdf
5. Two hooks get an argument in `.pre-commit-config.yaml`, so that
   they also work on a clean checkout: `check-added-large-files`
   with `--enforce-all`, and `check-merge-conflict` with
   `--assume-in-merge`.
6. `gitleaks` is left out of this workflow. It scans what is staged,
   and a clean checkout has nothing staged. It still runs before
   each commit on the contributor's machine. GitHub secret scanning
   and push protection are on. Since 2026-12-07 a workflow of its
   own scans for secrets in CI, see decision 18:
   [#87](https://github.com/vvalderrv/inventory-agent/issues/87).
7. `no-commit-to-branch` is left out of this workflow. In a pull
   request run Git is not on a named branch, so the hook always
   passes. The ruleset for `main` refuses a direct push.

The rule behind 6 and 7: a hook that cannot check anything in CI is
left out, so that a green check never stands for a check that did not
happen.

What was checked:

- How the reusable workflow selects hooks, which stages it reaches,
  which toolchains it prepares, its inputs and its network modes.
  Source: `docs/linting.md` in `lfreleng-actions/generic-workflows`
  at commit 7b57200.
- What the caller of `lfreleng-actions` sets. Source:
  `.github/workflows/linting.yaml` in `lfreleng-actions/.github`.
- That `golangci-lint run` with this repository's settings reports a
  badly formatted file. Source: a test with golangci-lint v2.15.0 on
  2026-12-05.
- Choices 5 to 7 came from the Copilot review of pull request #86.
  Each claim was checked against the code of the hook at the commit
  pinned in `.pre-commit-config.yaml`: the `gitleaks` hook
  definition, and `check_added_large_files.py`,
  `check_merge_conflict.py` and `no_commit_to_branch.py` of
  `pre-commit-hooks`.
- That the hooks really run in CI, and that a failing hook fails the
  check. Sources: the log of the job "Lint: lint-all" in pull
  request #86, and the test in draft pull request #88, which was
  closed without a merge:
  https://github.com/vvalderrv/inventory-agent/actions/runs/47563743767

Decided by the owner on 2026-12-06: the check "Linting" is not a
required check for now. The reasons and the source are in decision
9. The test branch of pull request #88 is deleted.

Not proven: each single hook with a bad file of its own. The local
hooks fix or refuse such a file, so it cannot be committed for a
test.

### 13. The OpenSSF Scorecard: results are published

Decided 2026-12-06, by the owner. Tracked in
[#69](https://github.com/vvalderrv/inventory-agent/issues/69). The
workflow is on `main` since 2026-12-06, from pull request
[#89](https://github.com/vvalderrv/inventory-agent/pull/89), merge
commit 63d8b9a.

The OpenSSF Scorecard grades the security practices of this
repository. The workflow `.github/workflows/openssf-scorecard.yaml`
calls the reusable Scorecard workflow of
`lfreleng-actions/security-workflows`, pinned to commit 7068945,
which is v0.11.0. It runs on every push to `main`, once a week, on a
manual run, and when the branch rules change.

The choice: the results are published. They go to the public
Scorecard API, and to the code scanning page of this repository.

Reasons:

- `lfreleng-actions` publishes too. Its caller sets no inputs, and
  the input `publish_results` defaults to `true`. Its repository
  `build-metadata-action` has a public score. Sources: the caller in
  that repository, the reusable workflow, and
  https://api.scorecard.dev/projects/github.com/lfreleng-actions/build-metadata-action
- A judgement, not a checked fact: Scorecard judges things that are
  already public in a public repository.

What was checked:

- The permissions the calling job must grant, and the rules the
  Scorecard API sets for the calling workflow. Sources: the example
  in `security-workflows`, and "Workflow Restrictions" in the README
  of `ossf/scorecard-action` at commit fa7117d.
- Keeping the results private would need two inputs off, because the
  results file is also attached to each run, where it is "available
  to anybody for five days". Source: "Uploading Artifacts" in the
  same README.
- The first run on `main` passed, step by step, and reported a score:
  5.6 of 10 for commit 63d8b9a. Sources:
  https://github.com/vvalderrv/inventory-agent/actions/runs/47679496825
  and
  https://api.scorecard.dev/projects/github.com/vvalderrv/inventory-agent

The low results are listed, each with the issue that tracks it, in
[#90](https://github.com/vvalderrv/inventory-agent/issues/90).

### 14. The Go module checks, and the audit finding `go.lockfile`

Decided 2026-12-07, by the owner. Tracked in
[#83](https://github.com/vvalderrv/inventory-agent/issues/83) and
[#65](https://github.com/vvalderrv/inventory-agent/issues/65). The
workflow is on `main` since 2026-12-07, from pull request
[#92](https://github.com/vvalderrv/inventory-agent/pull/92), merge
commit 70271bd.

Three choices:

1. This project has its own workflow, "Go Module Checks",
   `.github/workflows/go-module-checks.yaml`. On every pull request
   it runs `go mod tidy -diff`, then `go mod download`, then
   `go mod verify`.
2. No empty `go.sum` is added. The package hardening audit keeps its
   finding `go.lockfile` until the first dependency arrives. Until
   then the audit reports and does not fail (`audit_permit_fail`
   stays `true`).
3. The check "Go Module Checks" is not a required check for now.

Reasons and what was checked, for choice 1:

- The audit finding `go.ci` asks for the text `go mod verify` in a
  workflow file of this repository. Source:
  `skills/harden-packages/audit.py`, lines 427 to 435, in
  `jordanconway/package-manager-hardening` at commit e8e3fe3.
- The gap was real. Nothing in CI ran `go mod verify` or checked
  `go mod tidy`: neither text is in `build-test.yaml` of
  `lfreleng-actions/go-workflows` at 6197a51, or in the build, test
  and audit actions it calls.
- No action in the catalogue of `lfreleng-actions` does this. Its
  repository `version-extract-action` runs `go mod download` and
  `go mod verify` in a plain step.
- `go mod tidy -diff` changes no file and "exits with a non-zero
  code if the diff is not empty". `go mod verify` "does not download
  content for modules not in the cache, and it does not use go.sum
  files to verify module content", so the download runs before it.
  While it downloads, "the go command compares each hash with the
  corresponding line in the main module's go.sum file". Source:
  https://go.dev/ref/mod
- The check ran on pull request #92 and passed, and the audit then
  reported `go.ci` as pass. Sources:
  https://github.com/vvalderrv/inventory-agent/actions/runs/47845517029
  and the report of run 47841802803.

Reasons and what was checked, for choice 2:

- The owner asked whether an empty `go.sum` is the industry standard
  and best practice. It is allowed, and it is not the usual way.
- "go.sum may be empty or absent if the module has no dependencies".
  Source: https://go.dev/ref/mod , section "go.sum files".
- Of five well-known Go projects without dependencies, four have no
  `go.sum`: `google/uuid`, `BurntSushi/toml`, `gorilla/mux` and
  `go-chi/chi`. One has an empty one: `spf13/pflag`. Source: the
  GitHub API, read on 2026-12-07. A small sample.
- `lfreleng-actions` keeps `audit_permit_fail: true` for all its
  repositories. Source: `.github/workflows/package-hardening-audit.yaml`
  in `lfreleng-actions/.github`.

Reason for choice 3: required is what `lfreleng-actions` requires.
The other checks run on every pull request and show their result.
See decision 9. `lfreleng-actions` has no such check.

Not proven: a failing run on GitHub, and the download and verify
steps with a real dependency. The code has no dependency yet. The
failing cases were tested on a developer machine with Go 1.27.4.

### 15. Commit messages in CI, and the exception for Dependabot

Decided 2026-12-07, by the owner. Tracked in
[#84](https://github.com/vvalderrv/inventory-agent/issues/84). On
`main` since 2026-12-07, from pull request
[#93](https://github.com/vvalderrv/inventory-agent/pull/93), merge
commit 5ea5798.

Two choices:

1. gitlint runs in the workflow "Linting", once for each commit of a
   pull request. The workflow passes the commits of the pull request
   as the input `commit_range`.
2. For a commit whose author name is exactly `dependabot[bot]`,
   gitlint skips two rules: the title length (T1) and the body line
   length (B1). Every other rule stays: the type, the capital
   letters and the sign-off. The rule is in `.gitlint`.

Reasons and what was checked:

- With a range, the linting action runs the hooks for commit
  messages "once per commit in the range", and it gives gitlint the
  identity of each commit's author. Source: the README of
  `lfreleng-actions/standalone-linting-action` at commit 0a60cf5,
  "Commit messages".
- Dependabot writes its own messages. Its commit for pull request
  #80 has a subject of 61 characters, over the limit of 50. Without
  an exception every such pull request would fail the check.
- The rule is gitlint's own `ignore-by-author-name`. Its
  documentation gives Dependabot as the example, and gitlint's own
  repository uses it for Dependabot. Sources: `docs/configuration.md`
  and `.gitlint` in `jorisroovers/gitlint` at commit acc9d9d.
- The owner asked whether this is the industry standard and best
  practice. No written standard for commits by bots was found. The
  rule is in common use: GitHub code search finds 202 `.gitlint`
  files that use it for Dependabot, read on 2026-12-07. Five were
  read: `cloud-hypervisor/cloud-hypervisor`,
  `tektoncd/pipelines-as-code`,
  `nutanix-cloud-native/cluster-api-runtime-extensions-nutanix`,
  `canonical/fpgad` and `konflux-ci/konflux-test`. All five skip
  every rule for Dependabot. This project skips two.
- `lfreleng-actions` has no such rule, and it does not run gitlint in
  CI through the linting workflow.
- gitlint ran in CI on pull request #93: "Commit messages to check:
  1", then "gitlint ... Passed". Source:
  https://github.com/vvalderrv/inventory-agent/actions/runs/47858140466

Known weak spot: an author name can be set by anyone. A commit that
borrows the name `dependabot[bot]` escapes the two length rules, and
no other rule.

Not proven: a failing commit message on GitHub, and a real Dependabot
pull request with gitlint in CI. Both cases were tested on a
developer machine with gitlint 0.19.1, in hook mode.

Not changed: the check "Linting" stays not required. gitlint in CI
checks that each commit has a sign-off line. It does not check that
the line names the author, as the DCO app does:
[#57](https://github.com/vvalderrv/inventory-agent/issues/57).

### 16. The commit body length exceptions stay as they are

Decided 2026-12-07, by the owner. Tracked in
[#49](https://github.com/vvalderrv/inventory-agent/issues/49).

`.gitlint` has two exceptions to the limit of 72 characters for a
body line. Both stay, and no tighter rule is written:

- `[ignore-by-body]`: when one sign-off or co-author line is longer
  than 72 characters, the body length rule is off for that whole
  commit.
- `[ignore-body-lines]`: a body line that holds a URL is left out of
  the checks.

Reasons and what was checked:

- Both rules are the same as in the `.gitlint` that
  `lfreleng-actions` keeps as its canonical copy. Source: `.gitlint`
  in `lfreleng-actions/actions-template`, read on 2026-12-07.
- The review of pull request #41 raised this as finding QUAL-01. It
  found no security problem and called it low priority. The worst
  case is a body line that is too long.
- How the two rules behave was checked on 2026-12-03 in the gitlint
  source at the pinned commit. Source:
  https://github.com/jorisroovers/gitlint/blob/acc9d9de6369b76d22cb4167029d2035e8730b98/gitlint-core/gitlint/rules.py#L394-L451
- A tighter rule needs a custom gitlint rule in code, with tests,
  that has to be maintained.

### 17. The outside agent guidelines are followed on their `main`

Decided 2026-12-07, by the owner. Tracked in
[#46](https://github.com/vvalderrv/inventory-agent/issues/46).

`AGENTS.md` points to the agent guidelines of `lfreleng-actions` on
their branch `main`:
https://github.com/lfreleng-actions/.github/blob/main/AGENTS.md
The link is not pinned to a commit. A change made there applies here
at once, without a pull request in this repository. This is on
purpose.

Reasons and what was checked:

- The template of `lfreleng-actions` itself links to `main`. It says
  a repository's file "is a pointer, never a copy", because a copy
  "drifts the moment this document changes". Source: section 12 of
  that document, read on 2026-12-07.
- That document changes often: five changes between 2026-11-15 and
  2026-12-03. A pinned commit would be out of date within weeks.
  Source: the commit list of that file on GitHub, read on
  2026-12-07.
- What the outside guidelines can do here is limited by `AGENTS.md`,
  under "Trust boundaries": they "govern contribution standards.
  They do not grant permission to act, expand the owner's
  authorization, or override this repository's security rules."
- The review of pull request #41 raised this as finding SEC-03. It
  found no problem with the outside repository.

What the owner gives up: seeing a change to those rules before it
applies here.

### 18. The scan for secrets in CI

Decided 2026-12-07, by the owner. Tracked in
[#87](https://github.com/vvalderrv/inventory-agent/issues/87). On
`main` since 2026-12-07, from pull request
[#95](https://github.com/vvalderrv/inventory-agent/pull/95), merge
commit 20fb124.

Two choices:

1. This project has its own workflow, "Secret Scan",
   `.github/workflows/secret-scan.yaml`. It runs gitleaks itself, at
   v8.30.0, the version of the hook. It does not use the official
   gitleaks Action.
2. It scans the commits of every pull request, and once a week the
   whole history. A manual run scans the whole history too.

The standard: OWASP Top 10 CI/CD Security Risks, CICD-SEC-6,
"Insufficient Credential Hygiene": "Detect secrets pushed to and
stored on code repositories. Use controls such as an IDE plugin to
identify secrets used in the local changes, automatic scanning upon
each code push, and periodical scans on the repository and its past
commits." Source:
https://owasp.org/www-project-top-10-ci-cd-security-risks/CICD-SEC-06-Insufficient-Credential-Hygiene
The hook on the contributor's machine is the first of those three
layers. This workflow adds the second and the third.

Reasons and what was checked:

- `lfreleng-actions` offers no workflow and no action that scans for
  secrets. Sources: the workflow lists of its repositories
  `security-workflows` and `generic-workflows`, and its catalogue.
- gitleaks is under the MIT licence. The official Action,
  `gitleaks/gitleaks-action`, is not under an open source licence:
  its `LICENSE.txt` is an end-user licence agreement, and it needs a
  licence key for repositories owned by an organisation account.
  Sources: both repositories on GitHub.
- The Go module proxy serves gitleaks v8.30.0 with the hash of the
  commit pinned in `.pre-commit-config.yaml`, so `go install` builds
  the code the hook uses. Source:
  https://proxy.golang.org/github.com/zricethezav/gitleaks/v8/@v/v8.30.0.info

The job guards itself, because tests showed that gitleaks alone can
pass having checked nothing:

- It reports "no leaks found" for a range of commits that does not
  exist, and for an empty one. So the job checks the range with git.
- By default it does not look at what a merge commit changed, and it
  sees nothing of a file git takes for binary. So the scan passes
  `-m` and `--text`.
- It reads `.gitleaks.toml` and `.gitleaksignore` from the checkout,
  and it honours a `gitleaks:allow` comment. So on a pull request
  both files are taken from the base commit, and the comment is not
  honoured. An exception for a false alarm works only once it is
  merged to `main`.
- A self-test in every run builds a throwaway repository with made-up
  keys and fails unless gitleaks finds them.

Four points were found by the Copilot review of pull request #95, in
four rounds: the merge commits, the files git takes for binary, the
settings read from the checkout, and a false failure for a pull
request that only deletes files. Each was tested on a throwaway
repository before it was changed.

Proof: the run on the pull request,
https://github.com/vvalderrv/inventory-agent/actions/runs/47889642046
and a manual run on `main` that scanned the whole history, 45
commits, and found no secret:
https://github.com/vvalderrv/inventory-agent/actions/runs/47892864878

What this scan cannot do: it is made to catch a mistake. gitleaks
knows a fixed set of patterns, and its own rules skip some paths,
such as lock files. Someone who hides a secret on purpose can get
past any scanner of this kind.

Not proven: a real pull request that adds a secret. The hook on the
contributor's machine refuses to commit one. The self-test stands in
for it.

Decided by the owner on 2026-12-07: the check "Secret Scan" is a
required check on `main`. It was added to the ruleset the same day,
see decision 9.

## Work items

Every task is an issue:
https://github.com/vvalderrv/inventory-agent/issues

Repository setup:
[#4](https://github.com/vvalderrv/inventory-agent/issues/4),
[#5](https://github.com/vvalderrv/inventory-agent/issues/5),
[#6](https://github.com/vvalderrv/inventory-agent/issues/6),
[#7](https://github.com/vvalderrv/inventory-agent/issues/7),
[#36](https://github.com/vvalderrv/inventory-agent/issues/36),
[#37](https://github.com/vvalderrv/inventory-agent/issues/37),
[#39](https://github.com/vvalderrv/inventory-agent/issues/39),
[#40](https://github.com/vvalderrv/inventory-agent/issues/40),
[#56](https://github.com/vvalderrv/inventory-agent/issues/56),
[#57](https://github.com/vvalderrv/inventory-agent/issues/57),
[#63](https://github.com/vvalderrv/inventory-agent/issues/63)

Checks and workflows, from the index on issue 6:
[#65](https://github.com/vvalderrv/inventory-agent/issues/65),
[#66](https://github.com/vvalderrv/inventory-agent/issues/66),
[#67](https://github.com/vvalderrv/inventory-agent/issues/67),
[#68](https://github.com/vvalderrv/inventory-agent/issues/68),
[#69](https://github.com/vvalderrv/inventory-agent/issues/69),
[#70](https://github.com/vvalderrv/inventory-agent/issues/70),
[#71](https://github.com/vvalderrv/inventory-agent/issues/71),
[#72](https://github.com/vvalderrv/inventory-agent/issues/72),
[#73](https://github.com/vvalderrv/inventory-agent/issues/73),
[#74](https://github.com/vvalderrv/inventory-agent/issues/74)

Found during the work on issue 71, the linting workflow:
[#83](https://github.com/vvalderrv/inventory-agent/issues/83),
[#84](https://github.com/vvalderrv/inventory-agent/issues/84),
[#85](https://github.com/vvalderrv/inventory-agent/issues/85),
[#87](https://github.com/vvalderrv/inventory-agent/issues/87)

Found during the work on issue 69, the OpenSSF Scorecard:
[#90](https://github.com/vvalderrv/inventory-agent/issues/90)

Found during the work on issue 87, the scan for secrets:
[#96](https://github.com/vvalderrv/inventory-agent/issues/96)

From the review of pull request #41:
[#43](https://github.com/vvalderrv/inventory-agent/issues/43),
[#44](https://github.com/vvalderrv/inventory-agent/issues/44),
[#45](https://github.com/vvalderrv/inventory-agent/issues/45),
[#46](https://github.com/vvalderrv/inventory-agent/issues/46),
[#47](https://github.com/vvalderrv/inventory-agent/issues/47),
[#48](https://github.com/vvalderrv/inventory-agent/issues/48),
[#49](https://github.com/vvalderrv/inventory-agent/issues/49),
[#50](https://github.com/vvalderrv/inventory-agent/issues/50),
[#51](https://github.com/vvalderrv/inventory-agent/issues/51)

From the second review of pull request #41:
[#53](https://github.com/vvalderrv/inventory-agent/issues/53),
[#54](https://github.com/vvalderrv/inventory-agent/issues/54),
[#55](https://github.com/vvalderrv/inventory-agent/issues/55)

Design choices:
[#8](https://github.com/vvalderrv/inventory-agent/issues/8),
[#9](https://github.com/vvalderrv/inventory-agent/issues/9),
[#10](https://github.com/vvalderrv/inventory-agent/issues/10),
[#11](https://github.com/vvalderrv/inventory-agent/issues/11),
[#12](https://github.com/vvalderrv/inventory-agent/issues/12)

Agent:
[#13](https://github.com/vvalderrv/inventory-agent/issues/13),
[#14](https://github.com/vvalderrv/inventory-agent/issues/14),
[#15](https://github.com/vvalderrv/inventory-agent/issues/15),
[#16](https://github.com/vvalderrv/inventory-agent/issues/16),
[#17](https://github.com/vvalderrv/inventory-agent/issues/17),
[#18](https://github.com/vvalderrv/inventory-agent/issues/18),
[#19](https://github.com/vvalderrv/inventory-agent/issues/19),
[#20](https://github.com/vvalderrv/inventory-agent/issues/20)

Server:
[#21](https://github.com/vvalderrv/inventory-agent/issues/21),
[#22](https://github.com/vvalderrv/inventory-agent/issues/22),
[#23](https://github.com/vvalderrv/inventory-agent/issues/23),
[#24](https://github.com/vvalderrv/inventory-agent/issues/24),
[#25](https://github.com/vvalderrv/inventory-agent/issues/25),
[#26](https://github.com/vvalderrv/inventory-agent/issues/26)

Guide and whole-path test:
[#27](https://github.com/vvalderrv/inventory-agent/issues/27),
[#28](https://github.com/vvalderrv/inventory-agent/issues/28)

Future:
[#1](https://github.com/vvalderrv/inventory-agent/issues/1),
[#2](https://github.com/vvalderrv/inventory-agent/issues/2),
[#3](https://github.com/vvalderrv/inventory-agent/issues/3),
[#29](https://github.com/vvalderrv/inventory-agent/issues/29),
[#30](https://github.com/vvalderrv/inventory-agent/issues/30),
[#31](https://github.com/vvalderrv/inventory-agent/issues/31),
[#32](https://github.com/vvalderrv/inventory-agent/issues/32),
[#58](https://github.com/vvalderrv/inventory-agent/issues/58),
[#60](https://github.com/vvalderrv/inventory-agent/issues/60),
[#77](https://github.com/vvalderrv/inventory-agent/issues/77)
