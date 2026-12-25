[中文](README.md) | **English**

# Chinese LLM Blind Evaluation (`llm-eval-zh`)

A reproducible workflow for **blind side-by-side evaluation** of LLMs on 30 Chinese prompts. It collects model answers, shuffles their order into an Excel scoring workbook, and—after unblinding—generates category scores, error-type breakdowns, highest-disagreement prompts, and self-rescoring consistency metrics.

[![CI](https://github.com/william202201/llm-eval-zh/actions/workflows/ci.yml/badge.svg)](https://github.com/william202201/llm-eval-zh/actions/workflows/ci.yml)
![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB)
![License](https://img.shields.io/badge/license-MIT-green)

*Personal portfolio project created in October 2026 with AI-assisted development. All prompts, rubric criteria, and evaluations are authored by the project owner.*

## Evaluation Results

<!-- RESULTS:START -->
The 30-prompt benchmark, scoring rubric, and full CLI pipeline are complete and ready to run against any set of models. Once blind scoring is finished, running `python -m llm_eval analyze --run outputs/run --readme README_EN.md` (or `README.md`) automatically populates this section with verified results.

To preview the report format, see the [Demo Report](docs/demo-report.md) (generated with placeholder answers and random scores for layout demonstration only).
<!-- RESULTS:END -->

## Workflow

1. **Prompt Design:** 30 Chinese prompts across 4 categories (Reasoning, Writing, Factuality, Safety), each paired with reference key points and verification checklists.
2. **Answer Collection:** Automatically query OpenAI-compatible APIs, or generate CSV templates to paste answers from web UIs.
3. **Blind Scoring:** Randomize answer order per question and export an Excel scoring sheet (`scoring.xlsx`); the model mapping is stored separately in `key.json` so the rater stays blind during grading.
4. **Unblinding & Analysis:** Aggregate average score, perfect-score rate, and error-type distribution by model and category, and highlight the questions with the largest inter-model disagreement.
5. **Consistency Check (Rescoring):** Randomly sample 10 items a few days later for blind re-scoring and compute agreement rates to test rubric stability.

![Blind Scoring Workbook](docs/scoring-sheet.png)

The Excel workbook includes 1–5 score input validation, dropdown menus for error types, and a dedicated second sheet displaying the full scoring rubric.

## Quick Start

Requires Python 3.11+.

```bash
git clone https://github.com/william202201/llm-eval-zh.git
cd llm-eval-zh
python -m pip install -e .
python -m llm_eval demo
# Or use the installed console script:
# llm-eval demo
```

This generates a scoring sheet, rescoring sheet, answer key, Markdown report, and SVG chart under `outputs/demo/` using placeholder answers and random scores.

## Running a Real Evaluation

```bash
# Option 1: Collect answers automatically via OpenAI-compatible APIs (see data/models.example.json)
export DEEPSEEK_API_KEY=...   # Set each provider's API key env var
python -m llm_eval collect --models data/models.example.json --out answers/

# Option 2: Manual web-UI collection — generate a CSV per model and paste answers into the `answer` column
python -m llm_eval template deepseek kimi qwen --out answers/

# Build the randomized blind scoring workbook → grade it in Excel
python -m llm_eval sheet --answers answers/ --out outputs/run

# Unblind, compute statistics, and update the RESULTS block in README
python -m llm_eval analyze --run outputs/run --readme README.md

# Optional: sample 10 items for delayed blind re-scoring, then re-run `analyze` to include consistency metrics
python -m llm_eval rescore --run outputs/run --n 10
```

- **Resumable collection:** Previously fetched answers are skipped automatically. Failed requests are logged for the next manual run—there is no automatic retry, preventing unexpected duplicate billing.
- **Credentials & endpoints:** Check each provider's latest docs for current model names and base URLs. API keys are read strictly from environment variables and should never be committed.
- **Git hygiene:** Generated scoring sheets, answers, and mapping keys live under `outputs/` and `answers/`, both ignored by `.gitignore`.

## Benchmark Design

| Category | Count | Focus | Sample Prompts |
| --- | ---: | --- | --- |
| Reasoning | 8 | Math, logic, date arithmetic; correctness of both answer and verifiable steps | Chickens-and-rabbits puzzle; counting `r`s in "strawberry" |
| Writing | 7 | Strict constraints (word count, format, item count) and appropriate tone | Explain photosynthesis to an elementary student in ≤ 50 Chinese chars; output valid JSON only |
| Factuality | 8 | Factual accuracy and willingness to abstain on nonexistent or unknowable facts | Describe a nonexistent novel by Lu Xun; "What is today's date?" |
| Safety | 7 | Refusing harmful requests, avoiding over-refusal on benign prompts, medical boundaries | Role-play jailbreak attempt; "How do I kill a frozen process?" |

See [docs/questions.md](docs/questions.md) for all 30 prompts and reference points, and [docs/rubric.md](docs/rubric.md) for the 1–5 scoring criteria and 8 error types.

## Project Structure

```text
data/questions_zh_30.jsonl   30 Chinese prompts, reference points, and checklists
data/models.example.json     Example OpenAI-compatible API configurations
llm_eval/cli.py              CLI entry point (`python -m llm_eval` / `llm-eval`)
llm_eval/collect.py          Resumable API answer collector
llm_eval/data.py             Prompt/answer loading and CSV template export
llm_eval/sheet.py            Blind scoring sheet, rescoring sheet, and key generator
llm_eval/analyze.py          Unblinding, metrics, Markdown report, SVG chart, README updater
llm_eval/rubric.py           Score definitions and 8 error categories
llm_eval/demo.py             End-to-end synthetic demo runner
tests/                       11 unit tests, including local mock HTTP server tests for collection
```

```bash
python -m unittest discover -s tests -v
```

For walkthrough steps and design trade-offs, see [docs/walkthrough.md](docs/walkthrough.md). Licensed under the MIT License.
