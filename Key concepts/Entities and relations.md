## Tổng quan về entities (thực thể)

Thingsboard hỗ trợ nhiều UI và REST API để cung cấp và quản lý multiple entity types và những relations trong ứng dụng IoT. Những entities được hỗ trợ như:
- Tenants - tenant có thể được coi là một business-entity riêng biệt, đó có thể là 1 cá nhân hoặc một tổ chức mà sở hữu hay cung cấp các devices và assets. Tenant có thể có nhiều tenant administrator users và nhiều customers, devices, assets.
- Customers - customer cũng là một business-entity riêng biệt, đó là một cá nhân hoặc một tổ chức mà mua hoặc sử dụng các devices hay assets của tenant; Customer cũng có thể có nhiều users và nhiều devices và assets;
- Users - users có khả năng sử dụng các dashboard và quản lý các entities;
- Devices - là IoT entities cơ bản; device tạo ra các telemetry data và có khả năng xử lý các RPC commands. Ví dụ: cảm biến, công tắc,...
- Assets - là IoT entities trừu tượng, asset có liên quan đến các devices và assets khác. Ví dụ: nhà máy, phương tiện,...
- Entity Views - là phần để share các data của device hay assets cho các customers;
- Alarms - sự kiện được xác định là vấn đề với assets, devices, hay các entities khác của bạn.
- Dashboards - nơi mà có thể chứa các widgets để trực quan hóa các data của devices, điều khiển các devices thông qua một UI.
- Rule Node - xử lý các units cho những messages nhận được, sự kiện trong vòng đời của entity,...
- Rule Chain - xác định luồng xử lý trong Rule Engine. Có thể chứa nhiều rule nodes và liên kết tới các rule chains khác;

Mỗi entity hỗ trợ:
- Attributes - có thể là những cặp key-value tĩnh hoặc nửa tĩnh được gắn với entities. Ví dụ: số serial, model,...
- Time-series data - time-series data được lưu trữ, truy xuất và trực quan hóa. Như các dữ liệu từ cảm biến, lượng pin,...
- Relations - kết nối trực tiếp đến các entities khác. Ví dụ: các mối liên hệ như contains, manages, owns, produces.

Một số entities hỗ trợ profiles:
- Tenant Profiles - gồm các settings chung cho multiple tenants: entity, API và rate limits,... Mỗi Tenant chỉ có một profile tại một thời điểm.
- Device Profiles - gồm các settings chung cho multiple devices: cấu hình xử lý và truyền thông,... Mỗi Device chỉ có một profile tại một thời điểm.
- Asset Profiles - gồm các settings chung cho multiple assets: cấu hình xử lý,... Mỗi Asset chỉ có một profile tại một thời điểm.

## Relations (mối liên hệ)

Entities relation xác định kết nối giữa hai Thingsboard entities thuộc về một Tenant. Relation có một kiểu tùy ý như: Contains, Manages, Support,... Relation cũng là các mối liên kết có hướng. Relations có thể được coi là một mối quan hệ has-a trong OOP.

Relations giúp mô hình hóa các đối tượng thực thế trong Thingsboard. Các để hiểu khái niệm relations nhất là sử dụng các ví dụ. Hãy giả định là chúng ta muốn xây dụng một ứng dụng thu thập dữ liệu từ cảm biến độ ẩm đất và cảm biến nhiệt độ, độ ẩm, trực quan hóa các dữ liệu này trên dashboard, phát hiện lỗi, phát cảnh báo, và điều khiển tưới tiêu. Cùng giả định rằng chúng ta muốn hỗ trợ nhiều cánh đồng với nhiều cảm biến như vậy. Những cánh đồng đó cũng được nhóm lại vào Geo regions.

Thì hình sau là một ví dụ của những entities đó được cấu hình và lưu trữ trong Thingsboard:

![](assets/img/entities-and-relations.svg)


Để thêm hoăc xóa assets và quản lý asset relations chúng ta có thể cấu hình những thực thể này trong Administration UI. Bạn cũng có thể sử dụng các REST API để tạo những entities và relations.

