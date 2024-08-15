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

Tương tự bạn có thể sử dụng Java hay Python REST clients.

## Share attributes

Loại attributes này chỉ có trên Devices. Giống như server-side attributes nhưng có một sự khác biệt lớn. Firmware/application của một thiết bị có thể **yêu cầu** giá trị của share attributes hay subscribe đến những cập nhật của attributes. 

![](assets/img/shared-attributes.svg)

### REST API

Và tương tự như server-side để có thể truy cập và quản lý thì bạn có thể gửi POST request tới URL này:
```
https://$YOUR_THINGSBOARD_HOST/api/plugins/telemetry/$ENTITY_TYPE/$ENTITY_ID/SHARED_SCOPE
```

### API cho device firmware hay applications
- yêu cầu shared attributes từ server: [MQTT API](https://thingsboard.io/docs/reference/mqtt-api/#request-attribute-values-from-the-server), [CoAP API](https://thingsboard.io/docs/reference/coap-api/#request-attribute-values-from-the-server), [HTTP API](https://thingsboard.io/docs/reference/http-api/#request-attribute-values-from-the-server), [LwM2M API](https://thingsboard.io/docs/reference/lwm2m-api/#attributes-api);
- subscribe tới những updates của attribute tới server: [MQTT API](https://thingsboard.io/docs/reference/mqtt-api/#subscribe-to-attribute-updates-from-the-server), [CoAP API](https://thingsboard.io/docs/reference/coap-api/#subscribe-to-attribute-updates-from-the-server), [HTTP API](https://thingsboard.io/docs/reference/http-api/#subscribe-to-attribute-updates-from-the-server), [LwM2M API](https://thingsboard.io/docs/reference/lwm2m-api/#attributes-api);.

## Client-side attributes

Loại attributes này chỉ có trên Devices. Được sử dụng để báo cáo nhiều loại semi-static data từ Device(Client) tới Thingsboard(Server). Giống như **shared attributes**, nhưng lại có một sự khác biệt lớn. Firmware/application của một thiết bị có thể **gửi** giá trị của share attributes hay subscribe đến những cập nhật của attributes. 

![](assets/img/client-side-attributes.svg)

### Lấy client-side attributes thông qua REST API

Tương tự như những loại attributes trên ta có thể gửi GET request đến URL sau:
```
https://$YOUR_THINGSBOARD_HOST/api/plugins/telemetry/$ENTITY_TYPE/$ENTITY_ID/CLIENT_SCOPE
```

### API cho device firmware hay applications
- yêu cầu shared attributes từ server: [MQTT API](https://thingsboard.io/docs/reference/mqtt-api/#publish-attribute-update-to-the-server), [CoAP API](https://thingsboard.io/docs/reference/coap-api/#publish-attribute-update-to-the-server), [HTTP API](https://thingsboard.io/docs/reference/http-api/#publish-attribute-update-to-the-server);
- subscribe tới những updates của attribute tới server: [MQTT API](https://thingsboard.io/docs/reference/mqtt-api/#request-attribute-values-from-the-server), [CoAP API](https://thingsboard.io/docs/reference/coap-api/#request-attribute-values-from-the-server), [HTTP API](https://thingsboard.io/docs/reference/http-api/#request-attribute-values-from-the-server).

## Attributes persistence

Thingsboard lưu trữ giá trị mới nhất của attribute và lần thay đổi gần nhất trong SQL database. Điều này cho phép sử dụng [entity filters](https://thingsboard.io/docs/user-guide/dashboards/#entity-filters) trong dashboard. Những thay đổi của attributes do user khởi tạo được ghi lại trong [audit logs](https://thingsboard.io/docs/user-guide/audit-log/).

## Trực quan hóa dữ liệu

Việc trực quan hóa dữ liệu sẽ diễn ra trong các widgets của dashboard.

## Rule Engine

Rule Engine đảm nhiệm việc xử lý tất cả các dữ liệu và sự kiện. Bạn có thể tìm hình dung được nhiều trường hợp như sau:

**Tạo các alarms dựa trên các biểu thức logic với các giá trị của attributes**

Sử dụng alarm rules để cấu hình các điều kiện phổ biến qua UI và sử dụng các **filter nodes** để cấu hình nhiều use cases cụ thể thông qua JS functions.

## Nâng cao hiệu suất

Bạn có thể đạt được hiệu suất cao hơn bằng cách kích hoạt Attributes Cache.

Bằng cách kích hoạt Attributes Cache Thingsboard sẽ tải attribute cụ thể từ database một lần, tất cả các yêu cầu tiếp theo sẽ được tải từ cache.