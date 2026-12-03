# inventory-agent

A lightweight agent that runs on each host and reports inventory to a
central server. Open source, Apache-2.0.

The first version tracks:

- whether a host is up or down
- the OS name and version
- TLS certificates and their details, such as the expiration date

## Start here

Starting a new chat, or new to the project? Read these in order.

1. `AGENTS.md` in the code repository. It holds the rules for AI
   agents. Until pull request
   [#41](https://github.com/vvalderrv/inventory-agent/pull/41) is
   merged, it is only on the branch `setup-repo-standards`.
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
  Eight decisions are recorded on the planning page.
- The working rules are set:
  [#33](https://github.com/vvalderrv/inventory-agent/issues/33).
- Every task found so far has an issue.
- The code repository has its first commit on `main`: the license,
  `REUSE.toml` and `README.md`.
- The repository was started again from a clean state on 2026-12-03:
  [#36](https://github.com/vvalderrv/inventory-agent/issues/36). The
  issues kept their numbers. This wiki was restored.

In progress:

- [#4](https://github.com/vvalderrv/inventory-agent/issues/4),
  [#39](https://github.com/vvalderrv/inventory-agent/issues/39) and
  [#40](https://github.com/vvalderrv/inventory-agent/issues/40): set
  up the code repository. Pull request
  [#41](https://github.com/vvalderrv/inventory-agent/pull/41) is open.
  It adds the commit and hook settings, `AGENTS.md` and `llms.txt`.
  Its checks pass and its Copilot review is clean. It waits for the
  owner to review and merge it. `SECURITY.md` is still to do.

Next, in the suggested order:

1. Finish #4, #39 and #40. Then #5, #6 and #37, the rest of the
   repository setup.
2. The design choices, #8 to #12. Each needs research and a recorded
   decision.
3. The agent work, #13 to #20, and the server work, #21 to #26.

## Waiting on the owner

- Review and merge pull request
  [#41](https://github.com/vvalderrv/inventory-agent/pull/41).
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
