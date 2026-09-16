---
name: decomplect
description: Untangle prose that braids several concerns into one passage — code comments, docstrings, module docs, runbooks, PR descriptions, commit bodies. Each passage ends up carrying one idea, stated in one place.
when_to_use: The user invokes /decomplect, or asks to decomplect, untangle, or separate the concerns in comments, docs, or other writing. Also worth reaching for after writing a batch of comments in one sitting, when the same fact tends to get restated at several altitudes.
---

# decomplect

Rich Hickey coined *complect* (from the Latin for "braided together") in
[Simple Made Easy](https://www.infoq.com/presentations/Simple-Made-Easy/) for
things interleaved into a single strand that cannot be reasoned about
separately. *Decomplecting* pulls the strands apart. The talk is about software,
but prose complects just as readily — and a braided comment is harder to
maintain than braided code, because nothing fails when it goes stale.

This skill applies the idea to writing: comments, docstrings, module docs,
runbooks, PR descriptions, commit bodies, design notes. **It does not
restructure code.** If untangling the prose reveals that the code itself is
complected, say so and stop — that is a separate decision for the author.

## What to read

With no target named, read the prose in the working-tree changes against
`HEAD`. Take a named file, directory, diff, or branch when given one. Outside a
git repository, ask which files to read rather than guessing. Never sweep a
whole repository unasked.

## What a complected passage looks like

One paragraph or comment block doing several jobs at once:

- **Mechanism + policy** — how a thing works, tangled with what we chose to do
  about it
- **Fact + consequence + instruction** — what is true, what follows, and what
  the reader should therefore do, in one breath
- **Two altitudes** — a caller-visible contract and an implementation detail,
  sharing a sentence
- **Restatement** — the same fact told in the module doc, again in a function
  comment, again in the runbook, each phrased slightly differently
- **Foreign vocabulary** — a generic module's comment reaching for a specific
  caller's terminology, so the abstraction leaks upward into the prose

The last two are the expensive ones. Restatement means a change has to be found
in three places. Foreign vocabulary quietly documents a coupling that the code
does not actually have.

## Method

1. **Inventory the strands.** Read the passage and list, literally, the
   separate claims it makes. Three clauses joined by "so" and "at the cost of"
   are usually three strands.

2. **Give each strand its home.** A strand belongs where a reader hits the
   question it answers:

   | Strand | Home |
   | --- | --- |
   | What a caller can rely on | Module doc / docstring |
   | Why this approach over the obvious one | Comment at the decision site |
   | An external constraint forcing the shape | Comment at the point of contact |
   | What a value or constant is for | Comment on its definition |
   | What a human operator must do | Runbook, not the code |

3. **Write each strand once.** When two homes both want a fact, the more
   specific one keeps it and the other refers to it or drops it. Duplication is
   the failure mode this skill exists to remove — do not resolve a tie by
   keeping both.

   A move only counts if the strand lands where a reader asks that question.
   Otherwise the passage is shorter and the reader is worse off — that is
   relocation, not decomplecting. Leave it alone.

4. **Strip the vocabulary that does not belong.** In shared or generic code,
   describe the shape of the thing, not the one caller you had in mind.

5. **Cut what the code already says.** A comment restating the line beneath it
   was never a strand.

## Example

Braided — one comment carrying an API constraint, a design decision, a risk,
and a mitigation:

```elixir
# Google only answers a city search with an incorporated locality, so a
# destination named for a region - the Outer Banks, the Smoky Mountains -
# matches nothing however it is spelled. Searching again without the locality
# filter finds those, at the cost of also matching a hotel or a park for a
# row whose city column holds something that is not a place name at all, so
# the row says which search answered it.
defp widen_search(query, opts) do
```

Decomplected — three strands, three homes, each stated once:

```elixir
@moduledoc """
A city search that matches nothing is retried as a place search, so a
destination named for a region rather than a town still resolves. Rows
resolved that way are annotated rather than left to pass unremarked.
"""

# A place search matches a hotel or a park too, so a `city` column holding
# something that is not a place name resolves to the wrong thing rather than
# failing. The row says so instead of reading like any other match.
@widened_note "Matched as a place rather than a city - confirm it names the destination"

# A city search only matches an incorporated locality, so a region - the
# Outer Banks, the Smoky Mountains - matches nothing however it is spelled.
defp widen_search(query, opts) do
```

The policy is now readable without opening the function. The risk sits on the
constant that exists to flag it. The constraint sits where the API is called.

## Scope

Change comments and prose only. Leave code, identifiers, and behavior alone —
if a rename would help, propose it rather than doing it. Match the surrounding
comment density and voice; decomplecting is not licence to write more. Fewer
total words is the normal outcome, but not the goal — one idea per place is.

Afterwards, compile and run the tests. Docstrings carry doctests, and a
moved-or-reworded line can break them.
