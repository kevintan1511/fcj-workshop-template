---
title: "Blog 3"
date: 2026-11-06
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Tối ưu hóa kiến trúc Serverless hướng sự kiện: Lambda, SQS và EventBridge hỗ trợ Payload tới 1 MB
**Tác giả:** Nguyễn Ngọc Tân – https://builder.aws.com/community/@kevintan1511  
**Đăng trên:** AWS Study Group VN (Facebook) – 06/11/2026 – https://www.facebook.com/groups/awsstudygroupfcj/posts/2328196167945342/  
![Kiến trúc xử lý payload 1 MB trong quy trình Serverless hướng sự kiện](../../images/3-Blog/blog3.jpg)  
*Hình: Kiến trúc xử lý luồng sự kiện dung lượng lớn với Amazon EventBridge, Amazon SQS và AWS Lambda, kết hợp mẫu thiết kế Claim-Check cho dữ liệu vượt quá 1 MB.*

### Giới thiệu
Trong kiến trúc phần mềm đám mây hiện đại, **kiến trúc hướng sự kiện (Event-Driven Architecture - EDA)** đóng vai trò là nền tảng cốt lõi để xây dựng các hệ thống phân tán phân tách độc lập (decoupled), có khả năng chịu lỗi cao và mở rộng linh hoạt. Bằng cách cho phép các dịch vụ giao tiếp bất đồng bộ qua sự kiện và hàng đợi thông điệp, các kỹ sư có thể phát triển các vi dịch vụ vận hành độc lập mà không lo sợ sự cố dây chuyền.

Trong nhiều năm qua, giới hạn dung lượng tải trọng (payload) tối đa cho các dịch vụ truyền tin serverless cốt lõi của AWS được giữ ở mức **256 KB**. Mặc dù mức dung lượng này đủ cho các thông báo đơn giản, các luồng xử lý AI tạo sinh (GenAI), dữ liệu đo từ xa IoT phức tạp, metadata thị giác máy tính (như tọa độ bounding box, vector khuôn mặt) và chuỗi prompt-completion của LLM thường xuyên vượt quá ngưỡng này. Để vượt qua rào cản 256 KB, kỹ sư bắt buộc phải áp dụng mẫu thiết kế **Claim-Check pattern**—lưu dữ liệu trung gian vào Amazon S3 và chỉ gửi kèm đường dẫn tham chiếu.

Gần đây, AWS đã chính thức nâng giới hạn payload gốc lên **1 MB** cho:
- **AWS Lambda**: các lệnh gọi **bất đồng bộ (asynchronous invocations)**
- **Amazon SQS**: tất cả hàng đợi thông điệp (cả Standard và FIFO Queue)
- **Amazon EventBridge**: toàn bộ các event bus tùy chỉnh, đối tác và mặc định

Cải tiến này đơn giản hóa căn bản các luồng dữ liệu serverless bằng cách giảm bớt các thành phần trung gian, cắt giảm chi phí gọi API và giảm đáng kể độ trễ xử lý toàn trình.

### Điểm nghẽn kế thừa 256 KB so với Nâng cấp 1 MB
Trước khi có bản nâng cấp này, việc vượt ngưỡng 256 KB gây ra nhiều bất tiện trong thiết kế hệ thống:
- **Chia cắt dữ liệu nhân tạo (Fragmentation):** Các gói tin lớn phải chia nhỏ thành nhiều phần, đòi hỏi logic ghép nối phức tạp ở phía người nhận (consumer).
- **Lạm dụng lưu trữ S3 sớm:** Những gói dữ liệu kích thước vừa phải (khoảng 300 KB – 600 KB như cây metadata AI) vẫn buộc phải thực hiện các lệnh S3 `PutObject` và `GetObject`, làm tăng thêm 50–150 ms độ trễ mạng và phát sinh chi phí request S3.
- **Tăng chi phí vận hành:** Việc quản lý chính sách vòng đời (Lifecycle), phân quyền bucket và dọn dẹp các tệp tạm thời tạo thêm gánh nặng quản trị.

Lợi ích vượt trội của hỗ trợ 1 MB nguyên bản:
1. **Triển khai tự động (Zero-Config):** Áp dụng ngay lập tức cho cả tài nguyên đang hoạt động lẫn khởi tạo mới trên Lambda, SQS và EventBridge mà không cần migrate hay bật cờ cấu hình phức tạp.
2. **Tối ưu độ trễ:** Loại bỏ bước trung gian ghi/đọc S3 cho các gói tin từ 256 KB đến 1 MB, đẩy nhanh tốc độ phản hồi sự kiện trong thời gian thực.
3. **Tiết kiệm chi phí:** Giảm số lượng transaction API lên S3 và giảm chi phí duy trì trạng thái luồng điều phối.

### Kiến trúc tổng thể: Truyền trực tiếp 1 MB so với Claim-Check Pattern
Khi thiết kế hệ thống thực tế trên môi trường production, việc xác định rõ khi nào nên dùng trực tiếp payload 1 MB và khi nào cần giữ lại Claim-Check pattern là yếu tố sống còn:

- **Sử dụng trực tiếp Payload 1 MB khi:**
  - Dung lượng gói tin nằm trong khoảng 256 KB đến 1 MB (ví dụ: kết quả phân tích nhận diện ảnh Rekognition, dữ liệu telemetry cảm biến hàng loạt, nhật ký kiểm toán hệ thống).
  - Yêu cầu xử lý tức thời với độ trễ thấp nhất.
  - Vòng đời dữ liệu mang tính ngắn hạn (ephemeral) gắn liền với sự kiện.
- **Sử dụng Claim-Check Pattern (S3 + Pointer) khi:**
  - Dung lượng dữ liệu vượt quá 1 MB (như ảnh gốc độ phân giải cao, tệp âm thanh, hoặc tệp trọng số mô hình ML).
  - Dữ liệu cần được lưu trữ lâu dài để kiểm toán hoặc nhiều consumer khác nhau cùng truy cập lại nhiều lần qua thời gian.

### Ví dụ triển khai: Xử lý Payload 1 MB với Lambda & SQS
Đoạn mã Python dưới đây minh họa việc gửi và xử lý bất đồng bộ gói tin phân tích AI giàu metadata (~800 KB) bằng Boto3 trực tiếp qua SQS và Lambda mà không cần lưu tạm vào S3:

```python
import json
import boto3
import os
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

sqs_client = boto3.client('sqs')
QUEUE_URL = os.environ.get('SQS_QUEUE_URL', 'https://sqs.us-east-1.amazonaws.com/123456789012/imageguard-queue')

def send_large_event(payload_data: dict):
    """
    Gửi trực tiếp payload sự kiện lên tới 1 MB vào hàng đợi Amazon SQS.
    """
    message_body = json.dumps(payload_data)
    payload_size_kb = len(message_body.encode('utf-8')) / 1024
    
    logger.info(f"Đang gửi sự kiện vào SQS. Dung lượng: {payload_size_kb:.2f} KB")
    
    response = sqs_client.send_message(
        QueueUrl=QUEUE_URL,
        MessageBody=message_body,
        MessageAttributes={
            'PayloadType': {'DataType': 'String', 'StringValue': 'LargeMetadataPayload'},
            'Version': {'DataType': 'String', 'StringValue': '2.0'}
        }
    )
    return response['MessageId']

def lambda_handler(event, context):
    """
    Hàm Lambda bất đồng bộ tiếp nhận và xử lý lô thông điệp lên tới 1 MB.
    """
    processed_count = 0
    for record in event.get('Records', []):
        try:
            # Giải mã gói tin JSON dung lượng lớn
            body = json.loads(record['body'])
            image_id = body.get('imageId')
            moderation_labels = body.get('moderationLabels', [])
            
            # Ghi log tóm lược thay vì in toàn bộ 1 MB payload để tránh tăng chi phí CloudWatch
            logger.info(f"Đã xử lý imageId: {image_id} với {len(moderation_labels)} nhãn kiểm duyệt")
            processed_count += 1
            
        except Exception as e:
            logger.error(f"Lỗi khi xử lý message {record.get('messageId')}: {str(e)}")
            raise e  # Đẩy sự kiện vào SQS DLQ sau số lần retry quy định
            
    return {
        'statusCode': 200,
        'body': json.dumps({'processed': processed_count})
    }
```

### Các lưu ý quan trọng khi triển khai Production
Để vận hành an toàn và tối ưu chi phí với payload 1 MB, các kỹ sư cần đặc biệt chú trọng các yếu tố sau:

1. **Cấu hình bộ nhớ và độ trễ Deserialization:**
   - Việc parse gói tin JSON 1 MB trong Python (`json.loads`) tiêu tốn đáng kể bộ nhớ heap và chu kỳ CPU. Hàm Lambda nên được cấp tối thiểu **256 MB hoặc 512 MB RAM** để đảm bảo thời gian xử lý nhanh chóng và tránh nghẽn CPU.
2. **Kiểm soát chi phí CloudWatch Logs:**
   - Tuyệt đối tránh ghi toàn bộ payload 1 MB vào log (`logger.info(json.dumps(event))`). Ở lưu lượng hàng triệu request, việc ghi log 1 MB sẽ khiến chi phí CloudWatch Logs ($0.50/GB nạp dữ liệu) tăng vọt. Hãy chỉ log các trường khóa nghiệp vụ (ID, timestamp, status).
3. **Mức độ tương thích của các Consumer:**
   - Trong mô hình phân tán Fan-out (EventBridge định tuyến tới nhiều SQS queues hoặc SNS topics), cần đảm bảo **tất cả consumer phía sau** đều có khả năng tiếp nhận payload 1 MB mà không bị tràn bộ nhớ đệm.
4. **Cơ chế chịu lỗi với Dead-Letter Queue (DLQ):**
   - Luôn thiết lập SQS DLQ với thời gian lưu trữ dài (ví dụ 14 ngày) để bảo toàn các thông điệp gặp sự cố sau khi đã thử lại tối đa (`maxReceiveCount = 2` hoặc `3`).

### Liên hệ thực tế dự án ImageGuard
- **Áp dụng trong hệ thống ImageGuard:** Trong dự án thực tập **ImageGuard**, hàm Lambda `process_image` gọi Amazon Rekognition (`detect_moderation_labels` và `detect_labels`). Mặc dù ảnh gốc nhị phân được upload trực tiếp lên S3 qua Presigned URL, toàn bộ cây metadata phân tích (tọa độ bounding box, nhãn cha con, điểm tin cậy và log kiểm duyệt) có thể lên tới hàng trăm KB. Khả năng hỗ trợ 1 MB payload cho phép ImageGuard truyền trực tiếp cây kết quả kiểm duyệt giữa các bước event-driven mà không cần lưu tạm vào S3.
- **Tương thích ngược:** Các ứng dụng cũ đang giới hạn kiểm tra cứng 256 KB hoặc cấu hình SQS `MaximumMessageSize = 262144` cần được điều chỉnh thành `1048576` để tận dụng trọn vẹn sức mạnh mới.

### Bài học rút ra (My Takeaway)
Việc mở rộng payload lên 1 MB trong Lambda, SQS và EventBridge giúp hiện đại hóa kiến trúc serverless, giải quyết triệt để bài toán truyền tải dữ liệu kích thước trung bình cho các ứng dụng GenAI và xử lý dữ liệu phức tạp. Điều này giúp giảm độ phức tạp thiết kế cho 90% trường hợp thực tế, trong khi vẫn duy trì Claim-Check pattern cho các đối tượng nhị phân thực sự khổng lồ.

**Nguồn:** *More room to build: serverless services now support payloads up to 1 MB* – Anton Aleksandrov, Debasis Rath, AWS Compute Blog (29/01/2026)  
<https://aws.amazon.com/blogs/compute/more-room-to-build-serverless-services-now-support-payloads-up-to-1-mb/>
