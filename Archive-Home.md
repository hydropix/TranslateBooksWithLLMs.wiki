# Translation Quality Benchmark

**Last updated:** 2026-03-07 16:35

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
| 1 | [translategemma:27b](Archive-Model-translategemma-27b) | 🟡 7.6 | 8.0 | 8.0 | 7.0 | 190 |
| 2 | [google/gemini-3-flash-preview](Archive-Model-google-gemini-3-flash-preview) | 🟡 7.6 | 7.9 | 7.4 | 7.3 | 95 |
| 3 | [mistralai/mistral-medium-3.1](Archive-Model-mistralai-mistral-medium-3-1) | 🟡 7.5 | 7.9 | 7.3 | 7.3 | 95 |
| 4 | [google/gemini-2.0-flash-001](Archive-Model-google-gemini-2-0-flash-001) | 🟡 7.4 | 8.0 | 7.3 | 7.2 | 95 |
| 5 | [gemma3:27b-it-qat](Archive-Model-gemma3-27b-it-qat) | 🟡 7.1 | 7.6 | 7.0 | 6.8 | 95 |
| 6 | [gemma3:27b](Archive-Model-gemma3-27b) | 🟡 7.1 | 7.7 | 7.1 | 6.8 | 95 |
| 7 | [translategemma:27b-it-q8_0](Archive-Model-translategemma-27b-it-q8_0) | 🟡 7.1 | 7.5 | 7.1 | 6.6 | 95 |
| 8 | [qwen3.5:35b](Archive-Model-qwen3-5-35b) | 🟠 6.9 | 7.4 | 7.2 | 6.4 | 95 |
| 9 | [ministral-3:14b](Archive-Model-ministral-3-14b) | 🟠 6.9 | 7.4 | 6.9 | 6.6 | 95 |
| 10 | [translategemma:12b-it-q4_K_M](Archive-Model-translategemma-12b-it-q4_k_m) | 🟠 6.8 | 7.3 | 6.8 | 6.2 | 95 |
| 11 | [translategemma:12b](Archive-Model-translategemma-12b) | 🟠 6.8 | 7.2 | 6.8 | 6.1 | 95 |
| 12 | [qwen3:30b](Archive-Model-qwen3-30b) | 🟠 6.7 | 7.4 | 6.7 | 6.4 | 95 |
| 13 | [gemma3:12b](Archive-Model-gemma3-12b) | 🟠 6.7 | 7.3 | 6.6 | 6.4 | 95 |
| 14 | [qwen3:30b-instruct](Archive-Model-qwen3-30b-instruct) | 🟠 6.6 | 7.2 | 6.6 | 6.2 | 95 |
| 15 | [mistral-small:24b](Archive-Model-mistral-small-24b) | 🟠 6.4 | 7.2 | 6.4 | 6.2 | 95 |
| 16 | [ministral-3](Archive-Model-ministral-3) | 🟠 6.3 | 7.0 | 6.2 | 5.9 | 95 |
| 17 | [translategemma:4b](Archive-Model-translategemma-4b) | 🟠 6.1 | 6.5 | 6.3 | 5.3 | 95 |
| 18 | [qwen3:14b](Archive-Model-qwen3-14b) | 🟠 6.0 | 6.7 | 6.0 | 5.7 | 95 |
| 19 | [translategemma:4b-it-q4_K_M](Archive-Model-translategemma-4b-it-q4_k_m) | 🟠 6.0 | 6.5 | 6.2 | 5.2 | 95 |
| 20 | [qwen3:4b](Archive-Model-qwen3-4b) | 🟠 5.9 | 6.7 | 5.8 | 5.5 | 95 |
| 21 | [gemma3:4b](Archive-Model-gemma3-4b) | 🟠 5.7 | 6.5 | 5.8 | 5.3 | 95 |
| 22 | [qwen3:8b](Archive-Model-qwen3-8b) | 🟠 5.5 | 6.3 | 5.4 | 5.2 | 95 |
| 23 | [qwen3.5:9b](Archive-Model-qwen3-5-9b) | 🟠 5.2 | 5.9 | 5.3 | 4.7 | 95 |
| 24 | [llama3.1:8b](Archive-Model-llama3-1-8b) | 🔴 4.2 | 4.9 | 4.2 | 3.8 | 95 |
| 25 | [llama3.2](Archive-Model-llama3-2) | ⚫ 2.5 | 3.4 | 2.5 | 2.3 | 95 |

---

## Language Rankings (Top 15)

Best translation quality by target language:

| Rank | Language | Native | Avg Score | Best Model | Tests |
|------|----------|--------|-----------|------------|-------|
| 1 | [Spanish](Archive-Language-spanish) | Español | 🟡 7.4 | qwen3.5:35b | 130 |
| 2 | [French](Archive-Language-french) | Français | 🟡 7.3 | mistralai/mistral-medium-3.1 | 130 |
| 3 | [Portuguese](Archive-Language-portuguese) | Português | 🟡 7.3 | translategemma:27b | 130 |
| 4 | [Chinese (Simplified)](Archive-Language-chinese-simplified) | 简体中文 | 🟡 7.1 | qwen3.5:9b | 130 |
| 5 | [Italian](Archive-Language-italian) | Italiano | 🟡 7.0 | qwen3.5:35b | 130 |
| 6 | [Chinese (Traditional)](Archive-Language-chinese-traditional) | 繁體中文 | 🟠 7.0 | qwen3.5:35b | 130 |
| 7 | [German](Archive-Language-german) | Deutsch | 🟠 6.9 | translategemma:27b | 130 |
| 8 | [Russian](Archive-Language-russian) | Русский | 🟠 6.8 | mistralai/mistral-medium-3.1 | 130 |
| 9 | [Vietnamese](Archive-Language-vietnamese) | Tiếng Việt | 🟠 6.5 | qwen3.5:35b | 130 |
| 10 | [Ukrainian](Archive-Language-ukrainian) | Українська | 🟠 6.3 | google/gemini-3-flash-preview | 130 |
| 11 | [Polish](Archive-Language-polish) | Polski | 🟠 6.3 | google/gemini-3-flash-preview | 130 |
| 12 | [Arabic](Archive-Language-arabic) | العربية | 🟠 6.3 | translategemma:27b | 130 |
| 13 | [Thai](Archive-Language-thai) | ไทย | 🟠 6.2 | translategemma:27b | 130 |
| 14 | [Japanese](Archive-Language-japanese) | 日本語 | 🟠 6.0 | google/gemini-3-flash-preview | 130 |
| 15 | [Korean](Archive-Language-korean) | 한국어 | 🟠 5.8 | google/gemini-2.0-flash-001 | 130 |

[View all 19 languages...](Archive-All-Languages)

---

## Quick Stats

- **Total Models Tested:** 25
- **Total Languages:** 19
- **Total Translations:** 2470
- **Evaluator Model:** anthropic/claude-haiku-4.5
- **Source Language:** English

---

## Categories

### By Language Category

#### European Major Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Spanish](Archive-Language-spanish) | 🟡 7.4 | qwen3.5:35b |
| [French](Archive-Language-french) | 🟡 7.3 | mistralai/mistral-medium-3.1 |
| [Portuguese](Archive-Language-portuguese) | 🟡 7.3 | translategemma:27b |
| [Italian](Archive-Language-italian) | 🟡 7.0 | qwen3.5:35b |
| [German](Archive-Language-german) | 🟠 6.9 | translategemma:27b |
| [Polish](Archive-Language-polish) | 🟠 6.3 | google/gemini-3-flash-preview |

#### Asian Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Chinese (Simplified)](Archive-Language-chinese-simplified) | 🟡 7.1 | qwen3.5:9b |
| [Chinese (Traditional)](Archive-Language-chinese-traditional) | 🟠 7.0 | qwen3.5:35b |
| [Vietnamese](Archive-Language-vietnamese) | 🟠 6.5 | qwen3.5:35b |
| [Thai](Archive-Language-thai) | 🟠 6.2 | translategemma:27b |
| [Japanese](Archive-Language-japanese) | 🟠 6.0 | google/gemini-3-flash-preview |
| [Korean](Archive-Language-korean) | 🟠 5.8 | google/gemini-2.0-flash-001 |
| [Hindi](Archive-Language-hindi) | 🟠 5.8 | google/gemini-3-flash-preview |
| [Tamil](Archive-Language-tamil) | 🟠 5.2 | translategemma:27b |
| [Bengali](Archive-Language-bengali) | 🟠 5.2 | google/gemini-3-flash-preview |

#### Cyrillic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Russian](Archive-Language-russian) | 🟠 6.8 | mistralai/mistral-medium-3.1 |
| [Ukrainian](Archive-Language-ukrainian) | 🟠 6.3 | google/gemini-3-flash-preview |

#### Semitic Languages

| Language | Avg Score | Best Model |
|----------|-----------|------------|
| [Arabic](Archive-Language-arabic) | 🟠 6.3 | translategemma:27b |
| [Hebrew](Archive-Language-hebrew) | 🟠 5.1 | gemma3:27b-it-qat |


---

## Browse

- **By Language:** [All Languages](Archive-All-Languages)
- **By Model:** [All Models](Archive-All-Models)
- **Benchmark Documentation:** [How to Run Benchmarks](Archive-Benchmark-System)
- **Raw Data:** [Download JSON](https://github.com/hydropix/TranslateBookWithLLM/tree/main/benchmark_results)

---

*Generated by [TranslateBookWithLLM](https://github.com/hydropix/TranslateBookWithLLM) benchmark system*