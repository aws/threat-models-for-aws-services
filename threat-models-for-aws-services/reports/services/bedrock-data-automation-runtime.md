# Runtime for Amazon Bedrock Data Automation (bedrock-data-automation-runtime) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Bedrock Data Automation Runtime processes unstructured content, such as documents, images, audio, and video, using generative AI. It converts this content into structured output that applications and business workflows can consume. It helps teams build document processing, media analysis, and retrieval-augmented generation solutions without orchestrating multiple models.

5 threats and 4 mitigations across 1 resource type and 6 API operations. 4 of 38 mitigation goals are covered, implemented by 5 implementations.

Source service model: [bedrock-data-automation-runtime](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/bedrock-data-automation-runtime/service/2024-06-13/bedrock-data-automation-runtime-2024-06-13.json)

---

## Threat Summary

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#threatbedrock-data-automation-runtimedataautomationinvocation1) | IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation data automation invocation's extracted insights, can encrypt the extracted insights with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#mitigationbedrock-data-automation-runtimedataautomationinvocation1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#threatbedrock-data-automation-runtime1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock Data Automation service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#mitigationbedrock-data-automation-runtime2) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.3](#threatbedrock-data-automation-runtimedataautomationinvocation3) | IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation data automation invocation's extracted insights, can encrypt the extracted insights with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#mitigationbedrock-data-automation-runtimedataautomationinvocation1) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#threatbedrock-data-automation-runtimedataautomationinvocation2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation invocation, can configure the data automation invocation without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#mitigationbedrock-data-automation-runtimedataautomationinvocation2) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#threatbedrock-data-automation-runtime2) | IAM principal, with IAM permissions on untrusted Amazon Bedrock Data Automation resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#mitigationbedrock-data-automation-runtime1) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock Data Automation service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#mitigationbedrock-data-automation-runtime2)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Bedrock Data Automation is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for runtime API calls. An IAM principal from outside your organization can use that network path to make Amazon Bedrock Data Automation API calls with its own credentials. That access enables transfer of data from your VPC to Amazon S3 buckets in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation-runtime:InvokeDataAutomation` | `$.blueprints[*].blueprintArn`, `$.dataAutomationConfiguration.dataAutomationProjectArn`, `$.inputConfiguration.bytes`, `$.inputConfiguration.s3Uri`, `$.outputConfiguration.s3Uri` |
| `bedrock-data-automation-runtime:InvokeDataAutomationAsync` | `$.dataAutomationConfiguration.dataAutomationProjectArn`, `$.inputConfiguration.s3Uri`, `$.outputConfiguration.s3Uri` |

### Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.2

IAM principal, with IAM permissions on untrusted Amazon Bedrock Data Automation resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#mitigationbedrock-data-automation-runtime1)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Bedrock Data Automation API calls from your VPCs can target data automation projects and blueprints in another account. Using credentials that hold permissions on such resources, an IAM principal on your network can send documents or images to them for extraction.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation-runtime:InvokeDataAutomation` | `$.blueprints[*].blueprintArn`, `$.dataAutomationConfiguration.dataAutomationProjectArn`, `$.dataAutomationProfileArn`, `$.inputConfiguration.bytes` |
| `bedrock-data-automation-runtime:InvokeDataAutomationAsync` | `$.blueprints[*].blueprintArn`, `$.dataAutomationConfiguration.dataAutomationProjectArn`, `$.dataAutomationProfileArn` |

### Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1

IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation data automation invocation's extracted insights, can encrypt the extracted insights with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#mitigationbedrock-data-automation-runtimedataautomationinvocation1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create a data automation invocation chooses the KMS key that encrypts its extracted insights by setting `$.encryptionConfiguration.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those extracted insights unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation-runtime:InvokeDataAutomation` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation-runtime:InvokeDataAutomationAsync` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation invocation, can configure the data automation invocation without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#mitigationbedrock-data-automation-runtimedataautomationinvocation2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock Data Automation data automation invocation can omit the required tags, or remove them later through `UntagResource`. A data automation invocation left without those tags still processes your data and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation-runtime:InvokeDataAutomationAsync` | `$.tags[*].key` |
| `bedrock-data-automation-runtime:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.3

IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation data automation invocation's extracted insights, can encrypt the extracted insights with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#mitigationbedrock-data-automation-runtimedataautomationinvocation1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your data automation invocation's extracted insights chooses whether the AWS owned key protects them at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation-runtime:InvokeDataAutomation` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation-runtime:InvokeDataAutomationAsync` | `$.encryptionConfiguration.kmsKeyId` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1

Amazon Bedrock Data Automation service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#threatbedrock-data-automation-runtime2)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#implementationbedrock-data-automation-runtime1), [Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#implementationbedrock-data-automation-runtime2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon Bedrock Data Automation API calls from your VPCs can target data automation projects and blueprints in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2

Amazon Bedrock Data Automation service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#threatbedrock-data-automation-runtime1)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#implementationbedrock-data-automation-runtime2), [Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.3](#implementationbedrock-data-automation-runtime3)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon Bedrock Data Automation API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1

An Amazon Bedrock Data Automation data automation invocation's extracted insights should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#threatbedrock-data-automation-runtimedataautomationinvocation1), [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.3](#threatbedrock-data-automation-runtimedataautomationinvocation3)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#implementationbedrock-data-automation-runtimedataautomationinvocation1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): A data automation invocation's extracted insights can be encrypted with a customer managed key that you specify in the `$.encryptionConfiguration.kmsKeyId` request parameter. Unlike the default AWS owned key, a customer managed key gives you control over its lifecycle and lets you audit its use. By disabling the key or revoking access to it, you can make the stored extracted insights unavailable.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation-runtime:InvokeDataAutomation` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation-runtime:InvokeDataAutomationAsync` | `$.encryptionConfiguration.kmsKeyId` |

### Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2

An Amazon Bedrock Data Automation data automation invocation should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#threatbedrock-data-automation-runtimedataautomationinvocation2)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#implementationbedrock-data-automation-runtimedataautomationinvocation2)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag a data automation invocation at creation through the `$.tags[*].key` tag keys of a list of key/value pairs on `InvokeDataAutomationAsync`, or later by calling `TagResource`. Owner and purpose tags help track ownership and the business function each data automation invocation supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation-runtime:InvokeDataAutomationAsync` | `$.tags[*].key` |
| `bedrock-data-automation-runtime:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation-runtime:ListTagsForResource` | `$.resourceARN` |

---

## Implementations

### Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#mitigationbedrock-data-automation-runtime1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#mitigationbedrock-data-automation-runtime1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Bedrock Data Automation API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon Bedrock Data Automation resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-data-automation-runtime:InvokeDataAutomation`
- `bedrock-data-automation-runtime:InvokeDataAutomationAsync`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#mitigationbedrock-data-automation-runtime1), [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#mitigationbedrock-data-automation-runtime2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#mitigationbedrock-data-automation-runtime2)): This implementation guidance recommends recording Amazon Bedrock Data Automation API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#mitigationbedrock-data-automation-runtime1)): This implementation guidance recommends recording Amazon Bedrock Data Automation API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#mitigationbedrock-data-automation-runtime2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#mitigationbedrock-data-automation-runtime2)): This implementation guidance recommends governing Amazon Bedrock Data Automation API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Bedrock Data Automation API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-data-automation-runtime:InvokeDataAutomation` — `$.encryptionConfiguration.kmsKeyId`
- `bedrock-data-automation-runtime:InvokeDataAutomationAsync` — `$.encryptionConfiguration.kmsKeyId`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#mitigationbedrock-data-automation-runtimedataautomationinvocation1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#mitigationbedrock-data-automation-runtimedataautomationinvocation1)): This implementation guidance recommends recording `InvokeDataAutomationAsync` and `InvokeDataAutomation` calls together with `$.encryptionConfiguration.kmsKeyId`, the KMS key that encrypts the data automation invocation's extracted insights. Recording those calls helps you detect a data automation invocation started without a key in the request. Resolving the key that a request names shows whether it is a customer managed key in your account and whether its key material is imported or held in an external key store.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record the calls it names. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:InvokeDataAutomationAsync` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:data-automation-invocation/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:data-automation-invocation/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#mitigationbedrock-data-automation-runtimedataautomationinvocation2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#mitigationbedrock-data-automation-runtimedataautomationinvocation2)): This implementation guidance recommends restricting `bedrock:InvokeDataAutomationAsync` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a data automation invocation without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`. These conditions also apply when a knowledge base parses documents with Amazon Bedrock Data Automation, a use whose permissions include no tagging action.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

---

## Appendix

### Resources

#### DataAutomationInvocation

*JOB_OR_WORKFLOW*

A data automation invocation is an asynchronous processing job in Amazon Bedrock Data Automation. It reads a document, image, audio, or video file from Amazon S3 and uses generative AI to extract insights. It then writes structured results to an S3 location that you choose.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:data-automation-invocation/${JobId}`
- 6 operations, 3 threats, 2 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `GetDataAutomationStatus` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationInvocation](#dataautomationinvocation) |  |
| `InvokeDataAutomation` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationInvocation](#dataautomationinvocation) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#mitigationbedrock-data-automation-runtime1), [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#mitigationbedrock-data-automation-runtime2), [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#mitigationbedrock-data-automation-runtimedataautomationinvocation1) |
| `InvokeDataAutomationAsync` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationInvocation](#dataautomationinvocation) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#mitigationbedrock-data-automation-runtime1), [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#mitigationbedrock-data-automation-runtime2), [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#mitigationbedrock-data-automation-runtimedataautomationinvocation1), [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#mitigationbedrock-data-automation-runtimedataautomationinvocation2) |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationInvocation](#dataautomationinvocation) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#mitigationbedrock-data-automation-runtimedataautomationinvocation2) |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationInvocation](#dataautomationinvocation) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#mitigationbedrock-data-automation-runtimedataautomationinvocation2) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationInvocation](#dataautomationinvocation) | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#mitigationbedrock-data-automation-runtimedataautomationinvocation2) |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (4 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | — |  |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | — |  |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | — |  |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | — |  |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | — |  |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | — |  |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | — |  |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | — |  |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#mitigationbedrock-data-automation-runtime2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | — |  |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#mitigationbedrock-data-automation-runtimedataautomationinvocation1) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | — |  |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#mitigationbedrock-data-automation-runtime1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#mitigationbedrock-data-automation-runtimedataautomationinvocation2) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | — |  |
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
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#threatbedrock-data-automation-runtime1), [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#threatbedrock-data-automation-runtime2), [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.3](#threatbedrock-data-automation-runtimedataautomationinvocation3) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.1](#threatbedrock-data-automation-runtimedataautomationinvocation1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.1](#threatbedrock-data-automation-runtime1), [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.2](#threatbedrock-data-automation-runtime2) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.2](#threatbedrock-data-automation-runtimedataautomationinvocation2), [Threat.BEDROCK-DATA-AUTOMATION-RUNTIME.DataAutomationInvocation.3](#threatbedrock-data-automation-runtimedataautomationinvocation3) |
