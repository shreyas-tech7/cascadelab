# RUNBOOK

cascadelab is a command line tool. It has no server, no database and no live URL.

## Start

1. Install Python 3.11 or newer and git. `uv` is optional and faster.
2. Run `./init.sh`. It makes `.venv`, installs the project, lints and runs every test offline.
3. Run `.venv/bin/cascadelab run` to replay every strategy into `results/`.
4. Run `.venv/bin/cascadelab readme` to rewrite the README tables, chart and docs.

## Stop

Nothing keeps running. Press Ctrl+C to stop a long `record` run. The next `record` run resumes.

## Deploy

There is nothing to deploy. A merge to `main` runs CI. A release is a git tag that the owner makes on GitHub.

## Roll back

1. Find the merge commit on `main`.
2. On GitHub, open the pull request and press Revert. Or run `git revert -m 1 <merge-sha>` on a new branch and open a pull request.
3. Wait for CI to pass, then merge.

## Check health

- `./init.sh` prints `init.sh: all checks passed`.
- `.venv/bin/cascadelab readme --check` exits 0, so the generated files match the results.
- `git diff --exit-code results/` after `cascadelab run` shows nothing, so replay is byte for byte.
- The CI badge on the README is green.

## Rotate a key (owner steps)

The keys are used only by record mode.

1. Make a new key in the Groq or OpenRouter dashboard.
2. Put it in your local `.env` as `GROQ_API_KEY` or `OPENROUTER_API_KEY`.
3. On GitHub, open Settings, then Secrets and variables, then Actions. Update the secret with the same name.
4. Delete the old key in the provider dashboard.

## Common errors

| Error | Cause | Fix |
| --- | --- | --- |
| `record --provider groq needs GROQ_API_KEY` | The key is not set | Set it in `.env` or the shell |
| `MissingFixture: no fixture for ...` | Replay asked for a call that was never recorded | Run `cascadelab record` for that fixture folder |
| `task files changed` | Someone edited `data/tasks/` or `taskgen.py` | Revert the edit, or run `cascadelab make-tasks` and log why in DECISIONS.md |
| `readme --check` fails in CI | Results changed but generated files did not | Run `cascadelab readme` and commit the result |
| HTTP 401 during `record` | The key is wrong or expired | Rotate the key as above |
