# LAB 4: TRAO ĐỔI KHÓA DIFFIE–HELLMAN VÀ TCP SOCKET

- **Họ và tên:** Ngô Ngọc Bảo Châu
- **MSSV:** 1150080044
- **Lớp:** K11_THMT

## 1. Môi trường thực hiện
- **Ngôn ngữ & IDE:** Java (JDK 17), Apache NetBeans IDE 31, Maven (`LAB4_DHSocket`, package `week_04`)
- **Cơ sở dữ liệu:** Microsoft SQL Server 

## 2. Nội dung chính đã thực hiện
- **Trao đổi khóa Diffie–Hellman (`frm_Alice`, `frm_Bob`):** Sinh cặp khóa công khai (`A.pub`, `B.pub`), tính bí mật chung, đối chiếu vân tay SHA-256 và xuất khóa chung DES (`A.txt`, `B.txt`).
- **Mã hóa & giải mã DES (`frm_DESCS`):** Mã hóa/giải mã văn bản tiếng Việt bằng khóa chung Diffie–Hellman, kiểm tra xử lý lỗi khóa HEX không hợp lệ.
- **Truyền thông TCP Socket bảo mật (`socket_Server`, `socket_Client`, `frm_socket_Server`, `frm_socket_Client`):** Thiết lập phiên trao đổi khóa Diffie–Hellman qua TCP Socket kết hợp mã hóa xác thực AES-GCM trên cả chế độ CLI và giao diện Java Swing.
- **Lưu trữ lịch sử SQL Server (`HistoryDao`, `frm_LichSu`):** Ghi nhận toàn bộ nhật ký thao tác vào bảng `dbo.EventHistory`.
## 3. Hướng dẫn chạy chương trình

 Bước 1: Chuẩn bị Cơ sở dữ liệu SQL Server
1. Mở **SQL Server Management Studio (SSMS)**, kết nối vào instance SQL Server (cổng TCP `14333`).
2. Mở và chạy các tệp script `.sql` trong thư mục dự án để tạo cơ sở dữ liệu `LAB4_DHSocket`, bảng `dbo.EventHistory` và tài khoản `lab4_user` (cấp quyền `SELECT`, `INSERT`).
3. Cập nhật thông tin kết nối (Server, Port, Database, User, Password) trong `DbConfig.java` hoặc trực tiếp trên giao diện form **Kết nối SQL Server**.

 Bước 2: Mở và Build dự án trên Apache NetBeans
1. Mở **Apache NetBeans IDE 31**  chọn **File**  **Open Project...**  chọn thư mục `LAB4_DHSocket`.
2. Chuột phải vào dự án `LAB4_DHSocket` $\rightarrow$ chọn **Clean and Build** để Maven tải thư viện và biên dịch mã nguồn.

 Bước 3: Chạy giao diện chính (`frm_Menu`)
1. Mở tệp `src/main/java/week_04/frm_Menu.java`, nhấn **`Shift + F6`** (hoặc chuột phải **Run File**) để khởi chạy menu điều hướng chính.
2. Từ cửa sổ **LAB 4 - DIFFIE-HELLMAN VÀ TCP SOCKET**, thực hiện lần lượt các chức năng:
   - **Kết nối SQL Server:** Nhập thông số kết nối (`127.0.0.1`, port `14333`, database `LAB4_DHSocket`) và bấm **Test Connection** để kiểm tra kết nối.
   - **4.1 Alice & 4.1 Bob (Trao đổi khóa Diffie–Hellman):** Mở đồng thời hai cửa sổ Alice và Bob  bấm **Generate** ở cả hai bên để tạo khóa công khai (`A.pub`, `B.pub`)  bấm **Key Display** để đọc khóa công khai của đối phương  bấm **Make Secret Key** và đối chiếu **Vân tay SHA-256** trùng khớp bấm **Encrypt Secret Key** để xuất khóa chung DES (`data_lab4\A.txt` và `data_lab4\B.txt`).
   - **4.1 DESCS (Mã hóa/Giải mã DES):** Bấm **Open Alice's Key** hoặc **Open Bob's Key** để nạp khóa HEX  nhập bản rõ (hỗ trợ tiếng Việt có dấu)  bấm **Encrypt** để mã hóa và **Decrypt** để giải mã.
   - **4.2 Socket Server & 4.2 Socket Client (Giao diện Swing):** Mở cả hai form bấm **Start** bên Server (cổng `12345`)  bấm **Connect** bên Client để thiết lập khóa phiên AES-GCM qua Diffie–Hellman nhập thông điệp và bấm **Send to Server**.
   - **Xem lịch sử:** Mở form lịch sử để kiểm tra toàn bộ nhật ký thao tác được lưu từ bảng `dbo.EventHistory`.

### Bước 4: Chạy TCP Socket chế độ dòng lệnh (CLI)
1. Mở `socket_Server.java`, nhấn **`Shift + F6`** để khởi động Server lắng nghe tại cổng `12345`.
2. Mở `socket_Client.java`, nhấn **`Shift + F6`** để kết nối Client tới Server, nhập nội dung thông điệp trên cửa sổ Output và gõ `exit` để ngắt kết nối.
