# Weekly self-review

Run by the coordinator once a week. Takes one pass; keep the output short.

## Steps

1. **List** every thread active in the last 7 days with its state (done, blocked, failed, open).
2. **Read last week's entry** in `../review-log.md` and check whether each improvement stuck.
3. **Flag** each thread that hit any of these:
   - **Slow:** more than a day from start to result, or waited on Jeffery for something Claude could have decided.
   - **Rework:** Jeffery corrected the output, a PR needed 2+ fix rounds, or the brief was misread.
   - **Repeat:** the same kind of ask came up 2+ times.
   - **Friction:** a tool, connector, or permission failure that blocked progress.
4. **Find the cause** for each flag in one line (unclear brief, missing memory, missing tool, wrong default, etc.).
5. **Propose at most 3 improvements.** Each must be concrete: a template edit, a memory note, a new skill, a scheduled task, or a connector to fix. Vague ones ("be more careful") don't count.
6. **Append** the entry below to `../review-log.md` and post a 3-line summary to Jeffery. Changes to this playbook go in as a PR.

## Entry format

```
## Week of YYYY-MM-DD

Threads: N total, N done, N open, N blocked/failed

Last week's improvements:
- <improvement>: stuck / didn't stick / not tested yet

Flags:
- <thread title> (slow | rework | repeat | friction): <one-line cause>

Improvements:
1. <change>. Owner: coordinator | Jeffery. Check next week: <how we'll know it worked>
```
