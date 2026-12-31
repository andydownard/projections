---
name: verify
description: Prove that a change to this repo works, before you say it is done or open a pull request. Works from a fresh clone, such as a Claude Code cloud session.
---

# Verify a change

## 1. Install

```bash
pip install "fastapi>=0.110" "uvicorn[standard]" "pydantic>=2" httpx openpyxl "python-docx>=1.1" bleach "pyjwt[crypto]>=2.8" pytest pytest-cov ruff mypy hypothesis
(cd web && npm install --no-audit --no-fund)
```

## 2. Run the checks

```bash
ruff check app engine scripts
mypy app engine
python -m scripts.migration_lint
pytest -q
(cd web && npx tsc --noEmit && npx vitest run && npx vite build)
```

`pip install -e .` fails in this repo, so install the packages by name as above.

## Rules

- Never use production keys, databases or phone numbers here. If a check needs one, say that you skipped it.
- If a check fails, find out whether it also fails on `main`, and say so.
- Report which commands you ran and what they printed. A push to `main` goes live on Railway, so open a pull request instead.
