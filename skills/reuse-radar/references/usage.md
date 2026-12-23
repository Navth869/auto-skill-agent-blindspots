# `reuse-radar` Usage

```bash
python3 scripts/find_reusable.py /path/to/repo --query "format currency cents" [--params 1] [--top-k 8] [--format json]
```

- Indexes `.py`, `.js`, `.ts`, `.tsx` files (<1 MB, skips `.git`, `node_modules`, `.venv`, `dist`, `build`, `tests`).
- Splits `snake_case`/`camelCase`, expands common synonym groups (`sha256`/`hash`/`digest`, `currency`/`money`/`cents`, `retry`/`backoff`/`jitter`, `slug`/`normalize`, `iso`/`timestamp`, `token`/`budget`), and lists Python/Node stdlib equivalents.
- Read-only; `[UNTRUSTED_REPO_SYMBOLS]` framing; 120-char docstring cap.
