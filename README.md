# Robot Arm SCADA – Modbus RTU over RS-485

## 👥 Sinh viên thực hiện

| STT | Họ và tên | GitHub |
|:-:|---|---|
| 1 | Lại Đỗ Minh Quân | [@MinhQuan1411](https://github.com/MinhQuan1411) |
| 2 | Nguyễn Vũ Thanh | [@JustStarbon112](https://github.com/JustStarbon112) |
| 3 | Hồ Ấn Triệu | [@HoAnTrieu](https://github.com/HoAnTrieu) |
| 4 | Nguyễn Thị Thủy Tiên | [@ohgum998-max](https://github.com/ohgum998-max) |

## 1. Giới thiệu dự án

**Robot Arm SCADA** là dự án nghiên cứu và phát triển hệ thống giám sát, điều khiển cánh tay robot thông qua giao thức truyền thông công nghiệp Modbus RTU trên nền tảng RS-485.

Hệ thống sử dụng **ESP32 làm bộ điều khiển trung tâm phía robot**, kết nối với máy tính thông qua module chuyển đổi USB–RS485. Máy tính chạy ứng dụng SCADA được phát triển bằng Python và Streamlit, đóng vai trò Modbus RTU Master, chịu trách nhiệm gửi lệnh điều khiển, thu thập dữ liệu và giám sát trạng thái hoạt động của robot.

Cánh tay robot được thiết kế với **5 bậc tự do (5-DOF) và 1 cơ cấu Gripper**, sử dụng tổng cộng 6 kênh Servo để điều khiển các khớp chuyển động. Ngoài khả năng điều khiển trực tiếp từng khớp, hệ thống còn tích hợp bộ giải động học ngược (Inverse Kinematics – IK) cho phép xác định góc khớp từ tọa độ XYZ của tâm cổ tay robot.

Bên cạnh chức năng điều khiển, hệ thống sử dụng hai cảm biến rung SW-420 để phát hiện và thống kê các sự kiện rung trong quá trình vận hành. Những dữ liệu như góc lệnh, vị trí đích, PWM điều khiển, trạng thái chuyển động, thời gian hoạt động, lỗi truyền thông và sự kiện rung được thu thập, hiển thị trực quan và lưu trữ dưới dạng CSV.

Dự án hướng tới xây dựng một mô hình điều khiển robot có kiến trúc phân tầng giữa giao diện SCADA, giao thức truyền thông công nghiệp và bộ điều khiển nhúng, giúp người vận hành có thể điều khiển, giám sát và phân tích hoạt động của robot trên cùng một giao diện.

## 🎬 Video demo

| Video | Nội dung |
|---|---|
| [▶ Video_RS485.mp4](https://github.com/MinhQuan1411/Robot-Arm-SCADA-RS485/releases/download/v1.0/Video_RS485.mp4) | Điều khiển và giám sát cánh tay robot qua SCADA Modbus RTU RS-485 (82 giây, 22 MB) |

Video được lưu ở mục [Releases v1.0](https://github.com/MinhQuan1411/Robot-Arm-SCADA-RS485/releases/tag/v1.0) để repo git không bị nặng.

[![Video demo Robot Arm SCADA – Modbus RTU RS-485](media/Video_RS485_thumb.jpg)](https://github.com/MinhQuan1411/Robot-Arm-SCADA-RS485/releases/download/v1.0/Video_RS485.mp4)

| Thông số | Giá trị |
|---|---|
| Thời lượng | 1 phút 22 giây (82 s) |
| Độ phân giải | 1280 × 720, 30 fps |
| Dung lượng | 22,2 MB |
| Bối cảnh | Laptop chạy giao diện **Robot Arm SCADA** (Streamlit), phía sau là cánh tay robot 5-DOF + gripper thật, ESP32 và module USB–RS485 trên bàn |

**Nội dung theo mốc thời gian**

| Thời điểm | Diễn biến trong video | Chức năng liên quan |
|---|---|---|
| 0:00 – 0:10 | Giao diện SCADA đã kết nối cổng COM. Khối *Live overview* hiện truyền thông **ONLINE**, trạng thái robot **IDLE** và thời gian chạy (uptime). | [3.3 Modbus RTU qua RS-485](#33-giao-tiếp-công-nghiệp-modbus-rtu-qua-rs-485), [3.5 Dashboard](#35-web-based-scada-dashboard) |
| 0:10 – 0:50 | Người vận hành kéo các thanh trượt **J1 Base, J2 Shoulder, J3 Elbow, J4 Wrist Roll, J5 Wrist Pitch, Gripper**. Cánh tay thật quay đế, nâng hạ vai và khuỷu, xoay cổ tay rồi duỗi thẳng theo đúng lệnh. Bảng *Trạng thái vận hành* cập nhật **góc – đích – PWM (µs)** của từng khớp, số lệnh hợp lệ và số lệnh lỗi. | [3.1 Điều khiển cánh tay](#31-điều-khiển-cánh-tay-robot), [Bước 3–5](#5-nguyên-lý-hoạt-động-của-hệ-thống) (FC16 → ESP32 → nội suy) |
| 0:50 – 1:10 | Chuyển sang tab **Xu hướng telemetry** (*PWM & rung*). Biểu đồ **PWM servo** cho thấy các bậc thay đổi độ rộng xung của 6 khớp. Biểu đồ **cường độ rung tương đối (xung/s)** có các đỉnh trùng với lúc robot chuyển động. Thẻ **SW-420 đế · tổng xung 1244 – Đang rung** và **SW-420 cổ tay · 0 – Bình thường**. Có banner nhắc **E-STOP** khi cần dừng khẩn cấp. | [3.4 Giám sát rung SW-420](#34-giám-sát-cảm-biến-rung-sw-420) |
| 1:10 – 1:22 | Quay cận màn hình: thanh trượt khớp, nhật ký telemetry, khung Modbus gần nhất và cảnh báo ở thanh bên. | [3.6 Ghi nhật ký](#36-ghi-nhật-ký-và-lưu-trữ-dữ-liệu) |

**Video chứng minh:**
- Lệnh từ SCADA đi qua **Modbus RTU (RS-485)** tới ESP32 và làm servo chuyển động thật.
- Telemetry (góc, PWM, trạng thái, rung) được đọc ngược về và vẽ theo thời gian thực.
- Cảm biến rung SW-420 ở đế phát hiện rung khi robot chuyển động, còn cảm biến ở cổ tay thì không.

## 2. Mục tiêu dự án

- Xây dựng hệ thống điều khiển cánh tay robot 5-DOF và cơ cấu Gripper bằng ESP32.
- Triển khai giao tiếp Modbus RTU thông qua chuẩn truyền thông RS-485.
- Phát triển giao diện SCADA bằng Python và Streamlit để điều khiển và giám sát robot theo thời gian thực.
- Xây dựng bản đồ thanh ghi Modbus (Register Map) thống nhất giữa Master và Slave.
- Triển khai chức năng điều khiển đồng thời sáu Servo thông qua một giao dịch FC16.
- Xây dựng bộ giải động học ngược cho bài toán xác định vị trí tâm cổ tay robot theo tọa độ XYZ.
- Tích hợp cảm biến SW-420 để giám sát các sự kiện rung trong quá trình hoạt động.
- Xây dựng cơ chế Communication Watchdog nhằm phát hiện mất kết nối Modbus và đưa robot về trạng thái giữ vị trí lệnh hiện tại.
- Thu thập, hiển thị và lưu trữ dữ liệu vận hành để phục vụ phân tích và đánh giá hệ thống.

## 3. Các chức năng chính

### 3.1. Điều khiển cánh tay robot

Robot có 6 kênh Servo tương ứng với:

| Khớp | Chức năng |
|---|---|
| J1 – Base | Xoay đế robot |
| J2 – Shoulder | Chuyển động khớp vai |
| J3 – Elbow | Chuyển động khớp khuỷu |
| J4 – Wrist Roll | Xoay cổ tay |
| J5 – Wrist Pitch | Nghiêng cổ tay |
| Gripper | Đóng/mở cơ cấu kẹp |

Hệ thống hỗ trợ:

- Điều chỉnh góc từng khớp.
- Gửi đồng thời vị trí đích của cả sáu Servo.
- Điều chỉnh tốc độ chuyển động thông qua Speed Factor.
- Di chuyển robot về tư thế chuẩn HOME.
- Dừng quá trình nội suy và giữ vị trí lệnh hiện tại bằng chức năng HOLD.
- Xóa cảnh báo và các bộ đếm vận hành.
- Kiểm tra giới hạn góc trước khi gửi lệnh xuống ESP32.

Chuyển động được thực hiện bằng thuật toán nội suy cosine (Cosine Ease-in/Ease-out), giúp các Servo tăng và giảm tốc độ một cách mượt hơn thay vì chuyển trực tiếp từ vị trí đầu đến vị trí đích.

### 3.2. Động học ngược – Inverse Kinematics

Hệ thống tích hợp bộ giải động học ngược cho phép người vận hành lập kế hoạch chuyển động thông qua hai chế độ:

**Cartesian (XYZ):**

- Nhập tọa độ X, Y, Z của tâm cổ tay robot.
- Thiết lập chiều dài các đoạn tay máy L1, L2, L3.
- Lựa chọn cấu hình khuỷu lên hoặc khuỷu xuống.
- Thiết lập góc J4, J5 và Gripper.
- Tính toán nghiệm động học ngược để xác định góc J1, J2, J3.

**Joint (J1–J5 + Gripper):**

- Nhập trực tiếp góc đích của từng khớp.
- Bỏ qua quá trình giải động học ngược.
- Cho phép kiểm tra và hiệu chỉnh toàn bộ tư thế robot trước khi gửi lệnh.

Bộ giải IK hiện tại sử dụng mô hình hình học để xác định vị trí XYZ của tâm cổ tay bằng ba khớp J1–J3. Hai khớp J4, J5 và Gripper được thiết lập trực tiếp bởi người vận hành.

Hệ thống có kiểm tra vùng làm việc, nghiệm hợp lệ và giới hạn góc Servo trước khi gửi lệnh điều khiển.

### 3.3. Giao tiếp công nghiệp Modbus RTU qua RS-485

Dự án sử dụng kiến trúc truyền thông Master–Slave:

- Laptop/Streamlit: Modbus RTU Master (Client).
- ESP32: Modbus RTU Slave (Server), địa chỉ ID = 1.
- USB–RS485: chuyển đổi giao tiếp USB sang RS-485.
- Module XY-485: chuyển đổi tín hiệu RS-485 sang UART TTL cho ESP32.

Thông số truyền thông mặc định:

| Thông số | Giá trị |
|---|---|
| Protocol | Modbus RTU |
| Physical Layer | RS-485 |
| Baudrate | 115200 |
| Data Bits | 8 |
| Parity | None |
| Stop Bits | 1 |
| Slave ID | 1 |
| UART ESP32 | UART2 |
| RX2 | GPIO16 |
| TX2 | GPIO17 |
| Polling Interval | 300 ms |
| Communication Timeout | 750 ms |

Các Function Code được sử dụng:

| Function Code | Chức năng |
|---|---|
| FC03 | Đọc Holding Registers |
| FC04 | Đọc Input Registers |
| FC06 | Ghi một Holding Register |
| FC16 | Ghi nhiều Holding Registers trong một giao dịch |

Một điểm quan trọng trong thiết kế là toàn bộ dữ liệu điều khiển sáu Servo được gửi trong một giao dịch FC16, giúp đồng bộ các giá trị đích và hạn chế tình trạng các khớp nhận những lệnh thuộc các thời điểm khác nhau.

### 3.4. Giám sát cảm biến rung SW-420

Hệ thống tích hợp hai cảm biến rung SW-420:

- SW-420 số 1: giám sát rung tại khu vực đế robot.
- SW-420 số 2: giám sát rung tại khu vực cổ tay robot.

ESP32 sử dụng ngắt phần cứng để ghi nhận sự kiện rung và cập nhật bộ đếm.

Ứng dụng SCADA đọc dữ liệu từ các Input Registers, tính toán tốc độ xuất hiện sự kiện rung theo đơn vị xung/giây (pulses/s), sau đó biểu diễn bằng biểu đồ và các mức cảnh báo.

Các mức hiển thị hiện tại:

| Số xung/giây | Trạng thái |
|---|---|
| 0–5 | Bình thường |
| 6–15 | Cảnh báo |
| 16–30 | Cảnh báo cao |
| Trên 30 | Cảnh báo đỏ |

Các ngưỡng trên là quy ước giám sát của ứng dụng, chưa phải ngưỡng an toàn được hiệu chuẩn theo gia tốc hoặc biên độ rung vật lý.

### 3.5. Web-based SCADA Dashboard

Giao diện SCADA được phát triển bằng Streamlit, kết hợp Plotly để trực quan hóa dữ liệu vận hành.

Các chức năng chính:

- Kết nối và ngắt kết nối Modbus RTU.
- Lựa chọn cổng COM, Baudrate và Slave ID.
- Điều khiển trực tiếp sáu Servo.
- Lập kế hoạch chuyển động bằng Cartesian IK và Joint Target.
- Hiển thị trạng thái MOVING, HOME, HOLD và ALARM.
- Hiển thị góc lệnh, góc đích và PWM command.
- Theo dõi sự kiện rung của hai cảm biến SW-420.
- Giám sát Uptime, số chu kỳ chuyển động, số lệnh hợp lệ và số lỗi.
- Kiểm tra trực tiếp dữ liệu Holding Registers và Input Registers.
- Theo dõi thời gian phản hồi, timeout, số lần reconnect và lỗi Modbus.

### 3.6. Ghi nhật ký và lưu trữ dữ liệu

Hệ thống tự động thu thập và ghi dữ liệu vận hành thành hai file CSV:

| File | Nội dung |
|---|---|
| monitoring_log.csv | Góc lệnh, vị trí đích, PWM command, trạng thái robot, dữ liệu rung và thông tin vận hành |
| modbus_rtu_log.csv | Function Code, địa chỉ thanh ghi, giá trị register, sequence, thời gian phản hồi và lỗi truyền thông |

Người vận hành có thể xem các mẫu dữ liệu gần nhất và tải file CSV trực tiếp từ giao diện SCADA để phục vụ phân tích, kiểm thử và lập báo cáo kỹ thuật.

## 4. Kiến trúc tổng thể hệ thống

Hệ thống được chia thành hai thành phần chính:

**1. SCADA Master – Laptop**

Được phát triển bằng Python và Streamlit, đóng vai trò điều khiển và giám sát trung tâm. Thành phần ModbusManager quản lý kết nối COM, gửi lệnh, đọc dữ liệu và đảm bảo các giao dịch truyền thông không xung đột.

**2. Embedded Controller – ESP32**

Đóng vai trò Modbus Slave, tiếp nhận các lệnh từ Master, điều khiển sáu Servo, xử lý tín hiệu cảm biến rung và cập nhật các thanh ghi trạng thái để Master đọc lại.

### Sơ đồ kiến trúc hệ thống

```mermaid
flowchart TB
    USER["👤 Operator / User"]

    subgraph MASTER["💻 SCADA MASTER – LAPTOP"]
        UI["🖥️ Streamlit SCADA Dashboard"]
        IK["📐 Inverse Kinematics"]
        MM["🔌 ModbusManager<br/>FC16 ghi lệnh · FC04 đọc trạng thái"]
        LOG["💾 CSV Data Logger"]
        VIS["📊 Monitoring & Visualization"]
    end

    subgraph COMM["📡 COMMUNICATION LAYER – Modbus RTU 115200 8N1"]
        USB["USB ⇄ RS485 Converter"]
        BUS["RS485 Differential Bus (A/B)"]
        XY["XY-485 Auto Direction"]
    end

    subgraph SLAVE["🎛️ EMBEDDED CONTROLLER – ESP32"]
        MODBUS["Modbus RTU Slave ID 1<br/>UART2 RX16 / TX17"]
        REG["Holding / Input Registers"]
        FW["Motion Control<br/>nội suy cosin"]
        WATCH["⏱️ Watchdog 2 s → HOLD"]
        SENS["📳 2 × SW-420<br/>GPIO32 / GPIO33"]
        SERVO["⚙️ 6 Servo Channels · 50 Hz"]
    end

    USER <--> UI
    UI <--> IK
    UI <--> MM
    MM <-->|"RTU frame"| USB
    USB <--> BUS
    BUS <--> XY
    XY <--> MODBUS
    MODBUS <--> REG
    REG <--> FW
    FW --> SERVO
    SENS --> FW
    WATCH --> FW
    MM --> VIS
    MM --> LOG
    VIS --> UI

    classDef input fill:#E3F2FD,stroke:#1E88E5,stroke-width:2px,color:#0D47A1
    classDef ctrl fill:#E8F5E9,stroke:#43A047,stroke-width:2px,color:#1B5E20
    classDef comm fill:#FFF8E1,stroke:#F9A825,stroke-width:2px,color:#E65100
    classDef proc fill:#EDE7F6,stroke:#5E35B1,stroke-width:2px,color:#311B92
    classDef store fill:#E0F7FA,stroke:#00ACC1,stroke-width:2px,color:#006064
    classDef out fill:#FFEBEE,stroke:#E53935,stroke-width:2px,color:#B71C1C
    class USER,SENS input
    class UI,IK,MM,VIS proc
    class LOG,REG store
    class USB,BUS,XY,MODBUS comm
    class FW,WATCH ctrl
    class SERVO out
    style MASTER fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style COMM fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
    style SLAVE fill:#F8FAFC,stroke:#94A3B8,stroke-width:1px,stroke-dasharray:5 3,color:#334155
```

<sub>🟦 Đầu vào / cảm biến · 🟩 Vi điều khiển / bộ điều khiển · 🟨 Truyền thông · 🟪 Xử lý / AI · 🩵 Lưu trữ / Cloud · 🟥 Đầu ra / cơ cấu chấp hành</sub>

## 5. Nguyên lý hoạt động của hệ thống

### Bước 1: Khởi động hệ thống

- ESP32 khởi tạo các kênh Servo và cảm biến rung SW-420.
- UART2 được cấu hình để giao tiếp RS-485 thông qua module XY-485.
- ESP32 khởi tạo Modbus RTU Server với Slave ID = 1.
- Firmware thiết lập các Holding Registers và Input Registers.
- Ứng dụng SCADA khởi tạo giao diện điều khiển trên máy tính.

Theo firmware hiện tại, khi ESP32 khởi động hoặc reset, các kênh Servo được attach và robot được đưa ngay về tư thế HOME. Đây là một chuyển động thực tế của cơ cấu, không phải thao tác chỉ cập nhật giao diện.

### Bước 2: Thiết lập kết nối Modbus RTU

- Người vận hành chọn cổng USB–RS485 trên giao diện SCADA.
- Thiết lập Baudrate, Slave ID và thông số kết nối.
- Streamlit khởi tạo ModbusManager để quản lý cổng COM.
- Master đọc Holding Registers HR0–HR8 nhằm đồng bộ command sequence.
- Sau đó, Master bắt đầu đọc Input Registers IR0–IR36 theo chu kỳ khoảng 300 ms.

Nếu không nhận được phản hồi hợp lệ, giao diện chuyển sang trạng thái NO RESPONSE hoặc MODBUS OFFLINE.

### Bước 3: Tạo lệnh điều khiển

Người vận hành có thể tạo lệnh theo hai phương pháp:

**Điều khiển Joint Target:**

- Nhập góc đích cho J1, J2, J3, J4, J5 và Gripper.
- Chọn Speed Factor.
- Hệ thống kiểm tra giới hạn góc.
- Master đóng gói lệnh thành một block HR0–HR8.

**Điều khiển Cartesian:**

- Nhập tọa độ XYZ của tâm cổ tay.
- Bộ giải IK tính toán góc J1–J3.
- Người vận hành thiết lập J4, J5 và Gripper.
- Hệ thống kiểm tra nghiệm và giới hạn góc.
- Pose cuối cùng được gửi xuống ESP32 thông qua FC16.

### Bước 4: Truyền lệnh xuống ESP32

Laptop đóng vai trò Modbus Master, truyền yêu cầu qua USB–RS485 đến bus RS-485.

Module XY-485 thực hiện chuyển đổi RS-485 sang UART TTL và truyền dữ liệu đến UART2 của ESP32.

ESP32 tiếp nhận lệnh và kiểm tra:

- Command word có hợp lệ hay không.
- Command sequence có mới hay không.
- Sáu góc Servo có nằm trong giới hạn cho phép hay không.
- Speed Factor có hợp lệ hay không.

Nếu hợp lệ, ESP32 chấp nhận lệnh và bắt đầu quá trình nội suy chuyển động.

### Bước 5: Điều khiển chuyển động bằng nội suy

Firmware sử dụng phương pháp Cosine Ease-in/Ease-out để nội suy đồng bộ các góc Servo.

Công thức nội suy:

\[
s(t)=\frac{1-\cos(\pi u)}{2}
\]

Trong đó:

- \(u\) là tỷ lệ thời gian chuyển động đã hoàn thành.
- \(s(t)\) là hệ số nội suy.
- Góc từng khớp được tính từ vị trí bắt đầu đến vị trí đích theo hệ số nội suy.

Hệ thống xác định thời gian chuyển động dựa trên độ chênh lệch góc lớn nhất giữa các khớp và Speed Factor, sau đó cập nhật lệnh điều khiển Servo liên tục trong vòng lặp firmware.

### Bước 6: Phản hồi và giám sát

Trong quá trình hoạt động, ESP32 cập nhật Input Registers chứa:

- Góc lệnh/ước tính của sáu Servo.
- Góc đích của các khớp.
- PWM command.
- Trạng thái chuyển động.
- Trạng thái HOME, HOLD và ALARM.
- Trạng thái và bộ đếm sự kiện rung.
- Uptime.
- Số chu kỳ chuyển động hoàn thành.
- Số lệnh hợp lệ.
- Số lỗi và request Modbus.
- Mã exception gần nhất.
- Phiên bản firmware.

Laptop đọc toàn bộ dữ liệu thông qua FC04 và cập nhật giao diện SCADA.

Dữ liệu sau đó được đưa vào biểu đồ, bảng giám sát và hệ thống lưu trữ CSV.

### Bước 7: Xử lý mất kết nối

ESP32 có Communication Watchdog để giám sát thời gian kể từ request Modbus gần nhất.

Nếu không nhận được request trong khoảng 2 giây sau khi kết nối truyền thông đã được thiết lập:

- Firmware dừng quá trình nội suy chuyển động.
- Giữ vị trí lệnh hiện tại.
- Giữ Servo ở trạng thái có mô-men.
- Ghi nhận mã lỗi timeout và cập nhật trạng thái cảnh báo.

Phía SCADA cũng theo dõi timeout và exception. Khi xảy ra lỗi liên tiếp, ModbusManager thực hiện đóng kết nối cũ và kết nối lại có kiểm soát.

Quá trình reconnect không tự động chạy lại lệnh chuyển động trước đó và cũng không tự phát lệnh HOME.

## 6. Bản đồ thanh ghi Modbus

Dự án xây dựng Register Map thống nhất giữa phần mềm Python và firmware ESP32.

### Holding Registers – HR0 đến HR8

Dùng để truyền lệnh điều khiển từ Master xuống Slave.

| Register | Nội dung |
|---|---|
| HR0 | Command Word |
| HR1–HR6 | Góc đích sáu Servo ×10 |
| HR7 | Speed Factor |
| HR8 | Command Sequence |

Các lệnh chính trong Command Word:

- APPLY_POSE: Áp dụng pose mới.
- HOME: Di chuyển về tư thế HOME.
- HOLD: Dừng nội suy và giữ vị trí hiện tại.
- CLEAR_ALARMS_COUNTERS: Xóa cảnh báo và bộ đếm vận hành.

### Input Registers – IR0 đến IR36

Dùng để phản hồi dữ liệu từ ESP32 về Master.

| Register | Nội dung |
|---|---|
| IR0–IR5 | Góc lệnh/ước tính hiện tại |
| IR6–IR11 | Góc đích |
| IR12–IR17 | PWM command |
| IR18 | Status Word |
| IR19 | Speed Factor |
| IR20 | Trạng thái hai cảm biến rung |
| IR21–IR24 | Bộ đếm sự kiện rung |
| IR25–IR26 | Uptime |
| IR27–IR28 | Số chu kỳ chuyển động |
| IR29–IR30 | Số lệnh hợp lệ |
| IR31–IR32 | Số lỗi |
| IR33–IR34 | Số request Modbus |
| IR35 | Mã lỗi/exception gần nhất |
| IR36 | Phiên bản firmware |

Các địa chỉ trên là địa chỉ protocol zero-based. Ví dụ HR0 tương ứng ký hiệu truyền thống 40001, nhưng trong lời gọi API pymodbus sử dụng `address=0`.

## 7. Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Vi điều khiển | ESP32 |
| Firmware | Arduino C/C++ |
| Điều khiển Servo | ESP32Servo |
| Truyền thông công nghiệp | Modbus RTU |
| Tầng vật lý | RS-485 |
| Module chuyển đổi | USB–RS485, XY-485 |
| Modbus Embedded Library | modbus-esp8266 |
| SCADA Backend | Python |
| SCADA Frontend | Streamlit |
| Modbus Master Library | PyModbus 3.11.3 |
| Serial Communication | PySerial |
| Data Processing | NumPy, Pandas |
| Data Visualization | Plotly |
| Inverse Kinematics | Geometric IK |
| Vibration Sensors | SW-420 |
| Data Logging | CSV |

## 8. Kết quả kiểm thử và tình trạng dự án

Dự án đã xây dựng bộ kiểm thử phần mềm nhằm kiểm tra các thành phần quan trọng của hệ thống.

Các nhóm kiểm thử bao gồm:

- Kiểm tra mã hóa và giải mã góc Servo.
- Kiểm tra giới hạn HOME, MIN và MAX.
- Kiểm tra Command Word và Status Word.
- Kiểm tra Command Sequence và xử lý rollover.
- Kiểm tra giải mã đầy đủ 37 Input Registers.
- Kiểm tra các tình huống timeout và Modbus exception.
- Kiểm tra cơ chế reconnect.
- Kiểm tra khóa I/O khi có nhiều thao tác đọc/ghi.
- Kiểm tra bộ giải động học ngược.
- Kiểm tra chức năng ghi nhật ký CSV.

**Kết quả kiểm thử phần mềm trong lần rà soát mã nguồn:**

- 34 unit tests đã được thực thi.
- 34/34 test đạt yêu cầu trong môi trường kiểm tra.

Đây là kết quả kiểm thử phần mềm sử dụng các test hiện có. Việc kiểm chứng thời gian đáp ứng, độ chính xác chuyển động và độ ổn định của toàn bộ hệ thống vẫn cần được thực hiện riêng trên phần cứng thật.

## 9. Những hạn chế và hướng cải thiện

### 9.1. Hệ thống điều khiển Servo chưa có phản hồi vị trí thực

**Hạn chế:**

Đây là một trong những giới hạn kỹ thuật quan trọng nhất của dự án.

Hệ thống hiện sử dụng phương pháp điều khiển vòng hở (Open-loop Control). ESP32 gửi PWM đến Servo nhưng không có Encoder hoặc cảm biến vị trí độc lập để xác nhận góc thực tế của các khớp.

Do đó:

- Góc hiển thị trên SCADA là góc lệnh/ước tính từ thuật toán nội suy.
- PWM command là giá trị điều khiển được gửi đến Servo, không phải tín hiệu phản hồi.
- Hệ thống không thể xác định chính xác sai số giữa góc đặt và góc thực tế.
- Khi xảy ra kẹt cơ khí, trượt tải hoặc Servo không đạt vị trí yêu cầu, phần mềm có thể không phát hiện được.

**Hướng cải thiện:**

- Tích hợp Encoder hoặc cảm biến góc phù hợp cho các khớp.
- Xây dựng vòng điều khiển phản hồi vị trí.
- Tính toán sai số giữa vị trí đặt và vị trí đo.
- Nghiên cứu PID hoặc các phương pháp điều khiển phù hợp với đặc tính động học của robot.
- Xây dựng cơ chế phát hiện Servo không đạt vị trí yêu cầu.

### 9.2. Bộ giải động học ngược chưa giải quyết đầy đủ tư thế đầu công tác

**Hạn chế:**

Bộ giải IK hiện tại chỉ tính toán vị trí XYZ của tâm cổ tay bằng J1–J3.

J4 và J5 vẫn do người vận hành thiết lập trực tiếp. Hệ thống chưa giải quyết đầy đủ bài toán điều khiển vị trí và định hướng đầu công tác (TCP Pose).

Ngoài ra, bộ giải IK hiện tại chưa xét đến:

- Va chạm giữa các khâu robot.
- Va chạm với môi trường làm việc.
- Giới hạn mô-men và tải của Servo.
- Điểm kỳ dị cơ khí (Singularity).
- Ảnh hưởng của sai số lắp ráp và sai số kích thước các khâu.

**Hướng cải thiện:**

- Xây dựng mô hình động học thuận (Forward Kinematics).
- Nâng cấp bộ giải IK để xét cả vị trí và định hướng đầu công tác.
- Bổ sung mô hình 3D và kiểm tra va chạm.
- Kết hợp giới hạn cơ khí vào quá trình lập kế hoạch chuyển động.
- Kiểm chứng nghiệm IK bằng vị trí thực đo từ Encoder.

### 9.3. Chưa có hệ thống an toàn phần cứng hoàn chỉnh

**Hạn chế:**

Communication Watchdog hiện tại có thể dừng nội suy khi mất kết nối, nhưng không phải là hệ thống dừng khẩn cấp an toàn.

Firmware giữ Servo có mô-men sau khi mất truyền thông. Nếu xảy ra lỗi cơ khí hoặc mất nguồn, hệ thống chưa có đủ cảm biến để xác nhận trạng thái thực tế của robot.

Ngoài ra, việc ESP32 reset sẽ đưa các Servo về HOME ngay khi khởi tạo, có thể gây chuyển động ngoài dự kiến.

**Hướng cải thiện:**

- Bổ sung nút Emergency Stop vật lý, có khả năng ngắt nguồn công suất Servo theo thiết kế an toàn.
- Bổ sung công tắc giới hạn hành trình hoặc cảm biến xác nhận vị trí.
- Thiết kế trình tự khởi động an toàn, không tự động chạy HOME khi chưa kiểm tra điều kiện cơ khí.
- Xây dựng các trạng thái Fault, Recovery và Safe State rõ ràng.
- Phân biệt HOLD, Communication Watchdog và Emergency Stop.

### 9.4. Giám sát rung chưa đo được gia tốc vật lý

**Hạn chế:**

SW-420 hiện chỉ phát hiện trạng thái rung và đếm số sự kiện kích hoạt.

Dữ liệu xung/giây không thể hiện trực tiếp:

- Biên độ rung.
- Gia tốc thực tế.
- Tần số dao động.
- Hướng rung.
- Phổ rung của hệ thống cơ khí.

Vì vậy, hệ thống hiện tại chỉ phù hợp để theo dõi sự kiện rung tương đối, chưa đủ cơ sở để thực hiện phân tích dao động chuyên sâu hoặc chẩn đoán lỗi cơ khí.

**Hướng cải thiện:**

- Nghiên cứu tích hợp IMU như MPU6050 hoặc cảm biến gia tốc chuyên dụng.
- Thu thập dữ liệu gia tốc theo ba trục X, Y, Z.
- Phân tích RMS, Peak-to-Peak và Fast Fourier Transform (FFT).
- Xây dựng cơ sở dữ liệu rung trong các chế độ hoạt động khác nhau.
- Nghiên cứu phát hiện va chạm và bất thường cơ khí từ dữ liệu cảm biến.

### 9.5. Chưa có khả năng kiểm soát va chạm và tải trọng

**Hạn chế:**

Hệ thống hiện giới hạn góc Servo và kiểm tra vùng làm việc theo hình học IK, nhưng chưa có khả năng xác định chính xác tải trọng hoặc phát hiện va chạm thông qua lực và mô-men.

**Hướng cải thiện:**

- Bổ sung cảm biến dòng điện hoặc cảm biến lực phù hợp.
- Xây dựng cơ chế phát hiện tải bất thường.
- Bổ sung Collision Detection và giới hạn vùng hoạt động.
- Nghiên cứu lập kế hoạch chuyển động tối ưu để hạn chế va chạm và rung động.

### 9.6. Hệ thống truyền thông và ghi dữ liệu cần tiếp tục tối ưu

**Hạn chế:**

- Hệ thống đang sử dụng kết nối USB–RS485 trực tiếp với máy tính, phụ thuộc vào cổng COM và thiết bị chuyển đổi.
- Khi mất kết nối vật lý, quá trình điều khiển từ máy tính không thể tiếp tục.
- Dữ liệu CSV có thể tăng dung lượng khi hệ thống hoạt động trong thời gian dài.
- Hệ thống hiện chưa có cơ chế tự động xoay vòng và quản lý dung lượng nhật ký hoàn chỉnh.
- Chưa có cơ chế xác thực ở tầng ứng dụng Modbus RTU.

**Hướng cải thiện:**

- Bổ sung cơ chế quản lý và xoay vòng log theo thời gian hoặc dung lượng.
- Hoàn thiện xử lý lỗi và phục hồi truyền thông.
- Xây dựng cơ chế giám sát trạng thái thiết bị độc lập.
- Nghiên cứu kết nối SCADA qua Gateway công nghiệp hoặc Ethernet khi cần mở rộng.
- Tích hợp xác thực và kiểm soát quyền khi hệ thống được mở rộng sang mạng.

## 10. Định hướng phát triển

Các hướng phát triển tiếp theo của dự án:

1. **Closed-loop Control:** Tích hợp Encoder để phản hồi góc thực tế và xây dựng điều khiển vòng kín cho các khớp robot.
2. **Advanced Inverse Kinematics:** Hoàn thiện động học thuận/ngược, xét vị trí và định hướng đầu công tác.
3. **Collision Detection:** Xây dựng cơ chế phát hiện va chạm và giám sát giới hạn cơ khí.
4. **Vibration Analysis:** Tích hợp IMU và các thuật toán phân tích rung để đánh giá trạng thái cơ khí.
5. **Industrial Communication:** Nâng cấp khả năng chẩn đoán, giám sát và mở rộng giao tiếp Modbus.
6. **Safety System:** Bổ sung Emergency Stop, cảm biến giới hạn hành trình và cơ chế phục hồi an toàn.
7. **Data Analytics:** Phân tích dữ liệu vận hành để đánh giá độ ổn định và phát hiện bất thường của robot.

## 11. Hướng dẫn cài đặt và chạy dự án

### 11.1. Yêu cầu phần mềm

- Windows 10/11.
- Python 3.11.
- Arduino IDE hoặc Arduino CLI.
- Driver USB–RS485 tương ứng với thiết bị.
- Thư viện Arduino ESP32 Core 2.0.17.
- ESP32Servo 3.2.0.
- modbus-esp8266 4.1.0.

### 11.2. Cài đặt Python

Tạo môi trường ảo:

```powershell
py -3.11 -m venv .venv
```

Cài đặt thư viện:

```powershell
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 11.3. Nạp firmware ESP32

Mở file:

```text
Code_Robot_SCADA/Code_Robot_SCADA.ino
```

Cài đúng các thư viện đã nêu và chọn board ESP32 phù hợp với phần cứng thực tế.

Compile và upload firmware.

### 11.4. Chạy giao diện SCADA

Kết nối phần cứng và đảm bảo các chương trình khác không chiếm cổng COM của USB–RS485.

Chạy:

```powershell
.\run_scada.bat
```

Hoặc:

```powershell
.\.venv\Scripts\python.exe -m streamlit run app.py
```

Giao diện mặc định được mở tại:

```text
http://localhost:8501
```

Chọn đúng cổng USB–RS485, Baudrate 115200 và Slave ID 1, sau đó nhấn **Kết nối**.

Chỉ thực hiện các lệnh chuyển động sau khi đã kiểm tra nguồn cấp, vùng quét và giới hạn cơ khí của robot.

## 12. Cấu trúc dự án

```text
Robot_Arm_SCADA_RS485/
│
├── Code_Robot_SCADA/
│   └── Code_Robot_SCADA.ino
│
├── tests/
│   ├── test_csv_log_manager.py
│   ├── test_kinematics.py
│   ├── test_modbus_manager.py
│   └── test_modbus_map.py
│
├── report_assets/
│
├── app.py
├── modbus_manager.py
├── modbus_map.py
├── kinematics.py
├── csv_log_manager.py
│
├── test_modbus_master.py
├── test_rs485_modbusRTU.py
│
├── generate_ieee_report.py
├── generate_modbus_qa_docx.py
├── generate_six_objectives_guide.py
│
├── requirements.txt
├── run_scada.bat
├── README.md
└── .gitignore
```

## 🔐 Lỗ hổng còn tồn tại & hướng khắc phục (dành cho người tải về sử dụng)

> Đánh giá tĩnh mã nguồn ngày 13/12/2026. Dự án phục vụ **học tập**, chưa được kiểm thử bảo mật để dùng trong môi trường thật. Nếu tải về sử dụng, hãy đọc bảng dưới và khắc phục các mục 🔴 trước khi triển khai.

| # | Lỗ hổng | Vị trí | Mức | Rủi ro | Cách khắc phục |
|:-:|---|---|:-:|---|---|
| 1 | Giao diện SCADA điều khiển robot thật nhưng không có đăng nhập | `app.py` + `.streamlit/config.toml` (không đặt `server.address`) | 🔴 Cao | Ai cùng mạng LAN mở Network URL là gửi được lệnh góc/HOME tới cánh tay robot | Chạy `streamlit run app.py --server.address 127.0.0.1`; nếu cần truy cập từ xa thì đặt sau proxy có đăng nhập |
| 2 | E-STOP chỉ là phần mềm | `app.py` (banner/nút E-STOP), firmware | 🔴 Cao | Treo máy tính/Streamlit hoặc lỗi firmware thì không dừng được servo bằng phần mềm | Lắp nút E-STOP phần cứng cắt nguồn servo, độc lập ESP32 và máy tính |
| 3 | Modbus RTU không có xác thực | `modbus_manager.py` ⇄ `Code_Robot_SCADA.ino` (Slave ID 1, HR0–HR8) | 🟠 Trung bình | Thiết bị/chương trình nào nối vào bus RS-485 cũng ghi được thanh ghi lệnh | Giữ bus RS-485 nội bộ, không nối chung bus với thiết bị lạ; chỉ một Master mở cổng COM |
| 4 | Servo vòng hở, chưa giới hạn dòng/va chạm | firmware (đã có giới hạn góc `MIN_POS/MAX_POS`, watchdog 2 s → HOLD) | 🟠 Trung bình | Robot vẫn cố đi tới góc lệnh khi bị kẹt → nóng servo, gãy chi tiết in 3D, nguy hiểm cho tay người | Giữ khoảng cách an toàn khi chạy; thêm cảm biến dòng/encoder và giảm tốc độ mặc định |
| 5 | `unsafe_allow_html=True` | `app.py` (8 chỗ) | 🟡 Thấp | Hiện chỉ chèn HTML/CSS tĩnh nên an toàn; nếu chèn dữ liệu từ thiết bị/log vào HTML thì có thể bị chèn mã | Không đưa dữ liệu động vào các khối HTML này; dùng `st.text`/`st.metric` cho dữ liệu |
| 6 | Thư viện chỉ giới hạn theo khoảng phiên bản (`>=…,<…`) | `requirements.txt` | 🟡 Thấp | Bản vá nhỏ mới phát hành có thể đổi hành vi; không tái lập chính xác môi trường đã kiểm thử | Tạo môi trường ảo (`python -m venv .venv`), cài rồi `pip freeze > requirements.lock`; kiểm tra bằng `pip-audit` |

### ✅ Checklist trước khi chạy

- [ ] Chạy SCADA ở `127.0.0.1`.
- [ ] Lắp E-STOP phần cứng và dọn vùng quét của cánh tay trước khi gửi lệnh.
- [ ] Chỉ một chương trình mở cổng RS-485 tại một thời điểm.

## 13. Kết luận

Robot Arm SCADA là mô hình tích hợp giữa Robot Manipulation, Embedded Systems và Industrial Communication, tập trung vào điều khiển và giám sát cánh tay robot thông qua giao thức Modbus RTU trên RS-485.

Điểm nổi bật của dự án là kiến trúc Master–Slave rõ ràng, bản đồ thanh ghi Modbus được thiết kế thống nhất, cơ chế gửi lệnh đồng bộ sáu Servo bằng FC16, bộ giải động học ngược Cartesian, giám sát trạng thái vận hành và lưu trữ dữ liệu bằng CSV.

Dự án đã xây dựng được nền tảng điều khiển và giám sát robot bằng phần mềm SCADA, đồng thời tích hợp cơ chế chẩn đoán truyền thông và xử lý mất kết nối.

Tuy nhiên, hệ thống vẫn đang sử dụng điều khiển vòng hở, chưa có phản hồi vị trí thực từ Encoder và chưa có các cơ chế an toàn phần cứng đầy đủ. Đây là những vấn đề quan trọng cần tiếp tục nghiên cứu và cải thiện để nâng cấp hệ thống từ mô hình điều khiển thử nghiệm thành một hệ thống robot có độ tin cậy cao hơn.

---

**Project Category:** Robotics | SCADA | Embedded Systems | Industrial Communication | Modbus RTU | RS-485

**Core Architecture:** Python Streamlit SCADA Master → USB–RS485 → XY-485 → ESP32 Modbus RTU Slave → 6 Servo Channels

**Motion Planning:** Joint Target + Cartesian Inverse Kinematics

**Monitoring:** SW-420 Vibration Sensors + Modbus Telemetry + CSV Data Logging

**Project Status:** Academic Robotics Prototype – Ongoing Development
