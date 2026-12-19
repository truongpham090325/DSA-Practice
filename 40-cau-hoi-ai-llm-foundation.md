# BỘ 40 CÂU HỎI THỰC CHIẾN AI & LLM FOUNDATION

> **Mục tiêu:** Kiểm tra năng lực vận dụng AI & LLM vào sản phẩm thực tế.
> **Phân bổ:** 8 chủ đề × 5 câu = 40 câu.
> **Quy ước giá:** Mọi đơn giá token đều tính theo **USD / 1.000.000 token (1M token)**, trừ khi ghi chú khác.

---

# PHẦN 1 – ĐỀ THI

## Chủ đề 1: AI, Machine Learning, Deep Learning (Câu 1–5)

**Câu 1.**
Công ty bạn có 50.000 email đã được gắn nhãn "spam" / "không spam". Các đặc trưng đã được trích xuất dạng bảng (tần suất từ khóa, độ dài tiêu đề, số lượng link...). Yêu cầu: hệ thống phân loại tự động, chi phí vận hành thấp, chạy được trên server CPU thông thường. Phương án nào phù hợp **nhất**?

A. Fine-tune một LLM hàng chục tỷ tham số để phân loại email.
B. Xây dựng mô hình Deep Learning Transformer khổng lồ từ dữ liệu thô.
C. Huấn luyện mô hình Machine Learning cổ điển (Logistic Regression hoặc Gradient Boosting) trên các đặc trưng đã có.
D. Dùng Generative AI để sinh ra câu trả lời "spam hay không" cho mỗi email.

---

**Câu 2.**
Bạn xây ứng dụng nhận diện khuôn mặt từ ảnh thô (pixel). Vì sao Deep Learning vượt trội so với Machine Learning cổ điển trong bài toán này?

A. Vì Deep Learning tự động học cách trích xuất đặc trưng từ dữ liệu thô, giảm việc thiết kế đặc trưng thủ công.
B. Vì Deep Learning luôn cần ít dữ liệu hơn ML cổ điển.
C. Vì Deep Learning luôn chạy nhanh và rẻ hơn trên CPU.
D. Vì Deep Learning không bao giờ sai khi dữ liệu bị nhiễu.

---

**Câu 3.**
Bạn vận hành hệ thống giám sát nhiệt độ máy chủ. Bạn chỉ có dữ liệu lịch sử ở trạng thái "bình thường", chưa hề có nhãn "lỗi". Bạn cần tự động phát hiện bất thường (quá nhiệt) theo thời gian thực. Cách tiếp cận nào phù hợp **nhất**?

A. Supervised Learning: gắn nhãn "lỗi/bình thường" rồi huấn luyện phân loại.
B. Unsupervised Learning: dùng Autoencoder hoặc Isolation Forest học phân phối dữ liệu bình thường và phát hiện điểm lệch.
C. Reinforcement Learning: cho agent tự thử nghiệm các mức nhiệt.
D. Dùng LLM sinh ra mô tả trạng thái nhiệt độ.

---

**Câu 4.**
Bạn phát triển cánh tay robot học cách gắp vật thể. Robot không có dữ liệu mẫu "đúng/sai" từ trước, mà tự thử động tác, nhận **phần thưởng** khi gắp thành công và **phạt** khi làm rơi. Đây là dạng học máy nào?

A. Supervised Learning.
B. Unsupervised Learning.
C. Reinforcement Learning.
D. Semi-Supervised Learning.

---

**Câu 5.**
Phát biểu nào **ĐÚNG** về mối quan hệ giữa AI, Machine Learning, Deep Learning và LLM?

A. LLM là một dạng Deep Learning; Deep Learning là một dạng Machine Learning; Machine Learning là một tập con của AI.
B. AI là một tập con của Machine Learning.
C. Deep Learning không thuộc Machine Learning vì không dùng dữ liệu huấn luyện.
D. LLM hoạt động độc lập, hoàn toàn không dựa trên Machine Learning.

---

## Chủ đề 2: Generative AI (Câu 6–10)

**Câu 6.**
Bạn có hai bài toán: (a) phân loại ảnh là "chó" hay "mèo"; (b) tạo ra ảnh một chú chó mới chưa từng tồn tại. Nhận định nào **đúng** về loại mô hình nên dùng?

A. (a) dùng mô hình sinh (Generative), (b) dùng mô hình phân biệt (Discriminative).
B. (a) dùng mô hình phân biệt, (b) dùng mô hình sinh.
C. Cả hai đều dùng mô hình phân biệt.
D. Cả hai đều dùng mô hình sinh.

---

**Câu 7.**
Chatbot AI chăm sóc khách hàng của bạn trả lời khách rằng sản phẩm có chính sách hoàn tiền **30 ngày**, trong khi thực tế công ty chỉ hỗ trợ **7 ngày**. Đâu là nguyên nhân gốc rễ và giải pháp phù hợp **nhất**?

A. Do model sinh nội dung dựa trên xác suất, không có nguồn dữ liệu thực → dùng RAG để truy xuất chính sách thật từ cơ sở dữ liệu.
B. Do temperature quá cao → chỉ cần giảm temperature về 0 là đủ.
C. Do output token quá ngắn → tăng `max_tokens` lên.
D. Do model quá rẻ → chỉ cần đổi sang model đắt tiền hơn.

---

**Câu 8.**
Bạn dùng Generative AI tạo logo có phong cách gần như giống hệt một họa sĩ còn sống, rồi sử dụng cho mục đích thương mại. Rủi ro lớn nhất là gì?

A. Rủi ro về bản quyền / tranh chấp pháp lý, vì mô hình có thể đã học từ tác phẩm được bảo hộ.
B. Rủi ro duy nhất là ảnh bị mờ, không ảnh hưởng pháp lý.
C. Không có rủi ro vì ảnh do AI tạo ra không thuộc về ai.
D. Rủi ro chỉ nằm ở chi phí tạo ảnh quá cao.

---

**Câu 9.**
Phần lớn mô hình sinh ảnh hiện đại (Stable Diffusion, DALL·E) hoạt động dựa trên cơ chế chính nào?

A. Khuếch tán (Diffusion): thêm nhiễu vào ảnh rồi học cách khử nhiễu dần để tạo ảnh mới.
B. Chỉ dùng mạng hồi quy RNN để vẽ từng pixel.
C. Dự đoán token văn bản tiếp theo rồi dịch thành ảnh.
D. Tra cứu ảnh có sẵn trong cơ sở dữ liệu rồi ghép lại.

---

**Câu 10.**
Một nhược điểm cốt lõi của Generative AI (bao gồm LLM) mà bạn cần quản lý khi đưa vào sản phẩm là gì?

A. Nó tối ưu để tạo nội dung "hợp lý", không đảm bảo đúng sự thật → cần cơ chế kiểm chứng và giám sát của con người.
B. Nó luôn cho kết quả chính xác 100% nên không cần kiểm tra.
C. Nó không bao giờ lặp lại nội dung đã sinh.
D. Nó không thể sinh ra văn bản bằng ngôn ngữ khác.

---

## Chủ đề 3: LLM – Large Language Model (Câu 11–15)

**Câu 11.**
Chatbot nội bộ của công ty thường xuyên trả lời sai chính sách nghỉ phép (tự bịa số ngày). Bạn có sẵn bộ tài liệu nội bộ chuẩn. Giải pháp hiệu quả **nhất** để giảm hallucination là gì?

A. Tăng temperature để model sáng tạo hơn.
B. Dùng RAG: truy xuất đoạn văn bản liên quan từ tài liệu nội bộ rồi đưa vào prompt làm ngữ cảnh cho model trả lời.
C. Giảm `max_tokens` để câu trả lời ngắn hơn.
D. Xóa bỏ system prompt để model "tự do" hơn.

---

**Câu 12.**
Người dùng hỏi chatbot về một sự kiện mới xảy ra tuần trước, nhưng model trả lời "tôi không có thông tin" hoặc sai. Nguyên nhân kỹ thuật phổ biến nhất là gì?

A. Model có giới hạn về dữ liệu huấn luyện (training cutoff) và không tự cập nhật thông tin mới.
B. Model bị lỗi phần cứng.
C. Model không hỗ trợ tiếng Việt.
D. Temperature luôn bị đặt bằng 0.

---

**Câu 13.**
Bạn cần LLM trả lời đúng theo dữ liệu nội bộ thay đổi hằng tuần (bảng giá, chính sách). So sánh 3 phương án: Fine-tune, RAG, Prompt Engineering. Lựa chọn nào phù hợp **nhất** cho yêu cầu "dữ liệu thay đổi thường xuyên, cần cập nhật nhanh"?

A. Fine-tune model lại mỗi tuần để "nhớ" dữ liệu mới.
B. RAG: giữ dữ liệu ở nguồn ngoài, truy xuất khi cần, cập nhật dữ liệu không cần huấn luyện lại model.
C. Chỉ dùng prompt cố định, không cần dữ liệu.
D. Đóng băng mọi thông tin, không cập nhật.

---

**Câu 14.**
Bạn có tập dữ liệu vài nghìn cặp câu hỏi–trả lời chuẩn của riêng mình, và muốn LLM học theo phong cách/giọng điệu đặc thù của công ty. Phương án nào phù hợp **nhất**?

A. Fine-tune model trên tập dữ liệu riêng để model học phong cách và kiến thức đặc thù.
B. Chỉ dùng zero-shot prompt, không cần dữ liệu.
C. Giảm `max_tokens` về 1.
D. Bỏ qua dữ liệu, dùng model mặc định là đủ.

---

**Câu 15.**
Điều nào sau đây mô tả **đúng nhất** giới hạn của LLM khi đưa vào sản phẩm?

A. LLM dự đoán token dựa trên xác suất; nó không "hiểu" như con người, có thể bịa thông tin và bị giới hạn bởi context window.
B. LLM có khả năng suy luận logic tuyệt đối, không bao giờ sai.
C. LLM có thể tự động truy cập internet và cập nhật kiến thức theo thời gian thực mà không cần công cụ.
D. LLM không bị giới hạn bởi độ dài văn bản đầu vào.

---

## Chủ đề 4: Transformer Architecture (Câu 16–20)

**Câu 16.**
Trong kiến trúc Transformer, vai trò chính của **Self-Attention** là gì?

A. Cho phép mỗi token "nhìn" toàn bộ các token khác trong chuỗi và tính mức độ quan trọng tương đối giữa chúng.
B. Nén toàn bộ câu thành một vector duy nhất.
C. Mã hóa vị trí tuyệt đối của từng ký tự.
D. Sinh ra token tiếp theo một cách ngẫu nhiên.

---

**Câu 17.**
Bạn cần chọn kiến trúc cho hai bài toán: (a) phân loại cảm xúc văn bản (classification); (b) sinh văn bản (text generation). Lựa chọn nào đúng về Encoder/Decoder?

A. (a) dùng Encoder (như BERT), (b) dùng Decoder (như GPT).
B. (a) dùng Decoder, (b) dùng Encoder.
C. Cả hai chỉ dùng Encoder.
D. Cả hai chỉ dùng Decoder.

---

**Câu 18.**
Tại sao Transformer dùng **Multi-Head Attention** thay vì một cơ chế attention duy nhất?

A. Để model học nhiều loại quan hệ khác nhau (ngữ pháp, ngữ nghĩa, tham chiếu...) trong các không gian con khác nhau đồng thời.
B. Để giảm số lượng tham số xuống mức tối thiểu.
C. Để loại bỏ hoàn toàn nhu cầu dùng Positional Encoding.
D. Để model chỉ tập trung vào token đầu tiên của câu.

---

**Câu 19.**
Vì sao Transformer cần **Positional Encoding** (mã hóa vị trí)?

A. Vì Self-Attention vốn không phân biệt thứ tự token (bất biến với hoán vị), cần thêm thông tin vị trí để hiểu trật tự câu.
B. Vì cần nén độ dài chuỗi đầu vào.
C. Vì cần tăng tốc độ tính toán ma trận attention.
D. Vì cần mã hóa ngôn ngữ đầu vào.

---

**Câu 20.**
Ưu điểm chính của Transformer so với RNN truyền thống là gì?

A. Cho phép tính toán song song toàn bộ chuỗi và nắm bắt phụ thuộc xa tốt hơn nhờ attention.
B. Luôn dùng ít bộ nhớ hơn RNN.
C. Không cần dữ liệu huấn luyện.
D. Xử lý tuần tự từng token nhanh hơn RNN.

---

## Chủ đề 5: Token – Đơn vị cơ bản của LLM (Câu 21–25)

**Câu 21.**
Vì sao các LLM hiện đại thường dùng tokenization theo **subword** (như BPE) thay vì chia theo từng từ?

A. Để xử lý từ hiếm/ngoài từ điển (OOV) và cân bằng giữa kích thước từ vựng với độ dài chuỗi token.
B. Để mỗi token luôn đúng một từ hoàn chỉnh.
C. Để loại bỏ hoàn toàn trường hợp từ bị tách thành nhiều token.
D. Để giảm số token cho mọi ngôn ngữ về còn 1 token mỗi từ.

---

**Câu 22.**
Bạn nhận thấy cùng một câu hỏi, bản tiếng Việt (có dấu) thường bị tách thành nhiều token hơn bản tiếng Anh tương đương. Hệ quả thực tế nào là **đúng**?

A. Với cùng nội dung ý nghĩa, tiếng Việt có thể tiêu tốn nhiều token hơn, làm tăng chi phí và chiếm context window nhanh hơn.
B. Số token không bao giờ ảnh hưởng đến chi phí API.
C. Tiếng Việt luôn ít token hơn tiếng Anh vì có dấu.
D. Tokenizer không phân biệt ngôn ngữ nên số token luôn bằng nhau.

---

**Câu 23.**
Một tài liệu có độ dài 15.000 token, nhưng model chỉ hỗ trợ context window 8.000 token. Bạn cần model tóm tắt tài liệu. Cách xử lý phù hợp **nhất**?

A. Cắt ngắn (truncate) và giữ lại phần quan trọng nhất, hoặc dùng kỹ thuật chunking kết hợp map-reduce để tóm tắt từng phần rồi gộp.
B. Ép toàn bộ 15.000 token vào model và chờ nó tự xử lý.
C. Giảm `max_tokens` xuống còn 10 để tiết kiệm.
D. Bỏ qua tài liệu, chỉ hỏi model tóm tắt từ trí nhớ.

---

**Câu 24.**
Bạn cần ước lượng nhanh số token để dự trù chi phí. Ước lượng thực dụng phổ biến cho văn bản tiếng Anh là gì?

A. Khoảng 1 token ≈ 4 ký tự, hoặc 1 từ ≈ 1,3 token.
B. 1 token luôn bằng đúng 1 ký tự.
C. 1 token luôn bằng đúng 1 câu.
D. Không thể ước lượng vì token là ngẫu nhiên.

---

**Câu 25.**
Một emoji hoặc ký tự đặc biệt (ví dụ 🚀) thường được xử lý như thế nào bởi tokenizer?

A. Có thể bị tách thành nhiều token (byte-level) và tiêu tốn token nhiều hơn một chữ cái thường.
B. Luôn được gộp thành đúng 1 token và rẻ hơn chữ thường.
C. Luôn bị bỏ qua, không tính token.
D. Được mã hóa thành 0 token.

---

## Chủ đề 6: Prompt Engineering & Token Optimization (Câu 26–30)

**Câu 26.**
Prompt hiện tại của bạn dài 3.000 token do chứa nhiều câu lặp, mẫu câu thừa và ví dụ trùng lặp. Bạn cần giảm token nhưng vẫn giữ ngữ cảnh quan trọng. Cách tối ưu **đúng** là gì?

A. Loại bỏ nội dung dư thừa, gộp ví dụ trùng, giữ lại chỉ dẫn cốt lõi và ngữ cảnh cần thiết.
B. Xóa toàn bộ system prompt để prompt ngắn nhất có thể.
C. Thêm nhiều ví dụ hơn để model hiểu rõ, chấp nhận tăng token.
D. Chuyển toàn bộ nội dung sang ngôn ngữ khác dài hơn.

---

**Câu 27.**
Trong cấu trúc prompt của một API chat, sự khác biệt chính giữa **system message** và **user message** là gì?

A. System message đặt quy tắc/ngữ cảnh tổng quát và có độ ưu tiên cao; user message là nội dung yêu cầu cụ thể của người dùng.
B. User message có quyền ghi đè hoàn toàn mọi quy tắc hệ thống.
C. System message luôn bị model bỏ qua.
D. Cả hai hoàn toàn giống nhau về vai trò.

---

**Câu 28.**
Khi nào bạn nên dùng **few-shot prompting** (đưa vài ví dụ mẫu trong prompt) thay vì zero-shot?

A. Khi task khó, cần model học theo định dạng/giọng điệu cụ thể, và ví dụ giúp cải thiện độ chính xác rõ rệt.
B. Khi muốn tối thiểu hóa token đầu vào bằng mọi giá.
C. Khi task quá dễ và model luôn đúng.
D. Khi muốn loại bỏ hoàn toàn chi phí output.

---

**Câu 29.**
Bạn cần model giải một bài toán logic nhiều bước (ví dụ: tính toán, suy luận). Kỹ thuật prompt nào giúp tăng độ chính xác nhất?

A. Chain-of-Thought: yêu cầu model suy luận từng bước trước khi đưa kết luận.
B. Giảm `max_tokens` để model trả lời thật ngắn.
C. Tăng temperature lên mức tối đa.
D. Bỏ system prompt để model tự do suy nghĩ.

---

**Câu 30.**
Tham số `max_tokens` ảnh hưởng thế nào đến kết quả và chi phí?

A. Nó giới hạn số token đầu ra tối đa; đặt quá thấp có thể cắt cụt câu trả lời, đặt quá cao có thể tốn chi phí nếu model sinh dài.
B. Nó giới hạn số token đầu vào tối đa.
C. Nó chỉ ảnh hưởng đến tốc độ, không ảnh hưởng chi phí.
D. Nó quyết định model nào được sử dụng.

---

## Chủ đề 7: Next-Token Prediction (Câu 31–35)

**Câu 31.**
LLM sinh văn bản bằng cách dự đoán token tiếp theo. Điều gì xảy ra khi đặt **temperature = 0**?

A. Model gần như chọn token có xác suất cao nhất, kết quả gần như xác định (deterministic) và ổn định.
B. Model sinh ra văn bản ngẫu nhiên hoàn toàn.
C. Model từ chối sinh văn bản.
D. Model luôn chọn token có xác suất thấp nhất.

---

**Câu 32.**
Cơ chế **Top-P (nucleus sampling)** hoạt động như thế nào?

A. Chỉ lấy tập token nhỏ nhất có tổng xác suất đạt ngưỡng P, rồi lấy mẫu trong tập đó.
B. Luôn chọn đúng P token có xác suất cao nhất, bỏ qua phần còn lại.
C. Loại bỏ token có xác suất bằng 0.
D. Chọn ngẫu nhiên P token bất kỳ trong toàn bộ từ vựng.

---

**Câu 33.**
Chatbot của bạn đôi khi trả lời "bay bổng", không nhất quán với cùng một câu hỏi. Nguyên nhân và cách khắc phục phù hợp **nhất**?

A. Temperature đang quá cao → giảm temperature (hoặc kết hợp Top-P) để tăng độ ổn định.
B. `max_tokens` quá thấp → tăng `max_tokens`.
C. Context window quá lớn → giảm context window.
D. Do dùng prompt tiếng Việt → chuyển sang tiếng Anh.

---

**Câu 34.**
Bạn có hai task: (a) sinh code Python cần chính xác; (b) viết bài marketing cần sáng tạo. Cách đặt temperature hợp lý nhất là gì?

A. (a) temperature thấp (gần 0); (b) temperature cao hơn (ví dụ 0.7–1.0).
B. (a) temperature cao; (b) temperature thấp.
C. Cả hai đều để temperature = 2.0.
D. Temperature không ảnh hưởng đến kết quả.

---

**Câu 35.**
Khi dùng **greedy decoding** (luôn chọn token xác suất cao nhất), nhược điểm thường gặp là gì?

A. Văn bản có thể bị lặp từ, kém đa dạng và dễ mắc kẹt vào vòng lặp token.
B. Văn bản luôn quá ngẫu nhiên.
C. Model luôn chọn token sai.
D. Chi phí tăng đột biến.

---

## Chủ đề 8: LLM API Cost Calculation (Câu 36–40)

**Câu 36.**
Model A có giá **$1.00 / 1M input token** và **$3.00 / 1M output token**. Một lần gọi API tiêu thụ **2.500 input token** và **500 output token**. Chi phí cho một lần gọi là bao nhiêu?

A. $0.0040 (0,4 cent)
B. $0.0400
C. $0.0004
D. $0.4000

---

**Câu 37.**
Chatbot của bạn có **5.000 người dùng**, mỗi người trung bình **10 lượt/ngày**. Mỗi lượt tiêu thụ **1.000 input token** và **300 output token**. Model B giá **$0.15 / 1M input** và **$0.60 / 1M output**. Chi phí mỗi ngày và mỗi tháng (30 ngày) là bao nhiêu?

A. $16.50/ngày; $495/tháng
B. $165/ngày; $4.950/tháng
C. $1.65/ngày; $49.50/tháng
D. $16.50/ngày; $165/tháng

---

**Câu 38.**
Hai model có chất lượng tương đương: Model C giá **$2.50 / 1M input, $10.00 / 1M output**; Model D giá **$0.30 / 1M input, $1.20 / 1M output**. Khối lượng hằng tháng là **100M input token** và **20M output token**. So sánh chi phí và mức tiết kiệm khi chọn model rẻ hơn?

A. C: $450/tháng; D: $54/tháng → chọn D tiết kiệm $396 (~88%).
B. C: $54/tháng; D: $450/tháng → chọn C tiết kiệm $396.
C. C: $250/tháng; D: $30/tháng → tiết kiệm $220.
D. Hai model có chi phí bằng nhau.

---

**Câu 39.**
Prompt hiện tại tốn **3.000 input token**; sau khi tối ưu còn **1.500 input token**, output không đổi ở **400 token**. Model giá **$0.50 / 1M input** và **$2.00 / 1M output**. Hệ thống thực hiện **100.000 lần gọi/tháng**. Khoản tiết kiệm mỗi tháng nhờ tối ưu prompt là bao nhiêu?

A. $75
B. $150
C. $37.50
D. $80

---

**Câu 40.**
Ngân sách của bạn là **$1.000/tháng**. Khối lượng dự kiến: **500M input token** và **100M output token** mỗi tháng. Model E (chất lượng cao): **$2.00 / 1M input, $8.00 / 1M output**. Model F (chất lượng đủ dùng): **$0.50 / 1M input, $2.00 / 1M output**. Kết luận nào **đúng**?

A. E tốn $1.800/tháng (vượt ngân sách); F tốn $450/tháng (nằm trong ngân sách) → chọn F.
B. Cả E và F đều nằm trong ngân sách → chọn E.
C. Cả E và F đều vượt ngân sách.
D. F tốn $1.800/tháng và vượt ngân sách.

---

# PHẦN 2 – ĐÁP ÁN VÀ GIẢI THÍCH

### Câu 1 — Đáp án: **C**

- **Vì sao C đúng:** Bài toán có dữ liệu dạng bảng đã trích xuất đặc trưng, khối lượng vừa phải (50k dòng), yêu cầu chi phí thấp và chạy trên CPU → ML cổ điển (Logistic Regression, Gradient Boosting) cho hiệu quả cao, rẻ, dễ vận hành và giải thích.
- **Vì sao A/B sai:** Fine-tune LLM hoặc Transformer khổng lồ quá nặng, cần GPU, chi phí lớn, "giết gà bằng dao mổ trâu". DL cũng cần dữ liệu lớn hơn nhiều để vượt trội ML cổ điển trên dữ liệu bảng.
- **Vì sao D sai:** Generative AI sinh văn bản tự do, không phù hợp để phân loại nhị phân ổn định và tốn kém.
- **Kiến thức nền:** ML cổ điển mạnh với dữ liệu có cấu trúc; DL mạnh với dữ liệu phi cấu trúc (ảnh, văn bản thô); LLM mạnh với ngôn ngữ tự nhiên. Lựa chọn dựa trên loại dữ liệu, quy mô, chi phí.
- **Ví dụ thực tế:** Hệ thống lọc spam email của doanh nghiệp thường dùng Naive Bayes/GBDT, không cần GPU.

### Câu 2 — Đáp án: **A**

- **Vì sao A đúng:** Ưu thế lớn nhất của DL là học biểu diễn đặc trưng (feature learning) tự động từ dữ liệu thô như pixel.
- **Vì sao B sai:** DL thường cần **nhiều** dữ liệu hơn ML cổ điển.
- **Vì sao C sai:** DL thường cần GPU, tốn kém hơn trên CPU.
- **Vì sao D sai:** Mọi mô hình đều có thể sai, đặc biệt với nhiễu.
- **Kiến thức nền:** Đây là điểm khác biệt bản chất giữa ML (thiết kế đặc trưng thủ công) và DL (học đặc trưng tự động).
- **Ví dụ thực tế:** Nhận diện khuôn mặt, nhận diện biển số xe dùng CNN học trực tiếp từ ảnh.

### Câu 3 — Đáp án: **B**

- **Vì sao B đúng:** Không có nhãn "lỗi" → không dùng supervised. Unsupervised (Autoencoder/Isolation Forest) học phân phối dữ liệu bình thường và gắn cờ điểm lệch.
- **Vì sao A sai:** Không có nhãn để supervised learning.
- **Vì sao C sai:** Reinforcement Learning cần tương tác thử/sai với môi trường và hàm thưởng, không phù hợp phát hiện bất thường từ dữ liệu lịch sử.
- **Vì sao D sai:** LLM không phải công cụ giám sát chuỗi thời gian thời gian thực.
- **Kiến thức nền:** Anomaly detection không nhãn thường dùng unsupervised learning.
- **Ví dụ thực tế:** Phát hiện giao dịch gian lận, giám sát sensor IoT, phát hiện truy cập bất thường vào hệ thống.

### Câu 4 — Đáp án: **C**

- **Vì sao C đúng:** Học qua thử nghiệm và nhận phần thưởng/phạt (reward signal) là đặc trưng của Reinforcement Learning.
- **Vì sao A/B/D sai:** Supervised cần nhãn đúng/sai; Unsupervised không có tín hiệu thưởng; Semi-supervised dùng một phần nhãn.
- **Kiến thức nền:** RL gồm agent, environment, action, reward, policy.
- **Ví dụ thực tế:** Cánh tay robot, xe tự lái, tối ưu chiến lược game (AlphaGo).

### Câu 5 — Đáp án: **A**

- **Vì sao A đúng:** Đây là quan hệ lồng nhau chuẩn: AI ⊃ ML ⊃ DL ⊃ LLM (LLM là mô hình DL dùng Transformer).
- **Vì sao B sai:** ML là tập con của AI, không phải ngược lại.
- **Vì sao C sai:** DL chính là một nhánh của ML, dùng dữ liệu để huấn luyện.
- **Vì sao D sai:** LLM được huấn luyện bằng ML/DL.
- **Kiến thức nền:** Hiểu đúng phân cấp khái niệm là nền tảng để giao tiếp kỹ thuật.
- **Ví dụ thực tế:** Khi thiết kế kiến trúc sản phẩm, cần biết LLM nằm ở đâu trong bức tranh để chọn đúng công nghệ.

### Câu 6 — Đáp án: **B**

- **Vì sao B đúng:** Phân loại là bài toán phân biệt (discriminative), tạo ảnh mới là bài toán sinh (generative).
- **Vì sao A sai:** Đảo ngược hai khái niệm.
- **Vì sao C/D sai:** Gộp sai bản chất hai bài toán.
- **Kiến thức nền:** Discriminative học ranh giới quyết định P(y|x); Generative học phân phối dữ liệu P(x) để sinh mẫu mới.
- **Ví dụ thực tế:** Phân loại ảnh sản phẩm (discriminative) vs sinh ảnh mẫu quảng cáo (generative).

### Câu 7 — Đáp án: **A**

- **Vì sao A đúng:** Hallucination đến từ việc model sinh theo xác suất chứ không có dữ liệu thật. RAG cung cấp nguồn thật để "nối đất" câu trả lời.
- **Vì sao B sai:** Giảm temperature chỉ làm câu trả lời ổn định hơn, không đảm bảo đúng sự thật.
- **Vì sao C/D sai:** `max_tokens` và đổi model không giải quyết gốc rễ thiếu dữ liệu.
- **Kiến thức nền:** RAG (Retrieval-Augmented Generation) = truy xuất + sinh, giảm hallucination cho dữ liệu nội bộ.
- **Ví dụ thực tế:** Chatbot chăm sóc khách hàng truy xuất chính sách thật từ DB trước khi trả lời.

### Câu 8 — Đáp án: **A**

- **Vì sao A đúng:** Mô hình sinh có thể học từ tác phẩm có bản quyền, dẫn đến tranh chấp pháp lý và đạo nhái phong cách.
- **Vì sao B/C/D sai:** Đánh giá thấp rủi ro; ảnh AI không "vô chủ" một cách tuyệt đối về mặt pháp lý, và rủi ro không chỉ là chi phí hay độ mờ.
- **Kiến thức nền:** Rủi ro pháp lý, đạo đức, deepfake là các mối lo khi triển khai Generative AI thương mại.
- **Ví dụ thực tế:** Các vụ kiện liên quan đến nghệ sĩ bị AI bắt chước phong cách đã xảy ra nhiều nơi.

### Câu 9 — Đáp án: **A**

- **Vì sao A đúng:** Stable Diffusion, DALL·E dùng diffusion model: học khử nhiễu từ nhiễu ngẫu nhiên để tạo ảnh.
- **Vì sao B sai:** RNN không phải kiến trúc chính của sinh ảnh hiện đại.
- **Vì sao C sai:** Dự đoán token là cơ chế của LLM, không phải diffusion image model.
- **Vì sao D sai:** Model sinh ảnh tạo ảnh mới, không tra cứu ghép ảnh có sẵn.
- **Kiến thức nền:** Diffusion model hoạt động qua quá trình thêm nhiễu (forward) và khử nhiễu (reverse).
- **Ví dụ thực tế:** Sinh ảnh sản phẩm, ảnh minh họa marketing từ mô tả văn bản.

### Câu 10 — Đáp án: **A**

- **Vì sao A đúng:** Generative AI tối ưu tính "hợp lý/trôi chảy", không tối ưu tính "đúng sự thật" → cần kiểm chứng.
- **Vì sao B sai:** Không bao giờ chính xác 100%.
- **Vì sao C sai:** Model có thể lặp lại hoặc tương tự nội dung.
- **Vì sao D sai:** Model hỗ trợ nhiều ngôn ngữ.
- **Kiến thức nền:** Đây là giới hạn cốt lõi cần quản trị khi triển khai sản phẩm.
- **Ví dụ thực tế:** Cần lớp human-in-the-loop hoặc đánh giá tự động trước khi xuất nội dung cho người dùng cuối.

### Câu 11 — Đáp án: **B**

- **Vì sao B đúng:** RAG đưa tài liệu nội bộ làm ngữ cảnh giúp model trả lời đúng, giảm hallucination.
- **Vì sao A sai:** Tăng temperature làm tăng ngẫu nhiên, càng dễ sai.
- **Vì sao C sai:** `max_tokens` chỉ cắt độ dài, không tăng độ đúng.
- **Vì sao D sai:** Xóa system prompt mất đi ràng buộc, không giải quyết vấn đề.
- **Kiến thức nền:** RAG là kỹ thuật phổ biến nhất để "nối đất" LLM với dữ liệu nội bộ.
- **Ví dụ thực tế:** Chatbot nhân sự truy xuất quy chế nghỉ phép từ wiki nội bộ.

### Câu 12 — Đáp án: **A**

- **Vì sao A đúng:** LLM có mốc cắt dữ liệu huấn luyện (training cutoff), không tự biết sự kiện sau mốc đó.
- **Vì sao B/C/D sai:** Không phải lỗi phần cứng, không phải vấn đề ngôn ngữ, temperature không liên quan trực tiếp.
- **Kiến thức nền:** Để biết tin mới, cần tích hợp công cụ tìm kiếm/duyệt web (tool use) hoặc RAG.
- **Ví dụ thực tế:** Trợ lý tin tức cần gọi API tìm kiếm trước khi trả lời về sự kiện mới.

### Câu 13 — Đáp án: **B**

- **Vì sao B đúng:** RAG cập nhật dữ liệu ngoài mà không cần huấn luyện lại model, phù hợp dữ liệu thay đổi thường xuyên.
- **Vì sao A sai:** Fine-tune lại hằng tuần tốn kém, chậm và khó quản lý.
- **Vì sao C/D sai:** Prompt cố định không đủ; đóng băng thông tin làm sai lệch.
- **Kiến thức nền:** Fine-tune để đổi phong cách/hành vi; RAG để cập nhật kiến thức động.
- **Ví dụ thực tế:** Bảng giá khách sạn, tỷ giá, chính sách khuyến mãi thay đổi liên tục.

### Câu 14 — Đáp án: **A**

- **Vì sao A đúng:** Fine-tune trên dữ liệu riêng giúp model học phong cách/giọng điệu/kiến thức đặc thù.
- **Vì sao B/C/D sai:** Zero-shot không tận dụng dữ liệu riêng; giảm `max_tokens` vô nghĩa; bỏ dữ liệu là lãng phí tài nguyên sẵn có.
- **Kiến thức nền:** Fine-tune phù hợp khi cần thay đổi hành vi ổn định và có dữ liệu chất lượng.
- **Ví dụ thực tế:** Fine-tune model để trả lời theo giọng điệu thương hiệu riêng.

### Câu 15 — Đáp án: **A**

- **Vì sao A đúng:** LLM dự đoán xác suất token, có thể bịa, và bị giới hạn context window — ba giới hạn cần quản trị.
- **Vì sao B/C/D sai:** LLM không suy luận tuyệt đối, không tự truy cập internet nếu không có công cụ, và bị giới hạn độ dài.
- **Kiến thức nền:** Hiểu giới hạn là tiền đề để thiết kế hệ thống an toàn.
- **Ví dụ thực tế:** Thiết kế guardrail + RAG + giới hạn context khi xây chatbot.

### Câu 16 — Đáp án: **A**

- **Vì sao A đúng:** Self-Attention cho mỗi token tính trọng số với mọi token khác, nắm bắt ngữ cảnh toàn cục.
- **Vì sao B/C/D sai:** Không nén thành một vector; vị trí do Positional Encoding; sinh token là bước decode riêng.
- **Kiến thức nền:** Attention = Query, Key, Value; trọng số softmax(QKᵀ/√d)·V.
- **Ví dụ thực tế:** Đây là lý do Transformer hiểu ngữ cảnh xa tốt hơn RNN.

### Câu 17 — Đáp án: **A**

- **Vì sao A đúng:** Encoder (BERT) học biểu diễn hai chiều, tốt cho classification; Decoder (GPT) sinh tuần tự, tốt cho generation.
- **Vì sao B/C/D sai:** Đảo hoặc gộp sai vai trò hai kiến trúc.
- **Kiến thức nền:** Encoder dùng bidirectional attention; Decoder dùng causal (masked) attention.
- **Ví dụ thực tế:** Dùng BERT cho phân loại cảm xúc, GPT cho chatbot sinh câu trả lời.

### Câu 18 — Đáp án: **A**

- **Vì sao A đúng:** Nhiều head học nhiều quan hệ khác nhau trong các subspace khác nhau, tăng sức biểu đạt.
- **Vì sao B/C/D sai:** Multi-head không giảm tham số; không thay Positional Encoding; không giới hạn vào token đầu.
- **Kiến thức nền:** Mỗi head là một phép chiếu Q/K/V riêng, sau đó ghép lại.
- **Ví dụ thực tế:** Giúp model phân biệt quan hệ ngữ pháp và ngữ nghĩa đồng thời.

### Câu 19 — Đáp án: **A**

- **Vì sao A đúng:** Self-Attention bất biến với thứ tự token; Positional Encoding thêm thông tin vị trí để model biết trật tự.
- **Vì sao B/C/D sai:** Không liên quan nén, tốc độ, hay mã hóa ngôn ngữ.
- **Kiến thức nền:** Sinusoidal hoặc learned positional encoding.
- **Ví dụ thực tế:** Câu "chó cắn người" vs "người cắn chó" cần vị trí để phân biệt nghĩa.

### Câu 20 — Đáp án: **A**

- **Vì sao A đúng:** Transformer xử lý song song toàn chuỗi và attention nắm phụ thuộc xa tốt hơn RNN tuần tự.
- **Vì sao B/C/D sai:** Transformer thường tốn bộ nhớ hơn với chuỗi dài; vẫn cần dữ liệu; RNN mới là xử lý tuần tự.
- **Kiến thức nền:** Song song hóa là lý do Transformer huấn luyện nhanh và scale tốt.
- **Ví dụ thực tế:** Đây là nền tảng cho sự bùng nổ của GPT/BERT.

### Câu 21 — Đáp án: **A**

- **Vì sao A đúng:** Subword (BPE) cân bằng giữa kích thước từ vựng và độ dài chuỗi, xử lý được từ hiếm/ngoài từ điển.
- **Vì sao B/C/D sai:** Không đảm bảo mỗi token là một từ; từ vẫn có thể bị tách; không phải mọi ngôn ngữ đều 1 token/từ.
- **Kiến thức nền:** BPE tách từ hiếm thành các subword quen thuộc.
- **Ví dụ thực tế:** "unbelievable" có thể tách thành "un" + "believ" + "able".

### Câu 22 — Đáp án: **A**

- **Vì sao A đúng:** Tokenizer chia theo subword/byte; tiếng Việt có dấu và nhiều âm tiết có thể tạo nhiều token hơn, tăng chi phí và tốn context.
- **Vì sao B/C/D sai:** Token ảnh hưởng trực tiếp chi phí; tiếng Việt không phải lúc nào cũng ít token; tokenizer có phụ thuộc ngôn ngữ.
- **Kiến thức nền:** Hiệu quả token hóa khác nhau giữa ngôn ngữ ảnh hưởng chi phí.
- **Ví dụ thực tế:** Cần benchmark token thực tế của ngôn ngữ mục tiêu khi dự trù chi phí.

### Câu 23 — Đáp án: **A**

- **Vì sao A đúng:** Vượt context window phải cắt/chunk; map-reduce tóm tắt từng chunk rồi gộp là kỹ thuật chuẩn.
- **Vì sao B sai:** Model sẽ lỗi hoặc bỏ phần vượt quá.
- **Vì sao C sai:** Giảm `max_tokens` không giải quyết đầu vào vượt giới hạn.
- **Vì sao D sai:** Bỏ tài liệu thì mất mục tiêu tóm tắt.
- **Kiến thức nền:** Context window là giới hạn cứng; dùng chunking + map-reduce/refine.
- **Ví dụ thực tế:** Tóm tắt báo cáo tài chính dài bằng cách chia nhỏ từng chương.

### Câu 24 — Đáp án: **A**

- **Vì sao A đúng:** Quy tắc ngón tay cái phổ biến: ~4 ký tự/token, ~1.3 token/từ (tiếng Anh).
- **Vì sao B/C/D sai:** Token không bằng 1 ký tự hay 1 câu; token không ngẫu nhiên mà theo thuật toán.
- **Kiến thức nền:** Dùng quy tắc này để ước lượng nhanh trước khi đo chính xác bằng tokenizer.
- **Ví dụ thực tế:** Ước lượng chi phí dự án trước khi có code thật.

### Câu 25 — Đáp án: **A**

- **Vì sao A đúng:** Tokenizer byte-level có thể tách emoji/ký tự đặc biệt thành nhiều token.
- **Vì sao B/C/D sai:** Không phải luôn 1 token; không bị bỏ qua; không bằng 0 token.
- **Kiến thức nền:** Ký tự đặc biệt thường kém hiệu quả về token.
- **Ví dụ thực tế:** Văn bản nhiều emoji tốn token hơn mong đợi.

### Câu 26 — Đáp án: **A**

- **Vì sao A đúng:** Loại dư thừa nhưng giữ ngữ cảnh cốt lõi là tối ưu token đúng cách.
- **Vì sao B sai:** Xóa system prompt có thể làm mất ràng buộc quan trọng.
- **Vì sao C sai:** Thêm ví dụ làm tăng token, ngược với mục tiêu.
- **Vì sao D sai:** Chuyển ngôn ngữ dài hơn làm tăng token.
- **Kiến thức nền:** Tối ưu prompt = giảm token thừa, giữ thông tin thiết yếu.
- **Ví dụ thực tế:** Rút gọn prompt dùng chung cho hàng triệu request giúp tiết kiệm lớn.

### Câu 27 — Đáp án: **A**

- **Vì sao A đúng:** System message đặt quy tắc/ngữ cảnh tổng quát, ưu tiên cao; user message là yêu cầu cụ thể.
- **Vì sao B/C/D sai:** User không ghi đè tuyệt đối; system không bị bỏ qua; hai loại khác vai trò.
- **Kiến thức nền:** Cấu trúc message (system/user/assistant) định hình hành vi model.
- **Ví dụ thực tế:** Đặt quy tắc thương hiệu vào system prompt, câu hỏi khách vào user message.

### Câu 28 — Đáp án: **A**

- **Vì sao A đúng:** Few-shot hiệu quả khi task khó, cần định dạng cụ thể, và ví dụ cải thiện rõ rệt.
- **Vì sao B sai:** Few-shot tốn thêm token đầu vào.
- **Vì sao C sai:** Task dễ thì không cần few-shot.
- **Vì sao D sai:** Không liên quan chi phí output.
- **Kiến thức nền:** Cân bằng giữa độ chính xác (few-shot) và chi phí (zero-shot).
- **Ví dụ thực tế:** Dùng few-shot để model xuất JSON đúng định dạng.

### Câu 29 — Đáp án: **A**

- **Vì sao A đúng:** Chain-of-Thought giúp model chia bài toán thành các bước, giảm sai sót logic.
- **Vì sao B/C/D sai:** Giảm `max_tokens` cắt suy luận; tăng temperature tăng ngẫu nhiên; bỏ system prompt không giúp suy luận.
- **Kiến thức nền:** CoT kích hoạt suy luận nhiều bước, hiệu quả với toán/logic.
- **Ví dụ thực tế:** Giải bài toán tính thuế, so sánh giá từng bước.

### Câu 30 — Đáp án: **A**

- **Vì sao A đúng:** `max_tokens` giới hạn output; quá thấp cắt cụt, quá cao tốn kém nếu sinh dài.
- **Vì sao B/C/D sai:** Không giới hạn input; có ảnh hưởng chi phí output; không chọn model.
- **Kiến thức nền:** Quản lý `max_tokens` để cân bằng chất lượng và chi phí.
- **Ví dụ thực tế:** Đặt `max_tokens` đủ cho câu trả lời nhưng không dư thừa.

### Câu 31 — Đáp án: **A**

- **Vì sao A đúng:** Temperature = 0 khiến softmax tiến về argmax, kết quả gần xác định và ổn định.
- **Vì sao B/C/D sai:** Không ngẫu nhiên hoàn toàn; không từ chối; không chọn token xác suất thấp.
- **Kiến thức nền:** Temperature điều chỉnh độ sắc nét của phân phối xác suất.
- **Ví dụ thực tế:** Dùng temperature thấp cho trả lời FAQ ổn định.

### Câu 32 — Đáp án: **A**

- **Vì sao A đúng:** Top-P chọn tập token nhỏ nhất có tổng xác suất ≥ P rồi lấy mẫu trong đó.
- **Vì sao B sai:** Top-P không cố định số token mà theo tổng xác suất (Top-K mới cố định số token).
- **Vì sao C/D sai:** Không đơn thuần loại xác suất 0; không chọn ngẫu nhiên P token.
- **Kiến thức nền:** Phân biệt Top-K (cố định số lượng) và Top-P (theo ngưỡng xác suất tích lũy).
- **Ví dụ thực tế:** Dùng Top-P = 0.9 cho văn bản tự nhiên, linh hoạt hơn Top-K cố định.

### Câu 33 — Đáp án: **A**

- **Vì sao A đúng:** Temperature cao làm phân phối "phẳng", sinh đa dạng nhưng kém ổn định → giảm temperature.
- **Vì sao B/C/D sai:** Không liên quan `max_tokens`/context; ngôn ngữ không phải nguyên nhân.
- **Kiến thức nền:** Temperature cao = sáng tạo nhưng rủi ro; thấp = ổn định.
- **Ví dụ thực tế:** Chatbot hỗ trợ cần temperature thấp (0.1–0.3) để nhất quán.

### Câu 34 — Đáp án: **A**

- **Vì sao A đúng:** Code cần chính xác → temperature thấp; marketing cần sáng tạo → temperature cao hơn.
- **Vì sao B/C/D sai:** Đảo ngược; 2.0 quá cao; temperature có ảnh hưởng rõ.
- **Kiến thức nền:** Điều chỉnh temperature theo tính chất task.
- **Ví dụ thực tế:** Code assistant (temp≈0) vs copywriter (temp≈0.8).

### Câu 35 — Đáp án: **A**

- **Vì sao A đúng:** Greedy luôn chọn token cao nhất dễ lặp từ, kém đa dạng.
- **Vì sao B/C/D sai:** Greedy là xác định, không ngẫu nhiên; không luôn sai; không làm tăng chi phí.
- **Kiến thức nền:** Sampling (temperature/Top-K/Top-P) giúp đa dạng hơn greedy.
- **Ví dụ thực tế:** Dùng sampling cho sáng tạo, greedy cho task cần ổn định.

### Câu 36 — Đáp án: **A**

- **Tính toán:**
  - Input: 2.500 / 1.000.000 × $1.00 = $0.0025
  - Output: 500 / 1.000.000 × $3.00 = $0.0015
  - Tổng: $0.0040 (0,4 cent).
- **Vì sao B/C/D sai:** Sai một bậc thập phân (nhầm 1M vs 100k hoặc nhầm đơn vị cent).
- **Kiến thức nền:** Công thức: chi phí = (token/1.000.000) × đơn giá, cộng cả input lẫn output.
- **Ví dụ thực tế:** Ước lượng chi phí từng API call để dự trù ngân sách.

### Câu 37 — Đáp án: **A**

- **Tính toán:**
  - Input/ngày: 5.000 × 10 × 1.000 = 50M token → 50 × $0.15 = $7.50
  - Output/ngày: 5.000 × 10 × 300 = 15M token → 15 × $0.60 = $9.00
  - Ngày: $16.50; Tháng (30 ngày): $16.50 × 30 = $495.
- **Vì sao B/C/D sai:** B lệch 10 lần; C lệch 10 lần ngược; D tính tháng sai (quên nhân 30).
- **Kiến thức nền:** Chi phí theo quy mô = (người dùng × lượt × token) × đơn giá × thời gian.
- **Ví dụ thực tế:** Dự trù chi phí chatbot cho website nhiều người dùng.

### Câu 38 — Đáp án: **A**

- **Tính toán:**
  - Model C: 100M input → 100 × $2.50 = $250; 20M output → 20 × $10 = $200; tổng $450.
  - Model D: 100M input → 100 × $0.30 = $30; 20M output → 20 × $1.20 = $24; tổng $54.
  - Tiết kiệm: $450 − $54 = $396 (~88%).
- **Vì sao B/C/D sai:** B đảo ngược; C dùng nhầm đơn giá output; D bỏ qua chênh lệch.
- **Kiến thức nền:** Khi chất lượng tương đương, chọn model rẻ hơn là quyết định tối ưu chi phí.
- **Ví dụ thực tế:** So sánh benchmark chất lượng rồi chọn model rẻ cho traffic lớn.

### Câu 39 — Đáp án: **A**

- **Tính toán:**
  - Trước: input = 3.000 × 100.000 = 300M → 300 × $0.50 = $150; output = 400 × 100.000 = 40M → 40 × $2.00 = $80; tổng $230.
  - Sau: input = 1.500 × 100.000 = 150M → 150 × $0.50 = $75; output vẫn $80; tổng $155.
  - Tiết kiệm: $230 − $155 = **$75**.
- **Vì sao B/C/D sai:** B là chi phí input sau tối ưu; C là một nửa; D là chi phí output.
- **Kiến thức nền:** Giảm input token tỷ lệ thuận giảm chi phí input.
- **Ví dụ thực tế:** Tối ưu prompt dùng chung giúp tiết kiệm đáng kể ở quy mô lớn.

### Câu 40 — Đáp án: **A**

- **Tính toán:**
  - Model E: input = 500 × $2.00 = $1.000; output = 100 × $8.00 = $800; tổng $1.800 (vượt $1.000).
  - Model F: input = 500 × $0.50 = $250; output = 100 × $2.00 = $200; tổng $450 (trong ngân sách).
- **Vì sao B/C/D sai:** B/C hiểu sai tổng chi phí; D nhầm chi phí model F.
- **Kiến thức nền:** Lựa chọn model phải đối chiếu chi phí với ngân sách và yêu cầu chất lượng.
- **Ví dụ thực tế:** Chọn model đủ tốt thay vì model đắt nhất để nằm trong ngân sách vận hành.

---

## Bảng tóm tắt năng lực được đánh giá

| Năng lực | Câu hỏi tiêu biểu |
|---|---|
| Fundamental Knowledge | 1, 2, 5, 6, 9, 10 |
| Technical Understanding | 16, 17, 18, 19, 20, 31, 32 |
| Problem Solving | 3, 7, 11, 12, 13, 23, 33 |
| Cost Optimization | 36, 37, 38, 39, 40, 26, 30 |
| Practical Application | 4, 14, 21, 22, 24, 27, 28, 29, 34, 35 |
