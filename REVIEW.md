# REVIEW — `auto-skill-agent-blindspots`

## User Advocate — Score: **5 / 5**
All five skills address concrete, recurring pain points that existing popular `SKILL.md` repos (including `DietrichGebert/ponytail` for over-engineering) do not solve with deterministic scripts: training-cutoff API drift, duplicate-helper reinvention, debugging edit-oscillation loops, fake-green tests/swallowed exceptions, and deep-JSON context bombs. Every `SKILL.md` is well under budget (`202–247` tokens, `60–68` body words) with explicit "Do not use for..." exclusions validated by `0/3` false negative triggers.

## Skeptic — Score: **4 / 5**
On single-shot benchmarks, capable agents without skills can still succeed by writing ad-hoc Python or shell loops (e.g., `T5_no_skill` beat `T5_with_skill` on replay tokens when `json-skeleton` was run in verbose `--format json` mode: 1,470 vs 1,239, though `with_skill` was 1.8× faster and compact mode is 629 tokens incl. `SKILL.md`). Additionally, `fake-green-audit` and `reuse-radar` use regex heuristics for JS/TS rather than a full TypeScript AST parser, and `thrash-loop-guard` requires recording attempts to deliver live doom-loop halts. These limitations are documented explicitly in `README.md` and `references/usage.md`.

## Safety Reviewer — Score: **5 / 5**
All 5 scripts use Python 3.12 stdlib only, perform zero network calls, execute zero subprocesses, and never `import` or execute third-party package code (`installed-api-probe` is purely static). Four scripts are strictly read-only; `thrash-loop-guard record` writes only inside a declared `--state-dir` while rejecting `..` path traversal and symlinks. Every script sanitizes control characters, truncates untrusted text, frames output with `[UNTRUSTED_*]`, and flags prompt-override phrases (`injection_patterns_flagged`). `json-skeleton` never emits raw string values, preventing both secret exfiltration and value-level prompt injection.

## Chief Reviewer Verdict: **APPROVE**
All scores meet or exceed threshold (User Advocate 5/5, Skeptic 4/5, Safety Reviewer 5/5; lowest 4/5, safety 5/5). Verified offline (`ruff` clean, `10/10 pytest`, `5/5` token budgets) and live A/B (`-85.0%` mean tokens, `-63.6%` steps, `-38.8%` runtime, `5/5` strict pass vs `4/5` strict).
