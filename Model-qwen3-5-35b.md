# qwen3.5:35b

**Ollama Model ID:** `qwen3.5:35b`

---

## Summary

| Metric | Value |
|--------|-------|
| **Average Score** | 🟡 7.7/10 |
| **Accuracy** | 8.9/10 |
| **Fluency** | 9.0/10 |
| **Style** | 8.3/10 |
| **Languages Tested** | 5 |
| **Total Translations** | 45 |
| **Best Language** | [Vietnamese](Language-vietnamese) (7.8) |
| **Worst Language** | [Chinese (Simplified)](Language-chinese-simplified) (7.6) |

---

## Language Performance

### Top Languages

| Rank | Language | Overall | Accuracy | Fluency | Style |
|------|----------|---------|----------|---------|-------|
| 1 | [Vietnamese](Language-vietnamese) | 🟡 7.8 | 8.9 | 9.2 | 8.4 |
| 2 | [French](Language-french) | 🟡 7.7 | 9.0 | 8.8 | 8.3 |
| 3 | [Spanish](Language-spanish) | 🟡 7.7 | 8.9 | 9.1 | 8.2 |
| 4 | [English](Language-english) | 🟡 7.7 | 8.6 | 8.9 | 8.1 |
| 5 | [Chinese (Simplified)](Language-chinese-simplified) | 🟡 7.6 | 8.9 | 9.0 | 8.4 |


---

## Performance by Category

### Asian Languages

| Language | Overall | Accuracy | Fluency | Style |
|----------|---------|----------|---------|-------|
| [Vietnamese](Language-vietnamese) | 🟡 7.8 | 8.9 | 9.2 | 8.4 |
| [Chinese (Simplified)](Language-chinese-simplified) | 🟡 7.6 | 8.9 | 9.0 | 8.4 |

**Category Average:** 🟡 7.7

### European Major Languages

| Language | Overall | Accuracy | Fluency | Style |
|----------|---------|----------|---------|-------|
| [French](Language-french) | 🟡 7.7 | 9.0 | 8.8 | 8.3 |
| [Spanish](Language-spanish) | 🟡 7.7 | 8.9 | 9.1 | 8.2 |
| [English](Language-english) | 🟡 7.7 | 8.6 | 8.9 | 8.1 |

**Category Average:** 🟡 7.7


---

## Translation Examples

### Best Translation

**Spanish** - Relativity: The Special and General Theory
**Score:** 🟡 8.7/10

<details>
<summary>View Translation</summary>

**Original:**
> Now before the advent of the theory of relativity it had always tacitly been assumed in physics that the statement of time had an absolute significance, i.e. that it is independent of the state of motion of the body of reference. But we have just seen that this assumption is incompatible with the most natural definition of simultaneity; if we discard this assumption, then the conflict between the law of the propagation of light in vacuo and the principle of relativity (developed in Section VII) 

**Translation:**
> Antes de la llegada de la teoría de la relatividad, en física se había dado por supuesta tácitamente la afirmación de que el tiempo tenía un significado absoluto, es decir, que era independiente del estado de movimiento del cuerpo de referencia. Pero acabamos de ver que esta suposición es incompatible con la definición más natural de simultaneidad; si descartamos tal suposición, la contradicción entre la ley de propagación de la luz en el vacío y el principio de relatividad (desarrollado en la S

**Feedback:** Clean Spanish technical prose; 'in vacuo' → 'en el vacío' correct; tacitamente, simultaneidad, ley de propagación all idiomatic. Best of qwen3.5's en→es batch.

</details>

### Worst Translation

**Vietnamese** - Moby-Dick
**Score:** 🟠 5.5/10

<details>
<summary>View Translation</summary>

**Original:**
> Call me Ishmael. Some years ago—never mind how long precisely—having little or no money in my purse, and nothing particular to interest me on shore, I thought I would sail about a little and see the watery part of the world. It is a way I have of driving off the spleen and regulating the circulation. Whenever I find myself growing grim about the mouth; whenever it is a damp, drizzly November in my soul, I account it high time to get to sea as soon as I can.

**Translation:**
> Hãy gọi tôi là Ishmael. Cách đây vài năm—không cần phải nói chính xác là bao lâu—khi ví tiền không có mấy tiền, và trên bờ không có gì đặc biệt khiến tôi quan tâm, tôi nghĩ mình sẽ chèo lái một chuyến hải hành ngắn để thăm dò phần đại dương của thế giới. Đó là cách riêng của tôi để xua đuổi sự u uất và điều hòa lưu thông máu.每当 tôi thấy miệng mình trở nên căng thẳng; whenever trong tâm hồn tôi là một tháng Chín ẩm ướt, mưa phùn, tôi coi đó là thời điểm cao quý để ra biển càng sớm càng tốt.

**Feedback:** Hard fail: stray Chinese 每当 and English 'whenever' left in Vietnamese output (-1.5 acc, -1.0 flu, mixed scripts); 'November' → 'tháng Chín' (September!) is a 2-month hallucination (-2.0 acc); 'grim about the mouth' → 'căng thẳng' (tense) (-0.3 acc). Translation breaks down halfway through.

</details>

---

## Score Distribution

| Score Range | Count | Percentage |
|-------------|-------|------------|
| 🟢 Excellent (9-10) | 0 | 0.0% |
| 🟡 Good (7-8) | 37 | 82.2% |
| 🟠 Acceptable (5-6) | 8 | 17.8% |
| 🔴 Poor (3-4) | 0 | 0.0% |
| ⚫ Failed (1-2) | 0 | 0.0% |

---

## Performance Metrics

| Metric | Value |
|--------|-------|
| Average Translation Time | 4006.0ms |
| Success Rate | 100.0% |

---

[← Back to Home](Home) | [All Models](All-Models)