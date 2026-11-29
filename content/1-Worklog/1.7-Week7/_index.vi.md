---
title: "Worklog Tuần 7"
date: 2026-09-14
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu Tuần 7:

* Thiết lập hệ thống lưu trữ tệp Windows dùng chung được quản lý toàn diện với Amazon FSx
* Xây dựng kiến trúc hồ dữ liệu (Data Lake) trên S3 với chính sách phân tầng vòng đời Lifecycle
* Thiết kế cấu trúc bảng cơ sở dữ liệu NoSQL DynamoDB và tối ưu hóa truy vấn bằng chỉ mục
* Phân tích và dự báo bài toán tối ưu chi phí với AWS Savings Plans và Reserved Instances (RI)
* Tối ưu hóa kích thước tài nguyên tính toán EC2 dựa trên khuyến nghị từ AWS Compute Optimizer

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------- |
| 2 | - Khởi tạo hệ thống Amazon FSx for Windows File Server trong Private Subnet<br>- Gia nhập Active Directory và kết nối (mount) ổ đĩa chia sẻ trên máy chủ EC2<br>- Kiểm thử chia sẻ tệp và cơ chế sao lưu tự động | 26/10/2026 | 26/10/2026 | <https://000025.awsfcaj.com/> |
| 3 | - Thiết lập cấu trúc phân tầng hồ dữ liệu S3 gồm các vùng: Raw (dữ liệu thô), Processed (xử lý), Curated (tinh chỉnh)<br>- Thiết lập Lifecycle Rules tự động chuyển dữ liệu cũ sang S3 Glacier<br>- Kích hoạt Versioning và mã hóa mặc định | 27/10/2026 | 27/10/2026 | <https://000035.awsfcaj.com/> |
| 4 | - Thiết kế bảng DynamoDB với khóa phân vùng (Partition Key) và khóa sắp xếp (Sort Key)<br>- Thao tác thêm và truy vấn dữ liệu qua Console và AWS CLI<br>- Tạo Global Secondary Index (GSI) để phục vụ truy vấn linh hoạt | 28/10/2026 | 28/10/2026 | <https://000039.awsfcaj.com/> |
| 5 | - Rà soát các khuyến nghị mua gói Savings Plans trong AWS Cost Explorer<br>- So sánh chi phí On-Demand với Reserved Instances<br>- Đánh giá hiệu quả kinh tế giữa các cam kết 1 năm và 3 năm | 29/10/2026 | 29/10/2026 | <https://000029.awsfcaj.com/> |
| 6 | - Chạy đánh giá AWS Compute Optimizer trên các máy chủ EC2 đang hoạt động<br>- Thực hiện thay đổi loại máy chủ (Right-sizing) cho một máy chủ thử nghiệm để giảm chi phí<br>- Theo dõi chuỗi bài giảng FCAJ trên YouTube (bài 161–185) | 30/10/2026 | 30/10/2026 | <https://000032.awsfcaj.com/><br><https://www.youtube.com/@AWSStudyGroup> |

### Kết quả đạt được Tuần 7:

* Khởi tạo và tích hợp thành công hệ thống tệp dùng chung bảo mật trên đám mây với Amazon FSx
* Quy hoạch hoàn chỉnh cấu trúc phân tầng Data Lake trên S3 kết hợp cơ chế lưu trữ lưu trữ dài hạn tiết kiệm chi phí
* Thiết kế và truy vấn hiệu quả bảng cơ sở dữ liệu NoSQL DynamoDB sử dụng GSI
* Phân tích chi tiết phương án tiết kiệm ngân sách thông qua Savings Plans và Reserved Instances
* Tối ưu hóa cấu hình phần cứng máy chủ ảo dựa trên phân tích tải từ Compute Optimizer

### Các dịch vụ AWS đã sử dụng:

* Amazon FSx
* Amazon S3
* Amazon DynamoDB
* AWS Cost Explorer
* AWS Compute Optimizer

### Kỹ năng đạt được:

* Quản trị hệ thống tệp chia sẻ doanh nghiệp trên nền tảng AWS
* Chiến lược phân tầng dữ liệu và quản lý vòng đời hồ dữ liệu S3
* Mô hình hóa dữ liệu phi quan hệ (NoSQL Data Modeling)
* Phân tích chi phí chuyên sâu và tối ưu hóa kích thước tài nguyên đám mây
