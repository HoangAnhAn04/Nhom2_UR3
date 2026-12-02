# Nhóm 2 – Robot UR3 kết hợp AI kiểm tra và bổ sung linh kiện trên khay

Hệ thống sử dụng YOLO để nhận diện linh kiện trên khay, xác định các vị trí còn thiếu và điều phối robot UR3 thực hiện bổ sung thông qua giao tiếp TCP/IP giữa Python và URSim.

Khay sản phẩm gồm 4 ô: A1, A2, B1 và C1. Robot thực hiện từng lệnh bổ sung, sau đó Python kiểm tra ảnh tiếp theo để xác định trạng thái khay.

## 1. Yêu cầu môi trường

- Windows.
- Visual Studio Code.
- Python.
- VMware Workstation.
- URSim UR3 – PolyScope 3.15.6.106324.

Mô hình AI đã được huấn luyện và lưu tại `weights/best.pt`, không cần huấn luyện lại khi chạy chương trình.

## 2. Tải dự án và cài đặt thư viện

Đối với người sử dụng lần đầu, mở Terminal và thực hiện:

```powershell
git clone https://github.com/HoangAnhAn04/Nhom2_UR3.git
cd Nhom2_UR3
```

Mở thư mục dự án bằng Visual Studio Code.

Tạo và kích hoạt môi trường Python:

```powershell
python -m venv .venv
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\activate
```

Cài đặt các thư viện cần thiết:

```powershell
pip install -r requirements.txt
```

Nếu máy tính đã có môi trường Python và đầy đủ thư viện cần thiết thì có thể bỏ qua bước tạo môi trường ảo và cài đặt thư viện.

## 3. Kiểm tra IP và cấu hình URSim

1. Trên Windows, mở PowerShell và chạy:

```powershell
ipconfig
```

2. Lấy địa chỉ IPv4 Address của card mạng ảo VMware Network Adapter VMnet8, ví dụ `192.168.61.1`.

3. Khởi động URSim UR3 trong VMware.

4. Vào File → Load Program và mở chương trình `ursim/nhom2_main.urp`.

5. Sử dụng file cấu hình lắp đặt `ursim/nhom2.installation` đi kèm chương trình.

6. Tại dòng gán biến `ip` ở đầu chương trình URSim, sửa địa chỉ IP cho khớp với địa chỉ VMnet8 vừa xác định.

Chương trình robot gồm vòng lặp chính `Loop chay == True` và bốn chương trình con:

- `Lay_A`: lấy linh kiện A.
- `Lay_B`: lấy linh kiện B.
- `Lay_C`: lấy linh kiện C.
- `Dat_VaoO`: đặt linh kiện vào ô được chỉ định.

## 4. Chạy đồng bộ Python và URSim

**Nguyên tắc: Luôn khởi động bridge trên VS Code trước, sau đó mới bấm Play trên URSim.**

### 4.1. Khởi động bridge

Mở Terminal tại thư mục gốc của dự án và chạy lệnh sau, ví dụ với kịch bản S01:

```powershell
python -X utf8 bridge.py --mode ai --images data/demo_seq/S01
```

Chờ Terminal thông báo server đang lắng nghe tại `0.0.0.0:5000`.

### 4.2. Chạy chương trình robot

1. Bấm Play trên thanh điều khiển của PolyScope.
2. Robot di chuyển về vị trí Home thông qua node `MoveJ home` ở đầu chương trình.
3. Khi xuất hiện popup kết quả kết nối `okk`, kiểm tra kết quả kết nối thành công và bấm Continue.
4. Khi xuất hiện popup `Xac nhan khay thuc te dung roi, bridge dang chay`, kiểm tra trạng thái khay và bridge, sau đó bấm Continue.
5. Robot gửi lệnh `RESET,0` để xác nhận bắt đầu phiên giao tiếp mới với bridge, xóa lệnh đang chờ và lịch sử ID của phiên trước.
6. Robot bắt đầu nhận lệnh từ Python và thực hiện bổ sung linh kiện theo kết quả nhận diện AI.
7. Khi kết thúc, kiểm tra kết quả trên popup bộ đếm và trạng thái các ngõ ra số tại tab I/O.

Lưu ý: RESET chỉ đặt lại trạng thái giao tiếp với bridge, không có chức năng điều khiển robot về Home hoặc đưa chuỗi ảnh về bước đầu tiên.

### 4.3. Chuyển sang kịch bản khác

Sau khi chương trình robot đã kết thúc:

1. Nhấn `Ctrl + C` tại Terminal VS Code để dừng bridge hiện tại. Nếu Ctrl + C không dừng được bridge, sử dụng nút Kill Terminal (biểu tượng thùng rác) trong VS Code, sau đó mở Terminal mới để chạy kịch bản tiếp theo.
2. Khởi động lại bridge với thư mục kịch bản cần chạy, ví dụ:

```powershell
python -X utf8 bridge.py --mode ai --images data/demo_seq/S02
```

3. Bấm Play trên URSim và thực hiện các bước xác nhận như trên.

Thực hiện tương tự đối với các kịch bản từ S01 đến S13.

## 5. Kiểm tra kết quả vận hành

### 5.1. Bộ đếm trên URSim

| Biến          | Ý nghĩa                                        |
| ------------- | ---------------------------------------------- |
| `n_dat`       | Số lần robot thực hiện đặt linh kiện           |
| `n_khay_xong` | Số khay được xác nhận đủ bộ                    |
| `n_cho`       | Số lần hệ thống đi vào nhánh chờ hoặc kiểm tra |
| `n_loi`       | Số lần xảy ra lỗi nhận phản hồi giao tiếp      |

### 5.2. Ngõ ra số

| Ngõ ra | Chức năng                                           |
| ------ | --------------------------------------------------- |
| DO0    | Điều khiển kẹp gắp                                  |
| DO1    | Báo lỗi hoặc yêu cầu kiểm tra                       |
| DO2    | Phát xung xác nhận hoàn thành một lần đặt linh kiện |

### 5.3. Trạng thái phản hồi từ bridge

| Status | Ý nghĩa                                              |
| ------ | ---------------------------------------------------- |
| 0      | Chờ hoặc xác nhận RESET                              |
| 1      | Lệnh bổ sung linh kiện hợp lệ                        |
| 2      | Trạng thái khay cần kiểm tra lại                     |
| 3      | Khay đã đủ bộ                                        |
| 4      | Lỗi giao thức hoặc trạng thái giao tiếp không hợp lệ |

### 5.4. Bảng kết quả mong đợi

Hệ thống có 13 kịch bản kiểm thử, bao gồm các trường hợp khay thiếu linh kiện, khay đủ bộ, đặt sai ô, vật bị che khuất và ảnh không thay đổi sau khi robot báo DONE.

Xem chi tiết lệnh, trạng thái và bộ đếm mong đợi tại:

[Bảng kết quả kiểm thử S01–S13](data/demo_seq/README.md)

## 6. Xử lý các lỗi thường gặp

### 6.1. Lần chạy đầu tiên chậm

Ở lần nhận diện đầu tiên, Python cần nạp mô hình YOLO và thực hiện suy luận ảnh. Quá trình này có thể vượt quá thời gian chờ phản hồi 5 giây của URSim.

Nếu popup `Can nguoi van hanh kiem tra` xuất hiện ngay trong lần chạy đầu tiên của một kịch bản bình thường:

1. Kiểm tra log trên Terminal VS Code.
2. Xác nhận chưa có thao tác đặt linh kiện cần kiểm tra lại.
3. Nhấn Stop trên URSim.
4. Giữ nguyên bridge đang chạy, không nhấn `Ctrl + C`.
5. Bấm Play lại trên URSim và thực hiện xác nhận RESET.

Do bridge vẫn hoạt động nên mô hình YOLO đã được nạp vào bộ nhớ, giúp giảm thời gian xử lý ở lần chạy tiếp theo.
Hiện tượng nạp mô hình chậm có thể xảy ra ở lần chạy đầu tiên sau mỗi lần khởi động lại bridge, kể cả khi chuyển sang kịch bản khác.

Đối với các kịch bản bất thường S08, S09 và S10, popup yêu cầu người vận hành kiểm tra có thể là kết quả đúng mong đợi của chương trình.

### 6.2. Bridge báo REJECT_PENDING (status 4)

Thông báo `REJECT_PENDING` xuất hiện khi bridge đã phát một lệnh trước đó nhưng chưa nhận được DONE tương ứng, trong khi robot tiếp tục yêu cầu lệnh có ID mới.

Cơ chế này giúp ngăn robot nhận thêm lệnh khi lệnh trước chưa được xác nhận hoàn thành.

Sau khi kiểm tra trạng thái robot và khay, có thể Stop rồi Play lại chương trình URSim và xác nhận RESET để xóa lệnh đang chờ.

Nếu cần chạy lại toàn bộ kịch bản từ ảnh đầu tiên, dừng chương trình robot và khởi động lại bridge.

### 6.3. URSim không kết nối được với bridge

Kiểm tra:

- Bridge đã được khởi động trước URSim.
- Địa chỉ IP trong chương trình URSim đúng với địa chỉ VMnet8.
- Cổng TCP 5000 không bị Windows Firewall chặn.

Nếu cần mở cổng TCP 5000, chạy PowerShell với quyền Administrator:

```powershell
New-NetFirewallRule -DisplayName "URSim Port 5000" -Direction Inbound -LocalPort 5000 -Protocol TCP -Action Allow
```

### 6.4. Cổng 5000 đang bị chiếm dụng

Nếu bridge cũ chưa được tắt hoàn toàn, kiểm tra tiến trình đang sử dụng cổng 5000:

```powershell
Get-NetTCPConnection -LocalPort 5000 -State Listen -ErrorAction SilentlyContinue
```

Sau khi xác định đó là tiến trình bridge cũ, giải phóng cổng bằng lệnh:

```powershell
Get-NetTCPConnection -LocalPort 5000 -State Listen -ErrorAction SilentlyContinue | ForEach-Object { Stop-Process -Id $_.OwningProcess -Force }
```

Sau đó khởi động lại bridge.

## 7. Lưu trữ kết quả kiểm thử

Log giao tiếp được lưu tự động dưới dạng CSV trong thư mục `logs/`.

Các file log tiêu biểu và ảnh chụp kết quả kiểm thử có thể được lưu trong thư mục `docs/` để phục vụ đối chiếu và nghiệm thu.

## 8. Cấu trúc các thành phần chính

| Thành phần         | Chức năng                                           |
| ------------------ | --------------------------------------------------- |
| `bridge.py`        | Server TCP/IP, quản lý giao tiếp và chuỗi ảnh       |
| `infer.py`         | Nhận diện linh kiện bằng YOLO                       |
| `check_tray.py`    | Kiểm tra trạng thái từng ô và xác định lệnh bổ sung |
| `config.json`      | Cấu hình hệ thống                                   |
| `weights/best.pt`  | Trọng số mô hình AI đã huấn luyện                   |
| `requirements.txt` | Danh sách thư viện Python                           |
| `data/demo_seq/`   | Bộ ảnh kiểm thử S01–S13                             |
| `ursim/`           | Chương trình và cấu hình robot UR3                  |
| `docs/`            | Tài liệu và minh chứng kiểm thử                     |

## 9. Phạm vi mô phỏng

Hệ thống sử dụng chuỗi ảnh kiểm thử có sẵn để mô phỏng trạng thái khay trước và sau mỗi lần robot bổ sung linh kiện.

Python thực hiện nhận diện AI, kiểm tra trạng thái khay và truyền lệnh điều khiển. URSim thực hiện mô phỏng chuyển động robot và phản hồi trạng thái hoàn thành.

Các ảnh kiểm thử không được sinh trực tiếp từ URSim. Kết quả mô phỏng dùng để kiểm chứng thuật toán nhận diện, logic điều phối, giao tiếp TCP/IP và chương trình điều khiển robot.
