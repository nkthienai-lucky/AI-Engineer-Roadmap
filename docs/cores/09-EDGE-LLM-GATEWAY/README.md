# Giai đoạn 6 — Edge LLM Gateway, Distillation & LLMOps (`edge-llm-gateway`)

> **Mục tiêu:** Thiết kế, tối ưu và vận hành một **Self-Improving Multi-LLM AI Gateway, Distillation Flywheel & LLMOps Platform** hoàn chỉnh ở chi phí **`$0/tháng`**, phục vụ đa giao thức ở biên (Edge) và tự cải tiến chất lượng Student SLM theo vòng lặp khép kín.
> **Trạng thái Live (M1–M11):** Đã kiểm chứng toàn diện trên **Cloudflare Staging** (`2184c8fc`) & **Cloudflare Production** (`3e86ca9d`), **Modal `L4` (`vLLM V1 + XGrammar`)**, **Cloudflare BYO-LoRA**, **Langfuse Cloud v4**, và **Grafana Cloud Free (Mimir / Tempo / Loki)**.

---

## 🧭 Tổng quan Kiến trúc (M1–M11)

`edge-llm-gateway` kết hợp 4 phân hệ tách bạch ranh giới CPU/RAM/GPU nhằm giữ tổng chi phí vận hành ở mức **`$0/tháng`**:

1. **Edge Hot Path (`worker/` — TypeScript trên Cloudflare Workers Free, `gcp:asia-southeast1`):**
   - Bundle gọn nhẹ (`276.44 KiB` / `79.34 KiB` gzip ở M11), khởi động `1 ms`, CPU tải hỗn hợp đạt **`5–6 ms` median** (`0` lỗi `Error 1102` / `exceededCpu`), chịu tải **`269.39 RPS @ 200 VUs`** với `0` lỗi ở kịch bản `S11`.
   - Hỗ trợ đa giao thức: OpenAI (`/v1/chat/completions`, `/v1/responses`, `/v1/embeddings`, `/v1/models`), Anthropic (`/v1/messages`), Decisions/Live (`/v1/decisions`, `/v1/live/token`), **Stateless Streamable HTTP MCP** (`/mcp`, còn `/sse` trả `410 Gone`), và Admin Console SPA qua Wrangler `[assets]`.
   - **1-RTT D1 Auth + Atomic Rate Limit** (`verifyVirtualKeyAndConsumeRateLimit`), **Cache 3 tầng** (L0 Isolate RAM + L1 D1 `exact_cache` / Upstash + L2 Vectorize `@cf/qwen/qwen3-embedding-0.6b` `1024d`) + **Singleflight Coalescing**, **Adaptive Multi-Signal Router** + **Hedged Primary-Pair Racing** (`HEDGE_DELAY_MS=2000`), và Telemetry **`0 ms` overhead** qua `ctx.waitUntil`.
2. **Rust Control Plane & Local Gateway (`crates/` — pure `rustls`, zero `openssl-sys`):**
   - `gw-core`: Canonical NFC/JSON SHA-256 parity với Edge Worker và bộ lọc PII/Secret 2 lớp chuẩn tiếng Việt.
   - `gw-cli`: CLI quản trị keys, prompts, experiments, cache purge, `eval` Regression Gate, `burst-test`, `load-test`, `flywheel export/score/auto-judge`, `model register/promote`, `decide`, `live-token`.
   - `gw-local`: Local Axum server + SQLite micro-batch writer (`50 ms` / `256` cmd) + 64-shard caches + `ArcSwap` + `ring` AVX + `mimalloc`, đạt **`86,143.9 RPS`** (`mixed`, `p50=0.15 ms`).
3. **Data Flywheel, Training & Quantization (`training/` & `serving/` — Python, Local `RTX 5060 8 GB` + Modal `L4 24 GB`):**
   - Sinh `372` SFT + `372` DPO (`removed_held_out=0`), Private MoE Teachers (`Inkling-2-Mini-GSQ-RCO-IQ3_S`, `Qwen3.6-35B-A3B`) qua `llama-server b12611+`.
   - Release training `Qwen/Qwen3.5-4B` BF16 LoRA SFT + DPO (`dpo_lr=2e-6`) + **Offline Merge & Selective Protected-GDN `FP8_DYNAMIC`** (giữ `linear_attn.*`, `lm_head`, `visual.*`, `mtp.*` ở BF16): cắt TTFT **`-58.2%`** (`1897 -> 792.1 ms`) tại `schema=0.9545` (`42/44`), `field_f1=0.8657`, `tool=1.0`, `abstain=0.9545`.
   - **Dual Student Serving (`ADR-004`):** CF Workers AI BYO-LoRA (`Mistral-7B-Instruct-v0.2` `r=16` unquantized, `0 ms` cold start) song song với Modal `vLLM V1 + XGrammar + GPU Snapshots` (`~12–15.88s` wake).
4. **LLMOps, CI/CD & Runbooks (`ops/`, `ui/`, `.github/workflows/`):**
   - Langfuse v4 OTLP (`/api/public/otel/v1/traces` + `/api/public/scores`), Grafana Cloud Mimir cumulative counters (`aggregationTemporality: 2` + `service.instance.id`, zero Alloy) + Tempo + Loki, dashboard `edge-llm-gateway-llmops` (`10` metric panels + `5` row headers, `15` entries trong `ops/grafana-dashboard.json`) + `GW-01..06` alerts, `stress_suite.py` (`S1–S11`), và GitHub Actions Eval Regression Gate (`64/64` pass).

---

## 📚 Bộ Câu hỏi Phỏng vấn & Tài liệu Tham chiếu

| Tài liệu | Nội dung chính | Liên kết |
|---|---|---|
| **100 Câu hỏi Thực chiến Giai đoạn 6** | **Bộ 100 Q&A từ Junior đến Staff đối chiếu số đo thật M1–M11** | [01-interview-qa.md](01-interview-qa.md) |
| **Repo Tổng quan (`edge-llm-gateway`)** | Kiến trúc khép kín, bảng Free Tier 12/2026, Quick Start, CLI | [edge-llm-gateway/README.md](../../../../edge-llm-gateway/README.md) |
| **Trạng thái & Số liệu Verified (`STATUS.md`)** | Kết quả đo live M1–M11, Staging/Prod URLs, Open/Next Steps | [edge-llm-gateway/STATUS.md](../../../../edge-llm-gateway/STATUS.md) |
| **Nhật ký Sự cố & Bài học (`LESSONS.md`)** | Toàn bộ lỗi production, root cause và cách sửa từ M1–M11 | [edge-llm-gateway/LESSONS.md](../../../../edge-llm-gateway/LESSONS.md) |
| **01 — PRD & Scope** | Bài toán benchmark JSON Extraction/Tool-Calling, non-goals | [01-PRD-AND-SCOPE.md](../../../../edge-llm-gateway/docs/01-PRD-AND-SCOPE.md) |
| **02 — System Architecture** | Ranh giới TS/Rust/Python/UI, ngân sách `10 ms` CPU, bảo mật | [02-ARCHITECTURE.md](../../../../edge-llm-gateway/docs/02-ARCHITECTURE.md) |
| **03 — Data Model** | DDL D1 (`0001..0006`, kèm `0007_perf_indexes.sql` trong `worker/migrations/`), Vectorize 5 metadata indexes, Upstash | [03-DATA-MODEL.md](../../../../edge-llm-gateway/docs/03-DATA-MODEL.md) |
| **04 — API & MCP Spec** | Hợp đồng `/v1/*`, `/mcp`, `/admin/*`, headers `X-GW-*` | [04-API-AND-MCP-SPEC.md](../../../../edge-llm-gateway/docs/04-API-AND-MCP-SPEC.md) |
| **05 — Routing, Cache & Failover** | Smart Router, EWMA, Hedging, Circuit Breaker, L0/L1/L2 Cache | [05-ROUTING-CACHE-AND-FAILOVER.md](../../../../edge-llm-gateway/docs/05-ROUTING-CACHE-AND-FAILOVER.md) |
| **06 — Distillation, LoRA & Quantization** | Flywheel, 3 Tracks, QLoRA/DPO, Protected-GDN FP8, Promotion Gate | [06-DISTILLATION-LORA-QUANTIZATION.md](../../../../edge-llm-gateway/docs/06-DISTILLATION-LORA-QUANTIZATION.md) |
| **07 — LLMOps, Monitoring & CI/CD** | SLIs/SLOs, `ctx.waitUntil`, Langfuse v4, Grafana OTLP, GitHub Actions | [07-LLMOPS-MONITORING-AND-CICD.md](../../../../edge-llm-gateway/docs/07-LLMOPS-MONITORING-AND-CICD.md) |
| **08 — Runbooks & Incidents** | Quy trình ứng cứu sự cố thực chiến `RB-01` .. `RB-06` | [08-RUNBOOKS-AND-INCIDENTS.md](../../../../edge-llm-gateway/docs/08-RUNBOOKS-AND-INCIDENTS.md) |
| **09 — Model & Hardware Research** | Khảo sát pool 12/2026, `RTX 5060` Blackwell, `llama-server b12611+` | [09-MODEL-AND-HARDWARE-RESEARCH.md](../../../../edge-llm-gateway/docs/09-MODEL-AND-HARDWARE-RESEARCH.md) |
| **10 — Production Completion Spec** | Kế hoạch hoàn thiện M5–M7 live CI/CD, Modal L4 & Observability | [10-PRODUCTION-COMPLETION-SPEC.md](../../../../edge-llm-gateway/docs/10-PRODUCTION-COMPLETION-SPEC.md) |
| **ADR-001 .. ADR-006** | 6 quyết định kiến trúc cốt lõi (Dual-Lang, D1 Cache, Atomic RL, Dual Student, Zero-Overhead Telemetry, Late-2026 Pool) | [docs/adr/](../../../../edge-llm-gateway/docs/adr/) |
