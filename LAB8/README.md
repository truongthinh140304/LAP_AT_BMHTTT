# LAB 9 – LOCAL DNS ATTACK

* **Họ tên:** Nguyễn Trường Thịnh
* **MSSV:** 1150080157
* **Lớp:** 11\_DH\_CNPM2

## 1\. Mục tiêu

* Hiểu cơ chế phân giải tên qua `/etc/hosts` và DNS.
* Phân biệt giả phản hồi DNS đối với một client và đầu độc cache của resolver.
* Quan sát ảnh hưởng đến việc truy cập website, thời gian lưu cache và phạm vi tác động.
* Thực hành kiểm tra, khôi phục cấu hình và đề xuất biện pháp bảo vệ DNS.

## 2\. Mô hình thực hành

Bài thực hành sử dụng các máy ảo trong mạng DNSLAB riêng, kết nối đến DMZ qua pfSense. Môi trường triển khai thực tế sử dụng VMware Workstation.

|Thành phần|Địa chỉ IP|Vai trò|
|-|-|-|
|pfSense – DNSLAB|`10.9.0.1`|Gateway và kiểm soát lưu lượng giữa các mạng|
|DNS-SERVER|`10.9.0.10`|DNS resolver và quản lý zone nội bộ|
|VICTIM|`10.9.0.100`|Máy client thực hiện truy vấn và truy cập web|
|Kali|`10.9.0.200`|Máy thực hành mô phỏng và cung cấp website thay thế|
|DMZ-WEB|`172.16.6.10`|Website gốc trong DMZ|
|AUTH-DNS|`172.16.6.20`|DNS có thẩm quyền cho zone thử nghiệm bên ngoài; cần hoàn thiện|

Tên miền sử dụng:

* `www.lab9.test`: website nội bộ, kết quả DNS gốc là `172.16.6.10`.
* `www.external.lab9.test`: tên miền sử dụng trong kịch bản thử nghiệm với zone `external.lab9.test`.

## 3\. Nội dung cần thực hiện

### 3.1. Chuẩn bị mạng và dịch vụ

1. Gắn card mạng các máy ảo vào đúng mạng DNSLAB hoặc DMZ.
2. Thiết lập IP tĩnh, gateway và DNS; kiểm tra bằng `ip -br addr` và `ip route`.
3. Cấu hình firewall pfSense cho phép các luồng DNS và HTTP cần thiết. Đặt các rule cho phép cụ thể trước rule chặn tổng quát.
4. Cấu hình BIND trên DNS-SERVER: zone thuận `lab9.test`, zone ngược và chuyển tiếp zone `external.lab9.test` đến AUTH-DNS.
5. Hoàn thiện AUTH-DNS, bản ghi thử nghiệm và khả năng phân giải từ DNS-SERVER trước khi chạy các kịch bản giả phản hồi.
6. Khởi chạy Nginx trên DMZ-WEB và website mô phỏng trên Kali.
7. Kiểm tra phân giải tên và truy cập website gốc từ VICTIM.

### 3.2. Task 1 – Thay đổi phân giải tên bằng /etc/hosts

1. Ghi nhận kết quả DNS và nội dung website gốc.
2. Trên VICTIM, thêm ánh xạ `www.lab9.test` đến `10.9.0.200` trong `/etc/hosts`.
3. Dùng `getent hosts` và `curl` để kiểm tra tên miền trỏ đến website trên Kali.
4. Dùng `dig @10.9.0.10` để đối chiếu: truy vấn trực tiếp DNS vẫn trả kết quả gốc.
5. Xóa ánh xạ thử nghiệm khỏi `/etc/hosts`, kiểm tra lại và lưu ảnh minh chứng trước/sau.

### 3.3. Task 2 – Mô phỏng giả phản hồi DNS đối với Victim

1. Chuẩn bị Python, Scapy và script `dns\_spoof\_lab9.py` từ tài nguyên bài học trên Kali.
2. Đọc `README.txt`, xem trợ giúp của script và xác định đúng interface DNSLAB.
3. Kiểm tra tên miền thử nghiệm có kết quả hợp lệ từ hệ thống DNS gốc.
4. Chạy chế độ `victim` của script trong mạng lab, tạo truy vấn từ VICTIM và quan sát lưu lượng.
5. Đối chiếu câu trả lời nhận được, địa chỉ truy cập web và nhật ký script để xác định kết quả.
6. Lưu ảnh/gói tin minh chứng; dừng mô phỏng và kiểm tra khả năng phân giải bình thường.

### 3.4. Task 3 – Mô phỏng đầu độc cache của resolver

1. Hoàn thiện đường truy vấn DNS-SERVER → AUTH-DNS và kiểm tra kết quả gốc.
2. Chuẩn bị trạng thái cache theo hướng dẫn bài học.
3. Chạy chế độ `resolver` của script trong môi trường lab và tạo truy vấn cần thử nghiệm.
4. Kiểm tra kết quả qua resolver từ nhiều client để đánh giá phạm vi ảnh hưởng.
5. Quan sát TTL và việc sử dụng lại câu trả lời trong cache.
6. Dừng mô phỏng, xóa cache thử nghiệm và xác minh dữ liệu DNS đã trở về bình thường.

### 3.5. Phân tích và hardening

* Hoàn thành 10 câu hỏi phân tích trong báo cáo: `/etc/hosts`, trường DNS/UDP, phạm vi tác động, TTL, promiscuous mode, cô lập mạng, vai trò DNS, DNSSEC, DNS mã hóa và hardening.
* Kiểm tra cơ chế bắt gói của VMware; tùy chọn `Promiscuous Mode = Allow VMs` trong đề thuộc VirtualBox.
* Khôi phục `/etc/hosts`, dừng script và xóa cache bị ảnh hưởng.
* Cập nhật BIND và hệ điều hành; giới hạn recursion và quyền truy vấn.
* Bật DNSSEC validation; ký zone tự quản lý và thiết lập trust anchor phù hợp khi triển khai.
* Chỉ cho phép dùng resolver được quản lý; xem xét cả DNS qua TCP, DoT và DoH.
* Tắt chế độ bắt gói mở rộng khi không cần; lưu và giám sát nhật ký DNS.

## 4\. Các lệnh kiểm tra đã sử dụng

```bash
# Địa chỉ IP và định tuyến
ip -br addr
ip route

# Truy vấn trực tiếp DNS và phân giải qua hệ điều hành
dig @10.9.0.10 www.lab9.test +short
getent hosts www.lab9.test

# Kiểm tra website
curl --connect-timeout 5 http://www.lab9.test

# Kiểm tra BIND trên DNS-SERVER
sudo named-checkconf
sudo named-checkzone lab9.test /etc/bind/db.lab9.test
systemctl is-active named

# Kiểm tra Nginx trên DMZ-WEB
sudo systemctl status nginx --no-pager
curl http://127.0.0.1

# Xem cách sử dụng script trên Kali
python3 \~/dns\_spoof\_lab9.py --help
```

## 

