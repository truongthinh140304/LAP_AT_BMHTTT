# LAB7

* **Họ và tên sinh viên** — Nguyễn Trường Thịnh
* **Mã số sinh viên** — 1150080157
* **Tên bài Lab** — pfSense Web Protection (Bảo vệ truy cập web)

## Nội dung thực hiện

1. **Chuẩn bị môi trường lab.** Kiểm tra máy ảo, IP, gateway và DNS kế thừa từ Lab 6. Chuẩn bị bộ tài nguyên Lab 7 và snapshot `LAB7\_START` trước khi áp dụng quy tắc ép proxy.
2. **Dựng WEB-PROXY.** Cài Squid, E2Guardian và ClamAV trên Ubuntu Server. Cấu hình luồng E2Guardian (`10.6.0.30:8080`) → Squid (`127.0.0.1:3128`) và bật quét nội dung bằng ClamAV. pfSense đảm nhiệm vai trò firewall và gateway.
3. **Dựng website mô phỏng và DNS.** Cài Nginx trên `DMZ-WEB` (`172.16.6.10`), triển khai 13 website mô phỏng cùng các tệp kiểm thử, tạo zone `lab7.test` trên DC01 và thêm bản ghi A cho từng website.
4. **Cấu hình proxy trên máy khách.** Đặt proxy thủ công `10.6.0.30:8080` trên Client-A và Client-B, rồi thử truy cập `normal.lab7.test`.
5. **Ép lưu lượng web qua proxy bằng pfSense.** Tạo alias cho máy khách, proxy, cổng web và cổng thư điện tử. Thiết lập quy tắc LAN cho DNS, email và lưu lượng qua proxy. Kiểm tra pfSense chặn kết nối trực tiếp TCP `80/443` từ máy khách khi tắt proxy.
6. **Xây dựng chính sách Web Protection.**

   * Chặn cứng các trang mô phỏng Trung Quốc, Trung Đông, tìm việc và game bị cấm.
   * Hiển thị cảnh báo và cho mở tạm 5 phút với các trang mô phỏng về vũ khí, chính trị, tôn giáo và streaming.
   * Cho phép trang thông thường, giáo dục và trang tải xuống. Tệp tải xuống vẫn chịu chính sách quét và giới hạn kích thước.
   * Áp dụng khung giờ 60 phút cho nhóm giải trí và game.
   * Kiểm thử quét tệp tải xuống bằng mẫu EICAR. Kiểm thử giới hạn tải trên 100 MB bằng `100MB.bin` và `110MB.bin` nếu bản Squid hỗ trợ.
   * Tùy biến trang thông báo chặn của E2Guardian.
7. **Kiểm thử theo kịch bản và đối chiếu nhật ký.** Kiểm tra truy cập bình thường, chặn truy cập trực tiếp, chặn theo nhóm, cảnh báo, ngoại lệ, truy cập trong và ngoài khung giờ, quét tệp và giới hạn kích thước khi được hỗ trợ. Đối chiếu nhật ký pfSense, E2Guardian, Squid và ClamAV khi cần xử lý lỗi.
8. **HTTPS inspection (mở rộng).** Dùng CA riêng của lab để kiểm tra lưu lượng HTTPS thử nghiệm trên các máy ảo cô lập. So sánh kết quả trước và sau khi máy khách tin cậy CA.
9. **Tổng hợp báo cáo.** Lập ma trận kết quả, chèn ảnh minh chứng và nhật ký, giải thích kết quả từng kịch bản, trả lời câu hỏi phân tích và nộp bản sao cấu hình pfSense nếu giảng viên yêu cầu.

## 

