---
title: "Worklog Tuần 8"
date: 2026-09-14
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu Tuần 8:

* Phân tích dữ liệu chi phí và mức độ sử dụng chi tiết (AWS Cost and Usage Reports - CUR) với AWS Glue và Amazon Athena
* Nghiên cứu chiến lược chuyển đổi kiến trúc ứng dụng từ Monolith sang Microservices
* Tự động hóa quy trình triển khai phần mềm an toàn bằng AWS CodeDeploy
* Xây dựng và vận hành các REST Microservices độc lập trên nền tảng Amazon ECS
* Tách biệt dữ liệu ứng dụng thành các cơ sở dữ liệu chuyên biệt theo từng dịch vụ

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------- |
| 2 | - Thiết lập xuất báo cáo chi phí chi tiết CUR (Cost and Usage Reports) lưu vào S3<br>- Cấu hình AWS Glue Crawler tự động quét cấu trúc bảng<br>- Thực hiện truy vấn chi phí hàng ngày bằng câu lệnh SQL tiêu chuẩn trong Amazon Athena | 02/11/2026 | 02/11/2026 | <https://000040.awsfcaj.com/> |
| 3 | - Nghiên cứu các chiến lược bóc tách khối kiến trúc nguyên khối Monolith thành Microservices<br>- Nhận diện các module độc lập như xác thực người dùng (Auth) và đơn hàng (Orders)<br>- Xây dựng lộ trình phân tách dịch vụ | 03/11/2026 | 03/11/2026 | <https://000050.awsfcaj.com/> |
| 4 | - Tìm hiểu các chiến lược phát hành tự động hóa<br>- Thiết lập CodeDeploy Deployment Group trên máy chủ EC2<br>- Kiểm thử cơ chế triển khai Blue/Green với khả năng chuyển hướng lưu lượng truy cập mượt mà | 04/11/2026 | 04/11/2026 | <https://000051.awsfcaj.com/> |
| 5 | - Xây dựng REST Microservice độc lập bằng Node.js hoặc Python<br>- Đóng gói ứng dụng vào container Docker và triển khai lên ECS<br>- Kiểm thử các API Endpoints qua định tuyến đường dẫn trên Application Load Balancer | 05/11/2026 | 05/11/2026 | <https://000052.awsfcaj.com/> |
| 6 | - Phân chia cơ sở dữ liệu mẫu thành các cơ sở dữ liệu độc lập cho từng microservice<br>- Kiểm thử luồng trao đổi dữ liệu bất đồng bộ giữa các dịch vụ<br>- Theo dõi chuỗi bài giảng FCAJ trên YouTube (bài 186–210) | 06/11/2026 | 06/11/2026 | <https://000053.awsfcaj.com/><br><https://www.youtube.com/@AWSStudyGroup> |

### Kết quả đạt được Tuần 8:

* Làm chủ kỹ năng phân tích và khai thác dữ liệu chi phí AWS chuyên sâu bằng truy vấn SQL trên Athena
* Xây dựng phương pháp luận và lộ trình rõ ràng để chuyển đổi hệ thống Monolith sang Microservices
* Kiểm thử thành công cơ chế triển khai phần mềm Blue/Green hạn chế downtime với CodeDeploy
* Vận hành thành công vi dịch vụ REST API độc lập trong container trên Amazon ECS
* Tách biệt thành công cơ sở dữ liệu theo mô hình Database-per-service đảm bảo tính độc lập dữ liệu

### Các dịch vụ AWS đã sử dụng:

* AWS Cost and Usage Reports (CUR)
* AWS Glue
* Amazon Athena
* AWS CodeDeploy
* Amazon ECS

### Kỹ năng đạt được:

* Phân tích dữ liệu lớn và báo cáo tài chính đám mây bằng SQL trên Athena và Glue
* Tư duy thiết kế kiến trúc hệ thống vi dịch vụ (Microservices Architecture)
* Vận hành các chiến lược phát hành phần mềm hiện đại và cơ chế rollback tự động
* Phát triển và đóng gói dịch vụ độc lập trong môi trường container
