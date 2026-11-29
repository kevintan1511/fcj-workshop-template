---
title: "Worklog Tuần 6"
date: 2026-09-14
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---

### Mục tiêu Tuần 6:

* Đánh giá mức độ an toàn bảo mật hạ tầng với AWS Security Hub và AWS WAF
* Quản lý vòng đời và chính sách khóa mã hóa tập trung với AWS KMS
* Đóng gói ứng dụng dạng container bằng Docker và lưu trữ trên Amazon ECR
* Triển khai và điều phối dịch vụ container trên Amazon ECS phía sau bộ cân bằng tải Application Load Balancer
* Xây dựng pipeline tích hợp và triển khai liên tục (CI/CD) cho container bằng AWS CodePipeline

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------- |
| 2 | - Kích hoạt AWS Security Hub và rà soát điểm số tuân thủ bảo mật tiêu chuẩn<br>- Khắc phục các cảnh báo bảo mật phổ biến<br>- Thiết lập Web ACL trong AWS WAF bảo vệ bộ cân bằng tải ALB | 19/10/2026 | 19/10/2026 | <https://000018.awsfcaj.com/><br><https://000026.awsfcaj.com/> |
| 3 | - Khởi tạo khóa mã hóa do khách hàng quản lý (CMK) trong AWS KMS<br>- Cấu hình Key Policies và cơ chế tự động xoay vòng khóa (automatic rotation)<br>- Mã hóa dữ liệu lưu trữ trên S3 Buckets và EBS Volumes bằng khóa KMS | 20/10/2026 | 20/10/2026 | <https://000033.awsfcaj.com/> |
| 4 | - Viết Dockerfile đóng gói ứng dụng web Node.js<br>- Build và chạy thử nghiệm container trên môi trường cục bộ<br>- Tạo kho lưu trữ Amazon ECR và đẩy Docker Image lên ECR | 21/10/2026 | 21/10/2026 | <https://000015.awsfcaj.com/> |
| 5 | - Khởi tạo ECS Cluster trên nền tảng EC2 Launch Type<br>- Định nghĩa Task Definition sử dụng Docker Image từ ECR<br>- Triển khai dịch vụ ECS Service hoạt động phía sau Application Load Balancer | 22/10/2026 | 22/10/2026 | <https://000016.awsfcaj.com/> |
| 6 | - Thiết lập đường ống CI/CD với AWS CodePipeline và AWS CodeBuild<br>- Tự động kích hoạt quy trình build và deploy container lên ECS khi đẩy code lên Git<br>- Theo dõi chuỗi bài giảng FCAJ trên YouTube (bài 136–160) | 23/10/2026 | 23/10/2026 | <https://000029.awsfcaj.com/><br><https://www.youtube.com/@AWSStudyGroup> |

### Kết quả đạt được Tuần 6:

* Kiểm tra và nâng cao tiêu chuẩn tuân thủ bảo mật bằng Security Hub cùng quy tắc phòng vệ WAF
* Làm chủ cơ chế quản lý khóa mã hóa và mã hóa dữ liệu tĩnh với AWS KMS
* Đóng gói ứng dụng chuẩn Docker và xuất bản thành công lên kho ảnh Amazon ECR
* Vận hành cụm ứng dụng container cân bằng tải độ sẵn sàng cao trên Amazon ECS
* Tự động hóa hoàn toàn luồng phát hành phần mềm bằng quy trình CI/CD CodePipeline

### Các dịch vụ AWS đã sử dụng:

* AWS Security Hub
* AWS WAF
* AWS KMS
* Amazon ECR
* Amazon ECS
* AWS CodePipeline & AWS CodeBuild

### Kỹ năng đạt được:

* Đánh giá rủi ro an ninh mạng và thiết lập tường lửa ứng dụng web (WAF)
* Quản lý khóa mật mã và giải pháp mã hóa dữ liệu tĩnh (Encryption at rest)
* Đóng gói phần mềm với Docker và quản lý kho lưu trữ container
* Điều phối container và tự động hóa quy trình phân phối phần mềm (CI/CD)
