# Top 100 AWS S3 Interview Questions & Answers
*(Simple, plain-English explanations — includes tricky / "negative" questions too)*

---

## 1. Basics & Concepts

**1. What is Amazon S3?**
S3 (Simple Storage Service) is Amazon's object storage service. You store files ("objects") inside containers called "buckets." It's not a file system or a database — it's built for storing and retrieving any amount of data over the internet.

**2. What is an "object" in S3?**
An object is basically a file plus its metadata (info about the file, like content type). Every object has a unique key (name) inside its bucket.

**3. What is a "bucket"?**
A bucket is a top-level container that holds objects. Bucket names must be globally unique across all of AWS, not just your account.

**4. What is a "key"?**
The key is the full name/path of an object inside a bucket, e.g. `photos/2024/cat.jpg`. S3 doesn't really have folders — the "/" is just part of the key name.

**5. Does S3 really have folders?**
No. S3 is flat storage. The console shows folder-like structures, but that's just a UI trick based on key naming (prefixes).

**6. What's the maximum size of a single object in S3?**
5 TB.

**7. What's the maximum size you can upload in a single PUT request?**
5 GB. Anything bigger needs multipart upload.

**8. Is there a minimum object size?**
No, even a 0-byte object is allowed.

**9. Is S3 region-specific?**
Yes, a bucket lives in one specific AWS region, though its name is globally unique.

**10. What is the durability of S3?**
S3 Standard is designed for 99.999999999% durability (11 nines) — meaning it's extremely unlikely to lose your data because it replicates across multiple facilities in a region.

**11. What is the availability of S3?**
S3 Standard offers 99.99% availability (varies slightly by storage class).

---

## 2. Storage Classes

**12. What are the main S3 storage classes?**
S3 Standard, S3 Intelligent-Tiering, S3 Standard-IA, S3 One Zone-IA, S3 Glacier Instant Retrieval, S3 Glacier Flexible Retrieval, S3 Glacier Deep Archive, and S3 Express One Zone.

**13. What's the difference between S3 Standard and S3-IA?**
Standard is for frequently accessed data. IA (Infrequent Access) is cheaper storage but charges a fee for retrieving data — good for backups you rarely open.

**14. What is One Zone-IA?**
Like Standard-IA, but stored in only one Availability Zone instead of multiple, so it's cheaper but less resilient (you lose data if that AZ fails).

**15. What is S3 Intelligent-Tiering?**
It automatically moves objects between access tiers based on usage patterns, so you save money without manually managing lifecycle rules.

**16. What is S3 Glacier used for?**
Long-term, low-cost archival storage — for data you rarely need but must keep (compliance, backups).

**17. What's the difference between Glacier Flexible Retrieval and Deep Archive?**
Flexible Retrieval gets data back in minutes to hours; Deep Archive is the cheapest option but can take up to 12 hours to restore.

**18. Can you access Glacier data instantly?**
Only with Glacier Instant Retrieval class — regular Glacier requires a "restore" request first.

**19. What is S3 Express One Zone?**
A high-performance, single-AZ storage class designed for latency-sensitive applications needing very fast access.

**20. (Negative) Is Glacier a separate service from S3?**
Common misconception — no, Glacier is now just a storage class *within* S3, not a separate product (the old standalone Glacier service still exists but S3 Glacier classes are the modern way).

---

## 3. Durability, Consistency & Data Integrity

**21. Is S3 strongly consistent?**
Yes — since December 2020, S3 provides strong read-after-write consistency for all operations (PUTS and DELETES), including overwrites. Older interview answers saying "eventual consistency" are outdated.

**22. (Negative) So can two people never see stale data from S3?**
Correct for S3 itself now, but if you cache S3 responses (e.g., via CloudFront), the cache can still serve old data until it expires.

**23. How does S3 ensure data integrity during upload?**
It uses checksums (MD5 by default, or SHA-256/CRC32 optionally) to verify the object wasn't corrupted during transfer.

**24. What happens if a PUT request fails halfway?**
The object is not created/updated — S3 only exposes the object after a successful, complete write.

---

## 4. Security & Access Control

**25. How is access to S3 controlled?**
Through IAM policies, bucket policies, ACLs (legacy), and optionally S3 Access Points.

**26. What's the difference between an IAM policy and a bucket policy?**
An IAM policy is attached to a user/role and controls what that identity can do. A bucket policy is attached directly to the bucket and controls who can access it — useful for cross-account access.

**27. What are ACLs, and are they still recommended?**
Access Control Lists are an older, object/bucket-level permission mechanism. AWS now recommends using bucket policies/IAM instead, and even lets you disable ACLs entirely.

**28. What is "Block Public Access"?**
An account/bucket-level setting that prevents public access even if a policy or ACL tries to allow it — a safety net against accidental public buckets.

**29. (Negative) If I set a bucket policy to allow public read, is the bucket automatically public?**
Not necessarily — if "Block Public Access" is enabled, it overrides the policy and still blocks public access.

**30. How do you encrypt data in S3?**
At rest: SSE-S3 (Amazon-managed keys), SSE-KMS (AWS KMS-managed keys), or SSE-C (customer-provided keys). In transit: HTTPS/TLS.

**31. What's the difference between SSE-S3 and SSE-KMS?**
SSE-S3 uses keys fully managed by S3 with no extra cost. SSE-KMS uses AWS KMS, giving you more control (key rotation, access logging, and per-key permissions) but at extra cost and API call limits.

**32. Can you force all uploads to be encrypted?**
Yes, via a bucket policy that denies PUT requests lacking the encryption header, or by enabling default bucket encryption.

**33. What are S3 Access Points?**
Named network endpoints attached to a bucket with their own policy — useful for simplifying access management for buckets shared by many applications/teams.

**34. What is a presigned URL?**
A temporary URL that grants time-limited access to a private object, generated using your credentials, without making the object itself public.

**35. (Negative) If I generate a presigned URL, does it expose my AWS credentials?**
No — it encodes a signature derived from your credentials, but not the credentials themselves.

**36. Can S3 buckets be shared across AWS accounts?**
Yes, using bucket policies or cross-account IAM roles.

---

## 5. Versioning & Lifecycle

**37. What is S3 Versioning?**
A feature that keeps multiple versions of an object whenever it's overwritten or deleted, so you can restore previous versions.

**38. If versioning is enabled and I "delete" an object, is it gone?**
No — S3 just adds a "delete marker." The old versions still exist and can be restored (unless you permanently delete that specific version).

**39. Can you disable versioning once enabled?**
You can only "suspend" it, not fully delete the version history that's already there.

**40. What is a Lifecycle Policy?**
Rules that automatically transition objects to cheaper storage classes or delete them after a set time (e.g., move to Glacier after 90 days).

**41. Can lifecycle rules apply to specific prefixes/tags only?**
Yes, you can scope rules using prefixes or object tags.

**42. (Negative) Will a lifecycle rule delete data immediately when it "expires"?**
Not exactly instantly — expiration actions run as background batch processes, so there can be a delay of up to a day or more.

---

## 6. Performance & Optimization

**43. What is multipart upload?**
A way to upload a large object in multiple parts in parallel, which improves speed and lets you resume failed uploads without restarting from scratch.

**44. When should you use multipart upload?**
AWS recommends it for objects larger than 100 MB (mandatory above 5 GB).

**45. What is S3 Transfer Acceleration?**
It speeds up uploads/downloads over long distances by routing traffic through Amazon's CloudFront edge locations instead of the public internet path.

**46. How does S3 handle high request rates?**
S3 automatically scales to handle very high request rates per prefix; there's no need to "randomize" key names for performance anymore (older advice, now outdated).

**47. (Negative) Do you still need to add random hash prefixes to S3 keys for performance?**
No — that was necessary years ago, but S3 now automatically scales partitioning, so it's no longer required for performance reasons.

**48. What is S3 Select?**
A feature letting you run simple SQL-like queries to retrieve only part of an object (e.g., specific columns from a CSV), reducing data transfer and cost.

**49. What is Byte-Range Fetch?**
Downloading only part of an object using an HTTP Range header — useful for parallel downloads or partial reads.

---

## 7. Static Website Hosting & Content Delivery

**50. Can S3 host a static website?**
Yes — you can enable static website hosting on a bucket to serve HTML/CSS/JS directly.

**51. (Negative) Can S3 run server-side code like PHP or Node.js?**
No — S3 only serves static content. For dynamic content you need something like Lambda, EC2, or Elastic Beanstalk alongside it.

**52. Why use CloudFront in front of an S3 static website?**
For faster global delivery (caching at edge locations), custom SSL certificates, and to keep the bucket itself private.

**53. Can you use HTTPS directly with S3 static website hosting?**
Not out of the box — S3 website endpoints only support HTTP. You need CloudFront (or another CDN) in front for HTTPS.

---

## 8. Events, Integration & Other Features

**54. What is S3 Event Notification?**
A feature that triggers actions (like invoking a Lambda function, sending an SQS message, or SNS notification) when something happens to objects (e.g., upload, delete).

**55. What is S3 Object Lock?**
A WORM (Write Once Read Many) feature that prevents objects from being deleted or overwritten for a set retention period — used for compliance.

**56. What's the difference between Object Lock's "Governance" and "Compliance" modes?**
Governance mode can be overridden by users with special permissions; Compliance mode cannot be overridden by anyone, including the root account, until the retention period ends.

**57. What is Cross-Region Replication (CRR)?**
Automatically copies objects from a bucket in one region to a bucket in another region — useful for disaster recovery or latency reduction.

**58. What is Same-Region Replication (SRR)?**
Like CRR but within the same region — often used for log aggregation or maintaining copies across accounts.

**59. (Negative) Does replication apply retroactively to objects that existed before you enabled it?**
No — by default, replication only applies to new objects created after replication is enabled (existing objects need S3 Batch Replication to be copied).

**60. What is S3 Batch Operations?**
A feature to perform large-scale operations (like copying, tagging, or deleting) across millions of objects with a single job.

**61. What is S3 Inventory?**
A report (generated on a schedule) that lists your objects and their metadata — useful for auditing without having to List all objects via API (which is slow/expensive at scale).

**62. What are S3 Access Logs?**
Detailed records of requests made to a bucket, useful for security audits and traffic analysis.

**63. What's the difference between S3 Access Logs and CloudTrail data events?**
Access logs are basic and delivered with a delay (best-effort). CloudTrail gives more detailed, near real-time, auditable API-level logging (and costs more for data events).

---

## 9. Pricing & Cost

**64. What are you charged for in S3?**
Storage used (GB/month), requests (PUT/GET/etc.), data transfer out, and sometimes retrieval fees (IA/Glacier classes).

**65. Is data transfer INTO S3 charged?**
No, data transfer IN is free; you pay for data transfer OUT to the internet.

**66. Is transferring data between S3 and EC2 in the same region charged?**
No, that's free (assuming same region).

**67. (Negative) Is S3 always the cheapest storage option?**
Not necessarily — for very frequently accessed, latency-sensitive workloads, other options (like EBS or Express One Zone) might make more sense. S3 pricing also has hidden costs like request fees and retrieval fees for cold tiers.

**68. How can you reduce S3 costs?**
Use lifecycle policies to move data to cheaper tiers, use Intelligent-Tiering, delete incomplete multipart uploads, compress data, and use S3 Select to avoid pulling unnecessary data.

**69. What are incomplete multipart uploads and why do they cost money?**
If a multipart upload isn't completed or aborted, the uploaded parts still sit in the bucket and are billed as storage — a lifecycle rule can auto-clean these.

---

## 10. Limits & "Negative" / Tricky Questions

**70. (Negative) Can S3 be used as a relational database?**
No — S3 stores objects, not rows/tables, and has no query engine (aside from limited S3 Select). Use RDS/DynamoDB for structured data.

**71. (Negative) Can you rename an S3 object directly?**
No — there's no "rename" API. You copy the object to a new key and delete the old one.

**72. (Negative) Can you edit part of a file in place in S3?**
No — objects are immutable. Any change means uploading a whole new version of the object.

**73. (Negative) Can an S3 bucket be renamed?**
No — you must create a new bucket with the desired name and copy/move the objects over.

**74. (Negative) Is there a limit on the number of buckets per account?**
Yes — by default 100 per account (can be raised to a max of 1,000 via a support request); this is much lower than the virtually unlimited number of objects per bucket.

**75. (Negative) Is there a limit on the number of objects in a bucket?**
No practical limit — you can store virtually unlimited objects in a single bucket.

**76. (Negative) Can two buckets have the same name?**
No — bucket names are globally unique across ALL AWS accounts, not just your own.

**77. (Negative) If I delete a bucket, are the objects inside auto-deleted?**
No — you must empty the bucket (delete all objects and versions) before you can delete the bucket itself.

**78. (Negative) Does S3 guarantee ordering of event notifications?**
No — event notifications are not guaranteed to arrive in the same order the events occurred.

**79. (Negative) Can S3 guarantee that an event notification is delivered exactly once?**
No — event delivery is "at least once," so your consuming application (e.g., Lambda) should be built to handle duplicate events (idempotency).

**80. (Negative) Is S3 a good fit for a POSIX file system?**
No — it lacks file-system features like directories, file locking, and random in-place writes. Use EFS or FSx for that.

**81. (Negative) Can you mount S3 as a local drive natively?**
Not natively — you'd need third-party tools (like s3fs) or AWS Storage Gateway; it's not a native OS-level mount.

**82. (Negative) Is S3 free?**
No — while there's a free tier for new accounts (limited storage/requests for 12 months), it is a paid service beyond that.

**83. (Negative) Are S3 buckets private by default?**
Yes — despite common fear of "public S3 buckets," new buckets are private by default; they only become public through explicit misconfiguration.

**84. (Negative) Can you undo a permanent delete on a non-versioned bucket?**
No — without versioning, a deleted object is gone for good (barring AWS support intervention in rare cases, which isn't guaranteed).

**85. (Negative) Does S3 support real-time streaming like Kinesis?**
No — S3 is for object storage, not a streaming service. Use Kinesis or MSK for that, though you can archive streamed data into S3.

---

## 11. Advanced / Architecture Questions

**86. How would you design a data lake using S3?**
Store raw data in S3, organize using prefixes/partitions (e.g., by date), catalog with AWS Glue, query with Athena, and apply lifecycle policies for cost control.

**87. How do you secure sensitive data shared with external vendors via S3?**
Use presigned URLs with short expiry, or S3 Access Points with a scoped policy, combined with SSE-KMS encryption and bucket policies restricting IPs/VPC endpoints.

**88. What is a VPC Endpoint for S3, and why use one?**
It lets resources inside your VPC access S3 without going over the public internet, improving security and sometimes reducing data transfer costs.

**89. How would you set up disaster recovery using S3?**
Enable Cross-Region Replication to a bucket in another region, and optionally use versioning + Object Lock for extra protection against accidental deletion/corruption.

**90. How do you prevent accidental overwrites of important files?**
Enable versioning, and optionally Object Lock in Compliance/Governance mode.

**91. How can you audit who accessed a specific object?**
Enable S3 server access logging and/or CloudTrail data events, then analyze logs (e.g., with Athena).

**92. What's the best storage class for logs that are queried occasionally but kept for 7 years for compliance?**
Start in S3 Standard, transition to IA after ~30 days, then to Glacier Deep Archive after 90–180 days using a lifecycle policy, combined with Object Lock for immutability.

**93. How do you handle very large-scale (millions of files) tagging or deletion tasks efficiently?**
Use S3 Batch Operations instead of looping through the API one object at a time.

**94. What's the difference between S3 and EBS?**
S3 is object storage accessed over HTTP(S), scalable and region-wide. EBS is block storage attached to a single EC2 instance, like a virtual hard disk.

**95. What's the difference between S3 and EFS?**
S3 stores objects via an API; EFS is a fully managed, POSIX-compliant network file system that can be mounted by multiple EC2 instances simultaneously.

**96. What's the CAP theorem trade-off in S3's design?**
S3 favors availability and partition tolerance, while still achieving strong consistency as of the 2020 update — a rare combination made possible by AWS's internal architecture improvements.

**97. How do you migrate a huge on-premises dataset into S3?**
Options include AWS DataSync (online), Snowball/Snowball Edge/Snowmobile (offline, physical transfer for very large datasets), or direct multipart upload over the internet/Direct Connect for smaller datasets.

**98. What is S3 Storage Lens?**
An analytics feature giving organization-wide visibility into storage usage and activity trends, helping identify cost-saving opportunities.

**99. (Negative) Is more storage classes/tiering always better for cost savings?**
Not always — for small objects or objects accessed unpredictably, the request/retrieval fees and minimum storage duration charges of colder tiers can sometimes cost MORE than just leaving them in Standard.

**100. What's a common S3 security mistake companies make, and how do you avoid it?**
Accidentally making a bucket public (e.g., via a misconfigured policy or disabling Block Public Access). Avoid it by keeping Block Public Access enabled by default, using least-privilege IAM/bucket policies, enabling access logging, and using tools like AWS Config or Trusted Advisor to continuously check for public buckets.

---

### Quick Tips for the Interview
- Always mention the **2020 strong consistency update** — many candidates still say "eventual consistency," which is outdated and an easy way to lose points.
- For "negative" questions, the interviewer is testing whether you understand S3's **limits** (not a database, not POSIX, no in-place edits, no rename) — knowing what S3 *can't* do is as important as knowing what it can.
- Be ready to explain **trade-offs** (cost vs. durability vs. retrieval speed) rather than just definitions.