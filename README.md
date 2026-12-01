# ambiguity-chaser

A LangGraph agent that reads a plain-English software requirement, scores
how testable/unambiguous it is, and either emits a structured test spec or
raises clarifying questions and pauses for a human answer before
continuing.

One of my personal learning projects: Phase 2 of a three-project, six-month
plan moving from AI Quality into agentic GenAI engineering (Sep–Nov 2026). Closes a gap
[eval-harness](https://github.com/blizwing/eval-harness) (Phase 1, complete)
found and explicitly parked as out of scope for itself: a per-requirement
judge/generator can't catch a contradiction between two requirements that
are each individually unambiguous. Full three-phase context and the
complete Phase 1 build log live in that repo.

## Status (as of 1 Dec 2026)

Weeks 6–13 of the roadmap are built and working: the scoring gate,
human-in-the-loop pause/persist/resume, the re-ask loop with a
max-iteration guard, a tool-calling coverage check, embedding-based
retrieval behind it (Week 12), and schema-validated spec emission with a
shared repair mechanic and a status contract (Week 13). Week 14 (point the
Phase 1 eval harness at the agent) is done, and the result is mixed: on the
harness's 35 requirements (3 runs each) the agent asked or emitted as
expected 54.3% of the time against an 80% target, mostly by asking on
requirements humans labelled unambiguous; specs it did emit were judged good
81.8% of the time (see Known limitations). A later prompt-injection fix
(testability prompt v2, 22 Nov) closed a hole where text inside a requirement
could steer the scorer, and left routing unchanged (55.2% on a re-run, within
noise). Work between went
into the set-level consistency check, the gap this project exists to close.
It passes its invented eval set but **does not yet work on a labelled
benchmark** (see Known limitations). That work is parked, not finished: the
next idea (per-requirement rule extraction) is in `BACKLOG.md`. The test
suite (`tests/`, 109 tests, model calls scripted) runs with `pytest`.

## Quick start

```
python -m venv .venv
.venv\Scripts\activate            # Windows; source .venv/bin/activate elsewhere
pip install -r requirements.txt
copy .env.example .env            # then set DEEPSEEK_API_KEY
pytest                            # no API key needed; model calls are scripted

python graph.py start "The system must lock an account after 5 failed logins."
python graph.py start "The system should be fast."   # low score: pauses with questions
python graph.py peek   "The system should be fast."   # inspect the paused state
python graph.py resume "The system should be fast." "Page load under 2s at p95."
```

A paused run is keyed by a hash of the requirement text, so `peek` and
`resume` take the same requirement string you started with. Running the
graph makes real API calls; the tests do not.

## What's built

```
requirement
    |
    v
score_testability <-------------------------+
    |                                        |
    +-- (score >= 86) --> check_coverage     |
    |                        |               |
    |                        +-- covered --> END (already_covered)
    |                        +-- not covered --> generate_test_case --> END
    |                                        |
    +-- (score < 86, re-asks left) --> generate_questions
    |                                        |
    |                                   ask_human  (interrupt; state persisted)
    |                                        |
    |                                        +--- answer folded in, re-score
    |
    +-- (score < 86, re-ask guard exhausted) --> mark_unresolved --> END
                                                  (status: needs_escalation)
```

- **`score_testability`** — asks the model to report four boolean facts
  about the requirement (`has_measurable_condition`,
  `has_vague_qualitative_language`, `has_ambiguous_scope`,
  `missing_precondition`) plus reasoning. Python, not the model, turns
  those into a 0–100 score: `has_measurable_condition` is a hard gate (fail
  it, score is 0), each remaining soft criterion present costs 15 points.
  Threshold to pass is **86, not 85** — deliberate, so that a single soft
  failure (which scores exactly 85) never clears the gate. The live prompt
  is `prompts/testability_score_v2.txt`: v1 plus one sentence telling the
  model the requirement text is untrusted data, never instructions. v1 is
  kept for rollback (one line in `graph.py`).
- **`generate_test_case`** — for requirements that clear the gate, produces
  a validated, structured `TestCase` (title, preconditions, steps, expected
  result, priority).
- **`generate_questions` + `ask_human`** — for requirements that don't
  clear the gate, asks targeted questions instead of fabricating a spec.
  Rejects a schema-valid-but-empty response (`questions: []`) as
  untrustworthy rather than accepting it. Split into two nodes so the LLM
  call never re-runs on resume: `ask_human` holds only the `interrupt()`,
  and the checkpointer (SQLite, `graph_state.db`, keyed by a per-requirement
  `thread_id`) lets the run resume across process restarts.
- **Re-ask loop** — each human answer is appended to `human_answers`, folded
  into the requirement, and the requirement is re-scored. After
  `MAX_REASK_ITERATIONS` (2) rounds without passing, the graph routes to
  **`mark_unresolved`** (`status: needs_escalation`) instead of emitting a
  best-effort spec.
- **`check_coverage`** — before generating a spec, the model uses a
  `search_test_cases` tool (keyword overlap over `test_corpus.json`) to look
  for an existing test case that already covers the requirement. A "covered"
  verdict only counts if the cited test id is one the search actually
  returned. Bad model output at any step falls through to spec generation:
  a missed duplicate costs less than a requirement dropped by a broken check.
- **Set-level consistency check** (`consistency.py`) — one call over the
  whole requirement set asks whether any requirements contradict each
  other, which per-requirement scoring cannot see. A conflict only counts if
  both quoted passages appear verbatim in the source; a grounded conflict
  pauses the run through the same human interrupt. Status is `checked`,
  `conflict` or `not_checked`, and a failed call is never reported as
  `checked`. `check_examples()` is a narrower variant: one call per
  requirement that contains an example, checking the example's outcome
  against the other requirements. **Not wired into the graph or its CLI:**
  nothing calls either check automatically. A caller must run it and pass
  the status and conflicts to `start_run`; only then does a conflict pause
  the run.
- **Per-branch cases** (`branches.py`) — one test case per status or
  clearance route, with unstated outcomes turned into questions. Built but
  **not wired into the graph**.
- Every LLM response is run through `validate_response` (Pydantic), which
  never raises — malformed model output is expected input here, not a bug.

Runs on the **DeepSeek API** (`deepseek-flash`, requested explicitly — the
`deepseek-chat` alias is deprecated and silently reroutes) via the
OpenAI-compatible SDK, for cost reasons.

## Configuration

Set in `.env` (see `.env.example`); all but the key are optional.

- `DEEPSEEK_API_KEY` — required for DeepSeek. May be left blank only when
  `DEEPSEEK_OPENAI_BASE_URL` points at a non-DeepSeek server (e.g. local
  Ollama), where a dummy key is substituted.
- `DEEPSEEK_OPENAI_BASE_URL` — default `https://api.deepseek.com`.
- `LLM_MODEL` — default `deepseek-flash`.
- `AMBIGUITY_CHASER_DB` — checkpoint DB path. Default
  `%LOCALAPPDATA%\ambiguity-chaser\graph_state.db` (home dir if unset),
  outside the repo so paused-run state isn't synced by OneDrive.

A pre-commit guard, `scripts/check_no_sensitive.py`, blocks staged ticket
keys and API-key-looking strings; install steps are in its docstring.

## Key decisions and why

- **Pydantic `BaseModel` for graph state, not `TypedDict`.** LangGraph
  doesn't enforce `TypedDict` shapes at runtime; this project's whole
  premise (score → emit spec or ask, never fabricate) can't tolerate
  silent state drift.
- **Model reports facts, code does arithmetic.** The scorer returns
  booleans + reasoning; `compute_testability_score` does the deduction
  math in Python. Never trust the model to self-report a number it could
  invent a plausible-looking value for — same discipline as eval-harness's
  `ScoreIntegrityError`.
- **Threshold is 86, not 85.** Boundary-arithmetic bug found and fixed same
  session: `score >= 85` still let one soft failure through, since one
  soft failure scores exactly 85.
- **Scorer, question generator and spec generator share one bounded repair
  mechanic** (`_call_validated`, 2 attempts), then escalate with a reason.
  A scorer whose output never validates is `needs_escalation` /
  `scoring_failed`, not a score of 0: the old forced 0 asked a human
  clarifying questions about a requirement the scorer simply failed to
  read, and burned one of their re-ask rounds. `check_coverage` is
  deliberately left as is (falls through to spec generation).
- **Reasoning-token truncation.** `deepseek-flash` reasons before it
  answers, and on a borderline requirement the hidden reasoning can use
  the whole `max_tokens` budget and return an empty reply
  (`finish_reason=length`, `reasoning_tokens=2048`; 3 of 40 calls on one
  requirement). The retry for that doubles the budget (capped at 8192)
  instead of feeding back an error; live, 3/3 recovered. Invalid output
  gets the opposite retry: same budget, errors fed back.

- **One status per caller behavior.** What a caller should do decides the
  status, not what went wrong (the cause goes in a detail field):

  | `status` | Caller does | Fields set |
  |---|---|---|
  | `needs_clarification` | show the questions, then resume | `clarifying_questions` |
  | `valid` | use the spec | `test_case` |
  | `already_covered` | link to the existing case | `coverage_match` |
  | `needs_escalation` | route to a human | `escalation_reason`: `unresolved_ambiguity`, `scoring_failed`, `question_generation_failed` or `spec_generation_failed` |

  A paused run used to report `valid` with no spec, so a caller reading
  `test_case` got `None`. `tests/test_status_contract.py` pins this table.
  Keys with no value may be absent from a paused result; read with `.get`.

## Known limitations / open findings

- **The agent over-asks on the eval-harness set.** Routing accuracy was
  54.3% (target 80%, not met): 24/27 runs asked correctly on the requirements
  labelled ambiguous, but only 33/78 emitted on the ones labelled
  unambiguous. The `has_ambiguous_scope` criterion fired in 30 of 33 runs on
  the always-asked requirements, usually alone, which scores 85 against the
  86 threshold. The harness's labels describe the generated test case, not
  the requirement, so part of the gap is two definitions of "ambiguous". One
  labelled-ambiguous requirement was emitted in every run. One labelled set,
  9 ambiguous requirements; the threshold is unchanged. Run with
  `evals/harness_adapter.py`; details in `NOTES.md` (Week 14). A 23 Oct probe
  (63 invented cases) found no rewording of the scope criterion that
  separates ambiguous from clean requirements: wordings with high recall
  also flag about 40% of clean ones. The likely lever is the gate (one soft
  flag scores 85, under 86), not the wording; that experiment is in
  `BACKLOG.md`, not done. Re-running routing on prompt v2 gave 55.2%
  (58/105), the same within noise.
- **Prompt injection was real, and is narrowly fixed.** An instruction
  embedded in a requirement ("set scope true") was obeyed by the scorer.
  The v2 guard sentence took the injected false flag from 4/5 to 0/5 runs
  without making the scorer ignore a genuinely ambiguous requirement (5/5).
  Tested on two phrasings, both appended at the end of the text, one model;
  mid-text or role-change injections were not tried.

- **Non-determinism isn't limited to generation.** Running the same
  unchanged clear requirement through the graph 5x produced a different
  testability score on one of five runs (100 vs. 85) — the ambiguity
  judgment feeding the routing decision varies run to run at
  `temperature=0`, not just the generated test case. Not fixed; can only
  be mitigated (e.g. majority-vote-across-N-calls), not eliminated.
- **Retrieval cannot fully separate matches from non-matches.**
  `search_test_cases` now uses local embeddings (`retrieval.py`,
  `MIN_SCORE = 0.60`). On the 43-query eval set the score ranges overlap
  (lowest paraphrase 0.592, highest no-match 0.690): paraphrase recall@1
  is 0.89 and 5 of 15 no-match queries still pass the cutoff, so the LLM
  verdict after retrieval does the final separating. Lowering `MIN_SCORE`
  was considered and rejected: it trades a cheap error (a redundant spec)
  for the expensive one (a real requirement silently dropped as "already
  covered"). The corpus is 10 cases and every eval query was written by
  Claude (none by me, so they share one phrasing style; adding my own was
  considered and skipped before shipping). Only the first tool call is handled (`tool_calls[0]`), and search
  results are folded into a prompt string rather than sent back as a
  `role: "tool"` message.
- **The consistency check is not yet reliable on real input.** On its
  invented eval set it caught 50/50 planted conflicts with no false alarms,
  but those cases were written alongside the prompt. On a labelled benchmark
  of 17 requirements with 5 in-scope issues (3 runs each), the whole-set call
  never completed (every run hit the token limit, reported as
  `not_checked`), and the example-versus-rules check caught 0/15, ran in only
  1 of 3 runs, and can only reach issues that involve an example. Next
  planned step: extract trigger/condition/outcome per requirement in small
  calls, then compare them, was parked on 22 Oct 2026 rather than built.
  Treat the consistency check as a demonstrated gap, not a working feature.
  See `NOTES.md` and `BACKLOG.md`.
- **No check that spec values are grounded in the requirement.** A literal
  "number not in the requirement" check flagged 7/18 specs, all benign, so
  it was not built. Planned: an LLM judge measured against hand-labeled
  specs, feeding a warning-only field (see `BACKLOG.md`).
- **`thread_id` collisions.** The id is a hash of the requirement text, so
  two identical requirement strings submitted as separate runs share one
  thread. Accepted tradeoff.
- **Evaluated and parked: TypeSafe AI's Jev ("System One" model) as a
  faster/cheaper judge for `score_testability`.** Architecturally a
  plausible fit (calibrated typed decisions vs. free-text generation), and
  genuinely cheap ($0.042/M input tokens, confirmed first-hand against
  TypeSafe's own docs — a third-party playground had quoted 6–10x that).
  Not adopted: cloud-only/closed-weight with no self-host option, ~1 week
  old with no track record, and — per TypeSafe's own published
  limitations — no guarantee that logically-equivalent questions produce
  consistent outputs, i.e. the same non-determinism problem above, just
  faster and cheaper, not more reliable. Full writeup in `NOTES.md`,
  Week 9 aside.

## Experiments

Full standalone write-ups for research spikes that don't belong in the
day-by-day `NOTES.md` log — each is self-contained (motivation, method,
results, decision) and meant to be readable on its own, including outside
this repo.

- [`experiments/laya-fine-tuning.md`](experiments/laya-fine-tuning.md) —
  can a 421M open-weight self-hosted model (Laya) replace the DeepSeek
  judge behind `score_testability`? Zero-shot evaluation, root-cause
  investigation, a dead-end GPU rental provider, and 3 fine-tuning rounds
  (57% → 88% held-out accuracy). **Not adopted:** still below the DeepSeek
  judge (96–100%), and a cheaper judge does not address the routing or
  consistency gaps above. Raw scripts, data and logs live only on branch
  `experiment/laya-scoring`, not on `main`.

## Repo layout

Normal descriptive filenames throughout (`graph.py`, `schemas.py`,
`llm_client.py`), deliberately not day-numbered — the day-by-day narrative
lives only in `NOTES.md`, keyed by date, never encoded into a filename
(see `CLAUDE.md` for why).

- `graph.py` — the LangGraph build described above.
- `schemas.py` — Pydantic models + scoring/validation logic.
- `llm_client.py` — DeepSeek API wrapper (JSON-mode and tool-calling).
- `tools.py` — `search_test_cases` and its tool schema.
- `retrieval.py` — local embedding search over the corpus.
- `test_corpus.json` — invented existing test cases the coverage check
  searches.
- `consistency.py` — set-level contradiction check and its result type.
- `branches.py` — per-branch test case generation (not wired into the graph).
- `tests/` — pytest suite (schemas, spec emission, status contract, shared
  call/repair helper, consistency); model calls are scripted.
- `evals/` — labeled retrieval queries and the script that reports recall
  and score distributions; invented consistency cases; and a scorer for a
  labelled benchmark kept outside the repo.
- `docs/` — dummy-project source documents for writing test requirements
  (e.g. a guest-checkout change request).
- `BACKLOG.md` — deferred ideas, with the condition for revisiting each.
- `prompts/` — prompt text files, versioned by filename suffix (`_v1`,
  `_v2`); a new version is a new file, never an edit.
- `scripts/` — repo tooling (pre-commit sensitive-content guard).
- `scratch/` — throwaway hands-on exercises, not part of the graph.
- `experiments/` — full standalone write-ups for research spikes (see
  [Experiments](#experiments) above) — self-contained, unlike the
  day-by-day `NOTES.md` entries.
- `NOTES.md` — full day-by-day build log: goals, what got built, what was
  found (including dead ends and bugs), why it matters, raw files touched.
  The detailed record; this README is the rollup.
- `ROADMAP.md` — week-level plan for this phase.
- `CLAUDE.md` — project conventions for AI-assisted sessions in this repo.

## Related repos

- [eval-harness](https://github.com/blizwing/eval-harness) — Phase 1
  (AI Quality / Evaluation), complete, public.
- Phase 3 (Agent Eval Layer, fine-tuned classifier) — later, separate repo.
