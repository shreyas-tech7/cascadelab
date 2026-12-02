# DECISIONS

Newest numbered entry on top, right after the --- line. Older dated notes follow the entries.

---

## D-001: December 2026 cleanup
- Date: 2026-12-02
- Status: Accepted
- Decision: December 2026 cleanup: standard files, CI checks, fixes listed in PR.
- Why: Every project gets the same agent rules, runbook, env names and safety checks, so any agent can pick it up.
- Options we skipped: A path allowlist for fixtures/ in gitleaks, because it would hide a real token pasted into a fixture. The gitleaks-action, because a pinned binary needs no token.
- Undo cost: low. Revert the merge commit.

## Older dated notes

- 2026-11-23 Name: `cascadelab`. PyPI `https://pypi.org/pypi/cascadelab/json` answered 404 and npm `https://registry.npmjs.org/cascadelab` answered 404 on 2026-11-23. The repo already has this name.
- 2026-11-23 Branch: the session may push only `claude/project-thread-z94q4h`, so I built there instead of `claude/build-cascadelab` (brief rule 11).
- 2026-11-23 Models: no key and the provider hosts answer 403, so every result comes from a fake model pair (`fake-cheap`, `fake-strong`). Options weighed: wait for a key (nobody can add one), use a local model (too big for the 2 GB rule), or fakes. Fakes keep every pipeline step real and honest about being simulated.
- 2026-11-23 Fake behavior: the cheap fake fails more often on tasks with more steps, more fields or harder functions. Some wrong answers fail the visible check and some only the hidden one (shares in `fakes.VISIBLE_SHARE`). These shares set how well "cascade on check" can do, so the README says the cascade numbers describe the simulation, not real models.
- 2026-11-23 Prices: the fakes are priced as llama-3.1-8b-instant and llama-3.3-70b-versatile at Groq's last public list prices, dated, for comparison only.
- 2026-11-23 Task set: 180 tasks, 60 per family, built by a seeded generator (`taskgen.py`, seed 20261123) and frozen by SHA-256 in `data/FROZEN.json`. The generator executes each Python reference, its edge bug and its plain bug, and refuses to write a task where the edge bug does not pass the examples and fail a hidden test.
- 2026-11-23 Split: 60% dev and 40% held out, stratified by family (108 and 72), fixed by seed before any run.
- 2026-11-23 Math visible check: the answer must be a bare number. That is the only run-time check a math answer has, so it catches format failures and nothing else.
- 2026-11-23 Agreement: k = 5. Keep the first cheap answer only if all five agree after normalization, else escalate. Unanimity is the simplest rule and the brief says "escalate when they disagree". The five samples run in parallel, so latency is the slowest sample.
- 2026-11-23 Code agreement compares normalized source text, not behavior, because running every sample on inputs we invent would need inputs from somewhere.
- 2026-11-23 Router: 512-dim signed hash of words and word pairs, logistic regression with balanced class weights and L2 = 1, threshold 0.5. A threshold tuned on dev would need cross-validation on 108 tasks, and the brief keeps the router small.
- 2026-11-23 Router labels: whether the cheap greedy answer fails the hidden check, on dev tasks only. Training labels from dev are not run-time leakage: the router never sees a held-out label.
- 2026-11-23 Oracle: calls only the model it needs (cheap when the cheap answer is right). It is an upper bound and sits in `evaluate.py`, not in `strategies.py`.
- 2026-11-23 Latency: the sum (or max for parallel samples) of recorded call latencies. Check time is left out, because wall-clock time would break byte-identical replay. The limits section says so.
- 2026-11-23 Intervals: Wilson 95% for accuracy, paired bootstrap (2000 resamples, seed 0) for differences against strong-only. Cost and latency come from fixed fixture values, so they carry no sampling interval except the bootstrap of the cost difference.
- 2026-11-23 Second seed: the fake has a seed. Seed 1 is a second, independent draw of the same fake, reported next to seed 0.
- 2026-11-23 Skills: `npx skills` installs were not tried because earlier builds in this project had them denied. Ponytail and caveman were cloned to /tmp, scanned with skill-scanner and read by hand.

## Secret scan allowlist

gitleaks flagged every fixture line, because each `key` field is a 64 character hex string that looks like an API key. The key is a SHA-256 of the request (model, messages, temperature, sample), not a secret. `.gitleaks.toml` keeps the default rules and allows only matches of the form `key": "<hex>"`. An allowlist by path would also hide a real key pasted into a fixture, so I tested that a planted GitHub token in a fixture file is still caught.

## Release check fixes

- **Code tests need a sentinel exit code.** A fresh reviewer showed that code calling `exit(0)` before the tests passed both the visible check and the hidden grader. The test file now ends with `os._exit(97)`, and only 97 counts as a pass. I also gave the child no stdin, its own process group (killed at the end) and a process limit, because a forked grandchild held the output pipe open until the timeout.
- **Unparseable answers never count as agreement.** Every broken JSON or math answer normalizes to the same key, so five different broken answers looked unanimous. The agreement cascade now escalates when any sample fails to parse. No committed result changed, because the fixtures never hit this case.
- **The leak lock moved to an audit hook.** The outside check got past the old lock, which patched only `open` and `Path.read_text`, by using `Path.read_bytes`. `sys.addaudithook` sees the `open` event from every file API and the `subprocess.Popen` event, so the lock no longer depends on which call a leaky strategy picks. I dropped the poison test, because it poisoned a copy of the data that strategies never read, so it could not fail.
- **The router guard checks the held-out list too.** `fit` used to compare tasks with the same dev list it was built from, so its guard could not fire from the harness. It now takes the split and refuses any task in held-out.
- **Generated prose follows the numbers.** The router note compares its gain over cheap only per split, because strong only scores lower on development than on held-out for seed 0, so raw accuracy gaps mix overfit with split difficulty. The decision guide prints the agreement break-even escalation rate (one minus k times the cheap to strong cost ratio) instead of a rule of thumb that the numbers contradicted.
- **Record mode is sturdier.** It retries 5xx and network errors with the same doubling wait as 429, refuses a response with no text, and drops a partial last line left by a killed run. The record workflow passes provider keys only to the record step, not to install and tests. `--date` defaults to today.
