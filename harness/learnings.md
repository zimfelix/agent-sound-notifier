# Learnings

This header explains the workflow and is the same in every project; `tools/update.py` in the v6 repo keeps it current. Project entries go below the marker further down. In a shared repository (several projects in one repo, e.g. `~/Code/websites`) this file is the repository root's `learnings.md` for all of them, each entry names its **Project**, and each project's `harness/learnings.md` only points here.

## How we work

This file is for places where the **harness** (core or a skill) did not work as intended, and for open questions about it to Felix. Ordinary project bugs do not belong here.

```text
Problem while working
 ├─ cause in project code ───────▶ just fix it, no entry
 ├─ cause in a skill ────────────▶ keep working locally: deviation as a project rule below the line in AGENTS.md
 │                                 + entry here. Small, unambiguous skill bug: fix it directly in the v6 repo
 └─ cause in the core (workflow) ▶ never change it in the project, only an entry here
```

| | Where |
|---|---|
| **Stays local** | project rules below the line in `AGENTS.md`, `harness/PROJECT.md`, specs, code |
| **Comes here** | proposals for core or skills, conflicts between skills, questions to Felix |
| **Gets adopted** | in the review in the `agentic-harness-v6` repo, roughly weekly or from three open entries: `python3 tools/learnings.py` shows the open entries of all projects. Adoption follows "Reviewing and adopting learnings" in the v6 repo's `AGENTS.md`: classify, draft briefly, review loop (makes sense, no repetition, precise, correctly placed, stays focused, checkable), only then adopt |

Status: `open` → `adopted (v6 <commit>)` · `kept local` · `rejected` · `superseded (<newer entry or commit>)`. After the review the agent deletes finished entries in the project and removes project rules that v6 now covers; the history lives in the v6 commit. Only what has proven itself in at least two projects goes into the core.

**For the agent in the project:** At the start of a task, briefly check the open entries and mention an entry that touches the task. New entries in the format below, newest first; no secrets, no conversation logs, no claims of confirmed rules. **In the v6 repo:** run `python3 tools/learnings.py` before harness work and review new entries with Felix.

## Format

```markdown
## YYYY-MM-DD · Short title · open
- **Project:** <folder> (only in a shared repository's root file)
- **Target:** core | skill:<name> | project
- **For Felix:** yes/no; if yes, which decision he has to make
- **Observed:** what happened and what was expected
- **Solved locally:** how work continued (project rule, commit) or "not solved"
- **Proposal for v6:** concrete change and affected file
- **Evidence:** file, commit or test
```

<!-- learnings:entries · Einträge unter dieser Zeile, neueste oben -->
