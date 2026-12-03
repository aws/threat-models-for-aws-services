# Amazon Kinesis Data Streams (kinesis) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Kinesis Data Streams is a fully managed service for capturing, storing, and processing continuous streams of data records in real time. Applications, servers, devices, and other AWS services write records into a stream, and consumers can typically read them within a second.

22 threats and 17 mitigations across 4 resource types and 45 API operations. 11 of 38 mitigation goals are covered, implemented by 45 implementations.

Source service model: [kinesis](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/kinesis/service/2013-12-02/kinesis-2013-12-02.json)

---

## Threat Summary

### [Data exposure from missing encryption at rest](../potential-threats.md#data-exposure-from-missing-encryption-at-rest)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Stream.6](#threatkinesisstream6) | IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream, can create or modify the stream to not use encryption at rest. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Channel.1](#threatkinesischannel1) | IAM principal, with IAM permissions to create an Amazon Kinesis Data Streams channel, can encrypt the delivered data in the destination Amazon S3 bucket or streaming table with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3) |
| [Threat.KINESIS.Stream.2](#threatkinesisstream2) | IAM principal, with IAM permissions to modify an Amazon Kinesis Data Streams stream, can encrypt the data records written to the stream with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4) |

### [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Stream.5](#threatkinesisstream5) | IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream that supports enhanced shard-level metrics, can create or configure the stream without enhanced shard-level metrics enabled. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7) |

### [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Channel.4](#threatkinesischannel4) | IAM principal, with IAM permissions to use an Amazon Kinesis Data Streams channel, can have the channel deliver batches of records from its source stream to its destination without a record of those deliveries or their failures being persisted by delivery logging to Amazon CloudWatch Logs. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.1](#threatkinesis1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Kinesis Data Streams service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KINESIS.2](#mitigationkinesis2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Stream.10](#threatkinesisstream10) | Untrusted IAM principal, that has been granted access to my Amazon Kinesis Data Streams stream through its resource-based policy, can use my stream. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5) |
| [Threat.KINESIS.StreamConsumer.4](#threatkinesisstreamconsumer4) | Untrusted IAM principal, that has been granted access to my Amazon Kinesis Data Streams stream consumer through its resource-based policy, can use my stream consumer. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Channel.3](#threatkinesischannel3) | Untrusted IAM principal, that has been granted access to my Amazon Kinesis Data Streams channel's IAM service execution role through its trust policy, can assume my service execution role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Stream.4](#threatkinesisstream4) | IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream, can encrypt its data records with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4) |

### [Logging disablement](../potential-threats.md#logging-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Channel.5](#threatkinesischannel5) | IAM principal, with IAM permissions to modify an Amazon Kinesis Data Streams channel, can disable delivery logging to Amazon CloudWatch Logs for the channel. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1) |

### [Monitoring disablement](../potential-threats.md#monitoring-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Stream.1](#threatkinesisstream1) | IAM principal, with IAM permissions to modify an Amazon Kinesis Data Streams stream, can disable enhanced shard-level metrics for the stream. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7) |

### [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Stream.8](#threatkinesisstream8) | IAM principal, with IAM permissions on my Amazon Kinesis Data Streams stream and access to an unexpected network, can interact with my stream from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2) |
| [Threat.KINESIS.StreamConsumer.3](#threatkinesisstreamconsumer3) | IAM principal, with IAM permissions on my Amazon Kinesis Data Streams stream consumer and access to an unexpected network, can interact with my stream consumer from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Channel.2](#threatkinesischannel2) | IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams channel, can configure the channel without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4) |
| [Threat.KINESIS.Stream.3](#threatkinesisstream3) | IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream, can configure the stream without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6) |
| [Threat.KINESIS.StreamConsumer.1](#threatkinesisstreamconsumer1) | IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream consumer, can configure the stream consumer without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.2](#threatkinesis2) | IAM principal, with IAM permissions on untrusted Amazon Kinesis Data Streams resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KINESIS.1](#mitigationkinesis1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Stream.7](#threatkinesisstream7) | My IAM principal, with IAM permissions on an untrusted Amazon Kinesis Data Streams stream, can interact with the untrusted stream, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KINESIS.Stream.3](#mitigationkinesisstream3) |
| [Threat.KINESIS.StreamConsumer.2](#threatkinesisstreamconsumer2) | My IAM principal, with IAM permissions on an untrusted Amazon Kinesis Data Streams stream consumer, can interact with the untrusted stream consumer, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.KINESIS.StreamConsumer.2](#mitigationkinesisstreamconsumer2) |

### [Unauthorized data access through AWS managed KMS key](../potential-threats.md#unauthorized-data-access-through-aws-managed-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Stream.11](#threatkinesisstream11) | IAM principal, with unintended IAM permissions to read data records from an Amazon Kinesis Data Streams stream that is encrypted with an AWS managed KMS key in the same account as the principal, can read data records in the stream. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KINESIS.Stream.9](#threatkinesisstream9) | IAM principal, with unintended IAM permissions to read data records from an Amazon Kinesis Data Streams stream that has not been encrypted at rest with a KMS customer managed key, can read plaintext data records in the stream. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.KINESIS.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Kinesis Data Streams service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KINESIS.2](#mitigationkinesis2)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Kinesis Data Streams is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make Amazon Kinesis Data Streams API calls with its own credentials. That access enables transfer of data from your VPC to Kinesis data streams in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:GetRecords` | `$.ShardIterator`, `$.StreamARN` |
| `kinesis:GetShardIterator` | `$.ShardId`, `$.ShardIteratorType`, `$.StreamARN` |
| `kinesis:PutRecord` | `$.Data`, `$.StreamARN` |
| `kinesis:PutRecords` | `$.Records[*].Data`, `$.StreamARN`, `$.StreamName` |

### Threat.KINESIS.2

IAM principal, with IAM permissions on untrusted Amazon Kinesis Data Streams resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KINESIS.1](#mitigationkinesis1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Kinesis Data Streams API calls from your VPCs can target data streams and registered consumers in another account. With credentials that hold permissions on such a stream, an IAM principal in your VPCs can write your data to it or read its records.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:GetRecords` | `$.ShardIterator`, `$.StreamARN` |
| `kinesis:PutRecord` | `$.Data`, `$.StreamARN` |
| `kinesis:PutRecords` | `$.Records[*].Data`, `$.StreamARN` |
| `kinesis:SubscribeToShard` | `$.ConsumerARN` |

### Threat.KINESIS.Channel.1

IAM principal, with IAM permissions to create an Amazon Kinesis Data Streams channel, can encrypt the delivered data in the destination Amazon S3 bucket or streaming table with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon Kinesis Data Streams channel chooses the KMS key that encrypts the delivered data by setting `$.EncryptionConfiguration.KeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that delivered data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:CreateChannel` | `$.EncryptionConfiguration.KeyId` |

### Threat.KINESIS.Channel.2

IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams channel, can configure the channel without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Kinesis Data Streams channel can omit the required tags, or remove them through `UntagResource`. A channel left without those tags still delivers your stream records and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:CreateChannel` | `$.Tags{key}` |
| `kinesis:UntagResource` | `$.TagKeys[*]` |

### Threat.KINESIS.Channel.3

Untrusted IAM principal, that has been granted access to my Amazon Kinesis Data Streams channel's IAM service execution role through its trust policy, can assume my service execution role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Kinesis Data Streams channel designates a service execution role through `$.ServiceExecutionRoleARN`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:CreateChannel` | `$.ServiceExecutionRoleARN` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.KINESIS.Channel.4

IAM principal, with IAM permissions to use an Amazon Kinesis Data Streams channel, can have the channel deliver batches of records from its source stream to its destination without a record of those deliveries or their failures being persisted by delivery logging to Amazon CloudWatch Logs.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1)

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When delivery logging is not configured on your Amazon Kinesis Data Streams channel, no delivery logs are written by delivery logging to Amazon CloudWatch Logs. An IAM principal with permissions to use the channel can have it deliver batches of records from its source stream to its destination, leaving no record of those deliveries persisted by delivery logging.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:CreateChannel` | `$.LoggingConfiguration.CloudWatchLogs.Enabled` |

### Threat.KINESIS.Channel.5

IAM principal, with IAM permissions to modify an Amazon Kinesis Data Streams channel, can disable delivery logging to Amazon CloudWatch Logs for the channel.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your Amazon Kinesis Data Streams channel can turn off delivery logging by setting `$.LoggingConfiguration.CloudWatchLogs.Enabled` to false. That change stops the channel's opt-in delivery logs of delivery batch details, delivery failures such as `AccessDenied` errors and record parsing or validation errors, and error context from reaching Amazon CloudWatch Logs.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:UpdateChannel` | `$.LoggingConfiguration.CloudWatchLogs.Enabled`, `$.LoggingConfiguration.CloudWatchLogs.LogGroupName` |

### Threat.KINESIS.Stream.1

IAM principal, with IAM permissions to modify an Amazon Kinesis Data Streams stream, can disable enhanced shard-level metrics for the stream.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): The opt-in enhanced shard-level metrics feature publishes Amazon CloudWatch metrics for each shard of your stream every minute, beyond the default stream-level metrics. An IAM principal with permission to call `DisableEnhancedMonitoring` can disable it, with `$.ShardLevelMetrics[*]` set to `ALL` or to individual metrics.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:DisableEnhancedMonitoring` | `$.ShardLevelMetrics[*]` |

### Threat.KINESIS.Stream.2

IAM principal, with IAM permissions to modify an Amazon Kinesis Data Streams stream, can encrypt the data records written to the stream with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to enable or update encryption on your stream chooses the KMS key that encrypts its data records by setting `$.KeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those records unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:StartStreamEncryption` | `$.KeyId` |

### Threat.KINESIS.Stream.3

IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream, can configure the stream without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Kinesis Data Streams stream can omit the required tags, or remove them through `RemoveTagsFromStream` or `UntagResource`. A stream left without those tags still durably stores your data records and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:CreateStream` | `$.Tags{key}` |
| `kinesis:RemoveTagsFromStream` | `$.TagKeys[*]` |
| `kinesis:UntagResource` | `$.TagKeys[*]` |

### Threat.KINESIS.Stream.4

IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream, can encrypt its data records with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Kinesis Data Streams stream chooses whether the AWS managed key protects its records at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:StartStreamEncryption` | `$.KeyId` |

### Threat.KINESIS.Stream.5

IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream that supports enhanced shard-level metrics, can create or configure the stream without enhanced shard-level metrics enabled.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7)

**Scoping** (for [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)): An IAM principal can create a stream in your account by calling `CreateStream` and leave enhanced shard-level metrics disabled. Without per-shard throughput and iterator-age metrics, read or write volume concentrated on one shard blends into the stream-level totals for all shards.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:CreateStream` | *(any parameter)* |

### Threat.KINESIS.Stream.6

IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream, can create or modify the stream to not use encryption at rest.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)

**Scoping** (for [Data exposure from missing encryption at rest](../potential-threats.md#data-exposure-from-missing-encryption-at-rest)): Encryption at rest is an optional setting on your Amazon Kinesis Data Streams stream. An IAM principal with permissions to create or modify the stream can leave its stored record payloads and partition keys without encryption at rest.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:CreateStream` | *(any parameter)* |
| `kinesis:StopStreamEncryption` | `$.EncryptionType`, `$.KeyId` |

### Threat.KINESIS.Stream.7

My IAM principal, with IAM permissions on an untrusted Amazon Kinesis Data Streams stream, can interact with the untrusted stream, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KINESIS.Stream.3](#mitigationkinesisstream3)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon Kinesis Data Streams stream in an account outside your organization can grant your principals access through its resource-based policy. If your principals also hold IAM permissions on that stream, they can send your data to it by calling operations such as `PutRecord` or `PutRecords`. They can also read records from it by calling operations such as `GetShardIterator` and `GetRecords`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:GetRecords` | `$.ShardIterator`, `$.StreamARN` |
| `kinesis:GetShardIterator` | `$.ShardIteratorType`, `$.StreamARN` |
| `kinesis:PutRecord` | `$.Data`, `$.StreamARN` |
| `kinesis:PutRecords` | `$.Records[*].Data`, `$.StreamARN` |

### Threat.KINESIS.Stream.8

IAM principal, with IAM permissions on my Amazon Kinesis Data Streams stream and access to an unexpected network, can interact with my stream from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your stream through the service's public endpoints or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your Amazon Kinesis Data Streams stream can perform operations such as reading records with `GetShardIterator` and `GetRecords`, writing records with `PutRecords`, deleting the stream with `DeleteStream`, or rewriting its resource-based policy with `PutResourcePolicy` from an unexpected network.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to a data stream or registered consumer. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:DeleteStream` | `$.EnforceConsumerDeletion` |
| `kinesis:GetRecords` | `$.ShardIterator` |
| `kinesis:GetShardIterator` | `$.ShardIteratorType` |
| `kinesis:PutRecords` | `$.Records[*].Data` |
| `kinesis:PutResourcePolicy` | `$.Policy` |

### Threat.KINESIS.Stream.9

IAM principal, with unintended IAM permissions to read data records from an Amazon Kinesis Data Streams stream that has not been encrypted at rest with a KMS customer managed key, can read plaintext data records in the stream.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1119](https://attack.mitre.org/techniques/T1119/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your stream's data records can be stored unencrypted or encrypted under the AWS managed key `aws/kinesis`. An IAM principal holding the permission to call operations such as `GetShardIterator` and `GetRecords` on your stream can read those data records in plaintext without authorization from a key policy you govern.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:GetRecords` | `$.ShardIterator`, `$.StreamARN` |
| `kinesis:GetShardIterator` | `$.ShardId`, `$.ShardIteratorType`, `$.StreamARN`, `$.StreamName` |
| `kinesis:StartStreamEncryption` | `$.KeyId` |
| `kinesis:StopStreamEncryption` | `$.EncryptionType`, `$.KeyId` |

### Threat.KINESIS.Stream.10

Untrusted IAM principal, that has been granted access to my Amazon Kinesis Data Streams stream through its resource-based policy, can use my stream.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): A resource-based policy on your Amazon Kinesis Data Streams stream can grant read and write access to principals outside your organization. An untrusted IAM principal named in that policy can call operations such as `GetShardIterator` and `GetRecords` to read the records your stream retains. That principal can also call `PutRecord` to inject records that your downstream consumers may process.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to a data stream or registered consumer. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:GetRecords` | `$.ShardIterator` |
| `kinesis:GetShardIterator` | `$.ShardId`, `$.ShardIteratorType` |
| `kinesis:PutRecord` | `$.Data` |

### Threat.KINESIS.Stream.11

IAM principal, with unintended IAM permissions to read data records from an Amazon Kinesis Data Streams stream that is encrypted with an AWS managed KMS key in the same account as the principal, can read data records in the stream.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1119](https://attack.mitre.org/techniques/T1119/)

**Scoping** (for [Unauthorized data access through AWS managed KMS key](../potential-threats.md#unauthorized-data-access-through-aws-managed-kms-key)): Your Amazon Kinesis Data Streams stream can be encrypted with the AWS managed key `aws/kinesis`, whose key policy AWS establishes and you do not manage. A same-account IAM principal with unintended read permissions on the stream, such as `kinesis:GetShardIterator` and `kinesis:GetRecords`, receives the stream's data records in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:GetRecords` | `$.ShardIterator`, `$.StreamARN` |
| `kinesis:GetShardIterator` | `$.ShardId`, `$.StreamARN`, `$.StreamName` |

### Threat.KINESIS.StreamConsumer.1

IAM principal, with IAM permissions to create or modify an Amazon Kinesis Data Streams stream consumer, can configure the stream consumer without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Kinesis Data Streams stream consumer can omit the required tags, or remove them later by calling `UntagResource`. A stream consumer left without those tags still receives records through enhanced fan-out and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:RegisterStreamConsumer` | `$.Tags{key}` |
| `kinesis:TagResource` | `$.Tags{key}` |
| `kinesis:UntagResource` | `$.TagKeys[*]` |

### Threat.KINESIS.StreamConsumer.2

My IAM principal, with IAM permissions on an untrusted Amazon Kinesis Data Streams stream consumer, can interact with the untrusted stream consumer, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.KINESIS.StreamConsumer.2](#mitigationkinesisstreamconsumer2)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon Kinesis Data Streams stream consumer in an account outside your organization can grant your principals access through its resource-based policy, together with a resource-based policy on its stream. Your principals with `kinesis:SubscribeToShard` permissions can then call `SubscribeToShard` with that consumer's ARN in `$.ConsumerARN` and a shard ID in `$.ShardId`. Setting `$.StartingPosition.Type` to `TRIM_HORIZON` starts delivery at the oldest record the shard still retains.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:SubscribeToShard` | `$.ConsumerARN`, `$.ShardId`, `$.StartingPosition.Type` |

### Threat.KINESIS.StreamConsumer.3

IAM principal, with IAM permissions on my Amazon Kinesis Data Streams stream consumer and access to an unexpected network, can interact with my stream consumer from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your stream consumer through the service's public endpoints or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your stream consumer can perform operations such as subscribing to the stream's shards, deregistering the consumer, or rewriting its resource-based policy from an unexpected network.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to a data stream or registered consumer. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:DeregisterStreamConsumer` | *(any parameter)* |
| `kinesis:PutResourcePolicy` | `$.Policy` |
| `kinesis:SubscribeToShard` | `$.ShardId`, `$.StartingPosition.Type` |

### Threat.KINESIS.StreamConsumer.4

Untrusted IAM principal, that has been granted access to my Amazon Kinesis Data Streams stream consumer through its resource-based policy, can use my stream consumer.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): A resource-based policy on your Amazon Kinesis Data Streams stream consumer can grant `kinesis:DescribeStreamConsumer` and `kinesis:SubscribeToShard` access to principals outside your organization. Such a principal can call `SubscribeToShard` with its own credentials to have your stream's retained and new records pushed to infrastructure it controls.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to a data stream or registered consumer. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kinesis:SubscribeToShard` | `$.ShardId`, `$.StartingPosition.Type` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.KINESIS.1

Amazon Kinesis Data Streams service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.KINESIS.2](#threatkinesis2)

**Implemented by:** [Implementation.KINESIS.1](#implementationkinesis1)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon Kinesis Data Streams API calls from your VPCs can target data streams and stream consumers in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.KINESIS.2

Amazon Kinesis Data Streams service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.KINESIS.1](#threatkinesis1)

**Implemented by:** [Implementation.KINESIS.2](#implementationkinesis2)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon Kinesis Data Streams API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.KINESIS.Channel.1

An Amazon Kinesis Data Streams channel should be configured to send delivery logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.KINESIS.Channel.4](#threatkinesischannel4), [Threat.KINESIS.Channel.5](#threatkinesischannel5)

**Implemented by:** [Implementation.KINESIS.Channel.1](#implementationkinesischannel1), [Implementation.KINESIS.Channel.2](#implementationkinesischannel2), [Implementation.KINESIS.Channel.3](#implementationkinesischannel3)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): Your Amazon Kinesis Data Streams channel writes delivery logs that record batch details, delivery failures such as `AccessDenied` errors, and error context, as its logging configuration specifies. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:CreateChannel` | `$.LoggingConfiguration.CloudWatchLogs.Enabled`, `$.LoggingConfiguration.CloudWatchLogs.LogGroupName` |
| `kinesis:UpdateChannel` | `$.LoggingConfiguration.CloudWatchLogs.Enabled`, `$.LoggingConfiguration.CloudWatchLogs.LogGroupName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:DescribeChannel` | `$.ChannelARN` |

### Mitigation.KINESIS.Channel.2

An Amazon Kinesis Data Streams channel's service execution role should be assumed only by Amazon Kinesis Data Streams acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.KINESIS.Channel.3](#threatkinesischannel3)

**Implemented by:** [Implementation.KINESIS.Channel.4](#implementationkinesischannel4), [Implementation.KINESIS.Channel.5](#implementationkinesischannel5), [Implementation.KINESIS.Channel.6](#implementationkinesischannel6), [Implementation.KINESIS.Channel.7](#implementationkinesischannel7)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): When you call `CreateChannel`, the `$.ServiceExecutionRoleARN` request parameter names your Amazon Kinesis Data Streams channel's service execution role, whose trust policy specifies which principals can assume it. Allowing only Amazon Kinesis Data Streams, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:CreateChannel` | `$.ServiceExecutionRoleARN` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:DescribeChannel` | `$.ChannelARN` |

### Mitigation.KINESIS.Channel.3

An Amazon Kinesis Data Streams channel's delivered data should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.KINESIS.Channel.1](#threatkinesischannel1)

**Implemented by:** [Implementation.KINESIS.Channel.8](#implementationkinesischannel8), [Implementation.KINESIS.Channel.9](#implementationkinesischannel9), [Implementation.KINESIS.Channel.10](#implementationkinesischannel10)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.EncryptionConfiguration.KeyId` request parameter identifies the AWS KMS customer managed key used to encrypt your Amazon Kinesis Data Streams channel's delivered data at rest. Using a customer managed key gives you control over the key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:CreateChannel` | `$.EncryptionConfiguration.KeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:DescribeChannel` | `$.ChannelARN` |

### Mitigation.KINESIS.Channel.4

An Amazon Kinesis Data Streams channel should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.KINESIS.Channel.2](#threatkinesischannel2)

**Implemented by:** [Implementation.KINESIS.Channel.11](#implementationkinesischannel11), [Implementation.KINESIS.Channel.12](#implementationkinesischannel12), [Implementation.KINESIS.Channel.13](#implementationkinesischannel13)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag a channel through the `$.Tags{key}` key-to-value map on `CreateChannel` or later through `TagResource`, separately from its source data stream. Owner and purpose tags help track ownership and the business function each channel supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:CreateChannel` | `$.Tags{key}` |
| `kinesis:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:ListTagsForResource` | `$.ResourceARN` |

### Mitigation.KINESIS.Stream.1

An Amazon Kinesis Data Streams stream should have encryption at rest enabled

**Goal:** [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest)

**Addresses:** [Threat.KINESIS.Stream.6](#threatkinesisstream6)

**Implemented by:** [Implementation.KINESIS.Stream.1](#implementationkinesisstream1), [Implementation.KINESIS.Stream.2](#implementationkinesisstream2), [Implementation.KINESIS.Stream.3](#implementationkinesisstream3), [ManagedControl.KINESIS.Stream.1](#managedcontrolkinesisstream1), [ManagedControl.KINESIS.Stream.2](#managedcontrolkinesisstream2)

**Scoping** (for [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest)): Once a `StartStreamEncryption` call with the `$.EncryptionType` request parameter set to `KMS` takes effect, your stream stores newly written records with server-side encryption. Enabling it helps protect your record payloads and partition keys.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:StartStreamEncryption` | `$.EncryptionType`, `$.KeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:DescribeStream` | `$.StreamARN`, `$.StreamName` |
| `kinesis:DescribeStreamSummary` | `$.StreamARN`, `$.StreamName` |

### Mitigation.KINESIS.Stream.2

An Amazon Kinesis Data Streams stream should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.KINESIS.Stream.8](#threatkinesisstream8)

**Implemented by:** [Implementation.KINESIS.Stream.4](#implementationkinesisstream4), [Implementation.KINESIS.Stream.5](#implementationkinesisstream5), [Implementation.KINESIS.Stream.6](#implementationkinesisstream6)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Amazon Kinesis Data Streams API calls to your stream can originate from any network, including unexpected networks, and your stream's resource-based policy specifies which principals can perform stream-level actions and under what conditions. A network perimeter helps you confirm that your stream can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:PutResourcePolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:GetResourcePolicy` | `$.ResourceARN` |

### Mitigation.KINESIS.Stream.3

IAM principals should be restricted to accessing only trusted Amazon Kinesis Data Streams stream resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.KINESIS.Stream.7](#threatkinesisstream7)

**Implemented by:** [Implementation.KINESIS.Stream.7](#implementationkinesisstream7)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on a Kinesis data stream in another account can grant your principals access to write and read its data records. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.KINESIS.Stream.4

An Amazon Kinesis Data Streams stream should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.KINESIS.Stream.2](#threatkinesisstream2), [Threat.KINESIS.Stream.4](#threatkinesisstream4), [Threat.KINESIS.Stream.6](#threatkinesisstream6), [Threat.KINESIS.Stream.9](#threatkinesisstream9), [Threat.KINESIS.Stream.11](#threatkinesisstream11)

**Implemented by:** [Implementation.KINESIS.Stream.2](#implementationkinesisstream2), [Implementation.KINESIS.Stream.8](#implementationkinesisstream8), [Implementation.KINESIS.Stream.9](#implementationkinesisstream9)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Server-side encryption encrypts records written to your Kinesis data stream at rest with the AWS KMS key in the `$.KeyId` request parameter of `StartStreamEncryption`. Choosing a customer managed key instead of the AWS managed `aws/kinesis` key gives you control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:StartStreamEncryption` | `$.KeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:DescribeStream` | `$.StreamARN`, `$.StreamName` |
| `kinesis:DescribeStreamSummary` | `$.StreamARN`, `$.StreamName` |

### Mitigation.KINESIS.Stream.5

An Amazon Kinesis Data Streams stream should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.KINESIS.Stream.10](#threatkinesisstream10)

**Implemented by:** [Implementation.KINESIS.Stream.5](#implementationkinesisstream5), [Implementation.KINESIS.Stream.10](#implementationkinesisstream10), [Implementation.KINESIS.Stream.11](#implementationkinesisstream11), [Implementation.KINESIS.Stream.12](#implementationkinesisstream12)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): Your Kinesis data stream supports a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your data streams to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:DeleteResourcePolicy` | `$.ResourceARN` |
| `kinesis:PutResourcePolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:GetResourcePolicy` | `$.ResourceARN` |

### Mitigation.KINESIS.Stream.6

An Amazon Kinesis Data Streams stream should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.KINESIS.Stream.3](#threatkinesisstream3)

**Implemented by:** [Implementation.KINESIS.Stream.13](#implementationkinesisstream13), [Implementation.KINESIS.Stream.14](#implementationkinesisstream14), [Implementation.KINESIS.Stream.15](#implementationkinesisstream15)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag your stream at creation by passing the `$.Tags{key}` key-to-value map to `CreateStream`, or later by calling `AddTagsToStream` or `TagResource`. Owner and purpose tags help track ownership and the business function each stream supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:AddTagsToStream` | `$.Tags{key}` |
| `kinesis:CreateStream` | `$.Tags{key}` |
| `kinesis:RemoveTagsFromStream` | `$.TagKeys[*]` |
| `kinesis:TagResource` | `$.Tags{key}` |
| `kinesis:UntagResource` | `$.TagKeys[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:ListTagsForResource` | `$.ResourceARN` |
| `kinesis:ListTagsForStream` | `$.StreamARN`, `$.StreamName` |

### Mitigation.KINESIS.Stream.7

An Amazon Kinesis Data Streams stream should have enhanced shard-level metrics enabled to collect detailed CloudWatch metrics

**Goal:** [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)

**Addresses:** [Threat.KINESIS.Stream.1](#threatkinesisstream1), [Threat.KINESIS.Stream.5](#threatkinesisstream5)

**Implemented by:** [Implementation.KINESIS.Stream.16](#implementationkinesisstream16), [Implementation.KINESIS.Stream.17](#implementationkinesisstream17), [Implementation.KINESIS.Stream.18](#implementationkinesisstream18)

**Scoping** (for [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)): Enhanced shard-level metrics for your stream, configured through the `$.ShardLevelMetrics[*]` list of metrics to enable, add per-shard CloudWatch metrics beyond the basic stream-level metrics. Collecting those metrics improves security visibility by providing finer-grained data for anomaly detection and incident response.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:EnableEnhancedMonitoring` | `$.ShardLevelMetrics[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:DescribeStream` | `$.StreamARN`, `$.StreamName` |
| `kinesis:DescribeStreamSummary` | `$.StreamARN`, `$.StreamName` |

### Mitigation.KINESIS.StreamConsumer.1

An Amazon Kinesis Data Streams stream consumer should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.KINESIS.StreamConsumer.3](#threatkinesisstreamconsumer3)

**Implemented by:** [Implementation.KINESIS.StreamConsumer.1](#implementationkinesisstreamconsumer1), [Implementation.KINESIS.StreamConsumer.2](#implementationkinesisstreamconsumer2), [Implementation.KINESIS.StreamConsumer.3](#implementationkinesisstreamconsumer3), [Implementation.KINESIS.StreamConsumer.4](#implementationkinesisstreamconsumer4)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Amazon Kinesis Data Streams API calls to your stream consumer can originate from the internet or from a VPC through an interface VPC endpoint (powered by AWS PrivateLink), and are authorized separately from requests to its parent stream. A network perimeter helps you confirm that your stream consumer can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:PutResourcePolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:GetResourcePolicy` | `$.ResourceARN` |

### Mitigation.KINESIS.StreamConsumer.2

IAM principals should be restricted to accessing only trusted Amazon Kinesis Data Streams stream consumer resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.KINESIS.StreamConsumer.2](#threatkinesisstreamconsumer2)

**Implemented by:** [Implementation.KINESIS.StreamConsumer.5](#implementationkinesisstreamconsumer5)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on a registered consumer in another account can grant your principals permission for the `kinesis:DescribeStreamConsumer` and `kinesis:SubscribeToShard` actions. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.KINESIS.StreamConsumer.3

An Amazon Kinesis Data Streams stream consumer should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.KINESIS.StreamConsumer.4](#threatkinesisstreamconsumer4)

**Implemented by:** [Implementation.KINESIS.StreamConsumer.3](#implementationkinesisstreamconsumer3), [Implementation.KINESIS.StreamConsumer.4](#implementationkinesisstreamconsumer4), [Implementation.KINESIS.StreamConsumer.6](#implementationkinesisstreamconsumer6), [Implementation.KINESIS.StreamConsumer.7](#implementationkinesisstreamconsumer7)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): Your Amazon Kinesis Data Streams stream consumer supports a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your stream consumers to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:PutResourcePolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:GetResourcePolicy` | `$.ResourceARN` |

### Mitigation.KINESIS.StreamConsumer.4

An Amazon Kinesis Data Streams stream consumer should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.KINESIS.StreamConsumer.1](#threatkinesisstreamconsumer1)

**Implemented by:** [Implementation.KINESIS.StreamConsumer.8](#implementationkinesisstreamconsumer8), [Implementation.KINESIS.StreamConsumer.9](#implementationkinesisstreamconsumer9), [Implementation.KINESIS.StreamConsumer.10](#implementationkinesisstreamconsumer10)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a stream consumer at registration through the `$.Tags{key}` key-to-value map on `RegisterStreamConsumer`, or later through `TagResource`, separately from the stream's tags. Owner and purpose tags help track ownership and the business function each stream consumer supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `kinesis:RegisterStreamConsumer` | `$.Tags{key}` |
| `kinesis:TagResource` | `$.Tags{key}` |
| `kinesis:UntagResource` | `$.TagKeys[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kinesis:ListTagsForResource` | `$.ResourceARN` |

---

## Implementations

### Implementation.KINESIS.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.KINESIS.1](#mitigationkinesis1)

**Scoping** (for [Mitigation.KINESIS.1](#mitigationkinesis1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Kinesis Data Streams API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.KINESIS.2

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.KINESIS.2](#mitigationkinesis2)

**Scoping** (for [Mitigation.KINESIS.2](#mitigationkinesis2)): This implementation guidance recommends governing Amazon Kinesis Data Streams API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Kinesis Data Streams API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.KINESIS.Channel.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::Channel`: `$.LoggingConfiguration.CloudWatchLogs.Enabled`, `$.LoggingConfiguration.CloudWatchLogs.LogGroupName`

**Implements:** [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1)

**Scoping** (for [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1)): This implementation guidance recommends validating `$.LoggingConfiguration.CloudWatchLogs.Enabled`, the delivery logging setting, for a value of true and `$.LoggingConfiguration.CloudWatchLogs.LogGroupName`, the log group that receives the delivery logs, for a log group you specify before provisioning. That check helps prevent an Amazon Kinesis Data Streams channel from being provisioned without configured delivery logging to CloudWatch Logs, which records delivery failures.

### Implementation.KINESIS.Channel.2

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`
- `kinesis:CreateChannel` — `$.LoggingConfiguration.CloudWatchLogs.Enabled`
- `kinesis:DeleteChannel`
- `kinesis:UpdateChannel` — `$.LoggingConfiguration.CloudWatchLogs.Enabled`, `$.LoggingConfiguration.CloudWatchLogs.LogGroupName`

**Implements:** [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1)

**Scoping** (for [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1)): This implementation guidance recommends recording `UpdateChannel` calls that set `$.LoggingConfiguration.CloudWatchLogs.Enabled`, whether delivery logging is enabled, and `$.LoggingConfiguration.CloudWatchLogs.LogGroupName`, the log group that receives delivery logs. Recording these calls alongside `DeleteChannel` and the CloudWatch Logs `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` calls for that log group helps you detect changes that disable or weaken delivery logging or erase its log records. Recording `CreateChannel` as well lets you detect an Amazon Kinesis Data Streams channel created without this logging.

### Implementation.KINESIS.Channel.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kinesis:ListChannels`; check `$.ChannelSummaries[*].ChannelARN`
2. Call `kinesis:DescribeChannel` with `$.ChannelARN`; check `$.ChannelDescription.LoggingConfiguration.CloudWatchLogs.Enabled`, `$.ChannelDescription.LoggingConfiguration.CloudWatchLogs.LogGroupName`

**Implements:** [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1)

**Scoping** (for [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1)): This implementation guidance recommends reading `$.ChannelDescription.LoggingConfiguration.CloudWatchLogs.Enabled`, whether delivery logging is enabled, and `$.ChannelDescription.LoggingConfiguration.CloudWatchLogs.LogGroupName`, the receiving log group, from `DescribeChannel` for each channel that `ListChannels` returns. Flagging channels with this logging disabled, or with a log group other than one you specify, helps you detect gaps in delivery logging to CloudWatch Logs.

### Implementation.KINESIS.Channel.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::Channel`: `$.ServiceExecutionRoleARN`

**Implements:** [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2)

**Scoping** (for [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2)): This implementation guidance recommends validating the trust policy of `$.ServiceExecutionRoleARN`, your channel's service execution role, including source conditions on service principals, before provisioning. This helps prevent the channel from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain.

The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KINESIS.Channel.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kinesis:ListChannels`; check `$.ChannelSummaries[*].ChannelARN`
2. Call `kinesis:DescribeChannel` with `$.ChannelARN`; check `$.ChannelDescription.ServiceExecutionRoleARN`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2)

**Scoping** (for [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2)): This implementation guidance recommends reading `$.ChannelDescription.ServiceExecutionRoleARN`, your channel's service execution role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KINESIS.Channel.6

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `kinesis.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2)

**Scoping** (for [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Kinesis Data Streams channel's service execution role, `$.ServiceExecutionRoleARN`, to the `kinesis.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Kinesis Data Streams from assuming the role on behalf of channels outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.KINESIS.Channel.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2)

**Scoping** (for [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Kinesis Data Streams channel's service execution role, `$.ServiceExecutionRoleARN`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.KINESIS.Channel.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::Channel`: `$.EncryptionConfiguration.KeyId`

**Implements:** [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3)

**Scoping** (for [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3)): This implementation guidance recommends validating `$.EncryptionConfiguration.KeyId`, the AWS KMS key that encrypts the data your Amazon Kinesis Data Streams channel delivers, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a Kinesis Data Streams channel from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.KINESIS.Channel.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kinesis:ListChannels`; check `$.ChannelSummaries[*].ChannelARN`
2. Call `kinesis:DescribeChannel` with `$.ChannelARN`; check `$.ChannelDescription.EncryptionConfiguration.KeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3)

**Scoping** (for [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3)): This implementation guidance recommends reading `$.ChannelDescription.EncryptionConfiguration.KeyId`, the AWS KMS key that encrypts your channel's delivered data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging Amazon Kinesis Data Streams channels whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.KINESIS.Channel.10

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3tables:CreateTable` | `*` | `aws:RequestTag/TableName`, `s3tables:KMSKeyArn` |

**Implements:** [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3)

**Scoping** (for [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3)): This implementation guidance recommends applying the `s3tables:KMSKeyArn` condition key in a service control policy (SCP) to govern `s3tables:CreateTable`, scoped by `aws:RequestTag/TableName`. This condition helps prevent creating a Kinesis Data Streams channel's streaming table without an approved customer managed key at `$.EncryptionConfiguration.KeyId`, the key that encrypts delivered data.

**Reference:** `s3tables:CreateTable` natively accepts only customer managed keys for SSE-KMS table encryption, because Amazon S3 Tables doesn't support AWS managed keys. The `s3tables:KMSKeyArn` condition adds a check that the table is encrypted with one of the approved customer managed keys you specify.

### Implementation.KINESIS.Channel.11

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::Channel`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4)

**Scoping** (for [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an Amazon Kinesis Data Streams channel that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.KINESIS.Channel.12

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kinesis:ListChannels`; check `$.ChannelSummaries[*].ChannelARN`
2. Call `kinesis:ListTagsForResource` with `$.ResourceARN`; check `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4)

**Scoping** (for [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4)): This implementation guidance recommends reading `$.Tags[*].Key` on each Amazon Kinesis Data Streams channel listed through `$.ChannelSummaries[*].ChannelARN` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Kinesis Data Streams channel to an accountable owner and the business function it supports.

### Implementation.KINESIS.Channel.13

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kinesis:CreateChannel` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kinesis:TagResource` | `arn:aws:kinesis:*:*:channel/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kinesis:UntagResource` | `arn:aws:kinesis:*:*:channel/*` | `aws:TagKeys` |

**Implements:** [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4)

**Scoping** (for [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4)): This implementation guidance recommends restricting `kinesis:CreateChannel` and `kinesis:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Kinesis Data Streams channel without the owner and purpose tag keys, or removing them through `kinesis:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.KINESIS.Stream.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::Stream`: `$.StreamEncryption.EncryptionType`, `$.StreamEncryption.KeyId`

**Implements:** [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1)

**Scoping** (for [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1)): This implementation guidance recommends validating that `$.StreamEncryption.EncryptionType`, the server-side encryption type, is set to KMS and `$.StreamEncryption.KeyId` names a key before provisioning a Kinesis data stream. This helps prevent the Kinesis data stream from being provisioned without encryption at rest.

### Implementation.KINESIS.Stream.2

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `kinesis:GetRecords`
- `kinesis:GetShardIterator`

**Implements:** [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)

**Scoping** (for [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)): This implementation guidance recommends recording `GetRecords` and `GetShardIterator` calls against your Amazon Kinesis Data Streams stream, along with the identity that made each call. Recording those calls helps you detect and investigate authorized-but-unexpected access to the data protected by your customer managed key.

**Scoping** (for [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1)): This implementation guidance recommends recording `GetShardIterator` and `GetRecords` calls against your Amazon Kinesis Data Streams stream, along with the identity that made each call. Recording those calls helps you detect and investigate reads of your stream's records.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record those reads. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.KINESIS.Stream.3

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Kinesis::Stream`: `$.configuration.StreamEncryption.EncryptionType`

**Implements:** [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1)

**Scoping** (for [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1)): This implementation guidance recommends flagging a Kinesis data stream whose `$.configuration.StreamEncryption.EncryptionType`, the stream's server-side encryption type, is not set to `KMS`. Surfacing those data streams helps you detect where incoming data records are stored unencrypted.

### Implementation.KINESIS.Stream.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2)

**Scoping** (for [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2)): This implementation guidance recommends validating `$.ResourcePolicy`, your stream's resource-based policy, for network condition keys such as `aws:SourceVpc` and `aws:VpceOrgID` before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your stream.

**Data perimeter** (for [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2)): CloudFormation Hooks help prevent developers from specifying a `$.ResourcePolicy` value that grants access to your stream from unexpected networks. The hook evaluates each `AWS::Kinesis::ResourcePolicy` resource before provisioning and can fail the operation when its policy lacks network restrictions.
- [AWS::Kinesis::ResourcePolicy resource type reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kinesis-resourcepolicy.html)
- [ResourcePolicy property of AWS::Kinesis::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kinesis-resourcepolicy.html#cfn-kinesis-resourcepolicy-resourcepolicy)

### Implementation.KINESIS.Stream.5

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `kinesis:PutResourcePolicy` — `$.Policy`

**Implements:** [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2), [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)

**Scoping** (for [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)): This implementation guidance recommends monitoring CloudTrail management events for `PutResourcePolicy` calls against your Kinesis data streams. Reviewing `$.Policy`, the resource-based policy document that names the principals granted access to your stream, helps you detect grants to identities outside your organization.

**Scoping** (for [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2)): This implementation guidance recommends flagging `PutResourcePolicy` management events so you can review `$.Policy`, the resource-based policy document attached to your stream. Because each call overwrites the existing policy, flagging these events helps you detect changes that could weaken conditions restricting stream access to expected networks.

**Data perimeter:** Monitoring `PutResourcePolicy` calls in your environment, focusing on `$.Policy`, helps you identify stream policy changes that could allow access from unexpected networks. When a change needs correction, you can remediate it with the responsive controls of your choice.
- [PutResourcePolicy Policy request parameter (Amazon Kinesis Data Streams API Reference)](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html#Streams-PutResourcePolicy-request-Policy)
- [PutResourcePolicy (Amazon Kinesis Data Streams API Reference)](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html)

**Data perimeter:** Your stream's resource-based policy can grant permissions on your stream to other AWS accounts, IAM users, and IAM roles. Monitoring `PutResourcePolicy` calls and their `$.Policy` request parameter gives you visibility into each change to the principals that policy names. When you find a grant to an identity outside your organization, you can remediate it with the responsive controls of your choice.
- [PutResourcePolicy Policy request parameter](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html#Streams-PutResourcePolicy-request-Policy)
- [Amazon Kinesis Data Streams PutResourcePolicy API reference](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html)

### Implementation.KINESIS.Stream.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kinesis:PutResourcePolicy` | `arn:aws:kinesis:*:*:stream/*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2)

**Scoping** (for [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2)): This implementation guidance recommends restricting `kinesis:PutResourcePolicy` in a service control policy (SCP), while exempting principals tagged for exclusion from the identity perimeter (`aws:PrincipalTag/dp:exclude:identity`). This helps prevent other principals in your organization from changing a stream's resource-based policy in ways that could allow access from unexpected networks.

**Data perimeter:** Resource control policies (RCPs) don't currently apply to Amazon Kinesis Data Streams actions. Your stream's resource-based policy can grant principals in other accounts access to the stream and set conditions on that access. Restricting `kinesis:PutResourcePolicy` permissions to select principals with a service control policy (SCP) helps prevent other principals in your organization from changing that policy.
- [PutResourcePolicy API reference for Amazon Kinesis Data Streams](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html)
- [Example SCP that restricts resource-based policy configuration](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.KINESIS.Stream.7

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.KINESIS.Stream.3](#mitigationkinesisstream3)

**Scoping** (for [Mitigation.KINESIS.Stream.3](#mitigationkinesisstream3)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Kinesis Data Streams API calls. As a result, your identities are restricted from accessing data streams outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.KINESIS.Stream.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::Stream`: `$.StreamEncryption.KeyId`

**Implements:** [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)

**Scoping** (for [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)): This implementation guidance recommends validating `$.StreamEncryption.KeyId`, the AWS KMS key that encrypts records written to your Kinesis data stream, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a Kinesis data stream from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.KINESIS.Stream.9

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Kinesis::Stream`: `$.configuration.StreamEncryption.EncryptionType`, `$.configuration.StreamEncryption.KeyId`

**Implements:** [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)

**Scoping** (for [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4)): This implementation guidance recommends reading `$.configuration.StreamEncryption.KeyId`, the KMS key that encrypts your data stream's records at rest, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging Kinesis data streams whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.KINESIS.Stream.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)

**Scoping** (for [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)): This implementation guidance recommends validating `$.ResourcePolicy`, the resource-based policy for your Kinesis data stream, before provisioning your data stream policy. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Data perimeter** (for [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)): A resource-based policy on your data stream can grant other AWS accounts, IAM users, or IAM roles access to the stream. A CloudFormation Hook helps prevent an `AWS::Kinesis::ResourcePolicy` resource from being provisioned when its `$.ResourcePolicy` grants permissions beyond the trusted identities you allowlist. The hook helps you maintain an identity perimeter in which only trusted identities can access your resources.
- [AWS::Kinesis::ResourcePolicy resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kinesis-resourcepolicy.html)
- [ResourcePolicy property of AWS::Kinesis::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kinesis-resourcepolicy.html#cfn-kinesis-resourcepolicy-resourcepolicy)

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KINESIS.Stream.11

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Kinesis::ResourcePolicy`: `$.configuration.ResourcePolicy`

**Implements:** [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)

**Scoping** (for [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)): This implementation guidance recommends reading `$.configuration.ResourcePolicy`, the resource-based policy attached to your data stream, and evaluating it for public access, access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your Kinesis data stream that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KINESIS.Stream.12

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kinesis:PutResourcePolicy` | `*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)

**Scoping** (for [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to restrict `kinesis:PutResourcePolicy` to IAM principals you tag for exemption. This helps prevent other principals in your organization from attaching resource-based policies that share your streams with identities outside your organization.

**Data perimeter:** Amazon Kinesis Data Streams is not yet supported by resource control policies (RCPs). Restricting which principals can attach resource-based policies helps you keep cross-account sharing of your streams under central review. Because the `aws:PrincipalTag/dp:exclude:identity` condition key drives the exemption, protect that principal tag from unauthorized changes.
- [PutResourcePolicy - Amazon Kinesis Data Streams API Reference](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html)
- [Example SCP: Restrict resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.KINESIS.Stream.13

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::Stream`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6)

**Scoping** (for [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an Amazon Kinesis data stream that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.KINESIS.Stream.14

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Kinesis::Stream`: `$.configuration.Tags[*].Key`, `$.configuration.Tags[*].Value`

**Implements:** [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6)

**Scoping** (for [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Amazon Kinesis Data Streams stream and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Kinesis Data Streams stream to an accountable owner and the business function it supports.

### Implementation.KINESIS.Stream.15

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kinesis:AddTagsToStream`, `kinesis:TagResource` | `arn:aws:kinesis:*:*:stream/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kinesis:CreateStream` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kinesis:RemoveTagsFromStream`, `kinesis:UntagResource` | `arn:aws:kinesis:*:*:stream/*` | `aws:TagKeys` |

**Implements:** [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6)

**Scoping** (for [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6)): This implementation guidance recommends restricting `kinesis:CreateStream` and `kinesis:AddTagsToStream` and `kinesis:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Kinesis Data Streams stream without the owner and purpose tag keys, or removing them through `kinesis:RemoveTagsFromStream` and `kinesis:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.KINESIS.Stream.16

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::Stream`: `$.DesiredShardLevelMetrics[*]`

**Implements:** [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7)

**Scoping** (for [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7)): This implementation guidance recommends validating `$.DesiredShardLevelMetrics[*]`, the stream's enhanced shard-level metrics list, set to `ALL` or to specific shard-level metrics before provisioning. That validation helps address the mitigation by preventing an Amazon Kinesis data stream from being provisioned without detailed CloudWatch metrics.

### Implementation.KINESIS.Stream.17

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `kinesis:DisableEnhancedMonitoring`

**Implements:** [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7)

**Scoping** (for [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7)): This implementation guidance recommends recording `DisableEnhancedMonitoring` calls. Watching those calls helps address the mitigation by surfacing attempts to stop the enhanced shard-level metrics for your Kinesis data stream.

### Implementation.KINESIS.Stream.18

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kinesis:ListStreams`; check `$.StreamSummaries[*].StreamARN`
2. Call `kinesis:DescribeStreamSummary` with `$.StreamARN`; check `$.StreamDescriptionSummary.EnhancedMonitoring[*].ShardLevelMetrics[*]`

**Implements:** [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7)

**Scoping** (for [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7)): This implementation guidance recommends reading `$.StreamDescriptionSummary.EnhancedMonitoring[*].ShardLevelMetrics[*]`, the list of enhanced shard-level metrics enabled on your Kinesis data stream. Flagging any data stream whose list is empty or omits a metric you require helps address the mitigation by identifying where enhanced shard-level metrics are not collected.

### Implementation.KINESIS.StreamConsumer.1

*Resource policy — Preventive*

Attaches to `AWS::Kinesis::StreamConsumer` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kinesis:DescribeStreamConsumer`, `kinesis:SubscribeToShard` | `arn:${Partition}:kinesis:${Region}:${Account}:${StreamType}/${StreamName}/consumer/${ConsumerName}:${ConsumerCreationTimpstamp}` | `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`) |

**Implements:** [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1)): This implementation guidance recommends governing Amazon Kinesis Data Streams API calls against your registered stream consumer with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in its resource-based policy. These conditions help restrict `DescribeStreamConsumer` and `SubscribeToShard` calls to expected networks, while exempting AWS services acting on your behalf (`aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** Confirm that resource-based policies grant access only to expected networks. As a defense-in-depth measure, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.KINESIS.StreamConsumer.2

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1)): This implementation guidance recommends validating `$.ResourcePolicy`, your consumer's resource-based policy, for network condition keys such as `aws:SourceVpc` and `aws:VpceOrgID` before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your stream consumer.

**Data perimeter** (for [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1)): `AWS::Kinesis::ResourcePolicy` attaches a resource-based policy to a data stream or to a registered consumer through `$.ResourcePolicy`. A CloudFormation Hook on this resource type helps prevent your developers from provisioning a consumer policy that grants permissions to unexpected networks.
- [AWS::Kinesis::ResourcePolicy resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kinesis-resourcepolicy.html)
- [ResourcePolicy property of AWS::Kinesis::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kinesis-resourcepolicy.html#cfn-kinesis-resourcepolicy-resourcepolicy)

### Implementation.KINESIS.StreamConsumer.3

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `kinesis:PutResourcePolicy` — `$.Policy`, `$.ResourceARN`

**Implements:** [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1), [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1)): This implementation guidance recommends flagging AWS CloudTrail management events for `PutResourcePolicy` calls whose `$.ResourceARN`, the ARN of the targeted resource, names your stream consumer. Each call attaches or overwrites the resource-based policy on that consumer. Reviewing `$.Policy`, the policy document the call carries, helps you detect changes to network-origin conditions that may permit access from unexpected networks.

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)): This implementation guidance recommends monitoring CloudTrail management events for `PutResourcePolicy` calls where `$.ResourceARN`, the resource that receives the policy, is your enhanced fan-out consumer. Flagging changes to `$.Policy`, the policy document naming which principals can act on your consumer, helps you detect grants to identities outside your organization.

**Data perimeter:** Each `PutResourcePolicy` call attaches or overwrites the resource-based policy on your consumer with the document in `$.Policy`. For your identity perimeter, review that document on each call to verify that it names only trusted identities. When a change grants access to identities outside your organization, you can remediate it with the responsive controls of your choice.
- [PutResourcePolicy Policy request parameter](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html#Streams-PutResourcePolicy-request-Policy)
- [Amazon Kinesis Data Streams PutResourcePolicy API reference](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html)

**Data perimeter:** Monitoring `PutResourcePolicy` calls in CloudTrail management events helps you detect changes to the resource-based policy on your consumer. Inspecting `$.Policy`, the policy document each call carries, helps you assess whether a change weakens your network perimeter. You can then remediate with the responsive controls of your choice.
- [PutResourcePolicy Policy request parameter](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html#Streams-PutResourcePolicy-request-Policy)
- [PutResourcePolicy API reference](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html)

### Implementation.KINESIS.StreamConsumer.4

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kinesis:PutResourcePolicy` | `arn:aws:kinesis:*:*:*/*/consumer/*:*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1), [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `kinesis:PutResourcePolicy` on your registered consumers. As a result, principals you have not designated are restricted from attaching or replacing the resource-based policy that can limit consumer access to expected networks.

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `kinesis:PutResourcePolicy` on your enhanced fan-out consumers. As a result, principals in your organization without that tag are restricted from setting `$.Policy`, the consumer's resource-based policy. This helps limit who can grant identities outside your organization permissions on your consumers.

**Data perimeter:** A consumer's resource-based policy can grant principals in other accounts permission to describe and subscribe to that consumer. Because resource control policies (RCPs) currently do not apply to Amazon Kinesis Data Streams, you cannot use an RCP to restrict that access centrally. Restricting `kinesis:PutResourcePolicy` to select principals with a service control policy (SCP) helps limit who can add or replace those grants.
- [PutResourcePolicy – Amazon Kinesis Data Streams API Reference](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html)
- [Example SCP: Restrict resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

**Data perimeter:** Amazon Kinesis Data Streams does not yet support resource control policies (RCPs). You can instead apply network perimeter conditions in the resource-based policy on each consumer. Restricting `kinesis:PutResourcePolicy` permissions to select principals helps prevent other principals in your member accounts from replacing that policy and removing those conditions.
- [Amazon Kinesis Data Streams API Reference: PutResourcePolicy](https://docs.aws.amazon.com/kinesis/latest/APIReference/API_PutResourcePolicy.html)
- [Example SCP: Restrict resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.KINESIS.StreamConsumer.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.KINESIS.StreamConsumer.2](#mitigationkinesisstreamconsumer2)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.2](#mitigationkinesisstreamconsumer2)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Kinesis Data Streams API calls. As a result, your identities are restricted from accessing stream consumers outside your organization, with `RegisterStreamConsumer` and `ListStreamConsumers` calls evaluated against the parent stream.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.KINESIS.StreamConsumer.6

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)): This implementation guidance recommends validating `$.ResourcePolicy`, the resource-based policy for your Amazon Kinesis Data Streams registered consumer, before provisioning the consumer policy. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Data perimeter** (for [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)): A hook can validate `$.ResourcePolicy` on each `AWS::Kinesis::ResourcePolicy` resource in your templates. It helps prevent your developers from specifying a policy that grants permissions to identities outside your organization. This guide applies that hook to the policy for your registered consumer, as part of your identity perimeter.
- [AWS::Kinesis::ResourcePolicy resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kinesis-resourcepolicy.html)
- [ResourcePolicy property of AWS::Kinesis::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-kinesis-resourcepolicy.html#cfn-kinesis-resourcepolicy-resourcepolicy)

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KINESIS.StreamConsumer.7

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Kinesis::ResourcePolicy`: `$.configuration.ResourcePolicy`

**Implements:** [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3)): This implementation guidance recommends reading `$.configuration.ResourcePolicy`, the consumer's resource-based policy, and evaluating it for public access, access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your Amazon Kinesis Data Streams enhanced fan-out consumer that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions.

The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KINESIS.StreamConsumer.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Kinesis::StreamConsumer`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an Amazon Kinesis Data Streams stream consumer that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.KINESIS.StreamConsumer.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kinesis:ListStreams`; check `$.StreamSummaries[*].StreamARN`
2. Call `kinesis:ListStreamConsumers` with `$.StreamARN`; check `$.Consumers[*].ConsumerARN`
3. Call `kinesis:ListTagsForResource` with `$.ResourceARN`; check `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4)): This implementation guidance recommends reading `$.Tags[*].Key` on each stream consumer listed through `$.Consumers[*].ConsumerARN` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each stream consumer to an accountable owner and the business function it supports.

### Implementation.KINESIS.StreamConsumer.10

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kinesis:RegisterStreamConsumer` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kinesis:TagResource` | `arn:aws:kinesis:*:*:*/*/consumer/*:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kinesis:UntagResource` | `arn:aws:kinesis:*:*:*/*/consumer/*:*` | `aws:TagKeys` |

**Implements:** [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4)

**Scoping** (for [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4)): This implementation guidance recommends restricting `kinesis:RegisterStreamConsumer` and `kinesis:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Kinesis Data Streams enhanced fan-out consumer without the owner and purpose tag keys, or removing them through `kinesis:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### ManagedControl.KINESIS.Stream.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if Amazon Kinesis streams are encrypted at rest with server-side encryption

**Aliases:** `CONFIG.KINESIS.DT.2`

**Identifier:** `KINESIS_STREAM_ENCRYPTED`

**ARN:** `arn:aws:controlcatalog:::control/6u0kww8esj0lcjf72i3duupeu`

Checks if Amazon Kinesis streams are encrypted at rest with server-side encryption. The rule is NON_COMPLIANT for a Kinesis stream if 'StreamEncryption' is not present.

**Implements:** [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1)

### ManagedControl.KINESIS.Stream.2

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require any Amazon Kinesis data stream to have encryption at rest configured

**Aliases:** `CT.KINESIS.PR.1`

**ARN:** `arn:aws:controlcatalog:::control/87jalnn3gng30z1rma3o3dm9b`

This control checks whether Amazon Kinesis data streams are encrypted at rest with server-side encryption.

**Implements:** [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1)

---

## Appendix

### Resources

#### AccountSetting

*CONFIGURATION*

The Kinesis Data Streams account setting is a per-Region configuration that applies to all on-demand data streams in an AWS account. Its main control selects between the standard on-demand mode and the On-demand Advantage mode.

- 2 operations, 0 threats, 0 mitigations

#### Channel

*INTEGRATION*

A channel continuously delivers records from an on-demand Kinesis data stream to Amazon S3 storage without consumer applications or compute to manage. It reads the source stream, batches records, and writes them to the destination within a configurable freshness window of five to fifteen minutes.

- IAM resource ARN: `arn:${Partition}:kinesis:${Region}:${Account}:channel/${ChannelId}`
- CloudFormation: `AWS::Kinesis::Channel`
- 8 operations, 5 threats, 4 mitigations

#### Stream

*DATA_STORE*

A Kinesis data stream collects and durably stores continuously generated data records so applications can process them in real time. Producers such as applications, devices, and other AWS services write records to the stream. Multiple consuming applications can read the same data independently and concurrently.

- IAM resource ARN: `arn:${Partition}:kinesis:${Region}:${Account}:stream/${StreamName}`
- CloudFormation: `AWS::Kinesis::Stream`, `AWS::Kinesis::ResourcePolicy`
- AWS Config: `AWS::Kinesis::Stream`, `AWS::Kinesis::ResourcePolicy`
- 33 operations, 11 threats, 7 mitigations

#### StreamConsumer

*INTEGRATION*

A stream consumer is a registered reader of an Amazon Kinesis data stream that uses enhanced fan-out. Each registered consumer receives its own dedicated read throughput for every shard it subscribes to, independent of other applications reading the same stream.

- IAM resource ARN: `arn:${Partition}:kinesis:${Region}:${Account}:${StreamType}/${StreamName}/consumer/${ConsumerName}:${ConsumerCreationTimpstamp}`
- CloudFormation: `AWS::Kinesis::ResourcePolicy`, `AWS::Kinesis::StreamConsumer`
- AWS Config: `AWS::Kinesis::ResourcePolicy`, `AWS::Kinesis::StreamConsumer`
- 11 operations, 4 threats, 4 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AddTagsToStream` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6) |
| `CreateChannel` | DOCUMENTATION | [Channel](#channel) | [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1), [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2), [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3), [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4) |
| `CreateStream` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4), [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6), [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7) |
| `DecreaseStreamRetentionPeriod` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `DeleteChannel` | DOCUMENTATION | [Channel](#channel) |  |
| `DeleteResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream), [StreamConsumer](#streamconsumer) | [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5) |
| `DeleteStream` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2) |
| `DeregisterStreamConsumer` | DOCUMENTATION, DATA_PERIMETER | [StreamConsumer](#streamconsumer) | [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1) |
| `DescribeAccountSettings` | DOCUMENTATION | [AccountSetting](#accountsetting) |  |
| `DescribeChannel` | DOCUMENTATION | [Channel](#channel) | [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1), [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2), [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3) |
| `DescribeLimits` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `DescribeStream` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4), [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7) |
| `DescribeStreamConsumer` | DOCUMENTATION, DATA_PERIMETER | [StreamConsumer](#streamconsumer) |  |
| `DescribeStreamSummary` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4), [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7) |
| `DisableEnhancedMonitoring` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7) |
| `EnableEnhancedMonitoring` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7) |
| `GetRecords` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.1](#mitigationkinesis1), [Mitigation.KINESIS.2](#mitigationkinesis2), [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2), [Mitigation.KINESIS.Stream.3](#mitigationkinesisstream3), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4), [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5) |
| `GetResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream), [StreamConsumer](#streamconsumer) | [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2), [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5), [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1), [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3) |
| `GetShardIterator` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.2](#mitigationkinesis2), [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2), [Mitigation.KINESIS.Stream.3](#mitigationkinesisstream3), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4), [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5) |
| `IncreaseStreamRetentionPeriod` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `ListChannels` | DOCUMENTATION | [Channel](#channel) |  |
| `ListShards` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `ListStreamConsumers` | DOCUMENTATION, DATA_PERIMETER | [StreamConsumer](#streamconsumer) |  |
| `ListStreams` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Stream](#stream), [StreamConsumer](#streamconsumer) | [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4), [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6), [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4) |
| `ListTagsForStream` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6) |
| `MergeShards` | DOCUMENTATION | [Stream](#stream) |  |
| `PutRecord` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.1](#mitigationkinesis1), [Mitigation.KINESIS.2](#mitigationkinesis2), [Mitigation.KINESIS.Stream.3](#mitigationkinesisstream3), [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5) |
| `PutRecords` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.1](#mitigationkinesis1), [Mitigation.KINESIS.2](#mitigationkinesis2), [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2), [Mitigation.KINESIS.Stream.3](#mitigationkinesisstream3) |
| `PutResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream), [StreamConsumer](#streamconsumer) | [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2), [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5), [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1), [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3) |
| `RegisterStreamConsumer` | DOCUMENTATION, DATA_PERIMETER | [StreamConsumer](#streamconsumer) | [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4) |
| `RemoveTagsFromStream` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6) |
| `SplitShard` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `StartStreamEncryption` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4) |
| `StopStreamEncryption` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4) |
| `SubscribeToShard` | DOCUMENTATION, DATA_PERIMETER | [StreamConsumer](#streamconsumer) | [Mitigation.KINESIS.1](#mitigationkinesis1), [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1), [Mitigation.KINESIS.StreamConsumer.2](#mitigationkinesisstreamconsumer2), [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3) |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Stream](#stream), [StreamConsumer](#streamconsumer) | [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4), [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6), [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Stream](#stream), [StreamConsumer](#streamconsumer) | [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4), [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6), [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4) |
| `UpdateAccountSettings` | DOCUMENTATION | [AccountSetting](#accountsetting) |  |
| `UpdateChannel` | DOCUMENTATION | [Channel](#channel) | [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1) |
| `UpdateMaxRecordSize` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `UpdateShardCount` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `UpdateStreamMode` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `UpdateStreamRecordDistributionStrategy` | DOCUMENTATION | [Stream](#stream) |  |
| `UpdateStreamWarmThroughput` | DOCUMENTATION | [Stream](#stream) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (11 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | yes | [Mitigation.KINESIS.Channel.1](#mitigationkinesischannel1) |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | yes | [Mitigation.KINESIS.Stream.1](#mitigationkinesisstream1) |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | — |  |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | — |  |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | yes | [Mitigation.KINESIS.Stream.7](#mitigationkinesisstream7) |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | — |  |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | — |  |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | — |  |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.KINESIS.2](#mitigationkinesis2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.KINESIS.Stream.5](#mitigationkinesisstream5), [Mitigation.KINESIS.StreamConsumer.3](#mitigationkinesisstreamconsumer3) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.KINESIS.Channel.3](#mitigationkinesischannel3), [Mitigation.KINESIS.Stream.4](#mitigationkinesisstream4) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | yes | [Mitigation.KINESIS.Stream.2](#mitigationkinesisstream2), [Mitigation.KINESIS.StreamConsumer.1](#mitigationkinesisstreamconsumer1) |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.KINESIS.Stream.3](#mitigationkinesisstream3), [Mitigation.KINESIS.StreamConsumer.2](#mitigationkinesisstreamconsumer2) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.KINESIS.1](#mitigationkinesis1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.KINESIS.Channel.4](#mitigationkinesischannel4), [Mitigation.KINESIS.Stream.6](#mitigationkinesisstream6), [Mitigation.KINESIS.StreamConsumer.4](#mitigationkinesisstreamconsumer4) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.KINESIS.Channel.2](#mitigationkinesischannel2) |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | — |  |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | — |  |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | — |  |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.KINESIS.1](#threatkinesis1), [Threat.KINESIS.2](#threatkinesis2), [Threat.KINESIS.Channel.3](#threatkinesischannel3), [Threat.KINESIS.Stream.4](#threatkinesisstream4), [Threat.KINESIS.Stream.6](#threatkinesisstream6), [Threat.KINESIS.Stream.7](#threatkinesisstream7), [Threat.KINESIS.Stream.9](#threatkinesisstream9), [Threat.KINESIS.Stream.10](#threatkinesisstream10), [Threat.KINESIS.Stream.11](#threatkinesisstream11), [Threat.KINESIS.StreamConsumer.2](#threatkinesisstreamconsumer2), [Threat.KINESIS.StreamConsumer.4](#threatkinesisstreamconsumer4) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.KINESIS.Channel.1](#threatkinesischannel1), [Threat.KINESIS.Stream.2](#threatkinesisstream2) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.KINESIS.1](#threatkinesis1), [Threat.KINESIS.2](#threatkinesis2), [Threat.KINESIS.Channel.3](#threatkinesischannel3), [Threat.KINESIS.Stream.6](#threatkinesisstream6), [Threat.KINESIS.Stream.7](#threatkinesisstream7), [Threat.KINESIS.Stream.8](#threatkinesisstream8), [Threat.KINESIS.Stream.9](#threatkinesisstream9), [Threat.KINESIS.Stream.10](#threatkinesisstream10), [Threat.KINESIS.Stream.11](#threatkinesisstream11), [Threat.KINESIS.StreamConsumer.3](#threatkinesisstreamconsumer3), [Threat.KINESIS.StreamConsumer.4](#threatkinesisstreamconsumer4) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.KINESIS.Channel.2](#threatkinesischannel2), [Threat.KINESIS.Channel.4](#threatkinesischannel4), [Threat.KINESIS.Channel.5](#threatkinesischannel5), [Threat.KINESIS.Stream.1](#threatkinesisstream1), [Threat.KINESIS.Stream.3](#threatkinesisstream3), [Threat.KINESIS.Stream.4](#threatkinesisstream4), [Threat.KINESIS.Stream.5](#threatkinesisstream5), [Threat.KINESIS.Stream.8](#threatkinesisstream8), [Threat.KINESIS.StreamConsumer.1](#threatkinesisstreamconsumer1), [Threat.KINESIS.StreamConsumer.3](#threatkinesisstreamconsumer3) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.KINESIS.Channel.1](#threatkinesischannel1), [Threat.KINESIS.Stream.2](#threatkinesisstream2) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.KINESIS.Channel.3](#threatkinesischannel3), [Threat.KINESIS.Stream.8](#threatkinesisstream8), [Threat.KINESIS.Stream.10](#threatkinesisstream10), [Threat.KINESIS.StreamConsumer.3](#threatkinesisstreamconsumer3), [Threat.KINESIS.StreamConsumer.4](#threatkinesisstreamconsumer4) |
