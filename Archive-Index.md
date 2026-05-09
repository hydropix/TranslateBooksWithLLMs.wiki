# Archived Benchmark (v1)

These pages are the previous version of the TranslateBookWithLLM benchmark,
kept here for historical reference.

## What changed in v2

- **Stronger judge.** v1 used `gemini-3-flash-preview`; v2 uses Claude Opus 4.7 applying a formal rubric (`docs/JUDGE_RUBRIC.md`).
- **Multiple source languages.** v1 only translated from English. v2 covers 8 canonical pairs, including `ja:en`, `ko:en`, `zh-Hans:en`, and `ja:zh-Hans`.
- **17 reference texts** across literary, scientific, philosophical, narrative and essay registers (vs 5 19th-c. English novels in v1).
- **Aggregated scoring.** Multiple contributors can submit results for the same `(model, text, language)` triple; the wiki shows the median and the number of observations.

For the current benchmark see [Home](Home).

---

## Archived pages

### Landing page

- [Archived Home](Archive-Home)

### Cross-cutting tables

- [All Languages](Archive-All-Languages)
- [All Models](Archive-All-Models)

### Per-language pages

- [Arabic](Archive-Language-arabic)
- [Bengali](Archive-Language-bengali)
- [Chinese Simplified](Archive-Language-chinese-simplified)
- [Chinese Traditional](Archive-Language-chinese-traditional)
- [French](Archive-Language-french)
- [German](Archive-Language-german)
- [Hebrew](Archive-Language-hebrew)
- [Hindi](Archive-Language-hindi)
- [Italian](Archive-Language-italian)
- [Japanese](Archive-Language-japanese)
- [Korean](Archive-Language-korean)
- [Polish](Archive-Language-polish)
- [Portuguese](Archive-Language-portuguese)
- [Russian](Archive-Language-russian)
- [Spanish](Archive-Language-spanish)
- [Tamil](Archive-Language-tamil)
- [Thai](Archive-Language-thai)
- [Ukrainian](Archive-Language-ukrainian)
- [Vietnamese](Archive-Language-vietnamese)

### Per-model pages

- [gemma3 12b](Archive-Model-gemma3-12b)
- [gemma3 27b it qat](Archive-Model-gemma3-27b-it-qat)
- [gemma3 27b](Archive-Model-gemma3-27b)
- [gemma3 4b](Archive-Model-gemma3-4b)
- [glm 4 7 flash latest](Archive-Model-glm-4-7-flash-latest)
- [google gemini 2 0 flash 001](Archive-Model-google-gemini-2-0-flash-001)
- [google gemini 3 flash preview](Archive-Model-google-gemini-3-flash-preview)
- [llama3 1 8b](Archive-Model-llama3-1-8b)
- [llama3 2](Archive-Model-llama3-2)
- [ministral 3 14b](Archive-Model-ministral-3-14b)
- [ministral 3](Archive-Model-ministral-3)
- [mistral small 24b](Archive-Model-mistral-small-24b)
- [mistralai mistral medium 3 1](Archive-Model-mistralai-mistral-medium-3-1)
- [qwen3 14b](Archive-Model-qwen3-14b)
- [qwen3 30b instruct](Archive-Model-qwen3-30b-instruct)
- [qwen3 30b](Archive-Model-qwen3-30b)
- [qwen3 4b](Archive-Model-qwen3-4b)
- [qwen3 5 35b](Archive-Model-qwen3-5-35b)
- [qwen3 5 9b](Archive-Model-qwen3-5-9b)
- [qwen3 8b](Archive-Model-qwen3-8b)
- [translategemma 12b it q4_k_m](Archive-Model-translategemma-12b-it-q4_k_m)
- [translategemma 12b](Archive-Model-translategemma-12b)
- [translategemma 27b it q8_0](Archive-Model-translategemma-27b-it-q8_0)
- [translategemma 27b](Archive-Model-translategemma-27b)
- [translategemma 4b it q4_k_m](Archive-Model-translategemma-4b-it-q4_k_m)
- [translategemma 4b](Archive-Model-translategemma-4b)

### Other archived pages

- [Archive-Benchmark-System](Archive-Benchmark-System)
