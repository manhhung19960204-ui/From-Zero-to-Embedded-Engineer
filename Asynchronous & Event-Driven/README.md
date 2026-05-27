# From-Zero-to-Embedded-Engineer
## Asynchronous & Event-Driven 
### 1. Asynchronous Programming
Khái niệm chung
Thông thường, code chạy theo kiểu Synchronous (Đồng bộ): Bạn gọi một hàm, CPU đứng đợi cho đến khi hàm đó xong rồi mới chạy tiếp. Bất đồng bộ thì ngược lại: Bạn ra lệnh thực hiện một công việc, sau đó đi làm việc khác ngay lập tức. Khi công việc kia xong, nó sẽ thông báo lại cho bạn.

Trong lập trình nhúng
Trong vi điều khiển (MCU), CPU thường nhanh hơn rất nhiều so với các ngoại vi (UART, I2C, ADC).
Vấn đề (Synchronous): Nếu bạn dùng hàm delay() hoặc đợi cờ UART truyền xong, CPU sẽ bị "chết cứng" (Blocking), không thể xử lý các việc quan trọng khác.
Giải pháp (Asynchronous): Bạn cấu hình cho ngoại vi tự chạy (thường dùng DMA hoặc Interrupt). CPU chỉ việc ra lệnh "Gửi dữ liệu này đi", sau đó quay lại xử lý logic hoặc đọc cảm biến khác.

### 2. Event-Driven Programming
Đây là một mô hình lập trình mà luồng thực thi của chương trình được quyết định bởi các Sự kiện (Events): ví dụ như người dùng nhấn nút, cảm biến báo dữ liệu về, hoặc một bộ định thời (Timer) vừa hết hạn.
Thay vì dùng một vòng lặp while(1) khổng lồ để kiểm tra mọi thứ (Polling), hệ thống sẽ đứng yên (hoặc ngủ để tiết kiệm điện) cho đến khi có một sự kiện xảy ra.

Trong lập trình nhúng (Mô hình Active Kernel - AK)
Lộ trình Bootcamp của bạn có nhắc đến AK Kernel và Event-Driven. Trong các hệ thống này, cấu trúc thường gồm:
Event Queue (Hàng đợi sự kiện): Nơi chứa các sự kiện đang chờ xử lý.
Event Loop (Vòng lặp sự kiện): Liên tục kiểm tra hàng đợi. Nếu có sự kiện, nó sẽ gửi đến đúng hàm xử lý (Handler).
Tasks/FSM (Finite State Machine): Các nhiệm vụ cụ thể sẽ thay đổi trạng thái dựa trên sự kiện nhận được.

### 3. The Relationship between Asynchronous and Event-Driven
Trong hệ thống nhúng thực tế (như AK-mOS bạn sắp học), hai khái niệm này luôn song hành:
Bất đồng bộ là cách thực hiện: Bạn ra lệnh cho cảm biến đọc dữ liệu (không đợi).
Hướng sự kiện là cách phản hồi: Khi cảm biến đọc xong, nó tạo ra một Sự kiện "Data_Ready". Hệ thống hướng sự kiện sẽ bắt lấy tin nhắn này và kích hoạt Task xử lý dữ liệu đó.
