# Changelog

## [1.3.1](https://github.com/queso/promptdiff/compare/v1.3.0...v1.3.1) (2026-12-24)


### Documentation

* add auto-merge rules ([#51](https://github.com/queso/promptdiff/issues/51)) ([0161f2f](https://github.com/queso/promptdiff/commit/0161f2f70de1bb0c97b521de6e159f61b75818ef))

## [1.3.0](https://github.com/queso/promptdiff/compare/v1.2.0...v1.3.0) (2026-12-02)


### Features

* "no artifact" is its own grade outcome; a command grader signals it by exiting 77, and pass rates count graded runs only ([#45](https://github.com/queso/promptdiff/issues/45)) ([52236f9](https://github.com/queso/promptdiff/commit/52236f9f3c79c3376bd221679fc91f89edd7d494))
* allow an empty baseline skill list ([#44](https://github.com/queso/promptdiff/issues/44)) ([da97f84](https://github.com/queso/promptdiff/commit/da97f84ce1ce6e00b05102f81dd72a92b140e840))
* grader file format with test-style assertions and a `promptdiff grade` subcommand ([#45](https://github.com/queso/promptdiff/issues/45)) ([52236f9](https://github.com/queso/promptdiff/commit/52236f9f3c79c3376bd221679fc91f89edd7d494))


### Fixes

* accept "tools": "" in scenario files like --tools "" ([#49](https://github.com/queso/promptdiff/issues/49)) ([bb82dab](https://github.com/queso/promptdiff/commit/bb82dab3fed16f7d5cd7d32c6ce71567b93def03)), closes [#37](https://github.com/queso/promptdiff/issues/37)
* compare on a baseline-only scenario points at `promptdiff measure` ([#45](https://github.com/queso/promptdiff/issues/45)) ([52236f9](https://github.com/queso/promptdiff/commit/52236f9f3c79c3376bd221679fc91f89edd7d494))
* regression on artifact rate; grader files that print while loading ([#47](https://github.com/queso/promptdiff/issues/47)) ([a5d0454](https://github.com/queso/promptdiff/commit/a5d045420a03b330b54e4ec2e6f3577089708abd))


### Documentation

* capture example 07 measure output and cost ([#48](https://github.com/queso/promptdiff/issues/48)) ([b76de58](https://github.com/queso/promptdiff/commit/b76de58416e89fd5ee6b9e91e0238a268038ecc4))

## [1.2.0](https://github.com/queso/promptdiff/compare/v1.1.0...v1.2.0) (2026-09-18)


### Features

* per-turn transcripts (--transcript-out) ([#43](https://github.com/queso/promptdiff/issues/43)) ([e6d00d7](https://github.com/queso/promptdiff/commit/e6d00d71201c3b31349fc156dc82ad5a174a140d)), closes [#39](https://github.com/queso/promptdiff/issues/39)


### Documentation

* six runnable examples with captured output ([#40](https://github.com/queso/promptdiff/issues/40)) ([dddd104](https://github.com/queso/promptdiff/commit/dddd104d4b36584e1ec46adb34107a5ec5603798))

## [1.1.0](https://github.com/queso/promptdiff/compare/v1.0.0...v1.1.0) (2026-08-29)


### Features

* turn caps (--max-turns) and raw per-run results (--raw-out) ([#35](https://github.com/queso/promptdiff/issues/35)) ([e8d0f2c](https://github.com/queso/promptdiff/commit/e8d0f2c4acfa13723b4a96fb99134c4c2df08ad6)), closes [#33](https://github.com/queso/promptdiff/issues/33) [#34](https://github.com/queso/promptdiff/issues/34)

## 1.0.0 — 2026-07-31

First stable release. promptdiff is a Bun CLI for testing whether an LLM
prompt or skill change actually changes behavior — with any model, not just
Claude.

### Commands

- `run` — one bounded model invocation with an agent file and optional skills
- `compare` — N-run baseline-vs-proposed comparison with deterministic
  grading, pass-rate assertions, and honest statistics
- `measure` — single-arm characterization: per-case pass rates, no
  comparison semantics (#18)
- `calibrate` — measure a judge rubric's accuracy against labeled fixtures
  before it is trusted to grade anything (#21/#22)

### Runners

- `claude-p` (default): headless Claude Code — tools, artifact sandboxes,
  skill-registry install testing, explicit budget-abort errors (#3)
- `openai`: any OpenAI-compatible endpoint (OpenAI, ollama, vLLM, llama.cpp,
  OpenRouter) — vision inputs, `requestParams` passthrough, transient-failure
  retries with backoff (#17), and usage-based cost accounting so
  `maxBudgetUsd` enforces (#20)
- Per-arm model/runner/endpoint for model-vs-model comparisons, with
  cross-runner caveats surfaced in the summary

### Graders

- `text` — contains / notContains / regex over the final output
- `command` — shell exit codes in the per-run sandbox, with
  `$PROMPTDIFF_OUTPUT_FILE` for completion-style runs
- `json` — path assertions over the last balanced JSON value (#19)
- `judge` — LLM judge with a rubric, labeled calibration fixtures, and a
  refuse-to-grade gate on per-class accuracy (#21/#22)

### Trustworthy receipts

- Template rendering (`render.vars`, `--var`) so scenarios test the prompt
  files that actually ship (#15)
- Sampling-noise labels via exact Fisher tests (#13)
- `productionModel` divergence warnings (#14)
- Grader evidence for failing runs in the summary (#4)
- `--report ndjson` append-only run history (#11)
- `--receipts` content-addressed eval receipts keyed on prompt hashes (#10)
- `--cache` opt-in baseline-arm caching keyed on content (#12)
