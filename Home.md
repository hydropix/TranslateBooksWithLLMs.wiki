# Translation Quality Benchmark

**Last updated:** 2025-12-23 23:19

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
| 1 | [gemma3:27b-it-qat](Model-gemma3-27b-it-qat) | 🟡 7.1 | 7.6 | 7.0 | 6.8 | 95 |
| 2 | [gemma3:27b](Model-gemma3-27b) | 🟡 7.1 | 7.7 | 7.1 | 6.8 | 95 |
| 3 | [ministral-3:14b](Model-ministral-3-14b) | 🟠 6.9 | 7.4 | 6.9 | 6.6 | 95 |
| 4 | [qwen3:30b](Model-qwen3-30b) | 🟠 6.7 | 7.4 | 6.7 | 6.4 | 95 |
| 5 | [gemma3:12b](Model-gemma3-12b) | 🟠 6.7 | 7.3 | 6.6 | 6.4 | 95 |
| 6 | [qwen3:30b-instruct](Model-qwen3-30b-instruct) | 🟠 6.6 | 7.2 | 6.6 | 6.2 | 95 |
| 7 | [mistral-small:24b](Model-mistral-small-24b) | 🟠 6.4 | 7.2 | 6.4 | 6.2 | 95 |
| 8 | [ministral-3](Model-ministral-3) | 🟠 6.3 | 7.0 | 6.2 | 5.9 | 95 |
| 9 | [qwen3:14b](Model-qwen3-14b) | 🟠 6.0 | 6.7 | 6.0 | 5.7 | 95 |
| 10 | [qwen3:4b](Model-qwen3-4b) | 🟠 5.9 | 6.7 | 5.8 | 5.5 | 95 |
| 11 | [gemma3:4b](Model-gemma3-4b) | 🟠 5.7 | 6.5 | 5.8 | 5.3 | 95 |
| 12 | [qwen3:8b](Model-qwen3-8b) | 🟠 5.5 | 6.3 | 5.4 | 5.2 | 95 |
| 13 | [llama3.1:8b](Model-llama3-1-8b) | 🔴 4.2 | 4.9 | 4.2 | 3.8 | 95 |
| 14 | [llama3.2](Model-llama3-2) | ⚫ 2.5 | 3.4 | 2.5 | 2.3 | 95 |

---

## Language Rankings (Top 15)

Best translation quality by target language:

| Rank | Language | Native | Avg Score | Best Model | Tests |
|------|----------|--------|-----------|------------|-------|
| 1 | [Spanish](Language-spanish) | Español | 🟡 7.1 | gemma3:27b-it-qat | 70 |
| 2 | [Portuguese](Language-portuguese) | Português | 🟡 7.0 | qwen3:30b-instruct | 70 |
| 3 | [French](Language-french) | Français | 🟠 7.0 | ministral-3:14b | 70 |
| 4 | [Italian](Language-italian) | Italiano | 🟠 6.8 | gemma3:27b | 70 |
| 5 | [Chinese (Traditional)](Language-chinese-traditional) | 繁體中文 | 🟠 6.7 | qwen3:30b | 70 |
| 6 | [Chinese (Simplified)](Language-chinese-simplified) | 简体中文 | 🟠 6.7 | qwen3:30b-instruct | 70 |
| 7 | [German](Language-german) | Deutsch | 🟠 6.6 | ministral-3:14b | 70 |
| 8 | [Russian](Language-russian) | Русский | 🟠 6.3 | gemma3:27b | 70 |
| 9 | [Vietnamese](Language-vietnamese) | Tiếng Việt | 🟠 6.2 | gemma3:27b-it-qat | 70 |
| 10 | [Polish](Language-polish) | Polski | 🟠 6.0 | ministral-3:14b | 70 |
| 11 | [Thai](Language-thai) | ไทย | 🟠 5.8 | gemma3:12b | 70 |
| 12 | [Ukrainian](Language-ukrainian) | Українська | 🟠 5.8 | gemma3:27b-it-qat | 70 |
| 13 | [Arabic](Language-arabic) | العربية | 🟠 5.7 | gemma3:27b-it-qat | 70 |
| 14 | [Japanese](Language-japanese) | 日本語 | 🟠 5.5 | gemma3:27b | 70 |
| 15 | [Hindi](Language-hindi) | हिन्दी | 🟠 5.4 | gemma3:27b | 70 |

[View all 19 languages...](All-Languages)

---

## Quick Stats

- **Total Models Tested:** 14
- **Total Languages:** 19
- **Total Translations:** 1330
- **Evaluator Model:** anthropic/claude-haiku-4.5
- **Source Language:** English

---

## Categories

### By Language Category

#### European Major Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Spanish](Language-spanish) | 🟡 7.1 | gemma3:27b-it-qat |
| [Portuguese](Language-portuguese) | 🟡 7.0 | qwen3:30b-instruct |
| [French](Language-french) | 🟠 7.0 | ministral-3:14b |
| [Italian](Language-italian) | 🟠 6.8 | gemma3:27b |
| [German](Language-german) | 🟠 6.6 | ministral-3:14b |
| [Polish](Language-polish) | 🟠 6.0 | ministral-3:14b |

#### Asian Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Chinese (Traditional)](Language-chinese-traditional) | 🟠 6.7 | qwen3:30b |
| [Chinese (Simplified)](Language-chinese-simplified) | 🟠 6.7 | qwen3:30b-instruct |
| [Vietnamese](Language-vietnamese) | 🟠 6.2 | gemma3:27b-it-qat |
| [Thai](Language-thai) | 🟠 5.8 | gemma3:12b |
| [Japanese](Language-japanese) | 🟠 5.5 | gemma3:27b |
| [Hindi](Language-hindi) | 🟠 5.4 | gemma3:27b |
| [Korean](Language-korean) | 🟠 5.3 | gemma3:27b-it-qat |
| [Tamil](Language-tamil) | 🔴 4.6 | gemma3:27b-it-qat |
| [Bengali](Language-bengali) | 🔴 4.5 | ministral-3:14b |

#### Cyrillic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Russian](Language-russian) | 🟠 6.3 | gemma3:27b |
| [Ukrainian](Language-ukrainian) | 🟠 5.8 | gemma3:27b-it-qat |

#### Semitic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Arabic](Language-arabic) | 🟠 5.7 | gemma3:27b-it-qat |
| [Hebrew](Language-hebrew) | 🔴 4.3 | gemma3:27b-it-qat |


---

## Browse

- **By Language:** [All Languages](All-Languages)
- **By Model:** [All Models](All-Models)
- **Benchmark Documentation:** [How to Run Benchmarks](Benchmark-System)
- **Raw Data:** [Download JSON](https://github.com/hydropix/TranslateBookWithLLM/tree/main/benchmark_results)

---

*Generated by [TranslateBookWithLLM](https://github.com/hydropix/TranslateBookWithLLM) benchmark system*