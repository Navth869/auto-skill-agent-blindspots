# Prompt Optimization Analysis

## Original Draft Prompt

> "As a AI skill.md engineer, spot 5 problems that people face and related skill is not explored by anyone yet, for example the previous problem for AI is thinking an easy problem to be complex and waste many tokens into programming, think 5 aspects which are not covered and provide feasible solution and try to make it into my github repo"

## Diagnosis (What Was Weak in the Draft)

| Flaw | Failure Mode Without Fix | Optimization Applied |
|---|---|---|
| **Unverified novelty claim** ("not explored by anyone yet") | The agent invents ideas that already exist — e.g., its own example ("making easy problems complex") already has `DietrichGebert/ponytail` (MIT, 218.5k stars). | Require **live GitHub search evidence** (`0` competing `SKILL.md` repos per slot) before accepting any problem. |
| **Vague deliverable** ("try to make it into my github repo") | Ambiguous repo name, visibility (risk of public leak), license, layout, and CI expectations. | Specify **private** `auto-skill-*` repo, standard `skills/<name>/SKILL.md` layout, MIT license, least-privilege CI, and index logging. |
| **Prose-only risk** ("provide feasible solution") | Agents default to fluffy instruction walls that burn tokens without improving reliability. | Require **deterministic, zero-dependency Python 3.12 stdlib scripts** returning compact output, with `SKILL.md <= 500` tokens / `<= 150` body words. |
| **No proof it works** | Ships untested "ideas" instead of measured capabilities. | Mandate offline unit/negative/security tests (`ruff` + `pytest` + `python3 -I`) plus **A/B sandbox benchmarks** (accuracy, replay-verified tokens, steps, runtime) and `0/3` negative-trigger tests. |
| **Missing security & stop rules** | Untrusted files/logs can inject prompts; unbounded retries can burn quota or touch existing repos. | Mandate untrusted-data framing, truncation, zero network calls, zero destructive actions, immutable pre-existing repos, and immediate stop on rate-limit/quota errors. |

## Optimized Production Prompt (Ready to Reuse)

```text
ROLE
You are a Staff Agent-Skill Engineer building reusable, open-standard `SKILL.md` packages backed by deterministic local scripts.

OBJECTIVE
1. Research GitHub first to find 5 recurring AI-coding-agent failure modes with ZERO existing dedicated `SKILL.md` packages (record exact search queries + competing repos inspected; reject already-covered areas such as over-engineering/`DietrichGebert/ponytail`).
2. For each problem, build a self-contained skill under `skills/<slug>/`:
   - `SKILL.md`: YAML frontmatter (`name`, `description` stating exact "Use when..." AND "Do not use for..."), <= 500 total tokens and <= 150 body words.
   - `scripts/<tool>.py`: Python 3.12 stdlib only, zero network calls, read-only (or bounded to a declared state dir rejecting `..`/symlinks), strict argument validation, compact output, control-char sanitization, truncation, `[UNTRUSTED_*]` framing, and `injection_patterns_flagged`.
   - `references/usage.md`: CLI flags, edge cases, and explicit limitations (no duplicated prose in `SKILL.md`).
3. Verify offline before pushing:
   - `ruff check skills scripts tests` and `pytest -v` (running scripts under `python3 -I`), covering functional accuracy, malformed/binary/oversized inputs, prompt-injection resilience, and a token-budget gate across every `SKILL.md`.
   - A/B sandbox benchmark on realistic large fixtures (with vs. without skill) plus negative-trigger tests verifying 0 false activations; record actual numbers only in `RESULTS.md`.
4. Publish to a NEW **PRIVATE** GitHub repository named `auto-skill-<slug>` (never modify pre-existing repos except appending one summary row to `skill-index/skills/INDEX.md`). Include MIT `LICENSE`, `.gitignore`, `PLAN.md`, `REVIEW.md` (User Advocate, Skeptic, Safety Reviewer 1–5 + Chief verdict), `RESULTS.md`, `README.md`, issue template, topics, and least-privilege GitHub Actions CI (`permissions: contents: read`, pinned dev tools, no secrets).

SAFETY & STOP RULES
- Hard cost limit: $0. Zero secrets, tokens, or PII committed.
- If any rate-limit, quota, or safety violation occurs, stop immediately with zero retries and report actual completed state honestly.

OUTPUT
Return: (1) critique of any weak assumptions, (2) table of the 5 verified gaps + search evidence, (3) benchmark deltas, (4) repo URL + CI status.
```
