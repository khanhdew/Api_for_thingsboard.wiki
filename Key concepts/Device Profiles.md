Là các settings chung cho nhiều device sử dụng Device Profiles. Mỗi device chỉ có một profile tại một thời điểm.

## Chi tiết của một Device profile

Mặc định Root Rule Chain xử lý tất cả các tin nhắn và sự kiện cho bất kỳ device nào. Tuy nhiên, càng nhiều loại device bạn có, Root Rule Chain càng phức tạp.

Vậy nên bạn có thể tạo một Rule Chain mới cho thiết bị của bạn. Rule Chain đó sẽ nhận được tất cả các telemetry, hoạt động của device(Active/Inactive), và sự kiện vòng đời của device(Created/Updated/Deleted).

## Queue Name

Là độ ưu tiên của device, mặc định là Main queue.

## Cấu hình Transport

Có nhiều phương thức transport như: MQTT, CoAP, LWM2M, SNMP.

### Phương thức mặc định

Phương thức măc định được xây dựng để tương thích với các phiên bản Thingsboard trước.

## Phương thức MQTT

Đây là một settings nâng cao cho MQTT. Bạn có thể tùy chỉnh MQTT topic filters cho các time-series data và attribute updates ứng với mỗi telemetry upload API và attribute update API.

MQTT có các settings sau:
- MQTT device topic filters
- Custom MQTT topic filters hỗ trợ '+' và '#' wildcard cho phép bạn kết nối tới bất kì MQTT device nào gửi một payload dùng JSON 

### Các phương thức khác...

## Alarm Rules

Device profile có thể được xác định một alarm rule.

- **Alarm Type** - loại Alarm. Đây là trường unique.
- **Create Conditions** - xác định một tiêu chuẩn khi Alarm được tạo/ cập nhật. Điều kiện đó bao gồm:
	- Mức độ nghiêm trọng - được xử dụng khi tạo/ cập nhật một alarm.
	- Key Filters - một chuỗi logic xác định attributes, telemetry values. Ví dụ  - _“(temperature < 0 OR temperature > 20) AND softwareVersion = ‘2.5.5’“_;
	- Condition Type - đơn giản, khoảng thời gian, hay lặp lại. Ví dụ, 3 lần một lúc, 5 phút 1 lần. Điều kiện đơn giản là sẽ gửi alarm mỗi lần sự kiện được kích hoạt.
	- Schedule - xác định khoản thời gian mà rule được kích hoạt.
	- Details - dựa trên giá trị telemetry hoặc attribute.
	- Clear condition - xác định tiêu chuẩn khi mà Alarm được xóa
	- Advanced settings - xác định alarm sự truyền dẫn tới các assets, customers, tenant, entities liên quan.