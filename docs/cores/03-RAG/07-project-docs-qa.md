# Project GĐ3 — "Docs-QA có trích dẫn + Eval"

> **Mục tiêu:** Spec đầy đủ cho project giai đoạn 3 — Docs-QA app chat với PDF/website, **có trích dẫn nguồn** và **đánh giá chất lượng bằng số liệu**. Ba phiên bản tăng dần (V1 viết tay → V2 reranker + hybrid → V3 eval Ragas) + UI web + Definition of Done + checklist nghiệm thu.
> Nguồn mở rộng từ: [03-RAG](README.md)

---

## Tổng quan

**Đầu ra:** Docs-QA app (chat với PDF/website, trích dẫn nguồn) + báo cáo eval. Đây là project "hái ra tiền" nhất của roadmap — RAG là kỹ năng được săn đón nhiều nhất hiện tại cho AI Engineer, và project này demo đúng hai thứ nhà tuyển dụng hỏi: **pipeline tự build được** và **đo lường được chất lượng**.

**Yêu cầu gốc (giữ nguyên từ nguồn):**

1. **Phiên bản 1 (tuần 9):** RAG pipeline **viết tay, KHÔNG dùng LangChain/LlamaIndex** — chỉ dùng embedding API + pgvector/Qdrant + LLM API
2. **Phiên bản 2 (tuần 10):** Thêm reranker + hybrid search
3. **Phiên bản 3 (tuần 11):** Eval với Ragas trên 30+ câu hỏi test; in bảng so sánh trước/sau cải tiến
4. UI web (Gradio/Streamlit): upload PDF → hỏi → trả lời kèm nguồn (trang X, đoạn Y)

## V1 — RAG pipeline viết tay (tuần 9)

**Mục tiêu:** tự tay nối các mắt xích, không framework — để hiểu **đúng** pipeline thay vì magic. Chỉ dùng: embedding API (hoặc `sentence-transformers`) + pgvector/Qdrant + LLM API.

Phạm vi (theo [03 — Ingestion](03-ingestion-parsing-chunking.md)):

1. **Ingest:** upload PDF → parse (`Docling`/`Unstructured`) → chunk (thử 256/512/1024, có overlap 64) → embed → store vào pgvector/Qdrant kèm metadata (`doc_id`, `page`, `section`).
2. **Retrieve:** embed câu hỏi → top-k cosine similarity (chưa rerank).
3. **Generate:** ghép context vào prompt chống hallucination ([file 05](05-generation-citation-anti-hallucination.md)) → LLM trả lời kèm citation `[số]` → UI hiển thị "trang X, đoạn Y", click ra đoạn gốc.

Viết tay = bạn tự gọi embedding API, tự viết SQL/query Qdrant, tự ghép prompt — tổng mã chỉ vài trăm dòng, nhưng bạn hiểu **từng dòng**.

## V2 — Reranker + hybrid search (tuần 10)

Giữ nguyên V1, thêm hai cải thiện (theo [file 04](04-retrieval-reranking-hybrid.md)):

- **Reranker cross-encoder** (`bge-reranker`): retrieval top-50 → rerank → top-5 vào prompt.
- **Hybrid search:** BM25 + vector, gộp bằng **RRF fusion**.
- Bonus (nếu có thời gian): query rewriting / multi-query cho câu hỏi mơ hồ.

Mọi thay đổi phải **đo được** — chạy lại eval set để so với V1 (đầy đủ ở V3).

## V3 — Eval Ragas 30+ câu hỏi (tuần 11)

- Xây eval dataset **30+ câu hỏi** + ground truth (theo tiêu chuẩn [file 06](06-evaluation-ragas.md)): đa dạng fact/suy luận/nhiều chunk/câu ngoài tầm/từ khóa hiếm.
- Chạy **Ragas** (bắt buộc) trên cả ba cấu hình: naive (V1) → +rerank (V2a) → +hybrid (V2b).
- **In bảng so sánh trước/sau cải tiến** bằng số liệu — ví dụ:

| Cấu hình | Faithfulness | Answer relevancy | Context precision | Context recall |
|---|---|---|---|---|
| Naive | 0.72 | 0.80 | 0.61 | 0.58 |
| + Rerank | 0.78 | 0.83 | 0.79 | 0.63 |
| + Hybrid | 0.84 | 0.86 | 0.81 | 0.74 |

*(Bảng trên là ví dụ tự nghĩ để minh họa format — con số thực tế lấy từ eval run của bạn.)*

## UI web (Gradio/Streamlit)

Luồng người dùng: **upload PDF → hỏi → trả lời kèm nguồn (trang X, đoạn Y)**. Yêu cầu cụ thể:

- Ô upload PDF + danh sách tài liệu đã index.
- Ô chat hỏi đáp; câu trả lời hiển thị citation `[số]`.
- Danh sách nguồn bên dưới/trong popup: `handbook.pdf — trang 12, đoạn "..."` — **click ra được đoạn gốc** (cuộn tới hoặc mở modal chứa text chunk).

## Tiêu chí hoàn thành (DoD)

- [x] Pipeline tay chạy được end-to-end (không framework) — ✅ test của `docs-qa` cấm import LangChain/LlamaIndex; chạy thật 2026-11-30
- [x] Trả lời có trích dẫn nguồn, click ra được đoạn gốc — ✅ UI có bộ chọn nguồn + đoạn trích; trích dẫn hiện tên file
- [x] Bảng eval Ragas: faithfulness > 0.8, context recall > 0.7 — ✅ `v2a` held-out 0.938 / 0.889 (caveat: n=18, 1 judge, số đo trước các thay đổi pipeline mới)
- [x] Có bảng so sánh "naive vs +rerank vs +hybrid" bằng số liệu — ✅ 4 cấu hình trong bảng bên dưới
- [x] Deploy: **Render free** (app nhẹ) hoặc **Oracle VPS** (cần DB server 24/7) — HF Spaces đã hết free cho Gradio từ 2026 — ✅ VPS Docker Compose, UI qua HTTPS sau đăng nhập; image `docsqa-vps:920796e` (2026-11-30)

## Checklist nghiệm thu

- [x] **V1:** nạp được PDF → chat trả lời đúng, có citation trang/đoạn; mã **không** import LangChain/LlamaIndex — ✅ sách 265 trang → 210 chunk (sau bản vá `_packed_sections` gộp section nhỏ từ mức 1.464 chunk); CV → trả lời đúng, trích dẫn trang
- [x] **V1:** chunk metadata (`doc_id`, `page`) lưu đầy đủ, filter theo tài liệu hoạt động — ✅ `doc_ids` filter được kiểm tra ở API/UI và có test
- [x] **V2:** reranker chạy trên top-50 → top-5; kết quả khác (tốt hơn) V1 trên eval set — ✅ số liệu khác và tốt hơn ở recall/relevancy/false-refusal; **chưa có ý nghĩa thống kê** (mọi so sánh cặp `no_detectable_difference`)
- [ ] **V2:** hybrid BM25 + vector + RRF hoạt động; câu hỏi có mã sản phẩm/từ hiếm tìm được — ⏳ hybrid (`v2b`) chạy được, nhưng held-out chỉ có 1 câu `rare_keyword` nên chưa đủ bằng chứng cho phần "từ hiếm"
- [x] **V3:** eval dataset 30+ câu có ground truth, đa dạng kiểu câu — ✅ 44 câu (24 dev / 20 held-out, có câu ngoài phạm vi)
- [x] **V3:** chạy Ragas in đủ 4 metric; bảng so sánh naive vs +rerank vs +hybrid có số liệu thật — ✅ (caveat: `answer_relevancy` có 6–7/18 giá trị NaN)
- [x] **V3:** đạt DoD faithfulness > 0.8 và context recall > 0.7 — ✅ chỉ `v2a` đạt cả hai theo cận dưới khoảng tin cậy
- [x] **UI:** upload → hỏi → trả lời kèm nguồn, click ra được đoạn gốc — ✅ kiểm tra qua UI/API thật 2026-11-30
- [x] **Deploy:** app chạy trên Render free hoặc Oracle VPS, người khác truy cập được — ✅ VPS, truy cập qua HTTPS **sau đăng nhập** (chưa phải dịch vụ công khai multi-tenant)

## Triển khai Stage 3 trong repo `docs-qa`

- Repo triển khai độc lập tại `AI-Engineer-LLM/docs-qa`; pipeline V1 viết tay, V2a/V2b, FastAPI và Gradio đã hoàn chỉnh. **Runtime/API/UI default hiện tại: `V2a`** (dense candidates + cross-encoder reranking); `v1`, `v2b` và `v2b_norerank` vẫn được giữ để so sánh.
- **Trạng thái triển khai thực tế (`docs/deployment-vps.md`, 2026-11-23 $\to$ 2026-11-25):** Đã chuyển sang mục tiêu **VPS với Docker Compose (CPU image ~3.24 GB)**. Runtime dùng Cloudflare Workers AI (embedding/reranking) + endpoint chat OpenAI-compatible (Cent-AI) + PostgreSQL/pgvector private. Gradio UI đã được publish qua HTTPS (Instabox proxy) kèm login bắt buộc, trong khi API (`127.0.0.1:8001`) và DB giữ loopback-only. Đây là vận hành single-operator thử nghiệm, chưa phải dịch vụ công khai multi-tenant.
- **Eval protocol v2 (`eval/protocol-v2/`):** Dùng `44` câu hỏi (`24` dev, `20` held-out; `18` câu in-scope mỗi split được Ragas chấm, `8` out-of-scope gồm `6` dev + `2` held-out); `q02` đã được loại và thay bằng `q45`, ID split đóng băng bằng SHA-256 trong `split.json`.
- **Kết quả đo thật trên Held-out** tại [`eval/protocol-v2/report-final-rerun-gpu-api/report.md`](../../../../docs-qa/eval/protocol-v2/report-final-rerun-gpu-api/report.md) *(chạy với `generation_k=1`, judge `api_claude_sonnet_5_5`, là lượt **post-interruption rerun** — không phải pristine first-pass benchmark)*:

| Cấu hình | Faithfulness | Answer relevancy | Context precision | Context recall | False Refusal Rate | Đạt ngưỡng CI |
|---|:---:|:---:|:---:|:---:|:---:|:---:|
| `v1` (Dense) | 0.972 | 0.704 | 0.889 | 0.833 | 22.2% | Faith ✅ / Recall ❌ |
| **`v2a` (Dense + Rerank)** | **0.938** | **0.760** | **0.889** | **0.889** | **5.6%** | **Cả 2 ✅** |
| `v2b` (Hybrid + Rerank) | 0.921 | 0.770 | 0.889 | 0.889 | 5.6% | Faith ❌ / Recall ✅ |
| `v2b_norerank` | 0.861 | 0.445 | 0.611 | 0.611 | 38.9% | Cả 2 ❌ |

- **Caveats thống kê quan trọng:** Với `n=18` in-scope (`n=2` OOS trên held-out), mọi so sánh cặp trên held-out đều cho `no_detectable_difference` (tập held-out chỉ có `1` câu `rare_keyword`); `answer_relevancy` có `6–7/18` giá trị `NaN` trên held-out cho `v1`/`v2a`/`v2b`; chỉ có 1 API judge (`judge_correlation=null`); và các chỉ số retrieval lưu trong report dùng metric page-level cũ trước khi chuyển sang gold-span containment.

### Cập nhật 2026-11-30 (sau đợt rà soát chất lượng)

- Mặc định `NUM_CTX` của `docs-qa` nâng từ 4096 lên **8192**: với 4096, ngân sách prompt chỉ còn 840 nên năm chunk 512 từ bị `PromptBudgetError`. Công thức ngân sách đã được sửa sau đó (PR #2): ngân sách = `NUM_CTX − GENERATOR_NUM_PREDICT`, pipeline ước lượng token của cả prompt, không còn đếm context hai lần.
- Bảng kết quả ở trên chạy với `generation_k=1` và **trước** các thay đổi pipeline: prompt thêm quy tắc trích dẫn, trích dẫn ngoài khoảng → từ chối, thử lại với chunk top-1, và nhận diện câu từ chối kèm dấu `[N]`. Các thay đổi này chưa được đánh giá lại, nên số liệu là "đo gần nhất đã ghi", chưa phải số của code hiện tại.
- Reranker trên GPU (`RERANKER_DEVICE=cuda`) chạy được trên RTX 5060 nhưng cùng Ollama `qwen3.5:9b` chiếm 7.8/8.1 GiB VRAM, gần như hết chỗ; giữ `cpu` làm mặc định.
- Embedding gọi cloud được chia batch 64 (trước đây gửi cả tài liệu một request); `/ready` và `/health` không còn bị `/config` chặn; lỗi timeout parse PDF hiển thị đúng; UI hiện tên file thay vì mã băm trong trích dẫn.

## Liên kết

- [03 — Ingestion & Chunking](03-ingestion-parsing-chunking.md) — phần việc của V1 (tuần 9)
- [04 — Retrieval & Hybrid Search](04-retrieval-reranking-hybrid.md) — phần việc của V2 (tuần 10)
- [05 — Generation & Chống hallucination](05-generation-citation-anti-hallucination.md) — prompt + citation cho UI
- [06 — Evaluation với Ragas](06-evaluation-ragas.md) — phần việc của V3 (tuần 11)
- [08 — Tài nguyên & Lỗi thường gặp](08-resources-and-common-pitfalls.md) — tránh các bẫy khi làm project
- [09 — 100 Câu hỏi Thực chiến & Phỏng vấn RAG](09-interview-qa.md) — phân tích sâu kiến trúc & bài học vận hành `docs-qa`
