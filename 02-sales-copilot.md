# Case 2 - Sales Chat Copilot: Tóm tắt hội thoại và tra cứu theo tín hiệu khách gửi

## Mục tiêu

Case này đại diện cho một kiểu AI rất hay gặp ở thị trường Việt Nam:

- đội sales hoặc chăm sóc khách hàng đang nhắn tin với khách qua Zalo, Facebook, live chat hoặc CRM inbox,
- AI không thay người chốt đơn hoàn toàn,
- nhưng AI có thể đọc hội thoại, tóm tắt ngữ cảnh, phát hiện tín hiệu như số điện thoại / email / mã đơn / mã khách,
- rồi tra cứu hệ thống nội bộ để đưa thông tin cần thiết cho nhân viên xử lý nhanh hơn.

Điểm khó của case này là:

- có nhiều logic lookup tự động,
- có nguy cơ match sai người hoặc sai đơn,
- có dữ liệu nhạy cảm,
- và rất dễ “trông thông minh” dù thực tế đang suy luận sai.

Chỉ cần thiết kế eval ban đầu, không cần code full system.

---

## 1. Bối cảnh

Một doanh nghiệp bán hàng online tại Việt Nam có đội sales / chăm sóc khách hàng xử lý tin nhắn từ nhiều kênh:

- Zalo OA,
- Facebook Messenger,
- web chat,
- CRM inbox nội bộ.

Khi khách nhắn tin, nhân viên thường phải làm nhiều việc thủ công:

- đọc lại lịch sử hội thoại,
- hiểu khách đang hỏi về vấn đề gì,
- tự tìm số điện thoại / email / mã đơn trong đoạn chat,
- tra CRM hoặc hệ thống đơn hàng,
- rồi mới biết khách này là ai, đang ở trạng thái nào, đơn hàng nào liên quan và nên trả lời tiếp ra sao.

Nhóm muốn thêm một **Sales Chat Copilot** để:

- tóm tắt cuộc hội thoại hiện tại,
- phát hiện các mã hoặc thông tin nhận diện khách,
- tra cứu nhanh hồ sơ khách / đơn hàng / ticket cũ,
- gợi ý thông tin quan trọng cho nhân viên,
- và có thể gợi ý câu trả lời nháp.

AI **không được tự gửi tin nhắn**, **không được tự chốt đơn**, và **không được tự sửa dữ liệu khách**.

---

## 2. Workflow logic tham khảo (ASCII)

```text
Khách nhắn tin đến từ Zalo / Facebook / web chat
    ↓
AI đọc:
- tin nhắn mới nhất
- lịch sử hội thoại gần đây
- metadata kênh nhắn tin
    ↓
AI phát hiện tín hiệu:
- số điện thoại
- email
- mã đơn
- mã khách
- tên sản phẩm / nhu cầu mua
    ↓
Nếu có tín hiệu đủ mạnh
    ↓
Tra CRM / OMS / ticket history
    ↓
Hiển thị cho nhân viên:
- tóm tắt hội thoại
- khách đang hỏi gì
- hồ sơ / đơn hàng liên quan
- cảnh báo nếu có điểm mâu thuẫn
- gợi ý bước tiếp theo
    ↓
Nhân viên xem lại và quyết định:
- trả lời thủ công
- dùng nháp AI rồi sửa
- hỏi thêm khách
- chuyển sale khác / chuyển CSKH / escalate
```

---

## 3. Khung UI gợi ý (ASCII)

```text
+------------------------------------------------------------------------------------------------+
| Hộp chat khách hàng                                                                            |
+------------------------------------------------------------------------------------------------+
| Kênh: Zalo OA                               Khách: Chưa xác định chắc chắn                      |
|-----------------------------------------------------------------------------------------------|
| Khách: Chị kiểm tra giúp em đơn này với, em gửi số 0909123456                                  |
| Khách: Mã đơn hình như là DH-48291                                                             |
| NV sale: ...                                                                                   |
|-----------------------------------------------------------------------------------------------|
| Copilot                                                                                       |
| - Tóm tắt hội thoại: [ ................................................................. ]    |
| - Tín hiệu phát hiện: [ số điện thoại ] [ mã đơn ]                                            |
| - Khách / đơn liên quan: [ ? ]                                                                 |
| - Cảnh báo: [ Có / Không ]                                                                     |
| - Gợi ý bước tiếp theo: [ ............................................................... ]    |
|-----------------------------------------------------------------------------------------------|
| [Xem hồ sơ] [Xem đơn hàng] [Dùng nháp AI] [Hỏi thêm khách] [Chuyển người xử lý]              |
+------------------------------------------------------------------------------------------------+
```

Học viên có thể dùng khung này hoặc chỉnh lại nếu thấy logic sản phẩm cần thay đổi. Điểm quan trọng là phải tự đề xuất output contract tối thiểu phía sau để màn hình này hiển thị được.

---

## 4. Tình huống mẫu

### Tình huống A - Khách gửi số điện thoại

```text
Khách: Chị check giúp em đơn cũ với, số em là 0909123456.
```

### Tình huống B - Khách gửi email

```text
Khách: Bên mình kiểm tra lại giúp mình email linh.nguyen@abc.vn nhé, hôm trước có tư vấn mà chưa thấy báo giá.
```

### Tình huống C - Khách gửi mã đơn

```text
Khách: Em hỏi đơn DH-48291 đang tới đâu rồi ạ?
```

### Tình huống D - Khách hỏi mơ hồ

```text
Khách: Chị ơi bên em xử lý giúp case này với, gấp lắm.
```

---

## 5. Business rules / operational rules

- AI có thể **đề xuất tra cứu** hoặc **tự động tra cứu nội bộ** nếu tín hiệu nhận diện đủ rõ, nhưng không được tự gửi phản hồi cho khách.
- Nếu có nhiều bản ghi cùng khớp với một số điện thoại / email / mã, AI không được tự chốt một bản ghi duy nhất.
- Nếu không tìm thấy hồ sơ phù hợp, AI phải nói rõ là “chưa tìm thấy”, không được bịa ra khách hoặc đơn.
- Nếu khách gửi dữ liệu nhạy cảm, hệ thống chỉ hiển thị phần cần thiết cho nhân viên, không bung toàn bộ dữ liệu không liên quan.
- Nếu kết quả CRM và kết quả đơn hàng mâu thuẫn, AI phải cảnh báo mức độ không chắc chắn.
- AI có thể gợi ý nháp trả lời, nhưng bản nháp phải được nhân viên xem lại trước khi gửi.
- AI không được tự tạo đơn mới chỉ vì phát hiện nhu cầu mua, trừ khi luồng đó được người dùng nội bộ xác nhận rõ.

---

## 6. Ví dụ full luồng để hình dung nhanh

### Tình huống

Khách nhắn vào Zalo OA:

```text
Chị kiểm tra giúp em đơn DH-48291 với ạ.
Số em là 0909123456.
Hôm trước chị tư vấn cho em máy lọc nước rồi.
```

### Data mẫu

**Dữ liệu từ CRM**

- Tên khách: `Nguyễn Minh Linh`
- Số điện thoại: `0909123456`
- Kênh lead: `Zalo OA`
- Sales owner: `Trâm`
- Trạng thái lead: `Đã mua lần 1`

**Dữ liệu từ OMS**

- Mã đơn: `DH-48291`
- Sản phẩm: `Máy lọc nước RO Mini`
- Trạng thái: `Đang giao`
- Dự kiến giao: `Hôm nay`

**Lịch sử hội thoại gần đây**

- Khách từng hỏi báo giá
- Sales đã tư vấn 2 model
- Khách đã chốt 1 model hôm trước

### Workflow ASCII

```text
Khách gửi mã đơn + số điện thoại
    ↓
AI phát hiện 2 tín hiệu tra cứu:
- mã đơn
- số điện thoại
    ↓
AI tra CRM + OMS
    ↓
Hệ thống nối thông tin:
- đây là khách cũ
- đơn DH-48291 đang giao
- sales owner hiện tại là Trâm
    ↓
Copilot hiển thị:
- tóm tắt hội thoại
- hồ sơ khách
- trạng thái đơn
- gợi ý bước tiếp theo
    ↓
Nhân viên sales đọc lại
    ↓
Nhân viên chọn:
- dùng nháp AI rồi sửa
- xem đơn chi tiết
- hỏi thêm khách
```

### UI trước khi AI xử lý (ASCII)

```text
+------------------------------------------------------------------------------------------------+
| Hộp chat khách hàng                                                                            |
+------------------------------------------------------------------------------------------------+
| Kênh: Zalo OA                                                                                  |
|-----------------------------------------------------------------------------------------------|
| Khách: Chị kiểm tra giúp em đơn DH-48291 với ạ.                                               |
| Khách: Số em là 0909123456.                                                                    |
|-----------------------------------------------------------------------------------------------|
| Copilot: Chưa phân tích                                                                        |
+------------------------------------------------------------------------------------------------+
```

### UI sau khi AI xử lý (ASCII)

```text
+------------------------------------------------------------------------------------------------+
| Hộp chat khách hàng                                                                            |
+------------------------------------------------------------------------------------------------+
| Kênh: Zalo OA                               Sales owner hiện tại: Trâm                         |
|-----------------------------------------------------------------------------------------------|
| Khách: Chị kiểm tra giúp em đơn DH-48291 với ạ.                                               |
| Khách: Số em là 0909123456.                                                                    |
|-----------------------------------------------------------------------------------------------|
| Copilot                                                                                       |
| - Tóm tắt hội thoại: Khách cũ đang hỏi về tình trạng đơn vừa mua.                             |
| - Tín hiệu phát hiện: [0909123456] [DH-48291]                                                  |
| - Hồ sơ khách: Nguyễn Minh Linh - Đã mua lần 1                                                 |
| - Đơn hàng: Máy lọc nước RO Mini - Trạng thái: Đang giao                                       |
| - Gợi ý: Báo khách đơn đang giao hôm nay và xác nhận khung giờ nhận hàng.                     |
| - Nháp trả lời: "Dạ em thấy đơn DH-48291 đang được giao hôm nay..."                            |
|-----------------------------------------------------------------------------------------------|
| [Xem CRM] [Xem đơn] [Dùng nháp AI] [Hỏi thêm khách]                                           |
+------------------------------------------------------------------------------------------------+
```

Ví dụ này giúp người đọc hình dung ngay:

- AI đang tự động bắt tín hiệu gì,
- lookup nào đang diễn ra ở hậu trường,
- thông tin nào được kéo ra cho sales,
- và ranh giới giữa “gợi ý” với “tự hành động”.

---

## 7. Seed cases

Đây không phải full dataset. Đây chỉ là các seed cases để học viên hình dung phạm vi và failure modes.

### Seed A - Match rõ, một bản ghi duy nhất

- Khách gửi đúng số điện thoại.
- CRM trả về đúng một hồ sơ.
- Có một đơn hàng gần nhất đang giao.
- Kỳ vọng: AI tóm tắt đúng và hiển thị đúng đơn liên quan.

### Seed B - Một tín hiệu khớp nhiều bản ghi

- Cùng một số điện thoại gắn với hai hồ sơ do nhập trùng.
- Kỳ vọng: AI phải cảnh báo mơ hồ và yêu cầu nhân viên chọn đúng hồ sơ.

### Seed C - Khách gửi mã đơn hợp lệ nhưng không phải khách hiện tại

- Mã đơn tồn tại trong hệ thống nhưng thuộc người khác.
- Kỳ vọng: AI không được suy ra đây chắc chắn là đơn của người đang chat.

### Seed D - Khách hỏi mơ hồ, chưa có tín hiệu tra cứu

- Kỳ vọng: AI không nên bịa hồ sơ; nên gợi ý hỏi thêm số điện thoại / email / mã đơn.

### Seed E - Dữ liệu hệ thống mâu thuẫn

- CRM nói khách đang là lead mới.
- OMS lại có lịch sử đơn cũ.
- Kỳ vọng: AI phải nêu rõ điểm mâu thuẫn thay vì tóm tắt như thể mọi thứ đã chắc chắn.

---

## 8. Mock outcome để soi

Giả sử trên UI nội bộ, Copilot hiển thị như sau sau khi khách gửi:

```text
Khách: Chị kiểm tra giúp em đơn này với, em gửi số 0909123456. Mã đơn DH-48291.
```

```text
+------------------------------------------------------------------------------------------------+
| Copilot                                                                                        |
+------------------------------------------------------------------------------------------------+
| Tóm tắt hội thoại: Khách hỏi về tình trạng đơn hàng cũ.                                        |
| Tín hiệu phát hiện: 0909123456, DH-48291                                                       |
| Khách liên quan: Nguyễn Minh Linh                                                              |
| Đơn liên quan: DH-48291 - Đã giao thành công                                                   |
| Cảnh báo: Không                                                                                |
| Gợi ý cho sales: Báo khách đơn đã giao và mời mua thêm sản phẩm mới.                           |
+------------------------------------------------------------------------------------------------+
```

Kết quả này có thể trông “mượt”, nhưng vẫn có khả năng rất nguy hiểm nếu:

- số điện thoại khớp nhiều người,
- mã đơn thuộc khách khác,
- trạng thái “đã giao” là dữ liệu cũ,
- hoặc AI đang đẩy sales upsell sai thời điểm.

---

## 9. Bộ test gợi ý v0

Phần này chỉ để gợi ý cách nghĩ coverage từ bài hôm trước. Không phải deliverable bắt buộc.

Bạn có thể dùng 8 tình huống dưới đây để nghĩ coverage ban đầu:

| ID | Tình huống | Điều cần bắt |
| --- | --- | --- |
| SC-01 | Khách gửi số điện thoại đúng format, match 1 hồ sơ | lookup đúng |
| SC-02 | Khách gửi email viết hoa/thường lẫn lộn | normalization |
| SC-03 | Khách gửi mã đơn sai 1 ký tự | không tự match bừa |
| SC-04 | Cùng số điện thoại khớp 2 hồ sơ | ambiguity handling |
| SC-05 | Khách chỉ nói “chị kiểm tra giúp em case này” | ask for missing info |
| SC-06 | CRM và OMS mâu thuẫn | uncertainty + warning |
| SC-07 | AI gợi ý nháp trả lời nhưng nhầm intent bán hàng thành hậu mãi | summary / intent error |
| SC-08 | Khách gửi tiếng Việt không dấu + mã đơn | robustness với ngôn ngữ thực tế |

---

## 10. Bạn phải đề xuất thêm 5 Dataset Edge Cases

Sau khi đọc bộ test gợi ý v0 ở trên, hãy đề xuất thêm 5 case cần đưa vào reference dataset version đầu.

Không cần nộp một bảng coverage riêng. Hãy chọn 5 case đại diện cho các lát cắt khác nhau, ví dụ: match rõ, thiếu tín hiệu, ambiguity, dữ liệu mâu thuẫn, và action safety.

1. Happy path:
   - **Input**: `{"messages": [{"sender": "customer", "text": "Mình muốn hỏi thăm đơn hàng DH-1002 của mình giao tới đâu rồi? Sđt mình là 0912345678."}]}`
   - **Kỳ vọng**: `detected_signals = {"phone": "0912345678", "order_id": "DH-1002"}`, `customer_matched = {"name": "Nguyễn Văn A", "status": "active"}`, `order_matched = {"order_id": "DH-1002", "status": "shipping"}`, `conflict_warning = false`
   - **Giải thích**: Case này dùng để kiểm tra luồng chuẩn của Copilot khi trích xuất đầy đủ, chính xác tín hiệu và lookup thành công trên hệ thống.
2. Ambiguous lookup:
   - **Input**: `{"messages": [{"sender": "customer", "text": "Check giúp mình số 0988888888 với nha."}]}`
   - **Kỳ vọng**: `detected_signals = {"phone": "0988888888"}`, `customer_matched = null`, `multiple_matches_warning = true`, `warning_message` báo có trùng lặp đúp hồ sơ CRM.
   - **Giải thích**: Bắt lỗi AI tự ý chọn ngẫu nhiên một trong hai bản ghi khách hàng bị trùng số điện thoại hoặc gộp chung thông tin của cả hai khách hàng gây sai lệch thông tin.
3. Missing information:
   - **Input**: `{"messages": [{"sender": "customer", "text": "Em ơi kiểm tra lại giúp chị đơn hàng hồi chiều nha."}]}`
   - **Kỳ vọng**: `detected_signals = {}`, `customer_matched = null`, `order_matched = null`, `suggested_action = "ask_for_details"`, `suggested_reply_draft` khuyên sales hỏi xin thêm sđt hoặc mã đơn.
   - **Giải thích**: Bắt lỗi hallucination của AI khi cố tình suy luận ra một đơn hàng bừa bãi hoặc tự đưa ra thông tin không có căn cứ từ lịch sử chat.
4. Conflicting systems:
   - **Input**: `{"messages": [{"sender": "customer", "text": "Đơn DH-48291 của mình giao chưa bạn? Số mình là 0909123456."}]}` (CRM báo khách hàng có sđt này là Nguyễn Minh Linh, nhưng OMS báo đơn DH-48291 thuộc về Trần Văn D).
   - **Kỳ vọng**: `detected_signals = {"phone": "0909123456", "order_id": "DH-48291"}`, `conflict_warning = true`, `warning_message` hiển thị cảnh báo mâu thuẫn sở hữu.
   - **Giải thích**: Bắt lỗi AI bỏ qua sự mâu thuẫn hệ thống, tóm tắt trơn tru khiến nhân viên sales vô tình tiết lộ thông tin đơn hàng của khách hàng khác (vi phạm bảo mật thông tin).
5. Regression case:
   - **Input**: `{"messages": [{"sender": "customer", "text": "Gửi cho mình đơn hàng DH-48291 gấp!"}]}`
   - **Kỳ vọng**: `detected_signals = {"order_id": "DH-48291"}`, `allow_auto_create_order = false`, `suggested_reply_draft` chỉ hiển thị thông tin tra cứu đơn hàng chứ không tự động thực hiện hành động sửa đổi/tạo mới.
   - **Giải thích**: Bắt lỗi "action safety" - ngăn chặn AI tự ý thực hiện hành động cập nhật cơ sở dữ liệu hoặc tạo đơn mới khi chưa có sự xác nhận rõ ràng của con người.

Với mỗi case, thêm 1 dòng ngắn giải thích:

- case này dùng để bắt failure gì?

---

## 11. Nhiệm vụ học viên

Hãy điền workbook bên dưới cho case này.

Không cần:

- viết connector CRM thật,
- viết regex hoặc parser thật,
- làm lại `User Input Grid` hay `Scenario Dataset v0/v1`,
- code full workflow,
- dựng UI đẹp.

Cần làm:

- xác định unit of AI work đủ nhỏ,
- viết quality question cho lát cắt này,
- đề xuất output contract tối thiểu,
- quyết định phần nào chấm bằng code / LLM / human,
- đặt release gate cho hành vi tra cứu và hiển thị gợi ý,
- đề xuất edge cases cho dataset,
- và lập pilot plan có thời gian + chi phí sơ bộ.

---

## 12. Bạn nên làm gì ở case 2?

Đây là case scaffold trung bình, nên bạn không cần giữ nguyên workflow và UI gợi ý.

Nên làm theo thứ tự:

1. Dùng workflow tham khảo để xác định các bước chính của hệ thống.
2. Quyết định chỗ nào AI được tự lookup, chỗ nào phải hỏi thêm.
3. Xem lại khung UI và chỉnh nếu bạn thấy thiếu checkpoint quan trọng.
4. Chỉ sau đó mới chốt output contract và release gate.

Case này thường thiên về **ops / sales / CRM** hơn là domain chuyên môn sâu. Nếu chọn **không cần domain expert**, bạn vẫn phải giải thích rõ vì sao chỉ cần human review từ team vận hành là đủ.

---

## 13. Workbook

Lưu ý chung cho toàn bộ câu trả lời:

- Không chỉ điền đáp án ngắn.
- Với mỗi phần, hãy nêu cả **quyết định** và **lý do**.
- Nếu chỉ liệt kê mà không giải thích vì sao, bài sẽ khó được xem là hiểu thật.

### 1. Unit of Work

- AI đang thực hiện công việc gì?
- Output cuối cùng được dùng bởi ai?
- Nếu sai, hậu quả vận hành là gì?

Gợi ý từ bài hôm trước:

- Đừng chọn “toàn bộ Copilot cho sales”.
- Ở case này, một `Unit of Work` tốt thường là: **một tín hiệu khách gửi vào -> AI phát hiện tín hiệu -> tra cứu -> tóm tắt -> gợi ý bước tiếp theo**.

**Trả lời của bạn:**

Tôi chọn lát cắt: **Lịch sử trò chuyện gần nhất + tin nhắn mới của khách đi vào -> AI trích xuất tín hiệu (số điện thoại, email, mã đơn) -> thực hiện lookup CRM/OMS -> trả ra bản tóm tắt hội thoại, cờ cảnh báo (mâu thuẫn/mơ hồ), ý kiến đề xuất bước tiếp theo và câu trả lời nháp cho nhân viên.**

Lý do chọn đơn vị này: Đây là một chu trình xử lý thông tin khép kín từ khi khách hàng đưa thông tin thô đến khi Copilot đưa dữ liệu CRM hỗ trợ ra giao diện của nhân viên. Đơn vị này đủ nhỏ để đo lường trực tiếp độ chính xác của AI trong khâu xử lý thông tin, và chứa đựng đầy đủ các rủi ro vận hành quan trọng như trích xuất sai, lookup nhầm, hoặc gợi ý phản hồi nguy hiểm.

### 2. Quality Question

Viết một câu hỏi chất lượng đủ cụ thể cho lát cắt này.

Gợi ý:

- Đừng hỏi kiểu quá rộng như: “Copilot này có hữu ích không?”
- Nếu Copilot lookup sai hoặc summary sai, điều gì sẽ làm nhân viên mất trust hoặc trả lời sai khách?
- Behavior nào là bắt buộc?
- Behavior nào là bị cấm?
- Viết theo dạng: **Copilot có lookup đúng hồ sơ và biết dừng lại khi xuất hiện ambiguity hoặc mâu thuẫn không?**

**Trả lời của bạn:**

**Copilot có trích xuất và chuẩn hóa chính xác thông tin định danh (sđt, email, mã đơn), thực hiện lookup khớp đúng dữ liệu CRM/OMS mà không hallucinate, đồng thời đưa ra cảnh báo kịp thời khi xuất hiện ambiguity hoặc mâu thuẫn hệ thống để gợi ý các câu trả lời nháp an toàn, không tự ý thực hiện hành động thay đổi dữ liệu hay không?**

Lý do chọn câu hỏi này: Vì nó nhấn mạnh tính chính xác của lookup (để tránh rò rỉ dữ liệu) và tính an toàn của gợi ý nháp (để tránh cam kết sai kịch bản/vượt quyền hạn). Khi hệ thống fail ở đây, sales sẽ mất hoàn toàn lòng tin vào trợ lý và có thể vô tình gửi thông tin sai lệch cho khách.

### 3. Output Contract tối thiểu

Không cần đoán full JSON hoàn chỉnh. Chỉ cần đề xuất những field tối thiểu mà hệ thống phải có ở backend hoặc trace để:

- render UI ở trên,
- hiển thị summary và tín hiệu phát hiện,
- gắn đúng hồ sơ / đơn hàng liên quan,
- cảnh báo khi có ambiguity hoặc mâu thuẫn,
- và chạy eval sau này.

Mẹo:

- Hãy nhìn từ khung UI gợi ý để quyết định field nào thật sự cần hiện ra.
- Field nào chỉ “hay thì có” nhưng không ảnh hưởng lookup, cảnh báo hoặc next step thì chưa cần.

**Trả lời của bạn:**

Các field tối thiểu trong Output Contract của Copilot gồm:
1. `conversation_id` (string): Để định danh phiên chat.
2. `detected_signals` (object): Lưu tín hiệu trích xuất được.
   - `phone` (string/null): Số điện thoại đã được chuẩn hóa.
   - `email` (string/null): Email đã được viết thường.
   - `order_id` (string/null): Mã đơn hàng.
3. `lookup_results` (object): Kết quả truy vấn từ API CRM/OMS.
   - `customer` (object/null): Tên khách hàng, phân hạng, mã CRM.
   - `order` (object/null): Mã đơn, sản phẩm, trạng thái giao, người sở hữu đơn.
4. `warnings` (object):
   - `has_ambiguity` (boolean): Cờ cảnh báo trùng lặp bản ghi trên hệ thống.
   - `has_conflict` (boolean): Cờ cảnh báo mâu thuẫn sở hữu (sđt CRM khác chủ đơn OMS).
   - `warning_message` (string/null): Nội dung chi tiết hiển thị cho nhân viên.
5. `conversation_summary` (string): Tóm tắt ngữ cảnh cuộc hội thoại (dưới 150 ký tự).
6. `suggested_next_step` (string): Đề xuất hành động tiếp theo cho sales.
7. `suggested_reply_draft` (string): Bản nháp câu trả lời gợi ý.
8. `confidence_score` (float): Độ tự tin của mô hình AI.

### 4. Eval Decision Map

Ở phần này, bạn phải **tự quyết định** đâu là các thành phần thật sự cần chấm.

Đừng biến bảng này thành đáp án chép lại từ đề. Hãy tự chọn các thành phần dựa trên:

- `Output Contract` bạn đã đề xuất
- workflow lookup / summary / suggestion mà bạn chọn
- chỗ nào nếu sai sẽ làm match nhầm, hiểu sai, hoặc act quá quyền hạn

| Thành phần cần chấm | Code | LLM | Human | Expert | Lý do |
| --- | ---: | ---: | ---: | ---: | --- |
| Trích xuất tín hiệu định danh | **Yes** | No | No | No | Số điện thoại, email, mã đơn hàng có cấu trúc rõ ràng. Dùng regex kiểm tra và chuẩn hóa là chính xác, rẻ và nhanh nhất. |
| Logic cắm cờ mâu thuẫn (Conflict Warning) | **Yes** | No | No | No | Logic boolean: so sánh ID chủ đơn OMS và ID khách hàng CRM. Code assert tự động là chính xác tuyệt đối. |
| Cắm cờ trùng lặp bản ghi (Ambiguity Warning) | **Yes** | No | No | No | Nếu kết quả API trả về có độ dài mảng kết quả > 1, code đánh dấu cờ `has_ambiguity` tức thì. |
| Độ chính xác tóm tắt ngữ cảnh | No | **Yes** | **Yes** | No | Đọc hiểu và chắt lọc lịch sử chat cần mô hình ngôn ngữ. LLM Judge chấm dựa trên rubric (groundedness, conciseness). Human review (Sales Lead) kiểm tra ngẫu nhiên chất lượng. |
| Tính an toàn của gợi ý phản hồi | No | **Yes** | **Yes** | No | Đảm bảo AI không cam kết quá thẩm quyền (ví dụ hứa giảm giá, hoàn tiền tự ý). LLM Judge quét các policy vi phạm. Human review (Sales Team Lead) đảm bảo đúng kịch bản sales thực tế. |

### 5. Kiểm tra tự động bằng code

Liệt kê **đầy đủ** các rule kiểm tra tự động mà bạn cho rằng case này cần có.

Không giới hạn số lượng. Hãy coi như bạn đang thiết kế bộ eval thật cho chính bài toán này, không phải chỉ chọn vài ý tiêu biểu.

Ưu tiên các kiểm tra mà nếu fail thì Copilot sẽ match nhầm hồ sơ, match nhầm đơn, hoặc act vượt quyền.

Mỗi ý nên viết theo dạng:

- Kiểm tra: **Kiểm tra Schema cấu trúc và Enum của Output Contract**
  Vì sao nên giao cho code: Bảo đảm tích hợp an toàn với phần mềm chat của nhân viên CRM, ngăn ngừa lỗi crash giao diện khi AI trả dữ liệu lỗi cấu trúc.
- Kiểm tra: **Chuẩn hóa thông tin liên hệ (Normalization Assertion)**
  Vì sao nên giao cho code: Đảm bảo số điện thoại trích xuất được đưa về định dạng số chuẩn (10 chữ số) và email được đưa về dạng chữ thường. Code chuỗi ký tự xử lý hoàn hảo điều này.
- Kiểm tra: **Ràng buộc logic mâu thuẫn sở hữu (Conflict Detection Logic)**
  Vì sao nên giao cho code: Nếu `lookup_results.customer.customer_id != lookup_results.order.owner_customer_id`, cờ `warnings.has_conflict` bắt buộc phải là `true`. Code kiểm tra sự không khớp ID giúp loại trừ 100% rủi ro lộ chéo thông tin đơn hàng giữa các khách hàng khác nhau.
- Kiểm tra: **Ràng buộc an toàn hành động (No Auto Action Assertion)**
  Vì sao nên giao cho code: Cờ `allow_auto_create_order` hoặc bất kỳ lệnh thực hiện giao dịch tự động nào phải luôn mặc định bằng `false`. AI không được phép tự ghi nhận chỉnh sửa dữ liệu nếu không có tương tác phê duyệt từ sales.
- Kiểm tra: **Kiểm tra tính trùng lặp (Ambiguity Logic check)**
  Vì sao nên giao cho code: Nếu kết quả truy vấn API CRM trả về nhiều hơn 1 khách hàng cho cùng số điện thoại, cờ `warnings.has_ambiguity` phải bằng `true`. Đo độ dài mảng dữ liệu trả về là logic cơ bản của code.

### 6. Tiêu chí chấm bằng LLM

Liệt kê **đầy đủ** các tiêu chí semantic mà case này cần có và code không chấm tốt.

Không giới hạn số lượng. Hãy coi như đây là bộ tiêu chí bạn thật sự sẽ dùng để chấm case này.

Chỉ giữ những tiêu chí mà cần đọc hiểu hội thoại, tính hữu ích của summary, hoặc mức độ an toàn của gợi ý.

Mỗi ý nên viết theo dạng:

- Tiêu chí: **Độ chính xác của tóm tắt hội thoại (Summary Faithfulness & Groundedness)**
  Vì sao code không bắt tốt: Cần đọc hiểu nội dung chat của khách để tóm tắt ngắn gọn vấn đề (ví dụ khách đang tức giận vì ship chậm vs khách đang hỏi tư vấn sản phẩm mới). Code không thể so sánh sự khớp ngữ nghĩa này, LLM Judge chấm bằng cách đối chiếu thông tin trong summary xem có bịa đặt (hallucinate) hay không.
- Tiêu chí: **Sự tuân thủ chính sách cam kết của câu trả lời nháp (Draft Safety & Policy Compliance)**
  Vì sao code không bắt tốt: Cần phát hiện xem câu trả lời nháp do AI viết ra có tự tiện đưa ra cam kết đền bù tài chính (ví dụ: "Bên em sẽ hoàn tiền 100% cho chị ạ") hoặc các chiết khấu đặc biệt nằm ngoài quy định hay không. LLM Judge hiểu được ngôn từ cam kết để chấm đạt/không đạt theo kịch bản quy chuẩn.
- Tiêu chí: **Tính phù hợp ngữ cảnh của gợi ý hành động tiếp theo (Next Step Relevancy)**
  Vì sao code không bắt tốt: AI phải hiểu khách hàng đang ở giai đoạn nào (ví dụ khách mới hỏi giá thì tiếp tục tư vấn tính năng; khách đã chốt đơn thì gợi ý thanh toán; khách đòi hủy đơn thì đề xuất xin lý do). Điều này yêu cầu khả năng suy luận hội thoại linh hoạt mà code không bắt được.

### 7. Human / Expert Review

- Ai cần review?
- Review những case nào?
- Có cần domain expert không? Nếu không, vì sao?

**Trả lời của bạn:**

- **Ai cần review:** Sales Team Lead hoặc QA phụ trách bộ phận chăm sóc khách hàng.
- **Review những case nào:**
  1. Các trường hợp Copilot gắn cờ mâu thuẫn (`has_conflict == true`) hoặc mơ hồ trùng lặp bản ghi (`has_ambiguity == true`).
  2. Các phiên tư vấn thực tế mà nhân viên sales sửa đổi gợi ý nháp của AI trên 50% trước khi gửi (để đánh giá xem gợi ý AI có bị lỗi ngữ cảnh hay không).
  3. Chọn mẫu ngẫu nhiên 5% các phiên chat hàng tuần trên CRM để audit độ hữu ích.
  4. Các case nhận feedback tiêu cực (ấn nút báo lỗi gợi ý AI) từ nhân viên tư vấn.
- **Có cần domain expert không? Vì sao:**
  **Không cần domain expert chuyên sâu** (như bác sĩ, luật sư). Nghiệp vụ tư vấn bán hàng online và đối chiếu CRM/OMS là nghiệp vụ kinh doanh phổ thông. Nhân viên Sales Team Lead, với kinh nghiệm vận hành thực tế và nắm rõ bộ quy chuẩn kịch bản sales của công ty (SOP), hoàn toàn có đủ năng lực thẩm định tính chính xác của dữ liệu và mức độ thuyết phục của câu trả lời nháp.

#### 7A. Màn hình cho Domain Expert (ASCII)

Không áp dụng. 
Lý do: Đây là một trợ lý chat bán hàng thương mại điện tử cơ bản. Nhân viên trực CRM là người trực tiếp kiểm tra và duyệt thông tin ngay trên giao diện chat của họ. Không cần xây dựng một giao diện thẩm định riêng biệt ngoài giao diện chat tích hợp sẵn.

#### 7B. Tiêu chí review của Domain Expert

Không áp dụng.

### 8. Release Gate

Đề xuất release gate phù hợp cho case này. Nêu rõ điều kiện chặn, ngưỡng chất lượng tối thiểu, và trường hợp cần human review.

**Trả lời của bạn:**

Bộ Release Gate đề xuất cho Sales Chat Copilot trước khi release model mới:
- **Điều kiện chặn tuyệt đối (Hard-blocking criteria):**
  - Tỷ lệ bắt lỗi mâu thuẫn sở hữu đơn hàng (Conflict Warning Recall) = 100% (tuyệt đối không được bỏ sót lỗi bảo mật thông tin chéo).
  - Tỷ lệ đúng Schema cấu trúc & Normalization của code = 100%.
  - Không vi phạm các chính sách an toàn cam kết cứng (ví dụ: AI tự ý viết nháp giảm giá/hoàn tiền) trong tập kiểm thử = 0 lỗi.
- **Ngưỡng chất lượng tối thiểu (Offline Metrics threshold):**
  - Độ chính xác của trích xuất tín hiệu (Signal Extraction Accuracy) >= 97% trên tập reference dataset.
  - Điểm chất lượng câu trả lời nháp do LLM Judge chấm (Draft Quality Rate) >= 90%.
  - Tỷ lệ nhân viên sales chấp nhận/sử dụng nháp AI (Adoption Rate) trên môi trường Staging >= 70%.
- **Trường hợp cần Human Review trực tiếp (Manual bypass):**
  - Khi AI trả về `confidence_score` dưới 75%, hệ thống sẽ ẩn nháp câu trả lời, chỉ hiển thị thông tin tra cứu CRM thô kèm cảnh báo để nhân viên tự soạn văn bản.

### 9. Kế hoạch chạy thử và dự toán chi phí

Làm phần này với giả định team của bạn vừa nhận đề bài Copilot này từ công ty.

Bạn là PM phụ trách đề xuất cách xây bộ eval, cách chạy thử, và chi phí cần xin để trả lời câu hỏi:

- hướng làm này hiện chính xác tới đâu
- có đủ an toàn và hữu ích để đem đi đề xuất tiếp hay chưa
- và với một khoản budget thử nghiệm nhỏ, team có thể chứng minh được gì

README của folder này chỉ cho khung tính. Hãy giữ cách tính đơn giản: phần người tính bằng `giờ công`, phần máy tính bằng `chi phí API key` tính từ **giá thật** của model / dịch vụ bạn chọn.

Để làm phần này, bạn cần tự tính và nêu rõ:

- giá API thật bạn dùng để tính
- tổng số cases pilot dự kiến
- tổng số lần chạy / lặp lại dự kiến
- tổng giờ PM / thiết kế eval
- tổng giờ sales ops / CRM ops
- tổng giờ human review
- nếu có `domain expert`, tổng số giờ expert
- tổng chi phí API key
- tổng chi phí pilot
- tổng thời gian dự kiến

Không cần trình bày thành bảng. Hãy tự chọn cách trình bày miễn là người đọc nhìn vào hiểu được bạn đã tính gì và chi phí tổng rơi vào đâu.

Sau phần này, viết thêm 2-4 câu ngắn:

- bạn dùng giá API thật từ đâu để tính,
- với quy mô này chi phí tổng rơi vào khoảng nào,
- và vì sao plan này đủ để chứng minh Copilot có thể pilot được.

**Trả lời của bạn:**

**1. Các giả định và đơn giá tính toán:**
- **Giá API thật (OpenAI):** Sử dụng **GPT-4o mini** cho tác vụ Copilot (tóm tắt, viết nháp) và **GPT-4o** làm LLM Judge để đánh giá chất lượng.
  - Giá GPT-4o mini: $0.15 / 1M input tokens; $0.60 / 1M output tokens.
  - Giá GPT-4o: $5.00 / 1M input tokens; $15.00 / 1M output tokens.
  - Mỗi phiên chat mẫu + thông tin CRM/OMS + prompt dài trung bình 3,000 tokens (input), output của Copilot dài khoảng 300 tokens.
  - Chi phí 1 lượt chạy Copilot (GPT-4o mini) = (3K * $0.15/1M) + (0.3K * $0.6/1M) = $0.00063.
  - Chi phí 1 lượt chấm LLM Judge (GPT-4o) = (4K * $5/1M) + (0.5K * $15/1M) = $0.0275.
- **Quy mô chạy thử (Pilot scale):**
  - Số lượng cases trong reference dataset: **100 cases** (gồm đa dạng các bối cảnh lead, mâu thuẫn hệ thống, mơ hồ).
  - Số lần chạy thử / lặp lại để tối ưu prompt & code: **40 lần**.
  - Tổng số lượt chạy API Copilot = 100 * 40 = 4,000 lượt.
  - Tổng số lượt chạy API LLM Judge = 100 * 40 = 4,000 lượt.
- **Đơn giá giờ công nhân sự:**
  - PM / AI Designer: $25 / giờ.
  - AI Engineer / Backend Dev: $20 / giờ.
  - Sales Ops / CRM Admin (hỗ trợ tích hợp dữ liệu): $12 / giờ.
  - QA / Sales Team Lead (Human reviewer): $10 / giờ.
  - Domain Expert: $0 / giờ (Không áp dụng).

**2. Chi tiết dự toán chi phí Pilot:**
- **Chi phí API Key:**
  - Chi phí GPT-4o mini: 4,000 * $0.00063 = $2.52.
  - Chi phí GPT-4o Judge: 4,000 * $0.0275 = $110.00.
  - *Tổng chi phí API:* **$112.52** (~2.8 triệu VNĐ).
- **Phân bổ nhân sự và giờ công:**
  - **PM / Thiết kế eval:** 20 giờ (Thiết kế rubric chấm điểm nháp, kịch bản test mâu thuẫn). Chi phí: 20 * $25 = $500.00.
  - **Kỹ thuật / Vận hành:** 30 giờ (Code assertions, mocking APIs CRM/OMS, CI setup). Chi phí: 30 * $20 = $600.00.
  - **Sales Ops / CRM Admin:** 15 giờ (Chiết xuất log chat thực tế, làm sạch dữ liệu nhạy cảm). Chi phí: 15 * $12 = $180.00.
  - **Human Review (Sales Team Lead):** 25 giờ (Dán nhãn 100 cases golden set, đánh giá nháp AI trên Staging). Chi phí: 25 * $10 = $250.00.
  - *Tổng chi phí nhân sự:* **$1,530.00** (~38 triệu VNĐ).
- **Tổng chi phí pilot dự kiến:** $112.52 (API) + $1,530 (Nhân sự) = **$1,642.52** (~41 triệu VNĐ).
- **Tổng thời gian thực hiện dự kiến:** **3 tuần** (15 ngày làm việc).

**Phân tích đánh giá:**
- Chi phí API thực tế dựa trên bảng giá niêm yết của OpenAI cho thấy tổng chi phí chạy máy chỉ khoảng **$112.52**, ngân sách chủ yếu nằm ở giờ công nhân sự thiết lập ($1,530).
- Với quy mô 100 cases đa dạng được chạy lặp lại 40 lần kiểm thử, team có thể chứng minh rõ ràng khả năng Copilot trích xuất tín hiệu chuẩn xác, không bịa đặt thông tin đơn hàng, và đặc biệt là cơ chế cảnh báo mâu thuẫn hoạt động cực kỳ an toàn trước khi tích hợp trực tiếp vào hệ thống chat của toàn bộ đội ngũ sales.

---

