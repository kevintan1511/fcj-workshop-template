---
title: "Worklog Tuần 4"
date: 2026-09-14
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

### Mục tiêu Tuần 4:

* Kết nối hạ tầng lưu trữ tại chỗ (On-premises) với Amazon S3 qua AWS Storage Gateway
* Tối ưu hóa phân phối nội dung với độ trễ thấp thông qua Amazon CloudFront
* Kết nối liên vùng mạng đám mây với VPC Peering và AWS Transit Gateway
* Quản lý tài nguyên và kiểm soát chi phí bằng hệ thống thẻ Tag và Resource Groups

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------- |
| 2 | - Triển khai AWS Storage Gateway ở chế độ File Gateway<br>- Gắn kết (Mount) thư mục chia sẻ nội bộ đồng bộ dữ liệu với Amazon S3<br>- Xác minh quy trình đồng bộ hóa tệp tự động lên S3 Bucket | 05/10/2026 | 05/10/2026 | <https://000024.awsfcaj.com/> |
| 3 | - Khởi tạo CloudFront Distribution phân phối cho S3 Static Website<br>- Cấu hình chứng chỉ bảo mật SSL/TLS qua AWS Certificate Manager (ACM)<br>- Đo lường tốc độ lưu cache và tối ưu thời gian phản hồi tại mạng biên (Edge Location) | 06/10/2026 | 06/10/2026 | <https://000094.awsfcaj.com/> |
| 4 | - Thiết lập kết nối VPC Peering giữa hai mạng VPC độc lập<br>- Cập nhật Route Tables và cấu hình Security Groups<br>- Kiểm thử truyền thông riêng tư, bảo mật giữa các máy chủ EC2 nội bộ | 07/10/2026 | 07/10/2026 | <https://000019.awsfcaj.com/> |
| 5 | - Cấu hình AWS Transit Gateway kết nối đa điểm các mạng VPC<br>- Thiết lập Route Tables và liên kết VPC Attachments<br>- So sánh chi tiết ưu nhược điểm giữa mô hình Transit Gateway và VPC Peering | 08/10/2026 | 08/10/2026 | <https://000020.awsfcaj.com/> |
| 6 | - Áp dụng thẻ phân loại (Tags) đồng bộ cho các tài nguyên EC2, S3 và RDS<br>- Nhóm các tài nguyên theo thẻ bằng AWS Resource Groups<br>- Kích hoạt thẻ phân bổ chi phí (Cost Allocation Tags)<br>- Theo dõi chuỗi bài giảng FCAJ trên YouTube (bài 81–110) | 09/10/2026 | 09/10/2026 | <https://000027.awsfcaj.com/><br><https://000028.awsfcaj.com/><br><https://www.youtube.com/@AWSStudyGroup> |

### Kết quả đạt được Tuần 4:

* Kết nối thành công hệ thống lưu trữ tại chỗ lên S3 qua AWS Storage Gateway
* Tăng tốc độ phân phối nội dung web tĩnh và bảo mật SSL với Amazon CloudFront
* Thiết lập luồng truyền thông mạng nội bộ an toàn giữa các VPC qua VPC Peering
* Tập trung hóa cấu trúc mạng phân tán bằng kiến trúc kết nối AWS Transit Gateway
* Chuẩn hóa quản lý và theo dõi chi phí tài nguyên theo nhóm thông qua Resource Groups và Tags

### Các dịch vụ AWS đã sử dụng:

* AWS Storage Gateway
* Amazon CloudFront
* AWS Certificate Manager (ACM)
* Amazon VPC Peering
* AWS Transit Gateway
* AWS Resource Groups

### Kỹ năng đạt được:

* Lưu trữ đám mây lai (Hybrid Cloud Storage) và đồng bộ dữ liệu tập tin
* Quản trị mạng phân phối nội dung CDN và cơ chế lưu đệm tại mạng biên (Edge Caching)
* Định tuyến liên mạng đa VPC và cấu hình kết nối Transit Gateway
* Chiến lược gắn thẻ quản trị tài nguyên và phân bổ chi phí dự án
