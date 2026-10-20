# BÁO CÁO BÀI THỰC HÀNH LAB 7

## 1. Thông tin sinh viên
- **Họ và tên:** Nguyễn Hưng Văn Khánh
- **MSSV:** 1150080021
- **Lớp:** 11 ĐH THMT

## 2. Tên bài Lab
Xây dựng chính sách Web Protection trên mô hình pfSense và Web Proxy.

## 3. Mô hình
- **pfSense:** LAN `10.6.0.1`, DMZ `172.16.6.1`.
- **DC01/DNS:** `10.6.0.10`.
- **WEB-PROXY:** `10.6.0.30`, Ubuntu, E2Guardian → Squid, kết hợp ClamAV.
- **DMZ-Web:** `172.16.6.10`, IIS phục vụ 13 website mô phỏng.
- **Client-B:** `10.6.0.22`, sử dụng proxy `10.6.0.30:8080`.

## 4. Nội dung và kết quả
- Cấu hình DNS `lab7.test`, alias và firewall rules ép Client dùng proxy.
- Kiểm thử website bình thường, hard block, warning và Education.
- Thiết lập temporary bypass 300 giây cho nhóm cảnh báo.
- Kiểm thử khung truy cập 60 phút cho Entertainment/Game bằng Squid.
- ClamAV phát hiện EICAR, E2Guardian chặn tải và ghi log.
- Cho phép tải đủ 100 MiB; chặn file 110 MiB bằng Squid.
- Thu thập ảnh minh chứng và log firewall/proxy trong báo cáo Word.

## 5. Ghi chú
- Lịch truy cập được cấu hình trên Squid, không phải quota tích lũy hay Schedule pfSense.
- Thử AV và dung lượng qua nguồn HTTP tạm trên Ubuntu tại 
127.0.0.1; Defender trên DMZ đã xóa EICAR.
- HTTPS inspection chưa triển khai.
- Khi chạy lại, bật pfSense, DC01, DMZ-Web và WEB-PROXY; nguồn HTTP tạm cần khởi chạy lại nếu muốn thử AV/dung lượng.

## 6. Báo cáo
[Lab7_Lop11THMT_1150080021_NguyenHungVanKhanh.docx]
