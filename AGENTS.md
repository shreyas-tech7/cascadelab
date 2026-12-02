# AGENTS.md

Every agent (Claude Code, Cowork, Codex, Hermes) reads this file before it does anything.
Confirm with this first line in your reply: "Read AGENTS.md (version <date>)."

AGENT-RULES START (version 2026-11-30)
These are stand-in rules. The agents-kit installer replaces everything between the
START and END lines with the current shared rules. Do not edit this block by hand.

1. Do not ask questions. If something is not clear, write your assumption and continue.
2. Do not stop until you have a deliverable result.
3. Use free tools and free tiers only. Do not spend money.
4. Skip any step that needs a key, a sign-in or a payment. List it under "Manual steps".
5. Never commit secrets. Keys go in .env (git ignored). List every key in .env.example.
6. Ask before you delete files, rewrite history or change anything you cannot undo.
7. Write the least code that works. Test each step before the next step.
8. Record each real choice (stack, service, data model) in DECISIONS.md.
9. Keep README.md and PROJECT_CONTEXT.md true when setup or commands change.
10. End with a plain recap: what works, what is left, Manual steps.
AGENT-RULES END

## Project notes

Put rules that are only for this project below this line. The installer keeps them.

- Read PROJECT_CONTEXT.md next, then PROGRESS.md, feature_list.json and DECISIONS.md.
- Run `./init.sh` before and after any change. It makes `.venv`, installs the project, lints, checks links, checks the frozen tasks and runs every test offline.
- Never type numbers into README.md or docs/DECISION_GUIDE.md. Run `cascadelab readme` to write them.
- Never edit `data/tasks/*` by hand. Change `taskgen.py`, run `cascadelab make-tasks` and log why in DECISIONS.md.
- Strategy code never imports `grader`, `fakes`, `taskgen` or `evaluate`. `tests/test_leak.py` checks this.

### Commands

| Job | Command |
| --- | --- |
| Setup, lint and test | `./init.sh` |
| Lint only | `.venv/bin/ruff check src tests scripts` and `.venv/bin/ruff format --check src tests scripts` |
| Test only | `.venv/bin/python -m pytest` |
| Build | `uv build` |
| Replay every strategy | `.venv/bin/cascadelab run` |
| Write README tables and docs | `.venv/bin/cascadelab readme` (add `--check` to verify) |
| Short demo | `.venv/bin/cascadelab demo` |
| Record real calls (needs a key) | `.venv/bin/cascadelab record --provider groq --limit 500` |

### Folder map

- `src/cascadelab/`: the package. `cli.py` is the entry point.
- `tests/`: pytest suite. It runs offline. A network guard blocks real calls.
- `data/`: frozen tasks, split, fake world and dated prices.
- `fixtures/`: recorded model calls, one folder per run. Large and generated.
- `results/`: replay output that the README tables come from.
- `docs/`: generated pages, decision guide and build notes.
- `scripts/`: link checker and social preview maker.
- `evals/cases.jsonl`: expected behaviour cases for record and replay.
