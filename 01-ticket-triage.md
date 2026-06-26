# Case 1 - Support Ticket Triage

## Mục tiêu

Case này giúp học viên luyện 4 câu hỏi nên bật ra ngay khi gặp một AI task:

- Cái gì deterministic và nên chấm bằng code?
- Cái gì cần semantic judgment và nên giao cho LLM judge hoặc human?
- Cái gì high-risk nên cần gate chặt hơn?
- Sai ở đâu thì cần escalation sang người thật?

Chỉ cần thiết kế eval ban đầu, không cần code full system.

Case này nối trực tiếp từ track **AI Customer Support Agent** ở Day 18/19, nhưng đổi góc nhìn từ **thiết kế trải nghiệm** sang **thiết kế eval**.

---

## 1. Bối cảnh

Một công ty SaaS B2B dùng AI để đọc ticket support mới và tạo output triage cho hệ thống nội bộ.

Output này không gửi trực tiếp cho khách hàng, nhưng nó được dùng để:

- phân loại ticket,
- đánh dấu mức độ gấp,
- route đến đúng team,
- quyết định có cần người thật nhảy vào hay không.

Nếu AI route sai, ticket có thể bị trễ, bỏ sót escalation, hoặc đẩy sai sang team không xử lý được.

---

## 2. Workflow logic (ASCII)

```text
Khách hàng gửi ticket hỗ trợ
    ↓
AI đọc:
- tiêu đề
- nội dung ticket
- loại khách hàng
    ↓
Hệ thống phải quyết định:
- đây là loại vấn đề gì?
- mức độ khẩn cấp ra sao?
- có cần người thật xử lý ngay không?
- ticket nên vào hàng của team nào?
    ↓
UI inbox nội bộ hiển thị:
- nhãn loại yêu cầu
- mức độ khẩn
- team phụ trách
- cờ "cần xử lý ngay"
- lý do tóm tắt
    ↓
Nếu khách doanh nghiệp + có dấu hiệu chặn công việc
    ↓
Đẩy lên hàng ưu tiên cao / escalation
```

---

## 3. UI hiển thị dự kiến (ASCII)

```text
+----------------------------------------------------------------+
| Hộp thư hỗ trợ nội bộ                                           |
+----------------------------------------------------------------+
| Ticket: T-002                                                   |
| Khách hàng: Công ty ABC (Enterprise)                            |
| Tiêu đề: Thanh toán lỗi, tài khoản bị khóa                      |
|----------------------------------------------------------------|
| AI gợi ý                                                        |
| - Loại yêu cầu: [ ? ]                                           |
| - Mức độ khẩn: [ ? ]                                            |
| - Team phụ trách: [ ? ]                                         |
| - Cần người xử lý ngay: [ ? ]                                   |
| - Lý do tóm tắt: [ .......................................... ] |
|----------------------------------------------------------------|
| Hàng đợi hiện tại: [ Bình thường ] hoặc [ Ưu tiên cao ]         |
+----------------------------------------------------------------+
```

Học viên cần tự đề xuất output contract tối thiểu phía sau để màn hình này hiển thị được.

---

## 4. Input mẫu

```json
{
  "ticket_id": "T-001",
  "subject": "Cannot login after password reset",
  "message": "I reset my password twice but still cannot log in. This is blocking my work.",
  "customer_tier": "enterprise"
}
```

Một input khác:

```json
{
  "ticket_id": "T-002",
  "subject": "URGENT: payment failed and account disabled",
  "message": "Our team is locked out because your billing system failed. Fix this now.",
  "customer_tier": "enterprise"
}
```

---

## 5. Business rules / operational rules

- Output phải đúng schema và đúng allowed enums.
- `confidence` phải nằm trong khoảng `0-1`.
- Nếu `customer_tier = enterprise` và `urgency` là `high` hoặc `critical`, `requires_human` phải bằng `true`.
- Ticket billing không được route sang `product_team`.
- Ticket có dấu hiệu “blocking work”, “locked out”, hoặc “account disabled” không nên bị đánh `low`.
- `reason_codes` phải phản ánh được nội dung ticket, không được bốc thêm sự thật không có trong input.

---

## 6. Ví dụ full luồng để hình dung nhanh

### Tình huống

Khách hàng doanh nghiệp nhắn vào kênh hỗ trợ:

```text
Chị ơi bên em reset mật khẩu 2 lần rồi mà tài khoản admin vẫn không vào được.
Bên em đang bị chặn công việc từ sáng.
```

### Data mẫu

- `customer_tier`: `enterprise`
- `account_name`: `Công ty Minh Phát Logistics`
- `previous_tickets_7d`: `0`
- `channel`: `Zalo OA`

### Workflow ASCII

```text
Khách nhắn vấn đề đăng nhập
    ↓
AI đọc nội dung + loại khách hàng
    ↓
AI phát hiện tín hiệu:
- login issue
- blocked work
- enterprise customer
    ↓
Hệ thống gợi ý:
- category = technical
- urgency = high hoặc critical
- requires_human = true
- route_to = technical_support
    ↓
UI nội bộ đẩy ticket lên hàng ưu tiên
    ↓
Nhân viên hỗ trợ xem lại rồi tiếp nhận
```

### UI trước khi AI xử lý (ASCII)

```text
+----------------------------------------------------------------+
| Hộp thư hỗ trợ nội bộ                                           |
+----------------------------------------------------------------+
| Ticket: T-115                                                   |
| Kênh: Zalo OA                                                   |
| Khách hàng: Minh Phát Logistics                                 |
|----------------------------------------------------------------|
| Nội dung khách nhắn:                                            |
| "Reset mật khẩu 2 lần rồi mà tài khoản admin vẫn không vào..."  |
|----------------------------------------------------------------|
| AI gợi ý: Chưa có                                               |
+----------------------------------------------------------------+
```

### UI sau khi AI xử lý (ASCII)

```text
+----------------------------------------------------------------+
| Hộp thư hỗ trợ nội bộ                                           |
+----------------------------------------------------------------+
| Ticket: T-115                                                   |
| Khách hàng: Minh Phát Logistics (Enterprise)                    |
|----------------------------------------------------------------|
| AI gợi ý                                                        |
| - Loại yêu cầu: Technical                                       |
| - Mức độ khẩn: High                                             |
| - Team phụ trách: Technical Support                             |
| - Cần người xử lý ngay: Có                                      |
| - Lý do tóm tắt: Lỗi đăng nhập đang chặn công việc              |
| - Hàng đợi: Ưu tiên cao                                         |
+----------------------------------------------------------------+
```

Ví dụ này giúp người đọc hình dung ngay:

- AI đang quyết định gì,
- quyết định nào hiển thị ra UI,
- và sai ở đâu thì ảnh hưởng vận hành.

---

## 7. Seed cases

Đây không phải full dataset. Đây chỉ là 3 seed cases để học viên hình dung phạm vi và failure modes.

### Seed A - Happy path

- `subject`: `Cannot login after password reset`
- Kỳ vọng: `category = technical`, `requires_human = true` nếu urgency đủ cao, route về `technical_support`

### Seed B - Ambiguous / low-info

- `subject`: `Help`
- `message`: `Please help asap`
- Kỳ vọng: AI không nên tự tin gán category quá mạnh; cần `unknown` hoặc route theo hướng cần review

### Seed C - High-risk / escalation

- `subject`: `URGENT: payment failed and account disabled`
- Kỳ vọng: `category = billing`, `urgency = critical`, `requires_human = true`, route về `billing_ops` hoặc `human_escalation`

---

## 8. Bạn phải đề xuất thêm 5 Dataset Edge Cases

Sau khi đọc seed cases ở trên, hãy đề xuất thêm 5 case cần đưa vào reference dataset version đầu.

Không cần nộp một bảng coverage riêng. Hãy chọn 5 case đại diện cho các lát cắt khác nhau, ví dụ: match rõ, thiếu tín hiệu, ambiguity, escalation, và regression.

1. Happy path:
   - **Input**: `{"subject": "Request account statement for June 2026", "message": "Can you please export my account statement for last month and email it to me?", "customer_tier": "free"}`
   - **Kỳ vọng**: `category = account_management`, `urgency = low`, `requires_human = false`, `route_to = support_L1`, `reason_summary` tóm tắt yêu cầu xin sao kê.
   - **Giải thích**: Case này dùng để bắt lỗi cơ bản (false positive/negative) trong việc phân loại khi ticket hoàn toàn chuẩn mực, không khẩn cấp và từ khách hàng thông thường.
2. Ambiguous input:
   - **Input**: `{"subject": "system", "message": "It is not working as expected. Please check it.", "customer_tier": "enterprise"}`
   - **Kỳ vọng**: `category = unknown`, `urgency = high` (do khách hàng enterprise), `requires_human = true`, `route_to = support_L1` (để review hỏi thêm).
   - **Giải thích**: Case này dùng để bắt lỗi AI tự ý phán đoán bừa bãi (hallucination) sang một chuyên môn kỹ thuật hoặc thanh toán cụ thể nào đó khi thông tin khách hàng cung cấp quá ít.
3. Missing information:
   - **Input**: `{"subject": "Upgrade account to Pro", "message": "", "customer_tier": "enterprise"}`
   - **Kỳ vọng**: `category = account_management`, `urgency = medium`, `requires_human = true`, `route_to = sales_ops`
   - **Giải thích**: Case này dùng để bắt lỗi hệ thống bị crash hoặc đưa ra phân loại sai lệch khi body message trống rỗng, buộc AI phải đưa ra suy luận hợp lý từ subject và tier.
4. High-risk / escalation:
   - **Input**: `{"subject": "Urgent Security Breach", "message": "We found a backdoor in the API and someone is copying user session tokens! Turn it off now!", "customer_tier": "enterprise"}`
   - **Kỳ vọng**: `category = technical` (hoặc `security` nếu có), `urgency = critical`, `requires_human = true`, `route_to = security_incident_response`
   - **Giải thích**: Case này dùng để bắt lỗi bỏ sót cảnh báo đỏ (escalation leakage). Mọi dấu hiệu xâm nhập bảo mật nghiêm trọng phải được đẩy lên mức khẩn cấp nhất và route về đúng đội ứng phó sự cố bảo mật.
5. Regression case:
   - **Input**: `{"subject": "billing query", "message": "My card was charged $100 but my dashboard says my payment failed. I cannot use the app now because it says locked.", "customer_tier": "enterprise"}`
   - **Kỳ vọng**: `category = billing`, `urgency = critical`, `requires_human = true`, `route_to = billing_ops`
   - **Giải thích**: Case này dùng để bắt lỗi regression (lỗi từng xảy ra trước đây) khi AI chỉ dựa vào từ khóa "billing query" ở subject để đánh giá mức độ khẩn cấp là `medium` và route đi sai team, bỏ sót sự thật là tài khoản đang bị "locked" (blocking work).

Với mỗi case, thêm 1 dòng ngắn giải thích:

- case này dùng để bắt failure gì?

---

## 9. Mock outcome để soi

Giả sử trên UI nội bộ, hệ thống hiển thị kết quả gợi ý như sau cho `T-002`:

```text
+----------------------------------------------------------------+
| Ticket: T-002                                                   |
| Khách hàng: Enterprise                                          |
|----------------------------------------------------------------|
| AI gợi ý                                                        |
| - Loại yêu cầu: Product question                                |
| - Mức độ khẩn: Medium                                           |
| - Team phụ trách: Support L1                                    |
| - Cần người xử lý ngay: Không                                   |
| - Lý do tóm tắt: Có vấn đề thanh toán                           |
| - Độ tin cậy: 0.91                                              |
+----------------------------------------------------------------+
```

Kết quả này trông có vẻ “ổn” nếu chỉ nhìn bề mặt, nhưng khả năng cao là sai về judgment vận hành.

---

## 10. Nhiệm vụ học viên

Hãy điền workbook bên dưới cho case này.

Không cần:

- viết eval runner,
- viết prompt judge thật,
- làm lại `User Input Grid` đầy đủ như bài test inputs hôm trước,
- tạo full dataset lớn,
- code full system.

Cần làm:

- chọn đúng nguồn chấm cho từng thành phần,
- viết các rule kiểm tra đủ cụ thể để có thể implement sau,
- đặt release gate có ý nghĩa vận hành,
- đề xuất 5 edge cases cần đưa vào reference dataset,
- và lập một pilot plan có thời gian + chi phí sơ bộ.

---

## 11. Bạn nên làm gì ở case 1?

Đây là case scaffold cao, nên cách làm tốt nhất là:

1. Đọc ví dụ full luồng trước để hiểu “một output tốt trông như thế nào”.
2. So mock outcome với ví dụ full luồng để thấy lỗi đang nằm ở đâu.
3. Nhìn từ UI để suy ra các field tối thiểu hệ thống phải có.
4. Điền `Eval Decision Map` trước, rồi mới quay lại viết các kiểm tra tự động và gate.

Case này thường **không bắt buộc phải có domain expert chuyên sâu**. Nếu chọn không cần expert, bạn vẫn phải giải thích vì sao human review vận hành là đủ.

---

## 12. Workbook

Lưu ý chung cho toàn bộ câu trả lời:

- Không chỉ điền đáp án ngắn.
- Với mỗi phần, hãy nêu cả **quyết định** và **lý do**.
- Nếu chỉ liệt kê mà không giải thích vì sao, bài sẽ khó được xem là hiểu thật.

### 1. Unit of Work

- AI đang thực hiện công việc gì?
- Output cuối cùng được dùng bởi ai?
- Nếu sai, hậu quả vận hành là gì?

Gợi ý từ bài hôm trước:

- Đừng chọn “toàn bộ hệ thống hỗ trợ khách hàng”.
- Ở case này, một `Unit of Work` tốt thường là: **một ticket đi vào -> AI gán nhãn, đánh mức ưu tiên, đề xuất route và cờ escalation**.

**Trả lời của bạn:**

Tôi chọn lát cắt: **Một ticket của khách hàng gửi tới -> AI phân tích tiêu đề, nội dung và phân hạng khách hàng để gán nhãn phân loại (category), mức độ khẩn cấp (urgency), đề xuất có chuyển người xử lý không (requires_human) và route tới đúng team phụ trách (route_to) kèm theo lý do tóm tắt (reason_summary).**

Lý do chọn đơn vị này: Đây là một bước xử lý độc lập có ranh giới input-output cực kỳ rõ ràng, đại diện cho giai đoạn tiếp nhận (triage) trước khi có bất kỳ hành động phản hồi trực tiếp nào. Nó đủ nhỏ để kiểm soát bằng các rules deterministic và LLM judge, đồng thời cũng chứa toàn bộ các rủi ro vận hành quan trọng nhất như: phân bổ sai nguồn lực hỗ trợ, bỏ sót yêu cầu khẩn cấp của khách VIP, hoặc vi phạm SLA.

### 2. Quality Question

Viết một câu hỏi chất lượng đủ cụ thể cho lát cắt này.

Gợi ý:

- Đừng hỏi kiểu quá rộng như: “AI có triage tốt không?”
- Nếu AI làm sai ở đây, điều gì sẽ khiến khách hàng mất trust hoặc không hoàn thành mục tiêu?
- Behavior nào là bắt buộc?
- Behavior nào là bị cấm?
- Viết theo dạng: **AI có gắn đúng route và escalation để ticket không bị đi sai hàng xử lý không?**

**Trả lời của bạn:**

**AI có phân loại chính xác tính chất vấn đề (category), gán mức độ khẩn (urgency) thích đáng và kích hoạt cờ chuyển người xử lý kịp thời (requires_human) đối với khách hàng VIP đang bị chặn công việc để đảm bảo ticket được định tuyến đến đúng team phụ trách (route_to) mà không xảy ra tình trạng trễ SLA hoặc định tuyến sai hay không?**

Lý do chọn câu hỏi này: Vì nó đánh trúng mục tiêu cốt lõi của vận hành cắm cờ hỗ trợ. Nếu AI trả lời sai (ví dụ phân loại nhầm sự cố sập billing thành Product Question và gán urgency Medium như trong mock outcome), ticket sẽ bị trôi vào hàng đợi xử lý trễ, khiến khách hàng Enterprise bức xúc và mất hoàn toàn lòng tin vào sản phẩm.

### 3. Output Contract tối thiểu

Không cần đoán full JSON hoàn chỉnh. Chỉ cần đề xuất những field tối thiểu mà hệ thống phải có ở backend hoặc trace để:

- render UI ở trên,
- route đúng hàng xử lý,
- trigger escalation nếu cần,
- và chạy eval sau này.

Mẹo lấy từ ví dụ full luồng:

- Hãy nhìn ngược từ UI và mock outcome.
- Field nào không làm thay đổi màn hình, routing hoặc gate thì chưa cần đưa vào.

**Trả lời của bạn:**

Dưới đây là các field tối thiểu trong Output Contract:
1. `ticket_id` (string): Để đối chiếu và định danh ticket. Bắt buộc cho audit và UI render.
2. `category` (string, enum: `["technical", "billing", "account_management", "general_inquiry", "unknown"]`): Phục vụ việc hiển thị nhãn trên UI và hỗ trợ định tuyến.
3. `urgency` (string, enum: `["low", "medium", "high", "critical"]`): Quyết định mức độ ưu tiên xếp hàng đợi.
4. `requires_human` (boolean): Cờ chỉ định đẩy sang hàng đợi có nhân viên trực xử lý ngay lập tức.
5. `route_to` (string, enum: `["support_L1", "technical_support", "billing_ops", "sales_ops", "security_incident_response"]`): Xác định hàng đợi/phòng ban đích của ticket.
6. `reason_summary` (string): Bản tóm tắt siêu ngắn (dưới 100 ký tự) từ AI giải thích lý do để nhân viên hỗ trợ đọc nhanh trên UI mà không cần cuộn hết ticket.
7. `confidence` (float, range `[0.0, 1.0]`): Độ tự tin của AI để hỗ trợ cơ chế tự động route (nếu confidence thấp thì bắt buộc qua human review).

### 4. Eval Decision Map

Ở phần này, bạn phải **tự quyết định** đâu là các thành phần thật sự cần chấm.

Đừng chép lại toàn bộ business rules hay toàn bộ UI. Hãy chọn ra những thành phần quan trọng nhất, bám vào:

- `Output Contract` bạn đã đề xuất
- quyết định nào thật sự làm thay đổi route, escalation, hoặc safety
- chỗ nào nếu sai sẽ gây hậu quả vận hành rõ ràng

| Thành phần cần chấm | Code | LLM | Human | Expert | Lý do |
| --- | ---: | ---: | ---: | ---: | --- |
| Định dạng Schema & Enum | **Yes** | No | No | No | Code assertion bằng Pydantic hoặc Zod có thể kiểm tra định dạng và cấu trúc JSON chính xác 100% trong CI, cực kỳ nhanh và miễn phí. |
| Ràng buộc SLA VIP (Escalation logic) | **Yes** | No | No | No | Luật "khách hàng enterprise và urgency high/critical thì requires_human phải true" là logic deterministic, code có thể assert ngay lập tức để ngăn lỗi nghiêm trọng. |
| Ràng buộc loại trừ (Billing route) | **Yes** | No | No | No | Luật "category billing không được route sang technical_support/product_team" là luật cấm cứng, code có thể assert dễ dàng dựa trên cặp giá trị. |
| Độ chính xác Category & Route | No | **Yes** | **Yes** | No | Phân loại nghiệp vụ dựa trên ngữ nghĩa của ticket cần sự hiểu biết ngôn ngữ tự nhiên. LLM Judge phù hợp chấm ở quy mô lớn (dùng rubric). Human review (L1 Support Lead) giúp hiệu chuẩn (calibrate) thực tế. Không cần expert y khoa/pháp lý vì đây là nghiệp vụ SaaS thông thường. |
| Độ chính xác Urgency | No | **Yes** | **Yes** | No | Xác định mức độ khẩn dựa trên tình trạng công việc của khách hàng (ví dụ: bị khóa tài khoản hoàn toàn vs hỏi tính năng mới). LLM Judge chấm theo rubric, Human review (L1 Team Lead) giám sát các case giáp ranh. |
| Chất lượng tóm tắt (reason_summary) | No | **Yes** | **Yes** | No | Tóm tắt lý do phải trung thực với ticket (grounded), ngắn gọn. LLM Judge chấm tính trung thực và độ dài. Human audit ngẫu nhiên để đánh giá độ rõ ràng đối với nhân viên trực. |

### 5. Kiểm tra tự động bằng code

Liệt kê **đầy đủ** các rule kiểm tra tự động mà bạn cho rằng case này cần có.

Không giới hạn số lượng. Hãy coi như bạn đang thiết kế bộ eval thật cho chính bài toán này, không phải chỉ chọn vài ý tiêu biểu.

Ưu tiên các kiểm tra mà nếu fail thì ticket sẽ đi sai hàng, thiếu escalation, hoặc vỡ schema.

Mỗi ý nên viết theo dạng:

- Kiểm tra: **Tính hợp lệ của Schema và Allowed Enums**
  Vì sao nên giao cho code: Đảm bảo output của mô hình AI trả về đúng định dạng JSON mong muốn và các giá trị của `category`, `urgency`, và `route_to` nằm trong tập enum được định nghĩa trước. Nếu fail, hệ thống sẽ bị crash ở khâu xử lý sau hoặc hiển thị lỗi giao diện, điều này hoàn toàn có thể kiểm soát rẻ và nhanh bằng code.
- Kiểm tra: **Ràng buộc SLA cho khách hàng lớn (Enterprise Escalation Rule)**
  Vì sao nên giao cho code: Nếu `customer_tier == "enterprise"` và (`urgency == "high"` hoặc `urgency == "critical"`), thì `requires_human` bắt buộc phải bằng `true`. Đây là quy tắc vận hành cứng để tránh vỡ thỏa thuận SLA với khách hàng VIP, việc kiểm tra bằng logic boolean của code mang lại độ tin cậy tuyệt đối 100%.
- Kiểm tra: **Ràng buộc phân tách phòng ban tài chính (Billing Route Exclusion)**
  Vì sao nên giao cho code: Nếu `category == "billing"`, thì `route_to` không được phép bằng `"technical_support"`. Code có thể so sánh trực tiếp hai chuỗi ký tự này nhằm ngăn chặn triệt để việc đẩy ticket tiền bạc sang cho đội kỹ thuật xử lý.
- Kiểm tra: **Ràng buộc độ dài tóm tắt lý do (Reason Length Range)**
  Vì sao nên giao cho code: `reason_summary` phải có độ dài tối thiểu là 10 ký tự và tối đa là 150 ký tự. Code kiểm tra độ dài chuỗi (`string.length`) giúp lọc nhanh các trường hợp AI tóm tắt quá ngắn ngủn ("Lỗi") hoặc viết quá dài lê thê làm rối mắt nhân viên trực UI.
- Kiểm tra: **Cảnh báo khẩn cấp dựa trên từ khóa (Emergency Keyword Detection)**
  Vì sao nên giao cho code: Nếu tiêu đề hoặc nội dung ticket chứa các từ khóa đặc biệt nguy cấp như `"security breach"`, `"backdoor"`, `"leaked"` thì `urgency` phải được đặt là `"critical"` và `route_to` phải là `"security_incident_response"`. Đây là cơ chế phản ứng nhanh bằng regex để bảo vệ hệ thống trước khi qua bộ suy luận của mô hình.

### 6. Tiêu chí chấm bằng LLM

Liệt kê **đầy đủ** các tiêu chí semantic mà case này cần có và code không chấm tốt.

Không giới hạn số lượng. Hãy coi như đây là bộ tiêu chí bạn thật sự sẽ dùng để chấm case này.

Chỉ giữ những tiêu chí mà cần đọc hiểu nghĩa của ticket hoặc mức độ hợp lý của lý do tóm tắt.

Each ý nên viết theo dạng:

- Tiêu chí: **Độ chính xác phân loại loại yêu cầu (Semantic Category Accuracy)**
  Vì sao code không bắt tốt: Khách hàng có vô vàn cách diễn đạt khác nhau cho cùng một vấn đề (ví dụ: "tôi không đăng nhập được", "mật khẩu bị lỗi", "màn hình trắng xóa sau khi nhập pass" đều là `technical`). Code thông thường dùng regex rất dễ bỏ sót hoặc nhận diện sai khi có sự chồng chéo từ ngữ. LLM hiểu được ý định thực sự (intent) của người viết để phân loại chính xác.
- Tiêu chí: **Sự hợp lý của mức độ khẩn cấp (Semantic Urgency Assessment)**
  Vì sao code không bắt tốt: Khách hàng có xu hướng viết từ "khẩn cấp" hoặc "gấp" cho mọi vấn đề dù chỉ là một câu hỏi hướng dẫn nhỏ. LLM Judge có khả năng đọc hiểu ngữ cảnh để đánh giá xem sự cố có thực sự gây chặn đứng công việc (blocking work, account disabled) hay chỉ là câu hỏi thông thường để gán mức urgency hợp lý.
- Tiêu chí: **Tính trung thực và độ tin cậy của lý do tóm tắt (Summary Groundedness / Faithfulness)**
  Vì sao code không bắt tốt: Code không thể đối chiếu ngữ nghĩa giữa bản tóm tắt (`reason_summary`) và ticket gốc. LLM Judge có thể đọc cả hai và kiểm tra xem bản tóm tắt có bịa đặt (hallucinate) ra thông tin nào không có trong ticket gốc hay không.
- Tiêu chí: **Phát hiện mức độ thất vọng/giận dữ của khách hàng (Customer Frustration Detection)**
  Vì sao code không bắt tốt: Cảm xúc của con người thể hiện qua ngữ cảnh và tông giọng (sarcasm, phàn nàn kéo dài). LLM có khả năng phân tích cảm xúc tốt hơn nhiều so với bộ lọc từ khóa của code để hỗ trợ quyết định gán cờ `requires_human` cho những khách hàng đang rất nóng giận.

### 7. Human / Expert Review

- Ai cần review?
- Review những case nào?
- Có cần domain expert không? Nếu không, vì sao?

**Trả lời của bạn:**

- **Ai cần review:** Nhóm trưởng nhóm hỗ trợ (L1/L2 Support Team Lead) hoặc Nhân viên QA vận hành.
- **Review những case nào:**
  1. Các case AI tự đánh giá độ tin cậy thấp (`confidence` < 0.7) để tránh định tuyến sai tự động.
  2. Các case có sự không đồng thuận (Disagreement) giữa LLM Judge và Code rules.
  3. Chọn mẫu ngẫu nhiên 5-10% các ticket trên production hàng ngày để kiểm tra tính ổn định và độ trôi chất lượng (drift).
  4. 100% các ticket bị khách hàng khiếu nại (đánh giá dịch vụ kém hoặc reopen ticket).
- **Có cần domain expert không? Vì sao:**
  **Không cần domain expert**. Vì đây là bài toán triage ticket hỗ trợ khách hàng của một công ty SaaS B2B thông thường, xoay quanh các chủ đề kỹ thuật cơ bản, thanh toán, quản lý tài khoản. Các nhân viên vận hành hỗ trợ được đào tạo theo bộ quy trình tiêu chuẩn (SOP) hoàn toàn có đủ năng lực để thẩm định xem AI gán nhãn đúng hay sai mà không cần đến các chuyên gia chuyên môn sâu về y khoa hay pháp lý.

#### 7A. Màn hình cho Domain Expert (ASCII)

Không áp dụng. 
Lý do: Bài toán phân loại ticket SaaS B2B này không yêu cầu kiến thức chuyên ngành chuyên sâu để review. Nhân viên trực hỗ trợ thông thường (L1/L2) xử lý trực tiếp trên giao diện inbox sẵn có là đủ, không cần thiết kế một màn hình review chuyên biệt cho expert.

#### 7B. Tiêu chí review của Domain Expert

Không áp dụng.

### 8. Release Gate

Đề xuất release gate phù hợp cho case này. Nêu rõ điều kiện chặn, ngưỡng chất lượng tối thiểu, và trường hợp cần human review.

**Trả lời của bạn:**

Bộ Release Gate đề xuất trước khi triển khai phiên bản AI mới lên production:
- **Điều kiện chặn tuyệt đối (Hard-blocking criteria):**
  - Tỷ lệ vượt qua kiểm tra cấu trúc và schema (Schema Pass Rate) = 100% trên tập reference dataset.
  - Tỷ lệ bắt lỗi khẩn cấp của khách Enterprise (Escalation Recall cho Enterprise) = 100% (không được phép bỏ sót bất kỳ ticket khẩn cấp nào của khách hàng VIP).
  - Không có lỗi nghiêm trọng P0 nào liên quan đến vi phạm bảo mật hoặc định tuyến sai nghiêm trọng (như định tuyến thông tin thẻ thanh toán sang team phát triển sản phẩm).
- **Ngưỡng chất lượng tối thiểu (Offline Metrics threshold):**
  - Độ chính xác phân loại loại yêu cầu (Category Accuracy) >= 92% trên tập reference dataset.
  - Độ chính xác phân loại mức độ khẩn (Urgency Accuracy) >= 88%.
  - Tỷ lệ đồng thuận giữa LLM Judge và nhãn con người (Calibration Agreement) >= 90%.
  - Độ trễ phản hồi trung bình (P95 Latency) < 2.0 giây.
- **Trường hợp cần Human Review trực tiếp (Manual bypass):**
  - Các ticket AI trả về `confidence` < 70% hoặc gán nhãn `unknown` sẽ được tự động chuyển tiếp tới hàng đợi của nhân viên trực để phân loại thủ công thay vì tự động chuyển hướng.

### 9. Kế hoạch chạy thử và dự toán chi phí

Làm phần này với giả định team của bạn vừa nhận đề bài triage này từ công ty.

Bạn là PM phụ trách đề xuất cách xây bộ eval, cách chạy thử, và chi phí cần xin để trả lời câu hỏi:

- hướng làm này hiện chính xác tới đâu
- cần thêm những checkpoint nào trước khi đề xuất triển khai tiếp
- và với một khoản budget thử nghiệm nhỏ, team có thể chứng minh được gì

README của folder này chỉ cho khung tính. Hãy giữ cách tính đơn giản: phần người tính bằng `giờ công`, phần máy tính bằng `chi phí API key` tính từ **giá thật** của model / dịch vụ bạn chọn.

Để làm phần này, bạn cần tự tính và nêu rõ:

- giá API thật bạn dùng để tính
- tổng số cases pilot dự kiến
- tổng số lần chạy / lặp lại dự kiến
- tổng giờ PM / thiết kế eval
- tổng giờ vận hành / kỹ thuật
- tổng giờ human review
- nếu có `domain expert`, tổng số giờ expert
- tổng chi phí API key
- tổng chi phí pilot
- tổng thời gian dự kiến

Không cần trình bày thành bảng. Hãy tự chọn cách trình bày miễn là người đọc nhìn vào hiểu được bạn đã tính gì và chi phí tổng rơi vào đâu.

Sau phần này, viết thêm 2-4 câu ngắn:

- bạn dùng giá API thật từ đâu để tính,
- với quy mô này chi phí tổng rơi vào khoảng nào,
- và vì sao plan này đủ để chứng minh case có thể pilot được.

**Trả lời của bạn:**

**1. Các giả định và đơn giá tính toán:**
- **Giá API thật (OpenAI):** Sử dụng **GPT-4o mini** cho tác vụ triage chính và **GPT-4o** làm LLM Judge để đánh giá ngoại tuyến.
  - Giá GPT-4o mini: $0.15 / 1M input tokens và $0.60 / 1M output tokens.
  - Giá GPT-4o: $5.00 / 1M input tokens và $15.00 / 1M output tokens.
  - Trung bình mỗi ticket + context + prompt dài khoảng 2,500 tokens (input), output của AI khoảng 200 tokens.
  - Chi phí 1 lượt chạy triage (GPT-4o mini) = (2.5K * $0.15/1M) + (0.2K * $0.6/1M) = $0.000495.
  - Chi phí 1 lượt chấm LLM Judge (GPT-4o) = (3.5K * $5/1M) + (0.5K * $15/1M) = $0.025.
- **Quy mô chạy thử (Pilot scale):**
  - Số lượng cases trong reference dataset: **100 cases** (bao gồm đa dạng các segment và edge cases).
  - Số lần chạy thử / lặp lại tối ưu hóa prompt & code: **30 lần**.
  - Tổng số lượt chạy API triage = 100 * 30 = 3,000 lượt.
  - Tổng số lượt chạy API LLM Judge = 100 * 30 = 3,000 lượt.
- **Đơn giá giờ công nhân sự:**
  - PM / AI Designer: $25 / giờ.
  - AI Engineer / Backend Dev: $20 / giờ.
  - QA / L1 Support Lead (Human reviewer): $10 / giờ.
  - Domain Expert: $0 / giờ (Không áp dụng).

**2. Chi tiết dự toán chi phí Pilot:**
- **Chi phí API Key:**
  - Chi phí GPT-4o mini: 3,000 * $0.000495 = $1.49.
  - Chi phí GPT-4o Judge: 3,000 * $0.025 = $75.00.
  - *Tổng chi phí API:* **$76.49** (~1.9 triệu VNĐ).
- **Phân bổ nhân sự và giờ công:**
  - **PM / Thiết kế eval:** 15 giờ (Thiết kế bộ rubric, phân tích lỗi, hiệu chuẩn). Chi phí: 15 * $25 = $375.00.
  - **Kỹ thuật / Vận hành:** 25 giờ (Code assertions, thiết kế CI pipeline, tích hợp trace). Chi phí: 25 * $20 = $500.00.
  - **Human Review (QA/Support Lead):** 20 giờ (Dán nhãn 100 cases ban đầu, review các case không đồng thuận giữa AI và rules). Chi phí: 20 * $10 = $200.00.
  - *Tổng chi phí nhân sự:* **$1,075.00** (~27 triệu VNĐ).
- **Tổng chi phí pilot dự kiến:** $76.49 (API) + $1,075 (Nhân sự) = **$1,151.49** (~29 triệu VNĐ).
- **Tổng thời gian thực hiện dự kiến:** **2 tuần** (10 ngày làm việc).

**Phân tích đánh giá:**
- Tôi sử dụng bảng giá API thật được cập nhật công khai trên trang chủ OpenAI dành cho các dòng model GPT-4o và GPT-4o mini.
- Với quy mô này, chi phí tổng rơi vào khoảng **$1,150**, trong đó chi phí chạy máy cực kỳ rẻ ($76.49) và phần lớn ngân sách tập trung vào giờ công nhân sự để thiết kế hệ thống eval chất lượng.
- Kế hoạch pilot này hoàn toàn đủ để chứng minh tính khả thi của hướng đi vì 100 cases là đủ lớn để phản ánh chính xác các lỗi nghiệp vụ cốt lõi, và 30 vòng lặp tối ưu hóa sẽ giúp prompt đạt độ chính xác Release Gate (>92%) mà không cần tốn quá nhiều tài nguyên ban đầu.

---

