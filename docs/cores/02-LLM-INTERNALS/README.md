# Giai đoạn 2 — Bản chất LLM: Transformer & Training (Tuần 4–7)

> **Mục tiêu:** Hiểu sâu transformer — tự code được attention, tự train được GPT nhỏ. Đây là giai đoạn **tạo khác biệt** giữa kỹ sư AI và người chỉ biết gọi API.
> **Đầu ra:** Mini-GPT train trên tập dữ liệu riêng + bài viết giải thích kiến trúc.

---

## 📖 Danh sách bài học chi tiết

| File | Nội dung |
|---|---|
| [01-tokenization-bpe-embedding.md](01-tokenization-bpe-embedding.md) | Tuần 4: BPE Tokenizer, MinBPE, Byte-level & Embedding Layer |
| [02-positional-encoding-rope.md](02-positional-encoding-rope.md) | Tuần 4: Positional Encodings, RoPE, Position Interpolation & YaRN |
| [03-self-attention.md](03-self-attention.md) | Tuần 5: Scaled Dot-Product Attention, Causal Mask & MHA |
| [04-transformer-architecture.md](04-transformer-architecture.md) | Tuần 5: Transformer Block, Pre-LN, RMSNorm, SwiGLU & KV Cache |
| [05-training-finetuning.md](05-training-finetuning.md) | Tuần 6: Training Dynamics, Cross-Entropy Loss, AdamW & Cosine Warmup |
| [06-lora-qlora-quantization.md](06-lora-qlora-quantization.md) | Tuần 6: LoRA, QLoRA 4-bit, Quantization INT8/INT4 (GGUF, AWQ, GPTQ) |
| [07-project-mini-gpt.md](07-project-mini-gpt.md) | Hướng dẫn xây dựng Project Mini-GPT (PyTorch thuần, không nn.Transformer) |
| [08-resources-and-common-pitfalls.md](08-resources-and-common-pitfalls.md) | Tài nguyên học tập & Các lỗi thường gặp khi code Transformer |
| [09-interview-qa.md](09-interview-qa.md) | **Bộ 100 câu hỏi phỏng vấn & bài toán thực chiến GĐ2** (LLM Internals & Optimization) |

---

## 🎓 Nội dung cần học

### Tuần 4 — Tokenization & Embedding
- BPE tokenizer: hoạt động ra sao, tại sao "token ≠ từ"
- Tự viết tokenizer đơn giản (Karpathy video `minbpe`)
- Embedding: vector biểu diễn ngữ nghĩa, cosine similarity
- Positional encoding: tại sao cần, RoPE là gì (đọc khái niệm)

### Tuần 5 — Attention & Transformer
- Self-attention từng bước: Q, K, V, scaled dot-product
- Multi-head attention, residual connection, layer norm
- Kiến trúc decoder-only (GPT) vs encoder-decoder (T5)
- KV cache: tại sao sinh token nhanh hơn khi cache

### Tuần 6 — Training & Fine-tuning
- Pretraining vs fine-tuning vs RLHF/DPO (khái niệm)
- Loss function (cross-entropy), learning rate, batch size
- **LoRA / QLoRA**: fine-tune model lớn với GPU nhỏ (khái niệm + demo)
- Quantization: INT8/INT4 (GGUF, GPTQ, AWQ) — tại sao model 3B chạy được trên CPU

### Tuần 7 — Ôn tập + Project
- Hoàn thành Mini-GPT
- Viết blog/notebook giải thích: "Attention explained by code"

---

## 📚 Tài nguyên (học theo thứ tự này)

| # | Tài nguyên | Nội dung | Link |
|---|---|---|---|
| 1 | **Andrej Karpathy — Zero to Hero** (bắt buộc) | Tự code GPT từ đầu: micrograd → makemore → GPT | [youtube playlist](https://www.youtube.com/playlist?list=PLAqhIrjkxbuWI23v9cThsA9GvCAUhRvKZ) |
| 2 | **3Blue1Brown — Deep Learning** (xem trước/song song) | Trực quan hóa attention | [youtube playlist](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi) |
| 3 | **nanoGPT** | Codebase GPT sạch để đọc | [github.com/karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) |
| 4 | **Attention Is All You Need** (đọc lướt) | Paper gốc transformer | [arxiv.org/abs/1706.03762](https://arxiv.org/abs/1706.03762) |
| 5 | **Transformers in Practice** (Sharon Zhou) | Áp dụng thực tế | [deeplearning.ai/courses/transformers-in-practice](https://www.deeplearning.ai/courses/transformers-in-practice) |
| 6 | **nanoMFM** (đọc khi học VLM sau) | GPT + VLM từ scratch | [nano-mfm.epfl.ch](https://nano-mfm.epfl.ch/) |

**Lịch xem Karpathy gợi ý:** tuần 4: `micrograd` + `makemore p1-2`; tuần 5: `makemore p3-5` + `GPT`; tuần 6: đọc `nanoGPT` + fine-tune thử.

---

## 🛠️ Project GĐ2 — "Mini-GPT"

**Yêu cầu:**
1. Tự viết kiến trúc transformer (attention + MLP block) bằng PyTorch — **không dùng `nn.Transformer`**
2. Train trên tập dữ liệu nhỏ (thơ/truyện tiếng Việt, hoặc Shakespeare theo Karpathy)
3. Sinh văn bản được sau khi train (dù chất lượng thấp cũng được)
4. Benchmark: so sánh tốc độ sinh text với/without KV cache
5. *(Bonus)* Fine-tune `Qwen2.5-0.5B` bằng LoRA trên 1 tập dữ liệu nhỏ (dùng Colab free GPU)

**Tiêu chí hoàn thành (DoD):**
- [x] Code attention ~50 dòng, giải thích được từng biến — ✅ 2026-11-10: `mini-gpt/model.py` (58 dòng manual Q/K/V/mask), 26 test
- [x] Loss giảm dần khi train, sample text "có vẻ giống" dữ liệu huấn luyện — ✅ 2026-11-10: 5.000 steps val loss 4.24→1.61, sample ra lời thoại Shakespeare có tên nhân vật
- [x] Notebook/blog giải thích kiến trúc (đây là tài liệu phỏng vấn giá trị) — ✅ 2026-11-10: README diagram tensor shapes + LESSONS.md tổng hợp
- [x] Trả lời được: "Tại sao attention là O(n²)? KV cache tiết kiệm gì?" — ✅ 2026-11-10: benchmark thật CPU+GPU (cached +14% trên RTX 5060), giải thích bằng số liệu
- [x] **Deploy demo web** (nguyên tắc 4: project không deploy = project chưa xong) — ✅ 2026-11-11: **https://mini-gpt-m48o.onrender.com/** (Render free) — API `/generate` đã verify production, checkpoint 5.000 steps host tại [HF: Thienpkae/mini-gpt-shakespeare](https://huggingface.co/Thienpkae/mini-gpt-shakespeare); 82 test pass

*Bonus hoàn thành 2026-11-10 (không cần Colab — chạy local trên RTX 5060):* BPE tokenizer viết tay kiểu minbpe (nén 1.000→0.496 token/char) và QLoRA Qwen3.5-0.8B (JSON-format compliance 0%→93.3% với adapter 0.14% params). Chi tiết: `mini-gpt/README.md` + `mini-gpt/LESSONS.md`.

*Đo lại 2026-11-30 trên RTX 5060 (torch 2.15 / transformers 5.24 / peft 0.22): **27/30 = 90.0%**. Train lại cả commit cũ lẫn code mới trong cùng môi trường đều ra 27/30, nên chênh 1 mẫu so với 28/30 ban đầu đến từ phiên bản thư viện, không phải do code. Với n=30, 1 mẫu = 3.3 điểm: ghi kết quả là ~90–93%, và chỉ đo tuân thủ định dạng JSON, không đo độ đúng nội dung. Bộ test đầy đủ trên GPU: 84 pass, 0 skip (82 test ban đầu + test mới).*

---

## ⚠️ Lỗi thường gặp
- Xem video thụ động, không code theo → không hiểu thật sự. **Phải gõ code theo Karpathy.**
- Bỏ qua toán (đạo hàm, softmax) → sau này không debug được
- Đốt giai đoạn để "học RAG cho nhanh" → nền không vững, về sau bị giới hạn

---

## 🔗 Chuyển tiếp
Xong GĐ2 → bạn hiểu model "nghĩ" thế nào. GĐ3 ([03-RAG](../03-RAG/README.md)) giải quyết vấn đề thực tế số 1 của doanh nghiệp: *làm sao để model trả lời đúng dữ liệu riêng của mình*.
