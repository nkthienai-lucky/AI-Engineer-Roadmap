# Project GĐ4 — "Trợ lý ảnh"

> **Mục tiêu:** Spec đầy đủ cho project giai đoạn 4 — app "Trợ lý ảnh" với 2 lựa chọn (A: VQA upload ảnh hỏi đáp; B: trích xuất tài liệu ảnh → JSON cấu trúc), yêu cầu chung, Definition of Done và checklist nghiệm thu.
> Nguồn mở rộng từ: [04-VLM](README.md)

---

## Tổng quan

**Đầu ra:** app VLM chạy local + demo public (Oracle VPS hoặc Render). Project này chứng minh bạn **dùng được VLM như một kỹ sư** — không chỉ gọi API mà còn so sánh model, biết giới hạn, deploy được. Đây là mảnh ghép cuối trước khi GĐ5 ([05-AGENTS-PRODUCTION](../05-AGENTS-PRODUCTION/README.md)) ghép tất cả thành sản phẩm.

## 2 lựa chọn (chọn 1)

### Lựa chọn A — Hỏi đáp ảnh (VQA)

**Upload ảnh → đặt câu hỏi → VLM trả lời.** Ví dụ: upload ảnh đường phố hỏi "có bao nhiêu xe máy?", upload ảnh tủ lạnh hỏi "có thể nấu món gì từ đồ trong ảnh?". Phù hợp nếu muốn demo tổng quát, dễ mở rộng thành chatbot đa lượt với ảnh.

### Lựa chọn B — Trích xuất tài liệu ảnh

**Upload ảnh hóa đơn/biểu mẫu → trích JSON có cấu trúc (thực tế hơn cho sản phẩm).** Ví dụ: ảnh hóa đơn điện → JSON `{nha_cung_cap, ngay, tong_tien, chi_tiet}`; ảnh CCCD → JSON `{ho_ten, ngay_sinh, so_cccd}`. Phù hợp nếu muốn portfolio nhắm doanh nghiệp — đây là use case nhà tuyển dụng hiểu ngay giá trị.

> Gợi ý kiến trúc cho B: ảnh → (OCR tùy chọn) → prompt trích JSON → validate bằng pydantic → hiển thị JSON + ảnh gốc cạnh nhau cho người kiểm tra (xem thêm [05 — Multimodal RAG & OCR](05-multimodal-rag-ocr.md)).

## Yêu cầu chung (giữ nguyên từ nguồn)

1. Chạy local bằng `SmolVLM2-2.2B` (CPU OK) hoặc `Qwen2.5-VL-3B`
2. Có UI Gradio upload ảnh
3. So sánh chất lượng 2 model khác nhau (bảng đánh giá tay 20 ảnh)
4. Deploy demo: **Oracle VPS** (model 2-3GB chạy ngay trên VPS 12GB RAM) hoặc **Render free** (UI mỏng gọi API VLM bên ngoài)

### Gợi ý triển khai từng yêu cầu

1. **Model local:** dùng `transformers` như ví dụ ở [04 — Thực hành & Prompt](04-vlm-practice-and-prompting.md). Ưu tiên `SmolVLM2-2.2B-Instruct` nếu chạy CPU; `Qwen2.5-VL-3B` nếu có GPU nhỏ. Quantize 4-bit (bitsandbytes/llama.cpp) nếu RAM hạn chế.
2. **UI Gradio:** `gr.Image` + `gr.Textbox` (A) hoặc `gr.Image` + `gr.JSON`/`gr.Code` (B); thêm nút "Chạy", hiển thị thời gian xử lý (đo cho DoD latency).
3. **So sánh 2 model:** chọn cặp (SmolVLM2-2.2B + Qwen2.5-VL-3B), chạy cùng 20 ảnh test (5 ảnh dễ / 10 trung bình / 5 khó — cố tình có ảnh chữ nhỏ, nhiều đối tượng để lộ giới hạn), chấm tay đúng/sai/một phần, ghi **ví dụ đúng và sai cụ thể** vào bảng.
4. **Deploy (HF Spaces đã hết free 2026):** Render free chỉ 512MB RAM — không đủ chứa VLM 2–3GB. Chọn: (a) **Oracle VPS** chạy model ngay trên VPS theo [07-DEPLOYMENT](../07-DEPLOYMENT/README.md), hoặc (b) **Render free** làm UI mỏng gọi API VLM (Ollama máy nhà / API thật).

## Tiêu chí hoàn thành (DoD — giữ nguyên từ nguồn)

- [ ] App chạy được với ảnh thật, latency chấp nhận được (**< 15s/ảnh với CPU**) — ⏳ app chạy thật local + API + demo; latency **GPU** p50 8.3 s / p95 11.0 s (RTX 5060). **Chưa** đo trên CPU và **chưa** có bộ ảnh chứng từ thật có nhãn (20 ảnh hiện tại là tổng hợp)
- [x] Bảng so sánh 2 model có **ví dụ đúng/sai cụ thể** — ✅ gemma4:e4b (local) vs gpt-5.6-luna (model API) vs glm-ocr vs qwen3.5:9b trên 20 ảnh, kèm ví dụ đúng/sai (bảng bên dưới)
- [x] Trả lời được: **"VLM hoạt động khác gì so với LLM + OCR?"** — ✅ có số đo: VLM đọc thẳng ảnh 95.7% vs OCR → LLM 81.4%
- [x] **Demo URL hoạt động** — ✅ https://vision-assistant-demo.khackho01125.workers.dev (2026-11-30, kiểm tra bằng Chromium profile mới, desktop + mobile)

### Chuẩn bị sẵn câu trả lời cho DoD thứ 3

"LLM + OCR" là **hai bước rời**: OCR biến ảnh → text (mất bố cục, mất ngữ cảnh thị giác), rồi LLM đọc text đó. VLM là **một mô hình thống nhất**: visual token của ảnh đi thẳng vào LLM, nên nó giữ được ngữ cảnh thị liệu — biết chữ nằm ở ô 'Tổng cộng', biết người trong ảnh đang làm gì, trả lời câu hỏi mở về ảnh mà pipeline OCR+LLM không biểu diễn được. Đổi lại, LLM+OCR chính xác hơn trên chữ nhỏ cần đúng từng ký tự — nên thực tế hay **ghép cả hai** (xem file 05).

## 20 ảnh test — gợi ý bộ ảnh

Bảng so sánh chỉ có ý nghĩa khi bộ ảnh **phủ đủ loại khó**. Gợi ý phân bổ 20 ảnh:

| Nhóm | Số lượng | Ví dụ | Kiểm tra điều gì |
|---|---|---|---|
| Dễ | 5 | 1 vật thể rõ, phông nền sạch | Cả 2 model phải đúng — baseline |
| Trung bình | 10 | nhiều vật thể, cảnh đời thường, chữ vừa | Khác biệt chất lượng giữa 2 model |
| Khó | 5 | chữ nhỏ (hóa đơn), nhiều đối tượng giống nhau (đếm), ánh sáng kém | Lộ giới hạn — ghi vào bảng đúng/sai/một phần |

Mỗi ảnh ghi: câu hỏi/prompt dùng chung cho cả 2 model → output từng model → chấm tay (Đúng / Sai / Một phần) → ghi **lý do sai** (đếm sai, đọc nhầm chữ, hallucinate…). Bảng này là bằng chứng cho DoD "ví dụ đúng/sai cụ thể".

## Cấu trúc repo gợi ý

```
app.py              # UI Gradio + inference (model A và/hoặc B)
compare.py          # script chạy 2 model trên 20 ảnh → xuất bảng CSV/markdown
requirements.txt    # transformers, gradio, torch, pillow, (peft/bitsandbytes nếu cần)
README.md           # cách cài/chạy, bảng so sánh, latency thật, câu trả lời DoD số 3
images/             # 20 ảnh test (ảnh thật, không dùng ảnh stock đã crop đẹp)
```

## Checklist nghiệm thu

- [x] App chạy local, không lỗi (test 3 ảnh: dễ, chữ nhỏ, chụp nghiêng) — ✅ `scripts/smoke_local.sh` 3/3 pass; ảnh là **tổng hợp**, chưa phải ảnh thật
- [ ] Latency đo được và **< 15s/ảnh trên CPU** — ⏳ đo trên GPU (p50 8.3 s); CPU chưa đo
- [x] UI có upload ảnh + hiển thị kết quả (kèm thời gian xử lý) — ✅ React + Vite thay cho Gradio (đã test bằng trình duyệt thật, desktop + mobile)
- [x] Bảng so sánh model trên **20 ảnh**, có ví dụ đúng/sai cụ thể — ✅ đổi cặp model: gemma4:e4b / glm-ocr / qwen3.5:9b thay cho SmolVLM2 / Qwen2.5-VL (lý do bên dưới)
- [x] Ghi lại 1–2 case model sai — ✅ 6 lỗi sai dấu trong tên; invoice-11 cộng tiền lệch bị luật nghiệp vụ bắt
- [x] Viết được đoạn trả lời "VLM khác gì LLM + OCR?" — ✅ trong README của `vision-assistant`, kèm số đo
- [x] Deploy thành công, **demo URL hoạt động** khi mở ở trình duyệt lạ — ✅ Cloudflare Worker + Modal GPU (không dùng Oracle/Render, lý do bên dưới)
- [x] README mô tả: cách cài, cách chạy, model dùng, bảng so sánh, giới hạn đã biết — ✅

## Triển khai Stage 4 trong repo `vision-assistant` (lựa chọn B)

- Repo độc lập tại `AI-Engineer-LLM/vision-assistant`: gateway **Rust + Axum** (preprocess → VLM → validator schema + luật nghiệp vụ → tuỳ chọn đối chiếu OCR), UI React, Cloudflare Worker, eval Python.
- **Pipeline v3:** `gemma4:e4b` đọc thẳng ảnh đã chuẩn hoá (cạnh dài 2048 px) → JSON theo grammar ép đủ khoá → validator. `verify=true` (mặc định trong UI): lượt đọc **không suy luận**, `glm-ocr` (ảnh 1536 px) đối chiếu tổng tiền / tiền hàng / thuế / MST / ngày / tên / tiền tệ, và **chỉ khi có cờ** mới đọc lại có suy luận. Cả hai model thường trú trên GPU 8 GB.
- **Lệch so với spec gốc (có chủ đích):** dùng GPU RTX 5060 8 GB thay vì CPU; Ollama thay cho `transformers`; React thay cho Gradio; cặp model gemma4 / glm-ocr / qwen3.5 thay cho SmolVLM2 / Qwen2.5-VL vì cần đọc tiếng Việt có dấu; deploy Cloudflare Worker + Modal GPU vì VLM 6.6 GB không chạy nổi trên Render free và cần demo chạy cả khi máy nhà tắt.

**Kết quả đo** (20 ảnh tổng hợp, RTX 5060, Ollama 0.40.14, 2026-11-30) — *smoke evidence cho pipeline, không phải chất lượng trên chứng từ thật*:

| Cấu hình | Trường đúng | p50 | p95 | VRAM |
|---|:---:|:---:|:---:|:---:|
| **v3 verify adaptive (mặc định UI)** | **95.7%** | **7.3 s** | 21.0 s | 7.8 GB (2 model) |
| v3 một lượt có suy luận (`verify=false`) | 95.7% | 8.4 s | 16.9 s | 4.7 GB |
| v2 gemma4 + verify (đổi model mỗi ảnh) | 95.7% | 20.9 s | 24.2 s | 5.2 GB |
| chỉ đọc nhanh, không OCR | 94.3% | 3.4 s | 4.5 s | 4.7 GB — **không an toàn** (2 lỗi số không bị cờ) |
| glm-ocr text → gemma4 (pipeline cũ) | 81.4% | 19.7 s (TB) | — | 5.2 GB |
| glm-ocr tự trích JSON | 45% | 2.9 s | 3.2 s | 2.9 GB |
| qwen3.5:9b | — | ~100 s/ảnh | — | 6.7 GB |

- Theo nhóm ảnh: clean 96.4%, chụp nghiêng 96.4%, chữ nhỏ/bảng 96.4%, biên lai mẫu 92.9%; CER 0.003, lỗi dấu 0.0105.
- **Đúng:** invoice-10 (xoay 3–7°, méo phối cảnh, mờ) đủ 7 trường. **Sai:** 6/140 trường, tất cả là `supplier_name` sai một dấu ("Hưng" → "HUNG", "Vân" → "VĂN"). `verify` gắn cờ 1/20 (invoice-11, lỗi thật), 0 cờ sai, nhưng không bắt được lỗi dấu.

**Demo công khai** (Worker phục vụ UI + `/v1/demo/*`; chọn ảnh mẫu hoặc tải lên PNG/JPEG/WEBP/PDF ≤ 8 MB, chọn model GPU / preset API / API tự nhập; container Modal chạy đúng gateway Rust + Ollama; giới hạn 1 GPU, tự tắt sau 2 phút rảnh, 6 lượt/phút/IP, 300 lượt/ngày):

| Trường hợp | Thời gian chờ |
|---|:---:|
| Container lạnh lần đầu → sẵn sàng (2 model nóng) / các lần sau (có cache JIT CUDA) | 162 s / 29 s |
| Lượt đầu sau khi sẵn sàng | 19–25 s (trước: ~110 s) |
| GPU nóng: biên lai / hoá đơn, verify | 3.3–4.7 s / 8.1–11.7 s (trước: 4–6 s / 15–19 s) |

**Chạy qua model API (OpenAI-compatible):** cùng gateway, đặt `VLM_PROVIDER=openai` + `VLM_API_BASE_URL` / `VLM_API_KEY` / `VLM_MODEL`. Một adapter dùng cho mọi host `/chat/completions` (OpenAI, Gemini, OpenRouter, vLLM, Ollama `/v1`); khác biệt giữa host (kiểu ép JSON, tên trường token, temperature, `reasoning_effort`, retry) là cấu hình. Ảnh chỉ rời máy khi request đã đồng ý (`cloud_assisted`); `local_strict` bị `403 policy_denied`.

| Cấu hình (prompt `extract-v3`, 20 ảnh) | Trường đúng | p50 | p95 | Cờ |
|---|:---:|:---:|:---:|:---:|
| **gpt-5.6-luna qua API, không verify** | **100%** | 9.2 s | 13.2 s | 0 |
| gpt-5.6-luna qua API, verify OCR local | 100% | 12.3 s | 22.8 s | 0 |
| gemma4:e4b local, verify adaptive | 96.4% | 8.2 s | 26.1 s | 0 |
| gemma4:e4b local, một lượt có suy luận | 95.7% | 10.8 s | 15.9 s | 1 |

- **Đúng:** model API đọc đúng mọi tên có dấu (CER 0), nơi gemma4 sai một dấu ở 5–6 tên.
- **Sai (đã sửa ở prompt):** với `extract-v2`, model API trả `currency: null` cho 6/8 biên lai không in đơn vị tiền tệ, vì làm đúng quy tắc "không in thì null" trong khi schema bắt buộc trường này → 95%. `extract-v3` thêm "chứng từ Việt Nam không in đơn vị là VND".

**Upload + chọn model ở demo (2026-12-01):** gateway nhận `options.remote` (endpoint, key, model OpenAI-compatible cho một request) khi bật `GATEWAY_ALLOW_REMOTE_MODEL`, có guard SSRF (https:443, địa chỉ công khai, kiểm cả DNS, không redirect); PDF đọc theo từng trang (xem mục đọc toàn bộ tài liệu bên dưới); ảnh gửi base64. Test thật qua URL công khai, 6 ảnh mẫu × 3 model, có verify:

| Model | Ảnh đúng hoàn toàn | Thời gian/lượt |
|---|:---:|:---:|
| Gemma 4 trên GPU Modal | 5/6 | 4–12 s |
| Preset API (gpt-5.6-luna) | 6/6 | 5–19 s |
| API tự nhập (cùng key, đường BYOK) | 6/6 | 5–19 s |

Tải lên (2 ảnh × 3 model) cho kết quả giống ảnh mẫu. Sai duy nhất: gemma4 viết sai một dấu tên cửa hàng ở `receipt-06` và không bị gắn cờ. Gọi API thẳng lúc GPU nguội trả `gateway_error` sau ~128 s và các lượt sau báo GPU bận; UI tránh được vì đánh thức GPU trước.

**Đọc toàn bộ PDF ("Đọc toàn bộ chữ", 2026-12-01):** mỗi trang PDF được kiểm tra **lớp chữ có sẵn trước**; chỉ trang scan mới được render và đưa cho glm-ocr, từng trang một (render trang kế tiếp trong lúc OCR trang hiện tại). Gateway chạy việc dưới dạng job (tạo, hỏi tiến độ, lấy kết quả, xoá); job nằm trong bộ nhớ, giữ 30 phút, tối đa 2 job chạy cùng lúc. Demo giới hạn 30 trang scan/job và 8 MB; trang scan tính vào trần theo ngày. Số đo thật qua URL công khai:

| Tài liệu | Kết quả |
|---|---|
| PDF scan 20 trang (dựng từ 20 ảnh eval, 2.9 MB, trang nào cũng cần OCR) | 61 s ở gateway, **3.1 s/trang**, 71 s tổng; 0 trang lỗi |
| PDF 40 trang có lớp chữ | 5.3 s, 0 lần OCR |
| PDF 6 trang trộn (2 trang scan) | 12.9 s lần đầu (model nguội), 5.5 s khi nóng (~2.8 s/trang OCR) |
| Yêu cầu 31 trang scan | bị từ chối `too_many_pages` (413) trước khi làm gì |

So với ground truth trên PDF 20 trang: mã số thuế 14/14, tổng tiền 20/20, ngày 20/20, tên nhà cung cấp 17/20 (so bỏ dấu; sai ở invoice-02, invoice-08, receipt-07). Chọn khoảng trang (ví dụ 3-5) hoạt động; job id lạ trả `job_not_found`.

**Test giao diện đầu-cuối** (Chromium headless, chạy trên URL công khai): 11/11 bước qua — tải trang, danh sách model, chạy ảnh mẫu bằng preset API (15–18 s), tab JSON, ô tải lên, tải ảnh jpg bằng Gemma (8–15 s), đọc 20 trang (34 s), tìm kiếm trong kết quả, mobile 390 px không cuộn ngang, dark mode; 0 lỗi console. Test chạy trong môi trường giả lập, chưa thử trên điện thoại thật.

**Còn mở:** bộ ảnh chứng từ thật có nhãn (toàn bộ dữ liệu, cả PDF, đều tổng hợp; gemma4 vẫn sai dấu ở tên mà không gắn cờ); đo CPU; PDF có lớp chữ số thật (tiếng Việt có dấu, bảng) chưa thử — mới thử PDF ASCII tự dựng, và render PDF cục bộ chưa kiểm vì PyMuPDF chỉ có trong image Modal; OCR vẫn ~3 s/trang nên 200 trang scan mất hơn 10 phút và vượt trần demo (30 trang); job nằm trong bộ nhớ gateway nên mất khi container khởi động lại, và gateway chạy một việc GPU mỗi lần nên lượt tương tác báo `gpu_saturated` khi đang OCR tài liệu; luồng upload riêng tư qua R2 + Queue (chưa có consumer, R2 chưa bật); proxy Modal đôi khi giữ request 24–145 s.

## Liên kết

- [03 — Kiến trúc VLM](03-vlm-architecture.md) — hiểu giới hạn để chấm bảng so sánh công tâm
- [04 — Thực hành & Prompt](04-vlm-practice-and-prompting.md) — prompt mẫu cho VQA / trích JSON
- [05 — Multimodal RAG & OCR](05-multimodal-rag-ocr.md) — pipeline OCR + VLM cho lựa chọn B
- [07 — Tài nguyên & Lỗi thường gặp](07-resources-and-common-pitfalls.md) — tránh lỗi RAM/latency khi làm project
- [08 — 100 Câu hỏi Thực chiến & Phỏng vấn VLM](08-interview-qa.md) — tổng hợp câu hỏi phỏng vấn & bài học `vision-assistant`
