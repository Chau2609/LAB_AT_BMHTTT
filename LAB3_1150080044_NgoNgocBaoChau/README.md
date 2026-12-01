# LAB 3 – MÃ HÓA KHÓA CÔNG KHAI (PUBLIC-KEY CRYPTOGRAPHY)

## 1. Thông tin sinh viên
* **Họ và tên:** Ngô Ngọc Bảo Châu
* **MSSV:** 1150080044
* **Lớp:** 11_ĐH_THMT (K11_THMT)
* **link ytb:** https://youtu.be/6GrpM55zj_8

## 2. Môi trường thực hiện
* **Ngôn ngữ & Nền tảng:** Java 17 (OpenJDK 17), Apache Maven, Java Swing
* **IDE:** Apache NetBeans
* **Cơ sở dữ liệu:** Microsoft SQL Server (`LAB3_MaHoaKhoaCongKhai`), thư viện kết nối `mssql-jdbc` (v12.8.1.jre11)
* **Thư viện mật mã:** Java Cryptography Architecture (`java.security`, `javax.crypto`)

## 3. Tóm tắt nội dung thực hiện

Project `LAB3_MaHoaKhoaCongKhai` (package `week_03`, giao diện điều hướng chính `frm_Menu`) triển khai đầy đủ các bài thực hành về mật mã khóa công khai, chữ ký số và lưu trữ lịch sử thao tác:

1. **Bài 3.1 – Mật mã RSA Console (`RSADemo`):**
   * Sinh cặp khóa `RSA-2048` và `RSA-3072`, mã hóa/giải mã với cơ chế đệm `OAEPWithSHA-256AndMGF1Padding`.
   * So sánh hiệu năng thời gian sinh khóa, giới hạn độ dài bản rõ (190 byte với RSA-2048 và 318 byte với RSA-3072) và kích thước bản mã Base64.

2. **Bài 3.2 – Mật mã RSA giao diện Swing (`frm_RSA`):**
   * Cho phép chọn kích thước khóa (`2048` / `3072` bit), tạo khóa, mã hóa và giải mã trực quan.
   * Kiểm chứng tính ngẫu nhiên của OAEP: cùng một bản rõ `HELLO RSA` tạo ra các chuỗi bản mã khác nhau qua mỗi lần mã hóa.

3. **Bài 3.3 – Mật mã đường cong Elliptic ECC (`frm_ECC`):**
   * Sinh cặp khóa trên đường cong `secp256r1`, xuất/nhập khóa qua tệp văn bản (không lưu kèm khóa riêng lên kho lưu trữ).
   * Thực hiện trao đổi khóa ECDH kết hợp `AES-GCM` để mã hóa/giải mã và kiểm thử cơ chế phát hiện sai khóa (`AEADBadTagException: Tag mismatch`).

4. **Bài 3.4 – Hệ mã lai RSA + AES-GCM (`frm_RSA_AES`):**
   * Khắc phục giới hạn kích thước dữ liệu của RSA thuần bằng cách dùng `AES-256-GCM` mã hóa văn bản dài (> 1.000 ký tự) và dùng `RSA-OAEP` bảo vệ khóa phiên AES.
   * Kiểm thử tính toàn vẹn dữ liệu thông qua chức năng sửa 1 ký tự bản mã và xác nhận hệ thống chặn giải mã thành công.

5. **Bài 3.5 – Chữ ký số ECDSA (`frm_ECC_Signature`):**
   * Ký số thông điệp bằng khóa riêng với thuật toán `SHA256withECDSA` và xác minh bằng khóa công khai (`VALID`).
   * Kiểm thử thay đổi nội dung thông điệp sau khi ký và xác nhận kết quả trả về `INVALID`.

6. **Bài 3.6 – Kết nối SQL Server & Lưu lịch sử (`frm_KetNoiSQL`, `frm_LichSu`):**
   * Kết nối cơ sở dữ liệu `LAB3_MaHoaKhoaCongKhai` qua JDBC và tự động ghi nhật ký toàn bộ thao tác (`ENCRYPT`, `DECRYPT`, `SIGN`, `VERIFY`) cùng trạng thái thành công/thất bại vào bảng `dbo.History`.

## 4. Cấu trúc thư mục nộp bài
* `src/main/java/week_03/`: Mã nguồn Java và các biểu mẫu giao diện Swing (`.java`, `.form`).
* `pom.xml`: Tệp cấu hình dự án Maven và khai báo thư viện `mssql-jdbc`.
* `LAB3_Tao_SQL.sql`, `LAB3_Tao_TaiKhoan_LAB.sql`, `LAB3_KiemTra_LichSu.sql`: Các kịch bản khởi tạo CSDL, phân quyền tài khoản thực hành (đã ẩn mật khẩu) và truy vấn kiểm tra dữ liệu.
* `K11_THMT_1150080044_Ngô Ngọc Bảo Châu.docx`: Báo cáo kết quả thực hành kèm hình ảnh minh chứng.
