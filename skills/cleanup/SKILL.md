---
name: cleanup
description: Behavior-preserving cleanup of existing code. Finds implicit state machines, resources with no owner, fallbacks with no producer, stale comments and dead branches, then proves the app still does the same thing. Use when the user asks for a cleanup, a lean pass, or to remove excess from code that already exists.
---

# cleanup

subtract from code that exists and prove nothing the user sees changed. `principle-lean` keeps excess out; this takes it out.

the policy:
- behavior stays the same. that is the bar every edit is held to.
- a bug found along the way is fixed in its own commit and reported as a fix, with what it did before and after.
- a fallback stays only while it has a **producer**: something real today that hands it the case it handles (a server, a data source, a caller). name the producer and how you checked it, or remove the fallback and let the case fail loudly.

## steps

1. **map.** read every source file in scope, not a sample. list the entry points, the shared state, and the scripts that write data the app reads. done when every file in scope has been opened.
2. **pick the baseline driver.** the project's own verify skill (from `verify-create`) if it has one. otherwise a throwaway **characterization snapshot** script in the session's temp folder, never in the repo:
   - a UI: drive the main flows and record the visible text of each panel per state, plus console errors and warnings, plus counts of anything expensive (contexts, sockets, listeners, network requests).
   - a CLI, library or API: record the outputs for a fixed set of inputs.
   - a data script: rerun it into a scratch folder against its real source, read-only, and keep its output for closed periods (days or months that can no longer change).
   done when the driver covers every flow the edits could touch.
3. **find the noise floor.** run the baseline twice on the untouched code and diff the two runs. anything that differs is noise (animations caught mid-way, the current time, random order). settle it (wait longer, freeze the clock, sort) until two baseline runs match exactly. done when baseline against baseline is empty.
4. **sweep.** go through every file in scope against [`catalog.md`](catalog.md). write each finding in a **ledger**: file:line, what it is, the plan (fold, remove, keep, fix), and the evidence, labelled measured, inferred or guess. a keep needs its producer named. done when every catalog section has been applied to every file.
5. **measure the claims.** for each finding that claims a cost (slow, leaks, redraws too much), measure it on the old code now, with the method in the catalog's perf section. a claim with no number stays in the ledger as a guess and is reported that way.
6. **edit.** work the ledger. one concern per commit (state, resources, fallbacks, comments, scripts, each bug fix), so each can be reverted alone. run the type checker or build after each concern.
7. **rerun and diff.** run the same driver on the new code and diff against the baseline. every difference is either a fix the ledger already names or a regression. a regression is fixed, then rerun. rerun the measurements from step 5 and report old and new. done when the diff holds only named fixes.
8. **report.** the ledger, collapsed: what was folded, removed, kept (with producer) and fixed, the before and after numbers, and what was not checked and why. non-obvious keeps and removals go to the docs' `decisoes/` when the project has a `docs:` line.

rules:
- old against new runs from a committed baseline or a `git worktree`, not `git stash` over uncommitted work.
- anything outside the machine (a production database, a client's system, a live host) is read-only, writes go to a scratch folder, and the user confirms before the first call (`principle-outward-actions`).
- evidence and scripts live in temp. the repo gets only the cleanup.
- comment rules come from `principle-lean` and the project's instructions.
