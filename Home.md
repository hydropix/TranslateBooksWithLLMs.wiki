# Translation Quality Benchmark

**Last updated:** 2026-05-10 17:11

This wiki contains translation quality benchmarks for various LLM models across 23 languages.

> **Methodology v2** — judge: Claude Opus 4.7 applying the formal [rubric v1](https://github.com/hydropix/TranslateBookWithLLM/blob/main/docs/JUDGE_RUBRIC.md). Multiple source languages, 8 canonical pairs, aggregated scoring. Previous benchmark archived under [Archive-Index](Archive-Index).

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
| 1 | [claude-haiku-4.5](Model-claude-haiku-4-5) | 🟡 8.2 | 8.8 | 8.8 | 8.3 | 45 | 45 | verified |
| 2 | [gemini-3.1-flash-lite](Model-gemini-3-1-flash-lite) | 🟡 8.1 | 8.9 | 8.8 | 8.4 | 45 | 45 | verified |
| 3 | [gemma4:31b](Model-gemma4-31b) | 🟡 8.0 | 8.5 | 8.4 | 8.3 | 227 | 227 | self-reported |
| 4 | [mistral-small-latest](Model-mistral-small-latest) | 🟡 7.8 | 8.5 | 8.8 | 8.3 | 45 | 45 | verified |
| 5 | [qwen3.5:35b](Model-qwen3-5-35b) | 🟡 7.7 | 8.9 | 9.1 | 8.4 | 45 | 45 | self-reported |
| 6 | [gemma3:27b](Model-gemma3-27b) | 🟡 7.6 | 8.1 | 8.3 | 8.0 | 227 | 227 | self-reported |
| 7 | [gemma4:e2b](Model-gemma4-e2b) | 🟡 7.2 | 8.1 | 7.7 | 7.3 | 125 | 125 | self-reported |

---

## Language Rankings (Top 15)

Ranked by the **best model's** average overall on each target language.
(Average across all models is too sensitive to forced dispersion under
rubric §5 to be a fair comparator.)

| Rank | Language | Native | Best Score | Best Model | Tests | Obs | Verified |
|------|----------|--------|------------|------------|-------|-----|----------|
| 1 | [English](Language-english) | English | 🟡 8.7 | claude-haiku-4.5 | 28 | 28 | mixed |
| 2 | [French](Language-french) | Français | 🟡 8.4 | claude-haiku-4.5 | 70 | 70 | mixed |
| 3 | [Thai](Language-thai) | ไทย | 🟡 8.4 | gemma4:31b | 20 | 20 | self-reported |
| 4 | [Portuguese](Language-portuguese) | Português | 🟡 8.3 | gemma4:31b | 30 | 30 | self-reported |
| 5 | [Dutch](Language-dutch) | Nederlands | 🟡 8.3 | gemma4:31b | 20 | 20 | self-reported |
| 6 | [Korean](Language-korean) | 한국어 | 🟡 8.3 | gemma4:31b | 30 | 30 | self-reported |
| 7 | [Arabic](Language-arabic) | العربية | 🟡 8.3 | gemma4:31b | 30 | 30 | self-reported |
| 8 | [Indonesian](Language-indonesian) | Bahasa Indonesia | 🟡 8.3 | gemma4:31b | 20 | 20 | self-reported |
| 9 | [Bengali](Language-bengali) | বাংলা | 🟡 8.3 | gemma4:31b | 20 | 20 | self-reported |
| 10 | [Japanese](Language-japanese) | 日本語 | 🟡 8.3 | gemma4:31b | 34 | 34 | self-reported |
| 11 | [Danish](Language-danish) | Dansk | 🟡 8.2 | gemma3:27b | 20 | 20 | self-reported |
| 12 | [Spanish](Language-spanish) | Español | 🟡 8.2 | claude-haiku-4.5 | 70 | 70 | mixed |
| 13 | [Russian](Language-russian) | Русский | 🟡 8.2 | gemma4:31b | 30 | 30 | self-reported |
| 14 | [Polish](Language-polish) | Polski | 🟡 8.2 | gemma4:31b | 20 | 20 | self-reported |
| 15 | [Hindi](Language-hindi) | हिन्दी | 🟡 8.2 | gemma4:31b | 30 | 30 | self-reported |

[View all 23 languages...](All-Languages)

---

## Quick Stats

- **Total Models Tested:** 7
- **Total Languages:** 23
- **Total Translations:** 759
- **Evaluator Model:** claude-opus-4-7-rubric-v1-reranked
- **Source Language:** English

---

## Categories

### By Language Category

#### European Major Languages

| Language | Best Score | Best Model |
|----------|------------|------------|
| [English](Language-english) | 🟡 8.7 | claude-haiku-4.5 |
| [French](Language-french) | 🟡 8.4 | claude-haiku-4.5 |
| [Portuguese](Language-portuguese) | 🟡 8.3 | gemma4:31b |
| [Dutch](Language-dutch) | 🟡 8.3 | gemma4:31b |
| [Danish](Language-danish) | 🟡 8.2 | gemma3:27b |
| [Spanish](Language-spanish) | 🟡 8.2 | claude-haiku-4.5 |
| [Polish](Language-polish) | 🟡 8.2 | gemma4:31b |
| [Italian](Language-italian) | 🟡 8.1 | gemma4:31b |
| [Swedish](Language-swedish) | 🟡 8.1 | gemma3:27b |
| [German](Language-german) | 🟡 8.0 | gemma4:31b |
| [Greek](Language-greek) | 🟡 7.7 | gemma3:27b |

#### Asian Languages

| Language | Best Score | Best Model |
|----------|------------|------------|
| [Thai](Language-thai) | 🟡 8.4 | gemma4:31b |
| [Korean](Language-korean) | 🟡 8.3 | gemma4:31b |
| [Indonesian](Language-indonesian) | 🟡 8.3 | gemma4:31b |
| [Bengali](Language-bengali) | 🟡 8.3 | gemma4:31b |
| [Japanese](Language-japanese) | 🟡 8.3 | gemma4:31b |
| [Hindi](Language-hindi) | 🟡 8.2 | gemma4:31b |
| [Vietnamese](Language-vietnamese) | 🟡 8.1 | gemini-3.1-flash-lite |
| [Chinese (Simplified)](Language-chinese-simplified) | 🟡 8.0 | claude-haiku-4.5 |
| [Tamil](Language-tamil) | 🟡 8.0 | gemma3:27b |

#### Semitic Languages

| Language | Best Score | Best Model |
|----------|------------|------------|
| [Arabic](Language-arabic) | 🟡 8.3 | gemma4:31b |
| [Hebrew](Language-hebrew) | 🟡 7.8 | gemma4:31b |

#### Cyrillic Languages

| Language | Best Score | Best Model |
|----------|------------|------------|
| [Russian](Language-russian) | 🟡 8.2 | gemma4:31b |


---

## Browse

- **By Language:** [All Languages](All-Languages)
- **By Model:** [All Models](All-Models)
- **Benchmark Documentation:** [How to Run Benchmarks](Benchmark-System)
- **Raw Data:** [Download JSON](https://github.com/hydropix/TranslateBookWithLLM/tree/main/benchmark/data/submissions)
- **Archived v1 benchmark:** [Archive-Index](Archive-Index) — previous methodology, kept for reference

---

*Generated by [TranslateBookWithLLM](https://github.com/hydropix/TranslateBookWithLLM) benchmark system*