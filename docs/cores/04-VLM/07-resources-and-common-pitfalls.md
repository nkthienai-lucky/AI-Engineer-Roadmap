# Tài nguyên & Lỗi thường gặp (GĐ4)

> **Mục tiêu:** Danh sách tài nguyên học VLM chính thức từ roadmap (giữ nguyên toàn bộ link) + 3 lỗi thường gặp được mở rộng chi tiết: nguyên nhân, dấu hiệu nhận biết và cách khắc phục cụ thể khi chạy VLM local.
> Nguồn mở rộng từ: [04-VLM](README.md)

---

## Tài nguyên (giữ nguyên từ nguồn)

| Tài nguyên | Nội dung | Link |
|---|---|---|
| **HF Community CV Course — chương VLM** | Giới thiệu VLM, learning strategies | [hf.co/learn/computer-vision-course/en/unit4/multimodal-models/vlm-intro](https://huggingface.co/learn/computer-vision-course/en/unit4/multimodal-models/vlm-intro) |
| **Intro to Visual-Language Modeling** (notebook hands-on) | ViT → CLIP → VLM, tự code | [jpoberhauser.github.io/vision_language_course](https://jpoberhauser.github.io/vision_language_course/) |
| **OpenCV VLM Bootcamp** | Thực hành Qwen2.5-VL, caption, detect | [opencv.org/university/vision-language-model-bootcamp](https://opencv.org/university/vision-language-model-bootcamp/) |
| **Hugging Face SmolVLM course** | VLM nhỏ, chạy local/CPU | [hf.co/learn/smol-course/en/unit3/1](https://huggingface.co/learn/smol-course/en/unit3/1) |
| **nanoMFM** (EPFL) | VLM từ scratch (nâng cao) | [nano-mfm.epfl.ch](https://nano-mfm.epfl.ch/) |

**Thứ tự học gợi ý:** HF Community CV Course (nắm khái niệm) → SmolVLM course (thực hành model nhẹ — hợp với project GĐ4) → Intro to Visual-Language Modeling notebook (tự code ViT→CLIP→VLM, demo Colab cho LoRA ở file 05) → OpenCV VLM Bootcamp (nâng cao với Qwen2.5-VL) → nanoMFM (chỉ khi muốn build VLM từ scratch — nâng cao).

**Cách dùng tài nguyên theo tuần:** Tuần 12 đọc HF Community CV Course + notebook Intro to Visual-Language Modeling (phần ViT/CLIP); Tuần 13 xong phần VLM của notebook + SmolVLM course unit 3 rồi OpenCV Bootcamp cho Qwen2.5-VL; Tuần 14 quay lại notebook cho phần fine-tune LoRA nếu có sức. nanoMFM là tài liệu tự chọn ngoài lộ trình — chỉ dành cho ai muốn đi sâu hướng nghiên cứu.

## 3 lỗi thường gặp (mở rộng chi tiết)

Ba lỗi dưới đây là thứ khiến người mới **mất hàng giờ debug** hoặc thất vọng với VLM ngay từ project đầu. Mỗi lỗi được trình bày theo cùng format: dấu hiệu nhận biết → nguyên nhân → cách khắc phục cụ thể, kèm code mẫu và ma trận quyết định nhanh để tra cứu khi làm project GĐ4.

### 1. Chạy VLM 7B+ trên CPU → quá chậm

**Dấu hiệu:** mỗi câu trả lời mất 2–5 phút, hoặc RAM bị đẩy lên 16–32GB rồi swap đĩa ầm ầm, máy đơ. Nguyên nhân: tham số tỷ lệ với tốc độ — 7B tham số ở fp16 cần ~14GB chỉ để chứa weight, và CPU phải nhân ma trận cho **hàng nghìn token** (visual token chiếm phần lớn) mỗi lượt sinh.

**Cách khắc phục:**

- Dùng model **2–3B quantized**: `SmolVLM2-2.2B` (CPU OK) hoặc `Qwen2.5-VL-3B`; quantize 4-bit/8-bit qua `bitsandbytes` (GPU) hoặc `llama.cpp`/GGUF (CPU) — giảm ~4× RAM và tăng tốc đáng kể.
- Giảm sinh output: `max_new_tokens=128`, và **resize ảnh** (lỗi 2) để giảm số visual token.
- Chấp nhận trade-off: model nhỏ kém hơn model lớn một chút — nhưng project GĐ4 chỉ cần **đúng trên ảnh test** và **latency < 15s/ảnh**, không cần model mạnh nhất.

```python
# Nạp quantized 4-bit (GPU) hoặc dùng torch_dtype=float32 + resize ảnh cho CPU
model = AutoModelForImageTextToText.from_pretrained(
    "HuggingFaceTB/SmolVLM2-2.2B-Instruct", torch_dtype="auto"
)
```

### 2. Quên resize ảnh → tốn RAM/VRAM vô ích

**Dấu hiệu:** ảnh chụp điện thoại 12MP (4000×3000) đưa thẳng vào model → RAM/VRAM tăng vùn vụt, inference chậm hơn nhiều dù model chỉ nhìn ở ~448px. Nguyên nhân: visual token **tỷ lệ với diện tích ảnh** — ảnh càng lớn, số patch/token càng nhiều, attention cost tăng **bình phương** số token; trong khi đó model resize về input size cố định anyway → phần lớn chi tiết bị bỏ phí.

**Cách khắc phục:**

- **Resize trước khi inference**, giữ tỷ lệ khung hình, dài cạnh ~768–1024px là sweet spot cho hầu hết task (đọc chữ nhỏ thì crop vùng cần đọc rồi phóng to riêng).
- Dùng `PIL` chuẩn hóa ngay khi load ảnh — thành thói quen như chuẩn hóa token khi làm text.

```python
from PIL import Image

img = Image.open("photo_4000x3000.jpg")
img.thumbnail((1024, 1024))   # giữ tỷ lệ, dài cạnh ≤ 1024 — giảm ~15× số pixel
```

Với model hỗ trợ **dynamic resolution** (Qwen2.5-VL), vẫn nên resize hợp lý — model tự xử lý tốt hơn với ảnh "vừa đủ" hơn là ảnh 12MP ném thẳng vào.

### 3. Kỳ vọng VLM đếm chính xác đối tượng / đọc chữ nhỏ

**Dấu hiệu:** "có bao nhiêu con chim?" trả lời sai dù ảnh rõ; đọc số hóa đơn bị lệch 1–2 chữ số nhưng model vẫn trả lời **rất tự tin** (hallucination) — nguy hiểm nhất vì sai mà trông như đúng. Nguyên nhân sâu: VLM sinh text theo xác suất dựa trên biểu diễn thống kê của patch (xem chi tiết ở [03 — Kiến trúc VLM](03-vlm-architecture.md)) — nó **kể lại những gì "nghe hợp lý"**, không phải đo lường hay nhận diện ký tự.

**Cách khắc phục — thiết kế sản phẩm phù hợp:**

- **Đếm:** dùng detector (YOLO, OWL-ViT) đếm, VLM chỉ mô tả/kết luận. Không đưa VLM vào luồng đếm quan trọng (kho, kiểm kê).
- **Đọc chữ nhỏ:** pipeline OCR (Tesseract/PaddleOCR) + VLM cho ngữ cảnh; luôn hiển thị **ảnh gốc cạnh kết quả** để người dùng soát; bắt buộc human-in-the-loop với dữ liệu tài chính.
- **Prompt phòng thủ:** thêm "nếu không chắc, trả lời 'không xác định được'" — giảm mạnh hallucination (xem [04 — Thực hành & Prompt](04-vlm-practice-and-prompting.md)).

**Ma trận nhanh:** đếm → detector; chữ nhỏ/số liệu → OCR + validate; câu hỏi mở về ảnh → VLM; nghiệp vụ bắt buộc đúng 100% → không dùng VLM một mình.

## Bài học từ project `vision-assistant` (2026-11-30)

Những lỗi dưới đây chỉ lộ ra khi chạy thật trên GPU và deploy, không lộ ra trong unit test:

1. **Model "suy nghĩ" ăn hết `max_tokens` → JSON bị cắt.** gemma4/qwen3.5 tiêu 1.000–3.500 token cho phần thinking. Với `max_tokens` 256–1024 output bị cắt giữa chừng. Cách làm: đặt ngân sách đủ lớn (5120) và **kiểm tra `done_reason == "length"`** để trả lỗi rõ (`output_truncated`) thay vì "JSON không hợp lệ".
2. **Grammar JSON phải ép đủ khoá.** Chỉ đưa schema lỏng thì model tự đặt khoá lạ (`invoice_no_`). Cách làm: mọi khoá đều `required` (cho phép `null`) + `additionalProperties: false`.
3. **Đo VRAM bằng `nvidia-smi`, không tin `size_vram` của Ollama** (báo 373 MB cho model 5 GB). Preflight chỉ được giải phóng model **của chính mình** — GPU dùng chung với tiến trình khác.
4. **OCR làm bước "đối chiếu" phải chỉ gắn cờ khi mâu thuẫn.** glm-ocr sai dấu tiếng Việt nhiều hơn VLM; so khớp chặt khiến mọi ảnh bị gắn cờ. So tên ở mức bỏ dấu, chỉ cờ tiền tệ khi OCR thấy tiền tệ **khác**.
5. **OCR → LLM không phải lúc nào cũng tốt hơn VLM một mình:** đo được 81.4% so với 95.7%, chậm gấp đôi. Lỗi OCR đi thẳng vào LLM và bố cục mất trước khi LLM nhìn thấy.
6. **Thời gian chờ phải tách theo từng bước.** OCR (120 s) và VLM (420 s) có timeout riêng và mã lỗi ổn định (`ocr_timeout`, `vlm_timeout`…); proxy dev phải chờ lâu hơn gateway, nếu không UI báo lỗi chung chung trong khi gateway vẫn đang chạy.
7. **Deploy cloud GPU:** loại GPU rẻ có thể hết chỗ (L4 trên Modal treo vô hạn) → khai báo danh sách dự phòng (L4 → A10G → T4). Bake weights vào image, mở cổng trước rồi nạp model ở luồng nền: `/health` lên sau ~18 s, lượt đầu chờ nạp weights ~110 s. Proxy web của Modal cắt ở 150 s, nên client phải theo redirect hoặc có timeout riêng.
8. **Demo công khai phải chặn chi phí và lộ token.** Ban đầu chỉ nhận id ảnh mẫu (server tự đọc ảnh); sau đó mở upload PNG/JPEG/WEBP/PDF ≤ 8 MB nhưng token GPU vẫn chỉ nằm ở Worker, có giới hạn theo IP + trần theo ngày (trang PDF scan cũng tính vào trần).
9. **Đo từng bước trước khi tối ưu.** Gửi đúng request tới Ollama và đọc `load_duration` / `prompt_eval_*` / `eval_*`: decode chiếm phần lớn (60% là "suy nghĩ" ẩn), prefill ảnh < 1.5 s, overhead gateway ~3%, nạp lạnh 46 s. Tốc độ decode đã gần trần băng thông VRAM, nên chỉ còn cách **sinh ít token hơn**.
10. **Tắt suy luận chỉ an toàn khi có lưới an toàn.** `think:false` nhanh ~2.5 lần nhưng đọc sai tổng tiền và bỏ trống MST mà validator không phát hiện. Thiết kế tốt hơn: đọc nhanh → OCR đối chiếu → chỉ đọc lại có suy luận khi có cờ (p50 13.4 s → 7.3 s, độ chính xác giữ nguyên).
11. **Hai model cùng thường trú phụ thuộc thứ tự nạp.** gemma4 + glm-ocr vừa 7.8/8 GB nếu nạp VLM trước; nạp OCR trước thì Ollama ước lượng VLM không vừa và gỡ OCR. Preflight VRAM cũng phải biết model của mình đã nằm sẵn, nếu không sẽ gỡ và nạp lại mỗi request.
12. **Chạy hai model song song trên một GPU chậm hơn tuần tự** (decode 182 → 34 token/s) — tranh băng thông bộ nhớ.
13. **Cold start trên cloud có hai bẫy ẩn:** filesystem tải lười làm lượt suy luận đầu đọc weights rất chậm (prefill 6.8 token/s) → đọc tuần tự weights vào page cache trước; GPU cũ (T4) phải JIT-compile kernel CUDA ở lượt đầu → chạy thử một ảnh nhỏ trước khi mở cổng và lưu `CUDA_CACHE_PATH` trên volume (cold start lần sau 162 s → 29 s).
14. **`keep_alive` của Ollama:** chuỗi `"-1"` bị từ chối (HTTP 400); dùng số hoặc chuỗi có đơn vị (`"-1m"`).
15. **Model API khác nhau ở chi tiết, nên để chúng thành cấu hình.** Cùng chuẩn OpenAI nhưng host khác nhau ở `max_tokens` vs `max_completion_tokens`, có nhận `temperature` / `reasoning_effort` hay không, mức hỗ trợ `json_schema`. Thăm dò endpoint trước (`/models` + một request nhỏ cho từng tham số) rồi mới chạy eval; trên host đã thử, `reasoning_effort` được nhận nhưng không có tác dụng.
16. **Model "ngoan" hơn làm lộ mâu thuẫn trong spec.** Prompt nói "không in thì null" nhưng schema bắt buộc `currency`; gemma4 tự suy ra VND, model API làm đúng chữ nên trả null → tụt 5 điểm. Sửa ở prompt (quy tắc rõ ràng), không sửa ở ground truth, và chạy lại cả model cũ để chắc không làm nó kém đi.
17. **Gửi ảnh lên API là quyết định bảo mật, không phải chi tiết kỹ thuật:** chặn ở gateway theo `privacy_mode` trước khi có byte nào rời máy, key chỉ nằm trong env/secret, lỗi trả về không được chứa key (có test), và đổi key nếu nó từng bị dán vào chat.
18. **Bộ ảnh tổng hợp chỉ là smoke test.** Ground truth chính xác nhưng render sạch dễ hơn ảnh thật — không báo cáo 95.7% như chất lượng thật.
19. **"Mang API của bạn" trên server công khai là SSRF cho tới khi chứng minh ngược lại.** Cho người lạ nhập URL thì server sẽ gọi tới địa chỉ họ chọn. Chặn từ gốc: chỉ https:443, không userinfo/query, từ chối tên nội bộ và mọi IP riêng/loopback/link-local/CGNAT/NAT64/6to4, kiểm cả IP literal lẫn từng địa chỉ DNS trả về (resolver tự viết), không theo redirect, và bật tính năng bằng cờ riêng. Key đi một chiều: không serialize ngược, `Debug` che, lỗi và log không chứa key (có test).
20. **Số trong JSON là cách tệ để gửi byte.** Mảng số phình ~4 lần và tốn CPU ở edge; base64 nhỏ hơn và rẻ hơn. Nhận dạng định dạng tệp bằng byte đầu ở server, không tin MIME của client.
21. **Thử bằng đường người dùng thật, không chỉ bằng test.** Gọi API thẳng lúc GPU nguội làm lộ lỗi mà UI (đã đánh thức GPU trước) không gặp; một lượt chạy dài còn làm các lượt sau báo "GPU bận". Ghi lại giới hạn thay vì tuyên bố "chạy ổn".
22. **Đánh thức tài nguyên ngủ trước khi gửi việc.** Gửi thẳng một phân tích vào container GPU đang ngủ khiến proxy bỏ cuộc sau ~128 s trong khi việc vẫn chạy ngầm, nên các lượt sau báo GPU bận. Gọi `/health` chờ sẵn sàng rồi mới gửi việc; cuộc gọi lạnh sau đó thành công trong 40 s.
23. **PDF: đọc lớp chữ trước, OCR chỉ cho trang scan.** PDF số gần như miễn phí (40 trang trong 5.3 s, 0 OCR), trang scan ~3 s/trang. Kiểm từng trang, render trang kế tiếp trong lúc OCR trang này, và chặn số trang scan tối đa **trước khi làm gì** (31 trang scan bị từ chối ngay).
24. **Việc dài phải là job có tiến độ, không phải một request treo.** Tạo job, hỏi tiến độ, lấy kết quả, xoá được; ghi rõ job nằm trong bộ nhớ nên mất khi khởi động lại, và một GPU làm một việc một lúc nên lượt tương tác khác sẽ bị từ chối trong lúc đó.
25. **File stub trong test có thể che thư viện chuẩn.** Một stub tên `inspect.py` che mất `inspect` của Python, mọi lời gọi helper đều lỗi và thông báo lại là "invalid_pdf" gây hiểu nhầm. Đặt tên stub không trùng stdlib, và nghi ngờ thông báo lỗi quá chung chung.
26. **Stub tạo bằng biến môi trường giúp test code phụ thuộc thư viện nặng.** Logic PDF test được dù máy không cài PyMuPDF; nhưng đó chưa phải bằng chứng cho phần render thật, nên ghi rõ phần chưa kiểm.
27. **Test giao diện bằng trình duyệt thật.** Điều khiển Chromium headless trên URL công khai (11/11 bước, kèm mobile 390 px và dark mode, đọc log console) bắt được lỗi mà unit test không thấy. Dùng so khớp chính xác khi chọn nút (so khớp `startsWith` bấm nhầm nút chuyển chế độ và tắt mất consent) và viết bước kiểm idempotent. Playwright bundled có thể thiếu thư viện hệ thống (`libnspr4`); giữ sẵn trình duyệt headless dự phòng.
28. **Đừng giữ bí mật trong thư mục tạm.** File key trong scratch bị xoá giữa phiên; khi cần key thì hỏi lại người dùng, đừng dựa vào bản sao. Key đã dán vào chat thì đổi.
29. **Shell: tránh các bẫy nhỏ tốn thời gian.** `pkill -f` có thể khớp chính dòng lệnh shell của bạn (thoát 144), dùng `pgrep -x` hoặc PID; base64 lớn truyền làm tham số `curl` gây "Argument list too long", hãy đưa qua stdin.
30. **Cho một lượt review đối kháng chạy trước khi deploy.** Một reviewer riêng (model mạnh, chỉ đọc) tìm ra 12 vấn đề trong tính năng đọc cả PDF mà test tự viết không bắt được: kho job đầy chặn mọi người 30 phút, job dài chiếm GPU của request tương tác, trạng thái UI kẹt khi đổi chế độ, guard SSRF thiếu vài dải IPv6 và quên proxy từ môi trường. Chia việc song song (viết docs, rà chữ cũ, review code) và để người điều phối tự kiểm lại từng phát hiện với code trước khi sửa.
31. **Đo mọi giới hạn bằng burst thật.** Binding Rate Limiting của Cloudflare không chặn trong phép đo (12 request song song tới endpoint giới hạn 6/phút, không cái nào bị 429); giới hạn đã nằm trong cấu hình nhiều ngày mà không ai biết nó vô tác dụng. Thay bằng bộ đếm D1 theo IP-theo-phút rồi đo lại: 12 burst -> 6 qua, 6 bị 429.
32. **Nhường tài nguyên dùng chung phải có tín hiệu, không phải khe thời gian.** Job dài nghỉ 400 ms giữa các trang không giúp request tương tác (vẫn bị từ chối). Cờ "có người đang chờ" + chờ có hạn mới đủ; kiểm bằng phép đo có request cạnh tranh.
33. **Khảo sát engine OCR trước khi tối ưu.** Trên 20 ảnh tổng hợp: rapidocr đọc số tốt (2.7 s CPU) nhưng làm rụng dấu tiếng Việt; easyocr giữ dấu (19/20) nhưng chậm gấp ~4 và sai ngày/tổng; không cái nào thay được glm-ocr cho tên có dấu. Nếu chữ có dấu là yêu cầu cứng, đo cả "có dấu" lẫn "bỏ dấu" để thấy sự khác nhau.
34. **Lỗi im lặng đã biết thì thêm tín hiệu rẻ.** Cảnh báo khi tên model đọc và OCR chỉ khác nhau ở dấu bắt được lỗi "BÃY" mà trước đó không cờ nào bắt; chọn cảnh báo nhẹ vì OCR cũng sai dấu.

## Liên kết

- [03 — Kiến trúc VLM](03-vlm-architecture.md) — lý thuyết đằng sau lỗi số 3
- [04 — Thực hành & Prompt](04-vlm-practice-and-prompting.md) — prompt phòng thủ, kỳ vọng hợp lý
- [06 — Project "Trợ lý ảnh"](06-project-vision-assistant.md) — tránh 3 lỗi trên khi làm project GĐ4
- [08 — 100 Câu hỏi Thực chiến & Phỏng vấn VLM](08-interview-qa.md) — 100 câu hỏi phỏng vấn 4 bậc & sự cố `vision-assistant`
