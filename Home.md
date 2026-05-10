# Translation Quality Benchmark

**Last updated:** 2026-05-10 12:59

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
| 1 | [gemini-3.1-flash-lite](Model-gemini-3-1-flash-lite) | 🟡 8.3 | 8.9 | 8.8 | 8.4 | 45 | 45 | verified |
| 2 | [gemma4:31b](Model-gemma4-31b) | 🟡 8.0 | 8.5 | 8.4 | 8.3 | 227 | 227 | self-reported |
| 3 | [mistral-small-latest](Model-mistral-small-latest) | 🟡 8.0 | 8.5 | 8.8 | 8.3 | 45 | 45 | verified |
| 4 | [gemma3:27b](Model-gemma3-27b) | 🟡 7.7 | 8.1 | 8.3 | 8.0 | 227 | 227 | self-reported |

---

## Language Rankings (Top 15)

Best translation quality by target language:

| Rank | Language | Native | Avg Score | Best Model | Tests | Obs | Verified |
|------|----------|--------|-----------|------------|-------|-----|----------|
| 1 | [Indonesian](Language-indonesian) | Bahasa Indonesia | 🟡 8.2 | gemma4:31b | 20 | 20 | self-reported |
| 2 | [Danish](Language-danish) | Dansk | 🟡 8.2 | gemma3:27b | 20 | 20 | self-reported |
| 3 | [Dutch](Language-dutch) | Nederlands | 🟡 8.1 | gemma4:31b | 20 | 20 | self-reported |
| 4 | [Hindi](Language-hindi) | हिन्दी | 🟡 8.1 | gemma4:31b | 20 | 20 | self-reported |
| 5 | [Swedish](Language-swedish) | Svenska | 🟡 8.0 | gemma3:27b | 20 | 20 | self-reported |
| 6 | [Arabic](Language-arabic) | العربية | 🟡 8.0 | gemma4:31b | 20 | 20 | self-reported |
| 7 | [Italian](Language-italian) | Italiano | 🟡 8.0 | gemma4:31b | 20 | 20 | self-reported |
| 8 | [Korean](Language-korean) | 한국어 | 🟡 8.0 | gemma4:31b | 20 | 20 | self-reported |
| 9 | [French](Language-french) | Français | 🟡 7.9 | gemini-3.1-flash-lite | 40 | 40 | mixed |
| 10 | [Portuguese](Language-portuguese) | Português | 🟡 7.9 | gemma4:31b | 20 | 20 | self-reported |
| 11 | [Thai](Language-thai) | ไทย | 🟡 7.9 | gemma4:31b | 20 | 20 | self-reported |
| 12 | [Bengali](Language-bengali) | বাংলা | 🟡 7.9 | gemma4:31b | 20 | 20 | self-reported |
| 13 | [Polish](Language-polish) | Polski | 🟡 7.9 | gemma4:31b | 20 | 20 | self-reported |
| 14 | [Tamil](Language-tamil) | தமிழ் | 🟡 7.9 | gemma3:27b | 20 | 20 | self-reported |
| 15 | [Russian](Language-russian) | Русский | 🟡 7.9 | gemma4:31b | 20 | 20 | self-reported |

[View all 23 languages...](All-Languages)

---

## Quick Stats

- **Total Models Tested:** 4
- **Total Languages:** 23
- **Total Translations:** 544
- **Evaluator Model:** claude-opus-4-7-rubric-v1-reranked
- **Source Language:** English

---

## Categories

### By Language Category

#### Asian Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Indonesian](Language-indonesian) | 🟡 8.2 | gemma4:31b |
| [Hindi](Language-hindi) | 🟡 8.1 | gemma4:31b |
| [Korean](Language-korean) | 🟡 8.0 | gemma4:31b |
| [Thai](Language-thai) | 🟡 7.9 | gemma4:31b |
| [Bengali](Language-bengali) | 🟡 7.9 | gemma4:31b |
| [Tamil](Language-tamil) | 🟡 7.9 | gemma3:27b |
| [Vietnamese](Language-vietnamese) | 🟡 7.8 | gemini-3.1-flash-lite |
| [Japanese](Language-japanese) | 🟡 7.8 | gemma4:31b |
| [Chinese (Simplified)](Language-chinese-simplified) | 🟡 7.7 | gemini-3.1-flash-lite |

#### European Major Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Danish](Language-danish) | 🟡 8.2 | gemma3:27b |
| [Dutch](Language-dutch) | 🟡 8.1 | gemma4:31b |
| [Swedish](Language-swedish) | 🟡 8.0 | gemma3:27b |
| [Italian](Language-italian) | 🟡 8.0 | gemma4:31b |
| [French](Language-french) | 🟡 7.9 | gemini-3.1-flash-lite |
| [Portuguese](Language-portuguese) | 🟡 7.9 | gemma4:31b |
| [Polish](Language-polish) | 🟡 7.9 | gemma4:31b |
| [German](Language-german) | 🟡 7.9 | gemma4:31b |
| [Spanish](Language-spanish) | 🟡 7.8 | gemini-3.1-flash-lite |
| [English](Language-english) | 🟡 7.8 | gemini-3.1-flash-lite |
| [Greek](Language-greek) | 🟠 7.0 | gemma3:27b |

#### Semitic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Arabic](Language-arabic) | 🟡 8.0 | gemma4:31b |
| [Hebrew](Language-hebrew) | 🟡 7.8 | gemma4:31b |

#### Cyrillic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Russian](Language-russian) | 🟡 7.9 | gemma4:31b |


---

## Browse

- **By Language:** [All Languages](All-Languages)
- **By Model:** [All Models](All-Models)
- **Benchmark Documentation:** [How to Run Benchmarks](Benchmark-System)
- **Raw Data:** [Download JSON](https://github.com/hydropix/TranslateBookWithLLM/tree/main/benchmark/data/submissions)
- **Archived v1 benchmark:** [Archive-Index](Archive-Index) — previous methodology, kept for reference

---

*Generated by [TranslateBookWithLLM](https://github.com/hydropix/TranslateBookWithLLM) benchmark system*