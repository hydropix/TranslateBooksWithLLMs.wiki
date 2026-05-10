# mistral-small-latest

**Ollama Model ID:** `mistral-small-latest`

---

## Summary

| Metric | Value |
|--------|-------|
| **Average Score** | 🟡 7.9/10 |
| **Accuracy** | 8.5/10 |
| **Fluency** | 8.8/10 |
| **Style** | 8.3/10 |
| **Languages Tested** | 5 |
| **Total Translations** | 45 |
| **Best Language** | [French](Language-french) (8.1) |
| **Worst Language** | [English](Language-english) (7.5) |

---

## Language Performance

### Top Languages

| Rank | Language | Overall | Accuracy | Fluency | Style |
|------|----------|---------|----------|---------|-------|
| 1 | [French](Language-french) | 🟡 8.1 | 8.6 | 8.8 | 8.5 |
| 2 | [Vietnamese](Language-vietnamese) | 🟡 8.0 | 8.3 | 8.8 | 8.2 |
| 3 | [Spanish](Language-spanish) | 🟡 8.0 | 8.8 | 8.8 | 8.3 |
| 4 | [Chinese (Simplified)](Language-chinese-simplified) | 🟡 7.8 | 8.5 | 8.7 | 8.0 |
| 5 | [English](Language-english) | 🟡 7.5 | 7.9 | 8.9 | 8.1 |


---

## Performance by Category

### European Major Languages

| Language | Overall | Accuracy | Fluency | Style |
|----------|---------|----------|---------|-------|
| [French](Language-french) | 🟡 8.1 | 8.6 | 8.8 | 8.5 |
| [Spanish](Language-spanish) | 🟡 8.0 | 8.8 | 8.8 | 8.3 |
| [English](Language-english) | 🟡 7.5 | 7.9 | 8.9 | 8.1 |

**Category Average:** 🟡 7.9

### Asian Languages

| Language | Overall | Accuracy | Fluency | Style |
|----------|---------|----------|---------|-------|
| [Vietnamese](Language-vietnamese) | 🟡 8.0 | 8.3 | 8.8 | 8.2 |
| [Chinese (Simplified)](Language-chinese-simplified) | 🟡 7.8 | 8.5 | 8.7 | 8.0 |

**Category Average:** 🟡 7.9


---

## Translation Examples

### Best Translation

**Chinese (Simplified)** - Moby-Dick
**Score:** 🟡 8.6/10

<details>
<summary>View Translation</summary>

**Original:**
> Call me Ishmael. Some years ago—never mind how long precisely—having little or no money in my purse, and nothing particular to interest me on shore, I thought I would sail about a little and see the watery part of the world. It is a way I have of driving off the spleen and regulating the circulation. Whenever I find myself growing grim about the mouth; whenever it is a damp, drizzly November in my soul, I account it high time to get to sea as soon as I can.

**Translation:**
> 叫我以实玛利吧。多年以前——具体多久，恕我无法细说——囊中羞涩，岸上也无甚可留恋之事，我便想四处航行，领略一下这水天一色的世界。这是我排遣忧郁、调和气血的法子。每当我察觉心情阴郁、面色阴沉之时；每当灵魂深处阴雨连绵、寒气逼人之际，我便认为该当尽快出海远行。

**Feedback:** Strong rendering: 以实玛利 (standard biblical), 囊中羞涩 (classical idiom for poverty), 忧郁 for 'spleen' all correct. Minor expansion 寒气逼人 added to 'drizzly November' but stays in register.

</details>

### Worst Translation

**Chinese (Simplified)** - Pride and Prejudice
**Score:** 🟠 6.2/10

<details>
<summary>View Translation</summary>

**Original:**
> It is a truth universally acknowledged, that a single man in possession of a good fortune, must be in want of a wife. However little known the feelings or views of such a man may be on his first entering a neighbourhood, this truth is so well fixed in the minds of the surrounding families, that he is considered as the rightful property of some one or other of their daughters.

**Translation:**
> 有钱的单身汉总是被认为需要娶位太太。当这样一个男人初到某个地方时，尽管他本人的感受和想法鲜为人知，但周围的家庭早已认定，他必然是某位姑娘的合法“猎物”。

**Feedback:** Famous opening 'It is a truth universally acknowledged' completely dropped — translation starts directly with the consequence (−1.5 acc, −1.5 sty, the iconic ironic frame is gone). 'Rightful property' rendered as 合法'猎物' (lawful prey) introduces a hunting metaphor not in source (−1.0 acc).

</details>

---

## Score Distribution

| Score Range | Count | Percentage |
|-------------|-------|------------|
| 🟢 Excellent (9-10) | 0 | 0.0% |
| 🟡 Good (7-8) | 43 | 95.6% |
| 🟠 Acceptable (5-6) | 2 | 4.4% |
| 🔴 Poor (3-4) | 0 | 0.0% |
| ⚫ Failed (1-2) | 0 | 0.0% |

---

## Performance Metrics

| Metric | Value |
|--------|-------|
| Average Translation Time | 2092.0ms |
| Success Rate | 100.0% |

---

[← Back to Home](Home) | [All Models](All-Models)