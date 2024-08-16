Thingsboard hỗ trợ một loạt các tính năng liên time-series data:
- **Collect** - thu thập dữ liệu từ thiết bị sử dụng nhiều giao thức.
- **Store** - lưu trữ time series data trong SQL và NoSQL databases.
- **Query** - truy xuất dữ liệu mới nhất hay trong một khoảng thời gian.
- **Subscribe** - đăng ký đến WebSockets để lấy được dữ liệu mới nhất cho việc trực quan hóa hay thống kê theo thời gian thực.
- **Visualize** - trực quan hóa dữ liệu theo thời gian sử dụng các widgets và dashboards.
- **Filter and analyze** - lọc và phân tích dữ liệu sử dụng Rule Engine.
- **Generate** - tạo các alarms dựa trên dữ liệu được thu thập.
- **Forward** - chuyển hướng dữ liệu tới các hệ thống bên ngoài sử dụng External Rule Nodes.

## Data points

Thingsboard xử lý time-series data như một cặp key-value với mốc thời gian. Ta có thể gọi một cặp key-value với mốc thời gian là **data point**. Sự linh hoạt và đơn giản của key-value format là tích hợp dễ dàng và liền mạch giữa hầu hết cách thiết bị IoT trên thị trường. Key luôn là một string và cơ bản là một tên của một data point key, và giá trị có thể là string, boolean, double, integer hay JSON.

Ví dụ như:
```JSON
{
 "temperature": 42.2, 
 "humidity": 70,
 "hvacEnabled": true,
 "hvacState": "IDLE",
 "configuration": {
    "someNumber": 42,
    "someArray": [1,2,3],
    "someNestedObject": {"key": "value"}
 }
}
```

## Time-series data upload API

Bạn có thể sử dụng các giao thức truyền thông có sẵn trong Thingsboard như:
- MQTT API
- CoAP
- HTTP API
- LwM2M API

## Trực quan hóa dữ liệu

Giả sử ta đã đẩy time-series tới Thingsboard. Bạn có thể sử dụng nó trong dashboard. Ta có thể dùng các widgets để trực quan hóa những dữ liệu mới nhất hay dữ liệu thời gian thực.

## Data storage

Quản trị hệ thống có thể cấu hình Thingsboard để lưu lại dữ liệu time-series trong SQL hay NoSQL databases. SQL được khuyến khích cho những môi trường nhỏ với 5000 data points từng giây. Lưu trữ trong Cassandra được sử dụng khi hệ thống của bạn có yêu cầu cao hơn.

## Data retention

## Data durability

Thiết bị gửi tin nhắn với time-series data tới Thingsboard sẽ nhận xác nhận mỗi lần tin nhắn được lưu thành chông trong Rule Engine Queue mà được cấu hình cho các thiết bị cụ thể. 

## Rule Engine 

Rule Engine đảm nhiệm việc xử lý tất cả các dữ liệu và sự kiện. Bạn có thể tìm hình dung được nhiều trường hợp như sau:

**Tạo các alarms dựa trên các biểu thức logic với các giá trị của attributes**

Sử dụng alarm rules để cấu hình các điều kiện phổ biến qua UI và sử dụng các **filter nodes** để cấu hình nhiều use cases cụ thể thông qua JS functions.

## Truy vấn dữ liệu REST API

Để lấy tất cả time-series cho một loại entity cụ thể ta sẽ sử dụng GET tới URL sau:
```
http(s)://host:port/api/plugins/telemetry/{entityType}/{entityId}/keys/timeseries
```

Ví dụ:
```bash
curl -v -X GET http://localhost:8080/api/plugins/telemetry/DEVICE/ac8e6020-ae99-11e6-b9bd-2b15845ada4e/keys/timeseries \
--header "Content-Type:application/json" \
--header "X-Authorization: $JWT_TOKEN"
```

Để lấy dữ liệu mới nhất của một entity cụ thể gửi GET tới URL sau:
```
http(s)://host:port/api/plugins/telemetry/{entityType}/{entityId}/values/timeseries?keys=key1,key2,key3
```

Ví dụ:
```bash
curl -v -X GET http://localhost:8080/api/plugins/telemetry/DEVICE/ac8e6020-ae99-11e6-b9bd-2b15845ada4e/values/timeseries?keys=gas,temperature \
--header "Content-Type:application/json" \
--header "X-Authorization: $JWT_TOKEN"
```

Để lấy dữ liệu trong một khoảng thời gian cụ thể ta gửi GET tới URL sau:
```
http(s)://host:port/api/plugins/telemetry/{entityType}/{entityId}/values/timeseries?keys=key1,key2,key3&startTs=1479735870785&endTs=1479735871858&interval=60000&limit=100&agg=AVG
```

Trong đó:
- keys - là các key
- startTs - thời gian bắt đầu
- endTs - thời gian kết thúc
- interval - khoảng
- agg - là một trong những hàm MIN, MAX, AVG, SUM, COUNT, NONE.
- limit - số lượng data points tối đa hoặc một khoảng để xử lý 

Ví dụ:
```bash
curl -v -X GET "http://localhost:8080/api/plugins/telemetry/DEVICE/ac8e6020-ae99-11e6-b9bd-2b15845ada4e/values/timeseries?keys=gas,temperature&startTs=1479735870785&endTs=1479735871858&interval=60000&limit=100&agg=AVG" \
--header "Content-Type:application/json" \
--header "X-Authorization: $JWT_TOKEN"
```

## WebSocket API

WebSockets được sử dụng bởi Thingsboard Web UI. Bạn có thể mở kết nối WebSocket connection tới một dịch vụ telemetry sử dụng URL sau:
```
ws(s)://host:port/api/ws
```

Khi bạn đã kết nối, bạn cần xác thực session trong 10 giây với command:
```JSON
{
  "authCmd": {
    "cmdId": 0,
    "token": "$JWT_TOKEN"
  }
}
```

Sau đó bạn có thể gửi các subscription commands và nhận subscription updates trong đó:
- **cmdId** - command id duy nhất (trong một kết nối WebSocket tương ứng)
- **entityType** - loại entity duy nhất. Hỗ trợ nhiều loại entities như: TENANT, CUSTOMER, USER, DASHBOARD, ASSET, DEVICE, ALARM
- **entityID** - mã định danh thực thể duy nhất
- **keys** - một list các data keys
- **timeWindow** - khoảng thời gian để fetch cho time-series subscriptions(tính bằng miliseconds). Dữ liệu sẽ đươc fetch trong khoảng **[now()-timeWindow, now()]**
- **startTs** - thời gian bắt đầu 
- **endTs** - thời gian kết thúc

Ví dụ:
```JSON
{
	entityType: "DEVICE",
	entityId: entityId,
	scope: "LATEST_TELEMETRY",
	cmdId: 10,
	type: "TIMESERIES"
}
```
