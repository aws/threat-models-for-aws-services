# Amazon Textract (textract) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Textract is a machine learning service that extracts printed text, handwriting, forms, tables, and layout information from scanned documents and images. It goes beyond basic optical character recognition by identifying relationships between fields and values. Each extracted element is returned with its page location and a confidence score to support downstream decisions.

40 threats and 20 mitigations across 10 resource types and 38 API operations. 6 of 38 mitigation goals are covered, implemented by 32 implementations.

Source service model: [textract](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/textract/service/2018-06-27/textract-2018-06-27.json)

---

## Threat Summary

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.TEXTRACT.AdapterVersion.1](#threattextractadapterversion1) | IAM principal, with IAM permissions to create an Amazon Textract adapter version, can encrypt the training data and training output with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.TEXTRACT.AdapterVersion.1](#mitigationtextractadapterversion1) |
| [Threat.TEXTRACT.Blueprint.1](#threattextractblueprint1) | IAM principal, with IAM permissions to create or modify an Amazon Textract blueprint, can encrypt the stored blueprint schema with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1) |
| [Threat.TEXTRACT.DocumentAnalysis.1](#threattextractdocumentanalysis1) | IAM principal, with IAM permissions to create an Amazon Textract document analysis, can encrypt the inference results with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2) |
| [Threat.TEXTRACT.DocumentInsight.1](#threattextractdocumentinsight1) | IAM principal, with IAM permissions to create an Amazon Textract document insight, can encrypt the output objects written to Amazon S3 and the stored intermediate data with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.TEXTRACT.DocumentInsight.1](#mitigationtextractdocumentinsight1) |
| [Threat.TEXTRACT.DocumentTextDetection.1](#threattextractdocumenttextdetection1) | IAM principal, with IAM permissions to create an Amazon Textract document text detection, can encrypt the detected text in the inference output with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2) |
| [Threat.TEXTRACT.ExpenseAnalysis.1](#threattextractexpenseanalysis1) | IAM principal, with IAM permissions to create an Amazon Textract document's expense analysis, can encrypt the extracted invoice and receipt data in the output with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2) |
| [Threat.TEXTRACT.LendingAnalysis.1](#threattextractlendinganalysis1) | IAM principal, with IAM permissions to create an Amazon Textract document's lending analysis, can encrypt the lending analysis inference results and split documents with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2) |
| [Threat.TEXTRACT.Project.1](#threattextractproject1) | IAM principal, with IAM permissions to create or modify an Amazon Textract project, can encrypt the project's stored data with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.TEXTRACT.1](#threattextract1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Textract service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.3](#mitigationtextract3) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.TEXTRACT.DocumentAnalysis.4](#threattextractdocumentanalysis4) | Untrusted IAM principal, that has been granted access to my Amazon Textract document analysis's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.TEXTRACT.DocumentAnalysis.1](#mitigationtextractdocumentanalysis1) |
| [Threat.TEXTRACT.DocumentTextDetection.4](#threattextractdocumenttextdetection4) | Untrusted IAM principal, that has been granted access to my Amazon Textract document text detection's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.TEXTRACT.DocumentTextDetection.1](#mitigationtextractdocumenttextdetection1) |
| [Threat.TEXTRACT.ExpenseAnalysis.4](#threattextractexpenseanalysis4) | Untrusted IAM principal, that has been granted access to my Amazon Textract document's expense analysis's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.TEXTRACT.ExpenseAnalysis.1](#mitigationtextractexpenseanalysis1) |
| [Threat.TEXTRACT.LendingAnalysis.4](#threattextractlendinganalysis4) | Untrusted IAM principal, that has been granted access to my Amazon Textract document's lending analysis's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.TEXTRACT.LendingAnalysis.1](#mitigationtextractlendinganalysis1) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.TEXTRACT.AdapterVersion.3](#threattextractadapterversion3) | IAM principal, with IAM permissions to create an Amazon Textract adapter version, can encrypt its training data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.AdapterVersion.1](#mitigationtextractadapterversion1) |
| [Threat.TEXTRACT.Blueprint.3](#threattextractblueprint3) | IAM principal, with IAM permissions to create or modify an Amazon Textract blueprint, can encrypt the blueprint with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1) |
| [Threat.TEXTRACT.DocumentAnalysis.2](#threattextractdocumentanalysis2) | IAM principal, with IAM permissions to create an Amazon Textract document analysis, can encrypt its output with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2) |
| [Threat.TEXTRACT.DocumentInsight.3](#threattextractdocumentinsight3) | IAM principal, with IAM permissions to create an Amazon Textract document insight, can encrypt its stored data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.DocumentInsight.1](#mitigationtextractdocumentinsight1) |
| [Threat.TEXTRACT.DocumentTextDetection.2](#threattextractdocumenttextdetection2) | IAM principal, with IAM permissions to create an Amazon Textract document text detection, can encrypt its inference output with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2) |
| [Threat.TEXTRACT.ExpenseAnalysis.2](#threattextractexpenseanalysis2) | IAM principal, with IAM permissions to create an Amazon Textract document's expense analysis, can encrypt its output with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2) |
| [Threat.TEXTRACT.LendingAnalysis.2](#threattextractlendinganalysis2) | IAM principal, with IAM permissions to create an Amazon Textract document's lending analysis, can encrypt its output with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2) |
| [Threat.TEXTRACT.Project.3](#threattextractproject3) | IAM principal, with IAM permissions to create or modify an Amazon Textract project, can encrypt its stored data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.TEXTRACT.Adapter.1](#threattextractadapter1) | IAM principal, with IAM permissions to create or modify an Amazon Textract adapter, can configure the adapter without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1) |
| [Threat.TEXTRACT.AdapterVersion.2](#threattextractadapterversion2) | IAM principal, with IAM permissions to create or modify an Amazon Textract adapter version, can configure the adapter version without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2) |
| [Threat.TEXTRACT.Blueprint.2](#threattextractblueprint2) | IAM principal, with IAM permissions to create or modify an Amazon Textract blueprint, can configure the blueprint without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2) |
| [Threat.TEXTRACT.DocumentInsight.2](#threattextractdocumentinsight2) | IAM principal, with IAM permissions to create or modify an Amazon Textract document insight, can configure the document insight without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.DocumentInsight.2](#mitigationtextractdocumentinsight2) |
| [Threat.TEXTRACT.Project.2](#threattextractproject2) | IAM principal, with IAM permissions to create or modify an Amazon Textract project, can configure the project without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.TEXTRACT.3](#threattextract3) | IAM principal, with IAM permissions on untrusted Amazon Textract resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.2](#mitigationtextract2) |

### [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.TEXTRACT.Blueprint.5](#threattextractblueprint5) | IAM principal, with unintended IAM permissions to read the extraction schema from an Amazon Textract blueprint that has been encrypted with an AWS owned KMS key, can read the extraction schema in the Amazon Textract blueprint. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1) |
| [Threat.TEXTRACT.DocumentAnalysis.5](#threattextractdocumentanalysis5) | IAM principal, with unintended IAM permissions to read the extracted text, form key-value pairs, tables, and query answers from an Amazon Textract document analysis's output that has been encrypted with an AWS owned KMS key, can read the extracted text, form key-value pairs, tables, and query answers in the output. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2) |
| [Threat.TEXTRACT.DocumentTextDetection.5](#threattextractdocumenttextdetection5) | IAM principal, with unintended IAM permissions to read the detected text from an Amazon Textract document text detection's inference output that has been encrypted with an AWS owned KMS key, can read the detected text in the inference output. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2) |
| [Threat.TEXTRACT.ExpenseAnalysis.5](#threattextractexpenseanalysis5) | IAM principal, with unintended IAM permissions to read extracted invoice and receipt data from an Amazon Textract document's expense analysis's output that has been encrypted with an AWS owned KMS key, can read extracted invoice and receipt data in the output. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2) |
| [Threat.TEXTRACT.LendingAnalysis.5](#threattextractlendinganalysis5) | IAM principal, with unintended IAM permissions to read page classification and extraction results from an Amazon Textract document's lending analysis's output that has been encrypted with an AWS owned KMS key, can read page classification and extraction results in the output. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2) |
| [Threat.TEXTRACT.Project.5](#threattextractproject5) | IAM principal, with unintended IAM permissions to read the document analysis configuration from an Amazon Textract project that has been encrypted with an AWS owned KMS key, can read the document analysis configuration in the project. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.TEXTRACT.Blueprint.4](#threattextractblueprint4) | IAM principal, with unintended IAM permissions to read the extraction schema from an Amazon Textract blueprint that does not use a KMS customer managed key for encryption at rest, can read the extraction schema in the blueprint. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1) |
| [Threat.TEXTRACT.DocumentAnalysis.3](#threattextractdocumentanalysis3) | IAM principal, with unintended IAM permissions to read extracted text and data from an Amazon Textract document analysis's output that does not use a KMS customer managed key for encryption at rest, can read extracted text and data in the output. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2) |
| [Threat.TEXTRACT.DocumentTextDetection.3](#threattextractdocumenttextdetection3) | IAM principal, with unintended IAM permissions to read the detected printed and handwritten text from an Amazon Textract document text detection's inference output that does not use a KMS customer managed key for encryption at rest, can read the detected printed and handwritten text in the inference output. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2) |
| [Threat.TEXTRACT.ExpenseAnalysis.3](#threattextractexpenseanalysis3) | IAM principal, with unintended IAM permissions to read extracted invoice and receipt data from an Amazon Textract document's expense analysis's output that does not use a KMS customer managed key for encryption at rest, can read the extracted invoice and receipt data in the output. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2) |
| [Threat.TEXTRACT.LendingAnalysis.3](#threattextractlendinganalysis3) | IAM principal, with unintended IAM permissions to read page classifications and extracted lending fields from an Amazon Textract document's lending analysis's output that does not use a KMS customer managed key for encryption at rest, can read page classifications and extracted lending fields in the output. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2) |
| [Threat.TEXTRACT.Project.4](#threattextractproject4) | IAM principal, with unintended IAM permissions to read the document analysis configuration from an Amazon Textract project that does not use a KMS customer managed key for encryption at rest, can read the document analysis configuration in the project. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1) |

### [Ungoverned AI data processing without opt-out policy](../potential-threats.md#ungoverned-ai-data-processing-without-opt-out-policy)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.TEXTRACT.2](#threattextract2) | IAM principal, with IAM permissions to use Amazon Textract, can store or process sensitive documents and images using the service, while allowing that sensitive content to be further processed or used for service improvement, where that further processing and use is not governed by your controls over the data. | [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.TEXTRACT.1](#mitigationtextract1) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.TEXTRACT.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Textract service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.3](#mitigationtextract3)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Textract is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make Amazon Textract API calls with its own credentials. That access enables transfer of data from your VPC to Amazon Textract resources in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:AnalyzeDocument` | `$.Document.Bytes`, `$.QueriesConfig.Queries[*].Text` |
| `textract:CreateBlueprint` | `$.Schema` |
| `textract:GetBlueprint` | `$.BlueprintArn` |
| `textract:GetDocumentAnalysis` | `$.JobId` |

### Threat.TEXTRACT.2

IAM principal, with IAM permissions to use Amazon Textract, can store or process sensitive documents and images using the service, while allowing that sensitive content to be further processed or used for service improvement, where that further processing and use is not governed by your controls over the data.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.TEXTRACT.1](#mitigationtextract1)

**Scoping** (for [Ungoverned AI data processing without opt-out policy](../potential-threats.md#ungoverned-ai-data-processing-without-opt-out-policy)): An IAM principal can submit sensitive documents and images to Amazon Textract by calling operations such as `AnalyzeDocument`, `AnalyzeID` and `StartDocumentAnalysis`. When your account is not opted out, AWS may further process or use that content for service improvement, beyond your retention and deletion controls.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:AnalyzeDocument` | `$.Document.Bytes`, `$.Document.S3Object.Bucket`, `$.Document.S3Object.Name` |
| `textract:AnalyzeExpense` | `$.Document.Bytes`, `$.Document.S3Object.Bucket`, `$.Document.S3Object.Name` |
| `textract:AnalyzeID` | `$.DocumentPages[*].Bytes`, `$.DocumentPages[*].S3Object.Bucket`, `$.DocumentPages[*].S3Object.Name` |
| `textract:DetectDocumentText` | `$.Document.Bytes`, `$.Document.S3Object.Bucket`, `$.Document.S3Object.Name` |
| `textract:StartDocumentAnalysis` | `$.DocumentLocation.S3Object.Bucket`, `$.DocumentLocation.S3Object.Name` |
| `textract:StartDocumentInsights` | `$.InputConfiguration.S3Uri` |
| `textract:StartDocumentTextDetection` | `$.DocumentLocation.S3Object.Bucket`, `$.DocumentLocation.S3Object.Name` |
| `textract:StartExpenseAnalysis` | `$.DocumentLocation.S3Object.Bucket`, `$.DocumentLocation.S3Object.Name` |
| `textract:StartLendingAnalysis` | `$.DocumentLocation.S3Object.Bucket`, `$.DocumentLocation.S3Object.Name` |

### Threat.TEXTRACT.3

IAM principal, with IAM permissions on untrusted Amazon Textract resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.2](#mitigationtextract2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Textract API calls from your VPCs can target resources in another account. Using that account's credentials, an IAM principal on your network can send your documents to such a resource or receive extraction results from it.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:AnalyzeDocument` | `$.AdaptersConfig.Adapters[*].AdapterId`, `$.Document.Bytes` |
| `textract:GetBlueprint` | `$.BlueprintArn` |
| `textract:GetDocumentAnalysis` | `$.JobId` |
| `textract:StartDocumentInsights` | `$.Blueprints[*].BlueprintArn`, `$.OutputConfiguration.S3Uri`, `$.ProjectArn` |

### Threat.TEXTRACT.Adapter.1

IAM principal, with IAM permissions to create or modify an Amazon Textract adapter, can configure the adapter without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Textract adapter can omit the required tags, or remove them later through `UntagResource`. An Amazon Textract adapter left without those tags still customizes your Queries results and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateAdapter` | `$.Tags{key}` |
| `textract:UntagResource` | `$.TagKeys[*]` |

### Threat.TEXTRACT.AdapterVersion.1

IAM principal, with IAM permissions to create an Amazon Textract adapter version, can encrypt the training data and training output with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.TEXTRACT.AdapterVersion.1](#mitigationtextractadapterversion1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create an Amazon Textract adapter version chooses the KMS key that encrypts its training data and output by setting `$.KMSKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateAdapterVersion` | `$.KMSKeyId` |

### Threat.TEXTRACT.AdapterVersion.2

IAM principal, with IAM permissions to create or modify an Amazon Textract adapter version, can configure the adapter version without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Textract adapter version can omit the required tags, or remove them later through `UntagResource`. An adapter version left without those tags still customizes Queries in document analysis and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateAdapterVersion` | `$.Tags{key}` |
| `textract:UntagResource` | `$.TagKeys[*]` |

### Threat.TEXTRACT.AdapterVersion.3

IAM principal, with IAM permissions to create an Amazon Textract adapter version, can encrypt its training data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.AdapterVersion.1](#mitigationtextractadapterversion1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Textract adapter version chooses whether the AWS owned key protects its training data at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateAdapterVersion` | `$.KMSKeyId` |

### Threat.TEXTRACT.Blueprint.1

IAM principal, with IAM permissions to create or modify an Amazon Textract blueprint, can encrypt the stored blueprint schema with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your Amazon Textract blueprint chooses the KMS key that encrypts the stored blueprint schema by setting `$.EncryptionConfiguration.KmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave your blueprint schema unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateBlueprint` | `$.EncryptionConfiguration.KmsKeyId` |
| `textract:UpdateBlueprint` | `$.EncryptionConfiguration.KmsKeyId` |

### Threat.TEXTRACT.Blueprint.2

IAM principal, with IAM permissions to create or modify an Amazon Textract blueprint, can configure the blueprint without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Textract blueprint can omit the required tags, or remove them later through `UntagResource`. A blueprint left without those tags still guides extraction from your documents and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateBlueprint` | `$.Tags{key}` |
| `textract:UntagResource` | `$.TagKeys[*]` |

### Threat.TEXTRACT.Blueprint.3

IAM principal, with IAM permissions to create or modify an Amazon Textract blueprint, can encrypt the blueprint with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Textract blueprint chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateBlueprint` | `$.EncryptionConfiguration.KmsKeyId` |
| `textract:UpdateBlueprint` | `$.EncryptionConfiguration.KmsKeyId` |

### Threat.TEXTRACT.Blueprint.4

IAM principal, with unintended IAM permissions to read the extraction schema from an Amazon Textract blueprint that does not use a KMS customer managed key for encryption at rest, can read the extraction schema in the blueprint.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your blueprint, including its extraction schema, is encrypted under an AWS owned key that you cannot audit or disable. An IAM principal holding the permission to call `GetBlueprint` can read the extraction schema in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateBlueprint` | `$.EncryptionConfiguration.KmsKeyId` |
| `textract:GetBlueprint` | `$.BlueprintArn`, `$.BlueprintVersion` |
| `textract:UpdateBlueprint` | `$.EncryptionConfiguration.KmsKeyId` |

### Threat.TEXTRACT.Blueprint.5

IAM principal, with unintended IAM permissions to read the extraction schema from an Amazon Textract blueprint that has been encrypted with an AWS owned KMS key, can read the extraction schema in the Amazon Textract blueprint.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Textract blueprint's extraction schema is encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve it in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetBlueprint` | `$.BlueprintArn`, `$.BlueprintVersion` |

### Threat.TEXTRACT.DocumentAnalysis.1

IAM principal, with IAM permissions to create an Amazon Textract document analysis, can encrypt the inference results with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to start an Amazon Textract document analysis chooses the KMS key that encrypts its inference results by setting `$.KMSKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those inference results unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentAnalysis` | `$.KMSKeyId` |

### Threat.TEXTRACT.DocumentAnalysis.2

IAM principal, with IAM permissions to create an Amazon Textract document analysis, can encrypt its output with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Textract document analysis chooses whether the AWS owned key protects its output at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentAnalysis` | `$.KMSKeyId` |

### Threat.TEXTRACT.DocumentAnalysis.3

IAM principal, with unintended IAM permissions to read extracted text and data from an Amazon Textract document analysis's output that does not use a KMS customer managed key for encryption at rest, can read extracted text and data in the output.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your document analysis's output of extracted text and data can be encrypted under AWS owned or Amazon S3 managed keys you cannot audit or disable. An IAM principal holding the permission to call operations such as `GetDocumentAnalysis` and Amazon S3 `GetObject` can read that output in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetDocumentAnalysis` | `$.JobId` |
| `textract:StartDocumentAnalysis` | `$.KMSKeyId` |

### Threat.TEXTRACT.DocumentAnalysis.4

Untrusted IAM principal, that has been granted access to my Amazon Textract document analysis's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.TEXTRACT.DocumentAnalysis.1](#mitigationtextractdocumentanalysis1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Textract document analysis designates an optional IAM service role for Amazon SNS completion notifications through `$.NotificationChannel.RoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sts:AssumeRole` | `$.RoleArn` |
| `textract:StartDocumentAnalysis` | `$.NotificationChannel.RoleArn` |

### Threat.TEXTRACT.DocumentAnalysis.5

IAM principal, with unintended IAM permissions to read the extracted text, form key-value pairs, tables, and query answers from an Amazon Textract document analysis's output that has been encrypted with an AWS owned KMS key, can read the extracted text, form key-value pairs, tables, and query answers in the output.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Textract document analysis's internally stored output is encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve it in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetDocumentAnalysis` | `$.JobId` |

### Threat.TEXTRACT.DocumentInsight.1

IAM principal, with IAM permissions to create an Amazon Textract document insight, can encrypt the output objects written to Amazon S3 and the stored intermediate data with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.TEXTRACT.DocumentInsight.1](#mitigationtextractdocumentinsight1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to start an Amazon Textract document insight chooses the KMS key that encrypts its output and stored data by setting `$.EncryptionConfiguration.KmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentInsights` | `$.EncryptionConfiguration.KmsKeyId` |

### Threat.TEXTRACT.DocumentInsight.2

IAM principal, with IAM permissions to create or modify an Amazon Textract document insight, can configure the document insight without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.DocumentInsight.2](#mitigationtextractdocumentinsight2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Textract document insight can omit the required tags, or remove them through `UntagResource`. A document insight left without those tags still processes your input document and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentInsights` | `$.Tags{key}` |
| `textract:UntagResource` | `$.TagKeys[*]` |

### Threat.TEXTRACT.DocumentInsight.3

IAM principal, with IAM permissions to create an Amazon Textract document insight, can encrypt its stored data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.DocumentInsight.1](#mitigationtextractdocumentinsight1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Textract document insight chooses whether the AWS owned key protects its stored data at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentInsights` | `$.EncryptionConfiguration.KmsKeyId` |

### Threat.TEXTRACT.DocumentTextDetection.1

IAM principal, with IAM permissions to create an Amazon Textract document text detection, can encrypt the detected text in the inference output with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to start an Amazon Textract document text detection chooses the KMS key that encrypts the detected text in its inference output by setting `$.KMSKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that detected text unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentTextDetection` | `$.KMSKeyId` |

### Threat.TEXTRACT.DocumentTextDetection.2

IAM principal, with IAM permissions to create an Amazon Textract document text detection, can encrypt its inference output with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Textract document text detection chooses whether the AWS owned key protects its inference output at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentTextDetection` | `$.KMSKeyId` |

### Threat.TEXTRACT.DocumentTextDetection.3

IAM principal, with unintended IAM permissions to read the detected printed and handwritten text from an Amazon Textract document text detection's inference output that does not use a KMS customer managed key for encryption at rest, can read the detected printed and handwritten text in the inference output.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your document text detection's inference output can be encrypted under AWS owned keys or Amazon S3 managed keys (SSE-S3) that you cannot audit or disable. An IAM principal holding the permission to call operations such as `GetDocumentTextDetection` and Amazon S3 `GetObject` can read that inference output in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetDocumentTextDetection` | `$.JobId` |
| `textract:StartDocumentTextDetection` | `$.KMSKeyId` |

### Threat.TEXTRACT.DocumentTextDetection.4

Untrusted IAM principal, that has been granted access to my Amazon Textract document text detection's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.TEXTRACT.DocumentTextDetection.1](#mitigationtextractdocumenttextdetection1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Textract document text detection designates an optional IAM service role for completion notifications through `$.NotificationChannel.RoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as publishing to your Amazon SNS topics.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sts:AssumeRole` | `$.RoleArn` |
| `textract:StartDocumentTextDetection` | `$.NotificationChannel.RoleArn` |

### Threat.TEXTRACT.DocumentTextDetection.5

IAM principal, with unintended IAM permissions to read the detected text from an Amazon Textract document text detection's inference output that has been encrypted with an AWS owned KMS key, can read the detected text in the inference output.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): Your Amazon Textract document text detection's inference output can be encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetDocumentTextDetection` | `$.JobId` |

### Threat.TEXTRACT.ExpenseAnalysis.1

IAM principal, with IAM permissions to create an Amazon Textract document's expense analysis, can encrypt the extracted invoice and receipt data in the output with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to start your document's expense analysis chooses the KMS key that encrypts its extracted invoice and receipt data by setting `$.KMSKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that extracted data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartExpenseAnalysis` | `$.KMSKeyId` |

### Threat.TEXTRACT.ExpenseAnalysis.2

IAM principal, with IAM permissions to create an Amazon Textract document's expense analysis, can encrypt its output with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Textract document's expense analysis chooses whether the AWS owned key protects its output at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartExpenseAnalysis` | `$.KMSKeyId` |

### Threat.TEXTRACT.ExpenseAnalysis.3

IAM principal, with unintended IAM permissions to read extracted invoice and receipt data from an Amazon Textract document's expense analysis's output that does not use a KMS customer managed key for encryption at rest, can read the extracted invoice and receipt data in the output.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your document's expense analysis's inference results can be encrypted under an AWS owned key or Amazon S3 managed keys that you cannot audit or disable. An IAM principal holding the permission to call `GetExpenseAnalysis` can read those results in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetExpenseAnalysis` | `$.JobId` |
| `textract:StartExpenseAnalysis` | `$.KMSKeyId` |

### Threat.TEXTRACT.ExpenseAnalysis.4

Untrusted IAM principal, that has been granted access to my Amazon Textract document's expense analysis's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.TEXTRACT.ExpenseAnalysis.1](#mitigationtextractexpenseanalysis1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Textract document's expense analysis designates an optional service role for Amazon SNS completion notifications through `$.NotificationChannel.RoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sts:AssumeRole` | `$.RoleArn` |
| `textract:StartExpenseAnalysis` | `$.NotificationChannel.RoleArn` |

### Threat.TEXTRACT.ExpenseAnalysis.5

IAM principal, with unintended IAM permissions to read extracted invoice and receipt data from an Amazon Textract document's expense analysis's output that has been encrypted with an AWS owned KMS key, can read extracted invoice and receipt data in the output.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): Your Amazon Textract document's expense analysis's output can be encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetExpenseAnalysis` | `$.JobId` |

### Threat.TEXTRACT.LendingAnalysis.1

IAM principal, with IAM permissions to create an Amazon Textract document's lending analysis, can encrypt the lending analysis inference results and split documents with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to start your document's lending analysis chooses the KMS key that encrypts the lending analysis output by setting `$.KMSKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that output unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartLendingAnalysis` | `$.KMSKeyId` |

### Threat.TEXTRACT.LendingAnalysis.2

IAM principal, with IAM permissions to create an Amazon Textract document's lending analysis, can encrypt its output with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Textract document's lending analysis chooses whether the AWS owned key protects its output at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:StartLendingAnalysis` | `$.KMSKeyId` |

### Threat.TEXTRACT.LendingAnalysis.3

IAM principal, with unintended IAM permissions to read page classifications and extracted lending fields from an Amazon Textract document's lending analysis's output that does not use a KMS customer managed key for encryption at rest, can read page classifications and extracted lending fields in the output.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your document's lending analysis's inference results can be encrypted under Amazon S3 managed keys or an AWS owned key, which you cannot audit or disable. An IAM principal holding the permission to call operations such as `GetLendingAnalysis` and `GetLendingAnalysisSummary` can read those results in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetLendingAnalysis` | `$.JobId` |
| `textract:GetLendingAnalysisSummary` | `$.JobId` |
| `textract:StartLendingAnalysis` | `$.KMSKeyId` |

### Threat.TEXTRACT.LendingAnalysis.4

Untrusted IAM principal, that has been granted access to my Amazon Textract document's lending analysis's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.TEXTRACT.LendingAnalysis.1](#mitigationtextractlendinganalysis1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Textract document's lending analysis designates an optional IAM service role for Amazon SNS notifications through `$.NotificationChannel.RoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sts:AssumeRole` | `$.RoleArn` |
| `textract:StartLendingAnalysis` | `$.NotificationChannel.RoleArn` |

### Threat.TEXTRACT.LendingAnalysis.5

IAM principal, with unintended IAM permissions to read page classification and extraction results from an Amazon Textract document's lending analysis's output that has been encrypted with an AWS owned KMS key, can read page classification and extraction results in the output.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): Your Amazon Textract document's lending analysis's page classification and extraction results can be encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetLendingAnalysis` | `$.JobId` |
| `textract:GetLendingAnalysisSummary` | `$.JobId` |

### Threat.TEXTRACT.Project.1

IAM principal, with IAM permissions to create or modify an Amazon Textract project, can encrypt the project's stored data with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your Amazon Textract project chooses the KMS key that encrypts the project's stored data by setting `$.EncryptionConfiguration.KmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that stored data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateProject` | `$.EncryptionConfiguration.KmsKeyId` |
| `textract:UpdateProject` | `$.EncryptionConfiguration.KmsKeyId` |

### Threat.TEXTRACT.Project.2

IAM principal, with IAM permissions to create or modify an Amazon Textract project, can configure the project without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Textract project can omit the required tags, or remove them later through `UntagResource`. An Amazon Textract project left without those tags still configures your analysis jobs and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateProject` | `$.Tags{key}` |
| `textract:UntagResource` | `$.TagKeys[*]` |

### Threat.TEXTRACT.Project.3

IAM principal, with IAM permissions to create or modify an Amazon Textract project, can encrypt its stored data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Textract project chooses whether the AWS owned key protects its stored data at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateProject` | `$.EncryptionConfiguration.KmsKeyId` |
| `textract:UpdateProject` | `$.EncryptionConfiguration.KmsKeyId` |

### Threat.TEXTRACT.Project.4

IAM principal, with unintended IAM permissions to read the document analysis configuration from an Amazon Textract project that does not use a KMS customer managed key for encryption at rest, can read the document analysis configuration in the project.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your project's stored document analysis configuration is encrypted under an AWS owned key that you cannot audit or disable. An IAM principal holding the permission to call `GetProject` can read that configuration in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:CreateProject` | `$.EncryptionConfiguration.KmsKeyId` |
| `textract:GetProject` | `$.ProjectArn` |
| `textract:UpdateProject` | `$.EncryptionConfiguration.KmsKeyId` |

### Threat.TEXTRACT.Project.5

IAM principal, with unintended IAM permissions to read the document analysis configuration from an Amazon Textract project that has been encrypted with an AWS owned KMS key, can read the document analysis configuration in the project.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Textract project's document analysis configuration is encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve it in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `textract:GetProject` | `$.ProjectArn` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.TEXTRACT.1

Amazon Textract should be covered by an AWS AI services opt-out policy

**Goal:** [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy)

**Addresses:** [Threat.TEXTRACT.2](#threattextract2)

**Implemented by:** [Implementation.TEXTRACT.1](#implementationtextract1), [Implementation.TEXTRACT.2](#implementationtextract2)

**Scoping** (for [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy)): By default, Amazon Textract may store your document and image inputs and use them to improve Amazon Textract and other Amazon AI technologies. Opting your accounts out helps keep your content from being used for service improvement or model training.

**Configure via**

| Operation | Parameters |
|---|---|
| `organizations:AttachPolicy` | `$.PolicyId`, `$.TargetId` |
| `organizations:CreatePolicy` | `$.Content`, `$.Type` |

**Verify via**

| Operation | Parameters |
|---|---|
| `organizations:DescribePolicy` | `$.PolicyId` |
| `organizations:ListPolicies` | `$.Filter` |

### Mitigation.TEXTRACT.2

Amazon Textract service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.TEXTRACT.3](#threattextract3)

**Implemented by:** [Implementation.TEXTRACT.3](#implementationtextract3), [Implementation.TEXTRACT.4](#implementationtextract4)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon Textract API calls from your VPCs can target resources in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.TEXTRACT.3

Amazon Textract service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.TEXTRACT.1](#threattextract1)

**Implemented by:** [Implementation.TEXTRACT.5](#implementationtextract5), [Implementation.TEXTRACT.6](#implementationtextract6)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon Textract API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.TEXTRACT.Adapter.1

An Amazon Textract adapter should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.TEXTRACT.Adapter.1](#threattextractadapter1)

**Implemented by:** [Implementation.TEXTRACT.Adapter.1](#implementationtextractadapter1), [Implementation.TEXTRACT.Adapter.2](#implementationtextractadapter2), [Implementation.TEXTRACT.Adapter.3](#implementationtextractadapter3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Textract adapter through the `$.Tags{key}` request parameter of `CreateAdapter`, the tag keys of a key-to-value map, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each adapter supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:CreateAdapter` | `$.Tags{key}` |
| `textract:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `textract:GetAdapter` | `$.AdapterId` |
| `textract:ListTagsForResource` | `$.ResourceARN` |

### Mitigation.TEXTRACT.AdapterVersion.1

An Amazon Textract adapter version's training data and training output should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.TEXTRACT.AdapterVersion.1](#threattextractadapterversion1), [Threat.TEXTRACT.AdapterVersion.3](#threattextractadapterversion3)

**Implemented by:** [Implementation.TEXTRACT.AdapterVersion.1](#implementationtextractadapterversion1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): When you create an Amazon Textract adapter version, you can specify the AWS KMS key that encrypts its training data and training output. Using a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:CreateAdapterVersion` | `$.KMSKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `textract:GetAdapterVersion` | `$.AdapterId`, `$.AdapterVersion` |

### Mitigation.TEXTRACT.AdapterVersion.2

An Amazon Textract adapter version should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.TEXTRACT.AdapterVersion.2](#threattextractadapterversion2)

**Implemented by:** [Implementation.TEXTRACT.AdapterVersion.2](#implementationtextractadapterversion2), [Implementation.TEXTRACT.AdapterVersion.3](#implementationtextractadapterversion3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an adapter version through the `$.Tags{key}` keys of the `CreateAdapterVersion` tag map, or later through `TagResource`, separately from its parent adapter. Owner and purpose tags help track ownership and the business function each adapter version supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:CreateAdapterVersion` | `$.Tags{key}` |
| `textract:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `textract:GetAdapterVersion` | `$.AdapterId`, `$.AdapterVersion` |
| `textract:ListTagsForResource` | `$.ResourceARN` |

### Mitigation.TEXTRACT.Blueprint.1

An Amazon Textract blueprint should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.TEXTRACT.Blueprint.1](#threattextractblueprint1), [Threat.TEXTRACT.Blueprint.3](#threattextractblueprint3), [Threat.TEXTRACT.Blueprint.4](#threattextractblueprint4), [Threat.TEXTRACT.Blueprint.5](#threattextractblueprint5)

**Implemented by:** [Implementation.TEXTRACT.Blueprint.1](#implementationtextractblueprint1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Your Amazon Textract blueprint is encrypted at rest with an AWS owned key unless your `CreateBlueprint` or `UpdateBlueprint` request specifies a customer managed key. A numbered version keeps the key the blueprint had when the version was created. Using a customer managed key for encryption gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:CreateBlueprint` | `$.EncryptionConfiguration.KmsKeyId` |
| `textract:UpdateBlueprint` | `$.EncryptionConfiguration.KmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `textract:GetBlueprint` | `$.BlueprintArn`, `$.BlueprintVersion` |

### Mitigation.TEXTRACT.Blueprint.2

An Amazon Textract blueprint should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.TEXTRACT.Blueprint.2](#threattextractblueprint2)

**Implemented by:** [Implementation.TEXTRACT.Blueprint.2](#implementationtextractblueprint2), [Implementation.TEXTRACT.Blueprint.3](#implementationtextractblueprint3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your blueprint at creation through the `CreateBlueprint` request parameter `$.Tags{key}`, the tag keys of a key-to-value map, or later by calling `TagResource`. Owner and purpose tags help track ownership and the business function each blueprint supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:CreateBlueprint` | `$.Tags{key}` |
| `textract:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `textract:ListTagsForResource` | `$.ResourceARN` |

### Mitigation.TEXTRACT.DocumentAnalysis.1

An Amazon Textract document analysis's service role should be assumed only by Amazon Textract acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.TEXTRACT.DocumentAnalysis.4](#threattextractdocumentanalysis4)

**Implemented by:** [Implementation.TEXTRACT.DocumentAnalysis.1](#implementationtextractdocumentanalysis1), [Implementation.TEXTRACT.DocumentAnalysis.2](#implementationtextractdocumentanalysis2)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): When you start a document analysis, you can pass an IAM service role through the `$.NotificationChannel.RoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon Textract, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentAnalysis` | `$.NotificationChannel.RoleArn` |

### Mitigation.TEXTRACT.DocumentAnalysis.2

An Amazon Textract document analysis's output should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.TEXTRACT.DocumentAnalysis.1](#threattextractdocumentanalysis1), [Threat.TEXTRACT.DocumentAnalysis.2](#threattextractdocumentanalysis2), [Threat.TEXTRACT.DocumentAnalysis.3](#threattextractdocumentanalysis3), [Threat.TEXTRACT.DocumentAnalysis.5](#threattextractdocumentanalysis5)

**Implemented by:** [Implementation.TEXTRACT.DocumentAnalysis.3](#implementationtextractdocumentanalysis3)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.KMSKeyId` request parameter on `StartDocumentAnalysis` sets the AWS KMS key that encrypts your Amazon Textract document analysis's output. Encrypting that output with a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentAnalysis` | `$.KMSKeyId` |

### Mitigation.TEXTRACT.DocumentInsight.1

An Amazon Textract document insight's output and stored data should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.TEXTRACT.DocumentInsight.1](#threattextractdocumentinsight1), [Threat.TEXTRACT.DocumentInsight.3](#threattextractdocumentinsight3)

**Implemented by:** [Implementation.TEXTRACT.DocumentInsight.1](#implementationtextractdocumentinsight1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): An Amazon Textract document insight's output and stored data can be encrypted with an AWS KMS customer managed key set through the `$.EncryptionConfiguration.KmsKeyId` request parameter. Using a customer managed key gives you control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentInsights` | `$.EncryptionConfiguration.KmsKeyId` |

### Mitigation.TEXTRACT.DocumentInsight.2

An Amazon Textract document insight should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.TEXTRACT.DocumentInsight.2](#threattextractdocumentinsight2)

**Implemented by:** [Implementation.TEXTRACT.DocumentInsight.2](#implementationtextractdocumentinsight2)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a document insight through `$.Tags{key}`, the tag keys of a key-to-value map, on `StartDocumentInsights` or later through `TagResource`, separately from its project or blueprints. Owner and purpose tags help track ownership and the business function each document insight supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentInsights` | `$.Tags{key}` |
| `textract:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `textract:ListTagsForResource` | `$.ResourceARN` |

### Mitigation.TEXTRACT.DocumentTextDetection.1

An Amazon Textract document text detection's service role should be assumed only by Amazon Textract acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.TEXTRACT.DocumentTextDetection.4](#threattextractdocumenttextdetection4)

**Implemented by:** [Implementation.TEXTRACT.DocumentTextDetection.1](#implementationtextractdocumenttextdetection1), [Implementation.TEXTRACT.DocumentTextDetection.2](#implementationtextractdocumenttextdetection2)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You can pass a document text detection's service role through the `$.NotificationChannel.RoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon Textract, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentTextDetection` | `$.NotificationChannel.RoleArn` |

### Mitigation.TEXTRACT.DocumentTextDetection.2

An Amazon Textract document text detection's inference output should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.TEXTRACT.DocumentTextDetection.1](#threattextractdocumenttextdetection1), [Threat.TEXTRACT.DocumentTextDetection.2](#threattextractdocumenttextdetection2), [Threat.TEXTRACT.DocumentTextDetection.3](#threattextractdocumenttextdetection3), [Threat.TEXTRACT.DocumentTextDetection.5](#threattextractdocumenttextdetection5)

**Implemented by:** [Implementation.TEXTRACT.DocumentTextDetection.3](#implementationtextractdocumenttextdetection3)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.KMSKeyId` request parameter of `StartDocumentTextDetection` sets the AWS KMS key that Amazon Textract uses to encrypt your document text detection's inference output. Using a customer managed key for this encryption gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartDocumentTextDetection` | `$.KMSKeyId` |

### Mitigation.TEXTRACT.ExpenseAnalysis.1

An Amazon Textract document's expense analysis's service role should be assumed only by Amazon Textract acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.TEXTRACT.ExpenseAnalysis.4](#threattextractexpenseanalysis4)

**Implemented by:** [Implementation.TEXTRACT.ExpenseAnalysis.1](#implementationtextractexpenseanalysis1), [Implementation.TEXTRACT.ExpenseAnalysis.2](#implementationtextractexpenseanalysis2)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You can pass a service role to your document's expense analysis through the `$.NotificationChannel.RoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon Textract, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartExpenseAnalysis` | `$.NotificationChannel.RoleArn` |

### Mitigation.TEXTRACT.ExpenseAnalysis.2

An Amazon Textract document's expense analysis's output should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.TEXTRACT.ExpenseAnalysis.1](#threattextractexpenseanalysis1), [Threat.TEXTRACT.ExpenseAnalysis.2](#threattextractexpenseanalysis2), [Threat.TEXTRACT.ExpenseAnalysis.3](#threattextractexpenseanalysis3), [Threat.TEXTRACT.ExpenseAnalysis.5](#threattextractexpenseanalysis5)

**Implemented by:** [Implementation.TEXTRACT.ExpenseAnalysis.3](#implementationtextractexpenseanalysis3)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.KMSKeyId` request parameter on `StartExpenseAnalysis` names the AWS KMS key for server-side encryption (SSE-KMS) of the output of your document's expense analysis. Using a customer managed key for this encryption helps you control the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartExpenseAnalysis` | `$.KMSKeyId` |

### Mitigation.TEXTRACT.LendingAnalysis.1

An Amazon Textract document's lending analysis's service role should be assumed only by Amazon Textract acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.TEXTRACT.LendingAnalysis.4](#threattextractlendinganalysis4)

**Implemented by:** [Implementation.TEXTRACT.LendingAnalysis.1](#implementationtextractlendinganalysis1), [Implementation.TEXTRACT.LendingAnalysis.2](#implementationtextractlendinganalysis2)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You can pass an IAM service role for your document's lending analysis in the `$.NotificationChannel.RoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon Textract, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartLendingAnalysis` | `$.NotificationChannel.RoleArn` |

### Mitigation.TEXTRACT.LendingAnalysis.2

An Amazon Textract document's lending analysis's output should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.TEXTRACT.LendingAnalysis.1](#threattextractlendinganalysis1), [Threat.TEXTRACT.LendingAnalysis.2](#threattextractlendinganalysis2), [Threat.TEXTRACT.LendingAnalysis.3](#threattextractlendinganalysis3), [Threat.TEXTRACT.LendingAnalysis.5](#threattextractlendinganalysis5)

**Implemented by:** [Implementation.TEXTRACT.LendingAnalysis.3](#implementationtextractlendinganalysis3)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.KMSKeyId` request parameter on `StartLendingAnalysis` specifies the AWS KMS key that Amazon Textract uses for server-side encryption of your document's lending analysis's output. Encrypting that output with a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:StartLendingAnalysis` | `$.KMSKeyId` |

### Mitigation.TEXTRACT.Project.1

An Amazon Textract project should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.TEXTRACT.Project.1](#threattextractproject1), [Threat.TEXTRACT.Project.3](#threattextractproject3), [Threat.TEXTRACT.Project.4](#threattextractproject4), [Threat.TEXTRACT.Project.5](#threattextractproject5)

**Implemented by:** [Implementation.TEXTRACT.Project.1](#implementationtextractproject1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Your Amazon Textract project supports encryption with an AWS KMS customer managed key, set through the `$.EncryptionConfiguration.KmsKeyId` request parameter on `CreateProject` or `UpdateProject`. Using a customer managed key gives you control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:CreateProject` | `$.EncryptionConfiguration.KmsKeyId` |
| `textract:UpdateProject` | `$.EncryptionConfiguration.KmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `textract:GetProject` | `$.ProjectArn` |

### Mitigation.TEXTRACT.Project.2

An Amazon Textract project should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.TEXTRACT.Project.2](#threattextractproject2)

**Implemented by:** [Implementation.TEXTRACT.Project.2](#implementationtextractproject2), [Implementation.TEXTRACT.Project.3](#implementationtextractproject3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag your Amazon Textract project at creation through `$.Tags{key}`, the tag keys of a key-to-value map on `CreateProject`, or afterward through `TagResource`. Owner and purpose tags help track ownership and the business function each project supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `textract:CreateProject` | `$.Tags{key}` |
| `textract:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `textract:ListTagsForResource` | `$.ResourceARN` |

---

## Implementations

### Implementation.TEXTRACT.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `organizations:ListPolicies` with `$.Filter` = `AISERVICES_OPT_OUT_POLICY`; check `$.Policies[*].Id`
2. Call `organizations:DescribePolicy` with `$.PolicyId`; check `$.Policy.Content`
3. Call `organizations:ListTargetsForPolicy` with `$.PolicyId`; check `$.Targets[*].TargetId`, `$.Targets[*].Type`

**Implements:** [Mitigation.TEXTRACT.1](#mitigationtextract1)

**Scoping** (for [Mitigation.TEXTRACT.1](#mitigationtextract1)): This implementation guidance recommends checking `$.Policy.Content`, each AI services opt-out policy's text, for a `textract` or `default` service name key set to `optOut`. The check also reads `$.Targets[*].TargetId`, the root, organizational units, or accounts that each policy is attached to. Flagging the absence of such an attached policy helps you detect when AWS may store and use your Amazon Textract inputs for service improvement.

### Implementation.TEXTRACT.2

*Declarative policy — Preventive*

Governs the `AISERVICES_OPT_OUT_POLICY` declarative policy attributes below.

- `$.services.default.opt_out_policy`
- `$.services.textract.opt_out_policy`

**Implements:** [Mitigation.TEXTRACT.1](#mitigationtextract1)

**Scoping** (for [Mitigation.TEXTRACT.1](#mitigationtextract1)): This implementation guidance recommends setting `$.services.textract.opt_out_policy`, the Amazon Textract opt-out setting, to opt out in an AWS Organizations AI services opt-out policy. Opting out through `$.services.default.opt_out_policy`, the setting for all supported AI services, covers Amazon Textract unless a Textract-specific setting overrides it. Opting out helps keep your document and image inputs from being stored and used to improve Amazon Textract and other Amazon AI technologies.

### Implementation.TEXTRACT.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.TEXTRACT.2](#mitigationtextract2)

**Scoping** (for [Mitigation.TEXTRACT.2](#mitigationtextract2)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Textract API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon Textract resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.TEXTRACT.4

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `textract:AnalyzeDocument`
- `textract:GetBlueprint`
- `textract:GetDocumentAnalysis`
- `textract:StartDocumentInsights`

**Implements:** [Mitigation.TEXTRACT.2](#mitigationtextract2)

**Scoping** (for [Mitigation.TEXTRACT.2](#mitigationtextract2)): This implementation guidance recommends recording Amazon Textract API calls made through your VPC endpoints, which are logged with an `eventSource` of `textract.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.TEXTRACT.5

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.TEXTRACT.3](#mitigationtextract3)

**Scoping** (for [Mitigation.TEXTRACT.3](#mitigationtextract3)): This implementation guidance recommends governing Amazon Textract API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Textract API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.TEXTRACT.6

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `textract:AnalyzeDocument`
- `textract:CreateBlueprint`
- `textract:GetBlueprint`
- `textract:GetDocumentAnalysis`

**Implements:** [Mitigation.TEXTRACT.3](#mitigationtextract3)

**Scoping** (for [Mitigation.TEXTRACT.3](#mitigationtextract3)): This implementation guidance recommends recording Amazon Textract API calls made through your VPC endpoints, which are logged with an `eventSource` of `textract.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.TEXTRACT.Adapter.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Textract::Adapter`: `$.Tags[*].Key`

**Implements:** [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1)

**Scoping** (for [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Textract adapter that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.TEXTRACT.Adapter.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `textract:ListAdapters`; check `$.Adapters[*].AdapterId`
2. Call `textract:GetAdapter` with `$.AdapterId`; check `$.Tags{key}`

**Implements:** [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1)

**Scoping** (for [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1)): This implementation guidance recommends reading `$.Tags{key}` on each Amazon Textract adapter listed through `$.Adapters[*].AdapterId` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Textract adapter to an accountable owner and the business function it supports.

### Implementation.TEXTRACT.Adapter.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `textract:CreateAdapter` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:TagResource` | `arn:aws:textract:*:*:/adapters/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:UntagResource` | `arn:aws:textract:*:*:/adapters/*` | `aws:TagKeys` |

**Implements:** [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1)

**Scoping** (for [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1)): This implementation guidance recommends restricting `textract:CreateAdapter` and `textract:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Textract adapter without the owner and purpose tag keys, or removing them through `textract:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.TEXTRACT.AdapterVersion.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `textract:ListAdapterVersions`; check `$.AdapterVersions[*].AdapterId`, `$.AdapterVersions[*].AdapterVersion`
2. Call `textract:GetAdapterVersion` with `$.AdapterId`, `$.AdapterVersion`; check `$.KMSKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.TEXTRACT.AdapterVersion.1](#mitigationtextractadapterversion1)

**Scoping** (for [Mitigation.TEXTRACT.AdapterVersion.1](#mitigationtextractadapterversion1)): This implementation guidance recommends reading `$.KMSKeyId`, the key that encrypts the adapter version's training data and training output, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging adapter versions whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.TEXTRACT.AdapterVersion.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `textract:ListAdapterVersions`; check `$.AdapterVersions[*].AdapterId`, `$.AdapterVersions[*].AdapterVersion`
2. Call `textract:GetAdapterVersion` with `$.AdapterId`, `$.AdapterVersion`; check `$.Tags{key}`

**Implements:** [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2)

**Scoping** (for [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2)): This implementation guidance recommends reading `$.Tags{key}` on each adapter version listed through `$.AdapterVersions[*].AdapterId` and `$.AdapterVersions[*].AdapterVersion` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each adapter version to an accountable owner and the business function it supports.

### Implementation.TEXTRACT.AdapterVersion.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `textract:CreateAdapterVersion` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:TagResource` | `arn:aws:textract:*:*:/adapters/*/versions/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:UntagResource` | `arn:aws:textract:*:*:/adapters/*/versions/*` | `aws:TagKeys` |

**Implements:** [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2)

**Scoping** (for [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2)): This implementation guidance recommends restricting `textract:CreateAdapterVersion` and `textract:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Textract adapter version without the owner and purpose tag keys, or removing them through `textract:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.TEXTRACT.Blueprint.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `textract:ListBlueprints` with `$.ResourceOwner`; check `$.Blueprints[*].BlueprintArn`
2. Call `textract:ListBlueprints` with `$.BlueprintArn`; check `$.Blueprints[*].BlueprintVersion`
3. Call `textract:GetBlueprint` with `$.BlueprintArn`, `$.BlueprintVersion`; check `$.KmsKeyId`
4. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1)

**Scoping** (for [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1)): This implementation guidance recommends reading `$.KmsKeyId`, the KMS key that encrypts your blueprint at rest, as the current schema and each numbered version report it, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for each key. Flagging blueprints whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.TEXTRACT.Blueprint.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `textract:ListBlueprints`; check `$.Blueprints[*].BlueprintArn`
2. Call `textract:ListTagsForResource` with `$.ResourceARN`; check `$.Tags{key}`

**Implements:** [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2)

**Scoping** (for [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2)): This implementation guidance recommends reading `$.Tags{key}` on each Amazon Textract blueprint listed through `$.Blueprints[*].BlueprintArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Textract blueprint to an accountable owner and the business function it supports.

### Implementation.TEXTRACT.Blueprint.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `textract:CreateBlueprint` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:TagResource` | `arn:aws:textract:*:*:blueprint/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:UntagResource` | `arn:aws:textract:*:*:blueprint/*` | `aws:TagKeys` |

**Implements:** [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2)

**Scoping** (for [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2)): This implementation guidance recommends restricting `textract:CreateBlueprint` and `textract:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Textract blueprint without the owner and purpose tag keys, or removing them through `textract:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.TEXTRACT.DocumentAnalysis.1

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `textract.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.TEXTRACT.DocumentAnalysis.1](#mitigationtextractdocumentanalysis1)

**Scoping** (for [Mitigation.TEXTRACT.DocumentAnalysis.1](#mitigationtextractdocumentanalysis1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Textract document analysis's IAM service role, `$.NotificationChannel.RoleArn`, to the `textract.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Textract from assuming the role on behalf of Amazon Textract resources in accounts outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.TEXTRACT.DocumentAnalysis.2

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.TEXTRACT.DocumentAnalysis.1](#mitigationtextractdocumentanalysis1)

**Scoping** (for [Mitigation.TEXTRACT.DocumentAnalysis.1](#mitigationtextractdocumentanalysis1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Textract document analysis's service role, `$.NotificationChannel.RoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.TEXTRACT.DocumentAnalysis.3

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `textract:StartDocumentAnalysis` — `$.KMSKeyId`

**Implements:** [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2)

**Scoping** (for [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2)): This implementation guidance recommends recording `StartDocumentAnalysis` calls together with `$.KMSKeyId`, the key that encrypts the document analysis's output. Recording those calls helps you detect a document analysis started without a key in the request. Resolving the key that a request names shows whether it is a customer managed key in your account and whether its key material is imported or held in an external key store.

### Implementation.TEXTRACT.DocumentInsight.1

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `textract:StartDocumentInsights` — `$.EncryptionConfiguration.KmsKeyId`

**Implements:** [Mitigation.TEXTRACT.DocumentInsight.1](#mitigationtextractdocumentinsight1)

**Scoping** (for [Mitigation.TEXTRACT.DocumentInsight.1](#mitigationtextractdocumentinsight1)): This implementation guidance recommends recording `StartDocumentInsights` calls together with `$.EncryptionConfiguration.KmsKeyId`, the AWS KMS key that encrypts the document insight's output and stored data. Recording those calls helps you detect a document insight started without a key in the request. Resolving the key that a request names shows whether it is a customer managed key in your account and whether its key material is imported or held in an external key store.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record the calls it names. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.TEXTRACT.DocumentInsight.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `textract:StartDocumentInsights` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:TagResource` | `arn:aws:textract:*:*:job/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:UntagResource` | `arn:aws:textract:*:*:job/*` | `aws:TagKeys` |

**Implements:** [Mitigation.TEXTRACT.DocumentInsight.2](#mitigationtextractdocumentinsight2)

**Scoping** (for [Mitigation.TEXTRACT.DocumentInsight.2](#mitigationtextractdocumentinsight2)): This implementation guidance recommends restricting `textract:StartDocumentInsights` and `textract:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Textract document insight without the owner and purpose tag keys, or removing them through `textract:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.TEXTRACT.DocumentTextDetection.1

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `textract.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.TEXTRACT.DocumentTextDetection.1](#mitigationtextractdocumenttextdetection1)

**Scoping** (for [Mitigation.TEXTRACT.DocumentTextDetection.1](#mitigationtextractdocumenttextdetection1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Textract document text detection's IAM service role, `$.NotificationChannel.RoleArn`, to the `textract.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Textract from assuming the role on behalf of Amazon Textract resources in accounts outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.TEXTRACT.DocumentTextDetection.2

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.TEXTRACT.DocumentTextDetection.1](#mitigationtextractdocumenttextdetection1)

**Scoping** (for [Mitigation.TEXTRACT.DocumentTextDetection.1](#mitigationtextractdocumenttextdetection1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Textract document text detection's service role, `$.NotificationChannel.RoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.TEXTRACT.DocumentTextDetection.3

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `textract:StartDocumentTextDetection` — `$.KMSKeyId`

**Implements:** [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2)

**Scoping** (for [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2)): This implementation guidance recommends recording `StartDocumentTextDetection` calls together with `$.KMSKeyId`, the AWS KMS key that encrypts the document text detection's inference output. Recording those calls helps you detect a document text detection started without a key in the request. Resolving the key that a request names shows whether it is a customer managed key in your account and whether its key material is imported or held in an external key store.

### Implementation.TEXTRACT.ExpenseAnalysis.1

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `textract.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.TEXTRACT.ExpenseAnalysis.1](#mitigationtextractexpenseanalysis1)

**Scoping** (for [Mitigation.TEXTRACT.ExpenseAnalysis.1](#mitigationtextractexpenseanalysis1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Textract document's expense analysis's service role, `$.NotificationChannel.RoleArn`, to the `textract.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Textract from assuming the role on behalf of Amazon Textract resources in accounts outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.TEXTRACT.ExpenseAnalysis.2

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.TEXTRACT.ExpenseAnalysis.1](#mitigationtextractexpenseanalysis1)

**Scoping** (for [Mitigation.TEXTRACT.ExpenseAnalysis.1](#mitigationtextractexpenseanalysis1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Textract document's expense analysis's service role, `$.NotificationChannel.RoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.TEXTRACT.ExpenseAnalysis.3

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `textract:StartExpenseAnalysis` — `$.KMSKeyId`

**Implements:** [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2)

**Scoping** (for [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2)): This implementation guidance recommends recording `StartExpenseAnalysis` calls together with `$.KMSKeyId`, the key that encrypts the expense analysis's output. Recording those calls helps you detect an Amazon Textract document's expense analysis started without a key in the request. Resolving the key that a request names shows whether it is a customer managed key in your account and whether its key material is imported or held in an external key store.

### Implementation.TEXTRACT.LendingAnalysis.1

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `textract.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.TEXTRACT.LendingAnalysis.1](#mitigationtextractlendinganalysis1)

**Scoping** (for [Mitigation.TEXTRACT.LendingAnalysis.1](#mitigationtextractlendinganalysis1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Textract document's lending analysis's service role, `$.NotificationChannel.RoleArn`, to the `textract.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Textract from assuming the role on behalf of Amazon Textract resources in accounts outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.TEXTRACT.LendingAnalysis.2

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.TEXTRACT.LendingAnalysis.1](#mitigationtextractlendinganalysis1)

**Scoping** (for [Mitigation.TEXTRACT.LendingAnalysis.1](#mitigationtextractlendinganalysis1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your lending analysis's service role, `$.NotificationChannel.RoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.TEXTRACT.LendingAnalysis.3

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `textract:StartLendingAnalysis` — `$.KMSKeyId`

**Implements:** [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2)

**Scoping** (for [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2)): This implementation guidance recommends recording `StartLendingAnalysis` calls together with `$.KMSKeyId`, the AWS KMS key that encrypts the lending analysis's output. Recording those calls helps you detect an Amazon Textract document's lending analysis started without a key in the request. Resolving the key that a request names shows whether it is a customer managed key in your account and whether its key material is imported or held in an external key store.

### Implementation.TEXTRACT.Project.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `textract:ListProjects`; check `$.Projects[*].ProjectArn`
2. Call `textract:GetProject` with `$.ProjectArn`; check `$.EncryptionConfiguration.KmsKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1)

**Scoping** (for [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1)): This implementation guidance recommends reading `$.EncryptionConfiguration.KmsKeyId`, the AWS KMS key that encrypts your Amazon Textract project's stored data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging projects whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.TEXTRACT.Project.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `textract:ListProjects`; check `$.Projects[*].ProjectArn`
2. Call `textract:ListTagsForResource` with `$.ResourceARN`; check `$.Tags{key}`

**Implements:** [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2)

**Scoping** (for [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2)): This implementation guidance recommends reading `$.Tags{key}` on each Amazon Textract project listed through `$.Projects[*].ProjectArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Textract project to an accountable owner and the business function it supports.

### Implementation.TEXTRACT.Project.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `textract:CreateProject` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:TagResource` | `arn:aws:textract:*:*:project/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `textract:UntagResource` | `arn:aws:textract:*:*:project/*` | `aws:TagKeys` |

**Implements:** [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2)

**Scoping** (for [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2)): This implementation guidance recommends restricting `textract:CreateProject` and `textract:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Textract project without the owner and purpose tag keys, or removing them through `textract:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

---

## Appendix

### Resources

#### Adapter

*AI_RESOURCE*

An adapter customizes the pretrained Amazon Textract Queries feature for business-specific documents. It plugs into the underlying deep learning model and improves answer extraction on layouts the base model handles less accurately.

- IAM resource ARN: `arn:${Partition}:textract:${Region}:${Account}:/adapters/${AdapterId}`
- CloudFormation: `AWS::Textract::Adapter`
- 8 operations, 1 threats, 1 mitigations

#### AdapterVersion

*AI_RESOURCE*

An adapter version is a trained iteration of an Amazon Textract Custom Queries adapter. It tunes the pretrained Queries feature so extraction results better match your own business documents.

- IAM resource ARN: `arn:${Partition}:textract:${Region}:${Account}:/adapters/${AdapterId}/versions/${AdapterVersion}`
- 7 operations, 3 threats, 2 mitigations

#### Blueprint

*CONFIGURATION*

A blueprint is a reusable extraction schema for Amazon Textract Insights. It lists the fields to pull from one type of document, such as an invoice or a tax form. Each field carries a name, a data type, and a plain-language description that guides the model in locating and formatting the value.

- IAM resource ARN: `arn:${Partition}:textract:${Region}:${Account}:blueprint/${BlueprintId}`
- 9 operations, 5 threats, 2 mitigations

#### Document

*AI_RESOURCE*

A document in Amazon Textract is a single-page image or PDF that you submit for near real-time analysis. You provide it as inline image bytes or as a reference to an object in an Amazon S3 bucket in the same Region.

- 4 operations, 0 threats, 0 mitigations

#### DocumentAnalysis

*JOB_OR_WORKFLOW*

A document analysis is an asynchronous Amazon Textract job that examines a document stored in Amazon S3. It identifies text and the relationships among detected items, such as form key-value pairs, tables, selection elements, signatures, and layout elements. It can also answer natural-language questions about the document and apply custom adapters trained on your own samples.

- 2 operations, 5 threats, 2 mitigations

#### DocumentInsight

*JOB_OR_WORKFLOW*

A document insight is an asynchronous Amazon Textract analysis run that uses generative AI to turn a document into structured data. It helps automate document processing without building separate splitting, classification, and extraction steps.

- IAM resource ARN: `arn:${Partition}:textract:${Region}:${Account}:job/${JobId}`
- 5 operations, 3 threats, 2 mitigations

#### DocumentTextDetection

*JOB_OR_WORKFLOW*

Document text detection is an asynchronous Amazon Textract job that extracts printed and handwritten text from a document stored in Amazon S3. It is designed for multipage PDF and TIFF files, and it also accepts single-page JPEG, PNG, TIFF, and PDF documents.

- 2 operations, 5 threats, 2 mitigations

#### ExpenseAnalysis

*JOB_OR_WORKFLOW*

An expense analysis is an asynchronous Amazon Textract job that extracts structured data from invoices and receipts stored in Amazon S3. It processes multipage documents and single-page images, treating each page as a separate invoice or receipt.

- 2 operations, 5 threats, 2 mitigations

#### LendingAnalysis

*JOB_OR_WORKFLOW*

A lending analysis is an asynchronous Amazon Textract job that processes a mortgage loan package stored in Amazon S3. It splits the package into pages, classifies each page by document type, and routes each page to the matching extraction model.

- 3 operations, 5 threats, 2 mitigations

#### Project

*CONFIGURATION*

An Amazon Textract project stores the reusable configuration that Amazon Textract Insights applies when it analyzes documents. Every job that references a project uses the same settings, which helps keep processing consistent across a workload.

- IAM resource ARN: `arn:${Partition}:textract:${Region}:${Account}:project/${ProjectId}`
- 8 operations, 5 threats, 2 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AnalyzeDocument` | DOCUMENTATION, DATA_PERIMETER | [Document](#document) | [Mitigation.TEXTRACT.1](#mitigationtextract1), [Mitigation.TEXTRACT.2](#mitigationtextract2), [Mitigation.TEXTRACT.3](#mitigationtextract3) |
| `AnalyzeExpense` | DOCUMENTATION, DATA_PERIMETER | [Document](#document) | [Mitigation.TEXTRACT.1](#mitigationtextract1) |
| `AnalyzeID` | DOCUMENTATION, DATA_PERIMETER | [Document](#document) | [Mitigation.TEXTRACT.1](#mitigationtextract1) |
| `CreateAdapter` | DOCUMENTATION, DATA_PERIMETER | [Adapter](#adapter) | [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1) |
| `CreateAdapterVersion` | DOCUMENTATION, DATA_PERIMETER | [AdapterVersion](#adapterversion) | [Mitigation.TEXTRACT.AdapterVersion.1](#mitigationtextractadapterversion1), [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2) |
| `CreateBlueprint` | DOCUMENTATION | [Blueprint](#blueprint) | [Mitigation.TEXTRACT.3](#mitigationtextract3), [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1), [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2) |
| `CreateBlueprintVersion` | DOCUMENTATION | [Blueprint](#blueprint) |  |
| `CreateProject` | DOCUMENTATION | [Project](#project) | [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1), [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2) |
| `DeleteAdapter` | DOCUMENTATION, DATA_PERIMETER | [Adapter](#adapter) |  |
| `DeleteAdapterVersion` | DOCUMENTATION, DATA_PERIMETER | [AdapterVersion](#adapterversion) |  |
| `DeleteBlueprint` | DOCUMENTATION | [Blueprint](#blueprint) |  |
| `DeleteProject` | DOCUMENTATION | [Project](#project) |  |
| `DetectDocumentText` | DOCUMENTATION, DATA_PERIMETER | [Document](#document) | [Mitigation.TEXTRACT.1](#mitigationtextract1) |
| `GetAdapter` | DOCUMENTATION, DATA_PERIMETER | [Adapter](#adapter) | [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1) |
| `GetAdapterVersion` | DOCUMENTATION, DATA_PERIMETER | [AdapterVersion](#adapterversion) | [Mitigation.TEXTRACT.AdapterVersion.1](#mitigationtextractadapterversion1), [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2) |
| `GetBlueprint` | DOCUMENTATION | [Blueprint](#blueprint) | [Mitigation.TEXTRACT.2](#mitigationtextract2), [Mitigation.TEXTRACT.3](#mitigationtextract3), [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1) |
| `GetDocumentAnalysis` | DOCUMENTATION, DATA_PERIMETER | [DocumentAnalysis](#documentanalysis) | [Mitigation.TEXTRACT.2](#mitigationtextract2), [Mitigation.TEXTRACT.3](#mitigationtextract3), [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2) |
| `GetDocumentInsights` | DOCUMENTATION | [DocumentInsight](#documentinsight) |  |
| `GetDocumentTextDetection` | DOCUMENTATION, DATA_PERIMETER | [DocumentTextDetection](#documenttextdetection) | [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2) |
| `GetExpenseAnalysis` | DOCUMENTATION, DATA_PERIMETER | [ExpenseAnalysis](#expenseanalysis) | [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2) |
| `GetLendingAnalysis` | DOCUMENTATION, DATA_PERIMETER | [LendingAnalysis](#lendinganalysis) | [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2) |
| `GetLendingAnalysisSummary` | DOCUMENTATION, DATA_PERIMETER | [LendingAnalysis](#lendinganalysis) | [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2) |
| `GetProject` | DOCUMENTATION | [Project](#project) | [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1) |
| `ListAdapterVersions` | DOCUMENTATION, DATA_PERIMETER | [AdapterVersion](#adapterversion) |  |
| `ListAdapters` | DOCUMENTATION, DATA_PERIMETER | [Adapter](#adapter) |  |
| `ListBlueprints` | DOCUMENTATION | [Blueprint](#blueprint) |  |
| `ListProjects` | DOCUMENTATION | [Project](#project) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Adapter](#adapter), [AdapterVersion](#adapterversion), [Blueprint](#blueprint), [DocumentInsight](#documentinsight), [Project](#project) | [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1), [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2), [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2), [Mitigation.TEXTRACT.DocumentInsight.2](#mitigationtextractdocumentinsight2), [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2) |
| `StartDocumentAnalysis` | DOCUMENTATION, DATA_PERIMETER | [DocumentAnalysis](#documentanalysis) | [Mitigation.TEXTRACT.1](#mitigationtextract1), [Mitigation.TEXTRACT.DocumentAnalysis.1](#mitigationtextractdocumentanalysis1), [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2) |
| `StartDocumentInsights` | DOCUMENTATION | [DocumentInsight](#documentinsight) | [Mitigation.TEXTRACT.1](#mitigationtextract1), [Mitigation.TEXTRACT.2](#mitigationtextract2), [Mitigation.TEXTRACT.DocumentInsight.1](#mitigationtextractdocumentinsight1), [Mitigation.TEXTRACT.DocumentInsight.2](#mitigationtextractdocumentinsight2) |
| `StartDocumentTextDetection` | DOCUMENTATION, DATA_PERIMETER | [DocumentTextDetection](#documenttextdetection) | [Mitigation.TEXTRACT.1](#mitigationtextract1), [Mitigation.TEXTRACT.DocumentTextDetection.1](#mitigationtextractdocumenttextdetection1), [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2) |
| `StartExpenseAnalysis` | DOCUMENTATION, DATA_PERIMETER | [ExpenseAnalysis](#expenseanalysis) | [Mitigation.TEXTRACT.1](#mitigationtextract1), [Mitigation.TEXTRACT.ExpenseAnalysis.1](#mitigationtextractexpenseanalysis1), [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2) |
| `StartLendingAnalysis` | DOCUMENTATION, DATA_PERIMETER | [LendingAnalysis](#lendinganalysis) | [Mitigation.TEXTRACT.1](#mitigationtextract1), [Mitigation.TEXTRACT.LendingAnalysis.1](#mitigationtextractlendinganalysis1), [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2) |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Adapter](#adapter), [AdapterVersion](#adapterversion), [Blueprint](#blueprint), [DocumentInsight](#documentinsight), [Project](#project) | [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1), [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2), [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2), [Mitigation.TEXTRACT.DocumentInsight.2](#mitigationtextractdocumentinsight2), [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Adapter](#adapter), [AdapterVersion](#adapterversion), [Blueprint](#blueprint), [DocumentInsight](#documentinsight), [Project](#project) | [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1), [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2), [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2), [Mitigation.TEXTRACT.DocumentInsight.2](#mitigationtextractdocumentinsight2), [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2) |
| `UpdateAdapter` | DOCUMENTATION, DATA_PERIMETER | [Adapter](#adapter) |  |
| `UpdateBlueprint` | DOCUMENTATION | [Blueprint](#blueprint) | [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1) |
| `UpdateProject` | DOCUMENTATION | [Project](#project) | [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1) |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (6 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | yes | [Mitigation.TEXTRACT.1](#mitigationtextract1) |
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
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.TEXTRACT.3](#mitigationtextract3) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | — |  |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.TEXTRACT.AdapterVersion.1](#mitigationtextractadapterversion1), [Mitigation.TEXTRACT.Blueprint.1](#mitigationtextractblueprint1), [Mitigation.TEXTRACT.DocumentAnalysis.2](#mitigationtextractdocumentanalysis2), [Mitigation.TEXTRACT.DocumentInsight.1](#mitigationtextractdocumentinsight1), [Mitigation.TEXTRACT.DocumentTextDetection.2](#mitigationtextractdocumenttextdetection2), [Mitigation.TEXTRACT.ExpenseAnalysis.2](#mitigationtextractexpenseanalysis2), [Mitigation.TEXTRACT.LendingAnalysis.2](#mitigationtextractlendinganalysis2), [Mitigation.TEXTRACT.Project.1](#mitigationtextractproject1) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | — |  |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.TEXTRACT.2](#mitigationtextract2) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.TEXTRACT.Adapter.1](#mitigationtextractadapter1), [Mitigation.TEXTRACT.AdapterVersion.2](#mitigationtextractadapterversion2), [Mitigation.TEXTRACT.Blueprint.2](#mitigationtextractblueprint2), [Mitigation.TEXTRACT.DocumentInsight.2](#mitigationtextractdocumentinsight2), [Mitigation.TEXTRACT.Project.2](#mitigationtextractproject2) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.TEXTRACT.DocumentAnalysis.1](#mitigationtextractdocumentanalysis1), [Mitigation.TEXTRACT.DocumentTextDetection.1](#mitigationtextractdocumenttextdetection1), [Mitigation.TEXTRACT.ExpenseAnalysis.1](#mitigationtextractexpenseanalysis1), [Mitigation.TEXTRACT.LendingAnalysis.1](#mitigationtextractlendinganalysis1) |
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
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.TEXTRACT.1](#threattextract1), [Threat.TEXTRACT.2](#threattextract2), [Threat.TEXTRACT.3](#threattextract3), [Threat.TEXTRACT.Blueprint.3](#threattextractblueprint3), [Threat.TEXTRACT.Blueprint.4](#threattextractblueprint4), [Threat.TEXTRACT.Blueprint.5](#threattextractblueprint5), [Threat.TEXTRACT.DocumentAnalysis.2](#threattextractdocumentanalysis2), [Threat.TEXTRACT.DocumentAnalysis.3](#threattextractdocumentanalysis3), [Threat.TEXTRACT.DocumentAnalysis.5](#threattextractdocumentanalysis5), [Threat.TEXTRACT.DocumentInsight.3](#threattextractdocumentinsight3), [Threat.TEXTRACT.DocumentTextDetection.2](#threattextractdocumenttextdetection2), [Threat.TEXTRACT.DocumentTextDetection.3](#threattextractdocumenttextdetection3), [Threat.TEXTRACT.DocumentTextDetection.5](#threattextractdocumenttextdetection5), [Threat.TEXTRACT.ExpenseAnalysis.2](#threattextractexpenseanalysis2), [Threat.TEXTRACT.ExpenseAnalysis.3](#threattextractexpenseanalysis3), [Threat.TEXTRACT.ExpenseAnalysis.5](#threattextractexpenseanalysis5), [Threat.TEXTRACT.LendingAnalysis.2](#threattextractlendinganalysis2), [Threat.TEXTRACT.LendingAnalysis.3](#threattextractlendinganalysis3), [Threat.TEXTRACT.LendingAnalysis.5](#threattextractlendinganalysis5), [Threat.TEXTRACT.Project.3](#threattextractproject3), [Threat.TEXTRACT.Project.4](#threattextractproject4), [Threat.TEXTRACT.Project.5](#threattextractproject5) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.TEXTRACT.AdapterVersion.1](#threattextractadapterversion1), [Threat.TEXTRACT.Blueprint.1](#threattextractblueprint1), [Threat.TEXTRACT.DocumentAnalysis.1](#threattextractdocumentanalysis1), [Threat.TEXTRACT.DocumentInsight.1](#threattextractdocumentinsight1), [Threat.TEXTRACT.DocumentTextDetection.1](#threattextractdocumenttextdetection1), [Threat.TEXTRACT.ExpenseAnalysis.1](#threattextractexpenseanalysis1), [Threat.TEXTRACT.LendingAnalysis.1](#threattextractlendinganalysis1), [Threat.TEXTRACT.Project.1](#threattextractproject1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.TEXTRACT.1](#threattextract1), [Threat.TEXTRACT.3](#threattextract3), [Threat.TEXTRACT.Blueprint.4](#threattextractblueprint4), [Threat.TEXTRACT.Blueprint.5](#threattextractblueprint5), [Threat.TEXTRACT.DocumentAnalysis.3](#threattextractdocumentanalysis3), [Threat.TEXTRACT.DocumentAnalysis.5](#threattextractdocumentanalysis5), [Threat.TEXTRACT.DocumentTextDetection.3](#threattextractdocumenttextdetection3), [Threat.TEXTRACT.DocumentTextDetection.5](#threattextractdocumenttextdetection5), [Threat.TEXTRACT.ExpenseAnalysis.3](#threattextractexpenseanalysis3), [Threat.TEXTRACT.ExpenseAnalysis.5](#threattextractexpenseanalysis5), [Threat.TEXTRACT.LendingAnalysis.3](#threattextractlendinganalysis3), [Threat.TEXTRACT.LendingAnalysis.5](#threattextractlendinganalysis5), [Threat.TEXTRACT.Project.4](#threattextractproject4), [Threat.TEXTRACT.Project.5](#threattextractproject5) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.TEXTRACT.Adapter.1](#threattextractadapter1), [Threat.TEXTRACT.AdapterVersion.2](#threattextractadapterversion2), [Threat.TEXTRACT.AdapterVersion.3](#threattextractadapterversion3), [Threat.TEXTRACT.Blueprint.2](#threattextractblueprint2), [Threat.TEXTRACT.Blueprint.3](#threattextractblueprint3), [Threat.TEXTRACT.DocumentAnalysis.2](#threattextractdocumentanalysis2), [Threat.TEXTRACT.DocumentInsight.2](#threattextractdocumentinsight2), [Threat.TEXTRACT.DocumentInsight.3](#threattextractdocumentinsight3), [Threat.TEXTRACT.DocumentTextDetection.2](#threattextractdocumenttextdetection2), [Threat.TEXTRACT.ExpenseAnalysis.2](#threattextractexpenseanalysis2), [Threat.TEXTRACT.LendingAnalysis.2](#threattextractlendinganalysis2), [Threat.TEXTRACT.Project.2](#threattextractproject2), [Threat.TEXTRACT.Project.3](#threattextractproject3) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.TEXTRACT.Blueprint.1](#threattextractblueprint1) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.TEXTRACT.DocumentAnalysis.4](#threattextractdocumentanalysis4), [Threat.TEXTRACT.DocumentTextDetection.4](#threattextractdocumenttextdetection4), [Threat.TEXTRACT.ExpenseAnalysis.4](#threattextractexpenseanalysis4), [Threat.TEXTRACT.LendingAnalysis.4](#threattextractlendinganalysis4) |
