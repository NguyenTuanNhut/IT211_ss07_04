# PHÂN TÍCH CHIẾN LƯỢC XỬ LÝ NGOẠI LỆ

## 1. Bài toán thực tế

Hệ thống cần xử lý đồng thời 2 yêu cầu:

### Đối với Client (Frontend)

API phải trả JSON chuẩn:

```json id="x6a5n3"
{
  "status": 404,
  "message": "Không tìm thấy"
}
```

Không được để lộ:

* StackTrace
* tên class
* đường dẫn source code
* thông tin nội bộ hệ thống

---

### Đối với nội bộ hệ thống

Phải:

* ghi log chi tiết lỗi
* phục vụ debug
* phục vụ audit
* không làm rác tầng Service

---

# 2. So sánh @RestControllerAdvice và @AfterThrowing

| Tiêu chí                   | @RestControllerAdvice     | @AfterThrowing                  |
| -------------------------- | ------------------------- | ------------------------------- |
| Mục đích chính             | Xử lý HTTP Response lỗi   | Audit/AOP logging               |
| Phạm vi hoạt động          | Tầng Web/Controller       | Tầng Service hoặc toàn hệ thống |
| Can thiệp JSON Response    | Rất mạnh                  | Không phù hợp                   |
| Tùy biến HTTP Status       | Có                        | Không                           |
| Ghi log ngầm               | Có thể nhưng không tối ưu | Rất phù hợp                     |
| Tách biệt concern          | Tốt cho Web concern       | Tốt cho logging concern         |
| Ẩn StackTrace khỏi client  | Rất phù hợp               | Không trực tiếp                 |
| Theo dõi lỗi nội bộ        | Hạn chế                   | Rất mạnh                        |
| Làm sạch tầng Service      | Có                        | Có                              |
| Phù hợp cho audit/security | Trung bình                | Rất tốt                         |

---

# 3. Phân tích sâu

## @RestControllerAdvice

### Vai trò

Đóng vai trò:

* Global Exception Handler
* chuẩn hóa HTTP response

Ví dụ:

```json id="9m7k2a"
{
  "status": 404,
  "message": "Không tìm thấy khóa học"
}
```

### Điểm mạnh

* Kiểm soát cấu trúc JSON
* Trả đúng HTTP status
* Ẩn thông tin nhạy cảm
* Giúp frontend dễ xử lý

### Điểm yếu

Không mạnh về:

* audit log
* logging ngầm theo service flow

---

## @AfterThrowing

### Vai trò

Lắng nghe exception sau khi method bị lỗi.

### Điểm mạnh

* Ghi log ngầm
* Theo dõi lỗi toàn hệ thống
* Không làm rác business logic
* Có thể log:

  * tên method
  * tham số
  * stack trace
  * thời gian

### Điểm yếu

Không thể:

* tùy biến JSON response
* trả HTTP status trực tiếp

---

# 4. Kết luận lựa chọn

## Dùng @RestControllerAdvice để:

* xử lý HTTP response
* chuẩn hóa JSON lỗi
* ẩn thông tin nội bộ

---

## Dùng @AfterThrowing để:

* ghi log bí mật
* audit lỗi hệ thống
* debug nội bộ

---

# 5. Kiến trúc tối ưu

Client
↓
Controller
↓
Service
↓ (Exception xảy ra)
@AfterThrowing ghi log nội bộ
↓
@RestControllerAdvice trả JSON chuẩn cho frontend

Kiến trúc này giúp:

* tách biệt trách nhiệm rõ ràng
* bảo mật hệ thống
* dễ bảo trì
* không làm bẩn business logic
