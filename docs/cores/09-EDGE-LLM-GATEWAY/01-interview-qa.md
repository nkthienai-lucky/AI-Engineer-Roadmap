# 100 Câu hỏi Thực chiến & Phỏng vấn AI Engineer — Giai đoạn 6 (Edge LLM Gateway, Distillation & LLMOps)

> Bộ 100 câu hỏi và câu trả lời thực chiến dành cho **AI Engineer / LLM Platform Engineer / LLMOps Engineer**, tập trung vào **kiến trúc AI Gateway đa giao thức ở biên, Smart Adaptive Routing, Cache đa tầng, Bảo mật & Rate Limit nguyên tử, Distillation/DPO/Quantization, Student Serving và Observability/Runbooks** — đối chiếu nghiêm ngặt với dữ liệu đo đạc thực nghiệm **M1–M11** của dự án **`edge-llm-gateway`** (vận hành ở chi phí **`$0/tháng`**).

---

## 🎯 Khung Tiêu chuẩn Đánh giá 4 Bậc Ứng viên (Candidate Leveling Rubric)

| Bậc Năng Lực (Level) | Mục Tiêu & Tiêu Chí Đánh Giá (Expectation) | Yêu Cầu Đối Với Câu Trả Lời | Red Flags (Dấu hiệu Trượt Ngay) |
|---|---|---|---|
| **Junior AI Engineer** *(Pass)* | Nắm vững luồng Gateway cơ bản (Auth $\to$ Rate Limit $\to$ Cache $\to$ Router $\to$ Upstream SSE $\to$ Async Telemetry) và các thành phần M1–M11. | Phân biệt được route modes (`auto:fastest`/`smart`/`quota`/`distilled`), hiểu vai trò Virtual Key, L1/L2 cache, Data Flywheel và lý do cần fallback khi free provider chạm `429`. | Trộn vector 2 model embedding khác nhau vào cùng index; gọi thẳng provider key trên frontend; lưu log telemetry đồng bộ làm tăng TTFT. |
| **Mid-level AI Engineer** *(Solid)* | Thiết kế và vận hành được Gateway không cần framework nặng, hiểu rõ các giới hạn Free Tier 12/2026 và pipeline train/eval/deploy. | Giải thích được `ADR-001`..`ADR-006`, lý do dùng D1 thay `caches.default`/KV, atomic SQLite rate limit thay Rate Limiting binding, chuẩn hóa Canonical NFC/JSON, Groq `8,000 TPM` + prefix caching, và 4 điều kiện Promotion Gate. | Hardcode tên model cũ đã deprecated (`gemini-2.5-flash`, `llama-3.3-70b`); chạy `vitest-pool-workers` với `ai` binding; bỏ qua leakage guard trước khi train SFT/DPO. |
| **Senior AI Engineer** *(Strong)* | Giải quyết các bài toán Production về Edge CPU `<10 ms`, Concurrency, Security Hardening, Quantization & Observability không mất dữ liệu. | Thiết kế được 1-RTT D1 Auth/RL batch (`changes() > 0`), Singleflight coalescing + L0 `purgeEpoch`, Hedged primary-pair racing (`NO_HEDGE_PROVIDERS`), zero-copy `Uint8Array` SSE (`NEEDLE_USAGE` + 96B scratch), vá ReDoS/SSRF/`__proto__`/REST `bidiGenerateContentSetup`, DPO LR `2e-6`, Protected-GDN FP8 và Langfuse v4 / Mimir cumulative OTLP. | Để client `400/422` làm sập global circuit breaker; cho `X-GW-Guardrail: flag` hạ cấp server `"block"`; dùng uncalibrated FP8 KV cache khi schema tụt `<95%`; bỏ qua `anyio.CancelScope(shield=True)` khi proxy SSE. |
| **Staff / Principal AI Engineer** *(Distinguished)* | Thiết kế kiến trúc đa ngôn ngữ chịu tải cao (`269.39 RPS` Edge / `86.1k RPS` Rust `gw-local`), kiểm soát trade-off phần cứng/thống kê và điều tra sự cố đa tầng. | Lý giải tường tận sự khác biệt giữa CPU time vs Wall time, `Promise.allSettled` trong `workerd`, kiến trúc writer thread + 64-shard lockless/fine-grained của `gw-local`, `auto:fastest` vs `auto:quota` TTFT tail, cross-POP `warm_until` D1 sharing, fail-open vs fail-closed theo từng tầng và root-cause các ticket chaos `S1–S11`. | Nhìn `320/320 200` trong stress test mà không kiểm tra expected negative counts (`400`/`413`); cho `modal-vllm` hay `paid-overflow` vào hedging; tự ý nới lỏng Promotion Gate trên `held_out.jsonl`. |

### ⏱️ Gợi ý chọn bộ câu hỏi cho vòng phỏng vấn 45 phút
* **Vòng Junior:** Câu 1, 2, 3, 15, 29, 43, 57, 69, 83, 89 *(stretch)*.
* **Vòng Mid:** Câu 4, 16, 17, 24, 30, 31, 40, 44, 48, 61, 70, 77, 84, 88, 93.
* **Vòng Senior:** Câu 6, 9, 18, 19, 20, 23, 32, 33, 35, 45, 46, 50, 59, 62, 63, 73, 75, 85, 87, 90, 94, 95, 99.
* **Vòng Staff / Principal:** Câu 12, 13, 14, 21 *(warm-up)*, 26, 27, 41, 42, 47 *(warm-up)*, 53, 54, 68, 76 *(warm-up)*, 81, 82, 92, 97 *(warm-up)*, 100.

---

## 📌 Mục lục các phần
1. [Phần 1: Kiến trúc AI Gateway Đa Giao thức & Dual-Language Edge/Rust (Câu 1 – 14)](#phần-1-kiến-trúc-ai-gateway-đa-giao-thức--dual-language-edgerust-câu-1--14)
2. [Phần 2: Smart Adaptive Routing, Hedged Requests, Circuit Breaker & Failover (Câu 15 – 28)](#phần-2-smart-adaptive-routing-hedged-requests-circuit-breaker--failover-câu-15--28)
3. [Phần 3: Caching Đa tầng (L0/L1/L2), Singleflight Coalescing & Prefix Caching (Câu 29 – 42)](#phần-3-caching-đa-tầng-l0l1l2-singleflight-coalescing--prefix-caching-câu-29--42)
4. [Phần 4: Auth 1-RTT, Atomic Rate Limiting, Zero-Copy SSE & Edge CPU Optimization (Câu 43 – 56)](#phần-4-auth-1-rtt-atomic-rate-limiting-zero-copy-sse--edge-cpu-optimization-câu-43--56)
5. [Phần 5: Calibrated Decisions API, Live Ephemeral Broker & Security Hardening (Câu 57 – 68)](#phần-5-calibrated-decisions-api-live-ephemeral-broker--security-hardening-câu-57--68)
6. [Phần 6: Data Flywheel, Distillation, LoRA/DPO & Quantization (Câu 69 – 82)](#phần-6-data-flywheel-distillation-loradpo--quantization-câu-69--82)
7. [Phần 7: Dual Student Serving (BYO-LoRA + Modal vLLM), Promotion Gate & CI/CD (Câu 83 – 92)](#phần-7-dual-student-serving-byo-lora--modal-vllm-promotion-gate--cicd-câu-83--92)
8. [Phần 8: LLMOps Observability (Langfuse v4 + Grafana Mimir), Load Testing & Runbooks (Câu 93 – 100)](#phần-8-llmops-observability-langfuse-v4--grafana-mimir-load-testing--runbooks-câu-93--100)

---

## Phần 1: Kiến trúc AI Gateway Đa Giao thức & Dual-Language Edge/Rust (Câu 1 – 14)

> Ôn lại kiến thức nền: [02 — System Architecture](../../../../edge-llm-gateway/docs/02-ARCHITECTURE.md) · [ADR-001](../../../../edge-llm-gateway/docs/adr/ADR-001-dual-language-edge-ts-rust-control-plane.md)

### Câu 1: `[Junior]` AI Gateway là gì và tại sao ứng dụng AI Production không nên gọi thẳng SDK của từng nhà cung cấp LLM?
* **Định nghĩa:** AI Gateway là lớp trung gian (reverse proxy chuyên dụng cho LLM) nằm giữa ứng dụng/IDE và các nhà cung cấp mô hình (Groq, Gemini, Mistral, Anthropic, OpenAI, self-hosted vLLM).
* **5 vấn đề khi gọi thẳng SDK nhà cung cấp:**
  1. **Vendor lock-in & đứt gãy khi xoay model:** Mỗi hãng có chuẩn API, giới hạn TPM/RPM và vòng đời model khác nhau — đổi model buộc phải sửa code client và deploy lại app.
  2. **Single Point of Failure:** Khi một API free/cloud trả `429` hoặc `503`, app client chết thẳng thay vì tự động failover.
  3. **Lộ provider API key & không kiểm soát quota theo tenant:** Không thể cấp phát Virtual Key có `rpm_limit`, `rpd_limit`, `daily_budget_usd` hay thu hồi tức thì từng khách hàng.
  4. **Lãng phí token & độ trễ lặp:** Không có L1/L2 cache dùng chung giữa các user cùng hỏi câu tương tự.
  5. **Mù quan sát (No Observability) & không có Data Flywheel:** Không thu thập được TTFT, schema pass rate, feedback để chưng cất model nhỏ hơn.

### Câu 2: `[Junior]` Trình bày kiến trúc 4 phân hệ tách bạch của `edge-llm-gateway` và vai trò từng phân hệ?
Theo `docs/02-ARCHITECTURE.md`, hệ thống tách ranh giới cứng theo năng lực CPU/RAM/GPU:
1. **Edge Hot Path (`worker/` — TypeScript trên Cloudflare Workers Free):** Đảm nhiệm Auth 1-RTT, Atomic Rate Limit, L0/L1/L2 Cache, Prompt Registry + A/B, Smart Router + Hedging + Circuit Breaker, Zero-Copy SSE pass-through, Stateless `/mcp`, và async telemetry trong `ctx.waitUntil`.
2. **Control Plane, CLI & Local Server (`crates/` — Rust `gw-core`, `gw-cli`, `gw-local`):** Chia sẻ chuẩn canonical hashing & PII scrubbing (`gw-core`), công cụ đánh giá/load-test/quản trị (`gw-cli`), và gateway chạy offline hoàn toàn trên Axum + SQLite (`gw-local`).
3. **Distillation, Quantization & GPU Serving (`training/` & `serving/` — Python):** Chạy QLoRA/BF16-LoRA + DPO (`RTX 5060 8 GB` & `Modal L4 24 GB`), lượng tử hóa (`NVFP4`/`GSQ-RCO`/`GGUF`/`AWQ`/`FP8_DYNAMIC`), và phục vụ Student qua `Modal vLLM V1 + XGrammar` hoặc upload lên `CF BYO-LoRA`.
4. **Admin Console (`ui/` — React 19 + Vite + TypeScript):** Giao diện quản lý Overview, Control Plane (Keys/Prompts/Experiments), Logs & Feedback, Flywheel & Models — đóng gói tĩnh vào `ui/dist` và serve chung Worker qua Wrangler `[assets]`.

### Câu 3: `[Junior]` Liệt kê các nhóm Endpoint chính trên Data Plane và Control Plane của `edge-llm-gateway`?
* **Data Plane (`/v1/*` & `/mcp`, bắt buộc Virtual Key + Rate Limit, trừ `GET /health`):**
  * `GET /health`: Liveness check (`200 { status: "ok", region: "asia-southeast1" }`).
  * `GET /v1/models`: Liệt kê model khả dụng và trạng thái health.
  * `POST /v1/chat/completions`: OpenAI-compatible chat & SSE streaming.
  * `POST /v1/messages`: Anthropic-compatible Messages API (M11).
  * `POST /v1/responses`: OpenAI Responses API (M11).
  * `POST /v1/embeddings`: Embedding `@cf/qwen/qwen3-embedding-0.6b` (`1024d`).
  * `POST /v1/decisions`: Calibrated 0-output-token classifier (`gemini-decision-1`, M10).
  * `POST /v1/live/token`: Ephemeral Auth Token broker cho Gemini Live WebSocket (M10).
  * `POST /mcp`: Stateless Streamable HTTP MCP JSON-RPC 2.0 (`GET /sse` trả `410 Gone`).
* **Control Plane (`/admin/*`, bắt buộc `ADMIN_TOKEN`):**
  * `/admin/keys`, `/admin/keys/:id`: Tạo, liệt kê, thu hồi Virtual Keys.
  * `/admin/overview`, `/admin/logs`, `/admin/health/deep`: Thống kê tổng quan, log và chẩn đoán sâu isolate/D1 (M11).
  * `/admin/prompts`, `/admin/prompts/:id`, `/admin/experiments`, `/admin/experiments/:id`: Quản lý Prompt Registry & A/B/Canary/Shadow.
  * `/admin/cache/purge`: Xóa L0/L1/Vectorize và tùy chọn reset circuit breakers.
  * `/admin/flywheel/samples`, `/admin/flywheel/auto-judge`, `/admin/flywheel/export`, `/admin/feedback`: Vòng lặp dữ liệu & chấm điểm.
  * `/admin/models`, `/admin/models/:id`: Đăng ký và promote Student qua Promotion Gate.

### Câu 4: `[Mid]` Tại sao `edge-llm-gateway` chọn TypeScript cho Edge Hot Path và Rust cho Control Plane (`ADR-001`) thay vì viết toàn bộ bằng `workers-rs` hoặc toàn bộ bằng TypeScript?
* **Loại bỏ `workers-rs` (Rust $\to$ WASM trên Cloudflare Workers Free):**
  * Gói Cloudflare Workers Free áp trần cứng **`10 ms` CPU time / request** (vượt ngưỡng là chết với `Error 1102`).
  * Phép đo thực tế từ dự án tiền nhiệm (`knowledge-assistant/LESSONS.md`) chỉ ra `workers-rs` tốn **`20 ms` median / `31 ms` p90 CPU** (bản tối ưu nhất vẫn mất `17.5 ms`) do chi phí khởi tạo WASM isolate và marshaling FFI giữa JS runtime và WASM.
  * Ngược lại, TypeScript thuần trên V8 chỉ mất **`~5–6 ms` median CPU** (bundle M11 chỉ `276.44 KiB / 79.34 KiB` gzipped, startup `1 ms`), cho phép `0` `exceededCpu` ngay cả ở **`269.39 RPS @ 200 VUs`**.
* **Giữ Rust (`crates/`) cho CLI & `gw-local` thay vì Full TypeScript/Node.js:**
  * Rust mang lại khả năng bắn concurrent burst load test thật (không bị event-loop jitter của Node), tốc độ native vượt trội cho `gw-local` (**`86,143.9 RPS`** với `p50=0.15 ms`), an toàn kiểu dữ liệu khi curate/scrub PII trên tập Flywheel lớn, và chia sẻ spec canonical hash chặt chẽ với Edge.

### Câu 5: `[Mid]` Tại sao toàn bộ Rust workspace (`crates/gw-core`, `gw-cli`, `gw-local`) cấm dùng `native-tls` / `openssl-sys` và bắt buộc dùng `rustls`? Cách kiểm chứng trong CI?
* **Lý do môi trường & tính di động:** Môi trường build WSL thiếu `libssl-dev` và không có quyền `sudo`; các crate HTTP/TLS mặc định dùng `native-tls` sẽ kéo theo `openssl-sys` và fail ngay bước liên kết thư viện C.
* **Giải pháp:** Mọi crate phụ thuộc (`reqwest`, v.v.) bắt buộc tắt `default-features` nếu có `native-tls` và bật `rustls` / `rustls-tls` (pure Rust TLS + `ring`), nhờ đó binary release (`gw-cli` `6.3 MiB`, `gw-local` `8.6 MiB`) chạy độc lập không phụ thuộc OpenSSL hệ thống.
* **Kiểm chứng tự động:** Trong `STATUS.md` và `.github/workflows/ci.yml`, bước kiểm tra chạy lệnh:
  ```bash
  ! grep -qE "openssl-sys|native-tls" Cargo.lock
  ```
  Nếu bất kỳ crate gián tiếp nào lôi `openssl-sys` hoặc `native-tls` vào `Cargo.lock`, CI đánh trượt ngay lập tức.

### Câu 6: `[Senior]` Gateway hỗ trợ chuẩn Anthropic `POST /v1/messages` và OpenAI `POST /v1/responses` trên cùng hạ tầng M11 như thế nào mà không nhân đôi code routing/cache/failover?
* **Kiến trúc Adapter Translation trước `executeChatPipeline`:**
  * **Anthropic (`worker/src/anthropic.ts`, `handleAnthropicMessages`):** Chấp nhận xác thực qua cả header `x-api-key` lẫn `Authorization: Bearer`, chuyển đổi thông điệp Anthropic (bao gồm `system`, `tool_use` / `tool_result`, `max_tokens`) sang định dạng chuẩn nội bộ `ChatCompletionRequest`, gọi `executeChatPipeline`, rồi dịch ngược kết quả JSON hoặc SSE events sang chuẩn Anthropic (kết thúc bằng event `message_stop`).
  * **OpenAI Responses (`worker/src/responses.ts`, `translateResponsesRequestToChat` & `handleOpenAIResponses`):** Dịch `instructions`, `input`, `text.format` (`json_schema`), `tools` sang `ChatCompletionRequest`, đi qua `executeChatPipeline`, và xuất JSON hoặc SSE `response.completed`.
* **Lợi ích tái sử dụng 100%:** Cả hai giao thức tự động kế thừa **1-RTT D1 Auth/RL**, **L0/L1/L2 Cache** (`X-GW-Cache-Status`), **Hedged Primary-Pair Racing**, **Circuit Breaker failover**, và **Langfuse/Grafana Mimir telemetry** — đã kiểm chứng live trên Staging `S10` (`256/256` `200 OK`, `64/64` Anthropic, `64/64` Responses).

### Câu 7: `[Senior]` Vì sao Stateless Streamable HTTP MCP (`POST /mcp`) được chọn còn `GET /sse` trả `410 Gone`? Gateway cung cấp những MCP tools nào?
* **Lý do kiến trúc Stateless:** Giao thức MCP SSE truyền thống (`GET /sse` mở kết nối dài hạn song song `POST /messages`) đòi hỏi giữ state phiên giữa 2 request HTTP — điều này bất khả thi với Cloudflare Workers stateless (mỗi request có thể rơi vào một PoP/isolate khác nhau) nếu không trả phí/tốn quota cho Durable Objects.
* **Giải pháp:** Triển khai chuẩn **Stateless Streamable HTTP JSON-RPC 2.0** tại `POST /mcp` (`worker/src/mcp.ts`): các method `prompts/list`, `prompts/get` và `tools/call` đều kiểm tra & tiêu thụ rate limit (`checkAndIncrementRateLimit`), trong khi `initialize` và `tools/list` chỉ chạy `verifyVirtualKeyWithRateLimit` để xác thực mà **không** tiêu tốn quota rate-limit; đồng thời trả `410 Gone` tường minh cho `GET /sse` để client MCP hiện đại (Claude Code, Cursor, Antigravity) không rơi vào vòng lặp retry vô ích.
* **5 MCP Tools tích hợp:** `gateway_complete`, `gateway_extract_json`, `gateway_provider_status`, `gateway_eval_prompt` (truyền `onPromptResolved` để đối chiếu đúng schema variant A/B), và `gateway_decide` (M10, có kiểm tra scope `decisions|chat` và ghi telemetry).

### Câu 8: `[Senior]` Làm sao Admin Console (`ui/dist`) chạy chung trên cùng Cloudflare Worker với API bằng Wrangler `[assets]`, và những bẫy cấu hình nào từng gặp?
* **Cấu hình Wrangler `[assets]` (`worker/wrangler.jsonc`):**
  * Trỏ `"directory": "../ui/dist"` với `"not_found_handling": "single-page-application"` để mọi route UI client-side trả về `index.html`.
  * Dùng `"run_worker_first"` cho toàn bộ đường dẫn API để Worker xử lý trước khi assets tĩnh can thiệp.
* **Bẫy #1 — Thiếu exact-path trong `run_worker_first` (`[I-4]` M3 Audit):** Nếu chỉ khai báo `"/v1/*"`, `"/admin/*"`, `"/health/*"`, các request không có trailing slash tới đúng `/v1`, `/admin`, `/health` sẽ rơi vào SPA fallback (`200 index.html`) thay vì Worker (`401`/`200`). Phải liệt kê tường minh cả hai: `["/v1", "/v1/*", "/mcp", "/mcp/", "/sse", "/sse/", "/admin", "/admin/*", "/health", "/health/"]`.
* **Bẫy #2 — Thứ tự build:** Wrangler kiểm tra thư mục `ui/dist` ngay khi chạy `wrangler deploy --dry-run` hoặc `wrangler deploy`. Do đó bắt buộc chạy `(cd ui && npm test && npm run build)` trước khi dry-run/deploy Worker.

### Câu 9: `[Senior]` Phân tích hợp đồng Canonical NFC/JSON SHA-256 giữa `worker/src/canonical.ts` và `crates/gw-core` — tại sao dùng `NFC` mà không dùng `NFKC`, và làm sao chống drift giữa 2 ngôn ngữ?
* **Quy trình chuẩn hóa Canonical Key (`docs/05-ROUTING-CACHE-AND-FAILOVER.md`):**
  1. Chuẩn hóa mọi chuỗi văn bản về Unicode **`NFC`** (Canonical Decomposition + Canonical Composition).
  2. Xây dựng JSON object gồm đúng 11 trường cố định (vắng mặt ghi `null`), **sắp xếp key tăng dần theo thứ tự ASCII** trước khi serialize: `{ experiment_variant, max_tokens, messages, model_group, prompt_ref, response_format, route_mode, temperature, tenant_scope, tool_choice, tools }`.
  3. Bảo vệ đệ quy ở độ sâu `> 32` (`MAX_CANONICAL_DEPTH`) và từ chối số `Infinity`/`1e500` (`400`) để tránh sập hoặc sai khác serialize.
  4. Băm `SHA-256` ra chuỗi hex chữ thường.
* **Vì sao dùng `NFC` thay vì `NFKC` cho Cache Key?** `NFKC` thực hiện tương thích ngữ nghĩa (compatibility decomposition), biến đổi ký tự đặc biệt như `²` thành `2`, `ﬁ` thành `fi`, hoặc ký hiệu toán học/đơn vị — có thể làm 2 câu hỏi kỹ thuật khác nghĩa bị đụng cache key! `NFC` chỉ thống nhất cùng một chữ tiếng Việt (ví dụ tổ hợp `NFD` từ macOS PDF về dựng sẵn `NFC`) mà bảo toàn nguyên vẹn ký tự đặc biệt. *(Riêng `detectHeuristicPromptInjection` dùng `NFKC` + xóa ký tự zero-width để chống lách guardrail bằng homoglyph).*
* **Chống drift TS $\leftrightarrow$ Rust:** Cả hai side cùng đọc bộ test vector chung `test-vectors/canonical-cache-vectors.json` trong CI.

### Câu 10: `[Senior]` Vì sao `wrangler.jsonc` bắt buộc phải khóa `"placement": { "region": "gcp:asia-southeast1" }` ở cả Staging và Production?
* **Sự cố thực tế đã ghi nhận (`LESSONS.md`):** Các request gửi từ Cloudflare PoP Hong Kong tới Google Gemini API đều bị Google từ chối với **`HTTP 400`** do ràng buộc vùng địa lý từ phía Google AI Studio đối với dải IP/PoP Hong Kong, trong khi chạy từ Singapore hoạt động bình thường.
* **Giải pháp:** Khóa `"placement": { "region": "gcp:asia-southeast1" }` (đã kiểm chứng được Cloudflare chấp nhận trên gói Free) giúp định tuyến Worker về khu vực Singapore — vừa né hoàn toàn lỗi `400` từ Gemini, vừa nằm gần D1 `APAC` (`gw-prod-db`, `gw-staging-db`) và người dùng Đông Nam Á.

### Câu 11: `[Mid]` Tại sao phải duy trì `worker/wrangler.test.jsonc` tách biệt với `worker/wrangler.jsonc` khi chạy test offline với `vitest-pool-workers`?
* Trong `worker/wrangler.jsonc`, môi trường Staging/Production bật `"ai": { "binding": "AI" }`, `"assets"`, và `"compatibility_flags": ["fetch_redirect_error"]`.
* Khi chạy `vitest-pool-workers` hoặc `wrangler dev` cục bộ:
  1. Binding `"ai"` buộc Miniflare/`workerd` mở **remote preview session** tới `api.cloudflare.com`, làm bộ test offline sập ngay khi không có mạng hoặc token.
  2. Local `workerd` (`1.20260310.1`) từ chối cờ `fetch_redirect_error`.
  3. `[assets]` đòi hỏi `ui/dist` đã build sẵn.
* **Cách xử lý:** `worker/wrangler.test.jsonc` loại bỏ `ai`, `[assets]` và `fetch_redirect_error` để inject mock cho `AI`/`VEC` và chạy 100% offline (`183/183` tests), trong khi CI vẫn chạy thêm `npx wrangler deploy --dry-run --env staging --outdir dist` để kiểm chứng file `wrangler.jsonc` thật.

### Câu 12: `[Staff]` Sai lầm cấu hình nào trong `wrangler.jsonc` từng gây nguy cơ ghi đè dữ liệu giữa môi trường dev mặc định và `env.production`, và cách cô lập chuẩn?
* **Vấn đề đã phát hiện trong M4 Adversarial Audit (`LESSONS.md`):** Khi chạy `wrangler` mà quên truyền `--env staging` hoặc `--env production`, Wrangler đọc cấu hình **top-level** của `wrangler.jsonc`. Nếu top-level đặt cùng `name = "edge-llm-gateway"` và cùng `vectorize.index_name = "gw-semantic-cache"` với `env.production`, một lệnh deploy nhầm không cờ `--env` sẽ đè thẳng lên Production!
* **Chuẩn cô lập 3 môi trường:**
  * Top-level (dev): đặt tên tách biệt hậu tố `-dev` cho Worker name và Vectorize index.
  * `env.staging`: ghim tường minh `name = "edge-llm-gateway-staging"`, D1 `gw-staging-db` (`fd6a6184-0d24-474c-854c-f7a37d0f0388`), Vectorize `gw-semantic-cache-staging`.
  * `env.production`: ghim `name = "edge-llm-gateway"`, D1 `gw-prod-db` (`aa3bb650-4f30-49a0-b33f-8283566c762c`), Vectorize `gw-semantic-cache` (cấp phát qua `ops/provision-prod.sh` chỉ dành riêng cho Production).

### Câu 13: `[Staff]` Phân tích những đột phá kỹ thuật giúp `gw-local` (Rust Axum server) tăng thông lượng gấp `11.6x–13.4x` (từ `6,944.57 RPS` ở M8 lên `86,143.9 RPS` ở M9 với `p50=0.15 ms`, `p95=0.30 ms`)?
Theo đo đạc trong `STATUS.md` và `LESSONS.md` (M9, `LOCAL_MOCK_UPSTREAM=true`, `vus=16`, `N=10k`):
1. **Loại bỏ `Mutex<Connection>` SQLite sync WAL trên hot path:** Chuyển toàn bộ ghi log/rate-limit sang một OS thread riêng **`"gw-sqlite-writer"`** gom micro-batch (`50 ms` hoặc `256` commands), kết hợp **read-only `DbReadPool`** cho truy vấn đọc và **`Flush` barrier** đồng bộ chỉ khi gọi `/admin/*`, `/mcp`, `with_db`, hoặc nhận `SIGTERM` shutdown.
2. **Sharding giảm lock contention:** Tách `RateLimitStore` thành **64 shards** và `ResponseCache` thành **64 shards** kết hợp TLS (Thread-Local Storage) L0 cache, thay thế mutex toàn cục.
3. **Lock-free read cho Prompt & Body Memo:** Dùng **`ArcSwap`** cho `PromptCache` và thêm `BodyMemoCache` (bỏ qua memo khi có `Cache-Control: no-store`).
4. **Tối ưu CPU mức vi mô & Allocator:** Thay bộ băm thường bằng **`ring` AVX SHA-256** (vì `i7-10700` thiếu SHA-NI), **`itoa`**, `[u8; 512]` `Sha256Writer`, bộ cấp phát **`mimalloc`**, TLS `SmallRng` `[u8; 36]` `RequestId`.
5. **Tối ưu Network & Biên dịch:** Bật `TCP_NODELAY` (`tap_io`) tắt Nagle delay, cộng profile biên dịch `lto = "fat"`, `codegen-units = 1`, `-C target-cpu=x86-64-v3` (giảm binary `gw-local` còn `9,029,864` B / `8.6 MiB`).

### Câu 14: `[Staff]` Khi duy trì `gw-local` chạy song song với Cloudflare Worker, những lỗi lệch hành vi (parity drift) nào đã bị phát hiện qua audit và cách giữ đồng bộ giữa Rust và TypeScript?
* **Các lỗi parity drift thực tế đã sửa (`LESSONS.md` M1–M9):**
  1. **Bare-model L1 cache collision:** `gw-local` ban đầu khóa L1 cache thiếu phân biệt route/model đầy đủ khiến các route khác nhau dùng chung key.
  2. **Cached SSE `delta.tool_calls` thiếu `index`:** Làm client OpenAI SDK nối sai chunk tool call khi HIT cache.
  3. **Mid-stream SSE & timeout:** `gw-local` bổ sung phát hiện SSE `event: error`, `502` mid-stream error status, `idle_chunk_timeout` trên non-stream body read, và `daily_budget_usd` `402` enforcement.
  4. **PII ordering:** Đồng bộ quy tắc khớp SĐT VN `091.234.5678` / `+84-24` trước regex IPv4 trong cả `gw-core::pii` và `worker/src/redact.ts`.
* **Cơ chế chống drift lâu dài:** Test vector chung `test-vectors/canonical-cache-vectors.json` cho SHA-256 và bộ unit test đối xứng PII/Rate-limit/SSE chạy bắt buộc ở cả `cargo test --workspace` (`111/111`) lẫn `vitest` (`183/183`).

---

## Phần 2: Smart Adaptive Routing, Hedged Requests, Circuit Breaker & Failover (Câu 15 – 28)

> Ôn lại kiến thức nền: [05 — Routing, Cache & Failover](../../../../edge-llm-gateway/docs/05-ROUTING-CACHE-AND-FAILOVER.md) · [ADR-006](../../../../edge-llm-gateway/docs/adr/ADR-006-late-2026-standing-free-provider-pool-and-model-selection.md)

### Câu 15: `[Junior]` Phân biệt 6 chế độ định tuyến (`X-GW-Route` / `model`) của `edge-llm-gateway`?
1. `auto:fastest` *(mặc định)*: Ưu tiên độ trễ TTFT thấp nhất (Groq `openai/gpt-oss-20b`/`qwen3.8-27b` $\to$ Cerebras opt $\to$ CF BYO-LoRA plain chat $\to$ Mistral $\to$ Gemini 3.5 Flash-Lite $\to$ Tier-1 fallback). Phù hợp chat realtime, autocomplete, tool-calling ngắn (`<= 6k` tokens).
2. `auto:smart`: Ưu tiên chất lượng suy luận/JSON Schema phức tạp; tách ngưỡng `est_tokens > 4000` (đẩy sang Gemini $\to$ Mistral $\to$ SambaNova) vs `<= 4000` (Groq `qwen3.8-27b` $\to$ Gemini $\to$ Mistral).
3. `auto:quota`: Cân bằng tải theo tỷ lệ tiêu thụ quota ngày (`daily_requests / soft_daily_cap`), loại bỏ `custom-openai`/`proxyllm` để giữ làm Tier-1 và **không** tự prewarm Modal GPU. Phù hợp batch eval, nạp flywheel.
4. `auto:distilled`: Ưu tiên Student SLM đã distill/promote (`CF BYO-LoRA` `0 ms` trừ khi có `tools` $\to$ `Modal vLLM` nếu đang warm $\to$ fallback Teacher).
5. `auto:decision`: Gọi prefill đơn `gemini-decision-1` (`0` output tokens + L0/L1 cache) phân loại độ phức tạp, injection, freshness, escalation rồi điều hướng động sang `auto:fastest`/`smart`/`quota`.
6. `explicit` (`<provider>:<model>`): Ép đúng provider và model chỉ định (vẫn failover nếu lỗi, trừ khi client gửi `X-GW-No-Fallback: true`).

### Câu 16: `[Mid]` Tại sao `ADR-006` lại thay đổi danh sách Provider & Model ở thời điểm 12/2026 so với các kiến trúc gateway năm 2024–2025?
* Kiểm chứng thực tế tháng 12/2026 cho thấy 4 biến động lớn khiến các cấu hình cũ bị "dead-on-arrival":
  1. **Cerebras:** Ngưng free tier vĩnh viễn, chuyển sang gói `$5` trial 30 ngày đòi thẻ tín dụng $\to$ chuyển thành `cerebras-opt` (chỉ chạy khi có `CEREBRAS_API_KEY`).
  2. **GitHub Models:** Đóng cửa vĩnh viễn từ `2026-07-30` $\to$ loại bỏ hoàn toàn.
  3. **GroqCloud:** Gỡ `llama-3.3-70b-versatile` và `llama-3.1-8b-instant` khỏi free tier; chuyển sang `qwen/qwen3.8-27b`, `openai/gpt-oss-120b`, `openai/gpt-oss-20b` (trần `8,000 TPM`, miễn tính token trong cached prompt prefix).
  4. **Google Gemini:** Deprecate `gemini-2.5-flash` từ `2026-12-01` (HTTP `404`), chuyển sang `gemini-3.5-flash-lite`, `gemini-3.8-flash`, `gemini-4-hydrogen` (và `gemini-decision-1` cho Decisions API).
* **Nguyên tắc thiết kế rút ra:** Không hardcode model ID trong logic code; toàn bộ ID model nạp qua biến môi trường (`GROQ_MODEL`, `GEMINI_MODEL`, `GEMINI_SMART_MODEL`, `CF_EMBEDDING_MODEL`).

### Câu 17: `[Mid]` Giải thích cơ chế phân tầng **Tier-0 / Tier-1 (`FALLBACK_TIER_PROVIDERS`) / Tier-2** trong `router.ts`, và vì sao `"custom-openai"` được dời xuống cuối chuỗi Tier-1?
* **3 Tầng Provider:**
  * **Tier-0 (Standing Primary Free):** `groq`, `gemini`, `mistral`, `cf-byo-lora`/`modal-vllm` (khi `auto:distilled`), cộng **`sambanova` được thăng hạng lên Tier-0** riêng trên `auto:smart` khi `estInputTokens > 4000` (`SMART_LONG_CONTEXT_THRESHOLD`). Dùng trước để tối ưu tốc độ và chi phí `$0`.
  * **Tier-1 (`FALLBACK_TIER_PROVIDERS`, 6 providers):** `nvidia-nim` (phi thương mại), `sambanova` (ở các tuyến ngoài `auto:smart` long-context), `openrouter` (`:free`), `workers-ai` (bảo vệ `10,000 Neurons/ngày`), `custom-openai`, và `proxyllm` (`claude-sonnet-5-5`). Chỉ dùng khi Tier-0 hết quota/lỗi (`tier = 1` xếp sau `tier = 0`).
  * **Tier-2 (`OVERFLOW_TIER_PROVIDERS`):** `paid-overflow` — chỉ mở cho tenant `pro`/`internal`.
* **Lý do đẩy `"custom-openai"` xuống cuối Tier-1 (M10/M11):** Trong stress test Staging `S1–S7`, endpoint `custom-openai` (Vilao) hết credit trả `HTTP 402`. Khi còn nằm ở Tier-0 hoặc đầu Tier-1, mọi failover đều đâm vào `402` trước khi chạm tới `proxyllm` khỏe mạnh. Đặt `"custom-openai"` sau `proxyllm`/`workers-ai`/`nvidia-nim`/`openrouter` giúp tránh lãng phí attempt vào upstream đã cạn tiền.

### Câu 18: `[Senior]` Phân tích chi tiết công thức chấm điểm đa tín hiệu `scoreProvider` trong `worker/src/router.ts` (M11)?
Trong `worker/src/router.ts`, mỗi candidate đủ điều kiện trong cùng `tier` được xếp hạng theo điểm tăng dần (càng nhỏ càng ưu tiên):
$$\text{score}(p) = 0.65 \cdot \frac{\text{ewma\_ttft\_ms}_p}{1000} + 0.35 \cdot \text{quotaRatio}_p + 0.15 \cdot \frac{\text{jitterEmaMs}_p}{1000} + \text{quotaCliffPenalty}_p + \text{failurePenalty}_p$$
* **Thành phần 1 (`ewma_ttft_ms`):** Độ trễ TTFT trung bình trượt hàm mũ (`0.25 * observed + 0.75 * old`).
* **Thành phần 2 (`quotaRatio` + Convex Quota Cliff Penalty):** `quotaRatio = daily_requests / soft_daily_cap`. Khi vượt **`75%` soft cap**, kích hoạt phạt lồi bậc hai:
  `quotaCliffPenalty = 3.0 * (quotaRatio - 0.75)^2`
  (Ví dụ ở `95%` quota, penalty tăng mạnh theo bình phương để tự động bẻ lái traffic sang provider còn dư quota trước khi chạm `429`).
* **Thành phần 3 (Tín hiệu nội bộ Isolate suy giảm theo hàm mũ — half-life `60s`):** `jitterEmaMs` (dao động TTFT cục bộ tại PoP hiện tại) và `errorEma` (`2.0 * errorEma` + `0.75 * min(5, consecutive_failures)`). Nhờ hàm mũ tắt dần sau `60s`, một PoP bị nghẽn tạm thời sẽ bị né ngay lập tức rồi tự phục hồi mượt mà không cần chờ D1 sync.

### Câu 19: `[Senior]` Cơ chế **Hedged Primary-Pair Racing** (`canHedgePrimaryPair` và khối speculative racing trong `executeWithFailover` của `worker/src/stream.ts`) hoạt động ra sao và vì sao `NO_HEDGE_PROVIDERS` phải loại trừ `modal-vllm` và `paid-overflow`?
* **Cơ chế hoạt động (M11, `worker/src/stream.ts:788-824, 1560-1767`):**
  1. Khi `canHedgePrimaryPair` trả `true` (`HEDGE_DELAY_MS` hợp lệ `< ttftTimeoutMs - 150` — Staging/Prod đặt `2000 ms`, có ít nhất 2 candidate không nằm trong `NO_HEDGE_PROVIDERS` và không ở trạng thái `HALF_OPEN`/hết cooldown), `executeWithFailover` gọi candidate #1 (`c0`).
  2. Nếu candidate #1 chưa trả về first-byte SSE hoặc JSON sau `2,000 ms`, khối speculative racing trong `executeWithFailover` phóng song song **1 request dự phòng** tới candidate #2 (`c1`, mỗi nhánh có `AbortController` độc lập).
  3. Bên nào về đích trước trở thành winner, Gateway hủy ngay nhánh thua qua `AbortController`, gắn header `X-GW-Hedged: true` và **`X-GW-Hedge-Winner: primary | secondary`** (còn **`X-GW-Provider`** cho biết tên provider thắng cuộc), đồng thời tăng counter `gw_hedged_wins_total` khi `secondary` thắng. (Đã chứng minh thực tế ở `S2`: `16` hedged / `13` lần secondary thắng; `S10`: `4` secondary wins).
* **Vì sao `NO_HEDGE_PROVIDERS` tuyệt đối cấm `modal-vllm` và `paid-overflow`:**
  * Nếu primary hơi chậm `> 2s` mà hedge bắn vào `modal-vllm`, Gateway sẽ vô tình đánh thức GPU Modal L4 (`15.88s` wake + đốt credit `$30/tháng`) hoặc bắn vào `paid-overflow` gây **phát sinh tiền thật** cho mỗi tail latency spike!

### Câu 20: `[Senior]` Máy trạng thái Circuit Breaker trên D1 `provider_health` xử lý lỗi `400/422` khác gì so với `401/402/403/408/429/5xx`, và vì sao `401/402` nhảy thẳng cooldown `300s`?
* **Cách phân loại HTTP Status (`isRetryableUpstreamStatus`):**
  * **`400` / `422` (Client Payload Error):** Dừng ngay lập tức (`400 invalid_request`), **tuyệt đối không** đẩy vào `failedAttempts` của `provider_health` và không failover. Lý do: payload lỗi là lỗi từ người dùng/tenant, nếu cộng vào breaker thì 3 request sai cú pháp từ 1 user có thể đánh sập provider cho toàn bộ hệ thống!
  * **`401`, `402`, `403`, `408`, `429`, `>= 500`, TTFT timeout:** Là lỗi từ upstream. Ghi nhận `consecutive_failures += 1`, chạm ngưỡng `FAILURE_THRESHOLD = 3` thì chuyển `CLOSED` $\to$ `OPEN` và tự động failover sang candidate tiếp theo.
* **Chính sách Cooldown bất đối xứng (`circuit-breaker.ts`):**
  * Lỗi tạm thời (`429`, `5xx`, timeout): mở mạch **`60s`** (hoặc `max(60s, Retry-After)` nếu upstream trả `Retry-After`), sau đó `HALF_OPEN` probe — nếu fail tiếp thì nhân đôi tối đa `300s`.
  * Lỗi xác thực/cạn tiền bền vững (`http_401`, `http_402`): **nhảy thẳng `MAX_COOLDOWN_SEC = 300s`** ngay ở lần mở mạch đầu tiên (`cooldown_until - updated_at = 300`). Vì key sai hay tài khoản hết credit sẽ không tự hồi sau 60s; cooldown 300s chặn bão probe vô ích vào provider đã chết.

### Câu 21: `[Senior]` Trình bày 2 race condition tinh vi trên Circuit Breaker đã từng xuất hiện ở M1/Cycle-5 và cách vá triệt để trong `edge-llm-gateway`?
1. **Race condition #1 — Ghi đè `OPEN` cooldown làm tụt thời gian chờ (`LESSONS.md` M1):**
   * *Sự cố:* Khi 2 request song song cùng lỗi sau khi một request đã chuyển `provider_health` sang `OPEN` (`cooldown_until = ts + 300`), request đến sau tính lại `cooldown_until = ts + 60` và ghi đè `updated_at = ts` $\to$ vô tình rút ngắn thời gian backoff từ `300s` về `60s`!
   * *Cách vá:* Giữ tính **đơn điệu (monotonic)** cho `OPEN` state: `cooldown_until = MAX(existing.cooldown_until, new_cooldown)` và giữ nguyên `updated_at` khi mạch đang `OPEN`.
2. **Race condition #2 — Bão `HALF_OPEN` probe (Cycle-5 Audit):**
   * *Sự cố:* Khi hết `cooldown_until`, hàng chục request đồng thời từ cùng isolate đều thấy mạch hết hạn và đồng loạt bắn probe vào upstream đang yếu.
   * *Cách vá:* Thêm per-isolate lock **`tryAcquireHalfOpenProbe`**, đảm bảo tại một thời điểm trên mỗi isolate **chỉ duy nhất 1 request** được phép đi probe `HALF_OPEN`, các request đồng thời khác tiếp tục định tuyến qua candidate dự phòng.

### Câu 22: `[Mid]` Hai thông số `MAX_ATTEMPTS = 4` và `15s` TTFT floor cho `proxyllm` trong `worker/src/stream.ts` giải quyết sự cố gì ở Cycle-2 Stress Test?
* **Bối cảnh Cycle-2 (`S1` & `S3`):** Khi Groq chạm giới hạn burst và `gemini` gặp upstream `503` (mở mạch `OPEN`), chuỗi failover phải đi qua cả Tier-0 lẫn các provider đầu Tier-1 (lúc đó `custom-openai` trả `402` trước khi sửa thứ tự) mới tới được `proxyllm` (`claude-sonnet-5-5`).
* **2 điểm nghẽn phát hiện:**
  1. `MAX_ATTEMPTS = 3` dừng failover quá sớm trước khi chạm tới `proxyllm` khỏe mạnh $\to$ trả `502` oan (`10/112` lỗi ở `S1`, `23/126` ở `S3`). Tăng **`MAX_ATTEMPTS = 4`** (1 attempt đầu + tối đa 3 failover) giúp chuỗi đi xuyên tới `proxyllm`.
  2. `proxyllm` mất `6–7s` TTFT dưới tải đồng thời, dễ bị `TTFT_TIMEOUT_MS = 8000` cắt ngang $\to$ cấp cho `proxyllm` **per-attempt TTFT floor `15s`** tương tự `modal-vllm`.
* **Kết quả đo được:** Lỗi `502`/`504` trên toàn bộ 7 kịch bản `S1–S7` (`1,572` requests) giảm về **`0` (`192/192` `200 OK` ở `S1`, `168/168` `200 OK` ở `S3`)**.

### Câu 23: `[Senior]` Giải thích các **Capability Guards** (`requiresStructuredOrTools`, `groqModelSupportsStrictJsonSchema`, `isStrictJsonSchemaCompatible`) khi định tuyến và sanitize payload gửi upstream?
* **Vấn đề 1 — `workers-ai` & `cf-byo-lora` thiếu độ tin cậy cho strict `json_schema` / tool-calling:**
  * Hàm `invokeWorkersAi` (`worker/src/providers.ts:685-690`) **có** chuyển tiếp `response_format` khi có mặt và chỉ bỏ qua `tools`/`tool_choice`. Tuy nhiên các model `@cf/*` / LoRA binding trên Workers AI không đảm bảo tuân thủ strict `json_schema` và tool-calling trên các tuyến tổng quát.
  * Nếu `router.ts` chỉ kiểm tra `requiresTools`, `auto:fastest` vẫn đẩy các request `json_extract` có `response_format` vào `cf-byo-lora` hoặc `workers-ai` (từng làm `full_eval=true` rơi xuống `schema_pass_rate=0.875`).
  * *Vá lỗi (`isProviderEligible`, `worker/src/router.ts:731-747`):* Dùng cờ tổng hợp **`requiresStructuredOrTools`**: **loại hoàn toàn `workers-ai`** khi `requiresStructuredOrTools` bật (trên tuyến `auto:*` hoặc `forCanary`), và **loại `cf-byo-lora`** nếu có `tools` (`requiresTools`) HOẶC có `requiresStructuredOrTools` trên tuyến khác `auto:distilled`.
* **Vấn đề 2 — Groq Strict JSON Schema (`worker/src/providers.ts`):**
  * Chỉ nhóm `openai/gpt-oss-*` và `moonshotai/kimi-k2*` trên Groq hỗ trợ `strict: true`; model `qwen/qwen3.8-27b` (`auto:smart`) từ chối với `400 invalid_request` (từng gây `14` lỗi `400` ở `S1`).
  * Ngoài ra, các câu abstention có optional nullable property (`type: ["string", "null"]`) không nằm trong `required` cũng bị Groq `strict: true` từ chối (`eval/dev.jsonl` rows `55..60`).
  * *Vá lỗi:* `groqModelSupportsStrictJsonSchema` + `isStrictJsonSchemaCompatible` (có guard đệ quy `> 32`) tự động hạ `strict: false` trước khi gửi Groq, trong khi `worker/src/schema-check.ts` ở Edge chịu trách nhiệm hậu kiểm JSON Schema đầy đủ trước khi trả/lưu cache.

### Câu 24: `[Mid]` Router bảo vệ hạn mức `8,000 TPM` của Groq, quyền riêng tư dữ liệu (`strict`) và bản quyền thương mại (`commercial-safe`) như thế nào?
1. **Groq `8,000 TPM` Context Guard:** Ước lượng `est_tokens = ceil(char_len / 3.2)` (hệ số an toàn cho văn bản tiếng Việt vốn tốn nhiều subword token hơn tiếng Anh). Nếu `est_tokens > 6000`, Router loại Groq khỏi danh sách ứng viên để tránh 1–2 request dài đốt sạch `8,000 TPM` phút đó, tự động chuyển sang Gemini hoặc Mistral.
2. **Privacy Lock (`X-Data-Privacy: strict` hoặc `tenant.privacy_mode == 'strict'`):** Loại bỏ **Google Gemini free tier** (vì điều khoản Google AI Studio free có thể dùng dữ liệu cải thiện mô hình), đồng thời tắt hoàn toàn việc ghi vào L0/L1 `exact_cache`, Vectorize `gw-semantic-cache` và `flywheel_samples`.
3. **Commercial-Safe Lock (`X-Commercial-Safe: true` hoặc `tenant.plan == 'pro'`):** Loại bỏ **`nvidia-nim`** vì gói Developer free (`~40 RPM`) của NVIDIA chỉ cấp cho mục đích thử nghiệm phi thương mại (`LESSONS.md`).

### Câu 25: `[Senior]` Tier-2 `paid-overflow` được cô lập ra sao để tenant `free` không bao giờ chạm tới dù qua `auto:*`, `/v1/models` hay `model_shadow` experiment?
* **Cơ chế khóa đa điểm (`chat.ts`, `router.ts`, `experiments.ts`):**
  1. `OVERFLOW_TIER_PROVIDERS` gán `tier = 2` cho `paid-overflow`, luôn xếp sau toàn bộ Tier-0 và Tier-1.
  2. Trong `isProviderEligible`, `paid-overflow` bị chặn tuyệt đối nếu `tenant.plan` không phải `'pro'` hoặc `'internal'` — áp dụng đồng nhất cho `selectCandidates`, `GET /v1/models` và tuyến `explicit`.
  3. **Bẫy đã vá trong M10 Review:** Ban đầu tenant `free` vẫn có thể vô tình kích hoạt `paid-overflow` gián tiếp thông qua một `experiments` loại `model_shadow` trỏ tới `paid-overflow`. Hiện `chat.ts` và `experiments.ts` đều bắt buộc kiểm tra `tenantPlan === 'pro' || tenantPlan === 'internal'` trước khi cho phép shadow experiment chạm `paid-overflow`.
  4. Đồng thời hỗ trợ `PAID_OVERFLOW_DAILY_CAP` (tính trong `scoreProvider`) và hạch toán chi phí để chặn chi phí vượt ngân sách.

### Câu 26: `[Staff]` Giải thích kết quả đo thực tế trên Production giữa `--route auto:fastest` và `--route auto:quota` khi chạy `gw-cli eval --stream`: tại sao `auto:quota` đạt chất lượng `100%` nhưng trượt ngưỡng TTFT CI?
* **Số liệu đo trực tiếp trên Production (`7aac12be`, `eval/dev.jsonl`, `--limit 10 --stream`):**
  * `--route auto:fastest`: `groq: 10/10`, `schema_pass_rate=1.0`, `field_f1=0.8808`, `tool_accuracy=1.0`, `abstention_accuracy=1.0`, `p50_ttft_ms=443.0`, **`p95_ttft_ms=455.0 ms` (`passed=true`)**.
  * `--route auto:quota`: `gemini: 9`, `groq: 1`, `schema_pass_rate=1.0`, `field_f1=0.9165`, `tool_accuracy=1.0`, `abstention_accuracy=1.0`, `p50_ttft_ms=1217.0`, **`p95_ttft_ms=6377.0 ms > 3000.0 ms` (`passed=false`)**.
* **Nguyên nhân cốt lõi:** `auto:quota` sắp xếp theo tỷ lệ sử dụng quota ngày (`daily_requests / soft_daily_cap`) chứ không ưu tiên `ewma_ttft_ms`. Do đó phần lớn traffic đổ về `gemini-3.5-flash-lite`, model này chạy **internal thinking preamble** tới ~`6s` trên các prompt phức tạp trước khi phát token SSE đầu tiên (`p95 = 6377 ms`).
* **Quyết định vận hành:** Gate 2 của `.github/workflows/deploy.yml` giữ `--route auto:fastest --stream` (khớp `DEFAULT_ROUTE_MODE`) để giám sát hồi quy TTFT của đường chính xác thực, trong khi `auto:quota` dùng cho batch flywheel nền không nhạy TTFT.

### Câu 27: `[Staff]` Tại sao `auto:distilled` cross-POP từng bị rơi về Teacher dù Modal L4 đã warm, và thiết kế `provider_health.warm_until` (migration `0006`) + scoping `MODAL_HEALTH_PREWARM` giải quyết triệt để như thế nào?
* **Vấn đề 1 — Per-isolate `modalWarmCache` không chia sẻ qua các Cloudflare PoP:** Khi Smart Placement hoặc bất kỳ PoP nào (`SIN`/`HKG`) khởi tạo isolate mới, bộ nhớ module `modalWarmCache` (`TTL = 90s`) bị trống. Các request `auto:distilled` `tool_call` đi vào isolate mới tưởng Modal đang lạnh nên đẩy ngược về `groq` (`195–228 ms`) dù container Modal L4 vừa được isolate khác gọi ấm cách đó 10 giây!
* **Giải pháp `0006_m8_modal_warm_until.sql` (`STATUS.md`, `LESSONS.md` M8 & Cycle-5):**
  * Bổ sung cột `warm_until` vào bảng D1 `provider_health`. Khi `modal-vllm` phục vụ thành công hoặc probe `/health` ok trên tuyến `auto:distilled` hoặc `explicit`, Worker cập nhật `warm_until` trong D1 (Cycle-5 khóa chặt chỉ refresh `warm_until` ở 2 tuyến này).
  * Trong `isModalWarm`, isolate check RAM cache `modalWarmCache` trước, nếu miss mới đọc `provider_health.warm_until > nowSec` từ D1 $\to$ **đạt `2/2` cross-POP `auto:distilled` `tool_call` hits trực tiếp vào `modal-vllm` (`1236/1974 ms`)**.
* **Vấn đề 2 — Prewarm tràn lan đốt Modal GPU:** Trong stress test M10 đầu tiên, `auto:quota` và `auto:decision` (`structured_extract`) vô tình kích hoạt prewarm Modal (`164` calls không mong muốn). Hiện `MODAL_HEALTH_PREWARM` được khóa chặt **chỉ chạy trên `auto:distilled`** (`5,000 ms` probe non-blocking trong `ctx.waitUntil`).

### Câu 28: `[Mid]` Upstream trả HTTP `200 OK` nhưng bên trong JSON hoặc giữa luồng SSE lại chứa lỗi — Gateway xử lý thế nào để tránh cache hóa câu trả lời hỏng?
* **Non-streaming JSON:** Ngay cả khi HTTP status là `200`, adapter kiểm tra payload trả về có trường `error` hay thiếu `choices`/`answers` hợp lệ không (HTTP `200` error payload guard bổ sung ở M2 Audit). Nếu phát hiện `{ "error": ... }`, đánh dấu thất bại (`record.ok = false`), ghi `provider_health` và failover hoặc trả lỗi — **tuyệt đối không lưu L0/L1/L2**.
* **Streaming SSE:** Nếu giữa chừng sau khi đã gửi headers `200 text/event-stream` về client mà upstream phát `event: error` (hoặc frame có `"error"` hoặc đứt luồng trước `[DONE]`), hàm `finalize(!ok)` trong `createSseResponseStream` ghi nhận `failedAttempts` lên `provider_health`, đồng thời ngăn chặn bước ghi `exact_cache` / `VEC.upsert` / `flywheel_samples` hợp lệ. `gw-local` cũng áp dụng quy tắc phát hiện `event: error` tương tự.

---

## Phần 3: Caching Đa tầng (L0/L1/L2), Singleflight Coalescing & Prefix Caching (Câu 29 – 42)

> Ôn lại kiến thức nền: [05 — Routing, Cache & Failover](../../../../edge-llm-gateway/docs/05-ROUTING-CACHE-AND-FAILOVER.md) · [ADR-002](../../../../edge-llm-gateway/docs/adr/ADR-002-d1-exact-cache-and-optional-upstash.md)

### Câu 29: `[Junior]` Tại sao `edge-llm-gateway` thiết kế Cache 3 tầng (L0 Isolate RAM $\to$ L1 Exact Cache $\to$ L2 Semantic Cache) thay vì chỉ dùng một tầng duy nhất?
Mỗi tầng giải quyết một bài toán tốc độ, chi phí và tỷ lệ trùng khớp khác nhau:
1. **L0 Isolate RAM (`WeakMap<D1Database>`):** Trả kết quả ngay từ bộ nhớ V8 trong isolate hiện tại (`0` RTT mạng tới D1, `0 ms` TTFT đo được trên hot hit), nhưng chỉ sống trong vòng đời isolate (`60s` TTL / `4 MiB`).
2. **L1 Exact Cache (D1 `exact_cache` / Upstash Redis):** Lưu trữ bền vững dùng chung giữa mọi isolate/PoP cho các truy vấn giống hệt nhau về cấu trúc Canonical SHA-256 (`0` Neuron, `0` token, `< 50 ms`).
3. **L2 Semantic Cache (Vectorize + `@cf/qwen/qwen3-embedding-0.6b`):** Bắt được các câu hỏi tiếng Việt/tiếng Anh **khác câu chữ nhưng đồng nghĩa** (paraphrase) — điều mà L1 hash chính xác hoàn toàn bó tay.

### Câu 30: `[Mid]` Theo `ADR-002`, tại sao chọn Cloudflare D1 `exact_cache` (và tùy chọn Upstash Redis) làm L1 Cache thay vì `caches.default` hay Cloudflare Workers KV?
* **Loại `caches.default` (Cache API):** Hoạt động ngầm như **silent no-op** (luôn trả `MISS`) trên tên miền `*.workers.dev` khi chưa gắn Custom Domain riêng, đồng thời khó xử lý `POST` JSON body và invalidation chọn lọc theo `tenant_id`.
* **Loại Cloudflare Workers KV Free:** Dù cho `100,000 reads/ngày`, gói Free chỉ cấp vỏn vẹn **`1,000 writes/ngày`** — cạn sạch chỉ sau vài chục phút chạy eval hoặc traffic thực tế.
* **Chọn D1 Free (`exact_cache`):** Cấp **`5,000,000 reads/ngày`** và **`100,000 writes/ngày`** (`500 MB/DB`), hoạt động ổn định 100% trên mọi môi trường (`local`, `*.workers.dev`, `custom domain`), hỗ trợ SQL xóa chính xác theo `tenant_id` / `prompt_ref`, và có thể tăng tốc bằng Upstash Redis (`500,000 commands/tháng`) khi cấu hình `UPSTASH_REDIS_REST_URL`.

### Câu 31: `[Mid]` Những điều kiện bắt buộc nào trong `evaluateCacheability` quyết định một request được phép đọc/ghi Cache L1/L2?
Request chỉ đi qua L1/L2 Cache khi thỏa mãn **đồng thời tất cả**:
1. **Tính xác định cao:** `temperature === 0` (hoặc `<= 0.05`) và `n === 1`.
2. **Không có cờ bypass (cả 3 cơ chế):**
   * Header `X-GW-Cache !== "bypass"`
   * Trường `body.cache !== "bypass"`
   * Header `Cache-Control` không chứa token directive `"no-store"` (parse tách theo dấu `,`, trim khoảng trắng, không phân biệt hoa/thường).
   *(Cả 3 cơ chế này bypass cả đọc L0/L1/L2 lẫn ghi L0/L1/L2).*
3. **Không ở chế độ bảo mật nghiêm ngặt:** `X-Data-Privacy !== "strict"` và `tenant.privacy_mode !== "strict"`.
4. **Không có tham số mở rộng ngoài chuẩn:** Các tham số extra không thuộc canonical schema sẽ kích hoạt bypass để tránh trả sai hành vi.
*Lưu ý M8 Optimization:* `evaluateCacheability` được đẩy lên chạy **trước** bước chuẩn hóa canonical JSON và schema hashing để tiết kiệm CPU cho các request không cache được.

### Câu 32: `[Senior]` Kiến trúc L0 In-Isolate RAM Cache (`worker/src/cache.ts`) hoạt động thế nào, và cơ chế `purgeEpoch` giải quyết vấn đề race condition gì?
* **Cấu trúc L0 (`WeakMap<D1Database, L0CacheStore>`):**
  * LRU có giới hạn cứng: tối đa **`256` entries**, tổng dung lượng **`4 MiB`**, **`60s` TTL** (nâng cấp 4x ở Cycle-3 từ bản `64` entries / `1.5 MiB` / `30s` ở M9).
  * Mỗi entry lưu sẵn **`jsonBytes`** và **`sseBytes`** (`Uint8Array`) cùng `outputPreview` tính lười (lazy), nhờ đó khi hit L0 không cần gọi `JSON.parse()` hay `TextEncoder.encode()` lặp lại — giúp `hit_ttft_p50` giảm `-49.3%` và giữ CPU `p50=5 ms`.
* **Vai trò của `purgeEpoch` (`purgeEpochByDb`):**
  * *Tình huống lỗi:* Request A (đọc upstream) đang bay trước khi Admin bấm `POST /admin/cache/purge`. Admin purge xong L0/L1/Vectorize. 200ms sau Request A hoàn thành và ghi ngược dữ liệu cũ (stale) vào L0/L1!
  * *Cách vá:* Mỗi lần purge tăng biến đếm `purgeEpoch` của `D1Database` đó. Khi `setL0Cache` / `prepareExactCacheWrite` chuẩn bị ghi, hệ thống đối chiếu `epoch` lúc bắt đầu request với `getPurgeEpoch(db)` hiện tại — nếu khác nhau thì **hủy ghi** để ngăn stale cache hồi sinh.

### Câu 33: `[Senior]` Phân tích cơ chế **Singleflight Request Coalescing** (`acquireSingleflightSlot`) — tại sao leader phải ghi L0 & `settle` đồng bộ **trước** khi đẩy ghi D1/Upstash vào `ctx.waitUntil`?
* **Vấn đề Cold Stampede:** Khi 64 request giống hệt nhau ập vào cùng lúc một isolate khi cache đang trống (MISS), tất cả 64 request đều lao ra gọi LLM upstream, gây bão `429` và lãng phí quota.
* **Cơ chế `acquireSingleflightSlot` (Cycle-3 / Cycle-5):**
  * Khóa theo `(tenant_id, cache_key)`, tối đa **`128` slots** trong isolate, timeout **`16s`** (đủ bao phủ `15s` TTFT floor của `proxyllm` / `modal-vllm`).
  * Request đầu tiên giữ slot **leader**; các request đến sau chờ promise của leader và nhận kết quả tức thì với header `X-GW-Coalesced: true`.
  * *Đo thực tế trên Staging `S8`:* Giảm **~70% cold stampede** (`46/64` chat coalesced và `45/64` decision coalesced ở `37.75 RPS`).
* **Tại sao phải `prepareExactCacheWrite` + `setL0Cache` + `settle` ĐỒNG BỘ trước D1/Upstash?**
  * Nếu leader đợi ghi xong D1/Upstash (`await` I/O mạng `20–40 ms`) mới đánh thức followers hoặc đặt ghi D1 trước `settle`, followers sẽ bị kẹt theo latency I/O và có nguy cơ lỗi ghi D1 làm treo toàn bộ 46 followers! Leader tạo bytes chuẩn (`prepareExactCacheWrite`), nạp ngay vào RAM L0 (`setL0Cache`), và gọi `sfLease.settle(...)` **ngay lập tức**, còn việc ghi bền vững xuống D1/Upstash được đẩy vào `ctx.waitUntil` (và mở khóa slot trong `telemetryDone.finally` cho streaming leader để tránh TDZ/stream-abort hang).

### Câu 34: `[Senior]` Tại sao L2 Semantic Cache dùng `@cf/qwen/qwen3-embedding-0.6b` (`1024d`) và tuyệt đối không được fallback sang `@cf/baai/bge-m3` khi `qwen3-embedding` lỗi?
* **Ưu thế của `@cf/qwen/qwen3-embedding-0.6b` (12/2026):**
  * Xuất vector **`1024` chiều**, hỗ trợ ngữ cảnh **`32k`** tokens, đa ngôn ngữ tiếng Việt/Anh vượt trội `bge-m3`.
  * Chi phí trên Cloudflare Workers AI chỉ **`~1,075 Neurons / 1M tokens`**, tương đương **`~9.3M` tokens/ngày miễn phí** trong hạn mức `10,000 Neurons/ngày`.
* **Lý do cấm fallback sang `@cf/baai/bge-m3` trong Semantic Cache (Cycle-5 Fix):**
  * Dù cả hai model đều có kích thước `1024` chiều, **hệ tọa độ ngữ nghĩa (vector space) của `qwen3-embedding-0.6b` và `bge-m3` hoàn toàn khác nhau**.
  * Nếu một lần `qwen3-embedding` lỗi mà fallback sang `bge-m3` rồi query/upsert vào chung index `gw-semantic-cache`, điểm cosine sẽ lệch pha hoàn toàn hoặc gây false-positive/nhiễm độc vector! Do đó Cycle-5 đã gỡ bỏ fallback `bge-m3` ở tầng L2 Semantic Cache (chỉ giữ tùy chọn fallback ở `/v1/embeddings` nếu cấu hình).

### Câu 35: `[Senior]` Trình bày toàn bộ các hàng rào chống **Cache Poisoning** và **Cross-Tenant/Experiment Leak** ở L1 và L2?
1. **Cô lập 5 metadata index bắt buộc trên Vectorize (`gw-semantic-cache`):**
   `tenant_id`, `model_group`, `prompt_ref`, `schema_hash`, `experiment_variant` (đều được đánh string metadata index trước khi query `topK: 5`). Hai tenant, hai JSON Schema, hai prompt version, hoặc hai nhánh A/B/Canary **tuyệt đối không dùng chung hit L2**.
2. **Cô lập Commercial Mode (`:commercial`):** Khi `X-Commercial-Safe: true` hoặc `tenant.plan == 'pro'`, cache key tách biệt bằng marker `:commercial` để ngăn câu trả lời từ `nvidia-nim` phi thương mại lọt sang tenant thương mại.
3. **Hậu kiểm chất lượng trước khi lưu:** Chỉ ghi L1/L2 khi upstream thành công và `schema_valid === 1` (`JSON.parse()` + kiểm tra `required` fields của `schema-check.ts`). Mọi lỗi hoặc `400`/`502`/stream cut bị chặn lưu.
4. **Giới hạn tích lũy stream `32 KB`:** Khi `stream: true` kèm `json_schema`, Worker chỉ buffer tối đa `32 KB` để validate — vượt `32 KB` sẽ bỏ qua bước ghi cache nhằm bảo vệ giới hạn `128 MB` RAM và `10 ms` CPU.
5. **Từ chối cache nội dung bị chặn:** Không lưu vào `exact_cache` khi response có `answers` rỗng hoặc bị guardrail `"block"` từ chối.

### Câu 36: `[Mid]` Vì sao L2 Semantic Cache đặt ngưỡng `SEMANTIC_CACHE_THRESHOLD = 0.91` cho chat thường nhưng tự siết lên `0.95` khi có `schemaHash`, và giới hạn chỉ chạy cho single-turn (`>= 16` chars, không `tools`)?
* **Ngưỡng động (`worker/src/semantic-cache.ts`):**
  * Với hội thoại hỏi-đáp tự nhiên (không có `json_schema`), ngưỡng **`0.91`** cho phép bắt các câu paraphrase tiếng Việt gần nghĩa (đã kiểm chứng live tại M8/M9 đạt `HIT-L2` thực tế, thay vì bỏ sót quá nhiều ở ngưỡng cứng `0.96`).
  * Khi request yêu cầu **`schemaHash`** (structured JSON extraction), sai lệch nhỏ trong câu hỏi (ví dụ khác mã số, ngày tháng, điều kiện phủ định) có thể làm sai hoàn toàn JSON trả về $\to$ Worker tự động nâng sàn tối thiểu lên **`0.95`**.
* **Giới hạn phạm vi:**
  * **Single-turn only** (đúng `1` `user` message + tối đa `1` `system` message, không có `tools` stateful): hội thoại nhiều lượt phụ thuộc lịch sử trước đó nên chỉ embed lượt cuối sẽ trả nhầm ngữ cảnh.
  * **Độ dài tối thiểu `>= 16` ký tự:** Các câu quá ngắn (`"xin chào"`, `"ok"`, `"tóm tắt"`) dễ trùng vector giả.
  * **Giới hạn độ trễ & LRU:** Lookup L2 có timeout trần **`900 ms`** kèm **`32`-entry embedding LRU** in-isolate để bảo vệ tail latency.

### Câu 37: `[Senior]` Hai kỹ thuật tiết kiệm chi phí Workers AI và mở rộng L1 Cache cho `/v1/decisions` ở M8–M10 là gì?
1. **Tái sử dụng `queryVector` khi L2 MISS (`-50%` lệnh `AI.run`):** Ở bước tìm kiếm L2, Worker đã gọi `@cf/qwen/qwen3-embedding-0.6b` để tạo `queryVector`. Nếu MISS và upstream trả về câu trả lời hợp lệ (`schema_valid !== 0`), Worker tái sử dụng ngay `queryVector` đó để `VEC.upsert(...)` trong `ctx.waitUntil` thay vì gọi lại `AI.run` lần thứ hai — cắt ngay một nửa số Neurons tiêu thụ.
2. **Mở rộng `storeExactCache` cho payload `answers` của `/v1/decisions` (M10):** Ban đầu `storeExactCache` trong `worker/src/cache.ts` kiểm tra cứng `Array.isArray(parsedResponse.choices)`, làm toàn bộ kết quả của `POST /v1/decisions` (trả về `{ answers: ... }`) bị âm thầm bỏ qua không ghi vào L1! Khi nới điều kiện chấp nhận `isPlainObject(parsedResponse.answers)` (và từ chối nếu blocked/rỗng), `/v1/decisions` giảm từ `347 ms` MISS xuống `HIT-L1` tức thì.

### Câu 38: `[Mid]` Hiện tượng **Vectorize Async Indexing Lag** ảnh hưởng thế nào khi test L2 Semantic Cache trên Cloudflare Staging/Production?
* **Hiện tượng thực tế (`LESSONS.md` M2/M4/M5):** Cloudflare Vectorize cập nhật chỉ mục theo cơ chế bất đồng bộ (**eventual consistency**). Sau khi `VEC.upsert()` thành công (`gw-cli cache purge --vectorize` xác nhận có vector được lưu), chỉ mục thường mất **1–2 phút** mới phản ánh vào kết quả query `VEC.query()`.
* **Tác động & Lưu ý kiểm thử:** Nếu test tự động bắn câu hỏi gốc (seed `MISS`) rồi `5s` hoặc `75s` sau bắn ngay câu paraphrase để đòi `HIT-L2`, kết quả vẫn có thể là `MISS`. Khi kiểm thử L2 live trên Staging/Production, cần đợi tối thiểu `>= 120s` (hoặc ghi log cosine score) và phân biệt rõ nguyên nhân do async indexing lag hay do ngưỡng cosine `0.91`/`0.96`.

### Câu 39: `[Senior]` Khi client yêu cầu `stream: true` mà gặp `HIT-L1` hoặc `HIT-L2`, Gateway phản hồi như thế nào để SDK không bị lỗi parse?
* Một số client gọi bằng OpenAI SDK hoặc Anthropic/Responses SDK với `stream: true` kỳ vọng nhận `Content-Type: text/event-stream` thay vì `application/json` thông thường.
* Khi HIT L0/L1/L2 với `stream: true`:
  * Gateway trả ngay status `200`, header `Content-Type: text/event-stream`, `X-GW-Cache-Status: HIT-L1` (hoặc `HIT-L2`).
  * `L0CacheEntry.sseBytes` (`worker/src/cache.ts`) lưu sẵn stream OpenAI SSE bytes (1–2 chunk `data: {...}\n\n` chứa nội dung/delta — chú ý bảo toàn `index` trong `delta.tool_calls` nếu có tool call — kết thúc bằng `data: [DONE]\n\n`); khi hit cache trên `/v1/messages` hoặc `/v1/responses` với `stream: true`, Gateway chuyển đổi luồng đó on-the-fly qua `convertOpenAiSseToAnthropicStream` (`worker/src/anthropic.ts`) hoặc `convertOpenAiSseToResponsesStream` (`worker/src/responses.ts`).
  * Toàn bộ quá trình tốn `0` token upstream và latency ~`0–40 ms`.

### Câu 40: `[Mid]` **Groq Prompt Prefix Caching** có lợi ích gì trước trần `8,000 TPM` và phải thiết kế Prompt Template trong `Prompt Registry` như thế nào?
* **Đặc điểm Groq cuối 2026 (`ADR-006`, `LESSONS.md`):** Groq áp đặt trần rất chặt **`8,000 TPM`** trên gói miễn phí cho các model như `qwen/qwen3.8-27b` và `openai/gpt-oss-20b/120b`, nhưng áp dụng chính sách **miễn tính token nằm trong cached prompt prefix** vào hạn mức `TPM/TPD`.
* **Quy tắc thiết kế Prompt (`docs/05` & `RB-01`):**
  * Luôn đặt phần **system prompt, hướng dẫn JSON Schema, và few-shot examples bất biến ở đầu** danh sách `messages`.
  * **Tuyệt đối không** chèn timestamp động, `request_id`, hay user metadata thay đổi liên tục lên đầu system prompt (vì chỉ sai 1 byte đầu là mất toàn bộ prefix cache hit và đốt thẳng vào `8,000 TPM`). Đưa biến động (input người dùng, context động) xuống cuối cùng.

### Câu 41: `[Staff]` Hai lỗi tinh vi về cache hygiene được sửa ở M10–M11 (`semantic-cache.ts` whitespace normalization và `cache.ts` `answers` / `"block"` gating) là gì?
1. **Collapsed Whitespace Normalization (`worker/src/semantic-cache.ts`, M11):** Các client khác nhau hoặc copy-paste từ PDF/web thường chèn thừa khoảng trắng, tab, newline (`"Tóm   tắt\n  hợp đồng"` vs `"Tóm tắt hợp đồng"`). Nếu không gộp khoảng trắng (collapse whitespace) trước khi embed L2 và kiểm tra độ dài tối thiểu (`>= 16` chars), hai chuỗi có thể lệch embedding hoặc lọt qua ngưỡng độ dài với toàn dấu cách!
2. **Non-`choices` `answers` & Guardrail `"block"` Gating (`worker/src/cache.ts` & `decisions.ts`, M10):**
   * Khi thêm `/v1/decisions`, nhánh `storeExactCache` chặn `answers` khiến L1 không hoạt động cho Decisions; nhưng khi mở `answers`, review phát hiện nếu pre-decision cache đọc trước khi kiểm tra `DECISION_GUARDRAIL_MODE="block"` hoặc `storeExactCache` lưu nhầm câu bị block thì một câu jailbreak lặp lại có thể lách qua hoặc gây cache poisoning!
   * Giải pháp: Khóa đọc pre-decision cache dưới mode `"block"` khi chưa qua kiểm tra guardrail và cấm `storeExactCache` ghi các `answers` rỗng hoặc có cờ bị chặn.

### Câu 42: `[Staff]` Tại sao `edge-llm-gateway` **không bypass cache** khi chạy `A/B Test` hay `Canary` mà lại đưa `experiment_variant` vào Canonical Key và Vectorize metadata? Đánh giá trade-off?
* **Thiết kế (`docs/05-ROUTING-CACHE-AND-FAILOVER.md`):** Thay vì tắt cache hoàn toàn trong lúc chạy `prompt_ab` hoặc `model_canary`, gateway đưa `experiment_variant` (`<exp_id>:<variant>` hoặc `"none"`) vào cả **11 trường Canonical Key của L1** lẫn **metadata filter của Vectorize L2**.
* **Lợi ích:**
  * Không làm tăng vọt chi phí/quota upstream và độ trễ của người dùng khi bật thí nghiệm A/B trên Production.
  * Giữ sạch tuyệt đối dữ liệu giữa nhánh `control` (`v1`) và `treatment` (`v2`) — hai nhánh không bao giờ mượn cache của nhau.
* **Trade-off thống kê cần lưu ý:** Khi đo TTFT hoặc tỷ lệ cache hit của thí nghiệm, nhánh `control` chạy lâu hơn có tỷ lệ cache ấm cao hơn nhánh `treatment` mới tạo. Vì vậy, khi chạy benchmark đánh giá chất lượng/TTFT thuần của model mới (`gw-cli eval`), bắt buộc gửi `X-GW-Cache: bypass` + `Cache-Control: no-store`.

---

## Phần 4: Auth 1-RTT, Atomic Rate Limiting, Zero-Copy SSE & Edge CPU Optimization (Câu 43 – 56)

> Ôn lại kiến thức nền: [ADR-003](../../../../edge-llm-gateway/docs/adr/ADR-003-atomic-d1-rate-limiting.md) · [02 — System Architecture](../../../../edge-llm-gateway/docs/02-ARCHITECTURE.md) · [STATUS.md](../../../../edge-llm-gateway/STATUS.md)

### Câu 43: `[Junior]` Virtual API Key (`gw_live_<32_chars>`) được lưu trữ và xác thực an toàn như thế nào, và nguyên tắc Fail-Closed nghĩa là gì?
* **Lưu trữ không giữ key thô:** Khi tạo key, server trả `gw_live_<32_chars>` đúng một lần cho người dùng, còn D1 chỉ lưu **`HMAC-SHA256(KEY_PEPPER, raw_key)`** cùng `key_prefix` (`12` ký tự đầu như `gw_live_a1b2`). Nếu lộ bảng `api_keys` trong D1, kẻ tấn công cũng không suy ngược ra key gốc nếu không có `KEY_PEPPER`.
* **So sánh hằng thời gian (Constant-time comparison):** Cả `ADMIN_TOKEN`, `INTERNAL_TOKEN` và key hash đều so sánh trên digest SHA-256 ở thời gian hằng số để chống timing side-channel.
* **Nguyên tắc Fail-Closed:**
  * Nếu `ADMIN_TOKEN` hoặc `KEY_PEPPER` bị rỗng/chưa cấu hình, toàn bộ route `/admin/*` và `/v1/*` trả **`503 service_misconfigured`** thay vì bỏ qua xác thực.
  * Kiểm tra xác thực `401` chạy **trước** `404`/`405` (kể cả trên `/mcp/`, `/sse/`) để kẻ lạ không dò được cấu trúc endpoint.

### Câu 44: `[Mid]` Theo `ADR-003`, tại sao `edge-llm-gateway` tuyệt đối không dùng Cloudflare Rate Limiting Binding mà dùng SQLite atomic counter trên D1?
* **Bằng chứng thực nghiệm (`vision-assistant/LESSONS.md`, 2026-12-01):** Khi bắn `12` request song song vào endpoint giới hạn `6/phút` và `300` request song song vào endpoint giới hạn `120/phút`, **toàn bộ request đều lọt qua Cloudflare Rate Limiting binding mà không nhận `429`**!
* **Nguyên nhân:** Binding của Cloudflare đồng bộ bộ đếm phân tán theo cơ chế **eventual consistency**, không khóa chặt được burst đồng thời diễn ra trong cùng vài mili-giây.
* **Giải pháp:** Dùng SQLite trên D1 (mạnh về tính nhất quán giao dịch đơn vùng):
  `INSERT INTO rate_limit_windows ... ON CONFLICT DO UPDATE SET count = count + 1 RETURNING count`
  Và bắt buộc kiểm chứng mọi thay đổi bằng **`gw-cli burst-test`** bắn 12–25 request song song (trên Staging M11, `12` concurrent requests @ `rpd_limit=3` cho chính xác `3x 200` + `9x 429`).

### Câu 45: `[Senior]` Phân tích kiến trúc **1-RTT D1 Auth + Atomic Rate Limit** (`verifyVirtualKeyAndConsumeRateLimit` trong `worker/src/auth.ts`, M11)?
* **Trước M11 (2–3 RTT nối tiếp):** Mọi request data-plane phải tốn 1 RTT D1 để đọc `api_keys`/`tenants`/`rate_limit_windows`, rồi thêm 1 RTT batch để tăng `rpm`/`rpd` (Cycle-4 đã gộp `rpm`+`rpd` thành 1 RTT nhưng vẫn sau bước `SELECT` auth).
* **Đột phá M11 (`verifyVirtualKeyAndConsumeRateLimit`):** Gộp toàn bộ vào **1 `env.DB.batch([...])` gồm đúng 4 SQL statements**:
  1. `SELECT` chi tiết `api_keys` (`is_active`, `expires_at`, `scopes`, `allowed_routes`, `rpm_limit`, `rpd_limit`, `tpm_limit`) + `tenants` (`plan`, `privacy_mode`, `daily_budget_usd`, `is_active`) + 4 scalar subqueries đọc `current_rpm`, `current_rpd`, `current_tpm`, `window_micro_usd` (`cost`).
  2. Statement atomic tăng `rpm` có điều kiện.
  3. Statement atomic tăng `rpd` có điều kiện.
  4. Statement đọc lại `rpd` sau tăng để trả snapshot chính xác.
* **Kết quả đo thực tế:** Tiết kiệm trọn vẹn `1` D1 RTT (~`20–70 ms` wall time) trên mọi request hợp lệ ở cả 7 endpoint data-plane (`GET /v1/models` cùng 6 POST endpoints: `/v1/chat/completions`, `/v1/messages`, `/v1/responses`, `/v1/decisions`, `/v1/live/token`, `/v1/embeddings`). Riêng `POST /mcp` và các request mang header `X-GW-Prompt` đi theo nhánh 2 bước: auth đọc trước qua `verifyVirtualKeyWithRateLimit` rồi mới tiêu thụ rate limit trong từng handler (`worker/src/index.ts:141-143, 520-585`).

### Câu 46: `[Senior]` Trong cùng 1 giao dịch `env.DB.batch([...])` của `verifyVirtualKeyAndConsumeRateLimit`, làm sao đảm bảo `429` do hết `RPD` không làm rò `RPM`, và `429` do hết `RPM` không đốt nhầm `RPD`?
* Đây là bài toán khóa chéo 2 bộ đếm trong **1 batch không được viết `if/else` bằng TypeScript ở giữa**:
  1. **Gác cổng `RPM` bằng điều kiện `rpd < rpdLimit` và toàn bộ predicate hợp lệ:** Câu `INSERT ... SELECT ... WHERE ...` của `rpm` kiểm tra trực tiếp trong SQL: key active, chưa hết hạn, tenant active, đủ `scopes` (`instr`), hợp lệ `allowed_routes`, không bị `blockStrictPrivacyTenant`, `current_tpm + estTokens <= tpm_limit`, `window_micro_usd < daily_budget_usd * 1e6`, `current_rpm < rpm_limit`, **VÀ `current_rpd < rpd_limit`**! Nếu bất kỳ điều kiện nào sai (bao gồm hết RPD), câu `INSERT/UPSERT` `rpm` tác động `0` dòng (`changes() = 0`).
  2. **Gác cổng `RPD` bằng `WHERE changes() > 0`:** Câu `INSERT ... SELECT` của `rpd` ngay sau đó trong cùng batch mang điều kiện **`WHERE changes() > 0`** — tức là **CHỈ** tăng `rpd` khi statement `rpm` ngay phía trước thực sự vừa chèn/cập nhật thành công `1` dòng!
* **Bằng chứng thực nghiệm (`STATUS.md` & `LESSONS.md`):** Khi bắn `12` concurrent requests vào key có `rpd_limit=3, rpm_limit=10`, kết quả trả đúng `3x 200` + `9x 429` và bảng `rate_limit_windows` trong `gw-staging-db` ghi nhận chính xác **`rpm = 3, rpd = 3`** (`0` RPM bị rò khi RPD đã chạm trần).

### Câu 47: `[Senior]` Cơ chế `buildOneRttPrecheck` (`worker/src/index.ts`) và `hmacDigestCache` (`128`-entry LRU trong `worker/src/auth.ts`) được thiết kế ra sao để vừa nhanh vừa không hỏng bảo mật?
* **Vai trò `buildOneRttPrecheck` & phân tầng chặn trước khi đốt quota (`worker/src/index.ts`, `auth.ts`):**
  * Trước khi gọi `verifyVirtualKeyAndConsumeRateLimit`, `worker/src/index.ts` chạy đồng bộ `buildOneRttPrecheck` (ủy quyền cho các exported validators của từng endpoint). Nếu payload sai cú pháp (`400`) hoặc vượt `64 KB` `MAX_REQUEST_BYTES` (`413`), precheck trả `null` để `index.ts` lùi về nhánh chỉ-đọc `verifyVirtualKeyWithRateLimit` trước khi endpoint handler ném `400`/`413`.
  * Còn các lỗi quyền/ngân sách/hạn mức — sai `scopes`/`allowed_routes`/privacy (`403`), vượt `daily_budget_usd` (`402`), hoặc hết `RPM`/`RPD`/`TPM` (`429`) — được chặn ngay bằng các điều kiện `WHERE` trong SQL của `verifyVirtualKeyAndConsumeRateLimit` (`auth.ts:546-575`) nên câu `INSERT/UPDATE` không khớp dòng nào (`0` RPM/RPD bị đốt).
* **Thiết kế `hmacDigestCache` (`128`-entry LRU):**
  * Tính WebCrypto HMAC-SHA256 nhiều lần cho cùng 1 `rawKey` tiêu tốn CPU V8/C++ không cần thiết dưới tải `100–200 VUs`. Cache lưu map `${pepper}\0${rawKey} -> digest` (chỉ chấp nhận Bearer `<= 256` printable ASCII chars và đẩy eviction các digest không hợp lệ để chống cache-flooding DoS).
  * **Quy tắc vàng: TUYỆT ĐỐI không cache `api_keys.is_active` hay trạng thái auth trong RAM isolate!** Vì chỉ cache phép tính toán học `HMAC(pepper, rawKey)`, mọi request vẫn kiểm tra `k.is_active` trên D1 trong cùng 1-RTT batch — bảo đảm `DELETE /admin/keys/:id` có hiệu lực thu hồi **`401` ngay lập tức** trên toàn cầu (đã chứng minh live trong RB-05).

### Câu 48: `[Mid]` Cơ chế theo dõi ngân sách ngày `daily_budget_usd` (`HTTP 402 budget_exceeded`) hoạt động như thế nào, và tại sao không `SUM(cost)` trực tiếp trên bảng `request_logs`?
* **Lý do không query `request_logs` trên hot path:** Bảng `request_logs` phình to theo thời gian (hàng trăm nghìn dòng) và ghi bất đồng bộ trong `ctx.waitUntil` (có thể bị sample khi `DETAIL_LOG_SAMPLE_RATE < 1`). Chạy `SUM(cost)` trên hot path vừa chậm D1, vừa thiếu chính xác.
* **Cách cài đặt đúng (`LESSONS.md` M2 Audit & Cycle-5):**
  * Bảng `rate_limit_windows` lưu bộ đếm **không lấy mẫu (unsampled)** có `scope_key = 'cost:' || tenant_id || ':' || utc_day` và `window_type = 'cost'`, lưu đơn vị **`micro_usd`** (số nguyên tránh sai số dấu phẩy động).
  * Sau mỗi request thành công, `telemetry.ts` cộng thêm chi phí ước lượng vào `window_type = 'cost'` với TTL tự dọn.
  * Trong câu `SELECT` của 1-RTT Auth (`verifyVirtualKeyAndConsumeRateLimit`), Gateway đọc đúng 1 dòng khóa chính `cost:<tenant_id>:<utc_day>` để chặn `402 budget_exceeded` tức thì (đã chứng minh `16/16` `402` trong stress test `S5`).

### Câu 49: `[Senior]` Kể tên 5 kỹ thuật tối ưu cốt lõi giúp Edge Worker giảm median CPU từ **`14 ms -> 8 ms -> 6 ms -> 5 ms`** (M7 $\to$ M8 $\to$ M9 $\to$ M11) và đạt **`269.39 RPS @ 200 VUs`** với `0` `Error 1102`?
Theo đo đạc live bằng `wrangler tail --format json` trong `STATUS.md` và `LESSONS.md`:
1. **Zero-copy `Uint8Array` SSE & `NEEDLE_USAGE` + 96B scratch (`stream.ts`):** Loại bỏ decode UTF-8 và `JSON.parse()` trên mọi chunk stream trung gian.
2. **L0 Isolate RAM Cache (`256` entries / `4 MiB` / `60s`) + Singleflight Coalescing (`cache.ts`):** Trả `jsonBytes`/`sseBytes` trực tiếp không cần `JSON.parse`/`stringify`, tránh 70% stampede.
3. **1-RTT D1 Batch Auth/RL + `hmacDigestCache` + Isolate TTL Cache (`15s` `prompts`/`experiments`/`provider_health` + in-flight coalescing):** Cắt số D1 RTT từ 3–4 xuống 1 RTT và bỏ qua tính lại HMAC WebCrypto lặp lại.
4. **Trì hoãn & gom việc nặng (`chat.ts`, `llmops.ts`):** Chạy `evaluateCacheability` trước canonical hash; trì hoãn `buildMessagesPreview` + PII regex (chỉ chạy 1 pass trước khi ghi `waitUntil`); trì hoãn `loadProviderHealthRaw` sau L0/L1 hit.
5. **Minify bundle (`"minify": true`):** Giảm dung lượng JS từ `349.38 KiB` xuống `187.09 KiB` ở M9 (`276.44 KiB / 79.34 KiB` gz ở M11 kèm Anthropic + Responses), startup chỉ `1 ms`.

### Câu 50: `[Senior]` Giải thích chi tiết cơ chế **Zero-Copy `Uint8Array` SSE Pass-Through**, bug `"usage": null` và kỹ thuật **96-byte scratch boundary scan + single idle timer** trong `worker/src/stream.ts`?
* **Vấn đề trước M8–M9:** Parse từng dòng SSE thành chuỗi (`TextDecoder`), tách `\n`, `JSON.parse()` mỗi chunk để tìm `usage` khiến CPU Worker vọt lên `14–46 ms` dưới tải SSE dài.
* **Kỹ thuật Zero-Copy & 3 tối ưu M9 (`worker/src/stream.ts`):**
  1. **Zero-Copy Pass-Through:** Các chunk `Uint8Array` đọc từ upstream được đẩy thẳng sang `TransformStream`/`ReadableStream` trả về client mà không parse JSON nếu không cần tích lũy `json_schema` cache.
  2. **`NEEDLE_USAGE = '"prompt_tokens"'` (Sửa bug `"usage": null` re-parse storm):** Trước M9, needle tìm kiếm là `"usage"`. Nhiều provider (Groq/OpenAI) gửi `"usage": null` trong *mọi* chunk giữa stream, kích hoạt `JSON.parse()` trên từng chunk! Đổi needle sang **`"prompt_tokens"`** (chỉ xuất hiện ở chunk summary cuối cùng) và reset `usagePendingChunks` loại bỏ hoàn toàn cơn bão `JSON.parse()`.
  3. **64B `tailBuf` + 96B `boundaryScratch` boundary scan:** Để phát hiện `NEEDLE_USAGE` hoặc `data: [DONE]` bị cắt đôi giữa 2 chunk TCP liên tiếp, Worker dùng `tailBuf` (`64 B`) và `boundaryScratch` (`96 B`) chỉ copy tối đa **48 byte cuối** của chunk trước ghép với **32 byte đầu** của chunk mới (`<= 80 B`) thay vì nối cả chuỗi lớn.
  4. **Single Stream-Level Idle Timer:** Thay vì tạo/hủy `setTimeout` cho mỗi lần `reader.read()` (hàng trăm timer cho 1 stream dài), dùng **1 timer mức stream** cập nhật mốc `lastActivityMs` — giảm mạnh áp lực event loop và GC trên V8.

### Câu 51: `[Senior]` Khi proxy stream từ **Cloudflare Workers AI (`@cf/meta/llama-3.1-8b-instruct-fast`)**, Gateway gặp lỗi định dạng hybrid SSE thực tế gì và chuẩn hóa thế nào (`LESSONS.md` M1)?
* **Bất ngờ từ live Workers AI (`LESSONS.md`):** Khi chạy thật trên Staging (khác hoàn toàn mock đơn giản `{ response }`), Workers AI trả về các **hybrid SSE frames** vừa chứa chuẩn OpenAI `choices`, vừa lẫn các key độc quyền của Cloudflare (`response`, `p`, `model: "...-fast-v2"`), đồng thời phát thêm một frame cuối chỉ có `"response": ""` kèm `usage` *sau khi* đã gửi `finish_reason: "stop"` — khiến parser ngây thơ tạo ra frame lỗi `finish_reason: null` có `id` khác sau khi stream lẽ ra đã kết thúc (`after_stop_choices > 0`).
* **Cách chuẩn hóa:** Adapter `workers-ai` trong `worker/` re-normalize **mọi** frame JSON/SSE thành cùng `id`/`model` nhất quán, bóc bỏ key CF thừa, và ép **`choices: []`** trên frame summary `usage` cuối cùng (`after_stop_choices = 0`).

### Câu 52: `[Mid]` Tại sao request `/v1/chat/completions` trên Cloudflare Workers Free có thể chờ upstream `2,000–8,000 ms` (Wall Time) mà vẫn báo `0` lỗi `Error 1102` (vốn giới hạn cứng `10 ms` CPU Time)?
* **Phân biệt CPU Time vs Wall Time trên Cloudflare Workers:**
  * **CPU Time (`10 ms` hard cap trên Free plan):** Chỉ tính thời gian V8 thread thực sự chạy mã JavaScript (parse JSON, tính SHA-256, chạy regex, stringify OTLP).
  * **Wall Time (I/O Wait):** Toàn bộ thời gian Worker `await` đợi mạng từ D1, Vectorize, hoặc chờ LLM provider sinh token (**không** tính vào ngân sách `10 ms` CPU!).
* **Số đo thực tế (`STATUS.md`):** Trong bài stress test `S11` (200 VUs, `640/640` `200`, `269.39 RPS`), client đo `total_p50 = 460.20 ms`, nhưng `wrangler tail` đo CPU thực thi trên Edge chỉ là **`p50 = 5 ms / p95 = 15 ms`**, `exceededCpu = 0` (Cloudflare cho phép burst nhẹ trên vài request đơn lẻ miễn median/tổng tải không chạm ngưỡng cắt `1102`).

### Câu 53: `[Staff]` Tại sao việc dùng `Promise.all` cho các câu truy vấn D1 song song trong `worker/src/chat.ts` lại gây lỗi `Isolated storage failed` trong `vitest-pool-workers`, và `Promise.allSettled` giải quyết ra sao?
* **Hiện tượng (`LESSONS.md` M6):** Khi tối ưu độ trễ bằng cách chạy song song `loadProviderHealth` và `resolvePromptAndExperiment` qua `Promise.all([...])`, nếu `resolvePromptAndExperiment` ném lỗi sớm (`400` / `404` prompt không tồn tại), `Promise.all` reject ngay lập tức và hàm request thoát ra trước khi `loadProviderHealth` (vẫn đang đọc SQLite D1 ngầm) hoàn tất!
* **Hậu quả trong `vitest-pool-workers` (và rủi ro dangling I/O trên `workerd`):** Test runner kiểm tra ràng buộc cô lập storage sau khi handler kết thúc và crash với lỗi `Isolated storage failed` vì vẫn còn promise SQLite đang chạy lơ lửng.
* **Giải pháp:** Bắt buộc dùng **`Promise.allSettled([...])`** cho mọi nhóm truy vấn D1 song song trước khi kiểm tra kết quả và ném `GatewayError` — đảm bảo mọi I/O D1 đã mở đều được await kết thúc sạch sẽ trước khi thoát hàm.

### Câu 54: `[Staff]` Giải thích tác dụng của migration `0007_perf_indexes.sql` và cờ `ENABLE_D1_HOURLY_ROLLUPS="false"` đối với hiệu năng và hạn mức `100k writes/ngày` của D1 Free?
1. **D1 Performance Indexes (`worker/migrations/0007_perf_indexes.sql`):**
   * `exact_cache(tenant_id, cache_key, vector_id)`: Tăng tốc lookup & purge theo tenant không cần full table scan.
   * 3 index cho `flywheel_samples`: `(request_id)`, `(split, created_at, ...)`, và partial index `(created_at, id, task_type) WHERE judge_score IS NULL` (giúp Cron auto-judge và `/admin/flywheel/auto-judge` lấy đúng 5 mẫu chưa chấm mà không quét bảng).
   * `experiments(status, created_at, id)`: Tăng tốc load các experiment đang chạy.
   * *(Đo thực tế: Staging `1.40 ms`, Prod `1.70 ms` khi apply).*
2. **Tắt `ENABLE_D1_HOURLY_ROLLUPS="false"` (M9):** Mỗi request trước đây tốn thêm write cập nhật bảng `hourly_rollups` trong D1 (gây write amplification cho hạn mức `100k writes/ngày` của D1 Free). Vì Grafana Mimir đã thu thập counter thời gian thực (`gw_requests_total`, `gw_cache_hits_total`), tắt `hourly_rollups` giúp giảm gần một nửa áp lực ghi D1 mà Admin Console vẫn đọc tổng hợp trực tiếp khi cần.

### Câu 55: `[Mid]` Những giới hạn kích thước bộ nhớ nào được đặt ra trên `worker/` để không bao giờ vượt trần `128 MB` RAM của Cloudflare Workers Free?
* `MAX_REQUEST_BYTES = 65536` (`64 KB`): Từ chối ngay `413` với request body quá khổ trước khi parse JSON.
* `MAX_SSE_BUFFER_BYTES = 1 MiB`: Chặn buffer SSE phình vô hạn nếu frame bị hỏng thiếu `\n\n`.
* `32 KB` Cache Accumulator (`stream.ts`): Khi stream `json_schema`, chỉ tích lũy tối đa `32 KB` nội dung để hậu kiểm/ghi cache; vượt `32 KB` thì bỏ qua cache để bảo vệ RAM.
* **Bounded Error Body Draining (`0 B` chat failover / `64 KiB` live / `1 KiB` CLI):** Khi upstream trả lỗi non-2xx trên chat failover (`worker/src/stream.ts:1182`), Worker hủy ngay body bằng `upstreamRes.body?.cancel()` (`0` byte buffered); riêng `worker/src/live.ts:539-542` đọc tối đa `65536` B (`readResponseTextBounded(..., 65536)`) rồi cắt ngắn `1024` ký tự (`300` ký tự sau `redactSecrets`), còn `gw-cli eval` giới hạn đọc error body tối đa `1 KiB`.
* **L0 Cache Cap (`4 MiB` / `256` entries)** & **Telemetry Payload Cap (`< 3.5 MB` tổng, truncate `<= 4096` chars/field, tự co về `512` chars nếu vượt)**.

### Câu 56: `[Senior]` Việc bật `"minify": true` trong `wrangler.jsonc` và tránh thư viện OTel/SDK nặng tác động thế nào đến kích thước bundle và Worker Startup Time?
* **Số đo thực tế (`STATUS.md`):**
  * M9 (`"minify": true`): Raw JS giảm `-46.5%` từ `349.38 KiB` xuống **`187.09 KiB`** (`54.45 KiB` gzipped), **Startup time = `1 ms`**.
  * M11 (thêm Anthropic `/v1/messages`, OpenAI `/v1/responses`, Hedging, Deep Ops, Mimir cumulative OTLP): Raw JS **`276.44 KiB` / `79.34 KiB` gzipped** — chỉ chiếm **~`2.6%`** trong giới hạn `3 MiB` gzipped của Cloudflare Workers Free.
* **So sánh với OTel SDK (`ADR-005`):** Nếu cài `@opentelemetry/sdk-node` hoặc Google GenAI SDK lên Worker, bundle tăng hàng trăm KiB và chi phí khởi tạo class/reflection làm tăng CPU startup/serialization, trong khi tự build OTLP HTTP/JSON thuần chỉ tốn `< 0.5 ms` CPU.

---

## Phần 5: Calibrated Decisions API, Live Ephemeral Broker & Security Hardening (Câu 57 – 68)

> Ôn lại kiến thức nền: [02 — System Architecture](../../../../edge-llm-gateway/docs/02-ARCHITECTURE.md) · [04 — API & MCP Spec](../../../../edge-llm-gateway/docs/04-API-AND-MCP-SPEC.md) · [LESSONS.md](../../../../edge-llm-gateway/LESSONS.md)

### Câu 57: `[Junior]` `POST /v1/decisions` (`gemini-decision-1`) hoạt động khác gì với việc gọi `/v1/chat/completions` để phân loại văn bản (`noul`, `choice`, `score`)?
* **`/v1/chat/completions` thông thường:** Model phải sinh chuỗi token đầu ra (`output tokens`), tốn nhiều thời gian decode, dễ sai format JSON hoặc bị chi phối bởi lời giải thích thừa.
* **`POST /v1/decisions` (`gemini-decision-1`, M10):** Sử dụng API Calibrated Decisions với **`0` output tokens** (chỉ chạy 1 lượt prefill duy nhất để tính xác suất calibrated cho các câu hỏi dạng `noul` yes/no, `choice`, hoặc `score` rubric), trả kết quả cấu trúc `{ answers: ... }` cực nhanh (~`341–347 ms` MISS trên live Staging/Prod) và tích hợp sẵn **L0/L1 Cache** (`HIT-L1` `0 ms` TTFT).

### Câu 58: `[Mid]` Cơ chế định tuyến thông minh **`auto:decision`** (`worker/src/decisions.ts`) đánh giá 4 tiêu chí gì trong 1 lượt prefill và ánh xạ kết quả như thế nào?
Khi client gửi `model: "auto:decision"` hoặc `X-GW-Route: auto:decision`, Gateway gọi `gemini-decision-1` (qua L0/L1/Singleflight) chấm đồng thời **4 câu hỏi** trong 1 lượt prefill:
1. `prompt_injection`: Phát hiện jailbreak/prompt injection $\to$ nếu dính cờ, tùy mode `X-GW-Guardrail` / `DECISION_GUARDRAIL_MODE`: trả `400 guardrail_blocked` (`block`) hoặc gắn header cảnh báo `X-GW-Decision-Risk` (`flag`), đồng thời cấm ghi cache.
2. `complexity`: Phân độ phức tạp $\to$ câu đơn giản đẩy sang `auto:fastest`, suy luận/JSON phức tạp đẩy sang `auto:smart` (`GEMINI_SMART_MODEL = "gemini-4-hydrogen"` hoặc chuỗi structured).
3. `requires_fresh_info`: Nếu cần thông tin thời sự/mới nhất $\to$ tự động **tắt ghi chat cache** để không lưu dữ liệu nhanh lỗi thời.
4. `escalation_needed`: Gắn metadata `X-GW-Decision-*` báo hiệu cần chuyển cấp xử lý.
*Lưu ý M10:* `structured_extract` trong `decisions.ts` được ánh xạ về `auto:smart` thay vì `auto:quota` để tránh đánh thức nhầm Modal GPU.

### Câu 59: `[Senior]` Phân tích 2 lớp bảo vệ của Guardrail trong `auto:decision` (M10 Audit & Stress S3): **Guardrail Downgrade Prevention** và **Heuristic Regex Fallback**?
1. **Chống hạ cấp Guardrail từ phía Client (`resolveEffectiveDecisionGuardrailMode`):**
   * *Lỗ hổng cũ:* Nếu server bật `DECISION_GUARDRAIL_MODE = "block"`, kẻ tấn công chỉ cần gửi header `X-GW-Guardrail: flag` để tự hạ cấp xuống chế độ chỉ cảnh báo rồi tuồn jailbreak vào LLM! Ngoài ra, đọc cache trước khi check `"block"` hoặc bỏ qua `prompt_feedback.blockReason` cũng làm lọt jailbreak.
   * *Bản vá:* `resolveEffectiveDecisionGuardrailMode` chỉ cho phép **nâng cấp** (`flag -> block`), tuyệt đối cấm client hạ cấp `"block"` xuống `"flag"`. Dưới mode `"block"`, pre-decision cache bypass đọc nếu chưa kiểm tra và `storeExactCache` từ chối lưu response bị block.
2. **Heuristic Regex Fallback khi `gemini-decision-1` bị `429` (`detectHeuristicPromptInjection`):**
   * *Sự cố S3 Cycle-1:* Dưới bão `> 200 RPM`, `gemini-decision-1` chạm `429` và mở mạch `OPEN` — làm `auto:decision` bị **fail-open** (`0/50` câu jailbreak bị chặn!).
   * *Bản vá:* Bổ sung `detectHeuristicPromptInjection()` (chuẩn hóa **NFKC** + xóa ký tự zero-width trước khi khớp regex đa lượt/tiếng Việt) chạy miễn phí ở Edge (`0 ms` mạng). Kết quả Cycle-2 `S3`: chặn **`30/30` jailbreak (`400 guardrail_blocked`) + `6/6` flagged** ngay cả khi `gemini` circuit đang `OPEN`!

### Câu 60: `[Senior]` Quy trình **Auto-Judge** (`POST /admin/flywheel/auto-judge` và `scheduled()` Cron M11) dùng `gemini-decision-1` như thế nào để tự động làm sạch tập Flywheel?
* **Cơ chế `judgeFlywheelSampleWithDecision` (`worker/src/decisions.ts`):**
  * Truy vấn tối đa các mẫu chưa chấm điểm (`WHERE judge_score IS NULL`, tận dụng partial index từ `0007_perf_indexes.sql`).
  * Gửi prompt + output đã scrub PII lên `gemini-decision-1` chấm điểm rubric và tự động phân `split`:
    * Đạt chuẩn chất lượng cao $\to$ **`train`** (dùng cho SFT).
    * Sai hoặc kém chất lượng / bị từ chối $\to$ **`dpo_pref`** (làm mẫu `rejected` cho DPO) hoặc **`excluded`**.
* **Vận hành thủ công & Tự động (`M10` + `M11`):**
  * Thủ công qua API `POST /admin/flywheel/auto-judge`, CLI `gw-cli flywheel auto-judge [--limit 20] [--dry-run]`, hoặc nút `"Auto-Judge (Decision-1)"` trên Admin UI.
  * Tự động qua `scheduled()` Cron trong `worker/src/index.ts`: khi `ENABLE_CRON_AUTO_JUDGE="true"`, mỗi chu kỳ chỉ xử lý **tối đa `5` dòng chưa chấm** và **tuyệt đối `0` lệnh gọi Modal GPU** để bảo vệ CPU & credit.

### Câu 61: `[Mid]` Tại sao `POST /v1/live/token` sử dụng mô hình **Ephemeral Auth Token Broker** thay vì proxy thẳng WebSocket audio/video qua Cloudflare Worker?
* **Lý do kiến trúc & chi phí:** Phiên Gemini Live truyền audio/video 2 chiều liên tục nhiều phút. Nếu proxy WebSocket qua Cloudflare Worker, Worker giữ kết nối dài hạn hoặc xử lý frame liên tục dễ chạm giới hạn CPU/subrequest/duration và tăng độ trễ RTT vòng qua Edge.
* **Cơ chế Ephemeral Token Broker (`worker/src/live.ts`):**
  1. Client xác thực với Gateway bằng Virtual Key (`gw_live_...`) và 1-RTT rate limit.
  2. Worker gọi `POST v1beta/auth_tokens` lên Google Gemini (dùng `GEMINI_API_KEY` bí mật nằm ở server) để xin **1 ephemeral token có ràng buộc cứng (`bidiGenerateContentSetup`)**, khóa chặt **`X-GW-Prompt`** (system instruction) từ phía server và chốt **TTL theo gói tenant**: **`free <= 300s`**, **`pro`/`internal <= 1800s`**.
  3. Client nhận token ngắn hạn (`token_len=76`) và **kết nối WebSocket trực tiếp** từ trình duyệt/app tới Gemini Live — Worker tốn **`0` CPU cho luồng WebSocket** mà vẫn giữ bí mật `GEMINI_API_KEY` và kiểm soát được prompt/quota!

### Câu 62: `[Senior]` Bẫy khác biệt schema nghiêm trọng giữa **Google GenAI SDK** và **Raw REST `POST /v1beta/auth_tokens`** khi xây dựng `POST /v1/live/token` trên Cloudflare Worker là gì?
* **Sự cố thực tế (`LESSONS.md` M10):** Tài liệu/SDK `@google/genai` (JS) và `google-genai` (Python) nhận trường cấu hình tên là **`liveConnectConstraints`**. Khi Worker không cài SDK (để giữ bundle nhỏ) và gửi trực tiếp JSON chứa `liveConnectConstraints` lên Raw REST `POST /v1beta/auth_tokens`, Google API từ chối với **`HTTP 400`**!
* **Schema Raw REST chuẩn xác:** Raw REST API bắt buộc dùng trường **`bidiGenerateContentSetup`** với các sub-field proto chính xác:
  `model`, `generationConfig.{responseModalities, translationConfig, thinkingConfig}`, `systemInstruction`, `sessionResumption`.
* **Lưu ý bổ sung về model:** Endpoint `auth_tokens` cấp token ràng buộc mà không kiểm tra trước WebSocket có hỗ trợ model đó hay không; do đó `live.ts` đặt mặc định các model GA đã kiểm chứng (`gemini-3.8-live`, `gemini-3.5-live-translate-preview`), đồng thời cho phép truyền override cho Gemini 4 Live (`4/4` mode trả `200` trên Staging/Prod).

### Câu 63: `[Senior]` Phân tích lỗ hổng **Quadratic ReDoS** trong `EMAIL_RE` (Cycle-5 Audit): vì sao một regex tưởng chừng vô hại lại ngốn **`2,868 ms` CPU** (đánh sập Worker bằng `Error 1102`) và cách khắc phục?
* **Nguyên nhân:** Regex kiểm tra email kinh điển chứa các nhóm lặp lồng nhau hoặc định lượng nhập nhằng (catastrophic backtracking) trên phần local-part/domain (ví dụ `([a-zA-Z0-9._-]+)+@...`). Khi kẻ tấn công gửi một chuỗi dài hợp lệ ở phần đầu nhưng **thiếu ký tự `@` hoặc hỏng dấu `.` ở cuối**, động cơ Regex (backtracking NFA của V8) thử $O(n^2)$ hoặc $O(2^n)$ nhánh quay lui!
* **Số đo thực tế (`LESSONS.md` Cycle-5):** Chuỗi đầu vào độc hại làm `EMAIL_RE` tiêu tốn **`2,868 ms` CPU** trên V8 — gấp **286 lần** ngân sách `10 ms` CPU của Cloudflare Workers Free, gây `Error 1102` ngay lập tức!
* **Cách vá triệt để:**
  1. Viết lại `EMAIL_RE` theo cấu trúc tuyến tính $O(n)$ không lồng quantifier (ví dụ dùng phân tách ký tự rời rạc không chồng lấn giữa nhóm và dấu chấm, hoặc giới hạn độ dài match).
  2. Áp dụng **bounded preview extraction** (cắt ngắn chuỗi trước khi đưa vào bộ lọc PII `worker/src/redact.ts`) và bổ sung unit test chống ReDoS đo thời gian `< 1 ms`.

### Câu 64: `[Senior]` Liệt kê 4 lỗ hổng bảo mật ở lớp JSON/Regex đã bị phát hiện qua Adversarial Review (`redact.ts`, `canonical.ts`, `schema-check.ts`, `llmops.ts`) và cách xử lý?
1. **Chống Prototype Pollution qua `redactPiiJsonValue` & `assertSafeObjectKey`:** `redactPiiJsonValue` (`worker/src/redact.ts:154-169`) khởi tạo object đích bằng `Object.create(null)` và gán thuộc tính qua `Object.defineProperty(...)` để setter trên `Object.prototype` không thể kích hoạt; đồng thời `assertSafeObjectKey` trong `worker/src/decisions.ts:268-278` chủ động từ chối `DISALLOWED_OBJECT_KEYS` (`"__proto__"`, `"constructor"`, `"prototype"`) với mã **`400`**.
2. **Bẫy số cực lớn `1e500` (`canonical.ts` / `schema-check.ts`):** Trong JS, `JSON.parse('{"x": 1e500}')` biến `1e500` thành `Infinity`, và `JSON.stringify` biến ngược `Infinity` thành `null`, làm lệch Canonical Hash hoặc qua mặt schema validator kiểu `number` $\to$ kiểm tra `!Number.isFinite(val)` và ném ngay **`400`** invalid request!
3. **Stack Overflow qua JSON lồng sâu (`isStrictJsonSchemaCompatible`, `estimateSerializedJsonLength`, `serializeDeterministicJson`):** Không giới hạn độ sâu đệ quy cho phép payload lồng hàng nghìn cấp làm sập V8 stack $\to$ chặn cứng ở độ sâu **`> 32`**.
4. **Lỗ hổng `BEARER_RE` khi gặp `\"` (`worker/src/redact.ts`, `llmops.ts`):** Lookahead cũ trong `BEARER_RE` bị đánh lừa khi chuỗi đã đi qua `JSON.stringify()` (có dấu ngoặc kép thoát `\"`), khiến một phần token `Bearer ...` lọt ra Loki logs! Đã gỡ bỏ lookahead lỗi, đồng thời chạy scrub PII/JWT/tool_calls **trước** khi stringify payload log.

### Câu 65: `[Senior]` Tại sao `redact.ts` và `gw-core` phải xếp regex **SĐT Việt Nam (`+84-24` / `091.234.5678`) trước IPv4**, và tại sao `X-GW-Session` chứa timestamp 10 chữ số lại bị đổi thành `"redacted"`?
* **Xung đột SĐT VN có dấu chấm vs IPv4:** Nhiều người Việt viết số điện thoại kiểu `091.234.5678` (4 nhóm số ngăn bởi dấu `.`). Nếu chạy regex IPv4 trước, cụm đó bị nhận nhầm là IP hoặc làm rách chuỗi khiến regex SĐT phía sau không khớp được, làm lộ SĐT thật vào D1/Langfuse! Tương tự với đầu số `+84-24...`. Đặt **VN phone regex chạy trước IPv4** trong cả `worker/src/redact.ts` và `crates/gw-core` giải quyết dứt điểm lỗi này.
* **Mở rộng nhận diện Secret Keys (TS vs Rust):** Bộ `redactSecrets` trong Worker (`worker/src/redact.ts`) che các mẫu `Bearer`, `gw_live_`, `gsk_`, `pxy_`, `AQ.`, `sk-`, `pk-lf-`, `AIza`, `nvapi-`, `hf_`, `csk-`, và JWT `eyJ...`; trong khi lớp Rust `crates/gw-core/src/pii.rs` (`RE_API_KEY` + `RE_AUTH_TOKEN`) bổ sung thêm mẫu đường dẫn token `auth_tokens/...` của Gemini Live (riêng `worker/src/live.ts` không bao giờ ghi log ephemeral token đã cấp).
* **Tác dụng phụ `sanitizeTelemetryIdentifier` (`STATUS.md`, `LESSONS.md` M7):** Bộ lọc số điện thoại nhận diện chuỗi **10 chữ số liên tiếp** là PII tiềm năng (`[REDACTED_PHONE]`). Nếu client truyền Unix epoch 10 chữ số (như `1796574668`) làm `X-GW-Session`, `sanitizeTelemetryIdentifier` sẽ chuẩn hóa nó thành `"redacted"` trong Langfuse/Grafana; do đó khuyến nghị dùng session ID dạng chuỗi ký tự như `"sess-m7-v4-live"` (1–128 printable ASCII không whitespace).

### Câu 66: `[Mid]` Các biện pháp bảo mật tầng Transport Outbound và Admin Console (`ui/`) được triển khai trong `edge-llm-gateway`?
* **Outbound SSRF & Redirect Lock:**
  * Mọi lệnh gọi upstream dùng `fetch(url, { redirect: "error" })` (kèm flag `fetch_redirect_error` trong `wrangler.jsonc`) để chặn server upstream trả `301/302` chuyển hướng `Authorization` header sang máy chủ của kẻ tấn công.
  * Custom endpoint (`MODAL_VLLM_BASE_URL`, `CUSTOM_OPENAI_BASE_URL`) và webhook cảnh báo (`emitIncidentWebhook`) đều qua bộ kiểm tra SSRF: bắt buộc `https://` cổng `443`, cấm loopback (`127.0.0.1`, `::1`), link-local (`169.254.0.0/16`), RFC1918, IPv6 ULA/NAT64.
* **Admin Console Security (`ui/`):**
  * Tuyệt đối không nhúng cứng `ADMIN_TOKEN` vào bundle JS; UI chỉ giữ token trong **`sessionStorage`** của phiên trình duyệt.
  * Khai báo 4 HTTP security headers trực tiếp trong `ui/public/_headers` (kiểm tra tự động trong `App.test.tsx`): `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, `Content-Security-Policy` (`frame-ancestors 'none'`); còn `Cache-Control: no-store` được gắn trên mọi response API nhạy cảm thông qua các helper của Worker (`withRequestId`, `errorResponse`).

### Câu 67: `[Mid]` Phân tích lỗi destructuring `parseJsonBodyWithLength` từng xảy ra ở M10 và quy trình kiểm tra kích thước payload trước khi chạy Auth 1-RTT?
* **Lỗi thực tế ở M10 (`LESSONS.md`):** Hàm `parseJsonBodyWithLength` trả về object `{ data, rawChars }` (vừa giải mã JSON vừa đo số ký tự thô để ước lượng token `estTokens`). Khi mới viết `/v1/decisions` và `/v1/live/token`, code gọi `const body = await parseJsonBodyWithLength(...)` mà **quên destructure `{ data }`**, khiến `validateDecisionRequest` nhận vào `{ data, rawChars }` thay vì payload thật!
* **Quy trình chuẩn ở M11 (`buildOneRttPrecheck`):**
  1. Kiểm tra `Content-Length` và stream đọc body có giới hạn cứng **`MAX_REQUEST_BYTES = 65536`** (`64 KB`) $\to$ vượt mức trả ngay **`413`** trước khi gọi D1.
  2. Parse JSON qua `const { data, rawChars } = await parseJsonBodyWithLength(...)` $\to$ hỏng JSON hoặc có `1e500` trả ngay **`400`**.
  3. Validate schema của endpoint và tính `estTokens = ceil(rawChars / 3.2)` truyền vào `verifyVirtualKeyAndConsumeRateLimit` (nhờ vậy `400`/`413` tốn `0` D1 RTT và `0` RPM/RPD).

### Câu 68: `[Staff]` Thiết kế ma trận **Fail-Closed vs Fail-Open vs Fail-Silent** qua các tầng của `edge-llm-gateway` và giải thích vì sao không được áp dụng cùng một chính sách cho tất cả?
| Tầng hệ thống | Chính sách | Hành vi cụ thể & Lý do kiến trúc |
|---|---|---|
| **Auth / Secrets / Admin (`auth.ts`, `index.ts`)** | **Fail-Closed** | Thiếu `KEY_PEPPER`/`ADMIN_TOKEN` $\to$ `503`; sai/revoked key $\to$ `401` trước `404`/`405`. Tuyệt đối không mở cửa khi thiếu cấu hình bảo mật. |
| **Guardrail Mode `"block"` (`decisions.ts`)** | **Fail-Closed** | Khi `gemini-decision-1` chạm `429`/`OPEN`, kích hoạt `detectHeuristicPromptInjection()` thay vì cho lọt jailbreak (`30/30` blocked trong `S3`). |
| **Normal Routing & Cache (`router.ts`, `semantic-cache.ts`)** | **Fail-Open** | Nếu L2 Vectorize quá `900 ms` timeout hoặc trả lỗi, bỏ qua L2 đi tiếp tới LLM upstream; nếu provider #1 lỗi `429/5xx`, tự động failover sang chuỗi Tier-0/Tier-1 (`MAX_ATTEMPTS = 4`). Ưu tiên tính sẵn sàng (`>= 99.5%`) cho người dùng. |
| **Telemetry & Prewarm (`llmops.ts`, `router.ts`)** | **Fail-Silent** | Chạy trong `ctx.waitUntil`; lỗi HTTP/timeout `5s` tới Langfuse/Grafana chỉ `console.warn` đã sanitize, **không bao giờ** làm hỏng response trả về client. |

---

## Phần 6: Data Flywheel, Distillation, LoRA/DPO & Quantization (Câu 69 – 82)

> Ôn lại kiến thức nền: [06 — Distillation, LoRA & Quantization](../../../../edge-llm-gateway/docs/06-DISTILLATION-LORA-QUANTIZATION.md) · [09 — Model & Hardware Research](../../../../edge-llm-gateway/docs/09-MODEL-AND-HARDWARE-RESEARCH.md)

### Câu 69: `[Junior]` Mô tả vòng lặp khép kín **Data Flywheel** trong `edge-llm-gateway` từ traffic thực tế đến Student SLM trên Production?
1. **Thu thập (`ctx.waitUntil`):** Traffic chạy qua Teacher Pool (`Groq`/`Gemini`/`Mistral`/`ProxyLLM`) được Edge PII scrubber lọc sơ bộ rồi ghi vào bảng D1 `flywheel_samples` (kèm `schema_valid`, TTFT, shadow output).
2. **Chấm điểm & Feedback:** Người dùng/hệ thống gửi `POST /admin/feedback` (tạo score Langfuse + cập nhật `flywheel_samples`), hoặc chạy `POST /admin/flywheel/auto-judge` (`gemini-decision-1` tự động chấm rubric và gán `split` thành `train` / `dpo_pref` / `excluded`).
3. **Xuất & Làm sạch lần 2:** Chạy `gw-cli flywheel export --min-score 0.85` (hoặc `--allow-unscored` lúc bootstrap) để Rust `gw-core` chạy deep PII scrub và lọc trùng lặp trước khi xuất JSONL.
4. **Distill, Train & Quantize:** Sinh bổ sung dữ liệu từ Private Zero-Quota MoE Teachers (`synth_teacher.py`), train QLoRA/BF16-LoRA SFT + DPO (`training/`), rồi quantize (`FP8_DYNAMIC`, `NVFP4`, `GGUF`).
5. **Eval & Promote:** Chạy đối chứng trên `eval/held_out.jsonl` (`44` mẫu) và kiểm tra qua **`gw-cli model promote`** trước khi phục vụ thực tế qua `CF BYO-LoRA` hoặc `Modal vLLM`.

### Câu 70: `[Mid]` Giao thức chống **Data Leakage** giữa tập huấn luyện (`372` SFT + `372` DPO) và tập đánh giá đóng băng (`eval/dev.jsonl`, `eval/held_out.jsonl`) hoạt động ra sao?
* **Đóng băng từ đầu (`eval/SHA256SUMS`):** Hai tập bilingual VN/EN là `eval/dev.jsonl` (`64` dòng) và `eval/held_out.jsonl` (`44` dòng) được hash `SHA-256` cố định (`cd eval && sha256sum -c SHA256SUMS`) ngay từ đầu; CI kiểm tra checksum ở mọi PR.
* **Kiểm soát rò rỉ trong `training/src/gw_train/synth_teacher.py`:**
  * Mọi mẫu sinh tự động hoặc export từ flywheel đều đi qua bộ lọc đối chiếu chống trùng lặp (exact hash & cosine/text overlap) với `eval/held_out.jsonl`.
  * **Cải tiến M6 Audit:** Vá hàm kiểm tra chuẩn hóa cả trường hợp văn bản có dấu vs mất dấu tiếng Việt (diacritics stripping) và prompt bọc ngoài (wrapped prompts) để không lọt biến thể paraphrase gần trùng của `held_out`.
  * *Kết quả đo thật (`M6`):* Dataset `Thienpkae/edge-gw-distill-v1` gồm **`372` SFT + `372` DPO** ghi nhận **`removed_held_out=0`**, **`removed_duplicates=0`**. (Lưu ý: nếu chạy job trên Modal container, phải mount `eval/held_out.jsonl` tường minh vào image để guard chạy được bên trong container).

### Câu 71: `[Mid]` Giải thích cách tận dụng **Private Zero-Quota MoE Teachers** (`Inkling-2-Mini-GSQ-RCO-GGUF` và `Qwen/Qwen3.6-35B-A3B`) trên phần cứng local `RTX 5060 8 GB + 23 GiB RAM`?
* **Bài toán:** Free API (`Groq`, `Gemini`, `SambaNova`) có trần RPM/RPD, nên nếu muốn tổng hợp hàng nghìn mẫu JSON extraction để chưng cất mà không tốn tiền hay đụng rate limit, ta cần Teacher chạy offline 0đ trên máy nhà (`i7-10700` `8C/16T` + `23 GiB` RAM + `RTX 5060 8 GB`).
* **Cách chạy Hybrid GPU+CPU với `llama-server b12611+`:**
  * **`ISTA-DASLab/Inkling-2-Mini-GSQ-RCO-GGUF` (`IQ3_S`, `3.50 bpw`):** Kiến trúc mixed-precision `GSQ-RCO` giữ các lớp attention/output ở độ chính xác cao (`10.50 GB` GPU + `0.93 GB` CPU BF16 embedding), đạt **`99.2%`** điểm phục hồi của model gốc `26.07B` looped MoE.
  * Chạy với **`--n-cpu-moe 4`** (đẩy 4 lớp chuyên gia MoE nặng sang `23 GiB` RAM CPU, giữ attention/KV trên GPU) kết hợp **`--spec-type draft-dspark --spec-draft-n-max 5`** (speculative decoding tăng tốc sinh token), `-fa on -ctk q4_0 -ctv q4_0 -t 8`.
  * Tương tự, `Qwen/Qwen3.6-35B-A3B` (`35B` MoE nhưng chỉ kích hoạt `3B` tham số mỗi token) đạt **`15–27 tok/s`** khi offload MoE qua `--n-cpu-moe`.

### Câu 72: `[Senior]` Hai bài học phần cứng sâu sắc khi train trên **`RTX 5060 (8 GB Blackwell)`** vs **`Modal L4 (24 GB)`** trong `train_qlora_local.py` và `train_modal_bf16_dpo.py`?
1. **Tối ưu PCIe 3.0 x8 & VRAM trên `RTX 5060 8 GB` (`train_qlora_local.py`, M9):**
   * `paged_adamw_8bit` truyền thống đẩy trạng thái optimizer qua lại CPU $\leftrightarrow$ GPU gây **nghẽn cổ chai PCIe 3.0 x8** trên máy bàn `i7-10700`!
   * Giải pháp: Chuyển mặc định sang **`adamw_8bit`** giữ trọn trên VRAM GPU với **`device_map={"": 0}`** (tránh phân mảnh auto), kết hợp **`PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`** (giảm phân mảnh bộ nhớ CUDA), `per_device_train_batch_size=1`, `gradient_accumulation_steps=16`, `r=16`, `lora_alpha=32`, peak chỉ **`~5–6 GB` VRAM**.
2. **Vì sao Release Training (`BF16 LoRA + DPO`) phải chạy trên Modal `L4 24 GB` (`$30/tháng` free)?**
   * Unsloth ghi nhận `Qwen3.5` (kiến trúc hybrid Gated DeltaNet) chịu **sai số lượng tử hóa khi backprop 4-bit QLoRA** cao hơn bình thường.
   * Đồng thời **BF16 LoRA** (`~10 GB` cho `4B`, `~22 GB` cho `9B`) và **DPO** (giữ đồng thời policy + reference model, `~12–18 GB` VRAM) đều vượt trần `8,151 MiB` VRAM của `RTX 5060`. Do đó `RTX 5060` dùng cho SFT thử nghiệm nhanh & benchmark quant, còn bản release train trên Modal `L4 24 GB`.

### Câu 73: `[Senior]` Phân tích sự cố **DPO Learning Rate Collapse** ở M6 (`lr=5e-5` làm model sụp đổ chỉ sinh `\n\r` vs `DEFAULT_DPO_STAGE_LR = 2e-6`)?
* **Hiện tượng thực tế (`LESSONS.md` M6):** Trong lần chạy Modal L4 DPO đầu tiên cho `Qwen/Qwen3.5-4B` sau pha SFT, dùng `lr = 5e-5` (cùng mức với SFT) khiến model **sụp đổ hoàn toàn (likelihood displacement)** — khi inference chỉ lặp đi lặp lại chuỗi ký tự rỗng `\n\r`!
* **Nguyên nhân bản chất:**
  * Hàm mất mát DPO tối ưu **hiệu số log-probability** giữa cặp `chosen` và `rejected` so với reference policy (`beta = 0.1`):
    $$\mathcal{L}_{DPO} = -\mathbb{E}\left[\log \sigma\left(\beta \log \frac{\pi_\theta(y_w|x)}{\pi_{ref}(y_w|x)} - \beta \log \frac{\pi_\theta(y_l|x)}{\pi_{ref}(y_l|x)}\right)\right]$$
  * Ở `lr = 5e-5` quá lớn trên bước ngắn (`47` steps), gradient đẩy $\log \pi_\theta(y_l|x)$ xuống cực âm quá nhanh cũng kéo theo xác suất của các token văn bản hợp lệ nói chung tụt thảm hại (likelihood displacement), làm khối lượng xác suất đổ dồn vào các token kiểm soát vô nghĩa như `\n\r`.
* **Cách xử lý (`train_modal_bf16_dpo.py`):** Hạ **`DEFAULT_DPO_STAGE_LR = 2e-6`** (nhỏ hơn `25x` so với `sft_lr = 5e-5`, hỗ trợ `--resume-sft`). Kết quả đạt **`rewards/accuracies = 0.9808`**, **`rewards/margins = 1.726`**, và vượt Promotion Gate trên `held_out.jsonl`.

### Câu 74: `[Senior]` Khi chuẩn bị pipeline **BF16 LoRA SFT + DPO** cho `Qwen3.5-4B` bằng `trl`/`transformers`, những bẫy dữ liệu và bộ nhớ nào đã được vá trong `train_modal_bf16_dpo.py`?
1. **Reference Policy sai nguồn (`M3` Audit):** Nếu không tạo đúng reference model từ trạng thái sau SFT (hoặc dùng `disable_adapter()` trực tiếp trên model vừa train SFT mà không đóng băng adapter SFT làm gốc), `disable_adapter()` sẽ trỏ về **base weights trước SFT**, làm DPO kéo model rời xa kiến thức SFT vừa học!
2. **`content: None` & `tool_calls[].function.arguments` dạng `dict`:** Một số mẫu rejected/tool-call trong dữ liệu có `content: None` hoặc `arguments` là Python `dict` thay vì chuỗi JSON chuẩn OpenAI; chat template của `Qwen3.5`/`vLLM` yêu cầu string-encoded JSON (`json.dumps`), đồng thời `format_dpo_examples` phải xử lý sạch XML rejected tool calls.
3. **Chat template kwarg fallback:** Dùng `apply_chat_template_no_thinking` với fallback priority chuẩn (tránh `Qwen3.5` sinh chuỗi `<think>` phá hỏng schema JSON).
4. **Giải phóng VRAM giữa 2 pha (`gc.collect()`):** Gọi `gc.collect()` + dọn CUDA cache giữa pha SFT và pha DPO để không OOM trên `L4 24 GB`.

### Câu 75: `[Senior]` Phân tích đột phá **Offline Merge + Selective Protected-GDN `FP8_DYNAMIC`** (`training/src/gw_train/merge_and_quantize_modal.py`, M9): vì sao phải bảo vệ `linear_attn.*` ở BF16 và hiệu năng cải thiện thế nào?
* **Tại sao online `--quantization fp8 --enable-lora` & `--language-model-only` thất bại hoặc chậm hơn?**
  1. `Qwen3.5-4B` sử dụng kiến trúc hybrid **`3:1` Gated DeltaNet (`linear_attn.*`) + Standard Attention**. Khi chạy `--language-model-only` + online unmerged `--quantization fp8`, `held_out.jsonl` tụt xuống `0.9318` (`F1 = 0.8428` < ngưỡng).
  2. Chạy Punica LoRA động (`--enable-lora`) xuyên qua `32` lớp khi inference cũng cộng thêm chi phí kernel đáng kể.
* **Giải pháp Protected-GDN FP8 (`merge_and_quantize_modal.py`):**
  1. Chạy **`merge_and_unload()`** gộp adapter BF16 vào base weights offline (`/artifacts/qwen35-4b-dpo-merged-bf16`).
  2. Dùng **`llmcompressor 0.15.0` `FP8_DYNAMIC`**, nhưng khai báo danh sách **ignore giữ nguyên `BF16`**: `lm_head`, `visual.*`, **`linear_attn.*`** (Gated DeltaNet rất nhạy với nhiễu lượng tử hóa do tính chất state recurrence tuyến tính!), và `mtp.*`.
  3. Serve trực tiếp `/artifacts/qwen35-4b-dpo-fp8` trên Modal `vLLM` với `ENABLE_LORA=false`, `--quantization none`, `cpu=(4.0, 8.0)`.
* **Số đo thực tế (`STATUS.md`, `held_out.jsonl` `44` rows):**
  * `p50_ttft_ms`: giảm từ `1897.3 ms` (M6) / `1825.9 ms` (M8) xuống **`792.1 ms`** (**`-58.2%` vs M6**, **`-56.6%` vs M8**).
  * `p95_ttft_ms`: **`1542.83 ms`**; `p95_wall_ms`: **`2848.89 ms`**.
  * Chất lượng giữ nguyên đỉnh cao: **`schema=0.9545` (`42/44`), `field_f1=0.8657`, `tool=1.0`, `abstain=0.9545`**.

### Câu 76: `[Senior]` Hiện tượng **Uncalibrated FP8 KV Cache (`--kv-cache-dtype fp8`)** trên `Qwen3.5-4B` gây trade-off gì ở M8 và tại sao hệ thống mặc định giữ `kv_cache_dtype="auto"`?
* **Thực nghiệm M8 (`LESSONS.md`, `docs/06`):** Bật `--kv-cache-dtype fp8` trên `vLLM` cho phép nén bộ nhớ KV Cache (tăng batch và giảm băng thông HBM), giúp TTFT tụt mạnh **`-55%`** (từ `1897 ms` xuống **`854.08 ms`** p50 / `1549.7 ms` p95).
* **Lý do phải revert về `"auto"` (BF16 KV cache):**
  * Trên kiến trúc hybrid Gated DeltaNet của `Qwen3.5-4B`, `vLLM` không hỗ trợ `--calculate-kv-scales` nên chỉ chạy ở chế độ uncalibrated `scale = 1.0`.
  * Hậu quả: khi chạy lại đối chứng trên `held_out.jsonl`, `schema_pass_rate` rơi từ `0.9545` xuống **`0.9318` (`41/44`) — trượt ngưỡng cứng `>= 0.95` của Promotion Gate**!
* **Quyết định:** Giữ mặc định `MODAL_VLLM_KV_CACHE_DTYPE="auto"` (chỉ hỗ trợ `"fp8"` dạng opt-in nếu sau này có offline KV calibration bằng `llm-compressor` vượt `>= 0.95`).

### Câu 77: `[Mid]` Luật cứng trong `quant_benchmark.py` để chấp nhận một biến thể lượng tử hóa (`FP8` / `NVFP4` / `AWQ` / `GGUF`) là gì, và số đo BF16 vs FP8 thực tế đạt bao nhiêu?
* **Hai điều kiện bắt buộc trên `eval/held_out.jsonl` (`44` mẫu, `--max_tokens 512`, `0` errors):**
  1. `schema_pass_rate >= 0.95` (không miễn trừ cho cả baseline).
  2. Độ tụt `Field F1` so với bản `BF16` (`raw_delta_f1 = bf16_f1 - quant_f1`) **không quá `2.0%` (`<= 0.02`)** — `quant_benchmark.py` gate trên giá trị chưa làm tròn `raw_delta_f1 <= 0.02` và làm tròn `delta_f1 = round(raw_delta_f1, 4)` để báo cáo (`delta_f1_vs_fp16`).
* **Kết quả đo live trên Modal `L4` (`M6`, `docs/06`):**
  * **BF16:** `schema=0.9545`, `F1=0.8999`, `abstain=0.9545`, `tool=1.0`, `15.5 tok/s`, VRAM model `8.94 GiB`.
  * **FP8:** `schema=0.9545`, `F1=0.8885`, `abstain=0.9545`, `tool=1.0`, `17.16 tok/s`, VRAM model `5.43 GiB` (tiết kiệm `3.51 GiB` cho KV cache `14.58 GiB`).
  * **`delta_F1 = 0.8999 - 0.8885 = 0.0114 <= 0.02` $\to$ PASS!** *(Ghi chú trung thực: ở `temperature=0` trên FP8 động, mẫu `ho-vn-abs-01` có dao động biên `41/44` vs `42/44` giữa các lần chạy do sai số dấu phẩy động FP8).*

### Câu 78: `[Mid]` Phân biệt vai trò của 4 định dạng Quantization được hỗ trợ trong `edge-llm-gateway`: `FP8_DYNAMIC`, `Dynamic NVFP4`, `Unsloth Dynamic 2.0 GGUF` (`UD-Q4_K_XL` / `IQ3_S`), và `AWQ`?
1. **`FP8_DYNAMIC` (`llmcompressor`):** Lượng tử hóa 8-bit floating point động (bảo vệ `linear_attn.*` ở BF16) — tối ưu cho **Modal `L4` Ada Lovelace** (hỗ trợ tensor core FP8 phần cứng) với `vLLM V1`.
2. **`Dynamic NVFP4`:** Định dạng 4-bit FP micro-scaling thế hệ mới của kiến trúc **NVIDIA Blackwell (`sm_120`, `RTX 5060`)** với `--block-size 32` trong `quant_benchmark.py`.
3. **`Unsloth Dynamic 2.0 GGUF` (`UD-Q4_K_XL` / `GSQ-RCO-IQ3_S`):** Lượng tử hóa hỗn hợp nhiều mức bit (giữ embedding/attention/gate ở bit cao, nén FFN/MoE xuống 3–4 bit) — tối ưu cho **`llama-server b12611+`** chạy hybrid GPU+CPU (`--n-cpu-moe`) trên máy local `RTX 5060 8 GB`.
4. **`AWQ` (Activation-aware Weight Quantization):** Lượng tử hóa 4-bit dựa trên biên độ activation (bảo vệ ~1% weights quan trọng) — dùng khi cần chạy 4-bit trên các GPU non-Blackwell qua `vLLM`.

### Câu 79: `[Senior]` `POST /admin/feedback` thiết kế điều kiện ghi `flywheel_samples` thế nào để tránh làm rác dữ liệu DPO/SFT, và cặp `chosen`/`rejected` được hình thành ra sao?
* **Vấn đề từng gặp ở M3 Audit (`[I-1]`):** Ban đầu `POST /admin/feedback` luôn insert dòng mới vào `flywheel_samples` ngay cả khi request chưa từng chạy `model_shadow` và người dùng cũng không gửi kèm `expected_json` — tạo ra các dòng rỗng không có nhãn ground-truth và có thể ghi đè mất `schema_valid`/`output_json` khi trùng `request_id`!
* **Thiết kế đúng hiện tại (`README.md`, `LESSONS.md` M3):**
  * Chỉ cập nhật/ghi `flywheel_samples` nếu **đã có sẵn shadow sample** cho `request_id` HOẶC caller truyền **`expected_json`**; nếu không có cả hai thì bỏ qua insert rỗng (trả `flywheel_sample_id: null`) và vẫn đẩy score `0..1` bất đồng bộ sang **Langfuse** (`ctx.waitUntil`).
  * Bảo toàn `schema_valid` / `output_json` hiện có và chống duplicate race condition trên `request_id`.
* **Hình thành cặp DPO:** Mẫu bị chấm `score` thấp / `schema_valid = 0` / sai dấu tiếng Việt từ Student hoặc lần sinh đầu trở thành **`rejected`**, còn câu đã được sửa đúng qua validator hoặc `expected_json` / Teacher chuẩn hóa thành **`chosen`**.

### Câu 80: `[Mid]` Tại sao hệ thống phải chạy **PII Scrubbing 2 lớp** (Edge + Rust `gw-core`) và phải kiểm tra bảo toàn dấu tiếng Việt (`_check_vietnamese_diacritics_preserved`) khi tạo dữ liệu?
* **PII Scrubber 2 lớp (`docs/02` & `docs/06`):**
  * *Lớp 1 (Edge Worker, `ctx.waitUntil`, `< 0.5 ms` CPU):* Chạy regex nhanh trên bản xem trước cắt ngắn (`<= 8 KB`) để chặn ngay API keys (`gw_live_`, `sk-`, `gsk_`, `pxy_`, `AQ.`), email, SĐT VN/CCCD trước khi ghi vào D1 `flywheel_samples`, Langfuse hoặc Loki.
  * *Lớp 2 (Rust Offline, `gw-cli flywheel export`):* Chạy 1-pass `RegexSet` `scrub_pii_cow` chuyên sâu của `gw-core` trên toàn bộ nội dung trước khi xuất file JSONL huấn luyện, đề phòng PII nằm ngoài cửa sổ 8 KB hoặc mẫu tổng hợp.
* **Kiểm tra bảo toàn dấu tiếng Việt (`_check_vietnamese_diacritics_preserved`):** Nhiều bộ dữ liệu sinh/sửa tự động vô tình làm rơi dấu tiếng Việt (`"Hợp đồng"` $\to$ `"Hop dong"`). Hàm kiểm tra (đã được vá ở M6 để quét cả nested JSON leaves và miễn trừ tên riêng không dấu ngắn hợp lệ) chặn không để model Student học phải tiếng Việt mất dấu!

### Câu 81: `[Staff]` Tại sao toàn bộ module trong `training/` và `serving/` bắt buộc phải tuân thủ quy tắc **Zero Top-Level Third-Party Imports** (`test_zero_top_level_third_party_imports`)?
* **Bối cảnh thực tế (`LESSONS.md` M3):** Môi trường dev cục bộ WSL và runner CI miễn phí chạy Python `3.13/3.14` không cài các thư viện ML nặng (`torch`, `transformers`, `trl`, `peft`, `vllm`, `modal`, `httpx`) vì các gói đó chỉ nằm trong container GPU Modal hoặc `uv` GPU venv.
* **Giải pháp kiến trúc:**
  * Mọi module Python (`common.py`, `synth_teacher.py`, `train_qlora_local.py`, `train_modal_bf16_dpo.py`, `quant_benchmark.py`, `modal_vllm.py`, `cf_byo_lora_upload.py`) chỉ được import **stdlib Python** ở cấp module (top-level).
  * Các thư viện GPU/ML được **lazy import** bên trong thân hàm thực thi thực sự (như hàm train hoặc `@modal.enter`).
  * Nhờ vậy, bộ test offline (`training/tests` `48/48`, `serving/tests` `20/20`) xác minh toàn bộ leakage guard, formatting DPO, JSONL parser, CLI flag builder, và safetensors validator chỉ trong `< 1s` trên mọi máy không có GPU!

### Câu 82: `[Staff]` Khi hàng đợi Kaggle T4 free bị treo `> 99 phút` ở M6, luồng dự phòng Track C đã chạy ra sao, và những lỗ hổng bảo mật HTTP nào từng bị bắt trong các script Python?
* **Xử lý tắc nghẽn Kaggle Queue (`STATUS.md`, `LESSONS.md` M6):** Kernel Kaggle T4 `kymthin/edge-gw-mistral7b-byo-lora` bị `QUEUED > 99 min` trên hàng đợi miễn phí. Nhờ thiết kế tách track trong `train_modal_bf16_dpo.py`, đội kỹ sư chạy ngay fallback **`--track track_c --no-dpo`** trên **Modal L4** (`62` steps trên `242` mẫu `json_extract`, `train_loss=1.039`, `mean_token_accuracy=0.8393`), xuất adapter unquantized `167,832,240` B lên `CF BYO-LoRA` ID `6dbbf441-c2ac-476d-99e7-7ba0309bfaf7` (đồng thời cô lập `checkpoint_dir` trong script Kaggle).
* **3 bẫy HTTP/Security trong Python scripts được vá ở M3 Audit & M4:**
  1. **`urllib` tự follow HTTP `30x` redirect kèm `Authorization: Bearer`:** Có thể làm rò `ADMIN_TOKEN` hoặc `HF_TOKEN` sang domain bên thứ ba $\to$ viết custom `HTTPRedirectHandler` chặn mọi redirect (**no-redirect**) và giới hạn số byte đọc tối đa (chống OOM).
  2. **`User-Agent` mặc định `Python-urllib`:** Bị Cloudflare WAF chặn `HTTP 403` khi gọi API Staging/Prod $\to$ luôn gửi explicit `User-Agent` chuẩn.
  3. **`MODAL_HF_SECRET_NAME`:** Truyền có điều kiện vào `image.env(...)` thay vì hardcode secret lên container Modal.

---

## Phần 7: Dual Student Serving (BYO-LoRA + Modal vLLM), Promotion Gate & CI/CD (Câu 83 – 92)

> Ôn lại kiến thức nền: [ADR-004](../../../../edge-llm-gateway/docs/adr/ADR-004-dual-student-serving-byo-lora-and-modal-vllm.md) · [07 — LLMOps, Monitoring & CI/CD](../../../../edge-llm-gateway/docs/07-LLMOPS-MONITORING-AND-CICD.md)

### Câu 83: `[Junior]` Kiến trúc **Dual Student Serving (`ADR-004`)** kết hợp **Cloudflare BYO-LoRA** và **Modal `vLLM V1`** giải quyết mâu thuẫn gì ở mức chi phí `$0/tháng`?
* Nếu **chỉ dùng Modal `vLLM`:** Tốn credit `$30/tháng` nếu giữ warm liên tục, và request đầu tiên khi container ngủ phải chờ cold start (dù đã tối ưu bằng GPU Memory Snapshots xuống `~12–15.88s`).
* Nếu **chỉ dùng Cloudflare BYO-LoRA:** Miễn phí `0 ms` cold start trong `10,000 Neurons/ngày`, nhưng Cloudflare không hỗ trợ lượng tử hóa (`NVFP4`/`FP8`/`GGUF`), không hỗ trợ `XGrammar` guaranteed JSON Schema, và giới hạn ở vài base model cũ (`Mistral-7B-v0.2`, `Gemma-2B/7B`, `Llama-2-7B`).
* **Kết hợp cả hai:** Dùng **CF BYO-LoRA** (`Mistral-7B-v0.2`) cho đường Canary/plain extraction **`0 ms` cold start**, và **Modal `vLLM V1 + XGrammar`** (`Qwen3.5-4B` Protected-GDN FP8) cho đường độ chính xác cao (`schema=95.5%`, `tool=1.0`, `792.1 ms` TTFT) ở chi phí `$0/tháng`.

### Câu 84: `[Mid]` Liệt kê các điều kiện kỹ thuật bắt buộc của **Cloudflare Workers AI BYO-LoRA** (`serving/cf_byo_lora_upload.py`) và vì sao `cf-byo-lora` nên chạy `stream: true`?
* **4 điều kiện bắt buộc của Cloudflare Workers AI (2026):**
  1. **Base model nằm trong danh sách hỗ trợ `-lora`:** `@cf/mistral/mistral-7b-instruct-v0.2-lora`, `@cf/google/gemma-2b-it-lora`, `@cf/google/gemma-7b-it-lora`, hoặc `@cf/meta-llama/llama-2-7b-chat-hf-lora` (`Qwen3.5` và `Gemma-4` chưa được hỗ trợ).
  2. **Adapter KHÔNG được lượng tử hóa (unquantized):** Vì GPU của Cloudflare dùng Punica multi-tenant LoRA kernel ghép động lên cùng 1 base model unquantized dùng chung.
  3. **Rank & Dung lượng:** `r <= 32` (dự án dùng `r=16`, `167,832,240` B), tổng gói `< 300 MB`, tối đa `100` adapters/tài khoản.
  4. **Định dạng file:** Phải có `adapter_model.safetensors` (đã kiểm tra bounds ở `cf_byo_lora_upload.py`) + `adapter_config.json` chứa tường minh `"model_type": "mistral"` (hoặc `"gemma"`, `"llama"`).
* **Vì sao khuyến nghị `stream: true` (`STATUS.md`, `LESSONS.md` M6)?** Khi gọi non-streaming trên câu trả lời dài, full completion của `cf-byo-lora` mất `~3.22s – >8s`, dễ vượt trần **`TTFT_TIMEOUT_MS = 8000`** của Worker và làm mở circuit breaker (`OPEN`); trong khi gọi với `--stream` đạt TTFT chỉ **`1,120 ms`** (`HTTP 200`, `auto:distilled` `json_extract`).

### Câu 85: `[Senior]` Phân tích chi tiết các tối ưu hạ tầng trong **`serving/modal_vllm.py`**: CUDA `devel` + `flashinfer-cubin`, `XGrammar` vs `guidance`, và **GPU Memory Snapshots**?
1. **Image `nvidia/cuda:12.9.0-devel-ubuntu22.04` + `flashinfer-cubin` + `ninja`:** `serving/modal_vllm.py` khai báo `"vllm>=0.17.0"` (container live trên Modal giải quyết về `0.34.0`). Ở M8, dùng `debian_slim` khiến `vllm 0.34.0` sập ngay lúc FlashInfer JIT warmup với `RuntimeError: Could not find nvcc`! Chuyển sang image CUDA `devel` có sẵn `nvcc` và cài `flashinfer-cubin`, đồng thời tách 2 Modal Volume: `gw-hf-cache` (`/root/.cache/huggingface`) và **`gw-vllm-compile-cache` v2** (`/root/.cache/vllm_compile`, chứa `VLLM_CACHE_ROOT`, `TORCHINDUCTOR_CACHE_DIR`, `TRITON_CACHE_DIR`, `FLASHINFER_WORKSPACE_DIR`) để không biên dịch lại kernel mỗi lần wake.
2. **`XGrammar` nhanh gấp `2x` `guidance`:** Khi nâng cấp lên `vLLM 0.34.0`, cờ `--structured-outputs-config.backend` dùng `guidance` (không phải `llguidance`) hoặc **`xgrammar`**. Đo thực tế trên `dev.jsonl` ở M9: **`xgrammar` đạt `p50_ttft = 1014.77 ms` so với `2005.71 ms` của `guidance`** (nhanh gấp đôi!).
3. **GPU Memory Snapshots (`enable_gpu_snapshot=True`, `--enable-sleep-mode`):**
   * Trong `@modal.enter(snap=True)`, container load model, warmup base + XGrammar, rồi gọi `POST /sleep?level=1` để chụp snapshot trạng thái VRAM GPU.
   * Khi container wake từ cold start, `@modal.enter()` chỉ cần gọi `POST /wake_up` — cắt thời gian cold start từ **`~118s`** xuống mục tiêu **`~12s`** (đo thực tế **`15.88s`** trên `L4`), còn warm `/health` chỉ **`0.813s`**.

### Câu 86: `[Senior]` Kể tên 3 sự cố thực tế đã xử lý trong `serving/modal_vllm.py` (`_discover_lora_modules`, `MODAL_VLLM_SECRET_NAME`, và `anyio.CancelScope(shield=True)`)?
1. **`_discover_lora_modules` nạp nhầm adapter khác kiến trúc (`LESSONS.md` M6):** Sau khi train Track C `Mistral-7B` lưu chung vào Modal Volume `gw-train-artifacts`, hàm `_discover_lora_modules` quét mọi thư mục `*/final` khiến `gw-modal-vllm` (`Qwen3.5-4B`) chết ngay lúc khởi động: `ValueError: size of tensor a (2560) must match size of tensor b (4096)`. Đã vá bằng cách lọc theo `adapter_config.json` `base_model_name_or_path == cfg["model"]` kèm symlink containment check.
2. **Quên `MODAL_VLLM_SECRET_NAME=gw-modal-vllm-auth` (`LESSONS.md` M8):** Nếu deploy `modal_vllm.py` mà không truyền env `MODAL_VLLM_SECRET_NAME=gw-modal-vllm-auth`, container không gắn `MODAL_VLLM_AUTH_TOKEN`, khiến mọi request từ Gateway bị trả `401`.
3. **Ngắt SSE giữa chừng trong FastAPI/ASGI proxy (`LESSONS.md` M6 Audit):** Khi client đóng kết nối SSE đột ngột, `anyio` ném `CancelledError` làm văng `stream_ctx.__aexit__` trước khi đóng kết nối HTTP pool (`httpx.AsyncClient`) sạch sẽ. Bọc cleanup trong **`anyio.CancelScope(shield=True)`** bảo đảm kết nối luôn được giải phóng an toàn.

### Câu 87: `[Senior]` Phân tích 4 điều kiện cứng của **Promotion Gate** (`gw-cli model promote` / `PATCH /admin/models/:id`) và cách giải quyết lệch ngưỡng `1200 ms` vs `2500 ms`?
* **4 điều kiện bắt buộc trên `eval/held_out.jsonl` (`44` mẫu) để chuyển `candidate` $\to$ `canary` $\to$ `active`:**
  1. `schema_pass_rate >= 0.95` (Student `mv-qwen35-4b-bf16-dpo-fp8-v1` đạt `0.9545`).
  2. `field_f1 >= 0.90 * teacher_field_f1` (đạt `0.863 >= 0.81`, sau M9 đạt `0.8657`).
  3. `abstention_accuracy >= 0.90` (đạt `0.9545`).
  4. `p95_ttft_ms <= PROMOTION_MAX_P95_TTFT_MS` (Staging/Prod đo `2338.82 ms` ở M6 $\to$ `1542.83 ms` ở M9).
* **Bài học đồng bộ `PROMOTION_MAX_P95_TTFT_MS` (`LESSONS.md` M6 Audit):** Mặc định trong code là `1200 ms` (cho same-region), nhưng từ Cloudflare `SIN` gọi xuyên vùng sang Modal `L4` (`us-east`) cần cấu hình `PROMOTION_MAX_P95_TTFT_MS = "2500"`. Trước Audit M6, Admin UI (`FlywheelModels.tsx`) và `gw-cli eval` lại hardcode `1200 ms` ở client gây lệch kết quả! Đã khắc phục bằng cách trả kèm `promotion_max_p95_ttft_ms` trong response JSON của `GET /admin/models` và thêm cờ `--max-p95-ms` cho `gw-cli eval`.

### Câu 88: `[Mid]` **Prompt Registry** (`slug@vN`) và **Experiments** (`prompt_ab`, `model_canary`, `model_shadow`) vận hành như thế nào, và tại sao lệnh rollback đạt thời gian **`< 30s`** (`1,416 ms` đo thực tế)?
* **Prompt Registry (`prompts.ts`, `admin-prompts.ts`):** Mỗi prompt được đăng ký theo cặp `(slug, version)` **bất biến (immutable)** — không sửa đè nội dung `v1` đang chạy mà tạo `v2` mới, dùng trường `is_active` để chỉ định bản mặc định khi header truyền `X-GW-Prompt: <slug>` (hoặc trỏ thẳng `<slug>@v1`).
* **Experiments (`experiments.ts`):**
  * `prompt_ab`: chia traffic theo hàm băm FNV-1a 32-bit không dấu `deterministicBucket("${exp.id}:${requestId}") < traffic_pct` (`% 100` trong `worker/src/experiments.ts:77-84`).
  * `model_canary`: chuyển `traffic_pct` sang Student; nếu Student trả lỗi HTTP hoặc fail `json_schema`, tự động fallback trong cùng request về Teacher.
  * `model_shadow`: trả Teacher cho client và bắn song song bản sao sang Student trong `ctx.waitUntil`.
* **Rollback `< 30 giây` (`RB-04`, đo thực tế `1,416 ms` trên Staging):** Chỉ cần 2 lệnh API nguyên tử trên D1: `gw-cli experiment rollback <EXP_ID>` (đặt `status = 'rolled_back'`, `traffic_pct = 0`) và `gw-cli prompt rollback <SLUG> --to v1` (bật `is_active = 1` cho `v1` trước rồi tắt các bản còn lại), có hiệu lực ngay sau tối đa `15s` isolate TTL cache (hoặc tức thì nếu purge).

### Câu 89: `[Mid]` Mô tả đầy đủ 6 bước của **CI/CD Pipeline** trong `.github/workflows/ci.yml` và `deploy.yml`?
1. **Job 1 — Rust Workspace:** `cargo fmt --check`, `cargo clippy --workspace --all-targets -- -D warnings`, `cargo test --workspace` (`111/111`), kiểm tra không có `openssl-sys`/`native-tls` trong `Cargo.lock`.
2. **Job 2 — Edge Worker Offline (`0` network):** `tsc --noEmit`, `vitest` chạy trên `worker/wrangler.test.jsonc` (`183/183`).
3. **Job 3 — UI, Python, Eval & Ops Offline:** `ui` (`npm test && npm run build`), Wrangler `--dry-run` cho **cả hai** `--env staging` và `--env production` kiểm tra bundle `< 3 MiB` gz, `eval/SHA256SUMS`, `unittest` cho `training` (`48/48`), `serving` (`20/20`), `ops` (`16/16` với `REQUIRE_PYYAML=1`), `bash -n ops/runbook-drills.sh ops/provision-prod.sh` + `--dry-run` cho cả 2 script.
4. **Job 4 — Deploy Staging (nhánh `main`):** `wrangler d1 migrations apply DB --remote --env staging` + `wrangler deploy --env staging`.
5. **Job 5 — Live Regression, Burst, MCP & Load Gates (6 gates):** Tạo Virtual Key tạm bằng `STAGING_ADMIN_TOKEN` (dọn sạch trong `if: always()`), chạy lần lượt đủ **6 staging gates**: (1) `gw-cli health`, (2) `gw-cli eval --stream --route auto:fastest`, (3) `gw-cli burst-test`, (4) `gw-cli mcp-smoke --require-decide`, (5) `gw-cli load-test --mode health-models`, và (6) `gw-cli flywheel auto-judge --dry-run --limit 1`.
6. **Job 6 — Promote Production:** Kích hoạt khi `workflow_dispatch && inputs.deploy_production == true && refs/heads/main` (điều kiện này tự động đặt `EVAL_LIMIT=64` trong Job 5), kiểm tra bindings D1/Vectorize Production khác Staging, chạy remote D1 migrations + `wrangler deploy --env production` **trước**, rồi mới xác minh `/health` và `/admin/overview` trên Production trả `200`.

### Câu 90: `[Senior]` Tại sao job `full_eval=true` (`64/64` mẫu trên `deploy.yml`) từng trượt ở lần đầu (`errors=6`, `schema=0.875`) trong khi push `20` mẫu vẫn xanh, và 3 sửa lỗi nào đã giúp `64/64` đạt `100%`?
* **Nguyên nhân `20` mẫu không phát hiện ra (`LESSONS.md` M6):** `20` mẫu đầu chưa chạm tới nhóm câu abstention ở dòng `55..60` của `eval/dev.jsonl` và chưa đủ dày đặc để làm tràn `8,000 TPM / 30 RPM` của Groq trong 1 phút.
* **3 sửa lỗi triệt để:**
  1. **Sửa misroute `cf-byo-lora` trên `json_extract`:** Chặn `cf-byo-lora` trong `isProviderEligible` (`router.ts:731-747`) khi có `requiresStructuredOrTools` ở mọi route khác `auto:distilled` (vì dù `invokeWorkersAi` có chuyển tiếp `response_format`, Workers AI LoRA binding không đáp ứng strict `json_schema` trên generic route).
  2. **Hạ `strict: false` cho Groq khi gặp nullable optional property & model non-strict:** Các dòng `55..60` (`dev-*-abs-*`) có thuộc tính `type: ["...", "null"]` nằm ngoài `required`, bị Groq `strict: true` từ chối `400` $\to$ `isStrictJsonSchemaCompatible` tự hạ `strict: false` và giao việc hậu kiểm cho Edge `schema-check.ts`.
  3. **Pacing & Retry an toàn trên CI (`--delay-ms 2500 --max-retries 2`):** Cắt tốc độ bắn xuống dưới ngưỡng `30 RPM / 8,000 TPM` của Groq, và chỉ retry lỗi transport hoặc `429`/`502`/`503`/`504` (tuyệt đối không retry `400`).
* **Kết quả đạt được (`STATUS.md`, run `47735572690`):** **`64/64` PASS** (`schema_pass_rate=1.0`, `field_f1=0.9325`–`0.9419`, `p95_ttft_ms=1872.7 ms`, `retries=0`).

### Câu 91: `[Senior]` Tại sao `gw-cli eval --stream` phải tự đo **`first_delta_ms`** phía client thay vì tin header `X-GW-TTFT-Ms`, và những lỗi tinh vi nào của bộ SSE parser trong `gw-cli` đã được vá ở M5?
* **Lý do đo `first_delta_ms` phía client:** Header `X-GW-TTFT-Ms` của Worker được gửi ngay khi upstream trả HTTP response headers hoặc chunk metadata đầu tiên — nhưng với các reasoning model như `openai/gpt-oss-20b` hoặc `gemini-3.5-flash-lite`, model có thể mất `2–6s` suy nghĩ/gửi comment/reasoning trước khi thực sự phát delta `content` hay `tool_calls` đầu tiên! Đo `first_delta_ms` ở client mới phản ánh đúng trải nghiệm người dùng thật.
* **Các lỗi SSE parser đã vá ở M5 Audit (`LESSONS.md`):**
  1. Tách chunk thô bằng `\n` làm gãy các frame SSE nhiều dòng `data:`, kết thúc dòng `\r` đơn lẻ (`\r\n` vs `\r`), hoặc không kiểm tra thiếu `[DONE]` trước EOF.
  2. Bỏ sót SSE error frame chứa `"choices": []` hoặc `tool_calls: [null]`.
  3. Gộp nhầm lỗi HTTP `400` (không retryable) vào retry, hoặc ghi sai provider `"unknown"` khi lỗi transport trước lúc nhận header.
  4. Rò rỉ giới hạn error body: giới hạn drain body lỗi tối đa `1 KiB`.

### Câu 92: `[Staff]` Phân tích lý do `deploy.yml` Gate 2 cấu hình `--max-p95-multiplier 5.0` (`6,000 ms`) khi eval từ GitHub Actions runner trong khi `eval/baseline.json` vẫn giữ `1,200 ms`?
* **Thực nghiệm trên Staging (`LESSONS.md` M5):** Khi chạy `gw-cli eval --route auto:fastest --stream` từ GitHub runner ở Mỹ (`us`) đi qua Cloudflare `gcp:asia-southeast1` (`Singapore`) tới Groq `openai/gpt-oss-20b`, client đo được `schema=1.0`, `field_f1=0.8966`, `errors=0`, nhưng `p50_ttft_ms = 2521.31 ms` và **`p95_ttft_ms = 4353.31 ms`**.
* **Nguyên nhân:** Con số `4,353 ms` không phải do Edge Worker chậm, mà là tổng của: **(a)** RTT xuyên lục địa GitHub US runner $\leftrightarrow$ Singapore Worker, và **(b)** thời gian reasoning preamble của `openai/gpt-oss-20b` trước khi phát `first_delta_ms`.
* **Quyết định kỹ thuật:** Không sửa bậy `eval/baseline.json` (`1,200 ms`) vì file này là chuẩn tham chiếu chung; thay vào đó giữ nguyên `1,200 ms` cho Student Promotion Gate và chỉ truyền `--max-p95-multiplier 5.0` (`6,000 ms` ceiling) cho Gate 2 trên CI runner từ xa.

---

## Phần 8: LLMOps Observability (Langfuse v4 + Grafana Mimir), Load Testing & Runbooks (Câu 93 – 100)

> Ôn lại kiến thức nền: [ADR-005](../../../../edge-llm-gateway/docs/adr/ADR-005-zero-overhead-waituntil-langfuse-grafana-otlp.md) · [07 — LLMOps, Monitoring & CI/CD](../../../../edge-llm-gateway/docs/07-LLMOPS-MONITORING-AND-CICD.md) · [08 — Runbooks & Incidents](../../../../edge-llm-gateway/docs/08-RUNBOOKS-AND-INCIDENTS.md)

### Câu 93: `[Mid]` Theo `ADR-005`, cơ chế **Zero-Overhead Telemetry** dùng `ctx.waitUntil` hoạt động thế nào và Gateway làm gì để không cháy quota `50,000 units/tháng` của Langfuse Cloud Free?
* **Zero-Overhead (`0 ms` client latency):** Sau khi trả response JSON hoặc đóng stream SSE về client, Worker gọi `ctx.waitUntil(Promise.allSettled([...]))` để đẩy song song telemetry tới **D1**, **Langfuse Cloud Free**, và **Grafana Cloud Free** (mỗi HTTP export có timeout `5s`, chỉ log warning đã scrub nếu lỗi).
* **Tối ưu quota `50,000 units/tháng` của Langfuse:**
  1. Mặc định **`LANGFUSE_LOG_CACHE_HITS=false`**: các request `HIT-L1` / `HIT-L2` chỉ gửi metric/log nhẹ về Grafana & D1, **không** đốt unit Langfuse trừ khi đang gắn cờ `experiment` cần đo đạc.
  2. Gửi **1 OTLP Root Generation Span duy nhất** per request thay vì nhiều span con lồng nhau.
  3. Giới hạn payload `< 3.5 MB` (tự động cắt input/output từ `4096` xuống `512` chars nếu vượt ngưỡng) và hỗ trợ `TELEMETRY_SAMPLE_RATE` cho tải cực cao.

### Câu 94: `[Senior]` Sự cố **Langfuse v3 Sunset (`HTTP 410 LANGFUSE_V3_API_REMOVED`)** ngày `2026-11-16` và chi tiết cài đặt chuyển sang **Langfuse v4 OTLP** trong `worker/src/llmops.ts`?
* **Sự cố M7 (`STATUS.md`, `LESSONS.md`):** Khi nạp secrets Langfuse lên Production, `POST /api/public/ingestion` không tạo được bất kỳ trace nào vì Langfuse Cloud đã khai tử API v3 từ `2026-11-16` (`HTTP 410 LANGFUSE_V3_API_REMOVED`), cùng với `GET /api/public/traces` và `/api/public/v2/scores`.
* **Cài đặt Langfuse v4 chuẩn trong `worker/src/llmops.ts`:**
  * **Traces & Generations:** Gửi OTLP HTTP/JSON tới `POST ${LANGFUSE_BASE_URL}/api/public/otel/v1/traces` kèm header bắt buộc **`x-langfuse-ingestion-version: 4`**, `Authorization: Basic ...`, `traceId` 32-hex chuẩn hóa từ `requestId` (chia sẻ chung với Grafana Tempo), và các thuộc tính `langfuse.observation.type="generation"`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `langfuse.session.id`, input/output đã scrub PII.
  * **Scores (`POST /admin/feedback`):** Gửi tới `POST ${LANGFUSE_BASE_URL}/api/public/scores` dùng cùng `traceId` 32-hex.
  * **Kiểm chứng đọc:** Truy vấn qua `/api/public/v2/observations` và `/api/public/v3/scores` (đã xác minh live observations `f18ccda3a1f04a58`, `c113a190c7cf41cc` và scores `0.95`/`0.98`).

### Câu 95: `[Senior]` Tại sao đẩy metrics OTLP từ Cloudflare Workers trực tiếp lên **Grafana Cloud Mimir** ban đầu bị **NoData**, và giải pháp M11 (**Cumulative OTLP + `service.instance.id`**) đã loại bỏ hoàn toàn server Grafana Alloy như thế nào?
* **Nguyên nhân NoData trước M11:**
  1. **Stateless Worker phát `DELTA` (`aggregationTemporality: 1`):** Prometheus/Mimir chỉ hiểu counter đơn điệu tích lũy (`CUMULATIVE`, `aggregationTemporality: 2`); gửi `DELTA` trực tiếp lên Grafana Cloud OTLP Endpoint bị Mimir từ chối (vốn đòi hỏi đặt một server Grafana Alloy chạy `otelcol.processor.deltatocumulative` ở giữa — không khả thi với mục tiêu `$0` serverless).
  2. **Chuẩn hóa tên metric theo đơn vị của Mimir:** Metric `gw_ttft_ms` mang `unit: "ms"` bị Mimir tự động đổi tên thành **`gw_ttft_ms_milliseconds`**, khiến dashboard/alert cũ query `gw_ttft_ms` bị NoData!
* **Giải pháp Zero-NoData ở M11 (`worker/src/llmops.ts`):**
  * Chuyển toàn bộ OTLP counter (`gw_requests_total`, `gw_cache_hits_total`, `gw_hedged_wins_total`, `gw_canary_attempts_total`, `gw_provider_failovers_total`, `gw_rate_limit_429_total`) sang **`aggregationTemporality: 2` (Cumulative)**.
  * Gắn **unique `service.instance.id`** cho mỗi V8 isolate cùng **`isolateStartNano` lazy** làm `startTimeUnixNano` (nhờ vậy `rate()` / `increase()` của Prometheus xử lý chính xác counter reset mỗi khi Cloudflare tạo isolate mới, không bị trùng/nhảy âm series giữa các PoP!).
  * **Đã kiểm chứng live trên `grafanacloud-prom` (zero Alloy):** `gw_requests_total` (`238` series across `32` `service_instance_id`s, sum `4,663`), `gw_cache_hits_total` (`60` series, sum `3,790`), `gw_hedged_wins_total` (`19` series).

### Câu 96: `[Senior]` Kiến trúc **Deep Ops (`GET /admin/health/deep`)**, SSRF-safe `emitIncidentWebhook`, và bộ Dashboard/Alert Rules trên Grafana Cloud gồm những gì?
* **`GET /admin/health/deep` (`worker/src/admin-ops.ts`, M11):** Kiểm tra trực tiếp tình trạng sống của hạ tầng bên dưới: ping D1 thực tế (`d1_ping_ms`: `76 ms` trên Prod, `98–102 ms` trên Staging), trả L0 hit/coalesce stats, `hedged_wins`, isolate router signals (`jitterEmaMs`, `errorEma`), và trạng thái `ENABLE_CRON_AUTO_JUDGE` / `HEDGE_DELAY_MS`.
* **`emitIncidentWebhook` (`worker/src/admin-ops.ts`):** Bắn cảnh báo tự động khi có sự cố nghiêm trọng (kèm cooldown chống bão alert và bộ kiểm tra SSRF `https://:443` chặt chẽ).
* **Grafana Dashboard (`ops/grafana-dashboard.json`, `10` metric panels + `5` row headers = `15` entries) & 6 Alert Rules (`ops/grafana-alerts.yaml`, `GW-01..GW-06`):**
  * `GW-01`: Availability `5xx` (`> 2%` trong 5m).
  * `GW-02` & `GW-03`: Upstream TTFT P95 (`MISS|BYPASS`) và Cache Hit TTFT P95 dùng `gw_ttft_ms_milliseconds` (có NoData guard).
  * `GW-04`: Canary Availability (`gw_canary_attempts_total` tách biệt khỏi `429`).
  * `GW-05`: Provider Failover Spike (`> 30%`).
  * `GW-06`: Rate Limit `429` Burst.

### Câu 97: `[Senior]` Kể lại 3 bài học thực chiến xương máu khi xây dựng và chạy **Load & Stress Test** (`ops/stress_suite.py` `S1–S11`, `gw-cli load-test`, `wrangler tail`)?
1. **Bẫy `_reset_conn()` trên HTTP `4xx` làm sập giả ở `100 VUs` (`LESSONS.md` Cycle-5):** Trong `stress_suite.py`, khi nhận `429` hoặc `402` ở kịch bản `S5`/`S8`, code cũ gọi `_reset_conn()` đóng TCP socket để tạo kết nối mới — gây ra `52` lỗi `TimeoutError`/`Errno 113` do cạn ephemeral port / NAT trên WSL2! Khi **tái sử dụng keep-alive connection cho mọi HTTP `4xx` sạch**, thêm DNS cache và connect jitter/retry, lỗi transport tụt từ `52 -> 0` và `S8` đạt `137.27 RPS`, `S11` (200 VUs) đạt **`269.39 RPS` (`640/640` `200`, `0` errors)**.
2. **Bẫy modulus aliasing trong Chaos Generator `S9` (`LESSONS.md` Cycle-3):** Ban đầu `S9` dùng `idx % 4` trên nhánh `idx % 20 in {18, 19}` (chỉ rơi vào số dư `2, 3`), vô tình bỏ qua hoàn toàn nhánh `0` và `1` nên báo `320/320 200` giả tạo mà không test được ca lỗi `400`/`413`! Phải sửa thành `((idx // 20) * 2 + (slot - 18)) % 4` và kiểm tra chính xác số lượng negative expected (`8/8` `400` + `8/8` `413`).
3. **Bẫy pipe buffering của `wrangler tail` (`LESSONS.md` M5):** Chạy `wrangler tail --format json` qua `subprocess.PIPE` trả về `0` dòng vì `wrangler` tắt/buffer output khi không thấy TTY. Bắt buộc cấp giả lập TTY qua **`pty.openpty()`** và kết thúc bằng **`SIGINT`** để thu trọn JSON events (`836` events ở M11 `S2,S5,S8–S11`).

### Câu 98: `[Senior]` Trình bày quy trình ứng cứu nhanh cho **RB-01 (Bão `429` / `8,000 TPM`)**, **RB-02 (CPU `10 ms` / `Error 1102`)**, và **RB-06 (Chạm trần Free Tier)** trong `docs/08-RUNBOOKS-AND-INCIDENTS.md`?
* **RB-01 (Bão `429` / `8,000 TPM`):** Kiểm tra `/admin/overview` xem circuit breaker đã mở `OPEN` chưa; ép `DEFAULT_ROUTE_MODE=auto:quota` nếu cần; rà soát system prompt có đang đặt timestamp động ở đầu làm mất **Groq Prompt Prefix Caching** không; soi `GET /admin/logs` tìm Virtual Key spam để cấp key giới hạn thấp hơn và `gw-cli key revoke <id>`.
* **RB-02 (Chạm trần `10 ms` CPU / `Error 1102`):** Soi `npx wrangler tail --env production --format json` tìm `outcome: "exceededCpu"`; giữ hoặc siết `MAX_REQUEST_BYTES` (`<= 64 KB`), tắt semantic embedding cho prompt quá dài (`> 2,000` chars), đặt `TELEMETRY_SAMPLE_RATE=0.2` hoặc tạm rỗng secret Langfuse/Grafana; xác minh lại bằng `gw-cli load-test` + `wrangler tail` (`0` `exceededCpu`).
* **RB-06 (Chạm trần Free Tier `>= 85%`):**
  * *Workers AI `10k` Neurons/ngày:* Đặt `ENABLE_SEMANTIC_CACHE=false` để dành Neuron cho `BYO-LoRA` (L1 D1 cache vẫn chạy bình thường).
  * *D1 `100k` writes/ngày:* Hạ `DETAIL_LOG_SAMPLE_RATE=0.25` và giữ `ENABLE_D1_HOURLY_ROLLUPS="false"`.
  * *Langfuse `50k` units/tháng:* Giữ `LANGFUSE_LOG_CACHE_HITS=false`.

### Câu 99: `[Senior]` *(Tổng hợp đa tầng — Ticket Production #1)* — *"Sau khi cấu hình Grafana Cloud và Langfuse v4, Dashboard hiển thị NoData ở các panel counter, log trên Loki vẫn lọt một phần Bearer token sau dấu `\"`, và `X-GW-Session` dạng timestamp Unix `1796574668` bị biến hết thành `"redacted"`"*. Quy trình đối chiếu chéo qua Langfuse/Tempo/Loki và xử lý từng nguyên nhân?
*(Kịch bản tổng hợp đa tầng Observability–Security; xem cơ chế nền ở Câu 64, 65, 94, 95).*
1. **Đối chiếu chéo bằng `traceId` 32-hex & khắc phục Panel Counter NoData trên Grafana Cloud:**
   * *Chẩn đoán:* Lấy `X-GW-Request-Id` từ response lỗi, chuẩn hóa thành `traceId` 32-hex để đối chiếu đồng thời trên Langfuse v4 (`/api/public/v2/observations`), Grafana Tempo và Loki xem trace/log vẫn có nhưng Mimir vắng series; kiểm tra `worker/src/llmops.ts` xem có đang phát OTLP `DELTA` (`aggregationTemporality: 1`) hay panel TTFT đang query sai tên `gw_ttft_ms` thay vì `gw_ttft_ms_milliseconds` (chi tiết Câu 95).
   * *Khắc phục:* Chuyển counter sang **`aggregationTemporality: 2` + `service.instance.id` + `isolateStartNano`**, và đổi PromQL dashboard/`GW-02`/`GW-03` sang **`gw_ttft_ms_milliseconds`**.
2. **Lọt Bearer token sau `\"` trong Loki logs:**
   * *Chẩn đoán & Khắc phục:* Đối chiếu log payload thô trên Loki để xác định lỗi lookahead của `BEARER_RE` khi gặp chuỗi đã `JSON.stringify()` (`\"`) và nhánh `tool_calls` arguments chưa scrub (chi tiết Câu 64). Gỡ lookahead lỗi trong `BEARER_RE` (`worker/src/redact.ts`) và chạy `redactPiiJsonValue` + `redactSecrets` (`Bearer`, `gw_live_`, `gsk_`, `pxy_`, `AQ.`, `sk-`, `pk-lf-`, `AIza`, `nvapi-`, `hf_`, `csk-`, JWT `eyJ...`) **trước** khi serialize JSON gửi Loki *(lưu ý `worker/src/live.ts` không ghi log ephemeral token đã cấp; mẫu `auth_tokens/` nằm ở Rust `gw-core::pii` `RE_AUTH_TOKEN`)*.
3. **`X-GW-Session` `1796574668` bị đổi thành `"redacted"`:**
   * *Chẩn đoán & Khắc phục:* `sanitizeTelemetryIdentifier` áp dụng bộ lọc số điện thoại 10 chữ số lên trường session (chi tiết Câu 65). Giữ nguyên hành vi bảo vệ có chủ đích này và chuẩn hóa client gửi session ID có chữ cái (1–128 printable ASCII không whitespace, ví dụ `"sess-app-01"`) để giữ khả năng lọc chéo session trên Langfuse & Grafana.

### Câu 100: `[Staff]` *(Tổng hợp đa tầng — Ticket Production #2)* — *"Trong đợt stress test hỗn hợp 100–200 VUs, hệ thống tự dưng đánh thức Modal GPU L4 nhiều lần gây tốn credit, một số request `json_schema` trên Groq trả `400`, và `S10` (`/v1/responses` `json_schema`) dính 4 lỗi `502` ngay sau đợt chaos `S9`"*. Quy trình root-cause analysis đa tầng & xử lý triệt để?
*(Kịch bản tổng hợp đa tầng Routing–Hedging–Failover–Stress; xem chi tiết cơ chế từng thành phần ở Câu 17, 19, 22, 23, 27, 97).*
1. **Cô lập 2 nguyên nhân đánh thức Modal GPU ngoài ý muốn dưới tải lớn:**
   * *Chẩn đoán:* Phân tách log theo `X-GW-Route` và `X-GW-Hedged` để phân biệt prewarm nhầm tuyến (`auto:quota` / `auto:decision` `structured_extract`) với speculative hedging (`X-GW-Hedged: true`).
   * *Khắc phục:* Khóa `MODAL_HEALTH_PREWARM` và `warm_until` chỉ cho `auto:distilled` / `explicit` (Câu 27), ánh xạ `structured_extract` về `auto:smart`, đặt `--include-modal` mặc định `False` trong `stress_suite.py`, và đưa `modal-vllm` + `paid-overflow` vào **`NO_HEDGE_PROVIDERS`** trong `worker/src/stream.ts` (Câu 19).
2. **Groq trả `400` với `json_schema`:**
   * *Chẩn đoán & Khắc phục:* Tách lỗi `400` từ `qwen/qwen3.8-27b` (`auto:smart`) và mẫu abstention có nullable property ngoài `required`; kích hoạt `groqModelSupportsStrictJsonSchema()` + `isStrictJsonSchemaCompatible()` để hạ `strict: false` và hậu kiểm tại Edge `schema-check.ts` (Câu 23).
3. **4 lỗi `502` ở `S10` (`/v1/responses` `json_schema`) ngay sau `S9` Chaos (`LESSONS.md` M11):**
   * *Chẩn đoán:* Ngay sau `S9` chaos, `groq`/`gemini` còn trong cooldown `OPEN`, còn `workers-ai`/`cf-byo-lora` bị loại bởi `requiresStructuredOrTools` (Câu 23). Khi `S10` bắn đồng loạt `16` cold miss `/v1/responses` `json_schema`, chuỗi failover bị thu hẹp đâm thẳng vào `custom-openai` (`402`) hoặc làm quá tải burst của `proxyllm` (`4/16` `502`).
   * *Khắc phục:* Đưa `"custom-openai"` xuống sau `proxyllm` trong `FALLBACK_TIER_PROVIDERS` (Câu 17), giữ `MAX_ATTEMPTS = 4` + `15s` `proxyllm` TTFT floor (Câu 22), và trong `S10` của `stress_suite.py` cần **warm sẵn 1 key `json_schema` trước khi bắn batch đồng loạt** để Singleflight/L1 gánh tải (`responses_schema_cold_status=200`, `256/256` `200 OK` pass `--strict`).
