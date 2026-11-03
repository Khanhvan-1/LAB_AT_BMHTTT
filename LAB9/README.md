# BÁO CÁO BÀI THỰC HÀNH LAB 9

## 1. Thông tin sinh viên
- **Họ và tên:** Nguyễn Hưng Văn Khánh
- **MSSV:** 1150080021
- **Lớp:** 11 ĐH THMT

## 2. Tên bài Lab
Mô phỏng tấn công DNS Spoofing và DNS Cache Poisoning trên mạng pfSense.

## 3. Mô hình
- **pfSense:** DNSLAB `10.9.0.1`, DMZ `172.16.6.1`.
- **DNS Server:** `10.9.0.10`, Ubuntu, BIND9.
- **Victim:** `10.9.0.100`, Ubuntu.
- **Attacker:** `10.9.0.200`, Kali Linux.
- **AUTH-DNS:** `172.16.6.20`, Python DNS Simulator.
- **DMZ-Web:** `172.16.6.10`, website hợp lệ.

## 4. Nội dung và kết quả
- Cấu hình mạng DNSLAB, BIND9 và firewall rules trên pfSense.
- Kiểm tra DNS hợp lệ trả về `172.16.6.10`.
- **Task 1:** Chỉnh sửa `/etc/hosts` để chuyển hướng tên miền sang Kali.
- **Task 2:** Mô phỏng Direct DNS Spoofing, Victim nhận IP giả `10.9.0.200`.
- **Task 3:** Kiểm thử DNS Cache Poisoning, Victim nhận IP giả nhưng chưa xác nhận bản ghi giả được lưu trong cache BIND9.
- Dùng Wireshark bắt và phân tích các gói DNS.
- Khôi phục DNS về `172.16.6.10` và thực hiện hardening.

## 5. Ghi chú
- Thực hành trên mạng VMnet9 cô lập bằng VMware.
- AUTH-DNS mô phỏng phản hồi trễ 1,5 giây.
- Script tấn công và HTTP Server chạy trên Kali.
- AUTH-DNS chưa xử lý đầy đủ truy vấn AAAA, đôi lúc gây lỗi phân giải.
- Khi chạy lại cần bật pfSense, DNS Server, Victim, Kali và AUTH-DNS.

## 6. Báo cáo
`Lab9_Lop11THMT_1150080021_NguyenHungVanKhanh.docx`