# Top 100 AWS DynamoDB Interview Questions & Answers
*(Explained in simple terms, including tricky/negative questions)*

---

## Section 1: Basics (Q1–Q20)

**Q1. What is DynamoDB?**
A: It's a fully managed NoSQL database from AWS. You don't manage servers — AWS handles storage, scaling, and backups for you.

**Q2. Is DynamoDB SQL or NoSQL?**
A: NoSQL. It stores data as items (like rows) inside tables, but without fixed schemas like SQL databases.

**Q3. What is a "table" in DynamoDB?**
A: A collection of items. Similar to a table in SQL, but each item can have different attributes.

**Q4. What is an "item"?**
A: A single record in a table — similar to a row in SQL.

**Q5. What is an "attribute"?**
A: A single piece of data in an item — similar to a column in SQL.

**Q6. Does DynamoDB require a fixed schema?**
A: No. Only the primary key needs to be defined upfront. Other attributes can vary from item to item.

**Q7. What is a Primary Key?**
A: A unique identifier for each item. It can be a simple key (Partition Key) or a composite key (Partition Key + Sort Key).

**Q8. What is a Partition Key?**
A: An attribute used to decide which physical partition (storage location) the item goes to. It must be unique if used alone.

**Q9. What is a Sort Key?**
A: An optional second part of the key used to sort/group items that share the same partition key.

**Q10. Can two items have the same partition key?**
A: Yes — if you also use a sort key. The combination of partition key + sort key must be unique.

**Q11. What data types does DynamoDB support?**
A: Scalar (String, Number, Binary, Boolean, Null), Document (List, Map), and Set types (String Set, Number Set, Binary Set).

**Q12. What is the maximum size of an item?**
A: 400 KB per item.

**Q13. Does DynamoDB support joins?**
A: No. DynamoDB is not relational — no joins, no complex multi-table queries like SQL.

**Q14. What region/global setup does DynamoDB support?**
A: It supports Global Tables — data replicated automatically across multiple AWS regions.

**Q15. Is DynamoDB serverless?**
A: Yes, especially in On-Demand mode — no servers to manage or provision.

**Q16. What is the DynamoDB Console used for?**
A: A web UI to create tables, view items, run queries, and monitor metrics.

**Q17. Can you rename a table's key after creation?**
A: No. Primary key structure is fixed once the table is created.

**Q18. What is TTL (Time To Live) in DynamoDB?**
A: A feature to auto-delete items after a specified timestamp, saving storage and cost.

**Q19. Is data automatically backed up in DynamoDB?**
A: You can enable Point-in-Time Recovery (PITR) and on-demand backups; it's not automatic unless configured.

**Q20. What is the difference between DynamoDB and RDS?**
A: DynamoDB is NoSQL, schema-flexible, and scales horizontally. RDS is relational SQL, schema-strict, and scales more vertically.

---

## Section 2: Data Modeling (Q21–Q35)

**Q21. What is "single-table design"?**
A: A DynamoDB best practice where multiple entity types are stored in one table to reduce the number of queries needed.

**Q22. Why does DynamoDB encourage single-table design over multiple tables?**
A: Because DynamoDB has no joins — putting related data together lets you fetch everything in one query instead of many.

**Q23. What is denormalization, and why is it used in DynamoDB?**
A: Storing duplicate data intentionally to avoid needing joins, since DynamoDB can't join tables.

**Q24. How do you model one-to-many relationships in DynamoDB?**
A: Usually by using the same partition key for the "one" and its related "many" items, differentiated by sort keys.

**Q25. How do you model many-to-many relationships?**
A: Commonly with adjacency list pattern — using GSIs (Global Secondary Indexes) to query from both directions.

**Q26. What is an "adjacency list" pattern?**
A: A modeling technique to represent relationships (like graphs) using partition and sort keys plus indexes.

**Q27. What is a composite sort key?**
A: A sort key made by combining multiple values into one string (e.g., "ORDER#123#ITEM#456") to allow flexible queries.

**Q28. Why avoid storing large blobs (like images) directly in DynamoDB?**
A: Item size limit is 400 KB; large files should go to S3, with only a reference/link stored in DynamoDB.

**Q29. What is a "hot partition"?**
A: When too many requests go to the same partition key, causing throttling and uneven performance.

**Q30. How do you avoid hot partitions?**
A: Choose a partition key with high cardinality (many unique values) and even access patterns; use techniques like key sharding/salting.

**Q31. What is key "sharding" or "salting"?**
A: Adding a random suffix/prefix to a partition key to distribute traffic across multiple partitions.

**Q32. Should you design your schema first or your access patterns first in DynamoDB?**
A: Access patterns first. Unlike SQL, DynamoDB modeling starts with "how will I query this?" not "what does the data look like?"

**Q33. Can DynamoDB efficiently handle ad-hoc/unplanned queries?**
A: No — it's optimized for known, pre-planned access patterns. Ad-hoc queries usually require scans, which are slow and costly.

**Q34. What is a sparse index?**
A: A secondary index that only includes items which have the indexed attribute — items missing the attribute are excluded.

**Q35. What is an example of using a sparse index practically?**
A: Creating a GSI only on an "IsActive" attribute so you can quickly fetch active items without scanning the whole table.

---

## Section 3: Indexes — GSI & LSI (Q36–Q45)

**Q36. What is a Global Secondary Index (GSI)?**
A: An index with a different partition/sort key than the base table, allowing different query patterns. It has its own capacity settings.

**Q37. What is a Local Secondary Index (LSI)?**
A: An index that uses the same partition key as the base table but a different sort key.

**Q38. Can you add an LSI after table creation?**
A: No. LSIs must be defined at table creation time.

**Q39. Can you add a GSI after table creation?**
A: Yes, GSIs can be added or removed at any time.

**Q40. How many GSIs and LSIs can a table have?**
A: Up to 20 GSIs and 5 LSIs per table (can vary slightly with account limits).

**Q41. Is data in a GSI eventually consistent or strongly consistent?**
A: Eventually consistent by default (GSIs don't support strongly consistent reads).

**Q42. Is data in an LSI eventually consistent or strongly consistent?**
A: LSIs support both eventual and strong consistency, since they share the same partition as the base table.

**Q43. What happens if a GSI runs out of write capacity?**
A: Writes to the base table can get throttled too, since GSI updates happen synchronously with base table writes.

**Q44. What is index "projection"?**
A: Choosing which attributes get copied into the index (ALL, KEYS_ONLY, or INCLUDE specific attributes).

**Q45. Why would you choose KEYS_ONLY projection instead of ALL?**
A: To save storage and cost — you sacrifice some query convenience for a smaller, cheaper index.

---

## Section 4: Capacity Modes & Throughput (Q46–Q55)

**Q46. What are the two capacity modes in DynamoDB?**
A: On-Demand and Provisioned.

**Q47. What is On-Demand mode?**
A: DynamoDB automatically scales to handle traffic — you pay per request, no capacity planning needed.

**Q48. What is Provisioned mode?**
A: You specify Read/Write Capacity Units (RCUs/WCUs) in advance; good for predictable workloads and lower cost at scale.

**Q49. What is a Read Capacity Unit (RCU)?**
A: One RCU = one strongly consistent read per second for an item up to 4 KB (or two eventually consistent reads).

**Q50. What is a Write Capacity Unit (WCU)?**
A: One WCU = one write per second for an item up to 1 KB.

**Q51. What is Auto Scaling in DynamoDB?**
A: A feature that automatically adjusts provisioned RCUs/WCUs based on traffic, within limits you define.

**Q52. What happens when you exceed provisioned throughput?**
A: Requests get throttled and return a `ProvisionedThroughputExceededException`.

**Q53. How can you handle throttling in your application?**
A: Use exponential backoff and retries (often built into the AWS SDK automatically).

**Q54. Is On-Demand mode always cheaper than Provisioned?**
A: No — On-Demand is more expensive per request but avoids the need for capacity planning; Provisioned is cheaper for steady, predictable workloads.

**Q55. Can you switch between On-Demand and Provisioned modes?**
A: Yes, but only a limited number of times per day (historically once every 24 hours).

---

## Section 5: Consistency & Transactions (Q56–Q65)

**Q56. What is eventual consistency?**
A: Data changes may take a short time to replicate; a read right after a write might return old data.

**Q57. What is strong consistency?**
A: A read is guaranteed to return the most recent write.

**Q58. Does DynamoDB support strongly consistent reads?**
A: Yes, on the base table (and LSIs), by explicitly requesting it — it costs more RCU and is slightly slower.

**Q59. What are DynamoDB Transactions?**
A: A way to group multiple read/write operations across items/tables so they succeed or fail together (ACID compliant).

**Q60. What's the difference between TransactWriteItems and BatchWriteItem?**
A: Transactions are all-or-nothing (atomic) and support conditions; Batch operations are not atomic — some can succeed while others fail.

**Q61. What's the maximum number of items in one transaction?**
A: 100 items (or 4 MB total) per transaction.

**Q62. Does using transactions cost more?**
A: Yes, transactional read/writes consume about 2x the capacity units compared to standard operations.

**Q63. What is optimistic locking in DynamoDB?**
A: Using a version number attribute and conditional writes to prevent overwriting changes made by another process.

**Q64. What is a Conditional Write?**
A: A write operation that only succeeds if a specified condition on existing data is true.

**Q65. Can DynamoDB guarantee ACID compliance across multiple tables?**
A: Yes, using TransactWriteItems/TransactGetItems, which can span multiple tables within the same AWS account and region.

---

## Section 6: Streams & Triggers (Q66–Q72)

**Q66. What is DynamoDB Streams?**
A: A feature that captures a time-ordered log of item-level changes (insert/update/delete) in a table.

**Q67. How long is stream data retained?**
A: 24 hours.

**Q68. What can you do with DynamoDB Streams?**
A: Trigger AWS Lambda functions for real-time processing, replicate data, or build event-driven architectures.

**Q69. What are the stream view types?**
A: KEYS_ONLY, NEW_IMAGE, OLD_IMAGE, and NEW_AND_OLD_IMAGES.

**Q70. What's the difference between DynamoDB Streams and Kinesis Data Streams for DynamoDB?**
A: DynamoDB Streams is built-in with 24-hour retention and Lambda integration; Kinesis Streams offers longer retention and integrates with more consumers/analytics tools.

**Q71. Can Streams cause duplicate Lambda triggers?**
A: Yes, in rare cases (at-least-once delivery), so Lambda functions should be idempotent.

**Q72. How are Global Tables kept in sync across regions?**
A: DynamoDB Streams internally power the replication for Global Tables.

---

## Section 7: Performance & Best Practices (Q73–Q82)

**Q73. What is the difference between Scan and Query?**
A: Query fetches items using the key (fast, efficient). Scan reads the entire table and filters afterward (slow, expensive).

**Q74. Why should Scan be avoided in production?**
A: It reads every item in the table, consuming much more capacity and taking longer as the table grows.

**Q75. What is pagination in DynamoDB?**
A: Splitting large result sets into pages using `LastEvaluatedKey`, since one query/scan is limited to 1 MB of data.

**Q76. What is DAX (DynamoDB Accelerator)?**
A: An in-memory caching layer for DynamoDB that reduces read latency from milliseconds to microseconds.

**Q77. When should you use DAX?**
A: For read-heavy applications with repeated reads of the same items.

**Q78. Does DAX help with write-heavy workloads?**
A: No, DAX mainly accelerates reads, not writes.

**Q79. What is the best practice for choosing a partition key?**
A: Pick an attribute with high cardinality and even access distribution to avoid hot partitions.

**Q80. How do you monitor DynamoDB performance?**
A: Using Amazon CloudWatch metrics like ConsumedReadCapacityUnits, ThrottledRequests, and Latency.

**Q81. What is Adaptive Capacity?**
A: A DynamoDB feature that automatically shifts throughput to hot partitions without manual intervention.

**Q82. What is the recommended way to do bulk data loads into DynamoDB?**
A: Use BatchWriteItem, or AWS Data Pipeline / Glue for very large imports, and consider temporarily increasing write capacity.

---

## Section 8: Security & Ecosystem (Q83–Q90)

**Q83. How is DynamoDB secured?**
A: Through IAM policies for access control, encryption at rest (KMS), and encryption in transit (HTTPS/TLS).

**Q84. What is fine-grained access control in DynamoDB?**
A: Using IAM policy conditions to restrict access to specific items/attributes based on identity (e.g., a user can only access their own rows).

**Q85. Is DynamoDB data encrypted by default?**
A: Yes, encryption at rest is enabled by default using AWS-owned or customer-managed keys.

**Q86. What is DynamoDB Local?**
A: A downloadable version of DynamoDB for local development and testing without connecting to AWS.

**Q87. Can DynamoDB be accessed via VPC without going over the internet?**
A: Yes, using a VPC Gateway Endpoint for DynamoDB.

**Q88. What is PartiQL in DynamoDB?**
A: A SQL-compatible query language that lets you interact with DynamoDB using SQL-like syntax.

**Q89. Can you use PartiQL to perform joins?**
A: No. PartiQL for DynamoDB doesn't support joins — it's just a different syntax for the same NoSQL operations.

**Q90. What is the AWS SDK's role in working with DynamoDB?**
A: It provides language-specific libraries (Python/Boto3, Java, Node.js, etc.) to interact with DynamoDB APIs programmatically.

---

## Section 9: Negative / Tricky / Scenario-Based Questions (Q91–Q100)

**Q91. Can DynamoDB replace a relational database in every case?**
A: No. If your app needs complex joins, ad-hoc queries, or multi-row ACID transactions across unpredictable access patterns, a relational database is often better.

**Q92. Is it true that DynamoDB has no limits at all?**
A: False. There are hard limits — 400 KB item size, 1 MB per query/scan result, and throughput limits per partition (3000 RCU / 1000 WCU per partition).

**Q93. Will increasing table-level provisioned capacity always fix throttling?**
A: Not necessarily. If throttling is caused by a hot partition, the issue is key design, not total capacity — you need better key distribution.

**Q94. Is DynamoDB always cheaper than RDS?**
A: No. For workloads with heavy scans, unpredictable access patterns, or complex queries, DynamoDB costs can spike higher than a well-tuned RDS instance.

**Q95. Does DynamoDB support triggers like traditional SQL databases (BEFORE/AFTER INSERT)?**
A: Not natively. It offers Streams + Lambda as an alternative, but this is asynchronous, not a true synchronous database trigger.

**Q96. Can you run complex aggregate queries (like SUM, AVG, GROUP BY) natively in DynamoDB?**
A: No. DynamoDB isn't designed for aggregations. You'd typically export data to tools like Athena, Redshift, or use DynamoDB Streams + Lambda to maintain running aggregates.

**Q97. Is Scan operation ever a good choice?**
A: Rarely, but yes — for small tables, one-time admin/reporting tasks, or infrequent batch jobs where performance isn't critical.

**Q98. If you don't know your access patterns yet, should you start building your DynamoDB table?**
A: No — this is a common mistake. Unlike SQL, DynamoDB modeling depends heavily on knowing your query patterns first, or you'll need painful redesigns later.

**Q99. Can two applications reliably use auto-generated timestamps as a unique sort key without collision risk?**
A: Not safely — two writes can get the same timestamp. It's better to add a unique identifier (like a UUID) alongside the timestamp.

**Q100. Is it true that DynamoDB automatically prevents all race conditions?**
A: False. Basic writes can overwrite each other silently. You must explicitly use conditional writes or transactions to prevent race conditions.

---

### Quick Tip for Interviews
When asked "negative" or "tricky" questions (Q91–Q100 style), interviewers are testing whether you understand DynamoDB's **limitations**, not just its features. Always pair a strength with an honest trade-off — that shows real hands-on experience rather than memorized facts.