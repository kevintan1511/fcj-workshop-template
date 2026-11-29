---
title: "Week 10 Worklog"
date: 2026-09-14
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Week 10 Objectives:

* Design and implement the `process_image` Lambda function integrated with Amazon Rekognition (content moderation and object labeling).
* Configure the S3 ObjectCreated event trigger for asynchronous Lambda execution and set up a Dead-Letter Queue (SQS).
* Collaborate with Team Lead An to integrate DynamoDB for storing metadata, labels, and moderation states (`APPROVED`, `REJECTED`).
* Draft technical documentation for section 5-Workshop focusing on AI services and Lambda pipelines.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| Mon | - Researched Amazon Rekognition SDK (boto3: `detect_moderation_labels` and `detect_labels`)<br>- Tested moderation and labeling API calls using Python in AWS CloudShell | 16/11/2026 | 16/11/2026 | <https://docs.aws.amazon.com/rekognition/> |
| Tue | - Designed DynamoDB schema (`imageId`, `userId`, `s3Key`, `status`, `labels`, `moderationLabels`, `createdAt`)<br>- Programmed the `process_image` Lambda function using Python 3.12 (arm64/Graviton architecture) | 17/11/2026 | 17/11/2026 | <https://boto3.amazonaws.com/v1/documentation/api/latest/reference/services/rekognition.html> |
| Wed | - Configured S3 Event notification `s3:ObjectCreated:*` filtered by the `uploads/` prefix<br>- Configured IAM Role following least privilege (restricted to Rekognition, specific DynamoDB table updates, and SNS publish) | 18/11/2026 | 18/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/with-s3.html> |
| Thu | - Configured SQS Dead-Letter Queue (DLQ) for asynchronous Lambda invocations with 2 retries<br>- Performed initial image upload tests via AWS Console and verified classification results in DynamoDB | 19/11/2026 | 19/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html> |
| Fri | - Collaborated on API Gateway and Cognito integration with teammates<br>- Identified and fixed a critical logic bug: ensured DynamoDB status updates commit before triggering SNS alerts | 20/11/2026 | 20/11/2026 | <https://docs.aws.amazon.com/sns/latest/dg/welcome.html> |
| Sat | - Authored bilingual technical guides for section 5-Workshop (Lambda setup steps, Event-Driven architecture rationale)<br>- Committed and synced Lambda source code to the team repository | 21/11/2026 | 21/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |

### Week 10 Achievements:

* Successfully built and deployed the core `process_image` Lambda processing pipeline on AWS.
* Automated AI moderation pipeline executes within ~2-3 seconds: valid beer image is labeled (Alcohol, Beer...), while weapon image is blocked with an SNS alert sent to admin.
* Fixed the race condition bug where alerts fired before DB commits and optimized Lambda specs (256 MB, 30s timeout).
* Completed initial bilingual drafts for technical lab steps in section 5-Workshop.

### AWS Services Used:

* Amazon Rekognition
* AWS Lambda
* Amazon S3
* Amazon DynamoDB
* Amazon SQS (Dead-Letter Queue)
* Amazon SNS
* AWS IAM

### Skills Acquired:

* Computer vision pipeline engineering with Boto3 SDK
* Event-driven serverless architecture design
* Asynchronous fault tolerance and error handling with SQS DLQ
* Least-privilege IAM security policy configuration
