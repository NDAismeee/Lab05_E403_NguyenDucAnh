# Vietnam Airlines NEO Chatbot — UX & AI Product Analysis

## 1. Overview

**NEO** là chatbot hỗ trợ khách hàng của Vietnam Airlines, được tích hợp trên website và Zalo, với mục tiêu:

- Tra cứu thông tin chuyến bay
- Hỗ trợ mua vé
- Giải đáp hành lý, chính sách
- Hỗ trợ khách hàng 24/7

Về mặt định vị, NEO được quảng bá như một **AI assistant** giúp người dùng tìm thông tin nhanh chóng và giảm phụ thuộc vào tổng đài.

---

## 2. Marketing vs Reality

### 2.1. Marketing promise

Từ các tài liệu marketing, NEO được giới thiệu với các khả năng như:

- Tra cứu thông tin chuyến bay nhanh chóng
- Hỗ trợ 24/7
- Giải đáp thắc mắc liên quan đến hành trình, mua vé, hành lý
- Hỗ trợ tìm kiếm giá vé và lịch bay

Điều này tạo ra kỳ vọng rằng NEO là một **AI assistant có thể hiểu câu hỏi tự nhiên và hỗ trợ người dùng theo mục tiêu cụ thể**.

### 2.2. Thực tế khi sử dụng

Sau khi dùng thử, NEO hoạt động gần hơn với một **chatbot rule-based / menu-based** hơn là một conversational AI thực thụ.

Các giới hạn chính:

- Không hiểu tốt câu hỏi mở
- Không hỗ trợ flow tìm chuyến bay theo nhu cầu
- Không gợi ý chuyến bay
- Không giữ context hội thoại
- Thường xuyên đẩy người dùng quay lại menu cố định

### 2.3. Gap chính

> Marketing định vị NEO như một AI assistant, nhưng trải nghiệm thực tế giống một menu-driven chatbot.

Đây là điểm lệch lớn nhất giữa **kỳ vọng** và **khả năng thực tế của sản phẩm**.

---

## 3. Phân tích theo framework 4 paths

## 3.1. Path 1 — Khi AI đúng

### Scenario
Người dùng hỏi đúng một intent đã được hệ thống định nghĩa sẵn, ví dụ về chính sách hành lý hoặc ưu đãi.

### Hệ thống phản hồi thế nào
- Trả lời nhanh
- Nội dung rõ ràng
- Có thể kèm liên kết tham khảo

### Đánh giá
Đây là **path mạnh nhất** của NEO vì:
- Bài toán đóng
- Nội dung có cấu trúc
- Hệ thống chỉ cần map intent → câu trả lời có sẵn

### Kết luận
NEO hoạt động tốt khi câu hỏi nằm trong vùng kiến thức FAQ rõ ràng và đúng format hệ thống mong đợi.

---

## 3.2. Path 2 — Khi AI không chắc

### Scenario
Người dùng hỏi theo cách tự nhiên, ví dụ:

- "Ngày mai có chuyến bay nào từ Hà Nội đi HCM không?"
- "Trong những ngày tới có chuyến bay nào phù hợp không?"

### Hệ thống phản hồi thế nào
Thay vì hỏi lại để làm rõ, NEO thường đưa user quay về các lựa chọn như:

- Tra cứu theo Mã đặt chỗ / Số vé
- Tra cứu theo số hiệu chuyến bay

### Vấn đề
- Không clarify intent
- Không hỗ trợ multi-step conversation
- Không đưa alternative phù hợp
- Không giúp user tiến gần hơn đến mục tiêu

### Đánh giá
Đây là **path yếu nhất** vì đây là dạng hành vi rất phổ biến của người dùng thực tế, nhưng hệ thống xử lý không tốt.

---

## 3.3. Path 3 — Khi AI sai

### Scenario
Người dùng hỏi ngoài flow cố định, ví dụ:

- "Bạn có thể gợi ý chuyến bay cho tôi không? Tôi chưa có chuyến bay."

### Hệ thống phản hồi thế nào
Thay vì hiểu đây là nhu cầu **recommendation / planning**, NEO hiểu sai thành yêu cầu tra cứu vé đã có và lại đưa user về menu:

- Mã đặt chỗ / Số vé
- Số hiệu chuyến bay

### Vấn đề
- Sai intent
- Không có cơ chế sửa lỗi rõ ràng
- Không có gợi ý giúp người dùng diễn đạt lại
- Không có recovery path tốt

### Đánh giá
Path này thuộc loại **AI sai**, và là một dạng lỗi nghiêm trọng vì nó đẩy người dùng vào loop không liên quan tới nhu cầu thật.

---

## 3.4. Path 4 — Khi user mất tin

### Scenario
Sau nhiều lần hỏi mà không đạt được mục tiêu, người dùng bắt đầu mất niềm tin vào chatbot.

### Hệ thống phản hồi thế nào
NEO có một số fallback như:
- Hotline
- Email
- Nút gặp tư vấn viên

### Điểm tốt
- Có exit path
- Có fallback sang con người

### Điểm chưa tốt
- Fallback xuất hiện khá muộn
- Không mang tính chủ động
- Không giúp người dùng tiếp tục trong cùng flow
- Cảm giác như "bị đẩy ra khỏi hệ thống"

### Đánh giá
Path này **tồn tại**, nhưng chất lượng chưa cao.

---

## 4. Path mạnh nhất và yếu nhất

### Path mạnh nhất
**Path 1 — Khi AI đúng**

Lý do:
- Hệ thống được tối ưu cho closed-world FAQ
- Câu hỏi càng gần với menu có sẵn thì trải nghiệm càng tốt

### Path yếu nhất
**Path 2 — Khi AI không chắc**

Lý do:
- Đây là dạng câu hỏi rất phổ biến ngoài thực tế
- Hệ thống không hỏi lại
- Không hướng dẫn tiếp
- Không có transition từ uncertainty sang assistance

Ngoài ra, trong case người dùng muốn **được gợi ý chuyến bay**, hệ thống còn rơi sang **Path 3 — AI sai** vì hiểu sai intent.

---

## 5. Root problem

Vấn đề cốt lõi của NEO không chỉ nằm ở AI model, mà nằm ở **cách thiết kế sản phẩm**.

### 5.1. Sai abstraction
NEO được định vị như AI assistant, nhưng cách hoạt động lại giống menu router.

### 5.2. Thiếu conversational design
- Không clarify
- Không giữ ngữ cảnh
- Không có guided flow
- Không có recommendation logic

### 5.3. Không hỗ trợ task completion
Mục tiêu thật của user thường là:
- tìm chuyến bay
- so sánh lựa chọn
- mua vé

Nhưng hệ thống chủ yếu chỉ trả lời FAQ hoặc ép user quay về menu.

---