# UART FLAG ? 
## Khái niệm : 
Trong lập trình MCU, Cờ UART (UART Flags) là các bit trạng thái nằm trong thanh ghi trạng thái (Status Register) của bộ UART. Chúng đóng vai trò như các "biển báo" để báo cho CPU biết chuyện gì đang xảy ra bên trong khối truyền nhận dữ liệu.
Nếu không có các cờ này, CPU sẽ không biết khi nào dữ liệu đã đến hoặc khi nào việc gửi dữ liệu đã hoàn tất, dẫn đến việc mất mát thông tin.

## ác loại cờ UART phổ biến nhất
Dưới đây là 4 loại cờ mà bạn sẽ gặp trong 99% các buổi phỏng vấn hoặc dự án thực tế:
### 1. Cờ RXNE (Receive Data Register Not Empty)
Ý nghĩa: Cờ này được dựng lên (bằng 1) khi một byte dữ liệu đã được nhận thành công từ bên ngoài và chuyển vào thanh ghi đệm nhận (RDR).
Hành động: Khi thấy cờ này, CPU cần nhảy vào đọc dữ liệu ngay. Sau khi CPU đọc dữ liệu, cờ này thường tự động xóa về 0.

### 2. Cờ TXE (Transmit Data Register Empty)
Ý nghĩa: Cờ này báo rằng thanh ghi đệm truyền (TDR) đang trống và sẵn sàng nhận byte tiếp theo từ CPU.
Lưu ý: Cờ này chỉ báo là "thanh ghi trống", chứ không có nghĩa là dữ liệu đã bay ra khỏi chân TX của chip.

### 3. Cờ TC (Transmission Complete)
Ý nghĩa: Cờ này chỉ được dựng lên khi toàn bộ dữ liệu trong bộ đệm và bộ dịch (Shift Register) đã được gửi đi hết hoàn toàn.
Ứng dụng: Thường dùng khi bạn muốn chuyển đổi trạng thái mạch (ví dụ: chuyển từ chế độ gửi sang nhận trong chuẩn RS485).

### 4. Các cờ báo lỗi (Error Flags)
FE (Framing Error): Lỗi khung truyền (thường do sai Baud rate).
OE (Overrun Error): Lỗi tràn dữ liệu (dữ liệu mới đè lên dữ liệu cũ khi CPU chưa kịp đọc).
PE (Parity Error): Lỗi kiểm tra chẵn lẻ.

### Có hai cách chính để kiểm tra các cờ này:
Chế độ Polling (Quét vòng): CPU chạy một vòng lặp while để đợi cờ dựng lên.
Ví dụ: while (!(UART1->SR & RXNE)); (Đợi cho đến khi nhận được dữ liệu).
Chế độ Interrupt (Ngắt): Bạn cấu hình để khi cờ (như RXNE) dựng lên, MCU sẽ tự động tạm dừng chương trình chính và nhảy vào hàm ngắt để xử lý. Đây là cách tối ưu nhất.
________________
## Tại sao cần phân biệt cờ TXE và cờ TC 
Dùng TXE khi bạn muốn gửi một chuỗi dài thật nhanh (vừa trống đệm là nạp tiếp luôn).
Dùng TC khi bạn cần đảm bảo điện áp trên dây TX đã thực sự về trạng thái nghỉ (Idle) trước khi thực hiện các việc khác như tắt nguồn module hoặc đảo chiều bus giao tiếp.

