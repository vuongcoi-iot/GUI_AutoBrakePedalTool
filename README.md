# GUI_AutoBrakePedalTool: Hướng dẫn sử dụng

Phần mềm trên máy tính Windows để điều khiển robot đạp ga/phanh khi chạy xe trên Dyno. Robot tự đạp ga để giữ xe ở tốc độ bạn đặt, và không bao giờ đạp quá giới hạn ga bạn cho phép.

> **Phiên bản v0.0.3.** Robot cần được nạp phần mềm điều khiển (firmware) **bản 29/11/2026 trở lên**. Nếu tab Testing báo *"Firmware STM32 chưa hỗ trợ Bài test tốc độ"*, hãy báo người phụ trách thiết bị.

---

## Mục lục

1. [Chuẩn bị](#1-chuẩn-bị)
2. [Cài đặt](#2-cài-đặt)
3. [Kết nối với robot](#3-kết-nối-với-robot)
4. [Tab Thao tác: điều khiển tay](#4-tab-thao-tác-điều-khiển-tay)
5. [Tab Testing: Bài test tốc độ](#5-tab-testing-bài-test-tốc-độ)
6. [Khi mất kết nối trong lúc chạy](#6-khi-mất-kết-nối-trong-lúc-chạy)
7. [Tab Trace Error: xem lỗi](#7-tab-trace-error-xem-lỗi)
8. [Các tab nền cam](#8-các-tab-nền-cam)
9. [An toàn](#9-an-toàn)
10. [File log](#10-file-log)
11. [Xử lý sự cố](#11-xử-lý-sự-cố)
12. [Cập nhật phần mềm](#12-cập-nhật-phần-mềm)
13. [Lịch sử phiên bản](#13-lịch-sử-phiên-bản)

---

## 1. Chuẩn bị

| Cần có | Ghi chú |
|---|---|
| Máy tính **Windows 10 hoặc 11, 64-bit** | Không cần cài thêm phần mềm nào khác |
| **Cáp USB-RS485** | Cắm vào máy tính. Nếu máy chưa nhận, cài driver theo tên chip in trên cáp (CH340, CP210x hoặc FTDI) |
| **Bộ điều khiển robot** | Do người phụ trách thiết bị chuẩn bị sẵn |
| Dây nối từ cáp USB-RS485 tới bộ điều khiển | Nối đủ **3 dây A, B, GND** |
| Dây nối bộ điều khiển với xe (dây CAN) | Cần cho Bài test tốc độ |

---

## 2. Cài đặt

1. Mở mục **Releases** của trang này (cột bên phải trang GitHub).
2. Ở phiên bản có nhãn **Latest**, tải file **`GUI_AutoBrakePedalTool_v…_win64.zip`**.
3. Chuột phải vào file zip, chọn **Extract All…**, giải nén vào một thư mục, ví dụ `D:\GUI_AutoBrakePedalTool`.
   - ⚠️ Giữ nguyên **cả thư mục** sau khi giải nén. Không chép riêng file `.exe` ra chỗ khác.
   - ⚠️ Không giải nén vào `C:\Program Files` (ở đó phần mềm không tự cập nhật được). Nên để ở ổ `D:\`, `Documents` hoặc `Desktop`.
4. Nháy đúp **`GUI_AutoBrakePedalTool.exe`** để chạy.
   - Nếu Windows báo *"Windows protected your PC"*, bấm **More info → Run anyway**.
5. **Nên làm:** tạo shortcut ra Desktop. Chuột phải vào `GUI_AutoBrakePedalTool.exe` → **Send to → Desktop (create shortcut)**. Trên Windows 11, bấm **Show more options** trước để thấy mục Send to. Shortcut này vẫn dùng được sau mỗi lần cập nhật.

Phần mềm tự nhớ các thiết lập (cổng COM, thông số đã nhập) cho lần mở sau.

---

## 3. Kết nối với robot

1. Bật nguồn bộ điều khiển. Robot tự đưa cả GA và PHANH về vị trí **Home** (nhả hết), rồi đứng chờ.
2. Mở phần mềm, ở tab **Thao tác**:
   - Bấm **Refresh COM**, rồi chọn cổng ở ô **COM Port**.
   - Bấm **Connect**.
3. Kết nối thành công khi:
   - Trạng thái không còn là **OFFLINE**, dòng **Heartbeat** cập nhật liên tục.
   - Các ô trạng thái hiện vị trí của GA và PHANH.
4. Bấm **Disconnect** để ngắt kết nối.

> Không biết chọn cổng nào? Rút cáp USB ra, bấm **Refresh COM**, rồi cắm lại và bấm **Refresh COM** lần nữa. Cổng vừa xuất hiện là cổng của cáp.

---

## 4. Tab Thao tác: điều khiển tay

Dùng để chạy thử, căn chỉnh hoặc đưa cơ cấu về vị trí an toàn.

**Thiết lập chung:**
- **Khoảng cách MOVE**: số mm cơ cấu đi mỗi lần bấm Tiến hoặc Lùi.
- **Tốc độ STEP Hz** (không bắt buộc): tốc độ di chuyển, ví dụ `5000`. Để trống thì dùng tốc độ mặc định.

**Mỗi cơ cấu (GA và PHANH) có 5 nút:**

| Nút | Tác dụng |
|---|---|
| **Tiến … theo mm** | Đạp vào thêm một khoảng bằng *Khoảng cách MOVE* |
| **Lùi … theo mm** | Nhả ra một khoảng bằng *Khoảng cách MOVE* |
| **Khóa cứng …** | Giữ chặt cơ cấu tại chỗ |
| **Thả lỏng …** | Thả cơ cấu, có thể đẩy bằng tay |
| **Stop …** | Dừng cơ cấu đó |

**Nút chung:**
- **EMER — HOME CẢ HAI**: dừng mọi chuyển động và đưa **cả GA lẫn PHANH về Home**. Đây là nút dừng khẩn cấp khi điều khiển tay. (Trong lúc Bài test tốc độ chạy, dùng nút **Dừng** ở tab Testing.)
- **Clear Fault**: xóa lỗi sau khi đã xử lý xong nguyên nhân. Chỉ bấm được khi cả hai cơ cấu đang đứng yên ở Home.

**Hai khối chẩn đoán** ở cột phải cho biết kết nối có ổn không:
- **Chẩn đoán CAN** (tín hiệu từ xe): ổn khi các con số **tăng đều**, ô **Tuổi** chỉ vài chục ms, và không có thanh đỏ *"CẢNH BÁO CAN > 3000 ms"*.
- **Chẩn đoán RS485** (kết nối với máy tính): ổn khi các con số tăng đều và các ô đếm lỗi đứng yên ở 0.

---

## 5. Tab Testing: Bài test tốc độ

Robot giữ PHANH ở Home và tự đạp GA để giữ xe ở **tốc độ mục tiêu**, không bao giờ đạp quá **giới hạn ga**. Bạn có thể **đổi cả hai giá trị ngay trong lúc chạy**.

### Các bước

1. **Trước khi chạy, kiểm tra:**
   - Đã Connect.
   - Cả hai cơ cấu ở Home.
   - Xe đã bật, khối **Chẩn đoán CAN** có số tăng đều.
   - Không có lỗi.
2. Nhập hai giá trị:
   - **Tốc độ mục tiêu (km/h)**: từ 0 đến **200**. Dùng dấu chấm hay dấu phẩy đều được.
   - **Giới hạn ga (%)**: từ 0 đến 99.
3. Bấm **Nạp**. Đợi bảng **Test Monitor** bên phải hiện đúng hai giá trị vừa nhập: đó là giá trị robot **thực sự đang dùng**.
4. Bấm **Bắt đầu**, đọc hộp xác nhận rồi chọn **Yes**.
   - Trong lúc chạy, phần mềm giữ bạn ở tab Testing, các tab khác và các nút điều khiển tay (kể cả EMER) bị khóa. Nút **Dừng** luôn bấm được.
5. **Đổi thông số khi đang chạy:** sửa ô nhập rồi bấm **Nạp**. Robot áp dụng ngay.
6. Bấm **Dừng** để kết thúc. Robot nhả ga và đưa GA/PHANH về Home. Các nút mở khóa lại khi Test Monitor báo **"Đã dừng — cả hai cơ cấu đã Home"**.

### Bảng Test Monitor (bên phải)

Bảng này hiện giá trị **robot gửi về**, không phải giá trị bạn đang gõ:

| Ô | Ý nghĩa |
|---|---|
| Tốc độ mục tiêu / Tốc độ thực | Tốc độ robot đang giữ / tốc độ thực của xe |
| Ga mục tiêu / Ga thực | % ga robot muốn đạp / % ga thực của xe |
| Giới hạn ga / Giới hạn tốc độ | Giới hạn đang áp dụng / mức tối đa 200 km/h |
| Tuổi CAN tốc độ / ga | Thời gian từ lần cuối nhận được tín hiệu của xe (bình thường vài chục ms) |
| Trạng thái | Chờ nạp → Đã nạp → Đang chạy → Đang dừng → Đã dừng / Dừng do lỗi |

Ô hiện **"—"** nghĩa là chưa có dữ liệu, hoặc tín hiệu từ xe không hợp lệ.

### Bài test tự dừng khi
- Mất tín hiệu tốc độ hoặc tín hiệu ga của xe quá **5 giây**.
- Robot không nhận được tín hiệu từ máy tính quá **5 giây** (rút cáp, tắt phần mềm…).
- Cơ cấu gặp lỗi, có dừng khẩn cấp, hoặc mất nguồn.

Khi tự dừng, cơ cấu luôn về Home và lý do hiện trong Test Monitor. Bài test **không tự chạy lại**: xử lý nguyên nhân rồi bấm **Bắt đầu** lại. Thông số vẫn được giữ, không cần Nạp lại.

---

## 6. Khi mất kết nối trong lúc chạy

Khi phần mềm không nhận được phản hồi từ robot quá 2 giây, tab Thao tác hiện thanh **"MẤT PHẢN HỒI HEARTBEAT > 2S"** và tab Testing báo **"Mất phản hồi STM32"**.

⚠️ **Đừng coi đó là robot đã dừng.** Có trường hợp robot vẫn nghe được máy tính, chỉ là máy tính không nghe được robot. Khi đó robot **vẫn tiếp tục chạy bài test** và không tự về Home.

**Hãy làm ngay:**
1. Bấm **Dừng** ở tab Testing (khi đang điều khiển tay thì bấm **EMER — HOME CẢ HAI** ở tab Thao tác). Nút này vẫn bấm được khi mất phản hồi, và robot thường vẫn nhận được lệnh dù màn hình không xác nhận.
2. **Nhìn trực tiếp vào robot và xe** để chắc chắn ga đã nhả và cơ cấu đã về Home.
3. Nếu robot vẫn chưa dừng: **rút cáp USB-RS485** khỏi máy tính. Sau 5 giây không nhận được tín hiệu, robot tự dừng và về Home.

Trong lúc mất phản hồi, phần mềm **từ chối** Nạp, Bắt đầu và các lệnh điều khiển tay, để không gửi thiết lập mới khi không biết robot có nhận được hay không. Chỉ các lệnh dừng còn được gửi.

Sau đó làm theo dòng *"Đang chạy thì mất kết nối"* ở [mục 11](#11-xử-lý-sự-cố).

---

## 7. Tab Trace Error: xem lỗi

Mở một file log (xem [mục 10](#10-file-log)) để xem danh sách lỗi đã xảy ra. Mỗi lỗi có mã (ví dụ `FW-1901`), thời điểm, ý nghĩa và **cách xử lý gợi ý**.

---

## 8. Các tab nền cam

Các tab **Analyze Error**, **Tuning**, **Diagnostics** và **RS485 Test** có nền màu cam. Đây là các tab dành cho kỹ thuật viên, được khóa bằng mật khẩu. Khi sử dụng bình thường, bạn **không cần mở** các tab này.

Nếu lỡ bấm vào, một hộp nhập mật khẩu sẽ hiện ra. Bấm **Hủy** để quay lại.

---

## 9. An toàn

- **Nút dừng luôn bấm được** khi đang kết nối, kể cả khi đang mất phản hồi: **Dừng** (tab Testing) trong lúc chạy Bài test tốc độ, **EMER — HOME CẢ HAI** (tab Thao tác) trong các trường hợp còn lại.
- **Tắt phần mềm hoặc rút cáp USB:** sau 5 giây robot tự dừng và đưa GA/PHANH về Home, kể cả khi đang điều khiển tay.
- **Mất nguồn chính:** robot dùng pin dự phòng để đưa cơ cấu về Home. Khi có nguồn lại, phải bấm **Clear Fault** mới dùng tiếp được.
- **Thoát phần mềm (nút X) luôn phải xác nhận.** Phím **Esc** không đóng phần mềm.
- Khi mất phản hồi, xem [mục 6](#6-khi-mất-kết-nối-trong-lúc-chạy).

---

## 10. File log

- Mỗi lần **Connect**, phần mềm ghi một file mới vào thư mục **`logs`** nằm trong thư mục phần mềm, tên dạng `test_log_<ngày>_<giờ>.csv`. Đường dẫn file đang ghi hiện ở tab **Log** bên phải.
- File được đóng an toàn khi **Disconnect**, khi **thoát phần mềm** hoặc khi **rút cáp USB**.
- **Khi báo lỗi cho người phụ trách:** gửi kèm file log của lần chạy đó, ghi lại **giờ xảy ra sự cố** và **số lần đèn LED trên bộ điều khiển nháy** (nếu có).

---

## 11. Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Không thấy cổng COM | Cắm lại cáp USB, bấm **Refresh COM**. Nếu vẫn không thấy, cài driver cho cáp USB-RS485 |
| Connect được nhưng hiện **"MẤT PHẢN HỒI HEARTBEAT > 2S"** ngay từ đầu | Kiểm tra nguồn bộ điều khiển, dây A/B/GND (thử đổi chỗ A và B), đúng cổng COM chưa |
| Đang chạy thì mất kết nối | 1. Làm theo [mục 6](#6-khi-mất-kết-nối-trong-lúc-chạy) để robot dừng an toàn. 2. Ghi lại giờ và số lần đèn LED nháy. 3. Bấm **Disconnect**, rút cáp USB ra cắm lại, rồi **Connect**. 4. Nếu vẫn không được: nhấn nút **RESET** trên bộ điều khiển, rồi Connect lại. 5. Nếu vẫn không được: tắt nguồn bộ điều khiển, đợi vài giây, bật lại. Gửi file log cho người phụ trách |
| Hay bị mất kết nối dù dây chắc chắn | Thử **rút sạc laptop** (chạy bằng pin) và chạy lại xem còn bị không. Báo kết quả cho người phụ trách |
| Tab Testing báo *"Firmware STM32 chưa hỗ trợ Bài test tốc độ"* | Robot đang dùng phần mềm điều khiển cũ. Báo người phụ trách thiết bị |
| **Bắt đầu** bị từ chối: *"Hãy bấm Nạp trước"* | Giá trị đang gõ khác giá trị robot đang dùng. Bấm **Nạp** rồi bấm Bắt đầu lại |
| **Bắt đầu** bị từ chối vì CAN | Kiểm tra xe đã bật và dây CAN. Khối **Chẩn đoán CAN** phải có số tăng đều |
| Thanh đỏ **"CẢNH BÁO CAN > 3000 ms"** | Tín hiệu từ xe bị gián đoạn. Bài test tự dừng nếu quá 5 giây. Gửi file log cho người phụ trách |
| Windows chặn khi mở exe | Bấm **More info → Run anyway** |
| Cập nhật báo lỗi hoặc bản mới không mở | Xem [mục 12](#12-cập-nhật-phần-mềm). Bản cũ luôn được giữ lại và chạy được ngay |

---

## 12. Cập nhật phần mềm

Phiên bản đang dùng hiện ở **góc phải dưới** cửa sổ (ví dụ `v0.0.3`), cạnh nút **Kiểm tra cập nhật**. Cần có Internet để cập nhật.

### Phần mềm tự kiểm tra khi mở
Vài giây sau khi mở, phần mềm tự kiểm tra có bản mới không:
- Không có mạng, hoặc đang dùng bản mới nhất: không hiện gì.
- Có bản mới: hiện hộp thoại **Có phiên bản mới**, kèm những điểm thay đổi. Nếu lúc đó bạn đang Connect, hộp thoại không hiện để tránh làm phiền; nút ở góc phải dưới đổi thành **Có bản mới vX.Y.Z** để bạn cập nhật sau.

Muốn kiểm tra ngay thì bấm **Kiểm tra cập nhật**.

### Ba lựa chọn trong hộp thoại

| Nút | Tác dụng |
|---|---|
| **Cập nhật ngay** | Tải và cài bản mới |
| **Để sau** | Đóng hộp thoại. Lần mở sau sẽ nhắc lại |
| **Bỏ qua bản này** | Không tự nhắc bản này nữa. Vẫn cập nhật được bằng nút **Kiểm tra cập nhật** |

### Khi bấm Cập nhật ngay
1. **Phải Disconnect trước.** Phần mềm không cho cập nhật khi đang kết nối với robot.
2. Phần mềm tải bản mới (có thanh tiến trình, bấm **Hủy** nếu muốn dừng). Nếu tải lỗi, bạn vẫn dùng bản hiện tại bình thường.
3. Bấm **OK** ở thông báo cuối. Phần mềm tự đóng và bản mới được thay vào **đúng thư mục cũ**.
4. **Đợi khoảng 10 giây**, rồi mở lại như bình thường (nháy đúp shortcut ở Desktop). Phần mềm **không tự mở lại**.
   - Nếu mở sớm quá, phần mềm báo *"Phần mềm đang được cập nhật"*. Bấm OK, đợi thêm vài giây rồi mở lại.
5. Lần mở đầu tiên sau khi cập nhật, phần mềm báo **"Đã cập nhật lên vX.Y.Z thành công"**.

Các file log và thiết lập của bạn được giữ nguyên. Bản cũ được cất trong thư mục `GUI_AutoBrakePedalTool_backup_v<bản cũ>` nằm cạnh thư mục phần mềm. Khi bản mới chạy ổn, bạn có thể xóa thư mục này.

### Nếu cập nhật gặp sự cố
- **Cài đặt lỗi giữa chừng:** phần mềm tự quay về bản cũ, và lần mở sau báo *"Lần cập nhật trước không thành công"*. Nguyên nhân thường gặp là đang mở thư mục phần mềm trong File Explorer, hoặc đang mở file log bằng Excel. Đóng chúng rồi bấm **Kiểm tra cập nhật** để thử lại.
- **Bản mới không mở được:** vào thư mục `GUI_AutoBrakePedalTool_backup_v<bản cũ>` và chạy `GUI_AutoBrakePedalTool.exe` trong đó. Gửi file `GUI_AutoBrakePedalTool_update.log` (nằm cạnh thư mục phần mềm) cho người phụ trách.
- **Báo không có quyền ghi:** chép cả thư mục phần mềm sang `D:\` hoặc `Documents` rồi chạy lại từ đó.

### Đang dùng v0.0.1?
Bản v0.0.1 chưa biết tự cập nhật. Hãy tải và giải nén bản mới theo [mục 2](#2-cài-đặt) vào một thư mục mới. Nếu muốn giữ log và thiết lập cũ, chép thư mục `logs` và file `config.json` từ thư mục cũ sang thư mục mới. Từ đó trở đi, phần mềm tự cập nhật.

---

## 13. Lịch sử phiên bản

### v0.0.3
- Hướng dẫn mới khi mất kết nối trong lúc chạy ([mục 6](#6-khi-mất-kết-nối-trong-lúc-chạy)).
- Thêm tab **RS485 Test** cho kỹ thuật viên, dùng để kiểm tra kết nối giữa máy tính và robot.
- Dùng được với phần mềm điều khiển robot bản mới (02/12/2026).

### v0.0.2
- Phần mềm **tự báo và tự cập nhật** khi có phiên bản mới, giữ nguyên shortcut, log và thiết lập.
- Số phiên bản hiện ở góc phải dưới cửa sổ.

### v0.0.1
Bản phát hành đầu tiên:
- **Bài test tốc độ**: đặt tốc độ mục tiêu và giới hạn ga, đổi được ngay khi đang chạy, tối đa 200 km/h.
- Khối chẩn đoán kết nối CAN và RS485 trên tab Thao tác.
- Thoát phần mềm phải xác nhận; phím Esc không đóng phần mềm.
- Robot tự đưa cơ cấu về Home khi mất kết nối với máy tính, kể cả khi đang điều khiển tay.
