# W&B Weave Evaluations — framework research

Researched 2026-11-13 against docs.coreweave.com/weave (identical content served at docs.wandb.ai/weave);
re-verified 2026-11-30 against the official docs — note that `weave-docs.wandb.ai` and `docs.wandb.ai/weave`
now both 301-redirect to `docs.coreweave.com/weave`, so the host used here *is* the canonical official source.
Project SDK: weave **0.53.12** (verified locally: exports `Evaluation`, `EvaluationLogger`, `Dataset`, `Scorer`, `Audio`, `Content`, `SavedView`, `Monitor`, `Leaderboard` via `weave.flow.leaderboard`; pinned as `weave>=0.53.12` in pyproject.toml, resolved to 0.53.12 in uv.lock).

## What they say

### weave.Evaluation — the declarative API
- Shape: `weave.Evaluation(dataset=..., scorers=[...], trials=N, preprocess_model_input=fn, evaluation_name=...)`; run with `asyncio.run(evaluation.evaluate(model_or_op))` ([evaluations](https://docs.coreweave.com/weave/guides/core-types/evaluations)). Verified field list on 0.53.12: `name, description, dataset, scorers, preprocess_model_input, trials, metadata, evaluation_name`.
- The "model" is either a `weave.Model` subclass with a `@weave.op predict()` method or any plain `@weave.op` function ([evaluations](https://docs.coreweave.com/weave/guides/core-types/evaluations)).
- `trials=N` runs each dataset example N times; `preprocess_model_input` transforms a row before it reaches the model ([evaluations](https://docs.coreweave.com/weave/guides/core-types/evaluations)).
- Examples run in parallel, `WEAVE_PARALLELISM` env var (default 20; set 1 for sequential) controls concurrency ([env-vars](https://docs.wandb.ai/weave/guides/core-types/env-vars)).

### Scorers — how they receive inputs/outputs
- Function scorers: `@weave.op` functions returning a dict. The `output` parameter receives the model output; **any other parameter name is auto-matched to a dataset column of the same name** ([scorers](https://docs.coreweave.com/weave/guides/evaluation/scorers)).
- Class scorers: subclass `weave.Scorer`, implement `@weave.op score(...)` returning a dict; `column_map={scorer_arg: dataset_column}` handles name mismatches ([scorers](https://docs.coreweave.com/weave/guides/evaluation/scorers)).
- Async is first-class: scorers and model ops can be `async def`; scorers "run asynchronously after the main operation completes" ([scorers](https://docs.coreweave.com/weave/guides/evaluation/scorers)).
- Aggregation: `auto_summarize` averages/aggregates per return type; override `summarize(score_rows) -> dict` for custom rollups ([scorers](https://docs.coreweave.com/weave/guides/evaluation/scorers)).
- Built-ins (`pip install weave[scorers]`, Python only): HallucinationFree, Summarization, OpenAIModeration, EmbeddingSimilarity, ValidJSON/XML, Pydantic, RAGAS ContextEntityRecall/ContextRelevancy — LLM-judge ones call out via litellm/OpenAI **from your process** ([builtin scorers](https://docs.coreweave.com/weave/guides/evaluation/builtin_scorers)). Nothing audio-specific among them.

### Client-side vs server-side execution (key distinction)
- Evaluations and their scorers are ordinary Python running wherever you call `evaluate()` — i.e., client-side; results are logged to Weave. The docs' server-side alternative, a "remote scorer," is explicitly "a scorer that runs on your infrastructure instead of inside W&B Weave" and "runs only through a monitor" — confirming Monitors are the server-side path and evals are not ([remote scorers](https://docs.wandb.ai/weave/guides/evaluation/remote-scorers)).
- Monitors: server-side LLM judges that passively sample production traces; the judge is sent a text prompt built from the turn (optionally tool calls); no media/audio input capability is documented ([custom monitors](https://docs.coreweave.com/weave/guides/evaluation/custom-monitors)). **Project-verified fact: Weave Monitors cannot read `weave.Audio` inputs** — consistent with the docs describing text-only judge context. Client-side eval scorers do not share this limit: your scorer code can open the audio bytes itself.
- Guardrails are the other client-side hook: `call.apply_scorer(scorer)` runs a scorer inline on a live call, "in real time before outputs reach users" — i.e., on the hot path ([guardrails](https://docs.coreweave.com/weave/guides/evaluation/guardrails_and_monitors)).

### EvaluationLogger — the imperative API
- For systems that aren't a callable function (e.g., a live WebSocket session): `EvaluationLogger(model="...", dataset="...")` where model/dataset are strings **or dicts with metadata** (full 0.53.12 signature, verified locally: `name, model: Model|dict|str, dataset: Dataset|list[dict]|str, eval_attributes: dict, scorers: list[str], trace_scores: bool = True` — a real `weave.Dataset` object is accepted too); then per example `pred = log_prediction(inputs=..., output=...)`, `pred.log_score(scorer="name", score=val)`, `pred.finish()`, and finally `eval_logger.log_summary({...})` for eval-level aggregates ([evaluation_logger](https://docs.coreweave.com/weave/guides/evaluation/evaluation_logger)).
- No predefined Dataset/Scorer objects needed; you decide what counts as an example and a score. Context-manager form (`with log_prediction(...) as pred:`) and one-shot `log_example(inputs, output, scores)` exist in Python ([evaluation_logger](https://docs.coreweave.com/weave/guides/evaluation/evaluation_logger)).
- **Rich media works in logged predictions**: docs show PIL images as inputs and audio objects as outputs of `log_prediction` ([evaluation_logger](https://docs.coreweave.com/weave/guides/evaluation/evaluation_logger)).
- Initialize the logger before LLM calls so token/cost usage is captured; after `finish()` no more scores can be added ([evaluation_logger](https://docs.coreweave.com/weave/guides/evaluation/evaluation_logger)).

### Datasets and media
- `weave.Dataset(name=..., rows=[{...}])`; publish with `weave.publish(dataset)`; new versions on edit; rows can come from traced calls or DataFrames; UI row editing supported ([datasets](https://docs.coreweave.com/weave/guides/core-types/datasets)).
- The Dataset page is silent on media in rows and on size limits ([datasets](https://docs.coreweave.com/weave/guides/core-types/datasets)). The media guide covers audio in trace I/O — mp3/wav/flac/ogg/m4a, `wave.Wave_read` return values, and the `Annotated[bytes, Content]` pattern — and says audio renders playable in the trace UI, but doesn't address dataset rows ([media](https://docs.coreweave.com/weave/guides/core-types/media)). `weave.Audio` exists as a class in SDK 0.53.12 (and is already used in this repo's `server/weave_trace.py`), so passing it through eval inputs/outputs serializes like any traced media; treat media-in-`Dataset`-rows as unverified until tested.
- No documented per-payload size limit; billing docs only define "ingested bytes" (free academic tier example: 25 GB/mo ingestion) ([ingestion FAQ](https://docs.wandb.ai/support/weave/articles/how-is-weave-data-ingestion-calculated)). Large non-dict outputs may be truncated unless returned as dicts/known types.
- The [audio cookbook](https://docs.coreweave.com/weave/reference/gen_notebooks/audio_with_weave/) traces OpenAI Realtime API voice conversations (per-event `@weave.op`s buffering audio deltas into WAV via `io.BytesIO`, returning `wave.open(...)` handles) — a tracing demo; it contains **no audio evaluation/scorer example**. No audio-eval cookbook was found anywhere in docs or the wandb/weave repo.

### Results UI: comparison, leaderboards, saved views
- Each eval gets a page with per-example rows; "Compare" opens a comparison view: Summary tab (radar chart + per-metric bar/coverage charts, baseline deltas as colored badges) and Dataset results tab (per-example table: input alongside each eval's output and scores; click a row for side-by-side detail; two scatter plots for divergence-hunting when comparing exactly 2 evals; brush to filter) ([compare_evals](https://docs.coreweave.com/weave/guides/evaluation/compare_evals)). Leftmost eval is baseline by default; 2+ evals comparable; Weave warns on dataset/scorer inconsistencies between runs.
- Leaderboards rank models across evaluations: `leaderboard.Leaderboard(columns=[LeaderboardColumn(evaluation_object_ref=..., scorer_name=..., summary_metric_path="mean")])`, published via `weave.publish` or built in the UI ([leaderboards](https://docs.coreweave.com/weave/guides/core-types/leaderboards)).
- Saved views persist filters/sorts/columns for Traces **and Evals** tables, via UI or `weave.SavedView()` in Python ([saved views](https://docs.coreweave.com/weave/guides/tools/saved-views)).

## Applicability to our app

- **EvaluationLogger is the right primitive for pipeline-level evals.** Our "model" is a live WebSocket session (replay harness feeding recorded caller audio through the real mic path), not a function `weave.Evaluation` can call. Pattern: one `EvaluationLogger` per replay run, one `log_prediction` per voice turn (inputs = caller audio + transcript, output = agent transcript + TTS audio), `log_score` for each judge, `log_summary` with session-level metrics (latency percentiles, booking success).
- **weave.Evaluation fits the text-level layer.** `scripts/safety_check.py`'s 16 scripted conversations map cleanly: `Dataset` rows = scripted conversations + expectations, model = an op wrapping the LLM/tool loop (no STT/TTS), scorers = the existing LLM judge split into named `@weave.op` scorers. `trials=N` gives repeat-sampling for flaky judge/LLM nondeterminism; results land in the comparison UI instead of pass/fail stdout.
- **Audio scoring must be client-side — and can be.** Confirmed: eval scorers run in our process, so the acoustic judge (gpt-audio-mini forced tool call) can be reused verbatim as a scorer that receives `weave.Audio`/bytes. This sidesteps the project-verified Monitor limitation (server-side judges are text-only).
- **Latency as a scorer, not just a log.** Per-turn latency JSON (stt_final_ms, llm_ttft_ms, tts_ttfb_ms, voice-to-voice) can be logged via `log_score`/`log_summary`, giving regression comparison across runs in the eval UI — enforcing the "never regress voice-to-voice latency" rule as a gated metric.
- **Zero hot-path risk.** Evals run offline against the replay harness or scripted text runs; nothing executes inside the live call. Avoid `call.apply_scorer` guardrails — they are explicitly in-band.
- **Media in eval tables**: playable audio in prediction inputs/outputs is documented for EvaluationLogger; audio inside `weave.Dataset` rows is undocumented — before building the golden dataset, run a 2-row smoke test; fallback is storing audio file refs/paths in rows and loading in `preprocess_model_input`.
- **Throughput/limits**: set `WEAVE_PARALLELISM=1` (or low) for replay evals — real-time-paced WebSocket sessions shouldn't run 20-wide against the dev server. No hard payload cap documented, but audio counts against ingestion quota; our ~16 kHz mono turns are small (~32 KB/s).
- **UI wiring**: publish a Leaderboard over (safety score, acoustic-frustration rate, p50 voice-to-voice) and a SavedView on the Evals tab filtered to CI runs; use compare-evals scatter plots to find turns where a model change moved latency or judge scores.
- **Version note**: all APIs above (`Evaluation.trials`, `EvaluationLogger`, `weave.Audio`, `SavedView`) verified present in the pinned SDK 0.53.12.

## From the official docs (2026-11-30)

Re-read of the official Weave evaluation docs (canonical host `docs.coreweave.com/weave`; `weave-docs.wandb.ai`
and `docs.wandb.ai/weave` 301 there). Everything in "What they say" above held up; this section adds what the
official pages document beyond it, plus local verification against the pinned SDK 0.53.12.

### Evaluation API surface (exact)
- Python `weave.Evaluation(dataset, scorers, evaluation_name=..., trials=N, preprocess_model_input=fn)`;
  `dataset` is a `Dataset` **or a plain list of dicts**; run via `asyncio.run(evaluation.evaluate(model))`.
  A per-run display name can be set at call time: `evaluation.evaluate(model, __weave={"display_name": "..."})`
  (`evaluation_name` names the Evaluation *object*, `display_name` names the run) ([evaluations](https://docs.coreweave.com/weave/guides/core-types/evaluations)).
- Model = `weave.Model` subclass with `@weave.op predict()` or any plain `@weave.op` function (confirmed).
- TypeScript differs: `new Evaluation({id, dataset, scorers, columnMapping})` and `nTrials` is passed to
  `evaluate()`, not the constructor. Python-only features keep accumulating (see scorers/datasets below).

### EvaluationLogger (imperative) — full surface
- Verified 0.53.12 signature: `EvaluationLogger(name=None, model: Model|dict|str=None, dataset: Dataset|list[dict]|str=None, eval_attributes=None, scorers: list[str]=None, trace_scores=True)` — so it accepts a **published `weave.Dataset` object**, not just strings.
- Methods: `log_prediction(inputs, output)` → pred with `log_score(scorer=, score=)` / `finish()`;
  context-manager form where you assign `prediction.output = ...` inside the `with` block (finish is automatic);
  one-shot `log_example(inputs, output, scores)` (Python only); `log_summary({...})` — Weave **auto-aggregates
  the per-prediction scores** and merges your custom dict on top ([evaluation_logger](https://docs.coreweave.com/weave/guides/evaluation/evaluation_logger)).
- Timing rule restated verbatim: "To capture token usage and cost for LLM calls … initialize EvaluationLogger
  before any LLM invocations." After `finish()` no more scores on that prediction.
- **Comparison story for imperative evals**: log multiple runs with the same `name`/dataset but different
  `model` values, then multi-select in the Evals tab → Compare — imperative evals land in the same compare UI
  as declarative ones.
- **Dataset dedup/linking (new, important)**: "When you pass raw datasets as inputs to `log_prediction`,
  Weave reimports the data with every evaluation run… To avoid this duplication, publish your dataset to Weave
  before running any evaluations, then pass the published dataset's rows as inputs. Weave resolves references
  to published rows using internal references instead of reimporting the data" — and you get "the same linked
  experience as the standard Evaluation framework, where each prediction links back to a specific dataset row."
  Directly applicable to replay evals: publish the golden session dataset once, iterate rows, pass each
  published row as `inputs`.

### Scorer rules (confirmed + sharpened)
- Function scorers: `@weave.op`, must return a dict, "need to have an **output** keyword argument; the other
  arguments… are taken from the dataset examples" (auto column matching). **`column_map` is class-scorer-only**
  — function scorers must name args after columns ([scorers](https://docs.coreweave.com/weave/guides/evaluation/scorers)).
- Class scorers: subclass `weave.Scorer`, `@weave.op score(self, output, <columns>) -> dict`,
  `column_map={scorer_arg: dataset_column}` at init. Override `summarize(score_rows)` for custom rollups;
  default is `auto_summarize` by return type (TS has no custom summarize).
- `call.apply_scorer(scorer)` is the per-call/guardrail path (async, via `op.call()`) — still in-band; avoid.
- LLM-judge prompt templates (monitors/judges) support `{output}`, `{inputs}` (JSON dict of all inputs), and
  per-argument variables — still text-only on the server side.

### Built-in scorers worth knowing (two families now)
- LLM/litellm judges (`pip install weave[scorers]`, Python only): `HallucinationFreeScorer`,
  `SummarizationScorer`, `OpenAIModerationScorer`, `EmbeddingSimilarityScorer`, `ValidJSONScorer`,
  `ValidXMLScorer`, `PydanticScorer`, RAGAS `ContextEntityRecallScorer`/`ContextRelevancyScorer` — model via
  `model_id`, calls out from our process. Confirmed: **no audio/multimodal scorer exists**.
- **Local SLM scorers (not in the earlier note)**: `WeaveToxicityScorerV1`, `WeaveBiasScorerV1`,
  `WeaveHallucinationScorerV1`, `WeaveContextRelevanceScorerV1`, `WeaveCoherenceScorerV1`,
  `WeaveFluencyScorerV1`, `WeaveTrustScorerV1` (composite), `PresidioScorer` (PII). Small models auto-downloaded
  from W&B Artifacts on instantiation; GPU recommended, CPU works; Python only; offline-friendly (no external
  LLM call) ([local scorers](https://docs.coreweave.com/weave/guides/evaluation/weave_local_scorers)).
  Candidates for us: ToxicityV1/PresidioScorer on agent transcripts as cheap deterministic-ish gates;
  all text-only.

### Datasets: versioning, publishing, construction helpers
- `weave.publish(dataset)`; UI edits (pencil icon) publish a **new version**; auto-assigned immutable `id`
  column per row; names restricted to letters/numbers/hyphens/underscores, must start alphanumeric.
- Constructors confirmed in docs **and** present in 0.53.12 (verified locally): `Dataset.from_calls([...])`
  (build from traced calls — the "failures become fixtures" loop), `Dataset.from_pandas(df)` / `to_pandas()`,
  `Dataset.from_hf()` (`weave[huggingface]`; uses train split of a DatasetDict with a warning),
  `dataset.select([indices])`. Access via `weave.ref('name').get().rows[i]['col']`.
- The Datasets page remains **silent on media in rows and on any size/row limits** — unchanged from the
  earlier research.

### Trials semantics
- `trials=N` on the Evaluation object (Python) runs each example N times; every trial is scored and appears
  as its own prediction, aggregates average across trials. TS: `nTrials` at `evaluate()` time. No docs on
  per-trial seeds or pass^k aggregation — pass^k must be computed in a custom `summarize`.

### Media handling (the audio answer, as of 2026-11-30)
- The media guide is now organized around the **`Content` annotation system**: `Annotated[bytes, Content]` or
  `Annotated[str, Content]` (file path) on op params/returns; audio formats mp3/wav/flac/ogg/m4a; also video
  (mp4), PDFs/CSV/Markdown/JSON/XML, HTML. `Content.from_path/from_bytes/from_text/from_base64`, optional
  `metadata={...}`. Audio renders as an inline player with waveform + download. `weave.Content` exists in
  0.53.12 (verified locally); `weave.Audio` still works but Content is the documented direction
  ([media](https://docs.coreweave.com/weave/guides/core-types/media)).
- **EvaluationLogger media is explicitly official**: "Inputs, outputs, and scores can include rich media such
  as images, videos, audio, or structured tables." The Python example logs a PIL image and a `wave.open()`
  (`wave.Wave_read`) object in both `inputs` and `output` of `log_prediction`; the TypeScript example even puts
  `weave.weaveAudio({data: fs.readFileSync('sample1.wav')})` **inside its dataset rows**
  ([evaluation_logger](https://docs.coreweave.com/weave/guides/evaluation/evaluation_logger)).
- **Audio in Python `weave.Dataset` rows: still not documented.** No page shows `weave.Audio`/`Content` inside
  `Dataset(rows=...)`. The only official multimodal *Evaluation* example (the OCR/VLM cookbook) stores images
  in dataset rows as **base64 strings** (`image_base64` column) and passes them through to the model and scorers
  as plain strings ([ocr cookbook](https://docs.coreweave.com/products/wandb/weave/cookbooks/ocr-pipeline)) —
  i.e., the official precedent is encode-to-string or path + `preprocess_model_input`, not media objects in rows.
  The 2-row smoke test remains the way to find out if media objects happen to serialize.
- Limits/quotas: nothing new. No documented payload cap; ingestion billed as "bytes Weave receives, processes,
  and stores"; no dataset row/size limits anywhere.

### Compare / leaderboards / saved views (workflow detail)
- Compare: Evals tab → check 2+ evals → Compare. Baseline = leftmost, reassignable via "Make baseline";
  "Diff only" filter; properties table shows model + **dataset versions** per eval; inline warnings "Dataset
  inconsistency detected" / "Scoring inconsistency detected" when runs differ; the per-example Dataset-results
  tab **requires shared dataset rows** (another reason to publish one golden dataset and reuse the ref);
  scatter plots only when comparing exactly 2 ([compare_evals](https://docs.coreweave.com/weave/guides/evaluation/compare_evals)).
- Leaderboards: `LeaderboardColumn(evaluation_object_ref, scorer_name, summary_metric_path)` (no
  `should_minimize` documented — a "lower is better" latency column may rank backwards; verify in UI),
  `weave.publish(spec)`; creation via UI or Python only.
- SavedView methods documented: `add_filter/filter_op/remove_filter(s)/set_columns/add_column/sort_by/save/
  get_calls(limit, offset)/to_grid().show()`; applies to Traces **and** Evals tables.
- Pairwise evaluation (support FAQ): recommended pattern is a class scorer that calls
  `apply_model_async()` on the *other* model inside `score()` and returns a relative verdict
  (`{"primary_is_better": bool, "reason": ...}`) — relevant if we ever do pairwise judge comparisons of
  prompt variants ([pairwise FAQ](https://docs.coreweave.com/support/weave/articles/what-is-pairwise-evaluation-and-how-do-i)).

### Performance knobs (new)
- `WEAVE_PARALLELISM` (default **20**, set 1 for sequential replay evals) — confirmed.
- **`WEAVE_CLIENT_PARALLELISM`** env var or `weave.init(..., settings={"client_parallelism": 100})` plus
  `client.flush()` after the eval: the official fix for long post-eval "clean-up" hangs while background
  uploads (e.g., our audio payloads) drain ([long eval clean-up](https://docs.coreweave.com/support/weave/articles/long-eval-clean-up-times)).
  Directly relevant: audio-heavy replay evals should `flush()` before process exit.
- Other env vars: `WEAVE_DISABLED`, `WEAVE_RETRY_MAX_ATTEMPTS` (3), `WEAVE_RETRY_MAX_INTERVAL` (300 s),
  `WEAVE_MAX_CALLS_QUEUE_SIZE` (100000).

### Proposal open questions — resolved or not
- **Audio in `weave.Dataset` rows (proposal §B, phase-1 smoke test)**: *not resolved as supported.* Official
  docs still never show media objects in Python Dataset rows; the official multimodal-eval cookbook deliberately
  uses base64 strings instead. Keep the 2-row smoke test; the documented-safe designs are (a) base64/str or file
  paths in rows + `preprocess_model_input`, or (b) EvaluationLogger with media in `log_prediction` inputs/outputs.
- **EvaluationLogger media (proposal #3 replay harness)**: *resolved, yes.* Rich media in prediction
  inputs/outputs/scores is explicitly documented for Python (PIL + `wave.Wave_read` example). Caller audio in,
  TTS audio out is the documented pattern.
- **Dataset reuse/dup cost for imperative evals**: *resolved.* Publish the dataset first and pass published
  rows to `log_prediction` — no reingestion, and per-prediction row links light up the compare UI's
  Dataset-results tab.
- **Imperative evals in the compare UI**: *resolved.* Same `name` + different `model` across runs → comparable.
- **pass^k via `trials`**: *partially.* `trials=N` gives N scored runs per example, but aggregation is a plain
  summary average — pass^k needs a custom `summarize` on the scorer.
- **Latency-as-ranked-metric on a leaderboard**: *caveat found.* No `should_minimize` on `LeaderboardColumn`
  in the docs — check whether the UI lets a lower-is-better column rank correctly before building proposal #11
  around it.
- **Audio scorers**: *confirmed absent.* Neither built-in nor local-SLM scorer families touch audio; the
  gpt-audio-mini judge as a custom client-side scorer remains the only route (unchanged conclusion).
