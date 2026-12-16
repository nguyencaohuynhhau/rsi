# Ôn phỏng vấn: Fullstack Developer (Web App + AI/LLM + Multi-Agent)

Soạn ngày 16/12/2026 từ mã nguồn và git log của dự án đang làm (nền tảng học liệu số cho trường học).
Tin tuyển: 3–5 năm, tối đa 25 triệu/tháng, Quận 2 TP.HCM, Thứ 2 – Thứ 6.

## 0. Đọc trước: phần nào là của tớ

Dự án nhiều người làm. Git log cho thấy **phần lõi AI và phần credit không phải do tài khoản `haunguyen` viết**. Nếu nói "tớ làm" phần đó, bị hỏi sâu là lộ, và người phỏng vấn có thể hỏi lại người tham chiếu.

| Nhãn | Phần | Cách nói |
|---|---|---|
| **[TỚ]** | Chấm tự luận hai lượt ẩn danh, chấm theo từng câu có AI gợi ý | "Em làm" |
| **[TỚ]** | Nhập trọn đề thi từ Word/PDF/Excel, có màn soát | "Em làm" |
| **[TỚ]** | Sửa lỗi AI đoán sai nội dung bài do prompt thiếu ngữ cảnh | "Em tìm nguyên nhân và sửa" |
| **[TỚ]** | Một dòng chương trình gắn nhiều bài SGK, AI đọc đủ các PDF | "Em làm" |
| **[TỚ]** | Sửa prompt sinh game p5.js để chạy được trên iPhone/iPad (Python worker) | "Em sửa" |
| **[TỚ]** | Thi trực tuyến nhiều vòng, đợt thi, sơ đồ phòng | "Em làm" |
| **[TỚ, cần tự xác nhận]** | Điều phối nhiều tác tử AI soạn giáo án hàng loạt (không có trong sản phẩm) | "Em vận hành quy trình"; bộ script chủ yếu do người khác viết (7/43 commit là của tớ) |
| **[TEAM]** | Cổng gọi model, adapter Gemini ↔ Claude, vòng gọi công cụ của trợ lý | "Team em xây, em dùng và hiểu cách chạy" |
| **[TEAM]** | Ví credit, quỹ trường, VNPAY, hoá đơn điện tử | "Team em xây, phần em gọi vào ví là chấm AI" |
| **[TEAM]** | Gác câu hỏi đề niêm phong bằng embedding | "Team em xây" |
| **[TEAM]** | Pipeline C# đọc PDF, worker Python, deploy cụm | "Team em xây" |

Bảng này dựa trên tên tác giả commit. Việc làm chung máy, góp ý thiết kế hay viết hộ thì git không thấy, cậu tự sửa lại cho đúng.

**Ba điều cần chuẩn bị sẵn:**
- Commit đầu tiên của tài khoản này là 07/07/2026, tức khoảng 5 tháng. Tin cần 3–5 năm, nên CV phải có kinh nghiệm trước đó. `[ĐIỀN: công ty, thời gian, vai trò trước tháng 7/2026]`
- Nhiều commit ghi đồng tác giả là Claude. Nếu được hỏi, nói thẳng: "Em dùng AI để viết code nhanh hơn; em chịu trách nhiệm đọc lại, test và chạy thật." Với vị trí này đó là điểm cộng, miễn là giải thích được code.
- Không nêu tên trường, học sinh, khoá API, giá nhập, tên khách hàng hay sơ đồ bảo mật. Không mở mã nguồn công ty khi phỏng vấn.

---

## 1. Giới thiệu bản thân (khoảng 60 giây)

> Em là fullstack developer, hiện làm một nền tảng học liệu số cho trường phổ thông: backend Node.js/Express, frontend Vue 3, dữ liệu MongoDB, có worker Python gọi AI.
>
> Phần em làm nhiều nhất là thi và chấm bài. Ví dụ em làm luồng chấm tự luận hai lượt: hai giám thị chấm độc lập, bài ẩn danh, và AI gợi ý điểm theo đáp án mẫu. AI chỉ gợi ý, giám thị mới là người quyết định điểm.
>
> Qua dự án em học được là gọi được model mới chỉ là phần dễ. Phần khó là đưa đúng ngữ cảnh, kiểm soát đầu ra, xử lý khi model lỗi và tính chi phí. Em muốn làm sâu hơn vào AI agent, nên em ứng tuyển vị trí này.

---

## 2. Đối chiếu tin tuyển với thực tế

| Yêu cầu | Đã có | Còn thiếu và cách trả lời |
|---|---|---|
| JavaScript | Node ESM, Vue 3 | Mạnh nhất |
| TypeScript | Chỉ có JSDoc | Thiếu. Làm một dự án nhỏ bằng TS trước ngày phỏng vấn |
| React/Next.js | Vue 3 Composition API, Pinia | **Thiếu, và là yêu cầu bắt buộc.** Xem mục 9 |
| Node.js | Express, SSE, middleware, job nền | Mạnh |
| Python | FastAPI worker, script dữ liệu; phần tớ sửa nhỏ | Nói đúng mức: đọc, sửa được |
| REST API | Nhiều API, phân quyền theo vai trò, ký HMAC | Mạnh |
| SQL | Dự án dùng MongoDB | Thiếu trong dự án này. Xem mục 9 |
| Git | Commit hằng ngày, nhiều người chung nhánh | Đủ |
| Docker | Có Dockerfile, compose, healthcheck | Nói rõ là đọc/chạy hay tự viết |
| AI/LLM | Gemini, Claude, Qwen; JSON schema, streaming, gọi công cụ | Mạnh để kể |
| RAG | Có truy xuất và embedding, **không có vector DB** | Xem mục 5 |
| Multi-Agent | Quy trình soạn hàng loạt; **sản phẩm chỉ có single-agent** | Xem mục 4 |
| Data pipeline | PDF → ảnh → AI → kiểm → DB; Gemini Batch API | Kể được |
| Cloud | Cloudflare R2/Load Balancer, Vertex AI, nginx | Nói rõ phần mình chạm vào |

---

## 3. AI đang được áp dụng thế nào

### 3.1 Sơ đồ chung

```
Vue 3 ──REST/SSE──> Express ──> Controller
                                  │ 1. kiểm quyền + credit
                                  │ 2. dựng ngữ cảnh (DB, PDF bài học, ảnh)
                                  │ 3. ghi log "đang chạy"
                                  ▼
                        Cổng AI dùng chung [TEAM]
                       ┌──────────┼───────────┐
                    Claude      Gemini       Qwen
                 chữ, đọc ảnh,  giọng nói    ảnh, đọc
                 PDF, JSON,     trực tiếp,   thành tiếng
                 gọi công cụ    embedding,
                                audio/video
                                  │ 4. kiểm đầu ra
                                  │ 5. lưu, trừ credit, cập nhật log
                                  ▼
                        MongoDB · Redis · R2

Worker riêng: Python FastAPI (giáo án, game) · C# .NET 9 (đọc sách PDF)
```

### 3.2 Các tính năng dùng AI

| Nhóm | Tính năng |
|---|---|
| Soạn bài | Giáo án, dàn ý slide, bài giảng, game tương tác, ảnh, giọng đọc, video |
| Kiểm tra | Sinh câu hỏi, sinh đề từ ma trận, đọc đề từ PDF/Word, chấm tự luận cả ảnh viết tay |
| Nhận xét | Nhận xét học sinh, sổ chủ nhiệm, kế hoạch cho học sinh hoà nhập |
| Trợ lý | Trợ lý giáo viên, học sinh, phụ huynh, hỗ trợ kỹ thuật; hỏi đáp theo bài SGK |
| Giọng nói | Hội thoại trực tiếp, chấm phát âm |
| Quản trị | Soạn văn bản theo mẫu, chia việc từ công văn, gợi ý thực đơn |

### 3.3 Cổng gọi model [TEAM]

Khoảng 60 chỗ trong backend gọi AI qua **một hàm duy nhất**. Nhờ vậy:

- **Đổi nhà cung cấp không phải sửa từng màn.** Controller vẫn viết theo kiểu Gemini; adapter dịch tin nhắn, công cụ, schema, số token và từng mẩu stream sang Claude rồi dịch ngược lại.
- **Chọn model theo việc.** Chữ đi Claude Haiku, trợ lý hỗ trợ dùng Claude Sonnet, embedding và giọng nói trực tiếp ở lại Gemini, ảnh và đọc tiếng dùng Qwen.
- **Phân loại lỗi trước khi thử lại** (nhánh Gemini):

| Lỗi | Xử lý |
|---|---|
| 429 do quá lượt/phút | Chờ tăng dần, tổng tối đa 90 giây, rồi sang đường dự phòng |
| 429 do hết hạn mức tháng | Chuyển đường ngay, cho đường cũ nghỉ 30 phút. Chờ không có ích |
| 403 do khoá thanh toán | Chuyển đường ngay |
| 5xx, đứt mạng | Thử lại 2 lần |

- **Điểm cần nói thật:** Claude lỗi thì hệ thống **không** tự chuyển về Gemini. Đây là quyết định có chủ ý của chủ dự án.

### 3.4 Kiểm soát đầu ra

| Vấn đề | Cách xử lý |
|---|---|
| Model trả CSV hỏng | Bắt trả JSON theo schema, backend tự dựng CSV |
| JSON bị cắt giữa chừng | Cứu các dòng đã trọn vẹn |
| `\times`, `\neq` hỏng sau `JSON.parse` | `\t`, `\n` là ký tự thoát hợp lệ nên không báo lỗi; phải sửa chuỗi trước khi parse |
| Điểm lẻ hoặc vượt khung | Kẹp trong [0, điểm tối đa] và làm tròn theo 0,25 |
| Văn bản thiếu số liệu | Cấm bịa, để `[…]` cho người điền |

### 3.5 Giảm chi phí và thời gian chờ

- **Prompt caching:** phần cố định để đầu prompt, ngày giờ và dữ liệu từng người để cuối. Chỉ một dòng "hôm nay là…" ở đầu cũng làm hỏng cache của cả phần sau.
- **Cache PDF bài học** theo mã băm của model + PDF + system prompt, sống 1 giờ.
- **Nén hội thoại:** lịch sử ước vượt 50.000 token thì tóm tắt phần cũ, giữ nguyên vài tin cuối.
- **Streaming SSE:** người dùng thấy chữ sớm; có ping 15 giây giữ kết nối; đóng tab thì dừng, không trừ credit.
- **Batch API** cho việc sinh học liệu không cần ngay.

### 3.6 Log

Mỗi lượt được ghi **trước khi gọi** với trạng thái đang chạy, gọi xong mới cập nhật kết quả, lỗi gốc và thời lượng. Nếu tiến trình chết giữa chừng vẫn còn dấu vết. Sổ credit lưu mã log để tra "lần trừ này ứng với lượt AI nào".

---

## 4. Agent và multi-agent

### 4.1 Trong sản phẩm: single-agent có gọi công cụ [TEAM]

```
câu hỏi → model → đòi gọi công cụ? ──không──> trả lời
            ▲              │ có
            │              ▼
            └── kết quả ── backend kiểm quyền và chạy
```

- Trợ lý giáo viên: 11 công cụ đọc dữ liệu, tối đa 6 vòng, mỗi vòng tối đa 5 công cụ chạy song song. Lệnh gọi trùng chỉ chạy một lần. Hết vòng thì ép trả lời không công cụ.
- Trợ lý hỗ trợ: 8 công cụ, trong đó 2 công cụ chỉ **đề xuất** thao tác. Người dùng phải bấm Xác nhận, hệ thống kiểm lại điều kiện rồi mới làm; thẻ hết hạn sau 15 phút.

**Các lớp an toàn:**
1. Mã trường lấy từ phiên đăng nhập, **không bao giờ** từ tham số do model sinh ra.
2. Kết quả công cụ là dữ liệu, không phải mệnh lệnh (chống prompt injection từ nội dung học sinh nhập).
3. Che số điện thoại, CCCD, ngày sinh trước khi gửi cho model và khi trả ra (trợ lý hỗ trợ).
4. Lọc link ngoài khỏi câu trả lời, kể cả link kiểu tham chiếu và URL trần, để dữ liệu không bị tuồn ra qua ảnh hay link.
5. Giới hạn vòng, số công cụ, số lượt mỗi ngày.

### 4.2 Trong quy trình làm việc: nhiều tác tử [cần tự xác nhận vai trò]

Một đợt soạn giáo án hàng loạt đã chạy, theo ghi chép:

- 675 tiết chia thành 78 nhóm, 56 lô. Phần khó giao Sonnet, phần đơn giản giao Haiku.
- Kết quả ghi được 10.699 giáo án cho 142 giáo viên (một tiết dùng cho nhiều lớp), có lệnh hoàn tác cả đợt.
- Mô hình **điều phối – thợ – kiểm**: điều phối chia lô và giao đề bài; thợ làm song song; sau đó có script soát và người duyệt trước khi ghi DB.

Số đo ở một đợt khác: Haiku tốn khoảng 13.000 token/tiết, bài ngắn hơn Sonnet khoảng 26%.

**Lỗi thật đã gặp:**

| Lỗi | Bài học |
|---|---|
| Tác tử gõ lại đường dẫn và ghi nhầm thư mục | Đưa nguyên đường dẫn, kiểm số tệp sau mỗi đợt |
| Một nhóm sửa cả thư mục chung, làm mất bài nhóm khác | Mỗi tác tử một vùng ghi riêng |
| Độn chữ vừa khít ngưỡng độ dài | Ngưỡng máy đo được sẽ bị "lách"; cần kiểm nội dung |
| Báo "đã tự kiểm" nhưng chưa kiểm | Không tin báo cáo, tự kiểm bằng script |
| Bài ôn cuối kỳ chỉ ôn một chủ đề | Thợ không biết bối cảnh chung; điều phối phải đưa đủ |

### 4.3 Câu trả lời mẫu khi hỏi "em làm multi-agent chưa?"

> Trong sản phẩm của em thì chưa phải multi-agent, mà là single-agent có gọi công cụ, và với bài toán đó như vậy là đủ. Multi-agent em dùng ở quy trình soạn nội dung hàng loạt: một điều phối chia việc, nhiều tác tử làm song song, rồi có bước kiểm riêng.
>
> Em chỉ chọn multi-agent khi việc chia được thành phần độc lập, hoặc cần người kiểm không bị ảnh hưởng bởi người làm. Còn không thì tốn token hơn và khó tìm lỗi hơn.

Nên đọc thêm LangGraph hoặc một framework tương đương để nói được về state, checkpoint và handoff.

---

## 5. RAG: có gì và thiếu gì

**Đã có, kiểu "lấy ngữ cảnh rồi mới trả lời":**

1. **Hỏi đáp theo bài SGK [TEAM].** Biết học sinh đang ở bài nào nên gửi thẳng PDF bài đó. Không cần tìm kiếm vector.
2. **Tra hướng dẫn sử dụng [TEAM].** Khoảng 270 mục, tìm theo từ khoá: bỏ dấu, chấm điểm theo tiêu đề > nghiệp vụ > thân bài, ưu tiên cặp tiếng liền nhau vì tiếng Việt ít từ một tiếng. Không khớp rõ thì báo "chưa có hướng dẫn" chứ không đoán.
3. **Gác câu hỏi trong đề đang niêm phong [TEAM].** Đây là phần dùng embedding:

| Tầng | Cách làm | Ngưỡng |
|---|---|---|
| 1 | Trùng cụm 3 từ | ≥ 60% là chặn |
| 2 | Từ khoá có trọng số IDF | ≥ 0,45, lấy 3 ứng viên |
| 3 | Embedding 256 chiều, cosine | ≥ 0,90, hạn 1,5 giây |
| 4 | Model nhỏ phân xử trùng/không | Hạn 3,5 giây, quá hạn dùng luật dự phòng |

Ngưỡng 0,90 có từ đo thật trên 1.024 câu: câu diễn đạt lại nằm ở 0,914–0,958, câu ôn bài thường cao nhất 0,884. Rẻ và nhanh đứng trước, đắt đứng sau.

**Chưa có:** vector DB (pgvector, Qdrant), chia đoạn tài liệu, rerank, bộ đo chất lượng truy xuất.

**Nếu được yêu cầu thiết kế RAG:**

```
Tài liệu → tách chữ → chia đoạn theo mục + metadata (nguồn, quyền, phiên bản)
        → embedding → pgvector
Câu hỏi → lọc theo quyền → tìm vector + từ khoá → rerank → top 5
        → model trả lời kèm trích nguồn; thiếu căn cứ thì nói không biết
Đo:     recall@k cho truy xuất, độ bám nguồn cho câu trả lời
```

Câu hay bị hỏi là "vì sao không dùng vector DB?". Trả lời: kho hướng dẫn chỉ vài trăm mục và hỏi đáp SGK đã biết sẵn tài liệu, nên thêm vector DB là thêm hệ thống phải vận hành mà chưa có lợi. Khi tài liệu lên hàng chục nghìn đoạn và câu hỏi không biết trước thuộc đâu thì mới cần.

---

## 6. Cách tính credit [TEAM]

### 6.1 Nguyên tắc

**Thu giá cố định theo tính năng, không theo token.** Giáo viên biết trước tốn bao nhiêu; đổi lại, bên vận hành chịu rủi ro lượt dài tốn nhiều token. Rủi ro đó được giữ bằng chọn model, cache và giới hạn đầu vào.

### 6.2 Bảng credit giáo viên

| Việc | Credit |
|---|---|
| Soạn hoặc sửa giáo án | 5 |
| Soạn văn bản trường, chia việc từ công văn, gợi ý thực đơn | 5 |
| Hỏi trợ lý | 3 / lượt |
| Tạo ảnh | 3 (ảnh minh hoạ bài giảng: 1) |
| Học liệu tương tác, khung game | 2 |
| Giọng đọc | 1 |
| Sinh câu hỏi | `max(1, ceil(số câu / 10))` |
| Dàn ý slide | Bằng số slide |
| Chấm một câu tự luận bằng AI | 1 |
| Ghép thành phẩm từ template (không gọi AI) | 0 |

Ví dụ:
- 25 câu hỏi: `ceil(25/10) = 3` credit.
- Game từ vựng có khung, 5 tranh, 5 giọng đọc: `2 + 5×3 + 5×1 + 0 = 22` credit.
- AI chấm 1 câu cho 40 bài: `40 × 1 = 40` credit; bài nào AI lỗi thì không trừ.

### 6.3 Ví

```
còn lại = max(0, tổng_cấp − đã_dùng)
```

| | Giáo viên | Học sinh (dùng chung với phụ huynh) |
|---|---|---|
| Mặc định | 50 | 100 |
| Nơi lưu | DB của từng trường | DB chung |
| Giá niêm yết | 1.500đ/credit | 1.000đ/credit |

Ví học sinh: hỏi đáp 1, trợ lý 1, chấm bài viết 2, phân tích 2 (trúng cache thì miễn phí), nói chuyện trực tiếp 3/phút trả trước từng khối 5 phút = 15.

### 6.4 Khi nào thì trừ

| Kiểu | Trình tự | Vì sao |
|---|---|---|
| Giáo viên | Kiểm số dư (thiếu thì HTTP 402) → gọi AI → **thành công mới trừ** | AI lỗi thì không mất credit |
| Học sinh, việc ngắn | **Trừ trước** → gọi AI → lỗi thì hoàn | Chặn được bấm dồn |
| Học sinh, streaming | Kiểm trước → trả lời → trừ | Không biết trước có xong không |
| Giọng nói trực tiếp | Trả trước từng khối | Phiên dài, không thu được sau |

Trừ bằng **một lệnh ghi có điều kiện**, không đọc rồi mới ghi:

```js
findOneAndUpdate(
  { giao_vien_id, $expr: { $gte: [{ $subtract: ['$tong_cap', '$da_dung'] }, phi] } },
  { $inc: { da_dung: phi } }
)
```

Tương đương SQL, nên thuộc vì tin cần SQL:

```sql
UPDATE vi SET da_dung = da_dung + :phi
WHERE giao_vien_id = :id AND tong_cap - da_dung >= :phi;
-- 0 dòng bị ảnh hưởng = không đủ credit
```

**Điểm yếu nên chủ động nêu:** kiểu "kiểm trước, trừ sau" có khe hở. Ví còn 5, hai yêu cầu 5 credit đến cùng lúc thì cả hai đều qua cửa kiểm. Code hiện tại kéo ví về 0 và ghi log phần vượt, không để âm. Nếu cần chặt hơn thì **giữ chỗ trước, xong thì chốt, lỗi hoặc quá hạn thì nhả**.

### 6.5 Quỹ của trường

- Trường có quỹ `{tổng_cấp, đã_phân_bổ}`. Chia cho giáo viên theo ba bước: giữ chỗ trong quỹ → cộng ví → ghi sổ; cộng ví lỗi thì hoàn quỹ. Lỗi giữa chừng thì quỹ chỉ thiếu chứ không dư.
- **Tự chia hằng tháng là bù cho đủ mức, không cộng dồn.** Mức 50, còn 12 thì nhận 38; còn 60 thì nhận 0. Quỹ thiếu thì người còn ít nhất được chia trước.
- Chống chia trùng bằng ba lớp: dấu tháng trên từng dòng sổ, dấu tháng trên cấu hình trường, khoá theo trường có hạn 10 phút.
- Credit giáo viên tự mua thì trường không thu hồi được.

### 6.6 Quy ra tiền

| Credit giáo viên | Giá | Tính ra mỗi credit |
|---|---|---|
| 20 | 30.000đ | 1.500đ |
| 50 | 75.000đ | 1.500đ |
| 100 | 140.000đ | 1.400đ |
| 200 | 270.000đ | 1.350đ |
| 300 | 380.000đ | 1.267đ |

Giảm 5/10/15% từ mốc 100/200/300, làm tròn xuống bội 5.000đ. Chống nghịch giá: 99 credit theo niêm yết là 148.500đ, đắt hơn 100 credit, nên giá bị chặn ở 140.000đ.

Server tự tính tiền; client chỉ gửi mã gói hoặc số credit. Trong code, cửa giáo viên tự nạp **mặc định đang đóng** từ 30/08/2026, nên đừng nói "đang bán".

### 6.7 Thanh toán VNPAY: chống cộng hai lần

Nguyên tắc: **1 giao dịch thành công = 1 lần cộng credit = 1 hoá đơn.**

VNPAY có thể báo một giao dịch nhiều lần, và có ba đường cùng chốt đơn: IPN, trang quay về, job quét 5 phút. Cách chống trùng:

1. Ghi dòng sổ với `_id = mã đơn` **trước**.
2. Trùng khoá nghĩa là đã cộng rồi, trả thành công, không cộng nữa.
3. Cộng ví. Nếu lỗi thì xoá dòng sổ để lần sau thử lại.

Số tiền không khớp thì không cộng và gửi cảnh báo.

**Điểm yếu:** nếu tiến trình chết đúng giữa bước 1 và 3 thì dòng sổ đã có nhưng ví chưa cộng, lần sau lại tưởng xong. Dòng sổ khi đó còn `con_lai = null` nên có thể dò ra. Cách chắc hơn là gói hai bước trong một transaction.

---

## 7. Data pipeline

**Đọc sách giáo khoa (C#) [TEAM]:**
`PDF → ảnh từng trang → R2 → AI đọc mục lục → kiểm CSV, sai thì cho AI sửa tối đa 3 vòng → cây bài học trong MongoDB`. Mỗi bước có trạng thái nên chết giữa chừng thì biết đang ở đâu.

**Sinh học liệu hàng loạt (Python) [TEAM, tớ sửa prompt một loại]:**
Batch 1 để AI chọn loại học liệu và lập kế hoạch; batch 2 sinh nội dung theo prompt riêng từng loại, ghép vào template HTML, đẩy lên R2. Mỗi kết quả mang mã để ghép lại đúng bài.

**Nhập đề thi từ tệp [TỚ]:**
`Word/PDF/Excel → tách câu, phần, mức độ, điểm → ghép tệp đáp án → màn soát với đoạn nguồn → lưu nháp → đưa vào đề`. Phần này dùng luật phân tích, không dùng AI, vì cấu trúc đề có quy ước rõ và cần kết quả giống nhau mỗi lần. Câu máy không chắc thì vào danh sách "Cần xử lý" cho người sửa.

---

## 8. Câu chuyện để kể

### 8.1 AI gợi ý chấm tự luận [TỚ]: nên kể đầu tiên

- **Bối cảnh:** hai giám thị chấm độc lập một bài. Chấm cả bài rồi sang bài khác làm tiêu chuẩn bị lệch dần.
- **Việc làm:** chuyển sang chấm theo câu, chấm liên tiếp mọi bài của cùng một câu, bài ẩn danh. Đáp án mẫu và cách chấm đặt một lần cho mỗi câu, hai giám thị và AI dùng chung.
- **Quyết định chính:**
  - AI ghi vào **trường gợi ý riêng**, không có đường nào ghi vào điểm giám thị.
  - Chưa đặt đáp án mẫu thì không cho gọi AI.
  - Mỗi lần gọi tối đa 5 bài, màn hình gọi tiếp tới khi hết, tránh request quá lâu.
  - Kẹp điểm theo 0,25; chỉ trừ credit khi AI trả kết quả dùng được.
  - Một bài lỗi không làm hỏng cả lô.
- **Lỗi đã gặp:**
  - Bài chỉ nộp tệp Word thì AI không đọc được, nhưng vẫn chiếm chỗ trong lô 5 bài, nên gọi mãi không tiến. Sửa bằng cách loại trước khi cắt lô.
  - Giám thị sửa đáp án mẫu thì gợi ý cũ bị lạc hậu. Sửa bằng cách so thời điểm, đánh dấu và cho chấm lại.
  - Test xanh nhưng dữ liệu thật trống, vì dữ liệu giả trong test có trường mà bản ghi thật không có. Từ đó dựng dữ liệu test theo đúng hình dạng thật.
- **Kết quả:** `[ĐIỀN: số bài, số trường, thời gian tiết kiệm nếu có. Không có thì nói "đang chạy thử", đừng bịa]`

### 8.2 AI soạn sai bài vì thiếu ngữ cảnh [TỚ]

- **Hiện tượng:** bài "Bài tập cuối chương II" Toán 9 ra nội dung Hàm số bậc nhất, trong khi sách mới là phương trình và bất phương trình bậc nhất.
- **Nguyên nhân:** prompt chỉ có tên bài, môn, khối. Tên đó không xác định được nội dung nên model đoán theo sách cũ.
- **Sửa:** thêm tên sách, bài SGK và yêu cầu cần đạt. Đổi luôn khoá cache, nếu không bản sai cũ vẫn được trả lại.
- **Kiểm:** gọi model thật với prompt cũ và mới để so, chứ không chỉ chạy test.
- **Bài học:** trước khi đổi model hay viết thêm câu "đừng bịa", hãy xem model có đủ dữ kiện để đúng không.

### 8.3 Game AI sinh ra không chạy trên iPhone [TỚ]

- **Hiện tượng:** game kéo thả do AI viết chạy tốt trên máy tính, chạm trên iPhone thì không ăn.
- **Nguyên nhân:** code chỉ bắt sự kiện chuột; có game còn gọi thư viện âm thanh không được nạp.
- **Sửa:** sửa ở **prompt sinh game**, bắt buộc có xử lý chạm và cấm thư viện đó, nên mọi game sinh sau đều đúng.
- **Nói thêm nếu được hỏi:** prompt chỉ giảm lỗi. Chắc hơn là thêm bước tự động mở game trên trình duyệt giả lập cảm ứng trước khi phát hành.

### 8.4 Trang trắng dù test và build đều xanh [TỚ]

- **Hiện tượng:** một trang thi bị trắng sau khi deploy.
- **Nguyên nhân:** dùng biến trước khi khai báo trong `<script setup>`. Build không báo lỗi này.
- **Sửa:** đổi thứ tự khai báo, và từ đó thêm bước mở trang thật bằng Puppeteer, bắt lỗi trang trước khi deploy.

### 8.5 Chuyện của team, kể dạng "team em"

- Đổi nhà cung cấp AI qua một adapter mà gần như không sửa controller.
- Phân biệt hai loại 429 (quá lượt/phút và hết hạn mức tháng).

---

## 9. Lỗ hổng và cách trả lời

**React/Next.js** là yêu cầu bắt buộc nên hỏi gần như chắc chắn.

> Dự án hiện tại em dùng Vue 3. Em đã tự làm `[ĐIỀN tên dự án]` bằng Next.js để chuyển sang. Phần tư duy component, state, gọi API thì tương tự; khác nhiều nhất là React render lại theo state nên phải chú ý dependency của `useEffect`, và Next.js có Server Component.

| Vue 3 | React |
|---|---|
| `ref`, `reactive` | `useState` |
| `computed` | `useMemo`, hoặc tính thẳng khi render |
| `watch`, `onMounted` | `useEffect` |
| Pinia | Zustand, Redux Toolkit |
| `v-if`, `v-for` | `&&`, `.map()` với `key` |
| `slot` | `children` |

**SQL.** Nói rõ dự án dùng MongoDB. Ôn: JOIN, GROUP BY/HAVING, window function, index nhiều cột, `EXPLAIN`, transaction và mức cô lập, N+1.

**TypeScript.** Ôn: `interface` và `type`, generic, union và narrowing, `unknown` và `any`, `Partial`/`Pick`/`Omit`.

**Dự án nhỏ nên làm trước phỏng vấn, lấp bốn lỗ hổng cùng lúc:** Next.js + TypeScript + PostgreSQL/pgvector, hỏi đáp trên vài tài liệu công khai, có trích nguồn, có bảng token/credit, chạy bằng Docker Compose. Viết mới hoàn toàn, không lấy code hay dữ liệu công ty.

---

## 10. Câu hỏi có thể gặp

**Làm sao giảm việc AI bịa?**
Đưa đủ dữ kiện, ép định dạng, kiểm bằng code, cho phép trả lời "không biết", và để người duyệt ở việc quan trọng như điểm số.

**Đánh giá chất lượng AI thế nào?**
Bộ ca cố định có đáp án đúng, chạy lại khi đổi prompt hoặc model. Với chấm điểm thì so độ lệch với điểm giám thị. Nói thật: dự án em có nhiều script kiểm và so tay, chưa có bộ eval tự động đầy đủ.

**Chống prompt injection?**
Coi nội dung người dùng và tài liệu là dữ liệu; quyền kiểm ở backend chứ không ở prompt; hành động ghi phải có người xác nhận; lọc link đầu ra. Không có prompt nào chặn được hoàn toàn, nên phải giới hạn thiệt hại bằng quyền.

**SSE hay WebSocket?**
Chat AI chủ yếu server đẩy xuống nên SSE đủ và chạy trên HTTP thường. Hai chiều liên tục như giọng nói thì dùng WebSocket.

**Vì sao không thu theo token?**
Người dùng không hiểu token và không đoán được giá. Nhưng nên vẫn ghi token từng lượt để biết tính năng nào đang lỗ.

**Nếu 1.000 người cùng gọi AI?**
Hàng đợi, giới hạn đồng thời theo model, giới hạn theo người, cache, việc không gấp đưa sang batch, báo tiến độ. Các máy phải dùng chung trạng thái qua Redis chứ không giữ trong bộ nhớ.

**Vì sao chọn MongoDB?**
Đề thi, bài học có cấu trúc lồng nhau và thay đổi nhiều; mỗi trường một DB riêng. Đổi lại, phần tiền và credit thì SQL có ràng buộc và transaction tự nhiên hơn.

**Khi nào không nên dùng AI?**
Khi luật rõ và cần kết quả giống nhau mỗi lần, như chấm trắc nghiệm, tính tiền, tách đề theo quy ước.

**Nếu làm lại, em sửa gì?**
TypeScript cho các kiểu dữ liệu dùng chung, bộ eval cho prompt, giữ chỗ credit trước khi gọi AI, và đưa mọi khoá bí mật ra khỏi mã nguồn.

---

## 11. Câu nên hỏi lại nhà tuyển dụng

1. Sản phẩm multi-agent đang ở giai đoạn nào: thử nghiệm hay đã có người dùng?
2. Team dùng framework agent nào, hay tự viết vòng điều phối?
3. Chất lượng đầu ra của AI hiện đo bằng gì?
4. Tỉ lệ việc web app và việc AI của vị trí này?
5. "Up to 25 triệu" là gross hay net, thử việc bao lâu và hưởng bao nhiêu phần trăm?

---

## 12. Việc cần làm trước ngày phỏng vấn

- [ ] Sửa bảng ở mục 0 cho đúng phần mình làm
- [ ] Điền các chỗ `[ĐIỀN]`
- [ ] Làm dự án nhỏ ở mục 9
- [ ] Tập nói mục 1 và 8.1 thành lời, không đọc
- [ ] Tự viết lại được câu lệnh trừ credit bằng cả MongoDB và SQL
- [ ] Vẽ được sơ đồ 3.1 và vòng lặp 4.1 ra giấy
