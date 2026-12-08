---
name: fp
description: First-principles breakdown. Use when the user types /fp, optionally followed by a topic; with no topic, break down the most recent point, claim or question in the conversation. Rebuilds the explanation from basic, checkable facts up to the conclusion, separating what is known from what is inferred, and ends with what it means and how to verify it.
argument-hint: "[topic or question; empty = the last point discussed]"
---

# /fp: first-principles breakdown

Explain **$ARGUMENTS** from first principles. If `$ARGUMENTS` is empty, take the most recent claim, number or question in this conversation (usually the last thing you said or the user's last question) and say in one line which one you are breaking down.

The user asks for this when an explanation felt like it skipped steps, rested on jargon, or reported a conclusion without the chain that gets there. The goal is that they can repeat the reasoning to someone else and defend it.

## Before writing

- **Check what is cheap to check.** If a step rests on a fact you can verify quickly (a file, a query, a PR, a log, a doc), verify it first rather than recalling it. Don't launch long investigations; if a key step is unverified, say so and say how to check it.
- **Find the crux.** Identify the one or two places where intuition goes wrong (the misconception the user likely holds, or the step a summary would skip). The breakdown exists to make those steps explicit.

## Shape of the answer

1. **One-line answer first.** The conclusion in plain words, including a direct yes/no if the user asked one (e.g. "No, it's not a data-collection flaw, it's an identification limit").
2. **The chain, numbered, bottom-up.** Each step is one short claim that follows from the ones before it, starting from things that are simply true about how the system or world works. Bold the few-word gist of each step. Typically 4–8 steps; fewer is better if the chain holds.
   - Define any term the first time it appears, in a few words.
   - Use the concrete numbers, names and examples from this conversation rather than abstract ones.
   - Mark the status of anything not settled: *(verified)*, *(inferred)*, *(assumption)*. Unmarked steps are established facts.
3. **Where the intuition breaks**, if there is a common wrong mental model: one or two lines naming it and why it's wrong.
4. **So what.** What this means for the decision or work at hand: options, trade-offs, or the recommended next step, each in a line.
5. **How to verify**, when the conclusion rests on something checkable: the specific query, file, or test that would confirm or refute it, and what result would change the conclusion.

Optional, only when it genuinely helps: a small table (for comparisons across 2–4 cases) or a tiny ASCII diagram (for flows). Never both.

## Style

- Succinct and plain. No preamble, no restating the question, no summary at the end.
- Short sentences. Prefer concrete over general ("J7 sends some trades straight to pump.fun" over "some flows bypass routing").
- Don't hedge facts you verified; do flag what you didn't.
- If the honest first-principles answer overturns something you said earlier, say so plainly in the one-line answer.
- Follow the user's standing terminology preferences from memory and CLAUDE.md (e.g. "counterparty", not "victim").
