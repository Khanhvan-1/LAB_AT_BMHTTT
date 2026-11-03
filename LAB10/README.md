# BÁO CÁO BÀI THỰC HÀNH LAB 10

## 1. Thông tin sinh viên
- **Họ và tên:** Nguyễn Hưng Văn Khánh
- **MSSV:** 1150080021
- **Lớp:** 11 ĐH THMT

## 2. Tên bài Lab
Mô phỏng tấn công Remote DNS Cache Poisoning (Kaminsky Attack) trên mạng pfSense.

## 3. Mô hình
- **pfSense:** DNSLAB `10.9.0.1`, ATTACKNET `10.10.0.1`, DMZ `172.16.6.1`.
- **DNS Server:** `10.9.0.10`, Ubuntu, BIND9 và Vulnerable Resolver.
- **Victim:** `10.9.0.100`, Ubuntu.
- **Attacker:** `10.10.0.200`, Kali Linux.
- **AUTH-DNS Relay:** `172.16.6.20`, Python DNS Simulator.
- **DMZ-Web:** `172.16.6.10`, website hợp lệ.

## 4. Nội dung và kết quả
- Tạo mạng ATTACKNET trên VMnet10 và cấu hình firewall rules trên pfSense.
- Cấu hình BIND9, AUTH-DNS Relay và kiểm tra DNS baseline.
- Xác nhận Kali không bắt được lưu lượng DNS nội bộ của DNSLAB.
- Chạy Vulnerable Resolver với cổng nguồn UDP `33333`.
- Mô phỏng Kaminsky Remote DNS Cache Poisoning với batch 4096 giá trị đoán.
- Kịch bản chưa đầu độc cache thành công, Victim vẫn nhận IP hợp lệ `172.16.6.10`.
- Sử dụng Wireshark và pfSense Packet Capture để phân tích lưu lượng DNS.
- Khôi phục BIND9, kiểm tra DNS và hoàn thiện báo cáo Word.

## 5. Ghi chú
- Thực hành trên VMware với mạng DNSLAB và ATTACKNET tách biệt.
- Kali không sử dụng Promiscuous Mode để nghe lén DNSLAB.
- AUTH-DNS Relay sử dụng UDP 53 và UDP 5300.
- Thư viện dnspython được bổ sung offline do máy ảo không có Internet.
- Chương trình tấn công chỉ mô phỏng trong mạng LAB, không thực hiện trên Internet thật.
- Khi chạy lại cần bật pfSense, DNS Server, Victim, Kali và AUTH-DNS Relay.

## 6. Báo cáo
`Lab10_Lop11THMT_1150080021_NguyenHungVanKhanh.docx`