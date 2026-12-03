# AWS CloudTrail (cloudtrail) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

AWS CloudTrail records actions taken by users, roles, and AWS services in your AWS account as events. It captures activity from the AWS Management Console, command line tools, SDKs, and APIs. This helps you determine which identity took an action, on which resource, and at what time.

35 threats and 27 mitigations across 10 resource types and 60 API operations. 13 of 38 mitigation goals are covered, implemented by 88 implementations.

Source service model: [cloudtrail](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/cloudtrail/service/2013-11-01/cloudtrail-2013-11-01.json)

---

## Threat Summary

### [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.Dashboard.5](#threatcloudtraildashboard5) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an AWS CloudTrail dashboard through its resource-based policy, may be able to cause that AWS service to interact with the dashboard using the principal's data or context. | [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3) |
| [Threat.CLOUDTRAIL.EventDataStore.14](#threatcloudtraileventdatastore14) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an AWS CloudTrail event data store through its resource-based policy, may be able to cause that AWS service to interact with the event data store using the principal's data or context. | [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.3](#threatcloudtraileventdatastore3) | IAM principal, with IAM permissions to create or modify an AWS CloudTrail event data store, can encrypt the events stored in the event data store with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Defense Evasion](../threat-impacts.md#defense-evasion), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5) |
| [Threat.CLOUDTRAIL.Trail.3](#threatcloudtrailtrail3) | IAM principal, with IAM permissions to create or modify an AWS CloudTrail trail, can encrypt the log files and digest files with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Defense Evasion](../threat-impacts.md#defense-evasion), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4) |

### [Data loss through resource deletion](../potential-threats.md#data-loss-through-resource-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.1](#threatcloudtraileventdatastore1) | IAM principal, with IAM permissions to delete an AWS CloudTrail event data store, can delete the event data store and the events that the event data store contains. | [Data Destruction](../threat-impacts.md#data-destruction), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9) |

### [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.6](#threatcloudtraileventdatastore6) | IAM principal, with IAM permissions to create or modify an AWS CloudTrail event data store that supports CloudTrail Insights, can create or configure the event data store without CloudTrail Insights enabled. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2) |
| [Threat.CLOUDTRAIL.Trail.5](#threatcloudtrailtrail5) | IAM principal, with IAM permissions to create or modify an AWS CloudTrail trail that supports CloudTrail Insights and aggregated events, can create or configure the trail without CloudTrail Insights and aggregated events enabled. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3) |

### [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.Trail.8](#threatcloudtrailtrail8) | IAM principal, with IAM permissions to use an AWS account whose activity an AWS CloudTrail trail records, can take actions in the account without a record of those actions being persisted by the trail's Amazon CloudWatch Logs integration. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.1](#threatcloudtrail1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS CloudTrail service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.Channel.3](#threatcloudtrailchannel3) | Untrusted IAM principal, that has been granted access to my AWS CloudTrail channel through its resource-based policy, can use my channel. | [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2) |
| [Threat.CLOUDTRAIL.Dashboard.4](#threatcloudtraildashboard4) | Untrusted IAM principal, that has been granted access to my AWS CloudTrail dashboard through its resource-based policy, can use my dashboard. | [Data Collection](../threat-impacts.md#data-collection), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2) |
| [Threat.CLOUDTRAIL.EventDataStore.10](#threatcloudtraileventdatastore10) | Untrusted IAM principal, that has been granted access to my AWS CloudTrail event data store through its resource-based policy, can use my event data store. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.11](#threatcloudtraileventdatastore11) | Untrusted IAM principal, that has been granted access to my AWS CloudTrail event data store's IAM federation role through its trust policy, can assume my federation role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1) |
| [Threat.CLOUDTRAIL.Import.1](#threatcloudtrailimport1) | Untrusted IAM principal, that has been granted access to my AWS CloudTrail event data store's import IAM S3 bucket access role through its trust policy, can assume my S3 bucket access role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1) |
| [Threat.CLOUDTRAIL.Trail.7](#threatcloudtrailtrail7) | Untrusted IAM principal, that has been granted access to my AWS CloudTrail trail's IAM CloudWatch Logs role through its trust policy, can assume my CloudWatch Logs role and act with its permissions. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.5](#threatcloudtraileventdatastore5) | IAM principal, with IAM permissions to create or modify an AWS CloudTrail event data store, can encrypt the event data store with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5) |

### [Log data destruction through logging resource deletion](../potential-threats.md#log-data-destruction-through-logging-resource-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.12](#threatcloudtraileventdatastore12) | IAM principal, with IAM permissions to delete an AWS CloudTrail event data store, can delete the event data store in order to delete the events it contains. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9) |

### [Logging disablement](../potential-threats.md#logging-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.Trail.9](#threatcloudtrailtrail9) | IAM principal, with IAM permissions to modify an AWS CloudTrail trail, can disable event logging to Amazon S3 and CloudWatch Logs for the trail. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1) |

### [Monitoring disablement](../potential-threats.md#monitoring-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.2](#threatcloudtraileventdatastore2) | IAM principal, with IAM permissions to modify an AWS CloudTrail event data store's Insight selector, can disable CloudTrail Insights for the Insight selector. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2) |
| [Threat.CLOUDTRAIL.Trail.2](#threatcloudtrailtrail2) | IAM principal, with IAM permissions to modify an AWS CloudTrail trail's Insight selector and aggregation configuration, can disable CloudTrail Insights and CloudTrail aggregated events for the Insight selector and aggregation configuration. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3) |

### [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.8](#threatcloudtraileventdatastore8) | IAM principal, with IAM permissions on my AWS CloudTrail event data store and access to an unexpected network, can interact with my event data store from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3) |

### [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.Query.1](#threatcloudtrailquery1) | My IAM principal, with IAM permissions to configure my AWS CloudTrail event data store's query, can configure my AWS CloudTrail event data store's query to use an untrusted Amazon S3 bucket to deliver the results of the query's SQL statement. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1) |
| [Threat.CLOUDTRAIL.Trail.1](#threatcloudtrailtrail1) | My IAM principal, with IAM permissions to configure my AWS CloudTrail trail, can configure my trail to use an untrusted Amazon S3 bucket, Amazon SNS topic or AWS KMS key to deliver its log and digest files, publish log file delivery notifications or encrypt those files. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.Channel.1](#threatcloudtrailchannel1) | IAM principal, with IAM permissions to create or modify an AWS CloudTrail channel, can configure the channel without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3) |
| [Threat.CLOUDTRAIL.Dashboard.2](#threatcloudtraildashboard2) | IAM principal, with IAM permissions to create or modify an AWS CloudTrail dashboard, can configure the dashboard without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4) |
| [Threat.CLOUDTRAIL.EventDataStore.4](#threatcloudtraileventdatastore4) | IAM principal, with IAM permissions to create or modify an AWS CloudTrail event data store, can configure the event data store without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8) |
| [Threat.CLOUDTRAIL.Trail.4](#threatcloudtrailtrail4) | IAM principal, with IAM permissions to create or modify an AWS CloudTrail trail, can configure the trail without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.2](#threatcloudtrail2) | IAM principal, with IAM permissions on untrusted AWS CloudTrail resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.1](#mitigationcloudtrail1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.Channel.2](#threatcloudtrailchannel2) | My IAM principal, with IAM permissions on an untrusted AWS CloudTrail channel, can interact with the untrusted channel, including sending data to it or receiving data from it. | [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.Channel.1](#mitigationcloudtrailchannel1) |
| [Threat.CLOUDTRAIL.Dashboard.3](#threatcloudtraildashboard3) | My IAM principal, with IAM permissions on an untrusted AWS CloudTrail dashboard, can interact with the untrusted dashboard, including sending data to it or receiving data from it. | [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.Dashboard.1](#mitigationcloudtraildashboard1) |
| [Threat.CLOUDTRAIL.EventDataStore.7](#threatcloudtraileventdatastore7) | My IAM principal, with IAM permissions on an untrusted AWS CloudTrail event data store, can interact with the untrusted event data store, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.EventDataStore.4](#mitigationcloudtraileventdatastore4) |

### [Service disruption through resource deletion](../potential-threats.md#service-disruption-through-resource-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.Dashboard.1](#threatcloudtraildashboard1) | IAM principal, with IAM permissions to delete an AWS CloudTrail dashboard, can delete the dashboard. | [Service Stop](../threat-impacts.md#service-stop) | [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5) |

### [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.13](#threatcloudtraileventdatastore13) | IAM principal, with unintended IAM permissions to read events from an AWS CloudTrail event data store that has been encrypted with an AWS owned KMS key, can read events in the event data store. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.CLOUDTRAIL.EventDataStore.9](#threatcloudtraileventdatastore9) | IAM principal, with unintended IAM permissions to read events from an AWS CloudTrail event data store that has not been encrypted at rest with a KMS customer managed key, can read plaintext events in the event data store. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5) |
| [Threat.CLOUDTRAIL.Trail.6](#threatcloudtrailtrail6) | IAM principal, with unintended IAM permissions to read log data from an AWS CloudTrail trail's log file and digest file that has not been encrypted at rest with a KMS customer managed key, can read plaintext log data in the log file and digest file. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.CLOUDTRAIL.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS CloudTrail service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): AWS CloudTrail is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make AWS CloudTrail API calls with its own credentials.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetQueryResults` | `$.QueryId` |
| `cloudtrail:LookupEvents` | `$.LookupAttributes[*].AttributeValue` |
| `cloudtrail:StartQuery` | `$.DeliveryS3Uri`, `$.QueryStatement` |

### Threat.CLOUDTRAIL.2

IAM principal, with IAM permissions on untrusted AWS CloudTrail resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.1](#mitigationcloudtrail1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): AWS CloudTrail API calls from your VPCs can target event data stores in another account. An IAM principal on your network can query such a store shared through a resource-based policy and read the query results.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetQueryResults` | `$.EventDataStore`, `$.EventDataStoreOwnerAccountId` |
| `cloudtrail:StartQuery` | `$.EventDataStoreOwnerAccountId`, `$.QueryStatement` |

### Threat.CLOUDTRAIL.Channel.1

IAM principal, with IAM permissions to create or modify an AWS CloudTrail channel, can configure the channel without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS CloudTrail channel can omit the required tags, or remove them later through `RemoveTags`. A channel left without those tags still receives partner or custom events and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateChannel` | `$.Tags[*].Key` |
| `cloudtrail:RemoveTags` | `$.TagsList[*].Key` |

### Threat.CLOUDTRAIL.Channel.2

My IAM principal, with IAM permissions on an untrusted AWS CloudTrail channel, can interact with the untrusted channel, including sending data to it or receiving data from it.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.Channel.1](#mitigationcloudtrailchannel1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An AWS CloudTrail channel in an account outside your organization can grant your principals access through its resource-based policy. Your principals with IAM permissions on that channel can then call `PutAuditEvents` to send data in `$.auditEvents[*].eventData` to that account's event data stores.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail-data:PutAuditEvents` | `$.auditEvents[*].eventData`, `$.channelArn`, `$.externalId` |

### Threat.CLOUDTRAIL.Channel.3

Untrusted IAM principal, that has been granted access to my AWS CloudTrail channel through its resource-based policy, can use my channel.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)

**Frameworks:** MITRE ATT&CK [T1199](https://attack.mitre.org/techniques/T1199/), [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your AWS CloudTrail channel can grant write access to principals outside your organization. Such a principal can call `PutAuditEvents` to deliver events with fabricated `$.auditEvents[*].eventData` to your channel's destination event data stores. Because event data stores are immutable, those events can persist and mislead your investigations.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to a CloudTrail event data store or dashboard. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail-data:PutAuditEvents` | `$.auditEvents[*].eventData`, `$.externalId` |

### Threat.CLOUDTRAIL.Dashboard.1

IAM principal, with IAM permissions to delete an AWS CloudTrail dashboard, can delete the dashboard.

**Impacts:** [Service Stop](../threat-impacts.md#service-stop)

**Mitigations:** [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5)

**Frameworks:** MITRE ATT&CK [T1489](https://attack.mitre.org/techniques/T1489/)

**Scoping** (for [Service disruption through resource deletion](../potential-threats.md#service-disruption-through-resource-deletion)): An IAM principal with permissions to delete an AWS CloudTrail dashboard can call `DeleteDashboard` on a custom dashboard or the Highlights dashboard. That call deletes the dashboard and removes the widgets that show event trends for your event data stores.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:DeleteDashboard` | *(any parameter)* |

### Threat.CLOUDTRAIL.Dashboard.2

IAM principal, with IAM permissions to create or modify an AWS CloudTrail dashboard, can configure the dashboard without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS CloudTrail dashboard can omit the required tags, on `CreateDashboard` or later through `RemoveTags`. A dashboard left without those tags still runs billable queries when refreshed and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateDashboard` | `$.TagsList[*].Key` |
| `cloudtrail:RemoveTags` | `$.TagsList[*].Key` |

### Threat.CLOUDTRAIL.Dashboard.3

My IAM principal, with IAM permissions on an untrusted AWS CloudTrail dashboard, can interact with the untrusted dashboard, including sending data to it or receiving data from it.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.Dashboard.1](#mitigationcloudtraildashboard1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): AWS CloudTrail does not currently support cross-account access through a dashboard's resource-based policy, so your principals can access only dashboards in their own account. If cross-account access becomes available, your principals could then call `StartDashboardRefresh` on a dashboard outside your organization. The refresh parameter values they send, such as an event data store ID, could reach a resource you do not govern.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:StartDashboardRefresh` | `$.DashboardId`, `$.QueryParameterValues{key}` |

### Threat.CLOUDTRAIL.Dashboard.4

Untrusted IAM principal, that has been granted access to my AWS CloudTrail dashboard through its resource-based policy, can use my dashboard.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1119](https://attack.mitre.org/techniques/T1119/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): AWS CloudTrail does not currently support cross-account access through a dashboard's resource-based policy, so your dashboards can be accessed only by principals in the same account. If cross-account access becomes available, an untrusted IAM principal named in the policy could then call `StartDashboardRefresh` on your dashboard. Each refresh runs every widget query against your event data stores and incurs query charges for the data scanned.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to a CloudTrail event data store or dashboard. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:StartDashboardRefresh` | `$.QueryParameterValues{key}` |

### Threat.CLOUDTRAIL.Dashboard.5

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an AWS CloudTrail dashboard through its resource-based policy, may be able to cause that AWS service to interact with the dashboard using the principal's data or context.

**Impacts:** [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3)

**Frameworks:** MITRE ATT&CK [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your AWS CloudTrail dashboard's resource-based policy can grant the `cloudtrail:StartDashboardRefresh` permission to an AWS service such as `cloudtrail.amazonaws.com`. An untrusted IAM principal who can configure that service may cause it to refresh your dashboard on a schedule they enable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateDashboard` | `$.Name`, `$.RefreshSchedule.Status` |
| `cloudtrail:PutResourcePolicy` | `$.ResourcePolicy` |
| `cloudtrail:UpdateDashboard` | `$.DashboardId`, `$.RefreshSchedule.Status` |

### Threat.CLOUDTRAIL.EventDataStore.1

IAM principal, with IAM permissions to delete an AWS CloudTrail event data store, can delete the event data store and the events that the event data store contains.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)

**Frameworks:** MITRE ATT&CK [T1485](https://attack.mitre.org/techniques/T1485/), [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Data loss through resource deletion](../potential-threats.md#data-loss-through-resource-deletion)): An AWS CloudTrail event data store holds your events. An IAM principal with permission to delete the event data store can delete that data along with it through the `DeleteEventDataStore` operation, without `cloudtrail:StartQuery` permission to query those events.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:DeleteEventDataStore` | *(any parameter)* |

### Threat.CLOUDTRAIL.EventDataStore.2

IAM principal, with IAM permissions to modify an AWS CloudTrail event data store's Insight selector, can disable CloudTrail Insights for the Insight selector.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): CloudTrail Insights compares your event data store's management API call and error rates with a baseline and delivers Insights events when activity deviates. An IAM principal with permission to call `PutInsightSelectors` can disable it, removing `ApiCallRateInsight`, `ApiErrorRateInsight`, or both from `$.InsightSelectors[*].InsightType`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:PutInsightSelectors` | `$.InsightSelectors[*].InsightType` |

### Threat.CLOUDTRAIL.EventDataStore.3

IAM principal, with IAM permissions to create or modify an AWS CloudTrail event data store, can encrypt the events stored in the event data store with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Defense Evasion](../threat-impacts.md#defense-evasion), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/), [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your event data store chooses the KMS key that encrypts the stored events by setting `$.KmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those events unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateEventDataStore` | `$.KmsKeyId` |
| `cloudtrail:UpdateEventDataStore` | `$.KmsKeyId` |

### Threat.CLOUDTRAIL.EventDataStore.4

IAM principal, with IAM permissions to create or modify an AWS CloudTrail event data store, can configure the event data store without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS CloudTrail event data store can omit the required tags, or remove them later through `RemoveTags`. An event data store left without those tags still retains audit events and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateEventDataStore` | `$.TagsList[*].Key`, `$.TagsList[*].Value` |
| `cloudtrail:RemoveTags` | `$.TagsList[*].Key` |

### Threat.CLOUDTRAIL.EventDataStore.5

IAM principal, with IAM permissions to create or modify an AWS CloudTrail event data store, can encrypt the event data store with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your AWS CloudTrail event data store chooses whether the AWS owned key protects its events at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateEventDataStore` | `$.KmsKeyId` |
| `cloudtrail:UpdateEventDataStore` | `$.KmsKeyId` |

### Threat.CLOUDTRAIL.EventDataStore.6

IAM principal, with IAM permissions to create or modify an AWS CloudTrail event data store that supports CloudTrail Insights, can create or configure the event data store without CloudTrail Insights enabled.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2)

**Scoping** (for [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)): An IAM principal can create or modify an AWS CloudTrail event data store that logs management events without enabling CloudTrail Insights. Without Insights events comparing API call and error rates to a baseline, anomalous API activity, such as a burst of write calls or a spike in `AccessDenied` errors, is harder to detect.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateEventDataStore` | *(any parameter)* |
| `cloudtrail:PutInsightSelectors` | `$.InsightSelectors[*].InsightType` |

### Threat.CLOUDTRAIL.EventDataStore.7

My IAM principal, with IAM permissions on an untrusted AWS CloudTrail event data store, can interact with the untrusted event data store, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.4](#mitigationcloudtraileventdatastore4)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An AWS CloudTrail event data store in an account outside your organization can grant your principals access through its resource-based policy. Your principals can then call operations such as `StartQuery` and `GetQueryResults` with `$.EventDataStoreOwnerAccountId` set to that account and receive event data results. Literal values in the SQL code they submit as `$.QueryStatement` can also carry your data to that event data store.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetQueryResults` | `$.EventDataStoreOwnerAccountId` |
| `cloudtrail:StartQuery` | `$.EventDataStoreOwnerAccountId`, `$.QueryStatement` |

### Threat.CLOUDTRAIL.EventDataStore.8

IAM principal, with IAM permissions on my AWS CloudTrail event data store and access to an unexpected network, can interact with my event data store from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your AWS CloudTrail event data store through the public CloudTrail regional endpoints or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your event data store can query and read its events with operations such as `StartQuery` and `GetQueryResults` from an unexpected network.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to a CloudTrail event data store or dashboard. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetQueryResults` | `$.QueryId` |
| `cloudtrail:StartQuery` | `$.QueryStatement` |

### Threat.CLOUDTRAIL.EventDataStore.9

IAM principal, with unintended IAM permissions to read events from an AWS CloudTrail event data store that has not been encrypted at rest with a KMS customer managed key, can read plaintext events in the event data store.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)

**Frameworks:** MITRE ATT&CK [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your event data store's events are encrypted under an AWS owned key that you cannot audit or disable. An IAM principal holding the permission to call operations such as `StartQuery` and `GetQueryResults` against your event data store can read those events in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateEventDataStore` | `$.KmsKeyId` |
| `cloudtrail:GetQueryResults` | `$.EventDataStoreOwnerAccountId`, `$.QueryId` |
| `cloudtrail:StartQuery` | `$.DeliveryS3Uri`, `$.EventDataStoreOwnerAccountId`, `$.QueryStatement` |

### Threat.CLOUDTRAIL.EventDataStore.10

Untrusted IAM principal, that has been granted access to my AWS CloudTrail event data store through its resource-based policy, can use my event data store.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)

**Frameworks:** MITRE ATT&CK [T1199](https://attack.mitre.org/techniques/T1199/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1537](https://attack.mitre.org/techniques/T1537/), [T1654](https://attack.mitre.org/techniques/T1654/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): A resource-based policy on your event data store can grant query access to principals outside your organization. Such a principal can call operations such as `StartQuery` and `GetQueryResults` to read principal ARNs, source IP addresses and request parameters from your audit events. On `StartQuery`, it can select those fields with a `$.QueryStatement` and request delivery of the results to an S3 bucket it names in `$.DeliveryS3Uri`.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to a CloudTrail event data store or dashboard. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetQueryResults` | `$.EventDataStoreOwnerAccountId`, `$.QueryId` |
| `cloudtrail:StartQuery` | `$.DeliveryS3Uri`, `$.EventDataStoreOwnerAccountId`, `$.QueryStatement` |

### Threat.CLOUDTRAIL.EventDataStore.11

Untrusted IAM principal, that has been granted access to my AWS CloudTrail event data store's IAM federation role through its trust policy, can assume my federation role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your AWS CloudTrail event data store designates a federation role for Lake query federation through `$.FederationRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, including reading the federated event data.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:EnableFederation` | `$.FederationRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.CLOUDTRAIL.EventDataStore.12

IAM principal, with IAM permissions to delete an AWS CloudTrail event data store, can delete the event data store in order to delete the events it contains.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Log data destruction through logging resource deletion](../potential-threats.md#log-data-destruction-through-logging-resource-deletion)): An IAM principal with the `cloudtrail:DeleteEventDataStore` permission can call `DeleteEventDataStore` to delete your AWS CloudTrail event data store once its configuration allows deletion. The event data store then can't be queried and is permanently deleted with all of its events unless restored within seven days. For an organization event data store, those events come from every account in your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:DeleteEventDataStore` | *(any parameter)* |

### Threat.CLOUDTRAIL.EventDataStore.13

IAM principal, with unintended IAM permissions to read events from an AWS CloudTrail event data store that has been encrypted with an AWS owned KMS key, can read events in the event data store.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1654](https://attack.mitre.org/techniques/T1654/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): Your AWS CloudTrail event data store's events can be encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetQueryResults` | `$.EventDataStore`, `$.EventDataStoreOwnerAccountId`, `$.QueryId` |

### Threat.CLOUDTRAIL.EventDataStore.14

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an AWS CloudTrail event data store through its resource-based policy, may be able to cause that AWS service to interact with the event data store using the principal's data or context.

**Impacts:** [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7)

**Frameworks:** MITRE ATT&CK [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your event data store's resource-based policy can grant the `cloudtrail:StartQuery` permission to an AWS service such as `cloudtrail.amazonaws.com`. An untrusted IAM principal who can configure that service may cause it to query your event data store for a dashboard they control.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateDashboard` | `$.Widgets[*].QueryStatement` |
| `cloudtrail:PutResourcePolicy` | `$.ResourcePolicy` |
| `cloudtrail:StartDashboardRefresh` | `$.DashboardId`, `$.QueryParameterValues{key}` |
| `cloudtrail:UpdateDashboard` | `$.Widgets[*].QueryStatement` |

### Threat.CLOUDTRAIL.Import.1

Untrusted IAM principal, that has been granted access to my AWS CloudTrail event data store's import IAM S3 bucket access role through its trust policy, can assume my S3 bucket access role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your AWS CloudTrail event data store's import designates an S3 bucket access role through `$.ImportSource.S3.S3BucketAccessRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:StartImport` | `$.ImportSource.S3.S3BucketAccessRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.CLOUDTRAIL.Query.1

My IAM principal, with IAM permissions to configure my AWS CloudTrail event data store's query, can configure my AWS CloudTrail event data store's query to use an untrusted Amazon S3 bucket to deliver the results of the query's SQL statement.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1)

**Frameworks:** MITRE ATT&CK [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)): An IAM principal that creates your AWS CloudTrail event data store's query can set its `$.DeliveryS3Uri` to an Amazon S3 bucket outside your organization. Where that bucket's resource-based policy permits delivery, CloudTrail writes the results of `$.QueryStatement` there on your behalf.

**Data perimeter:** `StartQuery` allows you to specify an S3 bucket that does not belong to your organization as the value for the `DeliveryS3Uri` request parameter. Because the subsequent call against the S3 bucket is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:StartQuery` | `$.DeliveryS3Uri`, `$.QueryStatement` |

### Threat.CLOUDTRAIL.Trail.1

My IAM principal, with IAM permissions to configure my AWS CloudTrail trail, can configure my trail to use an untrusted Amazon S3 bucket, Amazon SNS topic or AWS KMS key to deliver its log and digest files, publish log file delivery notifications or encrypt those files.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)): An IAM principal that creates or modifies your AWS CloudTrail trail can set its log bucket (`$.S3BucketName`), notification topic (`$.SnsTopicName`) or encryption key (`$.KmsKeyId`) to resources outside your organization. Where their resource-based policies grant CloudTrail access, CloudTrail encrypts your log and digest files with the key, delivers them to the bucket and publishes delivery notifications to the topic.

**Data perimeter:** `CreateTrail` allows you to specify an SNS topic that does not belong to your organization as the value for the `SnsTopicName` request parameter. Because the subsequent call against the SNS topic is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Data perimeter:** `UpdateTrail` allows you to specify a KMS key that does not belong to your organization as the value for the `KmsKeyId` request parameter. Because the subsequent call against the KMS key is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Data perimeter:** `CreateTrail` allows you to specify a KMS key that does not belong to your organization as the value for the `KmsKeyId` request parameter. Because the subsequent call against the KMS key is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Data perimeter:** `CreateTrail` allows you to specify an S3 bucket that does not belong to your organization as the value for the `S3BucketName` request parameter. Because the subsequent call against the S3 bucket is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Data perimeter:** `UpdateTrail` allows you to specify an S3 bucket that does not belong to your organization as the value for the `S3BucketName` request parameter. Because the subsequent call against the S3 bucket is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Data perimeter:** `UpdateTrail` allows you to specify an SNS topic that does not belong to your organization as the value for the `SnsTopicName` request parameter. Because the subsequent call against the SNS topic is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | `$.KmsKeyId`, `$.S3BucketName`, `$.SnsTopicName` |
| `cloudtrail:UpdateTrail` | `$.KmsKeyId`, `$.S3BucketName`, `$.SnsTopicName` |

### Threat.CLOUDTRAIL.Trail.2

IAM principal, with IAM permissions to modify an AWS CloudTrail trail's Insight selector and aggregation configuration, can disable CloudTrail Insights and CloudTrail aggregated events for the Insight selector and aggregation configuration.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): Your AWS CloudTrail trail supports opt-in CloudTrail Insights for API call and error rate statistics and CloudTrail aggregated events for 5-minute data event summaries. An IAM principal with permission to call `PutInsightSelectors` or `PutEventConfiguration` can disable this monitoring, stopping Insights events, Insights metrics data and aggregated event summaries.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:PutEventConfiguration` | `$.AggregationConfigurations[*].EventCategory`, `$.AggregationConfigurations[*].Templates[*]` |
| `cloudtrail:PutInsightSelectors` | `$.InsightSelectors[*].EventCategories[*]`, `$.InsightSelectors[*].InsightType` |

### Threat.CLOUDTRAIL.Trail.3

IAM principal, with IAM permissions to create or modify an AWS CloudTrail trail, can encrypt the log files and digest files with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Defense Evasion](../threat-impacts.md#defense-evasion), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/), [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your AWS CloudTrail trail chooses the KMS key that encrypts the files your trail delivers by setting `$.KmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those files unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | `$.KmsKeyId` |
| `cloudtrail:UpdateTrail` | `$.KmsKeyId` |

### Threat.CLOUDTRAIL.Trail.4

IAM principal, with IAM permissions to create or modify an AWS CloudTrail trail, can configure the trail without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS CloudTrail trail can omit the required tags, or remove them later through `RemoveTags`. A trail left without those tags still delivers your account activity and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | `$.TagsList[*].Key`, `$.TagsList[*].Value` |
| `cloudtrail:RemoveTags` | `$.TagsList[*].Key` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.CLOUDTRAIL.Trail.5

IAM principal, with IAM permissions to create or modify an AWS CloudTrail trail that supports CloudTrail Insights and aggregated events, can create or configure the trail without CloudTrail Insights and aggregated events enabled.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3)

**Scoping** (for [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)): An IAM principal can create or configure your AWS CloudTrail trail with CloudTrail Insights and aggregated events left off or only partly enabled. Without per-minute API call and error rates or 5-minute data event summaries, anomalous API activity, such as a burst of `RunInstances` calls, a spike in access-denied errors, or high-volume Amazon S3 object reads, is harder to detect.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | *(any parameter)* |
| `cloudtrail:PutEventConfiguration` | `$.AggregationConfigurations[*].Templates[*]` |
| `cloudtrail:PutInsightSelectors` | `$.InsightSelectors[*].EventCategories[*]`, `$.InsightSelectors[*].InsightType` |

### Threat.CLOUDTRAIL.Trail.6

IAM principal, with unintended IAM permissions to read log data from an AWS CloudTrail trail's log file and digest file that has not been encrypted at rest with a KMS customer managed key, can read plaintext log data in the log file and digest file.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)

**Frameworks:** MITRE ATT&CK [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your trail's log files and digest files are encrypted with Amazon S3 managed keys (SSE-S3) that you cannot audit, disable or govern with a key policy. An IAM principal holding the permission to call `GetObject` in your trail's Amazon S3 bucket can read those files in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | `$.KmsKeyId` |
| `cloudtrail:UpdateTrail` | `$.KmsKeyId` |
| `s3:GetObject` | `$.Bucket`, `$.Key` |

### Threat.CLOUDTRAIL.Trail.7

Untrusted IAM principal, that has been granted access to my AWS CloudTrail trail's IAM CloudWatch Logs role through its trust policy, can assume my CloudWatch Logs role and act with its permissions.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your AWS CloudTrail trail designates an optional CloudWatch Logs role through `$.CloudWatchLogsRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as writing events to your trail's log group.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | `$.CloudWatchLogsRoleArn` |
| `cloudtrail:UpdateTrail` | `$.CloudWatchLogsRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.CLOUDTRAIL.Trail.8

IAM principal, with IAM permissions to use an AWS account whose activity an AWS CloudTrail trail records, can take actions in the account without a record of those actions being persisted by the trail's Amazon CloudWatch Logs integration.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When Amazon CloudWatch Logs integration is not configured on your AWS CloudTrail trail, no events from the trail are written by the integration to CloudWatch Logs. An IAM principal with permissions to use the AWS account can take actions in the account, leaving no record of those actions persisted by the integration.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:DeleteTrail` | *(any parameter)* |
| `cloudtrail:StopLogging` | *(any parameter)* |
| `cloudtrail:UpdateTrail` | *(any parameter)* |
| `ec2:AuthorizeSecurityGroupIngress` | `$.IpPermissions[*].ipRanges[*].cidrIp` |
| `ec2:CreateNetworkAclEntry` | `$.cidrBlock` |
| `ec2:CreateRoute` | `$.destinationCidrBlock` |
| `iam:AttachRolePolicy` | `$.PolicyArn` |
| `iam:CreatePolicyVersion` | `$.PolicyDocument` |
| `iam:DeleteRolePolicy` | *(any parameter)* |
| `iam:PutUserPolicy` | `$.PolicyDocument` |
| `kms:DisableKey` | *(any parameter)* |
| `kms:ScheduleKeyDeletion` | `$.PendingWindowInDays` |
| `s3:PutBucketAcl` | `$.x-amz-acl` |
| `s3:PutBucketPolicy` | `$.Policy` |

### Threat.CLOUDTRAIL.Trail.9

IAM principal, with IAM permissions to modify an AWS CloudTrail trail, can disable event logging to Amazon S3 and CloudWatch Logs for the trail.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your AWS CloudTrail trail can call `StopLogging` or `DeleteTrail`. Either change stops the trail's events from reaching Amazon S3 or CloudWatch Logs while later activity in your account goes unrecorded by the trail; clearing `$.CloudWatchLogsLogGroupArn` and `$.CloudWatchLogsRoleArn` stops only CloudWatch Logs delivery, and Amazon S3 delivery continues.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudtrail:DeleteTrail` | *(any parameter)* |
| `cloudtrail:PutEventSelectors` | `$.EventSelectors[*].IncludeManagementEvents` |
| `cloudtrail:PutInsightSelectors` | `$.InsightSelectors[*].EventCategories[*]`, `$.InsightSelectors[*].InsightType` |
| `cloudtrail:StopLogging` | *(any parameter)* |
| `cloudtrail:UpdateTrail` | `$.CloudWatchLogsLogGroupArn`, `$.CloudWatchLogsRoleArn`, `$.IsMultiRegionTrail`, `$.IsOrganizationTrail` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.CLOUDTRAIL.1

AWS CloudTrail service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.CLOUDTRAIL.2](#threatcloudtrail2)

**Implemented by:** [Implementation.CLOUDTRAIL.1](#implementationcloudtrail1), [Implementation.CLOUDTRAIL.2](#implementationcloudtrail2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): AWS CloudTrail API calls from your VPCs can target event data stores in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.CLOUDTRAIL.2

AWS CloudTrail service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.CLOUDTRAIL.1](#threatcloudtrail1)

**Implemented by:** [Implementation.CLOUDTRAIL.3](#implementationcloudtrail3), [Implementation.CLOUDTRAIL.4](#implementationcloudtrail4)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): AWS CloudTrail API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.CLOUDTRAIL.Channel.1

IAM principals should be restricted to accessing only trusted AWS CloudTrail channel resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.CLOUDTRAIL.Channel.2](#threatcloudtrailchannel2)

**Implemented by:** [Implementation.CLOUDTRAIL.Channel.1](#implementationcloudtrailchannel1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on an AWS CloudTrail channel in another account can grant your principals `cloudtrail-data:PutAuditEvents` access to deliver audit events through that channel. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.CLOUDTRAIL.Channel.2

An AWS CloudTrail channel should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.CLOUDTRAIL.Channel.3](#threatcloudtrailchannel3)

**Implemented by:** [Implementation.CLOUDTRAIL.Channel.2](#implementationcloudtrailchannel2), [Implementation.CLOUDTRAIL.Channel.3](#implementationcloudtrailchannel3), [Implementation.CLOUDTRAIL.Channel.4](#implementationcloudtrailchannel4), [Implementation.CLOUDTRAIL.Channel.5](#implementationcloudtrailchannel5), [Implementation.CLOUDTRAIL.Channel.6](#implementationcloudtrailchannel6), [Implementation.CLOUDTRAIL.Channel.7](#implementationcloudtrailchannel7)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An AWS CloudTrail channel supports a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your channels to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:DeleteResourcePolicy` | `$.ResourceArn` |
| `cloudtrail:PutResourcePolicy` | `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetResourcePolicy` | `$.ResourceArn` |

### Mitigation.CLOUDTRAIL.Channel.3

An AWS CloudTrail channel should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.CLOUDTRAIL.Channel.1](#threatcloudtrailchannel1)

**Implemented by:** [Implementation.CLOUDTRAIL.Channel.8](#implementationcloudtrailchannel8), [Implementation.CLOUDTRAIL.Channel.9](#implementationcloudtrailchannel9), [Implementation.CLOUDTRAIL.Channel.10](#implementationcloudtrailchannel10)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an AWS CloudTrail channel at creation through `$.Tags[*].Key` and `$.Tags[*].Value`, the key-value pairs in the `CreateChannel` tag list, or afterward through `AddTags`. Owner and purpose tags help track ownership and the business function each channel supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:AddTags` | `$.TagsList[*].Key`, `$.TagsList[*].Value` |
| `cloudtrail:CreateChannel` | `$.Tags[*].Key`, `$.Tags[*].Value` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:ListTags` | `$.ResourceIdList[*]` |

### Mitigation.CLOUDTRAIL.Dashboard.1

IAM principals should be restricted to accessing only trusted AWS CloudTrail dashboard resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.CLOUDTRAIL.Dashboard.3](#threatcloudtraildashboard3)

**Implemented by:** [Implementation.CLOUDTRAIL.Dashboard.1](#implementationcloudtraildashboard1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): AWS CloudTrail does not currently support cross-account access through a dashboard's resource-based policy, so your principals can access only dashboards in their own account. Restricting the API calls that address an existing dashboard by name or ARN to dashboards in your organization is a defense-in-depth measure.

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

### Mitigation.CLOUDTRAIL.Dashboard.2

An AWS CloudTrail dashboard should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.CLOUDTRAIL.Dashboard.4](#threatcloudtraildashboard4)

**Implemented by:** [Implementation.CLOUDTRAIL.Dashboard.2](#implementationcloudtraildashboard2), [Implementation.CLOUDTRAIL.Dashboard.3](#implementationcloudtraildashboard3), [Implementation.CLOUDTRAIL.Dashboard.4](#implementationcloudtraildashboard4), [Implementation.CLOUDTRAIL.Dashboard.5](#implementationcloudtraildashboard5), [Implementation.CLOUDTRAIL.Dashboard.6](#implementationcloudtraildashboard6)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An AWS CloudTrail dashboard supports a resource-based policy that specifies who can access it and what actions they can perform. The service does not currently support cross-account access through a dashboard's resource-based policy, so restricting access to principals in your organization is a defense-in-depth measure.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:PutResourcePolicy` | `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetResourcePolicy` | `$.ResourceArn` |

### Mitigation.CLOUDTRAIL.Dashboard.3

An AWS CloudTrail dashboard should be accessed by an AWS service principal only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.CLOUDTRAIL.Dashboard.5](#threatcloudtraildashboard5)

**Implemented by:** [Implementation.CLOUDTRAIL.Dashboard.7](#implementationcloudtraildashboard7), [Implementation.CLOUDTRAIL.Dashboard.8](#implementationcloudtraildashboard8), [Implementation.CLOUDTRAIL.Dashboard.9](#implementationcloudtraildashboard9)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your AWS CloudTrail dashboard can grant an AWS service principal the `cloudtrail:StartDashboardRefresh` action. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:PutResourcePolicy` | `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetResourcePolicy` | `$.ResourceArn` |

### Mitigation.CLOUDTRAIL.Dashboard.4

An AWS CloudTrail dashboard should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.CLOUDTRAIL.Dashboard.2](#threatcloudtraildashboard2)

**Implemented by:** [Implementation.CLOUDTRAIL.Dashboard.10](#implementationcloudtraildashboard10), [Implementation.CLOUDTRAIL.Dashboard.11](#implementationcloudtraildashboard11), [Implementation.CLOUDTRAIL.Dashboard.12](#implementationcloudtraildashboard12)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a dashboard by calling `CreateDashboard` or `AddTags` with the `$.TagsList[*].Key` and `$.TagsList[*].Value` request parameters, a list of key-value pairs separate from event data store tags. Owner and purpose tags help track ownership and the business function each dashboard supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:AddTags` | `$.TagsList[*].Key`, `$.TagsList[*].Value` |
| `cloudtrail:CreateDashboard` | `$.TagsList[*].Key`, `$.TagsList[*].Value` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:ListTags` | `$.ResourceIdList[*]` |

### Mitigation.CLOUDTRAIL.Dashboard.5

An AWS CloudTrail dashboard should have termination protection enabled

**Goal:** [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection)

**Addresses:** [Threat.CLOUDTRAIL.Dashboard.1](#threatcloudtraildashboard1)

**Implemented by:** [Implementation.CLOUDTRAIL.Dashboard.13](#implementationcloudtraildashboard13), [Implementation.CLOUDTRAIL.Dashboard.14](#implementationcloudtraildashboard14), [Implementation.CLOUDTRAIL.Dashboard.15](#implementationcloudtraildashboard15), [Implementation.CLOUDTRAIL.Dashboard.16](#implementationcloudtraildashboard16)

**Scoping** (for [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection)): An AWS CloudTrail dashboard has its own termination protection setting, `$.TerminationProtectionEnabled`, which you can turn on at creation or later. This setting helps protect the dashboard from unintended termination.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateDashboard` | `$.TerminationProtectionEnabled` |
| `cloudtrail:UpdateDashboard` | `$.TerminationProtectionEnabled` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetDashboard` | `$.DashboardId` |

### Mitigation.CLOUDTRAIL.EventDataStore.1

An AWS CloudTrail event data store's federation role should be assumed only by AWS Lake Formation acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.CLOUDTRAIL.EventDataStore.11](#threatcloudtraileventdatastore11)

**Implemented by:** [Implementation.CLOUDTRAIL.EventDataStore.1](#implementationcloudtraileventdatastore1), [Implementation.CLOUDTRAIL.EventDataStore.2](#implementationcloudtraileventdatastore2), [Implementation.CLOUDTRAIL.EventDataStore.3](#implementationcloudtraileventdatastore3), [Implementation.CLOUDTRAIL.EventDataStore.4](#implementationcloudtraileventdatastore4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): For Lake query federation, you can pass a federation role to your event data store through the `$.FederationRoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only AWS Lake Formation, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:EnableFederation` | `$.FederationRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetEventDataStore` | `$.EventDataStore` |

### Mitigation.CLOUDTRAIL.EventDataStore.2

An AWS CloudTrail event data store should have CloudTrail Insights enabled to collect Insights events on unusual API call and error rates

**Goal:** [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)

**Addresses:** [Threat.CLOUDTRAIL.EventDataStore.2](#threatcloudtraileventdatastore2), [Threat.CLOUDTRAIL.EventDataStore.6](#threatcloudtraileventdatastore6)

**Implemented by:** [Implementation.CLOUDTRAIL.EventDataStore.5](#implementationcloudtraileventdatastore5), [Implementation.CLOUDTRAIL.EventDataStore.6](#implementationcloudtraileventdatastore6), [Implementation.CLOUDTRAIL.EventDataStore.7](#implementationcloudtraileventdatastore7)

**Scoping** (for [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)): An AWS CloudTrail event data store that logs management events supports CloudTrail Insights, which analyzes their API call and error rates against a baseline. This feature captures detailed operational telemetry, such as Insights events with baseline and insight statistics and attributions, kept outside Amazon CloudWatch Metrics.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:PutInsightSelectors` | `$.InsightSelectors[*].InsightType`, `$.InsightsDestination` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetEventDataStore` | `$.EventDataStore` |
| `cloudtrail:GetInsightSelectors` | `$.EventDataStore` |

### Mitigation.CLOUDTRAIL.EventDataStore.3

An AWS CloudTrail event data store should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.CLOUDTRAIL.EventDataStore.8](#threatcloudtraileventdatastore8)

**Implemented by:** [Implementation.CLOUDTRAIL.EventDataStore.8](#implementationcloudtraileventdatastore8), [Implementation.CLOUDTRAIL.EventDataStore.9](#implementationcloudtraileventdatastore9), [Implementation.CLOUDTRAIL.EventDataStore.10](#implementationcloudtraileventdatastore10), [Implementation.CLOUDTRAIL.EventDataStore.11](#implementationcloudtraileventdatastore11)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): AWS CloudTrail API calls to your event data store can originate from any network that can reach the public CloudTrail endpoints or from a VPC through an interface VPC endpoint (powered by AWS PrivateLink), and the event data store's resource-based policy specifies the principals and conditions for `cloudtrail:GetEventDataStore` and the query actions. A network perimeter helps you confirm that your event data store can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:PutResourcePolicy` | `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetResourcePolicy` | `$.ResourceArn` |

### Mitigation.CLOUDTRAIL.EventDataStore.4

IAM principals should be restricted to accessing only trusted AWS CloudTrail event data store resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.CLOUDTRAIL.EventDataStore.7](#threatcloudtraileventdatastore7)

**Implemented by:** [Implementation.CLOUDTRAIL.EventDataStore.12](#implementationcloudtraileventdatastore12)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on an event data store in another account can grant your principals access to query that store and retrieve its details. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.CLOUDTRAIL.EventDataStore.5

An AWS CloudTrail event data store should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.CLOUDTRAIL.EventDataStore.3](#threatcloudtraileventdatastore3), [Threat.CLOUDTRAIL.EventDataStore.5](#threatcloudtraileventdatastore5), [Threat.CLOUDTRAIL.EventDataStore.9](#threatcloudtraileventdatastore9), [Threat.CLOUDTRAIL.EventDataStore.13](#threatcloudtraileventdatastore13)

**Implemented by:** [Implementation.CLOUDTRAIL.EventDataStore.13](#implementationcloudtraileventdatastore13), [Implementation.CLOUDTRAIL.EventDataStore.14](#implementationcloudtraileventdatastore14), [ManagedControl.CLOUDTRAIL.EventDataStore.1](#managedcontrolcloudtraileventdatastore1), [ManagedControl.CLOUDTRAIL.EventDataStore.2](#managedcontrolcloudtraileventdatastore2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.KmsKeyId` request parameter specifies a customer managed AWS KMS key that encrypts your event data store's events in place of CloudTrail's default encryption. After you associate the key with your event data store, you cannot remove the key or switch to a different one. A customer managed key gives you full control over its lifecycle and permissions, including decrypt permissions for IAM principals that run CloudTrail Lake queries.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateEventDataStore` | `$.KmsKeyId` |
| `cloudtrail:UpdateEventDataStore` | `$.KmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetEventDataStore` | `$.EventDataStore` |

### Mitigation.CLOUDTRAIL.EventDataStore.6

An AWS CloudTrail event data store should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.CLOUDTRAIL.EventDataStore.10](#threatcloudtraileventdatastore10)

**Implemented by:** [Implementation.CLOUDTRAIL.EventDataStore.11](#implementationcloudtraileventdatastore11), [Implementation.CLOUDTRAIL.EventDataStore.15](#implementationcloudtraileventdatastore15), [Implementation.CLOUDTRAIL.EventDataStore.16](#implementationcloudtraileventdatastore16), [Implementation.CLOUDTRAIL.EventDataStore.17](#implementationcloudtraileventdatastore17), [Implementation.CLOUDTRAIL.EventDataStore.19](#implementationcloudtraileventdatastore19)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An AWS CloudTrail event data store supports a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your event data stores to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:DeleteResourcePolicy` | `$.ResourceArn` |
| `cloudtrail:PutResourcePolicy` | `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetResourcePolicy` | `$.ResourceArn` |

### Mitigation.CLOUDTRAIL.EventDataStore.7

An AWS CloudTrail event data store should be accessed by an AWS service principal only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.CLOUDTRAIL.EventDataStore.14](#threatcloudtraileventdatastore14)

**Implemented by:** [Implementation.CLOUDTRAIL.EventDataStore.20](#implementationcloudtraileventdatastore20), [Implementation.CLOUDTRAIL.EventDataStore.21](#implementationcloudtraileventdatastore21), [Implementation.CLOUDTRAIL.EventDataStore.22](#implementationcloudtraileventdatastore22)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your AWS CloudTrail event data store can grant an AWS service principal the `cloudtrail:StartQuery` action. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:PutResourcePolicy` | `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetResourcePolicy` | `$.ResourceArn` |

### Mitigation.CLOUDTRAIL.EventDataStore.8

An AWS CloudTrail event data store should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.CLOUDTRAIL.EventDataStore.4](#threatcloudtraileventdatastore4)

**Implemented by:** [Implementation.CLOUDTRAIL.EventDataStore.23](#implementationcloudtraileventdatastore23), [Implementation.CLOUDTRAIL.EventDataStore.24](#implementationcloudtraileventdatastore24), [Implementation.CLOUDTRAIL.EventDataStore.25](#implementationcloudtraileventdatastore25)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an event data store through the `$.TagsList[*].Key` and `$.TagsList[*].Value` request parameters, which form a list of key-value pairs, on `CreateEventDataStore` or `AddTags`. Owner and purpose tags help track ownership and the business function each event data store supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:AddTags` | `$.TagsList[*].Key`, `$.TagsList[*].Value` |
| `cloudtrail:CreateEventDataStore` | `$.TagsList[*].Key`, `$.TagsList[*].Value` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:ListTags` | `$.ResourceIdList[*]` |

### Mitigation.CLOUDTRAIL.EventDataStore.9

An AWS CloudTrail event data store should have termination protection enabled

**Goal:** [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection)

**Addresses:** [Threat.CLOUDTRAIL.EventDataStore.1](#threatcloudtraileventdatastore1), [Threat.CLOUDTRAIL.EventDataStore.12](#threatcloudtraileventdatastore12)

**Implemented by:** [Implementation.CLOUDTRAIL.EventDataStore.26](#implementationcloudtraileventdatastore26), [Implementation.CLOUDTRAIL.EventDataStore.27](#implementationcloudtraileventdatastore27), [Implementation.CLOUDTRAIL.EventDataStore.28](#implementationcloudtraileventdatastore28), [Implementation.CLOUDTRAIL.EventDataStore.29](#implementationcloudtraileventdatastore29)

**Scoping** (for [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection)): An AWS CloudTrail event data store has its own termination protection setting, `$.TerminationProtectionEnabled`, which you can turn on at creation or later. This setting helps protect the event data store from unintended termination.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateEventDataStore` | `$.TerminationProtectionEnabled` |
| `cloudtrail:UpdateEventDataStore` | `$.TerminationProtectionEnabled` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetEventDataStore` | `$.EventDataStore` |

### Mitigation.CLOUDTRAIL.Import.1

An AWS CloudTrail event data store's import S3 bucket access role should be assumed only by AWS CloudTrail acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.CLOUDTRAIL.Import.1](#threatcloudtrailimport1)

**Implemented by:** [Implementation.CLOUDTRAIL.Import.1](#implementationcloudtrailimport1), [Implementation.CLOUDTRAIL.Import.2](#implementationcloudtrailimport2), [Implementation.CLOUDTRAIL.Import.3](#implementationcloudtrailimport3)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): Your event data store's import binds its S3 bucket access role through the `$.ImportSource.S3.S3BucketAccessRoleArn` request parameter on `StartImport`, and that role's trust policy specifies which principals can assume it. Allowing only AWS CloudTrail, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:StartImport` | `$.ImportSource.S3.S3BucketAccessRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetImport` | `$.ImportId` |

### Mitigation.CLOUDTRAIL.Query.1

An AWS CloudTrail event data store's query should only be configured with a trusted Amazon S3 bucket

**Goal:** [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)

**Addresses:** [Threat.CLOUDTRAIL.Query.1](#threatcloudtrailquery1)

**Implemented by:** [Implementation.CLOUDTRAIL.Query.1](#implementationcloudtrailquery1), [Implementation.CLOUDTRAIL.Query.2](#implementationcloudtrailquery2)

**Scoping** (for [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)): An AWS CloudTrail event data store's query sets its delivery destination at creation through `$.DeliveryS3Uri`, which can name Amazon S3 buckets in another account. Restricting the delivery destination helps keep your query results flowing only to trusted targets.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:StartQuery` | `$.DeliveryS3Uri` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:DescribeQuery` | `$.QueryId` |

### Mitigation.CLOUDTRAIL.Trail.1

An AWS CloudTrail trail should be configured to send logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.CLOUDTRAIL.Trail.8](#threatcloudtrailtrail8), [Threat.CLOUDTRAIL.Trail.9](#threatcloudtrailtrail9)

**Implemented by:** [Implementation.CLOUDTRAIL.Trail.1](#implementationcloudtrailtrail1), [Implementation.CLOUDTRAIL.Trail.2](#implementationcloudtrailtrail2), [Implementation.CLOUDTRAIL.Trail.3](#implementationcloudtrailtrail3), [ManagedControl.CLOUDTRAIL.Trail.1](#managedcontrolcloudtrailtrail1), [ManagedControl.CLOUDTRAIL.Trail.2](#managedcontrolcloudtrailtrail2)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): Your trail records account activity as the management, data, Insights, and network activity events that match its settings, and its CloudWatch Logs integration controls their delivery. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | `$.CloudWatchLogsLogGroupArn`, `$.CloudWatchLogsRoleArn` |
| `cloudtrail:UpdateTrail` | `$.CloudWatchLogsLogGroupArn`, `$.CloudWatchLogsRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:DescribeTrails` | `$.trailNameList[*]` |
| `cloudtrail:GetTrail` | `$.Name` |
| `cloudtrail:GetTrailStatus` | `$.Name` |

### Mitigation.CLOUDTRAIL.Trail.2

An AWS CloudTrail trail's CloudWatch Logs role should be assumed only by AWS CloudTrail acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.CLOUDTRAIL.Trail.7](#threatcloudtrailtrail7)

**Implemented by:** [Implementation.CLOUDTRAIL.Trail.4](#implementationcloudtrailtrail4), [Implementation.CLOUDTRAIL.Trail.5](#implementationcloudtrailtrail5), [Implementation.CLOUDTRAIL.Trail.6](#implementationcloudtrailtrail6), [Implementation.CLOUDTRAIL.Trail.7](#implementationcloudtrailtrail7)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You can pass your trail's CloudWatch Logs role through the `$.CloudWatchLogsRoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only AWS CloudTrail, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | `$.CloudWatchLogsRoleArn` |
| `cloudtrail:UpdateTrail` | `$.CloudWatchLogsRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:DescribeTrails` | `$.trailNameList[*]` |
| `cloudtrail:GetTrail` | `$.Name` |

### Mitigation.CLOUDTRAIL.Trail.3

An AWS CloudTrail trail should have CloudTrail Insights and CloudTrail aggregated events enabled to collect Insights events and 5-minute summaries of data events

**Goal:** [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)

**Addresses:** [Threat.CLOUDTRAIL.Trail.2](#threatcloudtrailtrail2), [Threat.CLOUDTRAIL.Trail.5](#threatcloudtrailtrail5)

**Implemented by:** [Implementation.CLOUDTRAIL.Trail.8](#implementationcloudtrailtrail8), [Implementation.CLOUDTRAIL.Trail.9](#implementationcloudtrailtrail9), [Implementation.CLOUDTRAIL.Trail.10](#implementationcloudtrailtrail10)

**Scoping** (for [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)): Your AWS CloudTrail trail supports CloudTrail Insights on its management and data events, and CloudTrail aggregated events on its data events. These features capture detailed operational and security telemetry, such as API call rate, API error rate and data event summaries, kept outside Amazon CloudWatch Metrics.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:PutEventConfiguration` | `$.AggregationConfigurations[*].EventCategory`, `$.AggregationConfigurations[*].Templates[*]` |
| `cloudtrail:PutInsightSelectors` | `$.InsightSelectors[*].EventCategories[*]`, `$.InsightSelectors[*].InsightType` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:GetEventConfiguration` | `$.TrailName` |
| `cloudtrail:GetInsightSelectors` | `$.TrailName` |
| `cloudtrail:GetTrail` | `$.Name` |
| `cloudtrail:ListInsightsData` | `$.InsightSource` |
| `cloudtrail:ListInsightsMetricData` | `$.TrailName` |

### Mitigation.CLOUDTRAIL.Trail.4

An AWS CloudTrail trail's log file and digest file should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.CLOUDTRAIL.Trail.3](#threatcloudtrailtrail3), [Threat.CLOUDTRAIL.Trail.6](#threatcloudtrailtrail6)

**Implemented by:** [Implementation.CLOUDTRAIL.Trail.11](#implementationcloudtrailtrail11), [Implementation.CLOUDTRAIL.Trail.12](#implementationcloudtrailtrail12), [Implementation.CLOUDTRAIL.Trail.13](#implementationcloudtrailtrail13), [ManagedControl.CLOUDTRAIL.Trail.3](#managedcontrolcloudtrailtrail3), [ManagedControl.CLOUDTRAIL.Trail.4](#managedcontrolcloudtrailtrail4)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Log file SSE-KMS encryption uses an AWS KMS customer managed key to encrypt the log files and digest files your AWS CloudTrail trail delivers. Using a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | `$.KmsKeyId` |
| `cloudtrail:UpdateTrail` | `$.KmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:DescribeTrails` | `$.trailNameList[*]` |
| `cloudtrail:GetTrail` | `$.Name` |

### Mitigation.CLOUDTRAIL.Trail.5

An AWS CloudTrail trail should only be configured with a trusted Amazon S3 bucket, Amazon SNS topic or AWS KMS key

**Goal:** [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)

**Addresses:** [Threat.CLOUDTRAIL.Trail.1](#threatcloudtrailtrail1)

**Implemented by:** [Implementation.CLOUDTRAIL.Trail.14](#implementationcloudtrailtrail14), [Implementation.CLOUDTRAIL.Trail.15](#implementationcloudtrailtrail15), [Implementation.CLOUDTRAIL.Trail.16](#implementationcloudtrailtrail16)

**Scoping** (for [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)): An AWS CloudTrail trail sets its log file bucket, notification topic and encryption key through `$.S3BucketName`, `$.SnsTopicName` and `$.KmsKeyId`, which can name Amazon S3 buckets, Amazon SNS topics and AWS KMS keys in another account. Restricting the log file bucket, notification topic and encryption key helps keep your log files, delivery notifications and data key requests flowing only to trusted targets.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:CreateTrail` | `$.KmsKeyId`, `$.S3BucketName`, `$.SnsTopicName` |
| `cloudtrail:UpdateTrail` | `$.KmsKeyId`, `$.S3BucketName`, `$.SnsTopicName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:DescribeTrails` | `$.trailNameList[*]` |
| `cloudtrail:GetTrail` | `$.Name` |

### Mitigation.CLOUDTRAIL.Trail.6

An AWS CloudTrail trail should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.CLOUDTRAIL.Trail.4](#threatcloudtrailtrail4)

**Implemented by:** [Implementation.CLOUDTRAIL.Trail.17](#implementationcloudtrailtrail17), [Implementation.CLOUDTRAIL.Trail.18](#implementationcloudtrailtrail18), [Implementation.CLOUDTRAIL.Trail.19](#implementationcloudtrailtrail19)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a trail through the `$.TagsList[*].Key` and `$.TagsList[*].Value` request parameters of `CreateTrail`, which carry a list of key-value pairs, or later by calling `AddTags`. Owner and purpose tags help track ownership and the business function each trail supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudtrail:AddTags` | `$.TagsList[*].Key`, `$.TagsList[*].Value` |
| `cloudtrail:CreateTrail` | `$.TagsList[*].Key`, `$.TagsList[*].Value` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudtrail:ListTags` | `$.ResourceIdList[*]` |

---

## Implementations

### Implementation.CLOUDTRAIL.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.1](#mitigationcloudtrail1)

**Scoping** (for [Mitigation.CLOUDTRAIL.1](#mitigationcloudtrail1)): This implementation guidance recommends using your VPC endpoint policy to govern AWS CloudTrail API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to AWS CloudTrail resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.CLOUDTRAIL.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:GetQueryResults`
- `cloudtrail:StartQuery`

**Implements:** [Mitigation.CLOUDTRAIL.1](#mitigationcloudtrail1)

**Scoping** (for [Mitigation.CLOUDTRAIL.1](#mitigationcloudtrail1)): This implementation guidance recommends recording AWS CloudTrail API calls made through your VPC endpoints, which are logged with an `eventSource` of `cloudtrail.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.CLOUDTRAIL.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2)

**Scoping** (for [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2)): This implementation guidance recommends governing AWS CloudTrail API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making AWS CloudTrail API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.CLOUDTRAIL.4

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:GetQueryResults`
- `cloudtrail:LookupEvents`
- `cloudtrail:StartQuery`

**Implements:** [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2)

**Scoping** (for [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2)): This implementation guidance recommends recording AWS CloudTrail API calls made through your VPC endpoints, which are logged with an `eventSource` of `cloudtrail.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.CLOUDTRAIL.Channel.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.Channel.1](#mitigationcloudtrailchannel1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.1](#mitigationcloudtrailchannel1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern AWS CloudTrail Data API calls. As a result, your identities are restricted from ingesting audit events through channels outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.CLOUDTRAIL.Channel.2

*Resource policy — Preventive*

Attaches to `AWS::CloudTrail::Channel` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail-data:PutAuditEvents` | `arn:${Partition}:cloudtrail:${Region}:${Account}:channel/${ChannelId}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)): This implementation guidance recommends governing AWS CloudTrail Data API calls against your channel with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`). These conditions help prevent identities outside your organization from accessing your channel.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.CLOUDTRAIL.Channel.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)): This implementation guidance recommends validating `$.ResourcePolicy`, the resource-based policy document for your CloudTrail channel, before provisioning the channel's resource-based policy. The hook helps prevent a policy that can grant access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Data perimeter** (for [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)): A CloudFormation Hook can inspect the `$.ResourcePolicy` property of the `AWS::CloudTrail::ResourcePolicy` resource before provisioning. This helps prevent developers from specifying a channel policy that grants `cloudtrail-data:PutAuditEvents` permissions to untrusted identities. The reference policy you supply to the hook can list your direct-integration partner accounts as trusted identities.
- [AWS::CloudTrail::ResourcePolicy resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-resourcepolicy.html)
- [ResourcePolicy property of AWS::CloudTrail::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-resourcepolicy.html#cfn-cloudtrail-resourcepolicy-resourcepolicy)

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.Channel.4

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:PutResourcePolicy` — `$.ResourceArn`, `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)): This implementation guidance recommends monitoring `PutResourcePolicy` management events where `$.ResourceArn`, the ARN of the resource receiving the policy, identifies one of your channels. Reviewing `$.ResourcePolicy`, the channel's resource-based policy that names who can call `PutAuditEvents`, helps you detect grants to unexpected principals outside your organization.

**Data perimeter:** CloudTrail records `PutResourcePolicy` calls as management events, including `$.ResourcePolicy`, the policy document sent in the request. Reviewing that document helps you spot a channel policy change that admits an unexpected principal to call `PutAuditEvents`. If a change is unintended, you can remediate it with the responsive controls of your choice.
- [PutResourcePolicy ResourcePolicy request parameter](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html#awscloudtrail-PutResourcePolicy-request-ResourcePolicy)
- [AWS CloudTrail PutResourcePolicy API reference](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html)

### Implementation.CLOUDTRAIL.Channel.5

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::ResourcePolicy`: `$.configuration.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)): This implementation guidance recommends reading `$.configuration.ResourcePolicy`, your channel's resource-based policy, and evaluating it for access beyond your reference policy and for AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect event delivery access to your channel that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.Channel.6

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail-data:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `cloudtrail-data:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)): This implementation guidance recommends governing AWS CloudTrail Data Service API calls against your channels with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your channels.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.CLOUDTRAIL.Channel.7

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:PutResourcePolicy` | `arn:aws:cloudtrail:*:*:channel/*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `cloudtrail:PutResourcePolicy` on your CloudTrail channels. Calling `PutResourcePolicy` attaches `$.ResourcePolicy`, the channel's resource-based policy that decides which principals, including those in other accounts, can deliver events to it. As a result, principals you have not exempted with the `dp:exclude:identity` tag are restricted from extending that access to identities outside your organization.

**Data perimeter:** Restricting `cloudtrail:PutResourcePolicy` to selected principals helps prevent other principals in your organization from letting identities outside your organization deliver events to your channels. You can apply this restriction to resource-based policy actions across many services, exempting principals that carry the `dp:exclude:identity` tag.
- [AWS CloudTrail API Reference: PutResourcePolicy](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html)
- [Data perimeter policy example: Restrict resource-based policy configurations SCP](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.CLOUDTRAIL.Channel.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::Channel`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an AWS CloudTrail channel that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.CLOUDTRAIL.Channel.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `cloudtrail:ListChannels`; check `$.Channels[*].ChannelArn`
2. Call `cloudtrail:ListTags` with `$.ResourceIdList[*]`; check `$.ResourceTagList[*].ResourceId`, `$.ResourceTagList[*].TagsList[*].Key`, `$.ResourceTagList[*].TagsList[*].Value`

**Implements:** [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3)): This implementation guidance recommends reading `$.ResourceTagList[*].TagsList[*].Key` on each CloudTrail channel listed through `$.Channels[*].ChannelArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each CloudTrail channel to an accountable owner and the business function it supports.

### Implementation.CLOUDTRAIL.Channel.10

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:AddTags` | `arn:aws:cloudtrail:*:*:channel/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `cloudtrail:CreateChannel` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `cloudtrail:RemoveTags` | `arn:aws:cloudtrail:*:*:channel/*` | `aws:TagKeys` |

**Implements:** [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3)

**Scoping** (for [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3)): This implementation guidance recommends restricting `cloudtrail:CreateChannel` and `cloudtrail:AddTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS CloudTrail channel without the owner and purpose tag keys, or removing them through `cloudtrail:RemoveTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.CLOUDTRAIL.Dashboard.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.1](#mitigationcloudtraildashboard1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.1](#mitigationcloudtraildashboard1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern AWS CloudTrail API calls. As a result, your identities are restricted from accessing dashboards outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.CLOUDTRAIL.Dashboard.2

*Resource policy — Preventive*

Attaches to `AWS::CloudTrail::Dashboard` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:*` | `arn:${Partition}:cloudtrail:${Region}:${Account}:dashboard/${DashboardName}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)): This implementation guidance recommends governing AWS CloudTrail API calls against your dashboard with the `aws:SourceArn` and `aws:SourceAccount` condition keys that its resource-based policy supports. Restricting CloudTrail to refreshing only your dashboard on behalf of your account helps prevent identities outside your organization from accessing your dashboard.

### Implementation.CLOUDTRAIL.Dashboard.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)): This implementation guidance recommends validating `$.ResourcePolicy`, the resource-based policy document, before provisioning the resource-based policy for your CloudTrail Lake dashboard. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Data perimeter** (for [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)): Validating `$.ResourcePolicy` on `AWS::CloudTrail::ResourcePolicy` helps prevent a resource-based policy that grants permissions to identities other than trusted identities from being provisioned for your dashboard. This proactive check supports your identity perimeter, where only trusted identities can access your resources.
- [AWS::CloudTrail::ResourcePolicy resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-resourcepolicy.html)
- [ResourcePolicy property of AWS::CloudTrail::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-resourcepolicy.html#cfn-cloudtrail-resourcepolicy-resourcepolicy)

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.Dashboard.4

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:PutResourcePolicy` — `$.ResourceArn`, `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)): This implementation guidance recommends flagging `PutResourcePolicy` management events whose `$.ResourceArn`, the ARN of the resource receiving the policy, identifies one of your dashboards. Reviewing `$.ResourcePolicy`, the policy that lets CloudTrail refresh the dashboard on your behalf, helps you detect changes to who can access the dashboard.

**Data perimeter:** Monitoring `PutResourcePolicy` calls, and specifically the `$.ResourcePolicy` request parameter, helps you review each change to the resource-based policy on your dashboards. If a change does not fit your identity perimeter, you can remediate it with the responsive controls of your choice.
- [PutResourcePolicy ResourcePolicy request parameter](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html#awscloudtrail-PutResourcePolicy-request-ResourcePolicy)
- [AWS CloudTrail PutResourcePolicy API reference](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html)

### Implementation.CLOUDTRAIL.Dashboard.5

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::ResourcePolicy`: `$.configuration.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)): This implementation guidance recommends reading `$.configuration.ResourcePolicy`, the resource-based policy attached to your dashboard, and evaluating it for public access, access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your AWS CloudTrail dashboard that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.Dashboard.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:PutResourcePolicy` | `arn:aws:cloudtrail:*:*:dashboard/*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `cloudtrail:PutResourcePolicy` on your CloudTrail Lake dashboards. As a result, principals you have not excluded through this tag are restricted from setting the resource-based policy that grants access to a dashboard. This supports your identity perimeter objective that only trusted identities can access your dashboards.

**Data perimeter:** Resource control policies (RCPs) do not currently support CloudTrail dashboards. Restricting `cloudtrail:PutResourcePolicy` to select principals in a service control policy (SCP) helps you govern dashboard resource-based policies centrally instead. You can apply the same restriction to other services that RCPs do not yet support.
- [AWS CloudTrail PutResourcePolicy API reference](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html)
- [Example SCP that restricts resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.CLOUDTRAIL.Dashboard.7

*Resource policy — Preventive*

Attaches to `AWS::CloudTrail::Dashboard` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:StartDashboardRefresh` | `arn:${Partition}:cloudtrail:${Region}:${Account}:dashboard/${DashboardName}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3)): This implementation guidance recommends governing `cloudtrail:StartDashboardRefresh` on your AWS CloudTrail dashboard with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from refreshing your dashboard.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.CLOUDTRAIL.Dashboard.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3)): This implementation guidance recommends validating `$.ResourcePolicy`, your AWS CloudTrail dashboard's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.Dashboard.9

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::ResourcePolicy`: `$.configuration.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3)): This implementation guidance recommends reading `$.configuration.ResourcePolicy`, your dashboard's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.Dashboard.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::Dashboard`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an AWS CloudTrail dashboard that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.CLOUDTRAIL.Dashboard.11

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `cloudtrail:ListDashboards`; check `$.Dashboards[*].DashboardArn`
2. Call `cloudtrail:ListTags` with `$.ResourceIdList[*]`; check `$.ResourceTagList[*].TagsList[*].Key`, `$.ResourceTagList[*].TagsList[*].Value`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4)): This implementation guidance recommends reading `$.ResourceTagList[*].TagsList[*].Key` on each CloudTrail Lake dashboard listed through `$.Dashboards[*].DashboardArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each CloudTrail Lake dashboard to an accountable owner and the business function it supports.

### Implementation.CLOUDTRAIL.Dashboard.12

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:AddTags` | `arn:aws:cloudtrail:*:*:dashboard/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `cloudtrail:CreateDashboard` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `cloudtrail:RemoveTags` | `arn:aws:cloudtrail:*:*:dashboard/*` | `aws:TagKeys` |

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4)): This implementation guidance recommends restricting `cloudtrail:CreateDashboard` and `cloudtrail:AddTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS CloudTrail dashboard without the owner and purpose tag keys, or removing them through `cloudtrail:RemoveTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.CLOUDTRAIL.Dashboard.13

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::Dashboard`: `$.TerminationProtectionEnabled`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5)): This implementation guidance recommends validating, before provisioning, that `$.TerminationProtectionEnabled`, the termination protection setting, is enabled. Stack operations that leave it disabled fail, helping prevent a dashboard from being provisioned without termination protection.

### Implementation.CLOUDTRAIL.Dashboard.14

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:DeleteDashboard`
- `cloudtrail:UpdateDashboard` — `$.TerminationProtectionEnabled` = `false`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5)): This implementation guidance recommends recording `UpdateDashboard` calls that set `$.TerminationProtectionEnabled`, the termination protection setting, to false on your dashboard, and recording the `DeleteDashboard` calls that follow. Because termination protection must be disabled before a dashboard can be terminated, those update calls give you an early signal to investigate.

### Implementation.CLOUDTRAIL.Dashboard.15

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `cloudtrail:ListDashboards`; check `$.Dashboards[*].DashboardArn`, `$.Dashboards[*].Type`
2. Call `cloudtrail:GetDashboard` with `$.DashboardId`; check `$.TerminationProtectionEnabled`

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5)): This implementation guidance recommends reading `$.TerminationProtectionEnabled`, the termination protection setting, on each dashboard, calling `GetDashboard` for every dashboard that `ListDashboards` returns. Flagging any dashboard where that setting is disabled helps you find those that `DeleteDashboard` would accept.

### Implementation.CLOUDTRAIL.Dashboard.16

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:DeleteDashboard` | `arn:aws:cloudtrail:*:*:dashboard/*` | `aws:PrincipalArn` (alternatives: `aws:PrincipalTag/${TagKey}`) |

**Implements:** [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5)

**Scoping** (for [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5)): This implementation guidance recommends applying the `aws:PrincipalArn` condition key in a service control policy (SCP) to govern `cloudtrail:DeleteDashboard` on your CloudTrail Lake dashboards. As a result, principals other than those you designate are restricted from deleting your dashboards, even when termination protection is disabled.

**Reference:** To restrict access to select principals, use the `aws:PrincipalArn` or `aws:PrincipalTag/tag-key` condition keys. Use `aws:PrincipalArn` to specify the Amazon Resource Names (ARNs) of the principals. Those ARNs can follow a naming convention or an IAM path that scopes the restriction to a set of principals without enumerating each one. Use `aws:PrincipalTag/tag-key` to identify those principals by a tag attached to them. Choose the condition key that matches your IAM policy management strategy.
- [SCP sample: Deny deletion and modification of specific CloudTrail trails except by a privileged role](https://github.com/aws-samples/service-control-policy-examples/blob/main/Deny-changes-to-security-services/Deny-modifications-to-specific-CloudTrail-trails.json)

### Implementation.CLOUDTRAIL.EventDataStore.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::EventDataStore`: `$.FederationRoleArn`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1)): This implementation guidance recommends validating the trust policy of `$.FederationRoleArn`, your event data store's federation role, including source conditions on service principals, before provisioning. This helps prevent the event data store from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain.

The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.EventDataStore.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `cloudtrail:ListEventDataStores`; check `$.EventDataStores[*].EventDataStoreArn`
2. Call `cloudtrail:GetEventDataStore` with `$.EventDataStore`; check `$.FederationRoleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1)): This implementation guidance recommends reading `$.FederationRoleArn`, your event data store's federation role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.EventDataStore.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `lakeformation.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1)): This implementation guidance recommends a trust policy that restricts assumption of your event data store's federation role, `$.FederationRoleArn`, to the `lakeformation.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS Lake Formation from assuming the role on behalf of Lake Formation resources in accounts or Regions outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.CLOUDTRAIL.EventDataStore.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your AWS CloudTrail event data store's federation role, `$.FederationRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.CLOUDTRAIL.EventDataStore.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::EventDataStore`: `$.InsightSelectors[*].InsightType`, `$.InsightsDestination`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2)): This implementation guidance recommends validating that `$.InsightSelectors[*].InsightType`, the Insights types to log, and `$.InsightsDestination`, the destination event data store for Insights events, both have values that enable CloudTrail Insights before provisioning. That validation helps prevent an AWS CloudTrail event data store without CloudTrail Insights from being provisioned.

### Implementation.CLOUDTRAIL.EventDataStore.6

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:DeleteEventDataStore` — `$.EventDataStore`
- `cloudtrail:PutInsightSelectors` — `$.EventDataStore`, `$.InsightSelectors[*].InsightType`, `$.InsightsDestination`
- `cloudtrail:StopEventDataStoreIngestion` — `$.EventDataStore`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2)): This implementation guidance recommends recording the `PutInsightSelectors`, `StopEventDataStoreIngestion`, and `DeleteEventDataStore` calls on your event data store that rewrite `$.InsightSelectors[*].InsightType`, the enabled Insights types, and `$.InsightsDestination`, the event data store where Insights events go, or that interrupt or remove CloudTrail Insights. Recording those calls and their calling identity helps you detect a change that stops the detailed telemetry collected outside Amazon CloudWatch Metrics.

### Implementation.CLOUDTRAIL.EventDataStore.7

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::EventDataStore`: `$.configuration.AdvancedEventSelectors[*].FieldSelectors[*].Field`, `$.configuration.AdvancedEventSelectors[*].FieldSelectors[*].Equals[*]`, `$.configuration.InsightSelectors[*].InsightType`, `$.configuration.InsightsDestination`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2)): This implementation guidance recommends flagging each event data store whose `$.configuration.AdvancedEventSelectors[*].FieldSelectors[*].Field`, the advanced event selector field, and `$.configuration.AdvancedEventSelectors[*].FieldSelectors[*].Equals[*]`, the values that field matches, select management events while `$.configuration.InsightSelectors[*].InsightType`, the CloudTrail Insights types it logs, or `$.configuration.InsightsDestination`, the destination event data store for Insights events, is absent. Flagging them helps you detect resources whose recorded configuration does not enable CloudTrail Insights.

### Implementation.CLOUDTRAIL.EventDataStore.8

*Resource policy — Preventive*

Attaches to `AWS::CloudTrail::EventDataStore` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:*` | `arn:${Partition}:cloudtrail:${Region}:${Account}:eventdatastore/${EventDataStoreId}` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:SourceVpc` (alternatives: `aws:SourceVpce`), `aws:ViaAWSService` |
| `cloudtrail:*` | `arn:${Partition}:cloudtrail:${Region}:${Account}:eventdatastore/${EventDataStoreId}` | `aws:RequestedRegion`, `aws:SourceVpc` |

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3)): This implementation guidance recommends governing AWS CloudTrail API calls against your event data store with the `aws:SourceIp`, `aws:SourceVpc`, and `aws:RequestedRegion` condition keys in its resource-based policy. These conditions help restrict `cloudtrail:GetEventDataStore` and the query actions to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys. These scope access to a specific VPC or VPC endpoint. Because VPC IDs are unique only within a Region, pair `aws:SourceVpc` with `aws:RequestedRegion`. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.CLOUDTRAIL.EventDataStore.9

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3)): This implementation guidance recommends validating `$.ResourcePolicy`, your event data store's resource-based policy, for the `aws:SourceIp`, `aws:SourceVpc`, and `aws:SourceVpce` condition keys before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your event data store.

**Data perimeter** (for [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3)): You can use a CloudFormation Hook on the `AWS::CloudTrail::ResourcePolicy` resource type to inspect its `$.ResourcePolicy` document before deployment. The hook can fail provisioning when developers specify a policy that grants access to your event data store from unexpected networks. The policy can still exempt AWS services that access your event data store on your behalf (`aws:PrincipalIsAWSService`), such as CloudTrail refreshing your dashboards.
- [AWS::CloudTrail::ResourcePolicy resource type reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-resourcepolicy.html)
- [ResourcePolicy property of AWS::CloudTrail::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-resourcepolicy.html#cfn-cloudtrail-resourcepolicy-resourcepolicy)

### Implementation.CLOUDTRAIL.EventDataStore.10

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:PutResourcePolicy` — `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3)): This implementation guidance recommends monitoring CloudTrail management events for `PutResourcePolicy` calls, including `$.ResourcePolicy`, the resource-based policy attached to your event data store. Reviewing each logged policy helps you detect changes that may allow your event data store to be queried from unexpected networks.

**Data perimeter:** This detective control complements your network perimeter, whose objective is that your event data store can be accessed only from expected networks. Monitoring `PutResourcePolicy` calls helps you review `$.ResourcePolicy`, the resource-based policy each call attaches, for changes that may weaken that perimeter. If necessary, remediate those changes with the responsive controls of your choice.
- [PutResourcePolicy ResourcePolicy request parameter](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html#awscloudtrail-PutResourcePolicy-request-ResourcePolicy)
- [PutResourcePolicy - AWS CloudTrail API Reference](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html)

### Implementation.CLOUDTRAIL.EventDataStore.11

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:PutResourcePolicy` | `arn:aws:cloudtrail:*:*:eventdatastore/*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3), [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3)): This implementation guidance recommends applying a service control policy (SCP) to govern `cloudtrail:PutResourcePolicy` on your event data stores while exempting designated IAM principals (`aws:PrincipalTag/dp:exclude:identity`). As a result, other IAM principals in your member accounts are restricted from attaching resource-based policies that could permit access from unexpected networks.

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `cloudtrail:PutResourcePolicy` on your event data stores. Principals you have not designated through that tag are restricted from granting other accounts access through your event data store's resource-based policy.

**Data perimeter:** Resource control policies (RCPs) do not apply to the CloudTrail actions that an event data store's resource-based policy can grant. With no RCP available, that resource-based policy is your resource-side control over access from other accounts. Restricting the `cloudtrail:PutResourcePolicy` permission to select IAM principals helps limit who can grant that access.
- [PutResourcePolicy – AWS CloudTrail API Reference](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html)
- [Example SCP: Restrict resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

**Data perimeter:** Resource control policies (RCPs) don't currently apply to AWS CloudTrail actions on event data stores. An RCP therefore can't restrict access that your event data store's resource-based policy grants to other accounts. This data perimeter control recommends restricting `cloudtrail:PutResourcePolicy` permissions to select principals by using a service control policy (SCP) instead.
- [PutResourcePolicy — AWS CloudTrail API Reference](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html)
- [Example SCP: Restrict resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.CLOUDTRAIL.EventDataStore.12

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.4](#mitigationcloudtraileventdatastore4)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.4](#mitigationcloudtraileventdatastore4)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern AWS CloudTrail API calls. As a result, your identities are restricted from accessing event data stores outside your organization, except through Lake query federation, which AWS Lake Formation authorizes.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.CLOUDTRAIL.EventDataStore.13

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::EventDataStore`: `$.KmsKeyId`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)): This implementation guidance recommends validating `$.KmsKeyId`, the AWS KMS key that encrypts the events in your event data store, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an AWS CloudTrail event data store from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.CLOUDTRAIL.EventDataStore.14

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::EventDataStore`: `$.configuration.KmsKeyId`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)): This implementation guidance recommends reading `$.configuration.KmsKeyId`, the KMS key that encrypts the events in your event data store, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging event data stores whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.CLOUDTRAIL.EventDataStore.15

*Resource policy — Preventive*

Attaches to `AWS::CloudTrail::EventDataStore` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:*` | `arn:${Partition}:cloudtrail:${Region}:${Account}:eventdatastore/${EventDataStoreId}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `cloudtrail:*` | `arn:${Partition}:cloudtrail:${Region}:${Account}:eventdatastore/${EventDataStoreId}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)): This implementation guidance recommends governing AWS CloudTrail API calls against your event data store with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your event data store.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf.

As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`.

To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys.

Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.CLOUDTRAIL.EventDataStore.16

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)): This implementation guidance recommends validating `$.ResourcePolicy`, the resource-based policy document, before provisioning the resource-based policy on your CloudTrail Lake event data store. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify such as `cloudtrail:StartQuery`, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Data perimeter** (for [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)): The `$.ResourcePolicy` property of an `AWS::CloudTrail::ResourcePolicy` resource can grant principals in other accounts permission to query your event data store and view query results. A CloudFormation Hook that validates this property helps prevent developers from provisioning a policy that grants permissions to identities other than your trusted identities. This check supports your identity perimeter, where only trusted identities can access your resources.
- [AWS::CloudTrail::ResourcePolicy resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-resourcepolicy.html)
- [ResourcePolicy property of AWS::CloudTrail::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-resourcepolicy.html#cfn-cloudtrail-resourcepolicy-resourcepolicy)

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.EventDataStore.17

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:PutResourcePolicy` — `$.ResourceArn`, `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)): This implementation guidance recommends monitoring `PutResourcePolicy` management events and reviewing `$.ResourcePolicy`, the resource-based policy that grants principals query access to your event data store. Flagging policies that grant access to principals outside your organization helps you detect and remediate changes that conflict with your identity perimeter.

**Data perimeter:** Monitoring `PutResourcePolicy` calls and their `$.ResourcePolicy` request parameter gives you a record of changes to the resource-based policy on your event data store. When a change grants access to identities outside your organization, you can remediate it with the responsive controls you choose.
- [ResourcePolicy request parameter of the CloudTrail PutResourcePolicy API](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html#awscloudtrail-PutResourcePolicy-request-ResourcePolicy)
- [AWS CloudTrail PutResourcePolicy API reference](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_PutResourcePolicy.html)

### Implementation.CLOUDTRAIL.EventDataStore.19

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::ResourcePolicy`: `$.configuration.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6)): This implementation guidance recommends reading `$.configuration.ResourcePolicy`, your event data store's resource-based policy, and evaluating it for public access, access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your event data store that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.EventDataStore.20

*Resource policy — Preventive*

Attaches to `AWS::CloudTrail::EventDataStore` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:StartQuery` | `arn:${Partition}:cloudtrail:${Region}:${Account}:eventdatastore/${EventDataStoreId}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7)): This implementation guidance recommends governing `cloudtrail:StartQuery` on your AWS CloudTrail event data store with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from querying your event data store.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.CLOUDTRAIL.EventDataStore.21

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7)): This implementation guidance recommends validating `$.ResourcePolicy`, your AWS CloudTrail event data store's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.EventDataStore.22

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::ResourcePolicy`: `$.configuration.ResourcePolicy`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7)): This implementation guidance recommends reading `$.configuration.ResourcePolicy`, your event data store's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.EventDataStore.23

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::EventDataStore`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an event data store that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.CLOUDTRAIL.EventDataStore.24

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::EventDataStore`: `$.configuration.Tags[*].Key`, `$.configuration.Tags[*].Value`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each event data store and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each event data store to an accountable owner and the business function it supports.

### Implementation.CLOUDTRAIL.EventDataStore.25

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:AddTags` | `arn:aws:cloudtrail:*:*:eventdatastore/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `cloudtrail:CreateEventDataStore` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `cloudtrail:RemoveTags` | `arn:aws:cloudtrail:*:*:eventdatastore/*` | `aws:TagKeys` |

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8)): This implementation guidance recommends restricting `cloudtrail:CreateEventDataStore` and `cloudtrail:AddTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an event data store without the owner and purpose tag keys, or removing them through `cloudtrail:RemoveTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.CLOUDTRAIL.EventDataStore.26

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::EventDataStore`: `$.TerminationProtectionEnabled`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)): This implementation guidance recommends validating, before provisioning, that `$.TerminationProtectionEnabled`, the termination protection setting, is enabled. Stack operations that leave it disabled fail, helping prevent an event data store from being provisioned without termination protection.

### Implementation.CLOUDTRAIL.EventDataStore.27

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:DeleteEventDataStore`
- `cloudtrail:UpdateEventDataStore` — `$.TerminationProtectionEnabled` = `false`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)): This implementation guidance recommends recording `UpdateEventDataStore` calls that set `$.TerminationProtectionEnabled`, the termination protection setting, to false on your event data store, and recording the `DeleteEventDataStore` calls that follow. Because termination protection must be disabled before an event data store can be terminated, those update calls give you an early signal to investigate.

### Implementation.CLOUDTRAIL.EventDataStore.28

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::EventDataStore`: `$.configuration.TerminationProtectionEnabled`

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)): This implementation guidance recommends reading `$.configuration.TerminationProtectionEnabled`, the termination protection setting, on each event data store. Flagging any event data store where that setting is disabled helps you find those that `DeleteEventDataStore` would accept.

### Implementation.CLOUDTRAIL.EventDataStore.29

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:DeleteEventDataStore` | `arn:aws:cloudtrail:*:*:eventdatastore/*` | `aws:PrincipalArn` (alternatives: `aws:PrincipalTag/${TagKey}`) |

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)

**Scoping** (for [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9)): This implementation guidance recommends applying the `aws:PrincipalArn` condition key in a service control policy (SCP) to govern `cloudtrail:DeleteEventDataStore` on your event data stores. This condition helps prevent principals in your member accounts from deleting a store unless you have designated them. This restriction applies even when `$.TerminationProtectionEnabled`, the store's termination protection setting, is false.

**Reference:** To restrict access to select principals, use the `aws:PrincipalArn` or `aws:PrincipalTag/tag-key` condition keys. Use `aws:PrincipalArn` to specify the Amazon Resource Names (ARNs) of the principals. Those ARNs can follow a naming convention or an IAM path that scopes the restriction to a set of principals without enumerating each one. Use `aws:PrincipalTag/tag-key` to identify those principals by a tag attached to them. Choose the condition key that matches your IAM policy management strategy.
- [SCP sample: Deny changes to specific CloudTrail trails except by a privileged role](https://github.com/aws-samples/service-control-policy-examples/blob/main/Deny-changes-to-security-services/Deny-modifications-to-specific-CloudTrail-trails.json)

### Implementation.CLOUDTRAIL.Import.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `cloudtrail:ListImports`; check `$.Imports[*].ImportId`
2. Call `cloudtrail:GetImport` with `$.ImportId`; check `$.ImportSource.S3.S3BucketAccessRoleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1)): This implementation guidance recommends reading `$.ImportSource.S3.S3BucketAccessRoleArn`, your event data store's import S3 bucket access role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.Import.2

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `cloudtrail.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1)): This implementation guidance recommends a trust policy that restricts assumption of your AWS CloudTrail event data store's import S3 bucket access role, `$.ImportSource.S3.S3BucketAccessRoleArn`, to the `cloudtrail.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS CloudTrail from assuming the role on behalf of event data stores outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.CLOUDTRAIL.Import.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your AWS CloudTrail event data store's import S3 bucket access role, `$.ImportSource.S3.S3BucketAccessRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.CLOUDTRAIL.Query.1

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:StartQuery` — `$.DeliveryS3Uri`

**Implements:** [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1)): This implementation guidance recommends recording `StartQuery` calls together with `$.DeliveryS3Uri`, the URI of the Amazon S3 bucket where CloudTrail delivers the query results. Recording those calls helps you detect an AWS CloudTrail event data store's query configured with an Amazon S3 bucket URI outside your organization, to which it delivers its result files.

**Data perimeter** (for [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1)): No IAM condition key identifies the delivery bucket that a `StartQuery` call names. Monitoring `StartQuery` management events and their `$.DeliveryS3Uri` request parameter helps you detect a query that names a bucket outside your organization. You can then remediate with the responsive controls of your choice.
- [AWS CloudTrail API Reference: StartQuery](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_StartQuery.html)
- [StartQuery request parameter: DeliveryS3Uri](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_StartQuery.html#awscloudtrail-StartQuery-request-DeliveryS3Uri)

### Implementation.CLOUDTRAIL.Query.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `cloudtrail:ListEventDataStores`; check `$.EventDataStores[*].EventDataStoreArn`
2. Call `cloudtrail:ListQueries` with `$.EventDataStore`; check `$.Queries[*].QueryId`
3. Call `cloudtrail:DescribeQuery` with `$.QueryId`; check `$.DeliveryS3Uri`

**Implements:** [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1)): This implementation guidance recommends reading `$.DeliveryS3Uri`, the Amazon S3 bucket URI where CloudTrail delivers your query results, recorded on each CloudTrail Lake query. Flagging an Amazon S3 delivery bucket you have not designated as trusted helps you detect query results delivered to buckets outside your trust boundary.

### Implementation.CLOUDTRAIL.Trail.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::Trail`: `$.CloudWatchLogsLogGroupArn`, `$.CloudWatchLogsRoleArn`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)): This implementation guidance recommends validating that `$.CloudWatchLogsLogGroupArn`, the destination log group, and `$.CloudWatchLogsRoleArn`, the role CloudTrail assumes to deliver events, are both non-empty before provisioning. That check helps prevent an AWS CloudTrail trail from being provisioned without configured event logging to CloudWatch Logs, where you can alarm on account activity.

### Implementation.CLOUDTRAIL.Trail.2

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:CreateTrail` — `$.CloudWatchLogsLogGroupArn`, `$.CloudWatchLogsRoleArn`
- `cloudtrail:DeleteTrail`
- `cloudtrail:PutEventSelectors`
- `cloudtrail:StopLogging`
- `cloudtrail:UpdateTrail` — `$.CloudWatchLogsLogGroupArn`, `$.CloudWatchLogsRoleArn`
- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)): This implementation guidance recommends recording `UpdateTrail` calls that set `$.CloudWatchLogsLogGroupArn`, the log group that receives your trail's events, or `$.CloudWatchLogsRoleArn`, the IAM role CloudTrail assumes to deliver them, and `StopLogging` and `PutEventSelectors` calls that suspend recording or change which events your trail logs. Recording these calls alongside `DeleteTrail` and the CloudWatch Logs `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` calls helps you detect changes that disable or weaken event logging or erase its log records. Recording `CreateTrail` as well lets you detect a trail created without this logging.

### Implementation.CLOUDTRAIL.Trail.3

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::Trail`: `$.configuration.cloudWatchLogsLogGroupArn`, `$.configuration.cloudWatchLogsRoleArn`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)): This implementation guidance recommends reading `$.configuration.cloudWatchLogsLogGroupArn`, the destination log group, and `$.configuration.cloudWatchLogsRoleArn`, the IAM role CloudTrail assumes for delivery, from each trail's configuration item. Flagging trails where either ARN is empty helps you detect gaps in event logging to CloudWatch Logs. It does not flag the trail's logging status when turned off, which stops event delivery while the log group and role remain configured.

### Implementation.CLOUDTRAIL.Trail.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::Trail`: `$.CloudWatchLogsRoleArn`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2)): This implementation guidance recommends validating the trust policy of `$.CloudWatchLogsRoleArn`, your trail's CloudWatch Logs role, including source conditions on service principals, before provisioning. This helps prevent the trail from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.Trail.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `cloudtrail:DescribeTrails`; check `$.trailList[*].CloudWatchLogsRoleArn`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2)): This implementation guidance recommends reading `$.trailList[*].CloudWatchLogsRoleArn`, your trail's CloudWatch Logs role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.CLOUDTRAIL.Trail.6

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `cloudtrail.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2)): This implementation guidance recommends a trust policy that restricts assumption of your AWS CloudTrail trail's CloudWatch Logs role, `$.CloudWatchLogsRoleArn`, to the `cloudtrail.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS CloudTrail from assuming the role on behalf of trails outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.CLOUDTRAIL.Trail.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your trail's CloudWatch Logs role, `$.CloudWatchLogsRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.CLOUDTRAIL.Trail.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::Trail`: `$.InsightSelectors[*].InsightType`, `$.InsightSelectors[*].EventCategories[*]`, `$.AggregationConfigurations[*].EventCategory`, `$.AggregationConfigurations[*].Templates[*]`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3)): This implementation guidance recommends validating that `$.InsightSelectors[*].InsightType`, the Insights type, and `$.InsightSelectors[*].EventCategories[*]`, the event categories Insights analyzes, enable CloudTrail Insights, and that `$.AggregationConfigurations[*].EventCategory`, the aggregated event category, and `$.AggregationConfigurations[*].Templates[*]`, the aggregation templates, enable CloudTrail aggregated events for data events before provisioning. That validation helps prevent a CloudTrail trail without CloudTrail Insights and CloudTrail aggregated events from being provisioned.

### Implementation.CLOUDTRAIL.Trail.9

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:DeleteTrail`
- `cloudtrail:PutEventConfiguration` — `$.AggregationConfigurations[*].Templates[*]`, `$.TrailName`
- `cloudtrail:PutInsightSelectors` — `$.InsightSelectors[*].EventCategories[*]`, `$.InsightSelectors[*].InsightType`, `$.TrailName`
- `cloudtrail:StopLogging`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3)): This implementation guidance recommends recording the `PutInsightSelectors`, `PutEventConfiguration`, `StopLogging`, and `DeleteTrail` calls on your trail that rewrite `$.InsightSelectors[*].InsightType` and `$.InsightSelectors[*].EventCategories[*]`, the Insights types and the event categories they analyze, and `$.AggregationConfigurations[*].Templates[*]`, the templates that aggregate the trail's data events, or turn off CloudTrail Insights and CloudTrail aggregated events by stopping logging or deleting the trail. Recording those calls and their calling identity helps you detect a change that stops the detailed telemetry collected outside Amazon CloudWatch Metrics.

### Implementation.CLOUDTRAIL.Trail.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `cloudtrail:ListTrails`; check `$.Trails[*].TrailARN`, `$.Trails[*].Name`, `$.Trails[*].HomeRegion`
2. Call `cloudtrail:GetInsightSelectors` with `$.TrailName`; check `$.InsightSelectors[*].InsightType`, `$.InsightSelectors[*].EventCategories[*]`
3. Call `cloudtrail:GetEventConfiguration` with `$.TrailName`; check `$.AggregationConfigurations[*].EventCategory`, `$.AggregationConfigurations[*].Templates[*]`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3)): This implementation guidance recommends flagging each AWS CloudTrail trail whose `GetInsightSelectors` response values `$.InsightSelectors[*].InsightType`, the enabled Insights types, and `$.InsightSelectors[*].EventCategories[*]`, the event categories those types analyze, record no Insights type for the event categories you require, or whose `GetEventConfiguration` response values `$.AggregationConfigurations[*].EventCategory`, the aggregated event category, and `$.AggregationConfigurations[*].Templates[*]`, the aggregation templates, record no aggregation template for data events. Flagging them helps you detect resources whose recorded configuration does not enable CloudTrail Insights and CloudTrail aggregated events.

### Implementation.CLOUDTRAIL.Trail.11

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::Trail`: `$.KMSKeyId`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)): This implementation guidance recommends validating `$.KMSKeyId`, the AWS KMS key encrypting the log and digest files your trail delivers to Amazon S3, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a CloudTrail trail from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.CLOUDTRAIL.Trail.12

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `s3:GetObject` — `$.Bucket`, `$.Key`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)): This implementation guidance recommends recording Amazon S3 `GetObject` calls against your trail's log files and digest files in the trail's S3 bucket, along with the identity that made each call. Recording those calls helps you detect and investigate authorized-but-unexpected access to the data protected by your customer managed key.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record those reads. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.CLOUDTRAIL.Trail.13

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::Trail`: `$.configuration.kmsKeyId`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)): This implementation guidance recommends reading `$.configuration.kmsKeyId`, the KMS key that encrypts your trail's log files and digest files, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging trails whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.CLOUDTRAIL.Trail.14

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::Trail`: `$.S3BucketName`, `$.SnsTopicName`, `$.KMSKeyId`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5)): This implementation guidance recommends validating `$.S3BucketName`, the log file bucket, `$.SnsTopicName`, the notification topic, and `$.KMSKeyId`, the log file encryption key, before provisioning. That check helps prevent an AWS CloudTrail trail from being provisioned with an Amazon S3 bucket, Amazon SNS topic, or AWS KMS key outside your organization's trust boundary.

**Data perimeter** (for [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5)): Your trail designates a bucket for log files, a topic for delivery notifications, and a key that encrypts those files. Each of these can belong to another AWS account. Validating `$.S3BucketName`, `$.SnsTopicName`, and `$.KMSKeyId` with a CloudFormation Hook helps prevent developers from provisioning a trail with a target outside your organization.
- [AWS::CloudTrail::Trail resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-trail.html)
- [AWS::CloudTrail::Trail SnsTopicName property](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-trail.html#cfn-cloudtrail-trail-snstopicname)
- [AWS::CloudTrail::Trail KMSKeyId property](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-trail.html#cfn-cloudtrail-trail-kmskeyid)
- [AWS::CloudTrail::Trail S3BucketName property](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-cloudtrail-trail.html#cfn-cloudtrail-trail-s3bucketname)

### Implementation.CLOUDTRAIL.Trail.15

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudtrail:CreateTrail` — `$.KmsKeyId`, `$.S3BucketName`, `$.SnsTopicName`
- `cloudtrail:UpdateTrail` — `$.KmsKeyId`, `$.S3BucketName`, `$.SnsTopicName`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5)): This implementation guidance recommends recording `CreateTrail` and `UpdateTrail` calls together with `$.S3BucketName` (the bucket that stores your log and digest files), `$.SnsTopicName` (the topic for log file delivery notifications), and `$.KmsKeyId` (the key that encrypts those files). Recording those calls helps you detect a trail configured with an Amazon S3 bucket, Amazon SNS topic, or AWS KMS key outside your organization, to which it delivers log and digest files, publishes log file delivery notifications, or sends requests for the data keys that encrypt those files.

**Data perimeter** (for [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5)): Use CloudTrail management events to monitor `CreateTrail` and `UpdateTrail` calls in your environment, including their `$.S3BucketName`, `$.SnsTopicName`, and `$.KmsKeyId` request parameters. When a recorded value identifies a bucket, topic, or key outside your organization, remediate with the responsive controls of your choice.
- [AWS CloudTrail API Reference: CreateTrail](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_CreateTrail.html)
- [CreateTrail request parameter: S3BucketName](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_CreateTrail.html#awscloudtrail-CreateTrail-request-S3BucketName)
- [CreateTrail request parameter: SnsTopicName](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_CreateTrail.html#awscloudtrail-CreateTrail-request-SnsTopicName)
- [CreateTrail request parameter: KmsKeyId](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_CreateTrail.html#awscloudtrail-CreateTrail-request-KmsKeyId)
- [AWS CloudTrail API Reference: UpdateTrail](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_UpdateTrail.html)
- [UpdateTrail request parameter: S3BucketName](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_UpdateTrail.html#awscloudtrail-UpdateTrail-request-S3BucketName)
- [UpdateTrail request parameter: SnsTopicName](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_UpdateTrail.html#awscloudtrail-UpdateTrail-request-SnsTopicName)
- [UpdateTrail request parameter: KmsKeyId](https://docs.aws.amazon.com/awscloudtrail/latest/APIReference/API_UpdateTrail.html#awscloudtrail-UpdateTrail-request-KmsKeyId)

### Implementation.CLOUDTRAIL.Trail.16

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::Trail`: `$.configuration.s3BucketName`, `$.configuration.snsTopicARN`, `$.configuration.kmsKeyId`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5)): This implementation guidance recommends reading `$.configuration.s3BucketName`, the bucket that receives your log files, `$.configuration.snsTopicARN`, the topic for log file delivery notifications, and `$.configuration.kmsKeyId`, the key that encrypts your log files, recorded on each AWS CloudTrail trail. Flagging an Amazon S3 bucket, Amazon SNS topic or AWS KMS key you have not designated as trusted helps you detect log file delivery, notification or encryption that uses such a resource.

### Implementation.CLOUDTRAIL.Trail.17

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::CloudTrail::Trail`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an AWS CloudTrail trail that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.CLOUDTRAIL.Trail.18

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::CloudTrail::Trail`: `$.supplementaryConfiguration.Tags[*].key`, `$.supplementaryConfiguration.Tags[*].value`

**Implements:** [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6)): This implementation guidance recommends reading `$.supplementaryConfiguration.Tags[*].key` on each CloudTrail trail and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each CloudTrail trail to an accountable owner and the business function it supports.

### Implementation.CLOUDTRAIL.Trail.19

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `cloudtrail:AddTags` | `arn:aws:cloudtrail:*:*:trail/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `cloudtrail:CreateTrail` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `cloudtrail:RemoveTags` | `arn:aws:cloudtrail:*:*:trail/*` | `aws:TagKeys` |

**Implements:** [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6)

**Scoping** (for [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6)): This implementation guidance recommends restricting `cloudtrail:CreateTrail` and `cloudtrail:AddTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS CloudTrail trail without the owner and purpose tag keys, or removing them through `cloudtrail:RemoveTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### ManagedControl.CLOUDTRAIL.EventDataStore.1

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an AWS CloudTrail Lake event data store to enable encryption at rest with an AWS KMS key

**Aliases:** `CT.CLOUDTRAIL.PR.4`

**ARN:** `arn:aws:controlcatalog:::control/2xjlpcsek8sge0iom3co4l5o`

This control checks whether a CloudTrail Lake event data store is encrypted at rest with a KMS key.

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)

### ManagedControl.CLOUDTRAIL.EventDataStore.2

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if AWS Cloud Trail event data stores have customer managed AWS KMS keys enabled

**Aliases:** `CONFIG.CLOUDTRAIL.DT.11`

**Identifier:** `EVENT_DATA_STORE_CMK_ENCRYPTION_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/93fdtdemetfxj2uy9ujgqo1lv`

Checks if AWS Cloud Trail event data stores have customer managed AWS KMS keys enabled. The rule is NON_COMPLIANT if an event data store has disabled customer managed KMS keys. Optionally, you can specify a list of KMS keys for the rule to check.

**Implements:** [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5)

### ManagedControl.CLOUDTRAIL.Trail.1

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an AWS CloudTrail trail to have an Amazon CloudWatch log group configuration

**Aliases:** `CT.CLOUDTRAIL.PR.3`

**ARN:** `arn:aws:controlcatalog:::control/67gjp46h60ptsvgh5wpn45ln4`

This control checks whether your AWS CloudTrail trail is configured to send logs to Amazon CloudWatch Logs.

**Implements:** [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)

### ManagedControl.CLOUDTRAIL.Trail.2

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if AWS CloudTrail trails are configured to send logs to CloudWatch logs

**Aliases:** `CONFIG.CLOUDTRAIL.DT.8`

**Identifier:** `CLOUD_TRAIL_CLOUD_WATCH_LOGS_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/9vnj728czsv4m6pflfqt21bw2`

Checks if AWS CloudTrail trails are configured to send logs to CloudWatch logs. The trail is NON_COMPLIANT if the CloudWatchLogsLogGroupArn property of the trail is empty.

**Implements:** [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1)

### ManagedControl.CLOUDTRAIL.Trail.3

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an AWS CloudTrail trail to have encryption at rest activated

**Aliases:** `CT.CLOUDTRAIL.PR.1`

**ARN:** `arn:aws:controlcatalog:::control/1paru4wpdnqadarlqxnt1q0xy`

This control checks whether your AWS CloudTrail is configured to use the server-side encryption (SSE) AWS KMS key encryption.

**Implements:** [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)

### ManagedControl.CLOUDTRAIL.Trail.4

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if AWS CloudTrail is configured to use the server side encryption (SSE) AWS Key Management Service (AWS KMS) encryption

**Aliases:** `CONFIG.CLOUDTRAIL.DT.7`

**Identifier:** `CLOUD_TRAIL_ENCRYPTION_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/b5uo2i5cg3b32u00h3fx6fbrt`

Checks if AWS CloudTrail is configured to use the server side encryption (SSE) AWS Key Management Service (AWS KMS) encryption. The rule is COMPLIANT if the KmsKeyId is defined.

**Implements:** [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4)

---

## Appendix

### Resources

#### Channel

*INTEGRATION*

A CloudTrail channel connects an event source outside AWS to CloudTrail Lake. It brings activity events from partner applications or your own in-house, SaaS, on-premises, or containerized applications into one or more event data stores. This helps you keep AWS and non-AWS audit activity together for search, analysis, and compliance review.

- IAM resource ARN: `arn:${Partition}:cloudtrail:${Region}:${Account}:channel/${ChannelId}`
- CloudFormation: `AWS::CloudTrail::Channel`, `AWS::CloudTrail::ResourcePolicy`
- AWS Config: `AWS::CloudTrail::ResourcePolicy`
- 11 operations, 3 threats, 3 mitigations

#### Dashboard

*MONITORING*

A CloudTrail Lake dashboard visualizes activity recorded in your event data stores. Each dashboard holds widgets, and each widget runs a SQL query and displays the results as a table or chart.

- IAM resource ARN: `arn:${Partition}:cloudtrail:${Region}:${Account}:dashboard/${DashboardName}`
- CloudFormation: `AWS::CloudTrail::Dashboard`, `AWS::CloudTrail::ResourcePolicy`
- AWS Config: `AWS::CloudTrail::ResourcePolicy`
- 12 operations, 5 threats, 5 mitigations

#### Event

*MONITORING*

A CloudTrail event records a single activity in an AWS account, such as an API call, a console sign-in, or a service action. Each record captures who made the request, what was requested, when and where it happened, and how the service responded.

- 1 operations, 0 threats, 0 mitigations

#### EventDataStore

*MONITORING*

An event data store is the storage and analysis unit of AWS CloudTrail Lake. It collects activity records that match selection criteria you define and keeps them as an immutable collection you can query with SQL. Each store holds one event category, such as AWS API activity, CloudTrail Insights events, AWS Config configuration items, or external application activity.

- IAM resource ARN: `arn:${Partition}:cloudtrail:${Region}:${Account}:eventdatastore/${EventDataStoreId}`
- CloudFormation: `AWS::CloudTrail::EventDataStore`, `AWS::CloudTrail::ResourcePolicy`
- AWS Config: `AWS::CloudTrail::EventDataStore`, `AWS::CloudTrail::ResourcePolicy`
- 20 operations, 14 threats, 9 mitigations

#### Import

*JOB_OR_WORKFLOW*

An import copies historical CloudTrail events from a trail's Amazon S3 log bucket into a CloudTrail Lake event data store. It helps you query past activity alongside newer events using SQL, without changing the trail or its existing log files.

- 5 operations, 1 threats, 1 mitigations

#### OrganizationDelegatedAdmin

*ACCESS_CONTROL*

A CloudTrail organization delegated administrator is a member account authorized to manage CloudTrail on behalf of an AWS Organizations organization. Only the organization's management account can designate or remove a delegated administrator.

- 2 operations, 0 threats, 0 mitigations

#### PublicKey

*CRYPTOGRAPHIC_MATERIAL*

A CloudTrail public key verifies the signatures that CloudTrail places on the digest files it delivers for trails. Each digest file lists hashes of the log files delivered during an hour and is signed with a Region-specific private key.

- 1 operations, 0 threats, 0 mitigations

#### Query

*JOB_OR_WORKFLOW*

A CloudTrail Lake query runs a read-only SQL statement against one or more event data stores to search and analyze recorded activity. It helps security, audit, and operations teams investigate who did what, when, and from where across accounts and Regions.

- 6 operations, 1 threats, 1 mitigations

#### SampleQuery

*CONFIGURATION*

CloudTrail Lake sample queries are ready-made SQL queries for investigating account activity recorded in event data stores. Each sample explains its purpose and supplies the SQL statement to run. They help you start audit and security investigations without writing queries from scratch.

- 1 operations, 0 threats, 0 mitigations

#### Trail

*MONITORING*

A trail is a CloudTrail configuration that delivers an ongoing record of account activity to an Amazon S3 bucket you choose. It can also forward events to CloudWatch Logs for monitoring and alarming, and to EventBridge for automated responses. Trails extend activity history beyond the 90-day event history view and support long-term audit, forensic, and compliance needs.

- IAM resource ARN: `arn:${Partition}:cloudtrail:${Region}:${Account}:trail/${TrailName}`
- CloudFormation: `AWS::CloudTrail::Trail`
- AWS Config: `AWS::CloudTrail::Trail`
- 20 operations, 9 threats, 6 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AddTags` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Dashboard](#dashboard), [EventDataStore](#eventdatastore), [Trail](#trail) | [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3), [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4), [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8), [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6) |
| `CancelQuery` | DOCUMENTATION | [Query](#query) |  |
| `CreateChannel` | DOCUMENTATION | [Channel](#channel) | [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3) |
| `CreateDashboard` | DOCUMENTATION, DATA_PERIMETER | [Dashboard](#dashboard) | [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3), [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4), [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5), [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7) |
| `CreateEventDataStore` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore) | [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2), [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5), [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8), [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9) |
| `CreateTrail` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1), [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2), [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3), [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4), [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5), [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6) |
| `DeleteChannel` | DOCUMENTATION | [Channel](#channel) |  |
| `DeleteDashboard` | DOCUMENTATION, DATA_PERIMETER | [Dashboard](#dashboard) | [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5) |
| `DeleteEventDataStore` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore) | [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9) |
| `DeleteResourcePolicy` | DOCUMENTATION | [Channel](#channel), [Dashboard](#dashboard), [EventDataStore](#eventdatastore) | [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2), [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6) |
| `DeleteTrail` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1) |
| `DeregisterOrganizationDelegatedAdmin` | DOCUMENTATION | [OrganizationDelegatedAdmin](#organizationdelegatedadmin) |  |
| `DescribeQuery` | DOCUMENTATION | [Query](#query) | [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1) |
| `DescribeTrails` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1), [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2), [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4), [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5) |
| `DisableFederation` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore) |  |
| `EnableFederation` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore) | [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1) |
| `GenerateQuery` | DOCUMENTATION, DATA_PERIMETER | [Query](#query) |  |
| `GetChannel` | DOCUMENTATION | [Channel](#channel) |  |
| `GetDashboard` | DOCUMENTATION, DATA_PERIMETER | [Dashboard](#dashboard) | [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5) |
| `GetEventConfiguration` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore), [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3) |
| `GetEventDataStore` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore) | [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1), [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2), [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5), [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9) |
| `GetEventSelectors` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) |  |
| `GetImport` | DOCUMENTATION | [Import](#import) | [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1) |
| `GetInsightSelectors` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore), [Trail](#trail) | [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2), [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3) |
| `GetQueryResults` | DOCUMENTATION | [Query](#query) | [Mitigation.CLOUDTRAIL.1](#mitigationcloudtrail1), [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2), [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3), [Mitigation.CLOUDTRAIL.EventDataStore.4](#mitigationcloudtraileventdatastore4), [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5), [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6) |
| `GetResourcePolicy` | DOCUMENTATION | [Channel](#channel), [Dashboard](#dashboard), [EventDataStore](#eventdatastore) | [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2), [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2), [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3), [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3), [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6), [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7) |
| `GetTrail` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1), [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2), [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3), [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4), [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5) |
| `GetTrailStatus` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1) |
| `ListChannels` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel) |  |
| `ListDashboards` | DOCUMENTATION, DATA_PERIMETER | [Dashboard](#dashboard) |  |
| `ListEventDataStores` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore) |  |
| `ListImportFailures` | DOCUMENTATION | [Import](#import) |  |
| `ListImports` | DOCUMENTATION, DATA_PERIMETER | [Import](#import) |  |
| `ListInsightsData` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3) |
| `ListInsightsMetricData` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3) |
| `ListPublicKeys` | DOCUMENTATION, DATA_PERIMETER | [PublicKey](#publickey) |  |
| `ListQueries` | DOCUMENTATION, DATA_PERIMETER | [Query](#query) |  |
| `ListTags` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Dashboard](#dashboard), [EventDataStore](#eventdatastore), [Trail](#trail) | [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3), [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4), [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8), [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6) |
| `ListTrails` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) |  |
| `LookupEvents` | DOCUMENTATION, DATA_PERIMETER | [Event](#event) | [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2) |
| `PutEventConfiguration` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore), [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3) |
| `PutEventSelectors` | DOCUMENTATION | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1) |
| `PutInsightSelectors` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore), [Trail](#trail) | [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2), [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1), [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3) |
| `PutResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Dashboard](#dashboard), [EventDataStore](#eventdatastore) | [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2), [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2), [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3), [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3), [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6), [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7) |
| `RegisterOrganizationDelegatedAdmin` | DOCUMENTATION | [OrganizationDelegatedAdmin](#organizationdelegatedadmin) |  |
| `RemoveTags` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Dashboard](#dashboard), [EventDataStore](#eventdatastore), [Trail](#trail) | [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3), [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4), [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8), [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6) |
| `RestoreEventDataStore` | DOCUMENTATION | [EventDataStore](#eventdatastore) |  |
| `SearchSampleQueries` | DOCUMENTATION, DATA_PERIMETER | [SampleQuery](#samplequery) |  |
| `StartDashboardRefresh` | DOCUMENTATION, DATA_PERIMETER | [Dashboard](#dashboard) | [Mitigation.CLOUDTRAIL.Dashboard.1](#mitigationcloudtraildashboard1), [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2), [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7) |
| `StartEventDataStoreIngestion` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore) |  |
| `StartImport` | DOCUMENTATION | [Import](#import) | [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1) |
| `StartLogging` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) |  |
| `StartQuery` | DOCUMENTATION, DATA_PERIMETER | [Query](#query) | [Mitigation.CLOUDTRAIL.1](#mitigationcloudtrail1), [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2), [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3), [Mitigation.CLOUDTRAIL.EventDataStore.4](#mitigationcloudtraileventdatastore4), [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5), [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6), [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1) |
| `StopEventDataStoreIngestion` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore) |  |
| `StopImport` | DOCUMENTATION | [Import](#import) |  |
| `StopLogging` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1) |
| `UpdateChannel` | DOCUMENTATION | [Channel](#channel) |  |
| `UpdateDashboard` | DOCUMENTATION, DATA_PERIMETER | [Dashboard](#dashboard) | [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3), [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5), [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7) |
| `UpdateEventDataStore` | DOCUMENTATION, DATA_PERIMETER | [EventDataStore](#eventdatastore) | [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5), [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9) |
| `UpdateTrail` | DOCUMENTATION, DATA_PERIMETER | [Trail](#trail) | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1), [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2), [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4), [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5) |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (13 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | yes | [Mitigation.CLOUDTRAIL.Trail.1](#mitigationcloudtrailtrail1) |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | — |  |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | — |  |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | yes | [Mitigation.CLOUDTRAIL.Dashboard.3](#mitigationcloudtraildashboard3), [Mitigation.CLOUDTRAIL.EventDataStore.7](#mitigationcloudtraileventdatastore7) |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | yes | [Mitigation.CLOUDTRAIL.Dashboard.5](#mitigationcloudtraildashboard5), [Mitigation.CLOUDTRAIL.EventDataStore.9](#mitigationcloudtraileventdatastore9) |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | — |  |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | yes | [Mitigation.CLOUDTRAIL.EventDataStore.2](#mitigationcloudtraileventdatastore2), [Mitigation.CLOUDTRAIL.Trail.3](#mitigationcloudtrailtrail3) |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | — |  |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | — |  |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.CLOUDTRAIL.2](#mitigationcloudtrail2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.CLOUDTRAIL.Channel.2](#mitigationcloudtrailchannel2), [Mitigation.CLOUDTRAIL.Dashboard.2](#mitigationcloudtraildashboard2), [Mitigation.CLOUDTRAIL.EventDataStore.6](#mitigationcloudtraileventdatastore6) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.CLOUDTRAIL.EventDataStore.5](#mitigationcloudtraileventdatastore5), [Mitigation.CLOUDTRAIL.Trail.4](#mitigationcloudtrailtrail4) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | yes | [Mitigation.CLOUDTRAIL.EventDataStore.3](#mitigationcloudtraileventdatastore3) |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | yes | [Mitigation.CLOUDTRAIL.Query.1](#mitigationcloudtrailquery1), [Mitigation.CLOUDTRAIL.Trail.5](#mitigationcloudtrailtrail5) |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.CLOUDTRAIL.Channel.1](#mitigationcloudtrailchannel1), [Mitigation.CLOUDTRAIL.Dashboard.1](#mitigationcloudtraildashboard1), [Mitigation.CLOUDTRAIL.EventDataStore.4](#mitigationcloudtraileventdatastore4) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.CLOUDTRAIL.1](#mitigationcloudtrail1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.CLOUDTRAIL.Channel.3](#mitigationcloudtrailchannel3), [Mitigation.CLOUDTRAIL.Dashboard.4](#mitigationcloudtraildashboard4), [Mitigation.CLOUDTRAIL.EventDataStore.8](#mitigationcloudtraileventdatastore8), [Mitigation.CLOUDTRAIL.Trail.6](#mitigationcloudtrailtrail6) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.CLOUDTRAIL.EventDataStore.1](#mitigationcloudtraileventdatastore1), [Mitigation.CLOUDTRAIL.Import.1](#mitigationcloudtrailimport1), [Mitigation.CLOUDTRAIL.Trail.2](#mitigationcloudtrailtrail2) |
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
| [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery) | [Threat.CLOUDTRAIL.EventDataStore.10](#threatcloudtraileventdatastore10), [Threat.CLOUDTRAIL.EventDataStore.13](#threatcloudtraileventdatastore13) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.CLOUDTRAIL.1](#threatcloudtrail1), [Threat.CLOUDTRAIL.2](#threatcloudtrail2), [Threat.CLOUDTRAIL.Dashboard.4](#threatcloudtraildashboard4), [Threat.CLOUDTRAIL.EventDataStore.5](#threatcloudtraileventdatastore5), [Threat.CLOUDTRAIL.EventDataStore.7](#threatcloudtraileventdatastore7), [Threat.CLOUDTRAIL.EventDataStore.9](#threatcloudtraileventdatastore9), [Threat.CLOUDTRAIL.EventDataStore.10](#threatcloudtraileventdatastore10), [Threat.CLOUDTRAIL.EventDataStore.11](#threatcloudtraileventdatastore11), [Threat.CLOUDTRAIL.EventDataStore.13](#threatcloudtraileventdatastore13), [Threat.CLOUDTRAIL.Import.1](#threatcloudtrailimport1), [Threat.CLOUDTRAIL.Query.1](#threatcloudtrailquery1), [Threat.CLOUDTRAIL.Trail.1](#threatcloudtrailtrail1), [Threat.CLOUDTRAIL.Trail.6](#threatcloudtrailtrail6) |
| [Data Destruction](../threat-impacts.md#data-destruction) | [Threat.CLOUDTRAIL.EventDataStore.1](#threatcloudtraileventdatastore1) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.CLOUDTRAIL.EventDataStore.3](#threatcloudtraileventdatastore3), [Threat.CLOUDTRAIL.Trail.3](#threatcloudtrailtrail3) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.CLOUDTRAIL.1](#threatcloudtrail1), [Threat.CLOUDTRAIL.2](#threatcloudtrail2), [Threat.CLOUDTRAIL.Channel.2](#threatcloudtrailchannel2), [Threat.CLOUDTRAIL.Dashboard.3](#threatcloudtraildashboard3), [Threat.CLOUDTRAIL.EventDataStore.7](#threatcloudtraileventdatastore7), [Threat.CLOUDTRAIL.EventDataStore.8](#threatcloudtraileventdatastore8), [Threat.CLOUDTRAIL.EventDataStore.9](#threatcloudtraileventdatastore9), [Threat.CLOUDTRAIL.EventDataStore.10](#threatcloudtraileventdatastore10), [Threat.CLOUDTRAIL.EventDataStore.11](#threatcloudtraileventdatastore11), [Threat.CLOUDTRAIL.EventDataStore.13](#threatcloudtraileventdatastore13), [Threat.CLOUDTRAIL.Import.1](#threatcloudtrailimport1), [Threat.CLOUDTRAIL.Query.1](#threatcloudtrailquery1), [Threat.CLOUDTRAIL.Trail.1](#threatcloudtrailtrail1), [Threat.CLOUDTRAIL.Trail.6](#threatcloudtrailtrail6) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.CLOUDTRAIL.Channel.1](#threatcloudtrailchannel1), [Threat.CLOUDTRAIL.Channel.3](#threatcloudtrailchannel3), [Threat.CLOUDTRAIL.Dashboard.2](#threatcloudtraildashboard2), [Threat.CLOUDTRAIL.EventDataStore.1](#threatcloudtraileventdatastore1), [Threat.CLOUDTRAIL.EventDataStore.2](#threatcloudtraileventdatastore2), [Threat.CLOUDTRAIL.EventDataStore.3](#threatcloudtraileventdatastore3), [Threat.CLOUDTRAIL.EventDataStore.4](#threatcloudtraileventdatastore4), [Threat.CLOUDTRAIL.EventDataStore.5](#threatcloudtraileventdatastore5), [Threat.CLOUDTRAIL.EventDataStore.6](#threatcloudtraileventdatastore6), [Threat.CLOUDTRAIL.EventDataStore.8](#threatcloudtraileventdatastore8), [Threat.CLOUDTRAIL.EventDataStore.12](#threatcloudtraileventdatastore12), [Threat.CLOUDTRAIL.Trail.2](#threatcloudtrailtrail2), [Threat.CLOUDTRAIL.Trail.3](#threatcloudtrailtrail3), [Threat.CLOUDTRAIL.Trail.4](#threatcloudtrailtrail4), [Threat.CLOUDTRAIL.Trail.5](#threatcloudtrailtrail5), [Threat.CLOUDTRAIL.Trail.8](#threatcloudtrailtrail8), [Threat.CLOUDTRAIL.Trail.9](#threatcloudtrailtrail9) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.CLOUDTRAIL.EventDataStore.3](#threatcloudtraileventdatastore3), [Threat.CLOUDTRAIL.Trail.3](#threatcloudtrailtrail3) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.CLOUDTRAIL.Channel.3](#threatcloudtrailchannel3), [Threat.CLOUDTRAIL.Dashboard.4](#threatcloudtraildashboard4), [Threat.CLOUDTRAIL.EventDataStore.8](#threatcloudtraileventdatastore8), [Threat.CLOUDTRAIL.EventDataStore.10](#threatcloudtraileventdatastore10), [Threat.CLOUDTRAIL.EventDataStore.11](#threatcloudtraileventdatastore11), [Threat.CLOUDTRAIL.Import.1](#threatcloudtrailimport1), [Threat.CLOUDTRAIL.Trail.7](#threatcloudtrailtrail7) |
| [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Threat.CLOUDTRAIL.Dashboard.5](#threatcloudtraildashboard5), [Threat.CLOUDTRAIL.EventDataStore.14](#threatcloudtraileventdatastore14) |
| [Service Stop](../threat-impacts.md#service-stop) | [Threat.CLOUDTRAIL.Dashboard.1](#threatcloudtraildashboard1) |
