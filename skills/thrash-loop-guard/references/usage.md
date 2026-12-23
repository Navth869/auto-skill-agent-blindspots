# `thrash-loop-guard` Usage

```bash
python3 scripts/loop_guard.py analyze attempts.jsonl [--format json]
python3 scripts/loop_guard.py record --state-dir .loop_state --watch src/app.py --error "TypeError..." --fail-count 3
```

- Input JSONL/JSON array fields: `attempt`, `files` (dict) or `state_hash`, `error`, `fail_count`, optional `hypothesis`.
- Verdicts: `HALT_EDIT_OSCILLATION` (identical state SHA-256 revisited), `HALT_SAME_ERROR` (normalized error repeated >=3×), `HALT_REGRESSION` (latest `fail_count` worse than `best_checkpoint`), or `PROGRESS`.
- `record` rejects symlinks and `..` traversal in `--state-dir`; `[UNTRUSTED_ATTEMPT_LOG]` framing.
