# SCOPE

cascadelab calls language models only in record mode. Replay, tests and reports never use the network.

## What it may do

- Send benchmark task prompts to Groq or OpenRouter chat endpoints in `cascadelab record`.
- Write the answers to `fixtures/<name>/*.jsonl` and resume from them.
- Run model-written Python code in a subprocess with a timeout, CPU, memory and process limits, inside a temp folder.
- Write `results/`, the README tables and the files under `docs/`.

## What it must never do

- Send, post, pay or delete anything outside the repo folder.
- Read or send any file other than the task prompts to a provider.
- Print or store an API key. Keys stay in the environment.
- Call a provider from tests or from CI on push. A network guard blocks real calls in tests.
- Let strategy code read hidden answers. `tests/test_leak.py` checks this.

## Steps that need a human yes

- Running the Record workflow on GitHub. It spends free-tier limits.
- Adding or rotating a provider key.
- Editing `data/tasks/` or the frozen hashes in `data/FROZEN.json`.
- Running model code from a provider you do not trust. The subprocess limits are not a full sandbox.
