# PLAN — `auto-skill-agent-blindspots`

## White-Space Verification (GitHub Searches, 2026-12-23)

All 5 skills target recurring agent failure modes where live GitHub searches returned **0 competing dedicated `SKILL.md` packages** (distinct from `DietrichGebert/ponytail` [218.5k stars, over-engineering/YAGNI] and `Navth869`'s existing `auto-skill-test-log-triage` and `auto-skill-dataset-profile`):

| # | Skill | Problem Solved | GitHub Search Evidence (`SKILL.md` hits) |
|---|---|---|---|
| 1 | `installed-api-probe` | Training-cutoff API drift (guessing v3 APIs against installed v4 packages) | `"node_modules" "SKILL.md" "version"` → **0**; `"training cutoff" "SKILL.md"` → **0**; `"installed version" "SKILL.md" "api"` → **0** |
| 2 | `reuse-radar` | Wheel-reinvention & codebase reuse blindness (rewriting existing helpers or stdlib) | `"reinvent" "SKILL.md"` → **0**; `"duplicate" "helper" "SKILL.md"` → **0** direct helper-finders (`skill-audit-cli` checks `SKILL.md` dupes, not app code) |
| 3 | `thrash-loop-guard` | Debugging doom-loops & `A→B→A` edit oscillation | `"oscillation" "SKILL.md"` → **0**; `"doom loop" "SKILL.md"` → **0**; `"loop" "SKILL.md" "thrash"` → **0** |
| 4 | `fake-green-audit` | Silent error swallowing, skipped/vacuous tests, tautological asserts & test-env bypasses | `"pytest.skip" "SKILL.md"` → **0**; `"vacuous" "SKILL.md"` → **0**; `"swallowed" "exception" "SKILL.md"` → **0** (closest: `SHU0744/ai-dev-skills` [0 stars, general methodology] and `Focus688/agent-security-skills` [1 star, runtime ops]) |
| 5 | `json-skeleton` | Deep-JSON context bombs (dumping MBs of API captures just to discover field paths/types) | `"json" "schema" "SKILL.md" "token"` → **0**; `"json skeleton" "SKILL.md"` → **0**; `"jq" "schema" "SKILL.md"` → **0** |

## Architecture & Acceptance Criteria
- **Runtime dependencies**: None (Python 3.12 stdlib only, `$0` cost, zero network calls).
- **Token budget**: Every `skills/*/SKILL.md` `<= 500` total tokens and `<= 150` body words, enforced by `scripts/check_token_budget.py`.
- **Verification**: `ruff check skills scripts tests` clean; `pytest -v` (10/10 offline unit, negative, injection, budget tests under `python3 -I`); A/B sandbox benchmarks on 5 large realistic fixtures (`T1..T5`) + 3 negative-trigger checks.
- **CI**: Least-privilege GitHub Actions (`permissions: contents: read`, `ruff==0.17.5`, `pytest==9.2.0`, no secrets).
