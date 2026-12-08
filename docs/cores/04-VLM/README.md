# Giai đoạn 4 — VLM & Multimodal (Tuần 12–14)

> **Mục tiêu:** Hiểu model "nhìn" được ảnh + text — kiến trúc, cách dùng, cách deploy model nhẹ.
> **Đầu ra:** App hỏi đáp ảnh (image captioning / VQA) chạy local + demo public.

> ⚠️ **Lựa chọn deploy demo (2026):** HF Spaces **đã hết free cho Gradio/Docker** (chỉ còn Static Space). Render free (512MB RAM) **không đủ** chạy VLM 2–3GB — 2 lựa chọn thực tế:
> 1. **Oracle VPS Always Free** (12GB RAM) — chạy SmolVLM2/Qwen2.5-VL-3B Q4 ngay trên VPS, theo [07-DEPLOYMENT](../07-DEPLOYMENT/README.md)
> 2. **Render free + API VLM bên ngoài** (Ollama trên máy nhà / API thật) — web chỉ là UI mỏng
>
> ZeroGPU trên HF hiện chỉ dành cho tài khoản Pro.

---

## 🎓 Nội dung cần học

### Tuần 12 — Vision foundation
- CNN → ViT (Vision Transformer): patch embedding, [CLS] token
- **CLIP**: contrastive learning ảnh-text, zero-shot classification
- Biểu diễn ảnh thành "visual tokens" — cầu nối giữa vision và language

### Tuần 13 — VLM kiến trúc & thực hành
- Kiến trúc VLM: vision encoder + projector + LLM decoder
- Các model nhẹ đáng biết: **SmolVLM2** (2.2B), **Qwen2.5-VL** (3B/7B), LLaVA, MiniCPM-V
- Dùng VLM qua API/transformers: captioning, VQA, OCR, object grounding
- Prompt cho VLM: hỏi gì với ảnh, giới hạn (đếm, đọc chữ nhỏ, không gian)

### Tuần 14 — Multimodal RAG + Project
- Multimodal RAG: index cả ảnh + text (embedding chung không gian)
- Trích xuất dữ liệu từ ảnh tài liệu (OCR + VLM) — **rất thực tế cho doanh nghiệp**
- Fine-tune VLM nhẹ bằng LoRA (khái niệm + demo Colab, nếu có sức)

---

## 📚 Tài nguyên

| Tài nguyên | Nội dung | Link |
|---|---|---|
| **HF Community CV Course — chương VLM** | Giới thiệu VLM, learning strategies | [hf.co/learn/computer-vision-course/en/unit4/multimodal-models/vlm-intro](https://huggingface.co/learn/computer-vision-course/en/unit4/multimodal-models/vlm-intro) |
| **Intro to Visual-Language Modeling** (notebook hands-on) | ViT → CLIP → VLM, tự code | [jpoberhauser.github.io/vision_language_course](https://jpoberhauser.github.io/vision_language_course/) |
| **OpenCV VLM Bootcamp** | Thực hành Qwen2.5-VL, caption, detect | [opencv.org/university/vision-language-model-bootcamp](https://opencv.org/university/vision-language-model-bootcamp/) |
| **Hugging Face SmolVLM course** | VLM nhỏ, chạy local/CPU | [hf.co/learn/smol-course/en/unit3/1](https://huggingface.co/learn/smol-course/en/unit3/1) |
| **nanoMFM** (EPFL) | VLM từ scratch (nâng cao) | [nano-mfm.epfl.ch](https://nano-mfm.epfl.ch/) |

---

## 🛠️ Project GĐ4 — "Trợ lý ảnh" (2 lựa chọn, chọn 1)

**Lựa chọn A — Hỏi đáp ảnh (VQA):** Upload ảnh → đặt câu hỏi → VLM trả lời
**Lựa chọn B — Trích xuất tài liệu ảnh:** Upload ảnh hóa đơn/biểu mẫu → trích JSON có cấu trúc (thực tế hơn cho sản phẩm)

**Yêu cầu chung:**
1. Chạy local bằng `SmolVLM2-2.2B` (CPU OK) hoặc `Qwen2.5-VL-3B`
2. Có UI Gradio upload ảnh
3. So sánh chất lượng 2 model khác nhau (bảng đánh giá tay 20 ảnh)
4. Deploy demo: **Oracle VPS** (model chạy trên VPS) hoặc **Render free** (UI mỏng gọi API VLM ngoài) — xem ghi chú đầu trang về HF Spaces

**Tiêu chí hoàn thành (DoD):**
- [ ] App chạy được với ảnh thật, latency chấp nhận được (< 15s/ảnh với CPU) *(⏳ GPU p50 8.3 s; chưa đo CPU, chưa có ảnh thật có nhãn)*
- [x] Bảng so sánh 2 model có ví dụ đúng/sai cụ thể *(gpt-5.6-luna qua API 100% vs gemma4 local 95.7–96.4% vs OCR→LLM 81.4% vs glm-ocr 45%)*
- [x] Trả lời được: "VLM hoạt động khác gì so với LLM + OCR?"
- [x] Demo URL hoạt động *(https://vision-assistant-demo.khackho01125.workers.dev — xem `06-project-vision-assistant.md`)*

---

## ⚠️ Lỗi thường gặp
- Chạy model VLM 7B+ trên CPU → quá chậm. Dùng model 2–3B quantized
- Quên resize ảnh → tốn VRAM/RAM vô ích
- Kỳ vọng VLM đếm chính xác đối tượng / đọc chữ nhỏ → giới hạn thật sự, cần biết để thiết kế sản phẩm phù hợp

---

## 📚 Tài liệu chi tiết từng phần

| STT | File tài liệu | Nội dung chính |
|:---:|---|---|
| 01 | [01-vision-foundation-cnn-vit.md](01-vision-foundation-cnn-vit.md) | CNN, ViT, patch embedding, `[CLS]` token & đánh đổi hiệu năng |
| 02 | [02-clip-and-visual-tokens.md](02-clip-and-visual-tokens.md) | CLIP contrastive learning, zero-shot & visual tokens |
| 03 | [03-vlm-architecture.md](03-vlm-architecture.md) | Kiến trúc VLM (Vision Encoder + Projector + LLM), model nhẹ & giới hạn |
| 04 | [04-vlm-practice-and-prompting.md](04-vlm-practice-and-prompting.md) | Thực hành VLM: captioning, VQA, OCR, grounding & prompt phòng thủ |
| 05 | [05-multimodal-rag-ocr.md](05-multimodal-rag-ocr.md) | Multimodal RAG, trích xuất tài liệu OCR + VLM & VLM LoRA |
| 06 | [06-project-vision-assistant.md](06-project-vision-assistant.md) | Spec & kết quả triển khai thực tế dự án `vision-assistant` |
| 07 | [07-resources-and-common-pitfalls.md](07-resources-and-common-pitfalls.md) | Tài nguyên chuẩn, 3 lỗi thường gặp & 34 bài học `vision-assistant` |
| 08 | [08-interview-qa.md](08-interview-qa.md) | **100 Câu hỏi Thực chiến & Phỏng vấn VLM (kèm Rubric 4 bậc & bài học `vision-assistant`)** |

---

## 🔗 Chuyển tiếp
Xong GĐ4 → bạn có đủ "vũ khí" (LLM + RAG + VLM). GĐ5 ([05-AGENTS-PRODUCTION](../05-AGENTS-PRODUCTION/README.md)) ghép tất cả thành **sản phẩm**.
