---
name: lisa-dev
description: Build, test, lint, document and release changes to Lisa, the local Python mental-health check-in companion (GitHub repo rohitgollarahalli/lisa, formerly ChatBot-which-identifies-depression; command `lisa`, PyPI name `lisa-companion`, import `lisa_companion`). Use for any work inside that repository — check-in questionnaires (PHQ-9, GAD-7, PHQ-2), chat engines, the crisis screen, helplines, the encrypted history vault, the local web app, research mode — or when the user mentions Lisa or `lisa checkin` by name. Do not use for unrelated chatbots or for clinical advice.
---

# Lisa development

Lisa is a private, local, open-source mental-health check-in companion. It is
not a medical device, a diagnosis tool or a crisis service, and a careless change
can put a person at risk. Safety invariants below outrank every feature.

Facts here were read from the `chore/rename-lisa` branch of the repo (rename
commit 7543b2e) on 2026-12-05. If the checkout differs, trust the checkout and
fix this skill.

## Commands (what CI runs)

Python 3.10 or newer. CI (`.github/workflows/ci.yml`) runs on 3.10–3.13.

```bash
python -m venv .venv && . .venv/bin/activate
pip install -r requirements-dev.txt   # editable install + [web] extra + pytest, ruff, mypy
ruff check .
ruff format --check .                 # `ruff format .` to fix
mypy                                  # files = src/lisa_companion
pytest -q
```

Ruff and mypy are pinned in `requirements-dev.txt` (ruff must match
`.pre-commit-config.yaml`); don't bump one without the other. A second CI job
builds the wheel and smoke-tests it outside the checkout (chat, crisis text,
`research predict/evaluate/train`), so changes to packaging or bundled data must
survive `python -m build --wheel`. No Makefile. Default branch is `master`.

## Layout (`src/lisa_companion/`)

- `screening/` — PHQ-9, GAD-7, PHQ-2 (`measures.py`), flow, score bands, guidance.
- `conversation/` — `engine.py` (base class), `eliza.py` (built-in default),
  `ollama.py` (optional local model), `fallback.py` (falls back to ELIZA when the
  model is unavailable and says so), `session.py` (chat loop and greeting).
- `safety.py` — crisis screen for input and for generated replies.
- `helplines.py` — verified helplines per country (US, CA, GB, IE, AU, IN).
- `vault.py`, `history.py`, `storage.py` — encrypted result history (AES-256-GCM,
  Argon2id key); `LISA_DATA_DIR` must be an absolute path if set.
- `web/` — local Streamlit app (`lisa web`, optional `[web]` extra); settings via
  `LISA_WEB_*` environment variables.
- `research/` — classical NLP pipeline, bundled corpora, `train/predict/evaluate`.
- `cli.py` — subcommands `chat`, `checkin`, `history`, `web`, `research`.
- Docs: `docs/privacy.md`, `docs/clinical-deployment.md`, `SECURITY.md`.

## Safety invariants — every change keeps these

1. **Lisa says it is a program, not a person.** The greeting, web page and the
   Ollama system prompt all do; tests pin it (`test_session.py`, `test_web.py`,
   `test_ollama.py`). Never write copy or prompts that claim human traits.
2. **The self-harm item overrides band text.** Any non-zero answer to PHQ-9 item 9
   sets `self_harm`, shows crisis resources, and replaces the usual band advice
   with "talk to someone today", whatever the total (`test_screening.py`,
   `test_checkin.py`).
3. **Helplines are verified per country.** Each `helplines.py` entry carries a
   verification date and sources; add no number you have not checked against an
   official source, and mark partial verification honestly. Re-verify before a release.
4. **Every engine's replies are screened.** `Engine.respond` is final: it screens
   the input, calls `_generate`, then screens the reply (`unsafe_reply`). New engines
   implement `_generate` only; `__init_subclass__` rejects any override of `respond`.
5. **Ollama stays on this computer.** The endpoint must resolve to loopback, no
   proxies, no redirects; remote use only with `--allow-remote-llm` and https.
   Don't loosen that default.
6. **Local-only and private.** No telemetry; nothing written without `--save`;
   web server on `127.0.0.1` only with Host-header checks; chat text is never stored
   in history. Changes to what is stored or sent update `docs/privacy.md`.
7. **Never lower the crisis screen's recall to fix a test.** It errs toward false
   positives. Changes to `safety.py` add tests in `tests/test_safety.py` for phrasings
   that should and should not trigger.

## Workflow

- **Issue first.** Every change starts as a GitHub issue; the PR says `Fixes #N`.
  Branch from fresh `origin/master`, Conventional Commits, update `CHANGELOG.md`
  under `[Unreleased]`.
- Follow `adversarial-pr` for the cycle (CI green, `/code-review`, independent
  reviewer, fix, merge) and `agent-log` for logging. Brief the reviewer with the
  invariants above.
- Test first; a safety bug starts with a failing regression test.
- Questionnaire wording, cut-points and credit lines come from the primary sources
  cited in the README; verify online before changing them.

## Releases

`pyproject.toml` carries the version. The package classifier is
`Private :: Do Not Upload` because the bundled corpora are unlicensed third-party
text, so never upload to PyPI. Tagging a GitHub release is the user's call; whether
agents may tag is not documented in the repo (unverified) — don't, unless told.

## When NOT to use this skill

Other chatbots, other mental-health tools, questions about the user's own health, or
clinical or regulatory advice (HIPAA/FTC) beyond pointing at `docs/clinical-deployment.md`.

## Guardrails

- Never weaken an invariant to make a test pass; a failing safety test is a bug in the change.
- Never claim a check ran that you did not run; quote failing output.
- Never add real user text, secrets or passphrases to tests, logs or fixtures.
- Never push to `master`, tag or publish.
