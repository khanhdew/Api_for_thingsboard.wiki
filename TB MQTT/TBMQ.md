**TBMQ** là một MQTT broker mã nguồn mở. Có khả năng xử lý hơn 4M kết nối, hỗ trợ ít nhất 3M tin nhắn mỗi giây trên từng node.

## Tính năng
- Các tính năng của một broker bình thường
- Hỗ trợ xác thực chứng chỉ X.509 
- Quản lý session và tin nhắn 
- Đa node cluster
- Access control dựa trên client ID, username hay chứng chỉ X.509 
- Truy vấn REST

### Cấu trúc

TBMQ được thiết kế để:
- **scalable**: nền tảng có thể mở rộng và xây dựng theo hướng mã nguồn mở
- **fault-tolerant**: không có duy nhất một điểm lỗi nào và mọi node trong cụm đều giống hệt nhau, đảm bảo tính sẵn sàng cao và khả năng chịu lỗi
- **robust and efficient**: phụ thuộc vào từng use case, mỗi node có thể xử lý hàng triệu clients và hàng nghìn tin nhắn mỗi giây, tạo nên hiệu quả cao
- **durable**: broker đảm bảo dữ liệu, ngăn ngừa mất dữ liệu


