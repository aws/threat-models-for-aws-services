# Amazon Simple Queue Service (sqs) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Simple Queue Service (Amazon SQS) is a fully managed message queuing service. It helps you decouple and scale microservices, distributed systems, and serverless applications. Producers send messages to a queue, which stores them redundantly until consumers retrieve, process, and remove them. This lets components run independently, absorb traffic spikes, and keep working when other parts of a system are slow or unavailable.

14 threats and 12 mitigations across 2 resource types and 23 API operations. 12 of 38 mitigation goals are covered, implemented by 38 implementations.

Source service model: [sqs](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/sqs/service/2012-11-05/sqs-2012-11-05.json)

---

## Threat Summary

### [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.11](#threatsqsqueue11) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon SQS queue through its resource-based policy, may be able to cause that AWS service to interact with the queue using the principal's data or context. | [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.SQS.Queue.8](#mitigationsqsqueue8) |

### [Data exposure from missing encryption at rest](../potential-threats.md#data-exposure-from-missing-encryption-at-rest)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.5](#threatsqsqueue5) | IAM principal, with IAM permissions to create or modify an Amazon SQS queue, can create or modify the queue to not use encryption at rest. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SQS.Queue.1](#mitigationsqsqueue1), [Mitigation.SQS.Queue.4](#mitigationsqsqueue4) |

### [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.12](#threatsqsqueue12) | Threat actor, with network adjacency to the connection path between clients and an Amazon SQS queue that has not been configured to encrypt data in transit, can capture Amazon SQS queue network traffic and read data in transit that has not been encrypted. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.SQS.Queue.9](#mitigationsqsqueue9) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.1](#threatsqsqueue1) | IAM principal, with IAM permissions to create or modify an Amazon SQS queue, can encrypt the message bodies stored in the queue with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.SQS.Queue.4](#mitigationsqsqueue4) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.1](#threatsqs1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon SQS service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SQS.2](#mitigationsqs2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.9](#threatsqsqueue9) | Untrusted IAM principal, that has been granted access to my Amazon SQS queue through its resource-based policy, can use my Amazon SQS queue. | [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.SQS.Queue.7](#mitigationsqsqueue7) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.3](#threatsqsqueue3) | IAM principal, with IAM permissions to create or modify an Amazon SQS queue, can encrypt its message bodies with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SQS.Queue.4](#mitigationsqsqueue4) |

### [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.7](#threatsqsqueue7) | IAM principal, with IAM permissions on my Amazon SQS queue and access to an unexpected network, can interact with my queue from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.SQS.Queue.2](#mitigationsqsqueue2) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.2](#threatsqsqueue2) | IAM principal, with IAM permissions to create or modify an Amazon SQS queue, can configure the queue without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SQS.Queue.10](#mitigationsqsqueue10) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.2](#threatsqs2) | IAM principal, with IAM permissions on untrusted Amazon SQS resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SQS.1](#mitigationsqs1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.6](#threatsqsqueue6) | My IAM principal, with IAM permissions on an untrusted Amazon SQS queue, can interact with the untrusted queue, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SQS.Queue.3](#mitigationsqsqueue3) |

### [Unauthorized data access through AWS managed KMS key](../potential-threats.md#unauthorized-data-access-through-aws-managed-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.10](#threatsqsqueue10) | IAM principal, with unintended IAM permissions to read message bodies from an Amazon SQS queue that is encrypted with an AWS managed KMS key in the same account as the principal, can read message bodies in the queue. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SQS.Queue.4](#mitigationsqsqueue4) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.8](#threatsqsqueue8) | IAM principal, with unintended IAM permissions to read message bodies from an Amazon SQS queue that has not been encrypted at rest with a KMS customer managed key, can read plaintext message bodies in the Amazon SQS queue. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SQS.Queue.4](#mitigationsqsqueue4) |

### [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SQS.Queue.4](#threatsqsqueue4) | Threat actor, with a method for enumerating public Amazon SQS queues, or prior knowledge of an existing public Amazon SQS queue, can access an Amazon SQS queue that has been configured to allow public access. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.SQS.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon SQS service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SQS.2](#mitigationsqs2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon SQS is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make Amazon SQS API calls with its own credentials. That access enables transfer of data from your VPC to Amazon SQS queues in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:ReceiveMessage` | `$.QueueUrl` |
| `sqs:SendMessage` | `$.MessageBody`, `$.QueueUrl` |

### Threat.SQS.2

IAM principal, with IAM permissions on untrusted Amazon SQS resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SQS.1](#mitigationsqs1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon SQS API calls from your VPCs can target queues in another account. With permissions on such a queue, an IAM principal on your network can call `SendMessage` to place your data in it or `ReceiveMessage` to read data staged there.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:ReceiveMessage` | `$.QueueUrl` |
| `sqs:SendMessage` | `$.MessageBody`, `$.QueueUrl` |

### Threat.SQS.Queue.1

IAM principal, with IAM permissions to create or modify an Amazon SQS queue, can encrypt the message bodies stored in the queue with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or modify your Amazon SQS queue chooses the KMS key that encrypts its message bodies by setting `KmsMasterKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those message bodies unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

### Threat.SQS.Queue.2

IAM principal, with IAM permissions to create or modify an Amazon SQS queue, can configure the queue without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SQS.Queue.10](#mitigationsqsqueue10)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon SQS queue can omit the required tags, or remove them later with `UntagQueue`. A queue left without those tags still holds your message data and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |
| `sqs:CreateQueue` | `$.Tag` |
| `sqs:UntagQueue` | `$.TagKey[*]` |

### Threat.SQS.Queue.3

IAM principal, with IAM permissions to create or modify an Amazon SQS queue, can encrypt its message bodies with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon SQS queue chooses whether the AWS managed key protects its message bodies at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

### Threat.SQS.Queue.4

Threat actor, with a method for enumerating public Amazon SQS queues, or prior knowledge of an existing public Amazon SQS queue, can access an Amazon SQS queue that has been configured to allow public access.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1190](https://attack.mitre.org/techniques/T1190/)

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An Amazon SQS queue can be configured to allow public access through a resource-based policy that grants Amazon SQS actions to a wildcard principal. A threat actor with knowledge of such an Amazon SQS queue can then call operations such as `GetQueueUrl` to locate it, `ReceiveMessage` to read message bodies and attributes, and `SendMessage` to inject messages that your consumers may treat as trusted input.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:GetQueueUrl` | `$.QueueOwnerAWSAccountId` |
| `sqs:ReceiveMessage` | `$.AttributeName[*]`, `$.MaxNumberOfMessages`, `$.MessageAttributeName[*]` |
| `sqs:SendMessage` | `$.MessageAttribute`, `$.MessageBody` |
| `sqs:SendMessageBatch` | `$.SendMessageBatchRequestEntry[*].MessageBody` |

### Threat.SQS.Queue.5

IAM principal, with IAM permissions to create or modify an Amazon SQS queue, can create or modify the queue to not use encryption at rest.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SQS.Queue.1](#mitigationsqsqueue1), [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)

**Scoping** (for [Data exposure from missing encryption at rest](../potential-threats.md#data-exposure-from-missing-encryption-at-rest)): Encryption at rest is an optional setting on your Amazon SQS queue. An IAM principal with permissions to create or modify the queue can leave the message bodies it stores without encryption at rest.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

### Threat.SQS.Queue.6

My IAM principal, with IAM permissions on an untrusted Amazon SQS queue, can interact with the untrusted queue, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SQS.Queue.3](#mitigationsqsqueue3)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon SQS queue in an account outside your organization can grant your principals access through its resource-based policy. Your principals can then send your data to that queue with `SendMessage`, or receive its messages with `ReceiveMessage`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:ReceiveMessage` | `$.QueueUrl` |
| `sqs:SendMessage` | `$.MessageBody`, `$.QueueUrl` |

### Threat.SQS.Queue.7

IAM principal, with IAM permissions on my Amazon SQS queue and access to an unexpected network, can interact with my queue from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.SQS.Queue.2](#mitigationsqsqueue2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your queue through the Amazon SQS public Regional endpoints or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your queue can perform operations such as receiving or sending messages, reconfiguring or deleting the queue, or rewriting its resource-based policy from an unexpected network.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:DeleteQueue` | `$.QueueUrl` |
| `sqs:ReceiveMessage` | `$.QueueUrl` |
| `sqs:SendMessage` | `$.MessageBody` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

### Threat.SQS.Queue.8

IAM principal, with unintended IAM permissions to read message bodies from an Amazon SQS queue that has not been encrypted at rest with a KMS customer managed key, can read plaintext message bodies in the Amazon SQS queue.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Your queue's message bodies are encrypted by default under SQS owned encryption keys that you cannot audit, disable, or govern with a key policy. An IAM principal holding the permission to call `ReceiveMessage` can read those message bodies in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:ReceiveMessage` | `$.MaxNumberOfMessages`, `$.MessageAttributeName[*]`, `$.QueueUrl` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

### Threat.SQS.Queue.9

Untrusted IAM principal, that has been granted access to my Amazon SQS queue through its resource-based policy, can use my Amazon SQS queue.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1485](https://attack.mitre.org/techniques/T1485/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your Amazon SQS queue can grant permissions such as `sqs:ReceiveMessage`, `sqs:SendMessage`, and `sqs:PurgeQueue` to principals outside your organization. With its own credentials, such a principal can read your messages, send messages that your consumers process, or purge every message in the queue.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:PurgeQueue` | `$.QueueUrl` |
| `sqs:ReceiveMessage` | `$.MaxNumberOfMessages`, `$.MessageAttributeName` |
| `sqs:SendMessage` | `$.MessageBody` |

### Threat.SQS.Queue.10

IAM principal, with unintended IAM permissions to read message bodies from an Amazon SQS queue that is encrypted with an AWS managed KMS key in the same account as the principal, can read message bodies in the queue.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access through AWS managed KMS key](../potential-threats.md#unauthorized-data-access-through-aws-managed-kms-key)): Your Amazon SQS queue's message bodies can be encrypted with the AWS managed key `alias/aws/sqs`, whose key policy AWS establishes and you do not manage and which admits every same-account principal using the key through the service. A same-account IAM principal with unintended read permissions on the queue, such as `sqs:ReceiveMessage`, receives message bodies in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sqs:ReceiveMessage` | `$.QueueUrl` |

### Threat.SQS.Queue.11

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon SQS queue through its resource-based policy, may be able to cause that AWS service to interact with the queue using the principal's data or context.

**Impacts:** [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)

**Frameworks:** MITRE ATT&CK [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your Amazon SQS queue's resource-based policy can grant the `sqs:SendMessage` permission to an AWS service such as `s3.amazonaws.com` or `sns.amazonaws.com`. An untrusted IAM principal who can configure that service may cause it to send messages to your queue from events they trigger.

**Request parameters**

| Operation | Parameters |
|---|---|
| `eventbridge:PutTargets` | `$.Targets[*].Arn`, `$.Targets[*].DeadLetterConfig.Arn` |
| `s3:PutBucketNotificationConfiguration` | `$.NotificationConfiguration.QueueConfiguration[*].Queue` |
| `sns:Subscribe` | `$.Endpoint` |
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

### Threat.SQS.Queue.12

Threat actor, with network adjacency to the connection path between clients and an Amazon SQS queue that has not been configured to encrypt data in transit, can capture Amazon SQS queue network traffic and read data in transit that has not been encrypted.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)

**Frameworks:** MITRE ATT&CK [T1040](https://attack.mitre.org/techniques/T1040/)

**Protocols:** `HTTP`

**Scoping** (for [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)): When configured for HTTP, producers and consumers call operations such as `SendMessage`, `ReceiveMessage`, and `GetQueueAttributes` on your queue across their network path to a Regional or dual-stack endpoint. A network-adjacent threat actor can capture unencrypted HTTP traffic for those calls and read message bodies, message attributes, receipt handles, and queue attributes.

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.SQS.1

Amazon SQS service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.SQS.2](#threatsqs2)

**Implemented by:** [Implementation.SQS.1](#implementationsqs1), [Implementation.SQS.2](#implementationsqs2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon SQS API calls from your VPCs can target queues in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.SQS.2

Amazon SQS service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.SQS.1](#threatsqs1)

**Implemented by:** [Implementation.SQS.2](#implementationsqs2), [Implementation.SQS.3](#implementationsqs3)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon SQS API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.SQS.Queue.1

An Amazon SQS queue should have encryption at rest enabled

**Goal:** [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest)

**Addresses:** [Threat.SQS.Queue.5](#threatsqsqueue5)

**Implemented by:** [Implementation.SQS.Queue.1](#implementationsqsqueue1), [Implementation.SQS.Queue.2](#implementationsqsqueue2), [Implementation.SQS.Queue.3](#implementationsqsqueue3), [ManagedControl.SQS.Queue.1](#managedcontrolsqsqueue1)

**Scoping** (for [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest)): A new Amazon SQS queue has server-side encryption (SSE) enabled by default, and the `SqsManagedSseEnabled` and `KmsMasterKeyId` entries of `$.Attribute{key}` enable or disable it. Enabling it helps protect your stored message bodies.

**Configure via**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sqs:GetQueueAttributes` | `$.AttributeName[*]`, `$.QueueUrl` |

### Mitigation.SQS.Queue.2

An Amazon SQS queue should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.SQS.Queue.7](#threatsqsqueue7)

**Implemented by:** [Implementation.SQS.Queue.4](#implementationsqsqueue4), [Implementation.SQS.Queue.5](#implementationsqsqueue5), [Implementation.SQS.Queue.6](#implementationsqsqueue6), [Implementation.SQS.Queue.7](#implementationsqsqueue7), [ManagedControl.SQS.Queue.2](#managedcontrolsqsqueue2)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Amazon SQS API calls to your queue can originate from any network, including unexpected networks, and your queue policy can authorize those requests. A network perimeter helps you confirm that your queue can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sqs:GetQueueAttributes` | `$.AttributeName[*]`, `$.QueueUrl` |

### Mitigation.SQS.Queue.3

IAM principals should be restricted to accessing only trusted Amazon SQS queue resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.SQS.Queue.6](#threatsqsqueue6)

**Implemented by:** [Implementation.SQS.Queue.8](#implementationsqsqueue8)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on an Amazon SQS queue in another account can grant your principals access to send and receive messages. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `organizations:AttachPolicy` | `$.PolicyId`, `$.TargetId` |
| `organizations:CreatePolicy` | `$.Content`, `$.Type` |
| `organizations:UpdatePolicy` | `$.Content`, `$.PolicyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `organizations:DescribePolicy` | `$.PolicyId` |
| `organizations:ListPolicies` | `$.Filter` |
| `organizations:ListPoliciesForTarget` | `$.Filter`, `$.TargetId` |
| `organizations:ListTargetsForPolicy` | `$.PolicyId` |

### Mitigation.SQS.Queue.4

An Amazon SQS queue should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.SQS.Queue.1](#threatsqsqueue1), [Threat.SQS.Queue.3](#threatsqsqueue3), [Threat.SQS.Queue.5](#threatsqsqueue5), [Threat.SQS.Queue.8](#threatsqsqueue8), [Threat.SQS.Queue.10](#threatsqsqueue10)

**Implemented by:** [Implementation.SQS.Queue.2](#implementationsqsqueue2), [Implementation.SQS.Queue.9](#implementationsqsqueue9), [Implementation.SQS.Queue.10](#implementationsqsqueue10)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Server-side encryption with AWS KMS (SSE-KMS) encrypts each message body sent to your Amazon SQS queue with data keys protected by a KMS key. Using a customer managed key for this encryption gives you control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sqs:GetQueueAttributes` | `$.AttributeName[*]`, `$.QueueUrl` |

### Mitigation.SQS.Queue.5

An Amazon SQS queue's access policy should limit permissions to a subset of IAM principals, rather than granting access to all IAM principals

**Goal:** [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)

**Addresses:** [Threat.SQS.Queue.4](#threatsqsqueue4)

**Implemented by:** [Implementation.SQS.Queue.11](#implementationsqsqueue11), [Implementation.SQS.Queue.12](#implementationsqsqueue12), [Implementation.SQS.Queue.13](#implementationsqsqueue13), [Implementation.SQS.Queue.14](#implementationsqsqueue14), [Implementation.SQS.Queue.15](#implementationsqsqueue15), [ManagedControl.SQS.Queue.2](#managedcontrolsqsqueue2)

**Scoping** (for [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)): An Amazon SQS queue can carry its own access policy that names the IAM principals allowed to perform Amazon SQS actions. Requiring explicit principal definitions rather than wildcard principals helps prevent the queue from inadvertently being made public or accessible to unintended actors.

**Configure via**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sqs:GetQueueAttributes` | `$.AttributeName[*]`, `$.QueueUrl` |

### Mitigation.SQS.Queue.6

An Amazon SQS queue should not allow unauthenticated access through its resource-based policy

**Goal:** [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention)

**Addresses:** [Threat.SQS.Queue.4](#threatsqsqueue4)

**Implemented by:** [Implementation.SQS.Queue.1](#implementationsqsqueue1), [Implementation.SQS.Queue.12](#implementationsqsqueue12), [Implementation.SQS.Queue.13](#implementationsqsqueue13), [Implementation.SQS.Queue.14](#implementationsqsqueue14), [Implementation.SQS.Queue.15](#implementationsqsqueue15), [Implementation.SQS.Queue.16](#implementationsqsqueue16), [ManagedControl.SQS.Queue.2](#managedcontrolsqsqueue2)

**Scoping** (for [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention)): Calls to your queue can succeed without authentication when its resource-based policy grants Amazon SQS actions to all users, including anonymous users. Requiring authentication on that path helps prevent direct unauthenticated access to your queue.

**Configure via**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sqs:GetQueueAttributes` | `$.AttributeName[*]`, `$.QueueUrl` |

### Mitigation.SQS.Queue.7

An Amazon SQS queue should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.SQS.Queue.9](#threatsqsqueue9)

**Implemented by:** [Implementation.SQS.Queue.17](#implementationsqsqueue17), [Implementation.SQS.Queue.18](#implementationsqsqueue18), [Implementation.SQS.Queue.19](#implementationsqsqueue19), [Implementation.SQS.Queue.20](#implementationsqsqueue20), [Implementation.SQS.Queue.21](#implementationsqsqueue21), [ManagedControl.SQS.Queue.2](#managedcontrolsqsqueue2)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An Amazon SQS queue supports a resource-based policy (the queue policy) that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your queues to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `sqs:AddPermission` | `$.AWSAccountId`, `$.AWSAccountId[*]` |
| `sqs:CreateQueue` | `$.Attribute`, `$.Attribute{key}` |
| `sqs:RemovePermission` | `$.Label` |
| `sqs:SetQueueAttributes` | `$.Attribute`, `$.Attribute{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sqs:GetQueueAttributes` | `$.AttributeName`, `$.AttributeName[*]`, `$.QueueUrl` |

### Mitigation.SQS.Queue.8

An Amazon SQS queue should be accessed by an AWS service principal, such as the Amazon SNS service principal, only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.SQS.Queue.11](#threatsqsqueue11)

**Implemented by:** [Implementation.SQS.Queue.22](#implementationsqsqueue22), [Implementation.SQS.Queue.23](#implementationsqsqueue23), [Implementation.SQS.Queue.24](#implementationsqsqueue24), [Implementation.SQS.Queue.25](#implementationsqsqueue25), [Implementation.SQS.Queue.26](#implementationsqsqueue26)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your queue can grant an AWS service principal, such as the Amazon SNS service principal (`sns.amazonaws.com`), the `sqs:SendMessage` action. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sqs:GetQueueAttributes` | `$.AttributeName[*]`, `$.QueueUrl` |

### Mitigation.SQS.Queue.9

An Amazon SQS queue should be governed by a policy that requires all connections to be encrypted in transit

**Goal:** [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy)

**Addresses:** [Threat.SQS.Queue.12](#threatsqsqueue12)

**Implemented by:** [Implementation.SQS.Queue.5](#implementationsqsqueue5), [Implementation.SQS.Queue.6](#implementationsqsqueue6), [Implementation.SQS.Queue.27](#implementationsqsqueue27), [Implementation.SQS.Queue.28](#implementationsqsqueue28), [Implementation.SQS.Queue.29](#implementationsqsqueue29), [Implementation.SQS.Queue.30](#implementationsqsqueue30)

**Scoping** (for [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy)): Amazon SQS supports resource-based queue policies. Your queue accepts unencrypted HTTP requests only while server-side encryption, the default for new queues created over HTTPS, is off, but a resource-based policy can require encryption in transit.

**Configure via**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Attribute{key}` |
| `sqs:SetQueueAttributes` | `$.Attribute{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sqs:GetQueueAttributes` | `$.AttributeName[*]`, `$.QueueUrl` |

### Mitigation.SQS.Queue.10

An Amazon SQS queue should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.SQS.Queue.2](#threatsqsqueue2)

**Implemented by:** [Implementation.SQS.Queue.31](#implementationsqsqueue31), [Implementation.SQS.Queue.32](#implementationsqsqueue32), [Implementation.SQS.Queue.33](#implementationsqsqueue33)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your queue through the `$.Tag` key-to-value map when you call `CreateQueue`, or later by calling `TagQueue`. Owner and purpose tags help track ownership and the business function each queue supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `sqs:CreateQueue` | `$.Tag`, `$.Tag{key}` |
| `sqs:TagQueue` | `$.Tag`, `$.Tag{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sqs:ListQueueTags` | `$.QueueUrl` |

---

## Implementations

### Implementation.SQS.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.SQS.1](#mitigationsqs1)

**Scoping** (for [Mitigation.SQS.1](#mitigationsqs1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon SQS API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon SQS resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.SQS.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `sqs:ReceiveMessage`
- `sqs:SendMessage`

**Implements:** [Mitigation.SQS.1](#mitigationsqs1), [Mitigation.SQS.2](#mitigationsqs2)

**Scoping** (for [Mitigation.SQS.1](#mitigationsqs1)): This implementation guidance recommends recording Amazon SQS API calls made through your VPC endpoints, which are logged with an `eventSource` of `sqs.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

**Scoping** (for [Mitigation.SQS.2](#mitigationsqs2)): This implementation guidance recommends recording Amazon SQS API calls made through your VPC endpoints, which are logged with an `eventSource` of `sqs.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.SQS.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.SQS.2](#mitigationsqs2)

**Scoping** (for [Mitigation.SQS.2](#mitigationsqs2)): This implementation guidance recommends governing Amazon SQS API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon SQS API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.SQS.Queue.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::Queue`: `$.SqsManagedSseEnabled`, `$.KmsMasterKeyId`

**Implements:** [Mitigation.SQS.Queue.1](#mitigationsqsqueue1), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)

**Scoping** (for [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)): This implementation guidance recommends validating `$.SqsManagedSseEnabled`, the SSE-SQS encryption setting, and `$.KmsMasterKeyId`, the SSE-KMS key, for an SSE-SQS setting declared `false` with no SSE-KMS key named before provisioning. That validation helps prevent a queue that can accept anonymous requests from being provisioned.

**Scoping** (for [Mitigation.SQS.Queue.1](#mitigationsqsqueue1)): This implementation guidance recommends validating that `$.SqsManagedSseEnabled`, the SQS-owned key encryption setting, is set to true or that `$.KmsMasterKeyId`, the AWS KMS key setting, names a key before provisioning an Amazon SQS queue. This helps prevent the Amazon SQS queue from being provisioned without encryption at rest.

### Implementation.SQS.Queue.2

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `sqs:ReceiveMessage`

**Implements:** [Mitigation.SQS.Queue.1](#mitigationsqsqueue1), [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)

**Scoping** (for [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)): This implementation guidance recommends recording `ReceiveMessage` calls against your Amazon SQS queues, along with the identity that made each call. Recording those calls helps you detect and investigate authorized-but-unexpected access to the data protected by your customer managed key.

**Scoping** (for [Mitigation.SQS.Queue.1](#mitigationsqsqueue1)): This implementation guidance recommends recording `ReceiveMessage` calls against your Amazon SQS queues, along with the identity that made each call. Recording those calls helps you detect and investigate authorized-but-unexpected reads of the stored data, as defense in depth alongside encryption at rest.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record those reads. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.SQS.Queue.3

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::SQS::Queue`: `$.configuration.SqsManagedSseEnabled`, `$.configuration.KmsMasterKeyId`

**Implements:** [Mitigation.SQS.Queue.1](#mitigationsqsqueue1)

**Scoping** (for [Mitigation.SQS.Queue.1](#mitigationsqsqueue1)): This implementation guidance recommends flagging an Amazon SQS queue whose `$.configuration.SqsManagedSseEnabled`, the setting that turns on SSE-SQS, is not true and whose `$.configuration.KmsMasterKeyId`, the key that turns on SSE-KMS, is not set. Surfacing those queues helps you detect where message bodies are stored without server-side encryption.

### Implementation.SQS.Queue.4

*Resource policy — Preventive*

Attaches to `AWS::SQS::Queue` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `arn:${Partition}:sqs:${Region}:${Account}:${QueueName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`) |

**Implements:** [Mitigation.SQS.Queue.2](#mitigationsqsqueue2)

**Scoping** (for [Mitigation.SQS.Queue.2](#mitigationsqsqueue2)): This implementation guidance recommends governing Amazon SQS API calls against your queue with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in its resource-based policy. These conditions help restrict those calls to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** Confirm that resource-based policies grant access only to expected networks. As a defense-in-depth measure, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.SQS.Queue.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::QueueInlinePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.SQS.Queue.2](#mitigationsqsqueue2), [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)

**Scoping** (for [Mitigation.SQS.Queue.2](#mitigationsqsqueue2)): This implementation guidance recommends validating `$.PolicyDocument`, your queue's resource-based policy, for network condition keys such as `aws:SourceVpc` and `aws:VpceOrgID` before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your queue.

**Scoping** (for [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)): This implementation guidance recommends validating, before provisioning, that `$.PolicyDocument`, the queue policy attached to your Amazon SQS queue, conditions access on `aws:SecureTransport`. That check helps prevent your queue from being provisioned with a resource-based policy that omits that condition.

### Implementation.SQS.Queue.6

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::QueuePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.SQS.Queue.2](#mitigationsqsqueue2), [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)

**Scoping** (for [Mitigation.SQS.Queue.2](#mitigationsqsqueue2)): This implementation guidance recommends validating `$.PolicyDocument`, your queue's resource-based policy, for network condition keys such as `aws:SourceVpc` and `aws:VpceOrgID` before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your Amazon SQS queue.

**Scoping** (for [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)): This implementation guidance recommends validating, before provisioning, that `$.PolicyDocument`, the queue policy applied to your queues, conditions access on `aws:SecureTransport`. That check helps prevent your Amazon SQS queues from being provisioned with a resource-based policy that omits that condition.

### Implementation.SQS.Queue.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`) |

**Implements:** [Mitigation.SQS.Queue.2](#mitigationsqsqueue2)

**Scoping** (for [Mitigation.SQS.Queue.2](#mitigationsqsqueue2)): This implementation guidance recommends governing Amazon SQS API calls against your queues with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in a resource control policy (RCP). These conditions help restrict access to your queues to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks at scale, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)
- [RCP sample: network perimeter policy with aws:VpceOrgID](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/network_perimeter_vpceorgid_rcp.json)

### Implementation.SQS.Queue.8

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.SQS.Queue.3](#mitigationsqsqueue3)

**Scoping** (for [Mitigation.SQS.Queue.3](#mitigationsqsqueue3)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon SQS API calls. As a result, your identities are restricted from accessing queues outside your organization, except through unsigned requests to queues whose resource-based policy grants anonymous access.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.SQS.Queue.9

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::Queue`: `$.KmsMasterKeyId`, `$.SqsManagedSseEnabled`

**Implements:** [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)

**Scoping** (for [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)): This implementation guidance recommends validating that `$.KmsMasterKeyId`, the AWS KMS key that protects your queue's message bodies, names a customer managed key and that `$.SqsManagedSseEnabled`, the SSE-SQS setting, is omitted or `false` before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon SQS queue from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.SQS.Queue.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `sqs:ListQueues` with `$.MaxResults`, `$.NextToken`; check `$.QueueUrl[*]`, `$.NextToken`
2. Call `sqs:GetQueueAttributes` with `$.QueueUrl`, `$.AttributeName[*]` = `KmsMasterKeyId`; check `$.Attribute{key}`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)

**Scoping** (for [Mitigation.SQS.Queue.4](#mitigationsqsqueue4)): This implementation guidance recommends reading the `KmsMasterKeyId` entry of `$.Attribute{key}`, the KMS key that encrypts your queue's message bodies, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging Amazon SQS queues whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.SQS.Queue.11

*Resource policy — Preventive*

Attaches to `AWS::SQS::Queue` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:ChangeMessageVisibility`, `sqs:DeleteMessage`, `sqs:GetQueueAttributes`, `sqs:GetQueueUrl`, `sqs:ReceiveMessage`, `sqs:SendMessage` | `arn:${Partition}:sqs:${Region}:${Account}:${QueueName}` | `aws:PrincipalAccount` |

**Implements:** [Mitigation.SQS.Queue.5](#mitigationsqsqueue5)

**Scoping** (for [Mitigation.SQS.Queue.5](#mitigationsqsqueue5)): This implementation guidance recommends governing producer and consumer message access in your queue's access policy with the `aws:PrincipalAccount` condition key. As a result, principals outside the accounts you name are restricted from sending and receiving queue messages, even when they know your queue URL.

**Reference:** Confirm that resource-based policies grant access only to authorized identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SQS.Queue.12

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::QueueInlinePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)

**Scoping** (for [Mitigation.SQS.Queue.5](#mitigationsqsqueue5)): This implementation guidance recommends validating the access policy declared in `$.PolicyDocument` for your queue with a public-access check before provisioning the inline policy. A policy that can grant public access fails this check, helping prevent a public-access grant on your Amazon SQS queue from being provisioned.

**Scoping** (for [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)): This implementation guidance recommends validating `$.PolicyDocument`, your queue's resource-based policy, for a policy document that an IAM Access Analyzer public-access check finds can grant public access before provisioning. That validation helps prevent a queue policy that may let unauthenticated callers reach your queue from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`) use automated reasoning to provide a higher level of assurance, provably verifying that a policy does not grant public access.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)

### Implementation.SQS.Queue.13

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::QueuePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)

**Scoping** (for [Mitigation.SQS.Queue.5](#mitigationsqsqueue5)): This implementation guidance recommends validating the access policy declared in `$.PolicyDocument` for your queues with a public-access check before provisioning the `AWS::SQS::QueuePolicy` resource. A policy that can grant public access fails this check, helping prevent a public-access grant on your Amazon SQS queues from being provisioned.

**Scoping** (for [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)): This implementation guidance recommends validating `$.PolicyDocument`, the access policy applied to your Amazon SQS queues, for a policy document that IAM Access Analyzer finds can grant public access before provisioning. That validation helps prevent a queue policy that grants unauthenticated access to your queues from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`) use automated reasoning to provide a higher level of assurance, provably verifying that a policy does not grant public access.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)

### Implementation.SQS.Queue.14

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::SQS::Queue`: `$.configuration.Policy`

**Implements:** [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)

**Scoping** (for [Mitigation.SQS.Queue.5](#mitigationsqsqueue5)): This implementation guidance recommends evaluating the access policy at `$.configuration.Policy` in your queue's configuration item through an IAM Access Analyzer public-access check. Flagging an Amazon SQS queue whose public-access verdict at `$.result` is not `PASS` helps you detect a policy that can grant public access.

**Scoping** (for [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)): This implementation guidance recommends reading your queue's resource-based policy recorded at `$.configuration.Policy`, checked with `CheckNoPublicAccess` for resource type `AWS::SQS::Queue`. Flagging a result other than `PASS` helps you detect a queue whose resource-based policy can grant access to any principal, including unauthenticated users.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`) use automated reasoning to provide a higher level of assurance, provably verifying that a policy does not grant public access.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)

### Implementation.SQS.Queue.15

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)

**Scoping** (for [Mitigation.SQS.Queue.5](#mitigationsqsqueue5)): This implementation guidance recommends governing Amazon SQS API calls against your Amazon SQS resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services that access them on your behalf (`aws:PrincipalIsAWSService`). As a result, principals outside your organization are restricted from accessing your Amazon SQS resources, even when a queue's access policy specifies a wildcard principal.

**Scoping** (for [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)): This implementation guidance recommends applying the `aws:PrincipalOrgID` condition key in a resource control policy (RCP) to govern Amazon SQS API calls against your queues. Anonymous requests lack this key, so these conditions help prevent unauthenticated access while allowing AWS services to act on your behalf (`aws:PrincipalIsAWSService`).

**Reference:** To restrict access to trusted identities at scale, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. For anonymous requests, `aws:PrincipalOrgID` and `aws:PrincipalOrgPaths` are not included in the request context and `aws:PrincipalAccount` is set to `anonymous`. Requiring these keys to match your organization or account values therefore helps prevent unauthenticated access. For requests by AWS service principals, these keys do not contain your organization or account values, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)
- [RCP sample: restrict resource access to principals in the same organizational unit](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Establish-intra-organization-boundaries/Deny-access-to-resources-in-an-organizational-unit%2Cexcept-for-principals-from-the-same-or-specified-organizational-unit.json)

**Reference:** To restrict access to trusted identities at scale, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)
- [RCP sample: restrict resource access to principals in the same organizational unit](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Establish-intra-organization-boundaries/Deny-access-to-resources-in-an-organizational-unit%2Cexcept-for-principals-from-the-same-or-specified-organizational-unit.json)

### Implementation.SQS.Queue.16

*Resource policy — Preventive*

Attaches to `AWS::SQS::Queue` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `arn:${Partition}:sqs:${Region}:${Account}:${QueueName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)

**Scoping** (for [Mitigation.SQS.Queue.6](#mitigationsqsqueue6)): This implementation guidance recommends requiring `aws:PrincipalOrgID` on Amazon SQS API calls against your queue, exempting AWS services (`aws:PrincipalIsAWSService`) in your queue's access policy. That restriction helps prevent unauthenticated callers from sending messages to your queue or receiving and deleting its messages.

**Reference:** Confirm that resource-based policies grant access only to trusted identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. For anonymous requests, `aws:PrincipalOrgID` and `aws:PrincipalOrgPaths` are not included in the request context and `aws:PrincipalAccount` is set to `anonymous`. Requiring these keys to match your organization or account values therefore helps prevent unauthenticated access. For requests by AWS service principals, these keys do not contain your organization or account values, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SQS.Queue.17

*Resource policy — Preventive*

Attaches to `AWS::SQS::Queue` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `arn:${Partition}:sqs:${Region}:${Account}:${QueueName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sqs:*` | `arn:${Partition}:sqs:${Region}:${Account}:${QueueName}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)

**Scoping** (for [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)): This implementation guidance recommends governing Amazon SQS API calls against your queue with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your queue.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf.

As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`.

To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys.

Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SQS.Queue.18

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::QueueInlinePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)

**Scoping** (for [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)): This implementation guidance recommends validating `$.PolicyDocument`, the resource-based policy for your Amazon SQS queue, before provisioning the queue policy. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SQS.Queue.19

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::QueuePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)

**Scoping** (for [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)): This implementation guidance recommends validating `$.PolicyDocument`, the resource-based policy that applies to your Amazon SQS queues, before provisioning the queue policy. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SQS.Queue.20

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::SQS::Queue`: `$.configuration.Policy`

**Implements:** [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)

**Scoping** (for [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)): This implementation guidance recommends reading `$.configuration.Policy`, your queue's resource-based policy, and evaluating it for public access, access beyond your reference policy, permissions you specify, and AWS service grants beyond the source conditions you accept. Flagging those grants helps you detect access to your Amazon SQS queue that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions.

The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SQS.Queue.21

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sqs:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)

**Scoping** (for [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)): This implementation guidance recommends governing Amazon SQS API calls against your resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your resources.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.SQS.Queue.22

*Resource policy — Preventive*

Attaches to `AWS::SQS::Queue` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:SendMessage` | `arn:${Partition}:sqs:${Region}:${Account}:${QueueName}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)

**Scoping** (for [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)): This implementation guidance recommends governing `sqs:SendMessage` on your Amazon SQS queue with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from sending messages to your queue.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SQS.Queue.23

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::QueueInlinePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)

**Scoping** (for [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)): This implementation guidance recommends validating `$.PolicyDocument`, your Amazon SQS queue's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SQS.Queue.24

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::QueuePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)

**Scoping** (for [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)): This implementation guidance recommends validating `$.PolicyDocument`, your Amazon SQS queue's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SQS.Queue.25

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::SQS::Queue`: `$.configuration.Policy`

**Implements:** [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)

**Scoping** (for [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)): This implementation guidance recommends reading `$.configuration.Policy`, your Amazon SQS queue's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SQS.Queue.26

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)

**Scoping** (for [Mitigation.SQS.Queue.8](#mitigationsqsqueue8)): This implementation guidance recommends restricting Amazon SQS API calls AWS services make against your queues on your behalf (`aws:PrincipalIsAWSService`) with the `aws:SourceOrgID` and `aws:SourceAccount` condition keys in a resource control policy (RCP). These conditions help prevent AWS services from accessing your queues on behalf of resources outside your organization, regardless of what each queue's resource-based policy grants.

**Reference:** To restrict service access to your resources at scale, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. These keys are included in the request context only for requests by AWS service principals, so apply them when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: enforce controls on AWS services that use service principals](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Restrict-resource-access-patterns/Enforce-controls-on-AWS-services-that-use-service-principals-to-access-your-resources.json)

### Implementation.SQS.Queue.27

*Resource policy — Preventive*

Attaches to `AWS::SQS::Queue` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `arn:${Partition}:sqs:${Region}:${Account}:${QueueName}` | `aws:SecureTransport` |

**Implements:** [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)

**Scoping** (for [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)): This implementation guidance recommends restricting Amazon SQS API calls against your queue with the `aws:SecureTransport` condition key in its queue policy. This condition helps prevent your queue from serving requests or returning messages over an unencrypted connection.

### Implementation.SQS.Queue.28

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::SQS::Queue`: `$.configuration.Policy`

**Implements:** [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)

**Scoping** (for [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)): This implementation guidance recommends reading `$.configuration.Policy`, the Amazon SQS queue policy, and flagging queues whose policy does not condition access on `aws:SecureTransport`. Surfacing those queues helps you detect where clients may still send and receive messages over unencrypted connections.

### Implementation.SQS.Queue.29

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `*` | `aws:SecureTransport` |

**Implements:** [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)

**Scoping** (for [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)): This implementation guidance recommends restricting Amazon SQS API calls against your queues with the `aws:SecureTransport` condition key in a resource control policy (RCP). This condition helps prevent those resources across your organization from accepting or returning messages and queue configuration over an unencrypted connection.

**Reference:** To require encryption in transit, use the `aws:SecureTransport` condition key so that requests made over unencrypted connections are denied.
- [RCP sample: require HTTPS connections to your resources](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Restrict-resource-access-patterns/Restrict-access-to-only-HTTPS-connections-to-your-resources.json)

### Implementation.SQS.Queue.30

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:*` | `*` | `aws:SecureTransport` |

**Implements:** [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)

**Scoping** (for [Mitigation.SQS.Queue.9](#mitigationsqsqueue9)): This implementation guidance recommends restricting Amazon SQS API calls with the `aws:SecureTransport` condition key in a service control policy (SCP). This condition helps prevent principals in your organization from accessing or configuring your queues over unencrypted connections.

### Implementation.SQS.Queue.31

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SQS::Queue`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.SQS.Queue.10](#mitigationsqsqueue10)

**Scoping** (for [Mitigation.SQS.Queue.10](#mitigationsqsqueue10)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an Amazon SQS queue that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.SQS.Queue.32

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::SQS::Queue`: `$.tags[*].key`

**Implements:** [Mitigation.SQS.Queue.10](#mitigationsqsqueue10)

**Scoping** (for [Mitigation.SQS.Queue.10](#mitigationsqsqueue10)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon SQS queue and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon SQS queue to an accountable owner and the business function it supports.

### Implementation.SQS.Queue.33

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sqs:CreateQueue` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `sqs:TagQueue` | `arn:aws:sqs:*:*:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `sqs:UntagQueue` | `arn:aws:sqs:*:*:*` | `aws:TagKeys` |

**Implements:** [Mitigation.SQS.Queue.10](#mitigationsqsqueue10)

**Scoping** (for [Mitigation.SQS.Queue.10](#mitigationsqsqueue10)): This implementation guidance recommends restricting `sqs:CreateQueue` and `sqs:TagQueue` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon SQS queue without the owner and purpose tag keys, or removing them through `sqs:UntagQueue`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### ManagedControl.SQS.Queue.1

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require any Amazon SQS queue to have encryption at rest configured

**Aliases:** `CT.SQS.PR.2`

**ARN:** `arn:aws:controlcatalog:::control/eqy4pbwtj21ji8uqbkyg33qp8`

This control checks whether an Amazon SQS queue is encrypted at rest.

**Implements:** [Mitigation.SQS.Queue.1](#mitigationsqsqueue1)

### ManagedControl.SQS.Queue.2

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if the SQS queue access policy allows public access

**Aliases:** `CONFIG.SQS.DT.3`

**Identifier:** `SQS_QUEUE_NO_PUBLIC_ACCESS`

**ARN:** `arn:aws:controlcatalog:::control/9mnauk1i4wzknk2py8lqgzxdc`

Checks if the SQS queue access policy allows public access. The rule is NON_COMPLIANT if the SQS queue access policy allows public access.

**Implements:** [Mitigation.SQS.Queue.2](#mitigationsqsqueue2), [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6), [Mitigation.SQS.Queue.7](#mitigationsqsqueue7)

---

## Appendix

### Resources

#### MessageMoveTask

*JOB_OR_WORKFLOW*

A message move task is an asynchronous job in Amazon SQS that moves messages out of a dead-letter queue for reprocessing. It works with dead-letter queues that collect failed messages from other Amazon SQS queues. After you fix the cause of consumer failures, the task returns unconsumed messages to their original source queues. Alternatively, it can deliver them to another queue of the same type that you choose.

- 3 operations, 0 threats, 0 mitigations

#### Queue

*DATA_STORE*

An Amazon SQS queue is a managed message buffer that lets distributed applications, microservices, and serverless components exchange messages asynchronously. Producers send messages to the queue, and consumers retrieve, process, and delete them at their own pace. This helps decouple components, absorb traffic spikes, and keep pending work available when downstream systems are slow or unavailable.

- IAM resource ARN: `arn:${Partition}:sqs:${Region}:${Account}:${QueueName}`
- CloudFormation: `AWS::SQS::Queue`, `AWS::SQS::QueueInlinePolicy`, `AWS::SQS::QueuePolicy`
- AWS Config: `AWS::SQS::Queue`
- 20 operations, 12 threats, 10 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AddPermission` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.7](#mitigationsqsqueue7) |
| `CancelMessageMoveTask` | DOCUMENTATION | [MessageMoveTask](#messagemovetask) |  |
| `ChangeMessageVisibility` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) |  |
| `ChangeMessageVisibilityBatch` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) |  |
| `CreateQueue` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.1](#mitigationsqsqueue1), [Mitigation.SQS.Queue.2](#mitigationsqsqueue2), [Mitigation.SQS.Queue.4](#mitigationsqsqueue4), [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6), [Mitigation.SQS.Queue.7](#mitigationsqsqueue7), [Mitigation.SQS.Queue.8](#mitigationsqsqueue8), [Mitigation.SQS.Queue.9](#mitigationsqsqueue9), [Mitigation.SQS.Queue.10](#mitigationsqsqueue10) |
| `DeleteMessage` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) |  |
| `DeleteMessageBatch` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) |  |
| `DeleteQueue` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.2](#mitigationsqsqueue2) |
| `GetQueueAttributes` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.1](#mitigationsqsqueue1), [Mitigation.SQS.Queue.2](#mitigationsqsqueue2), [Mitigation.SQS.Queue.4](#mitigationsqsqueue4), [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6), [Mitigation.SQS.Queue.7](#mitigationsqsqueue7), [Mitigation.SQS.Queue.8](#mitigationsqsqueue8), [Mitigation.SQS.Queue.9](#mitigationsqsqueue9) |
| `GetQueueUrl` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6) |
| `ListDeadLetterSourceQueues` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) |  |
| `ListMessageMoveTasks` | DOCUMENTATION, DATA_PERIMETER | [MessageMoveTask](#messagemovetask) |  |
| `ListQueueTags` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.10](#mitigationsqsqueue10) |
| `ListQueues` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) |  |
| `PurgeQueue` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.7](#mitigationsqsqueue7) |
| `ReceiveMessage` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.1](#mitigationsqs1), [Mitigation.SQS.2](#mitigationsqs2), [Mitigation.SQS.Queue.2](#mitigationsqsqueue2), [Mitigation.SQS.Queue.3](#mitigationsqsqueue3), [Mitigation.SQS.Queue.4](#mitigationsqsqueue4), [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6), [Mitigation.SQS.Queue.7](#mitigationsqsqueue7) |
| `RemovePermission` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.7](#mitigationsqsqueue7) |
| `SendMessage` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.1](#mitigationsqs1), [Mitigation.SQS.2](#mitigationsqs2), [Mitigation.SQS.Queue.2](#mitigationsqsqueue2), [Mitigation.SQS.Queue.3](#mitigationsqsqueue3), [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6), [Mitigation.SQS.Queue.7](#mitigationsqsqueue7) |
| `SendMessageBatch` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6) |
| `SetQueueAttributes` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.1](#mitigationsqsqueue1), [Mitigation.SQS.Queue.2](#mitigationsqsqueue2), [Mitigation.SQS.Queue.4](#mitigationsqsqueue4), [Mitigation.SQS.Queue.5](#mitigationsqsqueue5), [Mitigation.SQS.Queue.6](#mitigationsqsqueue6), [Mitigation.SQS.Queue.7](#mitigationsqsqueue7), [Mitigation.SQS.Queue.8](#mitigationsqsqueue8), [Mitigation.SQS.Queue.9](#mitigationsqsqueue9) |
| `StartMessageMoveTask` | DOCUMENTATION, DATA_PERIMETER | [MessageMoveTask](#messagemovetask) |  |
| `TagQueue` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.10](#mitigationsqsqueue10) |
| `UntagQueue` | DOCUMENTATION, DATA_PERIMETER | [Queue](#queue) | [Mitigation.SQS.Queue.10](#mitigationsqsqueue10) |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (12 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | — |  |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | yes | [Mitigation.SQS.Queue.1](#mitigationsqsqueue1) |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | — |  |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | yes | [Mitigation.SQS.Queue.8](#mitigationsqsqueue8) |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | — |  |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | — |  |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | yes | [Mitigation.SQS.Queue.9](#mitigationsqsqueue9) |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | — |  |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | — |  |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.SQS.2](#mitigationsqs2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.SQS.Queue.7](#mitigationsqsqueue7) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.SQS.Queue.4](#mitigationsqsqueue4) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | yes | [Mitigation.SQS.Queue.2](#mitigationsqsqueue2) |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.SQS.Queue.3](#mitigationsqsqueue3) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.SQS.1](#mitigationsqs1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | yes | [Mitigation.SQS.Queue.5](#mitigationsqsqueue5) |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.SQS.Queue.10](#mitigationsqsqueue10) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | — |  |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | — |  |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | — |  |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | yes | [Mitigation.SQS.Queue.6](#mitigationsqsqueue6) |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | — |  |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery) | [Threat.SQS.Queue.12](#threatsqsqueue12) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.SQS.1](#threatsqs1), [Threat.SQS.2](#threatsqs2), [Threat.SQS.Queue.3](#threatsqsqueue3), [Threat.SQS.Queue.5](#threatsqsqueue5), [Threat.SQS.Queue.6](#threatsqsqueue6), [Threat.SQS.Queue.8](#threatsqsqueue8), [Threat.SQS.Queue.9](#threatsqsqueue9), [Threat.SQS.Queue.10](#threatsqsqueue10), [Threat.SQS.Queue.12](#threatsqsqueue12) |
| [Data Destruction](../threat-impacts.md#data-destruction) | [Threat.SQS.Queue.9](#threatsqsqueue9) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.SQS.Queue.1](#threatsqsqueue1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.SQS.1](#threatsqs1), [Threat.SQS.2](#threatsqs2), [Threat.SQS.Queue.4](#threatsqsqueue4), [Threat.SQS.Queue.5](#threatsqsqueue5), [Threat.SQS.Queue.6](#threatsqsqueue6), [Threat.SQS.Queue.7](#threatsqsqueue7), [Threat.SQS.Queue.8](#threatsqsqueue8), [Threat.SQS.Queue.9](#threatsqsqueue9), [Threat.SQS.Queue.10](#threatsqsqueue10) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.SQS.Queue.2](#threatsqsqueue2), [Threat.SQS.Queue.3](#threatsqsqueue3), [Threat.SQS.Queue.7](#threatsqsqueue7) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.SQS.Queue.1](#threatsqsqueue1) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.SQS.Queue.4](#threatsqsqueue4), [Threat.SQS.Queue.7](#threatsqsqueue7), [Threat.SQS.Queue.9](#threatsqsqueue9) |
| [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Threat.SQS.Queue.11](#threatsqsqueue11) |
