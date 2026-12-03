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

Last updated: 2026-12-03.

Done:

- Planning is finished:
  [#34](https://github.com/vvalderrv/inventory-agent/issues/34).
  Nine decisions are recorded on the planning page.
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
  goes through a pull request.

In progress:

- [#45](https://github.com/vvalderrv/inventory-agent/issues/45): add
  secret detection. Pull request
  [#59](https://github.com/vvalderrv/inventory-agent/pull/59) is open.
  It adds the `gitleaks` and `detect-private-key` hooks. The hooks
  pass, the AI slop gate is clean, and the Copilot review of the head
  commit, de02a25, is clean. That review started by itself, so the
  Copilot rule on `main` works. The pull request waits for the owner
  to merge it.

- [#4](https://github.com/vvalderrv/inventory-agent/issues/4): set up
  the code repository. One part is left: `SECURITY.md`. It waits on
  the owner's choice of a contact.

Next, in the suggested order:

1. The owner merges pull request #59. Then finish #45: the owner
   decides on secret scanning for non-provider patterns. Then #51,
   and the rest of #4.
2. The rules for `main` that are not set yet: the scans, with #6 and
   #37, and the `DCO` check, #57, which is deferred.
3. The rest of the repository setup: #5, #6, #37, and the review
   follow-ups #46, #47, #48 and #49.
4. The design choices, #8 to #12. Each needs research and a recorded
   decision.
5. The agent work, #13 to #20, and the server work, #21 to #26.

## Waiting on the owner

- Review and merge pull request
  [#59](https://github.com/vvalderrv/inventory-agent/pull/59).
- Whether to enable secret scanning for non-provider patterns on
  GitHub. See
  [#45](https://github.com/vvalderrv/inventory-agent/issues/45).

- Check the wiki edit setting. See
  [#56](https://github.com/vvalderrv/inventory-agent/issues/56).
- When to install the DCO GitHub App. The owner said on 2026-12-03
  that it is not needed yet. See
  [#57](https://github.com/vvalderrv/inventory-agent/issues/57).
- Whether to pin the outside agent guidelines. See
  [#46](https://github.com/vvalderrv/inventory-agent/issues/46).
- Which contact to list in `SECURITY.md`. See
  [#4](https://github.com/vvalderrv/inventory-agent/issues/4).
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
