# Chinese (Simplified) (简体中文)

**Category:** Asian Languages
**Script:** Han

---

## Summary

| Metric | Value |
|--------|-------|
| **Average Score** | 🟡 7.5/10 |
| **Accuracy** | 8.6/10 |
| **Fluency** | 8.7/10 |
| **Style** | 8.0/10 |
| **Total Tests** | 77 |
| **Best Model** | [claude-haiku-4.5](Model-claude-haiku-4-5) |
| **Worst Model** | [gemma3:27b](Model-gemma3-27b) |

---

## Model Comparison

| Model | Overall | Accuracy | Fluency | Style |
|-------|---------|----------|---------|-------|
| [claude-haiku-4.5](Model-claude-haiku-4-5) | 🟡 8.0 | 8.8 | 8.9 | 8.0 |
| [gemini-3.1-flash-lite](Model-gemini-3-1-flash-lite) | 🟡 8.0 | 8.9 | 8.8 | 8.3 |
| [qwen3.5:35b](Model-qwen3-5-35b) | 🟡 7.6 | 8.9 | 9.0 | 8.4 |
| [mistral-small-latest](Model-mistral-small-latest) | 🟡 7.6 | 8.5 | 8.7 | 8.0 |
| [gemma4:31b](Model-gemma4-31b) | 🟡 7.4 | 8.6 | 9.0 | 8.1 |
| [gemma4:e2b](Model-gemma4-e2b) | 🟡 7.1 | 8.2 | 7.8 | 7.2 |
| [gemma3:27b](Model-gemma3-27b) | 🟠 6.8 | 8.2 | 8.5 | 7.8 |

---

## Translation Examples

### こころ (夏目漱石, 1914)

**Model:** claude-haiku-4.5
**Score:** 🟢 9.0/10

<details>
<summary>View Translation</summary>

**Original (English):**
> 私はその人を常に先生と呼んでいた。だからここでもただ先生と書くだけで本名は打ち明けない。これは世間を憚る遠慮というよりも、その方が私にとって自然だからである。私はその人の記憶を呼び起すごとに、すぐ「先生」といいたくなる。筆を執っても心持は同じ事である。よそよそしい頭文字などはとても使う気にならない。

**Translation (Chinese (Simplified)):**
> 我一直都称那个人为先生。因此即使在这里，我也只是写"先生"，并不透露他的真名。这与其说是出于对世人的顾虑，不如说是因为这样对我来说更加自然。每当我回忆起那个人时，就会不由自主地想说"先生"。即便提笔写作，我的心情也是一样的。我实在没有心思去使用那些生疏的首字母缩写。

**Evaluator Feedback:**
> Elegant Sōseki in Mandarin: '与其说是出于对世人的顾虑，不如说是因为这样对我来说更加自然' captures 世間を憚る遠慮 nuance; '提笔写作，我的心情也是一样的' for 心持は同じ事である natural. Reflective register intact.

</details>

### こころ (夏目漱石, 1914)

**Model:** gemini-3.1-flash-lite
**Score:** 🟡 8.7/10

<details>
<summary>View Translation</summary>

**Original (English):**
> 私はその人を常に先生と呼んでいた。だからここでもただ先生と書くだけで本名は打ち明けない。これは世間を憚る遠慮というよりも、その方が私にとって自然だからである。私はその人の記憶を呼び起すごとに、すぐ「先生」といいたくなる。筆を執っても心持は同じ事である。よそよそしい頭文字などはとても使う気にならない。

**Translation (Chinese (Simplified)):**
> 我一直称呼那个人为“先生”。因此，在这里我也只写“先生”，而不透露他的真实姓名。这并非因为我顾忌世俗，而是因为对我而言，这样称呼更为自然。每当我回忆起那个人，总会脱口而出“先生”二字。即便提笔写下，心境亦是如此。那种冷冰冰的首字母缩写，我实在无法使用。

**Evaluator Feedback:**
> '先生' kept native, 顾忌世俗 captures 世間を憚る idiomatically. Sōseki's reflective register reads as natural classical-flavored modern Chinese.

</details>

### Relativity: The Special and General Theory (Albert Einstein, 1920)

**Model:** gemini-3.1-flash-lite
**Score:** 🟡 8.6/10

<details>
<summary>View Translation</summary>

**Original (English):**
> Now before the advent of the theory of relativity it had always tacitly been assumed in physics that the statement of time had an absolute significance, i.e. that it is independent of the state of motion of the body of reference. But we have just seen that this assumption is incompatible with the most natural definition of simultaneity; if we discard this assumption, then the conflict between the law of the propagation of light in vacuo and the principle of relativity (developed in Section VII) 

**Translation (Chinese (Simplified)):**
> 在相对论出现之前，物理学中一直默认时间具有绝对意义，即时间独立于参考体的运动状态。但我们刚刚已经看到，这一假设与最自然的“同时性”定义是不相容的；如果我们抛弃这一假设，那么真空光速传播定律与相对性原理（在第七节中阐述）之间的矛盾便会消失。

**Evaluator Feedback:**
> Standard Chinese physics terminology (真空, 同时性, 参考体). 'Statement of time' compressed to '时间' — slight semantic drift on the technical phrasing. −0.3 acc.

</details>


---

## Score Distribution

| Score Range | Count | Percentage |
|-------------|-------|------------|
| 🟢 Excellent (9-10) | 1 | 1.3% |
| 🟡 Good (7-8) | 59 | 76.6% |
| 🟠 Acceptable (5-6) | 17 | 22.1% |
| 🔴 Poor (3-4) | 0 | 0.0% |
| ⚫ Failed (1-2) | 0 | 0.0% |

---

[← Back to Home](Home) | [All Languages](All-Languages)