# Amazon Bedrock Runtime (bedrock-runtime) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Bedrock Runtime is the inference interface for Amazon Bedrock. It lets applications send prompts to managed foundation models and receive generated text, images, video, audio, or embeddings in response.

5 threats and 5 mitigations across 2 resource types and 11 API operations. 5 of 38 mitigation goals are covered, implemented by 10 implementations.

Source service model: [bedrock-runtime](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/bedrock-runtime/service/2023-09-30/bedrock-runtime-2023-09-30.json)

---

## Threat Summary

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-RUNTIME.Model.1](#threatbedrock-runtimemodel1) | IAM principal, with IAM permissions to create an Amazon Bedrock model's asynchronous invocation output, can encrypt the asynchronous invocation output, such as generated videos and embeddings, with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-RUNTIME.1](#threatbedrock-runtime1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-RUNTIME.Model.2](#threatbedrock-runtimemodel2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock model's asynchronous invocation, can configure the asynchronous invocation without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-RUNTIME.Model.2](#mitigationbedrock-runtimemodel2) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-RUNTIME.2](#threatbedrock-runtime2) | IAM principal, with IAM permissions on untrusted Amazon Bedrock resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-RUNTIME.Guardrail.1](#threatbedrock-runtimeguardrail1) | My IAM principal, with IAM permissions on an untrusted Amazon Bedrock guardrail, can interact with the untrusted guardrail, including sending data to it or receiving data from it. | [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-RUNTIME.Guardrail.1](#mitigationbedrock-runtimeguardrail1) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.BEDROCK-RUNTIME.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Bedrock is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for the Amazon Bedrock Runtime API. An IAM principal from outside your organization can use that network path to make Amazon Bedrock API calls with its own credentials. That access enables transfer of data from your VPC to Amazon Bedrock models in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:Converse` | `$.messages[*].content[*].document.source.bytes`, `$.messages[*].content[*].text`, `$.modelId` |
| `bedrock-runtime:InvokeModel` | `$.body`, `$.modelId` |
| `bedrock-runtime:StartAsyncInvoke` | `$.modelId`, `$.modelInput`, `$.outputDataConfig.s3OutputDataConfig.s3Uri` |

### Threat.BEDROCK-RUNTIME.2

IAM principal, with IAM permissions on untrusted Amazon Bedrock resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Bedrock API calls from your VPCs can target resources in another account. An IAM principal on your network with credentials that hold permissions on such a resource can send it prompts and documents through operations such as `InvokeModel` and `ApplyGuardrail`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:ApplyGuardrail` | `$.content[*].text.text`, `$.guardrailIdentifier` |
| `bedrock-runtime:Converse` | `$.messages[*].content[*].text`, `$.modelId` |
| `bedrock-runtime:InvokeModel` | `$.body`, `$.modelId` |
| `bedrock-runtime:StartAsyncInvoke` | `$.modelId`, `$.modelInput`, `$.outputDataConfig.s3OutputDataConfig.bucketOwner`, `$.outputDataConfig.s3OutputDataConfig.s3Uri` |

### Threat.BEDROCK-RUNTIME.Guardrail.1

My IAM principal, with IAM permissions on an untrusted Amazon Bedrock guardrail, can interact with the untrusted guardrail, including sending data to it or receiving data from it.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-RUNTIME.Guardrail.1](#mitigationbedrock-runtimeguardrail1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon Bedrock guardrail in another account can grant your principals access through its resource-based policy, but only within your organization. Your principals can then call `ApplyGuardrail` with `$.guardrailIdentifier` naming that guardrail to send it text in `$.content[*].text.text` or images in `$.content[*].image.source.bytes` for evaluation. This exposure applies where you trust only some of your organization's accounts or organizational units.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:ApplyGuardrail` | `$.content[*].image.source.bytes`, `$.content[*].text.text`, `$.guardrailIdentifier` |

### Threat.BEDROCK-RUNTIME.Model.1

IAM principal, with IAM permissions to create an Amazon Bedrock model's asynchronous invocation output, can encrypt the asynchronous invocation output, such as generated videos and embeddings, with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create an Amazon Bedrock model's asynchronous invocation output chooses the KMS key that encrypts the output by setting `$.outputDataConfig.s3OutputDataConfig.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that output unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:StartAsyncInvoke` | `$.outputDataConfig.s3OutputDataConfig.kmsKeyId` |

### Threat.BEDROCK-RUNTIME.Model.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock model's asynchronous invocation, can configure the asynchronous invocation without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-RUNTIME.Model.2](#mitigationbedrock-runtimemodel2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock model's asynchronous invocation can omit the required tags, at creation through `StartAsyncInvoke` or later through `UntagResource`. An asynchronous invocation left without those tags still generates model output and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:UntagResource` | `$.tagKeys[*]` |
| `bedrock-runtime:StartAsyncInvoke` | `$.tags[*].key` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.BEDROCK-RUNTIME.1

Amazon Bedrock service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.BEDROCK-RUNTIME.2](#threatbedrock-runtime2)

**Implemented by:** [Implementation.BEDROCK-RUNTIME.1](#implementationbedrock-runtime1), [Implementation.BEDROCK-RUNTIME.2](#implementationbedrock-runtime2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon Bedrock API calls from your VPCs can target resources in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.BEDROCK-RUNTIME.2

Amazon Bedrock service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.BEDROCK-RUNTIME.1](#threatbedrock-runtime1)

**Implemented by:** [Implementation.BEDROCK-RUNTIME.3](#implementationbedrock-runtime3), [Implementation.BEDROCK-RUNTIME.4](#implementationbedrock-runtime4)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon Bedrock API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.BEDROCK-RUNTIME.Guardrail.1

IAM principals should be restricted to accessing only trusted Amazon Bedrock guardrail resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.BEDROCK-RUNTIME.Guardrail.1](#threatbedrock-runtimeguardrail1)

**Implemented by:** [Implementation.BEDROCK-RUNTIME.Guardrail.1](#implementationbedrock-runtimeguardrail1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on a guardrail or guardrail profile in another account can grant your principals `bedrock:ApplyGuardrail`. Each `ApplyGuardrail` call evaluates your content against the guardrail it names. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.BEDROCK-RUNTIME.Model.1

An Amazon Bedrock model's asynchronous invocation output should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-RUNTIME.Model.1](#threatbedrock-runtimemodel1)

**Implemented by:** [Implementation.BEDROCK-RUNTIME.Model.1](#implementationbedrock-runtimemodel1), [Implementation.BEDROCK-RUNTIME.Model.2](#implementationbedrock-runtimemodel2), [Implementation.BEDROCK-RUNTIME.Model.3](#implementationbedrock-runtimemodel3)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.outputDataConfig.s3OutputDataConfig.kmsKeyId` request parameter on `StartAsyncInvoke` names the AWS KMS key that encrypts an Amazon Bedrock model's asynchronous invocation output. Encrypting this output with a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:StartAsyncInvoke` | `$.outputDataConfig.s3OutputDataConfig.kmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:GetAsyncInvoke` | `$.invocationArn` |
| `bedrock-runtime:ListAsyncInvokes` | *(any parameter)* |

### Mitigation.BEDROCK-RUNTIME.Model.2

An Amazon Bedrock model's asynchronous invocation should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-RUNTIME.Model.2](#threatbedrock-runtimemodel2)

**Implemented by:** [Implementation.BEDROCK-RUNTIME.Model.4](#implementationbedrock-runtimemodel4), [Implementation.BEDROCK-RUNTIME.Model.5](#implementationbedrock-runtimemodel5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): When you call `StartAsyncInvoke`, you tag the model's asynchronous invocation through `$.tags[*].key`, the tag keys of a list of key-value pairs. Owner and purpose tags help track ownership and the business function each model's asynchronous invocation supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:StartAsyncInvoke` | `$.tags[*].key` |

---

## Implementations

### Implementation.BEDROCK-RUNTIME.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Bedrock API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon Bedrock resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-RUNTIME.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-runtime:ApplyGuardrail`
- `bedrock-runtime:Converse`
- `bedrock-runtime:InvokeModel`
- `bedrock-runtime:StartAsyncInvoke`

**Implements:** [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1)): This implementation guidance recommends recording Amazon Bedrock API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.BEDROCK-RUNTIME.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2)): This implementation guidance recommends governing Amazon Bedrock API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Bedrock API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-RUNTIME.4

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-runtime:Converse`
- `bedrock-runtime:InvokeModel`
- `bedrock-runtime:StartAsyncInvoke`

**Implements:** [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2)): This implementation guidance recommends recording Amazon Bedrock API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.BEDROCK-RUNTIME.Guardrail.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-RUNTIME.Guardrail.1](#mitigationbedrock-runtimeguardrail1)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.Guardrail.1](#mitigationbedrock-runtimeguardrail1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Bedrock API calls. As a result, your identities are restricted from applying guardrails outside your organization, while `InvokeGuardrailChecks` calls name no guardrail for the condition to test. Amazon Bedrock does not currently support sharing guardrails outside your organization, so this restriction is a defense-in-depth measure. It does not restrict guardrails in other accounts of your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.BEDROCK-RUNTIME.Model.1

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-runtime:StartAsyncInvoke` — `$.outputDataConfig.s3OutputDataConfig.kmsKeyId`

**Implements:** [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1)): This implementation guidance recommends recording `StartAsyncInvoke` calls together with `$.outputDataConfig.s3OutputDataConfig.kmsKeyId`, the AWS KMS key that encrypts an Amazon Bedrock model's asynchronous invocation output. Recording those calls helps you detect an asynchronous invocation started without a key in the request. Resolving the key that a request names shows whether it is a customer managed key in your account and whether its key material is imported or held in an external key store.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record the calls it names. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.BEDROCK-RUNTIME.Model.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-runtime:ListAsyncInvokes` with `$.nextToken`; check `$.asyncInvokeSummaries[*].outputDataConfig.s3OutputDataConfig.kmsKeyId`, `$.nextToken`
2. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1)): This implementation guidance recommends reading `$.asyncInvokeSummaries[*].outputDataConfig.s3OutputDataConfig.kmsKeyId`, the key that encrypts the output an asynchronous invocation writes to Amazon S3, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging asynchronous invocations whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-RUNTIME.Model.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:PutObject` | `*` | `aws:CalledViaLast`, `s3:x-amz-server-side-encryption-aws-kms-key-id` |

**Implements:** [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1)): This implementation guidance recommends applying the `s3:x-amz-server-side-encryption-aws-kms-key-id` condition key in a service control policy (SCP) to govern `s3:PutObject`. This condition helps prevent creating an Amazon Bedrock model's asynchronous invocation output without an approved customer managed key at `$.outputDataConfig.s3OutputDataConfig.kmsKeyId`, the key that encrypts the output written to your Amazon S3 location.

**Reference:** `s3:PutObject` also authorizes `UploadPart` requests in a multipart upload, and those requests accept no KMS key header. The earlier `CreateMultipartUpload` request sets the key for every part, and the policy governs that request. Amazon S3 evaluates `s3:x-amz-server-side-encryption-aws-kms-key-id` against the KMS key that it uses to encrypt the object, including a key from the bucket's default encryption. Amazon S3 natively accepts only symmetric encryption KMS keys in the bucket's Region, including the AWS managed key `aws/s3`. The condition further restricts the writes Amazon Bedrock makes with your credentials to the customer managed keys you approve.

### Implementation.BEDROCK-RUNTIME.Model.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-runtime:ListAsyncInvokes` with `$.nextToken`; check `$.asyncInvokeSummaries[*].invocationArn`, `$.nextToken`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK-RUNTIME.Model.2](#mitigationbedrock-runtimemodel2)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.Model.2](#mitigationbedrock-runtimemodel2)): This implementation guidance recommends reading `$.tags[*].key` on each asynchronous invocation listed through `$.asyncInvokeSummaries[*].invocationArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each asynchronous invocation to an accountable owner and the business function it supports.

### Implementation.BEDROCK-RUNTIME.Model.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:InvokeModel` | `arn:aws:bedrock:*:*:async-invoke/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:async-invoke/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:async-invoke/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-RUNTIME.Model.2](#mitigationbedrock-runtimemodel2)

**Scoping** (for [Mitigation.BEDROCK-RUNTIME.Model.2](#mitigationbedrock-runtimemodel2)): This implementation guidance recommends restricting `bedrock:InvokeModel` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock model's asynchronous invocation without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

---

## Appendix

### Resources

#### Guardrail

*AI_RESOURCE*

A guardrail is a reusable set of safeguards that evaluates generative AI prompts and model responses against your responsible AI policies. It can detect harmful content, prompt attacks, denied topics, custom words, and sensitive information such as personally identifiable information.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:guardrail/${GuardrailId}`
- 2 operations, 1 threats, 1 mitigations

#### Model

*AI_RESOURCE*

An Amazon Bedrock model is a generative AI model that applications call to produce text, images, video, audio, or embeddings. Applications send prompts and receive complete responses, streamed output, or spoken replies in a two-way voice conversation. Long-running tasks, such as video generation, run in the background and write results to an Amazon S3 bucket you choose.

- IAM resource ARNs: `arn:${Partition}:bedrock:${Region}::foundation-model/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:async-invoke/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:inference-profile/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:application-inference-profile/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:provisioned-model/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:custom-model-deployment/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:imported-model/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:marketplace/model-endpoint/all-access`
- CloudFormation: `AWS::Bedrock::AsyncInvoke`
- 9 operations, 2 threats, 2 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `ApplyGuardrail` | DOCUMENTATION, DATA_PERIMETER | [Guardrail](#guardrail) | [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1), [Mitigation.BEDROCK-RUNTIME.Guardrail.1](#mitigationbedrock-runtimeguardrail1) |
| `Converse` | DOCUMENTATION, DATA_PERIMETER | [Model](#model) | [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1), [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2) |
| `ConverseStream` | DOCUMENTATION, DATA_PERIMETER | [Model](#model) |  |
| `CountTokens` | DOCUMENTATION, DATA_PERIMETER | [Model](#model) |  |
| `GetAsyncInvoke` | DOCUMENTATION, DATA_PERIMETER | [Model](#model) | [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1) |
| `InvokeGuardrailChecks` | DOCUMENTATION | [Guardrail](#guardrail) |  |
| `InvokeModel` | DOCUMENTATION, DATA_PERIMETER | [Model](#model) | [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1), [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2) |
| `InvokeModelWithBidirectionalStream` | DOCUMENTATION | [Model](#model) |  |
| `InvokeModelWithResponseStream` | DOCUMENTATION, DATA_PERIMETER | [Model](#model) |  |
| `ListAsyncInvokes` | DOCUMENTATION, DATA_PERIMETER | [Model](#model) | [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1) |
| `StartAsyncInvoke` | DOCUMENTATION, DATA_PERIMETER | [Model](#model) | [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1), [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2), [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1), [Mitigation.BEDROCK-RUNTIME.Model.2](#mitigationbedrock-runtimemodel2) |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (5 of 38)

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
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.BEDROCK-RUNTIME.2](#mitigationbedrock-runtime2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | — |  |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.BEDROCK-RUNTIME.Model.1](#mitigationbedrock-runtimemodel1) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.BEDROCK-RUNTIME.Guardrail.1](#mitigationbedrock-runtimeguardrail1) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.BEDROCK-RUNTIME.1](#mitigationbedrock-runtime1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.BEDROCK-RUNTIME.Model.2](#mitigationbedrock-runtimemodel2) |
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
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.BEDROCK-RUNTIME.1](#threatbedrock-runtime1), [Threat.BEDROCK-RUNTIME.2](#threatbedrock-runtime2) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.BEDROCK-RUNTIME.Model.1](#threatbedrock-runtimemodel1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.BEDROCK-RUNTIME.1](#threatbedrock-runtime1), [Threat.BEDROCK-RUNTIME.2](#threatbedrock-runtime2), [Threat.BEDROCK-RUNTIME.Guardrail.1](#threatbedrock-runtimeguardrail1) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.BEDROCK-RUNTIME.Model.2](#threatbedrock-runtimemodel2) |
