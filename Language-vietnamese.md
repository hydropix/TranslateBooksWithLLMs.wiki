# Vietnamese (Tiếng Việt)

**Category:** Asian Languages
**Script:** Latin

---

## Summary

| Metric | Value |
|--------|-------|
| **Average Score** | 🟡 7.5/10 |
| **Accuracy** | 8.6/10 |
| **Fluency** | 8.7/10 |
| **Style** | 8.1/10 |
| **Total Tests** | 70 |
| **Best Model** | [gemini-3.1-flash-lite](Model-gemini-3-1-flash-lite) |
| **Worst Model** | [gemma3:27b](Model-gemma3-27b) |

---

## Model Comparison

| Model | Overall | Accuracy | Fluency | Style |
|-------|---------|----------|---------|-------|
| [gemini-3.1-flash-lite](Model-gemini-3-1-flash-lite) | 🟡 8.1 | 8.7 | 8.9 | 8.4 |
| [mistral-small-latest](Model-mistral-small-latest) | 🟡 7.8 | 8.3 | 8.8 | 8.2 |
| [qwen3.5:35b](Model-qwen3-5-35b) | 🟡 7.8 | 8.9 | 9.2 | 8.4 |
| [claude-haiku-4.5](Model-claude-haiku-4-5) | 🟡 7.8 | 8.7 | 8.7 | 7.9 |
| [gemma4:31b](Model-gemma4-31b) | 🟡 7.2 | 8.6 | 9.0 | 8.2 |
| [gemma4:e2b](Model-gemma4-e2b) | 🟡 7.2 | 8.2 | 7.7 | 7.2 |
| [gemma3:27b](Model-gemma3-27b) | 🟠 6.8 | 8.6 | 8.9 | 8.1 |

---

## Translation Examples

### On the Origin of Species (Charles Darwin, 1859)

**Model:** gemini-3.1-flash-lite
**Score:** 🟡 8.7/10

<details>
<summary>View Translation</summary>

**Original (English):**
> This Abstract, which I now publish, must necessarily be imperfect. I cannot here give references and authorities for my several statements; and I must trust to the reader reposing some confidence in my accuracy. No doubt errors will have crept in, though I hope I have always been cautious in trusting to good authorities alone. I can here give only the general conclusions at which I have arrived, with a few facts in illustration, but which, I hope, in most cases will suffice.

**Translation (Vietnamese):**
> Bản tóm tắt này, mà tôi công bố ngay bây giờ, chắc chắn không thể tránh khỏi những khiếm khuyết. Tôi không thể liệt kê ở đây các tài liệu tham khảo và các nguồn dẫn chứng cho từng nhận định của mình; và tôi phải tin tưởng rằng độc giả sẽ đặt chút lòng tin vào sự chính xác của tôi. Chắc chắn rằng những sai sót sẽ khó tránh khỏi, mặc dù tôi hy vọng mình luôn thận trọng khi chỉ dựa vào những nguồn đáng tin cậy. Ở đây, tôi chỉ có thể đưa ra những kết luận chung mà tôi đã đúc kết được, cùng với một v

**Evaluator Feedback:**
> All Darwin's hedging preserved ('chắc chắn', 'tôi hy vọng', 'tôi phải tin tưởng'). Vietnamese scientific register reads cleanly.

</details>

### Relativity: The Special and General Theory (Albert Einstein, 1920)

**Model:** qwen3.5:35b
**Score:** 🟡 8.7/10

<details>
<summary>View Translation</summary>

**Original (English):**
> Now before the advent of the theory of relativity it had always tacitly been assumed in physics that the statement of time had an absolute significance, i.e. that it is independent of the state of motion of the body of reference. But we have just seen that this assumption is incompatible with the most natural definition of simultaneity; if we discard this assumption, then the conflict between the law of the propagation of light in vacuo and the principle of relativity (developed in Section VII) 

**Translation (Vietnamese):**
> Trước khi lý thuyết tương đối ra đời, vật lý luôn ngầm định cho rằng phát biểu về thời gian mang ý nghĩa tuyệt đối, tức là nó không phụ thuộc vào trạng thái chuyển động của vật làm hệ quy chiếu. Tuy nhiên, chúng ta vừa thấy rằng giả định này không tương thích với định nghĩa tự nhiên nhất về tính đồng thời; nếu ta loại bỏ giả định này, thì sự xung đột giữa định luật truyền ánh sáng trong chân không và nguyên lý tương đối (được phát triển ở Mục VII) sẽ biến mất.

**Evaluator Feedback:**
> Clean Vietnamese scientific prose; 'trong chân không', 'tính đồng thời', 'hệ quy chiếu' all correct technical terms; logical connectors natural.

</details>

### A Study in Scarlet (Arthur Conan Doyle, 1887)

**Model:** qwen3.5:35b
**Score:** 🟡 8.7/10

<details>
<summary>View Translation</summary>

**Original (English):**
> "You have been in Afghanistan, I perceive." "How on earth did you know that?" I asked in astonishment. "Never mind," said he, chuckling to himself. "The question now is about haemoglobin. No doubt you see the significance of this discovery of mine?" "It is interesting, chemically, no doubt," I answered, "but practically—" "Why, man, it is the most practical medico-legal discovery for years. Don't you see that it gives us an infallible test for blood stains?"

**Translation (Vietnamese):**
> "Ông đã từng ở Afghanistan, tôi thấy vậy."
"Nhưng làm sao ông biết được điều đó?" tôi hỏi với vẻ kinh ngạc.
"Cứ kệ đi," ông ta vừa cười cười, "vấn đề hiện giờ là về huyết sắc tố. Chắc ông cũng thấy được ý nghĩa của khám phá của tôi chứ?"
"Thì có vẻ thú vị về mặt hóa học, không sai," tôi đáp, "nhưng về mặt thực tế—"
"Thưa ông, đây chính là khám phá y pháp thực tiễn nhất trong nhiều năm qua. Ông không thấy rằng nó cung cấp cho chúng ta một phương pháp xét nghiệm không thể sai lầm về vết máu sao?"

**Evaluator Feedback:**
> Best dialogue rendering of run; 'huyết sắc tố' (haemoglobin), 'y pháp' (forensic medicine = correct, unlike zh and es which got specialised term wrong) ✓; vừa cười cười captures 'chuckling to himself'.

</details>


---

## Score Distribution

| Score Range | Count | Percentage |
|-------------|-------|------------|
| 🟢 Excellent (9-10) | 0 | 0.0% |
| 🟡 Good (7-8) | 55 | 78.6% |
| 🟠 Acceptable (5-6) | 15 | 21.4% |
| 🔴 Poor (3-4) | 0 | 0.0% |
| ⚫ Failed (1-2) | 0 | 0.0% |

---

[← Back to Home](Home) | [All Languages](All-Languages)