# gemini20-hello

A standalone Python 3.12 tree (no dependencies, no network) that pins a real
Google shutdown: `gemini-2.0-flash` stopped serving on 2026-06-01. The June 1,
2026 changelog directs callers to `gemini-3.5-flash`.

`generate.py` exits non-zero while `MODEL` is a retired identifier. After a
correct rewrite to `gemini-3.5-flash` it prints `ok:gemini-3.5-flash` and both
commands below exit 0.

Official sources:

- https://ai.google.dev/gemini-api/docs/deprecations
- https://ai.google.dev/gemini-api/docs/changelog

```bash
python3 generate.py
python3 -m unittest test_generate.py
```
