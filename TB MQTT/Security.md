Security bao gồm quản lý **authentication** và **authorization** cho các MQTT clients theo như yêu cầu cụ thể và hạ tầng của bạn.

Authentication liên quan tới việc xác thực danh tính của MQTT clients kết nối tới broker. Nó đảm bảo rằng chỉ có những clients được authenticated mới có thể truy cập vào hệ thống. 

Authorization, liên quan tới cho phép hoặc từ chối truy cập tới những tài nguyên cụ thể hay hành động dựa trên quyền lợi của các clients được authenticated.

## MQTT Listeners

TBMQ hỗ trợ sự linh hoạt trong việc cấu hình khả năng lắng nghe cho cả giao thức TCP và SSL/TLS cũng như là cho MQTT over WebSockets.

##  Các listener...

## Authentication

### Basic Authentication

Để kích hoạt các authentication cơ bản dựa trên username, password, clientId trong hệ thống:

1. Đặt biến môi trường SECURITY_MQTT_BASIC_ENABLED là true
2. Tạo MQTT client credentials là loại Basic sử dụng WebUI hoặc REST API
3. Khi đã tạo xong, credentialsId sẽ tự động được tạo

#### Credentials Matching

Những key sau là nằm trong quá trình xác thực Basic:
- **clientId** - kiểm tra thiết bị đang kết nối có clientId
- **username** - kiểm tra thiết bị đang kết nối có username
- **clientId and username** - kiểm tra thiết bị đang kết nối có cả clientId và username
- **username and password** -  kiểm tra thiết bị đang kết nối có cả username và password
- **clientId and password** - kiểm tra thiết bị đang kết nối có cả clientId và password
- **clientId, username and password** - kiểm tra thiết bị đang kết nối có cả ba keys trên

#### Credentials ID

Khi một client kết nối đến, tổ hợp của username, password, clientId từ gói CONNECT nếu trùng khớp với các credentials được lưu trong hệ thống sẽ được authenticated. Qúa trình xác minh sẽ dựa trên credentialsId đã được tạo ra trước đó.

credentialsId được tạo như sau:
- credentialsId = `username|$CLIENT_USERNAME`khi mà chỉ có username
- credentialsId = `client_id|$CLIENT_ID` khi mà chỉ có client ID
- credentialsId = `mixed|$CLIENT_USERNAME|$CLIENT_ID` khi cả client ID và username xuất hiện

### TLS Authentication

Để dùng TLS Authentication bạn cần bật TLS Listener để chuỗi chứng chỉ tham gia vào quá trình authentication.

Để kích hoạt TLS authentication:

1. Đặt biến môi trường SECURITY_MQTT_SSL_ENABLED là true
2. Tạo MQTT client credentials X.509 Certificate Chain sử dụng WebUI hay REST API
3. Khi đã tạo xong, credentialsId sẽ tự động được tạo

#### Credentials Matching

Khi mà authentication được kích hoạt, chỉ những client sử dụng chứng chỉ với common names (CN) mà trùng khớp với CN được lưu sẽ được authenticated. Qúa trình so sánh được hoàn thành bằng cách so sánh CN của mỗi chứng chỉ trong chuỗi với CN của credentials được lưu.

#### Credentials ID

credentialsId được tạo như sau:

- credentialsId = `ssl|$CERTIFICATE_COMMON_NAME`.
Trong đó $CERTIFICATE_COMMON_NAME là CN trong chứng chỉ 

#### Strategies

TBMQ cho phép đặt authentication strategy bằng cách đặt biến môi trường SECURITY_MQTT_AUTH_STRATEGY, với một trong hai giá trị sau:

1. BOTH(mặc định): Khi cả Basic và TLS authentications được kích hoạt, MQTT sẽ ưu tiên Basic authentication hơn. Có nghĩa là client được authenticated với basic credentials, hệ thống sẽ không authenticate với TLS authentication nữa. Tuy nhiên, nếu Basic authentication lỗi, hệ thống sẽ tiếp tục quá trình authentication sử dụng TLS.
2. SINGLE: Broker chỉ sử dụng một loại authentication dựa vào listener mà client kết nối đến. 

## Authorization

Sau khi client được authenticated, có thể giới hạn client truy cập đến các topics mà họ có thể publish hay subscribe cho cả TLS và Basic authentications.

Để hỗ trợ tính linh hoạt trong việc authorization, TBMQ sử dụng biểu thức chính quy.

Ví dụ, để cho phép clients publish hay subscribe đến tất cả topics mà bắt đầu với city/, thì rule là **city/.\*** .

### Basic

Với Basic, authorization được cấu hình thông qua **pubAuthRulePatterns** và **subAuthRulePatterns**.

Ví dụ:
```JSON
{
    "pubAuthRulePatterns": ["country/.*"],
    "subAuthRulePatterns": ["city/.*"]
}
```

Ở đây client chỉ có thể pub đến topic bắt đầu bằng **country/** và sub đến topic bắt đầu bằng **city/**

### TLS

Với TLS, authorization được cấu hình sử dụng **authRulesMapping** ví dụ:
```JSON
{
    "certCommonName": $certCommonName,
    "authRulesMapping": $authRulesMapping
}
```

Trong đó:
- $certCommonName - là CN trong chứng chỉ
- $authRulesMapping - là ánh xạ sử dụng để cấu hình giới hạn truy cập cho mỗi keywords. Ví dụ:
```JSON
{
    "example_1": {
        "pubAuthRulePatterns": ["example_pub_topic/.*"],
        "subAuthRulePatterns": ["example_sub_topic/.*"]
    },
    "example_2": {
        "pubAuthRulePatterns": [".*"],
        "subAuthRulePatterns": [".*"]
    }
}
```

Cho phép clients kết nối tới chứng chỉ chứa **example_1** trong CN của nó có thể pub đến topic bắt đầu bằng **example_pub_topic/** và sub đến topic bắt đầu bằng **example_sub_topic/**. Còn chứng chỉ chứa **example_2** có thể pub và sub đến bất kì topic nào.

Nếu **pubAuthRulePatterns** hay **subAuthRulePatterns** đặt là null hay một mảng rỗng thì client không được pub hoặc sub đến topic nào.