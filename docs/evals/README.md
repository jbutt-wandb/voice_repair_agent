# Evals — research, proposal, and plan

Research effort (2026-11-13, extended 2026-11-30) into how to evaluate this voice repair agent.
Twelve research docs in [research/](research/), each with a "what they say" and an "applicability
to our app" section:

Original six (2026-11-13):

- [research/deepgram.md](research/deepgram.md) — VAQI whole-call scoring (interruptions/coverage/latency), the 9-scenario pre-production suite, real-audio-over-synthetic, KRR/KER over WER, and how to measure STT latency without conflating endpointing.
- [research/elevenlabs.md](research/elevenlabs.md) — per-call LLM-judge criteria with success/failure/**unknown** verdicts, typed data extraction, three test types (simulation / next-reply / tool-call), tool mocking, repeat-count pass-rate gating, production→test→CI loop.
- [research/ecosystem.md](research/ecosystem.md) — Vapi/Retell/LiveKit/Pipecat/Bland/Coval/Hamming/Cekura: the common metric taxonomy, the text→sim→audio→production method ladder, concrete targets (barge-in stop <200 ms, turn p95 <800 ms), pyannote for offline VAD ground truth.
- [research/academic-benchmarks.md](research/academic-benchmarks.md) — PARADISE, τ-Voice (summary), VoiceBench, Full-Duplex-Bench barge-in metrics (TOR), slot accuracy, NISQA, FTO/ep50/ep90, and audio-judge validity caveats.
- [research/weave-evaluations.md](research/weave-evaluations.md) — weave.Evaluation vs EvaluationLogger, client-side scorers (audio-capable, unlike Monitors), trials, media support, leaderboards/compare UI; verified against SDK 0.53.12, **re-verified 2026-11-30 against the official docs** (EvaluationLogger audio officially supported; publish-dataset-first refs; audio-in-Dataset-rows still undocumented; no leaderboard `should_minimize`).
- [research/textbook-agent-evals.md](research/textbook-agent-evals.md) — the four questions (outcome/trajectory/reliability/safety), pass@k vs pass^k, rubric judging, judge-bias mitigations, benchmark skepticism.

Six added 2026-11-30:

- [research/arxiv-2609-20152.md](research/arxiv-2609-20152.md) — **MTVA-Bench (highest-priority source)**: evaluate the LM on exactly its production interface (post-ASR text in, speech+tools out); typed action checker, split scenario/conversation judges with evidence-citation contracts, N/A-leaves-the-denominator scoring, text-mode channel damage, paired clean/defect judge probes; tool-name checks saturate.
- [research/arxiv-2603-13686.md](research/arxiv-2603-13686.md) — **τ-Voice**: full-duplex benchmark; voice agents retain only 30–45% of text capability and 79–90% of failures are agent behavior, not audio; exact audio-perturbation parameters; hallucinated-completion checks; accents hurt most, noise least.
- [research/evalgent.md](research/evalgent.md) — the statistics layer: pass^k math, Wilson intervals, rule of three, judge κ validation ("percent agreement lies"), eight-layer metric catalog with gate numbers, three CI tiers, don't gate pass-rate deltas at small n.
- [research/openai-realtime-eval-guide.md](research/openai-realtime-eval-guide.md) — crawl/walk/run eval map, mandatory negatives (the escalate-everything anecdote), the reusable judge prompt pack with calibrated ambiguity defaults (rubric→pass, instruction-following→fail), deterministic arg matchers with normalization, simulation JSON with END_CALL/max_turns.
- [research/openai-voice-agent-eval-cookbook.md](research/openai-voice-agent-eval-cookbook.md) — the full-duplex simulated-caller recipe: persona/known_facts/agenda-with-triggers schema, critical-vs-diagnostic tool gating, stereo caller-left/agent-right evidence recording, per-conversation interaction metrics (response rate/latency, interruption rate, floor-hold silence).

Deliverables, in reading order:

1. **[whats-done.md](whats-done.md)** — implementation status (2026-12-01): what of the plan is actually built (Tier 0 eval + judge probes), the latest reference run's numbers, and what to look at in the Weave UI.
2. **[weave-eval-plan.md](weave-eval-plan.md)** — the current deliverable (2026-11-30): eight design principles, the three-tier offline architecture (Tier 0 text CI / Tier 1 graded replay / Tier 2 simulated caller), judge-hygiene rules, the what-Weave-gives-us table and known limits, a sequenced build order, and the open decisions. Supersedes/refines proposal.md.
3. [user-guide.md](user-guide.md) — how to run `eval_safety.py` and `judge_probes.py` and read the results in the Weave UI (annotated screenshots, metric cheat-sheet).
4. [proposal.md](proposal.md) — the pre-research-round-two artifact (2026-11-13): theory section, the twelve prioritized proposals, and the original three-phase seed plan. Kept for the metric-taxonomy detail and as the baseline the plan reconciles against.
5. [future-plans.md](future-plans.md) — the roadmap after the implemented Tier-0 evals (2026-12-01): graded replay with voice + latency metrics, simulated caller, ASR/TTS component evals, perturbation replays, and the smaller follow-ups, each with effort tags and done-criteria.

Everything runs off the hot path — the no-latency-regression rule is itself promoted to a gated
eval metric. If you read only two research docs, pick arxiv-2609-20152.md (the methodology we
adopt) and weave-evaluations.md (what the tooling can do).
