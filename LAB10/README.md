Tên: Ngô Ngọc Bảo Châu
Lớp: 11_ĐH_THMT
MSSV: 1150080044
LAB 10 – Remote DNS Cache Poisoning

Thực hành mô phỏng tấn công đầu độc bộ nhớ đệm DNS từ xa (kiểu Kaminsky) trong môi trường mạng ảo cô lập phía sau tường lửa pfSense, kế thừa hạ tầng từ LAB 9 và đối chiếu cơ chế phòng thủ của BIND9 hiện đại.

Kiến trúc & Thành phần chính
- pfSense (`DNSLAB` `10.9.0.1/24` & `ATTACKNET` `10.10.0.1/24`):** Phân đoạn mạng cô lập, tách máy tấn công sang subnet riêng và áp dụng firewall rules kiểm soát chặt lưu lượng giữa các phân vùng.
- DNS-SERVER (`10.9.0.10` – Ubuntu Server):** Chạy resolver mô phỏng (`vuln_resolver_lab10.py`, cổng nguồn cố định UDP `33333`) trong pha tấn công, sau đó khôi phục về BIND9 chuẩn.
- VICTIM (`10.9.0.100` – Windows/Ubuntu client):** Máy khách trỏ DNS về `10.9.0.10` để kiểm thử baseline, chuyển hướng sau khi bị đầu độc cache và khôi phục.
- ATTACKER – Kali (`10.10.0.200`):** Nằm ở phân vùng `ATTACKNET`, tắt sniffing trên `DNS-LAB` (`Promiscuous Mode = Deny`), chạy `kaminsky_remote_lab10.py`, `evil_dns_lab10.py` và web giả lập trên cổng `80`.
- AUTH-DNS / RELAY (`172.16.6.20`) & DMZ-WEB (`172.16.6.10`):** Máy chủ DNS authoritative hợp lệ kết hợp race harness (`UDP/5300`) và trang web hợp lệ trong vùng DMZ.

Các nội dung thực hiện
1. Tách mạng & Xác nhận tính Remote: Chuyển Kali sang `ATTACKNET` (`10.10.0.200/24`), đặt `Promiscuous Mode = Deny` và kiểm chứng Kali không sniff được lưu lượng `DNS-SERVER <-> AUTH-DNS`.
2. Baseline: Kiểm tra phân giải chuẩn (`www.example.lab10.test` -> `172.16.6.10`) từ Victim trước khi tấn công.
3. Task 1 – Remote Cache Poisoning / Kaminsky Simulation: Dùng subdomain ngẫu nhiên ở mỗi vòng để tránh cache hit, thử đoán Transaction ID 16-bit theo từng batch qua race relay để tiêm bản ghi ủy quyền `NS` (`ns.evil.example.lab10.test`) và `Glue A` (`10.10.0.200`), chuyển hướng Victim sang trang web giả lập trên Kali.
4. Task 2 – Phân tích Cache & Kết quả: Đối chiếu kết quả phân giải, traffic bắt gói và luồng truy vấn upstream trước và sau khi cache bị đầu độc; phân tích quy tắc kiểm tra phạm vi `in-bailiwick`.
5. Khôi phục & Hardening: Dừng resolver mô phỏng, khởi động lại BIND9, giữ `recursion ACL` chỉ cho dải nội bộ `10.9.0.0/24`, kiểm chứng `source-port randomization`, duy trì `DNSSEC validation` và gỡ bỏ rule/interface tạm thời sau buổi thực hành.
