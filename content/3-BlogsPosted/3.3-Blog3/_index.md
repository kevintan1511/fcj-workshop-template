---
title: "Blog 3"
date: 2026-11-06
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Scaling Event-Driven Serverless Architectures: Lambda, SQS, and EventBridge with 1 MB Payloads
**Author:** Nguyễn Ngọc Tân – https://builder.aws.com/community/@kevintan1511
**Posted on:** AWS Study Group VN (Facebook) – 06/11/2026 – https://www.facebook.com/groups/awsstudygroupfcj/posts/2328196167945342/
![Architecture of 1 MB payload processing in serverless event-driven workflows](../../images/3-Blog/blog3.jpg)
*Figure: Architecture of large payload event-driven processing with Amazon EventBridge, Amazon SQS, and AWS Lambda, incorporating the Claim-Check pattern for payloads exceeding 1 MB.*

### Introduction
In modern cloud-native systems, **event-driven architecture (EDA)** serves as the backbone for decoupled, resilient, and highly scalable distributed systems. By allowing services to communicate asynchronously via events and messages, developers can build decoupled microservices where components scale independently without cascading failures.

For years, the standard maximum payload limit across core AWS event-driven messaging services was fixed at **256 KB**. While sufficient for lightweight notifications, modern generative AI pipelines, enriched IoT telemetry, computer vision metadata (such as bounding boxes and facial analysis vectors), and LLM prompt-completion chains frequently exceed this ceiling. To bypass the 256 KB constraint, developers had to implement the **Claim-Check pattern**—writing intermediate payloads to Amazon S3 and passing object references.

AWS has expanded native payload support up to **1 MB** across:
- **AWS Lambda**: **asynchronous** invocations
- **Amazon SQS**: all message queues (both Standard and FIFO)
- **Amazon EventBridge**: all custom, partner, and default event buses

This upgrade fundamentally simplifies serverless data pipelines by reducing architectural moving parts, cutting API overhead, and lowering end-to-end processing latency.

### The 256 KB Legacy Bottleneck vs. The 1 MB Expansion
Before this capability, crossing the 256 KB boundary introduced friction into serverless designs:
- **Artificial Fragmentation:** Complex messages had to be sliced into multiple smaller chunks, requiring custom reassembly logic at the consumer end.
- **Premature S3 Ingestion:** Small bursts of rich data (e.g., 300 KB–600 KB AI metadata trees) had to perform S3 `PutObject` and `GetObject` calls, adding 50–150 ms of network roundtrip latency and generating additional S3 request costs.
- **Architectural Complexity:** Managing lifecycle policies, bucket permissions, and temporary object cleanup introduced operational overhead.

With native 1 MB payload support:
1. **Zero-Configuration Rollout:** Applied automatically to existing and newly provisioned Lambda functions, SQS queues, and EventBridge buses without requiring infrastructure redeployment or code flags.
2. **Reduced Latency:** Eliminates the intermediate S3 read/write hops for events between 256 KB and 1 MB, providing faster end-to-end event propagation.
3. **Optimized Cost:** Fewer S3 API transactions and reduced orchestrator state management overhead.

### High-Level Architecture: Direct 1 MB Ingestion vs. Claim-Check Pattern
When designing production workflows, knowing when to leverage native 1 MB payloads versus when to retain the Claim-Check pattern is critical:

- **Use Direct 1 MB Payload when:**
  - Payload size is between 256 KB and 1 MB (e.g., structured Rekognition analysis payloads, batch sensor readings, full audit trail logs).
  - Low processing latency is paramount.
  - Data lifecycle is strictly ephemeral and tied to the event lifetime.
- **Use the Claim-Check Pattern (S3 + Event Pointer) when:**
  - Payloads exceed 1 MB (such as high-resolution raw images, audio clips, or serialized model weights).
  - The payload must be archived, audited, or accessed repeatedly by multiple heterogeneous consumers over extended periods.

### Implementation Example: Processing 1 MB Payloads in Lambda & SQS
The following Python implementation demonstrates sending and asynchronously processing an enriched 800 KB AI analysis payload using Boto3 without intermediate S3 storage:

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
    Publishes an event payload up to 1 MB directly to Amazon SQS.
    """
    message_body = json.dumps(payload_data)
    payload_size_kb = len(message_body.encode('utf-8')) / 1024
    
    logger.info(f"Dispatching event to SQS. Size: {payload_size_kb:.2f} KB")
    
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
    Asynchronous Lambda consumer ingesting batches of up to 1 MB messages.
    """
    processed_count = 0
    for record in event.get('Records', []):
        try:
            # Parse the large JSON body
            body = json.loads(record['body'])
            image_id = body.get('imageId')
            moderation_labels = body.get('moderationLabels', [])
            
            # Efficiently log summary metadata instead of full 1 MB payload to avoid high CloudWatch costs
            logger.info(f"Processed imageId: {image_id} with {len(moderation_labels)} moderation flags")
            processed_count += 1
            
        except Exception as e:
            logger.error(f"Error processing record {record.get('messageId')}: {str(e)}")
            raise e  # Triggers DLQ after configured retries
            
    return {
        'statusCode': 200,
        'body': json.dumps({'processed': processed_count})
    }
```

### Key Production Considerations
When scaling serverless systems with 1 MB payloads, engineers must account for several critical operational factors:

1. **Memory Sizing & Deserialization Overhead:**
   - Deserializing a 1 MB JSON payload in Python (`json.loads`) consumes significant ephemeral memory and CPU cycles. Lambda functions processing 1 MB events should be allocated at least **256 MB or 512 MB** of memory to prevent CPU throttling and cold-start degradation.
2. **CloudWatch Logging Cost Control:**
   - Avoid executing `logger.info(json.dumps(event))` on 1 MB events. Logging 1 MB payloads at high invocation volumes rapidly inflates CloudWatch Logs ingestion costs ($0.50/GB). Adopt structured logging that records only operational headers, message IDs, and status codes.
3. **Consumer Fleet Readiness:**
   - In fan-out architectures (e.g., EventBridge routing to multiple SQS queues or SNS topics), ensure that **all downstream consumers** (including legacy microservices or ECS containers) are configured to receive payloads up to 1 MB without buffer overflows.
4. **Dead-Letter Queue (DLQ) Retention:**
   - Always attach an SQS Dead-Letter Queue with adequate message retention (e.g., 14 days) to capture unprocessable messages after maximum retry exhaustion (`maxReceiveCount = 2` or `3`).

### Notes from the Article & Impact on Project ImageGuard
- **ImageGuard Workshop Alignment:** In our **ImageGuard** project, our Lambda function (`process_image`) evaluates images via Amazon Rekognition (`detect_moderation_labels` and `detect_labels`). While raw binary image files are uploaded directly to S3 via presigned URLs, the resulting AI analysis metadata (bounding boxes, hierarchical label trees, confidence scores, and content flags) easily reaches hundreds of kilobytes. With native 1 MB payload support, ImageGuard can pass complete moderation trees directly between event-driven steps without auxiliary S3 calls.
- **Backward Compatibility:** Existing custom code that enforces legacy 256 KB checks or sets SQS `MaximumMessageSize = 262144` should be revised to `1048576` to take full advantage of the higher limit.

### My Takeaway
The expansion to 1 MB payloads in Lambda, SQS, and EventBridge modernizes serverless architecture for data-intensive and generative AI workloads. It eliminates unnecessary architectural workarounds for the vast majority of event payloads while preserving the Claim-Check pattern for genuinely massive binary objects.

**Source:** *More room to build: serverless services now support payloads up to 1 MB* – Anton Aleksandrov, Debasis Rath, AWS Compute Blog (29/01/2026)  
<https://aws.amazon.com/blogs/compute/more-room-to-build-serverless-services-now-support-payloads-up-to-1-mb/>
