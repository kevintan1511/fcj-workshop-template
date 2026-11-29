---
title: "Worklog Tuần 11"
date: 2026-09-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Mục tiêu Tuần 11:

* Thiết kế bộ ảnh thử nghiệm và xây dựng kịch bản kiểm thử tự động hóa (hàng loạt và kịch bản lỗi).
* Đánh giá độ chính xác của Rekognition, phân tích hiện tượng nhận diện sai (False Positive).
* Kiểm thử bảo mật (Least Privilege) và kiểm tra cơ chế phục hồi qua Dead-Letter Queue (DLQ).
* Hỗ trợ hoàn thiện giao diện web (Dark mode) và cùng nhóm quay video demo quy trình kiểm duyệt.

### Các công việc triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------- |
| 2 | - Chuẩn bị bộ ảnh mẫu 12 ảnh thực tế (ảnh đồ uống, phương tiện, động vật, ảnh vi phạm nội dung bạo lực/vũ khí, ảnh đồ chơi)<br>- Ghi chú nhãn mong đợi (ground truth) để đánh giá độ chính xác của Rekognition | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/rekognition/latest/dg/moderation.html> |
| 3 | - Lập trình bash script `batch_test.sh` tự động upload hàng loạt ảnh qua S3 presigned URL<br>- Đo đạc thời gian xử lý trung bình từ lúc upload đến khi DynamoDB cập nhật trạng thái (~2-3s) | 24/11/2026 | 24/11/2026 | <https://aws.amazon.com/cli/> |
| 4 | - Phát hiện và phân tích ca nhận diện sai (False Positive): ảnh súng đồ chơi bằng gỗ bị Rekognition nhận là *Violence/Weapons* với độ tin cậy ~97%<br>- Đề xuất giải pháp khắc phục: điều chỉnh ngưỡng confidence theo danh mục hoặc bổ sung luồng quản trị viên duyệt lại | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/rekognition/latest/dg/labels-detect-labels-image.html> |
| 5 | - Viết script `error_test.sh` kiểm thử 5 ca lỗi biên (E1–E5): file sai định dạng, thiếu token xác thực, burst request<br>- Cố ý sửa sai biến môi trường `TABLE_NAME` của Lambda để kiểm chứng lỗi AccessDenied và message được bảo toàn trong DLQ sau 2 lần retry | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html> |
| 6 | - Hỗ trợ nhóm trưởng An kiểm thử giao diện web mới (giao diện Dark theme, bộ lọc tìm kiếm theo nhãn, thông báo trạng thái realtime)<br>- Chụp ảnh màn hình minh chứng các ca kiểm thử cho mục 5.5 | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html> |
| 7 | - Tham gia quay video demo 2 phút minh họa quy trình từ đăng ký, upload ảnh hợp lệ, chặn ảnh bạo lực và nhận email cảnh báo<br>- Hoàn thiện phần giải thích kỹ thuật và kiểm thử bảo mật trong mục 5.5 của tài liệu Workshop | 28/11/2026 | 28/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |

### Kết quả đạt được Tuần 11:

* Hệ thống vượt qua toàn bộ các bài kiểm thử chức năng, tải hàng loạt và kiểm thử các ca lỗi biên.
* Tài liệu hóa chi tiết nguyên nhân và phương án xử lý hiện tượng nhận diện sai (False Positive) với súng đồ chơi.
* Xác nhận cơ chế Least Privilege và Dead-Letter Queue hoạt động chuẩn xác: message lỗi được lưu an toàn trong SQS DLQ với mã lỗi `RetriesExhausted`.
* Hoàn thành video demo 2 phút và bộ ảnh chụp màn hình kiểm thử thực tế đưa lên website báo cáo.

### Các dịch vụ AWS đã sử dụng:

* Amazon Rekognition
* AWS Lambda
* Amazon DynamoDB
* Amazon SQS (Dead-Letter Queue)
* Amazon S3
* Amazon CloudWatch

### Kỹ năng đạt được:

* Kiểm thử phần mềm tự động hóa với Shell script
* Đánh giá độ tin cậy và phân tích biên của mô hình Computer Vision
* Kiểm chứng cơ chế bảo mật phân quyền đặc quyền tối thiểu (Least Privilege verification)
* Phân tích và xử lý lỗi hệ thống phân tán không đồng bộ
