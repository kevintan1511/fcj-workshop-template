---
title: "Worklog Tuần 5"
date: 2026-09-14
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---

### Mục tiêu Tuần 5:

* Kết nối quản trị máy chủ EC2 an toàn không cần mở cổng SSH qua AWS Systems Manager Session Manager
* Định nghĩa và tự động hóa hạ tầng dưới dạng mã (Infrastructure as Code) với AWS CloudFormation
* Tự động hóa tắt máy chủ ngoài giờ hành chính bằng Lambda và gửi thông báo qua Slack
* Thiết lập cơ chế đăng nhập một lần tập trung (Single Sign-On) với IAM Identity Center
* Thiết lập hàng rào kiểm soát quyền truy cập bằng IAM Permission Boundaries

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Tài liệu tham khảo |
| --- | --------- | ------------ | --------------- | ------------------- |
| 2 | - Gắn Instance Profile tích hợp quyền SSM cho máy chủ EC2<br>- Kết nối quản trị dòng lệnh từ trình duyệt qua Session Manager<br>- Chạy các lệnh điều khiển từ xa đồng loạt bằng tính năng Run Command | 12/10/2026 | 12/10/2026 | <https://000058.awsfcaj.com/> |
| 3 | - Nghiên cứu cấu trúc mẫu CloudFormation: Resources, Parameters, Mappings, Outputs<br>- Viết tệp mẫu YAML định nghĩa VPC, Subnets và máy chủ EC2<br>- Khởi tạo và cập nhật ngăn xếp (Stacks) qua Console và CLI | 13/10/2026 | 13/10/2026 | <https://000037.awsfcaj.com/> |
| 4 | - Lập trình hàm Python Lambda tự động dừng các máy chủ EC2 đang hoạt động<br>- Cấu hình kích hoạt theo lịch biểu bằng Amazon EventBridge<br>- Gửi thông báo kết quả thực thi tự động về kênh Slack qua Webhook | 14/10/2026 | 14/10/2026 | <https://000022.awsfcaj.com/> |
| 5 | - Thiết lập thư mục định danh trong AWS IAM Identity Center<br>- Tạo người dùng nội bộ và phân quyền truy cập theo tài khoản AWS<br>- Kiểm thử quy trình đăng nhập SSO vào AWS Console | 15/10/2026 | 15/10/2026 | <https://000012.awsfcaj.com/> |
| 6 | - Tạo và áp dụng chính sách giới hạn quyền Permission Boundaries cho các tài khoản thử nghiệm<br>- Xác minh người dùng được ủy quyền không thể vượt quá ngưỡng quyền cho phép<br>- Theo dõi chuỗi bài giảng FCAJ trên YouTube (bài 111–135) | 16/10/2026 | 16/10/2026 | <https://000030.awsfcaj.com/><br><https://www.youtube.com/@AWSStudyGroup> |

### Kết quả đạt được Tuần 5:

* Quản trị máy chủ ảo EC2 an toàn tuyệt đối không cần mở cổng SSH hay quản lý Key Pairs thông qua Session Manager
* Tự động hóa khởi tạo toàn bộ hạ tầng mạng và máy chủ bằng CloudFormation
* Xây dựng thành công quy trình tự động tắt máy tiết kiệm chi phí với Lambda và EventBridge
* Triển khai giải pháp đăng nhập một lần SSO tập trung thông qua IAM Identity Center
* Áp dụng thành công cơ chế hàng rào bảo mật Permission Boundaries ngăn ngừa leo thang đặc quyền

### Các dịch vụ AWS đã sử dụng:

* AWS Systems Manager
* AWS CloudFormation
* AWS Lambda
* Amazon EventBridge
* IAM Identity Center
* AWS IAM

### Kỹ năng đạt được:

* Quản trị máy chủ từ xa an toàn qua hạ tầng quản lý không cần mở cổng mạng công khai
* Quản lý hạ tầng dưới dạng mã (IaC) bằng ngôn ngữ khai báo YAML
* Tự động hóa tác vụ phi máy chủ (Serverless) theo lịch trình
* Quản trị danh tính tập trung và kiểm soát phân quyền với IAM SSO và Boundaries
