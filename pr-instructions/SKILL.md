---
name: pr-instructions
description: Drafts a pull request title and description with reviewer validation steps, for the user to paste. Use when asked to write, update, or refresh PR text, a PR description, or PR test/validation instructions. Never posts to GitHub.
---

# PR Instructions

Draft the title and description for the current branch's pull request. Output
the text for the user to paste. Do not create, edit, or comment on the PR
unless the user explicitly asks in this conversation.

## Gather

1. Find the ticket key from the branch name or commits (for example `WRX-3064`).
2. Read the full change, not only the last commit:
   - `git fetch origin` then `git diff origin/<default-branch>...HEAD`. A local
     default branch can be stale and make the diff huge.
   - `git log origin/<default-branch>..HEAD --oneline`.
3. If a PR already exists, read its current text with `gh pr view --json title,body`
   and keep anything still true, including sections the user wrote by hand.
4. If the ticket is reachable, read it and its latest comments for decisions
   that changed the scope.
5. Check project notes and docs for environment URLs, seeded data, and logins
   that validation steps can point at.

## Title

`<TICKET>: <concise summary>`, for example `OPS-2591: Create proposal heading`.
Describe the outcome, not the mechanism. No trailing period.

## Body

```markdown
[<TICKET>](<ticket url>)

### Changes

- <one bullet per change a reviewer cares about>

### Validation

<where to log in and as whom>

- <step>
- <step, with the result to expect>
```

Rules for the body:

- Use one bullet per reviewer-relevant change. Say what changed and why.
  Keep trade-offs, product decisions, and follow-ups the diff can't explain.
- Omit the `Changes` heading if one or two sentences suffice.
- Call out anything risky on its own bullet: migrations (say if irreversible
  or if they delete data, and what was checked against real data), changed
  defaults, new background jobs, feature flags, and behavior that differs from
  what the ticket first asked for.
- Do not report formatting, linting, or unit test runs. CI covers them.
- Do not claim a check, test, or manual verification that was not done. If
  something was verified only in one environment, name that environment.
- End with the attribution line the session specifies for PR descriptions, if
  there is one.

## Validation steps

Write these for a reviewer who has not read the code.

- Start with the environment and the role to log in as.
- Point at existing seeded records instead of asking the reviewer to create
  data, when the project seeds its review environments.
- Give a click path, one action per bullet, and state the expected result.
- Cover the main fix, then one regression check for behavior that must not
  have changed.
- If a step cannot be reproduced by hand (a background job, a data migration,
  a race), say how it was verified instead of inventing a manual step.
- If full verification is long, link to where it is recorded and say reviewers
  are not expected to repeat it.

## Output

Give the title on its own line, then the body in one fenced `markdown` block
so it pastes cleanly. After the block, list in one or two lines anything the
user should confirm before posting, such as a guessed ticket URL or a
validation step that was not actually run.
