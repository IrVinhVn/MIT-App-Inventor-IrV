# PHẦN 1: Thông tin sinh viên

| **Hạng mục** | **Nội dung** |
|:--:|:--:|
| **Họ và tên** | Hoàng Công Vinh |
| **MSSV** | K235480106100 |
| **Lớp** | K59KTP.K01 |

---

# PHẦN 2: Trình bày bài tập

## Bài 1: Thông tin về MIT App Inventor

### Khái niệm

MIT App Inventor là công cụ làm ứng dụng Android bằng cách kéo thả, chạy ngay trên trình duyệt và miễn phí. Google phát triển từ năm 2010, sau đó chuyển cho Học viện Công nghệ Massachusetts (MIT) duy trì tại [ai2.appinventor.mit.edu](https://ai2.appinventor.mit.edu).

Thay vì gõ mã, người dùng ghép các khối lệnh có hình mảnh ghép. Khối không khớp thì không ghép được, nên gần như không có lỗi cú pháp.

### Mục đích

- Giúp người mới học lập trình tập trung vào tư duy giải quyết vấn đề, không vướng cú pháp.
- Làm quen với lập trình hướng sự kiện: app chờ người dùng thao tác (bấm nút, mở màn hình) rồi mới chạy khối lệnh tương ứng.
- Dựng nhanh một app chạy thật trên điện thoại để thử ý tưởng.

### Kiến trúc và quy trình phát triển ứng dụng

1. **Designer (thiết kế giao diện):** kéo Button, Label, TextBox, Image từ bảng Palette vào màn hình mô phỏng, rồi chỉnh chữ, màu, kích thước ở bảng Properties.
2. **Blocks (lập trình):** ghép khối sự kiện với các khối điều kiện, tính toán và xử lý chữ. Mỗi màn hình có vùng Blocks riêng.
3. **Chạy thử và đóng gói:** xem trực tiếp trên điện thoại bằng app MIT AI2 Companion, sau đó xuất `.apk` để cài đặt và `.aia` để lưu mã nguồn.

### Ưu và nhược điểm

#### Ưu điểm

- Không cần cài đặt, không cần biết Java hay Kotlin.
- Sửa trên máy tính, điện thoại cập nhật ngay qua Companion.
- Xuất được file APK để cài và chia sẻ.

#### Hạn chế

- Chủ yếu dành cho Android; khó làm app lớn hoặc giao diện phức tạp.
- Nhiều khối lệnh trên một màn hình thì rối và khó quản lý hơn mã dạng chữ.

## Bài 2: Thiết kế app đơn giản

*Xây dựng ứng dụng giải phương trình bậc nhất ax + b = 0*, gồm 3 màn hình:

- **Screen1 (Thông báo bài toán):** giới thiệu đề bài, có nút vào giải toán và nút xem thông tin tác giả.
- **Screen2 (Thông tin tác giả):** hiện thông tin sinh viên và nút quay lại.
- **Screen3 (Giải toán):** nhập a, b (input), bấm nút để giải và hiện nghiệm (output).

### Bước 1: Tạo dự án và khởi tạo 3 màn hình

- Truy cập ai2.appinventor.mit.edu và đăng nhập bằng tài khoản Google.
- Chọn **Projects → Start new project**, đặt tên là **GiaiPT**.
- Dự án có sẵn Screen1. Thêm hai màn hình nữa là **Screen2** và **Screen3**.

<img src="images/01-tao-3-screen.png" width="600" alt="Dự án có đủ Screen1, Screen2, Screen3">

### Bước 2: Xây dựng màn hình 1 (Screen1 – Thông báo bài toán)

**1. Thiết kế giao diện (tab Designer)**

Đặt Title của Screen1 là *Giải phương trình bậc nhất*, rồi kéo vào các thành phần sau và đổi tên:

| Thành phần kéo vào | Đổi tên | Thuộc tính chỉnh sửa |
|:--|:--|:--|
| Label | lblTieuDe | Text: BÀI TOÁN, FontSize: 24, tích chọn FontBold |
| Label | lblDeBai | Text: Giải phương trình ax + b = 0 với a, b nhập từ bàn phím., Width: Fill parent |
| Button | btnVaoGiai | Text: Vào giải toán, Width: Fill parent |
| Button | btnTacGia | Text: Xem thông tin tác giả, Width: Fill parent |
| Image | Logo | Picture: LogoTnut.png, Height: 25 percent |

| Thêm `lblTieuDe` | Thêm `lblDeBai` |
|:--:|:--:|
| <img src="images/02-lbltieude.png" width="400" alt="Thêm lblTieuDe"> | <img src="images/03-lbldebai.png" width="400" alt="Thêm lblDeBai"> |
| **Thêm `btnVaoGiai`** | **Thêm `btnTacGia`** |
| <img src="images/04-btnvaogiai.png" width="400" alt="Thêm btnVaoGiai"> | <img src="images/05-btntacgia.png" width="400" alt="Thêm btnTacGia"> |

Screen1 hoàn chỉnh sau khi thêm logo trường:

<img src="images/06-them-logo.png" width="600" alt="Screen1 hoàn chỉnh">

**2. Lập trình chuyển màn hình (tab Blocks)**

Dùng khối `open another screen`: nút *Vào giải toán* mở Screen3, nút *Xem thông tin tác giả* mở Screen2.

<img src="images/08-blocks-btntacgia.png" width="480" alt="Khối lệnh chuyển màn hình của Screen1">

### Bước 3: Xây dựng màn hình 2 (Screen2 – Thông tin tác giả)

**1. Thiết kế giao diện (tab Designer)**

Chuyển sang Screen2, đặt Title là *Thông tin tác giả*, AlignHorizontal: Center, rồi kéo vào:

| Thành phần kéo vào | Đổi tên | Thuộc tính chỉnh sửa |
|:--|:--|:--|
| Image | Logo | Picture: LogoTnut.png |
| Label | Họ_tên | Text: tên tác giả, tích chọn FontBold |
| Label | MSSV | Text: MSSV: K235480106100 |
| Label | Lớp | Text: Lớp: K59KTP.K01 |
| Label | Email | Text: email sinh viên |
| Button | btnQuayLai | Text: Quay lại, nền đỏ, chữ trắng |

<img src="images/10-designer-tac-gia.png" width="600" alt="Thiết kế Screen2">

**2. Lập trình nút quay lại (tab Blocks)**

Khối `close screen` đóng Screen2 và trở về Screen1, không mở chồng thêm màn hình mới.

<img src="images/11-blocks-screen2.png" width="300" alt="Khối lệnh nút Quay lại của Screen2">

### Bước 4: Xây dựng màn hình 3 (Screen3 – Nhập input và xuất output)

**1. Thiết kế giao diện (tab Designer)**

Chuyển sang Screen3, đặt Title là *Giải toán*, AlignHorizontal: Center, rồi kéo vào:

| Thành phần kéo vào | Đổi tên | Thuộc tính chỉnh sửa |
|:--|:--|:--|
| Label | a | Text: a = |
| TextBox | txtA | Hint: Nhập a, FontSize: 20, tích chọn NumbersOnly |
| Label | b | Text: b = |
| TextBox | txtB | Hint: Nhập b, FontSize: 20, tích chọn NumbersOnly |
| Button | btnGiai | Text: Giải |
| Button | btnXoa | Text: Nhập lại |
| Button | btnQuayLai | Text: Quay lại, FontSize: 20, Width: 30 percent |
| Label | lblKetQua | Text: Kết quả sẽ hiện ở đây, FontSize: 20, Width: Fill parent |

| Ô nhập a | Ô nhập b |
|:--:|:--:|
| <img src="images/12-designer-nhap-a.png" width="400" alt="Thêm ô nhập a"> | <img src="images/13-designer-nhap-b.png" width="400" alt="Thêm ô nhập b"> |
| **Ba nút Giải, Nhập lại, Quay lại** | **Nhãn kết quả** |
| <img src="images/15-ba-nut-screen3.png" width="400" alt="Thêm ba nút"> | <img src="images/16-lblketqua.png" width="400" alt="Thêm lblKetQua"> |

Cả `txtA` và `txtB` đều bật NumbersOnly để chỉ nhận số:

<img src="images/14-numbersonly.png" width="260" alt="Bật NumbersOnly">

**2. Lập trình thuật toán giải toán (tab Blocks)**

App kiểm tra lần lượt từ trên xuống và chỉ chạy trường hợp đúng đầu tiên:

| Trường hợp | Kết quả hiển thị |
|:--|:--|
| Bỏ trống a hoặc b | Vui lòng nhập đủ a và b |
| a = 0 và b = 0 | Phương trình vô số nghiệm. |
| a = 0 và b ≠ 0 | Phương trình vô nghiệm. |
| a ≠ 0 | Nghiệm x = −b / a, làm tròn 2 chữ số thập phân |

Khối lệnh của nút **Giải**:

<img src="images/17-blocks-giai.png" width="800" alt="Khối lệnh nút Giải">

Toàn bộ khối lệnh của Screen3. Nút **Nhập lại** xoá trắng hai ô, đưa nhãn kết quả về chữ ban đầu và đặt con trỏ vào ô a; nút **Quay lại** đóng màn hình:

<img src="images/18-blocks-screen3.png" width="800" alt="Toàn bộ khối lệnh Screen3">

### Bước 5: Chạy thử trực tiếp và xuất file

- **Chạy thử:** chọn **Connect → AI Companion**, mở app MIT AI2 Companion trên điện thoại và quét mã QR.
- **Xuất file cài đặt:** chọn **Build → Android App (.apk)**. File `.apk` cài được trực tiếp lên điện thoại Android hoặc máy ảo.
- **Mã QR sau khi build:** quét để tải thẳng file `.apk` về điện thoại. Mã chỉ dùng được khoảng 2 giờ.
- **Xuất mã nguồn:** chọn **Projects → Export selected project (.aia) to my computer**. Mã nguồn của bài là file [GiaiPhuongTrinh.aia](GiaiPhuongTrinh.aia), mở lại bằng **Projects → Import project (.aia) from my computer**.

## Đánh giá

- **Ưu điểm đạt được:**
    - Ba màn hình tách riêng theo chức năng, chuyển qua lại bằng nút bấm.
    - Thuật toán xét đủ các trường hợp: vô số nghiệm, vô nghiệm và có một nghiệm.
    - Có kiểm tra bỏ trống ô nhập trước khi tính, và chỉ cho nhập số.
    - Có nút Nhập lại để giải tiếp bài khác mà không phải tự xoá từng ô.
- **Hạn chế và hướng nâng cấp:**
    - Kết quả làm tròn 2 chữ số thập phân, chưa hiện được dạng phân số.
    - Hai khung HorizontalArrangement ở Screen3 chưa chứa thành phần nào nên giao diện còn khoảng trống phía trên ô nhập.
    - Có thể mở rộng để giải phương trình bậc hai.

---

# PHẦN 3: Ứng dụng trên điện thoại

| Screen1 – Thông báo bài toán | Screen2 – Thông tin tác giả | Screen3 – Giải toán |
|:--:|:--:|:--:|
| <img src="images/19-dien-thoai-screen1.jpg" width="250" alt="Screen1 trên điện thoại"> | <img src="images/20-dien-thoai-screen2.jpg" width="250" alt="Screen2 trên điện thoại"> | <img src="images/21-dien-thoai-screen3.jpg" width="250" alt="Screen3 giải phương trình 3x + 12 = 0"> |

Ví dụ trong ảnh Screen3: với a = 3, b = 12, app hiện **Nghiệm x = -4.00**, đúng với x = −12 / 3 = −4.
