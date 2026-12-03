# Giai đoạn 5 — Agents & Production (Tuần 15–18)

> **Mục tiêu:** Ghép mọi thứ thành sản phẩm hoàn chỉnh: agent có tool, an toàn, quan sát được, deploy production.
> **Đầu ra:** **Sản phẩm cuối (capstone)** — xem spec chi tiết tại [08-FINAL-PROJECT](../08-FINAL-PROJECT/README.md).

---

## 🎓 Nội dung cần học

### Tuần 15 — Tool calling & Agents
- Function/tool calling: cơ chế, JSON schema, error handling
- Agent loop: ReAct (reason + act), planner, executor
- Memory: ngắn hạn (context) vs dài hạn (vector store)
- Framework: **LangGraph** (khuyên dùng) hoặc function-calling thuần
- MCP (Model Context Protocol) — đọc khái niệm (chuẩn kết nối tool mới)

### Tuần 16 — An toàn & Guardrails
- Prompt injection: nhận diện + phòng chống (qua RAG, qua user input)
- Output guardrails: schema validation, content filter
- Tách bạch "system prompt / dữ liệu / input user" trong RAG
- Rate limit, auth, chi phí per-request

### Tuần 17 — Observability & Eval production
- Logging trace: **Langfuse** (self-host free trên Oracle VPS)
- Eval online: theo dõi chất lượng theo thời gian thật
- Theo dõi chi phí token, latency P95
- A/B thử prompt/model khác nhau

### Tuần 18 — Production hóa + Capstone
- Docker hóa toàn bộ stack, deploy lên Oracle Always Free
- CI/CD cơ bản (GitHub Actions)
- Load test nhẹ, tối ưu (KV cache, batching, caching semantic)
- Viết README + demo video cho portfolio

---

## 📚 Tài nguyên

| Tài nguyên | Nội dung | Link |
|---|---|---|
| **DeepLearning.AI — Context Engineering** | Cho agent đúng thông tin, đúng lúc | [deeplearning.ai/courses/context-engineering](https://www.deeplearning.ai/courses/context-engineering) |
| **LangGraph docs** | Xây agent có trạng thái | [langchain-ai.github.io/langgraph](https://langchain-ai.github.io/langgraph/) |
| **Full Stack Deep Learning** | Deploy LLM production | [fullstackdeeplearning.com](https://fullstackdeeplearning.com/) |
| **AI Engineer Roadmap 2026** | Toàn cảnh kỹ năng + ý tưởng project | [dataskew.io/roadmaps/ai-engineering](https://dataskew.io/roadmaps/ai-engineering/) |
| **Langfuse** | Observability (self-host) | [langfuse.com](https://langfuse.com/) |

---

## 🛠️ Project GĐ5 = Capstone

Chính là **sản phẩm cuối** trong [08-FINAL-PROJECT](../08-FINAL-PROJECT/README.md) — tổng hợp LLM + RAG + VLM + agent, deploy lên hạ tầng free hoàn toàn.

- **Repo:** `knowledge-assistant` (local: `/home/ad1/Code/AI-Engineer-LLM/knowledge-assistant`, nhánh `feat/m1-foundation`).
- **Stack:** Worker TypeScript trên Workers Free (đường truy vấn: Vectorize + D1 + Workers AI + LLM streaming) và các crate Rust (`ka-chunk`, `ka-pdf`, `ka-ingest`) cho trích xuất PDF, chia chunk và tạo artifact nạp corpus.
- **Trạng thái M1 (2026-12-02):** Worker staging chạy end-to-end; corpus eval 253 chunk (text nằm trong metadata Vectorize, đường hỏi đáp không còn gọi D1; rerank chỉ nhận 1500 ký tự đầu mỗi chunk). Dev smoke 24 câu: 24/24 hoàn tất, 16/18 câu in-scope trúng gold page, 5/6 out-of-scope abstain, median 3,2 s, max 6,6 s (một lần chạy, chưa phải eval M2). M1 CPU acceptance **chưa đạt hẳn**: median 11–13,5 ms với rerank, **10 ms khi tắt rerank** (`RERANK=off`, p90 15 ms, smoke giữ 16/18 và 6/6; tạm thời, chờ eval M2) so với mục tiêu < 10 ms; 160 request tuần tự không có outcome `exceededCpu`, nhưng Cloudflare nói vượt liên tục sẽ bị cắt và tải song song ngắn (128 request, concurrency 8 và 20) cũng không bị cắt CPU, chỉ 3 lỗi 429 từ nhà cung cấp LLM ở concurrency 20. CPU phân bổ khoảng 1–2 ms mỗi subrequest. Usage thật trong ngày đo nặng: 4.309/10.000 neurons Workers AI và 1,5M/30M chiều Vectorize; giới hạn chặt nhất là Vectorize khoảng 960 câu/ngày. `knowledge-assistant/STATUS.md` là nguồn chi tiết và trạng thái mới nhất.
- **Cập nhật 2026-12-03:** `/api/ask` có quota trên D1 (mặc định 6/phút và 50/ngày mỗi IP, 800/ngày toàn cục), kiểm 429 trên staging đúng. CPU khi tắt rerank và có quota: median 8 ms (60 request) và 9 ms (100 request, chỉ bắt được 59 sự kiện) so với mục tiêu < 10 ms; p90 14–20 ms. A/B smoke dev 3 lần: tắt rerank 16/18 cả 3 lần, bật rerank 15/18, 13/15, 16/18. Bottleneck thời gian là LLM ngoài (median 1,8 s trong tổng 2,8 s). Eval M2 chưa làm.
- **Gemini Flash-Lite (2026-12-03):** corpus công khai (2 PDF CC BY, 108 chunk) trả lời bằng `gemini-3.5-flash-lite`, dự phòng `3.1-flash-lite` rồi provider cũ; sách eval có bản quyền không bao giờ gửi sang Google. Gemini từ chối lời gọi từ datacenter Hong Kong (HTTP 400), khắc phục bằng placement gần Singapore. LLM stream median 1,2 s; thời gian một câu median 2,4 s, p90 3,4 s; CPU median 11 ms (n=23). Chưa eval chất lượng với Gemini.
- **Đóng M1 (2026-12-03):** review toàn nhánh tìm 4 lỗ hổng và tài liệu lệch, đã sửa (xoá vector mồ côi khi nạp lại, cờ giấy phép mở trên dữ liệu, chỉ phục vụ corpus được phép, quota IPv6 theo /64); 165 test Worker, 42 test Rust qua. M2 tách làm M2a (eval, đã có plan) và M2b (upload).
- **Chẩn đoán:** `/api/ask` log wall-time từng pha (retrieval, LLM stream, finalize); đây không phải CPU profile. Repo `knowledge-assistant` đã có remote `nkthienai-lucky/knowledge-assistant` (nhánh `main`; lịch sử M1 ở `feat/m1-foundation`).
- **Corpus demo công khai:** 2 PDF tiếng Việt về tài nguyên giáo dục mở, giấy phép CC BY 4.0, có lớp text và đạt kiểm tra dấu (chi tiết trong `corpus/README.md` của repo); chưa nạp lên production (chỉ mở ở M3–M4 khi có Turnstile, quota và rate limit).

---

## ⚠️ Lỗi thường gặp
- Agent "ảo tưởng quyền lực": cho agent quá nhiều tool không cần thiết → chậm, tốn token, hay sai. Chỉ cho tool thật sự cần
- Không có eval khi đổi prompt → cải tiến ảo
- Bỏ qua chi phí token khi design → sản phẩm chết vì hóa đơn. Tính chi phí/người dùng/ngày từ đầu
- Deploy "chạy trên máy mình" và gọi là xong → phải deploy lên server thật, có domain, có monitoring

---

## 🔗 Chuyển tiếp
Xong GĐ5 → hoàn thành lộ trình. Xem lại checklist "hoàn thành" ở [README.md](../../../README.md).
