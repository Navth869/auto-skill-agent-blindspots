# `json-skeleton` Usage

```bash
python3 scripts/json_skeleton.py capture.json [--query-key refund] [--max-depth 10] [--max-paths 60] [--format json]
```

- Supports `.json`, `.jsonl`, and `.ndjson`. Never emits raw string values (zero data exfiltration or value-level injection amplification).
- Reports normalized path, ready-to-run `jq_path`, union of observed types, `present`/`non_null`/`null_count`, and array `total_elements` + `[min_len, max_len]`.
- Flags prompt-injection strings found in raw input via `injection_patterns_flagged`; wraps keys in `[UNTRUSTED_JSON_KEYS]`.
