# LAB 5: Hàm Băm, Chứng Chỉ Số X.509 và BCrypt (`LAB5_HamBam`)

## Thông tin sinh viên
- **Họ và tên:** Ngô Ngọc Bảo Châu
- **MSSV:** 1150080044
- **Lớp:** 11ĐHTHMT
- **link ytb** https://youtu.be/xKbAjMZUHAY

---

## Môi trường thực hiện
- **Hệ điều hành:** Windows
- **Ngôn ngữ & Nền tảng:** Java 17 (Java Swing GUI), quản lý dự án bằng Apache Maven
- **IDE lập trình:** Apache NetBeans IDE
- **Hệ quản trị CSDL:** Microsoft SQL Server (SQL Server 16.0.1000) & SQL Server Management Studio (SSMS)
- **Thư viện chính sử dụng:**
  - `mssql-jdbc` (Kết nối cơ sở dữ liệu SQL Server)
  - `jBCrypt` (Băm và xác minh mật khẩu an toàn với Salt)
  - `Bouncy Castle` (`bcpkix-jdk18on` / `bcprov-jdk18on` – Tạo chứng chỉ số X.509 tự ký)

---

## Tóm tắt nội dung bài thực hành

Dự án **`LAB5_HamBam`** (package `week_05`) xây dựng ứng dụng Java Swing tích hợp SQL Server nhằm minh họa các kỹ thuật băm dữ liệu, kiểm tra tính toàn vẹn tệp, tạo chứng chỉ số và bảo vệ mật khẩu:

1. **Kết nối cơ sở dữ liệu SQL Server (`frm_KetNoiSQL`):**
   - Thiết lập cấu hình kết nối tới database `LAB5_HamBam` thông qua tài khoản `lab5_user` (cổng `14333`, mật khẩu cấu hình riêng trong môi trường chạy/biến môi trường) và kiểm tra trạng thái kết nối trực tiếp trên giao diện.
2. **Bài 5.1 – Hàm băm MD5 (`frm_MD5`):**
   - Thực hiện băm chuỗi văn bản bằng thuật toán MD5 (xuất chuỗi HEX 128-bit / 32 ký tự) và tự động lưu lịch sử thao tác vào bảng `dbo.HashHistory`.
3. **Bài 5.2 – Họ hàm băm SHA (`frm_SHA`):**
   - Tính toán đồng thời giá trị băm của dữ liệu đầu vào theo 3 chuẩn **SHA-1** (40 ký tự HEX), **SHA-256** (64 ký tự HEX) và **SHA-512** (128 ký tự HEX), đồng thời ghi nhận lịch sử vào SQL Server.
4. **Bài 5.3 – Kiểm tra tính toàn vẹn tệp (`frm_FileHash`):**
   - Tính mã băm **SHA-256** cho tệp tin bất kỳ, lưu mã băm gốc ra tệp `.sha256` và đối chiếu để phát hiện tệp còn nguyên vẹn (`MATCH`) hay đã bị chỉnh sửa nội dung (`MISMATCH`).
5. **Bài 5.4 – Tạo chứng chỉ số X.509 tự ký (`frm_SSL`):**
   - Sinh cặp khóa **RSA 2048-bit**, khởi tạo chứng chỉ số X.509 tự ký với thuật toán chữ ký **SHA256withRSA**, hiển thị thông tin chi tiết cùng định dạng **PEM**, xuất tệp chứng chỉ và lưu thông tin vào bảng `dbo.CertificateHistory`.
6. **Bài 5.5 – Băm và xác minh mật khẩu với BCrypt (`frm_BCrypt`):**
   - Băm mật khẩu người dùng bằng thuật toán **BCrypt** (tự động sinh Salt ngẫu nhiên cho mỗi lần băm), kiểm tra khớp mật khẩu (`ĐÚNG mật khẩu` / `SAI mật khẩu`), hỗ trợ đăng ký và đăng nhập tài khoản lưu trữ trong bảng `dbo.PasswordUsers`.
7. **Menu điều hướng & Xem lịch sử (`frm_Menu`, `frm_LichSu`):**
   - Giao diện trung tâm mở nhanh các chức năng từ 5.1 đến 5.5 và truy xuất danh sách lịch sử băm từ bảng `dbo.HashHistory` hiển thị lên bảng `JTable`.


## Cấu trúc thư mục chính
```text
LAB5_HamBam/
├── pom.xml
└── src/main/java/week_05/
    ├── DbConfig.java          # Quản lý thông tin kết nối SQL Server
    ├── HashUtil.java          # Tiện ích xử lý băm chung
    ├── MD5Util.java           # Xử lý thuật toán MD5
    ├── SHAUtil.java           # Xử lý thuật toán SHA-1, SHA-256, SHA-512
    ├── FileHashUtil.java      # Tính và kiểm tra mã băm SHA-256 cho tệp
    ├── SSLUtil.java           # Tạo chứng chỉ số X.509 tự ký (RSA 2048)
    ├── BCryptUtil.java        # Băm và xác minh mật khẩu BCrypt
    ├── HistoryDao.java        # Truy xuất dữ liệu lịch sử băm & chứng chỉ
    ├── UserDao.java           # Quản lý đăng ký & đăng nhập bảng PasswordUsers
    ├── frm_Menu.java          # Giao diện menu chính
    ├── frm_KetNoiSQL.java     # Giao diện cấu hình kết nối SQL Server
    ├── frm_LichSu.java        # Giao diện hiển thị lịch sử thao tác
    ├── frm_MD5.java           # Giao diện Bài 5.1
    ├── frm_SHA.java           # Giao diện Bài 5.2
    ├── frm_FileHash.java      # Giao diện Bài 5.3
    ├── frm_SSL.java           # Giao diện Bài 5.4
    └── frm_BCrypt.java        # Giao diện Bài 5.5
