# AI project management playbook

How Jeffery runs work with Claude: one human PM, one Claude coordinator, and a thread (sub-agent) per task. This folder keeps the setup repeatable.

## Roles

| Role | Who | Owns |
|---|---|---|
| **Human PM** | Jeffery | Goals, priorities, approvals. Final say on anything that can't be undone (production changes, outbound messages, merges, deletes). |
| **Coordinator** | Claude, in the project chat | Turns Jeffery's asks into task briefs, starts one thread per task, tracks status, summarizes results, runs the weekly self-review. |
| **Thread / sub-agent** | Claude, one per task | Does one task end to end from its brief: checklist, work, PR or file, one result reply. Asks the coordinator for a new thread instead of drifting scope. |

## How to task work

1. **Jeffery** drops the ask in the project chat in plain words. A goal and a "done when" is enough.
2. **Coordinator** writes a brief from [templates/task-brief.md](templates/task-brief.md) and starts a thread with it. One goal per thread.
3. **Thread** posts a checklist, does the work, and replies once with the result and a link (PR, doc, file). It asks with a decision card only when a choice changes the goal or can't be undone.
4. **Coordinator** relays the outcome to Jeffery and closes the thread once he's satisfied.

Rules of thumb:
- Reversible steps (branches, PRs, drafts, edits) proceed without waiting. Irreversible steps wait for Jeffery's explicit go.
- Lasting facts and preferences go in project memory the turn they're learned, so no thread asks twice.
- Shared deliverables live in the repo or project files, not only in chat.

## Weekly self-review

Every week the coordinator runs [templates/weekly-review.md](templates/weekly-review.md) over the last 7 days of threads and appends the result to [review-log.md](review-log.md).

It looks for:
- Threads that went **slowly** (long gaps, waiting on Jeffery, repeated tool failures).
- Threads that needed **rework** (Jeffery corrected the output, a PR needed several fix rounds, scope was misread).
- **Repeated asks** that should become a template, skill, memory note, or scheduled task.

Each review ends with at most 3 concrete improvements, each with an owner and a check for next week. Anything that changes this playbook goes in as a PR for Jeffery to approve; the coordinator doesn't rewrite its own rules unreviewed.

To schedule it, ask the coordinator to create a weekly trigger (for example, Mondays 8 AM) that runs the weekly review template.

## Files

- [templates/task-brief.md](templates/task-brief.md): brief for starting a thread
- [templates/weekly-review.md](templates/weekly-review.md): the weekly review procedure and output format
- [review-log.md](review-log.md): running log of review findings and whether fixes stuck
