# gemma4:31b

**Ollama Model ID:** `gemma4:31b`

---

## Summary

| Metric | Value |
|--------|-------|
| **Average Score** | 🟡 8.2/10 |
| **Accuracy** | 8.7/10 |
| **Fluency** | 8.9/10 |
| **Style** | 8.3/10 |
| **Languages Tested** | 5 |
| **Total Translations** | 45 |
| **Best Language** | [English](Language-english) (8.4) |
| **Worst Language** | [Vietnamese](Language-vietnamese) (8.0) |

---

## Language Performance

### Top Languages

| Rank | Language | Overall | Accuracy | Fluency | Style |
|------|----------|---------|----------|---------|-------|
| 1 | [English](Language-english) | 🟡 8.4 | 8.6 | 9.0 | 8.4 |
| 2 | [Spanish](Language-spanish) | 🟡 8.3 | 8.9 | 8.7 | 8.4 |
| 3 | [French](Language-french) | 🟡 8.3 | 8.8 | 8.9 | 8.4 |
| 4 | [Chinese (Simplified)](Language-chinese-simplified) | 🟡 8.1 | 8.6 | 9.0 | 8.1 |
| 5 | [Vietnamese](Language-vietnamese) | 🟡 8.0 | 8.6 | 9.0 | 8.2 |


---

## Performance by Category

### European Major Languages

| Language | Overall | Accuracy | Fluency | Style |
|----------|---------|----------|---------|-------|
| [English](Language-english) | 🟡 8.4 | 8.6 | 9.0 | 8.4 |
| [Spanish](Language-spanish) | 🟡 8.3 | 8.9 | 8.7 | 8.4 |
| [French](Language-french) | 🟡 8.3 | 8.8 | 8.9 | 8.4 |

**Category Average:** 🟡 8.3

### Asian Languages

| Language | Overall | Accuracy | Fluency | Style |
|----------|---------|----------|---------|-------|
| [Chinese (Simplified)](Language-chinese-simplified) | 🟡 8.1 | 8.6 | 9.0 | 8.1 |
| [Vietnamese](Language-vietnamese) | 🟡 8.0 | 8.6 | 9.0 | 8.2 |

**Category Average:** 🟡 8.0


---

## Translation Examples

### Best Translation

**Chinese (Simplified)** - Relativity: The Special and General Theory
**Score:** 🟡 8.5/10

<details>
<summary>View Translation</summary>

**Original:**
> Now before the advent of the theory of relativity it had always tacitly been assumed in physics that the statement of time had an absolute significance, i.e. that it is independent of the state of motion of the body of reference. But we have just seen that this assumption is incompatible with the most natural definition of simultaneity; if we discard this assumption, then the conflict between the law of the propagation of light in vacuo and the principle of relativity (developed in Section VII) 

**Translation:**
> 在相对论出现之前，物理学中一直默认时间具有绝对意义，也就是说，时间独立于参考系的运动状态。但我们刚才已经看到，这一假设与最自然的同步性定义是不兼容的；如果我们摒弃这一假设，那么真空光传播定律与相对性原理（将在第七节中详细阐述）之间的矛盾就随之消失了。

**Feedback:** Clean technical Chinese for relativity passage; minor tense/aspect drift on 'developed in Section VII' rendered as 将...阐述 (future) instead of past (-0.5 acc), but logical structure intact.

</details>

### Worst Translation

**French** - The Picture of Dorian Gray
**Score:** 🟡 7.0/10

<details>
<summary>View Translation</summary>

**Original:**
> The studio was filled with the rich odour of roses, and when the light summer wind stirred amidst the trees of the garden, there came through the open door the heavy scent of the lilac, or the more delicate perfume of the pink-flowering thorn. From the corner of the divan of Persian saddle-bags on which he was lying, smoking, as was his custom, innumerable cigarettes, Lord Henry Wotton could just catch the gleam of the honey-sweet and honey-coloured blossoms of a laburnum.

**Translation:**
> Le studio était imprégné du parfum riche des roses, et quand la légère brise d'été s'agitait parmi les arbres du jardin, s'engouffrait par la porte ouverte l'odeur lourde du lilas ou le parfum plus délicat de l'églantier. Du coin du divan fait de sacoches persanes sur lequel il était allongé, fumant, selon son habitude, d'innombrables cigarettes, Lord Henry Wotton pouvait tout juste apercevoir l'éclat des fleurs couleur de miel et au parfum sucré d'un laburnum.

**Feedback:** Rubric-example errors recur: 'pink-flowering thorn' → 'églantier' (wild rose, not aubépine) (-0.5 acc); 'laburnum' left untranslated in French target (should be 'cytise') (-1.5 acc, -1.0 fluency); 'sacoches persanes' is correct for saddle-bags.

</details>

---

## Score Distribution

| Score Range | Count | Percentage |
|-------------|-------|------------|
| 🟢 Excellent (9-10) | 0 | 0.0% |
| 🟡 Good (7-8) | 45 | 100.0% |
| 🟠 Acceptable (5-6) | 0 | 0.0% |
| 🔴 Poor (3-4) | 0 | 0.0% |
| ⚫ Failed (1-2) | 0 | 0.0% |

---

## Performance Metrics

| Metric | Value |
|--------|-------|
| Average Translation Time | 3910.0ms |
| Success Rate | 100.0% |

---

[← Back to Home](Home) | [All Models](All-Models)