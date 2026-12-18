---
name: checklist
description: Generate or refresh a standalone interactive PLAN.html with saved checks and notes. Use for acceptance criteria, rollout or migration runbooks, QA plans, or tracking remaining work on a project, ticket, milestone, or pull request.
---

# Completion checklist

Produce a local plan. Doing the work or updating Linear or GitHub requires a separate request.

The user owns verification. Never mark a row verified on their behalf, call Reset on their plan, or write to their browser storage.

## Establish scope

Use `$ARGUMENTS` to identify the target. Examples:

- `/checklist WRX-2974`
- `/checklist remaining work on this branch`
- `/checklist refresh tmp/PLAN.html`

Without arguments, infer the target from the conversation and current work. Ask if several targets are equally plausible.

Read the supplied ticket, brief or plan and relevant project guidance. Check the branch diff, tests, docs and linked requirements. Report unavailable sources and proceed with what is known.

Use role names and safe sample data throughout. Omit private records and credentials. Name secret keys, never their values.

## Choose the file

Use the requested path when provided. Otherwise, look for a matching plan in `tmp/PLAN.html` or an existing root-level `PLAN.html`. For new plans, create the repository’s gitignored `tmp/` directory if needed and default to `tmp/PLAN.html`.

- **Matching plan:** Update it in place. Preserve custom content. Before a large rewrite, back it up to the scratchpad.
- **Different scope:** Choose an unused `tmp/PLAN-<scope>.html`. Leave unrelated files alone.

Before writing a project-specific plan into a repo, confirm the destination is gitignored or ask the user. For a new plan, copy [the template](assets/plan.html) and edit the copy.

## Define completion

**Context card.** Lead with Goal, Out of scope, and Done when. Link to confirmed sources. List prerequisites, dependencies, blockers and decisions.

**Decisions.** State unresolved requirements as choices, not assumptions: “Decide X first: option A because…, option B because…”.

**Groups.** Use workflow order for tickets and milestones, dependency order for projects and rollouts. Include only relevant stages: setup, read-only inventory, code, dry run, apply or release, proof, rollback and close-out.

**Rows.** Cover every acceptance criterion. Give each row one observable pass condition. Put steps, expected results, evidence to collect, or a verified command and its working directory in the detail.

**Follow-ups.** Keep optional work in the unnumbered optional section, outside the count.

## Build the HTML

Keep the file self-contained and usable offline. Escape inserted text as HTML. Replace every double-brace marker and remove unused header links, context lines, intros, details and empty optional sections.

- **Targets:** For multiple environments, services or separately ticketed phases, add an anchored `h2.part` per target. Link each from the header. Keep plain group numbers for the first part and use a distinct prefix for each later part (`D0`, `D1` for demo; `P0` for prod).
- **Groups:** Repeat `section` per group. Set `data-group` and, for plans with parts, `data-part` for counts, done styling and Markdown export.
- **Rows:** Repeat `li` per check. Include a checkbox with `data-id`, a visible `b.num` with `id="s<num>"`, a text span with optional `<small>` detail, and a `textarea` whose `data-note` matches the checkbox ID.

## Preserve progress

### Row IDs

Never derive IDs from order, dates or titles. Renumber freely, but keep the ID for the same pass condition. A new pass condition gets a new ID.

### Plan keys

Set storage attributes on `main`:

- **New plan:** Set `data-plan` to a stable slug combining the repository with the ticket key or project name. The key is `checklist:<data-plan>`.
- **Existing plan:** Never change a live key. Preserve a nonstandard key with `data-storage-key`.
- **Independent copy or version:** Give it a distinct `data-plan` and no `data-storage-key` override. Set `data-legacy-key` to the original key to seed progress while the new key is absent. The copy writes only to its own key.

### Stored data

The current shape is `{ "checks": { id: bool }, "notes": { id: text, "_general": text } }`. The loader also accepts `{ checked, notes: {…} }` and `{ checks, notes: "text" }`.

Tabs sharing storage sync through the `storage` event. Local file storage can vary by browser and file path. Moving a plan or switching to a different host or port may require transferring progress.

### Moving between origins

Tell the user to select **Copy progress** in the old tab and **Paste progress** in the new one. If the old page predates those buttons, give the user these console steps:

1. Old tab: `copy(localStorage.getItem('<KEY>'))`
2. New tab: `localStorage.setItem('<KEY>', JSON.stringify(<paste>)); location.reload()`

## Refresh as work lands

- Prepend a dated line to Status each session: what finished, what moved to which ticket, and what remains.
- Append `<em>Done YYYY-MM-DD: evidence.</em>` to the row text. Cite a commit, PR, command output summary or plan result. Leave the checkbox untouched.
- When a follow-up becomes a ticket, replace its text with the ticket key and link. Keep the row.

Open the HTML file directly in a browser. After edits, reload the existing tab to see the updated plan.

## Validate

Check for leftover `{{` markers, duplicate `data-id` values, missing row note fields and broken markup. Use `html.parser` or compare checkable rows with `data-id` counts.

When browser testing is available, use a disposable copy with isolated storage. Tick a row, type a note, reload and confirm both persisted and the counts are correct. Test Reset there.

## Report

Return the file path, total check count, changes and unresolved blockers or decisions. Mention once per plan that progress lives in localStorage for this browser profile and origin. It does not travel with the file.
