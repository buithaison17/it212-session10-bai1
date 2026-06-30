# Bài 1: Phân Tích & Lựa Chọn Chiến Lược Tài Liệu Hóa (SRS Checkout Flow)

---

## 1. Phương án được chọn: Phương án B

### Lý do lựa chọn

- Tối ưu khả năng giữ ngữ cảnh (context preservation)  
  Antigravity index toàn bộ workspace giúp AI hiểu được:
  - Luồng từ Controller → Service → Repository  
  - JWT Security Filter trong toàn bộ request lifecycle  
  - Quan hệ giữa các module không bị rời rạc  

- Phù hợp với bài toán “distributed logic”  
  Checkout flow không nằm trong một file nên cần phân tích xuyên lớp:
  - API layer (controller)
  - Business logic (service)
  - Data access (repository)
  - Security layer (filter)

- Hỗ trợ suy luận hệ thống (system-level reasoning)  
  Prompt yêu cầu AI đóng vai System Analyst giúp:
  - Tổng hợp luồng nghiệp vụ end-to-end
  - Sinh SRS theo chuẩn (Pre-conditions, Main flow, Exceptions)
  - Không chỉ giải thích code mà còn tái cấu trúc thành nghiệp vụ

- Giảm phụ thuộc thao tác thủ công  
  Không cần tự ghép nối logic giữa nhiều file như cách làm truyền thống

---

## 2. Phân tích rủi ro các phương án còn lại

### Phương án A (VSCode + Copilot Chat theo từng đoạn)

- Context bị phân mảnh nghiêm trọng  
  AI chỉ thấy từng đoạn code riêng lẻ, không có bức tranh tổng thể

- Dễ suy luận thiếu hoặc sai nghiệp vụ  
  Không theo dõi được toàn bộ luồng gọi giữa các layer

- Phụ thuộc nhiều vào người làm  
  Người dùng phải tự tổng hợp logic → dễ thiếu bước trong SRS

=> Không phù hợp với hệ thống có logic phân tán nhiều lớp

---

### Phương án C (copy nhiều file vào ChatGPT/Gemini)

- Giới hạn context window  
  Dễ bị cắt nội dung khi code dài

- Mất cấu trúc hệ thống  
  Không còn phân biệt rõ controller/service/repository

- Không thể điều hướng luồng request  
  AI chỉ đọc “text”, không hiểu luồng runtime

- Dễ nhiễu thông tin giữa các file  
  Dẫn đến SRS chung chung hoặc sai lệch

=> Chỉ phù hợp tác vụ nhỏ, không phù hợp phân tích hệ thống lớn

---

## 3. Kết luận

| Phương án | Khả năng hiểu hệ thống | Context đầy đủ | Chất lượng SRS | Kết luận |
|----------|------------------------|----------------|----------------|----------|
| A        | Thấp                   | Rời rạc        | Trung bình     | Không chọn |
| B        | Cao nhất               | Toàn bộ        | Tốt nhất       | Chọn |
| C        | Trung bình             | Giới hạn       | Trung bình     | Không chọn |

---

## 4. Kết luận cuối

Phương án B là tối ưu nhất vì tận dụng được khả năng phân tích toàn bộ codebase, giữ nguyên ngữ cảnh hệ thống và cho phép tổng hợp nghiệp vụ chính xác để xây dựng tài liệu SRS hoàn chỉnh cho luồng checkout.