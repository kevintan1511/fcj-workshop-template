---
title: "Worklog Tuần 10"
date: 2026-09-14
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu Tuần 10:

* Thiết kế và lập trình hàm Lambda `process_image` tích hợp Amazon Rekognition (kiểm duyệt nội dung và nhận diện nhãn vật thể).
* Cấu hình luồng sự kiện S3 ObjectCreated kích hoạt Lambda bất đồng bộ và cơ chế bắt lỗi Dead-Letter Queue (SQS).
* Phối hợp cùng nhóm trưởng An tích hợp bảng DynamoDB lưu trữ metadata, nhãn và trạng thái kiểm duyệt (`APPROVED`, `REJECTED`).
* Viết phần hướng dẫn kỹ thuật mục 5-Workshop liên quan đến dịch vụ AI và Lambda.

### Các công việc triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------- |
| 2 | - Nghiên cứu tài liệu Amazon Rekognition SDK (boto3: `detect_moderation_labels` và `detect_labels`)<br>- Thử nghiệm gọi API kiểm duyệt và gắn nhãn bằng Python trong AWS CloudShell | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/rekognition/> |
| 3 | - Thiết kế cấu trúc dữ liệu lưu trong DynamoDB (`imageId`, `userId`, `s3Key`, `status`, `labels`, `moderationLabels`, `createdAt`)<br>- Lập trình hàm Lambda `process_image` với Python 3.12 (kiến trúc arm64/Graviton) | 17/11/2026 | 17/11/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rekognition.html> |
| 4 | - Cấu hình trigger S3 Event `s3:ObjectCreated:*` lọc theo tiền tố `uploads/`<br>- Cấu hình IAM Role cho Lambda tuân thủ Least Privilege (chỉ cấp quyền Rekognition, quyền ghi đúng bảng DynamoDB và quyền publish SNS) | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html> |
| 5 | - Thiết lập SQS Dead-Letter Queue (DLQ) cho Lambda bất đồng bộ khi gặp sự cố (retry 2 lần)<br>- Kiểm thử upload các ảnh đầu tiên qua AWS Console và verify kết quả phân loại trong DynamoDB | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html> |
| 6 | - Phối hợp tích hợp API Gateway và Cognito cùng nhóm<br>- Phát hiện và sửa lỗi logic: đảm bảo Lambda cập nhật trạng thái DynamoDB trước khi kích hoạt thông báo SNS | 20/11/2026 | 20/11/2026 | <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| 7 | - Biên soạn tài liệu kỹ thuật song ngữ cho mục 5-Workshop (các bước cấu hình Lambda, giải thích luồng kiến trúc Event-Driven)<br>- Đồng bộ mã nguồn hàm Lambda lên kho lưu trữ của nhóm | 21/11/2026 | 21/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |

### Kết quả đạt được Tuần 10:

* Hoàn thành mã nguồn hàm Lambda xử lý ảnh trung tâm `process_image` chạy ổn định trên AWS.
* Luồng xử lý AI tự động hoàn tất trong ~2-3 giây: ảnh bia hợp lệ được gắn nhãn (Alcohol, Beer...), ảnh súng vi phạm bị chặn và gửi email cảnh báo SNS đến quản trị viên.
* Xử lý triệt để lỗi logic gửi email cảnh báo trước khi ghi DB và tối ưu cấu hình Lambda (256 MB, timeout 30s).
* Hoàn thành bản thảo ban đầu các bước hướng dẫn kỹ thuật mục 5-Workshop.

### Các dịch vụ AWS đã sử dụng:

* Amazon Rekognition
* AWS Lambda
* Amazon S3
* Amazon DynamoDB
* Amazon SQS (Dead-Letter Queue)
* Amazon SNS
* AWS IAM

### Kỹ năng đạt được:

* Lập trình xử lý thị giác máy tính với Boto3 SDK
* Xây dựng kiến trúc phi máy chủ hướng sự kiện (Event-Driven Serverless)
* Quản trị lỗi và tính chịu lỗi trong xử lý bất đồng bộ bằng SQS DLQ
* Thiết lập chính sách bảo mật phân quyền đặc quyền tối thiểu (IAM Least Privilege)
