Một quản trị hệ thống có thể cấu hình các settings chung cho multiple tenants sử dụng Tenant Profiles. Mỗi Tenant chỉ có một profile tại một thời điểm.

## Cấu hình profile

Những settings cho phép quản trị hệ thống cấu hình những giới hạn về số lượng entities được tạo ra bởi một tenant, giới hạn về tối đa có bao nhiêu tin nhắn, lời gọi API trên một tháng, cấu hình số lần yêu cầu tối đa tới nền tảng để xử lý một device nhất định hay cho tất cả devices thuộc về một single tenant,...

## Entities limits

Nhóm các settings này cho phép quản trị hệ thống cấu hình số lượng tối đa những entities mà mỗi Tenant có thể tạo.

## Mức sử dụng và hạn chế API

Cấu hình này cho phép quản trị hệ thống cấu hình số lượng tin nhắn, lời gọi API,... tối đa trên mỗi tháng mà mỗi Tenant thực hiện. Thingsboard liên tục thu thập và phân tích các thống kê về mức sử dụng API.

Thingsboard theo dõi mức sử dụng API cho sáu thành phần chính như: Transport, Rule Engine, các hàm JS, Telemetry persistence, Email, và dịch vụ SMS. Thingsboard sẽ tạm thời ngưng một component nào đó nếu component đó đã vượt hạn chế về mức sử dụng API. Ví dụ, Thingsboard đặt một mức hạn chế 100M tin nhắn một tháng cho một Tenant, nếu các devices của Tenant đó gửi số lượng tin nhắn vượt mức đã cho phép thì component Transport sẽ ngừng với Tenant này cho đến tháng sau.

Cùng xem qua mỗi loại hạn chế này:

**Rule Engine executions** là các hành động thực thi Rule Engine của mỗi node thuộc về một về Tenant, những node này được thực thi mỗi khi mà phải xử lý một tin nhắn telemetry. Nền tảng cũng tính các tin nhắn được gửi đi từng đợt bởi các Generator nodes,...

**Transport Message** có nghĩa là bất kỳ tin nhắn nào mà device gửi tới server. Đây có thể là telemetry, attribute update, RPC call, etc.

**Transport Data Points** có nghĩa là số các cặp Key-Value mà tin nhắn telemetry hay attribute 
chứa đựng.

**JavaScript executions** là bất kỳ lần thực thi nào được định nghĩa bởi Tenant Administrators. Ví dụ là chuyển đổi dữ liệu,...

**Data points storage days** là số time-series data points được chứa trong database. Số data points được tính bằng số data points nhân với số ngày được lưu trữ.

**Alarms TTL** là các alarms sẽ được lưu lại trong database bao nhiêu ngày.

**Alarms sent** là tổng số lần alarms được tạo ra mỗi đợt

**Emails sent** là tổng số emails được gửi từ Rule Engine sử dụng hệ thống SMS provider.

## API Usage dashboard

Tenant có thể thống kê mức sử dụng API (mỗi giờ, mỗi ngày, mỗi tháng) qua API Usage dashboard.

## Files limits

Là giới hạn kích thước của từng file, số lượng từng file được lưu trữ trong "Resource Library" ví dụ như image files, OTA files.

## Rate Limits

Là số requests tối đa mà nền tảng xử lý cho device. Ví dụ 1000:60 là 1000 tin nhắn mỗi 60 giây.



