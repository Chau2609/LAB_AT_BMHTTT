Tên: Ngô Ngọc Bảo Châu
Lớp: 11_ĐH_THMT
MSSV: 1150080044
#  LAB 8 – Local DNS Attack (DNS Spoofing & Cache Poisoning)

Thực hành tấn công và phòng thủ DNS cục bộ trong mạng ảo cô lập `DNS-LAB` (`10.9.0.0/24`) phía sau tường lửa pfSense, kế thừa môi trường lab hiện có trên VirtualBox với Ubuntu Server/Desktop 24.04 và Kali Linux.

Kiến trúc & Thành phần chính
- pfSense (`10.9.0.1/24` – interface `DNSLAB`): Phân đoạn mạng cô lập, cho phép lưu lượng lab cần thiết và chặn truy cập sang `LAN-DOMAIN` (`10.6.0.0/24`), `MGMT` (`192.168.56.0/24`) cũng như lưu lượng tấn công ra bên ngoài.
- DNS-SERVER (`10.9.0.10` – Ubuntu Server 24.04 + BIND9):** Chạy recursive/caching resolver cho `10.9.0.0/24`, authoritative cho `lab9.test` và chuyển tiếp `external.lab9.test` tới máy chủ DNS mô phỏng.
- VICTIM (`10.9.0.100` – Ubuntu 24.04): Client trỏ DNS về `10.9.0.10` để kiểm thử phân giải, tấn công và khôi phục.
- ATTACKER – Kali (`10.9.0.200`): Sử dụng Scapy, Wireshark/tcpdump và HTTP server giả lập để quan sát gói tin và thực hiện tấn công; cấu hình `Promiscuous Mode = Allow VMs` trong pha thực hành.
- APP-TEST / AUTH-DNS (`172.16.6.20`) & DMZ-WEB (`172.16.6.10`): Máy chủ DNS authoritative mô phỏng (có độ trễ phản hồi) và máy chủ web hợp lệ.

Các nội dung thực hiện
1. Dựng mạng & Baseline: Tạo snapshot, cấu hình interface và rule cô lập trên pfSense, kiểm tra phân giải chuẩn và bắt gói bằng Wireshark.
2. Task 1 – `/etc/hosts` Redirection* Chỉnh sửa `/etc/hosts` trên Victim để chuyển hướng cục bộ, đối chiếu sự khác biệt giữa trình duyệt/`getent`/`curl` và `dig @10.9.0.10`.
3. Task 2 – Direct DNS Spoofing: Giả mạo phản hồi DNS trực tiếp tới Victim (khớp Transaction ID và cổng UDP) trước khi phản hồi thật đến.
4. Task 3 – DNS Cache Poisoning: Giả mạo phản hồi tới resolver `DNS-SERVER` để lưu bản ghi giả (`10.9.0.200`) vào cache BIND9 theo TTL, làm ảnh hưởng nhiều truy vấn dùng chung resolver.
5. Khôi phục & Hardening: Xóa cache (`rndc flush`, `resolvectl flush-caches`), khôi phục cấu hình/file gốc, đưa `Promiscuous Mode` về `Deny`, bật lại DNS COOKIE và đánh giá các biện pháp phòng thủ (phân đoạn mạng, kiểm soát DNS egress, DNSSEC, giám sát log).
