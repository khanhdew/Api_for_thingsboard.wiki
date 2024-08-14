Asset Profile cho phép bạn chọn Rule Chain và Queue được sử dụng bởi Rule Engine cho việc xử lý dữ liệu asset.

## Asset Profile settings

### Rule Chain

Mặc định, **Root Rule Chain** xử lý tất cả các tin nhắn, và sự kiện cho bất kì một asset nào. Tuy nhiên càng nhiều asset thì Rule Chain lại càng phức tạp. Nên có thể tạo một Rule Chain mới cho assets đó.

### Queue

Mặc định, Main queue sẽ được sử dụng để lưu trữ các sự kiện từ bất kỳ các asset nào. Tầng API sẽ gửi các tin nhắn tới queue này và Rule Engine sẽ lấy tin nhắn mới từ queue. Tuy nhiên, với nhiều trường hợp, bạn có thể muốn sử dụng queue khác nhau cho nhiều assets.