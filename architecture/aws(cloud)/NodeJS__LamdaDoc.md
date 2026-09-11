# Top 100 AWS Lambda Interview Questions & Answers (Simple Terms)

---

## Section 1: Basics (Q1–15)

**1. What is AWS Lambda?**
A service that lets you run code without managing servers. You upload code, AWS runs it when triggered, and you pay only for the time it runs.

**2. What is "serverless" computing?**
It means you don't manage or provision servers yourself — AWS handles the infrastructure. Servers still exist, you just don't see them.

**3. What languages does Lambda support?**
Node.js, Python, Java, Go, Ruby, .NET (C#), and custom runtimes via containers or the Runtime API.

**4. What is a Lambda function?**
A small piece of code (with a handler) that runs in response to an event, like an API call or file upload.

**5. What is a "handler" in Lambda?**
The entry-point function AWS calls to start execution, e.g. `def handler(event, context):` in Python.

**6. What is the "event" object?**
The input data passed to your function — e.g., details about an S3 file upload or an API Gateway request.

**7. What is the "context" object?**
An object with runtime info — remaining execution time, request ID, memory limit, etc.

**8. How is Lambda billed?**
Based on number of requests and execution duration (rounded to the nearest millisecond), multiplied by allocated memory.

**9. What is the maximum execution timeout for Lambda?**
15 minutes (900 seconds).

**10. What is the default timeout?**
3 seconds.

**11. What is the maximum memory you can allocate?**
10,240 MB (10 GB).

**12. What is the minimum memory?**
128 MB.

**13. Does more memory mean more CPU?**
Yes — CPU power scales proportionally with the memory you allocate.

**14. What is a "trigger" in Lambda?**
An event source that invokes your function, like S3, API Gateway, DynamoDB Streams, SQS, or CloudWatch Events.

**15. Can Lambda functions call other Lambda functions?**
Yes, using the AWS SDK to invoke another function, though it's often better to use events (SNS/SQS) for decoupling.

---

## Section 2: Execution Model (Q16–30)

**16. What is a "cold start"?**
The delay when Lambda has to create a new execution environment before running your code for the first time (or after being idle).

**17. What is a "warm start"?**
When Lambda reuses an already-initialized execution environment, so it runs faster.

**18. How do you reduce cold starts?**
Use Provisioned Concurrency, keep deployment packages small, avoid heavy imports, and use lighter runtimes.

**19. What is Provisioned Concurrency?**
A feature that keeps a set number of execution environments pre-initialized and ready, avoiding cold starts.

**20. What is Reserved Concurrency?**
A limit you set on the maximum number of concurrent executions a function can use, so it doesn't consume all your account's concurrency.

**21. What's the difference between Reserved and Provisioned Concurrency?**
Reserved = caps how many can run at once. Provisioned = keeps some instances pre-warmed for speed.

**22. What is the default concurrency limit per account?**
1,000 concurrent executions per region (soft limit, can be increased).

**23. What happens when concurrency limit is exceeded?**
New invocations get throttled and return a `TooManyRequestsException` (for sync calls) or get retried/queued (for async calls).

**24. What is an execution environment?**
An isolated, secure runtime (like a lightweight VM) where your Lambda code executes.

**25. Can you reuse variables/connections between invocations?**
Yes — code outside the handler (like DB connections) can persist across warm invocations, improving performance.

**26. What is the /tmp directory in Lambda?**
Temporary disk storage (up to 10 GB) available during execution, cleared when the environment is destroyed.

**27. Is Lambda stateless?**
Each invocation is treated as stateless by design, though the underlying environment can be reused (stateful "under the hood," but you shouldn't rely on it).

**28. What are Lambda layers?**
A way to package and share common code/libraries across multiple functions without including them in every deployment package.

**29. How many layers can a function use?**
Up to 5 layers.

**30. What is the maximum deployment package size?**
50 MB zipped (direct upload), 250 MB unzipped (including layers); larger via container images (up to 10 GB).

---

## Section 3: Triggers & Integrations (Q31–45)

**31. What services can trigger Lambda synchronously?**
API Gateway, Application Load Balancer, and direct SDK invokes (`RequestResponse`).

**32. What services trigger Lambda asynchronously?**
S3, SNS, EventBridge, CloudWatch Logs (invocation type `Event`).

**33. What triggers use the poll-based model?**
SQS, DynamoDB Streams, and Kinesis Streams — Lambda polls these sources for new records.

**34. What happens if an async invocation fails?**
Lambda retries automatically (twice by default), then sends the event to a Dead Letter Queue or On-Failure destination if configured.

**35. What is a Dead Letter Queue (DLQ)?**
An SQS queue or SNS topic where failed event payloads are sent for later inspection/reprocessing.

**36. What are Lambda destinations?**
A newer feature to route the success/failure result of async invocations to SNS, SQS, EventBridge, or another Lambda — richer than DLQs.

**37. Can Lambda be triggered by API Gateway?**
Yes — API Gateway is one of the most common triggers for building REST/HTTP APIs.

**38. What is Lambda@Edge?**
A version of Lambda that runs at CloudFront edge locations, close to users, useful for modifying requests/responses at the CDN layer.

**39. What is a Function URL?**
A built-in HTTPS endpoint for a Lambda function — no need for API Gateway for simple use cases.

**40. Can S3 trigger Lambda on file upload?**
Yes, via S3 Event Notifications (e.g., on `PUT` or `DELETE`).

**41. How does DynamoDB Streams + Lambda work?**
DynamoDB Streams captures table changes; Lambda polls the stream and processes each change record.

**42. What is batch size in event source mapping?**
The number of records Lambda pulls from a stream/queue per invocation.

**43. Can one Lambda function have multiple triggers?**
Yes, a function can be invoked by several different event sources.

**44. What is EventBridge's role with Lambda?**
It routes events from AWS services or custom apps to Lambda based on rules — good for event-driven architectures.

**45. Can Step Functions invoke Lambda?**
Yes — Step Functions commonly orchestrates multiple Lambda functions as steps in a workflow.

---

## Section 4: Networking & VPC (Q46–55)

**46. Can Lambda access resources inside a VPC?**
Yes, by configuring it to attach to VPC subnets and security groups.

**47. Does putting Lambda in a VPC slow it down?**
It used to add cold-start latency significantly; this has improved a lot with Hyperplane ENIs, but there's still some overhead.

**48. How does Lambda access the internet if it's in a VPC?**
Only if the VPC has a NAT Gateway (private subnet) or the Lambda is in a public subnet with proper routing.

**49. Does Lambda need a VPC to access AWS services like S3 or DynamoDB?**
No — by default Lambda can reach AWS public services without a VPC, unless you require private (VPC-only) access via VPC endpoints.

**50. What is a VPC endpoint and why use it with Lambda?**
A private connection to an AWS service without going through the public internet — used for extra security/compliance.

**51. What IAM role does Lambda need for VPC access?**
Permissions to create/manage Elastic Network Interfaces (`AWSLambdaVPCAccessExecutionRole`).

**52. Can Lambda functions in different VPCs communicate?**
Only via peering, Transit Gateway, or public endpoints — not directly by default.

**53. What is an ENI in the context of Lambda?**
An Elastic Network Interface Lambda uses to connect to resources inside your VPC.

**54. Why might a VPC-enabled Lambda time out connecting to the internet?**
Missing NAT Gateway or misconfigured route tables/security groups.

**55. Should you always put Lambda in a VPC?**
No — only if it needs to access private resources like an RDS database; otherwise it adds unnecessary complexity.

---

## Section 5: Security & IAM (Q56–65)

**56. How does Lambda get permission to access other AWS services?**
Via an IAM execution role attached to the function.

**57. What is the principle of least privilege in Lambda's context?**
Give the function's IAM role only the exact permissions it needs — nothing more.

**58. How do you store secrets (like DB passwords) for Lambda?**
Use AWS Secrets Manager or Systems Manager Parameter Store, not hardcoded values or plain environment variables.

**59. Are Lambda environment variables encrypted?**
Yes, at rest using AWS KMS (by default with an AWS-managed key, or your own CMK).

**60. Can you restrict who can invoke a Lambda function?**
Yes, via resource-based policies (Lambda permissions) and IAM policies.

**61. What is a resource-based policy in Lambda?**
A policy attached directly to the function specifying which principals/services can invoke it.

**62. How do you audit Lambda function activity?**
Using AWS CloudTrail for API calls and CloudWatch Logs for execution logs.

**63. Can Lambda functions be signed for integrity?**
Yes, using AWS Lambda Code Signing to ensure only trusted code is deployed.

**64. What's a common security mistake with Lambda?**
Giving functions overly broad IAM permissions (e.g., `*` access) instead of scoped permissions.

**65. How do you secure API Gateway + Lambda APIs?**
Using IAM auth, Cognito user pools, API keys, or Lambda authorizers (custom auth logic).

---

## Section 6: Performance, Scaling & Errors (Q66–80)

**66. How does Lambda scale?**
Automatically — it creates new execution environments in parallel as invocation requests increase.

**67. What causes throttling in Lambda?**
Exceeding your account or function's concurrency limit.

**68. What's the difference between an error and a throttle?**
An error means your code/runtime failed. A throttle means Lambda refused to run it due to concurrency limits.

**69. How does Lambda handle retries for synchronous invocations?**
It doesn't retry automatically — the caller (e.g., API Gateway) must handle retry logic.

**70. How does Lambda handle retries for stream-based triggers (Kinesis/DynamoDB)?**
It retries until success or until data expires, and can block the shard if not handled (poison pill problem).

**71. What is a "poison pill" message?**
A malformed or bad record that keeps failing and blocking further processing in polling-based sources.

**72. How do you handle poison pill messages?**
Set a maximum retry count, use a DLQ, or add bisecting-on-error configuration to isolate bad records.

**73. What is the best practice for idempotency in Lambda?**
Design functions so processing the same event twice (due to retries) doesn't cause duplicate side effects.

**74. How do you monitor Lambda performance?**
CloudWatch Metrics (Duration, Errors, Throttles, ConcurrentExecutions) and CloudWatch Logs/X-Ray for tracing.

**75. What is AWS X-Ray used for with Lambda?**
Distributed tracing — helps visualize and debug the flow of requests across services.

**76. What causes a Lambda "Timeout" error?**
The function didn't finish executing within the configured timeout period.

**77. What causes an "Out of Memory" error in Lambda?**
The function used more memory than allocated; increasing memory often fixes this.

**78. How can you test Lambda functions locally?**
Using tools like AWS SAM CLI, LocalStack, or the `sam local invoke` command.

**79. What is the "SnapStart" feature?**
A feature (mainly for Java) that snapshots an initialized execution environment to dramatically reduce cold starts.

**80. How do you version a Lambda function?**
By publishing versions (immutable snapshots) and using aliases (like "prod" or "dev") to point to specific versions.

---

## Section 7: Deployment & Tooling (Q81–88)

**81. What is AWS SAM?**
Serverless Application Model — a framework/CLI for building, testing, and deploying serverless apps, including Lambda.

**82. What is the Serverless Framework?**
A third-party open-source tool for deploying serverless applications across cloud providers, including AWS.

**83. Can you deploy Lambda using Terraform?**
Yes, Terraform has native resources for creating and managing Lambda functions.

**84. What is a Lambda alias?**
A pointer to a specific function version, used for routing traffic (e.g., blue/green deployments).

**85. What is canary deployment in Lambda?**
Gradually shifting traffic from an old version to a new version (e.g., 10% then 100%) to reduce risk.

**86. How do container images work with Lambda?**
You can package your function as a Docker container (up to 10 GB) instead of a zip file, useful for large dependencies.

**87. What is the Lambda Runtime API?**
An API that lets you build a custom runtime for languages Lambda doesn't natively support.

**88. How do CI/CD pipelines typically deploy Lambda?**
Using CodePipeline/CodeDeploy, GitHub Actions, or similar tools, often paired with SAM/CloudFormation/Terraform.

---

## Section 8: Cost & Limits (Q89–93)

**89. Is Lambda always cheaper than EC2?**
Not always — for consistently high, predictable traffic, EC2 or Fargate can be cheaper. Lambda shines for spiky/unpredictable workloads.

**90. What is the Lambda free tier?**
1 million free requests and 400,000 GB-seconds of compute per month.

**91. What increases Lambda cost the most?**
High memory allocation combined with long execution duration and high invocation volume.

**92. How can you optimize Lambda costs?**
Right-size memory, reduce execution time, avoid unnecessary retries, and use ARM (Graviton2) architecture where possible for cheaper pricing.

**93. Does Lambda support ARM/Graviton processors?**
Yes — you can choose the `arm64` architecture for better price-performance.

---

## Section 9: "Negative" / Tricky / Trap Questions (Q94–100)

**94. "Isn't Lambda bad for long-running tasks?" — Is this true?**
Yes, partially true — Lambda caps out at 15 minutes, so long-running batch jobs are better suited to Fargate, EC2, or Step Functions for orchestration.

**95. "Doesn't Lambda have unpredictable cold starts that make it unreliable for real-time apps?"**
This is a valid concern for latency-sensitive apps, but it's mitigated with Provisioned Concurrency, SnapStart, and smaller packages — not fully eliminated.

**96. "Isn't Lambda a bad choice for stateful applications?"**
Yes — Lambda is inherently stateless between invocations; you must externalize state to DynamoDB, S3, or another store.

**97. "Doesn't the VPC cold-start penalty make Lambda unusable with RDS?"**
It used to be a major issue; it's improved significantly, but many use RDS Proxy to manage connection overhead instead of connecting directly.

**98. "Doesn't Lambda vendor lock you into AWS?"**
To a good degree, yes — the event/trigger model and IAM integration are AWS-specific, though frameworks like Serverless Framework help ease migration.

**99. "Can't too many Lambda invocations overwhelm a downstream database?"**
Yes, this is a real problem — Lambda can scale faster than traditional databases can handle connections, so use RDS Proxy, SQS buffering, or connection pooling.

**100. "Is Lambda 'set it and forget it' with no maintenance at all?"**
Not entirely true — you still need to manage IAM permissions, runtime deprecations, dependency updates, and monitor for cost/performance issues.

---

*Tip for interviews: For the "negative" questions, the best approach is to acknowledge the valid criticism honestly, then explain the mitigation or the right tool for the job — interviewers want to see balanced, practical judgment, not blind advocacy for Lambda.*