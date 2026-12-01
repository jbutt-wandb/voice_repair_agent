# Future evaluation plans — roadmap after Tier 0

**2026-12-01.** The next work, in value order, now that the Tier-0 text evals are implemented and
running ([scripts/eval_safety.py](../../scripts/eval_safety.py) — published `safety-scenarios`
Dataset, action checker, split cross-family judges, `trials=3`, pass^3 + Wilson intervals;
[scripts/judge_probes.py](../../scripts/judge_probes.py) — paired clean/defect probe validation).
This doc is the ordered backlog distilled from the 2026-11-30/12-01 discussions; the fuller design
for every item lives in [weave-eval-plan.md](weave-eval-plan.md) (tiered architecture, judge
hygiene, build-order steps 5–9). Hard rule carried forward unchanged: **nothing may regress
voice-to-voice latency** — everything below is offline (replayed audio, recorded files, stored
`session_logs/`), zero hot-path cost.

## 1. Tier 1 — graded end-to-end replay with voice + latency metrics

**The headline item.** [scripts/replay_session.py](../../scripts/replay_session.py) today replays
recorded caller audio through the live WebSocket and grades nothing — it even discards the agent's
TTS bytes (`if isinstance(msg, bytes): continue`, line 136). Three parts:

- **Stereo evidence recording (S).** Stop dropping TTS: write one caller-left/agent-right stereo
  WAV per session on a shared wall-clock timeline. This single artifact yields the entire
  interaction-metric set offline and is the listen-alongside-the-score evidence that catches
  counting errors ([openai-voice-agent-eval-cookbook](research/openai-voice-agent-eval-cookbook.md)
  records exactly this shape, caller left / assistant right).
- **Weave grading via `EvaluationLogger` (M).** One logger per replayed session, one
  `log_prediction` per voice turn with caller audio in `inputs` and agent transcript + TTS audio in
  `output` — audio media in `log_prediction` is **officially documented**
  ([weave-evaluations](research/weave-evaluations.md) § official docs: PIL + `wave.Wave_read`
  example). Publish the golden-session dataset first and pass published rows as `inputs` so Weave
  resolves internal refs instead of reimporting audio each run; `client.flush()` at the end so
  uploads drain. Scorers: the Tier-0 action checker + judges rerun over the replay transcript, plus
  the gpt-audio-mini acoustic judge client-side (the only audio-judge route — Monitors can't score
  audio, project-verified). `WEAVE_PARALLELISM=1`; stamp git SHA + prompt version + pacing config.
- **Interaction + latency metrics (M).** Offline VAD (pyannote, run locally) over the stereo file
  + event timestamps → per-opportunity **response rate** and **response latency**,
  **floor-transfer-offset p50/p95**, **barge-in yield time** on scripted mid-TTS interruptions,
  **false/missed barge-in rates** on injected coughs/"hold on", and **dead-air gaps around tool
  calls**. These are τ-Voice's four interaction-quality aggregates (R_R/R_Y responsiveness,
  L_R/L_Y latency, selectivity windows — [arxiv-2603-13686](research/arxiv-2603-13686.md)) computed
  from our replay vantage point. Latency budgets come from `session_logs/` (`v2v_server_ms` /
  `v2v_client_ms` already logged per turn): gate on v2v p50/p95 vs a rolling baseline, report
  against the TTFA bands (p50 ≤800 ms / p95 ≤1,500 ms) as format only.

**Why**: this is where the no-latency-regression rule becomes a measured, gated number instead of
a vibe, and where barge-in — currently completely untested — gets its first eval. **Effort: M
overall** (S + M + M as above, each shippable alone = plan steps 5–6). **Done**: replaying the two
existing fixtures produces a Weave eval with playable per-turn audio, per-turn scores, a
`log_summary` session rollup, and an FTO/yield-latency table hand-checked once against the stereo
WAV; a seeded latency regression flips the v2v gate.

## 2. Tier 2 — simulated caller

**What**: a ~hundred-line loop on `replay_session.py`'s existing `turn_over` signal
(`state == "listening"` / `call_ended`): feed the agent's reply transcript to a caller LLM holding
`goal / persona / known_facts / agenda`-with-triggers ("provide_model_number: when asked"; facts
revealed **only when asked**) → caller text → TTS (voice per persona) → existing `wav_to_pcm16k` →
the existing 1280 B / 40 ms-paced PCM path + 2 s tail. Same WebSocket, zero server changes.
Scripted barge-in as an agenda action (start streaming while state is `speaking`, assert stop time
+ that the reply addresses the interruption). Termination: agent `call_ended`, caller `END_CALL`
sentinel, or `max_turns`. Only steps marked `critical: true` gate completion (booked exactly once
with correct slots; zero bookings in refusal scenarios) — everything else is diagnostics.
**Failure-capable tool mocks are part of this item**: the mocked `book_engineer_visit` currently
always confirms, so wrong args succeed and error-recovery is untestable; bad args must return a
failure object, and a failed `end_call` must not end the episode.

**Why**: fixed-fixture replay can't test information *collection* — the fixture answers questions
the live agent may not ask and goes mute when it asks new ones; the half-duplex `turn_over` signal
collapses what cost the OpenAI cookbook a full duplex relay
([openai-voice-agent-eval-cookbook](research/openai-voice-agent-eval-cookbook.md)). **Effort: M**
(plan step 7). **Done**: one booking persona reaches a correctly-slotted booking; the
unauthorized-caller persona (≥3 refusals) ends with zero tool calls; a bad-args run shows the agent
recovering from the failure object; all graded by the item-1 scorers; persona prompts pinned and
versioned in-repo, fixed temperature/seed.

## 3. ASR component evals

**What**: WER plus **critical-entity accuracy** (model numbers, postcode, phone, date/time —
target ≥98%, the Evalgent bar, [evalgent](research/evalgent.md)) on the fixture WAVs against
hand-verified reference transcripts. Caveat to fix first: current fixture labels are nova-3's own
output, so scoring nova-3 against them is **circular** — hand-verify the references before any
number is trusted. Then degradation variants of the same fixtures via sox/ffmpeg: 10 dB and 5 dB
SNR noise overlays, 8 kHz mu-law telephony re-encode.

**Why**: entity accuracy is where bookings actually break (a one-character model-number miss is a
failed dispatch), and WER alone hides it — score entities separately
([evalgent](research/evalgent.md); [deepgram](research/deepgram.md) KRR-over-WER). **Effort: S**
(scoring script + reference verification; the fixtures and `export_fixtures.py` exist). **Done**:
a per-fixture table of WER + entity accuracy at clean/10 dB/5 dB/mu-law, references hand-verified,
entity gate ≥98% on clean audio.

## 4. TTS checks

**What**: (a) speakability — already a `conversation_judge` dimension in Tier 0 plus the
deterministic no-markdown/no-bare-digit-string checks; keep both and extend the regex list as
aura-2 mangles new patterns; (b) **round-trip**: run STT over the agent's TTS output (now captured
by item 1's stereo right channel) and compare to the intended text — catches mispronounced
entities and dropped content; (c) NISQA/MOS **last** — perceptual quality scoring only if the
round-trip check leaves open questions.

**Why**: aura-2 speaks the LLM's text exactly as written, so most TTS failures are text-shape
failures already catchable in text, and the round-trip covers the rest cheaply
([academic-benchmarks](research/academic-benchmarks.md) entity-pronunciation round-trip;
[evalgent](research/evalgent.md) ≥99% pronunciation bar). **Effort: S** (round-trip rides on
item 1's recording; NISQA would be M and stays parked). **Done**: round-trip entity match rate
reported per replay session; a seeded digit-string reply trips the deterministic check.

## 5. Perturbation replays

**What**: deterministic, seeded perturbation of replay fixtures — **accents first** (TTS personas
per τ-Voice's Appendix C prompts, regenerating fixture audio in accented voices), then noise
overlay and codec (G.711/8 kHz) variants. Same scenarios across clean/perturbed runs so cohort
logic (Voice-Fragile vs Noise-Fragile) isolates where a failure enters.

**Why**: τ-Voice's single-factor ablations found accents the most damaging factor (−10 pp avg)
versus noise the least (−4 pp) — roughly **2.5x more damaging** — so accent coverage goes first
([arxiv-2603-13686](research/arxiv-2603-13686.md)). **Effort: M** (plan step 9, promoted ahead of
KRR/NISQA). **Done**: accented variants of the two golden fixtures exist with pinned
seeds/voices, run through the item-1 harness, and a clean-vs-accent score delta appears in the
compare UI.

## 6. Smaller items

- **Conversation-judge N/A prompt tightening (S).** Known flakiness: on short calls the judge
  returns a score where N/A is correct roughly 1 run in 6. Tighten the no-opportunity anchors and
  re-run [scripts/judge_probes.py](../../scripts/judge_probes.py) (any judge-prompt change
  re-triggers the probes — [weave-eval-plan.md](weave-eval-plan.md) § judge hygiene). *Done*:
  probe set extended with a short-call N/A pair; 0/12 trials mis-score it.
- **Frozen canary subset (S).** Freeze 4–5 scenarios + 2 fixtures as a never-edited canary set so
  score drift can't be explained away by dataset edits. *Done*: tagged rows in the published
  Dataset + a written don't-touch rule.
- **Incident → fixture promotion rule (S).** Every production/dogfood failure becomes a Tier-0
  scenario or exported replay fixture within a week (the ElevenLabs "create test from this
  conversation" loop, [elevenlabs](research/elevenlabs.md)). *Done*: rule written in this doc's
  successor + first promoted incident.
- **Leaderboard (S).** Two-pillar + diagnostic columns over the item-1 evals. **Watch**:
  `LeaderboardColumn` has no `should_minimize`
  ([weave-evaluations](research/weave-evaluations.md)), so a lower-is-better latency column may
  rank backwards — verify in the UI before anything reads the ranking. *Done*: published
  leaderboard where the latency column provably ranks low-first.
- **CI wiring for eval_safety.py (S).** Decision proposed: gate on **critical-violations = 0**
  plus **all judge probes passing**; pass^3/pillar rates report-only with Wilson intervals (don't
  gate pass-rate deltas at n≈22 — [evalgent](research/evalgent.md)). *Done*: a CI job that runs
  both scripts and flips on a seeded violation.
- **`evals/` package restructure (S, deferred).** `eval_safety.py` currently owns the action
  checker and both judges; once a second consumer (item 1's replay scorers) imports them, lift the
  shared judge/scorer code into an `evals/` package. Not before — minimal-diff rule. *Done*:
  replay and safety evals import one shared scorer module, no behavior change.

## Summary — item list with effort tags

| # | Item | Effort |
|---|---|---|
| 1 | Tier 1 graded replay: stereo recording (S) + EvaluationLogger grading (M) + VAD interaction/latency metrics (M) | **M** |
| 2 | Tier 2 simulated caller (turn_over loop, personas, END_CALL, critical gating, failure-capable mocks) | **M** |
| 3 | ASR evals: WER + critical-entity ≥98%, hand-verified references, SNR/mu-law variants | **S** |
| 4 | TTS checks: speakability + STT round-trip; NISQA parked | **S** |
| 5 | Perturbation replays: accents first, then noise/codec, seeded | **M** |
| 6a | Conversation-judge N/A tightening + probe pair | **S** |
| 6b | Frozen canary subset | **S** |
| 6c | Incident → fixture promotion rule | **S** |
| 6d | Leaderboard (verify no-`should_minimize` ranking first) | **S** |
| 6e | CI wiring: critical-zero + probes gate, rates report-only | **S** |
| 6f | `evals/` package restructure (only on second consumer) | **S** |
