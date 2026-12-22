# Contributing to Campus_Mate-AI

Contributions to agents, knowledge engine logic, UI, deployment scripts, and tests are welcome.

## Local Setup

Prerequisites: Python 3.10+.

```bash
git clone https://github.com/gangasagar5928/Campus_Mate-AI.git
cd Campus_Mate-AI
pip install -r requirements.txt
```

## Verification Before PR

Run tests under `tests/`:

```bash
python -m unittest discover -s tests
```

Key test files:
- `tests/test_interviewer_suite.py`
- `tests/test_knowledge_engine.py`
- `tests/test_member2.py`

## Guidelines

1. Never commit API keys, secrets, or local `.env` files.
2. Add or update tests under `tests/` when changing `agents/` or `core/`.
3. Keep PRs focused and verify CI (`.github/workflows/ci.yml`) passes before merging into `main`.
