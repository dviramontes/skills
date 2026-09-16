---
name: checkpoint
description: Save a checkpoint of the current work — stage all changes, commit them, then run the tests. Use when the user says "checkpoint", "/checkpoint", "save progress", or wants to commit and verify in one step. Optional argument becomes the commit message.
---

# checkpoint

Stage all changes, commit, then run the tests. In that order — the commit is the
checkpoint; the test run tells you whether the checkpoint is green or red.

`$ARGUMENTS`, when present, is the commit message. When absent, write a short one
yourself from the staged diff.

## Steps

1. **Show what's about to be committed.** Run `git status --short` and
   `git diff --stat`. If there is nothing to commit, say so and stop — no empty
   checkpoints.

2. **Stage everything.** `git add -A`.

3. **Commit.**
   - If `$ARGUMENTS` is non-empty, use it verbatim as the commit message.
   - Otherwise read the staged diff (`git diff --cached`) and write a concise,
     specific one-line message in the imperative mood (e.g. `Add seq counter to
     Messaging.send`). Don't pad it with a body unless the change really needs one.
   - Commit with `git commit -m "<message>"`.

4. **Run the tests** — after the commit. Detect the mode from the files present
   (see AGENTS.md for the three modes):
   - **Single-file script (`*.exs`)** — this is the primary mode. For each `.exs`
     file that contains `ExUnit.start()`, run `elixir <file>`. That both loads the
     modules and runs the inline `ExUnit` block. (A leftover process from an earlier
     run can make results stale — if output looks off, flag it per AGENTS.md.)
   - **Full Phoenix / mix project** (a `mix.exs` is present) — run `mix test`.
   - **Livebook (`*.livemd`)** — there's no CLI test run; report that the checkpoint
     was committed but tests weren't run because this is notebook mode, and remind
     the user to evaluate the cells in Livebook.

5. **Report the result plainly.**
   - Green: state the commit short-hash + message and that tests passed.
   - Red: show the failing assertions. The commit is already made — the checkpoint
     just isn't green. Offer to help fix, then `git commit --amend` (or a follow-up
     checkpoint) once it's fixed. Don't silently paper over failures.

## Notes

- This commits to the current branch as-is; it does not push and does not open a PR.
- Order is deliberate: **stage → commit → test**. The user wants the checkpoint
  recorded first, then verified. Don't reorder to test-first.
