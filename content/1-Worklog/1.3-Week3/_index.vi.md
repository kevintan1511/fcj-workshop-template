---
title: "Worklog Tuần 3"
date: 2026-09-14
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu Tuần 3:

* Tự động hóa các tác vụ quản trị AWS bằng AWS CLI trên máy chủ EC2
* Xây dựng Dashboard giám sát và cấu hình cảnh báo số liệu trên Amazon CloudWatch
* Thiết lập định tuyến DNS và phân giải tên miền nội bộ qua Route 53 Private Hosted Zones
* Tìm hiểu giải pháp di chuyển máy chủ và cơ sở dữ liệu với VM Import/Export và AWS DMS
* Tự động hóa quy trình sao lưu và phục hồi dữ liệu với AWS Backup

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------- |
| 2 | - Cài đặt và cấu hình AWS CLI trên máy chủ EC2 (Windows/Ubuntu)<br>- Quản lý tài nguyên lưu trữ S3 và máy chủ EC2 qua giao diện dòng lệnh<br>- Viết shell script cơ bản tự động hóa truy vấn thông tin tài nguyên | 28/09/2026 | 28/09/2026 | <https://000011.awsfcaj.com/> |
| 3 | - Cài đặt và cấu hình CloudWatch Agent trên máy chủ EC2<br>- Thu thập số liệu giám sát phần cứng: CPU, Memory và Disk Utilization<br>- Tạo Dashboard trực quan hóa và thiết lập cảnh báo CloudWatch Alarm gửi qua SNS | 29/09/2026 | 29/09/2026 | <https://000008.awsfcaj.com/> |
| 4 | - Khởi tạo Public và Private Hosted Zones trong Amazon Route 53<br>- Cấu hình các bản ghi DNS (A, CNAME, ALIAS) và kiểm tra định tuyến<br>- Thiết lập cơ chế phân giải DNS lai (Hybrid DNS resolution) | 30/09/2026 | 30/09/2026 | <https://000010.awsfcaj.com/> |
| 5 | - Xuất file ảnh đĩa máy ảo và thực hiện nhập vào AWS qua VM Import/Export<br>- Khởi chạy máy chủ EC2 từ AMI vừa nhập thành công<br>- Khám phá nguyên lý và quy trình di chuyển cơ sở dữ liệu với AWS DMS | 01/10/2026 | 01/10/2026 | <https://000014.awsfcaj.com/> |
| 6 | - Tạo kho sao lưu (Backup Vault) và định nghĩa các quy tắc vòng đời (Lifecycle rules)<br>- Thiết lập kế hoạch sao lưu định kỳ hàng ngày cho máy chủ EC2 và cơ sở dữ liệu RDS<br>- Thực hiện kiểm thử phục hồi máy chủ từ bản sao lưu snapshot<br>- Theo dõi chuỗi bài giảng FCAJ trên YouTube (bài 56–80) | 02/10/2026 | 02/10/2026 | <https://000013.awsfcaj.com/><br><https://www.youtube.com/@AWSStudyGroup> |

### Kết quả đạt được Tuần 3:

* Làm chủ các thao tác quản trị và truy vấn tài nguyên AWS qua giao diện dòng lệnh CLI trên EC2
* Xây dựng hoàn chỉnh Dashboard giám sát và hệ thống cảnh báo số liệu tự động trên CloudWatch
* Cấu hình thành công phân giải DNS công khai và nội bộ bảo mật với Route 53
* Kiểm thử quy trình di chuyển máy ảo lên đám mây và nắm vững nguyên lý hoạt động của AWS DMS
* Thiết lập thành công kế hoạch sao lưu tự động và kiểm thử phục hồi dữ liệu an toàn với AWS Backup

### Các dịch vụ AWS đã sử dụng:

* AWS CLI
* Amazon CloudWatch
* Amazon Route 53
* AWS VM Import/Export
* AWS DMS
* AWS Backup

### Kỹ năng đạt được:

* Quản trị hạ tầng qua dòng lệnh và lập trình tự động hóa bằng Scripting
* Giám sát hạ tầng đám mây và cấu hình cảnh báo tự động
* Quản trị dịch vụ phân giải tên miền DNS và vùng tên miền nội bộ Private Zone
* Nắm vững khái niệm di chuyển hạ tầng (Migration) và tự động hóa sao lưu dự phòng
