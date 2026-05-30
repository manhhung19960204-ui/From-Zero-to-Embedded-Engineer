# MCU là gì ? 
## Khái niệm : 
_ Trong lập trình nhúng, MCU là viết tắt của Microcontroller Unit (Khối vi điều khiển).
Nếu coi một hệ thống máy tính là một cơ thể, thì MCU chính là bộ não nhỏ gọn, tích hợp mọi thứ cần thiết để điều khiển một thiết kế cụ thể. Khác với CPU trong máy tính (cần thêm RAM, ổ cứng, card đồ họa rời), MCU gom tất cả "nội thất" vào trong một con chip duy nhất.

### Một MCU điển hình thì gồm các thành phần nào ?
_ CPU (Central Processing Unit): Bộ não xử lý các lệnh toán học và logic.
Bộ nhớ (Memory):
_Flash: Nơi lưu trữ code (giống ổ cứng).
_RAM: Nơi lưu trữ dữ liệu tạm thời khi đang chạy (giống RAM máy tính).
_Các cổng vào/ra (I/O Ports): Để giao tiếp với thế giới bên ngoài (như đọc nút nhấn, bật/tắt đèn LED).
_Bộ định thời (Timers/Counters): Để đo thời gian hoặc đếm xung.
_Các chuẩn giao tiếp: UART, I2C, SPI... giúp MCU "nói chuyện" với các cảm biến hoặc module khác.
_ADC/DAC: Bộ chuyển đổi tín hiệu tương tự sang số (và ngược lại).

### Sự khác biệt giữa MCU và Microprocessor (MPU) 

Tại sao MCU quan trọng trong Lập trình nhúng? 
_Lập trình nhúng thực chất là việc bạn viết code để điều khiển MCU thực hiện một tác vụ chuyên biệt.
_Tính nhỏ gọn: Vì mọi thứ nằm trên một chip, bạn có thể thiết kế những thiết bị đeo tay (smartwatch) hay cảm biến nhỏ bằng đầu ngón tay.
_Giá rẻ: Có những dòng MCU chỉ có giá vài nghìn đồng, giúp tối ưu chi phí cho sản phẩm điện tử.
_Thời gian thực (Real-time): MCU phản hồi các sự kiện bên ngoài gần như ngay lập tức, điều này cực kỳ quan trọng trong hệ thống phanh xe ô tô hay thiết bị y tế.

### Các dòng MCU phổ biến hiện nay
Nếu bạn mới bắt đầu học, bạn sẽ thường gặp các cái tên như:
8051: Dòng kinh điển để học kiến trúc cơ bản.
AVR: Nổi tiếng vì là "trái tim" của các mạch Arduino.
STM32 (ARM Cortex-M): Dòng MCU cực mạnh và phổ biến nhất trong công nghiệp hiện nay.
ESP32: Lựa chọn hàng đầu cho các ứng dụng IoT (có sẵn Wi-Fi và Bluetooth).

## Các câu hỏi cơ bản 
### 1. Phân biệt Interrupt (Ngắt) và Polling (Quét vòng)?
Polling: CPU liên tục kiểm tra trạng thái của một thiết bị (ví dụ: kiểm tra xem nút nhấn có được bấm không). Việc này gây lãng phí tài nguyên CPU vì nó phải làm việc liên tục ngay cả khi không có sự kiện gì xảy ra.
Interrupt: Khi có sự kiện, thiết bị sẽ gửi một tín hiệu đến CPU. CPU tạm dừng việc đang làm, nhảy vào xử lý sự kiện đó (ISR) rồi quay lại. Cách này giúp tối ưu CPU và phản hồi nhanh hơn.
### 2. Register (Thanh ghi) là gì?
Thanh ghi là các ngăn nhớ nhỏ nằm bên trong CPU với tốc độ truy cập cực nhanh. Chúng được dùng để:
Cấu hình ngoại vi (chọn chân I/O, cài đặt tốc độ Baud...).
Lưu trữ dữ liệu tạm thời cho các phép tính toán.
Kiểm soát trạng thái của MCU.
### 3. Quy trình khởi động (Startup Process) của MCU diễn ra như thế nào?
Khi cấp nguồn hoặc Reset:
MCU đọc giá trị Stack Pointer (SP) ban đầu từ bộ nhớ.
MCU đọc Reset Vector (thường là địa chỉ của hàm Reset Handler).
Nhảy đến địa chỉ đó để thực thi code khởi tạo: thiết lập xung nhịp (clock), dọn dẹp RAM, sao chép dữ liệu từ Flash sang RAM.
Cuối cùng, gọi hàm main().
### 4. Watchdog Timer (WDT) dùng để làm gì?
WDT là một bộ đếm ngược độc lập. Nếu phần mềm bị treo (vòng lặp vô hạn) và không kịp "reset" bộ đếm này, WDT sẽ tự động kích hoạt lệnh Reset MCU để hệ thống hoạt động trở lại. Đây là cơ chế bảo vệ quan trọng trong các thiết bị công nghiệp.
### 5. Phân biệt kiến trúc Von Neumann và Harvard?
Von Neumann: Dùng chung một đường truyền (Bus) cho cả lệnh và dữ liệu. Dễ thiết kế nhưng tốc độ chậm vì không thể đọc lệnh và lấy dữ liệu cùng lúc.
Harvard: Có đường truyền riêng cho lệnh và dữ liệu. Cho phép CPU làm cả hai việc cùng lúc, giúp tăng tốc độ xử lý (đa số MCU hiện đại dùng kiến trúc này).
### 6. Pull-up và Pull-down resistor là gì?
Khi một chân MCU để trống (Floating), nó sẽ nhận nhiễu và không xác định được là 0 hay 1.
Pull-up (Điện trở kéo lên): Nối chân đó lên VCC qua điện trở, mặc định chân sẽ ở mức 1.
Pull-down (Điện trở kéo xuống): Nối chân đó xuống GND qua điện trở, mặc định chân sẽ ở mức 0.
### 7. So sánh các chuẩn giao tiếp UART, I2C và SPI?
UART: Không đồng bộ (không dây clock), 2 dây (TX/RX), truyền khoảng cách xa hơn nhưng tốc độ thấp.
I2C: Đồng bộ (có dây clock), 2 dây (SDA/SCL), hỗ trợ nhiều thiết bị trên 1 bus, tốc độ trung bình.
SPI: Đồng bộ, 4 dây (MOSI, MISO, SCK, SS), tốc độ rất cao, truyền dữ liệu song công (full-duplex).
### 8. GPIO (General Purpose Input/Output) có các chế độ nào?
Input: Floating, Pull-up, Pull-down.
Output: Push-pull (mạnh mẽ, lái dòng tốt) hoặc Open-drain (cần điện trở kéo ngoài, dùng cho I2C hoặc ghép nối mức điện áp khác nhau).
### 9. ADC là gì và các thông số quan trọng?
ADC (Analog to Digital Converter) chuyển tín hiệu điện áp (tương tự) sang con số (kỹ thuật số).
Resolution (Độ phân giải): Ví dụ 10-bit hoặc 12-bit. Độ phân giải càng cao, phép đo càng mịn.
Sampling Rate (Tốc độ lấy mẫu): Số lần chuyển đổi trong một giây (SPS).
### 10. Stack và Heap khác nhau như thế nào trong bộ nhớ MCU?
Stack (Ngăn xếp): Được quản lý tự động bởi trình biên dịch. Dùng để lưu biến cục bộ và địa chỉ trả về khi gọi hàm. Hoạt động theo cơ chế LIFO (Vào sau ra trước).
Heap: Được quản lý bởi người lập trình (dùng malloc, free). Dùng cho cấp phát bộ nhớ động. Trong lập trình nhúng, hạn chế dùng Heap để tránh lỗi tràn bộ nhớ hoặc phân mảnh.
