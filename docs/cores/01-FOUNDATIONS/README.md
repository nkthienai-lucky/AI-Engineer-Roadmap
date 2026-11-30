# Giai đoạn 1 — Nền tảng GenAI & Prompting (Tuần 1–3)

> **Mục tiêu:** Hiểu GenAI là gì, gọi được LLM API thành thạo, viết prompt tốt, deploy demo đầu tiên.
> **Đầu ra:** Chatbot CLI + 1 demo Gradio deploy công khai (Render free).

> ⚠️ **Cập nhật 2026-11:** HF Spaces **không còn free cho Gradio/Docker** (free chỉ còn Static Space; tạo Gradio Space trả `402 Payment Required`). Dùng **Render free** thay thế — cùng code Gradio, chỉ khác nền tảng. Đã verify với chatbot GĐ1: **https://chatbot-cli.onrender.com/**. Xem [07-DEPLOYMENT](../07-DEPLOYMENT/README.md).

---

## 📖 Danh sách bài học chi tiết

| File | Nội dung |
|---|---|
| [01-python-git-rest-api.md](01-python-git-rest-api.md) | Tuần 1: Python thành thạo, Git workflow, REST API & JSON |
| [02-genai-concepts-token-context.md](02-genai-concepts-token-context.md) | Tuần 2: Token, Context Window, Sampling & 3 ranh giới |
| [03-prompt-engineering.md](03-prompt-engineering.md) | Tuần 2: 4 kỹ thuật prompt cốt lõi & Structured output |
| [04-local-models-ollama-api.md](04-local-models-ollama-api.md) | Tuần 3: Chạy model local với Ollama & OpenAI-compatible API |
| [05-project-chatbot-cli.md](05-project-chatbot-cli.md) | Hướng dẫn xây dựng Project Chatbot CLI + Demo Gradio |
| [06-resources-and-common-pitfalls.md](06-resources-and-common-pitfalls.md) | Tài nguyên học tập & 4 lỗi thường gặp của người mới |
| [07-interview-qa.md](07-interview-qa.md) | **Bộ 100 câu hỏi phỏng vấn & bài toán thực chiến GĐ1** (từ nền tảng đến production) |

---

## 🎓 Nội dung cần học

### Tuần 1 — Nền tảng kỹ thuật
- Python thành thạo: function, class, async/await cơ bản, virtualenv/uv
- Git: commit, branch, PR
- REST API + JSON: gọi API từ Python (`requests`/`httpx`)
- Kiến trúc 1 lời gọi LLM: `prompt → model → completion`, streaming là gì

### Tuần 2 — GenAI overview + Prompting
- LLM là gì, token là gì, context window, temperature/top-p
- Phân biệt: LLM / chat model / embedding model / VLM
- Prompt engineering: zero-shot, few-shot, chain-of-thought, structured output (JSON mode)
- Ranh giới: hallucination, cutoff kiến thức, không có bộ nhớ dài hạn

### Tuần 3 — Làm việc với model local & API
- Cài **Ollama**, chạy model local (Qwen2.5-1.5B, Llama-3.2-3B)
- API kiểu OpenAI-compatible (`base_url` trỏ về Ollama)
- Xây chatbot CLI có streaming + history
- Deploy demo lên Render free (Gradio) — có URL public

---

## 📚 Tài nguyên

| Tài nguyên | Dùng để | Link |
|---|---|---|
| **Generative AI for Everyone** (Andrew Ng) | Tổng quan, không code | [deeplearning.ai/courses/generative-ai-for-everyone](https://www.deeplearning.ai/courses/generative-ai-for-everyone) |
| **Hugging Face LLM Course** (chương 1–3) | NLP + tokenization cơ bản | [huggingface.co/learn/nlp-course](https://huggingface.co/learn/nlp-course) |
| **Prompt Engineering Guide** | Kỹ thuật prompt (tham khảo khi cần) | [promptingguide.ai](https://www.promptingguide.ai/) |
| **Ollama** | Chạy model local | [ollama.com](https://ollama.com/) |
| **Gradio** | UI demo nhanh | [gradio.app](https://www.gradio.app/) |
| **OpenAI API docs** (đọc mục Chat Completion) | Hiểu chuẩn API industry | [platform.openai.com/docs](https://platform.openai.com/docs/) |

---

## 🛠️ Project GĐ1 — "Chatbot CLI + Demo"

**Yêu cầu:**
1. CLI chatbot Python: nhập câu hỏi → in streaming câu trả lời, giữ lịch sử hội thoại
2. Chạy được với cả 2 backend: Ollama local **và** API thật (đổi 1 dòng config)
3. Chế độ "hệ thống" (system prompt) tùy chỉnh được
4. Deploy 1 phiên bản web lên **Render free** (Gradio) — có URL public *(HF Spaces đã hết free cho Gradio từ 2026 — dùng Render)*

**Tiêu chí hoàn thành (DoD):**
- [x] `python chat.py` chạy được, stream mượt — ✅ chạy lại 2026-11-30 với Ollama `qwen3.5:9b`, có nhớ ngữ cảnh giữa các lượt
- [x] Đổi model/backend không phải sửa code logic — ✅ đã chạy Ollama, xkiro và Vilao chỉ bằng đổi env var
- [x] Demo URL hoạt động, gửi được cho bạn bè xem — ✅ https://chatbot-cli.onrender.com (kiểm tra 2026-11-30; backend LLM do `LLM_*` trên Render quyết định, có thể đổi mà không deploy lại code)
- [x] README có ảnh screenshot + hướng dẫn chạy — ✅ `chatbot-cli/README.md` + `docs/screenshot.png` (chụp từ demo live)

---

## ⚠️ Lỗi thường gặp
- Prompt dài dòng lan man → học cách viết prompt ngắn, có role, có ví dụ output
- Không xử lý streaming → UX tệ, học `stream=True` sớm
- Hard-code API key trong code → dùng env var từ đầu
- Chỉ dùng API cloud, ngại local → phải cài Ollama để hiểu model chạy thế nào (RAM, VRAM, tốc độ)

---

## 🔗 Chuyển tiếp
Xong GĐ1 → bạn đã "dùng được" GenAI. GĐ2 ([02-LLM-INTERNALS](../02-LLM-INTERNALS/README.md)) sẽ trả lời câu hỏi *"bên trong cái API đó là gì?"*
