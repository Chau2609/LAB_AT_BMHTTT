# LAB 1: MÃ HÓA ĐỐI XỨNG CỔ ĐIỂN

Sinh viên thực hiện: Ngô Ngọc Bảo Châu
MSSV: 1150080044
Lớp: K11_THMT
Video Demo:https://youtu.be/dqJt8SXPmJk
  Môi trường & Công nghệ
Ngôn ngữ & Giao diện: Java (OpenJDK 17), Java Swing
Quản lý dự án: Apache Maven (`pom.xml`), Apache NetBeans
Cơ sở dữ liệu: Microsoft SQL Server 2022 Express, SSMS
##  Giới thiệu dự án
Dự án xây dựng ứng dụng desktop bằng **Java Swing** (quản lý bằng **Maven**) nhằm mô phỏng các thuật toán mã hóa đối xứng cổ điển, lưu trữ lịch sử thao tác vào **Microsoft SQL Server** và minh họa một số kỹ thuật tấn công thám mã cơ bản.

### Chức năng chính
* **6 thuật toán mã hóa cổ điển (riêng lẻ):** Caesar, Vigenère, Rail Fence, Playfair (tạo ma trận khóa 5x5), Transposition (hoán vị cột) và Autokey. Hỗ trợ mã hóa, giải mã và đọc/ghi tệp văn bản (`.txt`).
* **Chương trình tổng hợp & Lưu lịch sử SQL Server:** Cho phép chọn nhanh cả 6 thuật toán trên một giao diện thống nhất, cấu hình kết nối JDBC tới SQL Server và tự động lưu/truy vấn lịch sử thao tác từ bảng `dbo.history`.
* **Thí nghiệm phân tích (tấn công) mật mã cổ điển:**
  * *Brute Force Caesar:* Thử toàn bộ 26 khóa khả dĩ và gợi ý bản rõ có nghĩa nhất.
  * *Frequency Analysis:* Thống kê số lần và tần suất xuất hiện của các chữ cái.
  * *Known Plaintext (Vigenère):* Dò ngược khóa từ cặp bản rõ – bản mã đã biết.
* **Menu điều hướng trung tâm (`frm_Menu`):** Mở độc lập từng form chức năng mà không làm tắt chương trình chính.
  ## Cấu trúc thư mục
```text
├── LAB1_TuLam/                               # Thư mục dự án Maven (pom.xml, src/main/java/week_01/)
├── LAB1_MaHoaCoDien.sql                      # Script tạo database, bảng dbo.history và câu truy vấn kiểm tra
├── BaoCao_LAB1_1150080044_NgoNgocBaoChau.docx # Báo cáo kết quả kiểm thử và hình ảnh minh họa
└── 1150080044_NgoNgocBaoChau_LAB1.zip        # Gói bài nộp nén đầy đủ

