# Translation Quality Benchmark

**Last updated:** 2026-12-24 11:25

This wiki contains translation quality benchmarks for various LLM models across 23 languages.

> **Methodology v2** — judge: Claude Opus 4.7 applying the formal [rubric v2](https://github.com/hydropix/TranslateBookWithLLM/blob/main/docs/JUDGE_RUBRIC_V2.md) via Poe. Split data layout: per-model `translations/` joined to a single `judgments/<judge-id>.json` by `(model_id, text_id, target_lang)` with `output_hash` integrity check. Previous benchmark archived under [Archive-Index](Archive-Index).

## Score Legend

| Indicator | Range | Label |
|-----------|-------|-------|
| 🟢 | 9-10 | Excellent |
| 🟡 | 7-8 | Good |
| 🟠 | 5-6 | Acceptable |
| 🔴 | 3-4 | Poor |
| ⚫ | 1-2 | Failed |

---

## Model Rankings

Overall performance across all tested languages:

| Rank | Model | Avg Score | Accuracy | Fluency | Style | Languages | Obs | Verified |
|------|-------|-----------|----------|---------|-------|-----------|-----|----------|
| 1 | [gemini-3.1-flash-lite](Model-gemini-3-1-flash-lite) | 🟡 8.2 | 8.6 | 8.7 | 8.0 | 45 | 45 | verified |
| 2 | [mistral-small-latest](Model-mistral-small-latest) | 🟡 7.9 | 8.1 | 8.6 | 7.7 | 45 | 45 | verified |
| 3 | [gemma4:31b](Model-gemma4-31b) | 🟡 7.7 | 8.1 | 8.3 | 7.5 | 227 | 227 | self-reported |
| 4 | [claude-haiku-4.5](Model-claude-haiku-4-5) | 🟡 7.6 | 8.1 | 7.9 | 7.2 | 227 | 227 | verified |
| 5 | [qwen3.5:35b](Model-qwen3-5-35b) | 🟡 7.5 | 7.8 | 8.0 | 7.3 | 45 | 45 | self-reported |
| 6 | [gemma3:27b](Model-gemma3-27b) | 🟡 7.5 | 7.8 | 8.2 | 7.2 | 227 | 227 | self-reported |
| 7 | [gemma4:e2b](Model-gemma4-e2b) | 🟠 6.2 | 6.6 | 6.5 | 5.9 | 227 | 227 | self-reported |

---

## Language Rankings (Top 15)

Ranked by the **best model's** average overall on each target language.
(Average across all models would skew toward whatever model count we have
per language, so the best-model floor is a fairer cross-language signal.)

| Rank | Language | Native | Best Score | Best Model | Tests | Obs | Verified |
|------|----------|--------|------------|------------|-------|-----|----------|
| 1 | [Chinese (Simplified)](Language-chinese-simplified) | 简体中文 | 🟡 8.4 | gemini-3.1-flash-lite | 77 | 77 | mixed |
| 2 | [French](Language-french) | Français | 🟡 8.3 | gemini-3.1-flash-lite | 70 | 70 | mixed |
| 3 | [Portuguese](Language-portuguese) | Português | 🟡 8.2 | gemma4:31b | 40 | 40 | mixed |
| 4 | [Spanish](Language-spanish) | Español | 🟡 8.2 | gemma4:31b | 70 | 70 | mixed |
| 5 | [Korean](Language-korean) | 한국어 | 🟡 8.2 | gemma4:31b | 40 | 40 | mixed |
| 6 | [Vietnamese](Language-vietnamese) | Tiếng Việt | 🟡 8.1 | gemini-3.1-flash-lite | 70 | 70 | mixed |
| 7 | [Thai](Language-thai) | ไทย | 🟡 8.1 | gemma4:31b | 40 | 40 | mixed |
| 8 | [Arabic](Language-arabic) | العربية | 🟡 8.0 | gemma4:31b | 40 | 40 | mixed |
| 9 | [English](Language-english) | English | 🟡 8.0 | gemini-3.1-flash-lite | 28 | 28 | mixed |
| 10 | [Italian](Language-italian) | Italiano | 🟡 8.0 | gemma3:27b | 40 | 40 | mixed |
| 11 | [Japanese](Language-japanese) | 日本語 | 🟡 8.0 | gemma4:31b | 48 | 48 | mixed |
| 12 | [Hindi](Language-hindi) | हिन्दी | 🟡 8.0 | gemma4:31b | 40 | 40 | mixed |
| 13 | [Indonesian](Language-indonesian) | Bahasa Indonesia | 🟡 8.0 | gemma4:31b | 40 | 40 | mixed |
| 14 | [Dutch](Language-dutch) | Nederlands | 🟡 7.9 | gemma4:31b | 40 | 40 | mixed |
| 15 | [Bengali](Language-bengali) | বাংলা | 🟡 7.9 | gemma4:31b | 40 | 40 | mixed |

[View all 23 languages...](All-Languages)

---

## Quick Stats

- **Total Models Tested:** 7
- **Total Languages:** 23
- **Total Translations:** 1043
- **Evaluator Model:** claude-opus-4-7-rubric-v2-poe
- **Source Language:** English

---

## Categories

### By Language Category

#### Asian Languages

| Language | Best Score | Best Model |
|----------|------------|------------|
| [Chinese (Simplified)](Language-chinese-simplified) | 🟡 8.4 | gemini-3.1-flash-lite |
| [Korean](Language-korean) | 🟡 8.2 | gemma4:31b |
| [Vietnamese](Language-vietnamese) | 🟡 8.1 | gemini-3.1-flash-lite |
| [Thai](Language-thai) | 🟡 8.1 | gemma4:31b |
| [Japanese](Language-japanese) | 🟡 8.0 | gemma4:31b |
| [Hindi](Language-hindi) | 🟡 8.0 | gemma4:31b |
| [Indonesian](Language-indonesian) | 🟡 8.0 | gemma4:31b |
| [Bengali](Language-bengali) | 🟡 7.9 | gemma4:31b |
| [Tamil](Language-tamil) | 🟡 7.5 | gemma3:27b |

#### European Major Languages

| Language | Best Score | Best Model |
|----------|------------|------------|
| [French](Language-french) | 🟡 8.3 | gemini-3.1-flash-lite |
| [Portuguese](Language-portuguese) | 🟡 8.2 | gemma4:31b |
| [Spanish](Language-spanish) | 🟡 8.2 | gemma4:31b |
| [English](Language-english) | 🟡 8.0 | gemini-3.1-flash-lite |
| [Italian](Language-italian) | 🟡 8.0 | gemma3:27b |
| [Dutch](Language-dutch) | 🟡 7.9 | gemma4:31b |
| [Swedish](Language-swedish) | 🟡 7.9 | gemma3:27b |
| [Polish](Language-polish) | 🟡 7.9 | gemma4:31b |
| [Danish](Language-danish) | 🟡 7.8 | gemma4:31b |
| [German](Language-german) | 🟡 7.8 | claude-haiku-4.5 |
| [Greek](Language-greek) | 🟡 7.5 | gemma3:27b |

#### Semitic Languages

| Language | Best Score | Best Model |
|----------|------------|------------|
| [Arabic](Language-arabic) | 🟡 8.0 | gemma4:31b |
| [Hebrew](Language-hebrew) | 🟡 7.3 | claude-haiku-4.5 |

#### Cyrillic Languages

| Language | Best Score | Best Model |
|----------|------------|------------|
| [Russian](Language-russian) | 🟡 7.7 | gemma4:31b |


---

## Browse

- **By Language:** [All Languages](All-Languages)
- **By Model:** [All Models](All-Models)
- **Benchmark Documentation:** [How to Run Benchmarks](https://github.com/hydropix/TranslateBooksWithLLMs/blob/main/docs/BENCHMARK_WORKFLOW.md)
- **Raw Data:** [Translations](https://github.com/hydropix/TranslateBookWithLLM/tree/main/benchmark/data/translations) / [Judgments](https://github.com/hydropix/TranslateBookWithLLM/tree/main/benchmark/data/judgments)
- **Archived v1 benchmark:** [Archive-Index](Archive-Index) — previous methodology, kept for reference

---

*Generated by [TranslateBookWithLLM](https://github.com/hydropix/TranslateBookWithLLM) benchmark system*