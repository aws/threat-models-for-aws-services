# Agents for Amazon Bedrock Runtime (bedrock-agent-runtime) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Agents for Amazon Bedrock Runtime is the service that generative AI applications call while they run. It runs configured AI agents, executes prompt flows, and queries knowledge bases to ground model responses in organizational data.

12 threats and 6 mitigations across 7 resource types and 35 API operations. 5 of 38 mitigation goals are covered, implemented by 11 implementations.

Source service model: [bedrock-agent-runtime](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/bedrock-agent-runtime/service/2023-07-26/bedrock-agent-runtime-2023-07-26.json)

---

## Threat Summary

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#threatbedrock-agent-runtimeknowledgebase1) | IAM principal, with IAM permissions to create or modify data in an Amazon Bedrock knowledge base's session context, can encrypt the session context with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2) |
| [Threat.BEDROCK-AGENT-RUNTIME.Session.1](#threatbedrock-agent-runtimesession1) | IAM principal, with IAM permissions to create an Amazon Bedrock session, can encrypt the session metadata and the conversation history stored in its invocation steps with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT-RUNTIME.1](#threatbedrock-agent-runtime1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#threatbedrock-agent-runtimeknowledgebase2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock knowledge base's session context, can encrypt the session context with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2) |
| [Threat.BEDROCK-AGENT-RUNTIME.Session.3](#threatbedrock-agent-runtimesession3) | IAM principal, with IAM permissions to create an Amazon Bedrock session, can encrypt its session data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT-RUNTIME.Session.2](#threatbedrock-agent-runtimesession2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock session, can configure the session without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT-RUNTIME.2](#threatbedrock-agent-runtime2) | IAM principal, with IAM permissions on untrusted Amazon Bedrock resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.3](#threatbedrock-agent-runtimeknowledgebase3) | My IAM principal, with IAM permissions on an untrusted Amazon Bedrock knowledge base, can interact with the untrusted knowledge base, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#mitigationbedrock-agent-runtimeknowledgebase1) |

### [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.5](#threatbedrock-agent-runtimeknowledgebase5) | IAM principal, with unintended IAM permissions to read conversation history from an Amazon Bedrock knowledge base's session context that has been encrypted with an AWS owned KMS key, can read conversation history in the session context. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2) |
| [Threat.BEDROCK-AGENT-RUNTIME.Session.5](#threatbedrock-agent-runtimesession5) | IAM principal, with unintended IAM permissions to read session metadata from an Amazon Bedrock session that has been encrypted with an AWS owned KMS key, can read session metadata in the session. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.4](#threatbedrock-agent-runtimeknowledgebase4) | IAM principal, with unintended IAM permissions to read conversation history from an Amazon Bedrock knowledge base's session context that does not use a KMS customer managed key for encryption at rest, can read conversation history in the session context. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2) |
| [Threat.BEDROCK-AGENT-RUNTIME.Session.4](#threatbedrock-agent-runtimesession4) | IAM principal, with unintended IAM permissions to read session metadata and conversation history from an Amazon Bedrock session that does not use a KMS customer managed key for encryption at rest, can read session metadata and conversation history in the session. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.BEDROCK-AGENT-RUNTIME.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Bedrock is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for Agents Runtime API calls. An IAM principal from outside your organization can use that network path to make Amazon Bedrock API calls with its own credentials. That access enables transfer of data from your VPC to Amazon Bedrock agents, flows and sessions in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:GetInvocationStep` | `$.invocationIdentifier`, `$.invocationStepId`, `$.sessionIdentifier` |
| `bedrock-agent-runtime:InvokeAgent` | `$.agentAliasId`, `$.agentId`, `$.inputText`, `$.sessionState.files[*].source.byteContent.data` |
| `bedrock-agent-runtime:InvokeFlow` | `$.flowAliasIdentifier`, `$.flowIdentifier`, `$.inputs[*].content.document` |
| `bedrock-agent-runtime:PutInvocationStep` | `$.payload.contentBlocks[*].image.source.bytes`, `$.payload.contentBlocks[*].text`, `$.sessionIdentifier` |
| `bedrock-agent-runtime:Retrieve` | `$.knowledgeBaseId`, `$.retrievalQuery.text` |

### Threat.BEDROCK-AGENT-RUNTIME.2

IAM principal, with IAM permissions on untrusted Amazon Bedrock resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Bedrock API calls from your VPCs can target agent aliases, flow aliases, knowledge bases and sessions in another account. Using credentials with permissions on such a resource, an IAM principal can exchange data with it through operations such as `InvokeAgent`, `InvokeFlow` and `Retrieve`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:GetInvocationStep` | `$.invocationStepId`, `$.sessionIdentifier` |
| `bedrock-agent-runtime:InvokeAgent` | `$.agentAliasId`, `$.agentId`, `$.inputText`, `$.sessionState.files[*].source.byteContent.data` |
| `bedrock-agent-runtime:InvokeFlow` | `$.flowAliasIdentifier`, `$.flowIdentifier`, `$.inputs[*].content.document` |
| `bedrock-agent-runtime:PutInvocationStep` | `$.payload.contentBlocks[*].image.source.bytes`, `$.payload.contentBlocks[*].text`, `$.sessionIdentifier` |
| `bedrock-agent-runtime:Retrieve` | `$.knowledgeBaseId`, `$.retrievalQuery.text` |

### Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1

IAM principal, with IAM permissions to create or modify data in an Amazon Bedrock knowledge base's session context, can encrypt the session context with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to query your knowledge base and generate responses chooses the KMS key that encrypts the session context by setting `$.sessionConfiguration.kmsKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that session context unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:RetrieveAndGenerate` | `$.sessionConfiguration.kmsKeyArn` |
| `bedrock-agent-runtime:RetrieveAndGenerateStream` | `$.sessionConfiguration.kmsKeyArn` |

### Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock knowledge base's session context, can encrypt the session context with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock knowledge base's session context chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:RetrieveAndGenerate` | `$.sessionConfiguration.kmsKeyArn` |
| `bedrock-agent-runtime:RetrieveAndGenerateStream` | `$.sessionConfiguration.kmsKeyArn` |

### Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.3

My IAM principal, with IAM permissions on an untrusted Amazon Bedrock knowledge base, can interact with the untrusted knowledge base, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#mitigationbedrock-agent-runtimeknowledgebase1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): A managed Amazon Bedrock knowledge base in an account outside your organization can grant your principals access through a resource-based policy. Your principals with IAM permissions on it can call `Retrieve` to send query content in `$.retrievalQuery.text` or `$.retrievalQuery.image.inlineContent` and receive the chunks it returns.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:Retrieve` | `$.knowledgeBaseId`, `$.retrievalQuery.image.inlineContent`, `$.retrievalQuery.text` |

### Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.4

IAM principal, with unintended IAM permissions to read conversation history from an Amazon Bedrock knowledge base's session context that does not use a KMS customer managed key for encryption at rest, can read conversation history in the session context.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2)

**Frameworks:** MITRE ATT&CK [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your knowledge base's session context is encrypted under an AWS owned key that you cannot audit or disable. An IAM principal holding the permission to call operations such as `RetrieveAndGenerate` and `RetrieveAndGenerateStream` with the session's `$.sessionId` can read that context in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:RetrieveAndGenerate` | `$.input.text`, `$.sessionConfiguration.kmsKeyArn`, `$.sessionId` |
| `bedrock-agent-runtime:RetrieveAndGenerateStream` | `$.input.text`, `$.sessionConfiguration.kmsKeyArn`, `$.sessionId` |

### Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.5

IAM principal, with unintended IAM permissions to read conversation history from an Amazon Bedrock knowledge base's session context that has been encrypted with an AWS owned KMS key, can read conversation history in the session context.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2)

**Frameworks:** MITRE ATT&CK [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock knowledge base's session context is encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve it in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:RetrieveAndGenerate` | `$.retrieveAndGenerateConfiguration.knowledgeBaseConfiguration.knowledgeBaseId`, `$.sessionId` |
| `bedrock-agent-runtime:RetrieveAndGenerateStream` | `$.retrieveAndGenerateConfiguration.knowledgeBaseConfiguration.knowledgeBaseId`, `$.sessionId` |

### Threat.BEDROCK-AGENT-RUNTIME.Session.1

IAM principal, with IAM permissions to create an Amazon Bedrock session, can encrypt the session metadata and the conversation history stored in its invocation steps with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create an Amazon Bedrock session chooses the KMS key that encrypts the session data by setting `$.encryptionKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave your session data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:CreateSession` | `$.encryptionKeyArn` |

### Threat.BEDROCK-AGENT-RUNTIME.Session.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock session, can configure the session without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock session can omit the required tags, or remove them later through `UntagResource`. A session left without those tags still stores conversation history and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:CreateSession` | `$.tags{key}` |
| `bedrock-agent-runtime:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-AGENT-RUNTIME.Session.3

IAM principal, with IAM permissions to create an Amazon Bedrock session, can encrypt its session data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock session chooses whether the AWS owned key protects its session data at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:CreateSession` | `$.encryptionKeyArn` |

### Threat.BEDROCK-AGENT-RUNTIME.Session.4

IAM principal, with unintended IAM permissions to read session metadata and conversation history from an Amazon Bedrock session that does not use a KMS customer managed key for encryption at rest, can read session metadata and conversation history in the session.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your session's metadata and conversation history are encrypted under AWS owned keys that you cannot disable or govern by key policy. An IAM principal holding the permission to call operations such as `GetSession` and `GetInvocationStep` can read that data in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:CreateSession` | `$.encryptionKeyArn` |
| `bedrock-agent-runtime:GetSession` | `$.sessionIdentifier` |

### Threat.BEDROCK-AGENT-RUNTIME.Session.5

IAM principal, with unintended IAM permissions to read session metadata from an Amazon Bedrock session that has been encrypted with an AWS owned KMS key, can read session metadata in the session.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock session's metadata is encrypted at rest with an AWS owned key. That key type gives you no key policy to govern and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve it in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:GetSession` | `$.sessionIdentifier` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.BEDROCK-AGENT-RUNTIME.1

Amazon Bedrock service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.BEDROCK-AGENT-RUNTIME.2](#threatbedrock-agent-runtime2)

**Implemented by:** [Implementation.BEDROCK-AGENT-RUNTIME.1](#implementationbedrock-agent-runtime1), [Implementation.BEDROCK-AGENT-RUNTIME.2](#implementationbedrock-agent-runtime2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon Bedrock API calls from your VPCs can target resources such as agent aliases, flow aliases and knowledge bases in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.BEDROCK-AGENT-RUNTIME.2

Amazon Bedrock service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.BEDROCK-AGENT-RUNTIME.1](#threatbedrock-agent-runtime1)

**Implemented by:** [Implementation.BEDROCK-AGENT-RUNTIME.2](#implementationbedrock-agent-runtime2), [Implementation.BEDROCK-AGENT-RUNTIME.3](#implementationbedrock-agent-runtime3)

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

### Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1

IAM principals should be restricted to accessing only trusted Amazon Bedrock knowledge base resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.3](#threatbedrock-agent-runtimeknowledgebase3)

**Implemented by:** [Implementation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#implementationbedrock-agent-runtimeknowledgebase1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on a managed knowledge base in another account can grant your principals permissions such as `bedrock:Retrieve`, `bedrock:GetDocumentContent`, and `bedrock:CheckIngestedDocumentAcl`. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2

An Amazon Bedrock knowledge base's session context should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#threatbedrock-agent-runtimeknowledgebase1), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#threatbedrock-agent-runtimeknowledgebase2), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.4](#threatbedrock-agent-runtimeknowledgebase4), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.5](#threatbedrock-agent-runtimeknowledgebase5)

**Implemented by:** [Implementation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#implementationbedrock-agent-runtimeknowledgebase2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): When you generate responses by calling `RetrieveAndGenerate` or `RetrieveAndGenerateStream`, Amazon Bedrock keeps your knowledge base's session context for follow-up queries. The key you pass in the `$.sessionConfiguration.kmsKeyArn` request parameter encrypts that context in place of the default AWS owned key. Using a customer managed key gives you control over the key's lifecycle and lets you audit its use.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:RetrieveAndGenerate` | `$.sessionConfiguration.kmsKeyArn` |
| `bedrock-agent-runtime:RetrieveAndGenerateStream` | `$.sessionConfiguration.kmsKeyArn` |

### Mitigation.BEDROCK-AGENT-RUNTIME.Session.1

An Amazon Bedrock session should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-AGENT-RUNTIME.Session.1](#threatbedrock-agent-runtimesession1), [Threat.BEDROCK-AGENT-RUNTIME.Session.3](#threatbedrock-agent-runtimesession3), [Threat.BEDROCK-AGENT-RUNTIME.Session.4](#threatbedrock-agent-runtimesession4), [Threat.BEDROCK-AGENT-RUNTIME.Session.5](#threatbedrock-agent-runtimesession5)

**Implemented by:** [Implementation.BEDROCK-AGENT-RUNTIME.Session.1](#implementationbedrock-agent-runtimesession1), [Implementation.BEDROCK-AGENT-RUNTIME.Session.2](#implementationbedrock-agent-runtimesession2), [Implementation.BEDROCK-AGENT-RUNTIME.Session.3](#implementationbedrock-agent-runtimesession3)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.encryptionKeyArn` request parameter of `CreateSession` lets you specify the AWS KMS key that encrypts the data in your Amazon Bedrock session. Encrypting that data with a customer managed key gives you full control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:CreateSession` | `$.encryptionKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:GetSession` | `$.sessionIdentifier` |

### Mitigation.BEDROCK-AGENT-RUNTIME.Session.2

An Amazon Bedrock session should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-AGENT-RUNTIME.Session.2](#threatbedrock-agent-runtimesession2)

**Implemented by:** [Implementation.BEDROCK-AGENT-RUNTIME.Session.4](#implementationbedrock-agent-runtimesession4), [Implementation.BEDROCK-AGENT-RUNTIME.Session.5](#implementationbedrock-agent-runtimesession5), [Implementation.BEDROCK-AGENT-RUNTIME.Session.6](#implementationbedrock-agent-runtimesession6)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a session through `$.tags{key}`, the tag keys of the key-to-value map that `CreateSession` accepts, or by calling `TagResource` on an existing session. Owner and purpose tags help track ownership and the business function each session supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:CreateSession` | `$.tags{key}` |
| `bedrock-agent-runtime:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:ListTagsForResource` | `$.resourceArn` |

---

## Implementations

### Implementation.BEDROCK-AGENT-RUNTIME.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Bedrock API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon Bedrock resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-AGENT-RUNTIME.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-agent-runtime:GetInvocationStep`
- `bedrock-agent-runtime:InvokeAgent`
- `bedrock-agent-runtime:InvokeFlow`
- `bedrock-agent-runtime:PutInvocationStep`
- `bedrock-agent-runtime:Retrieve`

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1), [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1)): This implementation guidance recommends recording Amazon Bedrock API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2)): This implementation guidance recommends recording Amazon Bedrock API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.BEDROCK-AGENT-RUNTIME.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2)): This implementation guidance recommends governing Amazon Bedrock API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Bedrock API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#mitigationbedrock-agent-runtimeknowledgebase1)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#mitigationbedrock-agent-runtimeknowledgebase1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Bedrock API calls. As a result, your identities are restricted from accessing knowledge bases outside your organization, except through a pre-signed URL that `GetDocumentContent` returns.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-agent-runtime:RetrieveAndGenerate` — `$.sessionConfiguration.kmsKeyArn`
- `bedrock-agent-runtime:RetrieveAndGenerateStream` — `$.sessionConfiguration.kmsKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2)): This implementation guidance recommends recording `RetrieveAndGenerate` and `RetrieveAndGenerateStream` calls together with `$.sessionConfiguration.kmsKeyArn`, the AWS KMS key that encrypts the knowledge base's session context. Recording those calls helps you detect a session context created without a key in the request. Resolving the key that a request names shows whether it is a customer managed key in your account and whether its key material is imported or held in an external key store.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record the calls it names. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.BEDROCK-AGENT-RUNTIME.Session.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Session`: `$.EncryptionKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)): This implementation guidance recommends validating `$.EncryptionKeyArn`, the KMS key that encrypts the session's data, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon Bedrock session from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-AGENT-RUNTIME.Session.2

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-agent-runtime:GetInvocationStep`
- `bedrock-agent-runtime:GetSession`

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)): This implementation guidance recommends recording `GetSession` and `GetInvocationStep` calls against your Amazon Bedrock session, along with the identity that made each call. Recording those calls helps you detect and investigate authorized-but-unexpected access to the data protected by your customer managed key.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record the calls it names. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.BEDROCK-AGENT-RUNTIME.Session.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent-runtime:ListSessions` with `$.nextToken`; check `$.sessionSummaries[*].sessionArn`, `$.nextToken`
2. Call `bedrock-agent-runtime:GetSession` with `$.sessionIdentifier`; check `$.encryptionKeyArn`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1)): This implementation guidance recommends reading `$.encryptionKeyArn`, the KMS key that encrypts your Amazon Bedrock session data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging sessions whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-AGENT-RUNTIME.Session.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Session`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock session that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-AGENT-RUNTIME.Session.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent-runtime:ListSessions` with `$.nextToken`; check `$.sessionSummaries[*].sessionArn`, `$.nextToken`
2. Call `bedrock-agent-runtime:ListTagsForResource` with `$.resourceArn`; check `$.tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2)): This implementation guidance recommends reading `$.tags{key}` on each Amazon Bedrock session listed through `$.sessionSummaries[*].sessionArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock session to an accountable owner and the business function it supports.

### Implementation.BEDROCK-AGENT-RUNTIME.Session.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateSession` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:session/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:session/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2)

**Scoping** (for [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2)): This implementation guidance recommends restricting `bedrock:CreateSession` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock session without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

---

## Appendix

### Resources

#### Agent

*AI_RESOURCE*

An Amazon Bedrock agent is a managed, autonomous assistant that your application calls at runtime to complete multistep tasks for end users. It uses a foundation model to interpret requests, plan steps, and decide which actions to take or which knowledge bases to query.

- IAM resource ARNs: `arn:${Partition}:bedrock:${Region}:${Account}:agent/${AgentId}`, `arn:${Partition}:bedrock:${Region}:${Account}:agent-alias/${AgentId}/${AgentAliasId}`
- 4 operations, 0 threats, 0 mitigations

#### Flow

*AI_RESOURCE*

An Amazon Bedrock flow is a generative AI workflow that links prompts, foundation models, knowledge bases, agents, and other AWS services. Each step in the workflow is a node, and connections pass data between nodes until the flow returns its output.

- IAM resource ARNs: `arn:${Partition}:bedrock:${Region}:${Account}:flow/${FlowId}`, `arn:${Partition}:bedrock:${Region}:${Account}:flow/${FlowId}/alias/${FlowAliasId}`
- 1 operations, 0 threats, 0 mitigations

#### FlowExecution

*JOB_OR_WORKFLOW*

A flow execution is one asynchronous run of an Amazon Bedrock flow through a selected flow alias. It lets long-running generative AI workflows proceed in the background while your application continues with other work.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:flow/${FlowId}/alias/${FlowAliasId}/execution/${FlowExecutionId}`
- CloudFormation: `AWS::Bedrock::FlowExecution`
- 6 operations, 0 threats, 0 mitigations

#### InvocationStep

*DATA_STORE*

An invocation step is the most detailed record kept in an Amazon Bedrock session. It captures one interaction or state checkpoint in a generative AI conversation or workflow. A step can hold text and images, with images provided inline or referenced from Amazon S3.

- 3 operations, 0 threats, 0 mitigations

#### KnowledgeBase

*AI_RESOURCE*

An Amazon Bedrock knowledge base gives generative AI applications and agents grounded access to an organization's private data. It finds the passages, images, or table rows most relevant to a natural-language question. Each result carries a reference to its source so users can verify the information.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:knowledge-base/${KnowledgeBaseId}`
- CloudFormation: `AWS::Bedrock::KnowledgeBase`
- AWS Config: `AWS::Bedrock::KnowledgeBase`
- 9 operations, 5 threats, 2 mitigations

#### Prompt

*AI_RESOURCE*

A prompt is the text you send to a foundation model to guide its response. Amazon Bedrock prompt optimization analyzes a short prompt and rewrites it for a model you choose.

- 1 operations, 0 threats, 0 mitigations

#### Session

*DATA_STORE*

An Amazon Bedrock session is a managed store for the state and conversation history of generative AI applications. It is designed for applications built with open-source frameworks such as LangGraph and LlamaIndex. As a conversation progresses, the application saves checkpoints, including text and images, and reads them back when needed.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:session/${SessionId}`
- CloudFormation: `AWS::Bedrock::Session`
- 11 operations, 5 threats, 2 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AgenticRetrieveStream` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) |  |
| `CheckIngestedDocumentAcl` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) |  |
| `CreateInvocation` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) |  |
| `CreateSession` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1), [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2) |
| `DeleteAgentMemory` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) |  |
| `DeleteSession` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) |  |
| `EndSession` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) |  |
| `GenerateQuery` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) |  |
| `GetAgentMemory` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) |  |
| `GetDocumentContent` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) |  |
| `GetExecutionFlowSnapshot` | DOCUMENTATION, DATA_PERIMETER | [FlowExecution](#flowexecution) |  |
| `GetFlowExecution` | DOCUMENTATION, DATA_PERIMETER | [FlowExecution](#flowexecution) |  |
| `GetIngestedDocumentAcl` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) |  |
| `GetInvocationStep` | DOCUMENTATION, DATA_PERIMETER | [InvocationStep](#invocationstep) | [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1), [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2) |
| `GetSession` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1) |
| `InvokeAgent` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) | [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1), [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2) |
| `InvokeFlow` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) | [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1), [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2) |
| `InvokeInlineAgent` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) |  |
| `ListFlowExecutionEvents` | DOCUMENTATION, DATA_PERIMETER | [FlowExecution](#flowexecution) |  |
| `ListFlowExecutions` | DOCUMENTATION, DATA_PERIMETER | [FlowExecution](#flowexecution) |  |
| `ListInvocationSteps` | DOCUMENTATION, DATA_PERIMETER | [InvocationStep](#invocationstep) |  |
| `ListInvocations` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) |  |
| `ListSessions` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2) |
| `OptimizePrompt` | DOCUMENTATION, DATA_PERIMETER | [Prompt](#prompt) |  |
| `PutInvocationStep` | DOCUMENTATION, DATA_PERIMETER | [InvocationStep](#invocationstep) | [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1), [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2) |
| `Rerank` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) |  |
| `Retrieve` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1), [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2), [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#mitigationbedrock-agent-runtimeknowledgebase1) |
| `RetrieveAndGenerate` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2) |
| `RetrieveAndGenerateStream` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2) |
| `StartFlowExecution` | DOCUMENTATION, DATA_PERIMETER | [FlowExecution](#flowexecution) |  |
| `StopFlowExecution` | DOCUMENTATION | [FlowExecution](#flowexecution) |  |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2) |
| `UpdateSession` | DOCUMENTATION, DATA_PERIMETER | [Session](#session) |  |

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
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.BEDROCK-AGENT-RUNTIME.2](#mitigationbedrock-agent-runtime2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | — |  |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#mitigationbedrock-agent-runtimeknowledgebase2), [Mitigation.BEDROCK-AGENT-RUNTIME.Session.1](#mitigationbedrock-agent-runtimesession1) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#mitigationbedrock-agent-runtimeknowledgebase1) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.BEDROCK-AGENT-RUNTIME.1](#mitigationbedrock-agent-runtime1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.BEDROCK-AGENT-RUNTIME.Session.2](#mitigationbedrock-agent-runtimesession2) |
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
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.BEDROCK-AGENT-RUNTIME.1](#threatbedrock-agent-runtime1), [Threat.BEDROCK-AGENT-RUNTIME.2](#threatbedrock-agent-runtime2), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#threatbedrock-agent-runtimeknowledgebase2), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.3](#threatbedrock-agent-runtimeknowledgebase3), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.4](#threatbedrock-agent-runtimeknowledgebase4), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.5](#threatbedrock-agent-runtimeknowledgebase5), [Threat.BEDROCK-AGENT-RUNTIME.Session.3](#threatbedrock-agent-runtimesession3), [Threat.BEDROCK-AGENT-RUNTIME.Session.4](#threatbedrock-agent-runtimesession4), [Threat.BEDROCK-AGENT-RUNTIME.Session.5](#threatbedrock-agent-runtimesession5) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.1](#threatbedrock-agent-runtimeknowledgebase1), [Threat.BEDROCK-AGENT-RUNTIME.Session.1](#threatbedrock-agent-runtimesession1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.BEDROCK-AGENT-RUNTIME.1](#threatbedrock-agent-runtime1), [Threat.BEDROCK-AGENT-RUNTIME.2](#threatbedrock-agent-runtime2), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.3](#threatbedrock-agent-runtimeknowledgebase3), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.4](#threatbedrock-agent-runtimeknowledgebase4), [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.5](#threatbedrock-agent-runtimeknowledgebase5), [Threat.BEDROCK-AGENT-RUNTIME.Session.4](#threatbedrock-agent-runtimesession4), [Threat.BEDROCK-AGENT-RUNTIME.Session.5](#threatbedrock-agent-runtimesession5) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.BEDROCK-AGENT-RUNTIME.KnowledgeBase.2](#threatbedrock-agent-runtimeknowledgebase2), [Threat.BEDROCK-AGENT-RUNTIME.Session.2](#threatbedrock-agent-runtimesession2), [Threat.BEDROCK-AGENT-RUNTIME.Session.3](#threatbedrock-agent-runtimesession3) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.BEDROCK-AGENT-RUNTIME.Session.1](#threatbedrock-agent-runtimesession1) |
