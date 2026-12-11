# Robot-Arm-SCADA-RS485
SCADA-based robotic arm control and monitoring using Modbus RTU over RS-485
# Smart Door Lock IoT – Face Recognition & PIN Authentication

## 1. Giới thiệu dự án

**Smart Door Lock IoT** là dự án nghiên cứu và phát triển hệ thống khóa cửa thông minh ứng dụng Internet of Things (IoT), Computer Vision và trí tuệ nhân tạo (AI) nhằm hỗ trợ kiểm soát ra vào, giám sát an ninh và điều khiển khóa cửa từ xa.

Hệ thống sử dụng vi điều khiển **ESP32-S3-CAM kết hợp camera OV3660** để thu nhận hình ảnh. Thay vì thực hiện toàn bộ quá trình xử lý AI trên vi điều khiển có tài nguyên hạn chế, dự án triển khai kiến trúc xử lý ngoài thiết bị (Off-board Processing): hình ảnh được truyền qua Wi-Fi đến máy tính chạy Python Flask để thực hiện phát hiện, trích xuất đặc trưng và nhận diện khuôn mặt.

Bên cạnh nhận diện khuôn mặt, hệ thống còn hỗ trợ xác thực bằng mã PIN, điều khiển cơ cấu khóa thông qua Servo và Relay, quản lý người dùng, theo dõi trạng thái thiết bị và lưu trữ lịch sử hoạt động bằng Firebase Cloud Firestore.

Dự án hướng tới xây dựng một mô hình khóa cửa IoT có khả năng giám sát và điều khiển tập trung, kết hợp xử lý AI với hệ thống phần cứng nhúng và nền tảng điện toán đám mây.

## 2. Mục tiêu dự án

- Xây dựng hệ thống khóa cửa thông minh sử dụng ESP32-S3-CAM và camera OV3660.
- Triển khai thuật toán nhận diện khuôn mặt để phân biệt người đã đăng ký (Known) và người chưa đăng ký (Unknown).
- Xây dựng cơ chế xác thực mã PIN, giới hạn số lần nhập sai và ghi nhận cảnh báo.
- Điều khiển cơ cấu đóng/mở khóa bằng Servo, Relay và LED trạng thái.
- Phát triển giao diện Web Dashboard để giám sát camera, quản lý khuôn mặt và điều khiển thiết bị từ xa.
- Tích hợp Firebase Authentication và Cloud Firestore để quản lý tài khoản, trạng thái thiết bị và lịch sử truy cập.

## 3. Các chức năng chính

### 3.1. Nhận diện khuôn mặt bằng AI

Hệ thống sử dụng pipeline nhận diện khuôn mặt gồm:

- **YuNet:** Phát hiện khuôn mặt trong hình ảnh.
- **SFace:** Căn chỉnh khuôn mặt và trích xuất vector đặc trưng 128 chiều (Face Embedding).
- **SVM RBF:** Phân loại khuôn mặt người quen và người lạ dựa trên vector đặc trưng.
- **Cosine Similarity:** Kiểm tra độ tương đồng giữa vector khuôn mặt đầu vào và vector đại diện của danh tính đã đăng ký.
- **Multi-frame Voting:** Sử dụng cơ chế bỏ phiếu trên 3 khung hình liên tiếp để ổn định kết quả nhận diện.

Hệ thống đưa ra ba trạng thái:

- Known: Nhận diện người đã đăng ký.
- Unknown: Phát hiện người chưa đăng ký.
- Identifying: Đang xác định danh tính hoặc kết quả chưa ổn định.

Khi xác nhận người quen, hệ thống có thể gửi lệnh mở cửa tự động nếu ESP32 đang trực tuyến và cửa đang ở trạng thái khóa.

Khi phát hiện người lạ, hệ thống lưu ảnh và ghi nhận sự kiện cảnh báo trên máy chủ.

### 3.2. Xác thực bằng mã PIN

- Cho phép người dùng đăng nhập và nhập mã PIN thông qua giao diện Web.
- Hỗ trợ đường nhập PIN từ bàn phím vật lý qua giao tiếp USB Host/USB-Serial.
- Mã PIN được lưu dưới dạng password hash trên Firebase Firestore thay vì lưu trực tiếp dưới dạng văn bản thuần.
- Giới hạn 3 lần nhập sai liên tiếp.
- Khi nhập sai đủ 3 lần, hệ thống tạm khóa xác thực trong 30 giây và thực hiện chụp ảnh cảnh báo nếu camera sẵn sàng.
- Hỗ trợ thay đổi mã PIN thông qua giao diện quản lý.

### 3.3. Điều khiển và giám sát thiết bị

- Điều khiển đóng/mở khóa thông qua Servo và Relay.
- Tự động đưa cơ cấu khóa về trạng thái khóa sau khoảng thời gian được cấu hình trong firmware.
- Sử dụng LED để hiển thị trạng thái khóa cửa.
- Theo dõi trạng thái kết nối ESP32, camera, Wi-Fi RSSI và thời gian hoạt động (Uptime).
- Hỗ trợ bật/tắt camera từ giao diện Web.
- Ghi nhận trạng thái và sự kiện hoạt động của hệ thống.

### 3.4. Web Dashboard và Cloud Database

Giao diện Web được xây dựng bằng Flask kết hợp HTML, CSS và JavaScript.

Các chức năng chính:

- Đăng ký và đăng nhập tài khoản.
- Dashboard giám sát hình ảnh camera và kết quả nhận diện AI.
- Điều khiển đóng/mở khóa cửa.
- Quản lý hồ sơ khuôn mặt: thêm, chụp ảnh mẫu, đổi tên và xóa.
- Quản lý mã PIN.
- Theo dõi lịch sử hoạt động và cảnh báo an ninh.
- Xuất nhật ký hoạt động dưới định dạng CSV.

Firebase được sử dụng để xác thực tài khoản và đồng bộ dữ liệu hệ thống thông qua Cloud Firestore.

## 4. Kiến trúc tổng thể của hệ thống

Dự án được tổ chức thành ba thành phần chính:

**1. ESP32-S3-CAM – Embedded Device**

Đóng vai trò thu nhận hình ảnh và điều khiển phần cứng tại cửa. Firmware sử dụng FreeRTOS để phân chia các tác vụ camera và truyền trạng thái thiết bị.

**2. Python Flask Server – AI Processing & Control**

Đóng vai trò máy chủ xử lý trung tâm. Tiếp nhận hình ảnh từ ESP32, thực hiện nhận diện khuôn mặt, xác thực PIN, phục vụ giao diện Web và chuyển lệnh điều khiển xuống thiết bị.

**3. Firebase Cloud – Authentication & Data Management**

Quản lý tài khoản người dùng, lưu trạng thái thiết bị, dữ liệu PIN đã băm, các sự kiện và lệnh điều khiển từ xa.

### Sơ đồ kiến trúc

```mermaid
flowchart TB
    U["Người dùng / Trình duyệt"]
    subgraph CLOUD["CLOUD PLATFORM"]
        FA["Firebase Authentication"]
        FS["Cloud Firestore"]
    end
    subgraph SERVER["AI PROCESSING SERVER - LAPTOP"]
        WEB["Flask Web Server"]
        AI["YuNet Face Detection"]
        SF["SFace Feature Extraction"]
        SVM["SVM RBF + Cosine Similarity"]
        PIN["PIN Authentication"]
        LOG["Event Logging"]
    end
    subgraph DEVICE["EMBEDDED DEVICE - ESP32-S3-CAM"]
        CAM["OV3660 Camera"]
        FW["ESP32 Firmware / FreeRTOS"]
        ACT["Servo + Relay + Status LEDs"]
        KP["USB Host / External Keypad"]
    end
    U <-->|"HTTP / API"| WEB
    U <-->|"Authentication"| FA
    WEB <-->|"Cloud Data"| FS
    CAM -->|"JPEG / HTTP"| AI
    AI --> SF --> SVM
    SVM --> WEB
    WEB --> PIN
    PIN --> LOG
    WEB <-->|"HTTP / Wi-Fi LAN"| FW
    FW --> ACT
    KP --> FW
    LOG --> FS
```

## 5. Nguyên lý hoạt động của hệ thống

### Bước 1: Khởi động và kết nối thiết bị

- ESP32-S3-CAM khởi tạo camera và các ngoại vi.
- Thiết bị kết nối Wi-Fi và xác định địa chỉ máy chủ Flask.
- Nếu chưa có cấu hình mạng hợp lệ, ESP32 có thể khởi tạo Access Point để người dùng cấu hình Wi-Fi.
- Flask khởi tạo mô hình SVM và kết nối Firebase Admin SDK.
- Máy chủ khởi động tiến trình nhận diện nền và Web Server tại cổng 5000.

### Bước 2: Thu nhận và truyền hình ảnh

- Camera OV3660 thu nhận hình ảnh theo chu kỳ cấu hình trong firmware (hiện tại khoảng 1 giây).
- ESP32 lưu khung hình JPEG mới nhất vào bộ đệm.
- Flask gửi yêu cầu HTTP GET đến endpoint `/capture` để lấy hình ảnh.
- ESP32 trả về dữ liệu JPEG kèm thông tin số thứ tự khung hình.
- Flask tiếp nhận và giải mã hình ảnh bằng OpenCV.

### Bước 3: Xử lý và nhận diện khuôn mặt

Hình ảnh được đưa vào pipeline AI:

1. YuNet phát hiện khuôn mặt.
2. Hệ thống chọn khuôn mặt có diện tích lớn nhất trong khung hình.
3. SFace thực hiện căn chỉnh và trích xuất vector đặc trưng 128 chiều.
4. SVM RBF phân loại danh tính dựa trên mô hình đã huấn luyện.
5. Cosine Similarity được sử dụng để kiểm tra độ tương đồng.
6. Kết quả được đưa qua cơ chế bỏ phiếu 3 khung hình liên tiếp.

Sau đó, Flask cập nhật trạng thái nhận diện và hình ảnh có gắn nhãn để hiển thị trên Dashboard.

### Bước 4: Xác thực và điều khiển khóa cửa

Hệ thống hiện có các luồng truy cập riêng:

**Luồng nhận diện khuôn mặt:**

- Khi nhận diện thành công người đã đăng ký, Flask kiểm tra trạng thái ESP32 và trạng thái cửa.
- Nếu thiết bị đang trực tuyến và cửa đang khóa, Flask gửi lệnh mở cửa qua HTTP.
- ESP32 điều khiển Servo và Relay để thực hiện quá trình mở khóa.
- Firmware tự động đưa cơ cấu về trạng thái khóa sau thời gian cấu hình.

**Luồng xác thực PIN:**

- Người dùng nhập PIN trên giao diện Web hoặc bàn phím vật lý được hỗ trợ.
- Flask lấy mã PIN đã băm từ Firestore và kiểm tra thông tin nhập vào.
- Nếu đúng, máy chủ gửi lệnh mở khóa đến ESP32.
- Nếu sai, hệ thống cập nhật số lần thử còn lại.
- Khi sai đủ 3 lần, hệ thống khóa thử trong 30 giây và lưu ảnh cảnh báo nếu camera sẵn sàng.

Ngoài hai luồng trên, người dùng đã đăng nhập cũng có thể điều khiển cửa trực tiếp từ Dashboard.

### Bước 5: Đồng bộ dữ liệu và giám sát

ESP32 gửi heartbeat về Flask theo chu kỳ khoảng 2 giây, bao gồm:

- Trạng thái camera.
- Trạng thái khóa cửa theo firmware.
- Wi-Fi RSSI.
- Uptime.
- Trạng thái kết nối bàn phím USB.

Flask sử dụng thông tin heartbeat để xác định thiết bị Online/Offline và cập nhật Dashboard.

Thông tin tài khoản, trạng thái thiết bị, mã PIN đã băm và sự kiện được đồng bộ lên Firebase Cloud Firestore. Dataset, mô hình AI và một số ảnh/log vẫn được lưu cục bộ trên máy tính chạy Flask.

## 6. Công nghệ sử dụng

| Thành phần | Công nghệ |
|---|---|
| Vi điều khiển | ESP32-S3-CAM |
| Camera | OV3660 |
| Firmware | Arduino C/C++, ESP32 Arduino Core |
| Đa nhiệm nhúng | FreeRTOS |
| Giao tiếp thiết bị | Wi-Fi, HTTP/REST API |
| Backend | Python, Flask |
| Xử lý ảnh | OpenCV, NumPy |
| Face Detection | YuNet |
| Face Recognition | SFace |
| Machine Learning | SVM RBF, KNN |
| Feature Matching | Cosine Similarity |
| Web Frontend | HTML, CSS, JavaScript |
| Authentication | Firebase Authentication |
| Cloud Database | Firebase Cloud Firestore |
| Actuator | Servo, Relay, LED |
| Giao tiếp bàn phím mở rộng | USB Host, USB-Serial/FTDI |

## 7. Kết quả và tình trạng đánh giá

Theo hồ sơ kiểm thử đi kèm dự án:

- Pipeline nhận diện YuNet + SFace + SVM/KNN đã được triển khai trên máy chủ Flask.
- Hệ thống đã ghi nhận 893 kết luận nhận diện trong nhật ký vận hành camera. Tuy nhiên, dữ liệu này chưa có nhãn thực tế (Ground Truth), nên chưa thể sử dụng để tính chính xác tỷ lệ nhận diện ngoài hiện trường.
- Firestore ghi nhận 38 sự kiện kiểm thử xác thực và điều khiển cửa, gồm 11 lượt nhập đúng PIN, 13 lượt nhập sai, 6 lượt kích hoạt khóa tạm thời, 2 lượt đổi PIN và 6 lượt điều khiển khóa thủ công.
- Báo cáo có ghi nhận kết quả đo bổ sung về độ chính xác offline: SVM đạt 92,80% và KNN đạt 80,76%. Tuy nhiên, lần đo này chưa có đầy đủ ma trận nhầm lẫn và số lượng mẫu đối chứng để xác nhận khả năng tổng quát hóa.

Các kết quả trên thể hiện hệ thống đã có các thành phần phần mềm và chức năng cốt lõi, nhưng chưa đồng nghĩa với việc hệ thống đã đạt tiêu chuẩn triển khai an ninh thực tế.

## 8. Những hạn chế và hướng cải thiện

### 8.1. Độ chính xác và độ tin cậy của nhận diện khuôn mặt

**Hạn chế:**

- Dataset hiện có số lượng người đã đăng ký còn hạn chế, mới tập trung vào một danh tính KNOWN.
- Chưa có đủ dữ liệu đa dạng về góc mặt, ánh sáng, khoảng cách và phụ kiện.
- Nhật ký nhận diện thực tế chưa có Ground Truth để đánh giá FAR, FRR và độ chính xác thực địa.
- Hệ thống ưu tiên khuôn mặt lớn nhất nên chưa xử lý đầy đủ tình huống nhiều người cùng xuất hiện.

**Hướng cải thiện:**

- Thu thập dữ liệu từ nhiều người dùng và nhiều phiên chụp độc lập.
- Xây dựng bộ kiểm thử có nhãn thực tế.
- Đánh giá bằng Confusion Matrix, FAR, FRR, Precision, Recall và F1-score.
- Cải thiện khả năng nhận diện nhiều khuôn mặt và xử lý các trường hợp khó.

### 8.2. Chưa có cơ chế chống giả mạo khuôn mặt

**Hạn chế:**

Hệ thống hiện chủ yếu dựa trên ảnh khuôn mặt để nhận diện, chưa triển khai cơ chế Liveness Detection. Do đó, vẫn có nguy cơ bị đánh lừa bằng ảnh in hoặc hình ảnh phát lại từ màn hình.

**Hướng cải thiện:**

- Nghiên cứu Face Anti-Spoofing.
- Bổ sung kiểm tra chuyển động đầu, chớp mắt hoặc các đặc trưng sinh trắc học động.
- Đánh giá khả năng chống giả mạo trong điều kiện ánh sáng và môi trường khác nhau.

### 8.3. Chưa kết hợp Face Recognition và PIN thành xác thực đa yếu tố

**Hạn chế:**

Các luồng nhận diện khuôn mặt và PIN hiện đang hoạt động độc lập. Nhận diện người quen có thể tự gửi lệnh mở cửa mà không yêu cầu PIN thứ hai. Ngoài ra, API điều khiển cửa thủ công chỉ yêu cầu xác thực tài khoản Web, không bắt buộc nhập PIN.

**Hướng cải thiện:**

- Thiết kế cơ chế xác thực kết hợp Face AND PIN khi yêu cầu mức bảo mật cao.
- Xây dựng trạng thái xác thực và thời hạn hiệu lực rõ ràng.
- Kiểm soát quyền điều khiển cửa theo vai trò người dùng.
- Không cho phép lệnh mở cửa vượt qua chính sách xác thực đã thiết lập.

### 8.4. Bảo mật giao tiếp và quản lý khóa

**Hạn chế:**

- Giao tiếp giữa ESP32 và Flask hiện sử dụng HTTP, chưa mã hóa TLS.
- Một số khóa API, token và giá trị mặc định vẫn được khai báo trực tiếp trong mã nguồn firmware hoặc backend.
- Cơ chế giới hạn PIN sai hiện lưu trạng thái thử sai trong bộ nhớ tiến trình, chưa có cơ chế chia sẻ và duy trì trạng thái khi máy chủ khởi động lại.

**Hướng cải thiện:**

- Sử dụng HTTPS/TLS cho các kênh truyền dữ liệu phù hợp.
- Chuyển secret sang biến môi trường hoặc hệ thống quản lý bí mật.
- Thay đổi khóa mặc định và định kỳ luân chuyển token.
- Hoàn thiện cơ chế rate limiting và lưu trạng thái khóa tạm thời bền vững.

### 8.5. Phụ thuộc vào máy chủ và kết nối Internet

**Hạn chế:**

- Quá trình nhận diện AI được thực hiện trên máy tính chạy Flask, không chạy độc lập trên ESP32.
- Khi máy tính tắt hoặc Flask dừng, quá trình nhận diện và trung chuyển lệnh không thể hoạt động.
- Các chức năng xác thực PIN và đồng bộ dữ liệu phụ thuộc vào Firebase Firestore.
- Chưa có cơ chế xác thực dự phòng khi mất Internet.

**Hướng cải thiện:**

- Nghiên cứu cơ chế lưu trữ cục bộ dự phòng bằng SQLite.
- Xây dựng cơ chế hoạt động an toàn khi mất Internet.
- Tách các chức năng điều khiển thiết yếu khỏi các dịch vụ Cloud.
- Nghiên cứu triển khai mô hình AI nhẹ trên thiết bị Edge hoặc một máy chủ nhúng độc lập.

### 8.6. Chưa hoàn thiện đánh giá phần cứng và vận hành dài hạn

**Hạn chế:**

- Chưa có đầy đủ số liệu đo thời gian phản hồi đầu-cuối.
- Chưa có báo cáo kiểm thử vận hành liên tục 24 giờ.
- Chưa có cảm biến xác nhận vị trí chốt cửa thực tế; trạng thái hiện được cập nhật chủ yếu từ lệnh và firmware.
- Cần hoàn thiện sơ đồ nguyên lý, nguồn cấp và kiểm chứng cơ cấu chấp hành khi chịu tải thực tế.

**Hướng cải thiện:**

- Thực hiện kiểm thử thời gian phản hồi tối thiểu 20 lượt.
- Kiểm thử độ ổn định liên tục 24 giờ.
- Bổ sung cảm biến trạng thái cửa hoặc chốt khóa.
- Hoàn thiện sơ đồ mạch, quản lý nguồn riêng cho Servo/Relay và hệ thống bảo vệ điện.

## 9. Định hướng phát triển

Trong các giai đoạn tiếp theo, dự án có thể phát triển theo các hướng:

1. **Advanced Face Recognition:** Cải thiện chất lượng dữ liệu và đánh giá mô hình nhận diện trong điều kiện thực tế.
2. **Multi-factor Authentication:** Kết hợp Face Recognition, PIN và các yếu tố xác thực bổ sung.
3. **Edge AI:** Nghiên cứu triển khai suy luận AI trên thiết bị biên để giảm phụ thuộc vào máy tính trung tâm.
4. **Secure IoT Communication:** Hoàn thiện mã hóa, xác thực thiết bị và quản lý khóa giao tiếp.
5. **Reliable Embedded Control:** Bổ sung cơ chế giám sát trạng thái cửa, watchdog và phục hồi khi xảy ra lỗi.
6. **Offline Operation:** Xây dựng khả năng hoạt động an toàn khi mất kết nối Internet hoặc Cloud.

## 10. Kết luận

Dự án Smart Door Lock IoT là mô hình tích hợp giữa hệ thống nhúng, Internet of Things, xử lý ảnh và trí tuệ nhân tạo. Điểm nổi bật của dự án là kiến trúc xử lý AI ngoài thiết bị, kết hợp ESP32-S3-CAM với máy chủ Python Flask và Firebase Cloud Firestore.

Hệ thống đã triển khai được các thành phần cốt lõi gồm thu nhận hình ảnh, nhận diện khuôn mặt bằng YuNet + SFace + SVM, xác thực PIN, điều khiển cơ cấu khóa và giám sát qua Web Dashboard.

Tuy nhiên, dự án vẫn cần tiếp tục cải thiện về bảo mật, chống giả mạo, xác thực đa yếu tố, khả năng hoạt động ngoại tuyến và kiểm thử độ tin cậy trước khi có thể hướng đến ứng dụng khóa cửa trong môi trường thực tế.

---

**Project Category:** Internet of Things (IoT) | Embedded Systems | Computer Vision | Artificial Intelligence | Smart Home Automation

**Core Architecture:** ESP32-S3-CAM → Python Flask AI Server → Firebase Cloud Firestore

**AI Pipeline:** YuNet → SFace (128-D Embedding) → SVM RBF + Cosine Similarity → Multi-frame Voting

**Project Status:** Academic Prototype – Ongoing Improvement
