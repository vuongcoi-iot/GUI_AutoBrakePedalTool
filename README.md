# GUI_AutoBrakePedalTool: Hướng dẫn sử dụng

Phần mềm trên máy tính Windows để điều khiển robot đạp ga/phanh khi chạy xe trên Dyno. Máy tính nối với bộ điều khiển của robot (board STM32) bằng cáp USB-RS485. Bộ điều khiển đọc tốc độ và % ga của xe, rồi tự đạp ga để giữ xe ở tốc độ bạn đặt.

> **Phiên bản v0.0.2** (01/12/2026). Dùng với bộ điều khiển đã được nạp phần mềm (firmware) **bản 29/11/2026 trở lên**. Nếu tab Testing báo *"Firmware STM32 chưa hỗ trợ Bài test tốc độ"*, hãy báo người phụ trách thiết bị để nạp lại firmware.

---

## Mục lục

1. [Chuẩn bị](#1-chuẩn-bị)
2. [Tải và cài đặt](#2-tải-và-cài-đặt)
3. [Kết nối với robot](#3-kết-nối-với-robot)
4. [Tab Thao tác: điều khiển tay](#4-tab-thao-tác-điều-khiển-tay)
5. [Tab Testing: Bài test tốc độ](#5-tab-testing-bài-test-tốc-độ)
6. [Tab Trace Error: xem lỗi](#6-tab-trace-error-xem-lỗi)
7. [Các tab nền cam](#7-các-tab-nền-cam)
8. [Các cơ chế an toàn](#8-các-cơ-chế-an-toàn)
9. [File log](#9-file-log)
10. [Xử lý sự cố](#10-xử-lý-sự-cố)
11. [Cập nhật phần mềm](#11-cập-nhật-phần-mềm)
12. [Lịch sử phiên bản](#12-lịch-sử-phiên-bản)

---

## 1. Chuẩn bị

| Cần có | Ghi chú |
|---|---|
| Máy tính **Windows 10 hoặc 11, 64-bit** | Không cần cài thêm phần mềm nào khác |
| **Adapter USB-RS485** | Cài driver theo loại chip in trên adapter (CH340, CP210x hoặc FTDI). Cắm vào máy, mở *Device Manager → Ports (COM & LPT)*, phải thấy một cổng `COMx` |
| **Bộ điều khiển robot** | Do người phụ trách thiết bị chuẩn bị sẵn |
| Dây RS485 (A, B, GND) nối từ adapter tới bộ điều khiển | Phải nối cả dây GND |
| Dây CAN nối bộ điều khiển với xe | Cần cho Bài test tốc độ |

---

## 2. Tải và cài đặt

1. Mở mục **Releases** của trang này (cột bên phải trang GitHub).
2. Ở phiên bản mới nhất (có nhãn **Latest**), tải file **`GUI_AutoBrakePedalTool_v0.0.2_win64.zip`**.
3. Chuột phải vào file zip, chọn **Extract All…**, rồi giải nén ra một thư mục, ví dụ `D:\GUI_AutoBrakePedalTool`. Bên trong sẽ có thư mục `GUI_AutoBrakePedalTool` chứa phần mềm.
   - ⚠️ Giữ nguyên **cả thư mục** sau khi giải nén. Không chép riêng file `GUI_AutoBrakePedalTool.exe` ra chỗ khác, vì nó cần các file đi kèm trong thư mục `_internal`.
   - ⚠️ Không giải nén vào `C:\Program Files`, vì ở đó phần mềm không tự cập nhật được. Nên để ở ổ `D:\`, `Documents` hoặc `Desktop`.
4. Nháy đúp **`GUI_AutoBrakePedalTool.exe`** để chạy.
   - Nếu Windows báo *"Windows protected your PC"*, bấm **More info → Run anyway**.

Phần mềm tự lưu thiết lập vào file `config.json` và lưu nhật ký vào thư mục `logs\`, cả hai nằm ngay cạnh file exe.

**Cập nhật lên phiên bản mới:** phần mềm tự báo khi có bản mới và tự cập nhật. Xem [mục 11](#11-cập-nhật-phần-mềm).

---

## 3. Kết nối với robot

1. Bật nguồn bộ điều khiển. Khi khởi động, robot tự đưa cả hai cơ cấu GA và PHANH về vị trí **Home** (nhả hết), rồi đứng chờ.
2. Mở phần mềm, ở tab **Thao tác**:
   - Bấm **Refresh COM**, rồi chọn đúng cổng ở ô **COM Port**.
   - Bấm **Connect**.
3. Kết nối thành công khi:
   - Trạng thái không còn là **OFFLINE**, và dòng **Heartbeat** cập nhật liên tục.
   - Các ô trạng thái hiện vị trí của GA và PHANH, và cho biết cơ cấu có đang ở Home không.
4. Bấm **Disconnect** để ngắt kết nối.

> Mỗi lần Connect, phần mềm tự ghi một file log mới (xem [mục 9](#9-file-log)).

---

## 4. Tab Thao tác: điều khiển tay

Tab này dùng để chạy thử, căn chỉnh hoặc đưa cơ cấu về vị trí an toàn.

**Thiết lập chung:**
- **Khoảng cách MOVE**: số mm cơ cấu di chuyển mỗi lần bấm Tiến hoặc Lùi.
- **Tốc độ STEP Hz** (không bắt buộc): tốc độ di chuyển của cơ cấu, ví dụ `5000`. Để trống thì dùng tốc độ mặc định.

**Mỗi cơ cấu (GA và PHANH) có 5 nút:**

| Nút | Tác dụng |
|---|---|
| **Tiến … theo mm** | Đạp vào thêm một khoảng bằng *Khoảng cách MOVE* |
| **Lùi … theo mm** | Nhả ra một khoảng bằng *Khoảng cách MOVE* |
| **Khóa cứng …** | Giữ chặt cơ cấu tại chỗ |
| **Thả lỏng …** | Thả cơ cấu, có thể đẩy bằng tay |
| **Stop …** | Dừng chuyển động của cơ cấu đó |

**Nút chung:**
- **EMER — HOME CẢ HAI**: dừng mọi thứ (kể cả bài test) và đưa **cả GA lẫn PHANH về Home**. Đây là nút cần bấm khi muốn dừng khẩn cấp.
- **Clear Fault**: xóa lỗi sau khi đã xử lý xong nguyên nhân. Chỉ dùng được khi cả hai cơ cấu đang ở Home, đã đứng yên, và kết nối với xe, với máy tính đều bình thường.

**Hai khối chẩn đoán** ở cột phải cho biết đường truyền có ổn không:
- **Chẩn đoán CAN** (tín hiệu từ xe) ổn khi: số frame **tăng đều**, ô **Tuổi** chỉ vài chục ms, và không có thanh đỏ *"CẢNH BÁO CAN > 3000 ms"*.
- **Chẩn đoán RS485** (đường nối với máy tính) ổn khi: số byte và frame tăng đều, các ô đếm lỗi bằng 0.

---

## 5. Tab Testing: Bài test tốc độ

Robot giữ PHANH ở Home và tự đạp GA để giữ xe ở **tốc độ mục tiêu**, nhưng không bao giờ đạp quá **giới hạn ga**. Bạn có thể **đổi cả hai giá trị ngay trong lúc chạy**.

### Các bước

1. **Trước khi chạy, kiểm tra:**
   - Đã Connect.
   - Cả hai cơ cấu ở Home.
   - Xe đã bật, khối **Chẩn đoán CAN** có số frame tăng đều.
   - Không có lỗi.
2. Nhập hai giá trị:
   - **Tốc độ mục tiêu (km/h)**: từ 0 đến **200** (giới hạn cố định của Lab). Dùng dấu chấm hoặc dấu phẩy đều được.
   - **Giới hạn ga (%)**: từ 0 đến 99.
3. Bấm **Nạp**. Đợi cột **Test Monitor** bên phải hiện đúng hai giá trị vừa nhập. Đó là giá trị robot **thực sự đang dùng**.
4. Bấm **Bắt đầu**, đọc hộp xác nhận rồi chọn **Yes**.
   - Trong lúc chạy, các tab khác và các nút điều khiển tay bị khóa.
5. **Đổi thông số khi đang chạy:** sửa ô nhập rồi bấm **Nạp**. Robot áp dụng ngay và tự tăng hoặc giảm ga để theo tốc độ mới.
6. Bấm **Dừng** để kết thúc. Robot dừng đạp ga và đưa GA/PHANH về Home. Các nút được mở khóa khi cột bên phải báo **"Đã dừng — cả hai cơ cấu đã Home"**.

### Cột Test Monitor (bên phải)

Cột này hiện giá trị **robot gửi về**, không phải giá trị bạn đang gõ:

| Ô | Ý nghĩa |
|---|---|
| Tốc độ mục tiêu / Tốc độ thực | Tốc độ robot đang giữ / tốc độ thực của xe |
| Ga mục tiêu / Ga thực | % ga robot muốn đạp / % ga thực của xe |
| Giới hạn ga / Giới hạn tốc độ | Giới hạn đang áp dụng / mức tối đa 200 km/h |
| Tuổi CAN tốc độ / ga | Thời gian từ lần cuối nhận được tín hiệu của xe (bình thường vài chục ms) |
| Trạng thái | Chờ nạp → Đã nạp → Đang chạy → Đang dừng → Đã dừng / Dừng do lỗi |

Ô nào hiện **"—"** là chưa có dữ liệu mới, hoặc tín hiệu từ xe không hợp lệ.

### Bài test tự dừng khi
- Mất tín hiệu tốc độ hoặc tín hiệu ga của xe quá **5 giây**.
- Mất kết nối với máy tính quá **5 giây**.
- Cơ cấu gặp lỗi, có dừng khẩn cấp, hoặc mất nguồn.

Khi tự dừng, cơ cấu luôn về Home và lý do hiện trong cột Test Monitor. Bài test **không tự chạy lại**: kiểm tra nguyên nhân rồi bấm **Bắt đầu** lại. Thông số vẫn được giữ, không cần Nạp lại.

---

## 6. Tab Trace Error: xem lỗi

Mở một file log (xem [mục 9](#9-file-log)) để xem danh sách lỗi đã xảy ra. Mỗi lỗi có mã (ví dụ `FW-1901`), thời điểm, ý nghĩa và **cách xử lý gợi ý**.

---

## 7. Các tab nền cam

Ba tab **Analyze Error**, **Tuning** và **Diagnostics** có nền màu cam. Đây là các tab dành cho kỹ thuật viên, được khóa bằng mật khẩu. Khi sử dụng bình thường, bạn **không cần mở** các tab này.

Nếu lỡ bấm vào, một hộp nhập mật khẩu sẽ hiện ra. Bấm **Hủy** để quay lại.

---

## 8. Các cơ chế an toàn

- **Thoát phần mềm (nút X) luôn phải xác nhận.** Phím **Esc** không đóng phần mềm.
- **Tắt phần mềm, rút USB hoặc mất kết nối quá 5 giây:** robot tự dừng và đưa GA/PHANH về Home, kể cả khi đang điều khiển tay.
- **Mất nguồn chính:** robot dùng pin dự phòng để đưa cơ cấu về Home. Khi có nguồn lại, phải bấm **Clear Fault** mới dùng tiếp được.
- **EMER — HOME CẢ HAI** luôn bấm được khi đang kết nối, kể cả khi bài test đang chạy.

---

## 9. File log

- Mỗi lần **Connect**, phần mềm tạo một file mới trong thư mục `logs\` cạnh file exe, tên dạng `test_log_<ngày>_<giờ>.csv`. Đường dẫn file đang ghi hiện trong tab **Log** bên phải.
- File được đóng an toàn khi **Disconnect**, khi **thoát phần mềm** hoặc khi **rút cáp USB**.
- **Khi báo lỗi:** gửi kèm file log của lần chạy đó, và ghi lại **giờ xảy ra sự cố**.

---

## 10. Xử lý sự cố

| Hiện tượng | Cách xử lý |
|---|---|
| Không thấy cổng COM | Cài driver cho adapter USB-RS485, cắm lại USB, bấm **Refresh COM** |
| Connect được nhưng báo **"MẤT PHẢN HỒI HEARTBEAT > 2S"** | Kiểm tra dây A/B (thử đổi chỗ A và B), dây GND, nguồn của bộ điều khiển. Ghi lại cách đèn LED trên board nháy |
| Đang chạy thì mất kết nối | Ghi lại giờ và cách đèn LED nháy → rút ra cắm lại USB → nếu vẫn không được, **nhấn nút RESET (NRST) trên board** (đừng tắt nguồn) → Connect lại. Gửi file log cho người phụ trách |
| Tab Testing báo *"Firmware STM32 chưa hỗ trợ Bài test tốc độ"* | Bộ điều khiển đang dùng firmware cũ. Báo người phụ trách thiết bị để nạp lại |
| **Bắt đầu** bị từ chối: *"Hãy bấm Nạp trước"* | Giá trị đang gõ khác giá trị robot đang dùng. Bấm **Nạp** rồi bấm Bắt đầu lại |
| **Bắt đầu** bị từ chối vì CAN | Kiểm tra xe đã bật và dây CAN. Khối **Chẩn đoán CAN** phải có số frame tăng đều |
| Thanh đỏ **"CẢNH BÁO CAN > 3000 ms"** | Tín hiệu từ xe bị gián đoạn. Bài test tự dừng nếu quá 5 giây. Gửi file log cho người phụ trách |
| Windows chặn khi mở exe | Bấm **More info → Run anyway** |
| Cập nhật báo lỗi hoặc bản mới không mở | Xem [mục 11](#11-cập-nhật-phần-mềm). Bản cũ luôn được giữ lại và chạy lại được ngay |

---

## 11. Cập nhật phần mềm

Phiên bản đang dùng hiện ở **góc phải dưới** cửa sổ (ví dụ `v0.0.2`), cạnh nút **Kiểm tra cập nhật**. Cần có Internet để cập nhật.

### Phần mềm tự kiểm tra khi mở
Vài giây sau khi mở, phần mềm tự kiểm tra xem có bản mới không:
- Không có mạng, hoặc đang dùng bản mới nhất: không hiện gì cả.
- Có bản mới: hiện hộp thoại **Có phiên bản mới**, ghi số phiên bản, dung lượng và những điểm thay đổi. Nếu lúc đó bạn đang Connect, hộp thoại không hiện ra để tránh làm phiền; nút ở góc phải dưới đổi thành **Có bản mới vX.Y.Z** để bạn cập nhật sau.

Muốn kiểm tra ngay thì bấm **Kiểm tra cập nhật**. Nút này luôn báo kết quả, kể cả khi không có mạng.

### Ba lựa chọn trong hộp thoại

| Nút | Tác dụng |
|---|---|
| **Cập nhật ngay** | Tải và cài bản mới (các bước bên dưới) |
| **Để sau** | Đóng hộp thoại. Lần mở phần mềm sau sẽ nhắc lại |
| **Bỏ qua bản này** | Không tự nhắc bản này nữa. Vẫn cập nhật được bằng nút **Kiểm tra cập nhật** |

### Khi bấm Cập nhật ngay
1. **Phải Disconnect trước.** Cập nhật sẽ đóng phần mềm, nên phần mềm không cho cập nhật khi đang kết nối với robot hoặc đang chạy bài test.
2. Phần mềm tải bản mới (có thanh tiến trình, bấm **Hủy** nếu muốn dừng) và kiểm tra file có bị hỏng không. Nếu file hỏng, phần mềm báo lỗi và bạn vẫn dùng bản hiện tại bình thường.
3. Bấm **OK** ở thông báo cuối. Phần mềm tự đóng (không hỏi xác nhận thoát), cài bản mới rồi **tự mở lại** sau vài giây.
4. Khi mở lại, phần mềm báo **"Đã cập nhật lên vX.Y.Z thành công"**.

### Những gì được giữ lại
- Thư mục **`logs\`** và các thiết lập (cổng COM, thông số đã nhập) được chuyển sang bản mới.
- **Bản cũ** được giữ nguyên trong thư mục `GUI_AutoBrakePedalTool_backup_v<bản cũ>`, nằm cạnh thư mục phần mềm. Khi bản mới chạy ổn, bạn có thể xóa thư mục này.
- Nhật ký các lần cập nhật nằm trong file `GUI_AutoBrakePedalTool_update.log`, cũng nằm cạnh thư mục phần mềm.

Ví dụ khi giải nén vào `D:\GUI_AutoBrakePedalTool`:

```
D:\GUI_AutoBrakePedalTool\
├── GUI_AutoBrakePedalTool\                 ← phần mềm đang dùng
├── GUI_AutoBrakePedalTool_backup_v0.0.2\   ← bản cũ, giữ lại để dự phòng
└── GUI_AutoBrakePedalTool_update.log      ← nhật ký cập nhật
```

### Nếu cập nhật gặp sự cố
- Nếu cài đặt bị lỗi giữa chừng, phần mềm **tự quay về bản cũ** và mở lại bản cũ.
- Nếu bản mới không mở được: vào thư mục `GUI_AutoBrakePedalTool_backup_v<bản cũ>` và chạy `GUI_AutoBrakePedalTool.exe` trong đó. Bản cũ vẫn dùng bình thường. Gửi file `GUI_AutoBrakePedalTool_update.log` cho người phụ trách.
- Nếu báo **không có quyền ghi**: phần mềm đang nằm trong thư mục Windows không cho sửa. Hãy chép cả thư mục phần mềm sang `D:\` hoặc `Documents` rồi chạy lại, hoặc tải bản mới bằng tay ở trang Releases (phần mềm tự mở trang này).

### Đang dùng v0.0.1?
Bản v0.0.1 chưa biết tự cập nhật, nên lần này bạn cần cài bằng tay **một lần**:
1. Tải và giải nén bản mới theo [mục 2](#2-tải-và-cài-đặt), vào một thư mục mới.
2. Nếu muốn giữ log và thiết lập cũ, chép thư mục `logs\` và file `config.json` từ thư mục bản cũ sang thư mục bản mới.

Từ v0.0.2 trở đi, phần mềm tự cập nhật.

---

## 12. Lịch sử phiên bản

### v0.0.2 (01/12/2026)
- Phần mềm **tự báo và tự cập nhật** khi có phiên bản mới, giữ lại log, thiết lập và bản cũ để dự phòng.
- Số phiên bản hiện ở góc phải dưới cửa sổ.

### v0.0.1
Bản phát hành đầu tiên:
- **Bài test tốc độ**: đặt tốc độ mục tiêu và giới hạn ga, đổi được ngay khi đang chạy, tối đa 200 km/h.
- Khối chẩn đoán đường truyền CAN và RS485 trên tab Thao tác.
- Thoát phần mềm phải xác nhận; phím Esc không đóng phần mềm.
- Robot tự đưa cơ cấu về Home khi mất kết nối với máy tính, kể cả khi đang điều khiển tay.
