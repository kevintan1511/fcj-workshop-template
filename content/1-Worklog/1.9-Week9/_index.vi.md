---
title: "Worklog Tuần 9"
date: 2026-09-14
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu Tuần 9:

* Triển khai cơ chế truyền tin bất đồng bộ sử dụng Amazon SNS và Amazon SQS
* Tích hợp dịch vụ xác thực và quản lý người dùng với Amazon Cognito
* Khám phá các dịch vụ trí tuệ nhân tạo chuyên biệt và mô hình nền tảng Bedrock
* Điều phối quy trình xử lý nghiệp vụ phức tạp bằng AWS Step Functions
* Xây dựng luồng xử lý hướng sự kiện (Event-driven) kết hợp S3, Lambda và DynamoDB

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------- |
| 2 | - Khởi tạo SNS Topic và các hàng đợi SQS<br>- Đăng ký hàng đợi nhận tin từ SNS theo mô hình Pub/Sub<br>- Kiểm thử truyền thông điệp và cơ chế bắt lỗi qua Dead-Letter Queue (DLQ) | 09/11/2026 | 09/11/2026 | <https://000054.awsfcaj.com/> |
| 3 | - Khởi tạo Cognito User Pool với chính sách đăng ký email và độ mạnh mật khẩu<br>- Tạo App Client và kiểm thử quy trình đăng ký, xác thực đăng nhập<br>- Kiểm tra định dạng ID Token và Access Token (JWT) qua ứng dụng mẫu | 10/11/2026 | 10/11/2026 | <https://000055.awsfcaj.com/> |
| 4 | - Thử nghiệm dịch vụ Amazon Rekognition nhận diện đối tượng và khuôn mặt trong ảnh<br>- Thử nghiệm Amazon Comprehend phân tích cảm xúc phản hồi người dùng<br>- Trải nghiệm các mô hình ngôn ngữ lớn trên Amazon Bedrock Prompt Playground | 11/11/2026 | 11/11/2026 | <https://000056.awsfcaj.com/> |
| 5 | - Thiết kế máy trạng thái trực quan (State Machine) trong AWS Step Functions<br>- Cấu hình gọi các hàm AWS Lambda theo trình tự nghiệp vụ<br>- Thiết lập quy tắc bắt lỗi, cơ chế thử lại (Retry) và luồng xử lý ngoại lệ | 12/11/2026 | 12/11/2026 | <https://000047.awsfcaj.com/> |
| 6 | - Cấu hình kích hoạt hàm Lambda tự động khi có sự kiện upload file lên S3<br>- Trích xuất thông tin và ghi kết quả xử lý vào cơ sở dữ liệu DynamoDB<br>- Theo dõi chuỗi bài giảng FCAJ trên YouTube (bài 211–235) | 13/11/2026 | 13/11/2026 | <https://000078.awsfcaj.com/><br><https://www.youtube.com/@AWSStudyGroup> |

### Kết quả đạt được Tuần 9:

* Xây dựng thành công hệ thống truyền tin bất đồng bộ Pub/Sub độ tin cậy cao kết hợp SNS và SQS
* Tích hợp hoàn chỉnh tính năng đăng ký, đăng nhập và xác thực bảo mật người dùng qua Cognito
* Đánh giá và làm quen trực tiếp với các dịch vụ AI tiền huấn luyện của AWS (Rekognition, Comprehend, Bedrock)
* Điều phối thành công quy trình xử lý dữ liệu phi máy chủ thông qua máy trạng thái Step Functions
* Xây dựng luồng kiến trúc hoàn chỉnh hướng sự kiện từ S3 sang Lambda và lưu kết quả tại DynamoDB

### Các dịch vụ AWS đã sử dụng:

* Amazon SNS
* Amazon SQS
* Amazon Cognito
* Amazon Bedrock and AI services
* AWS Step Functions
* AWS Lambda and DynamoDB

### Kỹ năng đạt được:

* Phân tách và giải mã liên kết hệ thống (Decoupling) bằng hàng đợi thông điệp
* Quản lý định danh và xác thực người dùng dựa trên chuẩn đám mây
* Ứng dụng các dịch vụ trí tuệ nhân tạo (AI/ML) sẵn có trên nền tảng AWS
* Thiết kế quy trình xử lý nghiệp vụ phi máy chủ hướng sự kiện (Event-Driven Serverless)
