Thingsboard hỗ trợ khả năng gán các attributes tới các entities và quản lý các attributes này. Những attributes đó được lưu trong database và có thể được sử dụng để trực quan hóa dữ liệu và xử lý dữ liệu.

Attributes được coi là các cặp key-value. Sự linh hoạt và đơn giản của các cặp này cho phép dễ dàng và liền mạch trong tích hợp các thiết bị IoT trên thị thường. Key luôn là một string mà đơn giản là tên của attribute, trong khi giá trị attribute có thể là string, boolean, double, integer hay JSON.

## Attribute names

Bạn có thể tự định nghĩa attribute name. Ví dụ: attrName. 

## Attribute types

Có ba loại attributes như:

### Server-side attributes

Loại attribute này hỗ trợ hầu hết bất kỳ các entity trong nền tảng: Device, Asset, Customer,... Server-side attributes là những thứ bạn có thể cấu hình thông qua Administrator UI hay REST API. Firmware của thiết bị không thể truy cập vào server-side attribute.

![](assets/img/server-side-attributes.svg)

### Administration UI

Để xem các attributes một cách trực quan bạn có thể xem tại Adminstration UI.

### REST API

Ta cũng có thể lấy các attributes qua các phương thức REST API.

Trước hết, ta cần phải lấy được JWT Token bằng cách
```bash
curl -X POST --header 'Content-Type: application/json' --header 'Accept: application/json' -d '{"username":"tenant@thingsboard.org", "password":"tenant"}' 'http://THINGSBOARD_URL/api/auth/login'
```

Sau đó để thêm các attribute bằng cách 
```bash
curl -v 'https://thingsboard.cloud/api/plugins/telemetry/DEVICE/ad17c410-914c-11eb-af0c-d5862211a5f6/SERVER_SCOPE' \
-H 'x-authorization: Bearer $YOUR_JWT_TOKEN_HERE' \
-H 'content-type: application/json' \
--data-raw '{"newAttributeName":"newAttributeValue"}'
```

Tương tự như vậy bạn có thể lấy tất cả các server-side attributes bằng cách
```bash
curl -v -X GET 'https://thingsboard.cloud/api/plugins/telemetry/DEVICE/ad17c410-914c-11eb-af0c-d5862211a5f6/values/attributes/SERVER_SCOPE' \
  -H 'x-authorization: Bearer $YOUR_JWT_TOKEN_HERE' \
  -H 'content-type: application/json'
```

Và output cùa câu lệnh trên bạn sẽ nhận được là 
```JSON
[
    {
        "lastUpdateTs": 1617633139380,
        "key": "newAttributeName",
        "value": "newAttributeValue"
    }
]
```
