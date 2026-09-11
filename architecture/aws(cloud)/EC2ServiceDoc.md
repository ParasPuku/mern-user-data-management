# Top 100 AWS EC2 Interview Questions & Answers
*(Simple, plain-English explanations — including tricky/negative questions)*

---

## Section 1: EC2 Basics (Q1–Q15)

**1. What is EC2?**
EC2 (Elastic Compute Cloud) is a virtual server in AWS. Instead of buying a physical computer, you rent a computer in the cloud and pay for what you use.

**2. What does "Elastic" mean in EC2?**
It means you can easily scale up or down — add more instances or resize them — based on your needs.

**3. What is an EC2 instance?**
A single virtual server created from EC2. Think of it as one "computer" running in AWS.

**4. What is an AMI?**
Amazon Machine Image — a template that contains the OS, software, and settings used to launch an EC2 instance. It's like a "starter pack" for your server.

**5. What is an instance type?**
It defines the hardware (CPU, memory, storage, network) of your instance — e.g., t2.micro, m5.large.

**6. What are the main EC2 instance families?**
- **T/M** – General purpose
- **C** – Compute optimized
- **R/X** – Memory optimized
- **I/D** – Storage optimized
- **P/G** – GPU/accelerated computing

**7. What is a key pair in EC2?**
A set of public/private keys used to securely log in to an instance (SSH for Linux, RDP password decryption for Windows).

**8. Can you SSH into an instance without a key pair?**
No, not by default — unless you set a password manually after using another access method (like Session Manager) or use EC2 Instance Connect.

**9. What is the default username for Amazon Linux/Ubuntu instances?**
Amazon Linux: `ec2-user`, Ubuntu: `ubuntu`.

**10. What is User Data in EC2?**
A script you attach at launch time that runs automatically once (e.g., to install software) when the instance boots.

**11. What is instance metadata?**
Data about the instance itself (IP, instance ID, region, etc.), accessible from within the instance via a special local URL (`169.254.169.254`).

**12. What are EC2 instance states?**
Pending → Running → Stopping → Stopped → Shutting-down → Terminated.

**13. What's the difference between "Stop" and "Terminate"?**
- **Stop**: Instance shuts down but you can start it again later; EBS data stays intact; you stop paying for compute but still pay for storage.
- **Terminate**: Instance is permanently deleted; root EBS volume is deleted by default (unless configured otherwise).

**14. Does a stopped instance keep its public IP?**
No — unless it's using an Elastic IP. A normal public IP changes when you stop and start again.

**15. What happens to instance store data when you stop an instance?**
It is lost. Instance store (ephemeral storage) is only tied to the instance's running lifecycle.

---

## Section 2: Pricing Models (Q16–Q25)

**16. What are the EC2 pricing options?**
On-Demand, Reserved Instances, Spot Instances, Savings Plans, Dedicated Hosts.

**17. What is an On-Demand instance?**
Pay by the hour/second with no long-term commitment. Most flexible, most expensive.

**18. What is a Reserved Instance (RI)?**
You commit to using an instance for 1 or 3 years in exchange for a big discount.

**19. What is a Spot Instance?**
Spare EC2 capacity sold at a steep discount (up to 90% off), but AWS can reclaim it anytime with short notice.

**20. When should you NOT use Spot Instances?**
For critical, always-on workloads (like production databases) — because they can be terminated by AWS at any time.

**21. What is a Savings Plan?**
A pricing model where you commit to a certain $/hour of usage for 1–3 years in exchange for lower rates, more flexible than RIs.

**22. What is a Dedicated Host?**
A physical server fully dedicated to you — useful for licensing needs (e.g., bring-your-own-license software) or compliance.

**23. What's the difference between Dedicated Host and Dedicated Instance?**
- **Dedicated Host**: You get the whole physical server, visibility into sockets/cores.
- **Dedicated Instance**: Runs on hardware dedicated to you, but you don't control the actual server.

**24. Is EC2 pricing the same in every region?**
No, pricing varies by region.

**25. Do you pay for a stopped instance?**
You don't pay for compute, but you still pay for attached EBS storage.

---

## Section 3: Storage (Q26–Q40)

**26. What is EBS?**
Elastic Block Store — persistent block-level storage that attaches to EC2 instances, like a virtual hard drive.

**27. What is Instance Store?**
Temporary storage physically attached to the host machine — very fast, but data is lost when the instance stops or terminates.

**28. Difference between EBS and Instance Store?**
EBS = persistent, network-attached, survives stop/restart. Instance Store = temporary, physically attached, data lost on stop.

**29. What EBS volume types exist?**
gp2/gp3 (general purpose SSD), io1/io2 (provisioned IOPS SSD), st1 (throughput HDD), sc1 (cold HDD).

**30. Can one EBS volume be attached to multiple instances?**
Generally no — except **io1/io2 Multi-Attach** volumes, which can attach to multiple instances in the same AZ.

**31. What is an EBS snapshot?**
A point-in-time backup of an EBS volume, stored in S3.

**32. Are EBS snapshots incremental or full?**
Incremental — only changed blocks since the last snapshot are saved (though it looks like a full snapshot to you).

**33. Can you resize an EBS volume while it's attached and running?**
Yes, EBS supports online volume modification (size, type, IOPS) without downtime in most cases.

**34. What is the root volume?**
The volume that contains the OS, needed to boot the instance.

**35. By default, is the root EBS volume deleted on termination?**
Yes, by default "Delete on Termination" is enabled for root volumes (but can be turned off).

**36. What is EFS and how is it different from EBS?**
EFS (Elastic File System) is a shared, scalable file storage that can be mounted by multiple instances simultaneously across AZs. EBS is block storage usually tied to one instance at a time.

**37. Can EBS volumes span multiple Availability Zones?**
No. An EBS volume lives in a single AZ and can only attach to instances in that same AZ.

**38. How do you move an EBS volume to another AZ?**
Take a snapshot, then create a new volume from that snapshot in the target AZ.

**39. What is the difference between gp3 and gp2?**
gp3 lets you provision IOPS and throughput independently of size and is cheaper; gp2's performance scales with volume size.

**40. Is EBS data encrypted by default?**
Not always by default (depends on account/region settings), but you can enable encryption at creation — and some accounts now have EBS encryption by default enabled.

---

## Section 4: Networking (Q41–Q55)

**41. What is a Security Group?**
A virtual firewall at the instance level that controls inbound/outbound traffic using allow rules only.

**42. Can Security Groups have "deny" rules?**
No — Security Groups only support **allow** rules. Everything not explicitly allowed is denied.

**43. What is a Network ACL (NACL)?**
A firewall at the subnet level in a VPC. Unlike Security Groups, NACLs support both allow AND deny rules.

**44. Security Group vs NACL — key difference?**
Security Group = stateful (return traffic automatically allowed), instance-level.
NACL = stateless (must explicitly allow both directions), subnet-level.

**45. What is an Elastic IP?**
A static public IPv4 address you can attach to an instance, which doesn't change even after stop/start.

**46. Do you pay for an Elastic IP?**
Yes, if it's NOT attached to a running instance, or if you have too many. Attached + in use is generally free (with recent pricing changes making even attached EIPs chargeable — worth double-checking current pricing).

**47. What is an ENI?**
Elastic Network Interface — a virtual network card that can be attached to an instance, allowing multiple IPs/network interfaces per instance.

**48. Can you attach multiple ENIs to one instance?**
Yes, depending on instance type limits.

**49. What is a VPC?**
Virtual Private Cloud — your own isolated network within AWS where you launch EC2 and other resources.

**50. What is a subnet?**
A smaller range of IP addresses within a VPC, tied to a specific Availability Zone.

**51. What's the difference between a public and private subnet?**
Public subnet has a route to an Internet Gateway (direct internet access). Private subnet does not.

**52. How does a private subnet instance access the internet then?**
Via a NAT Gateway or NAT Instance placed in a public subnet.

**53. What is an Internet Gateway?**
A VPC component that allows resources in public subnets to communicate with the internet.

**54. What is the default number of Security Groups an instance can have?**
Up to 5 per network interface by default (can be increased via AWS support).

**55. Can an EC2 instance have no public IP but still be reached from the internet?**
Yes — via a Load Balancer, NAT Gateway (outbound only), or a Bastion Host with port forwarding — but not directly without a public/Elastic IP.

---

## Section 5: AMI, Auto Scaling & Load Balancing (Q56–Q70)

**56. How do you create a custom AMI?**
Configure an instance the way you want, then choose "Create Image" — AWS packages the current state as a reusable AMI.

**57. Are AMIs region-specific?**
Yes. An AMI created in one region isn't automatically available in another — you must copy it.

**58. What is Auto Scaling in EC2?**
A feature that automatically adds or removes EC2 instances based on demand (like CPU usage or custom metrics).

**59. What is a Launch Template/Launch Configuration?**
A blueprint (instance type, AMI, key pair, security group, etc.) used by Auto Scaling to launch new instances. Launch Templates are the newer, more flexible version.

**60. What is an Auto Scaling Group (ASG)?**
A logical group of EC2 instances managed together with defined min, max, and desired capacity.

**61. What is a Load Balancer used for?**
It distributes incoming traffic across multiple EC2 instances for better availability and fault tolerance.

**62. What types of Load Balancers does AWS offer?**
Application Load Balancer (ALB – HTTP/HTTPS, Layer 7), Network Load Balancer (NLB – TCP/UDP, Layer 4), Gateway Load Balancer (GLB).

**63. What is a health check in a Load Balancer?**
A periodic check to see if an instance is healthy; unhealthy instances stop receiving traffic.

**64. What is the difference between horizontal and vertical scaling?**
Horizontal = adding more instances. Vertical = making an existing instance bigger (more CPU/RAM).

**65. Does EC2 Auto Scaling do vertical scaling?**
No — EC2 Auto Scaling only does horizontal scaling (adds/removes instances).

**66. What is a placement group?**
A logical grouping of instances to control how they're placed on underlying hardware — Cluster (low latency, same rack), Spread (max separation), Partition (grouped for big distributed systems).

**67. What is EC2 Instance Connect?**
A way to SSH into an instance via the browser/console without needing to manage your own key pair setup permanently.

**68. What is a Bastion Host?**
A hardened EC2 instance in a public subnet used as a secure gateway to access instances in private subnets.

**69. What is the use of tags in EC2?**
Key-value labels for organizing, filtering, and managing cost allocation of resources.

**70. What is an IAM Role for EC2 used for?**
It gives the instance permissions to call other AWS services (like S3) securely, without hardcoding credentials.

---

## Section 6: Monitoring & Troubleshooting (Q71–Q80)

**71. What is CloudWatch used for in EC2?**
Monitoring metrics like CPU utilization, network I/O, disk I/O, and setting alarms.

**72. Does CloudWatch track memory usage by default?**
No — memory and disk space usage need a custom CloudWatch agent installed; they're not tracked out-of-the-box.

**73. What is the default monitoring interval in CloudWatch (Basic Monitoring)?**
5 minutes. Detailed monitoring reduces this to 1 minute (extra cost).

**74. How do you troubleshoot an EC2 instance that fails a status check?**
Check System Status Check (AWS hardware/network issue) vs Instance Status Check (OS-level issue) separately in the console, then reboot, review logs, or stop/start (moves instance to new hardware).

**75. Why would "Stop and Start" fix a hardware issue but "Reboot" wouldn't?**
Reboot keeps the instance on the same physical host. Stop/Start moves it to a different physical host, fixing hardware-level problems.

**76. How can you view system logs of an EC2 instance without logging in?**
Using "Get System Log" in the console (Actions → Monitor and troubleshoot → Get system log).

**77. What is EC2 Serial Console used for?**
Direct low-level access to troubleshoot boot/network/OS issues, even if SSH/RDP isn't working.

**78. How do you check disk space is full and instance became unresponsive — what would you do?**
Detach the EBS root volume, attach it to another instance as a secondary volume, clean up space, then reattach as root.

**79. Why might an instance be unreachable via SSH even though it's "running"?**
Common causes: Security Group not allowing port 22, wrong key pair, NACL blocking traffic, OS-level firewall, or instance has no public IP/route to internet.

**80. What tool helps automate patching and command execution on EC2 without SSH?**
AWS Systems Manager (SSM) — specifically Session Manager and Run Command.

---

## Section 7: "Negative" / Tricky / Scenario-Based Questions (Q81–Q100)

**81. Can you change the instance type of a running instance without stopping it?**
No — you must stop the instance first, change the instance type, then start it again.

**82. If you terminate an instance, can you recover it?**
No, termination is permanent. You cannot restart a terminated instance — you'd need to launch a new one (from an AMI/snapshot if you have one).

**83. Does stopping an EC2 instance stop billing completely?**
No — you stop paying for compute (the instance itself), but you still pay for any attached EBS volumes and Elastic IPs not in use.

**84. Can two EC2 instances share the same Elastic IP at the same time?**
No, an Elastic IP can only be attached to one instance (or network interface) at a time.

**85. Will an EC2 instance automatically get a new public IP after a reboot?**
No — a reboot (not stop/start) keeps the same public IP. Only stop/start changes it (unless using Elastic IP).

**86. If your Security Group blocks all inbound traffic, can the instance still make outbound requests?**
By default, Security Groups allow all outbound traffic unless you specifically restrict it — so yes, outbound can still work even if inbound is blocked.

**87. Is it true that Spot Instances are always cheaper than Reserved Instances?**
Not always guaranteed — Spot pricing fluctuates with demand, and while usually cheaper, it can spike close to On-Demand pricing during high demand.

**88. Can you SSH into an EC2 instance using its private IP from your home laptop?**
No, not directly — private IPs are only reachable within the VPC (or via VPN/Direct Connect/Bastion Host), not from the public internet.

**89. If an EBS volume is encrypted, can you attach it to any instance type?**
No — some older instance types don't support encrypted EBS volumes. Check instance type compatibility.

**90. Does deleting a Security Group delete the instances using it?**
No — but you can't delete a Security Group that's still attached to an active instance/ENI; you'd need to detach it first.

**91. If Auto Scaling min/max/desired = 2, and you manually terminate one instance, what happens?**
Auto Scaling detects the drop below desired capacity and automatically launches a replacement instance.

**92. Can EC2 instances in different VPCs communicate directly by default?**
No — by default, VPCs are isolated. You'd need VPC Peering, Transit Gateway, or a VPN connection.

**93. Is it true that a public subnet automatically gives an instance a public IP?**
No — an instance only gets a public IP if "Auto-assign Public IP" is enabled at launch, even if it's in a public subnet.

**94. If you resize an EBS volume, does the OS/filesystem automatically use the new space?**
No — you must manually extend the partition and filesystem inside the OS after resizing the volume.

**95. Can a t2/t3 "burstable" instance sustain 100% CPU indefinitely?**
Not without cost/limitation — burstable instances use CPU credits; sustained high usage without "Unlimited mode" can throttle performance once credits run out.

**96. Is EC2 inherently highly available across AZs by default?**
No — a single EC2 instance lives in one AZ. High availability requires deploying across multiple AZs (e.g., with Auto Scaling + Load Balancer).

**97. If you delete a snapshot, does it delete the EBS volume it was made from?**
No — snapshots and volumes are independent; deleting one doesn't affect the other.

**98. Can you attach an EBS volume from one AZ to an instance in a different AZ?**
No — EBS volumes are AZ-specific. You must snapshot and recreate the volume in the target AZ.

**99. Does an IAM role attached to an EC2 instance require access keys stored on the instance?**
No — that's the whole point of IAM roles: temporary credentials are automatically provided, so you should never hardcode access keys on an instance.

**100. True or False: On-Demand pricing guarantees the instance will never be interrupted.**
Mostly true for normal operation, but not absolute — AWS can still retire/replace an instance due to underlying hardware failure (rare), unlike Spot which can be reclaimed anytime by design.

---

*Tip for interviews: When answering "negative" or tricky questions, always explain the exception or "why," not just yes/no — interviewers are testing whether you understand the underlying behavior, not just memorized facts.*