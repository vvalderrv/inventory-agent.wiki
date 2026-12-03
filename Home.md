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
- The owner's review of pull request #41 was checked:
  [#42](https://github.com/vvalderrv/inventory-agent/issues/42). All
  ten findings are valid. Nine have new issues, #43 to #51. One was
  already tracked in #5.
- The owner's second review of pull request #41 was checked:
  [#52](https://github.com/vvalderrv/inventory-agent/issues/52). All
  three findings are valid. They have new issues, #53 to #55.

In progress:

- [#4](https://github.com/vvalderrv/inventory-agent/issues/4),
  [#39](https://github.com/vvalderrv/inventory-agent/issues/39) and
  [#40](https://github.com/vvalderrv/inventory-agent/issues/40): set
  up the code repository. Pull request
  [#41](https://github.com/vvalderrv/inventory-agent/pull/41) is open.
  It adds the commit and hook settings, `AGENTS.md` and `llms.txt`.
  Both of the owner's reviews are answered in `AGENTS.md`, in the
  "Trust boundaries" section:
  [#43](https://github.com/vvalderrv/inventory-agent/issues/43),
  [#53](https://github.com/vvalderrv/inventory-agent/issues/53),
  [#54](https://github.com/vvalderrv/inventory-agent/issues/54) and
  [#55](https://github.com/vvalderrv/inventory-agent/issues/55). The
  hooks pass, the AI slop gate is clean, and the Copilot review of the
  head commit, a8a177a, is clean. The pull request waits for the owner
  to merge it.
  `SECURITY.md` is still to do.

Next, in the suggested order:

1. The owner merges pull request #41. That settles #39, #40, #43,
   #53, #54 and #55. After the merge, close those issues.
   Then #51, and the rest of #4.
2. Protect the branch `main`, #44, and add secret detection, #45.
3. The rest of the repository setup: #5, #6, #37, and the review
   follow-ups #46, #47, #48 and #49.
4. The design choices, #8 to #12. Each needs research and a recorded
   decision.
5. The agent work, #13 to #20, and the server work, #21 to #26.

## Waiting on the owner

- Check the wiki edit setting. See
  [#43](https://github.com/vvalderrv/inventory-agent/issues/43).
- Review and merge pull request
  [#41](https://github.com/vvalderrv/inventory-agent/pull/41).
- The rules for the branch `main`. See
  [#44](https://github.com/vvalderrv/inventory-agent/issues/44).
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
