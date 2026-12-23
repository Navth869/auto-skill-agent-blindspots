# auto-skill-agent-blindspots

Five unexplored, script-backed reusable agent skills (`SKILL.md` open standard) targeting recurring AI-coding-agent failure modes that had **zero competing dedicated `SKILL.md` packages** on GitHub as of 2026-12-23 (distinct from over-engineering/YAGNI, already covered by `DietrichGebert/ponytail`).

## Included Skills

| Skill | Unexplored Problem | Script (Python 3.12 stdlib) | Entry Tokens |
|---|---|---|---:|
| [`installed-api-probe`](skills/installed-api-probe/SKILL.md) | Training-cutoff API drift (guessing outdated package APIs) | `probe_installed_api.py` (static `.d.ts` + Python AST; never imports pkg) | `224` |
| [`reuse-radar`](skills/reuse-radar/SKILL.md) | Wheel-reinvention & codebase reuse blindness | `find_reusable.py` (synonym-expanded repo scan + 20 stdlib equivalents) | `202` |
| [`thrash-loop-guard`](skills/thrash-loop-guard/SKILL.md) | Debugging doom-loops & `A→B→A` edit oscillation | `loop_guard.py` (state SHA-256 cycles, normalized error repeats, regressions) | `247` |
| [`fake-green-audit`](skills/fake-green-audit/SKILL.md) | Silent error swallowing & vacuous/tampered tests | `audit_fake_green.py` (5 static rules across Python & JS/TS) | `211` |
| [`json-skeleton`](skills/json-skeleton/SKILL.md) | Deep-JSON context bombs | `json_skeleton.py` (paths, union types, nullability, `jq_path`; zero raw values) | `225` |

## Install

Copy any folder under `skills/<name>/` into your agent's skills directory (e.g. `.agents/skills/` or `~/.gemini/config/skills/`). Zero runtime dependencies beyond Python 3.12 stdlib.

## Quick Verification

```bash
python3 -I scripts/check_token_budget.py skills/*/SKILL.md
ruff check skills scripts tests
pytest -v
```

## Token Footprint & Results

- Across 5 live A/B benchmark tasks (`T1–T5`): **966.20 ± 681.09 tokens** with skill vs **6,439.80 ± 3,673.09 tokens** without skill (**-85.0%**), **1.6 vs 4.4 steps**, **20.2s vs 33.0s** runtime, **0/3** false negative triggers.
- Compact stdout + `SKILL.md` vs raw fixtures: **87.5%–97.3% reduction**.
- See [RESULTS.md](RESULTS.md) for full per-task tables and honest caveats (including `T5` `--format json` overhead vs compact mode).
- See [PROMPT_OPTIMIZATION.md](PROMPT_OPTIMIZATION.md) for the prompt critique and reusable optimized prompt that generated this repo.

## Safety & Limitations

- Zero network calls, zero subprocess execution, zero third-party imports, zero secrets, `$0` cost.
- Four skills are strictly read-only; `thrash-loop-guard record` writes only inside a declared `--state-dir` (rejecting `..` and symlinks).
- Every script frames untrusted text with `[UNTRUSTED_*]`, strips control chars, truncates snippets, and sets `injection_patterns_flagged`.
- JS/TS checks in `fake-green-audit` and `reuse-radar` use bounded regex heuristics rather than a full TypeScript parser.
- License: [MIT](LICENSE).
