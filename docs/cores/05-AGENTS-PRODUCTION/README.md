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

- **Repo:** `knowledge-assistant` (local: `/home/ad1/Code/AI-Engineer-LLM/knowledge-assistant`, nhánh `main`) và `vision-assistant` (endpoint nội bộ `/v1/internal/analyze` qua Service Binding).
- **Production live:** https://knowledge-assistant.khackho01125.workers.dev (Cloudflare Workers Free, `0 USD`, cron dọn dữ liệu 24h `0 */6 * * *`).
- **Staging:** https://knowledge-assistant-staging.khackho01125.workers.dev
- **Stack hoàn chỉnh:**
  - Rust (`ka-chunk`, `ka-pdf`, `ka-ingest`, `ka-wasm`): tách PDF và chia chunk ngay trên trình duyệt bằng WebAssembly (`ka_wasm_bg.wasm` 1,9 MB raw / 774,5 KiB gzip sau `wasm-opt -Oz`; trong bundle Vite 811,26 KiB gzip) để file PDF người dùng không rời máy.
  - Cloudflare Worker TypeScript (`85,73 KiB` / `21,98 KiB` gzip): D1 (`ka-prod-db`), Vectorize (`ka-prod-vec`, 108 vector CC BY 4.0), Workers AI embeddings, `POST /api/session` (cookie ký HMAC-SHA256), `POST /api/docs/upload` (cô lập theo phiên `sess:<sid>`, `open_license: false`, fallback FTS5 tức thì khi Vectorize chưa kịp index), `DELETE /api/docs/:id`, `POST /api/chat` (agent loop tối đa 4 bước với 3 tool: `search_documents`, `calculate`, `extract_invoice` qua Service Binding tới `vision-assistant-demo`), `POST /api/feedback`, `GET /api/stats`, Langfuse metadata-only tùy chọn, Turnstile tùy chọn.
  - React 19 + Vite UI (`ui/dist`): chat streaming kèm badge tool, trích dẫn `[n]` bấm xem đoạn nguồn & số trang, tải PDF drag-and-drop bằng WASM, đính kèm ảnh hoá đơn, cảnh báo gửi dữ liệu tới Google Gemini Free tier, modal giám sát P50/P95.
- **Eval M2a & M4 (`eval/`):**
  - Dev (24 câu sách, `RERANK=off` vs `on`): `off` đạt Recall@5 `0,389`, Cited Page Hit `0,889` (`16/18`), False Refusal `0/18`, Refusal Acc `6/6` (`1,000`), p50/p95 `2,73 / 4,09 s` (tốt hơn hoặc bằng `on` và nhanh hơn 0,94 s) → chốt `RERANK=off`.
  - Held-out (20 câu, chạy **1 lần** ở M4): Recall@5 `0,278`, Cited Page Hit `0,833` (`15/18`), False Refusal `0/18`, Refusal Acc `2/2` (`1,000`), p50/p95 `3,42 / 4,82 s`, 0 lỗi.
- **Đo kiểm thực tế trên Production & Staging (2026-12-03):**
  - Production live check: `/api/health` 200, `/` React UI 200, `/api/diag/llm` 404, session cookie + upload + truy vấn tức thì sau 0 s trả `[1]` đúng, cô lập phiên A/B + xoá tài liệu 404/200, calculator, out-of-scope abstain, rate limit 6/phút (`429` ở lượt 7), feedback & stats (`201`/`200`).
  - CPU & load: tail production hỗn hợp (n=13) median `5 ms` (các lượt `/api/chat` đa bước riêng lẻ `15–31 ms`, chưa bị cắt CPU); staging `/api/ask` (n=30) median `13 ms`, p90 `22 ms`, 30/30 `ok`; load test 24 request concurrency 8 đạt 24/24 `200 done`, p50 `3,53 s`, p95 `5,68 s`.
  - Test tự động: Rust `45 pass` (1 ignored), Worker `187 pass`, UI `1 pass`, Eval `18 pass`; CI workflow tại `.github/workflows/ci.yml`.
  - Chi tiết đầy đủ và các mục tùy chọn còn mở (xoay `GEMINI_API_KEY`, Turnstile/Langfuse/domain riêng) xem [knowledge-assistant/STATUS.md](../../../../knowledge-assistant/STATUS.md).

---

## ⚠️ Lỗi thường gặp
- Agent "ảo tưởng quyền lực": cho agent quá nhiều tool không cần thiết → chậm, tốn token, hay sai. Chỉ cho tool thật sự cần
- Không có eval khi đổi prompt → cải tiến ảo
- Bỏ qua chi phí token khi design → sản phẩm chết vì hóa đơn. Tính chi phí/người dùng/ngày từ đầu
- Deploy "chạy trên máy mình" và gọi là xong → phải deploy lên server thật, có domain, có monitoring

---

## 📚 Tài liệu chi tiết từng phần

| STT | File tài liệu | Nội dung chính |
|:---:|---|---|
| 01 | [01-tool-calling-function-calling.md](01-tool-calling-function-calling.md) | Tool calling, JSON schema, error handling & thiết kế ít tool |
| 02 | [02-agent-loop-react-planner.md](02-agent-loop-react-planner.md) | Agent loop ReAct, Planner & LangGraph có trạng thái |
| 03 | [03-memory-and-mcp.md](03-memory-and-mcp.md) | Memory ngắn/dài hạn, session isolation & Model Context Protocol (MCP) |
| 04 | [04-guardrails-and-safety.md](04-guardrails-and-safety.md) | Prompt injection, output guardrails, rate limit & chi phí |
| 05 | [05-observability-eval-production.md](05-observability-eval-production.md) | Langfuse tracing, eval online, chi phí token, P95 & A/B testing |
| 06 | [06-productionization-and-capstone.md](06-productionization-and-capstone.md) | Production hóa, Docker/Cloudflare, CI/CD, Capstone & `edge-llm-gateway` |
| 07 | [07-resources-and-common-pitfalls.md](07-resources-and-common-pitfalls.md) | Tài nguyên chuẩn & 4 lỗi thường gặp khiến agent chết khi lên production |
| 08 | [08-interview-qa.md](08-interview-qa.md) | **100 Câu hỏi Thực chiến & Phỏng vấn Agents & Production (kèm Rubric 4 bậc & bài học `knowledge-assistant`)** |

---

## 🔗 Chuyển tiếp
Xong GĐ5 → chuyển sang GĐ6 ([09-EDGE-LLM-GATEWAY](../09-EDGE-LLM-GATEWAY/README.md)) để đi sâu AI Gateway, Distillation & LLMOps, hoặc xem lại checklist hoàn thành ở [README.md](../../../README.md).
