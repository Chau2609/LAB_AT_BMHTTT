# LAB 1: MÃ HÓA ĐỐI XỨNG CỔ ĐIỂN

## Thông tin sinh viên
- **Họ và tên:** Ngô Ngọc Bảo Châu
- **MSSV:** 1150080044
- **Lớp:** K11_THMT
- **Video demo:** https://youtu.be/dqJt8SXPmJk

## Môi trường thực hành
- **Ngôn ngữ & JDK:** OpenJDK 17 (Java Swing)
- **IDE:** Apache NetBeans
- **Cơ sở dữ liệu:** SQL Server 2022 Express, SQL Server Management Studio (SSMS)

## Nội dung đã thực hiện
- **6 thuật toán mã hóa cổ điển (mã hóa, giải mã, mở/lưu file):**
  - Caesar (`1.1 Caesar`)
  - Vigenère (`1.2 Vigenère`)
  - Rail Fence (`1.3 Rail Fence`)
  - Playfair (`1.4 Playfair` – ma trận khóa 5x5, `I` và `J` dùng chung ô)
  - Hoán vị cột / Transposition (`1.5 Transposition`)
  - Autokey (`1.6 Autokey`)
- **Menu chính & Chương trình tổng hợp:** Mở từng form riêng biệt từ menu chính (đóng form con không tắt ứng dụng chính), hỗ trợ chọn thuật toán, chạy mã hóa/giải mã, đọc/ghi file và ghi lịch sử thao tác vào cơ sở dữ liệu.
- **Lưu trữ lịch sử với SQL Server:** Kết nối tới database `LAB1_MaHoaCoDien` và lưu nhật ký vào bảng `dbo.history` (`id`, `created_at`, `algorithm`, `operation`, `input_text`, `result_text`), kiểm tra truy vấn trực tiếp trên SSMS.
- **Thí nghiệm phân tích / tấn công mật mã cổ điển:**
  - Brute Force Caesar (thử đủ 26 khóa)
  - Phân tích tần suất chữ cái (Frequency Analysis)
  - Tấn công bản rõ đã biết (Known Plaintext – Vigenère)

## Kết quả kiểm thử 6 thuật toán

| Bài | Thuật toán | Plaintext | Key | Ciphertext mẫu | Kết quả chạy | Đánh giá |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1.1 | Caesar | HELLO | 3 | KHOOR | KHOOR | Đạt |
| 1.2 | Vigenère | HELLO | KEY | RIJVS | RIJVS | Đạt |
| 1.3 | Rail Fence | HELLO WORLD | 3 | HOREL OLLWD | HOREL OLLWD | Đạt |
| 1.4 | Playfair | HELLOWORLD | KEYWORD | GYIZSCOKCFBU | GYIZSCOKCFBU | Đạt |
| 1.5 | Transposition | BAOMAT | 2,3,1 | AAOTBM | AAOTBM | Đạt |
| 1.6 | Autokey | HELLO | KEY | RIJSS | RIJSS | Đạt |

## Nhận xét điểm yếu và phương pháp tấn công các thuật toán cổ điển

| Thuật toán | Điểm yếu bảo mật chính | Phương pháp tấn công phổ biến |
| :--- | :--- | :--- |
| Caesar | Không gian khóa nhỏ (26 khóa), giữ nguyên phân bố tần suất chữ cái. | Tấn công vét cạn (Brute Force) 26 khóa; phân tích tần suất chữ cái đơn. |
| Vigenère | Khóa lặp lại theo chu kỳ cố định nên các ký tự cách nhau đúng độ dài khóa bị mã hóa như dịch Caesar. | Tìm độ dài khóa bằng Kasiski / chỉ số trùng hợp (Friedman), phân tích tần suất từng cột; tấn công bản rõ đã biết (Known Plaintext). |
| Rail Fence | Số hàng nhỏ hơn độ dài bản rõ; chỉ hoán vị vị trí mà không đổi tập ký tự gốc. | Thử vét cạn số hàng từ 2 đến $n$; phân tích tần suất ký tự để nhận diện mã hoán vị. |
| Playfair | Mã hóa theo cặp 2 chữ cái trên bảng 5x5 nên tần suất các cặp chữ đặc trưng vẫn lộ diện. | Thống kê tần suất cặp chữ cái (digram analysis); dùng cặp bản rõ – bản mã đã biết để dựng lại ma trận khóa. |
| Transposition | Chỉ đổi thứ tự cột/ký tự của bản rõ, giữ nguyên tần suất mọi ký tự. | Thử các độ dài khóa nhỏ, hoán vị cột kết hợp ghép từ có nghĩa (anagramming). |
