# GUI_AutoBrakePedalTool: Hướng dẫn sử dụng

Phần mềm Windows điều khiển robot đạp ga/phanh trên Dyno. GUI nói chuyện với bộ điều khiển STM32 qua cáp USB-RS485. STM32 đọc tốc độ và % ga của xe qua CAN, rồi tự giữ xe ở tốc độ bạn đặt.

> **Phiên bản v1.0.0** (01/12/2026). Dùng với **firmware STM32 bản 29/11/2026**: file `STM32_linear.hex`, mã SHA256 bắt đầu bằng `a990f9e2`. GUI và firmware phải cùng phiên bản. Nếu dùng với firmware cũ, tab Testing sẽ báo *"Firmware STM32 chưa hỗ trợ Bài test tốc độ"*.

---

## Mục lục

1. [Chuẩn bị](#1-chuẩn-bị)
2. [Tải và cài đặt](#2-tải-và-cài-đặt)
3. [Kết nối với STM32](#3-kết-nối-với-stm32)
4. [Tab Thao tác: điều khiển tay](#4-tab-thao-tác-điều-khiển-tay)
5. [Tab Testing: Bài test tốc độ](#5-tab-testing-bài-test-tốc-độ)
6. [Tab Trace Error: xem lỗi](#6-tab-trace-error-xem-lỗi)
7. [Các tab dành cho người phát triển](#7-các-tab-dành-cho-người-phát-triển)
8. [Các cơ chế an toàn](#8-các-cơ-chế-an-toàn)
9. [File log](#9-file-log)
10. [Xử lý sự cố](#10-xử-lý-sự-cố)
11. [Lịch sử phiên bản](#11-lịch-sử-phiên-bản)

---

## 1. Chuẩn bị

| Cần có | Ghi chú |
|---|---|
| Máy tính **Windows 10 hoặc 11, 64-bit** | Không cần cài Python hay thư viện nào |
| **Adapter USB-RS485** | Cài driver theo loại chip trên adapter (CH340, CP210x hoặc FTDI). Cắm vào máy, mở *Device Manager → Ports (COM & LPT)*, phải thấy một cổng `COMx` |
| **Board STM32** đã nạp firmware đúng phiên bản | Xem dòng phiên bản ở đầu trang |
| Dây RS485 (A, B, GND) nối từ adapter tới board | GND chung giữa hai bên |
| Dây CAN nối board với xe | Cần cho Bài test tốc độ |

---

## 2. Tải và cài đặt

1. Mở mục **Releases** của repo này (cột bên phải trang GitHub).
2. Ở phiên bản mới nhất, tải file **`GUI_AutoBrakePedalTool_v1.0.0_win64.zip`**.
3. Chuột phải vào file zip, chọn **Extract All…**, rồi giải nén ra một thư mục, ví dụ `D:\GUI_AutoBrakePedalTool`.
   - ⚠️ Phải giải nén **cả thư mục**. File `GUI_AutoBrakePedalTool.exe` cần thư mục `_internal` nằm ngay cạnh. Không chép riêng file exe ra chỗ khác.
4. Nháy đúp **`GUI_AutoBrakePedalTool.exe`** để chạy.
   - Nếu Windows báo *"Windows protected your PC"*, bấm **More info → Run anyway**. Cảnh báo này xuất hiện vì phần mềm chưa có chữ ký số.

Lần chạy đầu tiên, phần mềm tự tạo file `config.json` (lưu thiết lập) và thư mục `logs\` (lưu nhật ký) ngay cạnh file exe.

**Cập nhật lên phiên bản mới:** tải file zip mới và giải nén ra thư mục mới. Nếu muốn giữ log cũ, chép thư mục `logs\` từ bản cũ sang.

---

## 3. Kết nối với STM32

1. Cấp nguồn cho board STM32. Sau khi khởi động, board tự đưa cả hai cơ cấu GA và PHANH về **Home**, rồi đứng chờ lệnh.
2. Mở phần mềm, ở tab **Thao tác**:
   - Bấm **Refresh COM**, rồi chọn đúng cổng ở ô **COM Port**.
   - Bấm **Connect**.
3. Kết nối thành công khi:
   - Trạng thái đổi từ **OFFLINE** sang đang kết nối, và dòng **Heartbeat** cập nhật liên tục.
   - Các ô trạng thái cập nhật vị trí và cảm biến Home của GA, PHANH.
   - Khối **Chẩn đoán RS485** có dòng **Clock STM32/CAN: HSE 8 MHz** và **FIFO UART: bật**.
4. Bấm **Disconnect** để ngắt kết nối.

> Từ lúc Connect, phần mềm tự ghi một file log mới (xem [mục 9](#9-file-log)).

---

## 4. Tab Thao tác: điều khiển tay

Tab này dùng để chạy thử, căn chỉnh hoặc đưa cơ cấu về vị trí an toàn.

**Thiết lập chung:**
- **Khoảng cách MOVE**: số mm cơ cấu di chuyển mỗi lần bấm Tiến hoặc Lùi.
- **Tốc độ STEP Hz** (tùy chọn): tốc độ motor, ví dụ `5000`. Để trống thì dùng giá trị mặc định.

**Mỗi cơ cấu (GA và PHANH) có 5 nút:**

| Nút | Tác dụng |
|---|---|
| **Tiến … theo mm** | Đạp vào thêm một khoảng bằng *Khoảng cách MOVE* |
| **Lùi … theo mm** | Nhả ra một khoảng bằng *Khoảng cách MOVE* |
| **Khóa cứng …** | Giữ chặt cơ cấu tại chỗ |
| **Thả lỏng …** | Thả motor (có thể đẩy cơ cấu bằng tay) |
| **Stop …** | Dừng chuyển động của cơ cấu đó |

**Nút chung:**
- **EMER — HOME CẢ HAI**: dừng mọi thứ (kể cả bài test) và đưa **cả GA lẫn PHANH về Home**. Đây là nút nên dùng khi cần dừng khẩn cấp.
- **Clear Fault**: xóa lỗi sau khi đã xử lý xong nguyên nhân. Chỉ được chấp nhận khi cả hai cơ cấu ở Home, motor đã dừng, CAN và heartbeat bình thường.

**Hai khối chẩn đoán** ở cột phải giúp kiểm tra đường truyền khi đang chạy:
- **Chẩn đoán CAN**:
  - Số frame tốc độ và ga nhận được phải **tăng đều**, khoảng +25 và +12 mỗi nửa giây.
  - **Tuổi** tín hiệu chỉ vài chục ms.
  - **REC** bằng 0 hoặc rất nhỏ.
  - Không xuất hiện thanh đỏ *"CẢNH BÁO CAN > 3000 ms"*.
- **Chẩn đoán RS485**:
  - Số byte và frame tăng đều.
  - Các bộ đếm lỗi bằng 0.

---

## 5. Tab Testing: Bài test tốc độ

PHANH ở Home, PID điều khiển GA để giữ xe ở **tốc độ mục tiêu**, và ga không bao giờ vượt **giới hạn ga**. Bạn có thể **đổi cả hai giá trị ngay trong lúc chạy**.

### Các bước

1. **Điều kiện trước khi chạy:**
   - Đã Connect.
   - Cả hai cơ cấu ở Home.
   - Xe đã bật, CAN tốc độ và CAN ga có dữ liệu.
   - Không có lỗi.
2. Nhập hai giá trị:
   - **Tốc độ mục tiêu (km/h)**: từ 0 đến **200** (trần cố định của Lab). Dùng dấu chấm hoặc dấu phẩy đều được.
   - **Giới hạn ga (%)**: từ 0 đến 99.
3. Bấm **Nạp**. Đợi cột **Test Monitor** bên phải hiện đúng hai giá trị vừa nhập. Đó là giá trị STM32 **thực sự đang giữ**.
4. Bấm **Bắt đầu**, kiểm tra hộp xác nhận rồi chọn **Yes**.
   - Các tab khác và các nút điều khiển tay bị khóa trong lúc chạy.
5. **Đổi thông số khi đang chạy:** sửa ô nhập rồi bấm **Nạp**. STM32 áp dụng ngay: tốc độ mục tiêu đổi một bước, PID tự tăng hoặc giảm ga.
6. Bấm **Dừng** để kết thúc. STM32 dừng PID và đưa GA/PHANH về Home. Giao diện mở khóa khi cột bên phải báo **"Đã dừng — cả hai cơ cấu đã Home"**.

### Cột Test Monitor (bên phải)

Cột này chỉ hiện giá trị **do STM32 gửi về**, không phải giá trị bạn đang gõ:

| Ô | Ý nghĩa |
|---|---|
| Tốc độ mục tiêu / Tốc độ thực | Tốc độ STM32 đang giữ / tốc độ đọc từ CAN |
| Ga mục tiêu / Ga thực | % ga PID yêu cầu / % ga đọc từ CAN |
| Giới hạn ga / Giới hạn tốc độ | Giới hạn đang áp dụng / trần 200 km/h |
| Tuổi CAN tốc độ / ga | Thời gian từ lần nhận CAN gần nhất (bình thường vài chục ms) |
| Trạng thái | Chờ nạp → Đã nạp → Đang chạy → Đang dừng → Đã dừng / Dừng do lỗi |

Ô nào hiện **"—"** là chưa có dữ liệu mới, hoặc tín hiệu CAN không hợp lệ.

### Bài test tự dừng khi
- Mất CAN tốc độ hoặc CAN ga quá **5 giây**.
- Mất kết nối với GUI quá **5 giây**.
- Có lỗi cơ cấu, ESTOP, lỗi PID hoặc mất nguồn.

Khi tự dừng, cơ cấu luôn về Home và lý do được hiện trong cột Test Monitor. Bài test **không tự chạy lại**: kiểm tra nguyên nhân rồi bấm **Bắt đầu** lại. Thông số vẫn được giữ, không cần Nạp lại.

---

## 6. Tab Trace Error: xem lỗi

Mở một file log CSV (xem [mục 9](#9-file-log)) để xem danh sách lỗi STM32 đã ghi lại. Mỗi lỗi có mã (ví dụ `FW-1901`), thời điểm, ý nghĩa và **cách xử lý gợi ý**.

---

## 7. Các tab dành cho người phát triển

Ba tab **Analyze Error**, **Tuning** và **Diagnostics** có **nền màu cam**. Chúng dùng để phân tích sâu và chỉnh PID, nên được khóa bằng mật khẩu.

- **Mật khẩu:** giờ hệ thống dạng **HHMM (24 giờ)** tại lúc bạn **nhấn Enter**. Ví dụ đồng hồ máy đang chỉ 13:50 thì nhập `1350`. Lúc 9:05 sáng thì nhập `0905`.
- Chỉ cần nhập **một lần** là mở cả ba tab, có hiệu lực tới khi đóng phần mềm.

| Tab | Dùng để |
|---|---|
| **Analyze Error** | Vẽ biểu đồ tốc độ, ga, tuổi CAN… theo thời gian từ file log |
| **Tuning** | Cấu hình và chạy thử PID. **Không dùng khi đang chạy Bài test tốc độ** |
| **Diagnostics** | Chấm điểm đường truyền CAN và RS485 từ file log: tần số nhận frame, lỗi bus, mất liên lạc. Kết quả có màu ĐẠT / CẢNH BÁO / KHÔNG ĐẠT. Bấm **Phân tích phiên đang ghi** để chấm ngay phiên hiện tại, và **Lưu báo cáo (.md)** để gửi đi |

---

## 8. Các cơ chế an toàn

- **Thoát phần mềm (nút X) luôn phải xác nhận.** Phím **Esc** không đóng phần mềm.
- **Tắt GUI, rút USB hoặc mất liên lạc RS485 quá 5 giây:** STM32 tự dừng PID và đưa GA/PHANH về Home, kể cả khi đang điều khiển tay.
- **Mất nguồn chính:** STM32 dùng pin dự phòng để đưa cơ cấu về Home. Sau khi có nguồn lại, phải bấm **Clear Fault** mới vận hành tiếp được.
- **EMER — HOME CẢ HAI** luôn bấm được khi đang kết nối, kể cả khi bài test đang chạy.

---

## 9. File log

- Mỗi lần **Connect**, phần mềm tạo một file mới trong thư mục `logs\` cạnh file exe, tên dạng `test_log_<ngày>_<giờ>.csv`. Đường dẫn file đang ghi hiện trong tab **Log** bên phải.
- File được đóng an toàn khi **Disconnect**, **thoát phần mềm** hoặc **mất cổng COM**.
- **Khi báo lỗi:** gửi kèm file log của phiên đó, và ghi lại **giờ xảy ra sự cố**.

---

## 10. Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Không thấy cổng COM | Cài driver adapter USB-RS485, cắm lại USB, bấm **Refresh COM** |
| Connect được nhưng **"MẤT PHẢN HỒI HEARTBEAT > 2S"** | Kiểm tra dây A/B (thử đảo A và B), GND chung, nguồn board. Xem mã nháy LED trên board |
| Đang chạy thì mất liên lạc | Ghi giờ và mã LED → rút cắm lại USB → nếu vẫn không phản hồi, **nhấn nút NRST trên board** (đừng tắt nguồn) → Connect lại. Gửi file log |
| Tab Testing báo *"Firmware STM32 chưa hỗ trợ Bài test tốc độ"* | Board đang chạy firmware cũ. Nạp firmware đúng phiên bản |
| **Bắt đầu** bị từ chối: *"Hãy bấm Nạp trước"* | Giá trị đang gõ khác giá trị STM32 đang giữ. Bấm **Nạp** rồi Bắt đầu lại |
| **Bắt đầu** bị từ chối vì CAN | Kiểm tra xe đã bật, dây CAN. Khối **Chẩn đoán CAN** phải có số frame tăng đều |
| Thanh đỏ **"CẢNH BÁO CAN > 3000 ms"** | CAN bị gián đoạn. Bài test tự dừng nếu vượt 5 giây. Gửi file log để phân tích |
| Không vào được tab cam | Nhập giờ hiện tại dạng HHMM theo đồng hồ của **chính máy đó**, rồi nhấn Enter |
| Windows chặn khi mở exe | **More info → Run anyway** |

---

## 11. Lịch sử phiên bản

### v1.0.0 (01/12/2026)
- **Bài test tốc độ** thay cho Heater / Hill / Max Speed: đổi tốc độ mục tiêu và giới hạn ga ngay khi đang chạy, trần 200 km/h.
- Tab **Diagnostics** chấm điểm đường CAN và RS485 từ file log.
- Thêm khối chẩn đoán RS485 và thông tin clock / FIFO trên tab Thao tác.
- Các tab người phát triển có nền cam và dùng chung mật khẩu.
- Thoát phần mềm phải xác nhận; phím Esc không còn đóng phần mềm.
- STM32 tự đưa cơ cấu về Home khi mất liên lạc với GUI, kể cả khi đang điều khiển tay.
