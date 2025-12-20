# Bengali (বাংলা)

**Category:** Asian Languages
**Script:** Bengali

---

## Summary

| Metric | Value |
|--------|-------|
| **Average Score** | 🔴 4.8/10 |
| **Accuracy** | 5.8/10 |
| **Fluency** | 4.8/10 |
| **Style** | 4.5/10 |
| **Total Tests** | 25 |
| **Best Model** | [qwen3:4b](../models/qwen3-4b.md) |
| **Worst Model** | [qwen3:8b](../models/qwen3-8b.md) |

---

## Model Comparison

| Model | Overall | Accuracy | Fluency | Style |
|-------|---------|----------|---------|-------|
| [qwen3:4b](../models/qwen3-4b.md) | 🟠 5.2 | 6.2 | 5.2 | 4.8 |
| [qwen3:30b](../models/qwen3-30b.md) | 🟠 5.2 | 6.2 | 5.2 | 4.8 |
| [qwen3:14b](../models/qwen3-14b.md) | 🔴 4.8 | 5.8 | 4.6 | 4.6 |
| [mistral-small:24b](../models/mistral-small-24b.md) | 🔴 4.8 | 5.8 | 4.8 | 4.4 |
| [qwen3:8b](../models/qwen3-8b.md) | 🔴 4.0 | 5.0 | 4.0 | 3.8 |

---

## Translation Examples

### Pride and Prejudice (Jane Austen, 1813)

**Model:** qwen3:4b
**Score:** 🟠 6.0/10

<details>
<summary>View Translation</summary>

**Original (English):**
> 

**Translation (Bengali):**
> সমস্ত মানুষের মনে একটি সাধারণ সত্য অবস্থিত যে, যে কোনো বিবাহবিহীন ধনী পুরুষ স্ত্রীর প্রয়োজন করে। যদিও তার প্রথম সম্প্রদায়ে প্রবেশ করার সময় তার ভাবনা বা মত কতটা অজ্ঞাত হয়, তবুও এই সত্যটি সেই পরিবারগুলির মাঝে অত্যন্ত স্থায়ীভাবে অবস্থিত হয়, যে তিনি তাদের কোনো একজন পুত্রীর স্বামী হিসাবে বিবেচিত হয়।

**Evaluator Feedback:**
> The translation captures the core meaning but loses Austen's signature ironic tone and elegant formality. The phrase 'সমস্ত মানুষের মনে' (in all people's minds) weakens the universal declaration, and 'স্বামী হিসাবে বিবেচিত' (considered as a husband) misses the satirical 'rightful property' phrasing that drives Austen's social critique.

</details>

### A Study in Scarlet (Arthur Conan Doyle, 1887)

**Model:** qwen3:4b
**Score:** 🟠 6.0/10

<details>
<summary>View Translation</summary>

**Original (English):**
> 

**Translation (Bengali):**
> আমি মনে করি, আপনি আফগানিস্তানে থাকেন। "কোন কোন উপায়ে আপনি এটা জানলেন?" আমি অবাক হয়ে জিজ্ঞেস করলাম। "কিছু না," তিনি নিজের মনে হাসি করে বললেন। "এখন কথা হেমোগ্লোবিনের। নিশ্চয়ই আপনি এই আমার আবিষ্কারের গুরুত্ব দেখেছেন?" "কেমিক্যাল দিক থেকে এটা আকর্ষণীয়, নিশ্চয়ই," আমি উত্তর দিলাম, "কিন্তু বাস্তবিক দিক থেকে—" "হ্যাঁ, বন্ধু, এটা গত কিছু বছরের মধ্যে সবচেয়ে প্রয়োগিক চিকিৎসা-আইনি আবিষ্কার। আপনি না দেখেছেন কি এটি রক্তের অবশেষের অবিভ্রান্ত পরীক্ষা দিতে পারে?"

**Evaluator Feedback:**
> The translation captures most of the meaning accurately, though some phrasings are awkward (e.g., 'আমি মনে করি, আপনি আফগানিস্তানে থাকেন' is passive/uncertain rather than the original's confident observation). The dialogue feels somewhat stilted and unnatural in Bengali, with grammatical constructions that don't fully match native speech patterns, particularly in the longer scientific passages.

</details>

### A Study in Scarlet (Arthur Conan Doyle, 1887)

**Model:** qwen3:14b
**Score:** 🟠 6.0/10

<details>
<summary>View Translation</summary>

**Original (English):**
> 

**Translation (Bengali):**
> আপনি আফগানিস্তানে ছিলেন, আমি বুঝতে পেলাম।" "আপনি কিভাবে জানলেন এটা?" আমি বিস্ময়ে জিজ্ঞাসা করলাম। "বাজে বাজে," তিনি নিজে হাসতে হাসতে বললেন। "এখনকার প্রশ্ন হিমোগ্লোবিন সম্পর্কে। নিশ্চয় আপনি আমার এই আবিষ্কারের গুরুত্ব দেখতে পাচ্ছেন?" "রসায়নিকভাবে নিশ্চয় এটি আকর্ষণীয়," আমি উত্তর দিলাম, "কিন্তু প্রায়োগিকভাবে—" "হাঁ, মানুষ, এটি বছরের পর বছর চিকিৎসা-আইনি ক্ষেত্রে সবচেয়ে প্রায়োগিক আবিষ্কার। আপনি কি দেখছেন না যে এটি আমাদের রক্তের দাগের জন্য ত্রুটিহীন পরীক্ষা দেয়?"

**Evaluator Feedback:**
> The translation captures most of the meaning accurately, including the key plot points and scientific terminology, but suffers from awkward phrasing in places (e.g., 'বাজে বাজে' is unclear, 'হাঁ, মানুষ' feels forced) and loses some of the Victorian-era formality and natural dialogue flow of the original. The technical terms are handled reasonably well, but the overall naturalness of Bengali speech is compromised.

</details>


---

## Score Distribution

| Score Range | Count | Percentage |
|-------------|-------|------------|
| 🟢 Excellent (9-10) | 0 | 0.0% |
| 🟡 Good (7-8) | 0 | 0.0% |
| 🟠 Acceptable (5-6) | 17 | 68.0% |
| 🔴 Poor (3-4) | 7 | 28.0% |
| ⚫ Failed (1-2) | 1 | 4.0% |

---

[< Back to Home](../Home.md) | [All Languages](../All-Languages.md)