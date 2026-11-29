---
title: "Week 11 Worklog"
date: 2026-09-14
weight: 11
chapter: false
pre: " <b> 1.11. </b> "
---

### Week 11 Objectives:

* Design a comprehensive test image suite and develop automated test scripts (batch testing and error cases).
* Evaluate Amazon Rekognition accuracy and analyze False Positive edge cases.
* Validate security policies (Least Privilege) and verify Dead-Letter Queue (DLQ) retry mechanisms.
* Support frontend web refinements (Dark mode) and assist in recording the 2-minute demo video.

### Tasks carried out this week:

| Day | Task | Start Date | Completion Date | Reference Material |
| --- | ---- | ---------- | --------------- | ------------------ |
| Mon | - Curated a test dataset of 12 representative images (beverages, vehicles, animals, violence/weapon violations, toys)<br>- Documented ground truth labels to evaluate Rekognition detection accuracy | 23/11/2026 | 23/11/2026 | <https://docs.aws.amazon.com/rekognition/latest/dg/moderation.html> |
| Tue | - Developed `batch_test.sh` to automate batch image uploads via S3 presigned URLs<br>- Measured end-to-end processing latency from upload to DynamoDB record update (~2-3s) | 24/11/2026 | 24/11/2026 | <https://aws.amazon.com/cli/> |
| Wed | - Identified and analyzed a False Positive case: a wooden toy gun was flagged as *Violence/Weapons* with ~97% confidence<br>- Proposed mitigations: per-category threshold tuning or adding human-in-the-loop admin review | 25/11/2026 | 25/11/2026 | <https://docs.aws.amazon.com/rekognition/latest/dg/labels-detect-labels-image.html> |
| Thu | - Developed `error_test.sh` to validate 5 edge cases (E1–E5): corrupted files, missing auth tokens, burst traffic<br>- Intentionally misconfigured the Lambda `TABLE_NAME` environment variable to verify AccessDenied errors and DLQ capture | 26/11/2026 | 26/11/2026 | <https://docs.aws.amazon.com/lambda/latest/dg/invocation-async.html> |
| Fri | - Collaborated with Team Lead An to test the revamped web UI (Dark theme, label search/filter, realtime notifications)<br>- Captured verification screenshots for workshop section 5.5 | 27/11/2026 | 27/11/2026 | <https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/Invalidation.html> |
| Sat | - Participated in recording the 2-minute demo video covering sign-up, approved upload, blocked upload, and SNS alert<br>- Finalized technical explanations and security audit details in section 5.5 | 28/11/2026 | 28/11/2026 | <https://docs.aws.amazon.com/wellarchitected/> |

### Week 11 Achievements:

* The system successfully passed all functional, batch performance, and edge-case security tests.
* Documented detailed root causes and mitigations for the computer vision False Positive edge case.
* Confirmed Least Privilege and DLQ mechanisms: failed invocations were safely captured in SQS DLQ with `RetriesExhausted`.
* Completed the 2-minute demonstration video and embedded test evidence in the report website.

### AWS Services Used:

* Amazon Rekognition
* AWS Lambda
* Amazon DynamoDB
* Amazon SQS (Dead-Letter Queue)
* Amazon S3
* Amazon CloudWatch

### Skills Acquired:

* Automated testing with Shell scripting
* Computer vision confidence evaluation and edge-case analysis
* IAM least-privilege security verification
* Distributed asynchronous error handling and troubleshooting
