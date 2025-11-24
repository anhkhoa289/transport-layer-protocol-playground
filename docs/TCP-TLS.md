# TCP + TLS

## Tổng quan

TCP (Transmission Control Protocol) kết hợp với TLS (Transport Layer Security) là một trong những stack giao thức phổ biến nhất cho việc truyền tải dữ liệu an toàn trên Internet. Đây là nền tảng của HTTPS và nhiều giao thức bảo mật khác.

## TCP (Transmission Control Protocol)

### Đặc điểm chính

- **Connection-oriented**: Thiết lập kết nối trước khi truyền dữ liệu
- **Reliable**: Đảm bảo dữ liệu được gửi đến đúng thứ tự và không bị mất
- **Flow control**: Điều khiển luồng dữ liệu giữa sender và receiver
- **Congestion control**: Tránh tắc nghẽn mạng

### TCP Handshake (3-way handshake)

```
Client                    Server
  |                          |
  |-------- SYN ------------>|  (1)
  |                          |
  |<---- SYN-ACK ------------|  (2)
  |                          |
  |-------- ACK ------------>|  (3)
  |                          |
  |   Connection established |
```

1. **SYN**: Client gửi gói SYN (synchronize) để yêu cầu kết nối
2. **SYN-ACK**: Server phản hồi với SYN-ACK (synchronize-acknowledge)
3. **ACK**: Client gửi ACK (acknowledge) để hoàn tất kết nối

**Độ trễ**: 1 RTT (Round Trip Time)

## TLS (Transport Layer Security)

### Mục đích

TLS cung cấp ba tính năng bảo mật chính:
1. **Encryption (Mã hóa)**: Bảo vệ dữ liệu khỏi bị nghe lén
2. **Authentication (Xác thực)**: Xác nhận danh tính của server (và tùy chọn client)
3. **Integrity (Toàn vẹn)**: Đảm bảo dữ liệu không bị sửa đổi trong quá trình truyền

### TLS 1.2 Handshake

```
Client                                Server
  |                                      |
  |-------- ClientHello ---------------->|
  |                                      |
  |<------- ServerHello -----------------|
  |<------- Certificate -----------------|
  |<------- ServerKeyExchange -----------|
  |<------- ServerHelloDone -------------|
  |                                      |
  |-------- ClientKeyExchange ---------->|
  |-------- ChangeCipherSpec ----------->|
  |-------- Finished ------------------->|
  |                                      |
  |<------- ChangeCipherSpec ------------|
  |<------- Finished --------------------|
  |                                      |
  |   Encrypted application data         |
```

**Độ trễ**: 2 RTT (sau khi TCP đã kết nối)

### TLS 1.3 Handshake (Cải tiến)

```
Client                                Server
  |                                      |
  |-------- ClientHello ---------------->|
  |    (+ key_share)                     |
  |                                      |
  |<------- ServerHello -----------------|
  |    (+ key_share)                     |
  |<------- Certificate -----------------|
  |<------- Finished --------------------|
  |                                      |
  |-------- Finished ------------------->|
  |                                      |
  |   Encrypted application data         |
```

**Độ trễ**: 1 RTT (sau khi TCP đã kết nối)

## TCP + TLS: Tổng thể

### Quá trình thiết lập kết nối hoàn chỉnh

**Với TLS 1.2:**
- TCP handshake: 1 RTT
- TLS handshake: 2 RTT
- **Tổng cộng: 3 RTT** trước khi có thể gửi dữ liệu ứng dụng

**Với TLS 1.3:**
- TCP handshake: 1 RTT
- TLS handshake: 1 RTT
- **Tổng cộng: 2 RTT** trước khi có thể gửi dữ liệu ứng dụng

### Ưu điểm

1. **Độ tin cậy cao**: TCP đảm bảo dữ liệu được gửi đến đầy đủ và đúng thứ tự
2. **Bảo mật mạnh mẽ**: TLS cung cấp mã hóa, xác thực và toàn vẹn dữ liệu
3. **Hỗ trợ rộng rãi**: Được hỗ trợ bởi tất cả các hệ điều hành và thiết bị mạng
4. **Mature và ổn định**: Đã được sử dụng và kiểm chứng trong nhiều thập kỷ
5. **Firewall-friendly**: Dễ dàng đi qua các firewall và NAT

### Nhược điểm

1. **Head-of-line blocking**:
   - Nếu một gói tin bị mất, tất cả các gói tin sau phải đợi cho đến khi gói tin đó được truyền lại
   - Ảnh hưởng đến tất cả các stream dữ liệu trong cùng một kết nối

2. **Độ trễ cao khi thiết lập kết nối**:
   - Cần ít nhất 2-3 RTT để thiết lập kết nối
   - Không hiệu quả cho các kết nối ngắn

3. **Không hỗ trợ migration**:
   - Kết nối bị ngắt khi thay đổi địa chỉ IP hoặc port
   - Không phù hợp cho thiết bị di động thường xuyên chuyển đổi mạng

4. **Ossification (Cứng nhắc)**:
   - Các middlebox (firewall, load balancer) có thể can thiệp vào TCP
   - Khó khăn trong việc triển khai các cải tiến mới của TCP

5. **Single stream**:
   - TCP chỉ cung cấp một luồng dữ liệu duy nhất
   - Multiplexing phải được thực hiện ở tầng ứng dụng (như HTTP/2)

## Use Cases

TCP + TLS phù hợp cho:
- Web browsing (HTTPS)
- Email (SMTPS, IMAPS)
- File transfer (FTPS, SFTP)
- Các ứng dụng yêu cầu độ tin cậy cao và không quá nhạy cảm với độ trễ
- Môi trường mạng ổn định với ít packet loss

## Kết luận

TCP + TLS là một stack giao thức trưởng thành và đáng tin cậy, cung cấp bảo mật mạnh mẽ và độ tin cậy cao. Tuy nhiên, nó cũng có những hạn chế về hiệu suất, đặc biệt là trong môi trường mạng không ổn định hoặc các ứng dụng yêu cầu độ trễ thấp. Những hạn chế này đã dẫn đến sự phát triển của các giao thức mới như QUIC.
