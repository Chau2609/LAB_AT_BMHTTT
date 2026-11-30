# LAB 2: MÃ HÓA ĐỐI XỨNG HIỆN ĐẠI

## Thông tin sinh viên
- **Họ và tên:** Ngô Ngọc Bảo Châu
- **MSSV:** 1150080044
- **Lớp:** 11_THMT

## Tóm tắt bài thực hành
Bài thực hành xây dựng ứng dụng mã hóa và giải mã dữ liệu bằng các thuật toán mật mã đối xứng hiện đại gồm **DES, TripleDES (3DES), AES (GCM & CTR), RC4 và Twofish**. Chương trình kết hợp giao diện đồ họa **Java Swing** (Apache NetBeans Maven), **Python** (Tkinter + thư viện `cryptography`) và hệ quản trị cơ sở dữ liệu **Microsoft SQL Server** để quản lý đăng ký/đăng nhập người dùng (băm mật khẩu bằng PBKDF2-HMAC-SHA256 kèm salt), đọc/ghi tệp bản mã và lưu trữ lịch sử thao tác mã hóa.

## Cấu trúc thư mục
- `LAB2_MaHoaHienDai/`: Mã nguồn dự án Java Swing Maven (`pom.xml`, các tệp `.java` và `.form` trong `src/main/java/week_02/`).
- `aes_cbc_gui.py`: Chương trình mã hóa/giải mã AES-256-CBC viết bằng Python.
- `01_Tao_CSDL.sql`, `02_Tao_Tai_Khoan_SQL.sql`: Các tệp SQL khởi tạo cơ sở dữ liệu `LAB2_MaHoaHienDai` và tài khoản kết nối.
- `AnhMinhChung/`: Hình ảnh chụp màn hình kết quả kiểm thử toàn bộ các chức năng.

## Hướng dẫn chạy chương trình
1. **Cơ sở dữ liệu (SQL Server):**
   - Mở SSMS, chạy tệp `01_Tao_CSDL.sql` để tạo database `LAB2_MaHoaHienDai` cùng hai bảng `app_users` và `crypto_history`.
   - Mở `02_Tao_Tai_Khoan_SQL.sql`, thay `<YOUR_PASSWORD>` bằng mật khẩu tùy chọn và thực thi để tạo tài khoản `lab2_user`.
2. **Ứng dụng Java Swing (NetBeans):**
   - Mở project `LAB2_MaHoaHienDai` bằng Apache NetBeans (JDK 17+).
   - Nhấn `Shift + F11` (**Clean and Build**) để tải các thư viện phụ thuộc (`mssql-jdbc` và `bcprov-jdk18on`).
   - Nhấn `F6` (**Run**) để mở `frm_Menu`, chọn **Kết nối SQL Server** và thực hiện các bài 2.1 – 2.6.
3. **Ứng dụng Python (AES-CBC):**
   - Cài đặt thư viện: `py -m pip install cryptography`
   - Chạy kiểm thử tự động: `py aes_cbc_gui.py --self-test`
   - Chạy giao diện chương trình: `py aes_cbc_gui.py`
