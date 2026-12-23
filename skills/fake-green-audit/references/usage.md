# `fake-green-audit` Usage

```bash
python3 scripts/audit_fake_green.py src tests [--max-findings 40] [--format json]
```

Rules:
- `SWALLOWED_EXCEPTION`: empty/pass/`return None|[]|{}|False` handler with no raise or logging.
- `SKIPPED_TEST`: `@pytest.mark.skip*`, non-strict `xfail`, `pytest.skip(`, `@unittest.skip`, `test/it/describe.skip(`.
- `VACUOUS_TEST`: test function/block containing no `assert`/`expect`/`pytest.raises`/`assertRaises`.
- `TAUTOLOGICAL_ASSERT`: `assert True`, `assert x == x`, `expect(x).toBe(x)`.
- `TEST_ENV_BYPASS`: non-test source file branching on `PYTEST_CURRENT_TEST`, `UNITTEST_RUNNING`, `VITEST`, or `NODE_ENV === 'test'`.

Read-only; `[UNTRUSTED_CODE_SNIPPET]` framing; note that JS/TS checks use bounded regex heuristics rather than a full JS parser.
