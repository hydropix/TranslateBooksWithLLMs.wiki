# Translation Quality Benchmark

**Last updated:** 2026-05-10 11:54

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
| 1 | [gemini-3.1-flash-lite](Model-gemini-3-1-flash-lite) | 🟡 8.4 | 8.9 | 8.8 | 8.4 | 45 | 45 | verified |
| 2 | [gemma4:31b](Model-gemma4-31b) | 🟡 8.2 | 8.7 | 8.9 | 8.3 | 45 | 45 | self-reported |
| 3 | [mistral-small-latest](Model-mistral-small-latest) | 🟡 8.1 | 8.5 | 8.8 | 8.3 | 45 | 45 | verified |
| 4 | [gemma3:27b](Model-gemma3-27b) | 🟡 7.8 | 8.1 | 8.3 | 8.0 | 227 | 227 | self-reported |

---

## Language Rankings (Top 15)

Best translation quality by target language:

| Rank | Language | Native | Avg Score | Best Model | Tests | Obs | Verified |
|------|----------|--------|-----------|------------|-------|-----|----------|
| 1 | [Swedish](Language-swedish) | Svenska | 🟡 8.3 | gemma3:27b | 10 | 10 | self-reported |
| 2 | [Danish](Language-danish) | Dansk | 🟡 8.3 | gemma3:27b | 10 | 10 | self-reported |
| 3 | [Indonesian](Language-indonesian) | Bahasa Indonesia | 🟡 8.3 | gemma3:27b | 10 | 10 | self-reported |
| 4 | [Spanish](Language-spanish) | Español | 🟡 8.2 | gemini-3.1-flash-lite | 40 | 40 | mixed |
| 5 | [French](Language-french) | Français | 🟡 8.2 | gemini-3.1-flash-lite | 40 | 40 | mixed |
| 6 | [English](Language-english) | English | 🟡 8.2 | gemini-3.1-flash-lite | 16 | 16 | mixed |
| 7 | [Hindi](Language-hindi) | हिन्दी | 🟡 8.2 | gemma3:27b | 10 | 10 | self-reported |
| 8 | [Tamil](Language-tamil) | தமிழ் | 🟡 8.1 | gemma3:27b | 10 | 10 | self-reported |
| 9 | [Italian](Language-italian) | Italiano | 🟡 8.1 | gemma3:27b | 10 | 10 | self-reported |
| 10 | [Dutch](Language-dutch) | Nederlands | 🟡 8.1 | gemma3:27b | 10 | 10 | self-reported |
| 11 | [Vietnamese](Language-vietnamese) | Tiếng Việt | 🟡 8.0 | gemini-3.1-flash-lite | 40 | 40 | mixed |
| 12 | [Arabic](Language-arabic) | العربية | 🟡 8.0 | gemma3:27b | 10 | 10 | self-reported |
| 13 | [Chinese (Simplified)](Language-chinese-simplified) | 简体中文 | 🟡 7.9 | gemini-3.1-flash-lite | 44 | 44 | mixed |
| 14 | [German](Language-german) | Deutsch | 🟡 7.8 | gemma3:27b | 10 | 10 | self-reported |
| 15 | [Russian](Language-russian) | Русский | 🟡 7.8 | gemma3:27b | 10 | 10 | self-reported |

[View all 23 languages...](All-Languages)

---

## Quick Stats

- **Total Models Tested:** 4
- **Total Languages:** 23
- **Total Translations:** 362
- **Evaluator Model:** claude-opus-4-7-rubric-v1
- **Source Language:** English

---

## Categories

### By Language Category

#### European Major Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Swedish](Language-swedish) | 🟡 8.3 | gemma3:27b |
| [Danish](Language-danish) | 🟡 8.3 | gemma3:27b |
| [Spanish](Language-spanish) | 🟡 8.2 | gemini-3.1-flash-lite |
| [French](Language-french) | 🟡 8.2 | gemini-3.1-flash-lite |
| [English](Language-english) | 🟡 8.2 | gemini-3.1-flash-lite |
| [Italian](Language-italian) | 🟡 8.1 | gemma3:27b |
| [Dutch](Language-dutch) | 🟡 8.1 | gemma3:27b |
| [German](Language-german) | 🟡 7.8 | gemma3:27b |
| [Greek](Language-greek) | 🟡 7.7 | gemma3:27b |
| [Polish](Language-polish) | 🟡 7.7 | gemma3:27b |
| [Portuguese](Language-portuguese) | 🟡 7.5 | gemma3:27b |

#### Asian Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Indonesian](Language-indonesian) | 🟡 8.3 | gemma3:27b |
| [Hindi](Language-hindi) | 🟡 8.2 | gemma3:27b |
| [Tamil](Language-tamil) | 🟡 8.1 | gemma3:27b |
| [Vietnamese](Language-vietnamese) | 🟡 8.0 | gemini-3.1-flash-lite |
| [Chinese (Simplified)](Language-chinese-simplified) | 🟡 7.9 | gemini-3.1-flash-lite |
| [Korean](Language-korean) | 🟡 7.7 | gemma3:27b |
| [Bengali](Language-bengali) | 🟡 7.7 | gemma3:27b |
| [Thai](Language-thai) | 🟡 7.6 | gemma3:27b |
| [Japanese](Language-japanese) | 🟡 7.5 | gemma3:27b |

#### Semitic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Arabic](Language-arabic) | 🟡 8.0 | gemma3:27b |
| [Hebrew](Language-hebrew) | 🟡 7.7 | gemma3:27b |

#### Cyrillic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Russian](Language-russian) | 🟡 7.8 | gemma3:27b |


---

## Browse

- **By Language:** [All Languages](All-Languages)
- **By Model:** [All Models](All-Models)
- **Benchmark Documentation:** [How to Run Benchmarks](Benchmark-System)
- **Raw Data:** [Download JSON](https://github.com/hydropix/TranslateBookWithLLM/tree/main/benchmark/data/submissions)
- **Archived v1 benchmark:** [Archive-Index](Archive-Index) — previous methodology, kept for reference

---

*Generated by [TranslateBookWithLLM](https://github.com/hydropix/TranslateBookWithLLM) benchmark system*