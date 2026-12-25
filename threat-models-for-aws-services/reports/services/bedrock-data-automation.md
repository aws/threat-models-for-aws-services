# Amazon Bedrock Data Automation (bedrock-data-automation) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Bedrock Data Automation helps you turn unstructured content such as documents, images, audio, and video into structured insights using generative AI. It removes the need to select, orchestrate, and prompt multiple models yourself, providing a single managed experience for multimodal processing.

21 threats and 11 mitigations across 5 resource types and 27 API operations. 4 of 38 mitigation goals are covered, implemented by 24 implementations.

Source service model: [bedrock-data-automation](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/bedrock-data-automation/service/2023-07-26/bedrock-data-automation-2023-07-26.json)

---

## Threat Summary

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.1](#threatbedrock-data-automationblueprint1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation blueprint, can encrypt the blueprint's schema and field instructions with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1) |
| [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#threatbedrock-data-automationblueprintoptimizationinvocation1) | IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation blueprint optimization invocation, can encrypt the optimization job data, derived from sample documents and ground truth, with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#mitigationbedrock-data-automationblueprintoptimizationinvocation1) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#threatbedrock-data-automationdataautomationlibrary1) | IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation data automation library, can encrypt the vocabulary entities stored in the data automation library with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#threatbedrock-data-automationdataautomationproject1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation project, can encrypt the data automation project's stored output configurations, blueprint and library references, and sensitive-data settings with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION.1](#threatbedrock-data-automation1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock Data Automation service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.3](#threatbedrock-data-automationblueprint3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation blueprint, can encrypt the blueprint with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1) |
| [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.3](#threatbedrock-data-automationblueprintoptimizationinvocation3) | IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation blueprint optimization invocation, can encrypt the blueprint optimization invocation with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#mitigationbedrock-data-automationblueprintoptimizationinvocation1) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.3](#threatbedrock-data-automationdataautomationlibrary3) | IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation data automation library, can encrypt the data automation library and its vocabulary entities with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.3](#threatbedrock-data-automationdataautomationproject3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation project, can encrypt the data automation project with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.2](#threatbedrock-data-automationblueprint2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation blueprint, can configure the blueprint without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2) |
| [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#threatbedrock-data-automationblueprintoptimizationinvocation2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation blueprint optimization invocation, can configure the blueprint optimization invocation without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#threatbedrock-data-automationdataautomationlibrary2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation library, can configure the data automation library without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#threatbedrock-data-automationdataautomationlibraryingestionjob1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation Data Automation Library ingestion job, can configure the Data Automation Library ingestion job without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#threatbedrock-data-automationdataautomationproject2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation project, can configure the data automation project without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION.2](#threatbedrock-data-automation2) | IAM principal, with IAM permissions on untrusted Amazon Bedrock Data Automation resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1) |

### [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.5](#threatbedrock-data-automationblueprint5) | IAM principal, with unintended IAM permissions to read the schema and optimization sample locations from an Amazon Bedrock Data Automation blueprint that has been encrypted with an AWS owned KMS key, can read the schema and optimization sample locations in the blueprint. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.5](#threatbedrock-data-automationdataautomationlibrary5) | IAM principal, with unintended IAM permissions to read vocabulary entities from an Amazon Bedrock Data Automation data automation library that has been encrypted with an AWS owned KMS key, can read vocabulary entities in the data automation library. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.5](#threatbedrock-data-automationdataautomationproject5) | IAM principal, with unintended IAM permissions to read output configurations and sensitive-data settings from an Amazon Bedrock Data Automation data automation project that has been encrypted with an AWS owned KMS key, can read output configurations and sensitive-data settings in the data automation project. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.4](#threatbedrock-data-automationblueprint4) | IAM principal, with unintended IAM permissions to read schema field names and extraction instructions from an Amazon Bedrock Data Automation blueprint that does not use a KMS customer managed key for encryption at rest, can read schema field names and extraction instructions in the blueprint. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.4](#threatbedrock-data-automationdataautomationlibrary4) | IAM principal, with unintended IAM permissions to read vocabulary entities from an Amazon Bedrock Data Automation data automation library that does not use a KMS customer managed key for encryption at rest, can read vocabulary entities in the data automation library. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1) |
| [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.4](#threatbedrock-data-automationdataautomationproject4) | IAM principal, with unintended IAM permissions to read output and sensitive data configurations from an Amazon Bedrock Data Automation data automation project that does not use a KMS customer managed key for encryption at rest, can read output and sensitive data configurations in the data automation project. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.BEDROCK-DATA-AUTOMATION.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock Data Automation service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Bedrock Data Automation is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for its build-time API. An IAM principal from outside your organization can use that network path to make Amazon Bedrock Data Automation API calls with its own credentials. That access enables transfer of data from your VPC to Amazon Bedrock Data Automation blueprints and libraries in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateBlueprint` | `$.schema` |
| `bedrock-data-automation:GetBlueprint` | `$.blueprintArn` |
| `bedrock-data-automation:InvokeDataAutomationLibraryIngestionJob` | `$.inputConfiguration.inlinePayload.upsertEntitiesInfo[*].vocabulary.phrases[*].text`, `$.libraryArn` |

### Threat.BEDROCK-DATA-AUTOMATION.2

IAM principal, with IAM permissions on untrusted Amazon Bedrock Data Automation resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Bedrock Data Automation API calls from your VPCs can target blueprints and data automation libraries in another account. An IAM principal on your network with credentials that hold permissions on them can write or read their schemas and vocabulary phrases.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:GetBlueprint` | `$.blueprintArn` |
| `bedrock-data-automation:GetDataAutomationLibraryEntity` | `$.libraryArn` |
| `bedrock-data-automation:InvokeDataAutomationLibraryIngestionJob` | `$.inputConfiguration.inlinePayload.upsertEntitiesInfo[*].vocabulary.phrases[*].text`, `$.libraryArn` |
| `bedrock-data-automation:UpdateBlueprint` | `$.blueprintArn`, `$.schema` |

### Threat.BEDROCK-DATA-AUTOMATION.Blueprint.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation blueprint, can encrypt the blueprint's schema and field instructions with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your blueprint chooses the KMS key that encrypts its schema and field instructions by setting `$.encryptionConfiguration.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave your blueprint data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateBlueprint` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation:UpdateBlueprint` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.Blueprint.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation blueprint, can configure the blueprint without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock Data Automation blueprint can omit the required tags, or remove them later through `UntagResource`. A blueprint left without those tags still defines which fields are extracted and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateBlueprint` | `$.tags[*].key` |
| `bedrock-data-automation:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-DATA-AUTOMATION.Blueprint.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation blueprint, can encrypt the blueprint with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock Data Automation blueprint chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateBlueprint` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation:UpdateBlueprint` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.Blueprint.4

IAM principal, with unintended IAM permissions to read schema field names and extraction instructions from an Amazon Bedrock Data Automation blueprint that does not use a KMS customer managed key for encryption at rest, can read schema field names and extraction instructions in the blueprint.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1)

**Frameworks:** MITRE ATT&CK [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your stored blueprint, including its schema, is encrypted under AWS owned keys that you cannot audit or disable. An IAM principal holding the permission to call `GetBlueprint` can read the schema in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateBlueprint` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation:GetBlueprint` | `$.blueprintArn`, `$.blueprintStage`, `$.blueprintVersion` |
| `bedrock-data-automation:UpdateBlueprint` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.Blueprint.5

IAM principal, with unintended IAM permissions to read the schema and optimization sample locations from an Amazon Bedrock Data Automation blueprint that has been encrypted with an AWS owned KMS key, can read the schema and optimization sample locations in the blueprint.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1)

**Frameworks:** MITRE ATT&CK [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock Data Automation blueprint's schema and optimization sample locations are encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve them in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:GetBlueprint` | `$.blueprintArn`, `$.blueprintStage`, `$.blueprintVersion` |

### Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1

IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation blueprint optimization invocation, can encrypt the optimization job data, derived from sample documents and ground truth, with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#mitigationbedrock-data-automationblueprintoptimizationinvocation1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your blueprint optimization invocation chooses the KMS key that encrypts the optimization job data by setting `$.encryptionConfiguration.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that job data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:InvokeBlueprintOptimizationAsync` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation blueprint optimization invocation, can configure the blueprint optimization invocation without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock Data Automation blueprint optimization invocation can omit the required tags, or remove them later through `UntagResource`. A blueprint optimization invocation left without those tags still processes your sample documents and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:InvokeBlueprintOptimizationAsync` | `$.tags[*].key` |
| `bedrock-data-automation:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.3

IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation blueprint optimization invocation, can encrypt the blueprint optimization invocation with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#mitigationbedrock-data-automationblueprintoptimizationinvocation1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock Data Automation blueprint optimization invocation chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:InvokeBlueprintOptimizationAsync` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1

IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation data automation library, can encrypt the vocabulary entities stored in the data automation library with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your data automation library chooses the KMS key that encrypts its stored vocabulary entities by setting `$.encryptionConfiguration.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those vocabulary entities unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationLibrary` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation library, can configure the data automation library without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock Data Automation data automation library can omit the required tags, or later remove them through `UntagResource`. A data automation library left without those tags still serves its associated projects and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationLibrary` | `$.tags[*].key` |
| `bedrock-data-automation:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.3

IAM principal, with IAM permissions to create an Amazon Bedrock Data Automation data automation library, can encrypt the data automation library and its vocabulary entities with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock Data Automation data automation library chooses whether the AWS owned key protects it and its vocabulary entities at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationLibrary` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.4

IAM principal, with unintended IAM permissions to read vocabulary entities from an Amazon Bedrock Data Automation data automation library that does not use a KMS customer managed key for encryption at rest, can read vocabulary entities in the data automation library.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1)

**Frameworks:** MITRE ATT&CK [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your data automation library's vocabulary entities are encrypted under an AWS owned key you cannot audit or disable. An IAM principal holding the permission to call `GetDataAutomationLibraryEntity` can read those entities in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationLibrary` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation:GetDataAutomationLibraryEntity` | `$.entityId`, `$.entityType`, `$.libraryArn` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.5

IAM principal, with unintended IAM permissions to read vocabulary entities from an Amazon Bedrock Data Automation data automation library that has been encrypted with an AWS owned KMS key, can read vocabulary entities in the data automation library.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1)

**Frameworks:** MITRE ATT&CK [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock Data Automation data automation library's vocabulary entities are encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve them in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:GetDataAutomationLibraryEntity` | `$.entityId`, `$.entityType`, `$.libraryArn` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation Data Automation Library ingestion job, can configure the Data Automation Library ingestion job without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock Data Automation Data Automation Library ingestion job can omit the required tags, when calling `InvokeDataAutomationLibraryIngestionJob`, or remove them through `UntagResource`. A Data Automation Library ingestion job left without those tags still changes the library's custom vocabulary and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:InvokeDataAutomationLibraryIngestionJob` | `$.tags[*].key` |
| `bedrock-data-automation:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation project, can encrypt the data automation project's stored output configurations, blueprint and library references, and sensitive-data settings with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your data automation project chooses the KMS key that encrypts the project's stored configuration by setting `$.encryptionConfiguration.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that configuration unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationProject` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation:UpdateDataAutomationProject` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation project, can configure the data automation project without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock Data Automation data automation project can omit the required tags, or remove them later by calling `UntagResource`. A data automation project left without those tags still controls how files are processed and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationProject` | `$.tags[*].key` |
| `bedrock-data-automation:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Data Automation data automation project, can encrypt the data automation project with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock Data Automation data automation project chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationProject` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation:UpdateDataAutomationProject` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.4

IAM principal, with unintended IAM permissions to read output and sensitive data configurations from an Amazon Bedrock Data Automation data automation project that does not use a KMS customer managed key for encryption at rest, can read output and sensitive data configurations in the data automation project.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your data automation project's output and sensitive data configurations are encrypted under an AWS owned key you cannot audit or disable. An IAM principal holding the permission to call `GetDataAutomationProject` can read those configurations in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationProject` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation:GetDataAutomationProject` | `$.projectArn`, `$.projectStage` |
| `bedrock-data-automation:UpdateDataAutomationProject` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.5

IAM principal, with unintended IAM permissions to read output configurations and sensitive-data settings from an Amazon Bedrock Data Automation data automation project that has been encrypted with an AWS owned KMS key, can read output configurations and sensitive-data settings in the data automation project.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your data automation project's output configurations and sensitive-data settings are encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve them in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:GetDataAutomationProject` | `$.projectArn`, `$.projectStage` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.BEDROCK-DATA-AUTOMATION.1

Amazon Bedrock Data Automation service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.2](#threatbedrock-data-automation2)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.1](#implementationbedrock-data-automation1), [Implementation.BEDROCK-DATA-AUTOMATION.2](#implementationbedrock-data-automation2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon Bedrock Data Automation API calls from your VPCs can target blueprints and projects in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.BEDROCK-DATA-AUTOMATION.2

Amazon Bedrock Data Automation service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.1](#threatbedrock-data-automation1)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.3](#implementationbedrock-data-automation3), [Implementation.BEDROCK-DATA-AUTOMATION.4](#implementationbedrock-data-automation4)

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

### Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1

An Amazon Bedrock Data Automation blueprint should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.1](#threatbedrock-data-automationblueprint1), [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.3](#threatbedrock-data-automationblueprint3), [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.4](#threatbedrock-data-automationblueprint4), [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.5](#threatbedrock-data-automationblueprint5)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#implementationbedrock-data-automationblueprint1), [Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#implementationbedrock-data-automationblueprint2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Your Amazon Bedrock Data Automation blueprint is encrypted at rest with an AWS owned key by default. You can instead encrypt it with a customer managed AWS KMS key that you specify in the `$.encryptionConfiguration.kmsKeyId` request parameter. Using a customer managed key helps you gain control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateBlueprint` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation:UpdateBlueprint` | `$.encryptionConfiguration.kmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:GetBlueprint` | `$.blueprintArn`, `$.blueprintStage`, `$.blueprintVersion` |

### Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2

An Amazon Bedrock Data Automation blueprint should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.2](#threatbedrock-data-automationblueprint2)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.3](#implementationbedrock-data-automationblueprint3), [Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.4](#implementationbedrock-data-automationblueprint4), [Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.5](#implementationbedrock-data-automationblueprint5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Bedrock Data Automation blueprint through `$.tags[*].key`, the tag keys of a list of key-value pairs, on `CreateBlueprint` or a later `TagResource` call. Owner and purpose tags help track ownership and the business function each blueprint supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateBlueprint` | `$.tags[*].key` |
| `bedrock-data-automation:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1

An Amazon Bedrock Data Automation blueprint optimization invocation should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#threatbedrock-data-automationblueprintoptimizationinvocation1), [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.3](#threatbedrock-data-automationblueprintoptimizationinvocation3)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#implementationbedrock-data-automationblueprintoptimizationinvocation1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.encryptionConfiguration.kmsKeyId` request parameter names the customer managed key that encrypts a blueprint optimization invocation instead of the default AWS owned key. You can set the key only when you call `InvokeBlueprintOptimizationAsync` through the API, not in the Amazon Bedrock console. A customer managed key lets you audit its use and control its lifecycle, including disabling it to make the invocation's encrypted data unavailable.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:InvokeBlueprintOptimizationAsync` | `$.encryptionConfiguration.kmsKeyId` |

### Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2

An Amazon Bedrock Data Automation blueprint optimization invocation should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#threatbedrock-data-automationblueprintoptimizationinvocation2)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#implementationbedrock-data-automationblueprintoptimizationinvocation2), [Implementation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.3](#implementationbedrock-data-automationblueprintoptimizationinvocation3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag a blueprint optimization invocation through `$.tags[*].key`, the tag keys of a list of key-value pairs, on `InvokeBlueprintOptimizationAsync` or `TagResource`, separately from its parent blueprint. Owner and purpose tags help track ownership and the business function each blueprint optimization invocation supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:InvokeBlueprintOptimizationAsync` | `$.tags[*].key` |
| `bedrock-data-automation:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1

An Amazon Bedrock Data Automation data automation library should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#threatbedrock-data-automationdataautomationlibrary1), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.3](#threatbedrock-data-automationdataautomationlibrary3), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.4](#threatbedrock-data-automationdataautomationlibrary4), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.5](#threatbedrock-data-automationdataautomationlibrary5)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#implementationbedrock-data-automationdataautomationlibrary1), [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#implementationbedrock-data-automationdataautomationlibrary2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.encryptionConfiguration.kmsKeyId` request parameter on `CreateDataAutomationLibrary` specifies a customer managed key that encrypts your data automation library and its vocabulary entities at rest. Unlike the default AWS owned key, a customer managed key lets you control its lifecycle and audit its use. By disabling the key, you can make the encrypted data unavailable to Amazon Bedrock Data Automation.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationLibrary` | `$.encryptionConfiguration.kmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:GetDataAutomationLibrary` | `$.libraryArn` |

### Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2

An Amazon Bedrock Data Automation data automation library should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#threatbedrock-data-automationdataautomationlibrary2)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.3](#implementationbedrock-data-automationdataautomationlibrary3), [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.4](#implementationbedrock-data-automationdataautomationlibrary4), [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.5](#implementationbedrock-data-automationdataautomationlibrary5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your data automation library through `$.tags[*].key`, the tag keys of a list of key-value pairs, on `CreateDataAutomationLibrary`, or afterwards by calling `TagResource`. Owner and purpose tags help track ownership and the business function each data automation library supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationLibrary` | `$.tags[*].key` |
| `bedrock-data-automation:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1

An Amazon Bedrock Data Automation Data Automation Library ingestion job should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#threatbedrock-data-automationdataautomationlibraryingestionjob1)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#implementationbedrock-data-automationdataautomationlibraryingestionjob1), [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.2](#implementationbedrock-data-automationdataautomationlibraryingestionjob2)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your Data Automation Library ingestion job through `$.tags[*].key`, the tag keys of a list of key/value pairs, on `InvokeDataAutomationLibraryIngestionJob` or `TagResource`. Owner and purpose tags help track ownership and the business function each Data Automation Library ingestion job supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:InvokeDataAutomationLibraryIngestionJob` | `$.tags[*].key` |
| `bedrock-data-automation:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1

An Amazon Bedrock Data Automation data automation project should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#threatbedrock-data-automationdataautomationproject1), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.3](#threatbedrock-data-automationdataautomationproject3), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.4](#threatbedrock-data-automationdataautomationproject4), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.5](#threatbedrock-data-automationdataautomationproject5)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#implementationbedrock-data-automationdataautomationproject1), [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#implementationbedrock-data-automationdataautomationproject2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): A customer managed key named in the `$.encryptionConfiguration.kmsKeyId` request parameter of `CreateDataAutomationProject` or `UpdateDataAutomationProject` encrypts your Amazon Bedrock Data Automation data automation project. Replacing the default AWS owned key with a customer managed key for encryption at rest gives you full control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationProject` | `$.encryptionConfiguration.kmsKeyId` |
| `bedrock-data-automation:UpdateDataAutomationProject` | `$.encryptionConfiguration.kmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:GetDataAutomationProject` | `$.projectArn`, `$.projectStage` |

### Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2

An Amazon Bedrock Data Automation data automation project should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#threatbedrock-data-automationdataautomationproject2)

**Implemented by:** [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.3](#implementationbedrock-data-automationdataautomationproject3), [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.4](#implementationbedrock-data-automationdataautomationproject4), [Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.5](#implementationbedrock-data-automationdataautomationproject5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a data automation project through `$.tags[*].key`, the tag keys of a list of key-value pairs, on `CreateDataAutomationProject` or later through `TagResource`. Owner and purpose tags help track ownership and the business function each data automation project supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:CreateDataAutomationProject` | `$.tags[*].key` |
| `bedrock-data-automation:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-data-automation:ListTagsForResource` | `$.resourceARN` |

---

## Implementations

### Implementation.BEDROCK-DATA-AUTOMATION.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Bedrock Data Automation API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-DATA-AUTOMATION.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-data-automation:GetBlueprint`
- `bedrock-data-automation:GetDataAutomationLibraryEntity`
- `bedrock-data-automation:InvokeDataAutomationLibraryIngestionJob`
- `bedrock-data-automation:UpdateBlueprint`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1)): This implementation guidance recommends recording Amazon Bedrock Data Automation API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.BEDROCK-DATA-AUTOMATION.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2)): This implementation guidance recommends governing Amazon Bedrock Data Automation API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Bedrock Data Automation API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-DATA-AUTOMATION.4

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-data-automation:CreateBlueprint`
- `bedrock-data-automation:GetBlueprint`
- `bedrock-data-automation:InvokeDataAutomationLibraryIngestionJob`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2)): This implementation guidance recommends recording Amazon Bedrock Data Automation API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Blueprint`: `$.KmsKeyId`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1)): This implementation guidance recommends validating `$.KmsKeyId`, the AWS KMS key that encrypts your blueprint at rest, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon Bedrock Data Automation blueprint from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-data-automation:ListBlueprints` with `$.resourceOwner`, `$.blueprintStageFilter`; check `$.blueprints[*].blueprintArn`, `$.blueprints[*].blueprintStage`
2. Call `bedrock-data-automation:GetBlueprint` with `$.blueprintArn`, `$.blueprintStage`; check `$.blueprint.kmsKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1)): This implementation guidance recommends reading `$.blueprint.kmsKeyId`, the AWS KMS key that encrypts the blueprint at rest, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging blueprints whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Blueprint`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent a blueprint that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.4

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::Blueprint`: `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock Data Automation blueprint and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock Data Automation blueprint to an accountable owner and the business function it supports.

### Implementation.BEDROCK-DATA-AUTOMATION.Blueprint.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateBlueprint` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:blueprint/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:blueprint/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2)): This implementation guidance recommends restricting `bedrock:CreateBlueprint` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock Data Automation blueprint without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-data-automation:InvokeBlueprintOptimizationAsync` — `$.encryptionConfiguration.kmsKeyId`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#mitigationbedrock-data-automationblueprintoptimizationinvocation1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#mitigationbedrock-data-automationblueprintoptimizationinvocation1)): This implementation guidance recommends recording `InvokeBlueprintOptimizationAsync` calls together with `$.encryptionConfiguration.kmsKeyId`, the AWS KMS key that encrypts the blueprint optimization invocation's data. Recording those calls helps you detect a blueprint optimization invocation started without a key in the request. Resolving the key that a request names shows whether it is a customer managed key in your account and whether its key material is imported or held in an external key store.

### Implementation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `cloudtrail:LookupEvents` with `$.LookupAttributes[*].AttributeKey`, `$.LookupAttributes[*].AttributeValue`; check `$.Events[*].CloudTrailEvent`
2. Call `bedrock-data-automation:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2)): This implementation guidance recommends reading `$.tags[*].key` on each blueprint optimization invocation and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each blueprint optimization invocation to an accountable owner and the business function it supports.

### Implementation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:InvokeBlueprintOptimizationAsync` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:blueprint-optimization-invocation/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:blueprint-optimization-invocation/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2)): This implementation guidance recommends restricting `bedrock:InvokeBlueprintOptimizationAsync` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock Data Automation blueprint optimization invocation without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::DataAutomationLibrary`: `$.EncryptionConfiguration.KmsKeyId`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1)): This implementation guidance recommends validating `$.EncryptionConfiguration.KmsKeyId`, the KMS key that encrypts your data automation library and its vocabulary entities, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a data automation library from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-data-automation:ListDataAutomationLibraries`; check `$.libraries[*].libraryArn`
2. Call `bedrock-data-automation:GetDataAutomationLibrary` with `$.libraryArn`; check `$.library.kmsKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1)): This implementation guidance recommends reading `$.library.kmsKeyId`, the KMS key that encrypts your data automation library at rest, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging data automation libraries whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::DataAutomationLibrary`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent a data automation library that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-data-automation:ListDataAutomationLibraries`; check `$.libraries[*].libraryArn`
2. Call `bedrock-data-automation:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2)): This implementation guidance recommends reading `$.tags[*].key` on each data automation library listed through `$.libraries[*].libraryArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each data automation library to an accountable owner and the business function it supports.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateDataAutomationLibrary` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:data-automation-library/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:data-automation-library/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2)): This implementation guidance recommends restricting `bedrock:CreateDataAutomationLibrary` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a data automation library without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-data-automation:ListDataAutomationLibraries`; check `$.libraries[*].libraryArn`
2. Call `bedrock-data-automation:ListDataAutomationLibraryIngestionJobs` with `$.libraryArn`; check `$.jobs[*].jobArn`
3. Call `bedrock-data-automation:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1)): This implementation guidance recommends reading `$.tags[*].key` on each Data Automation Library ingestion job listed through `$.jobs[*].jobArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Data Automation Library ingestion job to an accountable owner and the business function it supports.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:InvokeDataAutomationLibraryIngestionJob` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:data-automation-library-ingestion-job/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:data-automation-library-ingestion-job/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1)): This implementation guidance recommends restricting `bedrock:InvokeDataAutomationLibraryIngestionJob` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a Data Automation Library ingestion job without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::DataAutomationProject`: `$.KmsKeyId`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1)): This implementation guidance recommends validating `$.KmsKeyId`, the AWS KMS key that encrypts your data automation project at rest, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a data automation project from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-data-automation:ListDataAutomationProjects` with `$.projectStageFilter`; check `$.projects[*].projectArn`, `$.projects[*].projectStage`
2. Call `bedrock-data-automation:GetDataAutomationProject` with `$.projectArn`, `$.projectStage`; check `$.project.kmsKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1)): This implementation guidance recommends reading `$.project.kmsKeyId`, the AWS KMS key that encrypts your data automation project, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging data automation projects whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::DataAutomationProject`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent a data automation project that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.4

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::DataAutomationProject`: `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2)): This implementation guidance recommends reading `$.tags[*].key` on each data automation project and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each data automation project to an accountable owner and the business function it supports.

### Implementation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateDataAutomationProject` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:data-automation-project/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:data-automation-project/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2)

**Scoping** (for [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2)): This implementation guidance recommends restricting `bedrock:CreateDataAutomationProject` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a data automation project without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

---

## Appendix

### Resources

#### Blueprint

*CONFIGURATION*

A blueprint defines how Amazon Bedrock Data Automation extracts and shapes information from unstructured files. It lists the fields to return, their data types, and natural-language instructions for normalization, transformation, and validation.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:blueprint/${BlueprintId}`
- CloudFormation: `AWS::Bedrock::Blueprint`
- AWS Config: `AWS::Bedrock::Blueprint`
- 10 operations, 5 threats, 2 mitigations

#### BlueprintOptimizationInvocation

*JOB_OR_WORKFLOW*

A blueprint optimization invocation is an asynchronous job that improves the extraction accuracy of an Amazon Bedrock Data Automation document blueprint. You supply a small set of representative sample documents, stored in Amazon S3, along with the correct value expected for each field. The job compares those expected values with the service's own extraction results and iteratively refines the natural language instructions for each field.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:blueprint-optimization-invocation/${ResourceId}`
- 5 operations, 3 threats, 2 mitigations

#### DataAutomationLibrary

*CONFIGURATION*

A Data Automation Library is a reusable container of domain-specific knowledge for Amazon Bedrock Data Automation. It holds custom vocabulary lists, organized by language, containing terms such as brand names, acronyms, proper nouns, and industry jargon.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:data-automation-library/${DataAutomationLibraryId}`
- CloudFormation: `AWS::Bedrock::DataAutomationLibrary`
- 10 operations, 5 threats, 2 mitigations

#### DataAutomationLibraryIngestionJob

*JOB_OR_WORKFLOW*

A Data Automation Library ingestion job is an asynchronous task that adds, replaces, or removes custom vocabulary entries in a library. It helps improve speech recognition of domain-specific terms, such as brand names and acronyms, in audio and video content. Projects linked to the library apply the updated terms to later processing without per-job configuration.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:data-automation-library-ingestion-job/${IngestionJobId}`
- CloudFormation: `AWS::Bedrock::DataAutomationLibraryIngestionJob`
- 6 operations, 1 threats, 1 mitigations

#### DataAutomationProject

*CONFIGURATION*

A Data Automation project stores the settings that Amazon Bedrock Data Automation uses to extract insights from documents, images, audio, and video. Applications reference a project when they submit files, so each file is processed with the same output choices.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:data-automation-project/${ProjectId}`
- CloudFormation: `AWS::Bedrock::DataAutomationProject`
- AWS Config: `AWS::Bedrock::DataAutomationProject`
- 8 operations, 5 threats, 2 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `CopyBlueprintStage` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint) |  |
| `CreateBlueprint` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint) | [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2), [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1), [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2) |
| `CreateBlueprintVersion` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint) |  |
| `CreateDataAutomationLibrary` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibrary](#dataautomationlibrary) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2) |
| `CreateDataAutomationProject` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationProject](#dataautomationproject) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2) |
| `DeleteBlueprint` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint) |  |
| `DeleteDataAutomationLibrary` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibrary](#dataautomationlibrary) |  |
| `DeleteDataAutomationProject` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationProject](#dataautomationproject) |  |
| `GetBlueprint` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint) | [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1), [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2), [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1) |
| `GetBlueprintOptimizationStatus` | DOCUMENTATION, DATA_PERIMETER | [BlueprintOptimizationInvocation](#blueprintoptimizationinvocation) |  |
| `GetDataAutomationLibrary` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibrary](#dataautomationlibrary) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1) |
| `GetDataAutomationLibraryEntity` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibrary](#dataautomationlibrary) | [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1) |
| `GetDataAutomationLibraryIngestionJob` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibraryIngestionJob](#dataautomationlibraryingestionjob) |  |
| `GetDataAutomationProject` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationProject](#dataautomationproject) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1) |
| `InvokeBlueprintOptimizationAsync` | DOCUMENTATION, DATA_PERIMETER | [BlueprintOptimizationInvocation](#blueprintoptimizationinvocation) | [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#mitigationbedrock-data-automationblueprintoptimizationinvocation1), [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2) |
| `InvokeDataAutomationLibraryIngestionJob` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibraryIngestionJob](#dataautomationlibraryingestionjob) | [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1), [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1) |
| `ListBlueprints` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint) |  |
| `ListDataAutomationLibraries` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibrary](#dataautomationlibrary) |  |
| `ListDataAutomationLibraryEntities` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibrary](#dataautomationlibrary) |  |
| `ListDataAutomationLibraryIngestionJobs` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibraryIngestionJob](#dataautomationlibraryingestionjob) |  |
| `ListDataAutomationProjects` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationProject](#dataautomationproject) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint), [BlueprintOptimizationInvocation](#blueprintoptimizationinvocation), [DataAutomationLibrary](#dataautomationlibrary), [DataAutomationLibraryIngestionJob](#dataautomationlibraryingestionjob), [DataAutomationProject](#dataautomationproject) | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2), [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2) |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint), [BlueprintOptimizationInvocation](#blueprintoptimizationinvocation), [DataAutomationLibrary](#dataautomationlibrary), [DataAutomationLibraryIngestionJob](#dataautomationlibraryingestionjob), [DataAutomationProject](#dataautomationproject) | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2), [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint), [BlueprintOptimizationInvocation](#blueprintoptimizationinvocation), [DataAutomationLibrary](#dataautomationlibrary), [DataAutomationLibraryIngestionJob](#dataautomationlibraryingestionjob), [DataAutomationProject](#dataautomationproject) | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2), [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2) |
| `UpdateBlueprint` | DOCUMENTATION, DATA_PERIMETER | [Blueprint](#blueprint) | [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1), [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1) |
| `UpdateDataAutomationLibrary` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationLibrary](#dataautomationlibrary) |  |
| `UpdateDataAutomationProject` | DOCUMENTATION, DATA_PERIMETER | [DataAutomationProject](#dataautomationproject) | [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1) |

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
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.BEDROCK-DATA-AUTOMATION.2](#mitigationbedrock-data-automation2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | — |  |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.1](#mitigationbedrock-data-automationblueprint1), [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#mitigationbedrock-data-automationblueprintoptimizationinvocation1), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#mitigationbedrock-data-automationdataautomationlibrary1), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#mitigationbedrock-data-automationdataautomationproject1) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | — |  |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.BEDROCK-DATA-AUTOMATION.1](#mitigationbedrock-data-automation1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.BEDROCK-DATA-AUTOMATION.Blueprint.2](#mitigationbedrock-data-automationblueprint2), [Mitigation.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#mitigationbedrock-data-automationblueprintoptimizationinvocation2), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#mitigationbedrock-data-automationdataautomationlibrary2), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#mitigationbedrock-data-automationdataautomationlibraryingestionjob1), [Mitigation.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#mitigationbedrock-data-automationdataautomationproject2) |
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
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.BEDROCK-DATA-AUTOMATION.1](#threatbedrock-data-automation1), [Threat.BEDROCK-DATA-AUTOMATION.2](#threatbedrock-data-automation2), [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.3](#threatbedrock-data-automationblueprint3), [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.4](#threatbedrock-data-automationblueprint4), [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.5](#threatbedrock-data-automationblueprint5), [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.3](#threatbedrock-data-automationblueprintoptimizationinvocation3), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.3](#threatbedrock-data-automationdataautomationlibrary3), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.4](#threatbedrock-data-automationdataautomationlibrary4), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.5](#threatbedrock-data-automationdataautomationlibrary5), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.3](#threatbedrock-data-automationdataautomationproject3), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.4](#threatbedrock-data-automationdataautomationproject4), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.5](#threatbedrock-data-automationdataautomationproject5) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.1](#threatbedrock-data-automationblueprint1), [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.1](#threatbedrock-data-automationblueprintoptimizationinvocation1), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#threatbedrock-data-automationdataautomationlibrary1), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.1](#threatbedrock-data-automationdataautomationproject1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.BEDROCK-DATA-AUTOMATION.1](#threatbedrock-data-automation1), [Threat.BEDROCK-DATA-AUTOMATION.2](#threatbedrock-data-automation2), [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.4](#threatbedrock-data-automationblueprint4), [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.5](#threatbedrock-data-automationblueprint5), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.4](#threatbedrock-data-automationdataautomationlibrary4), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.5](#threatbedrock-data-automationdataautomationlibrary5), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.4](#threatbedrock-data-automationdataautomationproject4), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.5](#threatbedrock-data-automationdataautomationproject5) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.2](#threatbedrock-data-automationblueprint2), [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.3](#threatbedrock-data-automationblueprint3), [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.2](#threatbedrock-data-automationblueprintoptimizationinvocation2), [Threat.BEDROCK-DATA-AUTOMATION.BlueprintOptimizationInvocation.3](#threatbedrock-data-automationblueprintoptimizationinvocation3), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.2](#threatbedrock-data-automationdataautomationlibrary2), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.3](#threatbedrock-data-automationdataautomationlibrary3), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibraryIngestionJob.1](#threatbedrock-data-automationdataautomationlibraryingestionjob1), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.2](#threatbedrock-data-automationdataautomationproject2), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationProject.3](#threatbedrock-data-automationdataautomationproject3) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.BEDROCK-DATA-AUTOMATION.Blueprint.1](#threatbedrock-data-automationblueprint1), [Threat.BEDROCK-DATA-AUTOMATION.DataAutomationLibrary.1](#threatbedrock-data-automationdataautomationlibrary1) |
