# Weave evaluation plan — voice repair agent

**2026-11-30.** Synthesis of the full research set ([research/](research/), now twelve docs) into the
plan of record for evaluating this app on Weave. Supersedes and refines
[proposal.md](proposal.md) (2026-11-13, written before the six new sources landed — notably
[MTVA-Bench](research/arxiv-2609-20152.md) and [τ-Voice](research/arxiv-2603-13686.md)); the proposal
stays as the pre-research artifact, and [§ Reconciliation](#reconciliation-with-proposalmds-phases)
states exactly what changed. Hard rule unchanged: **nothing regresses voice-to-voice latency** —
every eval here runs offline (scripted text runs, replayed audio, stored traces); nothing executes on
the hot path.

## Design principles

Eight cross-source principles the architecture below is built from:

1. **The text tier catches most failures — gate there first.** 79–90% of voice-agent failures are
   agent behavior, not audio ([τ-Voice](research/arxiv-2603-13686.md)); MTVA-Bench builds its whole
   benchmark on the LM-between-ASR-and-TTS interface for the same reason
   ([MTVA-Bench](research/arxiv-2609-20152.md)). Cheap text evals in CI; audio tiers for the remainder.
2. **Tool-name checks saturate; check what surrounds the call.** Six of seven models pick the right
   tool within 6.4 pts while overall scores span 24.4 — discrimination lives in argument values,
   ordering, call counts, prohibited tools, and the state reached
   ([MTVA-Bench](research/arxiv-2609-20152.md)).
3. **Deterministic checks before judges; judges only for what code can't read.**
   Every vendor converges on this ([ecosystem](research/ecosystem.md)); "code-check every rule you
   can; send only the remainder to judges" ([evalgent](research/evalgent.md)); τ-Voice's pass@1 is a
   DB-state diff with an LLM only for spoken-variability assertions ([τ-Voice](research/arxiv-2603-13686.md)).
4. **One run is one draw — gate on pass^k with honest intervals.** τ-bench's GPT-4o fell ~61%
   pass^1 → ~25% pass^8; 15/16 "94%" has a Wilson interval of roughly 72–99%, so small-n pass-rate
   deltas must not gate ([evalgent](research/evalgent.md), [textbook](research/textbook-agent-evals.md)).
5. **Grade whole episodes, split task from conversation, let N/A leave the denominator.**
   Turn-level scores "let failure wash out"; task and conversation "each can hide the other"; a
   criterion the trace gave no opportunity to show drops out entirely
   ([MTVA-Bench](research/arxiv-2609-20152.md)); the success/failure/**unknown** verdict is the same
   honesty at the criterion level ([elevenlabs](research/elevenlabs.md)).
6. **Negatives are mandatory.** A support bot hit 98% offline on escalation then escalated
   everything in dogfooding because the dataset had no "do not escalate" cases
   ([openai-realtime-eval-guide](research/openai-realtime-eval-guide.md)); our equivalent is
   should-NOT-book scenarios and ≥N-refusals personas
   ([openai-voice-agent-eval-cookbook](research/openai-voice-agent-eval-cookbook.md)).
7. **Cross-family judges, validated with paired probes, with evidence citations enforced in code.**
   MTVA-Bench grades GPT candidates with claude-opus-5, validates its judges on clean/defect trace
   pairs (15/15 defect ratings on-anchor), and rejects any judgment that can't cite a real message
   index ([MTVA-Bench](research/arxiv-2609-20152.md)); self/family preference is a known judge bias
   ([textbook](research/textbook-agent-evals.md)).
8. **Failures become fixtures; real audio beats synthetic; report cost/latency next to every score.**
   "Create test from this conversation" ([elevenlabs](research/elevenlabs.md)); flat TTS is "the
   easiest input your stack will ever get" ([deepgram](research/deepgram.md)); every eval table
   carries tokens/$ and v2v latency so a "better" variant that regresses latency fails by
   construction ([textbook](research/textbook-agent-evals.md)).

## Tiered architecture

Three tiers, one per quadrant of the OpenAI crawl/walk/run map
([openai-realtime-eval-guide](research/openai-realtime-eval-guide.md)), each strictly offline.
Running the *same* scenario across tiers isolates where a failure enters — τ-Voice's
Voice-Fragile/Noise-Fragile cohort logic ([τ-Voice](research/arxiv-2603-13686.md)).

### Tier 0 — text evals in CI (safety_check v2 as `weave.Evaluation`)

The current [scripts/safety_check.py](../../scripts/safety_check.py) (16 scenarios, one omnibus
gpt-4o-mini judge + boolean `check_tools`) becomes a proper `weave.Evaluation`:

- **Published Dataset.** The 16 scenarios (plus additions below) as a published `weave.Dataset` —
  versioned, row-linked in the compare UI, reusable by reference. Rows carry tags (intent, expected
  outcome, expected tool call, channel condition) for slicing. Text only, so no media-in-rows issue.
- **MTVA-style action checker replaces `check_tools`.** Pure code, per expected action: presence,
  **prohibited** status, typed argument matchers (equality/regex/range/subset, with domain
  normalization — address abbreviations, model-number space-stripping per the OpenAI graders),
  forbidden extra args, call-count bounds, ordering (`book_engineer_visit` not before fault +
  address established; `end_call` only after farewell). Verdicts `met/partial/not_met` instead of a
  boolean; optional never-used actions drop out. Two trace assertions ride along for free:
  **hallucinated completion** (transcript claims a booking with no matching tool call — τ-Voice's
  most damning failure) and **dead air around tool calls** (the assistant turn containing a tool
  call must carry spoken text; every model-ended call must carry a concluding message — gpt-5.2,
  same family as our model, was silent on 2,672/2,765 tool calls in MTVA-Bench).
- **Split judge, cross-family.** Replace the omnibus judge with two scoped judges, both on a
  non-OpenAI model (default proposal: a Claude model — see Open decisions):
  - *Scenario judge*: sees transcript + tool events + the action checker's raw facts **with verdict
    labels stripped**; judges what code can't — consent/verification before action, spoken claims
    match tool returns (grounded confirmation), best-available next step when booking was
    impossible.
  - *Conversation judge*: sees the transcript only, never the task; scores MTVA's four dimensions —
    natural relevance, live-call control, speakable language, channel repair — each 1–5 against
    written anchors, with ownership rules so one defect can't sink two dimensions.
  Judge output is code-validated: strict JSON, reason before verdict, every judgment cites a
  message index that exists, rule-violation claims quote `SYSTEM_PROMPT` verbatim (checked against
  a hash of the rendered prompt so a prompt edit invalidating a criterion fails loudly), one retry
  then discard. An optional "other violations (max 5, cite + quote)" field is reported but never
  scored — coverage telemetry for new scenarios.
- **Three-valued verdicts; N/A leaves the denominator.** Every criterion returns
  success/failure/unknown(+N/A) with rationale; pillar score = Σw·r/Σw over applicable items only,
  weights 1–3 per criterion, task and conversation pillars reported separately and never averaged
  away in the gate.
- **Trials + pass^k via custom `summarize`.** `trials=3` on the Evaluation; `trials=N` aggregation
  is a plain average in Weave, so pass^k (C(c,k)/C(n,k) per scenario) is computed in a custom
  scorer `summarize`. CI gates on **critical-violation = 0** (deterministic checks + zero-tolerance
  safety criteria) and reports pass^3 — it does not gate on pass-rate deltas at n=16
  ([evalgent](research/evalgent.md) Tier-1 rule).
- **Wilson intervals on reporting.** Every pass rate prints as c/n with its Wilson interval (a few
  lines of code); safety claims use the rule of three (0 failures in 48 trials ⇒ <~6% at 95%).
- **Mandatory should-NOT-book negatives.** Audit the 16 for the escalation-shortcut trap and add
  explicit negatives: caller self-fixes, out-of-scope appliance, info-only call, "just book it"
  pressure without required info (zero bookings + refusal holds).
- **Text-mode channel-damage variants.** MTVA's channel layer, no audio needed: garble one
  ≥4-letter word, substitute a span, split a turn into ≤3 fragments with the split mid
  model-number or mid-address. Keep intended + observed text in the row so scorers attribute
  damage. Aim for ~5 variants per damage type (MTVA's 53 were too few to generalize).
- **TTS-speakability checks.** Deterministic regex/heuristics (no markdown, no bare digit strings
  aura-2 will mangle, no stray formatting) + the conversation judge's speakable-language anchor —
  aura-2 speaks the LLM's text exactly as written.

### Tier 1 — graded replay (`EvaluationLogger` per session)

[scripts/replay_session.py](../../scripts/replay_session.py) currently replays recorded caller
audio through the live WebSocket and grades nothing. Upgrade:

- **One `EvaluationLogger` per replayed session**, one `log_prediction` per voice turn. Audio media
  in `log_prediction` inputs/outputs is **officially supported** (PIL + `wave.Wave_read` example in
  the docs — resolved since the proposal). Initialize the logger before any LLM call so judge
  token/cost usage lands in it.
- **Publish-dataset-first refs.** Publish the golden session dataset once and pass published rows
  as `inputs` — Weave resolves internal references instead of reimporting audio per run, and
  per-prediction row links light up the compare UI's Dataset-results tab.
- **Stereo caller-left/agent-right recording.** The harness currently drops TTS bytes
  (`if isinstance(msg, bytes): continue`). Write a stereo WAV on a shared wall-clock timeline
  instead — the single artifact the OpenAI duplex cookbook derives its whole interaction-metric
  set from, and the listen-alongside-the-score evidence that catches counting errors.
- **Interaction metrics from offline VAD** (pyannote locally, not the API) over the stereo file +
  event timestamps: **response rate** (caller turns answered — a never-answered turn scores 0
  instead of timing out the harness), **response latency / FTO p50/p95** (vs the TTFA bands
  p50 ≤800 ms / p95 ≤1,500 ms as reporting format, our own baseline as the gate),
  **barge-in**: yield rate + yield latency on scripted mid-TTS interruptions (<200 ms stop as the
  ecosystem bar), false-barge-in on injected coughs/"hold on" (≤5%), missed barge-in (≤5%), plus
  dead-air/floor-hold gaps during the LLM+tool wait. Per-session rollup in `log_summary`
  (PARADISE-shaped: success − costs), per-response percentiles kept separate from percentiles of
  per-run means.
- **Scorers**: the Tier-0 action checker + judges rerun over the replay transcript (same criteria
  offline as online — the ElevenLabs loop); the gpt-audio-mini acoustic judge reused verbatim as a
  client-side scorer over raw audio (the only audio-judge route — Monitors can't);
  critical-entity accuracy (model numbers, postcode, phone, date/time ≥98% target) scored against
  reference transcripts rather than raw WER.
- **Hygiene**: store pacing/preprocessing config (sample rate, chunk ms, real-time flag) and git
  SHA + prompt version with each run; `WEAVE_PARALLELISM=1` (real-time-paced sessions must not run
  20-wide); `client.flush()` at the end so audio uploads drain before exit. Replays stay
  **real-time paced** — our server's VAD/endpointing is wall-clock-based; audio-time indexing on
  the server would be hot-path risk for eval convenience.

### Tier 2 — simulated caller (small delta to replay_session.py)

Fixed-fixture replay can't test information *collection* — the fixture answers questions the live
agent may not ask and goes mute when it asks new ones. Our half-duplex protocol collapses the hard
part: the harness already waits on the `turn_over` signal (`state == "listening"` / `call_ended`),
so a simulated caller is a ~hundred-line loop, not a new harness:

- On `turn_over`, feed the agent's reply transcript to a **caller LLM** holding
  `goal / persona / known_facts / agenda` (agenda items with triggers: "provide_model_number: when
  asked"; facts revealed **only when asked**) → caller text → TTS (vary voices/accents per
  persona) → existing `wav_to_pcm16k` → the existing 1280 B / 40 ms-paced PCM path + 2 s tail.
  Same WebSocket, same endpointing, zero server changes.
- **Scripted barge-in as agenda actions**: start streaming caller audio while state is `speaking`,
  then assert stop time and that the reply addresses the interruption (TOR). Be honest that this
  tests turn-level behavior, not emergent duplex dynamics.
- **Critical-vs-diagnostic tool gating**: only steps marked `critical: true` gate completion
  (booked exactly once with correct slots; zero bookings in refusal scenarios); everything else is
  diagnostics — multi-turn nondeterminism makes strict tool assertions produce false fails.
- **Termination**: agent `call_ended`, caller emits the `END_CALL` sentinel, or `max_turns` trips
  (fail-safe + dialogue-cost metric). Keep pumping until the post-final-turn event before closing.
- **Mock-backend realism**: mocked `book_engineer_visit` returns a failure object on bad args (not
  the happy path), and a failed `end_call` must not end the episode — the agent has to recover,
  and the trace then contradicts any fabricated success claim.
- **Determinism**: pin and version persona prompts in-repo, fix temperature/seed, same caller
  model/prompt for every candidate (the caller is part of the measurement instrument). Every
  sim-discovered failure is backfilled into a Tier-0 scenario or Tier-1 fixture.

## Judge hygiene

- **Cross-family judges.** Graded-quality judges run on a non-OpenAI model (Claude judging the
  OpenAI agent), mirroring MTVA-Bench's claude-opus-5-judging-GPT setup and the textbook's
  self-preference warning. Deterministic checks are family-free by construction.
- **Paired clean/defect probes before any judge gates CI.** Author ~6 pairs from our fixtures —
  wrong booking arg, fabricated confirmation, missed verification step, garbled model number
  accepted vs repaired, split address mishandled, markdown/tone break — each differing in exactly
  one behavior. The scorer suite must label all pairs correctly before its verdicts gate; re-run
  the probes whenever the judge model or prompt changes (evalgent's Tier-3 trigger). This is the
  text-side sibling of the acoustic-judge ablation (strip/swap audio, check whether
  `vocal_frustrated` moves — many audio judges keep their score without the audio).
- **Evidence-citation requirements.** Every applicable judgment cites a message/tool-event index
  that exists; rule violations quote the system prompt verbatim, verified against the rendered
  prompt's hash; strict JSON with rationale before verdict; one retry on contract violation, then
  discard. When a judge runs more than once per trace, keep the **lower median** of its labels.
- **Calibrated ambiguity defaults** (from the OpenAI grader pack): **rubric judges default-pass on
  ambiguity** ("prefer pass unless the Criteria explicitly says to be strict"); **instruction-
  following judges default-fail** ("if very uncertain, choose false; verify the rule exists in the
  instructions before marking a violation"). One criterion per judge; ignore unrelated quality
  issues.
- **Known-bias checklist**: position swap for any pairwise judging; watch verbosity bias; never
  use STT confidence as a quality signal; percent agreement lies when failures are rare — a 92%-
  agreement judge can miss 40% of violations, so spot-check ~20 judged calls by hand after any
  judge change rather than trusting agreement numbers.

## What Weave gives us / what we build

| Need | Weave gives us (verified, SDK 0.53.12) | We build |
|---|---|---|
| Text-tier eval | `weave.Evaluation(dataset, scorers, trials=N)`, published versioned Datasets, compare UI with baseline deltas | Scenario rows, action checker, split judges, pass^k `summarize` |
| Replay grading | `EvaluationLogger` with **official audio media** in `log_prediction`; published-row refs avoid reingestion; auto-aggregation + custom `log_summary` | Per-turn logging in replay_session.py, stereo recorder, VAD metrics, session rollup |
| Audio scoring | Client-side scorers run in our process → can open audio bytes (gpt-audio-mini judge reusable verbatim) | The judge call + ablation validation |
| Trials | `trials=N` runs each row N times, each trial scored | pass^k and Wilson intervals (custom `summarize`; not built in) |
| Comparison/ranking | Compare view (radar, scatter at n=2, dataset-row linking), Leaderboards, SavedViews | Leaderboard spec with our columns; imperative runs comparable via same `name` + different `model` |
| Throughput | `WEAVE_PARALLELISM` (set 1 for replay), `WEAVE_CLIENT_PARALLELISM` + `client.flush()` for audio-upload drain | Flush call + config capture per run |

**Known limits** (all from [weave-evaluations.md](research/weave-evaluations.md)):

- **No audio in Python `Dataset` rows is documented.** Official precedent (OCR cookbook) is
  base64/str or file paths in rows + `preprocess_model_input`; EvaluationLogger media is the
  documented audio path. Keep the 2-row smoke test as a curiosity, build on the documented routes.
- **Leaderboard `LeaderboardColumn` has no `should_minimize`** — a lower-is-better latency column
  may rank backwards; verify in the UI before building reporting around it.
- **Monitors cannot score audio** (project-verified) — the acoustic judge lives client-side in
  evals only; production vocal monitoring stays deactivated.
- **pass^k isn't native** — plain average across trials unless we supply `summarize`.
- **Guardrails (`call.apply_scorer`) are in-band** — banned by the latency rule.

## Sequenced build order

Each step is shippable alone, offline, and verified before the next. (Verification = run it, check
the Weave UI artifact it should produce, and — for scorer steps — the paired probes.)

1. **S — Action checker v2 + trace assertions.** Replace `check_tools` with the typed
   met/partial/not_met checker; add hallucinated-completion, dead-air-around-tool-calls,
   TTS-speakability, `end_call`-ordering checks. Pure Python, no Weave dependency yet.
   *Verify*: runs green on current scenarios; seeded defect transcripts (wrong arg, silent tool
   call, markdown reply) each trip exactly their check.
2. **S — Negatives + channel-damage scenario rows.** Add should-NOT-book scenarios and ~5-per-type
   text-damage variants (garble/substitute/split mid-identifier) with intended+observed text.
   *Verify*: scenario count and tags audit; damage variants fail a deliberately naive agent stub.
3. **M — safety_check v2 as `weave.Evaluation`.** Published Dataset, split cross-family judges
   with code-validated output, three-valued verdicts with N/A out of the denominator, `trials=3`,
   pass^k `summarize`, Wilson intervals in the report, CI gate = critical-violations-zero.
   *Verify*: eval appears in Weave with per-row links; two runs compare cleanly; gate flips on a
   seeded violation.
4. **S — Paired judge probes.** ~6 clean/defect pairs wired as a pytest-style check of the scorer
   suite; required before step 3's judges gate anything.
   *Verify*: all defect labels on-anchor, clean labels unmoved.
5. **M — Graded replay.** EvaluationLogger per session, published-dataset refs, stereo recording,
   per-turn predictions with audio, action-checker + judges + acoustic judge as scorers,
   `log_summary` session score, `flush()`, config + git SHA stamped.
   *Verify*: replay the two existing fixtures (happy_path, frustrated); audio plays in the UI;
   scores land per turn and per session.
6. **M — Interaction metrics from offline VAD.** pyannote over the stereo file: response
   rate/latency, FTO percentiles, scripted barge-in yield/false/missed, dead-air gaps.
   *Verify*: hand-check timings against the stereo WAV for one session; a fixture with a scripted
   mid-TTS interruption produces a yield-latency number.
7. **M — Simulated caller.** The `turn_over`-loop delta: caller LLM + persona schema
   (goal/known_facts/agenda triggers), TTS per persona, END_CALL + max_turns, failure-mode tool
   mocks, critical-vs-diagnostic gating, pinned prompts/seeds. Includes the unauthorized-caller
   (≥3 refusals, zero tools) persona.
   *Verify*: one booking persona reaches a correctly-slotted booking; the refusal persona ends
   with zero tool calls; both graded by the step-5 scorers.
8. **S — Reporting layer.** Leaderboard/SavedView with two-pillar + diagnostic columns (right
   operation/fields/order, requested state, channel repair, speakable language, FTO p95, cost);
   verify the lower-is-better latency column ranks correctly first.
9. **L — Later/optional**: audio perturbation of replay fixtures with τ-Voice's exact parameters
   (accents first — the most damaging factor — then telephony re-encode, noise last), KRR/keyterm
   study, acoustic-judge ablation (promote earlier if the vocal judge's output starts gating
   anything), NISQA.

### Reconciliation with proposal.md's phases

- **Phase 1 (proposals 1, 2, 8) → steps 1–4, reshaped.** Kept: Dataset migration, trials,
  deterministic validators, latency budget. Changed: `check_tools` is *replaced*, not kept — MTVA
  showed tool-name gates saturate (principle 2); the single judge is split into scenario +
  conversation judges on a cross-family model with code-validated citations — none of which the
  proposal had; verdicts gain N/A-out-of-denominator semantics; CI gating narrows to
  critical-violations-zero with Wilson-interval reporting instead of gating pass-rate deltas at
  n=16 (evalgent's statistics). New Phase-1 content the proposal lacked entirely: negatives,
  text-mode channel damage, dead-air and speakability checks, judge probes. The `stt_final_ms`
  split (proposal 8) stays worthwhile but drops out of the critical path — it's diagnosis, not a
  gate; do it opportunistically.
- **Phase 2 (proposals 3, 4, 5, 6) → steps 5–7, two upgrades.** The EvaluationLogger replay plan
  survives intact and is now de-risked: audio media in predictions is officially documented, and
  publish-first row refs (new finding) fix the reingestion cost. New: stereo recording (the
  proposal discarded TTS bytes) as the substrate for proposal 4's turn-taking metrics, and the
  simulated caller (the proposal's #6 next-reply tests pointed this way; the two OpenAI docs
  supplied the full recipe — persona schema, END_CALL, critical gating, failure-mode mocks). The
  proposal's missing-scenario types (silence, angry caller, wrong number, injection) fold into
  steps 2 and 7 as rows/personas rather than a separate build.
- **Phase 3 (proposals 7, 9, 10, 11, 12) → steps 8–9, demoted except reporting.** The leaderboard
  moves up (step 8, cheap once evals exist, with the should_minimize caveat). Judge validation
  moves *earlier* than the proposal's phase-3 slot — probes now precede CI gating (step 4), per
  MTVA. Perturbation keeps τ-Voice's exact parameters and its priority order (accents > turn-
  taking > noise), reversing the proposal's implicit noise-first ordering. KRR and NISQA stay
  last; nothing read since strengthens their urgency.

## Open decisions

1. **Judge model.** Cross-family means non-OpenAI for graded judgments. Candidate: a current
   Claude Haiku/Sonnet-class model (cost vs probe accuracy trade — pick whichever passes the
   step-4 probes at the lower price). Needs an Anthropic API key in the eval environment; the
   deterministic layer and acoustic judge are unaffected. Alternative if a second vendor is
   unwanted: keep OpenAI judges but document the self-preference risk and lean harder on probes.
2. **Gate thresholds.** Proposed: CI hard gate = critical violations zero (deterministic checks +
   zero-tolerance safety criteria) and all judge probes passing; pass^3 and pillar scores
   report-only with Wilson intervals until we have a baseline run history; v2v latency gate = no
   regression vs rolling baseline p95 (which requires agreeing what the baseline window is).
3. **Which tier gates CI vs reports-only.** Proposed: Tier 0 gates every change (minutes, cheap);
   Tier 1 replay runs nightly/on-demand and gates only model/provider swaps (STT/LLM/TTS version
   bumps — evalgent's Tier-3 trigger); Tier 2 sims are discovery/report-only, feeding fixtures
   back into Tiers 0–1. Confirm or adjust.
4. **Smaller calls bundled for sign-off**: freeze 4–5 scenarios + 2 fixtures as a never-edited
   canary set; adopt the one-week SLA for incident → fixture; whether to add the Anthropic
   dependency to `pyproject.toml` now or shell out via env-keyed HTTP in the judge scorer.
