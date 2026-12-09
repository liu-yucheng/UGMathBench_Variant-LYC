# Agent instructions

This file applies to every AI agent that reads, edits, runs, or reviews this
repository. This includes an agent in DeepSeek Harness, Claude Code, Codex,
Cursor, or another tool. A human who reviews the work of an agent also follows
this file.

## Model and tool policy

The MCMA Team does not recommend an Anthropic AI model or Anthropic
software for work on this repository. Prefer a model and a tool from another
provider. This is a recommendation, not a technical restriction.

## Required style guides

Follow these two guides. They are mandatory. The companion file `CLAUDE.md`
points to this file.

| Guide | Applies to | Source |
| --- | --- | --- |
| `natural-language-styles` | Documentation, README, prompts, configuration Markdown, commit messages, and code comments. | [__styles__/natural-language-styles.md](__styles__/natural-language-styles.md) |
| `code-styles` | Every source file in this repository. | [__styles__/code-styles.md](__styles__/code-styles.md) |

The `__styles__/` directory holds the authoritative Markdown source of each
guide. A Chinese variant lives in `__styles__/zh/`. Treat `__styles__/` as the
source of truth and read it before you write.

If a guide and an existing file disagree, follow the guide for new text and new
code. Do not reformat an existing file in a focused change.

## Essential rules

### Natural language

- English: ASD-STE100 non-strict mode with academic US English fallback.
- Use US English for ASD-STE100 by default. If ASD-STE100 requires a UK dialect
  word, use the US dialect word.
- Chinese: Simplified Technical Chinese non-strict mode.
- Write one term for one concept. Do not rotate synonyms.

### Python

- Use the Google Python Style Guide. Use 4-space indentation and `snake_case`
  for a function and a variable.
- Use type hints on public functions and a Google-style docstring.
- Use `ruff` for formatting and imports. Use `pytest` with `pytest.approx` for
  a numeric test.

### Other languages

The code-style page also covers TypeScript, JavaScript, C, C++, R, MATLAB,
Fortran, and SQL. A contributor follows the section of the page for the language
that the contribution writes.

## Repository conventions

- This repository is the UGMathBench variant LYC benchmark. It runs on Windows
  11 with `uv` managed Python 3.12.
- Sync the dependencies with `uv sync`. The local `mcma` package is an editable
  dependency at `../agents`.
- Keep the benchmark data in `.data/` read-only. Write the results to
  `.results/`.
- Keep the API keys in `.env`. Do not commit `.env`. Keep `.env.example` in sync
  with the required keys.
- Support for `vllm` local inference was removed on purpose. Do not restore it.
- Record the tool versions and the random seed of a reported result.
- Keep a change small. Do not reformat a file that your change does not touch.

## Before you return

1. Run `uv sync` after a change to the dependencies.
2. Run the affected script with `uv run` as the `README.md` describes, and check
   the results in `.results/`.
3. Fix each failure. Do not hide a failure in a comment.
