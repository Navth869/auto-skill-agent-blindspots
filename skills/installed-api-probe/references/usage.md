# `installed-api-probe` Usage

```bash
python3 scripts/probe_installed_api.py --project-root . --package nova-router --symbol createRouter [--format json]
```

- `--ecosystem auto|python|node`: Auto-detects Node if `node_modules/<pkg>/package.json` exists.
- `--symbol NAME`: Extracts declaration signature and referenced options `interface`/`type` required/optional fields (Node) or AST signature + docstring (Python).
- Purely static: never imports or executes third-party code. Caps `.d.ts` scans at 2 MB total.
- Wraps output in `[UNTRUSTED_PACKAGE_METADATA]`, truncates snippets to 140 chars, and sets `injection_patterns_flagged`.
