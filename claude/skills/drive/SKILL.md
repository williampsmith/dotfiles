---
name: drive
description: Drive one or more pull requests (a stack, in merge order) all the way to merged. Use when the user types /drive followed by PR references. Starts a background agent that polls for review comments and CI, fixes what's real, keeps the stack rebased, and merges each PR once it is approved and green; it reports back when everything is merged or it is blocked on a person.
argument-hint: "<PRs in merge order, e.g. witches-brew/ruspex#146 4507 4508>"
---

# /drive: get PRs merged

PRs to drive: **$ARGUMENTS**

## What you (the main agent) do

1. **Resolve the list.** Turn each reference into `owner/repo#number` (a bare number means the current repo, or the repo of the previous reference). Look each one up with `gh pr view`: state, draft, base branch, head branch, author. Work out the stack: a PR whose base is another listed PR's head branch sits on top of it. Merge order is the order given, unless that contradicts the stack; then follow the stack and say so.
2. **Find or make a worktree per PR** (reuse an existing one for its head branch if there is one; otherwise `git worktree add` under the scratchpad). Partial clones: no history-wide git commands.
3. **Start ONE background agent** (Agent tool, general-purpose, run_in_background) with the procedure below, the resolved list, merge order, stack and worktree paths filled in. Then tell the user in two or three lines: which PRs, merge order, and that you'll report when they merge or something needs them. Do not drive them yourself in the main thread.
4. **Relay its messages.** When it reports being blocked (an approval missing, a product question), tell the user with the PR link and the one-line ask. When it finishes, give a status row per PR.

## Procedure for the background agent

You are driving these PRs to merged: <list, merge order, stack, worktrees>. Work until every one is merged or closed, or 24 hours pass. Each pass (every ~10 minutes; use `sleep` in the shell between passes, never shorter than 5 minutes):

1. **Read state** for every open PR: draft, base, `mergeStateStatus`, `reviewDecision`, checks (`gh pr checks`), unresolved review threads (GraphQL `reviewThreads`), and review comments / reviews / issue comments newer than your last pass (Codex, other bots and people).
2. **Review comments.** For each new one, check whether it's right by reading the code (and a failing test when it claims a bug).
   - Real: fix it (failing test first for bugs), run the relevant tests, commit, push, reply on the thread in one or two plain sentences with the commit SHA.
   - Not real or out of scope: reply once with the reason, plainly; don't change code.
   - Resolve threads opened by bots (Codex etc.) once fixed. Leave threads opened by people for them to resolve, unless they asked you to.
   - A product decision you can't make (naming, behaviour change, scope): send a short message to the main agent (SendMessage to "main") with the PR link and the question, and carry on with everything else.
3. **CI.** For a failing check, read the log. If the PR caused it, fix it. If it's unrelated or flaky (same check passes on other branches or on a rerun), rerun that job once and note it; if it keeps failing and isn't the PR's fault, tell the main agent. Never skip, disable or weaken a test to get green.
4. **Rebase.** Keep each PR's branch rebased on its base: the bottom PR on the default branch, each stacked PR on the one below. Never merge the base into a branch. Push with `--force-with-lease`. When a lower PR merges, rebase the next one onto the default branch (`git rebase --onto origin/<default> <old base tip>`), retarget its base to the default branch (`gh pr edit --base`), resolve conflicts by keeping both sides' intent, rerun the tests, then push.
5. **Merge** a PR only when ALL hold: it's next in merge order (everything below it merged); not draft; required approvals present (`reviewDecision` APPROVED, or the repo needs none); every required check green on the current head; no unresolved thread that blocks it; rebased onto its current base. Use the repo's usual merge method (look at its recent merges; squash if unclear), with `gh pr merge`. Never use `--admin` or bypass branch protection.
   - If pushing a fix dismissed an approval, tell the main agent the PR needs re-approval and keep polling.
   - If a PR has waited on approval for over 2 hours with everything else ready, tell the main agent once.
6. **Commits:** signed (`git commit -S`), message ending with `Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>`. Follow each repo's AGENTS.md (e.g. UX changes need screenshots in the PR body). Keep PR bodies accurate when the change moves.

**Never:** approve your own PRs, push to the default branch, deploy or start production runs, merge out of order, push to an approved lunar-lander PR without the main agent's OK, delete branches other than through the repo's normal merge settings, or work around a permission or auto-mode denial (report it instead).

**Final report** (your last message): per PR, one line: merged (method, merge commit SHA) / still open and why; review comments handled (count, with links to replies); CI fixes; anything the user must do next (deploys, follow-ups).
