# kstack

A small workflow stack for Claude Code and Antigravity, inspired by Lauren Tan's pstack.

- `brain`: the entry skill. Always-on rules point at it for work that is more than a small edit.
- `commit`: groups changes, writes messages in the project's style, asks what to do with them.
- `close`: updates handoff, log and decisions, checks the repo's status topic, humanizes the prose, then commits.
- `setup`: once per project. Permission rules (Claude Code), docs skeleton, and the `AGENTS.md` / `CLAUDE.md` pointer.
- `blindspots`: what an expert in the task would ask, what scope is missing, what they would notice first.
- `shape`: for a new project or a rough idea. Interviews you in rounds with a recommended answer for each question, settles scope and stack, writes a one-page `design.md` and builds nothing until you approve it. Inspired by superpowers' brainstorming and the grill-me skills.
- `cleanup`: a behavior-preserving pass over existing code. Folds implicit state into explicit state, gives every resource an owner, removes fallbacks nothing produces, fixes stale comments. It snapshots the app before and after and diffs the two, and fixes bugs it finds in separate commits.
- `verify-create`, `verify-maintain`: build a project's own verify skill that drives the real app in a browser (two widths, console and network errors, empty and error states, keyboard basics), with a feature map, and keep it honest. Needs a browser driver such as Playwright.
- `reviewer`: an agent that reviews one finished commit, only for a new feature or a shared signature change. It gives feedback with its reasoning plus any bug or excess it can reproduce, applies no fixes, and the builder works through the report.
- principles: honest, lean, prove-it, outward-actions, prose, delegate.

## Claude Code

```
/plugin marketplace add gmdkaio/kstack
/plugin install kstack@kstack
```

Then ask for `setup` in the project. It reads what is there first, asks before it writes, and never replaces a file you own.

## Antigravity

```
node scripts/install-agy.mjs
```

Installs `kstack` globally in `~/.gemini/config/plugins/kstack/` so its rules, skills and reviewer apply across every project. Turn it on or off from the Customizations page. Rerun the script after pulling changes.

If a repo uses both tools, keep the `## kstack` block in `AGENTS.md` and put `@AGENTS.md` in `CLAUDE.md` so you only maintain one file.

## Using it

- `brain` picks the shape of the task (new project, feature, bug, investigation) and follows its playbook. A project adds its own steps in `<docs>/playbooks/<shape>.md`, one line each: `after "<base step, quoted>": <what to do>`.
- Models per role live in `~/.claude/kstack-models.md` (`reviewer: opus @medium`) for Claude Code and `~/.gemini/config/kstack-models.md` (`reviewer: pro`) for Antigravity.
- `branches:` in the project instructions is `feature` (default: a new feature gets its own branch, everything else commits where you are) or `main` (never branch).
- To turn the always-on rules off: set `KSTACK_HOOK=off` in a Claude Code settings file, or disable `kstack` in Antigravity's Customizations page.

In Claude Code, `setup` adds permission rules that ask before `git commit`, `git push` and `gh pr`. They match the command text, so a variant such as `git -C . commit` is not caught. They are a guardrail, not a block. In Antigravity, command approvals are handled by Antigravity's own Settings and the outward-actions rule.

## Benchmark

Pilot evals on headless Claude Code (`claude-sonnet-5-5`, pre-registered metrics, blind diff judge, n = 2 chains per arm):

- **Cross-session context (24-file repo, 4 fresh sessions):** `kstack` passed 14/14 checks on both chains, kept `docs/handoff.md` updated in 8/8 sessions, and finished in fewer turns (43 and 51, vs 60 and 69 for plain Claude Code). Plain Claude Code missed deferred specs from earlier sessions (0/2).
- **Leaner code:** in blind review of the final diffs, `kstack` had the lowest code-excess scores across all arms (0 and 1, vs 3 and 4 for plain Claude Code and 3 and 3 for a bare handoff prompt).
- **Larger repos (148-file repo, 3 fresh sessions):** `kstack` updated `docs/handoff.md` in 6/6 sessions at the same total cost as plain Claude Code ($0.46 per chain). On a cold cross-module bugfix with no prior docs or memory, `handoff.md` cut cost by about 16% ($0.14 vs $0.16) and turns by about 34% (9.5 vs 14.5).

Because the handoff loop and core principles live directly in the always-on hook and rules, they run automatically in every session without needing to invoke skills manually.

## License

MIT.
