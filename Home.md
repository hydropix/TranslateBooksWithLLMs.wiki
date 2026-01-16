# Translation Quality Benchmark

**Last updated:** 2026-01-16 22:58

This wiki contains translation quality benchmarks for various LLM models across 19 languages.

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

| Rank | Model | Avg Score | Accuracy | Fluency | Style | Languages Tested |
|------|-------|-----------|----------|---------|-------|------------------|
| 1 | [mistralai/mistral-medium-3.1](Model-mistralai-mistral-medium-3-1) | 🟡 7.5 | 7.9 | 7.3 | 7.3 | 95 |
| 2 | [google/gemini-2.0-flash-001](Model-google-gemini-2-0-flash-001) | 🟡 7.4 | 8.0 | 7.3 | 7.2 | 95 |
| 3 | [gemma3:27b-it-qat](Model-gemma3-27b-it-qat) | 🟡 7.1 | 7.6 | 7.0 | 6.8 | 95 |
| 4 | [gemma3:27b](Model-gemma3-27b) | 🟡 7.1 | 7.7 | 7.1 | 6.8 | 95 |
| 5 | [ministral-3:14b](Model-ministral-3-14b) | 🟠 6.9 | 7.4 | 6.9 | 6.6 | 95 |
| 6 | [qwen3:30b](Model-qwen3-30b) | 🟠 6.7 | 7.4 | 6.7 | 6.4 | 95 |
| 7 | [gemma3:12b](Model-gemma3-12b) | 🟠 6.7 | 7.3 | 6.6 | 6.4 | 95 |
| 8 | [qwen3:30b-instruct](Model-qwen3-30b-instruct) | 🟠 6.6 | 7.2 | 6.6 | 6.2 | 95 |
| 9 | [mistral-small:24b](Model-mistral-small-24b) | 🟠 6.4 | 7.2 | 6.4 | 6.2 | 95 |
| 10 | [ministral-3](Model-ministral-3) | 🟠 6.3 | 7.0 | 6.2 | 5.9 | 95 |
| 11 | [qwen3:14b](Model-qwen3-14b) | 🟠 6.0 | 6.7 | 6.0 | 5.7 | 95 |
| 12 | [qwen3:4b](Model-qwen3-4b) | 🟠 5.9 | 6.7 | 5.8 | 5.5 | 95 |
| 13 | [gemma3:4b](Model-gemma3-4b) | 🟠 5.7 | 6.5 | 5.8 | 5.3 | 95 |
| 14 | [qwen3:8b](Model-qwen3-8b) | 🟠 5.5 | 6.3 | 5.4 | 5.2 | 95 |
| 15 | [llama3.1:8b](Model-llama3-1-8b) | 🔴 4.2 | 4.9 | 4.2 | 3.8 | 95 |
| 16 | [llama3.2](Model-llama3-2) | ⚫ 2.5 | 3.4 | 2.5 | 2.3 | 95 |

---

## Language Rankings (Top 15)

Best translation quality by target language:

| Rank | Language | Native | Avg Score | Best Model | Tests |
|------|----------|--------|-----------|------------|-------|
| 1 | [Spanish](Language-spanish) | Español | 🟡 7.3 | mistralai/mistral-medium-3.1 | 80 |
| 2 | [French](Language-french) | Français | 🟡 7.1 | mistralai/mistral-medium-3.1 | 80 |
| 3 | [Portuguese](Language-portuguese) | Português | 🟡 7.1 | qwen3:30b-instruct | 80 |
| 4 | [Italian](Language-italian) | Italiano | 🟠 7.0 | google/gemini-2.0-flash-001 | 80 |
| 5 | [Chinese (Traditional)](Language-chinese-traditional) | 繁體中文 | 🟠 6.8 | qwen3:30b | 80 |
| 6 | [Chinese (Simplified)](Language-chinese-simplified) | 简体中文 | 🟠 6.8 | qwen3:30b-instruct | 80 |
| 7 | [German](Language-german) | Deutsch | 🟠 6.8 | ministral-3:14b | 80 |
| 8 | [Russian](Language-russian) | Русский | 🟠 6.5 | mistralai/mistral-medium-3.1 | 80 |
| 9 | [Vietnamese](Language-vietnamese) | Tiếng Việt | 🟠 6.3 | mistralai/mistral-medium-3.1 | 80 |
| 10 | [Polish](Language-polish) | Polski | 🟠 6.2 | mistralai/mistral-medium-3.1 | 80 |
| 11 | [Ukrainian](Language-ukrainian) | Українська | 🟠 6.0 | google/gemini-2.0-flash-001 | 80 |
| 12 | [Thai](Language-thai) | ไทย | 🟠 5.9 | mistralai/mistral-medium-3.1 | 80 |
| 13 | [Arabic](Language-arabic) | العربية | 🟠 5.8 | gemma3:27b-it-qat | 80 |
| 14 | [Japanese](Language-japanese) | 日本語 | 🟠 5.8 | gemma3:27b | 80 |
| 15 | [Hindi](Language-hindi) | हिन्दी | 🟠 5.6 | google/gemini-2.0-flash-001 | 80 |

[View all 19 languages...](All-Languages)

---

## Quick Stats

- **Total Models Tested:** 16
- **Total Languages:** 19
- **Total Translations:** 1520
- **Evaluator Model:** anthropic/claude-haiku-4.5
- **Source Language:** English

---

## Categories

### By Language Category

#### European Major Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Spanish](Language-spanish) | 🟡 7.3 | mistralai/mistral-medium-3.1 |
| [French](Language-french) | 🟡 7.1 | mistralai/mistral-medium-3.1 |
| [Portuguese](Language-portuguese) | 🟡 7.1 | qwen3:30b-instruct |
| [Italian](Language-italian) | 🟠 7.0 | google/gemini-2.0-flash-001 |
| [German](Language-german) | 🟠 6.8 | ministral-3:14b |
| [Polish](Language-polish) | 🟠 6.2 | mistralai/mistral-medium-3.1 |

#### Asian Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Chinese (Traditional)](Language-chinese-traditional) | 🟠 6.8 | qwen3:30b |
| [Chinese (Simplified)](Language-chinese-simplified) | 🟠 6.8 | qwen3:30b-instruct |
| [Vietnamese](Language-vietnamese) | 🟠 6.3 | mistralai/mistral-medium-3.1 |
| [Thai](Language-thai) | 🟠 5.9 | mistralai/mistral-medium-3.1 |
| [Japanese](Language-japanese) | 🟠 5.8 | gemma3:27b |
| [Hindi](Language-hindi) | 🟠 5.6 | google/gemini-2.0-flash-001 |
| [Korean](Language-korean) | 🟠 5.6 | google/gemini-2.0-flash-001 |
| [Tamil](Language-tamil) | 🔴 4.8 | mistralai/mistral-medium-3.1 |
| [Bengali](Language-bengali) | 🔴 4.8 | mistralai/mistral-medium-3.1 |

#### Cyrillic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Russian](Language-russian) | 🟠 6.5 | mistralai/mistral-medium-3.1 |
| [Ukrainian](Language-ukrainian) | 🟠 6.0 | google/gemini-2.0-flash-001 |

#### Semitic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Arabic](Language-arabic) | 🟠 5.8 | gemma3:27b-it-qat |
| [Hebrew](Language-hebrew) | 🔴 4.7 | gemma3:27b-it-qat |


---

## Browse

- **By Language:** [All Languages](All-Languages)
- **By Model:** [All Models](All-Models)
- **Benchmark Documentation:** [How to Run Benchmarks](Benchmark-System)
- **Raw Data:** [Download JSON](https://github.com/hydropix/TranslateBookWithLLM/tree/main/benchmark_results)

---

*Generated by [TranslateBookWithLLM](https://github.com/hydropix/TranslateBookWithLLM) benchmark system*