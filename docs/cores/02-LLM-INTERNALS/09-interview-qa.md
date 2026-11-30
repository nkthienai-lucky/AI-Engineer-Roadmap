# 100 Câu hỏi Thực chiến & Phỏng vấn AI Engineer — Giai đoạn 2 (LLM Internals)

> Bộ 100 câu hỏi và câu trả lời chuyên sâu dành cho **AI Engineer / LLM Core Developer / Model Optimization Engineer**. Bộ câu hỏi bao quát trọn vẹn kiến thức "bên trong hộp đen của LLM": Tokenizer BPE, RoPE, Causal Self-Attention, Multi-Head/GQA/FlashAttention, Transformer Blocks, Pre-LN vs Post-LN, RMSNorm/SwiGLU, Training Dynamics (Loss, AdamW, Cosine Warmup), LoRA/QLoRA (PEFT), Quantization (GGUF, AWQ, GPTQ), và các bài học đo đạc thực nghiệm từ dự án **Mini-GPT**.

---

## 📌 Mục lục các phần
1. [Phần 1: Tokenization, BPE & Embedding Internals (Câu 1 – 13)](#phần-1-tokenization-bpe--embedding-internals-câu-1--13)
2. [Phần 2: Positional Encoding, RoPE & Mở rộng Ngữ cảnh (Câu 14 – 25)](#phần-2-positional-encoding-rope--mở-rộng-ngữ-cảnh-câu-14--25)
3. [Phần 3: Cơ chế Attention, Causal Mask & GQA / FlashAttention (Câu 26 – 40)](#phần-3-cơ-chế-attention-causal-mask--gqa--flashattention-câu-26--40)
4. [Phần 4: Kiến trúc Transformer Decoder-only, Norms & Activations (Câu 41 – 55)](#phần-4-kiến-trúc-transformer-decoder-only-norms--activations-câu-41--55)
5. [Phần 5: Training Dynamics, Loss, Optimizer & Scaling Laws (Câu 56 – 70)](#phần-5-training-dynamics-loss-optimizer--scaling-laws-câu-56--70)
6. [Phần 6: LoRA, QLoRA & Kỹ thuật Fine-tuning PEFT (Câu 71 – 82)](#phần-6-lora-qlora--kỹ-thuật-fine-tuning-peft-câu-71--82)
7. [Phần 7: Quantization & Tăng tốc Inference (Câu 83 – 92)](#phần-7-quantization--tăng-tốc-inference-câu-83--92)
8. [Phần 8: Debugging, GPU vs CPU & Bài học Thực nghiệm Mini-GPT (Câu 93 – 100)](#phần-8-debugging-gpu-vs-cpu--bài-học-thực-nghiệm-mini-gpt-câu-93--100)

---

## 🎯 Khung Tiêu chuẩn Đánh giá 4 Bậc Ứng viên (Candidate Leveling Rubric)

Để phục vụ tốt nhất cho các buổi phỏng vấn kỹ thuật cấp cao tại Big Tech và AI Labs, toàn bộ 100 câu hỏi trong tài liệu này được thiết kế tương thích với khung đánh giá 4 tầng năng lực:

| Bậc Năng Lực (Level) | Mục Tiêu & Tiêu Chí Đánh Giá (Expectation) | Yêu Cầu Đối Với Câu Trả Lời |
|---|---|---|
| **Junior AI Engineer** *(Pass)* | Nắm vững khái niệm cơ bản, cơ chế vận hành của Transformer và các module chính. | Trình bày đúng định nghĩa (Attention, BPE, RoPE, AdamW, KV Cache, LoRA rank), nhớ công thức tổng quát, hiểu luồng dữ liệu (Data flow). |
| **Mid-level AI Engineer** *(Solid)* | Nắm chắc cơ sở toán học, triển khai được mã nguồn PyTorch/NumPy thực tế, debug được tensor shape. | Chứng minh toán học ($\text{Var}(QK^T) = d_k$, tích vô hướng RoPE $\langle R_m q, R_n k \rangle$, LoRA rank decomposition), viết được code an toàn (Safe Softmax, Online BPE merge), hiểu trade-off cơ bản. |
| **Senior AI Engineer** *(Strong)* | Phân tích sâu các hiện tượng hệ thống, đánh giá trade-off phần cứng, tối ưu hóa huấn luyện và suy luận thực chiến. | Phân tích Softmax Saturation, Roofline Model (Compute-bound vs Memory-bound, điểm chuyển dịch Batch size), bản chất CUDA kernel launch overhead trên CPU L3 vs GPU, cơ chế PagedAttention/Continuous Batching, lượng tử hóa thực tế (AWQ vs GPTQ). |
| **Staff / Principal AI Engineer** *(Distinguished)* | Thiết kế và giải quyết các bài toán biên cấp độ kiến trúc, tối ưu hóa phần cứng sâu và hạ tầng phân tán quy mô lớn. | Nắm vững DeepSeek MLA Matrix Absorption, FlashAttention-3 (TMA, Warp-specialization, Online Softmax recurrences), Speculative Decoding Rejection Sampling math, MoE Aux-loss-free routing, StreamingLLM Attention Sinks & KV Cache eviction dài hạn. |

---

## Phần 1: Tokenization, BPE & Embedding Internals (Câu 1 – 13)

### Câu 1: Trình bày thuật toán Byte-Pair Encoding (BPE) từ đầu. Thuật toán này huấn luyện từ điển (vocab) và token hóa chuỗi mới như thế nào?
**Bản chất thuật toán:**
1. **Khởi tạo:** Bắt đầu bằng tập từ vựng cơ sở gồm 256 byte đơn lẻ (0–255). Mọi chuỗi văn bản UTF-8 đều biểu diễn được dưới dạng dãy byte này mà không bị lỗi Out-of-Vocabulary (OOV).
2. **Huấn luyện (Train):**
   * Đếm tần suất xuất hiện của tất cả các cặp token liền kề $(t_i, t_{i+1})$ trong toàn bộ kho ngữ liệu.
   * Chọn cặp có tần suất cao nhất, gộp thành token mới có ID bằng `len(vocab)` (bắt đầu từ 256).
   * Thay thế cặp đó bằng token mới và lưu lại quy tắc hợp nhất: `merges[(pair)] = new_id`.
   * Lặp lại cho đến khi từ điển đạt kích thước mong muốn (`vocab_size`).
3. **Mã hóa (Encode):**
   * Nhận chuỗi mới $\to$ chuyển thành dãy byte.
   * Áp dụng tuần tự các quy tắc trong `merges` theo đúng thứ tự ưu tiên đã học được trong quá trình train để ghép các token lại với nhau.

### Câu 2: Tại sao Byte-level BPE (như GPT-2/GPT-4/Qwen) giải quyết triệt để lỗi Out-Of-Vocabulary (OOV) mà WordPiece hay character-level không làm được?
* **Character-level / WordPiece truyền thống:** Dựa vào ký tự Unicode. Khi gặp một ký tự lạ (emoji mới, ký tự cổ, bảng chữ cái hiếm), mô hình phải gán nhãn `<UNK>` (Unknown), làm mất hoàn toàn thông tin.
* **Byte-level BPE:** Bảng mã UTF-8 biểu diễn mọi ký tự trên thế giới thành chuỗi từ 1 đến 4 bytes. Vì từ điển BPE khởi đầu từ 256 giá trị byte (0x00 đến 0xFF), mọi chuỗi ký tự bất kỳ đều được phân rã thành các byte hợp lệ. Quá trình Encode $\to$ Decode đảm bảo tính toàn vẹn (Lossless Roundtrip) 100%.

### Câu 3: Kỹ thuật Regex Pre-splitting trong GPT-4 / minbpe (`RegexTokenizer`) giải quyết vấn đề gì so với `BasicTokenizer`?
**Bản chất:** `BasicTokenizer` đếm cặp byte trên toàn bộ dòng văn bản mà không có ranh giới từ. Điều này dẫn đến việc học các merge vô nghĩa xuyên qua ranh giới từ hoặc dấu câu (ví dụ: gộp chữ cái cuối của từ trước với dấu phẩy hoặc khoảng trắng đầu từ sau).
* **GPT-4 Regex Split Pattern:**
  `r"""'(?i:[sdmt]|ll|ve|re)|[^\r\n\p{L}\p{N}]?+\p{L}+|\p{N}{1,3}| ?[^\s\p{L}\p{N}]++[\r\n]*|\s*[\r\n]|\s+(?!\S)|\s+"""`
* **Tác dụng:** Tách văn bản thành các khối con độc lập (từ, số tối đa 3 chữ số, dấu câu, khoảng trắng). Thuật toán BPE chỉ được gộp các cặp byte **bên trong cùng một khối con**, ngăn chặn việc gộp chéo.
* **Bằng chứng thực nghiệm (từ project Mini-GPT):** Trên cùng tập dữ liệu Shakespeare 1.11M ký tự, cùng vocab 500:
  * Char-level: 1.000 token/char.
  * Basic BPE: 0.515 token/char (574.057 tokens).
  * Regex BPE: **0.496 token/char (553.176 tokens)** $\to$ Nén tốt hơn 3.8% và loại bỏ hoàn toàn các merge rác.

### Câu 4: Cạm bẫy thực tế của Regex Pattern GPT-4 khi tách dấu câu và số là gì?
*(Bài học thực chiến từ `mini-gpt/LESSONS.md`)*
1. **Tiền tố khoảng trắng không gắn với số:** Chuỗi `" 123"` bị tách thành `" "` + `"123"` vì toán tử sở hữu `?+` chỉ ghép khoảng trắng đứng trước **chữ cái** (`\p{L}+`), không ghép trước chữ số.
2. **Dấu câu gắn với từ theo sau:** Chuỗi `"a,b a,b"` bị tách thành `['a', ',b', ' a', ',b']` — dấu phẩy bị kéo về từ phía sau chứ không đứng riêng như trực giác ban đầu.

### Câu 5: Tỷ lệ nén (Compression Ratio - token/char) ảnh hưởng trực tiếp thế nào đến chi phí tính toán Attention $O(n^2)$?
Nếu một tokenizer có tỷ lệ nén tốt gấp đôi (ví dụ giảm từ 1.0 token/char xuống 0.5 token/char):
1. **Context Window chứa được lượng thông tin gấp đôi:** Cùng một context 2048 tokens, bạn chứa được 4096 ký tự thay vì 2048 ký tự.
2. **Chi phí tính toán Attention giảm 4 lần:** Ma trận Attention có kích thước $N \times N$. Khi chuỗi token $N$ giảm đi một nửa ($N/2$), số phép tính dot-product giảm từ $N^2$ xuống $\frac{N^2}{4}$ (tiết kiệm 75% chi phí tính toán ma trận score).

### Câu 6: Tại sao các model pre-train thuần tiếng Anh khi tokenize tiếng Việt lại bị hiện tượng "token inflation" (lạm phát token)?
Vì kho ngữ liệu train BPE không có tiếng Việt, các từ tiếng Việt không bao giờ được gộp thành merge ID lớn. Một từ tiếng Việt có dấu (như "nguyễn") bị vỡ vụn thành 4–6 byte tokens đơn lẻ. Trong khi đó, các model như Qwen 2.5 được train trên kho ngữ liệu đa ngữ lớn, có các rule merge chuyên cho tiếng Việt $\to$ tỉ lệ token/char giảm mạnh về 1.1–1.3 token/từ.

### Câu 7: Tokenizer Special Tokens: `<|endoftext|>`, `<|im_start|>`, `<|im_end|>` được xử lý thế nào để không bị vỡ thành byte rời?
Special tokens không đi qua quy trình mã hóa BPE thông thường. Tokenizer quản lý một bảng tra cứu đặc biệt (`special_tokens: dict[str, int]`). Khi gặp chuỗi khớp chính xác với regex của special token, nó lập tức gán ID đặc biệt tương ứng mà không tách thành các byte con.

### Câu 8: Embedding Layer trong Transformer bản chất là gì? Tại sao gọi nó là "bảng tra cứu" (Lookup Table)?
Ma trận Embedding $W_E$ có kích thước $\text{Vocab\_Size} \times d_{\text{model}}$. Khi đưa vào một Token ID $k$ (số nguyên):
* Về mặt toán học: Là phép nhân vector one-hot $e_k \times W_E$.
* Về mặt cài đặt kỹ thuật trong PyTorch (`nn.Embedding`): Không nhân ma trận (lãng phí bộ nhớ), mà chỉ đơn thuần là thao tác chỉ mục mảng `W_E[k]` để lấy ra hàng thứ $k$ có kích thước $d_{\text{model}}$.

### Câu 9: Weight Tying (Buộc trọng số) giữa Embedding Layer và Final LM_Head là gì? Khi nào nên và không nên dùng?
* **Bản chất:** Dùng chung một ma trận trọng số $W$ cho cả tầng Embedding đầu vào ($x = W[idx]$) và tầng Linear đầu ra ($\text{logits} = x W^T$).
* **Lợi ích:** Tiết kiệm một lượng tham số khổng lồ ($\text{Vocab\_Size} \times d_{\text{model}}$). Ví dụ với vocab 150k và hidden 4096, tiết kiệm tới $150.000 \times 4096 \approx 614\text{ triệu tham số}$ (~1.2 GB VRAM FP16).
* **Đánh đổi:** Buộc không gian biểu diễn input và output phải đối xứng, có thể làm giảm nhẹ độ chính xác trên các mô hình siêu lớn (>13B). Các mô hình hiện đại lớn thường tách riêng ma trận (untied weights).

### Câu 10: Cosine Similarity giữa hai vector embedding được tính như thế nào? Tại sao dot-product đơn thuần chưa đủ?
$$\text{Cosine Similarity}(u, v) = \frac{u \cdot v}{\|u\| \|v\|}$$
Dot product đơn thuần phụ thuộc vào độ lớn (magnitude/norm) của vector. Trong mạng nơ-ron, một từ xuất hiện nhiều lần có thể có độ dài vector $\|u\|$ lớn hơn các từ hiếm. Chuẩn hóa chia cho độ dài vector giúp Cosine Similarity chỉ đo góc giữa 2 vector trong không gian ngữ nghĩa, loại bỏ nhiễu về độ dài.

### Câu 11: Sự khác biệt giữa Tokenizer của Llama 3 (`tiktoken`-based 128k) và Llama 2 (`sentencepiece`-based 32k)?
1. **Công nghệ:** Llama 2 dùng SentencePiece BPE; Llama 3 chuyển sang Tiktoken BPE (tương tự GPT-4).
2. **Kích thước Vocab:** Tăng từ 32.000 lên 128.256 tokens.
3. **Hiệu năng:** Tăng tỷ lệ nén lên 15% cho tiếng Anh và hơn 30% cho các ngôn ngữ ngoài tiếng Anh (tiếng Việt, tiếng Trung), giúp mô hình xử lý cùng một lượng văn bản với ít token hơn hẳn.

### Câu 12: Byte Fallback trong SentencePiece là gì?
Khi tokenizer gặp một ký tự không có trong từ điển Unicode, thay vì thay bằng `<unk>`, nó phân rã ký tự đó thành các byte UTF-8 và tìm các token đại diện cho từng byte (ví dụ `<0xE1>`). Đây là cách SentencePiece giả lập hành vi byte-level để tránh OOV.

### Câu 13: Tại sao không dùng trực tiếp Word2Vec hay GloVe cho LLM hiện đại mà phải học Embedding cùng lúc với Transformer?
Word2Vec và GloVe tạo ra vector tĩnh: Từ "bank" trong "river bank" và "bank account" có vector giống hệt nhau. LLM cần tầng Embedding khởi tạo linh hoạt để các tầng Self-Attention phía sau liên tục cập nhật và tạo ra **Contextualized Embedding** (vector động biến đổi tùy theo ngữ cảnh xung quanh).

---

## Phần 2: Positional Encoding, RoPE & Mở rộng Ngữ cảnh (Câu 14 – 25)

### Câu 14: Tại sao kiến trúc Transformer bắt buộc phải có Positional Encoding? Nếu bỏ qua thì điều gì xảy ra?
**Bản chất:** Phép tính Self-Attention hoàn toàn độc lập với vị trí (Permutation Equivariant):
$$\text{Attention}(Q, K, V) = \text{Softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$
Nếu tráo đổi vị trí của các từ trong câu (ví dụ: *"Chó cắn người"* thành *"Người cắn chó"*), ma trận tích vô hướng $QK^T$ chỉ bị hoán vị các hàng và cột tương ứng; mô hình không có cách nào biết được trật tự trước-sau của các từ. Positional Encoding đưa thông tin thứ tự không gian vào chuỗi để phá vỡ tính bất biến này.

### Câu 15: Phân biệt Absolute Positional Embedding (Learned/Sinusoidal) và Relative Positional Encoding.
* **Absolute Positional Embedding (GPT-2, BERT):** Gán một vector vị trí cố định $P_i$ cho vị trí thứ $i$ và cộng thẳng vào token embedding: $x_i = E_i + P_i$.
  * *Hạn chế:* Không ngoại suy được ngoài độ dài huấn luyện (nếu train 2048, đến token 2049 model không có embedding $P_{2049}$).
* **Relative Positional Encoding (T5, RoPE):** Không quan tâm vị trí tuyệt đối của từ trong văn bản, mà mã hóa khoảng cách tương đối giữa từ $i$ và từ $j$ ($i - j$). Giúp mô hình hiểu khái niệm "từ này đứng ngay trước từ kia" bất kể chúng nằm ở đầu hay cuối tài liệu.

### Câu 16: Rotary Position Embedding (RoPE) là gì? Tại sao RoPE là tiêu chuẩn thống trị của 100% LLM hiện đại (Llama, Qwen, Mistral)?
**Bản chất toán học:** RoPE không cộng vector vị trí vào embedding, mà **xoay vector Query và Key trong không gian 2D phức** theo một góc tỉ lệ thuận với vị trí của token.
Với vector 2D $[x_1, x_2]$ ở vị trí $m$:
$$R_{\Theta, m} x = \begin{pmatrix} \cos m\theta & -\sin m\theta \\ \sin m\theta & \cos m\theta \end{pmatrix} \begin{pmatrix} x_1 \\ x_2 \end{pmatrix}$$
Tích vô hướng giữa Query ở vị trí $m$ và Key ở vị trí $n$:
$$\langle R_m q, R_n k \rangle = q^T R_m^T R_n k = q^T R_{n-m} k$$
* **Tính trực giao & Bảo toàn chuẩn vector ($L_2$ Norm Preservation):** Vì mỗi khối xoay $R_i(m\theta) \in SO(2)$ có $R_i^T R_i = I_2$, ma trận RoPE toàn phần $R_{\Theta, m} \in SO(d_k)$ thỏa mãn $R_{\Theta, m}^T R_{\Theta, m} = I_{d_k}$. Do đó:
  $$\|R_{\Theta, m} q\|_2^2 = q^T (R^T R) q = q^T I q = \|q\|_2^2 \implies \|R_{\Theta, m} q\|_2 = \|q\|_2$$
  RoPE chỉ xoay góc pha mà không làm biến dạng độ lớn của Query/Key, loại bỏ hoàn toàn nguy cơ trôi dạt năng lượng khi context kéo dài.
**Ưu điểm tuyệt đối:** Tích vô hướng tự nhiên chỉ phụ thuộc vào khoảng cách tương đối $m - n$. RoPE bảo toàn độ dài vector, giảm dần ảnh hưởng khi khoảng cách xa (Long-term decay) và hỗ trợ mở rộng context window dễ dàng qua nội suy tần số.

### Câu 17: Phân tích trực giác hình học của RoPE: Tại sao vector biểu diễn của token bị xoay?
Hãy tưởng tượng vector Query và Key là các kim đồng hồ. Token ở vị trí $m=0$ đứng ở góc 0 độ; token ở vị trí $m=1$ bị xoay đi góc $\theta$; vị trí $m=2$ bị xoay $2\theta$. Tích vô hướng (đo độ tương đồng) giữa hai kim đồng hồ chỉ phụ thuộc vào **độ chênh lệch góc quay giữa hai kim** ($m - n$), hoàn toàn không phụ thuộc vào thời điểm kim đồng hồ bắt đầu quay.

### Câu 18: Tham số Base Frequency $\theta = 10.000$ trong RoPE gốc là gì? Tại sao Llama 3 nâng lên $\theta = 500.000$?
* **Công thức tần số góc:** $\theta_i = \theta_{\text{base}}^{-2(i-1)/d_k}$ (với $i \in [1, d_k/2]$).
  > [!IMPORTANT]
  > **Lưu ý chuẩn hóa chiều:** Số chiều $d_k$ ở đây bắt buộc là **Head Dimension** ($d_k = d_{\text{model}} / H$, thường là $64$ hoặc $128$), **TUYỆT ĐỐI KHÔNG PHẢI** $d_{\text{model}}$ ($4096$). (Khác với Sinusoidal gốc của Vaswani 2017 cộng vào full embedding, RoPE xoay độc lập trên từng attention head).
* Ở các chiều thấp ($i=1$), góc xoay rất nhanh (bắt quan hệ ngữ pháp gần kề). Ở các chiều cao ($i=d_k/2$), góc xoay cực kỳ chậm (bắt ngữ cảnh xa).
* Khi tăng context từ 2k lên 128k (Llama 3), góc quay ở các chiều chậm bị lặp chu kỳ hoặc mất độ phân giải nếu giữ base 10.000. Nâng $\theta_{\text{base}} = 500.000$ (hoặc 1.000.000) làm chậm tốc độ quay của các chiều cao, ngăn chặn việc sóng RoPE bị "cháy vòng" khi chuỗi văn bản kéo dài tới 128.000 tokens.

### Câu 19: Kỹ thuật Position Interpolation (PI) mở rộng context window hoạt động như thế nào?
Để mở rộng context từ $L$ lên $L'$ ($L' > L$):
Thay vì bắt model học vị trí mới $m > L$ (ngoại suy - extrapolation thường làm loss bùng nổ), ta **co giãn tuyến tính vị trí**:
$$m' = m \times \frac{L}{L'}$$
Ví dụ muốn mở rộng 2k lên 4k, vị trí 4000 được ánh xạ về vị trí 2000. Mô hình chỉ phải nội suy (interpolation) giữa các điểm đã học, giúp fine-tune mở rộng context chỉ trong vài trăm steps.

### Câu 20: YaRN (Yet another RoPE extensioN) vượt trội hơn Position Interpolation ở điểm nào?
Position Interpolation co giãn đồng đều tất cả các chiều tần số, làm mất các đặc trưng cục bộ ở chiều xoay nhanh (mất khả năng phân biệt từ đứng sát nhau). YaRN chia không gian thành 3 dải:
1. Chiều tần số cao: Không co giãn (giữ nguyên độ phân giải ngữ pháp cục bộ).
2. Chiều tần số thấp: Co giãn hoàn toàn (nội suy context xa).
3. Chiều trung gian: Hòa trộn mượt mà (smooth blend) giữa 2 chế độ.

### Câu 21: ALiBi (Attention with Linear Biases) là gì và tại sao ít phổ biến hơn RoPE trong các LLM dense lớn?
ALiBi cộng trực tiếp một độ lệch tuyến tính phạt khoảng cách vào ma trận attention cho từng head $h \in \{1, \dots, H\}$:
$$\text{Score}_{ij}^{(h)} = q_i k_j^T - m_h \cdot |i - j|, \quad \text{với } m_h = 2^{-\frac{8h}{H}}$$
Ưu điểm: Ngoại suy context cực tốt mà không cần positional embedding.
Nhược điểm: Khi kết hợp với các kỹ thuật lượng tử hóa KV Cache hoặc FlashAttention tối ưu sâu, cấu trúc cộng bias tuyến tính của ALiBi kém tương thích và khó mở rộng hơn so với phép xoay vector độc lập của RoPE.

### Câu 22: Tại sao RoPE chỉ áp dụng cho Query và Key mà TUYỆT ĐỐI KHÔNG áp dụng cho Value ($V$)?
Vì mục tiêu của Attention là dùng Query và Key để tính ra **trọng số chú ý** (Attention Weights - thể hiện vị trí tương quan giữa các từ). Vector Value ($V$) là nơi chứa **nội dung ngữ nghĩa** được gom tụ về output:
$$\text{Output} = \sum_j \text{Weight}_{ij} V_j$$
Nếu xoay cả vector Value, ta làm biến dạng không gian ngữ nghĩa của nội dung khi cộng dồn, làm hỏng biểu diễn tầng tiếp theo.

### Câu 23: Làm thế nào để cài đặt RoPE hiệu quả trong PyTorch mà không cần tạo ma trận xoay 2D khổng lồ? Cạm bẫy giữa 2 quy ước cài đặt là gì?
Sử dụng công thức lượng giác tương đương:
$$R_{\Theta, m} x = (x \odot \cos m\theta) + (\text{rotate\_half}(x) \odot \sin m\theta)$$
* **Quy ước LLaMA / Hugging Face (Split-half):** Chia nửa vector thành $[x_1, x_2]$ với $x_1 = x[..., :d/2]$ và $x_2 = x[..., d/2:]$:
  $$\text{rotate\_half}(x) = [-x_2, x_1] = \text{torch.cat}((-x[..., d//2:], x[..., :d//2]), \dim=-1)$$
* **Quy ước RoFormer gốc & GPT-NeoX (Interleaved):** Ghép cặp phần tử xen kẽ $[(x_0, x_1), (x_2, x_3), \dots] \implies [-x_1, x_0, -x_3, x_2, \dots]$.
* *Cạm bẫy thực tế:* Hai cách hoán vị này không tương thích với nhau. Nạp trọng số checkpoint LLaMA vào code theo chuẩn GPT-NeoX mà không đổi thứ tự tensor sẽ khiến mô hình sinh ra chuỗi văn bản vô nghĩa (gibberish).

### Câu 24: Hiện tượng "Attention Sink" (Cửa xả Attention) trong chuỗi dài là gì?
Khi sinh chuỗi dài vô tận, các nhà nghiên cứu phát hiện mô hình luôn dồn một lượng trọng số chú ý khổng lồ vào **4 token đầu tiên** của prompt (bất kể chúng có ý nghĩa gì). Các token đầu tiên này đóng vai trò là "cửa xả" (sink) để chứa phần xác suất dư thừa của Softmax. Nếu cắt bỏ 4 token đầu tiên này khi sliding window, perplexity của mô hình sẽ lập tức bùng nổ (crash chất lượng văn bản).

### Câu 25: Context Window Extension: Tinh chỉnh (fine-tune) bao nhiêu bước là đủ để model làm quen với context mới sau khi scale RoPE?
Thường chỉ cần từ 500 đến 2.000 steps trên tập dữ liệu văn bản dài (Long-context corpus) với kỹ thuật LoRA/Full-finetune. Do RoPE đã biến bài toán ngoại suy thành nội suy, mô hình nhanh chóng thích nghi với các tần số mới mà không cần train lại từ đầu.

---

## Phần 3: Cơ chế Attention, Causal Mask & GQA / FlashAttention (Câu 26 – 40)

### Câu 26: Viết công thức Scaled Dot-Product Attention và giải thích tại sao bắt buộc phải chia cho $\sqrt{d_k}$?
$$\text{Attention}(Q, K, V) = \text{Softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V$$
**Bản chất toán học:** Giả sử các phần tử của $Q$ và $K$ là các biến ngẫu nhiên độc lập có kỳ vọng 0 và phương sai 1. Tích vô hướng $q \cdot k = \sum_{i=1}^{d_k} q_i k_i$ là tổng của $d_k$ phần tử $\implies$ Phương sai của tích vô hướng sẽ là $d_k$.
* Nếu $d_k$ lớn (ví dụ $d_k = 128$), giá trị tích vô hướng có độ lớn rất lớn (hàng trăm).
* Khi đưa các số quá lớn vào hàm Softmax, Softmax bị bão hòa: Đẩy xác suất về gần 0 hoặc 1, gradient ở vùng bão hòa tiến về 0 $\implies$ **Hiện tượng biến mất đạo hàm (Vanishing Gradients)**, mô hình ngừng học.
* Chia cho $\sqrt{d_k}$ đưa phương sai trở về 1, giữ Softmax ở vùng tuyến tính nhạy cảm nhất.

### Câu 27: Causal Mask (Mặt nạ nhân quả) hoạt động như thế nào trong Decoder-only Transformer?
**Cơ chế:** Trong bài toán sinh ngôn ngữ tự hồi quy (Autoregressive), token ở thời điểm $t$ chỉ được phép nhìn thấy các token quá khứ $t' \le t$, không được nhìn thấy tương lai $t' > t$.
* Cài đặt: Tạo một ma trận tam giác dưới `torch.tril(ones(T, T))`.
* Ở các vị trí tương lai ($t' > t$), gán giá trị bằng $-\infty$ (hoặc $-1e9$).
* Khi đi qua Softmax: $\exp(-\infty) = 0$, triệt tiêu hoàn toàn sự chú ý tới các token tương lai.

### Câu 28: Tại sao độ phức tạp tính toán và bộ nhớ của Causal Self-Attention là $O(N^2)$?
Ma trận $Q$ có kích thước $(N \times d)$, ma trận $K^T$ có kích thước $(d \times N)$.
Phép nhân $QK^T$ tạo ra một ma trận Score có kích thước $N \times N$:
* Tính toán: $N \times N \times d$ phép nhân $\implies O(N^2 \cdot d)$.
* Lưu trữ bộ nhớ: Ma trận Score chiếm $N \times N$ phần tử trong VRAM.
Khi độ dài chuỗi $N$ tăng gấp 10 lần (từ 1k lên 10k), chi phí tính toán và bộ nhớ tăng gấp **100 lần**.

### Câu 29: Phân biệt Multi-Head Attention (MHA), Multi-Query Attention (MQA), Grouped-Query Attention (GQA) và DeepSeek MLA.
* **MHA (Multi-Head Attention - GPT-2, Llama 1):** Mỗi Head có 1 cặp Query, Key, Value riêng biệt ($n_q = n_k = n_v = 32$). KV Cache phình to nhất.
* **MQA (Multi-Query Attention - Falcon):** Tất cả các Query Heads đều chia sẻ chung **duy nhất 1 Key Head và 1 Value Head** ($n_q = 32, n_k = n_v = 1$). Tiết kiệm bộ nhớ KV Cache tối đa (32 lần), nhưng làm giảm nhẹ năng lực biểu diễn của model.
* **GQA (Grouped-Query Attention - Llama 3, Qwen 2.5):** Điểm cân bằng hoàn hảo. Gom các Query heads thành $G$ nhóm, mỗi nhóm chia sẻ chung 1 Key và 1 Value head ($n_q = 32, n_{kv} = 8 \implies$ mỗi nhóm 4 Query heads). Giữ nguyên chất lượng của MHA nhưng giảm dung lượng KV Cache 4–8 lần.
* **MLA (Multi-head Latent Attention - DeepSeek-V2/V3):** Bước đột phá mới nhất. Nén toàn bộ Key và Value thành một vector tiềm ẩn duy nhất $c_{KV}$ có số chiều thấp ($d_c = 512 \ll d_{\text{model}}$), kết hợp một vector RoPE decoupled $k_R \in \mathbb{R}^{64}$. Khi decode, mô hình chỉ lưu $c_{KV}$ và $k_R$ trong cache, giúp **cắt giảm tới 93% dung lượng KV Cache** (thậm chí nhỏ hơn MQA) mà vẫn bảo toàn 100% năng lực biểu diễn của MHA.
  * **Kỹ thuật Matrix Absorption (Hấp thụ ma trận lúc Decode):** Thay vì giải nén $c_{KV}$ ngược về $K, V$ kích thước lớn (gây lãng phí FLOPs), MLA hấp thụ ma trận up-projection $W^{UK}$ vào Query ($Q' = Q W^{UK}$) và ma trận $W^V$ vào Output Projection ($W^{O'} = W^V W^O$). Phép tính attention được thực hiện trực tiếp trên vector nén 512 chiều với zero latency giải nén!

### Câu 30: FlashAttention (v1, v2, v3) tăng tốc tính toán và tiết kiệm bộ nhớ dựa trên nguyên lý phần cứng nào?
**Bản chất:** FlashAttention là thuật toán **IO-Aware (Tối ưu hóa I/O bộ nhớ GPU)**.
* **Vấn đề của Attention chuẩn:** Tính $QK^T \to$ Ghi ma trận $N \times N$ ra bộ nhớ HBM (chậm) $\to$ Đọc lại HBM để tính Softmax $\to$ Ghi lại ra HBM $\to$ Nhân với $V$. Tốc độ bị nghẽn ở việc đọc/ghi liên tục ra HBM (Memory-bound).
* **Giải pháp cốt lõi của FlashAttention:**
  1. **Tiling (Chia khối):** Chia ma trận $Q, K, V$ thành các khối nhỏ nạp vừa vào bộ nhớ siêu nhanh **SRAM** (băng thông ~19 TB/s) nằm ngay trong chip GPU.
  2. **Online Softmax (Hệ phương trình đệ quy Milakov & Dao):** Cho phép tính Softmax tích lũy từng khối mà không cần toàn bộ hàng điểm số. Khi nạp block mới có max cục bộ $m_2$ và tổng lũy thừa $\ell_2$:
     $$m_{\text{new}} = \max(m_1, m_2), \quad \ell_{\text{new}} = e^{m_1 - m_{\text{new}}} \ell_1 + e^{m_2 - m_{\text{new}}} \ell_2$$
     $$O_{\text{new}} = \text{diag}\left(e^{m_1 - m_{\text{new}}}\right) O_1 + e^{m_2 - m_{\text{new}}} P_2 V_2$$
     Sau khi duyệt hết các block, chuẩn hóa: $O = \text{diag}(\ell^{-1}) O_{\text{accumulated}}$.
  3. **Kernel Fusion:** Gộp toàn bộ cụm tính toán $QK^T \to \text{Softmax} \to V$ thành 1 CUDA kernel duy nhất $\implies$ Giảm độ phức tạp bộ nhớ từ $O(N^2)$ xuống $O(N)$, tăng tốc từ 2x đến 4x.
* **Sự tiến hóa qua các thế hệ:**
  * **FA-1:** Duyệt ngoài theo khối $K, V$, duyệt trong theo $Q$. Phải ghi thống kê softmax ($L, M$) ra HBM.
  * **FA-2:** Đảo ngược vòng lặp (ngoài duyệt $Q$, trong duyệt $K, V$), song song hóa theo chiều seq_len, đạt ~70% đỉnh phần cứng A100.
  * **FA-3 (Kiến trúc Hopper H100):** Tận dụng phần cứng mới với cơ chế bất đồng bộ qua **TMA (Tensor Memory Accelerator)**, hỗ trợ định dạng FP8 block quantization, và kỹ thuật **Warp-Specialization** (tách riêng warp chuyên nạp dữ liệu và warp chuyên tính toán Tensor Core).

### Câu 31: Tại sao trong Multi-Head Attention, ta lại chiếu $d_{\text{model}}$ thành $h$ heads với kích thước $d_k = d_{\text{model}} / h$?
Việc chia thành nhiều head cho phép mô hình đồng thời chú ý đến thông tin ở các không gian biểu diễn khác nhau tại các vị trí khác nhau (ví dụ: Head 1 bắt quan hệ chủ ngữ - vị ngữ; Head 2 bắt quan hệ bổ nghĩa tính từ; Head 3 theo dõi đại từ thay thế). Giữ nguyên chi phí tính toán tương đương với 1 head duy nhất kích thước $d_{\text{model}}$.

### Câu 32: Cơ chế KV Cache trong quá trình Inference hoạt động như thế nào? Nêu công thức tính số Bytes VRAM tiêu thụ.
* **Prefill Phase:** Xử lý toàn bộ prompt $N$ tokens một lúc $\to$ Tính và lưu ma trận Key và Value của $N$ tokens này vào bộ nhớ RAM/VRAM.
* **Decode Phase (Sinh từng token mới):**
  * Tại bước $t+1$, chỉ có 1 token mới được đưa vào $\implies$ Chỉ tính vector $q_{t+1}, k_{t+1}, v_{t+1}$ của riêng token đó.
  * Ghép $k_{t+1}, v_{t+1}$ vào cuối KV Cache đã lưu từ các bước trước: $K_{\text{new}} = [K_{\text{cache}}, k_{t+1}]$.
  * Vector $q_{t+1}$ chỉ cần nhân với $K_{\text{new}}^T$ để sinh ra token tiếp theo.
* **Công thức định lượng dung lượng KV Cache (Bytes):**
  $$\text{Memory}_{\text{KV}} = 2 \times B \times L \times n_{\text{kv\_heads}} \times d_{\text{head}} \times S \times P$$
  Trong đó:
  * $2$: Cho cả Key và Value.
  * $B$: Batch size; $L$: Số layers; $n_{\text{kv\_heads}}$: Số KV heads ($= n_{\text{heads}} / G$ với GQA).
  * $d_{\text{head}}$: Kích thước mỗi head; $S$: Độ dài context sequence; $P$: Số bytes của precision (2 bytes cho FP16/BF16, 1 byte cho INT8/FP8).
  * *Ví dụ:* Llama-3-70B ($L=80, n_{\text{kv}}=8, d_{\text{head}}=128$), context 8.192 tokens ở FP16:
    $$\text{Memory} = 2 \times 1 \times 80 \times 8 \times 128 \times 8192 \times 2\text{ bytes} \approx \mathbf{2.68\text{ GB / request}}$$
    *(Nếu dùng MHA truyền thống với 64 heads, con số này sẽ là $21.4\text{ GB / request}$ — gấp 8 lần!)*.

### Câu 33: Phân tích kết quả thực nghiệm đo đạc KV Cache trong project Mini-GPT (CPU vs GPU).
*(Dữ liệu thật từ `mini-gpt/LESSONS.md`)*
* **Trên GPU (RTX 5060):** Tốc độ sinh token tăng từ 262 tok/s lên 299 tok/s (**+14%**). Tránh được hàng nghìn kernel launch tính lại ma trận.
* **Trên CPU:** Tốc độ 570 tok/s vs 575 tok/s (**+1%** — không đáng kể do overhead quản lý cache bù trừ với lượng tính toán tiết kiệm được).
* **Phát hiện ngược đời:** Trên model siêu nhỏ (4 layers, head_dim 32), **CPU chạy nhanh gấp đôi GPU (570 vs 262 tok/s)** vì thời gian launch kernel CUDA lấn át hoàn toàn thời gian tính toán thực tế! GPU chỉ thắng khi kích thước ma trận đủ đậm.

### Câu 34: Sliding Window Attention (Mistral) gặp cạm bẫy gì khi ngữ cảnh vượt quá độ dài cửa sổ? Hiện tượng "Attention Sinks" và kỹ thuật StreamingLLM giải quyết triệt để ra sao?
* **Cạm bẫy sụp đổ Perplexity (PPL Explosion):** Nếu chỉ dùng Sliding Window đơn thuần ($W = 4096$) và xóa bỏ các token cũ khi $N > W$, **Perplexity của mô hình sẽ bùng nổ lên $\infty$ (mô hình nói nhảm hoàn toàn)** ngay khi token thứ 0 bị đẩy ra khỏi KV Cache!
* **Bản chất "Attention Sinks" (Xiao et al., 2023):** Do cơ chế Softmax bắt buộc tổng xác suất bằng $1$, các token đầu tiên (thường là token 0 đến 3, như `<s>` hoặc từ mở đầu) luôn bị ép nhận một lượng trọng số chú ý khổng lồ từ mọi layer, đóng vai trò như một "bể tiêu thoát xác suất" (Sink) ngay cả khi chúng không mang ngữ nghĩa quan trọng. Khi xóa chúng đi, phân phối Softmax bị biến dạng cực đoan.
* **Giải pháp StreamingLLM:** Kết hợp **4 Attention Sink Tokens đầu tiên cố định** + **Cửa sổ trượt các token gần nhất ($W$ tokens)**:
  $$\text{KV}_{\text{streaming}} = [\text{Sink Tokens (0..3)}, \text{Recent Window }(t-W..t)]$$
  Giúp duy trì Perplexity phẳng ổn định tuyệt đối và cho phép mô hình sinh văn bản dài vô tận với dung lượng VRAM cố định $O(W)$.

### Câu 35: Cross-Attention khác gì Self-Attention? Nơi nào sử dụng Cross-Attention?
* **Self-Attention:** $Q, K, V$ đều được tạo ra từ cùng một chuỗi đầu vào.
* **Cross-Attention:** Query ($Q$) lấy từ chuỗi hiện tại (ví dụ: Decoder text), còn Key ($K$) và Value ($V$) được lấy từ một chuỗi nguồn khác (ví dụ: Encoder text trong dịch thuật, hoặc Vision Encoder features trong VLM).

### Câu 36: Tại sao Softmax trong Attention có thể gây ra hiện tượng Underflow/Overflow số học và cách xử lý?
Khi số trong $z_i$ quá lớn, $\exp(z_i)$ tràn số (Overflow $\to \infty$). Khi số quá âm, $\exp(z_i)$ tiệm cận 0 (Underflow).
**Giải pháp Safe Softmax:** Trừ đi giá trị lớn nhất trong hàng trước khi tính hàm mũ:
$$\text{Softmax}(z_i) = \frac{\exp(z_i - z_{\max})}{\sum_j \exp(z_j - z_{\max})}$$
Công thức này giữ nguyên xác suất nhưng đảm bảo số mũ lớn nhất luôn là $\exp(0) = 1$, chống tràn số 100%.

### Câu 37: Multi-Head Projection: Tại sao sau khi ghép các Head lại phải đi qua một ma trận $W_O$ cuối cùng?
$$\text{MultiHead}(Q,K,V) = \text{Concat}(\text{head}_1, \dots, \text{head}_h) W_O$$
Việc ghép (concat) các head chỉ đơn thuần là xếp cạnh nhau trong không gian. Ma trận $W_O$ đóng vai trò hòa trộn (mix/project) thông tin từ tất cả các head độc lập lại thành một biểu diễn thống nhất trước khi truyền sang tầng MLP tiếp theo.

### Câu 38: Các kiến trúc không dùng Softmax Attention (Linear Attention, RWKV, Mamba) giải quyết bài toán $O(N^2)$ như thế nào? Phân biệt giữa Linear Attention và State Space Model (SSM).
* **Linear Attention (Katharopoulos et al., RWKV, RetNet):** Dùng tính chất kết hợp của phép nhân ma trận thông qua hàm kernel $\phi(\cdot)$:
  Thay vì $(Q K^T) V$ ($O(N^2)$), nó tính $Q (K^T V)$ với trạng thái nhớ tích lũy $S = \sum k_i v_i^T \in \mathbb{R}^{d \times d}$. Độ phức tạp giảm xuống tuyến tính $O(N)$.
* **Selective State Space Models (Mamba - Gu & Dao 2023):** Không dùng cơ chế Attention mà dựa trên hệ phương trình vi phân trạng thái liên tục $h'(t) = A h(t) + B x(t), y(t) = C h(t)$, được rời rạc hóa với bước nhảy $\Delta$ phụ thuộc trực tiếp vào token đầu vào (Selection Mechanism). Mamba sử dụng thuật toán **Parallel Associative Scan** trên GPU SRAM để vừa train song song vừa inference với độ phức tạp bộ nhớ và thời gian $O(1)$ cho mỗi token mới.

### Câu 39: Bidirectional Attention vs Causal Attention: Mô hình nào dùng cái nào?
* **Bidirectional Attention (BERT, Embedding Models):** Mọi token đều nhìn thấy cả trước và sau $\implies$ Dùng để hiểu sâu ngữ nghĩa toàn câu, trích xuất embedding, phân loại văn bản.
* **Causal Attention (GPT, Llama, Qwen):** Chỉ nhìn về quá khứ $\implies$ Bắt buộc dùng cho mô hình sinh văn bản (Generative LLMs).

### Câu 40: Attention Dropout được áp dụng ở đâu trong Attention Block?
Áp dụng ngay sau hàm Softmax: $\text{Dropout}(\text{Softmax}(QK^T / \sqrt{d_k}))$. Nó ngẫu nhiên triệt tiêu một số mối liên kết chú ý giữa các từ trong quá trình train, ép mô hình không phụ thuộc quá mức vào một vài từ cố định, chống Overfitting.

---

## Phần 4: Kiến trúc Transformer Decoder-only, Norms & Activations (Câu 41 – 55)

### Câu 41: Trình bày luồng dữ liệu hoàn chỉnh của một khối Transformer Block kiểu Pre-LayerNorm (Pre-LN).
$$\begin{aligned}
x_1 &= x + \text{Attention}(\text{LayerNorm}_1(x)) \\
x_2 &= x_1 + \text{MLP}(\text{LayerNorm}_2(x_1))
\end{aligned}$$
Dữ liệu đi qua LayerNorm **trước khi** vào Attention hoặc MLP, sau đó cộng thẳng với nhánh Residual gốc.

### Câu 42: Tại sao kiến trúc Pre-LN thay thế hoàn toàn Post-LN trong tất cả các LLM hiện đại?
* **Post-LN (Transformer gốc 2017):** $x_{l+1} = \text{LayerNorm}(x_l + \text{SubLayer}(x_l))$. Chuẩn hóa nằm trên nhánh chính làm suy giảm độ lớn của gradient khi truyền ngược về các tầng đầu (Gradient Vanishing). Bắt buộc phải có Warmup Learning Rate cực kỳ cẩn thận nếu không model sẽ crash ngay ở step đầu.
* **Pre-LN:** Nhánh Residual $x$ được giữ nguyên vẹn như một "đường cao tốc" (Residual Highway) truyền gradient không bị cản trở từ tầng cuối về tầng đầu. Giúp quá trình huấn luyện cực kỳ ổn định, hội tụ nhanh hơn và không sợ nổ gradient ở model sâu.

### Câu 43: RMSNorm (Root Mean Square Normalization) khác gì LayerNorm truyền thống? Tiết kiệm được gì?
* **LayerNorm truyền thống:**
  $$y = \frac{x - \mu}{\sqrt{\sigma^2 + \epsilon}} \odot \gamma + \beta$$
  Phải tính cả kỳ vọng $\mu$ (trung bình) và phương sai $\sigma^2$, kèm 2 tham số học $\gamma$ (scale) và $\beta$ (shift).
* **RMSNorm (Llama, Qwen):**
  $$y = \frac{x}{\text{RMS}(x)} \odot \gamma, \quad \text{với } \text{RMS}(x) = \sqrt{\frac{1}{d} \sum_{i=1}^d x_i^2 + \epsilon}$$
  Bỏ qua việc tính kỳ vọng $\mu$ và bỏ tham số shift $\beta$. Giúp giảm 10% đến 50% thời gian tính toán chuẩn hóa trên GPU mà không làm suy giảm độ chính xác của mô hình.

### Câu 44: Hàm kích hoạt SwiGLU là gì? Tại sao các LLM hàng đầu (Llama, PaLM, Mistral) đều bỏ GELU để dùng SwiGLU?
**Công thức:**
$$\text{SwiGLU}(x) = \text{Swish}_\beta(x W_1) \odot (x W_2)$$
Trong đó $\text{Swish}(z) = z \cdot \sigma(\beta z)$ và $\odot$ là tích Hadamard (phần tử với phần tử).
Tầng MLP với SwiGLU sử dụng 3 ma trận trọng số: Gate projection ($W_1$), Up projection ($W_2$), và Down projection ($W_3$):
$$\text{MLP}_{\text{SwiGLU}}(x) = (\text{Swish}(x W_{\text{gate}}) \odot (x W_{\text{up}})) W_{\text{down}}$$
Cơ chế cổng (Gating mechanism) cho phép mô hình kiểm soát linh hoạt lượng thông tin nào được phép truyền qua, giúp tăng vượt bậc năng lực biểu diễn tri thức so với hàm GELU/ReLU đơn thuần.

### Câu 45: Tại sao kích thước ẩn của MLP thường là $4 \times d_{\text{model}}$, nhưng khi dùng SwiGLU lại chỉnh thành $\frac{8}{3} \times d_{\text{model}}$?
Tầng MLP truyền thống có 2 ma trận ($d \to 4d$ và $4d \to d$), tổng tham số là $8 d^2$.
Tầng SwiGLU có 3 ma trận. Để giữ cho tổng số lượng tham số và phép tính FLOPs không đổi so với MLP truyền thống:
$$3 \times (d \times d_{\text{ffn}}) = 8 d^2 \implies d_{\text{ffn}} \approx \frac{8}{3} d_{\text{model}} \approx 2.67 d_{\text{model}}$$

### Câu 46: Khái niệm "Residual Stream" (Luồng phần dư) trong Transformer được hiểu như thế nào dưới góc độ Mechanistic Interpretability?
Dưới góc độ phân tích nội tại, nhánh Residual chính là một **"Bảng thông tin chung" (Shared Communication Bus)**. Mỗi khối Attention hoặc MLP đóng vai trò là một "đọc giả" và "người ghi chú": Nó đọc trạng thái hiện tại từ luồng residual, tính toán thông tin bổ sung, rồi *cộng thêm* thông tin mới vào luồng mà không xóa đi thông tin cũ.

### Câu 47: Khác biệt cốt lõi giữa Decoder-only (GPT) và Encoder-Decoder (T5, BART) là gì? Tại sao xu hướng hiện nay chỉ tập trung vào Decoder-only?
1. **Kiến trúc:** Encoder-Decoder có 2 thành phần riêng biệt nối bằng Cross-Attention; Decoder-only chỉ có một chồng Causal Transformer blocks duy nhất.
2. **Lý do Decoder-only thống trị:**
   * Tối ưu hóa phần cứng và inference: Cùng một kiến trúc duy nhất phục vụ được cả bài toán hiểu (In-context learning) lẫn sinh văn bản.
   * Dễ scale và train trên dữ liệu web không nhãn khổng lồ.
   * Tận dụng tối đa KV Cache đồng nhất trong quá trình decode.

### Câu 48: Layer Scaling (LayerScale) trong Transformer siêu sâu giải quyết vấn đề gì?
Khi số tầng vượt quá 80–100 layers, giá trị trên nhánh residual tích lũy quá lớn làm chèn ép các tầng sau. LayerScale nhân đầu ra của mỗi Sub-Layer với một vector trọng số học được có giá trị khởi tạo rất nhỏ (ví dụ $10^{-4}$ hoặc $10^{-5}$) trước khi cộng vào residual, giúp ổn định quá trình khởi tạo mô hình cực sâu.

### Câu 49: QK-Norm (chuẩn hóa Query và Key trước khi nhân Attention) ngăn chặn hiện tượng gì?
Hiện tượng mất ổn định khi train ở quy mô lớn (Training Instability). Nếu các giá trị logits trong $QK^T$ tăng đột biến ở các bước train sau, Softmax sẽ bị bão hòa cục bộ. QK-Norm áp dụng RMSNorm trực tiếp lên vector $Q$ và $K$ trước khi tính tích vô hướng, triệt tiêu hoàn toàn nguy cơ nổ loss khi train các model hàng chục tỷ tham số.

### Câu 50: Độ sâu (Depth - số layers) vs Độ rộng (Width - hidden dim): Tăng cái nào mang lại hiệu năng cao hơn cho LLM?
Nghiên cứu cho thấy mô hình **sâu hơn thường thông minh hơn mô hình rộng** ở cùng số lượng tham số (mô hình sâu học được các cấu trúc trừu tượng phân cấp tốt hơn). Tuy nhiên, mô hình quá sâu sẽ tăng độ trễ tuần tự khi decode. Tỉ lệ thiết kế thực tế thường giữ cân bằng theo tỷ lệ của Llama (ví dụ 8B có 32 layers, hidden 4096).

### Câu 51: Tại sao tầng LayerNorm cuối cùng (Final LayerNorm) trước khi vào LM_Head lại quan trọng?
Nhánh Residual tích lũy tổng giá trị qua $N$ layers, khiến phương sai của vector ẩn ở tầng cuối cùng có thể rất lớn. Final LayerNorm chuẩn hóa vector này về phân phối ổn định trước khi nhân với ma trận LM_Head, giúp phân phối xác suất logits đầu ra không bị lệch hoặc quá nhọn.

### Câu 52: Phân tích hiện tượng "Loss bão hòa ở bước đầu tiên" trong code `mini-gpt`: Giá trị Loss khởi tạo lý thuyết phải bằng bao nhiêu?
Với bài toán phân loại đa lớp có $V$ từ vựng, ở bước khởi tạo ngẫu nhiên ($step=0$), mô hình gán xác suất đều cho tất cả các token: $P = \frac{1}{V}$.
Loss Cross-Entropy lý thuyết lúc này phải bằng:
$$\mathcal{L}_{\text{init}} = -\ln\left(\frac{1}{V}\right) = \ln(V)$$
* Trong dự án Mini-GPT (Shakespeare char-level có $V = 65$): $\mathcal{L}_{\text{init}} = \ln(65) \approx \mathbf{4.17}$.
* Thực nghiệm đo được trong `mini-gpt/train.py`: Val loss ban đầu là **4.239** (khớp hoàn toàn với lý thuyết toán học!). Nếu khởi tạo ra loss 10 hay 0.1 chứng tỏ code khởi tạo trọng số hoặc loss function có bug.

### Câu 53: Tại sao Dropout thường bị TẮT (Dropout = 0) khi pre-train các LLM quy mô lớn hiện đại?
1. **Dữ liệu vô tận:** Pre-train LLM sử dụng hàng nghìn tỷ tokens (hầu như không lặp lại), mô hình không sợ Overfitting trên dữ liệu train.
2. **Dung lượng mô hình bị lãng phí:** Dropout làm giảm năng lực ghi nhớ tri thức thực tế (factual knowledge) của mô hình và làm chậm tốc độ hội tụ.

### Câu 54: Kiến trúc Sparse Mixture of Experts (MoE) thay thế khối MLP truyền thống như thế nào? Phân tích Top-k Gating, Routing Collapse và cơ chế Aux-loss-free Load Balancing trong DeepSeek-V3.
* **Nguyên lý cấu trúc:** Thay vì dùng 1 khối MLP dày đặc cho mọi token, tầng MoE trang bị $E$ chuyên gia độc lập (Experts - mỗi chuyên gia là một khối SwiGLU MLP riêng) và một mạng định tuyến (Router):
  $$y = \sum_{i \in \text{TopK}} g_i(x) \cdot \text{Expert}_i(x)$$
  Mỗi token chỉ kích hoạt $k$ chuyên gia ($k \ll E$, ví dụ Mixtral $8 \times 7B$ kích hoạt $k=2$; DeepSeek-V3 có 256 chuyên gia, kích hoạt $k=8$). Giúp mô hình sở hữu dung lượng tri thức khổng lồ (671B params) nhưng chi phí tính toán FLOPs chỉ tương đương mô hình nhỏ (37B active params).
* **Vấn đề Routing Collapse & Cân bằng tải:** Mạng Router có xu hướng bị hội tụ cục bộ, dồn toàn bộ tokens vào một vài chuyên gia "ngôi sao", khiến các chuyên gia còn lại bị bỏ hoang (không nhận được gradient để học) và gây nghẽn phần cứng (Load Imbalance làm chậm toàn cụm GPU).
* **Cơ chế cân bằng truyền thống (Auxiliary Loss):** Các mô hình như Switch Transformer, Mixtral cộng thêm hàm phạt $\mathcal{L}_{\text{aux}} = \alpha \sum f_i P_i$ vào loss chính. Nhược điểm: Phạt cứng làm phân tán mục tiêu học tập, giảm nhẹ độ chính xác dự đoán từ tiếp theo.
* **Đột phá Aux-loss-free trong DeepSeek-V3:** Loại bỏ hoàn toàn auxiliary loss khỏi hàm mục tiêu. Thay vào đó, mạng Router cộng thêm một vector độ lệch cân bằng động $b_i$ vào điểm số định tuyến:
  $$s_i = x \cdot W_{\text{gate}} + b_i$$
  Hệ số $b_i$ được tự động tăng giảm theo thời gian thực dựa trên độ tải của hàng đợi chuyên gia (nếu chuyên gia quá tải thì giảm $b_i$, nếu rảnh thì tăng $b_i$). Đạt được sự cân bằng tải hoàn hảo mà không làm méo mó gradient lan truyền ngược!

### Câu 55: Mô hình Transformer có thực sự hiểu ngữ pháp không hay chỉ là "vẹt thông kê"?
Các nghiên cứu Mechanistic Interpretability chứng minh trong Transformer hình thành các **Induction Heads** (đầu quy nạp) thực sự. Chúng học được thuật toán sao chép mẫu trừu tượng $[A][B] \dots [A] \to [B]$ và các mạch nơ-ron theo dõi thực thể, cấu trúc phụ thuộc ngữ pháp, chứng minh mô hình học được các biểu diễn thuật toán nội tại chứ không chỉ khớp thống kê bề mặt.

---

## Phần 5: Training Dynamics, Loss, Optimizer & Scaling Laws (Câu 56 – 70)

### Câu 56: Viết công thức hàm mất mát Cross-Entropy Loss trong huấn luyện LLM. Tại sao nó tương đương với việc tối đa hóa Log-Likelihood?
$$\mathcal{L} = -\frac{1}{N} \sum_{i=1}^N \log P(x_i \mid x_{<i})$$
Trong đó $P(x_i \mid x_{<i}) = \frac{\exp(z_{x_i})}{\sum_j \exp(z_j)}$.
Việc cực tiểu hóa Negative Log-Likelihood (NLL) hoàn toàn tương đương về mặt toán học với việc tối đa hóa hàm hợp lý Log-Likelihood $\sum \log P$ của tập dữ liệu huấn luyện.

### Câu 57: Perplexity (PPL) là gì? Mối liên hệ toán học giữa Perplexity và Cross-Entropy Loss?
$$\text{Perplexity} = \exp(\mathcal{L})$$
* **Ý nghĩa trực quan:** Perplexity đại diện cho **số lượng lựa chọn trung bình mà mô hình phân vân** tại mỗi bước đoán từ.
* *Ví dụ:* Nếu Loss = 1.61 (như model Mini-GPT sau 5000 steps), $\text{PPL} = \exp(1.61) \approx 5.0$. Nghĩa là trung bình mô hình chỉ còn phân vân giữa ~5 ký tự khả dĩ nhất, thay vì 65 ký tự như lúc chưa train.

### Câu 58: Tại sao Optimizer AdamW được chọn làm chuẩn mực thay vì SGD hay Adam truyền thống? Cạm bẫy tách nhóm tham số 1D (No-Decay) trong PyTorch là gì?
* **SGD (Stochastic Gradient Descent):** Hội tụ rất chậm trên các bề mặt loss gồ ghề của mạng sâu.
* **Adam truyền thống:** Ghép L2 Regularization sai cách khi kết hợp với moment động lượng.
* **AdamW (Decoupled Weight Decay - Loshchilov & Hutter):** Tách biệt hoàn toàn phép phạt trọng số (Weight Decay) ra khỏi bước tính gradient động lượng:
  $$\theta_{t+1} = \theta_t - \eta \cdot \lambda \theta_t - \eta \frac{m_t}{\sqrt{v_t} + \epsilon}$$
  Giúp kiểm soát độ lớn trọng số chuẩn xác, ngăn chặn hiện tượng bùng nổ trọng số và tăng khả năng tổng quát hóa vượt trội.
* **Cạm bẫy thực chiến PyTorch (No-Decay trên tham số 1D):**
  TUYỆT ĐỐI KHÔNG áp dụng weight decay cho các tensor 1 chiều (Biases, RMSNorm/LayerNorm gain $\gamma$). Việc phạt $\lambda$ lên $\gamma$ sẽ bóp nghẹt hệ số co giãn về 0, làm sụp đổ phương sai lan truyền. Trong mã nguồn chuẩn (`train.py`), ta bắt buộc phải tách 2 nhóm:
  ```python
  decay_params = [p for p in model.parameters() if p.requires_grad and p.dim() >= 2]
  nodecay_params = [p for p in model.parameters() if p.requires_grad and p.dim() < 2]
  optim_groups = [
      {"params": decay_params, "weight_decay": 0.1},
      {"params": nodecay_params, "weight_decay": 0.0},
  ]
  optimizer = torch.optim.AdamW(optim_groups, lr=lr, betas=(0.9, 0.95))
  ```

### Câu 59: Chu trình Learning Rate: Tại sao bắt buộc phải có Linear Warmup kết hợp Cosine Decay?
1. **Warmup (Khởi động tuyến tính):** Ở những step đầu, ma trận trọng số và các vector động lượng của AdamW chưa ổn định. Đặt LR lớn ngay lập tức sẽ làm hỏng các trọng số khởi tạo. Warmup tăng dần LR từ 0 lên $\text{LR}_{\max}$ giúp hệ thống ổn định phương sai.
2. **Cosine Decay (Suy giảm Cosine):** Sau khi đạt đỉnh, giảm dần LR theo đường cong hàm cos về $0.1 \times \text{LR}_{\max}$. Giúp mô hình khám phá nhanh ở giai đoạn đầu và từ từ "hạ cánh" lắng đọng vào đáy lòng chảo tối ưu toàn cục.

### Câu 60: Gradient Clipping (Cắt tỉa đạo hàm) bảo vệ quá trình huấn luyện LLM như thế nào?
Trong quá trình train, đôi khi gặp phải một mẫu dữ liệu dị biệt hoặc batch lỗi khiến đạo hàm tăng vọt. Nếu không kiểm soát, bước nhảy trọng số khổng lồ này sẽ làm nổ trọng số (NaN Loss).
Gradient Clipping chuẩn hóa vector đạo hàm theo chuẩn $L_2$:
$$\text{if } \|g\| > c \implies g \leftarrow g \times \frac{c}{\|g\|}$$
Giữ hướng của gradient nhưng giới hạn độ dài tối đa không vượt quá ngưỡng $c$ (thường chọn $c = 1.0$).

### Câu 61: Chinchilla Scaling Laws (Hoffmann et al., 2022) nói lên điều gì về sự cân bằng giữa Model Size và Training Tokens?
Nghiên cứu chỉ ra rằng phần lớn các LLM cũ (như GPT-3 175B) bị **thiếu dữ liệu (undertrained)** nghiêm trọng so với kích thước mô hình.
* **Tỷ lệ tối ưu tính toán (Compute-Optimal):** Số lượng tham số ($N$) và số lượng training tokens ($D$) nên tăng với tỷ lệ ngang nhau:
  $$D \approx 20 \times N$$
  Một model 7 tỷ tham số cần được huấn luyện trên tối thiểu **140 tỷ tokens**. Xu hướng hiện nay (Llama 3, Qwen) thậm chí còn đẩy mạnh "overtraining" (8B train trên 15 nghìn tỷ tokens) để mô hình nhỏ đạt trí thông minh cực đại phục vụ inference rẻ tiền.

### Câu 62: Định luật Scaling Law của Kaplan: Mối quan hệ giữa Loss và Năng lực tính toán ($C$), Dữ liệu ($D$), Tham số ($N$)?
$$\mathcal{L}(N, D, C) \propto \left(\frac{N_c}{N}\right)^{\alpha_N} \approx \left(\frac{D_c}{D}\right)^{\alpha_D} \approx \left(\frac{C_c}{C}\right)^{\alpha_C}$$
Loss của mô hình giảm theo quy luật hàm mũ (Power Law) mượt mà khi tăng kích thước mô hình, dữ liệu hoặc chi phí tính toán. Điều này cho phép các kỹ sư dự đoán chính xác loss của model 70B chỉ bằng cách quan sát quy luật train của các model 100M, 1B, 3B.

### Câu 63: Mixed Precision Training: So sánh FP16, BF16 và FP8.
* **FP16 (16-bit Float):** 1 bit dấu, 5 bits số mũ (exponent), 10 bits phần định trị (mantissa). Dễ bị tràn số (Overflow/Underflow), bắt buộc phải có cơ chế Loss Scaling động.
* **BF16 (Bfloat16):** 1 bit dấu, 8 bits số mũ (ngang ngửa FP32), 7 bits định trị. Dải động cực rộng, **hoàn toàn không lo tràn số**, không cần Loss Scaling. Chuẩn mực vàng cho huấn luyện LLM hiện đại trên GPU Ampere trở lên (A100, H100, RTX 40/50 series).
* **FP8:** Chuẩn mới trên kiến trúc Hopper/Blackwell, giúp tăng gấp đôi thông lượng tính toán ma trận.

### Câu 64: Hiện tượng "Loss Spikes" (Bùng nổ loss đột ngột giữa chừng) trong quá trình huấn luyện: Nguyên nhân và cách khắc phục?
* **Nguyên nhân:** Gặp dữ liệu rác/bất thường, tràn số gradient trong Attention, hoặc mất ổn định ở tầng Softmax.
* **Cách khắc phục:**
  1. Hồi phục từ checkpoint gần nhất trước khi bùng nổ, bỏ qua khối dữ liệu gây lỗi.
  2. Bật QK-Norm hoặc z-loss regularization: $\mathcal{L}_{\text{z}} = 10^{-4} \log^2(\sum \exp(z_i))$.
  3. Giảm nhẹ Learning Rate hoặc tăng warmup.

### Câu 65: SFT (Supervised Fine-Tuning) khác gì Pre-training về mặt hàm Loss và Data Masking?
Cả hai đều dùng hàm Cross-Entropy Loss. Tuy nhiên:
* **Pre-training:** Tính loss trên **toàn bộ các token** của văn bản.
* **SFT (Instruction Tuning):** Dùng kỹ thuật **Prompt Masking / Loss Masking**. Chỉ tính loss trên các token của phần câu trả lời (`assistant`), gán nhãn `ignore_index = -100` cho toàn bộ các token của câu hỏi (`system` và `user`). Mô hình không bị phạt khi học vẹt lại câu hỏi của người dùng.

### Câu 66: RLHF (PPO) vs DPO (Direct Preference Optimization): Tại sao DPO dần thay thế PPO?
* **RLHF qua PPO:** Phức tạp và cồng kềnh. Cần duy trì đồng thời 4 mô hình trong VRAM: Policy model, Reference model, Reward model, và Value model. Huấn luyện bất ổn định do tính chất của thuật toán Reinforcement Learning.
* **DPO:** Chứng minh toán học rằng bài toán tối ưu hóa theo sở thích có thể giải quyết trực tiếp thông qua hàm mất mát phân loại nhị phân trên cặp câu trả lời được chọn ($y_w$) và bị từ chối ($y_l$):
  $$\mathcal{L}_{\text{DPO}} = -\log \sigma \left( \beta \log \frac{\pi_\theta(y_w \mid x)}{\pi_{\text{ref}}(y_w \mid x)} - \beta \log \frac{\pi_\theta(y_l \mid x)}{\pi_{\text{ref}}(y_l \mid x)} \right)$$
  Bỏ hoàn toàn Reward model và vòng lặp RL, train ổn định như SFT thông thường.

### Câu 67: FlashAttention backward pass: Tại sao không lưu ma trận Attention $N \times N$ trong forward mà lại tính toán lại (Recomputation) ở backward?
Bộ nhớ HBM của GPU rất chậm, trong khi năng lực tính toán của lõi Tensor lại cực nhanh. Việc lưu ma trận $N \times N$ tốn hàng chục GB bộ nhớ. FlashAttention chấp nhận **tính lại ma trận attention một lần nữa trong pha backward** bằng các khối SRAM nhỏ. Tốc độ thực tế nhanh hơn nhiều vì tránh được việc đọc ghi dữ liệu khổng lồ qua HBM.

### Câu 68: Batch Size lớn vs Batch Size nhỏ trong huấn luyện LLM: Đánh đổi là gì?
* **Batch Size lớn:** Tận dụng tối đa song song hóa GPU, gradient ổn định, thông lượng cao. Tuy nhiên vượt quá "Critical Batch Size" sẽ làm giảm hiệu quả học tập trên mỗi token và dễ rơi vào cực tiểu phẳng kém tổng quát.
* **Batch Size nhỏ:** Cập nhật trọng số thường xuyên hơn, nhưng thời gian train lâu và tính toán phân tán kém hiệu quả.

### Câu 69: Catastrophic Forgetting (Quên thảm khốc) là gì và làm sao để giảm thiểu trong quá trình Fine-tuning?
Khi fine-tune model trên một tác vụ hẹp (ví dụ viết code), mô hình bị ghi đè trọng số và quên mất các khả năng tổng quát đã học ở pre-train (như dịch thuật, đàm thoại, kiến thức phổ thông).
**Cách khắc phục:**
1. Áp dụng LoRA/QLoRA (đóng băng trọng số gốc).
2. Trộn một tỷ lệ nhỏ dữ liệu pre-train đa dạng (General Replay Data ~5–10%) vào tập dữ liệu fine-tune.

### Câu 70: Bài học rút ra từ biểu đồ Loss giảm trong project Mini-GPT: Loss thấp có đồng nghĩa với việc model "biết nói" thông minh không?
*(Ghi nhận từ `mini-gpt/LESSONS.md`)*
* **20 steps (Loss 4.24 $\to$ 3.25):** Sample ra `To the the the t the the...` $\to$ Mô hình mới chỉ học được phân phối tần suất xuất hiện của các ký tự phổ biến nhất.
* **5.000 steps (Loss 1.61):** Sample ra cấu trúc lời thoại Shakespeare (`ROMEO:`, `HENRY BOLINGBROKE:`), ngắt dòng thơ chuẩn, xuất hiện từ ngữ cổ (`thank'd`, `thee`), nhưng ngữ nghĩa liên kết toàn câu vẫn rời rạc.
* **Bài học sống còn:** Loss là điều kiện cần nhưng chưa đủ. Một model char-level 4 layers sẽ dừng lại ở "bắt chước hình thức cục bộ". Muốn thông minh thực sự bắt buộc phải scaling: Tokenizer chuẩn (BPE) + Kích thước model lớn hơn + Tập dữ liệu phong phú hơn.

---

## Phần 6: LoRA, QLoRA & Kỹ thuật Fine-tuning PEFT (Câu 71 – 82)

### Câu 71: Nguyên lý toán học của LoRA (Low-Rank Adaptation) là gì?
**Bản chất:** Giả định rằng ma trận thay đổi trọng số $\Delta W$ trong quá trình thích ứng tác vụ có **hạng nội tại thấp (Low Intrinsic Rank)**.
Thay vì cập nhật trực tiếp ma trận gốc $W_0 \in \mathbb{R}^{d \times k}$ (được đóng băng hoàn toàn), LoRA phân rã $\Delta W$ thành tích của hai ma trận hạng thấp:
$$W = W_0 + \Delta W = W_0 + \frac{\alpha}{r} (B \cdot A)$$
Trong đó:
* $A \in \mathbb{R}^{r \times k}$ được khởi tạo theo phân phối chuẩn Gaussian ngẫu nhiên.
* $B \in \mathbb{R}^{d \times r}$ được khởi tạo bằng 0 $\implies$ Ban đầu $\Delta W = B \cdot A = 0$, mô hình giữ nguyên hành vi gốc.
* $r \ll \min(d, k)$ là Rank (thường chọn $r = 4, 8, 16, 64$).

### Câu 72: Hệ số co giãn $\alpha$ (Alpha) trong LoRA có vai trò gì? Tại sao thường đặt $\alpha = 2r$?
Hệ số scaling $\frac{\alpha}{r}$ đóng vai trò tương tự như một Learning Rate riêng biệt cho nhánh LoRA. Nó giúp ổn định quá trình tối ưu khi bạn thay đổi giá trị rank $r$: Nếu bạn nâng rank từ $r=8$ lên $r=16$, việc đặt $\alpha = 2r$ giữ cho cường độ tác động của adapter lên nhánh chính không bị biến động đột ngột.

### Câu 73: QLoRA (Dettmers et al., 2023) đưa ra 3 cải tiến đột phá nào so với LoRA truyền thống?
1. **Kiểu dữ liệu 4-bit NormalFloat (NF4):** Kiểu số tối ưu thông tin lý thuyết cho các trọng số mạng nơ-ron có phân phối chuẩn.
2. **Double Quantization (Lượng tử hóa kép):** Lượng tử hóa tiếp chính các hằng số scale của ma trận lượng tử hóa trước đó, tiết kiệm thêm 0.37 bit/param (~3GB VRAM trên model 65B).
3. **Paged Optimizers:** Tận dụng bộ nhớ ảo paging của CUDA để chuyển trạng thái optimizer từ VRAM sang RAM hệ thống khi gặp các đợt tăng vọt bộ nhớ, ngăn chặn triệt để lỗi CUDA OOM.

### Câu 74: Phân tích kết quả thực nghiệm QLoRA trong project Mini-GPT trên GPU RTX 5060.
*(Số liệu thực tế từ `mini-gpt/LESSONS.md`)*
* Fine-tune mô hình `Qwen3.5-0.8B` trên RTX 5060 mất chỉ **~6 phút** train, loss giảm từ 3.05 xuống ~0.5.
* **Kết quả đo đạc:** Độ tuân thủ JSON-schema tăng vọt từ **0% lên ~90–93%** trên 30 câu kiểm thử hold-out (28/30 lần đo đầu, 27/30 khi đo lại 2026-11-30 với phiên bản thư viện mới; n=30 nên 1 mẫu = 3.3 điểm). Chỉ đo tuân thủ định dạng, không đo độ đúng nội dung.
* **Kích thước Adapter:** Chỉ chiếm **0.14% tổng tham số (~4.3MB, 1.08M tham số fp32)**.
* **Bài học then chốt:** 0.14% tham số là đủ để bẻ khóa hoàn toàn **hành vi và format output** của mô hình, chứng minh fine-tuning dùng để uốn nắn phong cách/cấu trúc chứ không phải để nhồi nhét kiến thức mới.

### Câu 75: Bug thực tế trong hệ sinh thái `transformers` khi fine-tune SFT bằng hàm `apply_chat_template` là gì?
*(Bài học debug từ `mini-gpt/LESSONS.md`)*
Khi gọi `tokenizer.apply_chat_template(..., tokenize=True)`, một số phiên bản transformers trả về đối tượng `BatchEncoding` hoặc danh sách các Encoding thay vì Tensor PyTorch. Nếu không kiểm tra và ép kiểu sang `torch.tensor`, code masking loss và vòng lặp generate sẽ bị gãy ngầm mà không có cảnh báo rõ ràng.

### Câu 76: Nên gắn LoRA adapter vào những module nào trong Transformer? Chỉ gắn vào $W_q, W_v$ hay tất cả?
* Bài báo LoRA gốc (2021) chỉ gắn vào $W_q$ và $W_v$ để tiết kiệm tham số tối đa.
* **Thực tiễn hiện nay:** Nghiên cứu của QLoRA chứng minh rằng việc gắn LoRA vào **tất cả các ma trận tuyến tính** ($W_q, W_k, W_v, W_o$ trong Attention và $W_{\text{gate}}, W_{\text{up}}, W_{\text{down}}$ trong MLP) mang lại hiệu quả thích ứng vượt trội, tiệm cận 99% kết quả của Full Fine-Tuning.

### Câu 77: Sau khi train xong LoRA, làm thế nào để deploy phục vụ inference mà không bị tăng độ trễ tính toán?
Sử dụng phương thức **Weight Merging**:
$$W_{\text{merged}} = W_0 + \frac{\alpha}{r} (B \cdot A)$$
Cộng gộp trực tiếp tích $B \cdot A$ vào ma trận trọng số gốc $W_0$. Khi lưu checkpoint mới, mô hình trở thành một model độc lập thông thường, **hoàn toàn không có thêm bất kỳ độ trễ (zero latency overhead)** nào khi inference.

### Câu 78: Kỹ thuật DoRA (Weight-Decomposed Low-Rank Adaptation) cải tiến LoRA như thế nào?
DoRA phân tách ma trận trọng số thành hai thành phần độc lập: **Magnitude** (Độ lớn vector) và **Direction** (Phương hướng). LoRA chuẩn chỉ cập nhật hướng nhưng vô tình làm thay đổi độ lớn một cách khó kiểm soát.
* **Công thức toán học DoRA (Liu et al., 2024):**
  $$W = m \frac{W_0 + \frac{\alpha}{r} B A}{\|W_0 + \frac{\alpha}{r} B A\|_c}$$
  Trong đó:
  * $m \in \mathbb{R}^{1 \times k}$ là vector độ lớn học được (Learnable Magnitude vector), khởi tạo bằng chuẩn cột ban đầu $m = \|W_0\|_c$.
  * $\|\cdot\|_c$ là chuẩn $L_2$ theo từng cột ma trận.
  * Phép chia thực hiện chuẩn hóa hướng độc lập, giúp cập nhật gradient ổn định và nâng năng lực học tập tiệm cận 100% với Full Fine-Tuning mà không tốn thêm VRAM lúc inference sau khi merge.

### Câu 79: Tại sao khi fine-tune mô hình lớn, bộ nhớ VRAM cho Optimizer (như AdamW) lại nặng gấp 2–4 lần chính bản thân mô hình?
Với mỗi tham số kiểu FP16 (2 bytes):
* Trọng số: 2 bytes.
* Gradient: 2 bytes.
* Trạng thái Optimizer AdamW: Cần lưu 1st momentum (FP32 - 4 bytes) + 2nd momentum (FP32 - 4 bytes) + Master weights (FP32 - 4 bytes) = **12 đến 16 bytes/param**.
Một model 7B FP16 nặng 14GB VRAM sẽ cần tới **56GB–112GB VRAM** chỉ để chứa trạng thái optimizer nếu train Full Fine-Tuning!

### Câu 80: Khi nào nên chọn LoRA thay vì Prompt Engineering / RAG?
Khi bạn cần:
1. Ép định dạng output tuân thủ 100% một cấu trúc phức tạp (JSON, SQL, DSL).
2. Dạy cho mô hình một phong cách văn phong hoặc ngữ điệu đặc thù của doanh nghiệp.
3. Rút ngắn độ dài System Prompt để tiết kiệm token và giảm độ trễ inference.

### Câu 81: Rank $r$ nên chọn bao nhiêu? Đặt rank $r = 256$ có làm model thông minh hơn không?
Thực nghiệm chứng minh $r = 8$ hoặc $r = 16$ là đủ cho hầu hết các tác vụ thực tế. Tăng rank lên quá cao (64, 128, 256) không làm tăng đáng kể độ chính xác nhưng làm tăng nguy cơ Overfitting và tiêu tốn nhiều VRAM hơn.

### Câu 82: Có thể phục vụ đồng thời hàng trăm LoRA adapters khác nhau trên cùng một model nền (Base Model) duy nhất không?
CÓ. Bằng các framework như **S-LoRA** hoặc **PUNICA (Multi-Tenant LoRA Serving)**. Base model được nạp cố định vào GPU; các adapter nhỏ (vài chục MB) được nạp động từ RAM vào VRAM khi có request của khách hàng tương ứng, cho phép 1 GPU phục vụ đồng thời hàng trăm khách hàng với các persona khác nhau.

---

## Phần 7: Quantization & Tăng tốc Inference (Câu 83 – 92)

### Câu 83: Phân biệt Post-Training Quantization (PTQ) và Quantization-Aware Training (QAT).
* **PTQ (Lượng tử hóa sau huấn luyện):** Mô hình đã train xong $\to$ Dùng một tập dữ liệu hiệu chuẩn nhỏ (Calibration Set) để tính toán scale và ép trọng số xuống INT8/INT4. Nhanh, không tốn tài nguyên train lại, nhưng có thể bị suy hao độ chính xác ở mức nén sâu.
* **QAT (Huấn luyện nhận thức lượng tử):** Giả lập lỗi làm tròn lượng tử hóa ngay trong quá trình train (dùng Fake Quantization). Gradient được tính toán có tính đến sai số này $\to$ Giữ vững độ chính xác tối đa ở mức bit thấp, nhưng tốn chi phí huấn luyện lại rất lớn.

### Câu 84: Cơ chế hoạt động của thuật toán GPTQ (Generalized Post-Training Quantization).
GPTQ dựa trên thuật toán **Second-order Error Compensation (Sử dụng ma trận nghịch đảo Hessian $H^{-1}$)**. Khi làm tròn một trọng số $w_i$ sang 4-bit, nó lập tức cập nhật bù trừ sai số vào tất cả các trọng số chưa lượng tử hóa còn lại trong cùng một hàng. Giúp lượng tử hóa model 70B chỉ trong vài giờ với độ suy hao perplexity cực thấp.

### Câu 85: AWQ (Activation-aware Weight Quantization) khác GPTQ ở điểm nào? Đính chính ngộ nhận về "giữ 1% trọng số ở FP16"?
* **Ngộ nhận kinh điển:** Nhiều tài liệu viết nhầm rằng AWQ giữ 1% trọng số quan trọng ở FP16 lúc chạy. **Điều này sai về mặt phần cứng:** Việc lưu trữ lẫn lộn FP16 và INT4 trong cùng một ma trận sẽ gây ra hiện tượng **Warp Divergence** nghiêm trọng trên GPU, phá vỡ kiến trúc thực thi SIMT (Single Instruction, Multiple Threads).
* **Bản chất thực sự của AWQ (Lin et al., 2023):**
  1. AWQ quan sát phân phối độ lớn của kích hoạt đầu vào ($s_X = \max(|X|)$) qua tập hiệu chuẩn (calibration set) để nhận diện các kênh trọng số sống còn (Salient Channels - chỉ chiếm ~1%).
  2. Thay vì giữ FP16, AWQ áp dụng kỹ thuật **Per-channel Scaling** (Nhân co giãn theo kênh):
     $$W' = W \cdot S, \quad X' = S^{-1} \cdot X$$
     Trong đó ma trận đường chéo $S$ bảo vệ 1% kênh nhạy cảm bằng cách phóng to chúng trước khi ép số.
  3. Sau khi scale, **100% trọng số được lượng tử hóa đồng nhất về INT4**, cho phép các nhân Tensor Core chạy ở tốc độ tối đa! Ma trận nghịch đảo $S^{-1}$ được nhân gộp trực tiếp vào LayerNorm/RMSNorm của tầng trước, đạt **zero runtime overhead**.

### Câu 86: GGUF k-quants (Q4_K_M, Q5_K_S) là gì?
Là kỹ thuật lượng tử hóa đa độ phân giải của dự án `llama.cpp`. Thay vì ép toàn bộ ma trận về cùng 1 chuẩn 4-bit, k-quants dùng các khối lượng tử hóa kích thước khác nhau: Các tầng nhạy cảm (như Attention Key/Value và Output) được cấp 5-bit hoặc 6-bit scales; các tầng ít quan trọng hơn dùng 4-bit. `Q4_K_M` (Medium) đạt điểm cân bằng vàng giữa tốc độ và độ chính xác trên CPU/GPU phổ thông.

### Câu 87: Memory-Bound vs Compute-Bound trong quá trình Inference của LLM: Phân tích theo mô hình Roofline và sự chuyển dịch khi tăng Batch Size.
* **Mô hình toán học Roofline Model:**
  $$\text{Arithmetic Intensity } I = \frac{\text{Tổng FLOPs}}{\text{Tổng Bytes nạp từ DRAM/HBM}} \quad [\text{FLOPs/Byte}]$$
  Điểm gãy phần cứng $I_{\text{knee}} = \frac{\text{Peak Tensor TFLOPS}}{\text{Peak Memory Bandwidth (TB/s)}}$. Trên NVIDIA A100-SXM4: $I_{\text{knee}} \approx \frac{312}{2.039} \approx \mathbf{153\text{ FLOPs/Byte}}$; trên H100: $\approx \mathbf{295\text{ FLOPs/Byte}}$.
1. **Pha Prefill (Xử lý Prompt):** Là **Compute-Bound**. Mô hình xử lý đồng thời $S$ tokens prompt:
   $$I_{\text{prefill}} \approx \frac{2 \cdot B \cdot S}{P}$$
   Với $S = 1024, B = 1, P = 2\text{ bytes (FP16)} \implies I_{\text{prefill}} \approx 1024 \gg I_{\text{knee}}$ (153). GPU khai thác 80–95% năng lực tính toán đỉnh của Tensor Cores.
2. **Pha Decode (Sinh từng token):**
   * **Khi Batch Size nhỏ ($B = 1 - 4$):** Là **Memory-Bandwidth Bound** thuần túy. Ở mỗi bước sinh 1 token:
     $$I_{\text{decode, weights}} \approx \frac{2 \cdot B}{P} = \frac{2 \times 1}{2} = 1\text{ FLOP/Byte}$$
     So với $I_{\text{knee}} = 153$, hiệu suất Tensor Cores chỉ đạt $\approx \frac{1}{153} < \mathbf{0.7\%}$! GPU dành 99.3% chu kỳ xung nhịp để chờ dữ liệu từ VRAM.
   * **Chuyển dịch khi tăng Batch Size:** Khi tăng $B$, $I$ tăng tuyến tính. Decode **chỉ chuyển dịch hoàn toàn sang Compute-Bound khi $B \ge 150$ trên A100** hoặc $B \ge 300$ trên H100!
   * **Ngoại lệ của Attention Decode:** Đối với tầng Attention, khi đọc KV Cache: $I_{\text{attn\_decode}} = \frac{2}{P} \cdot G$ (với $G = n_q / n_{\text{kv}}$ là tỷ lệ GQA). Số hạng $B$ và $S$ bị triệt tiêu $\implies$ Attention trong pha decode **vĩnh viễn nằm trong vùng Memory-Bound** bất kể prompt dài hay ngắn!

### Câu 88: Speculative Decoding (Giải mã suy đoán): Trình bày thuật toán Rejection Sampling và chứng minh tính bảo toàn phân phối xác suất.
* **Quy trình hoạt động:**
  1. Mô hình nhỏ (Draft Model, e.g. 0.5B) sinh nhanh $K$ token phỏng đoán: $x_1, \dots, x_K$.
  2. Mô hình lớn (Target Model, e.g. 70B) chạy song song 1 bước forward duy nhất trên toàn bộ $K$ tokens, thu được phân phối $P(x)$ so với phân phối dự đoán của draft model $Q(x)$.
* **Thuật toán Rejection Sampling (Leviathan et al., 2023):**
  Tại mỗi vị trí token $x$, chấp nhận token với xác suất:
  $$\alpha = \min\left(1, \frac{P(x)}{Q(x)}\right)$$
  Nếu một token bị từ chối tại vị trí $i$, thuật toán lập tức dừng lại và lấy mẫu token thay thế từ phân phối hiệu dư (Residual Distribution):
  $$P_{\text{residual}}(x) = \frac{\max(0, P(x) - Q(x))}{\sum_y \max(0, P(y) - Q(y))}$$
* **Chứng minh toán học về tính toàn vẹn phân phối (Distribution Invariance):**
  Xác suất chọn ra một token $x$ bất kỳ bằng tổng xác suất được chấp nhận và xác suất được chọn từ phân phối hiệu dư khi bị từ chối:
  $$P_{\text{final}}(x) = Q(x) \cdot \min\left(1, \frac{P(x)}{Q(x)}\right) + \left(1 - \sum_y Q(y) \min\left(1, \frac{P(y)}{Q(y)}\right)\right) P_{\text{residual}}(x) \equiv P(x)$$
  **Kết luận cốt lõi:** Kết quả sinh ra từ Speculative Decoding **hoàn toàn đồng nhất 100% về mặt phân phối xác suất toán học** với việc chạy trực tiếp Target Model, hoàn toàn không có hiện tượng suy giảm chất lượng (Lossless Speedup 2x–3x).

### Câu 89: Continuous Batching (Orca / vLLM) vượt trội hơn Static Batching truyền thống ra sao?
* **Static Batching:** Chờ đủ $B$ câu hỏi rồi cho chạy chung. Câu ngắn sinh xong phải đứng chờ câu dài sinh xong thì cả batch mới được giải phóng $\to$ GPU bị lãng phí chu kỳ chờ (Idle GPU cycles).
* **Continuous Batching (Iteration-level Batching):** Can thiệp ở cấp độ từng bước lặp token. Ngay khi một câu trong batch sinh xong, request mới lập tức được chèn vào vị trí trống đó ngay ở bước decode tiếp theo $\to$ Tận dụng 100% công suất GPU, tăng thông lượng (Throughput) lên 10–20 lần.

### Câu 90: Tensor Parallelism (TP) vs Pipeline Parallelism (PP): Phân biệt khi deploy model lớn trên nhiều GPU.
* **Tensor Parallelism (Megatron-LM):** Chẻ nhỏ từng ma trận trọng số (theo hàng hoặc theo cột) ra nhiều GPU cùng xử lý một phép nhân ma trận. Yêu cầu băng thông kết nối liên GPU cực cao (NVLink). Dùng cho các GPU nằm trong cùng 1 máy chủ (Node).
* **Pipeline Parallelism:** Chia các tầng (layers) của mô hình theo chiều dọc (ví dụ: GPU 1 chạy tầng 1–16, GPU 2 chạy tầng 17–32). Giao tiếp qua mạng Ethernet chậm hơn giữa các máy chủ khác nhau, chấp nhận hiện tượng "Pipeline Bubble" (độ trễ chờ tầng trước truyền dữ liệu).

### Câu 91: PagedAttention trong vLLM mô phỏng kỹ thuật nào của Hệ điều hành?
Mô phỏng kỹ thuật **Bộ nhớ ảo phân trang (Virtual Memory Paging)**. Thay vì cấp phát một mảng nhớ liên tục khổng lồ cho KV Cache của mỗi phiên chat (gây phân mảnh bộ nhớ ngoài và lãng phí 60–80% VRAM do dự phòng context dài), PagedAttention chia KV Cache thành các trang (pages) kích thước cố định (ví dụ 16 tokens). Các trang được cấp phát động và có thể nằm rải rác trên VRAM, triệt tiêu hoàn toàn sự lãng phí bộ nhớ.

### Câu 92: Làm thế nào để ước tính thông lượng (Throughput) tối đa của một GPU chạy LLM ở pha Decode?
* **Công thức lý thuyết:**
  $$\text{Max Throughput (Tokens/s)} \approx \frac{\text{GPU Memory Bandwidth (GB/s)}}{\text{Model Weight Size (GB)}}$$
* **Hệ số hiệu dụng bus thực tế ($\eta \approx 70\% - 80\%$):**
  Trong thực tế, do overhead giao thức PCIe/HBM, memory alignment và DRAM page misses, hiệu suất băng thông thực tế chỉ đạt khoảng 75%:
  $$\text{Realistic Throughput} \approx \eta \times \frac{\text{GPU Memory Bandwidth (GB/s)}}{\text{Model Weight Size (GB)}}$$
* *Ví dụ thực chiến:* GPU RTX 5060 có băng thông bộ nhớ $272\text{ GB/s}$.
  * Model 8B lượng tử hóa Q4 nặng $\approx 4.8\text{ GB}$.
  * Thông lượng lý thuyết tối đa: $\frac{272}{4.8} \approx \mathbf{56.6\text{ tokens/s}}$.
  * Thông lượng thực tế đo đạc ($\eta = 0.75$): $0.75 \times 56.6 \approx \mathbf{42.5\text{ tokens/s}}$ cho 1 single stream.
Con số này giải thích tại sao GPU datacenter có băng thông cực đại (H100 SXM5 đạt $3.350\text{ GB/s}$) có thể sinh tới hàng nghìn tokens/s khi batching nhiều user.

---

## Phần 8: Debugging, GPU vs CPU & Bài học Thực nghiệm Mini-GPT (Câu 93 – 100)

### Câu 93: Làm thế nào để kiểm tra một kiến trúc Transformer mới viết tay có bị lỗi implementation không trước khi đem đi train lâu?
**Quy tắc "Overfit 1 batch nhỏ":**
Lấy duy nhất 1 batch dữ liệu (ví dụ 4 câu ngắn, 32 tokens). Cho model train liên tục 100–200 steps với learning rate vừa phải.
* Nếu code đúng: Loss **bắt buộc phải giảm về gần bằng 0** (mô hình học vẹt hoàn hảo batch đó).
* Nếu loss không giảm hoặc dao động quanh giá trị ban đầu: Chắc chắn có bug nghiêm trọng trong kiến trúc (ngược mask causal, quên residual connection, hoặc gradient bị ngắt).

### Câu 94: Lỗi "Causal Mask đảo chiều" trong Transformer gây ra hậu quả gì và làm sao phát hiện bằng mắt?
* **Hiện tượng:** Thay vì che các token tương lai, code viết nhầm che các token quá khứ (`torch.triu` thay vì `torch.tril`).
* **Hậu quả:** Khi train, loss vẫn có thể giảm nhẹ; nhưng khi inference, model chỉ nhìn vào tương lai (vốn là các token rác chưa sinh) $\implies$ Model sinh ra văn bản hoàn toàn vô nghĩa hoặc lặp lại đúng 1 ký tự duy nhất.
* **Cách phát hiện:** In ma trận attention weights ra màn hình bằng heatmap; trục x là Key, trục y là Query $\to$ Ma trận bắt buộc phải là tam giác dưới!

### Câu 95: Hiện tượng Gradient Explosion (Bùng nổ đạo hàm) dẫn đến `NaN Loss`: Cách đặt breakpoint debug trong PyTorch?
Bật tính năng phát hiện bất thường tự động của PyTorch:
```python
torch.autograd.set_detect_anomaly(True)
```
Khi xuất hiện giá trị `NaN` hoặc `Inf` ở bất kỳ tensor nào trong pha backward, PyTorch sẽ lập tức dừng chương trình và in ra chính xác dòng code đã sinh ra giá trị lỗi đó.

### Câu 96: Tại sao lệnh `pytest -q` trong project Mini-GPT ban đầu bị fail với lỗi `No module named 'bpe'` và bài học về `sys.path` là gì?
*(Bài học quy trình từ `mini-gpt/LESSONS.md`)*
* **Nguyên nhân:** Khi chạy lệnh `pytest` trực tiếp từ command line, pytest không tự động thêm thư mục gốc (root directory) vào biến môi trường `sys.path`. Các file test import module cùng cấp (`import bpe`) sẽ bị crash. Trong khi lệnh `python -m pytest` lại chạy được vì cờ `-m` tự chèn thư mục hiện tại vào `sys.path`.
* **Giải pháp chuẩn hóa:** Tạo file `conftest.py` đặt ở thư mục gốc của repo để đảm bảo mọi lệnh pytest đều chạy được nguyên văn mà không phụ thuộc vào cách gọi của lập trình viên.

### Câu 97: Bài học Mutation Testing trong kiểm thử Tokenizer (từ `mini-gpt/LESSONS.md`).
Viết test assert `(97, 98) not in merges` tưởng chừng như đã kiểm tra được lỗi, nhưng thực tế cặp byte đó không bao giờ xuất hiện trong dữ liệu mẫu $\implies$ Test luôn pass kể cả khi code logic sai!
**Quy tắc rút ra:** Phải kiểm thử đột biến (Mutation Testing) — giả lập một trường hợp code cố tình sai, xác nhận rằng bài test **bắt buộc phải fail**. Một bài test không thể phân biệt được code sai thì không có bất kỳ giá trị bằng chứng nào.

### Câu 98: Tại sao không nên tin vào trực giác khi viết regex tokenizer mà phải pin behavior bằng test thực tế?
Trong quá trình code GPT-4 split pattern, tác giả đã đoán sai hành vi phân tách dấu câu và khoảng trắng 2 lần liên tiếp do tin vào trí nhớ.
**Bài học:** Hành vi của các biểu thức chính quy (Regex) và tokenization biên giới rất phức tạp. Bắt buộc phải chạy thử trên chuỗi văn bản thật, quan sát kết quả thực nghiệm rồi mới ghim (pin) kết quả đó vào assert của unit test.

### Câu 99: Tại sao ngữ cảnh sinh text trong model nhỏ là "Ràng buộc cứng" (Hard Constraint)?
*(Bài học runtime từ `mini-gpt/LESSONS.md`)*
Nếu model được thiết kế với `block_size = 128`, thì tổng số token của `prompt + max_new_tokens` không bao giờ được phép vượt quá 128. Nếu prompt dài 64 tokens, model chỉ còn tối đa 64 tokens để sinh. Bất kỳ nỗ lực sinh vượt quá ngưỡng này mà không có cơ chế trượt (sliding) sẽ làm tensor positional embedding bị lỗi chỉ mục `IndexError` hoặc làm sập ma trận Attention mask.

### Câu 100: "Hiểu bản chất để không làm nô lệ của Framework": Giá trị lớn nhất của việc tự tay code Mini-GPT đối với một AI Engineer là gì?
Khi bạn tự tay code từng dòng ma trận $QK^T / \sqrt{d_k}$, tự tay viết vòng lặp BPE merge, tự tay đo latency KV cache trên CPU/GPU và quan sát val loss giảm từ 4.24 xuống 1.61, mô hình Transformer không còn là một phép màu bí ẩn. Bạn hiểu sâu sắc tại sao context dài lại đắt đỏ, tại sao memory bandwidth là điểm nghẽn, và tại sao LoRA lại hoạt động hiệu quả. Nền tảng này giúp bạn tự tin đọc paper mới, debug các lỗi phân mảnh bộ nhớ phức tạp ở cấp độ hệ thống, và thiết kế các kiến trúc AI tối ưu chi phí cho doanh nghiệp mà không bị phụ thuộc mù quáng vào các thư viện đóng gói sẵn.
