# PHẦN 1 - PHÂN TÍCH LOGIC

## 1. Phân tích SOAP và REST trong hệ thống tài chính

### SOAP

#### Ưu điểm

- Bảo mật cao nhờ hỗ trợ WS-Security.
- Hỗ trợ transaction và đảm bảo tính toàn vẹn dữ liệu.
- Có thể sử dụng nhiều giao thức truyền tải như HTTP, SMTP hoặc FTP.
- Phù hợp với hệ thống doanh nghiệp yêu cầu độ ổn định cao.

#### Nhược điểm

- Dữ liệu XML lớn và phức tạp nên hiệu suất thấp hơn.
- Khó phát triển và bảo trì hơn REST.
- Tốc độ triển khai tính năng mới chậm.

### REST

#### Ưu điểm

- Hiệu suất cao và nhẹ hơn SOAP.
- Thường sử dụng JSON nên dữ liệu nhỏ, tốc độ xử lý nhanh.
- Dễ phát triển, dễ bảo trì.
- Phù hợp với hệ thống web và mobile hiện đại.
- Dễ mở rộng cho kiến trúc microservices.

#### Nhược điểm

- Không có chuẩn bảo mật chặt chẽ như WS-Security của SOAP.
- Không mạnh về transaction phức tạp như SOAP.

---

## 2. Đề xuất lựa chọn cho từng hệ thống

### Hệ thống Legacy Core Banking

Nên sử dụng SOAP.

Lý do:

- Đảm bảo tính toàn vẹn dữ liệu cao.
- Hỗ trợ bảo mật mạnh với WS-Security.
- Hỗ trợ distributed transactions.
- Phù hợp với môi trường tài chính yêu cầu độ tin cậy và ổn định cao.

### Hệ thống Microservices mới

Nên sử dụng REST.

Lý do:

- Hiệu suất cao.
- Dễ mở rộng khi số lượng người dùng tăng.
- Dễ phát triển và triển khai nhanh tính năng mới.
- Hoạt động tốt với ứng dụng web và mobile.

---

## 3. So sánh theo tiêu chí

### Hiệu suất

- SOAP: Chậm hơn do XML lớn.
- REST: Nhanh hơn nhờ JSON nhẹ.

### Bảo mật

- SOAP: Hỗ trợ WS-Security mạnh.
- REST: Thường dùng HTTPS, Token hoặc JWT.

### Độ phức tạp

- SOAP: Phức tạp hơn khi phát triển và bảo trì.
- REST: Đơn giản hơn.

### Khả năng phát triển

- SOAP: Chậm hơn.
- REST: Linh hoạt và phát triển nhanh.

### Khả năng tích hợp

- SOAP: Tốt với hệ thống doanh nghiệp cũ.
- REST: Tốt với hệ thống web, mobile và microservices.

# PHẦN 2 - BÁO CÁO VÀ KHUYẾN NGHỊ

## Khuyến nghị

Công ty nên sử dụng SOAP cho hệ thống Legacy Core Banking để đảm bảo bảo mật, transaction và tính toàn vẹn dữ liệu.

REST nên được sử dụng cho hệ thống Microservices mới nhằm tăng hiệu suất, khả năng mở rộng và tốc độ phát triển.

Việc kết hợp cả SOAP và REST sẽ giúp công ty vừa duy trì tính ổn định cho hệ thống cũ vừa đáp ứng nhu cầu chuyển đổi số hiện đại.

GLOSSARY

## SOAP

- Simple Object Access Protocol.
- Thường sử dụng XML.
- Có thể dùng HTTP, SMTP, FTP.
- Hỗ trợ WS-Security.
- Có thể stateful.

## REST

- Representational State Transfer.
- Thường sử dụng JSON hoặc XML.
- Chủ yếu dùng HTTP.
- Stateless.
- Dễ mở rộng và hiệu suất cao.