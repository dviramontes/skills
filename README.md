# Agent Skills

A small collection of reusable skills for coding agents.

## Skills

| Skill | Purpose |
| --- | --- |
| `announce-changes` | Draft a team-facing product change announcement. |
| `apply-feedback` | Apply GitHub pull-request review feedback locally. |
| `cavecrew` | Decide when to delegate work to compact subagents. |
| `checklist` | Generate or refresh an interactive HTML checklist with saved progress and notes. |
| `checkpoint` | Stage and commit work, then run tests. |
| `commit-and-push` | Run project checks, commit, and push. |
| `compress` | Shorten memory files while preserving code and structure. |
| `contribute` | Verify changes, commit, push, and open a pull request. |
| `decomplect` | Untangle prose that mixes multiple concerns. |
| `explain-diff` | Create an interactive HTML explanation of a code change. |
| `find-skills` | Find and recommend skills from the skills ecosystem. |
| `grill-me` | Stress-test a plan through focused questions. |
| `handoff` | Produce a compact handoff for another agent. |
| `knowledge-base` | Explore a codebase with Greptile's knowledge base. |
| `plannotator-annotate` | Annotate files, URLs, or folders with Plannotator. |
| `plannotator-last` | Annotate the latest assistant response. |
| `plannotator-review` | Review a worktree or pull request with Plannotator. |
| `pr-instructions` | Draft a pull request title, description, and validation steps. |
| `preflight-review` | Review a branch or pull request across correctness, database safety, tests, and manual validation. |
| `self-heal-dependency-upgrade` | Diagnose and verify fixes for failing dependency upgrades. |

## Installation

Copy or symlink the skill directories you want into your agent's skills directory. For example:

```bash
ln -s "$PWD/checkpoint" ~/.agents/skills/checkpoint
```

Each directory contains a `SKILL.md` with its triggers and workflow. Some skills require their named CLI or service, such as GitHub CLI, Plannotator, or Claude.
