# AGENTS.md

## Purpose & Scope
- Give concrete, enforceable guidance so coding agents work safely and consistently in this repository.
- Applies to the entire repository on the default branch master.
- For documentation-only tasks (like this one), limit edits to documentation. Do not change application code or dependencies.

## Environment
- Python 3.9.
- Use a dedicated virtual environment.
- Install dependencies from requirements.txt (uses requests).

## Setup
- From the repository root on master:
  - python3 -m venv .venv
  - source .venv/bin/activate
  - pip install -r requirements.txt

## Running
- From the repository root, run the bot from source:
  - cd src && python3 main.py
- Behavior and key files:
  - The script reads runtime options from src/options.json.
  - It queries a GraphQL API and appends results to src/book.html.
- External API access requires local secrets that are not committed to Git.

## Secrets policy
- Never commit real JWTs, book IDs, or endpoints.
- Keep src/options.json values as empty strings in Git. This file is committed with placeholders by design and must remain that way.
- For local testing, you may temporarily place real values in your working copy of src/options.json, but do not stage or commit them. A helpful safeguard is to run: git update-index --assume-unchanged src/options.json (revert it after testing).
- Do not include secrets in pull requests, issues, logs, or output. Do not embed tokens in URLs or Git configuration.

## Editing rules
- Unless a task explicitly expands scope, limit edits to documentation files. For this task type, do not modify:
  - src/*.py (for example: src/main.py, src/bot.py)
  - src/book.html
  - src/options.json
  - requirements.txt
- Do not add dependencies, tools, or CI changes.
- Keep repository configuration placeholders unchanged.

## Coding conventions
- Python 3.9 runtime.
- Follow the existing style and structure in src/*.py.
- Prefer straightforward, readable code; avoid unnecessary abstractions.
- Use the standard library and existing libraries in requirements.txt; add new dependencies only when a task requires them.
- Keep formatting and naming consistent with current files; do not introduce new tooling without a task requirement.

## Verification
- Confirm only the intended file changed using: git diff --name-only origin/master...HEAD (should list only AGENTS.md).
- Confirm src/options.json still contains empty placeholders for baseUrl, bookId, jwt (all set to empty strings).
- Confirm the README shows Python 3.9 and the run command: cd src && python3 main.py, matching this document.
- Do not commit if any check fails; fix the document instead.

## References
- README.md
- src/main.py
- src/bot.py
- src/options.json
- src/book.html
- requirements.txt
