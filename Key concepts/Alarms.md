Thingsboard hỗ trợ khả năng tạo và quản lý các alarms liên quan đến entities như: devices, assets, customers,... Alarms hỗ trợ giải quyết các vấn đề, ngăn chặn các khả năng gây ra hậu quả tiêu cực.

## Main concepts

### Originator

Alarm originator là một entity gây ra bởi alarm. Ví dụ, "Device A" là nguồn khởi tạo của alarm nếu Thingsboard nhận được một giá trị nhiệt độ vượt qua giá trị đã được xác định, và nó sẽ tạo một alarm "High Temperature".

### Type

Alarm type giúp xác định nguyên nhân của alarm. Được tạo khi tạo một alarm rule.

### Severity

Mỗi alarm có một mức độ, nó có thể là **Critical**, **Major**, **Minor**, **Warning**, hay **Indeterminate** được sắp xếp theo mức độ giảm dần.

### Status

Alarms trong Thingsboard có thể active hoặc cleared. Hệ thống có thể tự động xóa một alarm nếu gặp điều kiện đã được xác định trước, dù đặt điều kiện của Alarm là tùy chọn.

Có 4 loại alarm status:
- **Active unacknowledged (ACTIVE_UNACK)** - alarm chưa bị xóa và chưa được gán cho user
- **Active acknowledged (ACTIVE_ACK)** - alarm chưa bị xóa nhưng đã được gán cho user
- **Cleared unacknowledged (CLEARED_UNACK)** - alarm đã bị xóa nhưng chưa được gán
- **Cleared acknowledged (CLEARED_ACK)** - alarm đã bị xóa và được gán

### Alarm uniqueness

Thingsboard được phân biệt alarm với các thuộc tính trên.

### Alarm timing details

Alarm có thời gian bắt đầu và thời gian khởi tạo. Thời gian bắt đầu được xác định bởi thời điểm alarm đầu tiên được xảy ra, trong khi đó thời gian tạo alarm lại liên quan đến thời điểm Thingsboard nhận telemetry từ thiết bị và xử lý nó.

### Assignee

Bạn có thể gán alarm cho một user cụ thể để họ có thể hành động với alarm đó.
	



