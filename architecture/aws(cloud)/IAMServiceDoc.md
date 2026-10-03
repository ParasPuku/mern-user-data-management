# Top 100 AWS IAM Interview Questions & Answers

*Simple, beginner-friendly explanations with clear examples.*

> IAM means **Identity and Access Management**. Its job is to answer two questions: **who is making an AWS request?** and **are they allowed to perform that action?**

---

## Section 1: IAM Basics (Q1–Q15)

**Q1. What is AWS IAM?**  
AWS Identity and Access Management (IAM) is the AWS service used to control access to AWS resources. It lets you create identities and permissions.  
**Example:** Give a developer permission to view EC2 instances but not delete them.

**Q2. Is IAM a regional service?**  
IAM is a global service, so IAM users, roles, and policies are available across the AWS account. Many AWS resources they control, such as EC2 instances, are regional.

**Q3. What does IAM control?**  
IAM controls authentication and authorization for AWS Console, CLI, SDK, and API requests.  
**Example:** A policy can allow `s3:GetObject` on one bucket and deny it on every other bucket.

**Q4. What is authentication in IAM?**  
Authentication proves who is making a request. It can use a password, MFA device, access key, temporary credentials, or an external identity provider.

**Q5. What is authorization in IAM?**  
Authorization decides whether an authenticated identity can do a specific action on a resource. IAM checks the relevant policies before AWS allows or denies the request.

**Q6. What is a principal?**  
A principal is the identity making an AWS request. It can be an IAM user, an IAM role session, an AWS service, an AWS account, or a federated identity.  
**Example:** An EC2 instance using a role is a principal when it reads from S3.

**Q7. What is the AWS account root user?**  
The root user is the original account owner identity, created when the AWS account is opened. It has very broad control of the account.

**Q8. Why should you avoid using the root user every day?**  
If root credentials are stolen, an attacker has maximum control. Use the root user only for tasks that specifically require it, then sign out. Protect it with MFA and do not create root access keys.

**Q9. What are IAM identities?**  
The main IAM identities are users, groups, and roles. Users represent a long-term identity, groups organize users, and roles provide temporary credentials.

**Q10. What is an IAM user?**  
An IAM user is an identity inside one AWS account. It can have console access, programmatic access, or both.  
**Example:** A legacy automation script might use an IAM user access key, although a role is usually safer.

**Q11. What is an IAM group?**  
An IAM group is a collection of IAM users. Attach a policy to the group and every user in it receives that permission.  
**Example:** Put Alice and Ravi in a `Developers` group that can read CloudWatch logs.

**Q12. Can an IAM group contain another IAM group?**  
No. IAM groups cannot be nested. A user can belong to multiple groups.

**Q13. What is an IAM role?**  
An IAM role is an AWS identity with permissions, but it does not have a permanent password or access key. A trusted person, service, or external identity assumes it and receives temporary credentials.

**Q14. What is an IAM policy?**  
An IAM policy is a JSON document that defines permissions. It says which actions are allowed or denied on which resources, and under what conditions.

**Q15. What is least privilege?**  
Least privilege means granting only the permissions needed for a task, no more.  
**Example:** Allow `s3:GetObject` for one application bucket instead of `s3:*` on every bucket.

---

## Section 2: Users, Groups, Credentials, and Roles (Q16–Q30)

**Q16. When should you use an IAM user?**  
Use IAM users only when long-term credentials are truly required, such as a legacy system that cannot use federation or roles. For human access, AWS recommends federation through IAM Identity Center; for workloads, use IAM roles.

**Q17. When should you use an IAM role?**  
Use a role when an AWS service, application, user, or external account needs temporary access.  
**Example:** Give a Lambda function a role that permits it to write logs to CloudWatch.

**Q18. What is the difference between a user and a role?**  
A user is a long-term identity in one account. A role is assumed when needed and gives short-lived credentials. Roles are safer for applications because there is no access key stored in code.

**Q19. What is an access key?**  
An access key consists of an access key ID and secret access key. Programs use it to sign AWS CLI, SDK, and API requests. Treat the secret key like a password.

**Q20. What is the difference between a console password and an access key?**  
A console password is for signing into the AWS Management Console. An access key is for programmatic access through the CLI, SDK, or API. They are separate credentials.

**Q21. How many active access keys should an IAM user normally have?**  
Keep as few as possible—ideally none for people and no more than needed for a controlled rotation. Two active keys can temporarily help rotate a key without downtime.

**Q22. What should you do if an access key is exposed?**  
Deactivate or delete it immediately, identify where it was used, create a replacement only if necessary, and check CloudTrail for suspicious activity. Never commit keys to Git.

**Q23. What is MFA?**  
Multi-factor authentication requires something extra in addition to a password, such as an authenticator-app code, hardware key, or security key. It makes stolen passwords much less useful.

**Q24. Where should MFA be enabled?**  
Enable MFA for the root user and every human administrator. Require it for normal users or federated users where possible.

**Q25. What is a role trust policy?**  
A trust policy defines **who can assume a role**. It is attached directly to the role.  
**Example:** A trust policy can allow the EC2 service to assume an `EC2ReadS3Role`.

**Q26. What is a role permissions policy?**  
A role permissions policy defines **what the role can do after it is assumed**.  
**Example:** It can allow `s3:GetObject` on files in one bucket.

**Q27. What is the difference between a trust policy and a permissions policy?**  
Trust policy: who may use the role. Permissions policy: what that role can do. A role needs both parts to be useful.

**Q28. What is an instance profile?**  
An instance profile is the container used to attach an IAM role to an EC2 instance. Programs on the instance then obtain temporary credentials from instance metadata instead of storing access keys.

**Q29. What is a service role?**  
A service role is a role assumed by an AWS service to perform work for you.  
**Example:** AWS Lambda assumes its execution role when the function runs.

**Q30. What is a service-linked role?**  
A service-linked role is a special role predefined by an AWS service. The service manages its trust relationship and uses it to perform required actions. Do not edit or delete one unless you understand the service impact.

---

## Section 3: IAM Policies and JSON Structure (Q31–Q48)

**Q31. What are the main parts of an IAM policy?**  
A policy normally has `Version` and one or more `Statement` objects. Each statement commonly includes `Effect`, `Action`, `Resource`, and optionally `Condition`.

**Q32. What does `Effect` mean in a policy?**  
`Effect` is either `Allow` or `Deny`. An explicit `Deny` wins over any `Allow`.

**Q33. What does `Action` mean in a policy?**  
`Action` is the AWS API operation that is allowed or denied.  
**Example:** `ec2:DescribeInstances` lets someone list EC2 instances.

**Q34. What does `Resource` mean in a policy?**  
`Resource` identifies what the action applies to, usually through an ARN.  
**Example:** `arn:aws:s3:::company-reports/*` means every object in the `company-reports` bucket.

**Q35. What is an ARN?**  
An Amazon Resource Name is a unique identifier for an AWS resource.  
**Example:** `arn:aws:iam::123456789012:role/ReadOnlyRole` identifies one role in one account.

**Q36. What is a basic IAM policy example?**  
This policy allows reading objects from one S3 bucket:

```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::company-reports/*"
  }]
}
```

**Q37. What is a managed policy?**  
A managed policy is a reusable standalone policy. You attach it to users, groups, or roles.

**Q38. What is an AWS managed policy?**  
An AWS managed policy is created and maintained by AWS. It is useful for getting started, but AWS can update it, so review its permissions before using it in sensitive production roles.

**Q39. What is a customer managed policy?**  
A customer managed policy is created and maintained by your organization. It is reusable and gives you full control over permissions and versions.

**Q40. What is an inline policy?**  
An inline policy is embedded directly in one user, group, or role. It has a one-to-one relationship with that identity and is deleted when that identity is deleted.

**Q41. When should you use managed policies versus inline policies?**  
Use customer managed policies when permissions must be reused and reviewed. Use an inline policy only for a special permission that must belong to exactly one identity.

**Q42. What is an identity-based policy?**  
An identity-based policy is attached to a user, group, or role. It states what that identity is allowed or denied from doing.

**Q43. What is a resource-based policy?**  
A resource-based policy is attached to a resource and states who can access it.  
**Example:** An S3 bucket policy can allow a role from another AWS account to read a bucket.

**Q44. Which IAM policy types can include a `Principal` element?**  
Resource-based policies and role trust policies use `Principal` to name who receives access or who may assume a role. Identity-based policies normally do not include `Principal` because they are already attached to an identity.

**Q45. What is a policy condition?**  
A condition adds rules to a permission.  
**Example:** Allow access only when MFA is present, only from an approved IP range, or only in a selected AWS Region.

**Q46. Give an MFA condition example.**  
This denies most actions when the caller has not used MFA:

```json
{
  "Effect": "Deny",
  "Action": "*",
  "Resource": "*",
  "Condition": {
    "BoolIfExists": { "aws:MultiFactorAuthPresent": "false" }
  }
}
```

Use tested AWS examples and exclude the actions needed to set up MFA; a broad deny can otherwise lock out a user.

**Q47. What do wildcard characters mean in IAM policies?**  
`*` matches many values.  
**Example:** `s3:Get*` matches S3 actions starting with `Get`. Use wildcards carefully because they can grant more access than expected.

**Q48. What is policy versioning?**  
Customer managed policies can keep up to five versions. One is the default version used for permission checks, so you can roll back after a bad policy change.

---

## Section 4: How IAM Evaluates Permissions (Q49–Q60)

**Q49. What is an implicit deny?**  
Everything starts denied by default. If no applicable policy explicitly allows an action, AWS denies it; this is an implicit deny.

**Q50. What is an explicit deny?**  
An explicit deny is a matching `Deny` statement in a policy. It overrides an allow.  
**Example:** A policy can allow S3 access generally but explicitly deny deleting a production bucket.

**Q51. What is the simple IAM evaluation order?**  
AWS authenticates the caller, gathers policies that apply, looks for an explicit deny, and then looks for a valid allow. If it finds no allow, the request is denied.

**Q52. Does an explicit deny override an explicit allow?**  
Yes. One matching explicit deny wins, even if another policy allows the same action.

**Q53. How do identity-based and resource-based policies work together?**  
For many same-account requests, an allow in either applicable policy can grant access. An explicit deny in either policy blocks access. Cross-account access usually needs a policy on both the caller side and resource side.

**Q54. What is a permissions boundary?**  
A permissions boundary is a managed policy that sets the maximum permissions an IAM user or role can receive. It does not grant permissions by itself.

**Q55. Give a permissions-boundary example.**  
Developers can be allowed to create roles, but the boundary can limit every created role to approved services and prevent IAM administration. This enables delegation without giving unlimited power.

**Q56. What is a session policy?**  
A session policy is an optional policy passed when temporary credentials are created with AWS STS. It further limits that particular role or federated-user session.

**Q57. What is a Service Control Policy (SCP)?**  
An SCP is an AWS Organizations policy that sets a maximum permission guardrail for member accounts or organizational units. It does not grant permissions on its own.

**Q58. What is the difference between an SCP and a permissions boundary?**  
An SCP limits the accounts in an AWS Organization. A permissions boundary limits one IAM user or role within an account. Both are guardrails, not permission grants.

**Q59. What is a Resource Control Policy (RCP)?**  
An RCP is an AWS Organizations policy that sets maximum permissions for supported resources in member accounts. It is an advanced organization-level resource guardrail; check current service support before using it.

**Q60. What is the effective permission idea?**  
A request needs a matching allow and must stay within every applicable limit, such as an SCP, permissions boundary, or session policy. Any matching explicit deny blocks it.

---

## Section 5: Temporary Credentials, STS, and Federation (Q61–Q72)

**Q61. What is AWS STS?**  
AWS Security Token Service (STS) creates temporary credentials. The credentials include an access key ID, secret access key, and session token.

**Q62. Why are temporary credentials safer than long-term access keys?**  
They expire automatically and do not need to be stored in source code or configuration forever. If exposed, their useful lifetime is limited.

**Q63. What is `AssumeRole`?**  
`sts:AssumeRole` lets an approved principal temporarily become a role.  
**Example:** A developer signs in to a central account, then assumes a `ProductionReadOnly` role in the production account.

**Q64. What permissions are needed to assume a role?**  
The caller needs permission to call `sts:AssumeRole`, and the target role trust policy must trust that caller or its account. Both sides matter.

**Q65. What is cross-account role access?**  
It lets an identity in Account A assume a role in Account B. It is safer than sharing long-term access keys between accounts.

**Q66. What is the external ID in a trust policy?**  
An external ID is a value a third party must provide when assuming a role. It helps prevent the confused-deputy problem when a vendor serves many customers.

**Q67. What is role chaining?**  
Role chaining means assuming a role using credentials that already came from another assumed role. It adds complexity and has session-duration limits, so keep role paths simple.

**Q68. What is federation?**  
Federation lets people sign in to AWS using an existing identity provider instead of an IAM user.  
**Example:** Employees sign in with their company identity and receive temporary AWS credentials.

**Q69. What is IAM Identity Center?**  
IAM Identity Center is AWS’s recommended central access service for workforce users. It can connect to an identity provider and assign permission sets across multiple AWS accounts.

**Q70. What is a permission set in IAM Identity Center?**  
A permission set is a reusable set of permissions assigned to users or groups for an AWS account. Identity Center creates and manages the underlying roles in that account.

**Q71. What is OIDC in IAM?**  
OpenID Connect (OIDC) is an identity standard used to exchange identity tokens for temporary AWS credentials.  
**Example:** GitHub Actions can use OIDC to assume a deployment role without storing AWS access keys in GitHub secrets.

**Q72. What is SAML federation?**  
SAML federation lets an enterprise identity provider authenticate users and provide AWS access. It is commonly used with older corporate single sign-on systems.

---

## Section 6: IAM Roles for AWS Workloads (Q73–Q82)

**Q73. How does an EC2 instance get AWS permissions?**  
Attach an IAM role through an instance profile. Software on the instance retrieves temporary credentials automatically and uses the AWS SDK or CLI.

**Q74. How does Lambda get AWS permissions?**  
Assign a Lambda execution role.  
**Example:** A function that writes to DynamoDB needs the action `dynamodb:PutItem` on the correct table ARN.

**Q75. How does ECS get AWS permissions?**  
ECS commonly uses an execution role to pull images and send logs, plus a task role for the application code inside the container. Keep these roles separate.

**Q76. How does EKS workload access AWS services safely?**  
Use a Kubernetes service account associated with an IAM role through an OIDC provider, often called IRSA. The pod gets short-lived AWS credentials without sharing node credentials.

**Q77. Why should you not put AWS access keys in code or a Docker image?**  
Keys can leak through Git, container registries, logs, backups, or screenshots. Use a role and temporary credentials instead.

**Q78. What is `iam:PassRole`?**  
`iam:PassRole` lets a principal tell an AWS service to use a role.  
**Example:** A developer creating a Lambda function needs permission to pass that function’s execution role to Lambda.

**Q79. Why is `iam:PassRole` sensitive?**  
If someone can pass a highly privileged role to a service they control, they can gain that role’s power. Limit `iam:PassRole` to specific role ARNs and specific services.

**Q80. What is the confused-deputy problem?**  
It happens when a service with broad permissions is tricked into acting for the wrong customer or resource. Use conditions such as `aws:SourceAccount`, `aws:SourceArn`, and external IDs where AWS recommends them.

**Q81. What are `aws:SourceArn` and `aws:SourceAccount` used for?**  
They restrict a service-to-service request to a known AWS resource or account.  
**Example:** An S3 bucket policy can allow a specific CloudTrail trail to write logs, rather than every CloudTrail trail.

**Q82. What is AWS Roles Anywhere?**  
IAM Roles Anywhere lets workloads outside AWS use X.509 certificates to receive temporary AWS credentials for an IAM role. It is useful for on-premises servers without long-term AWS keys.

---

## Section 7: IAM Security and Best Practices (Q83–Q91)

**Q83. What are the most important IAM best practices?**  
Protect root, require MFA, use federation for people, use roles for workloads, apply least privilege, rotate or remove long-term keys, and review unused access regularly.

**Q84. What is the safest way for a human administrator to access AWS?**  
Use federation or IAM Identity Center with MFA, then assume a least-privilege administrative role only when needed. Avoid daily root-user use and shared IAM users.

**Q85. What is the safest way for an application to access AWS?**  
Give the workload an IAM role.  
**Example:** Attach a task role to ECS or an execution role to Lambda instead of setting `AWS_ACCESS_KEY_ID` in environment variables.

**Q86. What is ABAC?**  
Attribute-based access control (ABAC) uses tags as attributes in policies.  
**Example:** A policy can allow a developer to manage EC2 instances only when the instance’s `Project` tag matches the developer’s `Project` principal tag.

**Q87. What is RBAC?**  
Role-based access control (RBAC) grants access based on a job role.  
**Example:** A `ReadOnly` group can view resources, while a `Billing` role can view billing data.

**Q88. When should you choose ABAC versus RBAC?**  
Use RBAC when job roles are stable and simple. Use ABAC when many projects, teams, or resources need scalable tag-based rules. Many organizations use both.

**Q89. How can you enforce MFA with IAM?**  
Use an IAM policy condition that checks `aws:MultiFactorAuthPresent`. Test carefully, keep MFA setup actions available, and remember that workload roles normally do not use human MFA.

**Q90. What is a strong password policy?**  
It requires a sensible minimum length, complexity appropriate to the organization, password reuse prevention, and expiration rules only where required by policy. MFA is more important than forcing frequent predictable password changes.

**Q91. How should secrets be stored for applications?**  
Use AWS Secrets Manager or Systems Manager Parameter Store, protected by IAM and KMS. Do not store secrets in source code, user data, container images, or plain-text environment files.

---

## Section 8: Monitoring, Analysis, and Governance (Q92–Q96)

**Q92. What is IAM Access Analyzer?**  
IAM Access Analyzer helps identify resource access outside the intended zone of trust, such as public or cross-account S3 bucket access. It can also validate policies and help generate least-privilege policies from activity.

**Q93. What is the IAM Policy Simulator?**  
The Policy Simulator tests whether a selected user, group, or role would be allowed to perform actions. It is useful before deploying a policy change, but test the real workflow too.

**Q94. What is the IAM credential report?**  
The credential report is an account-wide CSV report about IAM users and their credentials, such as password status, MFA status, and access-key age. Use it to find risky or unused credentials.

**Q95. What is access advisor or service last accessed data?**  
It shows which AWS services an IAM identity has used and when. It helps remove permissions that are no longer needed, but confirm usage patterns before deleting access.

**Q96. How does CloudTrail help with IAM?**  
CloudTrail records AWS API activity. Use it to investigate who changed a policy, who assumed a role, or which principal made a denied request.

---

## Section 9: Troubleshooting and Scenario Questions (Q97–Q100)

**Q97. A user has an Allow policy but still receives AccessDenied. What should you check?**  
Check the exact action and resource ARN, explicit denies, the role trust policy, permissions boundary, session policy, SCP/RCP, resource policy, Region conditions, and KMS permissions if encryption is involved. CloudTrail and the full error message help identify the blocking layer.

**Q98. Why can a user list an S3 bucket but not download an object?**  
Listing a bucket requires `s3:ListBucket` on the bucket ARN. Downloading needs `s3:GetObject` on the object ARN ending in `/*`. These are different actions and resources.

**Q99. How do you give a role in another account read-only access to an S3 bucket?**  
Create or use a role in the external account with an identity policy allowing the needed S3 actions. Add a bucket policy that allows that role ARN, keep Block Public Access enabled, and include KMS key permissions if the objects use a customer-managed KMS key.

**Q100. A developer needs to deploy a Lambda function but must not become an administrator. How would you design access?**  
Allow only the required Lambda, CloudWatch Logs, and deployment actions for that application. Allow `iam:PassRole` only for a narrowly scoped Lambda execution role, attach a permissions boundary to roles the developer can create, and use an SCP for account-level guardrails.

---

## Quick interview checklist

When answering IAM questions, explain the request in this order:

1. **Principal:** Who is calling AWS?
2. **Authentication:** How did they prove their identity?
3. **Action and resource:** What API action is requested on which ARN?
4. **Policies:** Is there a matching allow?
5. **Guardrails:** Is an SCP, permissions boundary, session policy, or explicit deny blocking it?
6. **Security:** Could a short-lived role and least privilege make the design safer?

## Official AWS references

- [IAM User Guide](https://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html)
- [Policy evaluation logic](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)
- [IAM security best practices](https://docs.aws.amazon.com/IAM/latest/UserGuide/best-practices.html)
- [IAM JSON policy reference](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies.html)
