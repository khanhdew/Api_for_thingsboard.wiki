Rule Engine đơn giản là một framework cho việc xây dựng những workflows hướng sự kiện. Có ba thành phần chính sau:
- **Message** - tất cả sự kiện có thể là dữ liệu từ thiết bị, sự kiện về vòng đời của thiết bị, REST API, RPC,...
- **Rule Node** - một hàm có thể được thực thi khi có một tin nhắn đến. Có nhiều loại Node như filter, transform, hay là thực thi một số hành động khi nhận được tin nhắn.
- **Rule Chain** - Nodes được kết nối với nhau bằng relations, vì vậy tin nhắn từ một node có thể được gửi tới node tiếp theo của nó.

