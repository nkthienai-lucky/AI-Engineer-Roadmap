# 100 Câu hỏi Thực chiến & Phỏng vấn AI Engineer — Giai đoạn 4 (VLM & Multimodal)

> Bộ 100 câu hỏi và câu trả lời thực chiến dành cho **AI Engineer / Multimodal Systems Engineer / Applied VLM Developer**, tập trung vào **nền tảng thị giác (ViT, CLIP), kiến trúc VLM, trích xuất dữ liệu có cấu trúc, Multimodal RAG & Hybrid OCR, tối ưu GPU/VRAM/Cold Start, bảo mật Gateway (BYOK SSRF, Privacy)** và đối chiếu nghiêm ngặt với số liệu đo đạc thực nghiệm từ dự án **`vision-assistant`**.

---

## 🎯 Khung Tiêu chuẩn Đánh giá 4 Bậc Ứng viên (Candidate Leveling Rubric)

| Bậc Năng Lực (Level) | Mục Tiêu & Tiêu Chí Đánh Giá (Expectation) | Yêu Cầu Đối Với Câu Trả Lời | Red Flags (Dấu hiệu Trượt Ngay) |
|---|---|---|---|
| **Junior AI Engineer** *(Pass)* | Nắm vững luồng VLM cơ bản (ViT patch embedding $\to$ CLIP contrastive $\to$ Vision Encoder + Projector + LLM Decoder) và cách dùng VLM đúng chỗ. | Giải thích được sự khác biệt CNN vs ViT, zero-shot CLIP, viết được prompt phòng thủ cho 4 task (Captioning, VQA, OCR, Grounding), hiểu lý do VLM đếm kém và đọc chữ nhỏ dễ sai. | Tin VLM đếm và đọc hóa đơn chính xác 100% một mình; nhét ảnh 12MP (4000×3000) chưa resize thẳng vào model CPU; không biết EXIF orientation là gì. |
| **Mid-level AI Engineer** *(Solid)* | Tự tay build pipeline VLM trích xuất dữ liệu có schema, chọn đúng model, đo đạc thực nghiệm và triển khai demo an toàn. | Phân biệt được VLM đọc thẳng ảnh vs OCR $\to$ LLM, thiết kế JSON Schema chặt (`required` + `additionalProperties: false`), hiểu `keep_alive`, `Privacy Mode`, chuẩn hóa DPI $\ge 200$, Base64 + magic bytes, đọc được metric `score_extraction` / `cer` / `diacritic_error_rate`. | Gọi `VLM` cho mọi thứ không có validation nghiệp vụ; báo điểm trên 20 ảnh tổng hợp là "chất lượng production"; tin MIME type do client gửi lên. |
| **Senior AI Engineer** *(Strong)* | Giải quyết bài toán tối ưu độ trễ GPU, đồng trú đa model, xử lý PDF quy mô tài liệu, bảo mật BYOK SSRF và kiểm soát chất lượng tiếng Việt. | Tối ưu pipeline dựa trên telemetry thật (`load_duration`, decode thinking budget `5120`, `done_reason == "length"`), triển khai Adaptive Verify (`think:false` + OCR đối chiếu + conditional retry), dual residency trên 8 GB VRAM (`OLLAMA_MAX_LOADED_MODELS=2`, `OLLAMA_NUM_PARALLEL=1`), xử lý Modal cold start (`162s` $\to$ `29s`), chặn SSRF (`https:443`, DNS resolver, `.no_proxy()`), phân tích `pdf_inspect.py` (`MIN_DISTINCT_CHARS = 5`). | Tin `size_vram` của Ollama thay vì `nvidia-smi`; chạy song song 2 request trên 1 GPU gây tụt `182` $\to$ `34 tok/s`; mở BYOK endpoint mà không kiểm tra IP/DNS/redirect; cho rằng `think:false` không OCR là đủ an toàn. |
| **Staff / Principal AI Engineer** *(Distinguished)* | Thiết kế kiến trúc Multimodal quy mô lớn, kiểm soát concurrency tài nguyên dùng chung, tính trung thực thống kê và tổ chức Adversarial Review. | Thiết kế cơ chế GPU yielding có tín hiệu (chờ tối đa 20s + cờ chờ) thay vì `sleep` mù, thay thế rate limit giả bằng bộ đếm nguyên tử (D1), thiết kế Multimodal RAG (ColPali vs Hybrid PDF + Captioning), tổ chức Adversarial Review đa model trước deploy, và tách rạch ròi smoke evidence khỏi đánh giá trên chứng từ thật. | Tin vào cấu hình rate limit trên giấy mà không đo burst thật; thiết kế queue/job store vô hạn hoặc không có eviction; xử lý sai lệch giữa spec prompt và schema bằng cách sửa ground truth. |

### ⏱️ Gợi ý chọn bộ câu hỏi cho vòng phỏng vấn 45 phút
* **Vòng Junior:** Q1, Q2, Q9, Q13, Q14, Q23, Q26, Q27, Q37, Q38, Q51, Q71 *(stretch)*.
* **Vòng Mid:** Q4, Q5, Q10, Q15, Q20 *(stretch)*, Q29, Q39, Q40, Q43, Q45, Q52, Q60, Q62, Q73, Q77, Q92, Q96.
* **Vòng Senior:** Q7, Q8, Q17, Q32, Q34, Q41, Q42, Q44, Q47, Q54, Q56, Q58–59, Q65, Q68, Q72, Q78–79, Q83, Q91, Q98–99.
* **Vòng Staff / Principal:** Q12, Q22, Q35, Q36, Q50, Q53, Q63, Q64, Q76, Q84, Q85, Q90, Q97, Q100.

---

## 📌 Mục lục các phần
1. [Phần 1: Vision Foundations — CNN, ViT, Patch Embedding & Visual Tokens (Câu 1 – 12)](#phần-1-vision-foundations--cnn-vit-patch-embedding--visual-tokens-câu-1--12)
2. [Phần 2: CLIP, Contrastive Learning & Vision-Language Alignment (Câu 13 – 22)](#phần-2-clip-contrastive-learning--vision-language-alignment-câu-13--22)
3. [Phần 3: Kiến trúc VLM, Chọn Model & Giới hạn Bản chất (Câu 23 – 36)](#phần-3-kiến-trúc-vlm-chọn-model--giới-hạn-bản-chất-câu-23--36)
4. [Phần 4: VLM Prompting, Structured Output & Validation Nghiệp vụ (Câu 37 – 50)](#phần-4-vlm-prompting-structured-output--validation-nghiệp-vụ-câu-37--50)
5. [Phần 5: Multimodal RAG, Hybrid OCR & Xử lý PDF Toàn tài liệu (Câu 51 – 64)](#phần-5-multimodal-rag-hybrid-ocr--xử-lý-pdf-toàn-tài-liệu-câu-51--64)
6. [Phần 6: Tối ưu GPU, VRAM, Cold Start & Hiệu năng Inference (Câu 65 – 76)](#phần-6-tối-ưu-gpu-vram-cold-start--hiệu-năng-inference-câu-65--76)
7. [Phần 7: Kiến trúc Gateway, Bảo mật BYOK (SSRF), Privacy & Concurrency (Câu 77 – 90)](#phần-7-kiến-trúc-gateway-bảo-mật-byok-ssrf-privacy--concurrency-câu-77--90)
8. [Phần 8: Eval VLM, Testing, Adversarial Review & Production Incident Debugging (Câu 91 – 100)](#phần-8-eval-vlm-testing-adversarial-review--production-incident-debugging-câu-91--100)

---

## Phần 1: Vision Foundations — CNN, ViT, Patch Embedding & Visual Tokens (Câu 1 – 12)

> Ôn lại kiến thức nền: [01 — Vision Foundation: CNN → ViT](01-vision-foundation-cnn-vit.md)

### Câu 1: `[Junior]` CNN nhìn ảnh bằng cơ chế nào và tại sao nó từng thống trị suốt một thập kỷ trước khi bị ViT vượt mặt ở quy mô lớn?
* **Cơ chế Convolution:** CNN trượt các bộ lọc nhỏ (kernel, ví dụ `3×3`) qua toàn bộ ảnh để nhân pixel với trọng số, tạo ra **feature map**. Tầng đầu phát hiện cạnh/vệt màu, tầng sâu hơn ghép thành bộ phận (mắt, bánh xe) rồi thành vật thể hoàn chỉnh (**hierarchical features**).
* **Lý do thống trị:**
  1. **Weight sharing:** Một kernel `3×3` chỉ có vài chục trọng số nhưng quét cả ảnh $\to$ ít tham số hơn mạng fully-connected, ít overfit.
  2. **Translation invariance:** Vật thể nằm ở góc trái hay phải đều kích hoạt cùng bộ lọc.
  3. **Hiệu quả GPU:** Phép tích chập tối ưu phần cứng rất tốt.
* **Giới hạn dẫn tới ViT:** Vùng nhìn thấy (**receptive field**) của CNN chỉ mở rộng dần từng tầng $\to$ rất khó nắm bắt **quan hệ tầm xa** trong một bức ảnh lớn ngay từ các lớp đầu (ví dụ: liên hệ giữa tiêu đề hóa đơn ở góc trên và ô tổng tiền ở góc dưới).

### Câu 2: `[Junior]` Vision Transformer (ViT) biến đổi một bức ảnh thành chuỗi token như thế nào?
* **Patchification (Patch Embedding):** Thay vì dùng convolution, ViT cắt ảnh thành lưới các ô vuông (**patch**).
  * Ví dụ: Ảnh RGB `224×224` chia theo `patch_size = 16` tạo ra $(224 / 16)^2 = \mathbf{196}$ **patch**, mỗi patch có kích thước $3 \times 16 \times 16 = 768$ giá trị.
  * Mỗi patch được duỗi phẳng (**flatten**) và đi qua một lớp chiếu tuyến tính (`nn.Linear`) để thành một vector embedding (**visual token**).
* **Cộng Positional Embedding:** Vì Self-Attention hoàn toàn bất biến với thứ tự (permutation-invariant), ViT bắt buộc phải cộng thêm vector vị trí cho từng patch; nếu thiếu, tráo ngẫu nhiên 196 patch sẽ không đổi kết quả đầu ra.
* Từ đây, chuỗi visual tokens đi vào chính kiến trúc Transformer Encoder giống hệt NLP, cho phép mỗi patch "nhìn thấy" mọi patch khác ngay từ lớp đầu tiên.

### Câu 3: `[Junior]` Khi nào nên chọn CNN (hoặc ConvNeXt) và khi nào nên chọn ViT?
* **Dữ liệu ít / tài nguyên edge hạn chế:** CNN có **inductive bias** rất mạnh cho ảnh (tính cục bộ và bất biến vị trí có sẵn trong cấu trúc) nên hội tụ nhanh, ít overfit khi tập dữ liệu nhỏ.
* **Dữ liệu lớn / cần ghép nối với LLM (Multimodal):** ViT không có thiên kiến cục bộ cứng nhắc, học toàn bộ quan hệ từ dữ liệu. Khi được pretrain trên tập dữ liệu khổng lồ (ImageNet-21k, JFT, hàng trăm triệu cặp ảnh–text), ViT vượt CNN và đặc biệt **đồng nhất ngôn ngữ biểu diễn với LLM** (mọi thứ đều là chuỗi token).

### Câu 4: `[Mid]` Phân biệt `[CLS]` token và Global Average Pooling (GAP) trong ViT — trong kiến trúc VLM hiện đại, chúng ta đưa cái nào vào LLM?
* **`[CLS]` token:** Một vector học được gắn vào đầu chuỗi 196 patch tokens (tạo thành chuỗi 197 token). Sau các lớp Self-Attention, `[CLS]` đóng vai trò tóm tắt toàn ảnh cho bài toán phân loại hoặc làm vector đại diện toàn cục trong CLIP.
* **Global Average Pooling (GAP):** Lấy trung bình cộng vector đầu ra của tất cả patch tokens (bỏ `[CLS]`), giúp giảm thiên kiến về vị trí và thường ổn định hơn khi fine-tune.
* **Trong VLM (như LLaVA, Qwen2.5-VL, Gemma 4):** **Không chỉ giữ mỗi `[CLS]`!** Nén cả bức ảnh thành 1 vector duy nhất sẽ làm mất toàn bộ chi tiết chữ viết và vị trí không gian. VLM giữ lại **toàn bộ chuỗi patch tokens** (hoặc nhóm gộp cục bộ nhẹ như pixel shuffle) để LLM có thể "đọc" từng vùng cụ thể trên ảnh.

### Câu 5: `[Mid]` Positional Embedding của ViT xử lý ra sao khi độ phân giải ảnh lúc inference lớn hơn lúc pretrain (ví dụ 224px $\to$ 448px hay 1024px)?
* Nếu ViT được pretrain với lưới cố định `14×14` (196 vị trí cho ảnh `224×224`, patch 16) mà lúc inference ta đưa ảnh `448×448` (`28×28` = 784 patch), bảng Positional Embedding ban đầu sẽ thiếu kích thước.
* **Giải pháp 2D Positional Interpolation:** Giữ nguyên các token `[CLS]`, chuyển bảng positional embedding 1D (196 vị trí) thành lưới 2D `(14, 14, D)`, dùng phép nội suy song tuyến tính (**bilinear**) hoặc song lập phương (**bicubic interpolation**) phóng lên `(28, 28, D)`, rồi trải phẳng lại thành 784 vector vị trí.
* **Cải tiến hiện đại (RoPE 2D):** Các model mới như **Qwen2.5-VL** dùng **2D Rotary Position Embedding (M-RoPE)** để mã hóa trực tiếp tọa độ tương đối theo chiều cao và chiều rộng, giúp tổng quát hóa tốt hơn nhiều với mọi tỷ lệ khung hình thay vì nội suy bảng vị trí cố định.

### Câu 6: `[Mid]` Tại sao đưa thẳng ảnh 12MP (`4000×3000`) chưa resize vào VLM lại gây bùng nổ VRAM và độ trễ, ngay cả khi chất lượng không tăng?
* **Chi phí Self-Attention là $O(N^2)$ còn KV Cache là $O(N)$:** Số visual token $N$ tỷ lệ thuận với **diện tích ảnh** (số pixel). Tăng chiều dài cạnh lên $3\times$ làm số token tăng $9\times$: ma trận attention $(N \times N)$ và FLOPs Self-Attention tăng bình phương $O(N^2)$ (**$81\times$**), trong khi bộ nhớ **KV Cache của LLM** tăng **tuyến tính $O(N)$ ($9\times$)**!
* **Lãng phí với encoder kích thước cố định:** Các ViT thế hệ cũ (ví dụ input `336×336` hoặc `448×448`) tự động thu nhỏ ảnh `4000×3000` xuống kích thước cố định trước khi vào model $\to$ truyền ảnh gốc chỉ làm tốn băng thông mạng, CPU decode/resize và bộ nhớ đệm vô ích.
* Ngay cả với model hỗ trợ dynamic resolution, ném ảnh 12MP thô vào khiến số visual token vọt lên hàng nghìn token (ví dụ trong `vision-assistant`, ảnh `glm-ocr` ở `2048 px` sinh tới `4048` token ảnh), đẩy prefill và VRAM vượt ngưỡng một cách không cần thiết.

### Câu 7: `[Senior]` Cơ chế **AnyRes / Dynamic Resolution Tiling** (như trong LLaVA-NeXT, Qwen2.5-VL) giải quyết bài toán ảnh chữ nhật và tài liệu nhiều chữ nhỏ như thế nào?
* **Vấn đề của resize vuông truyền thống:** Ép một hóa đơn A4 đứng (`1:1.41`) hoặc ảnh chụp màn hình siêu dài vào khung vuông `336×336` làm méo tỷ lệ và biến chữ 10px thành 2px không thể đọc nổi.
* **Cơ chế AnyRes Tiling:**
  1. Chọn lưới chia ô (grid) khớp nhất với tỷ lệ khung hình gốc (ví dụ `1×2`, `2×2`, `2×3` ô kích thước `336×336` hoặc `448×448`).
  2. Cắt ảnh gốc thành các **local crops (tiles)** để giữ nguyên nét chữ độ phân giải cao.
  3. Đồng thời tạo thêm **1 thumbnail tổng quát** (ảnh gốc thu nhỏ vừa 1 ô) để model không bị mất bức tranh toàn cảnh khi nhìn từng mảnh.
  4. Mã hóa từng tile qua ViT, nối tất cả visual tokens kèm token phân cách hàng/ảnh rồi đưa vào LLM.
* **Đánh đổi:** Đọc chữ nhỏ tốt hơn hẳn nhưng làm tổng số visual tokens nhân lên theo số tile, đòi hỏi kỹ thuật chọn kích thước cạnh tối đa hợp lý.

### Câu 8: `[Senior]` Trong dự án `vision-assistant`, tại sao VLM (`gemma4:e4b`) giữ cạnh dài ảnh ở `2048 px` trong khi nhánh OCR (`glm-ocr`) lại hạ xuống `1536 px`?
* *(Số liệu đo thật trên RTX 5060, `invoice-01` `1448×2048`)*:
  * **Ở `2048 px`:** `glm-ocr` tạo ra tới **`4048` visual tokens**, mất **`~10 s`** chỉ để OCR một ảnh.
  * **Khi hạ nhánh OCR xuống `1536 px`:** Thời gian OCR giảm **`39%`** (xuống ~3.1 s trên bộ test trung bình), mà kết quả đọc số liệu quan trọng vẫn giữ nguyên **`11/11` tổng tiền và mã số thuế**.
* **Lý do tách 2 độ phân giải:**
  * Nhánh **VLM (`gemma4:e4b`)** giữ `2048 px` để đảm bảo hiểu chính xác bố cục bảng phức tạp, phân biệt các cột và các ký tự dấu nhỏ trong tên nhà cung cấp ở bước suy luận ngữ cảnh.
  * Nhánh **OCR (`glm-ocr`)** chạy ở chế độ đối chiếu (`verify=true`) nên `1536 px` là điểm cân bằng vàng: đủ giữ nguyên con số, MST, ngày tháng mà cắt giảm mạnh số token ảnh và thời gian chờ.

### Câu 9: `[Junior]` Bẫy **EXIF Orientation** khi nhận ảnh chụp từ điện thoại là gì và hậu quả nếu bỏ qua?
* **Bản chất:** Camera điện thoại thường không xoay mảng pixel thô trong file JPEG khi bạn cầm máy ngang/dọc, mà chỉ ghi một thẻ metadata gọi là **EXIF Orientation** (giá trị `1` đến `8`, ví dụ xoay 90°, 180°, 270°). Trình xem ảnh và trình duyệt tự đọc thẻ này để xoay đúng chiều cho mắt người, nhưng nhiều thư viện đọc pixel thô (`PIL.Image.open`, `OpenCV` hoặc thư viện decode ảnh server) mặc định bỏ qua thẻ EXIF!
* **Hậu quả:** Ảnh hóa đơn bạn thấy thẳng đứng trên điện thoại thực chất đi vào VLM/OCR ở trạng thái **nằm ngang hoặc lộn ngược**. VLM/OCR mất khả năng đọc bảng từ trái sang phải, sai lệch hàng cột hoặc tụt mạnh độ chính xác.
* **Cách khắc phục (`vision-assistant`):** Tầng `preprocess` ở gateway Rust luôn đọc EXIF orientation và **xoay mảng pixel thực tế về hướng chuẩn** trước khi resize về cạnh dài `2048 px` và gửi vào model.

### Câu 10: `[Mid]` Tại sao trong xử lý ảnh tài liệu tiếng Việt (hóa đơn, bảng nhiều cột), ngưỡng **DPI ≥ 200** được xem là giới hạn tối thiểu?
* Chữ tiếng Việt chứa mật độ dấu phụ rất dày và nhỏ ở phần đầu/cuối chữ (`ă`, `â`, `ê`, `ô`, `ơ`, `ư` kết hợp 5 thanh điệu: sắc, huyền, hỏi, ngã, nặng).
* Trên trang A4 (`8.27 × 11.69 inch`) với cỡ chữ bảng biểu 8–10pt:
  * Ở `100–150 DPI`, mỗi ký tự chỉ chiếm vài pixel chiều cao $\to$ phần dấu mũ và dấu thanh (như `ấ` vs `ẩ` vs `ậ`, hoặc `ư` vs `u`) bị gộp thành một chấm mờ (**aliasing**), **thông tin đã bị hủy trước khi vào Vision Encoder**.
  * Từ **`DPI ≥ 200`** trở lên (trên khổ A4, `200 DPI` tương đương **`1654 × 2339 px`**; trong `vision-assistant`, `render_pdf.py` giới hạn cạnh dài ở `2048 px` và trần `MAX_DPI = 300`, xuất trang A4 thành **`1448 × 2048 px` $\approx$ `175 DPI`** — vừa đủ giữ rõ nét hình dạng dấu thanh qua patchification).

### Câu 11: `[Senior]` Kỹ thuật **Pixel Shuffle / Spatial Token Compression** (dùng trong `SmolVLM2`, `InternVL`) giúp giảm chi phí visual tokens như thế nào và đánh đổi điều gì?
* **Cơ chế:** Thay vì gửi toàn bộ $H \times W$ patch tokens từ ViT vào LLM, kỹ thuật Pixel Shuffle gom nhóm các ô lân cận (ví dụ khối `2×2` = 4 patch tokens cạnh nhau, mỗi token chiều $D_v$) và nối dọc theo chiều kênh thành 1 token duy nhất kích thước $4 D_v$, rồi chiếu qua MLP về chiều $D_{llm}$.
* **Lợi ích:** Giảm số lượng visual tokens đi **$4\times$** (hoặc $9\times$ với `3×3`), làm giảm mạnh độ trễ prefill và KV Cache trong LLM — lý do giúp `SmolVLM2-2.2B` chạy nổi trên CPU.
* **Đánh đổi:** Nén không gian quá mạnh có thể làm nhòe ranh giới chi tiết mảnh giữa các ký tự sát nhau $\to$ làm giảm độ chính xác trên bài toán OCR chữ dày đặc hoặc grounding tọa độ chính xác cao.

### Câu 12: `[Staff]` Thiết kế một chuẩn **Image Preprocessing Pipeline** hoàn chỉnh cho gateway VLM xử lý chứng từ đa nguồn (mobile upload, scan, PDF)?
Một tầng `preprocess` chuẩn production (như trong gateway Rust của `vision-assistant`) cần tuân thủ 6 bước bất biến:
1. **Magic-byte Sniffing & Bounded Decode:** Xác thực định dạng thật (`PNG`, `JPEG`, `WEBP`, `PDF`) từ những byte đầu tiên (tuyệt đối không tin `Content-Type` client gửi) và giới hạn kích thước body + pixel tối đa chống decompression bomb.
2. **EXIF Auto-Orient:** Xoay cứng mảng pixel theo tag EXIF và xóa metadata nhạy cảm (GPS, thiết bị) trước khi đi tiếp hoặc rời máy.
3. **Color Space Normalization:** Chuyển về RGB chuẩn (trộn nền trắng `#ffffff` cho kênh Alpha ở canvas trình duyệt `ui/src/upload.ts` và đặt `alpha=False` trong `render_pdf.py` để chữ đen trên nền trong suốt không biến thành đen xì trên nền đen; còn `preprocess.rs` của Rust chuyển ảnh JPEG qua `.to_rgb8()`).
4. **Dual-Resolution Branching:** Resize giữ nguyên tỷ lệ khung hình theo từng đích đến — giữ độ phân giải đủ cao cho VLM đọc ngữ cảnh/bảng (`2048 px` cạnh dài), và dùng bản gọn hơn cho OCR đối chiếu (`1536 px` giảm 39% latency).
5. **PDF DPI Enforcement:** Khi rasterize trang scan PDF (qua PyMuPDF `render_pdf.py`), lấy tỷ lệ phù hợp với ngưỡng DPI cao (`MAX_DPI = 300`, giới hạn cạnh dài `2048 px` — tức `1448×2048` $\approx$ `175 DPI` trên A4 so với `1654×2339` ở `200 DPI`) và chỉ render khi kiểm tra text layer không đạt chuẩn.
6. **Client-side Pre-downscale:** Ở UI trình duyệt, chủ động thu nhỏ ảnh chụp 12MP về tối đa `2048 px` trước khi upload để tiết kiệm băng thông edge và CPU server.

---

## Phần 2: CLIP, Contrastive Learning & Vision-Language Alignment (Câu 13 – 22)

> Ôn lại kiến thức nền: [02 — CLIP & Visual Tokens](02-clip-and-visual-tokens.md)

### Câu 13: `[Junior]` CLIP là gì và ý tưởng "dùng caption làm nhãn tự nhiên" đã thay đổi thị giác máy tính ra sao?
* **Kiến trúc:** CLIP (*Contrastive Language–Image Pre-training*) gồm **2 encoder chạy song song**: một Image Encoder (ViT hoặc ResNet) và một Text Encoder (Transformer kiểu BERT), cùng chiếu đầu ra về một **không gian vector chung** (ví dụ 512 chiều).
* **Đột phá "nhãn tự nhiên":** Các model truyền thống (ResNet trên ImageNet) bị đóng khung trong 1000 nhãn cố định (`"cat"`, `"dog"`...). CLIP học trực tiếp từ hàng trăm triệu cặp `(ảnh, mô tả thô)` thu thập trên web bằng **Contrastive Learning**: kéo vector ảnh và mô tả đúng lại gần, đẩy các cặp sai ra xa. Nhờ vậy, CLIP hiểu khái niệm ngôn ngữ tự do (*open-vocabulary*) như `"a photo of a dog wearing sunglasses"`.

### Câu 14: `[Junior]` Zero-shot classification với CLIP hoạt động ra sao và tại sao cách viết prompt lại quyết định độ chính xác?
* **Quy trình:** Với danh sách nhãn mới chưa từng thấy khi train, ta không fine-tune lại model mà tạo các câu mô tả ứng viên (ví dụ `["a photo of a dog", "a photo of a cat"]`), cho qua Text Encoder, tính **cosine similarity** với vector ảnh từ Image Encoder, rồi lấy `softmax` để chọn lớp có xác suất cao nhất.
* **Tại sao Prompt Engineering quan trọng:** Trong dữ liệu pretrain web của CLIP, chữ mô tả ảnh hiếm khi chỉ là 1 từ đơn cộc lốc (`"dog"`) mà là câu hoàn chỉnh (`"a photo of a dog"`). Ngoài ra, với các từ đa nghĩa (`"crane"` có thể là cần cẩu hoặc con sếu), ngữ cảnh trong prompt (`"a photo of a crane, a type of bird"`) giúp Text Encoder định vị đúng vector ngữ nghĩa. Mẹo nâng cao là **Prompt Ensembling** (trung bình hóa vector của nhiều mẫu câu khác nhau cho cùng 1 nhãn).

### Câu 15: `[Mid]` Phân tích công thức mất mát **Symmetric InfoNCE** trong CLIP: tại sao phải tính Cross-Entropy theo cả hai chiều?
Với một batch gồm $N$ cặp `(ảnh, text)` khớp nhau, sau khi L2-normalize ta tính ma trận cosine similarity kích thước $N \times N$:
`logits = (img_emb @ text_emb.T) / tau`
* **Đường chéo chính ($N$ phần tử):** Là $N$ cặp đúng `(ảnh_i, text_i)`.
* **Ngoài đường chéo ($N^2 - N$ phần tử):** Là các cặp âm (ảnh $i$ đi với caption $j \neq i$).
* **Tính đối xứng (Symmetric):**
  * `F.cross_entropy(logits, labels)` (theo hàng): Với mỗi ảnh, ép tìm đúng caption của nó trong $N$ caption.
  * `F.cross_entropy(logits.T, labels)` (theo cột): Với mỗi caption, ép tìm đúng bức ảnh tương ứng trong $N$ ảnh.
  * Tổng loss = trung bình hai chiều. Nếu chỉ tối ưu 1 chiều, một số ảnh hoặc caption ít thông tin có thể bị bỏ rơi không được căn chỉnh đều từ cả hai phía.

### Câu 16: `[Mid]` Tham số nhiệt độ **$\tau$ (temperature, vd `0.07`)** và **Batch Size** ảnh hưởng thế nào đến quá trình học của CLIP?
* **Nhiệt độ $\tau$:** Chia `logits` cho $\tau$ (thường là tham số học được, giới hạn nhỏ ~`0.01–0.07`) để phóng đại sự khác biệt của cosine similarity (vốn bị kẹp trong `[-1, 1]`) trước khi qua `softmax`. $\tau$ quá lớn làm phân bố xác suất bị bẹt (model không phân biệt được cặp đúng và cặp gần đúng); $\tau$ quá nhỏ làm gradient gắt, dễ gây bất ổn định số học.
* **Batch Size cực lớn (vd `32,768` trong paper gốc):** Số cặp âm trong mỗi bước cập nhật là $N^2 - N$. Batch càng lớn thì càng xuất hiện nhiều **hard negatives** (những cặp ảnh–caption hơi giống nhau nhưng không hoàn toàn khớp), buộc CLIP phải học các đặc trưng tinh tế hơn thay vì chỉ phân biệt thô sơ.

### Câu 17: `[Senior]` **SigLIP** thay đổi hàm loss của CLIP như thế nào và tại sao các VLM nhẹ hiện đại (như `SmolVLM2`, `Gemma 4`) chuộng **SigLIP** làm Vision Encoder?
* **Khác biệt cốt lõi:** CLIP dùng **Softmax Cross-Entropy** đòi hỏi phải biết tổng điểm của toàn bộ các cặp trong batch (`all-gather` ma trận $N \times N$ qua tất cả GPU để tính mẫu số chuẩn hóa). **SigLIP** (Sigmoid Loss for Language Image Pre-training) chuyển thành bài toán **phân loại nhị phân độc lập từng cặp** bằng hàm **Sigmoid**: mỗi cặp $(i, j)$ tự kiểm tra xem có khớp nhau không (`+1` trên đường chéo, `-1` ngoài đường chéo), không cần nhìn tổng toàn batch.
* **Ưu điểm kỹ thuật:**
  1. Giảm mạnh chi phí giao tiếp bộ nhớ giữa các GPU khi scale batch lớn, vẫn giữ hiệu quả tốt ở batch vừa/nhỏ.
  2. Khả năng căn chỉnh chi tiết cục bộ và hỗ trợ độ phân giải cao mượt mà hơn $\to$ trở thành xương sống Vision Encoder mặc định cho nhiều VLM hiện đại.

### Câu 18: `[Senior]` Hiện tượng **Modality Gap** trong không gian embedding của CLIP là gì và tác động thế nào tới Multimodal Retrieval?
* **Hiện tượng:** Dù được huấn luyện để kéo vector ảnh và vector caption lại gần nhau, khi chiếu lên không gian hình cầu đơn vị (unit hypersphere), các vector ảnh tụ lại ở một vùng hình nón riêng và các vector text tụ ở một vùng hình nón khác — giữa hai cụm tồn tại một khoảng cách cố hữu gọi là **Modality Gap**.
* **Nguyên nhân:** Do khởi tạo mạng khác nhau (ViT vs Transformer text) và tính chất tối ưu của InfoNCE chỉ cần thứ tự tương đối (`cos(I_i, T_i) > cos(I_i, T_j)`), chứ không bắt buộc `cos(I_i, T_i) = 1.0`.
* **Hệ quả thực tế:** Khi làm Multimodal RAG index chung ảnh và text vào cùng một Vector DB: nếu dùng một câu truy vấn text để tìm kiếm, **text chunk thường có điểm cosine với query cao hơn một cách hệ thống so với image embedding** $\to$ ảnh dễ bị đẩy ra khỏi Top-K! Cách khắc phục: tách index hoặc hiệu chỉnh điểm/tìm theo cả embedding của caption sinh ra từ ảnh.

### Câu 19: `[Mid]` Tại sao trong VLM, ta không thể đưa thẳng output của CLIP Vision Encoder vào LLM mà bắt buộc phải qua **Projector**?
1. **Lệch số chiều vector (Dimension Mismatch):** Chiều ẩn của Vision Encoder (ví dụ `768` hoặc `1152` ở ViT/SigLIP) hiếm khi trùng khớp với `hidden_size` của LLM Decoder (ví dụ `2048`, `3072` hay `4096`).
2. **Lệch không gian ngữ nghĩa (Space Misalignment):** Không gian embedding của ViT tối ưu cho đặc trưng thị giác toàn cục/patch; không gian của LLM tối ưu cho token từ vựng nối tiếp nhau. **Projector** đóng vai trò "phiên dịch viên" biến đổi mỗi visual token thành một "từ giả" (*soft visual prompt*) nằm đúng trong vùng phân bố embedding mà LLM hiểu được.

### Câu 20: `[Senior]` So sánh 4 thiết kế **Projector** kinh điển trong VLM: **Linear**, **2-layer MLP**, **Q-Former**, và **Perceiver Resampler**?
| Loại Projector | Cơ chế hoạt động | Số visual token đầu ra | Ưu / Nhược điểm & Model tiêu biểu |
|---|---|---|---|
| **Linear** | 1 ma trận chiếu `W * x + b` | Giữ nguyên $N$ patch | Cực nhẹ, ít tham số nhưng khả năng biến đổi phi tuyến yếu (LLaVA-v1). |
| **2-layer MLP (GELU)** | `Linear -> GELU -> Linear` | Giữ nguyên $N$ patch | Đơn giản, dễ train, giữ nguyên toàn bộ thông tin không gian patch $\to$ chuẩn mực cho đa số VLM đọc tài liệu (LLaVA-1.5). |
| **Q-Former** *(BLIP-2)* | Dùng tập $K$ query tokens cố định (vd 32–64) cross-attend vào toàn bộ patch | Nén cứng về $K$ tokens | Giảm mạnh chi phí LLM dù ảnh lớn, nhưng nén quá gắt làm rơi chi tiết chữ nhỏ/tọa độ OCR. |
| **Perceiver Resampler** *(Flamingo)* | Cross-attention với latent queries cố định | Nén cứng về $K$ tokens | Rất tốt cho xử lý nhiều ảnh/video liên tiếp với số token cố định, nhưng kém cho OCR chính xác từng dòng. |

### Câu 21: `[Mid]` Tại sao các model kiểu CLIP thường mắc hội chứng **"Bag-of-Words"** (kém ở đếm, thứ tự trái/phải, thuộc tính ghép cặp)?
* **Nguyên nhân từ Contrastive Pretraining:** CLIP chỉ học phân biệt xem caption nào mô tả đúng bức ảnh *trong một batch các ảnh khá khác biệt nhau*. Để thắng bài toán này, encoder chỉ cần bắt được các danh từ/đối tượng nổi bật ("chó", "mèo", "cỏ", "xe") mà không cần phân biệt *"con chó bên trái con mèo"* hay *"con mèo bên trái con chó"*, hay *"áo đỏ quần xanh"* vs *"áo xanh quần đỏ"*.
* Hệ quả là VLM dùng Vision Encoder thuần CLIP thường yếu ở các câu hỏi ghép thuộc tính chính xác hoặc vị trí tương đối trừ khi kết hợp thêm dữ liệu grounding/OCR trong giai đoạn fine-tune.

### Câu 22: `[Staff]` Khi lựa chọn Vision Backbone cho VLM phục vụ bài toán hóa đơn/tài liệu doanh nghiệp, tiêu chí kỹ thuật nào quan trọng hơn điểm ImageNet?
* Không nhìn vào điểm ImageNet top-1 classification (vì ImageNet thiên về vật thể tự nhiên trên ảnh `224×224`). Cần ưu tiên 4 tiêu chí sau:
  1. **Native Dynamic Resolution / Hỗ trợ tỷ lệ khung hình tùy ý:** Không cắt xén hoặc bóp méo hóa đơn khổ đứng/dài.
  2. **Mức độ bảo toàn thông tin chi tiết (không nén token quá mạnh):** Tránh các encoder dùng Q-Former nén xuống 32–64 token khi bài toán đòi hỏi đọc từng con số thuế, ngày tháng.
  3. **Pretrain giàu dữ liệu chữ & tài liệu (OCR-aware pretraining):** Vision encoder (như SigLIP-SO400M hoặc Qwen2.5-VL ViT) đã từng nhìn qua hàng chục triệu ảnh chứa text, bảng biểu, đồ thị.
  4. **Chi phí visual token trên mỗi trang A4:** Tính cân bằng giữa khả năng giữ dấu tiếng Việt (DPI $\ge 200$) và ngân sách prefill + KV cache ở LLM Decoder.

---

## Phần 3: Kiến trúc VLM, Chọn Model & Giới hạn Bản chất (Câu 23 – 36)

> Ôn lại kiến thức nền: [03 — Kiến trúc VLM](03-vlm-architecture.md)

### Câu 23: `[Junior]` Mô tả kiến trúc **3 khối** kinh điển của VLM hiện đại và luồng tensor đi qua khi suy luận (inference)?
Mọi VLM hiện đại đều gồm: **Vision Encoder + Projector + LLM Decoder**:
1. **Vision Encoder (ViT / SigLIP):** Nhận tensor ảnh (`pixel_values`), cắt patch và xuất ra chuỗi visual tokens kích thước `(1, N_patches, D_vision)`.
2. **Projector (MLP / Pixel Shuffle + MLP):** Chiếu từng vector về đúng không gian chiều ẩn của LLM: `(1, N_tokens, D_llm)`.
3. **LLM Decoder (Qwen2.5, SmolLM, Gemma, Llama...):** Nối ghép trực tiếp `inputs_embeds = concat([text_prefix_embeds, visual_embeds, text_suffix_embeds])` theo đúng vị trí placeholder `<image>` trong prompt, rồi sinh văn bản tự hồi quy (autoregressive) như một LLM thuần.

### Câu 24: `[Mid]` Tại sao quy trình huấn luyện VLM kiểu LLaVA lại chia làm **2 giai đoạn (2-stage training)** và đóng băng Vision Encoder + LLM ở Stage 1?
* **Stage 1 — Feature Alignment (Pretrain Projector):**
  * **Thiết lập:** **Đóng băng** cả Vision Encoder và LLM, chỉ train duy nhất bộ **Projector** (chiếm rất ít tham số) trên tập cặp `(ảnh, caption)` lớn.
  * **Mục đích:** Nếu mở khóa LLM ngay từ đầu khi Projector còn đang khởi tạo ngẫu nhiên, gradient nhiễu từ Projector sẽ phá hỏng khả năng ngôn ngữ và tri thức đã pretrain của LLM.
* **Stage 2 — Visual Instruction Tuning:**
  * **Thiết lập:** Giữ Vision Encoder đông cứng (hoặc fine-tune rất nhẹ), mở khóa **Projector + LLM** (full hoặc dùng **LoRA**) trên dữ liệu hội thoại đa dạng (VQA, OCR, trích xuất JSON, suy luận).
  * **Mục đích:** Dạy LLM biết cách *làm theo chỉ dẫn phức tạp* dựa trên thông tin thị giác đã được căn chỉnh sạch sẽ từ Stage 1.

### Câu 25: `[Junior]` Phân biệt đặc điểm và bài toán phù hợp của các model nhẹ: `SmolVLM2-2.2B`, `Qwen2.5-VL-3B/7B`, `MiniCPM-V`, `Gemma 4 E4B` và `GLM-OCR`?
* **`SmolVLM2-2.2B`:** Dùng SigLIP + SmolLM2, nén token bằng pixel shuffle; rất nhẹ, **chạy được trên CPU**, hợp demo local không GPU hoặc tác vụ VQA/captioning đơn giản.
* **`Qwen2.5-VL` (3B / 7B):** Mạnh về **OCR, dynamic resolution và object grounding** (xuất tọa độ bbox chuẩn); 3B chạy máy cá nhân ổn, 7B cần GPU.
* **`MiniCPM-V` (~2–8B):** Hiệu suất/kích thước cao, tối ưu cho **on-device** (điện thoại) và đọc chữ khá tốt trong nhóm model nhỏ.
* **`Gemma 4 E4B` (`gemma4:e4b`):** Nhẹ (`4.7 GB` VRAM qua Ollama), suy luận ngữ cảnh bảng/hóa đơn rất tốt (đạt `95.7%`–`96.4%` trên bộ smoke `vision-assistant`), hỗ trợ thinking mode và JSON grammar.
* **`GLM-OCR` (`glm-ocr:latest`):** Model OCR chuyên dụng nhỏ (`~3.1 GB` VRAM khi tải kèm, `2.9 GB` đứng riêng); tốc độ nhanh (`2.9–3.1 s/ảnh`), đọc số liệu chính xác nhưng **yếu trong tự suy luận cấu trúc JSON (`45%`)** và sai dấu tiếng Việt nhiều hơn `gemma4`.

### Câu 26: `[Junior]` Tại sao VLM thường **đếm đối tượng sai** (ví dụ ảnh có 7 con ngựa nhưng đoán 5, 6 hoặc 8) và cách thiết kế sản phẩm đúng?
* **Nguyên nhân bản chất:**
  1. **Không có biến đếm tượng trưng (symbolic counter):** VLM không duyệt từng vật thể và cộng `1, 2, 3...` một cách tất định.
  2. **Sinh xác suất từ biểu diễn thống kê:** Visual tokens là các bản đồ đặc trưng liên tục của patch; LLM nhìn tổng thể đám đông và *sinh ra con số nghe có vẻ hợp lý nhất theo xác suất ngôn ngữ*. Khi số lượng vật thể > 4–5 hoặc xếp chồng lấn, xác suất đoán sai vọt lên rất cao.
* **Thiết kế đúng:** Tuyệt đối **không dùng VLM một mình cho nghiệp vụ đếm** (kiểm kê kho, đếm linh kiện). Dùng **Object Detector** (YOLO, OWL-ViT, GroundingDINO) để phát hiện từng bounding box rồi gọi `len(boxes)`; VLM chỉ làm nhiệm vụ mô tả bối cảnh hoặc tổng hợp kết luận.

### Câu 27: `[Junior]` Vì sao VLM vẫn hay **đọc sai hoặc tự "bịa" chữ nhỏ (hallucination)** trong hóa đơn, và cách khắc phục?
* **Nguyên nhân:** Ảnh bị resize hoặc nén qua patch embedding khiến các ký tự nhỏ (chữ mờ, watermark, số tài khoản 12 chữ số) mất nét $\to$ LLM Decoder sử dụng **ngôn ngữ tiên nghiệm (language prior)** để tự điền nốt chuỗi ký tự sao cho "trông giống thật" (ví dụ biến chữ mờ thành từ có nghĩa hoặc bịa nốt đuôi số điện thoại).
* **Cách khắc phục:**
  1. Đưa độ phân giải đầu vào đủ cao (DPI $\ge 200$, `2048 px` cho hóa đơn) hoặc **crop vùng cần đọc rồi phóng to** trước khi đưa vào VLM.
  2. Dùng **Defensive Prompting** ("không đọc rõ thì trả về `null`, không suy đoán").
  3. Kết hợp **OCR chuyên dụng đối chiếu** (`verify=true` như trong `vision-assistant`) + **Deterministic Business Rules** (kiểm tra phép cộng tiền hàng + thuế = tổng tiền).

### Câu 28: `[Mid]` Tại sao VLM hay trả lời sai các câu hỏi **hiểu không gian** ("vật bên trái bàn màu gì?", "khoảng cách giữa 2 vật")?
* **Nguyên nhân:** Quá trình cắt patch và đưa qua nhiều lớp attention làm **mất hệ tọa độ hình học tuyệt đối** (positional embedding chỉ cung cấp thứ tự tương đối giữa các patch). Ngoài ra, dữ liệu caption web thường mô tả ít chặt chẽ về quan hệ trái/phải (góc nhìn của người chụp vs góc nhìn của vật thể trong ảnh).
* **Giải pháp kỹ thuật:**
  * Không hỏi định tính mơ hồ bằng lời; ép model hỗ trợ **grounding** (như `Qwen2.5-VL`) xuất **tọa độ bounding box `[x1, y1, x2, y2]`** rồi dùng code hình học tính trực tiếp `center_x_A < center_x_B` hoặc khoảng cách pixel.
  * Với bài toán đo đạc chính xác, kết hợp Object Detector hoặc depth estimation thay vì tin câu trả lời tự do của VLM.

### Câu 29: `[Mid]` Trả lời câu hỏi thực chiến: **"VLM hoạt động khác gì so với pipeline LLM + OCR?"** — đối chiếu với số đo từ `vision-assistant`?
* **LLM + OCR (Hai bước rời rạc):**
  * Bước 1: OCR chuyển toàn bộ ảnh thành một chuỗi text phẳng $\to$ **toàn bộ cấu trúc không gian 2D (ô bảng, căn lề trái/phải, cỡ chữ đậm/nhạt) bị đánh mất** trước khi LLM được nhìn thấy dữ liệu.
  * Bước 2: LLM chỉ đọc văn bản text đó; mọi lỗi OCR (rụng dấu, đọc nhầm `0` thành `O`, nhảy dòng vỡ bảng) đi thẳng vào LLM không có cách tự kiểm tra lại ảnh gốc.
* **VLM (Mô hình thống nhất):**
  * Visual tokens đi thẳng vào LLM $\to$ model nhìn thấy đồng thời chữ *và* vị trí không gian của chữ ("ô `Tổng cộng tiền thanh toán` nằm thẳng hàng bên trái con số `7.974.720`", phân biệt rạch ròi khu vực người bán ở trên với người mua ở dưới).
* **Bằng chứng số đo thực tế (`vision-assistant`, 20 ảnh tổng hợp, RTX 5060):**
  * **VLM đọc thẳng ảnh (`gemma4:e4b`):** Đúng **`95.7%`** trường, p50 `8.4 s` (một lượt) / `7.3 s` (adaptive verify).
  * **Pipeline cũ OCR $\to$ LLM (`glm-ocr text -> gemma4`):** Chỉ đạt **`81.4%`**, chậm hơn gấp đôi (`19.7 s` trung bình).
  * **`glm-ocr` tự trích JSON:** Tụt xuống **`45%`** (chép nhầm tiêu đề `"HÓA ĐƠN GIÁ TRỊ GIA TĂNG"` làm tên công ty, sai dấu, lệch tổng tiền 1000 lần).

### Câu 30: `[Mid]` Phân tích nguyên nhân kỹ thuật khiến **`glm-ocr` tự trích JSON (`45%`)** và **`glm-ocr -> gemma4` (`81.4%`)** thua xa VLM đọc thẳng ảnh (đối chiếu số liệu Câu 29)?
* **Vì sao `glm-ocr` tự trích JSON thất bại (`45%`):** `glm-ocr` được tối ưu cho nhận dạng chuỗi ký tự chứ không mạnh về suy luận ngữ nghĩa chứng từ và schema binding. Khi bị ép xuất JSON trực tiếp, nó thường chép nhầm dòng tiêu đề cỡ lớn đầu trang (`"HÓA ĐƠN GIÁ TRỊ GIA TĂNG"`) vào `supplier_name`, làm rơi/sai dấu tiếng Việt ở tên riêng và hiểu nhầm dấu chấm phân cách hàng nghìn (gây lệch `1000×` tổng tiền).
* **Vì sao `glm-ocr -> gemma4` bị lỗi dây chuyền (`81.4%`):**
  1. **Mất bố cục không gian 2D:** Bảng nhiều cột (tên hàng, đơn giá, thành tiền, thuế) sau khi phẳng hóa thành text OCR bị dính hàng lẫn cột, khiến `gemma4` dù suy luận tốt vẫn gán nhầm giá trị giữa các trường.
  2. **Error compounding (cộng dồn lỗi):** Mọi lỗi rụng dấu hoặc sai ký tự từ `glm-ocr` truyền thẳng sang LLM mà không có ảnh gốc để tự kiểm chứng lại, đồng thời việc chạy tuần tự hai model trước khi có dual-residency đẩy thời gian xử lý tăng gấp đôi so với luồng adaptive.

### Câu 31: `[Mid]` Tại sao model lớn hơn như **`qwen3.5:9b`** lại không được chọn làm model mặc định trong `vision-assistant`?
* Trong benchmark trên GPU **RTX 5060 8 GB** (`vision-assistant/README.md`):
  * `qwen3.5:9b` chiếm tới **`6.7 GB`** VRAM (chưa tính KV cache và OS overhead), khiến **`12%` các lớp bị tràn sang CPU (CPU offload)**!
  * Hệ quả là độ trễ vọt lên **`~100 s/ảnh`** — không thể dùng cho trải nghiệm tương tác hay demo web, nên đội ngũ đã dừng đo ngay và chọn cặp `gemma4:e4b` (`4.7 GB`) + `glm-ocr` (`3.1 GB`) vừa khít GPU 8 GB.

### Câu 32: `[Senior]` Đối chiếu thực nghiệm giữa **Local VLM (`gemma4:e4b`)** và **Cloud API VLM (`gpt-5.6-luna`)** trên cùng bộ 20 ảnh `extract-v3` của `vision-assistant`?
*(Đo ngày 2026-11-30 trên 20 ảnh tổng hợp, prompt `extract-v3`)*:
* **`gpt-5.6-luna` qua API (không verify):** Đạt **`140/140 = 100%`** trường đúng, `p50 = 9.2 s`, `p95 = 13.2 s`, **`0` cờ**, **CER tên nhà cung cấp = `0.000`** (đọc đúng 100% mọi tên tiếng Việt có dấu). *(Khi bật thêm verify OCR local: vẫn `100%`, p50 tăng lên `12.3 s`, p95 `22.8 s`).*
* **`gemma4:e4b` local (verify adaptive):** Đạt **`96.4%`** trường đúng (`95.7%` ở bản một lượt có suy luận), `p50 = 8.2 s`, `p95 = 26.1 s`, CER tên = `0.002`.
* **Điểm khác biệt cốt lõi:**
  * Local `gemma4:e4b` làm rất tốt phần **số, ngày, MST** (kể cả ảnh nghiêng `invoice-10`), nhưng còn sót **`5–6/140` lỗi** đều rơi vào **sai 1 dấu tiếng Việt** ở `supplier_name`.
  * API model mạnh (`gpt-5.6-luna`) giải quyết triệt để lỗi dấu nhưng có **độ biến động latency lớn** (`2–17 s` khi probe cùng 1 ảnh) và bắt buộc có sự đồng ý truyền dữ liệu ra cloud (`cloud_assisted`).

### Câu 33: `[Senior]` Tại sao `gemma4:e4b` có thể đọc chính xác ảnh chụp nghiêng, mờ (`invoice-10`), nhưng lại thường sai đúng 1 dấu tiếng Việt trong tên riêng (`"Hưng"` $\to$ `"HUNG"`, `"Vân"` $\to$ `"VĂN"`, `"Tư"` $\to$ `"TU"`)?
* **Tại sao số và ảnh nghiêng vẫn đúng?** Các con số (`9954124031`, `7.974.720`) và cấu trúc bố cục ít phụ thuộc vào nét dấu nhỏ, cộng thêm khả năng suy luận ngữ cảnh của LLM giúp nhận diện đúng ô giá trị ngay cả khi xoay `3–7°`.
* **Tại sao tên riêng dễ mất dấu?**
  1. Với **tên riêng viết hoa (`UPPERCASE`)** trên hóa đơn tiếng Việt, dấu thanh và dấu mũ nằm sát hoặc đè lên nét trên của chữ in hoa rất mảnh, dễ bị mờ ở mức patch.
  2. **Không có từ điển ngữ cảnh (Language Prior yếu cho tên riêng):** Khác với từ thông dụng (`"CÔNG TY CỔ PHẦN"` luôn có đủ dấu nhờ xác suất ngôn ngữ của LLM), một tên riêng như `"Hưng Thịnh Phát"` hoặc `"Bà Tư"` nếu thị giác hơi thiếu tự tin, token in hoa không dấu (`HUNG`, `VAN`, `TU`) có tần suất xuất hiện cao trong dữ liệu đa ngôn ngữ (tiếng Anh/ASCII) nên LLM dễ trượt về dạng không dấu.

### Câu 34: `[Senior]` Khi nào dùng **OCR → LLM**, khi nào dùng **VLM trực tiếp**, và khi nào dùng **VLM + OCR đối chiếu song song**?
* **OCR $\to$ LLM:** Chỉ phù hợp khi tài liệu là **văn bản thuần 1 cột sạch** (sách, văn bản Word scan) hoặc cần xử lý hàng nghìn trang giá rẻ bằng CPU trước khi tóm tắt bằng LLM nhỏ, không cần hiểu bố cục bảng phức tạp.
* **VLM trực tiếp (`verify=false`):** Phù hợp cho bài toán mở (VQA, captioning, phân loại ảnh) hoặc dùng model Frontier rất mạnh chấp nhận được tỷ lệ rủi ro nhỏ không cần kiểm chéo độc lập.
* **VLM đọc thẳng + OCR đối chiếu song song (Adaptive Hybrid — kiến trúc `vision-assistant` v3):** Tối ưu nhất cho **chứng từ tài chính/kế toán trên GPU giới hạn**: VLM giữ ngữ cảnh bảng 2D để trích đúng trường, còn OCR độc lập chạy song song (hoặc nối tiếp trên 1 GPU) để đối chiếu lại toàn bộ số tiền, MST, ngày tháng — vừa chống hallucination số liệu vừa cho phép VLM tắt suy luận ở lượt đầu để tăng tốc.

### Câu 35: `[Staff]` Phân tích trade-off giữa **Self-host Open-weight VLM** (trên GPU 8 GB / Modal) và **Cloud API VLM** cho bài toán tài liệu doanh nghiệp?
| Tiêu chí | Self-host (`gemma4:e4b` + `glm-ocr`) | Cloud API (`gpt-5.6-luna` / Frontier VLM) |
|---|---|---|
| **Quyền riêng tư (Privacy)** | Tuyệt đối (`local_strict`), 0 byte rời hạ tầng nội bộ. | Phải có `explicit_consent` / hợp đồng DPA với nhà cung cấp. |
| **Chất lượng dấu tiếng Việt** | Còn lỗi dấu tên riêng (`~95.7–96.4%`, cần cờ cảnh báo nhẹ). | Rất cao (`100%` trên bộ smoke, CER `0.000`). |
| **Chi phí biên & Quy mô** | Chi phí cố định theo GPU; rẻ khi volume ổn định hoặc chạy local; dính cold start (`29–162 s`) nếu serverless. | Trả theo token/ảnh; 0 chi phí rảnh, scale tức thời nhưng chi phí tăng tuyến tính theo số trang ảnh. |
| **Vận hành & Latency** | Tự quản lý VRAM, `keep_alive`, concurrency, CUDA JIT cache; latency ổn định khi ấm (`3–12 s`). | Latency dao động theo tải nhà cung cấp (`2–17 s`), phải xử lý 429/5xx retry và khác biệt API dialect. |

### Câu 36: `[Staff]` Khi nào việc nâng cấp từ VLM 4B lên 32B/70B vẫn **KHÔNG** giải quyết được lỗi đọc sai trên ảnh chứng từ?
* Việc tăng kích thước phần **LLM Decoder** (4B $\to$ 70B) chỉ cải thiện khả năng suy luận logic và tuân thủ format, **không thể phục hồi thông tin thị giác đã bị mất trước khi vào LLM**:
  1. **Nút thắt độ phân giải Vision Encoder / DPI:** Nếu ảnh đầu vào `< 200 DPI` hoặc bị nén JPEG quá nặng làm dấu `á`/`à`/`ạ` dính bệt vào nhau, không một LLM 70B nào nhìn ra được — nó chỉ có thể *đoán có học thức* (hallucinate hợp lý hơn!).
  2. **Giới hạn nén của Projector:** Nếu Projector nén spatial tokens quá gắt, thông tin vị trí chính xác của từng dòng bảng bị hòa trộn.
  3. **Bài toán đếm số lượng lớn / đo đạc chính xác:** Vẫn là bản chất xác suất của Transformer decoder; giải pháp đúng phải là thay đổi pipeline (crop-zoom, detector, OCR chuyên dụng, business validator) chứ không phải nâng cấp size LLM.

---

## Phần 4: VLM Prompting, Structured Output & Validation Nghiệp vụ (Câu 37 – 50)

> Ôn lại kiến thức nền: [04 — Thực hành VLM & Prompt](04-vlm-practice-and-prompting.md)

### Câu 37: `[Junior]` Thiết kế prompt chuẩn cho 4 tác vụ phổ biến của VLM: **Captioning**, **VQA**, **OCR**, và **Object Grounding**?
1. **Captioning:** Luôn giới hạn **độ dài** và **trọng tâm** (*"Mô tả bức ảnh này bằng 2–3 câu, tập trung vào đối tượng chính và bối cảnh"*) để tránh model viết lan man, tốn token decode.
2. **VQA:** Ngắn gọn, kèm **câu từ chối an toàn** (*"Dựa vào ảnh, trả lời ngắn gọn. Nếu không thấy rõ, hãy nói 'không xác định được'"*).
3. **OCR:** Ép **bảo toàn định dạng** và **cấm suy đoán** (*"Trích xuất toàn bộ văn bản nhìn thấy, giữ nguyên xuống dòng và số liệu. Chỉ ghi đúng chữ đọc được, không suy đoán"*).
4. **Object Grounding:** Yêu cầu xuất **tọa độ bounding box chuẩn** (ví dụ `[x1, y1, x2, y2]` theo pixel tuyệt đối hoặc chuẩn hóa `0..1000` tùy spec model như Qwen2.5-VL) thay vì mô tả định tính bằng lời.

### Câu 38: `[Junior]` Thế nào là **Defensive Prompting** cho VLM và 4 nguyên tắc format câu hỏi hiệu quả?
Defensive Prompting là cách viết prompt chặn trước xu hướng "cố trả lời cho bằng được" (hallucinate) và đảm bảo đầu ra parse được bằng code:
1. **Một task mỗi lượt:** Không gộp "mô tả ảnh + đếm người + đọc số điện thoại" vào 1 prompt — tách riêng giúp mỗi task chính xác hơn hẳn.
2. **Cụ thể hơn mơ hồ:** *"Đọc tổng tiền thanh toán trên hóa đơn"* tốt hơn *"Đọc chữ trong ảnh"*.
3. **Cho phép từ chối (`null` / `"không xác định được"`):** Cho model lối thoát hợp pháp khi vùng ảnh bị mờ/che khuất.
4. **Chỉ định rõ Output Format:** Ép JSON với danh sách key và kiểu dữ liệu cụ thể, cấm sinh thêm lời chào hay giải thích bên ngoài JSON.

### Câu 39: `[Mid]` So sánh cách gọi VLM qua HuggingFace `transformers` local vs qua OpenAI-compatible Vision API (`/chat/completions`)?
* **HuggingFace `transformers`:**
  * Dùng interface thống nhất `AutoProcessor` + `AutoModelForImageTextToText`.
  * Tạo `messages` chứa `{"type": "image"}` và `{"type": "text", ...}`, gọi `processor.apply_chat_template(..., add_generation_prompt=True)`, truyền `PIL.Image` vào `processor(text=prompt, images=[image], return_tensors="pt")` rồi gọi `model.generate(...)`.
* **OpenAI-compatible `/chat/completions` (OpenAI, Gemini, OpenRouter, vLLM, Ollama `/v1`):**
  * Ảnh được mã hóa thành Data URL (`data:image/jpeg;base64,...`) đặt trong phần tử `{"type": "image_url", "image_url": {"url": ...}}`.
  * Điểm lợi khi xây gateway (như `vision-assistant`): một adapter chuẩn OpenAI-compatible có thể tái sử dụng cho nhiều host khác nhau bằng cách cấu hình dialect (`json_schema`, tên trường `max_tokens`, `temperature`, `reasoning_effort`).

### Câu 40: `[Mid]` Tại sao chỉ dặn VLM `"trả về đúng JSON với các key sau"` trong prompt vẫn hay bị lỗi parse, và kỹ thuật **Strict JSON Grammar** trong `vision-assistant` giải quyết thế nào?
* **Lỗi thực tế gặp trong `vision-assistant`:** Khi chỉ đưa mô tả JSON bằng prompt hoặc dùng schema lỏng (không khóa chặt cấu trúc), model vẫn có thể:
  * Bọc JSON trong markdown ` ```json ... ``` ` hoặc thêm lời bình.
  * Tự sáng tạo hoặc gõ thừa ký tự vào tên key — ví dụ thực tế `gemma4` từng sinh ra key **`invoice_no_`** thay vì `invoice_no`!
* **Giải pháp Strict JSON Grammar (Constrained Decoding / `response_format: json_schema`):**
  * Trong `vision-assistant`, mọi khóa trong schema đều được đặt vào danh sách **`required`** (những trường có thể thiếu sẽ dùng kiểu `["string", "null"]` hoặc nullable thay vì bỏ khỏi `required`).
  * Bật **`additionalProperties: false`** để grammar sampler của Ollama/API cấm tuyệt đối model sinh ra bất kỳ khóa lạ nào như `invoice_no_`.

### Câu 41: `[Senior]` Phân tích sự cố **Thinking Tokens ăn hết `max_tokens`** trên reasoning VLM (`gemma4`, `qwen3.5`) và cách xử lý triệt để trong `vision-assistant`?
* **Hiện tượng:** Các model có chế độ suy luận ẩn (như `gemma4`, `qwen3.5`) tự sinh từ **`1.000` đến `3.500` token** suy nghĩ trước khi bắt đầu nhả ký tự `{` đầu tiên của JSON!
* **Hậu quả nếu đặt `max_tokens` truyền thống (`256–1024`):** Model tiêu sạch hạn mức token vào đoạn suy nghĩ, JSON mới sinh được nửa chừng thì bị dừng đột ngột $\to$ parser báo lỗi `"JSON không hợp lệ"`, che mất nguyên nhân gốc rễ.
* **Cách khắc phục triệt để trong `vision-assistant`:**
  1. Đặt ngân sách token đủ lớn: **`max_tokens = 5120`** (khớp vừa trong `DEFAULT_NUM_CTX`).
  2. Kiểm tra tường minh trường **`done_reason == "length"`** từ response của Ollama/provider để phân loại thành lỗi **`output_truncated`** (thay vì báo nhầm là lỗi cú pháp JSON của model).

### Câu 42: `[Senior]` Bài học thực chiến từ prompt **`extract-v2` $\to$ `extract-v3`** trong `vision-assistant`: Tại sao model "ngoan" hơn lại làm tụt điểm benchmark?
* **Chuyện gì đã xảy ra:**
  * Prompt `extract-v2` dặn model: *"Nếu thông tin không in trên ảnh thì trả về `null`"*, trong khi Schema v1 lại bắt buộc trường `currency` (trên bộ ground truth kỳ vọng `"VND"`).
  * `gemma4:e4b` tự ngầm đoán `"VND"` nên qua bài test; nhưng khi chuyển sang **`gpt-5.6-luna`** (model tuân thủ chỉ dẫn cực kỳ chính xác — "ngoan hơn"), nó thấy **6/8 biên lai** không in chữ `"VND"`/`"đồng"` nên trả `currency: null`! Kết quả `gpt-5.6-luna` tụt xuống **`95.0%`** và dính **`7` cờ**.
* **Nguyên tắc sửa lỗi chuẩn kỹ sư:**
  * **Sửa ở Prompt (`extract-v3`), KHÔNG sửa ở Ground Truth** để chiều theo model: thêm quy tắc nghiệp vụ tường minh *"Chứng từ Việt Nam không ghi đơn vị tiền tệ thì mặc định là `VND`"*.
  * **Regression Check:** Chạy lại cả model cũ (`gemma4:e4b`) với `extract-v3` để đảm bảo sửa đổi không làm giảm chất lượng ở model trước đó (kết quả trên `README.md`: `gpt-5.6-luna` lên **`100%`**, còn **`gemma4` giữ nguyên độ chính xác không đổi** — `96.4%` ở cấu hình verify adaptive).

### Câu 43: `[Mid]` Tại sao trong hệ thống trích xuất chứng từ (`vision-assistant`), một JSON hợp lệ `100%` về Schema vẫn **KHÔNG đồng nghĩa với dữ liệu đúng**?
* **JSON Schema chỉ kiểm tra cấu trúc và kiểu dữ liệu:** Trong `schemas/invoice_v1.json` và `schemas/receipt_v1.json`, schema chỉ đảm bảo đủ key `required`, `total_amount` có kiểu `["string", "number"]`, `issue_date` là `"string"` (chưa có regex pattern), `currency` thuộc enum `["VND", "USD"]`, và `tax_id` (nếu không null) khớp `^([0-9]{10}|[0-9]{13})$`.
* **Schema không biết giá trị đó có thật trên ảnh hay không:** VLM hoàn toàn có thể bịa một mã số thuế 10 chữ số hợp lệ về kiểu chuỗi hoặc đọc nhầm `1.250.000` thành `1.205.000` mà Schema vẫn trả `valid`!
* Do đó, trong `vision-assistant`, output của VLM chỉ được coi là **candidate** — bắt buộc phải đi qua tầng **Deterministic Business Rules** và **OCR Corroboration** trước khi kết luận độ tin cậy.

### Câu 44: `[Senior]` Trình bày các **Deterministic Business Rules** trong validator của `vision-assistant` và ví dụ bắt lỗi trên **`invoice-11`**?
* **Nguyên lý:** Sau khi VLM xuất JSON hợp lệ schema, code Rust (`validator.rs`) chạy các phép kiểm tra tất định không dùng AI:
  1. Kiểm tra định dạng/độ dài mã số thuế Việt Nam (`tax_id` phải đúng 10 hoặc 13 chữ số), phân tích nhiều định dạng ngày (`YYYY-MM-DD`, `d/m/yyyy`, `dd-mm-yyyy`, `dd.mm.yyyy`) và chuẩn hóa `issue_date` về **ISO `YYYY-MM-DD`** (sau đó `ui/src/format.ts` định dạng lại thành `dd/mm/yyyy` khi hiển thị), đồng thời từ chối các số tiền âm hoặc không bắt đầu hợp lệ.
  2. **Kiểm tra nhất quán số học (Arithmetic Consistency):** Đối chiếu `subtotal + vat_amount` với `total_amount` theo dung sai trượt (`max(1000, 0.01 * |total_amount|)` bị chặn trần ở **`100_000`** đồng).
  3. **So sánh số học chứ không so chuỗi** cho các trường tiền tệ (ví dụ `"1.250.000"` và `1250000` là khớp).
* **Ví dụ thực tế (`invoice-11`):** Trên ảnh chụp nghiêng `invoice-11`, `gemma4` đọc đúng `total_amount`, nhưng lại đọc lệch phần tiền hàng hoặc tiền thuế khiến `subtotal + vat_amount` lệch so với tổng tiền vượt ngưỡng `100.000` đồng $\to$ Validator lập tức bật **`needs_review = true`** (dù trường tổng tiền trong ground truth đúng, luật nghiệp vụ vẫn tóm được lỗi ở trường phụ).

### Câu 45: `[Mid]` Cơ chế **`needs_review`** và trường **`verification`** (`not_verified` vs `ocr_corroborated`) trong `vision-assistant` giúp giảm rủi ro production như thế nào?
* **Nguyên tắc minh bạch độ tin cậy:** Không bao giờ trả về một cục JSON trơn rồi giả vờ mọi trường đều đúng 100%. Mọi response đều mang trạng thái:
  * `verification`: cho biết dữ liệu đã được đối chiếu chéo với OCR độc lập (`ocr_corroborated`) hay mới chỉ qua một lượt VLM (`not_verified`).
  * `needs_review`: cờ boolean báo cho UI/người dùng biết bản ghi cần con người kiểm tra lại.
  * `warnings`: mảng cảnh báo **chỉ ghi tên trường bị nghi ngờ** (ví dụ không đưa giá trị nhạy cảm vào chuỗi cảnh báo để bảo vệ privacy trong log metadata).
* Khi `needs_review = true`, UI hiển thị ảnh gốc ngay cạnh form kết quả để nhân viên kế toán đối chiếu và sửa trong vài giây (**Human-in-the-Loop**).

### Câu 46: `[Senior]` Khi dùng OCR làm bước đối chiếu cho VLM (`verify=true`), tại sao so khớp chặt từng ký tự (exact string match) lại là một sai lầm và cách xử lý đúng?
* **Vấn đề thực nghiệm:** Trên hóa đơn tiếng Việt, `glm-ocr` có tỷ lệ lỗi từ (`WER ~40%` ở phần dấu tên) cao hơn `gemma4`. Nếu bắt buộc tên nhà cung cấp và mọi chuỗi từ `VLM` phải khớp `100%` từng dấu với `OCR`, hầu như **mọi bức ảnh đều bị gắn cờ oan (false positive)**, làm mất tác dụng adaptive verify và khiến người dùng bỏ qua cảnh báo.
* **Cách thiết kế đối chiếu thông minh trong `vision-assistant` v3:**
  * **Số liệu quan trọng (`total_amount`, `subtotal`, `vat_amount`, `tax_id`, `issue_date`):** Phải khớp trong văn bản OCR (hỗ trợ cả dạng số liền lẫn dạng phân cách nhóm `1.250.000`, ngày `dd/mm/yyyy`); nếu VLM bỏ trống `tax_id` mà OCR lại thấy $\to$ gắn cờ!
  * **Tiền tệ (`currency`):** Chỉ gắn cờ mâu thuẫn khi OCR đọc thấy một đơn vị tiền tệ *khác* (không gắn cờ chỉ vì hóa đơn không in chữ `"VND"`).
  * **Tên nhà cung cấp (`supplier_name`):** Đối chiếu ở mức **bỏ dấu**, chấp nhận **lệch tối đa 1 ký tự do lỗi nhận diện của OCR** (ví dụ OCR đọc `"Kờ THUẾT"` cho `"KỸ THUẬT"`).

### Câu 47: `[Senior]` Cơ chế cờ nhẹ **`supplier_name diacritics differ from OCR text`** hoạt động ra sao trên **`receipt-06` ("BÃY")** và tại sao không dùng nó để kích hoạt VLM đọc lại?
* **Bài toán:** Lỗi còn sót lại của `gemma4:e4b` là sai 1 dấu tiếng Việt trong tên nhà cung cấp (trên `receipt-06` ở bản public demo, tên đúng là `"Tiệm Bánh mì Ông Bảy"` bị đọc thành `"Tiệm Bánh mì Ông BÃY"`) mà các luật số học hay so khớp bỏ dấu đều bỏ lọt im lặng.
* **Giải pháp rẻ tiền & thực dụng:** Thêm kiểm tra phụ: nếu `supplier_name` của VLM và đoạn khớp tương ứng trong OCR **giống nhau khi bỏ dấu nhưng khác nhau ở dấu có dấu**, gateway đẩy thêm warning **`"supplier_name diacritics differ from OCR text"`** (giữ `needs_review = false` ở gateway để không kích hoạt lượt đọc lại VLM, còn UI dựa vào `warnings.length > 0` để hiện nhãn "Cần kiểm tra" và tô dấu cảnh báo cạnh dòng `supplier_name`).
* **Tại sao chỉ là cảnh báo nhẹ, KHÔNG ép VLM đọc lại (retry)?**
  * Thứ nhất, `glm-ocr` cũng sai dấu rất nhiều nên cảnh báo có thể phát sinh khi *VLM đúng còn OCR sai dấu*.
  * Thứ hai, ngay cả ở lượt đọc có suy luận, `gemma4` vẫn có thể giữ nguyên lỗi dấu đó $\to$ ép retry chỉ tốn thêm `8–12 s` mà không chắc sửa được. Thay vào đó, cảnh báo nhẹ nhắc thẳng con người liếc qua tên nhà cung cấp là tối ưu nhất.

### Câu 48: `[Mid]` Phân tích một lỗi hợp đồng UI–Backend từng xảy ra trong `vision-assistant`: UI luôn gửi schema hóa đơn (`invoice_vn`) cho cả biên lai (`receipt_vn`)?
* **Sự cố:** Hóa đơn GTGT (`invoice_vn`) bắt buộc có `tax_id` và `invoice_no`, trong khi biên lai bán lẻ (`receipt_vn`) thường không có hai trường này. Do UI từng hardcode hoặc truyền nhầm loại tài liệu là hóa đơn khi user chọn biên lai, gateway áp bộ schema & rule của `invoice_vn` lên biên lai $\to$ loạt biên lai thiếu MST bị đánh cờ lỗi hoặc thiếu trường sai quy cách.
* **Bài học:** Hợp đồng `document_type` (`invoice_vn` vs `receipt_vn`) phải được kiểm tra xuyên suốt từ UI selector $\to$ Edge API $\to$ Rust validator $\to$ E2E test cho cả 2 loại chứng từ.

### Câu 49: `[Senior]` Cách xử lý tham số **`reasoning_effort`** và **JSON mode** khi một gateway phải hỗ trợ nhiều host OpenAI-compatible khác nhau?
* **Vấn đề thực tế:** Chuẩn "OpenAI-compatible" giữa các nhà cung cấp (OpenAI, Gemini, OpenRouter, vLLM, Ollama `/v1`) khác nhau ở rất nhiều chi tiết ngầm:
  * Trường giới hạn output: `max_tokens` (Ollama/vLLM) vs `max_completion_tokens` (OpenAI reasoning models).
  * `temperature`: một số reasoning model từ chối tham số `temperature=0` (phải cấu hình thành `none`).
  * Hỗ trợ JSON: `json_schema_strict`, `json_schema`, `json_object`, hoặc `off`.
  * `reasoning_effort`: Ollama `/v1` hỗ trợ `none`/`high`, OpenAI dùng `minimal`/`high`, nhưng một số host (như lúc probe `gpt-5.6-luna`) **nhận trường `reasoning_effort` mà không báo lỗi nhưng thực tế không làm thay đổi số token hay kết quả**.
* **Cách thiết kế trong `vision-assistant`:** Biến toàn bộ khác biệt dialect thành biến cấu hình (`VLM_API_JSON_MODE`, `VLM_API_MAX_TOKENS_FIELD`, `VLM_API_TEMPERATURE`, `VLM_API_REASONING_FAST`, `VLM_API_REASONING_DEEP`). Quan trọng nhất: nếu thiếu `VLM_API_REASONING_DEEP` (hoặc sau khi probe thấy `reasoning_effort` vô hiệu), gateway **tự động tắt chế độ adaptive retry** vì đọc lại không tạo ra suy luận sâu hơn sẽ chỉ tốn tiền và thời gian vô ích.

### Câu 50: `[Staff]` Thiết kế một **Prompt & Schema Evolution Protocol** để thay đổi prompt/schema trên hệ thống VLM production mà không gây hồi quy (regression)?
1. **Versioned Prompt & Schema:** Gắn định danh rõ ràng cho từng phiên bản prompt (`extract-v2` $\to$ `extract-v3`) và schema (`invoice_v1.json`) đi kèm metadata kết quả eval.
2. **Probing trên Model Mới Trước khi Chạy Full Eval:** Gửi `/models` và một request mẫu nhỏ để kiểm tra `json_schema_strict`, `max_completion_tokens`, `temperature`, `reasoning_effort` trước khi đốt ngân sách chạy cả tập eval.
3. **Rule "Không sửa Ground Truth để chiều Prompt lỗi":** Nếu một model tuân thủ chỉ dẫn tốt làm lộ mâu thuẫn giữa prompt và schema (như `currency: null` trên `extract-v2`), chỉ được sửa quy tắc trong prompt (`extract-v3`), giữ nguyên Ground Truth làm thước đo bất biến.
4. **Cross-Model & Slice Regression Matrix:** Khi cập nhật prompt mới, bắt buộc chạy đối chiếu lại trên **tất cả các model đang hỗ trợ** (cả API lẫn local `gemma4:e4b`) và kiểm tra từng **slice** (`clean`, `phone_skew`, `small_text_table`, `public_sample`) để đảm bảo không có slice nào tụt điểm ngầm.

---

## Phần 5: Multimodal RAG, Hybrid OCR & Xử lý PDF Toàn tài liệu (Câu 51 – 64)

> Ôn lại kiến thức nền: [05 — Multimodal RAG & OCR](05-multimodal-rag-ocr.md)

### Câu 51: `[Junior]` **Multimodal RAG** giải quyết lỗ hổng gì của Text RAG truyền thống và có 3 hướng kiến trúc phổ biến nào?
* **Lỗ hổng của Text RAG:** Tài liệu doanh nghiệp (báo cáo tài chính, slide, bản vẽ kỹ thuật, PDF scan) chứa rất nhiều biểu đồ, sơ đồ, bảng chụp ảnh mà bộ parse text thông thường bỏ qua hoặc biến thành chữ lộn xộn.
* **3 hướng tiếp cận Multimodal RAG:**
  1. **Captioning $\to$ Text RAG:** Dùng VLM mô tả chi tiết biểu đồ/ảnh thành đoạn text (kèm bảng Markdown), rồi index vào Vector DB + BM25 như văn bản bình thường; khi truy xuất đưa lại ảnh gốc tương ứng vào VLM trả lời.
  2. **Shared Embedding (CLIP / SigLIP):** Nhúng trực tiếp cả text chunk và ảnh vào cùng một không gian vector bằng CLIP, truy vấn text tìm thẳng vector ảnh.
  3. **Document-as-Image Late Interaction (ColPali / ColQwen):** Render từng trang PDF thành ảnh, nhúng thành multi-vectors (mỗi patch 1 vector) không cần bước OCR hay layout parser, đối sánh MaxSim ở lúc query.

### Câu 52: `[Mid]` Tại sao trong pipeline Multimodal RAG dùng CLIP, người ta vẫn thường phải **lưu kèm caption do VLM sinh ra** cho mỗi bức ảnh?
* Vì hai lý do kỹ thuật thực tế:
  1. **Ảnh khó tự giải thích thông tin chi tiết:** Vector CLIP của một ảnh biểu đồ thường nắm bắt tổng thể ("đây là biểu đồ cột màu xanh"), rất dễ hụt khi người dùng hỏi tên cột cụ thể, năm tài chính hay con số bên trong biểu đồ.
  2. **Khắc phục Modality Gap & Hỗ trợ BM25:** Caption chi tiết (sinh bằng VLM ở bước ingestion) biến nội dung thị giác thành từ khóa cụ thể để tìm kiếm kết hợp cả Vector lẫn **BM25** (từ khóa chính xác như mã sản phẩm, tên quý), giúp tăng Recall rõ rệt.

### Câu 53: `[Staff]` Kiến trúc **ColPali / ColQwen** hoạt động ra sao và bài toán chi phí lưu trữ khi đưa lên production là gì?
* **Cơ chế:** ColPali dùng VLM (PaliGemma / Qwen2-VL) biến ảnh chụp cả trang PDF thành **lưới multi-vectors** (mỗi patch ảnh là một vector, ví dụ ~1024 vector $\times$ 128 chiều cho một trang). Lúc query, câu hỏi được tách thành các token vector và tính điểm tương đồng kiểu **ColBERT Late Interaction (MaxSim)** giữa từng token câu hỏi với tất cả patch vector của trang.
* **Ưu điểm:** Bỏ qua hoàn toàn pipeline parsing PDF phức tạp (OCR, phát hiện bảng, đọc đa cột), vẫn tìm cực chuẩn các trang chứa biểu đồ, chữ nhỏ, sơ đồ.
* **Trade-off lưu trữ:** Nếu 1 trang sinh ~1024 vector 128 chiều (so với 1–5 vector chunk của Text RAG), chi phí RAM/disk tăng hàng trăm lần! Trên production (Qdrant/Vespa), bắt buộc kết hợp **Binary Quantization trên multi-vectors** (nén 32x bộ nhớ) kèm bước rescore lại top ứng viên bằng vector float gốc.

### Câu 54: `[Senior]` Phân tích kiến trúc **Adaptive Verify v3** trong `vision-assistant`: làm thế nào mà p50 giảm từ **`13.4 s` $\to$ `7.3 s`** trong khi độ chính xác vẫn giữ ở **`95.7%`**?
* **Vấn đề trước tối ưu:** Bật chế độ suy luận (`think: true`) cho mọi ảnh làm model tiêu tốn trung bình `~60%` thời gian decode vào suy nghĩ ẩn (p50 `13.4 s` hoặc `20.9 s` khi còn phải swap model).
* **Luồng Adaptive Verify v3 (tối đa `vlm_passes = 2`):**
  1. **Lượt 1 (Fast Pass):** Gọi `gemma4:e4b` với **`think: false`** — nhanh hơn **~`2.5×`**.
  2. **Lưới an toàn OCR:** Chạy `glm-ocr` (trên ảnh `1536 px`) và đối chiếu kết hợp **Deterministic Business Rules** cho tổng tiền, tiền hàng, thuế, MST, ngày, tên, tiền tệ.
  3. **Conditional Retry (Lượt 2):** Nếu **không có cờ** nào (16/20 ảnh trên bộ smoke) $\to$ trả kết quả ngay! **Chỉ khi có cờ** (4/20 ảnh), gateway mới gọi lại `gemma4:e4b` **có suy luận (`think: true`)** và đối chiếu lại với **cùng văn bản OCR đã có** (không chạy OCR lần hai).
* **Kết quả đo:** p50 giảm còn **`7.3 s`** (mean `9.2 s`), `1` cờ thật bắt đúng, `0` cờ sai, giữ nguyên **`95.7%`** trường đúng.

### Câu 55: `[Senior]` Chế độ **chỉ đọc nhanh không OCR (`VLM_THINK=false`, `verify=false`)** đạt `94.3%` với `p50 = 3.4 s` — tại sao `vision-assistant` khẳng định chế độ này **KHÔNG AN TOÀN**?
* Nhìn bề mặt `94.3%` và p50 `3.4 s` (p95 `4.5 s`) có vẻ rất hấp dẫn, nhưng phân tích lỗi chi tiết trên 20 ảnh cho thấy:
  * Model tắt suy luận (`think: false`) phạm **2 lỗi số nghiêm trọng**: đọc **sai tổng tiền (`invoice-11`)** và **bỏ trống mã số thuế (`invoice-09`)**.
  * Quan trọng hơn: khi không có `glm-ocr` đối chiếu độc lập, **validator cấu trúc cũng không phát hiện được 2 lỗi này** (vì `tax_id: null` có thể hợp lệ nếu hóa đơn không in, và tổng tiền sai vẫn đúng kiểu số).
* **Bài học:** Chỉ được phép tắt suy luận (`think: false`) khi đứng trước một **lưới an toàn độc lập** (OCR + validator) có khả năng phát hiện sai số để kích hoạt đọc lại.

### Câu 56: `[Senior]` Tóm tắt kết quả khảo sát **4 Engine OCR** trong `vision-assistant` (`glm-ocr`, `rapidocr`, `easyocr`, `paddleocr`) — tại sao không engine CPU nào thay thế được `glm-ocr`?
*(Đo trên 20 ảnh test, CPU 16 nhân vs `glm-ocr` GPU, trích từ `vision-assistant/STATUS.md`)*:

| Engine | Thời gian / trang | MST | Tổng | Ngày | Tên $\ge 80\%$ bỏ dấu | Tên $\ge 80\%$ giữ dấu |
|---|---:|:---:|:---:|:---:|:---:|:---:|
| **`glm-ocr` (GPU)** | **`3.1 s`** | 14/14 | 20/20 | 20/20 | 17/20 | *(chưa đo cột giữ dấu riêng; ~40% WER dấu, kém easyocr 19/20 nhưng nhanh ~4× và đúng ngày/tổng)* |
| **`rapidocr-onnxruntime` (zh/en)** | `2.8 s` | 14/14 | 20/20 | 20/20 | 18/20 | **`0/20`** |
| **`rapidocr 3.10` + latin PP-OCRv5** | `2.7 s` | 14/14 | 20/20 | `8/20` *(20/20 nếu nới regex)* | 17/20 | **`2/20`** |
| **`easyocr vi`** | `11.8 s` | 14/14 | `19/20` | `16/20` | **20/20** | **`19/20`** |
| **`paddleocr vi`** | `19.9 s` | 14/14 | 20/20 | 20/20 | `13/20` | **`2/20`** |

* **Kết luận kỹ thuật:** Không engine CPU nào thay thế được `glm-ocr` ở bài toán vừa nhanh vừa giữ cấu trúc/dấu tiếng Việt: `rapidocr` đọc số rất tốt (`2.7–2.8 s` CPU) nhưng rụng sạch dấu (`0–2/20`); `easyocr` giữ dấu rất tốt (`19/20`) nhưng chậm gấp **~4 lần** (`11.8 s`) và lại **sai ngày (`16/20`) + sai tổng (`19/20`)**; `paddleocr` chậm tới **`19.9 s`** và vẫn rớt dấu (`2/20`). `rapidocr` chỉ phù hợp nếu dùng làm vòng sàng nhanh chỉ kiểm tra số khi không có GPU.

### Câu 57: `[Mid]` Bài học phương pháp luận khi benchmark OCR tiếng Việt từ bảng khảo sát trên là gì?
* **Bắt buộc tách 2 metric riêng: "Bỏ dấu" và "Giữ dấu"!**
* Nếu chỉ chấm kiểu chuẩn hóa bỏ dấu (accent-stripped), `rapidocr` đạt `18/20` tên, `14/14` MST, `20/20` tổng, `20/20` ngày trong `2.8 s` CPU — nhìn như "ngang hoặc hơn `glm-ocr`"! Chỉ khi đặt cột **`Tên ≥80% giữ dấu`**, sự thật mới lộ ra: **`0/20`**!
* Ngoài ra phải thận trọng với regex trích xuất (như `rapidocr 3.10` bị `8/20` ngày ban đầu do format ngày khác nhau, nới regex lên `20/20`) để không đánh giá nhầm lỗi parser thành lỗi engine OCR.

### Câu 58: `[Senior]` Trình bày kiến trúc pipeline **Đọc toàn bộ PDF ("Đọc toàn bộ chữ")** trong `vision-assistant`?
1. **Preflight & Giới hạn sớm:** Kiểm tra kích thước tệp ($\le 8$ MB demo), số trang tối đa (`MAX_PAGES = 300`), và kiểm tra giới hạn số trang scan (`DEMO_MAX_OCR_PAGES = 30`) **trước khi chạy OCR bất kỳ trang nào** (nếu vượt, trả `413 too_many_pages` ngay).
2. **Inspect Text Layer Trước (`scripts/pdf_inspect.py`):** Dùng PyMuPDF (`fitz`) duyệt từng trang PDF, lấy lớp chữ có sẵn và đánh giá `usable` (xem Câu 59). Trang nào `usable = true` thì lấy thẳng text (`source = text_layer`) với chi phí OCR = **0**.
3. **Render + OCR Từng Trang & Pre-render Pipeline:** Chỉ những trang scan hoặc font hỏng (`usable = false`) mới được render thành ảnh PNG (cạnh dài 2048 px) qua `scripts/render_pdf.py` và đưa cho `glm-ocr`. Trong lúc GPU đang OCR trang $k$, CPU **dựng sẵn (pre-render) ảnh cho trang scan $k+1$** để che giấu độ trễ render.
4. **Job Bất đồng bộ:** Thực thi dưới dạng job (`POST /v1/documents`, `GET /v1/documents/{id}` tiến độ, `GET .../result`, `DELETE` hủy job).

### Câu 59: `[Senior]` Vì sao kiểm tra `len(text) >= 40` khi inspect PDF text layer vẫn có thể sập bẫy? Giải thích 3 điều kiện của `scripts/pdf_inspect.py` trong `vision-assistant`?
* Nhiều file PDF scan hoặc PDF xuất từ phần mềm lỗi font vẫn chứa một lớp text ẩn nhưng toàn ký tự rác (`U+FFFD` , Private Use Area `0xE000..0xF8FF`), hoặc chứa **một ký tự giữ chỗ (missing-glyph placeholder) lặp lại hàng chục lần** (thử nghiệm thật trên PDF chứa 49 ký tự **`U+14FC`** lặp lại!). Nếu chỉ kiểm tra độ dài `>= 40`, hệ thống sẽ tin đó là trang chữ thật và bỏ qua OCR!
* **3 điều kiện đồng thời trong `scripts/pdf_inspect.py`:**
  1. `len(real) >= MIN_CHARS` (`40` ký tự không phải khoảng trắng).
  2. `bad / max(len(real), 1) <= MAX_GARBAGE_RATIO` (`0.2` — tỷ lệ ký tự rác `0xFFFD`, PUA `0xE000..0xF8FF` và control char `< 32` không vượt quá 20%).
  3. **`len(set(real)) >= MIN_DISTINCT_CHARS`** (`5` ký tự khác nhau trở lên) $\to$ loại bỏ ngay trang chứa toàn ký tự lặp như 49 glyph `U+14FC`.

### Câu 60: `[Mid]` Đối chiếu hiệu năng thực tế qua URL công khai của luồng đọc toàn bộ PDF trong `vision-assistant` (PDF số vs PDF scan vs PDF trộn)?
*(Đo ngày 2026-12-01 qua URL công khai Modal + Cloudflare Worker)*:
* **PDF 40 trang có lớp chữ:** Tổng thời gian **`5.3 s`** (gần như chỉ là thời gian upload + inspect), **`0` lần gọi OCR**.
* **PDF quét 20 trang (`2.9 MB`, 100% trang cần OCR):** Gateway xử lý **`61 s`** (**`3.1 s/trang`**), tổng `71 s` tính cả upload, `0` trang lỗi. (Bản test 29 trang, `4.5 MB`: gateway `85 s`, `2.9 s/trang`, `101 s` tổng).
* **PDF trộn 6 trang (2 trang scan):** **`12.9 s`** khi model còn nguội, **`5.5 s`** khi GPU ấm (**`~2.8 s/trang` OCR**).
* **Request 31 trang scan:** Bị từ chối ngay **`413 too_many_pages`** trước khi tốn bất kỳ chu kỳ GPU nào.

### Câu 61: `[Mid]` Trên kết quả đọc PDF scan 20 trang bằng `glm-ocr` (`tax_id` 14/14, `total` 20/20, `issue_date` 20/20, `supplier_name` 17/20 bỏ dấu), tại sao phần số lại hoàn hảo hơn phần tên?
* Trên tập PDF 20 trang, `glm-ocr` đọc trúng **100%** các trường định dạng số chặt (`14/14` MST, `20/20` tổng tiền, `20/20` ngày), và trên bản 29 trang đạt `23/23` MST, `29/29` tổng, `29/29` ngày.
* Tuy nhiên `supplier_name` chỉ đạt `17/20` (bỏ dấu; sai ở `invoice-02`, `invoice-08`, `receipt-07`) và `24/29` trên PDF 29 trang vì tên nhà cung cấp thường có **cỡ chữ cách điệu/in hoa, nằm lẫn gần logo/tiêu đề hóa đơn**, dễ bị chữ cái dính hoặc nhầm ký tự chữ cái (`O`/`D`, `I`/`L`), trong khi tập ký tự của số chỉ có 10 chữ số `0–9` nên tỷ lệ nhầm lẫn thấp hơn nhiều.

### Câu 62: `[Mid]` Khi muốn **Fine-tune VLM nhẹ bằng LoRA**, nên chèn LoRA vào những khối nào của VLM và cần chuẩn bị gì?
* **Khối nào nên train / đóng băng?**
  * **Vision Encoder:** Giữ nguyên (đóng băng) vì khả năng nhìn cơ bản đã rất tốt từ pretrain SigLIP/CLIP.
  * **Projector + LoRA trên Attention của LLM (`q_proj`, `v_proj`...):** Mở khóa train với `LoraConfig(r=16, lora_alpha=32, lora_dropout=0.05, task_type="CAUSAL_LM")` $\to$ chỉ train `~1–2%` tổng tham số. Lưu ý cần chỉ định `target_modules` rõ ràng (hoặc scoped theo module path của LLM) để tránh gắn nhầm LoRA vào các lớp attention của Vision Encoder nếu trùng tên (`q_proj`/`v_proj`).
* **Dữ liệu & Lợi ích:** Chỉ cần vài nghìn cặp `(ảnh, câu hỏi/schema, câu trả lời chuẩn)` đúng domain (ví dụ hóa đơn Việt Nam, phiếu xét nghiệm y tế). Một model 2–3B gắn LoRA chuyên biệt có thể **vượt qua model 7B đa năng** trên đúng loại chứng từ đó mà vẫn chạy nhẹ trên phần cứng nhỏ.

### Câu 63: `[Staff]` Với bài toán **tài liệu scan 200+ trang** (mất > 10 phút ở tốc độ `~3.1 s/trang`), kiến trúc hiện tại của `vision-assistant` sẽ chạm những giới hạn nào và cần thiết kế lại ra sao?
* **Các nút thắt ở kiến trúc hiện tại:**
  1. **Job Store trong RAM gateway:** Giới hạn 16 job, giữ 30 phút $\to$ container Modal tắt sau 2 phút rảnh hoặc restart là mất sạch tiến độ 200 trang!
  2. **Single-GPU Blocking & Timeout:** Một GPU chạy tuần tự 10+ phút sẽ gây `gpu_saturated` (hoặc buộc request tương tác chờ liên tục) và vượt ngưỡng demo `30 trang`.
* **Thiết kế lại ở quy mô Staff:**
  * Chuyển **Job State & Page Results ra Persistent DB/Object Storage** (D1/Postgres + R2), lưu checkpoint từng trang để có thể resume nếu worker restart.
  * **Tách Pool GPU (Interactive Pool vs Batch Pool):** Đẩy job > 10 trang vào Queue chạy trên pool Batch workers riêng (có thể scale nhiều container GPU theo **Page-level Parallelism**, mỗi worker xử lý một dải trang song song), giữ Interactive Pool chuyên phục vụ request 1 ảnh độ trễ thấp.
  * Cân nhắc sử dụng engine OCR nhẹ hơn (như `rapidocr` hoặc batch PaddleOCR/vLLM-served OCR) cho các trang không yêu cầu giữ dấu khắt khe.

### Câu 64: `[Staff]` Thiết kế kiến trúc **Enterprise Multimodal RAG** cho kho `100.000` trang tài liệu hỗn hợp (PDF văn bản số, bảng tài chính phức tạp và hóa đơn scan tiếng Việt)?
1. **Tầng Phân loại & Ingestion Hybrid (Zero-waste OCR):**
   * Chạy bộ kiểm tra text layer (`pdf_inspect` kiểu `MIN_DISTINCT_CHARS` + phát hiện mật độ bảng/hình vẽ).
   * Trang text thuần sạch $\to$ trích xuất thẳng text + chunking theo cấu trúc tiêu đề.
   * Trang chứa bảng phức tạp/biểu đồ hoặc trang scan DPI $\ge 200$ $\to$ chạy **OCR giữ dấu + VLM tạo bản tóm tắt cấu trúc (Markdown table + caption mô tả)**, đồng thời lưu ảnh trang lên Object Storage (R2/S3).
2. **Tầng Indexing Song song (Dual Representation):**
   * **Nhánh Lexical + Semantic Text:** Index nội dung text gốc + caption VLM vào Hybrid Search (Vector + BM25 tiếng Việt).
   * **Nhánh Visual Late-Interaction (tùy chọn cho kho nặng biểu đồ/sơ đồ):** Index ảnh trang bằng ColPali/ColQwen với **Binary Quantization** để cứu các truy vấn thuần thị giác mà caption bỏ sót.
3. **Tầng Retrieval & Generation:**
   * Truy vấn text $\to$ RRF + Rerank $\to$ lấy Top-K gồm cả text chunk lẫn đường dẫn ảnh trang gốc $\to$ truyền **ảnh trang gốc** (không chỉ mỗi text) vào VLM ở bước cuối để trả lời có trích dẫn chính xác vị trí bảng biểu.

---

## Phần 6: Tối ưu GPU, VRAM, Cold Start & Hiệu năng Inference (Câu 65 – 76)

> Ôn lại kiến thức nền: [06 — Project "Trợ lý ảnh"](06-project-vision-assistant.md)

### Câu 65: `[Senior]` Trong `vision-assistant`, quá trình **đo từng bước (telemetry profiling)** trước khi tối ưu đã chỉ ra nút thắt cổ chai thực sự nằm ở đâu?
*(Đo bằng cách gửi đúng payload gateway tới Ollama trên RTX 5060, `invoice-01` `1448×2048`)*:
* **Nạp model khi nguội (`load_duration`):** **`46 s`** $\to$ Nút thắt số 1 với trải nghiệm người dùng lượt đầu $\to$ Giải quyết bằng warmup khi khởi động + `keep_alive: 30m` (hoặc `"-1m"` trên demo).
* **Prefill (`prompt_eval_*` cho `1564` token ảnh + prompt):** Chỉ **`0.24 – 1.4 s`** $\to$ **Không đáng để tốn công tối ưu**.
* **Overhead Gateway Rust (decode ảnh, EXIF, resize, validate JSON):** Chỉ **`0.04 – 0.31 s` (~`3%`)** $\to$ Giữ nguyên.
* **Decode (`eval_*`):** **`8.0 s` cho `1193` token**, trong đó **`~60%` là phần thinking token ẩn**!
* **Kết luận:** Thời gian phản hồi khi GPU ấm bị chi phối gần như hoàn toàn bởi **số lượng token decode** $\to$ dẫn tới thiết kế Adaptive Verify v3 (`think: false` ở lượt đầu).

### Câu 66: `[Senior]` Tại sao khi tốc độ decode đạt **`150–185 token/s`** trên RTX 5060, cách duy nhất để nhanh hơn là **sinh ít token hơn**?
* Quá trình **Decode (autoregressive generation)** sinh từng token một: để sinh 1 token mới, GPU phải đọc lại toàn bộ ma trận trọng số của model (hàng tỷ byte) và toàn bộ **KV Cache** từ VRAM vào nhân tính toán, chỉ để thực hiện một phép nhân ma trận-vector có độ tái sử dụng số học (*arithmetic intensity*) rất thấp.
* Vì vậy, Decode bị nghẽn bởi **Memory Bandwidth Bound (trần băng thông bộ nhớ VRAM)** chứ không phải Compute Bound (FLOPS). Khi Ollama đã bật sẵn Flash Attention và speculative decoding (MTP) để đẩy tốc độ lên `150–185 tok/s` sát trần phần cứng của RTX 5060, ta không thể "ép xung" thêm để mỗi token nhanh hơn đáng kể — đòn bẩy duy nhất còn lại là **giảm tổng số token phải sinh** (tắt thinking ở lượt đầu, prompt ngắn gọn, JSON schema súc tích).

### Câu 67: `[Senior]` Bẫy **VRAM Reporting**: Tại sao tuyệt đối không tin **`size_vram` của Ollama** và cần lưu ý gì khi viết logic **Preflight VRAM**?
* **Sự cố thực tế trong `vision-assistant`:** API `/api/ps` của Ollama có khi báo **`size_vram = 373 MB`** cho một model thực tế đang chiếm gần **`5 GB`** trên GPU! Nếu code preflight VRAM dựa vào con số đó, gateway sẽ tưởng GPU còn trống rộng rồi nạp thêm model $\to$ tràn VRAM hoặc bị đẩy sang CPU offload (chậm đi $10\times$).
* **Cách làm đúng:**
  1. Đo VRAM khả dụng và VRAM sử dụng thực tế qua **`nvidia-smi`** (xử lý duyên dáng trường hợp thiếu `nvidia-smi` thì báo `unavailable` chứ không báo `0`).
  2. **Preflight không được gỡ nhầm model của chính mình hoặc tiến trình của người khác:** Lúc đầu, preflight thấy tổng VRAM trống nhỏ hơn kích thước model liền từ chối mọi request sau request đầu tiên, hoặc tự gỡ model của chính gateway rồi nạp lại mỗi request! Cần kiểm tra xem `VLM_MODEL` / `OCR_MODEL` đã nằm sẵn trong `/api/ps` hay chưa trước khi trừ dung lượng dự kiến, và chỉ được phép giải phóng model *do chính gateway quản lý* nếu GPU đang dùng chung với tiến trình khác.

### Câu 68: `[Senior]` Giải thích bài toán **Dual Model Residency** (`gemma4:e4b` `4.7 GB` + `glm-ocr` `3.1 GB` = `7.8 GB / 8.15 GB`) và vì sao **thứ tự nạp model** lại quan trọng?
* Hai model cùng thường trú vừa khít thẻ 8 GB (`4.7 + 3.1 = 7.8 GB` trên `8.15 GB` VRAM thực).
* **Điều kiện bắt buộc:** Đặt **`OLLAMA_MAX_LOADED_MODELS=2`**.
* **Cạm bẫy thứ tự nạp (VLM trước, OCR sau):**
  * Nếu **nạp `gemma4` (4.7 GB) trước**, sau đó nạp `glm-ocr` (3.1 GB): Ollama thấy còn trống `~3.4 GB`, ước lượng vừa đủ cho `3.1 GB` nên **giữ cả hai cùng nằm trên VRAM**!
  * Nếu **nạp `glm-ocr` trước**, sau đó nạp `gemma4`: do ước lượng bộ nhớ dự phòng của Ollama cho `gemma4` kèm context lớn vượt quá phần VRAM còn lại, Ollama sẽ **âm thầm gỡ `glm-ocr` ra khỏi GPU** để nhường chỗ $\to$ cứ mỗi request `verify` lại phải nạp lại model từ đĩa!

### Câu 69: `[Senior]` Chuyện gì xảy ra với độ trễ của pipeline `verify` nếu GPU chỉ cho phép **`OLLAMA_MAX_LOADED_MODELS=1`** (hoặc bị gỡ model mỗi lượt)?
* *(Số liệu đo thật trên RTX 5060, 20 ảnh smoke trong `vision-assistant`)*:
  * **Dual Residency (`OLLAMA_MAX_LOADED_MODELS=2`):** **`p50 = 7.3 s`**, `p95 = 21.0 s`, `mean = 9.2 s` — **0 lần đổi model**.
  * **Single Residency (`OLLAMA_MAX_LOADED_MODELS=1`):** **`p50 = 14.5 s`**, `p95 = 34.8 s`, `mean = 17.9 s` (tăng gấp **~2 lần** latency do mỗi một ảnh đều phải tháo `gemma4` $\to$ nạp `glm-ocr` $\to$ tháo `glm-ocr` $\to$ nạp lại `gemma4`).
* Tương tự, bản v2 trước khi sửa preflight cũng chịu `p50 = 20.9 s` vì liên tục swap model mỗi ảnh.

### Câu 70: `[Senior]` Tại sao `vision-assistant` cấm chạy song song VLM + OCR (hoặc 2 request VLM) trên cùng một GPU và bắt buộc **`OLLAMA_NUM_PARALLEL=1`**?
* Thoạt nghe, chạy song song lượt VLM và lượt OCR trên cùng 1 GPU (hoặc cho phép 2 request vào cùng lúc) có vẻ tận dụng GPU tốt hơn.
* **Kết quả đo thực nghiệm khi chạy song song trên 1 GPU:** Tốc độ decode bị chia sẻ băng thông bộ nhớ VRAM và tranh chấp slot tính toán khiến tốc độ rơi tự do từ **`182 token/s` xuống còn `34 token/s` (chậm hơn ~`5×` mỗi token!)**, làm tổng thời gian hoàn thành **dài hơn hẳn chạy tuần tự**.
* Vì vậy bắt buộc cấu hình **`OLLAMA_NUM_PARALLEL=1`** và `GATEWAY_MAX_CONCURRENT=1` với Ollama local (trong khi chế độ Cloud API dùng `GATEWAY_MAX_CONCURRENT=4` vì xử lý ở máy chủ từ xa).

### Câu 71: `[Mid]` Lỗi cấu hình `keep_alive` trong Ollama (`"-1"` bị trả HTTP `400`) và hàm `normalize_keep_alive` xử lý ra sao?
* **Lỗi gặp phải:** Trong tài liệu/thói quen của một số API, giá trị `-1` dùng để giữ model vĩnh viễn trong VRAM. Tuy nhiên, khi truyền chuỗi **`"-1"`** cho tham số `keep_alive` trong JSON request tới Ollama, Ollama trả về **HTTP `400 Bad Request`** (vì parser thời lượng của Go chỉ chấp nhận chuỗi có đơn vị thời gian như `"-1m"`, `"30m"` hoặc một số nguyên/số thực thuần JSON, không nhận chuỗi số trần `"-1"`).
* **Cách sửa (`normalize_keep_alive` trong `src/adapters/outgoing/provider/ollama.rs:31-47`):** Chuẩn hóa giá trị chuỗi từ biến môi trường `VLM_KEEP_ALIVE` — nếu là chuỗi số nguyên trần (như `"-1"` hay `"300"`) thì nối thêm hậu tố `"s"` (trả về chuỗi **`"-1s"`**, **`"300s"`**, **không** parse thành integer hay đổi sang `"-1m"`), còn giá trị đã có đơn vị thời gian như `"-1m"` hay `"30m"` thì giữ nguyên trước khi gửi tới Ollama.

### Câu 72: `[Senior]` Giải thích **2 bẫy ẩn gây Cold Start `162 giây`** trên Modal GPU và cách `vision-assistant` rút xuống còn **`29 giây`** ở các lần khởi động sau?
Khi deploy container `gemma4` + `glm-ocr` lên Serverless GPU (Modal), lần khởi động nguội đầu tiên tốn tới **`162 s`** (và lượt đầu tiên chạy mất `88–110 s`) do **2 bẫy ẩn**:
1. **Lazy-loading Filesystem (FUSE / Remote Image Layer):** Dù đã *bake weights vào Docker image*, hệ thống file của container serverless thường chỉ tải lười các block dữ liệu qua mạng khi có tiến trình đọc tới chúng! Khi Ollama bắt đầu suy luận ảnh đầu tiên, tốc độ prefill tụt thảm hại xuống **`6.8 token/s`** vì vừa suy luận vừa chờ kéo weights từ ổ đĩa mạng.
   * **Cách sửa:** Ngay lúc startup container (trước khi phục vụ traffic), chạy đọc tuần tự toàn bộ các file model weights để nạp trước vào **Linux Page Cache**.
2. **CUDA Kernel JIT Compilation trên GPU cũ (như T4):** Với kiến trúc GPU đời cũ hơn (compute capability khác với bản PTX biên dịch sẵn), CUDA phải biên dịch JIT các kernel ngay ở lượt inference đầu tiên $\to$ làm treo hàng chục giây.
   * **Cách sửa:** Cho container chạy thử **1 bức ảnh nhỏ (dummy image warmup)** trước khi mở cổng sẵn sàng, đồng thời gắn biến **`CUDA_CACHE_PATH`** trỏ vào một **Modal Volume bền vững (`vision-assistant-cuda-cache`)**. Nhờ vậy, các lần cold start sau không phải biên dịch lại CUDA JIT, rút tổng thời gian xuống còn **`29 s`** (và lượt request đầu sau khi sẵn sàng chỉ còn `19–25 s`).

### Câu 73: `[Mid]` Chiến lược **GPU Fallback List** và **Lazy Readiness (`/health` + `/v1/demo/status`)** trên Modal trong `vision-assistant` được thiết kế như thế nào?
* **GPU Fallback (`L4 -> A10G -> T4`):** GPU giá rẻ trên cloud rất hay hết chỗ đột xuất (ví dụ chỉ định cứng `L4` từng khiến container Modal treo vô hạn chờ cấp GPU). Khai báo danh sách dự phòng **`["L4", "A10G", "T4"]`** giúp Modal cấp ngay loại GPU nào còn trống.
* **Khởi động đồng bộ & Health Awakening (`modal/gateway_app.py:190-224`, `src/adapters/inbound/http/routes.rs:195-197`):**
  * Container khởi chạy `ollama serve`, sau đó thực thi **tuần tự (synchronously)** các bước `_page_in(MODELS_DIR)`, `_preload(VLM_MODEL)`, `_preload(OCR_MODEL)`, `_warm_inference(...)` cho cả hai model và `cuda_cache.commit()` (`~29 s` khi có JIT cache / `162 s` ở lần build đầu tiên) **trước khi** khởi động gateway HTTP server (`GATEWAY_WARMUP=0`).
  * Trong lúc container đang boot, cổng `/health` chưa mở; khi người dùng mở tab Demo, UI gọi **`GET /v1/demo/status`** mỗi `5 s` để đánh thức container. Worker probe `/health` với timeout **`8 s`** (`STATUS_TIMEOUT_MS = 8_000`) — khi bị timeout lúc đang boot sẽ trả `{ready: false, configured: true}` để UI hiển thị *"GPU đang khởi động"*.
  * Ngay khi `/health` trả `{"status": "ok"}`, `/v1/demo/status` báo `{ready: true, configured: true}` — lúc này **cả hai model đều đã nóng sẵn sàng**.

### Câu 74: `[Mid]` Tại sao Worker lại tách bước đánh thức (`WAKE_TIMEOUT_MS = 140 s`) khỏi bước phân tích (`ANALYZE_TIMEOUT_MS = 280 s`) khi giao tiếp qua Modal web proxy?
* **Giới hạn ngầm của Modal Web Proxy (`~150 s`):** Trong `edge/src/demo.ts:52-54, 330-333`, proxy web của Modal tự ngắt các HTTP request kéo dài khoảng `~150 s` nếu container còn đang bận khởi động lẫn xử lý.
* **Hệ quả khi gửi thẳng `/v1/analyze` lúc GPU đang ngủ:** Tổng thời gian boot container + nạp/warm model + inference dễ vượt ngưỡng cắt của proxy (`~128–150 s`), khiến Worker nhận lỗi HTML/non-JSON từ proxy và trả về **`gateway_error`** trong khi tiến trình bên dưới vẫn chạy tiếp.
* **Choreography chuẩn (`WAKE` trước `ANALYZE`):**
  * UI chủ động poll `/v1/demo/status` để đánh thức container trước.
  * Ngay cả trong `POST /v1/demo/analyze`, Worker cũng gửi một nhịp `GET /health` kèm `WAKE_TIMEOUT_MS = 140 s` để đợi container mở cổng sẵn sàng, rồi mới gửi `POST /v1/analyze` với `ANALYZE_TIMEOUT_MS = 280 s` — giúp request phân tích thực tế trên GPU đã nóng hoàn tất gọn trong `~40 s` (tránh đụng trần `~150 s` của Modal proxy).

### Câu 75: `[Senior]` Nguyên tắc thiết kế **Timeout phân tầng (Layered Timeouts)** cho hệ thống VLM Gateway là gì?
* Một request đi qua chuỗi: `Browser -> Dev Proxy / Cloudflare Worker -> Modal Proxy -> Rust Gateway -> Ollama (OCR / VLM)`.
* **Quy tắc vàng: Timeout tầng ngoài phải LỚN HƠN timeout tầng trong + margin!**
  * **Tầng trong (Gateway -> Ollama):** `OCR timeout = 120 s` (`ocr_timeout`) và `VLM timeout = 420 s` (`vlm_timeout`).
  * **Tầng ngoài Local / Eval (`outer > inner + margin`):** `Vite dev proxy` đặt `UPSTREAM_TIMEOUT_MS = 660 s` (`ui/vite.config.ts:12`) và `eval/run_eval.py` mặc định `600 s` (`VISION_ASSISTANT_TIMEOUT_S`), lớn hơn hẳn `120 + 420 = 540 s` + margin để không cắt ngang request hợp lệ khi GPU local chạy chậm (nhớ cấu hình Vite proxy dài hơn gateway, tránh cắt ở `30 s` tạo request mồ côi!).
  * **Trần Public Worker Demo:** Trên Cloudflare Worker public (`edge/src/demo.ts:54`), đặt `ANALYZE_TIMEOUT_MS = 280 s` do bị giới hạn bởi trần proxy web Modal (`~150 s`) và hạ tầng edge — vì vậy bắt buộc tách pha đánh thức `/health` (`WAKE_TIMEOUT_MS = 140 s`) ra khỏi pha phân tích để một lượt `verify` trên GPU nóng luôn nằm gọn dưới ngưỡng này.

### Câu 76: `[Staff]` Để phục vụ cả tác vụ **Interactive (1 ảnh)** lẫn **Batch (PDF 30+ trang)** trên nền tảng Serverless GPU mà không đánh đổi trải nghiệm người dùng, bạn sẽ thiết kế topology như thế nào?
* **Giới hạn của 1 container (`max_containers=1`):** Dùng chung một GPU khiến PDF dài chiếm dụng thời gian của interactive request (dù có cơ chế yield từng trang vẫn phải chờ xong trang hiện tại `~3 s` + tối đa `20 s`).
* **Kiến trúc Production tách làn (Lane Separation):**
  1. **Interactive Pool (Fast Lane):** Tập trung VLM + OCR dual-residency, phục vụ riêng `/analyze`, đặt `scale-to-zero` window hợp lý (2–5 phút), tối ưu cold start dưới 30s.
  2. **Async Batch Pool (Document Lane):** Nhận job từ Queue (Cloudflare Queues / SQS), chạy trên GPU/CPU workers độc lập (có thể dùng GPU giá rẻ hoặc chia dải trang cho nhiều worker song song), lưu kết quả từng trang vào DB/Object Storage (D1/Postgres + R2).
  3. Nhờ tách pool, một người dùng tải lên PDF scan 200 trang không bao giờ làm sập độ trễ p95 của hàng trăm người dùng đang chụp hóa đơn đơn lẻ.

---

## Phần 7: Kiến trúc Gateway, Bảo mật BYOK (SSRF), Privacy & Concurrency (Câu 77 – 90)

> Ôn lại kiến thức nền: [07 — Tài nguyên & Lỗi thường gặp](07-resources-and-common-pitfalls.md)

### Câu 77: `[Mid]` Hệ thống **4 Privacy Modes** trong `vision-assistant` (`local_strict`, `metadata_only_cloud`, `cloud_assisted`, `explicit_consent`) thực thi nguyên tắc Fail-Closed ra sao?
* **`local_strict`:** Toàn bộ xử lý giữ ở local. Nếu request cố gọi model remote hoặc kèm `artifact_uri` đẩy lên cloud, Worker/Gateway chặn ngay từ tầng API với HTTP **`403 policy_denied`** **trước khi một byte ảnh nào kịp rời khỏi máy**. Tuyệt đối **không** có cơ chế âm thầm fallback lên cloud khi local thiếu VRAM (`503 gpu_preflight`) hay bận (`503 gpu_saturated`).
* **`metadata_only_cloud`:** Chỉ cho phép log/telemetry thông tin vận hành nằm trong `ALLOWED_METADATA_KEYS` (`src/domain/policy.rs`: `request_id, content_sha256, byte_size, mime, model, latency_ms, prompt_tokens, completion_tokens, total_tokens`...), lưu trạng thái/URI job trong D1 `jobs`, và trả `warnings` ở HTTP response chỉ chứa tên field (không chứa giá trị); **cấm tuyệt đối** gửi image bytes, base64, OCR text, prompt chứa OCR text, giá trị field, bbox, tên file hay signed URL.
* **`cloud_assisted` / `explicit_consent`:** Chỉ kích hoạt khi người dùng chủ động tick đồng ý gửi ảnh lên API/GPU demo, và mỗi lượt đi qua remote provider đều gọi `audit_remote_consent` (`src/domain/model.rs`) phát **1 audit event không chứa nội dung** — mã hóa `privacy_mode` và consent vào tên event (`remote_content_consent_<privacy_mode>`, vì các khóa này không nằm trong `ALLOWED_METADATA_KEYS`) kèm payload `{timestamp, provider, model}`.

### Câu 78: `[Senior]` Tại sao tính năng **"BYOK (Mang API của riêng bạn)"** trên server công khai mặc định là một **lỗ hổng SSRF**, và `vision-assistant` đã dựng những lớp khiên nào?
* **Bản chất SSRF (*Server-Side Request Forgery*):** Cho phép người lạ từ Internet nhập `base_url` (qua `options.remote`) để server của bạn gửi HTTP POST kèm dữ liệu tới URL đó đồng nghĩa họ có thể ép server tấn công vào mạng nội bộ (`127.0.0.1`, `169.254.169.254` Cloud Metadata, Redis/DB nội bộ trong VPC, hoặc mạng Tailscale/Modal nội bộ).
* **Phòng thủ chiều sâu trong `vision-assistant` (`remote.rs`) — viết guard & test TRƯỚC khi bật tính năng:**
  1. Bật qua cờ tường minh **`GATEWAY_ALLOW_REMOTE_MODEL=1`** (tắt mặc định ở local).
  2. Chỉ cho phép **`https`** và đúng cổng **`443`**; cấm tuyệt đối `userinfo` (`user:pass@host`) và `query string`.
  3. Chặn theo tên miền: từ chối `localhost`, `.local`, `.internal` và các tên nội bộ.
  4. **Custom DNS Resolver + IP Blocklist:** Kiểm tra cả IP literal lẫn **từng địa chỉ IP sau khi phân giải DNS** — chặn mọi dải Private (RFC 1918), Loopback (`127.0.0.0/8`, `::1`), Link-local (`169.254.0.0/16`, `fe80::/10`), CGNAT (`100.64.0.0/10`), IPv4-mapped IPv6, **NAT64 (`64:ff9b::/96`)** và **6to4 (`2002::/16`)**.
  5. **Cấm HTTP Redirect** (`Policy::none()`), tránh kẻ tấn công trả `302 Location: http://169.254.169.254/...` sau khi vượt qua vòng check URL ban đầu.
  6. Tạo kết nối bằng đúng địa chỉ IP đã được kiểm chứng (**chống DNS Rebinding**) và tắt proxy môi trường (`.no_proxy()`).

### Câu 79: `[Senior]` Tại sao một SSRF Guard bắt buộc phải gọi **`.no_proxy()`** trên HTTP client (như `reqwest::Client`) và kiểm tra **từng IP DNS trả về**?
* **Bẫy Proxy môi trường (`.no_proxy()`):** Trên nhiều server/container có biến môi trường `HTTP_PROXY` hoặc `HTTPS_PROXY`. Nếu không gọi **`.no_proxy()`** trong builder của HTTP client (`remote.rs`), thư viện sẽ đẩy request đi qua proxy server, khiến lớp kiểm tra IP/DNS ở gateway kiểm tra nhầm địa chỉ proxy hoặc để proxy tự phân giải URL tới đích nội bộ nằm sau firewall!
* **Bẫy DNS nhiều bản ghi & DNS Rebinding:** Một tên miền độc hại có thể trả về 2 bản ghi `A`: IP đầu là public (`1.2.3.4`), IP thứ hai là loopback (`127.0.0.1`). Nếu chỉ kiểm tra IP đầu tiên hoặc chỉ kiểm tra tên miền rồi để thư viện HTTP tự phân giải lại lúc kết nối, client có thể rơi vào `127.0.0.1`! Phải kiểm tra **toàn bộ** danh sách IP từ DNS resolver và kết nối trực tiếp tới IP sạch đã xác thực.

### Câu 80: `[Senior]` Thiết kế quản lý API Key theo nguyên tắc **One-way Key Handling** và xử lý sự cố lộ key trong thực tế?
* **Nguyên tắc Key đi một chiều (áp dụng cho cả `DEMO_API_KEY` preset và BYOK `options.remote`):**
  1. Key chỉ nằm trong Worker secret (`wrangler secret put`) hoặc truyền qua memory cho đúng 1 request duy nhất, **không lưu xuống DB/disk**.
  2. Struct `RemoteModel` trong Rust (`src/domain/model.rs:57`) triển khai custom **`Debug`** che giá trị API key thành `"<redacted>"`, và đánh dấu `#[serde(skip_serializing)]` để không bao giờ rò ra response HTTP.
  3. Mọi thông báo lỗi (`400`, `401`, `502 remote_auth_failed`, `502` upstream error) và log đều được test tự động để đảm bảo **không bao giờ chứa API key** hay error body rò rỉ từ upstream.
* **Kỷ luật vận hành (từ `LESSONS.md`):** Tuyệt đối không lưu key trong thư mục scratch tạm (từng bị dọn mất giữa phiên); và nếu một key lỡ bị dán vào khung chat hoặc log trong quá trình debug (như sự cố từng xảy ra với `DEMO_API_KEY`), phải **thu hồi và xoay (rotate) key ngay lập tức**.

### Câu 81: `[Senior]` Khi tích hợp chung một adapter cho mọi host OpenAI-compatible, đâu là 5 khác biệt thực tế dễ gây lỗi giữa các nhà cung cấp?
1. **Tên trường giới hạn sinh token:** Host chuẩn cũ/Ollama/vLLM dùng `max_tokens`, còn nhóm reasoning model của OpenAI (và một số proxy như Vilao `gpt-5.6-luna`) yêu cầu **`max_completion_tokens`**.
2. **Tham số `temperature`:** Nhiều reasoning model báo lỗi `400` nếu gửi `temperature=0`, buộc phải cho cấu hình bỏ qua (`VLM_API_TEMPERATURE=none`).
3. **Mức hỗ trợ Structured Output:** `json_schema` strict (`additionalProperties: false` + `required` đủ mọi key) vs `json_schema` thường vs `json_object` vs host không hỗ trợ (`off`).
4. **Cách phản ứng với `reasoning_effort`:** Có host dùng `minimal/high`, có host dùng `none/high`, có host nhận mà **lờ đi** không đổi hành vi.
5. **Chính sách Retry (`OpenAiCompatProvider`):** Cần phân biệt lỗi tạm thời (**`429`, `500`, `502`, `503`, `504`, `529`** và lỗi `connect`/`request` $\to$ backoff kèm tôn trọng header `Retry-After` có giới hạn trần) với **timeout** (không retry vì đã tiêu hết ngân sách chờ) và lỗi vĩnh viễn (**`400`, `401`, `403`** $\to$ fail-fast, không retry!).

### Câu 82: `[Mid]` Tại sao gửi ảnh qua JSON bằng **mảng số nguyên (`[255, 216, 255, ...]`)** lại là thảm họa hiệu năng và tại sao server phải kiểm tra **Magic Bytes**?
* **JSON Byte Array phình ~`4×`:** Mỗi byte (`0–255`) khi biểu diễn bằng số nguyên trong mảng JSON tốn trung bình `3` chữ số + `1` dấu phẩy + khoảng trắng $\approx$ **4 byte JSON cho 1 byte dữ liệu gốc** (một ảnh `4 MB` phình thành `~16 MB` JSON!). Trong khi **Base64** chỉ tăng kích thước **`~1.33×`** và tốn ít CPU parse mảng JSON ở Cloudflare Worker/Edge hơn rất nhiều (nếu truyền bằng `curl`, nhớ đưa payload lớn qua **`stdin` `--data @-`** để tránh lỗi `"Argument list too long"`).
* **Nhận dạng Magic Bytes ở Server:** Client có thể gửi sai hoặc cố tình giả mạo header `Content-Type: image/png` cho một file thực chất là HTML/JS/ZIP/PDF lỗi. Server phải kiểm tra những byte đầu tiên (`\x89PNG\r\n\x1a\n` cho PNG, `\xff\xd8\xff` cho JPEG, `RIFF....WEBP` cho WEBP, `%PDF-` cho PDF) trước khi đưa cho bộ giải mã.

### Câu 83: `[Senior]` Phân tích 4 lỗ hổng trong **In-memory Job Store** của tính năng đọc toàn bộ PDF được phát hiện trước deploy và cách sửa?
*(Từ bài học thực chiến trong `vision-assistant/LESSONS.md`)*:
1. **Kho job đầy chặn mọi người 30 phút:** Giới hạn tối đa `16` job đếm chung cả job đang chạy lẫn job đã hoàn thành (giữ 30 phút) $\to$ chỉ cần 16 người đọc PDF chữ siêu nhẹ xong, hệ thống từ chối mọi người dùng mới suốt 30 phút! **Sửa:** Áp dụng **eviction policy** — tự động loại bỏ **job đã hoàn thành cũ nhất** khi kho chạm trần 16 (chỉ giữ tối đa 2 job đang chạy đồng thời).
2. **Panic làm treo job vĩnh viễn:** Nếu task xử lý PDF hoảng loạn (panic) giữa chừng, slot đang chạy không được giải phóng và trạng thái job mãi kẹt ở `running`. **Sửa:** Bọc tác vụ trong **panic supervisor** để luôn đánh dấu job thất bại và nhả slot GPU.
3. **Race condition khi hủy ở trang cuối:** Lệnh `DELETE /v1/documents/{id}` gửi vào đúng lúc trang cuối đang chạy xong từng ghi đè trạng thái thành `done` thay vì `cancelled`. **Sửa:** Kiểm tra cờ hủy sau khi xong trang trước khi ghi kết quả cuối.
4. **Giới hạn trần tài nguyên trước khi chạy:** Chặn `too_many_pages` (`413`) ngay sau khi inspect PDF trước khi chạy OCR bất kỳ trang nào.

### Câu 84: `[Staff]` Phân tích bài học xương máu về **GPU Yielding**: Tại sao `sleep 400 ms` giữa các trang PDF vẫn gây `gpu_saturated` cho request tương tác, và cơ chế **Waiter Flag + 20s Wait** giải quyết thế nào?
* **Thất bại của khe thời gian (`sleep 400 ms`):** Tác giả ban đầu cho job PDF nghỉ `400 ms` giữa mỗi trang để nhường GPU. Nhưng khi đo thực tế (cho 1 request tương tác chen ngang lúc đang chạy job PDF 29 trang), request tương tác **vẫn bị `gpu_saturated`!** Nguyên nhân: cửa sổ nghỉ `400 ms` so với thời gian OCR một trang (`~3000 ms`) quá hẹp, và cổng nhận việc (admission) **không hề biết chờ** (fail ngay tức thì nếu thấy slot bận).
* **Giải pháp GPU Yielding có tín hiệu (đã kiểm chứng cạnh tranh):**
  1. Đặt **cờ nguyên tử "có người đang chờ" (`waiter flag`)** khi một request tương tác đến mà GPU đang bận chạy job PDF.
  2. Request tương tác **chờ tối đa `20 s`** thay vì fail ngay.
  3. Trước khi bắt đầu OCR trang tiếp theo, job PDF kiểm tra cờ chờ: nếu thấy có người đang đợi, nó **chủ động nhường slot GPU** cho request tương tác chạy xong trước rồi mới tiếp tục trang kế.
* **Số đo thực chiến (2026-12-01):** Request chen ngang giữa job 29 trang đã **chạy thành công sau `14.8 s`** (tính cả thời gian chờ trang đang chạy dở), còn job PDF vẫn hoàn thành đủ **`29/29` trang trong `84.4 s`**.

### Câu 85: `[Staff]` Sự cố **Cloudflare Rate Limiting Binding không chặn** trong `vision-assistant`: làm sao phát hiện và thay thế bằng bộ đếm nguyên tử D1?
* **Sự cố phát hiện qua Burst Test:** Cấu hình `Rate Limiting` binding của Cloudflare nằm trong `wrangler.jsonc` nhiều ngày với mức `6 lượt/phút/IP` cho `/v1/demo/analyze` và `120/phút/IP` cho tuyến job. Nhưng khi bắn **burst 12 request song song** vào `/v1/demo/analyze` và **300 request song song** vào tuyến poll job, **`0` request nào bị `429`**!
* **Nguyên nhân:** Cloudflare Rate Limiting binding có tính chất cục bộ theo từng POP/edge isolate và đồng bộ bất nhất ở burst song song tốc độ cao — "chạy trên giấy" nhưng vô tác dụng khi bị tấn công burst thật.
* **Khắc phục & Đo lại:** Thay bằng **bộ đếm nguyên tử trong D1 (`demo_usage`) khóa theo `(IP, phút)`** (chỉ cho phép tăng nếu chưa chạm ngưỡng trong một câu lệnh SQL nguyên tử). Kết quả bắn burst kiểm chứng lại:
  * **12 burst** vào `/v1/demo/analyze` $\to$ đúng **6 qua, 6 bị `429`**.
  * **300 poll** vào tuyến job $\to$ **118 qua, 180 bị `429`**.
  * Và giữ chặt hạn mức ngày (`300 lượt/ngày` toàn cục, `100` cho preset API): hủy & hoàn lượt nếu cấp phát vượt khi race.

### Câu 86: `[Senior]` Thiết kế **Idempotency** và **Compare-and-Set (CAS)** cho luồng Queue & Job State trong Edge API (`POST /v1/jobs`, `GET /v1/jobs/:id`)?
* **Idempotency (`Idempotency-Key`):** Khi client gửi `POST /v1/jobs` kèm `Idempotency-Key`, Edge ghi nhận job vào D1. Nếu mạng chập chờn khiến client retry cùng key đó, server trả lại đúng job cũ thay vì tạo 2 job xử lý cùng một hóa đơn.
* **Rollback khi Queue từ chối:** Nếu bước tạo row thành công trong D1 nhưng bước đẩy message vào Cloudflare Queue bị lỗi, server **xóa row job vừa tạo** để lần retry tiếp theo với cùng `Idempotency-Key` có thể tạo lại sạch sẽ thay vì trả về một "job chết" kẹt mãi ở trạng thái chờ.
* **Compare-and-Set (`version`):** Cloudflare Queues đảm bảo *at-least-once delivery* (có thể giao trùng một message hai lần). Mọi thao tác cập nhật trạng thái job đều dùng **CAS trên cột `version`** (`UPDATE jobs SET status=?, version=version+1 WHERE id=? AND version=?`) nên bản giao lặp cũ không thể ghi đè lên trạng thái mới hơn (ví dụ không thể biến `completed` quay ngược về `running`).
* **Trung thực trạng thái:** Job không có `artifact_uri` giữ ở trạng thái **`created`**, tuyệt đối không đánh dấu **`queued`** vì không có worker nào sẽ nhận xử lý nó.

### Câu 87: `[Mid]` Phân tích thiết kế **R2 Presigned Upload** và quy tắc **tách 2 Control Plane** trong `vision-assistant`?
* **Presigned PUT an toàn (`POST /v1/uploads`):**
  * TTL ngắn (**`≤ 15 phút`**).
  * Khóa cứng **`Content-Type`** trong chữ ký upload.
  * Tên object key hoàn toàn do server sinh theo cấu trúc phân vùng (`tenant/owner/<upload_id>/upload` qua `createUploadKey(uploadId)`), không tin tên file của client (chống path traversal / ghi đè file).
  * `JobMessage` đẩy vào Queue chỉ chứa **`{job_id, attempt_id, artifact_uri, policy_version}`** (không chứa byte ảnh hay dữ liệu trích xuất nhạy cảm).
* **Tách 2 Control Plane:**
  * **Public Edge (Cloudflare Worker):** Entrypoint công khai duy nhất ra Internet, giữ các secret `DEMO_GATEWAY_TOKEN`, `EDGE_API_TOKEN`, làm nhiệm vụ auth, rate limit, audit.
  * **Private Gateway (Rust + Axum):** Mặc định chỉ lắng nghe **`127.0.0.1`**; chỉ mở ra địa chỉ khác khi đặt tường minh cả 3 biến (`ALLOW_NON_LOOPBACK_BIND=1`, `BIND_HOST`, `GATEWAY_AUTH_TOKEN`) và vẫn phải đi qua Cloudflare Tunnel — không có cấu hình ngầm mở `0.0.0.0`.

### Câu 88: `[Senior]` Khi cho phép một ứng dụng nội bộ khác (như `knowledge-assistant`) gọi `vision-assistant`, tại sao nên dùng **Service Binding (`/v1/internal/analyze`)** thay vì mở port public?
* **Ưu điểm của Cloudflare Service Binding:** Lưu lượng đi trực tiếp từ Worker `knowledge-assistant` sang Worker `vision-assistant` bên trong mạng nội bộ Cloudflare (zero network hop công khai, không chịu overhead DNS/TLS ngoài Internet, không lộ endpoint public cho bot quét).
* **Thiết kế bảo mật của `/v1/internal/analyze` (2026-12-03):**
  1. Xác thực bằng header **`X-Internal-Token`** (lưu trong secret `INTERNAL_SERVICE_TOKEN`) sử dụng phép **so sánh hằng thời gian (constant-time comparison)** để chống timing attack.
  2. Tách biệt **ngân sách ngày riêng (`INTERNAL_DAILY_LIMIT = 50`)** trong D1 để lưu lượng từ service nội bộ không đốt sạch quota của bản demo công khai (`300/ngày`).

### Câu 89: `[Mid]` Liệt kê các lớp bảo vệ chi phí (**FinOps Guardrails**) giúp một demo GPU + Frontier API công khai không bị "cháy ví"?
Trong `vision-assistant`, chi phí được khóa chặt qua 6 tầng đồng bộ:
1. **Hard Container Cap:** Modal `max_containers = 1`, tự động tắt sau **`120 s` (2 phút)** rảnh.
2. **File & Page Caps:** Giới hạn tải lên **`≤ 8 MB`**, PDF tối đa **`30 trang scan/job`** (`DEMO_MAX_OCR_PAGES`), từ chối `413` trước khi làm việc.
3. **Atomic Per-IP Rate Limit (D1):** **`6` lượt phân tích/phút/IP** và **`120` lượt poll job/phút/IP**.
4. **Global Daily Budget (D1 `demo_usage`):** **`300` lượt/ngày** toàn hệ thống; đáng chú ý là **mỗi trang PDF scan cũng tính trừ vào trần ngày** (tránh 1 người up 10 file 30 trang đốt sạch 300 lượt GPU!).
5. **Preset API Daily Cap:** Hạn mức riêng **`DEMO_API_DAILY_LIMIT = 100/ngày`** cho model API trả phí của chủ demo.
6. **Sample-ID Isolation:** Ảnh mẫu trên server được Worker đọc trực tiếp từ static asset theo `sample_id`, tránh phải upload đi lại hoặc fetch URL ngoài.

### Câu 90: `[Staff]` Nếu nâng cấp `vision-assistant` từ dự án cá nhân 1 người lên nền tảng **Multi-tenant SaaS** chịu tải cao, 4 thay đổi kiến trúc bắt buộc là gì?
1. **Multi-tenant Auth & Tenant Isolation:** Thay token dùng chung đơn lẻ bằng JWT/API Key theo từng `tenant_id`; mọi truy vấn DB, prefix R2 (`tenant_id/...`), rate limit, quota ngày và audit log đều bắt buộc phân vùng theo `tenant_id`.
2. **Externalized Job State & Queue Consumer:** Chuyển job store từ RAM của gateway Rust sang DB bền vững (Postgres/D1) + Redis/Cloudflare Queue consumer thật cho luồng R2 upload để chịu được container restart/scale-out.
3. **Horizontal GPU Autoscaling & Lane Isolation:** Mở `max_containers > 1` với Warm Pool cho Interactive và Batch Worker Pool riêng cho PDF nhiều trang; thay đổi admission control từ 1 lock cục bộ sang điều phối hàng đợi phân tán.
4. **BYOK Secret Vault & Compliance:** Nếu khách hàng lưu API key lâu dài thay vì gửi per-request, bắt buộc mã hóa phong bì (envelope encryption với KMS), xoay key định kỳ và hỗ trợ VPC peering / PrivateLink cho khách hàng doanh nghiệp.

---

## Phần 8: Eval VLM, Testing, Adversarial Review & Production Incident Debugging (Câu 91 – 100)

> Ôn lại kiến thức nền: [06 — Project "Trợ lý ảnh"](06-project-vision-assistant.md)

### Câu 91: `[Senior]` Vì sao `vision-assistant` nhấn mạnh bộ 20 ảnh tổng hợp (`eval/synth/generate.py`) đạt `95.7%` chỉ là **Synthetic Smoke Evidence**, không phải chất lượng thật?
* **Đặc điểm bộ ảnh tổng hợp:** Dù có đủ 4 nhóm (`clean`, `phone_skew`, `small_text_table`, `public_sample`) và Ground Truth chính xác tuyệt đối, ảnh render tự động bằng code vẫn quá sạch sẽ: font chữ sắc nét, không bị nhàu nát, không có bóng tay/ánh đèn lóa chói, không có chữ ký viết tay đè lên con số tổng tiền, và bố cục tuân theo mẫu lập trình sẵn.
* **Nguyên tắc trung thực kỹ thuật (Chuẩn Senior/Staff):**
  * Số `95.7%` chứng minh **pipeline chạy thông, logic schema/validator/OCR/adaptive verify hoạt động đúng hướng** và làm cơ sở so sánh tương đối giữa các cấu hình (v3 vs v1 vs `glm-ocr`).
  * Tuyệt đối **không** được quảng cáo `95.7%` là độ chính xác trên hóa đơn giấy chụp thực tế tại quầy thu ngân — muốn tuyên bố chất lượng thật bắt buộc phải thu thập tập **chứng từ thật có nhãn** (được đồng ý sử dụng) để đánh giá lại.

### Câu 92: `[Mid]` Giải thích thiết kế bộ metrics đánh giá trong `eval/metrics.py` (`score_extraction`, `cer`, `diacritic_error_rate`) và các chi tiết tinh tế khi chấm điểm?
1. **`score_extraction(expected, actual)`:** Chấm từng trường độc lập.
   * **So sánh số học cho tiền tệ:** `"1.250.000"` và `1250000` được tính là khớp.
   * **Chuẩn hóa chuỗi:** Áp dụng Unicode **NFC**, case-fold và chuẩn hóa khoảng trắng để không phạt oan lỗi kỹ thuật gõ phím/mã hóa.
   * **Phân biệt `null` tường minh và thiếu dữ liệu (`eval/metrics.py:125-136`):** Nếu ground truth là non-null (ví dụ `{"tax_id": "0123456789"}`), bỏ sót key `{}` sẽ bị chấm `False` (và ghi `"tax_id"` vào `missing_fields`). Khi ground truth là `None` (`{"tax_id": None}`), `score_extraction` chấm **cả `{"tax_id": None}` lẫn `{}` là `tax_id_correct = True`** (vẫn ghi `"tax_id"` vào `missing_fields` nếu thiếu key), còn nếu model bịa ra giá trị khác null như `"1234567890"` thì chấm `False`; trường không có trong ground truth được bỏ qua.
2. **`cer` (Character Error Rate):** Khoảng cách chỉnh sửa (Levenshtein) cấp ký tự cho các trường văn bản.
3. **`diacritic_error_rate`:** Đo riêng tỷ lệ lỗi **rơi/sai dấu tiếng Việt** trên các trường chữ (bắt chính xác bệnh `"QUÁN PHỞ GÁNH HÀNG RONG"` $\to$ `"QUAN PHO GANH HANG RONG"` cho `1.0`, kể cả khi chuỗi bỏ dấu giống nhau `100%`). Chỉ tính khi trường là văn bản (không tính cho số tiền).

### Câu 93: `[Mid]` Triết lý kiểm thử **`SKIPPED is not PASS`** trong `scripts/validate_all.sh` mang lại giá trị gì trong CI/CD và quá trình phát triển?
* **Hiện tượng phổ biến ở script kiểm tra cẩu thả:** Khi máy thiếu `pytest`, chưa cài `clippy`, hoặc chưa build xong UI, nhiều script in `WARN: skipped` rồi vẫn thoát mã **`0` (Success)** $\to$ hệ thống CI xanh lè trong khi nửa bộ test chưa hề chạy!
* **Thiết kế của `vision-assistant` (`scripts/validate_all.sh`):**
  * Chạy đầy đủ `cargo fmt --check`, `cargo clippy -D warnings`, `cargo test --all`, `pytest` (tự fallback sang `uv run --no-project --with pytest --with pydantic --with jsonschema` nếu `python3` thiếu gói), edge vitest + dry-run bundle, UI vitest + build.
  * Bất kỳ bước nào bị bỏ qua đều in rõ `SKIPPED` kèm lý do, và script **bắt buộc thoát mã `1` với thông điệp `skipped is not a pass`**. Chỉ thoát `0` khi **100% mọi bước đều thực sự chạy và pass**.

### Câu 94: `[Senior]` Sự cố **`inspect.py` che mất thư viện chuẩn `inspect` của Python** và bài học về cô lập môi trường (`python3 -I`) cùng thiết kế error message?
* **Chuyện gì đã xảy ra:** Một file test/stub tạm trong thư mục làm việc được đặt tên là `inspect.py`. Khi gateway gọi `scripts/pdf_inspect.py` hoặc một script Python khác có `import inspect` (hoặc một thư viện bên dưới như `pydantic` gọi `import inspect` từ `sys.path[0]` là thư mục hiện tại), Python đã **nạp nhầm file `inspect.py` cục bộ thay vì stdlib `inspect`**!
* **Bẫy chẩn đoán kép:** Toàn bộ lệnh gọi helper PDF đều chết khi import, nhưng lớp bắt lỗi bên ngoài lại gộp chung mọi lỗi tiến trình con thành thông báo **`"invalid_pdf"`** $\to$ làm kỹ sư tốn thời gian nghi ngờ file PDF hỏng trong khi PDF hoàn toàn bình thường!
* **Cách phòng tránh:**
  1. Không bao giờ đặt tên script/module trùng tên thư viện chuẩn (`inspect.py`, `json.py`, `test.py`, `types.py`...).
  2. Khuyến nghị chạy các script Python helper ở **Isolated Mode (`python3 -I`)** để bỏ qua thư mục hiện tại khỏi `sys.path` và bỏ qua `PYTHONPATH` (lưu ý hiện tại `src/application/pipeline/pdf.rs` vẫn gọi `python3` chưa kèm `-I`).
  3. Phân tách mã lỗi exit code rõ ràng (`scripts/pdf_inspect.py` & `render_pdf.py` quy ước `2`: input PDF không đọc được, `3`: thiếu PyMuPDF; hiện `pdf.rs` nhận diện thiếu PyMuPDF qua chuỗi `"PyMuPDF (import fitz) is required"` trên stderr — nâng cấp lên `-I` kết hợp kiểm tra trực tiếp exit code `3` sẽ chặt chẽ hơn và tránh đánh đồng lỗi crash thành `"invalid_pdf"`).

### Câu 95: `[Senior]` Làm sao kiểm thử code Rust gọi helper Python nặng (như PyMuPDF `fitz`) khi máy dev chưa cài PyMuPDF, và tránh bẫy **flaky test do orphan child process**?
* **Env-var Stub cho Binary Helper:** Để test luồng xử lý PDF trong `cargo test` mà không cần cài PyMuPDF lên máy dev, gateway cho phép trỏ đường dẫn helper qua biến môi trường tới một script stub nhẹ mô phỏng JSON stdout và exit code của `pdf_inspect.py` / `render_pdf.py`. **Lưu ý trung thực:** Test bằng stub chỉ xác nhận logic giao tiếp tiến trình và state machine của Rust, **không** thay thế được việc chạy bằng PyMuPDF thật trên PDF thật (nên cần ghi rõ phần đã kiểm và chưa kiểm trong `STATUS.md`).
* **Bẫy tiến trình con mồ côi (Orphan Child Process):** Trong `scripts/smoke_local.sh`, một subshell lấy mẫu VRAM liên tục chạy vòng lặp chứa `sleep 1`. Khi dừng subshell bằng `kill`, tiến trình `sleep 1` con không chết theo (sống thêm tối đa 1s), làm test `test_multi_gpu_sampler_reports_peak_and_child_exits_after_request` fail chập chờn! Phải viết hàm `stop_sampler` kill cả cây tiến trình con (và tránh dùng `pkill -f` vì dễ khớp trúng chính dòng lệnh shell của bạn gây `exit 144` — hãy dùng `pgrep -x` hoặc lưu chính xác PID).

### Câu 96: `[Mid]` Tại sao **UI E2E Test bằng trình duyệt thật** (11 bước trên URL công khai) lại bắt được những lỗi mà hàng trăm unit test Rust/Vitest/Pytest không thấy?
* **Những lỗi chỉ lộ ra khi chạy trình duyệt thật (Chromium headless trên URL thật):**
  1. **Lỗi chọn nút bằng `startsWith`:** Script test chọn nút theo tiền tố văn bản bằng `startsWith` đã bấm nhầm sang nút chuyển chế độ, vô tình **tắt mất ô đồng ý (consent)**! Khi sửa lại, luôn dùng exact match / `data-testid` ổn định và thiết kế các bước kiểm tra có tính **idempotent**.
  2. **Lỗi bố cục & trạng thái thật:** Kiểm tra tràn ngang trên màn hình **mobile `390 px`**, **dark mode**, lỗi `console.error`, và trạng thái nút đồng ý giữ giữa các lần chạy.
  3. **Hạ tầng chạy test headless:** Trình duyệt Chromium bundled của Playwright trên Ubuntu có thể thiếu thư viện hệ thống (`libnspr4`) $\to$ chuẩn bị sẵn đường chạy dự phòng bằng **Chromium snap** qua CDP để không bị kẹt khâu kiểm chứng giao diện.

### Câu 97: `[Staff]` Quy trình **Adversarial Review đa mô hình trước khi deploy** trong `vision-assistant` đã vận hành thế nào và chứng minh hiệu quả ra sao?
* **Cách tổ chức song song theo thế mạnh từng agent/model:**
  * Giao việc viết docs, rà chữ cũ (grep/audit cơ học), và chạy test cho các worker nhanh/nhẹ.
  * Giao riêng cho một **Adversarial Reviewer** (model mạnh nhất, chỉ có quyền đọc, không tự sửa để giữ góc nhìn phản biện khách quan) soi toàn bộ code mới của tính năng đọc toàn bộ PDF và BYOK trước khi deploy.
  * **Người điều phối giữ quyền tích hợp cuối:** Tự kiểm chứng lại từng phát hiện của reviewer đối chiếu với code trước khi sửa, không mù quáng tin 100%.
* **Kết quả thực chứng (`LESSONS.md`):** Dù toàn bộ unit test tự viết đã xanh, reviewer đối kháng vẫn tóm được **12 vấn đề thật**, bao gồm **2 lỗi nghiêm trọng mức cao** (kho job đầy 30 phút làm sập tính năng cho mọi user khác; job đọc PDF dài cướp sạch GPU của request tương tác) cùng thiếu sót trong dải IPv6 SSRF (`6to4`/`NAT64`), thiếu `.no_proxy()` và trạng thái UI kẹt khi chuyển tab.

### Câu 98: `[Senior]` *(Ticket Production #1)* — *"Khách hàng gọi thẳng `POST /v1/demo/analyze` vào lúc hệ thống demo vắng khách (GPU đang ngủ) thì treo rồi báo `gateway_error` sau ~128 s; ngay sau đó mọi lượt gọi tiếp theo đều bị từ chối với lỗi `503 gpu_saturated`."* Quy trình debug và khắc phục triệt để?
1. **Khoanh vùng nguyên nhân gốc rễ:**
   * Container Modal (`max_containers=1`) đang ở trạng thái sleep. Cuộc gọi thẳng `/analyze` phải gánh toàn bộ thời gian: cấp phát GPU + khởi động container + nạp weights vào page cache + warm 2 model (`~29 s` khi có JIT cache) + thực thi inference.
   * Tổng thời gian chạm ngưỡng timeout ~`128 s` nên Worker/proxy cắt kết nối trả `gateway_error`.
   * Tuy nhiên, request đó **không bị hủy ở Ollama**; container Modal tiếp tục giữ khóa `GATEWAY_MAX_CONCURRENT=1` để chạy nốt việc dở dang $\to$ mọi request sau chen vào đều nhận `503 gpu_saturated`.
2. **Khắc phục 3 lớp:**
   * **Phía Client / UI / Runbook:** Bắt buộc gọi `GET /v1/demo/status` (bên dưới gọi `/health` đánh thức GPU) và chờ `ready: true` trước khi đẩy payload nặng tới `/v1/demo/analyze` (giúp cuộc gọi lạnh sau đó thành công gọn trong `~40 s`).
   * **Phía Cold Start Backend:** Duy trì tối ưu page cache warmup + dummy image JIT + `CUDA_CACHE_PATH` trên Volume (`162 s` $\to$ `29 s`).
   * **Phía Huỷ Request (Cancellation Propagation):** Cần phân biệt hai tuyến xử lý: tuyến streaming `/v1/analyze/stream` (`src/adapters/inbound/http/sse.rs:218-221`) dùng `tokio::select!` theo dõi `sender.closed()` để nhả slot GPU ngay khi client ngắt kết nối; trong khi tuyến non-streaming `/v1/analyze` (`routes.rs`, được `/v1/demo/analyze` sử dụng) **không thể ngắt giữa chừng lời gọi Ollama `stream: false`** đang chạy — nên bắt buộc phải dựa vào bước đánh thức `/health` trước khi gửi payload để tránh đụng ngưỡng treo `128 s`.

### Câu 99: `[Senior]` *(Ticket Production #2)* — *"Người dùng tải lên biên lai có tên quán `'Tiệm Bánh mì Ông Bảy'` (`receipt-06`), hệ thống trả về `supplier_name: 'Tiệm Bánh mì Ông BÃY'`, các con số đúng 100%, JSON hợp lệ và `needs_review = false`."* Giải thích nguyên nhân và thiết kế giải pháp chi phí thấp?
1. **Phân tích tại sao hệ thống im lặng (Silent Failure):**
   * `gemma4:e4b` nhận diện nhầm dấu hỏi (`Ả`) thành dấu ngã (`Ã`) trên chữ in hoa ở phần tên riêng (cùng nhóm với 6/140 lỗi dấu tên trên bộ smoke).
   * Tầng Validator số học không phát hiện được lỗi chính tả tên riêng.
   * Tầng đối chiếu OCR mặc định so tên nhà cung cấp ở **mức bỏ dấu** (`"TIEM BANH MI ONG BAY"` == `"TIEM BANH MI ONG BAY"`) vì `glm-ocr` cũng hay sai dấu nên cố tình bỏ qua để tránh gắn cờ oan $\to$ kết quả là `needs_review = false` dù tên bị sai!
2. **Thiết kế giải pháp chi phí thấp (đã áp dụng cho `receipt-06`):**
   * Không ép VLM chạy lại thêm 1 lượt suy luận đắt đỏ (`~8–12 s`), vì cả OCR và VLM retry đều có thể lặp lại lỗi dấu hoặc gây false positive.
   * Thêm một quy tắc so sánh rẻ ở tầng đối chiếu: kiểm tra nếu tên của VLM và đoạn khớp tương ứng của OCR **trùng nhau khi bỏ dấu nhưng khác nhau khi giữ nguyên dấu**, đẩy thêm cảnh báo nhẹ **`"supplier_name diacritics differ from OCR text"`** (giữ `needs_review = false` ở gateway để không kích hoạt lượt đọc lại VLM, còn UI dựa vào `warnings.length > 0` để hiện nhãn "Cần kiểm tra" và tô dấu cảnh báo cạnh dòng `supplier_name`).
   * Giữ UI luôn đặt **ảnh gốc ngay cạnh tên nhà cung cấp** để người dùng liếc mắt xác nhận khi có cờ.

### Câu 100: `[Staff]` *(Ticket Production #3)* — *"Trong giờ cao điểm, một user đang chạy job đọc PDF scan 29 trang thì user khác bấm phân tích 1 ảnh biên lai bị lỗi ngay; đồng thời log cho thấy một bot gửi 12 request/giây vào endpoint giới hạn `6 lượt/phút` vẫn lọt hết 100%."* Phân tích gốc rễ kép, kiến trúc vá và kịch bản kiểm chứng?
1. **Phân tích 2 lỗi gốc rễ độc lập:**
   * **Lỗi 1 (Thiếu cơ chế nhường GPU có tín hiệu):** Job PDF 29 trang giữ slot GPU liên tục ở từng trang (`~3 s/trang`). Nếu không có hàng đợi hoặc chỉ nghỉ thụ động vài trăm ms không tín hiệu, admission check của request ảnh đơn lẻ thấy GPU bận là fail ngay `503 gpu_saturated`.
   * **Lỗi 2 (Tin tưởng cấu hình Rate Limit trên giấy):** Cloudflare Rate Limiting binding không đồng bộ trạng thái chặt qua các edge isolate ở tốc độ burst cao nên 12 request song song lọt sạch `12/12`.
2. **Giải pháp kiến trúc triệt để:**
   * **Sửa Lỗi 1 (GPU Yielding có tín hiệu):** Thêm **waiter flag** trên GPU mutex: khi request ảnh đơn lẻ đến mà thấy có job PDF đang chạy, nó bật cờ chờ và **đợi tối đa `20 s`**; trước mỗi trang PDF tiếp theo, job tài liệu kiểm tra cờ chờ và chủ động nhường GPU cho request tương tác đi trước. (Với quy mô lớn hơn nữa, tách hẳn GPU pool Interactive và Batch).
   * **Sửa Lỗi 2 (Atomic Rate Limiting ở D1):** Thay binding thụ động bằng bộ đếm nguyên tử trong **Cloudflare D1** khóa theo `(IP, phút)` cho cả `/v1/demo/analyze` (`6/phút`) và tuyến poll job (`120/phút`), kèm trần theo ngày (`300/ngày`).
3. **Kịch bản kiểm chứng sau khi vá (không tin lý thuyết, đo bằng kịch bản cạnh tranh thật):**
   * **Kiểm chứng cạnh tranh GPU:** Bật chạy job PDF 29 trang trên URL công khai, giữa chừng bắn request phân tích ảnh chen ngang $\to$ xác nhận request chen ngang thành công (`~14.8 s` gồm chờ) và job PDF vẫn hoàn tất đủ `29/29` trang (`~84.4 s`).
   * **Kiểm chứng Burst Rate Limit:** Bắn đồng thời `12` request tới `/v1/demo/analyze` và `300` request tới tuyến job $\to$ xác nhận đúng `6` qua / `6` bị `429` và `118` qua / `180` bị `429`.
