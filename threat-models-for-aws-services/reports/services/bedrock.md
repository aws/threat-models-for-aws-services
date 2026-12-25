# Amazon Bedrock (bedrock) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Bedrock is a fully managed, serverless service that provides access to foundation models from Amazon and leading AI companies. It helps you build and scale generative AI applications without provisioning or managing infrastructure.

71 threats and 54 mitigations across 27 resource types and 133 API operations. 13 of 38 mitigation goals are covered, implemented by 109 implementations.

Source service model: [bedrock](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/bedrock/service/2023-04-20/bedrock-2023-04-20.json)

---

## Threat Summary

### [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.MarketplaceModelEndpoint.7](#threatbedrockmarketplacemodelendpoint7) | Threat actor, with control of an Amazon Bedrock Marketplace model endpoint configured with overly permissive outbound security group rules, can use the Marketplace model endpoint to interact with ungoverned network destinations. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8) |
| [Threat.BEDROCK.ModelCustomizationJob.5](#threatbedrockmodelcustomizationjob5) | Threat actor, with control of an Amazon Bedrock custom model's model customization job configured with overly permissive outbound security group rules, can use the model customization job to interact with ungoverned network destinations. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelCustomizationJob.5](#mitigationbedrockmodelcustomizationjob5) |
| [Threat.BEDROCK.ModelImportJob.5](#threatbedrockmodelimportjob5) | Threat actor, with control of an Amazon Bedrock model import job configured with overly permissive outbound security group rules, can use the model import job to interact with ungoverned network destinations. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelImportJob.5](#mitigationbedrockmodelimportjob5) |
| [Threat.BEDROCK.ModelInvocationJob.7](#threatbedrockmodelinvocationjob7) | Threat actor, with control of an Amazon Bedrock model invocation job configured with overly permissive outbound security group rules, can use the model invocation job to interact with ungoverned network destinations. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.AccountDataRetentionStorage.1](#threatbedrockaccountdataretentionstorage1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock account data retention storage, can encrypt the retained inference inputs and outputs with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK.AccountDataRetentionStorage.1](#mitigationbedrockaccountdataretentionstorage1) |
| [Threat.BEDROCK.AdvancedPromptOptimizationJob.1](#threatbedrockadvancedpromptoptimizationjob1) | IAM principal, with IAM permissions to create an Amazon Bedrock advanced prompt optimization job, can encrypt the optimization results and raw LLM-as-a-judge output with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1) |
| [Threat.BEDROCK.AutomatedReasoningPolicy.1](#threatbedrockautomatedreasoningpolicy1) | IAM principal, with IAM permissions to create an Amazon Bedrock Automated Reasoning policy, can encrypt the policy definition and its associated artifacts, such as policy versions, test cases and uploaded source documents, with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1) |
| [Threat.BEDROCK.CustomModel.1](#threatbedrockcustommodel1) | IAM principal, with IAM permissions to create an Amazon Bedrock custom model, can encrypt the custom model artifacts with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3) |
| [Threat.BEDROCK.EvaluationJob.1](#threatbedrockevaluationjob1) | IAM principal, with IAM permissions to create an Amazon Bedrock evaluation job, can encrypt the temporary copy of the evaluation job data with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.BEDROCK.EvaluationJob.2](#mitigationbedrockevaluationjob2) |
| [Threat.BEDROCK.Guardrail.1](#threatbedrockguardrail1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock guardrail, can encrypt the guardrail's filter definitions, denied topics and blocked messaging with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2) |
| [Threat.BEDROCK.ImportedModel.1](#threatbedrockimportedmodel1) | IAM principal, with IAM permissions to create an Amazon Bedrock imported model, can encrypt the imported model artifacts with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1) |
| [Threat.BEDROCK.MarketplaceModelEndpoint.2](#threatbedrockmarketplacemodelendpoint2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Marketplace model endpoint, can encrypt the data on the storage volume with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5) |
| [Threat.BEDROCK.ModelInvocationJob.2](#threatbedrockmodelinvocationjob2) | IAM principal, with IAM permissions to create an Amazon Bedrock model invocation job, can encrypt the batch inference output files in Amazon S3 with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3) |
| [Threat.BEDROCK.OrganizationDataRetentionStorage.1](#threatbedrockorganizationdataretentionstorage1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock organization data retention storage, can encrypt the retained inference inputs and outputs with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK.OrganizationDataRetentionStorage.1](#mitigationbedrockorganizationdataretentionstorage1) |

### [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.ModelInvocationLoggingConfiguration.2](#threatbedrockmodelinvocationloggingconfiguration2) | IAM principal, with IAM permissions to use an Amazon Bedrock model or inference profile, can invoke the model or inference profile through the bedrock-runtime endpoint without a record of those invocations being persisted by model invocation logging. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.1](#threatbedrock1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.2](#mitigationbedrock2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.CustomModel.5](#threatbedrockcustommodel5) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock custom model through its resource-based policy, can use my custom model. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4) |
| [Threat.BEDROCK.Guardrail.6](#threatbedrockguardrail6) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock guardrail through its resource-based policy, can use my guardrail. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.CustomModel.6](#threatbedrockcustommodel6) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock custom model's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK.CustomModel.1](#mitigationbedrockcustommodel1) |
| [Threat.BEDROCK.EvaluationJob.4](#threatbedrockevaluationjob4) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock evaluation job's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1) |
| [Threat.BEDROCK.MarketplaceModelEndpoint.5](#threatbedrockmarketplacemodelendpoint5) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock Marketplace model endpoint's IAM execution role through its trust policy, can assume my execution role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2) |
| [Threat.BEDROCK.ModelCustomizationJob.4](#threatbedrockmodelcustomizationjob4) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock custom model's model customization job's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1) |
| [Threat.BEDROCK.ModelImportJob.4](#threatbedrockmodelimportjob4) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock model import job's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1) |
| [Threat.BEDROCK.ModelInvocationJob.6](#threatbedrockmodelinvocationjob6) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock model invocation job's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1) |
| [Threat.BEDROCK.ModelInvocationLoggingConfiguration.1](#threatbedrockmodelinvocationloggingconfiguration1) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock model invocation logging configuration's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.AccountDataRetentionStorage.2](#threatbedrockaccountdataretentionstorage2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock account data retention storage, can encrypt its retained data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.AccountDataRetentionStorage.1](#mitigationbedrockaccountdataretentionstorage1) |
| [Threat.BEDROCK.AdvancedPromptOptimizationJob.3](#threatbedrockadvancedpromptoptimizationjob3) | IAM principal, with IAM permissions to create an Amazon Bedrock advanced prompt optimization job, can encrypt its output data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1) |
| [Threat.BEDROCK.AutomatedReasoningPolicy.3](#threatbedrockautomatedreasoningpolicy3) | IAM principal, with IAM permissions to create an Amazon Bedrock Automated Reasoning policy, can encrypt the Automated Reasoning policy and its associated artifacts with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1) |
| [Threat.BEDROCK.CustomModel.3](#threatbedrockcustommodel3) | IAM principal, with IAM permissions to create an Amazon Bedrock custom model, can encrypt its model artifacts with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3) |
| [Threat.BEDROCK.EvaluationJob.3](#threatbedrockevaluationjob3) | IAM principal, with IAM permissions to create an Amazon Bedrock evaluation job, can encrypt the temporary copy of its data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.EvaluationJob.2](#mitigationbedrockevaluationjob2) |
| [Threat.BEDROCK.Guardrail.3](#threatbedrockguardrail3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock guardrail, can encrypt the guardrail with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2) |
| [Threat.BEDROCK.ImportedModel.3](#threatbedrockimportedmodel3) | IAM principal, with IAM permissions to create an Amazon Bedrock imported model, can encrypt the imported model with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1) |
| [Threat.BEDROCK.ModelInvocationJob.4](#threatbedrockmodelinvocationjob4) | IAM principal, with IAM permissions to create an Amazon Bedrock model invocation job, can encrypt its output data with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3) |
| [Threat.BEDROCK.OrganizationDataRetentionStorage.2](#threatbedrockorganizationdataretentionstorage2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock organization data retention storage, can encrypt its retained data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.OrganizationDataRetentionStorage.1](#mitigationbedrockorganizationdataretentionstorage1) |

### [Logging disablement](../potential-threats.md#logging-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.ModelInvocationLoggingConfiguration.3](#threatbedrockmodelinvocationloggingconfiguration3) | IAM principal, with IAM permissions to modify an Amazon Bedrock model invocation logging configuration, can disable model invocation logging. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1) |

### [Network Perimeter - Credential use from unexpected network](../potential-threats.md#network-perimeter---credential-use-from-unexpected-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.MarketplaceModelEndpoint.6](#threatbedrockmarketplacemodelendpoint6) | Threat actor, with possession of credentials for my Amazon Bedrock Marketplace model endpoint's SageMaker AI execution role, can use my SageMaker AI execution role while on an unexpected network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.1](#mitigationbedrockmarketplacemodelendpoint1) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.AdvancedPromptOptimizationJob.2](#threatbedrockadvancedpromptoptimizationjob2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock advanced prompt optimization job, can configure the advanced prompt optimization job without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2) |
| [Threat.BEDROCK.AutomatedReasoningPolicy.2](#threatbedrockautomatedreasoningpolicy2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Automated Reasoning policy, can configure the Automated Reasoning policy without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2) |
| [Threat.BEDROCK.AutomatedReasoningPolicyVersion.1](#threatbedrockautomatedreasoningpolicyversion1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Automated Reasoning policy version, can configure the Automated Reasoning policy version without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1) |
| [Threat.BEDROCK.CustomModel.2](#threatbedrockcustommodel2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock custom model, can configure the custom model without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5) |
| [Threat.BEDROCK.CustomModelDeployment.1](#threatbedrockcustommodeldeployment1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock custom model deployment, can configure the custom model deployment without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1) |
| [Threat.BEDROCK.EvaluationJob.2](#threatbedrockevaluationjob2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock evaluation job, can configure the evaluation job without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3) |
| [Threat.BEDROCK.Guardrail.2](#threatbedrockguardrail2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock guardrail, can configure the guardrail without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4) |
| [Threat.BEDROCK.ImportedModel.2](#threatbedrockimportedmodel2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock imported model, can configure the imported model without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2) |
| [Threat.BEDROCK.InferenceProfile.1](#threatbedrockinferenceprofile1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock inference profile, can configure the inference profile without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1) |
| [Threat.BEDROCK.MarketplaceModelEndpoint.3](#threatbedrockmarketplacemodelendpoint3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock Marketplace model endpoint, can configure the Marketplace model endpoint without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.7](#mitigationbedrockmarketplacemodelendpoint7) |
| [Threat.BEDROCK.ModelCustomizationJob.2](#threatbedrockmodelcustomizationjob2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock custom model's model customization job, can configure the model customization job without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4) |
| [Threat.BEDROCK.ModelImportJob.2](#threatbedrockmodelimportjob2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock model import job, can configure the model import job without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4) |
| [Threat.BEDROCK.ModelInvocationJob.3](#threatbedrockmodelinvocationjob3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock model invocation job, can configure the model invocation job without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5) |
| [Threat.BEDROCK.Project.1](#threatbedrockproject1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock project, can configure the project without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1) |
| [Threat.BEDROCK.PromptRouter.1](#threatbedrockpromptrouter1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt router, can configure the prompt router without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1) |
| [Threat.BEDROCK.ProvisionedModelThroughput.1](#threatbedrockprovisionedmodelthroughput1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock provisioned model throughput, can configure the provisioned model throughput without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.2](#threatbedrock2) | IAM principal, with IAM permissions on untrusted Amazon Bedrock resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.1](#mitigationbedrock1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.CustomModel.4](#threatbedrockcustommodel4) | My IAM principal, with IAM permissions on an untrusted Amazon Bedrock custom model, can interact with the untrusted custom model, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.BEDROCK.CustomModel.2](#mitigationbedrockcustommodel2) |
| [Threat.BEDROCK.Guardrail.4](#threatbedrockguardrail4) | My IAM principal, with IAM permissions on an untrusted Amazon Bedrock guardrail, can interact with the untrusted guardrail, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.Guardrail.1](#mitigationbedrockguardrail1) |

### [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.MarketplaceModelEndpoint.4](#threatbedrockmarketplacemodelendpoint4) | IAM principal, with IAM permissions to create an Amazon Bedrock Marketplace model endpoint, can create the Marketplace model endpoint with its hosting instances in a single Availability Zone. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.3](#mitigationbedrockmarketplacemodelendpoint3), [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6) |
| [Threat.BEDROCK.ModelCustomizationJob.3](#threatbedrockmodelcustomizationjob3) | IAM principal, with IAM permissions to create an Amazon Bedrock custom model's model customization job, can create the model customization job with its elastic network interfaces in a single Availability Zone. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Mitigation.BEDROCK.ModelCustomizationJob.3](#mitigationbedrockmodelcustomizationjob3) |
| [Threat.BEDROCK.ModelImportJob.3](#threatbedrockmodelimportjob3) | IAM principal, with IAM permissions to create an Amazon Bedrock imported model's model import job, can create the model import job with its elastic network interfaces in a single Availability Zone. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Mitigation.BEDROCK.ModelImportJob.3](#mitigationbedrockmodelimportjob3) |
| [Threat.BEDROCK.ModelInvocationJob.5](#threatbedrockmodelinvocationjob5) | IAM principal, with IAM permissions to create an Amazon Bedrock model invocation job, can create the model invocation job with its elastic network interfaces in a single Availability Zone. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4) |

### [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.AdvancedPromptOptimizationJob.4](#threatbedrockadvancedpromptoptimizationjob4) | IAM principal, with unintended IAM permissions to read optimized prompt templates and evaluation results from an Amazon Bedrock advanced prompt optimization job's output data that has been encrypted with an AWS owned KMS key, can read optimized prompt templates and evaluation results in the output data. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1) |
| [Threat.BEDROCK.AutomatedReasoningPolicy.5](#threatbedrockautomatedreasoningpolicy5) | IAM principal, with unintended IAM permissions to read the policy definition and source documents from an Amazon Bedrock Automated Reasoning policy that has been encrypted with an AWS owned KMS key, can read the policy definition and source documents in the Automated Reasoning policy. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1) |
| [Threat.BEDROCK.CustomModel.7](#threatbedrockcustommodel7) | IAM principal, with unintended IAM permissions to read memorized training data from an Amazon Bedrock custom model that has been encrypted with an AWS owned KMS key, can read memorized training data in the custom model. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3) |
| [Threat.BEDROCK.Guardrail.7](#threatbedrockguardrail7) | IAM principal, with unintended IAM permissions to read the policy configuration from an Amazon Bedrock guardrail that has been encrypted with an AWS owned KMS key, can read the policy configuration in the guardrail. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2) |
| [Threat.BEDROCK.ImportedModel.5](#threatbedrockimportedmodel5) | IAM principal, with unintended IAM permissions to read memorized training data from an Amazon Bedrock imported model that has been encrypted with an AWS owned KMS key, can read memorized training data in the Amazon Bedrock imported model. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.AutomatedReasoningPolicy.4](#threatbedrockautomatedreasoningpolicy4) | IAM principal, with unintended IAM permissions to read rules, variables, and source documents from an Amazon Bedrock Automated Reasoning policy that does not use a KMS customer managed key for encryption at rest, can read rules, variables, and source documents in the Automated Reasoning policy. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1) |
| [Threat.BEDROCK.Guardrail.5](#threatbedrockguardrail5) | IAM principal, with unintended IAM permissions to read policy configuration, such as denied-topic definitions, custom word lists and regex patterns, from an Amazon Bedrock guardrail that does not use a KMS customer managed key for encryption at rest, can read policy configuration in the guardrail. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2) |
| [Threat.BEDROCK.ImportedModel.4](#threatbedrockimportedmodel4) | IAM principal, with unintended IAM permissions to read memorized training data from an Amazon Bedrock imported model that does not use a KMS customer managed key for encryption at rest, can read memorized training data in the imported model. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1) |

### [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK.MarketplaceModelEndpoint.1](#threatbedrockmarketplacemodelendpoint1) | IAM principal, with IAM permissions to create an Amazon Bedrock Marketplace model endpoint that is not attached to a VPC, can use the Marketplace model endpoint to send and receive traffic outside the network controls a VPC would enforce. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.4](#mitigationbedrockmarketplacemodelendpoint4) |
| [Threat.BEDROCK.ModelCustomizationJob.1](#threatbedrockmodelcustomizationjob1) | IAM principal, with IAM permissions to create an Amazon Bedrock custom model's model customization job that is not attached to a VPC, can use the model customization job to send and receive traffic outside the network controls a VPC would enforce. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelCustomizationJob.2](#mitigationbedrockmodelcustomizationjob2) |
| [Threat.BEDROCK.ModelImportJob.1](#threatbedrockmodelimportjob1) | IAM principal, with IAM permissions to create an Amazon Bedrock model import job that is not attached to a VPC, can use the model import job to send and receive traffic outside the network controls a VPC would enforce. | [Defense Evasion](../threat-impacts.md#defense-evasion), [Lateral Movement](../threat-impacts.md#lateral-movement) | [Mitigation.BEDROCK.ModelImportJob.2](#mitigationbedrockmodelimportjob2) |
| [Threat.BEDROCK.ModelInvocationJob.1](#threatbedrockmodelinvocationjob1) | IAM principal, with IAM permissions to create an Amazon Bedrock model invocation job that is not attached to a VPC, can use the model invocation job to send and receive traffic outside the network controls a VPC would enforce. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK.ModelInvocationJob.2](#mitigationbedrockmodelinvocationjob2) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.BEDROCK.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.2](#mitigationbedrock2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Bedrock is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make Amazon Bedrock API calls with its own credentials. That access enables transfer of data from your VPC to Amazon Bedrock Automated Reasoning policies in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:GetAutomatedReasoningPolicyBuildWorkflowResultAssets` | `$.assetId`, `$.assetType`, `$.buildWorkflowId`, `$.policyArn` |
| `bedrock:StartAutomatedReasoningPolicyBuildWorkflow` | `$.buildWorkflowType`, `$.policyArn`, `$.sourceContent.workflowContent.documents[*].document` |

### Threat.BEDROCK.2

IAM principal, with IAM permissions on untrusted Amazon Bedrock resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.1](#mitigationbedrock1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Bedrock API calls from your VPCs can target Amazon Bedrock resources in another account. An IAM principal whose credentials hold permissions on such a resource can send it data or read its content through operations such as `StartAutomatedReasoningPolicyBuildWorkflow` and `GetGuardrail`.

**Data perimeter:** `CreateModelInvocationJob` might require access to service-owned foundation models, which are foundation models that are managed in service accounts.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAutomatedReasoningPolicyTestCase` | `$.guardContent`, `$.policyArn` |
| `bedrock:ExportAutomatedReasoningPolicyVersion` | `$.policyArn` |
| `bedrock:GetGuardrail` | `$.guardrailIdentifier` |
| `bedrock:StartAutomatedReasoningPolicyBuildWorkflow` | `$.policyArn`, `$.sourceContent.workflowContent.documents[*].document` |

### Threat.BEDROCK.AccountDataRetentionStorage.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock account data retention storage, can encrypt the retained inference inputs and outputs with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK.AccountDataRetentionStorage.1](#mitigationbedrockaccountdataretentionstorage1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or modify your Amazon Bedrock account data retention storage chooses the KMS key that encrypts your retained inference data by setting `$.storageConfiguration.kmsKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that retained data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:PutAccountDataRetentionStorage` | `$.storageConfiguration.kmsKeyArn` |

### Threat.BEDROCK.AccountDataRetentionStorage.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock account data retention storage, can encrypt its retained data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.AccountDataRetentionStorage.1](#mitigationbedrockaccountdataretentionstorage1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock account data retention storage chooses whether the AWS owned key protects its retained data at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:PutAccountDataRetentionStorage` | `$.storageConfiguration.kmsKeyArn`, `$.storageDestination` |

### Threat.BEDROCK.AdvancedPromptOptimizationJob.1

IAM principal, with IAM permissions to create an Amazon Bedrock advanced prompt optimization job, can encrypt the optimization results and raw LLM-as-a-judge output with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create an Amazon Bedrock advanced prompt optimization job chooses the KMS key that encrypts the job's output data by setting `$.encryptionKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that output data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAdvancedPromptOptimizationJob` | `$.encryptionKeyArn` |

### Threat.BEDROCK.AdvancedPromptOptimizationJob.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock advanced prompt optimization job, can configure the advanced prompt optimization job without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock advanced prompt optimization job can omit the required tags, when calling `CreateAdvancedPromptOptimizationJob`, or remove them through `UntagResource`. An advanced prompt optimization job left without those tags still invokes models in your account and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAdvancedPromptOptimizationJob` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.AdvancedPromptOptimizationJob.3

IAM principal, with IAM permissions to create an Amazon Bedrock advanced prompt optimization job, can encrypt its output data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock advanced prompt optimization job chooses whether the AWS owned key protects its output data at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAdvancedPromptOptimizationJob` | `$.encryptionKeyArn` |

### Threat.BEDROCK.AdvancedPromptOptimizationJob.4

IAM principal, with unintended IAM permissions to read optimized prompt templates and evaluation results from an Amazon Bedrock advanced prompt optimization job's output data that has been encrypted with an AWS owned KMS key, can read optimized prompt templates and evaluation results in the output data.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock advanced prompt optimization job's output data is encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve it in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Bucket`, `$.Key` |

### Threat.BEDROCK.AutomatedReasoningPolicy.1

IAM principal, with IAM permissions to create an Amazon Bedrock Automated Reasoning policy, can encrypt the policy definition and its associated artifacts, such as policy versions, test cases and uploaded source documents, with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon Bedrock Automated Reasoning policy chooses the KMS key that encrypts the policy definition and its associated artifacts by setting `$.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that policy data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAutomatedReasoningPolicy` | `$.kmsKeyId` |

### Threat.BEDROCK.AutomatedReasoningPolicy.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Automated Reasoning policy, can configure the Automated Reasoning policy without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock Automated Reasoning policy can omit the required tags, or remove them later through `UntagResource`. An Automated Reasoning policy left without those tags still validates LLM responses through guardrails and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAutomatedReasoningPolicy` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.AutomatedReasoningPolicy.3

IAM principal, with IAM permissions to create an Amazon Bedrock Automated Reasoning policy, can encrypt the Automated Reasoning policy and its associated artifacts with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock Automated Reasoning policy chooses whether the AWS owned key protects it and its associated artifacts at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAutomatedReasoningPolicy` | `$.kmsKeyId` |

### Threat.BEDROCK.AutomatedReasoningPolicy.4

IAM principal, with unintended IAM permissions to read rules, variables, and source documents from an Amazon Bedrock Automated Reasoning policy that does not use a KMS customer managed key for encryption at rest, can read rules, variables, and source documents in the Automated Reasoning policy.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your Automated Reasoning policy's rules, variables, and source documents are encrypted under an AWS owned key that you cannot audit or disable. An IAM principal holding the permission to call operations such as `ExportAutomatedReasoningPolicyVersion` and `GetAutomatedReasoningPolicyBuildWorkflowResultAssets` can read that data in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAutomatedReasoningPolicy` | `$.kmsKeyId` |
| `bedrock:ExportAutomatedReasoningPolicyVersion` | `$.policyArn` |
| `bedrock:GetAutomatedReasoningPolicyBuildWorkflowResultAssets` | `$.assetId`, `$.assetType`, `$.buildWorkflowId`, `$.policyArn` |

### Threat.BEDROCK.AutomatedReasoningPolicy.5

IAM principal, with unintended IAM permissions to read the policy definition and source documents from an Amazon Bedrock Automated Reasoning policy that has been encrypted with an AWS owned KMS key, can read the policy definition and source documents in the Automated Reasoning policy.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock Automated Reasoning policy's definition and associated artifacts, such as source documents, are encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve them in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:ExportAutomatedReasoningPolicyVersion` | `$.policyArn` |
| `bedrock:GetAutomatedReasoningPolicyBuildWorkflowResultAssets` | `$.assetId`, `$.assetType`, `$.buildWorkflowId`, `$.policyArn` |

### Threat.BEDROCK.AutomatedReasoningPolicyVersion.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Automated Reasoning policy version, can configure the Automated Reasoning policy version without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock Automated Reasoning policy version can omit the required tags, or remove them later through `UntagResource`. An Automated Reasoning policy version left without those tags still supplies rules to guardrails and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAutomatedReasoningPolicyVersion` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.CustomModel.1

IAM principal, with IAM permissions to create an Amazon Bedrock custom model, can encrypt the custom model artifacts with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your custom model chooses the KMS key that encrypts the custom model artifacts by setting `$.modelKmsKeyArn` on `CreateCustomModel`, `$.customModelKmsKeyId` on `CreateModelCustomizationJob`, and `$.modelKmsKeyId` on `CreateModelCopyJob`. If that key material sits outside your control, its holder can later revoke or delete it and leave those model artifacts unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateCustomModel` | `$.modelKmsKeyArn` |
| `bedrock:CreateModelCopyJob` | `$.modelKmsKeyId` |
| `bedrock:CreateModelCustomizationJob` | `$.customModelKmsKeyId` |

### Threat.BEDROCK.CustomModel.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock custom model, can configure the custom model without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock custom model can omit the required tags, or remove them through `UntagResource`. A custom model left without those tags still can be deployed for inference and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateCustomModel` | `$.modelTags[*].key` |
| `bedrock:CreateModelCopyJob` | `$.targetModelTags[*].key` |
| `bedrock:CreateModelCustomizationJob` | `$.customModelTags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.CustomModel.3

IAM principal, with IAM permissions to create an Amazon Bedrock custom model, can encrypt its model artifacts with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock custom model chooses whether the AWS owned key protects its model artifacts at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateCustomModel` | `$.modelKmsKeyArn` |
| `bedrock:CreateModelCopyJob` | `$.modelKmsKeyId` |
| `bedrock:CreateModelCustomizationJob` | `$.customModelKmsKeyId` |

### Threat.BEDROCK.CustomModel.4

My IAM principal, with IAM permissions on an untrusted Amazon Bedrock custom model, can interact with the untrusted custom model, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.BEDROCK.CustomModel.2](#mitigationbedrockcustommodel2)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): A custom model in another account in your organization, outside the accounts you trust, can grant your principals access through AWS Resource Access Manager. Your principals can then copy that model into their account. They do so by calling `CreateModelCopyJob`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCopyJob` | `$.sourceModelArn` |

### Threat.BEDROCK.CustomModel.5

Untrusted IAM principal, that has been granted access to my Amazon Bedrock custom model through its resource-based policy, can use my custom model.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4)

**Frameworks:** MITRE ATT&CK [T1199](https://attack.mitre.org/techniques/T1199/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your Amazon Bedrock custom model can grant access to principals in other accounts in your organization. Such a principal can call `CreateModelCopyJob` to copy the custom model into its account, even if that account sits outside your trust boundary. That principal can then run inference on the copy, whose completions may replay your training data.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to Bedrock resources. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCopyJob` | *(any parameter)* |

### Threat.BEDROCK.CustomModel.6

Untrusted IAM principal, that has been granted access to my Amazon Bedrock custom model's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK.CustomModel.1](#mitigationbedrockcustommodel1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock custom model designates a service role for an Amazon S3 model source through `$.roleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as reading your model artifacts.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateCustomModel` | `$.roleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK.CustomModel.7

IAM principal, with unintended IAM permissions to read memorized training data from an Amazon Bedrock custom model that has been encrypted with an AWS owned KMS key, can read memorized training data in the custom model.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): Your Amazon Bedrock custom model's memorized training data can be encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:Converse` | `$.modelId` |
| `bedrock-runtime:InvokeModel` | `$.modelId` |

### Threat.BEDROCK.CustomModelDeployment.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock custom model deployment, can configure the custom model deployment without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock custom model deployment can omit the required tags, or remove them later through `UntagResource`. A custom model deployment left without those tags still serves on-demand inference and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateCustomModelDeployment` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.EvaluationJob.1

IAM principal, with IAM permissions to create an Amazon Bedrock evaluation job, can encrypt the temporary copy of the evaluation job data with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.BEDROCK.EvaluationJob.2](#mitigationbedrockevaluationjob2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create an evaluation job chooses the KMS key that encrypts the temporary copy of your job data by setting `$.customerEncryptionKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that temporary copy unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateEvaluationJob` | `$.customerEncryptionKeyId` |

### Threat.BEDROCK.EvaluationJob.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock evaluation job, can configure the evaluation job without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock evaluation job can omit the required tags, when calling `CreateEvaluationJob`, or remove them through `UntagResource`. An evaluation job left without those tags still writes results to Amazon S3 and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateEvaluationJob` | `$.jobTags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.EvaluationJob.3

IAM principal, with IAM permissions to create an Amazon Bedrock evaluation job, can encrypt the temporary copy of its data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.EvaluationJob.2](#mitigationbedrockevaluationjob2)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock evaluation job chooses whether the AWS owned key protects the temporary copy of its data at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateEvaluationJob` | `$.customerEncryptionKeyId` |

### Threat.BEDROCK.EvaluationJob.4

Untrusted IAM principal, that has been granted access to my Amazon Bedrock evaluation job's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213](https://attack.mitre.org/techniques/T1213/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock evaluation job designates a service role through `$.roleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateEvaluationJob` | `$.roleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK.Guardrail.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock guardrail, can encrypt the guardrail's filter definitions, denied topics and blocked messaging with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your Amazon Bedrock guardrail chooses the KMS key that encrypts your guardrail data by setting `$.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that guardrail data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateGuardrail` | `$.kmsKeyId` |
| `bedrock:UpdateGuardrail` | `$.kmsKeyId` |

### Threat.BEDROCK.Guardrail.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock guardrail, can configure the guardrail without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock guardrail can omit the required tags, on `CreateGuardrail` or later through `UntagResource`. A guardrail left without those tags still evaluates prompts and model responses and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateGuardrail` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.Guardrail.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock guardrail, can encrypt the guardrail with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock guardrail chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateGuardrail` | `$.kmsKeyId` |
| `bedrock:UpdateGuardrail` | `$.kmsKeyId` |

### Threat.BEDROCK.Guardrail.4

My IAM principal, with IAM permissions on an untrusted Amazon Bedrock guardrail, can interact with the untrusted guardrail, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.Guardrail.1](#mitigationbedrockguardrail1)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon Bedrock guardrail in another account can grant your principals access through its resource-based policy. Your principals with IAM permissions on that guardrail can then call operations such as `ApplyGuardrail` and `GetGuardrail`. These calls can send your prompts and model responses to the guardrail or return its configuration to your principals.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:GetGuardrail` | `$.guardrailIdentifier` |
| `bedrock-runtime:ApplyGuardrail` | `$.content[*].image.source.bytes`, `$.content[*].text.text`, `$.guardrailIdentifier` |

### Threat.BEDROCK.Guardrail.5

IAM principal, with unintended IAM permissions to read policy configuration, such as denied-topic definitions, custom word lists and regex patterns, from an Amazon Bedrock guardrail that does not use a KMS customer managed key for encryption at rest, can read policy configuration in the guardrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your guardrail's policy configuration is encrypted under an AWS owned key whose key policy you cannot change. An IAM principal holding the permission to call `GetGuardrail` can read that configuration in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateGuardrail` | `$.kmsKeyId` |
| `bedrock:GetGuardrail` | `$.guardrailIdentifier`, `$.guardrailVersion` |
| `bedrock:UpdateGuardrail` | `$.kmsKeyId` |
| `bedrock-runtime:ApplyGuardrail` | `$.guardrailIdentifier`, `$.guardrailVersion`, `$.outputScope` |

### Threat.BEDROCK.Guardrail.6

Untrusted IAM principal, that has been granted access to my Amazon Bedrock guardrail through its resource-based policy, can use my guardrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your Amazon Bedrock guardrail can grant access to principals in other accounts in your organization, including accounts you don't trust. Such a principal can call operations such as `ApplyGuardrail` and `GetGuardrail` to evaluate its own content against your guardrail and read the guardrail's configuration.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to Bedrock resources. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:GetGuardrail` | *(any parameter)* |
| `bedrock-runtime:ApplyGuardrail` | `$.content[*].text.text`, `$.outputScope` |

### Threat.BEDROCK.Guardrail.7

IAM principal, with unintended IAM permissions to read the policy configuration from an Amazon Bedrock guardrail that has been encrypted with an AWS owned KMS key, can read the policy configuration in the guardrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock guardrail's policy configuration is encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve it in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:GetGuardrail` | `$.guardrailIdentifier`, `$.guardrailVersion` |

### Threat.BEDROCK.ImportedModel.1

IAM principal, with IAM permissions to create an Amazon Bedrock imported model, can encrypt the imported model artifacts with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your imported model chooses the KMS key that encrypts its model artifacts by setting `$.importedModelKmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those model artifacts unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.importedModelKmsKeyId` |

### Threat.BEDROCK.ImportedModel.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock imported model, can configure the imported model without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock imported model can omit the required tags, when calling `CreateModelImportJob`, or remove them through `UntagResource`. An imported model left without those tags still serves on-demand inference and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.importedModelTags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.ImportedModel.3

IAM principal, with IAM permissions to create an Amazon Bedrock imported model, can encrypt the imported model with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock imported model chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.importedModelKmsKeyId` |

### Threat.BEDROCK.ImportedModel.4

IAM principal, with unintended IAM permissions to read memorized training data from an Amazon Bedrock imported model that does not use a KMS customer managed key for encryption at rest, can read memorized training data in the imported model.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your imported model and any training data it memorized are encrypted under AWS owned keys you cannot audit or disable. An IAM principal holding the permission to call operations such as `InvokeModel` and `InvokeModelWithResponseStream` can read that training data in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.importedModelKmsKeyId` |
| `bedrock-runtime:InvokeModel` | `$.modelId` |
| `bedrock-runtime:InvokeModelWithResponseStream` | `$.modelId` |

### Threat.BEDROCK.ImportedModel.5

IAM principal, with unintended IAM permissions to read memorized training data from an Amazon Bedrock imported model that has been encrypted with an AWS owned KMS key, can read memorized training data in the Amazon Bedrock imported model.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): Your Amazon Bedrock imported model's memorized training data can be encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:InvokeModel` | `$.modelId` |
| `bedrock-runtime:InvokeModelWithResponseStream` | `$.modelId` |

### Threat.BEDROCK.InferenceProfile.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock inference profile, can configure the inference profile without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock inference profile can omit the required tags, or remove them through `UntagResource`. An inference profile left without those tags still routes model invocation requests and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateInferenceProfile` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.MarketplaceModelEndpoint.1

IAM principal, with IAM permissions to create an Amazon Bedrock Marketplace model endpoint that is not attached to a VPC, can use the Marketplace model endpoint to send and receive traffic outside the network controls a VPC would enforce.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.4](#mitigationbedrockmarketplacemodelendpoint4)

**Frameworks:** MITRE ATT&CK [T1578](https://attack.mitre.org/techniques/T1578/), [T1578.002](https://attack.mitre.org/techniques/T1578/002/)

**Scoping** (for [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)): Your Amazon Bedrock Marketplace model endpoint does not run in your VPCs when `$.endpointConfig.sageMaker.vpc.subnetIds[*]` and `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]` are omitted. An IAM principal with create permissions can then use it to send and receive traffic outside the network controls a VPC would enforce.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]`, `$.endpointConfig.sageMaker.vpc.subnetIds[*]` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]`, `$.endpointConfig.sageMaker.vpc.subnetIds[*]` |

### Threat.BEDROCK.MarketplaceModelEndpoint.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Marketplace model endpoint, can encrypt the data on the storage volume with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your Amazon Bedrock Marketplace model endpoint chooses the KMS key that encrypts the data on its storage volume by setting `$.endpointConfig.sageMaker.kmsEncryptionKey`. If that key material sits outside your control, its holder can later revoke or delete it and leave that volume data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.kmsEncryptionKey` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.kmsEncryptionKey` |

### Threat.BEDROCK.MarketplaceModelEndpoint.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock Marketplace model endpoint, can configure the Marketplace model endpoint without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.7](#mitigationbedrockmarketplacemodelendpoint7)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock Marketplace model endpoint can omit the required tags, or remove them through Amazon SageMaker AI `DeleteTags`. A Marketplace model endpoint left without those tags still runs on billable instances and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.tags[*].key` |
| `bedrock:RegisterMarketplaceModelEndpoint` | *(any parameter)* |
| `sagemaker:DeleteTags` | `$.TagKeys[*]` |

### Threat.BEDROCK.MarketplaceModelEndpoint.4

IAM principal, with IAM permissions to create an Amazon Bedrock Marketplace model endpoint, can create the Marketplace model endpoint with its hosting instances in a single Availability Zone.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service)

**Mitigations:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.3](#mitigationbedrockmarketplacemodelendpoint3), [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6)

**Scoping** (for [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)): An IAM principal with permissions to create an Amazon Bedrock Marketplace model endpoint can use a `$.endpointConfig.sageMaker.initialInstanceCount` of 1 to place the endpoint's hosting instances in a single Availability Zone. An impairment of that zone can then leave the Marketplace model endpoint without a healthy hosting instance and interrupt inference calls such as `InvokeModel` and `Converse`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.initialInstanceCount` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.initialInstanceCount` |
| `sagemaker:UpdateEndpointWeightsAndCapacities` | `$.DesiredWeightsAndCapacities[*].DesiredInstanceCount` |

### Threat.BEDROCK.MarketplaceModelEndpoint.5

Untrusted IAM principal, that has been granted access to my Amazon Bedrock Marketplace model endpoint's IAM execution role through its trust policy, can assume my execution role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock Marketplace model endpoint designates an IAM execution role through `$.endpointConfig.sageMaker.executionRole`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.executionRole` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.executionRole` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK.MarketplaceModelEndpoint.6

Threat actor, with possession of credentials for my Amazon Bedrock Marketplace model endpoint's SageMaker AI execution role, can use my SageMaker AI execution role while on an unexpected network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.1](#mitigationbedrockmarketplacemodelendpoint1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Network Perimeter - Credential use from unexpected network](../potential-threats.md#network-perimeter---credential-use-from-unexpected-network)): You specify your Amazon Bedrock Marketplace model endpoint's SageMaker AI execution role, and Amazon SageMaker AI assumes it to get session credentials. A threat actor who obtains those credentials can use that execution role while on an unexpected network.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:GetAuthorizationToken` | `$.registryIds[*]` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.repositoryName` |
| `kms:CreateGrant` | `$.GranteePrincipal`, `$.KeyId`, `$.Operations[*]` |
| `s3:GetObject` | `$.Bucket`, `$.Key` |

### Threat.BEDROCK.MarketplaceModelEndpoint.7

Threat actor, with control of an Amazon Bedrock Marketplace model endpoint configured with overly permissive outbound security group rules, can use the Marketplace model endpoint to interact with ungoverned network destinations.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8)

**Protocols:** `HTTPS`

**Scoping** (for [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)): The outbound rules of the security groups you specify for the Amazon Bedrock Marketplace model endpoint govern outbound connections from network interfaces that Amazon SageMaker AI creates in your subnets. Where those rules permit an unrestricted destination range, a threat actor controlling the Marketplace model endpoint can use it to interact with ungoverned network destinations.

### Threat.BEDROCK.ModelCustomizationJob.1

IAM principal, with IAM permissions to create an Amazon Bedrock custom model's model customization job that is not attached to a VPC, can use the model customization job to send and receive traffic outside the network controls a VPC would enforce.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelCustomizationJob.2](#mitigationbedrockmodelcustomizationjob2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)): Your Amazon Bedrock custom model's model customization job does not run in your VPCs when it is created without a VPC configuration. An IAM principal with create permissions can then use it to send and receive traffic outside the network controls a VPC would enforce, reaching the Amazon S3 locations in `$.trainingDataConfig.s3Uri`, `$.validationDataConfig.validators[*].s3Uri`, `$.trainingDataConfig.invocationLogsConfig.invocationLogSource.s3Uri` and `$.outputDataConfig.s3Uri`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.customizationConfig.rftConfig.graderConfig.lambdaGrader.lambdaArn`, `$.outputDataConfig.s3Uri`, `$.roleArn`, `$.trainingDataConfig.invocationLogsConfig.invocationLogSource.s3Uri`, `$.trainingDataConfig.s3Uri`, `$.validationDataConfig.validators[*].s3Uri` |

### Threat.BEDROCK.ModelCustomizationJob.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock custom model's model customization job, can configure the model customization job without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock custom model's model customization job can omit the required tags, or remove them later through `UntagResource`. A model customization job left without those tags still trains on your data and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.jobTags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.ModelCustomizationJob.3

IAM principal, with IAM permissions to create an Amazon Bedrock custom model's model customization job, can create the model customization job with its elastic network interfaces in a single Availability Zone.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service)

**Mitigations:** [Mitigation.BEDROCK.ModelCustomizationJob.3](#mitigationbedrockmodelcustomizationjob3)

**Scoping** (for [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)): An IAM principal with permissions to create an Amazon Bedrock custom model's model customization job can set `$.vpcConfig.subnetIds[*]` to subnets that place the job's elastic network interfaces in a single Availability Zone. An impairment of that zone can then sever the job's access through those network interfaces to its Amazon S3 training, validation and output data.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.vpcConfig.subnetIds[*]` |

### Threat.BEDROCK.ModelCustomizationJob.4

Untrusted IAM principal, that has been granted access to my Amazon Bedrock custom model's model customization job's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock custom model's model customization job designates an IAM service role through `$.roleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.roleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK.ModelCustomizationJob.5

Threat actor, with control of an Amazon Bedrock custom model's model customization job configured with overly permissive outbound security group rules, can use the model customization job to interact with ungoverned network destinations.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelCustomizationJob.5](#mitigationbedrockmodelcustomizationjob5)

**Scoping** (for [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)): The outbound rules of the security groups you specify when creating your Amazon Bedrock custom model's model customization job govern the connections it opens from network interfaces in your subnets. Where those rules permit an unrestricted destination range, a threat actor controlling the model customization job can use it to interact with ungoverned network destinations.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.outputDataConfig.s3Uri`, `$.trainingDataConfig.invocationLogsConfig.invocationLogSource.s3Uri`, `$.trainingDataConfig.s3Uri`, `$.validationDataConfig.validators[*].s3Uri` |

### Threat.BEDROCK.ModelImportJob.1

IAM principal, with IAM permissions to create an Amazon Bedrock model import job that is not attached to a VPC, can use the model import job to send and receive traffic outside the network controls a VPC would enforce.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion), [Lateral Movement](../threat-impacts.md#lateral-movement)

**Mitigations:** [Mitigation.BEDROCK.ModelImportJob.2](#mitigationbedrockmodelimportjob2)

**Scoping** (for [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)): Your Amazon Bedrock model import job does not run in your VPCs when it is created without a VPC configuration. An IAM principal with create permissions can then use it to send and receive traffic outside the network controls a VPC would enforce, reaching the Amazon S3 model source in `$.modelDataSource.s3DataSource.s3Uri`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.modelDataSource.s3DataSource.s3Uri`, `$.roleArn` |

### Threat.BEDROCK.ModelImportJob.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock model import job, can configure the model import job without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock model import job can omit the required tags, or remove them later through `UntagResource`. A model import job left without those tags still imports model weights and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.jobTags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.ModelImportJob.3

IAM principal, with IAM permissions to create an Amazon Bedrock imported model's model import job, can create the model import job with its elastic network interfaces in a single Availability Zone.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service)

**Mitigations:** [Mitigation.BEDROCK.ModelImportJob.3](#mitigationbedrockmodelimportjob3)

**Scoping** (for [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)): An IAM principal with permissions to create an Amazon Bedrock imported model's model import job can set the subnet list in `$.vpcConfig.subnetIds[*]` to place the job's elastic network interfaces in a single Availability Zone. An impairment of that zone can then sever those network interfaces and interrupt the job's download of your model files from Amazon S3.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.vpcConfig.subnetIds[*]` |

### Threat.BEDROCK.ModelImportJob.4

Untrusted IAM principal, that has been granted access to my Amazon Bedrock model import job's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock model import job designates an IAM service role through `$.roleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.roleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK.ModelImportJob.5

Threat actor, with control of an Amazon Bedrock model import job configured with overly permissive outbound security group rules, can use the model import job to interact with ungoverned network destinations.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelImportJob.5](#mitigationbedrockmodelimportjob5)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Protocols:** `HTTPS`, `HTTP`

**Scoping** (for [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)): The outbound rules of the security groups you specify for the model import job govern outbound connections from the job's network interfaces in your subnets. Where those rules permit an unrestricted destination range, a threat actor controlling the model import job can use it to interact with ungoverned network destinations.

### Threat.BEDROCK.ModelInvocationJob.1

IAM principal, with IAM permissions to create an Amazon Bedrock model invocation job that is not attached to a VPC, can use the model invocation job to send and receive traffic outside the network controls a VPC would enforce.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationJob.2](#mitigationbedrockmodelinvocationjob2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)): Your Amazon Bedrock model invocation job does not run in your VPCs when it is created without a VPC configuration. An IAM principal with create permissions can then use it to send and receive traffic outside the network controls a VPC would enforce, reaching the Amazon S3 input and output locations set in `$.inputDataConfig.s3InputDataConfig.s3Uri` and `$.outputDataConfig.s3OutputDataConfig.s3Uri`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.inputDataConfig.s3InputDataConfig.s3BucketOwner`, `$.inputDataConfig.s3InputDataConfig.s3Uri`, `$.outputDataConfig.s3OutputDataConfig.s3BucketOwner`, `$.outputDataConfig.s3OutputDataConfig.s3Uri`, `$.roleArn` |

### Threat.BEDROCK.ModelInvocationJob.2

IAM principal, with IAM permissions to create an Amazon Bedrock model invocation job, can encrypt the batch inference output files in Amazon S3 with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon Bedrock model invocation job chooses the KMS key that encrypts the batch inference output files by setting `$.outputDataConfig.s3OutputDataConfig.s3EncryptionKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those output files unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.outputDataConfig.s3OutputDataConfig.s3EncryptionKeyId` |

### Threat.BEDROCK.ModelInvocationJob.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock model invocation job, can configure the model invocation job without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock model invocation job can omit the required tags, or remove them through `UntagResource`. A model invocation job left without those tags still runs batch inference and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.BEDROCK.ModelInvocationJob.4

IAM principal, with IAM permissions to create an Amazon Bedrock model invocation job, can encrypt its output data with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock model invocation job chooses whether the AWS managed key protects its output data at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.outputDataConfig.s3OutputDataConfig.s3EncryptionKeyId` |

### Threat.BEDROCK.ModelInvocationJob.5

IAM principal, with IAM permissions to create an Amazon Bedrock model invocation job, can create the model invocation job with its elastic network interfaces in a single Availability Zone.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4)

**Scoping** (for [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)): An IAM principal with permissions to create an Amazon Bedrock model invocation job can use the subnet list in `$.vpcConfig.subnetIds[*]` to place the model invocation job's elastic network interfaces in a single Availability Zone. An impairment of that zone can then make those interfaces unreachable and interrupt the batch inference that reads your Amazon S3 input and writes its output through them.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.vpcConfig.subnetIds[*]` |

### Threat.BEDROCK.ModelInvocationJob.6

Untrusted IAM principal, that has been granted access to my Amazon Bedrock model invocation job's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock model invocation job designates a service role through `$.roleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.roleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK.ModelInvocationJob.7

Threat actor, with control of an Amazon Bedrock model invocation job configured with overly permissive outbound security group rules, can use the model invocation job to interact with ungoverned network destinations.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)): The outbound rules of the security groups in `$.vpcConfig.securityGroupIds[*]` govern connections from the network interfaces that Amazon Bedrock creates in your subnets for the model invocation job. Where those rules permit an unrestricted destination range, a threat actor controlling the model invocation job can use it to interact with ungoverned network destinations.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.inputDataConfig.s3InputDataConfig.s3Uri`, `$.outputDataConfig.s3OutputDataConfig.s3BucketOwner`, `$.outputDataConfig.s3OutputDataConfig.s3Uri`, `$.vpcConfig.securityGroupIds[*]` |

### Threat.BEDROCK.ModelInvocationLoggingConfiguration.1

Untrusted IAM principal, that has been granted access to my Amazon Bedrock model invocation logging configuration's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock model invocation logging configuration designates an IAM service role for Amazon CloudWatch Logs delivery through `$.loggingConfig.cloudWatchConfig.roleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, including writing to your invocation log group.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:PutModelInvocationLoggingConfiguration` | `$.loggingConfig.cloudWatchConfig.roleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK.ModelInvocationLoggingConfiguration.2

IAM principal, with IAM permissions to use an Amazon Bedrock model or inference profile, can invoke the model or inference profile through the bedrock-runtime endpoint without a record of those invocations being persisted by model invocation logging.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1)

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When model invocation logging is not configured on your Amazon Bedrock model invocation logging configuration, no model invocation logs are written by model invocation logging. An IAM principal with permissions to use the Amazon Bedrock model or inference profile can invoke the model or inference profile through the `bedrock-runtime` endpoint, leaving no record of those invocations persisted by model invocation logging.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-runtime:Converse` | `$.messages[*].content[*].text`, `$.modelId`, `$.system[*].text` |
| `bedrock-runtime:ConverseStream` | `$.messages[*].content[*].text`, `$.modelId`, `$.system[*].text` |
| `bedrock-runtime:InvokeModel` | `$.body`, `$.modelId` |
| `bedrock-runtime:InvokeModelWithResponseStream` | `$.body`, `$.modelId` |

### Threat.BEDROCK.ModelInvocationLoggingConfiguration.3

IAM principal, with IAM permissions to modify an Amazon Bedrock model invocation logging configuration, can disable model invocation logging.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your Amazon Bedrock model invocation logging configuration can call `DeleteModelInvocationLoggingConfiguration` to remove it from your account and Region. That change stops your opt-in model invocation logs from reaching CloudWatch Logs or Amazon S3 while model inference continues; setting `$.loggingConfig.textDataDeliveryEnabled` to `false` through `PutModelInvocationLoggingConfiguration` stops only text data logging.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:DeleteModelInvocationLoggingConfiguration` | *(any parameter)* |
| `bedrock:PutModelInvocationLoggingConfiguration` | `$.loggingConfig.audioDataDeliveryEnabled`, `$.loggingConfig.embeddingDataDeliveryEnabled`, `$.loggingConfig.imageDataDeliveryEnabled`, `$.loggingConfig.textDataDeliveryEnabled`, `$.loggingConfig.videoDataDeliveryEnabled` |

### Threat.BEDROCK.OrganizationDataRetentionStorage.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock organization data retention storage, can encrypt the retained inference inputs and outputs with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK.OrganizationDataRetentionStorage.1](#mitigationbedrockorganizationdataretentionstorage1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or replace your organization data retention storage chooses the KMS key that encrypts its retained data by setting `$.storageConfiguration.kmsKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that retained data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:PutOrganizationDataRetentionStorage` | `$.storageConfiguration.kmsKeyArn` |

### Threat.BEDROCK.OrganizationDataRetentionStorage.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock organization data retention storage, can encrypt its retained data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.OrganizationDataRetentionStorage.1](#mitigationbedrockorganizationdataretentionstorage1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock organization data retention storage chooses whether the AWS owned key protects its retained data at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:PutOrganizationDataRetentionStorage` | `$.storageConfiguration.kmsKeyArn`, `$.storageDestination` |

### Threat.BEDROCK.Project.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock project, can configure the project without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock project can omit the required tags, or remove them later through `UntagResource`. An Amazon Bedrock project left without those tags still accepts inference requests and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateProject` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.PromptRouter.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt router, can configure the prompt router without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock prompt router can omit the required tags, or remove them through `UntagResource`. A prompt router left without those tags still routes inference requests and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreatePromptRouter` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK.ProvisionedModelThroughput.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock provisioned model throughput, can configure the provisioned model throughput without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock provisioned model throughput can omit the required tags, or remove them later with `UntagResource`. A provisioned model throughput left without those tags still incurs charges and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock:CreateProvisionedModelThroughput` | `$.tags[*].key` |
| `bedrock:UntagResource` | `$.tagKeys[*]` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.BEDROCK.1

Amazon Bedrock service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.BEDROCK.2](#threatbedrock2)

**Implemented by:** [Implementation.BEDROCK.1](#implementationbedrock1), [Implementation.BEDROCK.2](#implementationbedrock2)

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

### Mitigation.BEDROCK.2

Amazon Bedrock service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.BEDROCK.1](#threatbedrock1)

**Implemented by:** [Implementation.BEDROCK.3](#implementationbedrock3), [Implementation.BEDROCK.4](#implementationbedrock4)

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

### Mitigation.BEDROCK.AccountDataRetentionStorage.1

An Amazon Bedrock account data retention storage's retained data should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.AccountDataRetentionStorage.1](#threatbedrockaccountdataretentionstorage1), [Threat.BEDROCK.AccountDataRetentionStorage.2](#threatbedrockaccountdataretentionstorage2)

**Implemented by:** [Implementation.BEDROCK.AccountDataRetentionStorage.1](#implementationbedrockaccountdataretentionstorage1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.storageConfiguration.kmsKeyArn` request parameter names the AWS KMS key that encrypts your account data retention storage's retained data. Using a customer managed key gives you control over its lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:PutAccountDataRetentionStorage` | `$.storageConfiguration.kmsKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetAccountDataRetentionStorage` | `$.modelProvider` |

### Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1

An Amazon Bedrock advanced prompt optimization job's output data should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.AdvancedPromptOptimizationJob.1](#threatbedrockadvancedpromptoptimizationjob1), [Threat.BEDROCK.AdvancedPromptOptimizationJob.3](#threatbedrockadvancedpromptoptimizationjob3), [Threat.BEDROCK.AdvancedPromptOptimizationJob.4](#threatbedrockadvancedpromptoptimizationjob4)

**Implemented by:** [Implementation.BEDROCK.AdvancedPromptOptimizationJob.1](#implementationbedrockadvancedpromptoptimizationjob1), [Implementation.BEDROCK.AdvancedPromptOptimizationJob.2](#implementationbedrockadvancedpromptoptimizationjob2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Amazon Bedrock encrypts an advanced prompt optimization job's output data with the AWS KMS key that you specify in the `$.encryptionKeyArn` request parameter. Using a customer managed key for this encryption gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAdvancedPromptOptimizationJob` | `$.encryptionKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetAdvancedPromptOptimizationJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2

An Amazon Bedrock advanced prompt optimization job should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.AdvancedPromptOptimizationJob.2](#threatbedrockadvancedpromptoptimizationjob2)

**Implemented by:** [Implementation.BEDROCK.AdvancedPromptOptimizationJob.3](#implementationbedrockadvancedpromptoptimizationjob3), [Implementation.BEDROCK.AdvancedPromptOptimizationJob.4](#implementationbedrockadvancedpromptoptimizationjob4)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): When you call `CreateAdvancedPromptOptimizationJob` or `TagResource`, the `$.tags[*].key` request parameter sets the tag keys of a list of key-value pairs on the advanced prompt optimization job. Owner and purpose tags help track ownership and the business function each advanced prompt optimization job supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAdvancedPromptOptimizationJob` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.AutomatedReasoningPolicy.1

An Amazon Bedrock Automated Reasoning policy should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.AutomatedReasoningPolicy.1](#threatbedrockautomatedreasoningpolicy1), [Threat.BEDROCK.AutomatedReasoningPolicy.3](#threatbedrockautomatedreasoningpolicy3), [Threat.BEDROCK.AutomatedReasoningPolicy.4](#threatbedrockautomatedreasoningpolicy4), [Threat.BEDROCK.AutomatedReasoningPolicy.5](#threatbedrockautomatedreasoningpolicy5)

**Implemented by:** [Implementation.BEDROCK.AutomatedReasoningPolicy.1](#implementationbedrockautomatedreasoningpolicy1), [Implementation.BEDROCK.AutomatedReasoningPolicy.2](#implementationbedrockautomatedreasoningpolicy2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): An AWS KMS key encrypts your Amazon Bedrock Automated Reasoning policy at rest, along with artifacts such as its versions and test cases. You can choose a customer managed key instead of the default service-owned key only when you create the policy, through the `$.kmsKeyId` request parameter. Using a customer managed key for encryption gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAutomatedReasoningPolicy` | `$.kmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetAutomatedReasoningPolicy` | `$.policyArn` |

### Mitigation.BEDROCK.AutomatedReasoningPolicy.2

An Amazon Bedrock Automated Reasoning policy should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.AutomatedReasoningPolicy.2](#threatbedrockautomatedreasoningpolicy2)

**Implemented by:** [Implementation.BEDROCK.AutomatedReasoningPolicy.3](#implementationbedrockautomatedreasoningpolicy3), [Implementation.BEDROCK.AutomatedReasoningPolicy.4](#implementationbedrockautomatedreasoningpolicy4), [Implementation.BEDROCK.AutomatedReasoningPolicy.5](#implementationbedrockautomatedreasoningpolicy5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Automated Reasoning policy through the `$.tags[*].key` request parameter, the tag keys of a list of key-value pairs, on `CreateAutomatedReasoningPolicy` or later on `TagResource`. Owner and purpose tags help track ownership and the business function each Automated Reasoning policy supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAutomatedReasoningPolicy` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1

An Amazon Bedrock Automated Reasoning policy version should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.AutomatedReasoningPolicyVersion.1](#threatbedrockautomatedreasoningpolicyversion1)

**Implemented by:** [Implementation.BEDROCK.AutomatedReasoningPolicyVersion.1](#implementationbedrockautomatedreasoningpolicyversion1), [Implementation.BEDROCK.AutomatedReasoningPolicyVersion.2](#implementationbedrockautomatedreasoningpolicyversion2), [Implementation.BEDROCK.AutomatedReasoningPolicyVersion.3](#implementationbedrockautomatedreasoningpolicyversion3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Automated Reasoning policy version with `$.tags[*].key`, the tag keys of a list of key/value pairs, on `CreateAutomatedReasoningPolicyVersion` or `TagResource`, separately from its parent policy. Owner and purpose tags help track ownership and the business function each Automated Reasoning policy version supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateAutomatedReasoningPolicyVersion` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.CustomModel.1

An Amazon Bedrock custom model's service role should be assumed only by Amazon Bedrock acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK.CustomModel.6](#threatbedrockcustommodel6)

**Implemented by:** [Implementation.BEDROCK.CustomModel.1](#implementationbedrockcustommodel1), [Implementation.BEDROCK.CustomModel.2](#implementationbedrockcustommodel2)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): When you call `CreateCustomModel` with an Amazon S3 URI source, the `$.roleArn` request parameter identifies your custom model's service role, and the role's trust policy specifies which principals can assume it. Allowing only Amazon Bedrock, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateCustomModel` | `$.roleArn` |

### Mitigation.BEDROCK.CustomModel.2

IAM principals should be restricted to accessing only trusted Amazon Bedrock custom model resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.BEDROCK.CustomModel.4](#threatbedrockcustommodel4)

**Implemented by:** [Implementation.BEDROCK.CustomModel.3](#implementationbedrockcustommodel3)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): An AWS RAM resource share on a custom model in another account can grant your principals access to copy and use it. Amazon Bedrock supports this sharing only between accounts in the same organization in AWS Organizations. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.BEDROCK.CustomModel.3

An Amazon Bedrock custom model should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.CustomModel.1](#threatbedrockcustommodel1), [Threat.BEDROCK.CustomModel.3](#threatbedrockcustommodel3), [Threat.BEDROCK.CustomModel.7](#threatbedrockcustommodel7)

**Implemented by:** [Implementation.BEDROCK.CustomModel.4](#implementationbedrockcustommodel4)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `CreateCustomModel`, `CreateModelCustomizationJob`, and `CreateModelCopyJob` operations accept an AWS KMS customer managed key that encrypts the resulting Amazon Bedrock custom model at rest. Using a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateCustomModel` | `$.modelKmsKeyArn` |
| `bedrock:CreateModelCopyJob` | `$.modelKmsKeyId` |
| `bedrock:CreateModelCustomizationJob` | `$.customModelKmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetCustomModel` | `$.modelIdentifier` |

### Mitigation.BEDROCK.CustomModel.4

An Amazon Bedrock custom model should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.BEDROCK.CustomModel.5](#threatbedrockcustommodel5)

**Implemented by:** [Implementation.BEDROCK.CustomModel.5](#implementationbedrockcustommodel5), [Implementation.BEDROCK.CustomModel.6](#implementationbedrockcustommodel6), [Implementation.BEDROCK.CustomModel.7](#implementationbedrockcustommodel7)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An Amazon Bedrock custom model supports a resource-based policy that specifies who can access it and what actions they can perform. AWS Resource Access Manager (AWS RAM) adds this policy when you share the custom model with other accounts in your organization. The identity perimeter helps restrict access to your custom model to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:DeleteResourcePolicy` | `$.resourceArn` |
| `bedrock:PutResourcePolicy` | `$.resourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetResourcePolicy` | `$.resourceArn` |

### Mitigation.BEDROCK.CustomModel.5

An Amazon Bedrock custom model should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.CustomModel.2](#threatbedrockcustommodel2)

**Implemented by:** [Implementation.BEDROCK.CustomModel.8](#implementationbedrockcustommodel8), [Implementation.BEDROCK.CustomModel.9](#implementationbedrockcustommodel9)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your custom model at creation with a list of key/value pairs in your `CreateCustomModel`, `CreateModelCustomizationJob`, or `CreateModelCopyJob` request, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each custom model supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateCustomModel` | `$.modelTags[*].key` |
| `bedrock:CreateModelCopyJob` | `$.targetModelTags[*].key` |
| `bedrock:CreateModelCustomizationJob` | `$.customModelTags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.CustomModelDeployment.1

An Amazon Bedrock custom model deployment should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.CustomModelDeployment.1](#threatbedrockcustommodeldeployment1)

**Implemented by:** [Implementation.BEDROCK.CustomModelDeployment.1](#implementationbedrockcustommodeldeployment1), [Implementation.BEDROCK.CustomModelDeployment.2](#implementationbedrockcustommodeldeployment2)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag a custom model deployment by passing `$.tags[*].key`, the tag keys of a list of key/value pairs, to `CreateCustomModelDeployment` or calling `TagResource`, separately from the custom model it serves. Owner and purpose tags help track ownership and the business function each custom model deployment supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateCustomModelDeployment` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.EvaluationJob.1

An Amazon Bedrock evaluation job's service role should be assumed only by Amazon Bedrock acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK.EvaluationJob.4](#threatbedrockevaluationjob4)

**Implemented by:** [Implementation.BEDROCK.EvaluationJob.1](#implementationbedrockevaluationjob1), [Implementation.BEDROCK.EvaluationJob.2](#implementationbedrockevaluationjob2), [Implementation.BEDROCK.EvaluationJob.3](#implementationbedrockevaluationjob3)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): The `$.roleArn` request parameter on `CreateEvaluationJob` binds your evaluation job's service role, and that role's trust policy specifies which principals can assume it. Allowing only Amazon Bedrock, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateEvaluationJob` | `$.roleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetEvaluationJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.EvaluationJob.2

An Amazon Bedrock evaluation job should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.EvaluationJob.1](#threatbedrockevaluationjob1), [Threat.BEDROCK.EvaluationJob.3](#threatbedrockevaluationjob3)

**Implemented by:** [Implementation.BEDROCK.EvaluationJob.4](#implementationbedrockevaluationjob4)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): When you create an Amazon Bedrock evaluation job, the `$.customerEncryptionKeyId` request parameter can name a customer managed key. That key, rather than the default Amazon Bedrock owned key, encrypts the temporary copy of your job data that Amazon Bedrock stores. Using a customer managed key gives you control over its lifecycle, including disabling it to make that data unavailable to Amazon Bedrock.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateEvaluationJob` | `$.customerEncryptionKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetEvaluationJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.EvaluationJob.3

An Amazon Bedrock evaluation job should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.EvaluationJob.2](#threatbedrockevaluationjob2)

**Implemented by:** [Implementation.BEDROCK.EvaluationJob.5](#implementationbedrockevaluationjob5), [Implementation.BEDROCK.EvaluationJob.6](#implementationbedrockevaluationjob6)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag an Amazon Bedrock evaluation job with `$.jobTags[*].key`, the tag keys of a list of key-value pairs, when you call `CreateEvaluationJob`, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each evaluation job supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateEvaluationJob` | `$.jobTags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.Guardrail.1

IAM principals should be restricted to accessing only trusted Amazon Bedrock guardrail resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.BEDROCK.Guardrail.4](#threatbedrockguardrail4)

**Implemented by:** [Implementation.BEDROCK.Guardrail.1](#implementationbedrockguardrail1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on an Amazon Bedrock guardrail in another account can grant your principals permission to apply that guardrail and read its configuration. Your principals apply it by calling `ApplyGuardrail` directly or through inference calls such as `InvokeModel` and `Converse`. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.BEDROCK.Guardrail.2

An Amazon Bedrock guardrail should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.Guardrail.1](#threatbedrockguardrail1), [Threat.BEDROCK.Guardrail.3](#threatbedrockguardrail3), [Threat.BEDROCK.Guardrail.5](#threatbedrockguardrail5), [Threat.BEDROCK.Guardrail.7](#threatbedrockguardrail7)

**Implemented by:** [Implementation.BEDROCK.Guardrail.2](#implementationbedrockguardrail2), [Implementation.BEDROCK.Guardrail.3](#implementationbedrockguardrail3), [Implementation.BEDROCK.Guardrail.4](#implementationbedrockguardrail4)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): A customer managed AWS KMS key that you specify in the `$.kmsKeyId` request parameter of `CreateGuardrail` or `UpdateGuardrail` encrypts your Amazon Bedrock guardrail. A numbered version keeps the key the working draft had when the version was created. Using a customer managed key instead of the default AWS owned key gives you control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateGuardrail` | `$.kmsKeyId` |
| `bedrock:UpdateGuardrail` | `$.kmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetGuardrail` | `$.guardrailIdentifier`, `$.guardrailVersion` |

### Mitigation.BEDROCK.Guardrail.3

An Amazon Bedrock guardrail should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.BEDROCK.Guardrail.6](#threatbedrockguardrail6)

**Implemented by:** [Implementation.BEDROCK.Guardrail.5](#implementationbedrockguardrail5), [Implementation.BEDROCK.Guardrail.6](#implementationbedrockguardrail6), [Implementation.BEDROCK.Guardrail.7](#implementationbedrockguardrail7), [Implementation.BEDROCK.Guardrail.8](#implementationbedrockguardrail8), [Implementation.BEDROCK.Guardrail.9](#implementationbedrockguardrail9)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An Amazon Bedrock guardrail supports a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your guardrails to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:DeleteResourcePolicy` | `$.resourceArn` |
| `bedrock:PutResourcePolicy` | `$.resourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetResourcePolicy` | `$.resourceArn` |

### Mitigation.BEDROCK.Guardrail.4

An Amazon Bedrock guardrail should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.Guardrail.2](#threatbedrockguardrail2)

**Implemented by:** [Implementation.BEDROCK.Guardrail.10](#implementationbedrockguardrail10), [Implementation.BEDROCK.Guardrail.11](#implementationbedrockguardrail11), [Implementation.BEDROCK.Guardrail.12](#implementationbedrockguardrail12)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a guardrail through the `$.tags[*].key` request parameter of `CreateGuardrail`, which carries the tag keys of a list of key-value pairs, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each guardrail supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateGuardrail` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.ImportedModel.1

An Amazon Bedrock imported model should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.ImportedModel.1](#threatbedrockimportedmodel1), [Threat.BEDROCK.ImportedModel.3](#threatbedrockimportedmodel3), [Threat.BEDROCK.ImportedModel.4](#threatbedrockimportedmodel4), [Threat.BEDROCK.ImportedModel.5](#threatbedrockimportedmodel5)

**Implemented by:** [Implementation.BEDROCK.ImportedModel.1](#implementationbedrockimportedmodel1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The model import job's `$.importedModelKmsKeyId` request parameter lets you encrypt your Amazon Bedrock imported model at rest with an AWS KMS customer managed key. Using a customer managed key for this encryption gives you full control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.importedModelKmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetImportedModel` | `$.modelIdentifier` |

### Mitigation.BEDROCK.ImportedModel.2

An Amazon Bedrock imported model should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.ImportedModel.2](#threatbedrockimportedmodel2)

**Implemented by:** [Implementation.BEDROCK.ImportedModel.2](#implementationbedrockimportedmodel2), [Implementation.BEDROCK.ImportedModel.3](#implementationbedrockimportedmodel3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag your imported model with `$.importedModelTags[*].key`, the tag keys of a list of key-value pairs, on `CreateModelImportJob` or later by calling `TagResource`, separately from its model import job's tags. Owner and purpose tags help track ownership and the business function each imported model supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.importedModelTags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.InferenceProfile.1

An Amazon Bedrock inference profile should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.InferenceProfile.1](#threatbedrockinferenceprofile1)

**Implemented by:** [Implementation.BEDROCK.InferenceProfile.1](#implementationbedrockinferenceprofile1), [Implementation.BEDROCK.InferenceProfile.2](#implementationbedrockinferenceprofile2), [Implementation.BEDROCK.InferenceProfile.3](#implementationbedrockinferenceprofile3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an application inference profile through `$.tags[*].key`, the tag keys of a list of key-value pairs, when you create it with `CreateInferenceProfile` or later through `TagResource`. Owner and purpose tags help track ownership and the business function each inference profile supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateInferenceProfile` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.MarketplaceModelEndpoint.1

An Amazon Bedrock Marketplace model endpoint's SageMaker AI execution role should be restricted to accessing resources only from expected networks

**Goal:** [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks)

**Addresses:** [Threat.BEDROCK.MarketplaceModelEndpoint.6](#threatbedrockmarketplacemodelendpoint6)

**Implemented by:** [Implementation.BEDROCK.MarketplaceModelEndpoint.1](#implementationbedrockmarketplacemodelendpoint1)

**Scoping** (for [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks)): The `$.endpointConfig.sageMaker.executionRole` request parameter sets your Amazon Bedrock Marketplace model endpoint's SageMaker AI execution role, which Amazon SageMaker AI's own processes on the endpoint's hosting instances use to call AWS services. Restricting those calls to expected networks enforces the network perimeter on your identities and helps prevent the use of those credentials from unexpected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.executionRole`, `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]`, `$.endpointConfig.sageMaker.vpc.subnetIds[*]` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.executionRole`, `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]`, `$.endpointConfig.sageMaker.vpc.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetMarketplaceModelEndpoint` | `$.endpointArn` |

### Mitigation.BEDROCK.MarketplaceModelEndpoint.2

An Amazon Bedrock Marketplace model endpoint's execution role should be assumed only by Amazon SageMaker AI acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK.MarketplaceModelEndpoint.5](#threatbedrockmarketplacemodelendpoint5)

**Implemented by:** [Implementation.BEDROCK.MarketplaceModelEndpoint.2](#implementationbedrockmarketplacemodelendpoint2), [Implementation.BEDROCK.MarketplaceModelEndpoint.3](#implementationbedrockmarketplacemodelendpoint3), [Implementation.BEDROCK.MarketplaceModelEndpoint.4](#implementationbedrockmarketplacemodelendpoint4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): The `$.endpointConfig.sageMaker.executionRole` parameter on `CreateMarketplaceModelEndpoint` and `UpdateMarketplaceModelEndpoint` sets your Marketplace model endpoint's IAM execution role, whose trust policy specifies which principals can assume it. Allowing only Amazon SageMaker AI, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.executionRole` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.executionRole` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetMarketplaceModelEndpoint` | `$.endpointArn` |

### Mitigation.BEDROCK.MarketplaceModelEndpoint.3

An Amazon Bedrock Marketplace model endpoint should be deployed across more than one Availability Zone with the number of instances set to two or more

**Goal:** [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment)

**Addresses:** [Threat.BEDROCK.MarketplaceModelEndpoint.4](#threatbedrockmarketplacemodelendpoint4)

**Implemented by:** [Implementation.BEDROCK.MarketplaceModelEndpoint.5](#implementationbedrockmarketplacemodelendpoint5)

**Scoping** (for [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment)): When `$.endpointConfig.sageMaker.initialInstanceCount` sets your Marketplace model endpoint's number of instances to two or more, Amazon SageMaker AI attempts to distribute them across Availability Zones. Deploying an Amazon Bedrock Marketplace model endpoint across more than one Availability Zone helps keep it available when one Availability Zone fails.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.initialInstanceCount` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.initialInstanceCount` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetMarketplaceModelEndpoint` | `$.endpointArn` |

### Mitigation.BEDROCK.MarketplaceModelEndpoint.4

An Amazon Bedrock Marketplace model endpoint should be in an Amazon VPC

**Goal:** [VPC Deployment](../mitigation-goals.md#vpc-deployment)

**Addresses:** [Threat.BEDROCK.MarketplaceModelEndpoint.1](#threatbedrockmarketplacemodelendpoint1)

**Implemented by:** [Implementation.BEDROCK.MarketplaceModelEndpoint.6](#implementationbedrockmarketplacemodelendpoint6)

**Scoping** (for [VPC Deployment](../mitigation-goals.md#vpc-deployment)): Your Amazon Bedrock Marketplace model endpoint's VPC configuration places network interfaces for its Amazon SageMaker AI hosting infrastructure in your VPC subnets and security groups. Placing an Amazon Bedrock Marketplace model endpoint in a VPC is optional and enables network-level isolation and access controls.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]`, `$.endpointConfig.sageMaker.vpc.subnetIds[*]` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]`, `$.endpointConfig.sageMaker.vpc.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetMarketplaceModelEndpoint` | `$.endpointArn` |

### Mitigation.BEDROCK.MarketplaceModelEndpoint.5

An Amazon Bedrock Marketplace model endpoint's storage volume should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.MarketplaceModelEndpoint.2](#threatbedrockmarketplacemodelendpoint2)

**Implemented by:** [Implementation.BEDROCK.MarketplaceModelEndpoint.7](#implementationbedrockmarketplacemodelendpoint7), [Implementation.BEDROCK.MarketplaceModelEndpoint.8](#implementationbedrockmarketplacemodelendpoint8)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Amazon SageMaker AI encrypts your Amazon Bedrock Marketplace model endpoint's storage volume with the AWS KMS key specified in the `$.endpointConfig.sageMaker.kmsEncryptionKey` request parameter. On instance types with local instance storage, a hardware module encrypts that local storage instead. Encrypting the storage volume with a customer managed key gives you control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.kmsEncryptionKey` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.kmsEncryptionKey` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetMarketplaceModelEndpoint` | `$.endpointArn` |

### Mitigation.BEDROCK.MarketplaceModelEndpoint.6

An Amazon Bedrock Marketplace model endpoint should launch its instances in subnets in more than one Availability Zone

**Goal:** [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)

**Addresses:** [Threat.BEDROCK.MarketplaceModelEndpoint.4](#threatbedrockmarketplacemodelendpoint4)

**Implemented by:** [Implementation.BEDROCK.MarketplaceModelEndpoint.9](#implementationbedrockmarketplacemodelendpoint9), [Implementation.BEDROCK.MarketplaceModelEndpoint.10](#implementationbedrockmarketplacemodelendpoint10)

**Scoping** (for [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)): The `$.endpointConfig.sageMaker.vpc.subnetIds[*]` VPC subnet setting determines where Amazon SageMaker AI launches your Amazon Bedrock Marketplace model endpoint's instances and creates their network interfaces. Placing those network interfaces in more than one Availability Zone provides network-level redundancy and helps keep connectivity available when one zone is disrupted.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.vpc.subnetIds[*]` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.vpc.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetMarketplaceModelEndpoint` | `$.endpointArn` |

### Mitigation.BEDROCK.MarketplaceModelEndpoint.7

An Amazon Bedrock Marketplace model endpoint should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.MarketplaceModelEndpoint.3](#threatbedrockmarketplacemodelendpoint3)

**Implemented by:** [Implementation.BEDROCK.MarketplaceModelEndpoint.11](#implementationbedrockmarketplacemodelendpoint11)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Bedrock Marketplace model endpoint through `CreateMarketplaceModelEndpoint`, whose `$.tags[*].key` request parameter carries the tag keys of a list of key-value pairs. Owner and purpose tags help track ownership and the business function each Amazon Bedrock Marketplace model endpoint supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.tags[*].key` |

### Mitigation.BEDROCK.MarketplaceModelEndpoint.8

An Amazon Bedrock Marketplace model endpoint should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.BEDROCK.MarketplaceModelEndpoint.7](#threatbedrockmarketplacemodelendpoint7)

**Implemented by:** [Implementation.BEDROCK.MarketplaceModelEndpoint.12](#implementationbedrockmarketplacemodelendpoint12), [Implementation.BEDROCK.MarketplaceModelEndpoint.13](#implementationbedrockmarketplacemodelendpoint13)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): When your Amazon Bedrock Marketplace model endpoint has a VPC configuration, the `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]` request parameter associates security groups with the network interfaces that carry model artifact and data transfers through your subnets. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your Marketplace model endpoint.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]` |
| `bedrock:UpdateMarketplaceModelEndpoint` | `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetMarketplaceModelEndpoint` | `$.endpointArn` |

### Mitigation.BEDROCK.ModelCustomizationJob.1

An Amazon Bedrock custom model's model customization job's service role should be assumed only by Amazon Bedrock acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK.ModelCustomizationJob.4](#threatbedrockmodelcustomizationjob4)

**Implemented by:** [Implementation.BEDROCK.ModelCustomizationJob.1](#implementationbedrockmodelcustomizationjob1), [Implementation.BEDROCK.ModelCustomizationJob.2](#implementationbedrockmodelcustomizationjob2), [Implementation.BEDROCK.ModelCustomizationJob.3](#implementationbedrockmodelcustomizationjob3)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): Your custom model's model customization job binds its service role through the `$.roleArn` request parameter, and that role's trust policy specifies which principals can assume it. Allowing only Amazon Bedrock, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.roleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelCustomizationJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.ModelCustomizationJob.2

An Amazon Bedrock custom model's model customization job should be in an Amazon VPC

**Goal:** [VPC Deployment](../mitigation-goals.md#vpc-deployment)

**Addresses:** [Threat.BEDROCK.ModelCustomizationJob.1](#threatbedrockmodelcustomizationjob1)

**Implemented by:** [Implementation.BEDROCK.ModelCustomizationJob.4](#implementationbedrockmodelcustomizationjob4)

**Scoping** (for [VPC Deployment](../mitigation-goals.md#vpc-deployment)): With a VPC configuration, Amazon Bedrock creates elastic network interfaces for a custom model's model customization job in your subnets, with your security groups; a VPC configuration is not supported for the reinforcement fine-tuning customization type. Placing a custom model's model customization job in a VPC is optional and enables network-level isolation and access controls.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.vpcConfig.securityGroupIds[*]`, `$.vpcConfig.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelCustomizationJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.ModelCustomizationJob.3

An Amazon Bedrock custom model's model customization job should have elastic network interfaces (ENIs) in more than one Availability Zone (AZ)

**Goal:** [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)

**Addresses:** [Threat.BEDROCK.ModelCustomizationJob.3](#threatbedrockmodelcustomizationjob3)

**Implemented by:** [Implementation.BEDROCK.ModelCustomizationJob.5](#implementationbedrockmodelcustomizationjob5), [Implementation.BEDROCK.ModelCustomizationJob.6](#implementationbedrockmodelcustomizationjob6)

**Scoping** (for [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)): Amazon Bedrock creates elastic network interfaces for your custom model's model customization job in one of the subnets in `$.vpcConfig.subnetIds[*]`, the job's subnet setting. Placing those network interfaces in more than one Availability Zone provides network-level redundancy and helps keep connectivity available when one zone is disrupted.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.vpcConfig.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelCustomizationJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.ModelCustomizationJob.4

An Amazon Bedrock custom model's model customization job should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.ModelCustomizationJob.2](#threatbedrockmodelcustomizationjob2)

**Implemented by:** [Implementation.BEDROCK.ModelCustomizationJob.7](#implementationbedrockmodelcustomizationjob7), [Implementation.BEDROCK.ModelCustomizationJob.8](#implementationbedrockmodelcustomizationjob8)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a custom model's model customization job through `$.jobTags[*].key`, the tag keys of a list of key-value pairs on `CreateModelCustomizationJob`, or later through `TagResource`, separately from the custom model's tags. Owner and purpose tags help track ownership and the business function each custom model's model customization job supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.jobTags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.ModelCustomizationJob.5

An Amazon Bedrock custom model's model customization job should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.BEDROCK.ModelCustomizationJob.5](#threatbedrockmodelcustomizationjob5)

**Implemented by:** [Implementation.BEDROCK.ModelCustomizationJob.9](#implementationbedrockmodelcustomizationjob9), [Implementation.BEDROCK.ModelCustomizationJob.10](#implementationbedrockmodelcustomizationjob10)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): In an optional VPC configuration, the `$.vpcConfig.securityGroupIds[*]` request parameter can associate security groups with the elastic network interfaces that Amazon Bedrock creates for your custom model's model customization job. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your custom model's model customization job.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelCustomizationJob` | `$.vpcConfig.securityGroupIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelCustomizationJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.ModelImportJob.1

An Amazon Bedrock model import job's service role should be assumed only by Amazon Bedrock acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK.ModelImportJob.4](#threatbedrockmodelimportjob4)

**Implemented by:** [Implementation.BEDROCK.ModelImportJob.1](#implementationbedrockmodelimportjob1), [Implementation.BEDROCK.ModelImportJob.2](#implementationbedrockmodelimportjob2), [Implementation.BEDROCK.ModelImportJob.3](#implementationbedrockmodelimportjob3)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): Your model import job's service role is set through the `$.roleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon Bedrock, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.roleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelImportJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.ModelImportJob.2

An Amazon Bedrock model import job should be in an Amazon VPC

**Goal:** [VPC Deployment](../mitigation-goals.md#vpc-deployment)

**Addresses:** [Threat.BEDROCK.ModelImportJob.1](#threatbedrockmodelimportjob1)

**Implemented by:** [Implementation.BEDROCK.ModelImportJob.4](#implementationbedrockmodelimportjob4)

**Scoping** (for [VPC Deployment](../mitigation-goals.md#vpc-deployment)): For a model import job with a VPC configuration, Amazon Bedrock creates elastic network interfaces in your VPC subnets, associated with your security groups. Placing a model import job in a VPC is optional and enables network-level isolation and access controls.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.vpcConfig.securityGroupIds[*]`, `$.vpcConfig.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelImportJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.ModelImportJob.3

An Amazon Bedrock imported model's model import job should have elastic network interfaces (ENIs) in more than one Availability Zone (AZ)

**Goal:** [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)

**Addresses:** [Threat.BEDROCK.ModelImportJob.3](#threatbedrockmodelimportjob3)

**Implemented by:** [Implementation.BEDROCK.ModelImportJob.5](#implementationbedrockmodelimportjob5), [Implementation.BEDROCK.ModelImportJob.6](#implementationbedrockmodelimportjob6)

**Scoping** (for [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)): Amazon Bedrock creates elastic network interfaces for your imported model's model import job in one of the subnets in `$.vpcConfig.subnetIds[*]`, the job's subnet list. Placing those network interfaces in more than one Availability Zone provides network-level redundancy and helps keep connectivity available when one zone is disrupted.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.vpcConfig.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelImportJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.ModelImportJob.4

An Amazon Bedrock model import job should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.ModelImportJob.2](#threatbedrockmodelimportjob2)

**Implemented by:** [Implementation.BEDROCK.ModelImportJob.7](#implementationbedrockmodelimportjob7), [Implementation.BEDROCK.ModelImportJob.8](#implementationbedrockmodelimportjob8)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a model import job through `$.jobTags[*].key`, the tag keys of a list of key/value pairs, on `CreateModelImportJob` or through `TagResource`, separately from the imported model's tags. Owner and purpose tags help track ownership and the business function each model import job supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.jobTags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.ModelImportJob.5

An Amazon Bedrock model import job should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.BEDROCK.ModelImportJob.5](#threatbedrockmodelimportjob5)

**Implemented by:** [Implementation.BEDROCK.ModelImportJob.9](#implementationbedrockmodelimportjob9), [Implementation.BEDROCK.ModelImportJob.10](#implementationbedrockmodelimportjob10)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): Through `$.vpcConfig.securityGroupIds[*]` in a model import job's VPC configuration, you can associate security groups with the elastic network interfaces Amazon Bedrock creates in your subnets. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your model import job.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelImportJob` | `$.vpcConfig.securityGroupIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelImportJob` | `$.jobIdentifier` |

### Mitigation.BEDROCK.ModelInvocationJob.1

An Amazon Bedrock model invocation job's service role should be assumed only by Amazon Bedrock acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK.ModelInvocationJob.6](#threatbedrockmodelinvocationjob6)

**Implemented by:** [Implementation.BEDROCK.ModelInvocationJob.1](#implementationbedrockmodelinvocationjob1), [Implementation.BEDROCK.ModelInvocationJob.2](#implementationbedrockmodelinvocationjob2), [Implementation.BEDROCK.ModelInvocationJob.3](#implementationbedrockmodelinvocationjob3)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): When you call `CreateModelInvocationJob`, the `$.roleArn` request parameter sets your model invocation job's service role, whose trust policy specifies which principals can assume it. Allowing only Amazon Bedrock, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.roleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelInvocationJob` | `$.jobIdentifier` |
| `bedrock:ListModelInvocationJobs` | *(any parameter)* |

### Mitigation.BEDROCK.ModelInvocationJob.2

An Amazon Bedrock model invocation job should be in an Amazon VPC

**Goal:** [VPC Deployment](../mitigation-goals.md#vpc-deployment)

**Addresses:** [Threat.BEDROCK.ModelInvocationJob.1](#threatbedrockmodelinvocationjob1)

**Implemented by:** [Implementation.BEDROCK.ModelInvocationJob.4](#implementationbedrockmodelinvocationjob4)

**Scoping** (for [VPC Deployment](../mitigation-goals.md#vpc-deployment)): When you call `CreateModelInvocationJob` with a VPC configuration, Amazon Bedrock creates elastic network interfaces for your model invocation job in your VPC subnets, with your security groups. Placing a model invocation job in a VPC is optional and enables network-level isolation and access controls.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.vpcConfig.securityGroupIds[*]`, `$.vpcConfig.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelInvocationJob` | `$.jobIdentifier` |
| `bedrock:ListModelInvocationJobs` | *(any parameter)* |

### Mitigation.BEDROCK.ModelInvocationJob.3

An Amazon Bedrock model invocation job's output data should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.ModelInvocationJob.2](#threatbedrockmodelinvocationjob2), [Threat.BEDROCK.ModelInvocationJob.4](#threatbedrockmodelinvocationjob4)

**Implemented by:** [Implementation.BEDROCK.ModelInvocationJob.5](#implementationbedrockmodelinvocationjob5)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The AWS KMS key you name in the `$.outputDataConfig.s3OutputDataConfig.s3EncryptionKeyId` request parameter of `CreateModelInvocationJob` encrypts your Amazon Bedrock model invocation job's output data. Using a customer managed key for that encryption gives you full control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.outputDataConfig.s3OutputDataConfig.s3EncryptionKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelInvocationJob` | `$.jobIdentifier` |
| `bedrock:ListModelInvocationJobs` | *(any parameter)* |

### Mitigation.BEDROCK.ModelInvocationJob.4

An Amazon Bedrock model invocation job should have elastic network interfaces (ENIs) in more than one Availability Zone (AZ)

**Goal:** [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)

**Addresses:** [Threat.BEDROCK.ModelInvocationJob.5](#threatbedrockmodelinvocationjob5)

**Implemented by:** [Implementation.BEDROCK.ModelInvocationJob.6](#implementationbedrockmodelinvocationjob6), [Implementation.BEDROCK.ModelInvocationJob.7](#implementationbedrockmodelinvocationjob7)

**Scoping** (for [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)): Amazon Bedrock creates your model invocation job's elastic network interfaces (ENIs) in one of the subnets you list in the `$.vpcConfig.subnetIds[*]` VPC subnet setting. Placing those network interfaces in more than one Availability Zone provides network-level redundancy and helps keep connectivity available when one zone is disrupted.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.vpcConfig.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelInvocationJob` | `$.jobIdentifier` |
| `bedrock:ListModelInvocationJobs` | *(any parameter)* |

### Mitigation.BEDROCK.ModelInvocationJob.5

An Amazon Bedrock model invocation job should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.ModelInvocationJob.3](#threatbedrockmodelinvocationjob3)

**Implemented by:** [Implementation.BEDROCK.ModelInvocationJob.8](#implementationbedrockmodelinvocationjob8), [Implementation.BEDROCK.ModelInvocationJob.9](#implementationbedrockmodelinvocationjob9)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a model invocation job by setting `$.tags[*].key`, the tag keys of a list of key/value pairs, on `CreateModelInvocationJob` or later by calling `TagResource`. Owner and purpose tags help track ownership and the business function each model invocation job supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.ModelInvocationJob.6

An Amazon Bedrock model invocation job should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.BEDROCK.ModelInvocationJob.7](#threatbedrockmodelinvocationjob7)

**Implemented by:** [Implementation.BEDROCK.ModelInvocationJob.10](#implementationbedrockmodelinvocationjob10), [Implementation.BEDROCK.ModelInvocationJob.11](#implementationbedrockmodelinvocationjob11)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): You can associate security groups with a model invocation job through `$.vpcConfig.securityGroupIds[*]` in its VPC configuration to govern traffic on the elastic network interfaces (ENIs) that Amazon Bedrock creates in your subnets. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your model invocation job.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateModelInvocationJob` | `$.vpcConfig.securityGroupIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelInvocationJob` | `$.jobIdentifier` |
| `bedrock:ListModelInvocationJobs` | *(any parameter)* |

### Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1

An Amazon Bedrock model invocation logging configuration should be configured to send model invocation logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.BEDROCK.ModelInvocationLoggingConfiguration.2](#threatbedrockmodelinvocationloggingconfiguration2), [Threat.BEDROCK.ModelInvocationLoggingConfiguration.3](#threatbedrockmodelinvocationloggingconfiguration3)

**Implemented by:** [Implementation.BEDROCK.ModelInvocationLoggingConfiguration.1](#implementationbedrockmodelinvocationloggingconfiguration1), [Implementation.BEDROCK.ModelInvocationLoggingConfiguration.2](#implementationbedrockmodelinvocationloggingconfiguration2)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): Amazon Bedrock delivers model invocation logs, which record the request data, response data and metadata of supported `bedrock-runtime` model invocations in your account and Region, to the CloudWatch Logs log group that your model invocation logging configuration specifies. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:PutModelInvocationLoggingConfiguration` | `$.loggingConfig.audioDataDeliveryEnabled`, `$.loggingConfig.cloudWatchConfig.logGroupName`, `$.loggingConfig.cloudWatchConfig.roleArn`, `$.loggingConfig.embeddingDataDeliveryEnabled`, `$.loggingConfig.imageDataDeliveryEnabled`, `$.loggingConfig.textDataDeliveryEnabled`, `$.loggingConfig.videoDataDeliveryEnabled` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelInvocationLoggingConfiguration` | *(any parameter)* |

### Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2

An Amazon Bedrock model invocation logging configuration's service role should be assumed only by Amazon Bedrock acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK.ModelInvocationLoggingConfiguration.1](#threatbedrockmodelinvocationloggingconfiguration1)

**Implemented by:** [Implementation.BEDROCK.ModelInvocationLoggingConfiguration.3](#implementationbedrockmodelinvocationloggingconfiguration3), [Implementation.BEDROCK.ModelInvocationLoggingConfiguration.4](#implementationbedrockmodelinvocationloggingconfiguration4), [Implementation.BEDROCK.ModelInvocationLoggingConfiguration.5](#implementationbedrockmodelinvocationloggingconfiguration5)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): For CloudWatch Logs delivery, you can pass your model invocation logging configuration's service role in the `$.loggingConfig.cloudWatchConfig.roleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon Bedrock, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:PutModelInvocationLoggingConfiguration` | `$.loggingConfig.cloudWatchConfig.roleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetModelInvocationLoggingConfiguration` | *(any parameter)* |

### Mitigation.BEDROCK.OrganizationDataRetentionStorage.1

An Amazon Bedrock organization data retention storage's retained data should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK.OrganizationDataRetentionStorage.1](#threatbedrockorganizationdataretentionstorage1), [Threat.BEDROCK.OrganizationDataRetentionStorage.2](#threatbedrockorganizationdataretentionstorage2)

**Implemented by:** [Implementation.BEDROCK.OrganizationDataRetentionStorage.1](#implementationbedrockorganizationdataretentionstorage1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): With a customer-managed destination, Amazon Bedrock encrypts your organization data retention storage's retained data with the customer managed key in the `$.storageConfiguration.kmsKeyArn` request parameter. This data is the inference inputs and outputs that Amazon Bedrock retains for automated safety review from every account that inherits this configuration. Using a customer managed key gives you full control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:PutOrganizationDataRetentionStorage` | `$.storageConfiguration.kmsKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:GetOrganizationDataRetentionStorage` | `$.modelProvider` |

### Mitigation.BEDROCK.Project.1

An Amazon Bedrock project should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.Project.1](#threatbedrockproject1)

**Implemented by:** [Implementation.BEDROCK.Project.1](#implementationbedrockproject1), [Implementation.BEDROCK.Project.2](#implementationbedrockproject2)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Bedrock project through the `$.tags[*].key` parameter, which carries the tag keys of a list of key/value pairs in `CreateProject` or `TagResource` requests. Owner and purpose tags help track ownership and the business function each project supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateProject` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.PromptRouter.1

An Amazon Bedrock prompt router should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.PromptRouter.1](#threatbedrockpromptrouter1)

**Implemented by:** [Implementation.BEDROCK.PromptRouter.1](#implementationbedrockpromptrouter1), [Implementation.BEDROCK.PromptRouter.2](#implementationbedrockpromptrouter2), [Implementation.BEDROCK.PromptRouter.3](#implementationbedrockpromptrouter3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag a configured Amazon Bedrock prompt router through `$.tags[*].key`, the tag keys of a list of key/value pairs, on `CreatePromptRouter`, or afterward through `TagResource`. Owner and purpose tags help track ownership and the business function each prompt router supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreatePromptRouter` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

### Mitigation.BEDROCK.ProvisionedModelThroughput.1

An Amazon Bedrock provisioned model throughput should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK.ProvisionedModelThroughput.1](#threatbedrockprovisionedmodelthroughput1)

**Implemented by:** [Implementation.BEDROCK.ProvisionedModelThroughput.1](#implementationbedrockprovisionedmodelthroughput1), [Implementation.BEDROCK.ProvisionedModelThroughput.2](#implementationbedrockprovisionedmodelthroughput2)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a provisioned model throughput by setting `$.tags[*].key`, the tag keys of a list of key/value pairs, when calling `CreateProvisionedModelThroughput` or, later, `TagResource`. Owner and purpose tags help track ownership and the business function each provisioned model throughput supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock:CreateProvisionedModelThroughput` | `$.tags[*].key` |
| `bedrock:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock:ListTagsForResource` | `$.resourceARN` |

---

## Implementations

### Implementation.BEDROCK.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |
| `bedrock:CreateModelInvocationJob` | `arn:aws:bedrock:*::foundation-model/*` |  |

**Implements:** [Mitigation.BEDROCK.1](#mitigationbedrock1)

**Scoping** (for [Mitigation.BEDROCK.1](#mitigationbedrock1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Bedrock API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon Bedrock resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Data perimeter** (for [Mitigation.BEDROCK.1](#mitigationbedrock1)): Amazon Bedrock owns its foundation models, so the `aws:ResourceOrgID` condition key cannot match them to your organization. This implementation guidance lists service-owned foundation models (`arn:aws:bedrock:*::foundation-model/*`) in the `Resource` element of a statement for `bedrock:CreateModelInvocationJob`. Without this exception, `CreateModelInvocationJob` calls through your endpoint that use foundation models are restricted. Review the service-owned resources list for other resources that AWS services own and that you might access from your networks.
- [Amazon Bedrock VPC endpoint policy example](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)
- [Service-owned resources](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_owned_resources.md)

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock:CreateAutomatedReasoningPolicyTestCase`
- `bedrock:ExportAutomatedReasoningPolicyVersion`
- `bedrock:GetGuardrail`
- `bedrock:StartAutomatedReasoningPolicyBuildWorkflow`

**Implements:** [Mitigation.BEDROCK.1](#mitigationbedrock1)

**Scoping** (for [Mitigation.BEDROCK.1](#mitigationbedrock1)): This implementation guidance recommends recording Amazon Bedrock API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.BEDROCK.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.2](#mitigationbedrock2)

**Scoping** (for [Mitigation.BEDROCK.2](#mitigationbedrock2)): This implementation guidance recommends governing Amazon Bedrock API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Bedrock API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK.4

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock:GetAutomatedReasoningPolicyBuildWorkflowResultAssets`
- `bedrock:StartAutomatedReasoningPolicyBuildWorkflow`

**Implements:** [Mitigation.BEDROCK.2](#mitigationbedrock2)

**Scoping** (for [Mitigation.BEDROCK.2](#mitigationbedrock2)): This implementation guidance recommends recording Amazon Bedrock API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.BEDROCK.AccountDataRetentionStorage.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:GetAccountDataRetentionStorage` with `$.modelProvider`; check `$.storageDestination`, `$.storageConfiguration.kmsKeyArn`
2. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK.AccountDataRetentionStorage.1](#mitigationbedrockaccountdataretentionstorage1)

**Scoping** (for [Mitigation.BEDROCK.AccountDataRetentionStorage.1](#mitigationbedrockaccountdataretentionstorage1)): This implementation guidance recommends reading `$.storageConfiguration.kmsKeyArn`, the key that encrypts your Amazon Bedrock account data retention storage's retained data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging account data retention storages whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.AdvancedPromptOptimizationJob.1

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `s3:GetObject` — `$.Bucket`, `$.Key`

**Implements:** [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1)

**Scoping** (for [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1)): This implementation guidance recommends recording `GetObject` calls against your advanced prompt optimization job's output data, along with the identity that made each call. Recording those calls helps you detect and investigate authorized-but-unexpected access to the data protected by your customer managed key.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record the calls it names. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.BEDROCK.AdvancedPromptOptimizationJob.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListAdvancedPromptOptimizationJobs`; check `$.jobSummaries[*].jobArn`
2. Call `bedrock:GetAdvancedPromptOptimizationJob` with `$.jobIdentifier`; check `$.encryptionKeyArn`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1)

**Scoping** (for [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1)): This implementation guidance recommends reading `$.encryptionKeyArn`, the KMS key that encrypts your advanced prompt optimization job's output data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging advanced prompt optimization jobs whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.AdvancedPromptOptimizationJob.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListAdvancedPromptOptimizationJobs`; check `$.jobSummaries[*].jobArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2)

**Scoping** (for [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2)): This implementation guidance recommends reading `$.tags[*].key` on each advanced prompt optimization job listed through `$.jobSummaries[*].jobArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each advanced prompt optimization job to an accountable owner and the business function it supports.

### Implementation.BEDROCK.AdvancedPromptOptimizationJob.4

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateAdvancedPromptOptimizationJob` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:advanced-prompt-optimization-job/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:advanced-prompt-optimization-job/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2)

**Scoping** (for [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2)): This implementation guidance recommends restricting `bedrock:CreateAdvancedPromptOptimizationJob` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock advanced prompt optimization job without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.AutomatedReasoningPolicy.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::AutomatedReasoningPolicy`: `$.KmsKeyId`

**Implements:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1)

**Scoping** (for [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1)): This implementation guidance recommends validating `$.KmsKeyId`, the KMS key that encrypts your Automated Reasoning policy and its associated artifacts at rest, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Automated Reasoning policy from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK.AutomatedReasoningPolicy.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::AutomatedReasoningPolicy`: `$.configuration.KmsKeyArn`

**Implements:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1)

**Scoping** (for [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1)): This implementation guidance recommends reading `$.configuration.KmsKeyArn`, the key that encrypts your Automated Reasoning policy, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging Automated Reasoning policies whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.AutomatedReasoningPolicy.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::AutomatedReasoningPolicy`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2)

**Scoping** (for [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Automated Reasoning policy that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK.AutomatedReasoningPolicy.4

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::AutomatedReasoningPolicy`: `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2)

**Scoping** (for [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2)): This implementation guidance recommends reading `$.tags[*].key` on each Automated Reasoning policy and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Automated Reasoning policy to an accountable owner and the business function it supports.

### Implementation.BEDROCK.AutomatedReasoningPolicy.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateAutomatedReasoningPolicy` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:automated-reasoning-policy/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:automated-reasoning-policy/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2)

**Scoping** (for [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2)): This implementation guidance recommends restricting `bedrock:CreateAutomatedReasoningPolicy` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Automated Reasoning policy without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.AutomatedReasoningPolicyVersion.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::AutomatedReasoningPolicyVersion`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1)

**Scoping** (for [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Automated Reasoning policy version that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK.AutomatedReasoningPolicyVersion.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::AutomatedReasoningPolicyVersion`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1)

**Scoping** (for [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Automated Reasoning policy version and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Automated Reasoning policy version to an accountable owner and the business function it supports.

### Implementation.BEDROCK.AutomatedReasoningPolicyVersion.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateAutomatedReasoningPolicyVersion` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:automated-reasoning-policy/*:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:automated-reasoning-policy/*:*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1)

**Scoping** (for [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1)): This implementation guidance recommends restricting `bedrock:CreateAutomatedReasoningPolicyVersion` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Automated Reasoning policy version without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.CustomModel.1

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `bedrock.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK.CustomModel.1](#mitigationbedrockcustommodel1)

**Scoping** (for [Mitigation.BEDROCK.CustomModel.1](#mitigationbedrockcustommodel1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Bedrock custom model's service role, `$.roleArn`, to the `bedrock.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Bedrock from assuming the role on behalf of Amazon Bedrock resources outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK.CustomModel.2

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.CustomModel.1](#mitigationbedrockcustommodel1)

**Scoping** (for [Mitigation.BEDROCK.CustomModel.1](#mitigationbedrockcustommodel1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Bedrock custom model's service role, `$.roleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK.CustomModel.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.CustomModel.2](#mitigationbedrockcustommodel2)

**Scoping** (for [Mitigation.BEDROCK.CustomModel.2](#mitigationbedrockcustommodel2)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Bedrock API calls. As a result, your identities are restricted from accessing custom models outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.BEDROCK.CustomModel.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListCustomModels` with `$.isOwned`; check `$.modelSummaries[*].modelArn`
2. Call `bedrock:GetCustomModel` with `$.modelIdentifier`; check `$.modelKmsKeyArn`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3)

**Scoping** (for [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3)): This implementation guidance recommends reading `$.modelKmsKeyArn`, the KMS key that encrypts the custom model at rest, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging custom models whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.CustomModel.5

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock:PutResourcePolicy` — `$.resourcePolicy`

**Implements:** [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4)

**Scoping** (for [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4)): This implementation guidance recommends monitoring CloudTrail management events for `PutResourcePolicy` calls and reviewing `$.resourcePolicy`, the resource-based policy that grants access to your custom model. Flagging policies that grant access to identities outside your organization helps you detect changes that weaken your identity perimeter.

**Data perimeter:** Use CloudTrail management events to monitor `PutResourcePolicy` calls in your environment. Inspect `$.resourcePolicy`, the JSON policy document that defines access to your custom model. If a policy grants access to identities outside your organization, remediate it with the responsive controls of your choice.
- [PutResourcePolicy resourcePolicy request parameter](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutResourcePolicy.html#bedrock-PutResourcePolicy-request-resourcePolicy)
- [Amazon Bedrock PutResourcePolicy API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutResourcePolicy.html)

### Implementation.BEDROCK.CustomModel.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListCustomModels` with `$.isOwned`; check `$.modelSummaries[*].modelArn`
2. Call `bedrock:GetResourcePolicy` with `$.resourceArn`; check `$.resourcePolicy`
3. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
4. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4)

**Scoping** (for [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4)): This implementation guidance recommends reading `$.resourcePolicy`, your custom model's resource-based policy, and evaluating it for access beyond your reference policy, grants of permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your custom model that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK.CustomModel.7

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:PutResourcePolicy` | `arn:aws:bedrock:*:*:custom-model/*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4)

**Scoping** (for [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `bedrock:PutResourcePolicy` on your custom models. As a result, principals without this exception tag are restricted from setting `$.resourcePolicy`, the resource-based policy that defines who can access your custom model.

**Data perimeter:** Resource control policies (RCPs) do not yet support Amazon Bedrock custom models. Restricting `bedrock:PutResourcePolicy` to select principals in a service control policy (SCP) helps control who can write resource-based policies on your custom models. This supports the identity perimeter objective that only trusted identities can access your resources.
- [Amazon Bedrock API Reference: PutResourcePolicy](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutResourcePolicy.html)
- [Data perimeter example SCP: restrict resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.BEDROCK.CustomModel.8

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListCustomModels`; check `$.modelSummaries[*].modelArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5)

**Scoping** (for [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5)): This implementation guidance recommends reading `$.tags[*].key` on each custom model listed through `$.modelSummaries[*].modelArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each custom model to an accountable owner and the business function it supports.

### Implementation.BEDROCK.CustomModel.9

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateCustomModel`, `bedrock:CreateModelCopyJob`, `bedrock:CreateModelCustomizationJob` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:custom-model/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:custom-model/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5)

**Scoping** (for [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5)): This implementation guidance recommends restricting `bedrock:CreateCustomModel`, `bedrock:CreateModelCustomizationJob`, and `bedrock:CreateModelCopyJob` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock custom model without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.CustomModelDeployment.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListCustomModelDeployments`; check `$.modelDeploymentSummaries[*].customModelDeploymentArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1)

**Scoping** (for [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock custom model deployment listed through `$.modelDeploymentSummaries[*].customModelDeploymentArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each custom model deployment to an accountable owner and the business function it supports.

### Implementation.BEDROCK.CustomModelDeployment.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateCustomModelDeployment` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:custom-model-deployment/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:custom-model-deployment/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1)

**Scoping** (for [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1)): This implementation guidance recommends restricting `bedrock:CreateCustomModelDeployment` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a custom model deployment without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.EvaluationJob.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListEvaluationJobs`; check `$.jobSummaries[*].jobArn`
2. Call `bedrock:GetEvaluationJob` with `$.jobIdentifier`; check `$.roleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1)

**Scoping** (for [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1)): This implementation guidance recommends reading `$.roleArn`, your evaluation job's service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK.EvaluationJob.2

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `bedrock.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1)

**Scoping** (for [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Bedrock evaluation job's service role, `$.roleArn`, to the `bedrock.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Bedrock from assuming the role on behalf of evaluation jobs outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK.EvaluationJob.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1)

**Scoping** (for [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Bedrock evaluation job's service role, `$.roleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK.EvaluationJob.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListEvaluationJobs`; check `$.jobSummaries[*].jobArn`
2. Call `bedrock:GetEvaluationJob` with `$.jobIdentifier`; check `$.customerEncryptionKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK.EvaluationJob.2](#mitigationbedrockevaluationjob2)

**Scoping** (for [Mitigation.BEDROCK.EvaluationJob.2](#mitigationbedrockevaluationjob2)): This implementation guidance recommends reading `$.customerEncryptionKeyId`, the KMS key that encrypts the temporary copy of your evaluation job's data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging evaluation jobs whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.EvaluationJob.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListEvaluationJobs`; check `$.jobSummaries[*].jobArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3)

**Scoping** (for [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3)): This implementation guidance recommends reading `$.tags[*].key` on each evaluation job listed through `$.jobSummaries[*].jobArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each evaluation job to an accountable owner and the business function it supports.

### Implementation.BEDROCK.EvaluationJob.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateEvaluationJob` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:evaluation-job/*`, `arn:aws:bedrock:*:*:model-evaluation-job/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:evaluation-job/*`, `arn:aws:bedrock:*:*:model-evaluation-job/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3)

**Scoping** (for [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3)): This implementation guidance recommends restricting `bedrock:CreateEvaluationJob` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock evaluation job without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.Guardrail.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.Guardrail.1](#mitigationbedrockguardrail1)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.1](#mitigationbedrockguardrail1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Bedrock API calls. As a result, your identities are restricted from accessing guardrails outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.BEDROCK.Guardrail.2

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Guardrail`: `$.KmsKeyArn`

**Implements:** [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)): This implementation guidance recommends validating `$.KmsKeyArn`, the ARN of the AWS KMS key that encrypts your guardrail, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon Bedrock guardrail from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK.Guardrail.3

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-runtime:ApplyGuardrail` — `$.guardrailIdentifier`, `$.guardrailVersion`

**Implements:** [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)): This implementation guidance recommends recording `ApplyGuardrail` calls against your Amazon Bedrock guardrail, along with the identity that made each call. Recording those calls helps you detect and investigate authorized-but-unexpected access to the data protected by your customer managed key.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record the calls it names. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.BEDROCK.Guardrail.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListGuardrails`; check `$.guardrails[*].arn`
2. Call `bedrock:ListGuardrails` with `$.guardrailIdentifier`; check `$.guardrails[*].version`
3. Call `bedrock:GetGuardrail` with `$.guardrailIdentifier`, `$.guardrailVersion`; check `$.kmsKeyArn`
4. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2)): This implementation guidance recommends reading `$.kmsKeyArn`, the AWS KMS key that encrypts your guardrail, as the working draft and each numbered version report it and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for each key. Flagging guardrails whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.Guardrail.5

*Resource policy — Preventive*

Attaches to `AWS::Bedrock::Guardrail` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:ApplyGuardrail`, `bedrock:GetGuardrail` | `arn:${Partition}:bedrock:${Region}:${Account}:guardrail/${GuardrailId}` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)): This implementation guidance recommends governing Amazon Bedrock API calls against your guardrail with the `aws:PrincipalOrgID` condition key in its resource-based policy. These conditions help prevent identities outside your organization from accessing your guardrail, including applying the guardrail or reading the guardrail configuration.

### Implementation.BEDROCK.Guardrail.6

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::ResourcePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)): This implementation guidance recommends validating `$.PolicyDocument`, the resource-based policy on your Amazon Bedrock guardrail, before provisioning the guardrail's resource-based policy. The hook helps prevent a policy that can grant access beyond your reference policy, or permissions you specify, from being provisioned.

**Data perimeter** (for [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)): The resource-based policy on your guardrail grants identities permission to apply the guardrail or read its configuration. A hook on `AWS::Bedrock::ResourcePolicy` validates `$.PolicyDocument` before the policy is provisioned. This helps prevent developers from specifying a policy that grants permissions to identities beyond the trusted identities your reference policy allowlists. The hook supports your identity perimeter, where only trusted identities can access your resources.
- [AWS::Bedrock::ResourcePolicy resource type](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-bedrock-resourcepolicy.html)
- [PolicyDocument property of AWS::Bedrock::ResourcePolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-bedrock-resourcepolicy.html#cfn-bedrock-resourcepolicy-policydocument)

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK.Guardrail.7

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock:PutResourcePolicy` — `$.resourcePolicy`

**Implements:** [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)): This implementation guidance recommends monitoring CloudTrail management events for `PutResourcePolicy` and reviewing `$.resourcePolicy`, the resource-based policy document each call attaches to your guardrail. Flagging policy changes that let more principals apply or read your guardrail helps you confirm that the policy grants access only to trusted identities.

**Data perimeter:** Monitoring `PutResourcePolicy` calls supports the identity perimeter objective that only trusted identities can access your guardrail. Reviewing `$.resourcePolicy` and the identity that made each call helps you detect a grant you did not intend. If necessary, you can remediate it with the responsive controls you choose.
- [PutResourcePolicy resourcePolicy request parameter](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutResourcePolicy.html#bedrock-PutResourcePolicy-request-resourcePolicy)
- [Amazon Bedrock PutResourcePolicy API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutResourcePolicy.html)

### Implementation.BEDROCK.Guardrail.8

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListGuardrails`; check `$.guardrails[*].arn`
2. Call `bedrock:GetResourcePolicy` with `$.resourceArn`; check `$.resourcePolicy`
3. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
4. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result`

**Implements:** [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)): This implementation guidance recommends reading `$.resourcePolicy`, the guardrail's resource-based policy, and evaluating it for access beyond your reference policy and for permissions you specify. Flagging those grants helps you detect access to your guardrail that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK.Guardrail.9

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:PutResourcePolicy` | `arn:aws:bedrock:*:*:guardrail/*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `bedrock:PutResourcePolicy` requests against your guardrails. This condition helps prevent principals without that exclusion tag from changing `$.resourcePolicy`, the resource-based policy that grants access to apply or read your guardrail.

**Data perimeter:** Resource control policies (RCPs) don't yet support Amazon Bedrock guardrails. A guardrail's resource-based policy can grant principals in other accounts of your organization access to apply or read it. Restricting `bedrock:PutResourcePolicy` to select principals helps prevent other principals in your accounts from widening that access.
- [PutResourcePolicy - Amazon Bedrock API Reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_PutResourcePolicy.html)
- [Example SCP: Restrict resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.BEDROCK.Guardrail.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Guardrail`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock guardrail that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK.Guardrail.11

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::Guardrail`: `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock guardrail and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock guardrail to an accountable owner and the business function it supports.

### Implementation.BEDROCK.Guardrail.12

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateGuardrail` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:guardrail/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:guardrail/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4)

**Scoping** (for [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4)): This implementation guidance recommends restricting `bedrock:CreateGuardrail` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock guardrail without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.ImportedModel.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListImportedModels`; check `$.modelSummaries[*].modelArn`
2. Call `bedrock:GetImportedModel` with `$.modelIdentifier`; check `$.modelKmsKeyArn`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1)

**Scoping** (for [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1)): This implementation guidance recommends reading `$.modelKmsKeyArn`, the key that encrypts your imported model at rest, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging imported models whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.ImportedModel.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListImportedModels`; check `$.modelSummaries[*].modelArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2)

**Scoping** (for [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock imported model listed through `$.modelSummaries[*].modelArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each imported model to an accountable owner and the business function it supports.

### Implementation.BEDROCK.ImportedModel.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateModelImportJob` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:imported-model/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:imported-model/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2)

**Scoping** (for [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2)): This implementation guidance recommends restricting `bedrock:CreateModelImportJob` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an imported model without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.InferenceProfile.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::ApplicationInferenceProfile`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1)

**Scoping** (for [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock application inference profile that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK.InferenceProfile.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::ApplicationInferenceProfile`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1)

**Scoping** (for [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Amazon Bedrock application inference profile and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each application inference profile to an accountable owner and the business function it supports.

### Implementation.BEDROCK.InferenceProfile.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateInferenceProfile` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:application-inference-profile/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:application-inference-profile/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1)

**Scoping** (for [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1)): This implementation guidance recommends restricting `bedrock:CreateInferenceProfile` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an application inference profile without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.MarketplaceModelEndpoint.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalTag/dp:exclude:network`, `aws:PrincipalTag/dp:include:network`, `aws:SourceIp`, `aws:SourceVpc` (alternatives: `aws:SourceVpce`), `aws:ViaAWSService` |
| `*` | `*` | `aws:RequestedRegion`, `aws:SourceVpc` |

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.1](#mitigationbedrockmarketplacemodelendpoint1)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.1](#mitigationbedrockmarketplacemodelendpoint1)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:include:network`, `aws:SourceIp`, and `aws:SourceVpc` condition keys in a service control policy (SCP), pairing `aws:SourceVpc` with `aws:RequestedRegion`. These conditions help restrict requests made with your Amazon Bedrock Marketplace model endpoint's SageMaker AI execution role credentials to expected networks, while exempting AWS services that call through forward access sessions (`aws:ViaAWSService`). Apply the tag only to the SageMaker AI execution role of Amazon Bedrock Marketplace model endpoints that have a VPC configuration (`$.endpointConfig.sageMaker.vpc.subnetIds[*]` and `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]`), because without one an Amazon Bedrock Marketplace model endpoint's requests originate from an AWS-managed network, outside your expected networks.

**Reference:** To restrict access to expected networks at scale, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Because VPC IDs are unique only within a Region, pair `aws:SourceVpc` with `aws:RequestedRegion`. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalTag/tag-key` to apply the restriction to principals whose credentials can be used outside your expected networks, tagged with the selected key and value. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)
- [SCP sample: network perimeter policy with aws:VpceOrgID](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/network_perimeter_vpceorgid_scp.json)
- [SCP sample: network perimeter policy with aws:SourceVpc](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/network_perimeter_sourcevpc_scp.json)

### Implementation.BEDROCK.MarketplaceModelEndpoint.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListMarketplaceModelEndpoints`; check `$.marketplaceModelEndpoints[*].endpointArn`
2. Call `bedrock:GetMarketplaceModelEndpoint` with `$.endpointArn`; check `$.marketplaceModelEndpoint.endpointConfig.sageMaker.executionRole`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2)): This implementation guidance recommends reading `$.marketplaceModelEndpoint.endpointConfig.sageMaker.executionRole`, your Marketplace model endpoint's execution role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK.MarketplaceModelEndpoint.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `sagemaker.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Bedrock Marketplace model endpoint's IAM execution role, `$.endpointConfig.sageMaker.executionRole`, to the `sagemaker.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon SageMaker AI from assuming the role on behalf of SageMaker AI resources in accounts outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK.MarketplaceModelEndpoint.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Bedrock Marketplace model endpoint's IAM execution role, `$.endpointConfig.sageMaker.executionRole`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK.MarketplaceModelEndpoint.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListMarketplaceModelEndpoints`; check `$.marketplaceModelEndpoints[*].endpointArn`
2. Call `bedrock:GetMarketplaceModelEndpoint` with `$.endpointArn`; check `$.marketplaceModelEndpoint.endpointConfig.sageMaker.initialInstanceCount`

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.3](#mitigationbedrockmarketplacemodelendpoint3)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.3](#mitigationbedrockmarketplacemodelendpoint3)): This implementation guidance recommends reading `$.marketplaceModelEndpoint.endpointConfig.sageMaker.initialInstanceCount`, the endpoint's instance count, from the `GetMarketplaceModelEndpoint` response. Flagging Amazon Bedrock Marketplace model endpoints reporting fewer than two instances helps you detect inference capacity confined to a single Availability Zone.

### Implementation.BEDROCK.MarketplaceModelEndpoint.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListMarketplaceModelEndpoints`; check `$.marketplaceModelEndpoints[*].endpointArn`
2. Call `bedrock:GetMarketplaceModelEndpoint` with `$.endpointArn`; check `$.marketplaceModelEndpoint.endpointConfig.sageMaker.vpc.subnetIds[*]`, `$.marketplaceModelEndpoint.endpointConfig.sageMaker.vpc.securityGroupIds[*]`

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.4](#mitigationbedrockmarketplacemodelendpoint4)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.4](#mitigationbedrockmarketplacemodelendpoint4)): This implementation guidance recommends flagging Amazon Bedrock Marketplace model endpoints whose `$.marketplaceModelEndpoint.endpointConfig.sageMaker.vpc.subnetIds[*]` and `$.marketplaceModelEndpoint.endpointConfig.sageMaker.vpc.securityGroupIds[*]`, the endpoint's VPC configuration, are absent or empty. Surfacing them helps you detect Amazon SageMaker AI hosting instances that run without an attachment to your VPC subnets.

### Implementation.BEDROCK.MarketplaceModelEndpoint.7

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListMarketplaceModelEndpoints`; check `$.marketplaceModelEndpoints[*].endpointArn`
2. Call `bedrock:GetMarketplaceModelEndpoint` with `$.endpointArn`; check `$.marketplaceModelEndpoint.endpointConfig.sageMaker.kmsEncryptionKey`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5)): This implementation guidance recommends reading `$.marketplaceModelEndpoint.endpointConfig.sageMaker.kmsEncryptionKey`, the key that encrypts the storage volume of your endpoint's hosting instance, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging Amazon Bedrock Marketplace model endpoints whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.MarketplaceModelEndpoint.8

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sagemaker:CreateEndpointConfig` | `arn:aws:sagemaker:*:*:endpoint-config/*` | `aws:CalledViaLast`, `sagemaker:VolumeKmsKeyArn` |

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5)): This implementation guidance recommends applying the `sagemaker:VolumeKmsKeyArn` condition key in a service control policy (SCP) to govern `sagemaker:CreateEndpointConfig`. This condition helps prevent creating an Amazon Bedrock Marketplace model endpoint without an approved customer managed key at `$.endpointConfig.sageMaker.kmsEncryptionKey`, the KMS key for the hosting instance's storage volume.

### Implementation.BEDROCK.MarketplaceModelEndpoint.9

*Guidance — Directive*

Configure your Amazon Bedrock Marketplace model endpoint with two or more subnets that are in different Availability Zones. You set these subnets in `$.endpointConfig.sageMaker.vpc.subnetIds[*]` when you call `CreateMarketplaceModelEndpoint` or `UpdateMarketplaceModelEndpoint`. Amazon SageMaker AI creates network interfaces in those subnets for the instances that host the endpoint. Subnets in different zones let SageMaker AI spread the hosting instances and their network interfaces across zones. If an outage occurs or an instance fails, SageMaker AI automatically attempts to distribute the instances across zones. Supply at least two subnets in different zones even when the endpoint runs a single instance. For production endpoints, set `initialInstanceCount` to two or more, because a single instance runs in one zone.

Each subnet resides entirely within one Availability Zone, so zone membership is a property of the subnet rather than of the endpoint. Before you supply subnet IDs, call the Amazon EC2 `DescribeSubnets` operation and confirm that the chosen subnets report different `AvailabilityZone` values. Standardize on infrastructure-as-code review of the automation that creates or updates the endpoint. Use that review to confirm that each create and update request supplies at least two subnets from different zones. For a SageMaker AI endpoint that you register with Amazon Bedrock, apply the same check to its model's VPC configuration before registration.

To verify the deployed state, call `GetMarketplaceModelEndpoint` and review the subnets in the endpoint configuration that it returns. Then call the Amazon EC2 `DescribeNetworkInterfaces` operation with filters for those subnets and the endpoint's security groups. Confirm that the returned network interfaces span more than one Availability Zone.

To assess multi-AZ posture at scale, use AWS Resilience Hub for the supported resources of the workload that uses the endpoint. The assessment might not evaluate the endpoint itself. Continue to run the `DescribeSubnets` and `DescribeNetworkInterfaces` checks above for each endpoint.

- [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [DescribeSubnets (Amazon EC2 API Reference)](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeSubnets.html)
- [What is AWS Resilience Hub?](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html)

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6)): This implementation guidance recommends supplying two or more subnets from different Availability Zones in `$.endpointConfig.sageMaker.vpc.subnetIds[*]`, the subnet IDs in your Marketplace model endpoint's VPC configuration. Spreading the network interfaces that Amazon SageMaker AI creates for your endpoint's hosting instances across zones helps their VPC connectivity survive the loss of a single Availability Zone.

### Implementation.BEDROCK.MarketplaceModelEndpoint.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListMarketplaceModelEndpoints`; check `$.marketplaceModelEndpoints[*].endpointArn`
2. Call `bedrock:GetMarketplaceModelEndpoint` with `$.endpointArn`; check `$.marketplaceModelEndpoint.endpointConfig.sageMaker.vpc.subnetIds[*]`
3. Call `ec2:DescribeSubnets` with `$.SubnetId[*]`; check `$.subnetSet[*].availabilityZone`

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6)): This implementation guidance recommends reading `$.marketplaceModelEndpoint.endpointConfig.sageMaker.vpc.subnetIds[*]`, the subnets for your Amazon Bedrock Marketplace model endpoint's hosting instances, then resolving each subnet's Availability Zone. Flagging a VPC-configured Marketplace model endpoint confined to a single Availability Zone helps you detect the network interfaces of its hosting instances that lack multi-zone redundancy.

### Implementation.BEDROCK.MarketplaceModelEndpoint.11

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListMarketplaceModelEndpoints`; check `$.marketplaceModelEndpoints[*].endpointArn`
2. Call `sagemaker:ListTags` with `$.ResourceArn`; check `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.7](#mitigationbedrockmarketplacemodelendpoint7)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.7](#mitigationbedrockmarketplacemodelendpoint7)): This implementation guidance recommends reading `$.Tags[*].Key` on each Amazon Bedrock Marketplace model endpoint listed through `$.marketplaceModelEndpoints[*].endpointArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock Marketplace model endpoint to an accountable owner and the business function it supports.

### Implementation.BEDROCK.MarketplaceModelEndpoint.12

*Guidance — Directive*

When you configure a VPC for your Amazon Bedrock Marketplace model endpoint, apply least-privilege best practices to its security groups. You specify these groups in `$.endpointConfig.sageMaker.vpc.securityGroupIds[*]`, the endpoint's VPC security group IDs, when you call `CreateMarketplaceModelEndpoint` or `UpdateMarketplaceModelEndpoint`. SageMaker AI associates them with the network interfaces that it creates in your subnets for the endpoint's hosting instances. Their inbound and outbound rules govern the traffic on those interfaces, including model artifact and data transfers that route through your VPC. Restrict inbound and outbound rules to only the required sources and destinations (IP address ranges, referenced security groups, or prefix lists), protocols, and ports. Where the peer is an AWS resource in a security group, reference that security group instead of its address range. The rule then follows the peer's network interfaces rather than addresses that can change.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. You can scope these policies by account, organizational unit (OU), or tag. A common security group policy applies a baseline security group to the resources in its scope. A content audit security group policy audits inbound and outbound rules against an allow list or a block list. It flags noncompliant groups in a central dashboard, sends notifications, and can automatically remediate noncompliant rules. A usage audit security group policy can remove unused or redundant security groups.

To verify unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Call `CreateNetworkInsightsAccessScope` to define a Network Access Scope for the access that you consider unintended. For example, the scope can match any path that reaches administrative ports 22 or 3389 from an unrestricted address. Then call `StartNetworkInsightsAccessScopeAnalysis` to run an analysis, and review the findings. Network Access Analyzer evaluates the security group together with the route table, network ACL, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8)): This implementation guidance recommends restricting the inbound and outbound rules on your Amazon Bedrock Marketplace model endpoint's security groups to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of the endpoint's hosting instances.

### Implementation.BEDROCK.MarketplaceModelEndpoint.13

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListMarketplaceModelEndpoints`; check `$.marketplaceModelEndpoints[*].endpointArn`
2. Call `bedrock:GetMarketplaceModelEndpoint` with `$.endpointArn`; check `$.marketplaceModelEndpoint.endpointConfig.sageMaker.vpc.securityGroupIds[*]`
3. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions`, `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
4. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8)

**Scoping** (for [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8)): This implementation guidance recommends resolving the security groups recorded at `$.marketplaceModelEndpoint.endpointConfig.sageMaker.vpc.securityGroupIds[*]` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your Amazon Bedrock Marketplace model endpoints with broader network exposure than they need.

### Implementation.BEDROCK.ModelCustomizationJob.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelCustomizationJobs`; check `$.modelCustomizationJobSummaries[*].jobArn`
2. Call `bedrock:GetModelCustomizationJob` with `$.jobIdentifier`; check `$.roleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1)): This implementation guidance recommends reading `$.roleArn`, your model customization job's service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK.ModelCustomizationJob.2

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `bedrock.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1)): This implementation guidance recommends a trust policy that restricts assumption of your model customization job's service role, `$.roleArn`, to the `bedrock.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Bedrock from assuming the role on behalf of model customization jobs outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK.ModelCustomizationJob.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your model customization job's service role, `$.roleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK.ModelCustomizationJob.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelCustomizationJobs`; check `$.modelCustomizationJobSummaries[*].jobArn`
2. Call `bedrock:GetModelCustomizationJob` with `$.jobIdentifier`; check `$.vpcConfig.subnetIds[*]`, `$.vpcConfig.securityGroupIds[*]`, `$.customizationType`

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.2](#mitigationbedrockmodelcustomizationjob2)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.2](#mitigationbedrockmodelcustomizationjob2)): This implementation guidance recommends flagging model customization jobs whose `$.customizationType`, the customization method, is not reinforcement fine-tuning and whose `$.vpcConfig.subnetIds[*]` and `$.vpcConfig.securityGroupIds[*]`, the VPC configuration, are absent. Surfacing them helps you detect customization jobs that run without network interfaces in your VPC subnets.

### Implementation.BEDROCK.ModelCustomizationJob.5

*Guidance — Directive*

When you configure an Amazon Bedrock model customization job to use your VPC, supply two or more subnets that resolve to different Availability Zones. Set them in `$.vpcConfig.subnetIds[*]` of your `CreateModelCustomizationJob` request, or in the VPC settings section of the Amazon Bedrock console. Amazon Bedrock creates the job's elastic network interfaces (ENIs) in one of the subnets you supply. These ENIs connect the job to resources in your VPC. Supplying subnets from different zones gives Amazon Bedrock more than one Availability Zone in which to place those ENIs. Where practical, provide at least one subnet in each Availability Zone that your VPC uses.

Availability Zone membership is a property of each subnet, not of the job. Before you submit a job, call the Amazon EC2 `DescribeSubnets` operation for the chosen subnet IDs. Confirm that the returned `AvailabilityZone` values place the subnets in at least two different zones. A job's subnet list cannot be changed after the job is created. Standardize on infrastructure-as-code review for the templates, modules, and scripts that call `CreateModelCustomizationJob`. That review should confirm that every job they submit lists at least two subnets from different Availability Zones.

To verify a submitted job, call `GetModelCustomizationJob`, which returns the job's VPC configuration, including its subnet IDs. Resolve those subnet IDs with `DescribeSubnets` and confirm that they span more than one Availability Zone. While the job runs, you can call `DescribeNetworkInterfaces` with the `tag:BedrockModelCustomizationJobArn` filter set to the job's ARN. The response lists the subnet and Availability Zone of each ENI that Amazon Bedrock created for the job. A running job's ENIs can sit in a single zone even when its subnet list spans several. Treat the subnet list as the primary setting to check.

To assess and track multi-AZ posture at scale, add the supported application resources of your customization workflow to an AWS Resilience Hub application. Then run a resiliency assessment, which can flag single-AZ concentration against the targets in your resiliency policy. Amazon Bedrock is not among the services that Resilience Hub lists as supported. The assessment might therefore not evaluate the job itself. Keep the subnet checks above for each job.

- [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [DescribeSubnets (Amazon EC2 API Reference)](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeSubnets.html)
- [What is AWS Resilience Hub?](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html)

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.3](#mitigationbedrockmodelcustomizationjob3)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.3](#mitigationbedrockmodelcustomizationjob3)): This implementation guidance recommends supplying two or more subnets from different Availability Zones in `$.vpcConfig.subnetIds[*]`, your model customization job's VPC subnet list. Spreading the elastic network interfaces that Amazon Bedrock creates for your job across zones helps the job's VPC connectivity survive the loss of a single Availability Zone.

### Implementation.BEDROCK.ModelCustomizationJob.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelCustomizationJobs`; check `$.modelCustomizationJobSummaries[*].jobArn`
2. Call `bedrock:GetModelCustomizationJob` with `$.jobIdentifier`; check `$.vpcConfig.subnetIds[*]`
3. Call `ec2:DescribeSubnets` with `$.SubnetId[*]`; check `$.subnetSet[*].availabilityZone`, `$.subnetSet[*].availabilityZoneId`

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.3](#mitigationbedrockmodelcustomizationjob3)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.3](#mitigationbedrockmodelcustomizationjob3)): This implementation guidance recommends reading `$.vpcConfig.subnetIds[*]`, the subnets listed in your model customization job's VPC configuration, then resolving each subnet's Availability Zone. Flagging a VPC-connected model customization job confined to a single Availability Zone helps you detect the job's elastic network interfaces that lack multi-zone redundancy.

### Implementation.BEDROCK.ModelCustomizationJob.7

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelCustomizationJobs`; check `$.modelCustomizationJobSummaries[*].jobArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4)): This implementation guidance recommends reading `$.tags[*].key` on each model customization job listed through `$.modelCustomizationJobSummaries[*].jobArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each model customization job to an accountable owner and the business function it supports.

### Implementation.BEDROCK.ModelCustomizationJob.8

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateModelCustomizationJob` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:model-customization-job/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:model-customization-job/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4)): This implementation guidance recommends restricting `bedrock:CreateModelCustomizationJob` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a model customization job without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.ModelCustomizationJob.9

*Guidance — Directive*

For a model customization job that uses a VPC configuration, configure the security groups in `$.vpcConfig.securityGroupIds[*]` following least-privilege best practices. You name these groups when you call `CreateModelCustomizationJob`. Amazon Bedrock associates them with the elastic network interfaces that it creates for the job in your subnets. The groups' rules control the job's network access through your VPC, including its access to your Amazon S3 training, validation, and output data. Restrict both inbound and outbound rules to the required sources and destinations (IP address ranges, referenced security groups, or prefix lists), protocols, and ports. Do not permit unrestricted access from or to any IP address (0.0.0.0/0 or ::/0), particularly on administrative or sensitive ports. Where the peer is an AWS resource in a security group, reference that security group instead of its address range. The rule then follows the peer's network interfaces rather than addresses that can change.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. You can scope each policy by account, organizational unit (OU), or tag. A common security group policy applies a baseline security group. A content audit security group policy audits inbound and outbound rules against an allow list or a block list. It flags noncompliant security groups in a central dashboard, sends notifications, and can automatically remediate them. A usage audit security group policy identifies unused or redundant security groups and can remove them.

To check for unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Call `CreateNetworkInsightsAccessScope` to define a Network Access Scope for the access that you consider unintended. For example, match any path that reaches administrative ports 22 or 3389 from an unrestricted address. Then call `StartNetworkInsightsAccessScopeAnalysis` to run an analysis, and review the findings. Network Access Analyzer evaluates the security group together with the route table, network ACL, and public IP address assignment. This helps you identify unintended network access relative to your security and compliance requirements.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.5](#mitigationbedrockmodelcustomizationjob5)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.5](#mitigationbedrockmodelcustomizationjob5)): This implementation guidance recommends restricting the inbound and outbound rules on the security groups in `$.vpcConfig.securityGroupIds[*]` to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of your model customization job.

### Implementation.BEDROCK.ModelCustomizationJob.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelCustomizationJobs`; check `$.modelCustomizationJobSummaries[*].jobArn`
2. Call `bedrock:GetModelCustomizationJob` with `$.jobIdentifier`; check `$.vpcConfig.securityGroupIds[*]`
3. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
4. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.BEDROCK.ModelCustomizationJob.5](#mitigationbedrockmodelcustomizationjob5)

**Scoping** (for [Mitigation.BEDROCK.ModelCustomizationJob.5](#mitigationbedrockmodelcustomizationjob5)): This implementation guidance recommends resolving the security groups recorded at `$.vpcConfig.securityGroupIds[*]` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your model customization jobs with broader network exposure than they need.

### Implementation.BEDROCK.ModelImportJob.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelImportJobs`; check `$.modelImportJobSummaries[*].jobArn`
2. Call `bedrock:GetModelImportJob` with `$.jobIdentifier`; check `$.roleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1)): This implementation guidance recommends reading `$.roleArn`, your model import job's service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK.ModelImportJob.2

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `bedrock.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Bedrock model import job's service role, `$.roleArn`, to the `bedrock.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Bedrock from assuming the role on behalf of model import jobs outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK.ModelImportJob.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Bedrock model import job's service role, `$.roleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK.ModelImportJob.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelImportJobs`; check `$.modelImportJobSummaries[*].jobArn`
2. Call `bedrock:GetModelImportJob` with `$.jobIdentifier`; check `$.vpcConfig.subnetIds[*]`, `$.vpcConfig.securityGroupIds[*]`

**Implements:** [Mitigation.BEDROCK.ModelImportJob.2](#mitigationbedrockmodelimportjob2)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.2](#mitigationbedrockmodelimportjob2)): This implementation guidance recommends flagging Amazon Bedrock model import jobs whose `$.vpcConfig.subnetIds[*]` and `$.vpcConfig.securityGroupIds[*]`, the job's VPC configuration, are absent or empty. Surfacing them helps you detect custom model import jobs that run without network interfaces in your VPC subnets.

### Implementation.BEDROCK.ModelImportJob.5

*Guidance — Directive*

Supply two or more subnets from different Availability Zones when you run a model import job in your VPC. Set them in `$.vpcConfig.subnetIds[*]` on `CreateModelImportJob`, or in the VPC settings section of the Amazon Bedrock console. The list accepts from one to 16 subnet IDs. Amazon Bedrock creates the job's elastic network interfaces (ENIs) in one of the listed subnets. It tags them with the `BedrockManaged` and `BedrockModelImportJobArn` tags. Subnets in several zones give Amazon Bedrock more than one Availability Zone in which to create those ENIs. Where possible, provide at least one subnet in each Availability Zone.

Each subnet resides entirely within one Availability Zone. Zone membership is therefore a property of each subnet, not of the job. Before you submit a job, call the Amazon EC2 `DescribeSubnets` operation with the chosen subnet IDs. Confirm that the `AvailabilityZone` values in the response name distinct zones. Also confirm that every listed subnet can reach your model data. In a VPC without internet access, associate each listed subnet's route table with your Amazon S3 gateway endpoint. Grant the job's service role network interface permissions, such as `ec2:CreateNetworkInterface` and `ec2:DeleteNetworkInterface`, on every listed subnet.

You can't change a submitted job's VPC configuration. Review the subnet list before you call `CreateModelImportJob`. You can't use Custom Model Import with AWS CloudFormation. Standardize review of the scripts, AWS CLI commands, and SDK code that call `CreateModelImportJob`. Confirm that each call supplies at least two subnets from different Availability Zones.

To verify a submitted job, call `GetModelImportJob` and confirm that the subnets in its VPC configuration span more than one Availability Zone. While a job runs, you can also call `DescribeNetworkInterfaces` with a `tag:BedrockModelImportJobArn` filter set to the job's ARN. The response shows the subnet and Availability Zone of each ENI that Amazon Bedrock created for the job. A single job's ENIs are created in one of the listed subnets. Assess multi-AZ posture from the job's subnet list rather than expecting one job's ENIs to span zones.

The AWS Resilience Hub supported resources list doesn't include Amazon Bedrock. Confirm coverage before you rely on a Resilience Hub assessment for model import jobs. To track this posture across many jobs, list them with `ListModelImportJobs`. Then run the same `GetModelImportJob` and `DescribeSubnets` checks for each job.

- [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [DescribeSubnets (Amazon EC2 API Reference)](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeSubnets.html)
- [What is AWS Resilience Hub?](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html)

**Implements:** [Mitigation.BEDROCK.ModelImportJob.3](#mitigationbedrockmodelimportjob3)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.3](#mitigationbedrockmodelimportjob3)): This implementation guidance recommends supplying two or more subnets from different Availability Zones in `$.vpcConfig.subnetIds[*]`, the subnet IDs in your model import job's VPC configuration. Spreading the elastic network interfaces that Amazon Bedrock creates for your model import jobs across zones helps the jobs' VPC connectivity survive the loss of a single Availability Zone.

### Implementation.BEDROCK.ModelImportJob.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelImportJobs`; check `$.modelImportJobSummaries[*].jobArn`
2. Call `bedrock:GetModelImportJob` with `$.jobIdentifier`; check `$.vpcConfig.subnetIds[*]`
3. Call `ec2:DescribeSubnets` with `$.SubnetId[*]`; check `$.subnetSet[*].availabilityZone`, `$.subnetSet[*].availabilityZoneId`

**Implements:** [Mitigation.BEDROCK.ModelImportJob.3](#mitigationbedrockmodelimportjob3)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.3](#mitigationbedrockmodelimportjob3)): This implementation guidance recommends reading `$.vpcConfig.subnetIds[*]`, the subnets in your model import job's VPC configuration, then resolving each subnet's Availability Zone. Flagging a VPC-connected model import job confined to a single Availability Zone helps you detect the job's elastic network interfaces that lack multi-zone redundancy.

### Implementation.BEDROCK.ModelImportJob.7

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelImportJobs`; check `$.modelImportJobSummaries[*].jobArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock model import job listed through `$.modelImportJobSummaries[*].jobArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock model import job to an accountable owner and the business function it supports.

### Implementation.BEDROCK.ModelImportJob.8

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateModelImportJob` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:model-import-job/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:model-import-job/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4)): This implementation guidance recommends restricting `bedrock:CreateModelImportJob` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a model import job without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.ModelImportJob.9

*Guidance — Directive*

When you create a model import job with a VPC configuration, Amazon Bedrock creates elastic network interfaces in one of your specified subnets. It associates those interfaces with the security groups in `$.vpcConfig.securityGroupIds[*]` of your `CreateModelImportJob` request. Their rules govern how the job reaches resources through your VPC, such as the Amazon S3 bucket that holds your model files. Configure these security groups following least-privilege best practices. Restrict both inbound and outbound rules to only the required sources and destinations, protocols, and ports. Express those sources and destinations as IP address ranges, referenced security groups, or prefix lists. Avoid rules that allow unrestricted access from or to 0.0.0.0/0 or ::/0, particularly on administrative or sensitive ports. For example, if the job reaches Amazon S3 through a gateway VPC endpoint, use the Amazon S3 prefix list as the outbound destination. Where the peer is an AWS resource in a security group, reference that security group instead of its address range. The rule then follows the peer's network interfaces rather than addresses that can change.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. You can scope each policy by account, organizational unit (OU), or tag. A common security group policy applies a baseline security group. A content audit security group policy audits inbound and outbound rules against an allow list or a block list. It flags noncompliant security groups in a central dashboard, notifies you, and can automatically remediate them. Content audit policies support the Amazon VPC security group resource type. You can scope one by tag to the security groups that you use for model import jobs. A usage audit security group policy identifies unused or redundant security groups and can remove them. Review policy findings before you enable automatic remediation.

To verify unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Define a Network Access Scope for the access you consider unintended. For example, match any path that reaches administrative ports 22 or 3389 from an unrestricted address. Create the scope by calling `CreateNetworkInsightsAccessScope`. Then run an analysis by calling `StartNetworkInsightsAccessScopeAnalysis` and review the findings. Network Access Analyzer evaluates the security group together with the route table, network ACL, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.BEDROCK.ModelImportJob.5](#mitigationbedrockmodelimportjob5)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.5](#mitigationbedrockmodelimportjob5)): This implementation guidance recommends restricting the inbound and outbound rules on the security groups in `$.vpcConfig.securityGroupIds[*]` to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of your Amazon Bedrock model import job.

### Implementation.BEDROCK.ModelImportJob.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelImportJobs`; check `$.modelImportJobSummaries[*].jobArn`
2. Call `bedrock:GetModelImportJob` with `$.jobIdentifier`; check `$.vpcConfig.securityGroupIds[*]`
3. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
4. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.BEDROCK.ModelImportJob.5](#mitigationbedrockmodelimportjob5)

**Scoping** (for [Mitigation.BEDROCK.ModelImportJob.5](#mitigationbedrockmodelimportjob5)): This implementation guidance recommends resolving the security groups recorded at `$.vpcConfig.securityGroupIds[*]` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your model import jobs with broader network exposure than they need.

### Implementation.BEDROCK.ModelInvocationJob.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelInvocationJobs`; check `$.invocationJobSummaries[*].roleArn`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1)): This implementation guidance recommends reading `$.invocationJobSummaries[*].roleArn`, your model invocation job's service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK.ModelInvocationJob.2

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `bedrock.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Bedrock model invocation job's batch inference service role, `$.roleArn`, to the `bedrock.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Bedrock from assuming the role on behalf of batch inference jobs outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK.ModelInvocationJob.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Bedrock model invocation job's service role, `$.roleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK.ModelInvocationJob.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelInvocationJobs`; check `$.invocationJobSummaries[*].jobArn`
2. Call `bedrock:GetModelInvocationJob` with `$.jobIdentifier`; check `$.vpcConfig.subnetIds[*]`, `$.vpcConfig.securityGroupIds[*]`

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.2](#mitigationbedrockmodelinvocationjob2)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.2](#mitigationbedrockmodelinvocationjob2)): This implementation guidance recommends flagging Amazon Bedrock model invocation jobs whose `$.vpcConfig.subnetIds[*]` and `$.vpcConfig.securityGroupIds[*]`, the job's VPC configuration, are absent or empty. Surfacing them helps you detect batch inference jobs that run without their own network interfaces in your VPC subnets.

### Implementation.BEDROCK.ModelInvocationJob.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelInvocationJobs`; check `$.invocationJobSummaries[*].jobArn`
2. Call `bedrock:GetModelInvocationJob` with `$.jobIdentifier`; check `$.outputDataConfig.s3OutputDataConfig.s3EncryptionKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3)): This implementation guidance recommends reading `$.outputDataConfig.s3OutputDataConfig.s3EncryptionKeyId`, the AWS KMS key that encrypts the model invocation job's output data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging model invocation jobs whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.ModelInvocationJob.6

*Guidance — Directive*

When you submit an Amazon Bedrock batch inference job that uses a VPC, supply two or more subnets from different Availability Zones. Set them in `$.vpcConfig.subnetIds[*]` of the `CreateModelInvocationJob` request, which accepts 1 to 16 subnet IDs. Ideally, provide at least one subnet in each Availability Zone. Amazon Bedrock creates the job's elastic network interfaces (ENIs) in one of the subnets that you supply. When the list spans zones, Amazon Bedrock has subnets in more than one zone available for those ENIs.

Availability Zone membership is a property of each subnet, not of the job. Before you submit a job, call `DescribeSubnets` for the chosen subnet IDs. Confirm that the returned `AvailabilityZone` values include at least two different zones. If you scope actions such as `ec2:CreateNetworkInterface` and `ec2:DeleteNetworkInterface` to specific subnets in your batch inference service role, include every subnet that you supply.

Currently, you can add a VPC configuration to a batch inference job only through the API. Standardize review of the scripts, pipelines, and modules that call `CreateModelInvocationJob`. Each request should supply at least two subnets from different Availability Zones. You can't change a job's subnet list after you submit it, because batch inference jobs have no update operation. To use different subnets, submit a new job.

To verify a submitted job, call `GetModelInvocationJob`, or `ListModelInvocationJobs` for many jobs, and read the subnet IDs in the returned VPC configuration. Resolve each subnet's Availability Zone with `DescribeSubnets`, and confirm that the list spans more than one zone. While a job runs, you can call `DescribeNetworkInterfaces` with the `tag:BedrockModelInvocationJobArn` filter set to the job's ARN. The response lists the job's ENIs with their subnets and Availability Zones. A running job's ENIs may all be in one zone, because Amazon Bedrock creates them in one of the supplied subnets. Use the configured subnet list as your primary check.

To assess and track multi-AZ posture at scale, you can use AWS Resilience Hub. Include the supported resources of your batch workload in a Resilience Hub application. Then run a resiliency assessment against your resiliency policy. The assessment covers disruptions such as Availability Zone outages for the resources it supports. Resilience Hub does not list Amazon Bedrock among its supported services. Pair the assessment with the subnet checks above for the batch inference job itself.

- [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [DescribeSubnets (Amazon EC2 API Reference)](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeSubnets.html)
- [What is AWS Resilience Hub?](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html)

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4)): This implementation guidance recommends supplying two or more subnets from different Availability Zones in `$.vpcConfig.subnetIds[*]`, the VPC subnet list of your batch inference job. Spreading the elastic network interfaces Amazon Bedrock creates for your job across zones helps VPC connectivity survive the loss of a single Availability Zone.

### Implementation.BEDROCK.ModelInvocationJob.7

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelInvocationJobs`; check `$.invocationJobSummaries[*].jobArn`, `$.invocationJobSummaries[*].vpcConfig.subnetIds[*]`
2. Call `ec2:DescribeSubnets` with `$.SubnetId[*]`; check `$.subnetSet[*].availabilityZone`, `$.subnetSet[*].availabilityZoneId`

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4)): This implementation guidance recommends reading `$.invocationJobSummaries[*].vpcConfig.subnetIds[*]`, the subnets in which Amazon Bedrock creates each job's elastic network interfaces, then resolving each subnet's Availability Zone. Flagging a VPC-connected model invocation job confined to a single Availability Zone helps you detect the job's network interfaces that lack multi-zone redundancy.

### Implementation.BEDROCK.ModelInvocationJob.8

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelInvocationJobs`; check `$.invocationJobSummaries[*].jobArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock model invocation job listed through `$.invocationJobSummaries[*].jobArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each model invocation job to an accountable owner and the business function it supports.

### Implementation.BEDROCK.ModelInvocationJob.9

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateModelInvocationJob` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:model-invocation-job/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:model-invocation-job/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5)): This implementation guidance recommends restricting `bedrock:CreateModelInvocationJob` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock model invocation job without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.ModelInvocationJob.10

*Guidance — Directive*

Follow least-privilege best practices for the security groups of your Amazon Bedrock batch inference job (model invocation job). These are the groups that you list in `$.vpcConfig.securityGroupIds[*]` when you call `CreateModelInvocationJob`. Amazon Bedrock associates them with the elastic network interfaces (ENIs) that it creates in your subnets for the job. Their rules control Amazon Bedrock access to resources in your VPC. Restrict both inbound and outbound rules to only the required sources and destinations (IP address ranges, referenced security groups, or prefix lists), protocols, and ports. Avoid rules that allow unrestricted access from or to any IP address (0.0.0.0/0 or ::/0), particularly on administrative or sensitive ports. Where the peer is an AWS resource in a security group, reference that security group instead of its address range. The rule then follows the peer's network interfaces rather than addresses that can change.

A model invocation job has no update operation, so you choose its security groups when you submit the job. Review the rules in those groups before you submit. When you later add, update, or remove rules in those groups, the changes apply automatically to all resources associated with them.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. You can scope these policies by account, organizational unit (OU), or tag. A common security group policy applies a baseline security group. A content audit security group policy audits inbound and outbound rules against an allow list or a block list. It flags noncompliant groups in a central dashboard, can send notifications, and can automatically update or remove noncompliant rules. A usage audit security group policy identifies unused or redundant security groups and can remove them. Firewall Manager doesn't support updating security groups for requester-managed ENIs. Start with automatic remediation disabled. Review the policy details to confirm how each policy treats the ENIs that Amazon Bedrock creates for your jobs.

To verify unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Define a Network Access Scope for the access you consider unintended. For example, match any path that reaches administrative ports 22 or 3389 from an unrestricted address. Create the scope with `CreateNetworkInsightsAccessScope`, run an analysis with `StartNetworkInsightsAccessScopeAnalysis`, and review the findings. Network Access Analyzer reasons about the security group together with the route table, network ACL, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements. The analysis evaluates your network configuration as it exists when the analysis runs.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6)): This implementation guidance recommends restricting the inbound and outbound rules on the security groups in `$.vpcConfig.securityGroupIds[*]` to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of your model invocation job's network interfaces.

### Implementation.BEDROCK.ModelInvocationJob.11

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListModelInvocationJobs`; check `$.invocationJobSummaries[*].vpcConfig.securityGroupIds[*]`
2. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
3. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6)): This implementation guidance recommends resolving the security groups recorded at `$.invocationJobSummaries[*].vpcConfig.securityGroupIds[*]` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, overly broad port ranges, or all protocols helps you detect your Amazon Bedrock model invocation jobs with broader network exposure than they need.

### Implementation.BEDROCK.ModelInvocationLoggingConfiguration.1

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock:DeleteModelInvocationLoggingConfiguration`
- `bedrock:PutModelInvocationLoggingConfiguration` — `$.loggingConfig.audioDataDeliveryEnabled`, `$.loggingConfig.cloudWatchConfig.logGroupName`, `$.loggingConfig.cloudWatchConfig.roleArn`, `$.loggingConfig.embeddingDataDeliveryEnabled`, `$.loggingConfig.imageDataDeliveryEnabled`, `$.loggingConfig.textDataDeliveryEnabled`, `$.loggingConfig.videoDataDeliveryEnabled`
- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`, `$.logStreamName` = `aws/bedrock/modelinvocations`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`

**Implements:** [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1)): This implementation guidance recommends recording `PutModelInvocationLoggingConfiguration` calls and the values they set for `$.loggingConfig.cloudWatchConfig.logGroupName`, the destination log group, and `$.loggingConfig.cloudWatchConfig.roleArn`, the IAM role that Amazon Bedrock assumes to deliver logs, as well as for `$.loggingConfig.textDataDeliveryEnabled`, `$.loggingConfig.imageDataDeliveryEnabled`, `$.loggingConfig.embeddingDataDeliveryEnabled`, `$.loggingConfig.videoDataDeliveryEnabled`, and `$.loggingConfig.audioDataDeliveryEnabled`, the settings that include text, image, embedding, video, and audio data in log delivery. Recording these calls alongside `DeleteModelInvocationLoggingConfiguration` and the CloudWatch Logs `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` calls on the destination log group helps you detect changes that disable or weaken model invocation logging or erase its log records.

### Implementation.BEDROCK.ModelInvocationLoggingConfiguration.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:GetModelInvocationLoggingConfiguration`; check `$.loggingConfig.cloudWatchConfig.logGroupName`, `$.loggingConfig.cloudWatchConfig.roleArn`, `$.loggingConfig.textDataDeliveryEnabled`, `$.loggingConfig.imageDataDeliveryEnabled`, `$.loggingConfig.embeddingDataDeliveryEnabled`, `$.loggingConfig.videoDataDeliveryEnabled`, `$.loggingConfig.audioDataDeliveryEnabled`

**Implements:** [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1)): This implementation guidance recommends reading `$.loggingConfig.cloudWatchConfig.logGroupName`, the log group that receives your model invocation logs, `$.loggingConfig.cloudWatchConfig.roleArn`, the role Amazon Bedrock assumes to write them, and the modality booleans such as `$.loggingConfig.textDataDeliveryEnabled` and `$.loggingConfig.imageDataDeliveryEnabled`, which select the data included in delivery, by calling `GetModelInvocationLoggingConfiguration` in each account and Region. Flagging accounts and Regions whose configuration names no log group, or omits a data modality you require, helps you detect gaps in model invocation logging to CloudWatch Logs.

### Implementation.BEDROCK.ModelInvocationLoggingConfiguration.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:GetModelInvocationLoggingConfiguration`; check `$.loggingConfig.cloudWatchConfig.roleArn`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2)): This implementation guidance recommends reading `$.loggingConfig.cloudWatchConfig.roleArn`, your model invocation logging configuration's service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK.ModelInvocationLoggingConfiguration.4

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `bedrock.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Bedrock model invocation logging configuration's service role, `$.loggingConfig.cloudWatchConfig.roleArn`, to the `bedrock.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Bedrock from assuming the role on behalf of Amazon Bedrock resources outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK.ModelInvocationLoggingConfiguration.5

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2)

**Scoping** (for [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Bedrock model invocation logging configuration's service role, `$.loggingConfig.cloudWatchConfig.roleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK.OrganizationDataRetentionStorage.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:GetOrganizationDataRetentionStorage` with `$.modelProvider`; check `$.storageDestination`, `$.storageConfiguration.kmsKeyArn`
2. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK.OrganizationDataRetentionStorage.1](#mitigationbedrockorganizationdataretentionstorage1)

**Scoping** (for [Mitigation.BEDROCK.OrganizationDataRetentionStorage.1](#mitigationbedrockorganizationdataretentionstorage1)): This implementation guidance recommends reading `$.storageConfiguration.kmsKeyArn`, the KMS key that encrypts your organization data retention storage's retained data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging organization data retention storages whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK.Project.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListProjects`; check `$.projectSummaries[*].arn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1)

**Scoping** (for [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock project listed through `$.projectSummaries[*].arn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock project to an accountable owner and the business function it supports.

### Implementation.BEDROCK.Project.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateProject` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:project/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:project/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1)

**Scoping** (for [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1)): This implementation guidance recommends restricting `bedrock:CreateProject` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock project without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.PromptRouter.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::IntelligentPromptRouter`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1)

**Scoping** (for [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent a prompt router that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK.PromptRouter.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListPromptRouters` with `$.type`; check `$.promptRouterSummaries[*].promptRouterArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1)

**Scoping** (for [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1)): This implementation guidance recommends reading `$.tags[*].key` on each configured prompt router listed through `$.promptRouterSummaries[*].promptRouterArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each configured prompt router to an accountable owner and the business function it supports.

### Implementation.BEDROCK.PromptRouter.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreatePromptRouter` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:prompt-router/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:prompt-router/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1)

**Scoping** (for [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1)): This implementation guidance recommends restricting `bedrock:CreatePromptRouter` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock prompt router without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK.ProvisionedModelThroughput.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock:ListProvisionedModelThroughputs`; check `$.provisionedModelSummaries[*].provisionedModelArn`
2. Call `bedrock:ListTagsForResource` with `$.resourceARN`; check `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1)

**Scoping** (for [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock provisioned model throughput listed through `$.provisionedModelSummaries[*].provisionedModelArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock provisioned model throughput to an accountable owner and the business function it supports.

### Implementation.BEDROCK.ProvisionedModelThroughput.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateProvisionedModelThroughput` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:provisioned-model/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:provisioned-model/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1)

**Scoping** (for [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1)): This implementation guidance recommends restricting `bedrock:CreateProvisionedModelThroughput` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock provisioned model throughput without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

---

## Appendix

### Resources

#### AccountDataRetention

*CONFIGURATION*

The account data retention setting controls whether Amazon Bedrock may retain prompts and responses from your inference requests in an AWS Region. It applies to every inference request in that account and Region unless a project specifies its own setting.

- 2 operations, 0 threats, 0 mitigations

#### AccountDataRetentionStorage

*CONFIGURATION*

This setting tells Amazon Bedrock where to store the inference inputs and outputs it retains for safety review of certain models. It applies to one AWS account, one Region, and one model provider at a time.

- 3 operations, 2 threats, 1 mitigations

#### AdvancedPromptOptimizationJob

*JOB_OR_WORKFLOW*

An Advanced Prompt Optimization job in Amazon Bedrock rewrites your prompt templates to help them perform better on selected target models. It helps you migrate prompts to a new model or improve results on the model you already use.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:advanced-prompt-optimization-job/${ResourceId}`
- 8 operations, 4 threats, 2 mitigations

#### AutomatedReasoningPolicy

*CONFIGURATION*

An Automated Reasoning policy encodes business rules, regulations, or guidelines as formal logic that Amazon Bedrock Guardrails uses to check generative AI responses. It helps detect factually incorrect statements, highlight unstated assumptions, and explain why accurate answers are correct.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:automated-reasoning-policy/${AutomatedReasoningPolicyId}`
- CloudFormation: `AWS::Bedrock::AutomatedReasoningPolicy`
- AWS Config: `AWS::Bedrock::AutomatedReasoningPolicy`
- 15 operations, 5 threats, 2 mitigations

#### AutomatedReasoningPolicyBuildWorkflow

*JOB_OR_WORKFLOW*

An Automated Reasoning policy build workflow is an asynchronous job that turns source material into the formal logic of a policy. It analyzes documents such as handbooks or compliance manuals and extracts rules, variables, and custom types. Amazon Bedrock Guardrails then uses this logic to help validate model responses.

- 12 operations, 0 threats, 0 mitigations

#### AutomatedReasoningPolicyTestCase

*CONFIGURATION*

An Automated Reasoning policy test case is a saved validation scenario attached to an Automated Reasoning policy in Amazon Bedrock Guardrails. Each test pairs a sample model response, and optionally the user question behind it, with the result you expect the policy to return. You can optionally set a confidence threshold that controls how much agreement the natural-language translation needs before validation.

- 7 operations, 0 threats, 0 mitigations

#### AutomatedReasoningPolicyVersion

*CONFIGURATION*

An Automated Reasoning policy version is an immutable, numbered release of an Automated Reasoning policy in Amazon Bedrock Guardrails. It captures the policy's formal logic rules, variables, and custom types as they existed when the version was saved.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:automated-reasoning-policy/${AutomatedReasoningPolicyId}:${AutomatedReasoningPolicyVersion}`
- CloudFormation: `AWS::Bedrock::AutomatedReasoningPolicyVersion`
- AWS Config: `AWS::Bedrock::AutomatedReasoningPolicyVersion`
- 5 operations, 1 threats, 1 mitigations

#### CustomModel

*AI_RESOURCE*

A custom model is a version of a foundation model adapted to your own data and use cases. It results from fine-tuning, reinforcement fine-tuning, continued pre-training, or distillation, or from importing an Amazon Nova model you customized in Amazon SageMaker AI.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:custom-model/${ResourceId}`
- 10 operations, 7 threats, 5 mitigations

#### CustomModelDeployment

*AI_RESOURCE*

A custom model deployment makes a custom Amazon Bedrock model available for on-demand inference without setting up dedicated compute capacity. Applications use the deployment as the model target when sending prompts, while Amazon Bedrock manages serving capacity based on usage.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:custom-model-deployment/${ResourceId}`
- 8 operations, 1 threats, 1 mitigations

#### EnforcedGuardrailConfiguration

*CONFIGURATION*

An enforced guardrail configuration sets one versioned Amazon Bedrock guardrail as the default safeguard for model inference in an AWS account and Region. Amazon Bedrock then applies that guardrail to prompts and responses automatically, even when callers do not request a guardrail.

- CloudFormation: `AWS::Bedrock::EnforcedGuardrailConfiguration`
- AWS Config: `AWS::Bedrock::EnforcedGuardrailConfiguration`
- 3 operations, 0 threats, 0 mitigations

#### EvaluationJob

*JOB_OR_WORKFLOW*

An evaluation job measures how well a generative AI model or retrieval augmented generation (RAG) source performs on a set of prompts. It helps teams compare models and knowledge bases and choose the option that best fits their use case.

- IAM resource ARNs: `arn:${Partition}:bedrock:${Region}:${Account}:evaluation-job/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:model-evaluation-job/${ResourceId}`
- CloudFormation: `AWS::Bedrock::EvaluationJob`
- 8 operations, 4 threats, 3 mitigations

#### FoundationModel

*AI_RESOURCE*

An Amazon Bedrock foundation model is a large, pretrained generative AI model from Amazon or a third-party provider. AWS hosts it on its own infrastructure. Depending on its modalities, a model can generate text or images, or convert input into embeddings.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}::foundation-model/${ResourceId}`
- CloudFormation: `AWS::Bedrock::FoundationModel`
- 6 operations, 0 threats, 0 mitigations

#### Guardrail

*AI_RESOURCE*

A guardrail is a reusable set of safeguards that evaluates user inputs and model responses in generative AI applications. It helps detect and filter harmful content, block undesirable topics and words, and block or mask sensitive information such as personal data.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:guardrail/${GuardrailId}`
- CloudFormation: `AWS::Bedrock::Guardrail`, `AWS::Bedrock::GuardrailVersion`, `AWS::Bedrock::ResourcePolicy`
- AWS Config: `AWS::Bedrock::Guardrail`
- 12 operations, 7 threats, 4 mitigations

#### ImportedModel

*AI_RESOURCE*

An imported model is a custom generative AI model that you bring into Amazon Bedrock from weights you trained or customized elsewhere. It lets you run proprietary or fine-tuned open-weight models through the same inference interfaces used for built-in foundation models.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:imported-model/${ResourceId}`
- CloudFormation: `AWS::Bedrock::ImportedModel`
- 6 operations, 5 threats, 2 mitigations

#### InferenceProfile

*AI_RESOURCE*

An inference profile defines a foundation model and one or more AWS Regions that can serve inference requests for that model. Applications invoke the profile in place of a model identifier, and Amazon Bedrock routes each request to an eligible Region.

- IAM resource ARNs: `arn:${Partition}:bedrock:${Region}:${Account}:application-inference-profile/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:inference-profile/${ResourceId}`
- CloudFormation: `AWS::Bedrock::ApplicationInferenceProfile`
- AWS Config: `AWS::Bedrock::ApplicationInferenceProfile`
- 7 operations, 1 threats, 1 mitigations

#### MarketplaceModelEndpoint

*AI_RESOURCE*

A Marketplace model endpoint makes a model from the Amazon Bedrock Marketplace catalog available for inference through Amazon Bedrock. The model runs on dedicated Amazon SageMaker AI infrastructure in your own AWS account.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:marketplace/model-endpoint/all-access`
- 7 operations, 7 threats, 8 mitigations

#### ModelCopyJob

*JOB_OR_WORKFLOW*

A model copy job copies a customized or shared model into another AWS Region so that you can use it there. Models are otherwise available only in the Region and account where they were created. A model that another account shares with you must be copied into a Region before you can use it.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:model-copy-job/${ResourceId}`
- 3 operations, 0 threats, 0 mitigations

#### ModelCustomizationJob

*JOB_OR_WORKFLOW*

A model customization job trains an Amazon Bedrock base model on your own data to produce a private custom model. It supports supervised fine-tuning, distillation from a larger teacher model, and reinforcement fine-tuning with reward functions you define.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:model-customization-job/${ResourceId}`
- 7 operations, 5 threats, 5 mitigations

#### ModelImportJob

*JOB_OR_WORKFLOW*

A model import job brings a foundation model that you customized outside Amazon Bedrock into the service. You point the job at model weights and configuration files in Amazon S3. Amazon Bedrock then validates the model architecture and creates an imported model for on-demand inference.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:model-import-job/${ResourceId}`
- CloudFormation: `AWS::Bedrock::ModelImportJob`
- 6 operations, 5 threats, 5 mitigations

#### ModelInvocationJob

*JOB_OR_WORKFLOW*

A model invocation job runs batch inference in Amazon Bedrock. It processes a large set of prompts asynchronously instead of sending each request individually. You stage prompts as JSON Lines files in Amazon S3, and the job writes model responses to an S3 location you choose.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:model-invocation-job/${JobIdentifier}`
- CloudFormation: `AWS::Bedrock::ModelInvocationJob`
- 7 operations, 7 threats, 6 mitigations

#### ModelInvocationLoggingConfiguration

*MONITORING*

The model invocation logging configuration controls whether Amazon Bedrock records model inference activity in an AWS account and Region. When turned on, Bedrock captures request data, response data, and metadata for supported invocations and delivers them to destinations you own.

- 3 operations, 3 threats, 2 mitigations

#### OrganizationDataRetentionStorage

*CONFIGURATION*

An organization data retention storage configuration tells Amazon Bedrock where to store retained inference inputs and outputs. It applies to content retained for safety review of models covered by a provider's trusted access program. One configuration covers every account in an AWS Organizations organization, in one AWS Region, for one model provider.

- 3 operations, 2 threats, 1 mitigations

#### Project

*RESOURCE_GROUPING*

An Amazon Bedrock project is a logical boundary that isolates a generative AI workload, such as an application, environment, or experiment. It lets many workloads share one AWS account while keeping them separate. Inference requests run in a named project, or in the account's default project for the Region when no project is specified.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:project/${ResourceId}`
- 14 operations, 1 threats, 1 mitigations

#### PromptRouter

*AI_RESOURCE*

A prompt router in Amazon Bedrock gives applications one serverless entry point for inference across foundation models in the same model family. For each prompt, it predicts each candidate model's response quality and forwards the request to the model it judges best suited.

- IAM resource ARNs: `arn:${Partition}:bedrock:${Region}:${Account}:prompt-router/${ResourceId}`, `arn:${Partition}:bedrock:${Region}:${Account}:default-prompt-router/${ResourceId}`
- CloudFormation: `AWS::Bedrock::DefaultPromptRouter`, `AWS::Bedrock::IntelligentPromptRouter`
- 7 operations, 1 threats, 1 mitigations

#### ProvisionedModelThroughput

*AI_RESOURCE*

A provisioned model throughput reserves dedicated inference capacity in Amazon Bedrock for a specific base or custom model. Capacity is measured in model units, each delivering a defined rate of input and output tokens per minute. Applications invoke it through its own model identifier rather than the underlying model's identifier.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:provisioned-model/${ResourceId}`
- 8 operations, 1 threats, 1 mitigations

#### TrustedAccessProgram

*CONFIGURATION*

A trusted access program is a model provider offer on Amazon Bedrock. It can change which of the provider's models you can use. It can also change how Amazon Bedrock retains and reviews your requests to those models. For example, a program can keep retained content in your own Amazon S3 bucket, encrypted with your own AWS KMS key.

- IAM resource ARN: `arn:${Partition}:bedrock::aws:trusted-access-program/${ProgramId}`
- 11 operations, 0 threats, 0 mitigations

#### UseCaseForModelAccess

*CONFIGURATION*

The use case for model access is the business profile an AWS account submits before first using certain Anthropic models in Amazon Bedrock. It records the company name, website, intended users, industry, and planned use cases.

- 2 operations, 0 threats, 0 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `ArchiveProject` | DOCUMENTATION | [Project](#project) |  |
| `BatchDeleteAdvancedPromptOptimizationJob` | DOCUMENTATION, DATA_PERIMETER | [AdvancedPromptOptimizationJob](#advancedpromptoptimizationjob) |  |
| `BatchDeleteEvaluationJob` | DOCUMENTATION | [EvaluationJob](#evaluationjob) |  |
| `CancelAutomatedReasoningPolicyBuildWorkflow` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) |  |
| `CreateAdvancedPromptOptimizationJob` | DOCUMENTATION, DATA_PERIMETER | [AdvancedPromptOptimizationJob](#advancedpromptoptimizationjob) | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1), [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2) |
| `CreateAutomatedReasoningPolicy` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy) | [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1), [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2) |
| `CreateAutomatedReasoningPolicyTestCase` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyTestCase](#automatedreasoningpolicytestcase) | [Mitigation.BEDROCK.1](#mitigationbedrock1) |
| `CreateAutomatedReasoningPolicyVersion` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyVersion](#automatedreasoningpolicyversion) | [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1) |
| `CreateCustomModel` | DOCUMENTATION, DATA_PERIMETER | [CustomModel](#custommodel) | [Mitigation.BEDROCK.CustomModel.1](#mitigationbedrockcustommodel1), [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3), [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5) |
| `CreateCustomModelDeployment` | DOCUMENTATION, DATA_PERIMETER | [CustomModelDeployment](#custommodeldeployment) | [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1) |
| `CreateEvaluationJob` | DOCUMENTATION, DATA_PERIMETER | [EvaluationJob](#evaluationjob) | [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1), [Mitigation.BEDROCK.EvaluationJob.2](#mitigationbedrockevaluationjob2), [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3) |
| `CreateFoundationModelAgreement` | DOCUMENTATION | [FoundationModel](#foundationmodel) |  |
| `CreateGuardrail` | DOCUMENTATION, DATA_PERIMETER | [Guardrail](#guardrail) | [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2), [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4) |
| `CreateGuardrailVersion` | DOCUMENTATION, DATA_PERIMETER | [Guardrail](#guardrail) |  |
| `CreateInferenceProfile` | DOCUMENTATION, DATA_PERIMETER | [InferenceProfile](#inferenceprofile) | [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1) |
| `CreateMarketplaceModelEndpoint` | DOCUMENTATION, DATA_PERIMETER | [MarketplaceModelEndpoint](#marketplacemodelendpoint) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.1](#mitigationbedrockmarketplacemodelendpoint1), [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2), [Mitigation.BEDROCK.MarketplaceModelEndpoint.3](#mitigationbedrockmarketplacemodelendpoint3), [Mitigation.BEDROCK.MarketplaceModelEndpoint.4](#mitigationbedrockmarketplacemodelendpoint4), [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5), [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6), [Mitigation.BEDROCK.MarketplaceModelEndpoint.7](#mitigationbedrockmarketplacemodelendpoint7), [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8) |
| `CreateModelCopyJob` | DOCUMENTATION, DATA_PERIMETER | [ModelCopyJob](#modelcopyjob) | [Mitigation.BEDROCK.CustomModel.2](#mitigationbedrockcustommodel2), [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3), [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4), [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5) |
| `CreateModelCustomizationJob` | DOCUMENTATION, DATA_PERIMETER | [ModelCustomizationJob](#modelcustomizationjob) | [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3), [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5), [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1), [Mitigation.BEDROCK.ModelCustomizationJob.2](#mitigationbedrockmodelcustomizationjob2), [Mitigation.BEDROCK.ModelCustomizationJob.3](#mitigationbedrockmodelcustomizationjob3), [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4), [Mitigation.BEDROCK.ModelCustomizationJob.5](#mitigationbedrockmodelcustomizationjob5) |
| `CreateModelImportJob` | DOCUMENTATION, DATA_PERIMETER | [ModelImportJob](#modelimportjob) | [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1), [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2), [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1), [Mitigation.BEDROCK.ModelImportJob.2](#mitigationbedrockmodelimportjob2), [Mitigation.BEDROCK.ModelImportJob.3](#mitigationbedrockmodelimportjob3), [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4), [Mitigation.BEDROCK.ModelImportJob.5](#mitigationbedrockmodelimportjob5) |
| `CreateModelInvocationJob` | DOCUMENTATION, DATA_PERIMETER | [ModelInvocationJob](#modelinvocationjob) | [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1), [Mitigation.BEDROCK.ModelInvocationJob.2](#mitigationbedrockmodelinvocationjob2), [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3), [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4), [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5), [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6) |
| `CreateProject` | DOCUMENTATION | [Project](#project) | [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1) |
| `CreatePromptRouter` | DOCUMENTATION, DATA_PERIMETER | [PromptRouter](#promptrouter) | [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1) |
| `CreateProvisionedModelThroughput` | DOCUMENTATION | [ProvisionedModelThroughput](#provisionedmodelthroughput) | [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1) |
| `DeleteAccountDataRetentionStorage` | DOCUMENTATION | [AccountDataRetentionStorage](#accountdataretentionstorage) |  |
| `DeleteAutomatedReasoningPolicy` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy) |  |
| `DeleteAutomatedReasoningPolicyBuildWorkflow` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) |  |
| `DeleteAutomatedReasoningPolicyTestCase` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyTestCase](#automatedreasoningpolicytestcase) |  |
| `DeleteCustomModel` | DOCUMENTATION | [CustomModel](#custommodel) |  |
| `DeleteCustomModelDeployment` | DOCUMENTATION | [CustomModelDeployment](#custommodeldeployment) |  |
| `DeleteEnforcedGuardrailConfiguration` | DOCUMENTATION, DATA_PERIMETER | [EnforcedGuardrailConfiguration](#enforcedguardrailconfiguration) |  |
| `DeleteFoundationModelAgreement` | DOCUMENTATION, DATA_PERIMETER | [FoundationModel](#foundationmodel) |  |
| `DeleteGuardrail` | DOCUMENTATION, DATA_PERIMETER | [Guardrail](#guardrail) |  |
| `DeleteImportedModel` | DOCUMENTATION | [ImportedModel](#importedmodel) |  |
| `DeleteInferenceProfile` | DOCUMENTATION, DATA_PERIMETER | [InferenceProfile](#inferenceprofile) |  |
| `DeleteMarketplaceModelEndpoint` | DOCUMENTATION | [MarketplaceModelEndpoint](#marketplacemodelendpoint) |  |
| `DeleteModelInvocationLoggingConfiguration` | DOCUMENTATION, DATA_PERIMETER | [ModelInvocationLoggingConfiguration](#modelinvocationloggingconfiguration) | [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1) |
| `DeleteOrganizationDataRetentionStorage` | DOCUMENTATION | [OrganizationDataRetentionStorage](#organizationdataretentionstorage) |  |
| `DeleteProjectDataRetentionStorage` | DOCUMENTATION | [Project](#project) |  |
| `DeletePromptRouter` | DOCUMENTATION, DATA_PERIMETER | [PromptRouter](#promptrouter) |  |
| `DeleteProvisionedModelThroughput` | DOCUMENTATION | [ProvisionedModelThroughput](#provisionedmodelthroughput) |  |
| `DeleteResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [CustomModel](#custommodel), [Guardrail](#guardrail) | [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4), [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3) |
| `DeregisterMarketplaceModelEndpoint` | DOCUMENTATION | [MarketplaceModelEndpoint](#marketplacemodelendpoint) |  |
| `ExportAutomatedReasoningPolicyVersion` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyVersion](#automatedreasoningpolicyversion) | [Mitigation.BEDROCK.1](#mitigationbedrock1), [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1) |
| `GetAccountDataRetention` | DOCUMENTATION, DATA_PERIMETER | [AccountDataRetention](#accountdataretention) |  |
| `GetAccountDataRetentionStorage` | DOCUMENTATION | [AccountDataRetentionStorage](#accountdataretentionstorage) | [Mitigation.BEDROCK.AccountDataRetentionStorage.1](#mitigationbedrockaccountdataretentionstorage1) |
| `GetAdvancedPromptOptimizationJob` | DOCUMENTATION, DATA_PERIMETER | [AdvancedPromptOptimizationJob](#advancedpromptoptimizationjob) | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1) |
| `GetAutomatedReasoningPolicy` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy) | [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1) |
| `GetAutomatedReasoningPolicyAnnotations` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) |  |
| `GetAutomatedReasoningPolicyBuildWorkflow` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) |  |
| `GetAutomatedReasoningPolicyBuildWorkflowResultAssets` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) | [Mitigation.BEDROCK.2](#mitigationbedrock2), [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1) |
| `GetAutomatedReasoningPolicyNextScenario` | DOCUMENTATION | [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) |  |
| `GetAutomatedReasoningPolicyTestCase` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyTestCase](#automatedreasoningpolicytestcase) |  |
| `GetAutomatedReasoningPolicyTestResult` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow), [AutomatedReasoningPolicyTestCase](#automatedreasoningpolicytestcase) |  |
| `GetCustomModel` | DOCUMENTATION | [CustomModel](#custommodel) | [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3) |
| `GetCustomModelDeployment` | DOCUMENTATION | [CustomModelDeployment](#custommodeldeployment) |  |
| `GetEvaluationJob` | DOCUMENTATION, DATA_PERIMETER | [EvaluationJob](#evaluationjob) | [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1), [Mitigation.BEDROCK.EvaluationJob.2](#mitigationbedrockevaluationjob2) |
| `GetFoundationModel` | DOCUMENTATION, DATA_PERIMETER | [FoundationModel](#foundationmodel) |  |
| `GetFoundationModelAvailability` | DOCUMENTATION, DATA_PERIMETER | [FoundationModel](#foundationmodel) |  |
| `GetGuardrail` | DOCUMENTATION, DATA_PERIMETER | [Guardrail](#guardrail) | [Mitigation.BEDROCK.1](#mitigationbedrock1), [Mitigation.BEDROCK.Guardrail.1](#mitigationbedrockguardrail1), [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2), [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3) |
| `GetImportedModel` | DOCUMENTATION | [ImportedModel](#importedmodel) | [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1) |
| `GetInferenceProfile` | DOCUMENTATION, DATA_PERIMETER | [InferenceProfile](#inferenceprofile) |  |
| `GetMarketplaceModelEndpoint` | DOCUMENTATION, DATA_PERIMETER | [MarketplaceModelEndpoint](#marketplacemodelendpoint) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.1](#mitigationbedrockmarketplacemodelendpoint1), [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2), [Mitigation.BEDROCK.MarketplaceModelEndpoint.3](#mitigationbedrockmarketplacemodelendpoint3), [Mitigation.BEDROCK.MarketplaceModelEndpoint.4](#mitigationbedrockmarketplacemodelendpoint4), [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5), [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6), [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8) |
| `GetModelCopyJob` | DOCUMENTATION, DATA_PERIMETER | [ModelCopyJob](#modelcopyjob) |  |
| `GetModelCustomizationJob` | DOCUMENTATION, DATA_PERIMETER | [ModelCustomizationJob](#modelcustomizationjob) | [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1), [Mitigation.BEDROCK.ModelCustomizationJob.2](#mitigationbedrockmodelcustomizationjob2), [Mitigation.BEDROCK.ModelCustomizationJob.3](#mitigationbedrockmodelcustomizationjob3), [Mitigation.BEDROCK.ModelCustomizationJob.5](#mitigationbedrockmodelcustomizationjob5) |
| `GetModelImportJob` | DOCUMENTATION | [ModelImportJob](#modelimportjob) | [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1), [Mitigation.BEDROCK.ModelImportJob.2](#mitigationbedrockmodelimportjob2), [Mitigation.BEDROCK.ModelImportJob.3](#mitigationbedrockmodelimportjob3), [Mitigation.BEDROCK.ModelImportJob.5](#mitigationbedrockmodelimportjob5) |
| `GetModelInvocationJob` | DOCUMENTATION, DATA_PERIMETER | [ModelInvocationJob](#modelinvocationjob) | [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1), [Mitigation.BEDROCK.ModelInvocationJob.2](#mitigationbedrockmodelinvocationjob2), [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3), [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4), [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6) |
| `GetModelInvocationLoggingConfiguration` | DOCUMENTATION, DATA_PERIMETER | [ModelInvocationLoggingConfiguration](#modelinvocationloggingconfiguration) | [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1), [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2) |
| `GetOrganizationDataRetentionStorage` | DOCUMENTATION | [OrganizationDataRetentionStorage](#organizationdataretentionstorage) | [Mitigation.BEDROCK.OrganizationDataRetentionStorage.1](#mitigationbedrockorganizationdataretentionstorage1) |
| `GetProject` | DOCUMENTATION | [Project](#project) |  |
| `GetProjectDataRetentionStorage` | DOCUMENTATION | [Project](#project) |  |
| `GetPromptRouter` | DOCUMENTATION, DATA_PERIMETER | [PromptRouter](#promptrouter) |  |
| `GetProvisionedModelThroughput` | DOCUMENTATION | [ProvisionedModelThroughput](#provisionedmodelthroughput) |  |
| `GetResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [CustomModel](#custommodel), [Guardrail](#guardrail) | [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4), [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3) |
| `GetTrustedAccessProgram` | DOCUMENTATION | [TrustedAccessProgram](#trustedaccessprogram) |  |
| `GetTrustedAccessProgramAccountEnrollment` | DOCUMENTATION | [TrustedAccessProgram](#trustedaccessprogram) |  |
| `GetTrustedAccessProgramOrganizationEnrollment` | DOCUMENTATION | [TrustedAccessProgram](#trustedaccessprogram) |  |
| `GetTrustedAccessProgramProjectEnrollment` | DOCUMENTATION | [Project](#project), [TrustedAccessProgram](#trustedaccessprogram) |  |
| `GetUseCaseForModelAccess` | DOCUMENTATION, DATA_PERIMETER | [UseCaseForModelAccess](#usecaseformodelaccess) |  |
| `ListAdvancedPromptOptimizationJobs` | DOCUMENTATION, DATA_PERIMETER | [AdvancedPromptOptimizationJob](#advancedpromptoptimizationjob) |  |
| `ListAutomatedReasoningPolicies` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy) |  |
| `ListAutomatedReasoningPolicyBuildWorkflows` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) |  |
| `ListAutomatedReasoningPolicyTestCases` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyTestCase](#automatedreasoningpolicytestcase) |  |
| `ListAutomatedReasoningPolicyTestResults` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow), [AutomatedReasoningPolicyTestCase](#automatedreasoningpolicytestcase) |  |
| `ListCustomModelDeployments` | DOCUMENTATION, DATA_PERIMETER | [CustomModelDeployment](#custommodeldeployment) |  |
| `ListCustomModels` | DOCUMENTATION, DATA_PERIMETER | [CustomModel](#custommodel) |  |
| `ListEnforcedGuardrailsConfiguration` | DOCUMENTATION, DATA_PERIMETER | [EnforcedGuardrailConfiguration](#enforcedguardrailconfiguration) |  |
| `ListEvaluationJobs` | DOCUMENTATION, DATA_PERIMETER | [EvaluationJob](#evaluationjob) |  |
| `ListFoundationModelAgreementOffers` | DOCUMENTATION, DATA_PERIMETER | [FoundationModel](#foundationmodel) |  |
| `ListFoundationModels` | DOCUMENTATION, DATA_PERIMETER | [FoundationModel](#foundationmodel) |  |
| `ListGuardrails` | DOCUMENTATION, DATA_PERIMETER | [Guardrail](#guardrail) |  |
| `ListImportedModels` | DOCUMENTATION, DATA_PERIMETER | [ImportedModel](#importedmodel) |  |
| `ListInferenceProfiles` | DOCUMENTATION, DATA_PERIMETER | [InferenceProfile](#inferenceprofile) |  |
| `ListMarketplaceModelEndpoints` | DOCUMENTATION, DATA_PERIMETER | [MarketplaceModelEndpoint](#marketplacemodelendpoint) |  |
| `ListModelCopyJobs` | DOCUMENTATION, DATA_PERIMETER | [ModelCopyJob](#modelcopyjob) |  |
| `ListModelCustomizationJobs` | DOCUMENTATION, DATA_PERIMETER | [ModelCustomizationJob](#modelcustomizationjob) |  |
| `ListModelImportJobs` | DOCUMENTATION, DATA_PERIMETER | [ModelImportJob](#modelimportjob) |  |
| `ListModelInvocationJobs` | DOCUMENTATION, DATA_PERIMETER | [ModelInvocationJob](#modelinvocationjob) | [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1), [Mitigation.BEDROCK.ModelInvocationJob.2](#mitigationbedrockmodelinvocationjob2), [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3), [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4), [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6) |
| `ListProjects` | DOCUMENTATION | [Project](#project) |  |
| `ListPromptRouters` | DOCUMENTATION, DATA_PERIMETER | [PromptRouter](#promptrouter) |  |
| `ListProvisionedModelThroughputs` | DOCUMENTATION, DATA_PERIMETER | [ProvisionedModelThroughput](#provisionedmodelthroughput) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [AdvancedPromptOptimizationJob](#advancedpromptoptimizationjob), [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyVersion](#automatedreasoningpolicyversion), [CustomModel](#custommodel), [CustomModelDeployment](#custommodeldeployment), [EvaluationJob](#evaluationjob), [Guardrail](#guardrail), [ImportedModel](#importedmodel), [InferenceProfile](#inferenceprofile), [ModelCustomizationJob](#modelcustomizationjob), [ModelImportJob](#modelimportjob), [ModelInvocationJob](#modelinvocationjob), [Project](#project), [PromptRouter](#promptrouter), [ProvisionedModelThroughput](#provisionedmodelthroughput) | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2), [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2), [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1), [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5), [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1), [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3), [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4), [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2), [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1), [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4), [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4), [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5), [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1), [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1), [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1) |
| `ListTrustedAccessPrograms` | DOCUMENTATION | [TrustedAccessProgram](#trustedaccessprogram) |  |
| `PutAccountDataRetention` | DOCUMENTATION, DATA_PERIMETER | [AccountDataRetention](#accountdataretention) |  |
| `PutAccountDataRetentionStorage` | DOCUMENTATION | [AccountDataRetentionStorage](#accountdataretentionstorage) | [Mitigation.BEDROCK.AccountDataRetentionStorage.1](#mitigationbedrockaccountdataretentionstorage1) |
| `PutEnforcedGuardrailConfiguration` | DOCUMENTATION, DATA_PERIMETER | [EnforcedGuardrailConfiguration](#enforcedguardrailconfiguration) |  |
| `PutModelInvocationLoggingConfiguration` | DOCUMENTATION, DATA_PERIMETER | [ModelInvocationLoggingConfiguration](#modelinvocationloggingconfiguration) | [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1), [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2) |
| `PutOrganizationDataRetentionStorage` | DOCUMENTATION | [OrganizationDataRetentionStorage](#organizationdataretentionstorage) | [Mitigation.BEDROCK.OrganizationDataRetentionStorage.1](#mitigationbedrockorganizationdataretentionstorage1) |
| `PutProjectDataRetentionStorage` | DOCUMENTATION | [Project](#project) |  |
| `PutResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [CustomModel](#custommodel), [Guardrail](#guardrail) | [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4), [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3) |
| `PutTrustedAccessProgramAccountEnrollment` | DOCUMENTATION | [TrustedAccessProgram](#trustedaccessprogram) |  |
| `PutTrustedAccessProgramOrganizationEnrollment` | DOCUMENTATION | [TrustedAccessProgram](#trustedaccessprogram) |  |
| `PutTrustedAccessProgramProjectEnrollment` | DOCUMENTATION | [Project](#project), [TrustedAccessProgram](#trustedaccessprogram) |  |
| `PutUseCaseForModelAccess` | DOCUMENTATION | [UseCaseForModelAccess](#usecaseformodelaccess) |  |
| `RegisterMarketplaceModelEndpoint` | DOCUMENTATION, DATA_PERIMETER | [MarketplaceModelEndpoint](#marketplacemodelendpoint) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.7](#mitigationbedrockmarketplacemodelendpoint7) |
| `StartAutomatedReasoningPolicyBuildWorkflow` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) | [Mitigation.BEDROCK.1](#mitigationbedrock1), [Mitigation.BEDROCK.2](#mitigationbedrock2) |
| `StartAutomatedReasoningPolicyTestWorkflow` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) |  |
| `StartTrustedAccessProgramAccountApplication` | DOCUMENTATION | [TrustedAccessProgram](#trustedaccessprogram) |  |
| `StartTrustedAccessProgramOrganizationApplication` | DOCUMENTATION | [TrustedAccessProgram](#trustedaccessprogram) |  |
| `StartTrustedAccessProgramProjectApplication` | DOCUMENTATION | [Project](#project), [TrustedAccessProgram](#trustedaccessprogram) |  |
| `StopAdvancedPromptOptimizationJob` | DOCUMENTATION, DATA_PERIMETER | [AdvancedPromptOptimizationJob](#advancedpromptoptimizationjob) |  |
| `StopEvaluationJob` | DOCUMENTATION, DATA_PERIMETER | [EvaluationJob](#evaluationjob) |  |
| `StopModelCustomizationJob` | DOCUMENTATION, DATA_PERIMETER | [ModelCustomizationJob](#modelcustomizationjob) |  |
| `StopModelInvocationJob` | DOCUMENTATION | [ModelInvocationJob](#modelinvocationjob) |  |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [AdvancedPromptOptimizationJob](#advancedpromptoptimizationjob), [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyVersion](#automatedreasoningpolicyversion), [CustomModel](#custommodel), [CustomModelDeployment](#custommodeldeployment), [EvaluationJob](#evaluationjob), [Guardrail](#guardrail), [ImportedModel](#importedmodel), [InferenceProfile](#inferenceprofile), [ModelCustomizationJob](#modelcustomizationjob), [ModelImportJob](#modelimportjob), [ModelInvocationJob](#modelinvocationjob), [Project](#project), [PromptRouter](#promptrouter), [ProvisionedModelThroughput](#provisionedmodelthroughput) | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2), [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2), [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1), [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5), [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1), [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3), [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4), [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2), [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1), [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4), [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4), [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5), [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1), [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1), [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [AdvancedPromptOptimizationJob](#advancedpromptoptimizationjob), [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyVersion](#automatedreasoningpolicyversion), [CustomModel](#custommodel), [CustomModelDeployment](#custommodeldeployment), [EvaluationJob](#evaluationjob), [Guardrail](#guardrail), [ImportedModel](#importedmodel), [InferenceProfile](#inferenceprofile), [ModelCustomizationJob](#modelcustomizationjob), [ModelImportJob](#modelimportjob), [ModelInvocationJob](#modelinvocationjob), [Project](#project), [PromptRouter](#promptrouter), [ProvisionedModelThroughput](#provisionedmodelthroughput) | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2), [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2), [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1), [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5), [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1), [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3), [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4), [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2), [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1), [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4), [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4), [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5), [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1), [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1), [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1) |
| `UpdateAutomatedReasoningPolicy` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy) |  |
| `UpdateAutomatedReasoningPolicyAnnotations` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicy](#automatedreasoningpolicy), [AutomatedReasoningPolicyBuildWorkflow](#automatedreasoningpolicybuildworkflow) |  |
| `UpdateAutomatedReasoningPolicyTestCase` | DOCUMENTATION, DATA_PERIMETER | [AutomatedReasoningPolicyTestCase](#automatedreasoningpolicytestcase) |  |
| `UpdateCustomModelDeployment` | DOCUMENTATION | [CustomModelDeployment](#custommodeldeployment) |  |
| `UpdateGuardrail` | DOCUMENTATION, DATA_PERIMETER | [Guardrail](#guardrail) | [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2) |
| `UpdateMarketplaceModelEndpoint` | DOCUMENTATION, DATA_PERIMETER | [MarketplaceModelEndpoint](#marketplacemodelendpoint) | [Mitigation.BEDROCK.MarketplaceModelEndpoint.1](#mitigationbedrockmarketplacemodelendpoint1), [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2), [Mitigation.BEDROCK.MarketplaceModelEndpoint.3](#mitigationbedrockmarketplacemodelendpoint3), [Mitigation.BEDROCK.MarketplaceModelEndpoint.4](#mitigationbedrockmarketplacemodelendpoint4), [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5), [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6), [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8) |
| `UpdateProject` | DOCUMENTATION | [Project](#project) |  |
| `UpdateProvisionedModelThroughput` | DOCUMENTATION | [ProvisionedModelThroughput](#provisionedmodelthroughput) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (13 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | yes | [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.1](#mitigationbedrockmodelinvocationloggingconfiguration1) |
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
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.BEDROCK.2](#mitigationbedrock2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.BEDROCK.CustomModel.4](#mitigationbedrockcustommodel4), [Mitigation.BEDROCK.Guardrail.3](#mitigationbedrockguardrail3) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.BEDROCK.AccountDataRetentionStorage.1](#mitigationbedrockaccountdataretentionstorage1), [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.1](#mitigationbedrockadvancedpromptoptimizationjob1), [Mitigation.BEDROCK.AutomatedReasoningPolicy.1](#mitigationbedrockautomatedreasoningpolicy1), [Mitigation.BEDROCK.CustomModel.3](#mitigationbedrockcustommodel3), [Mitigation.BEDROCK.EvaluationJob.2](#mitigationbedrockevaluationjob2), [Mitigation.BEDROCK.Guardrail.2](#mitigationbedrockguardrail2), [Mitigation.BEDROCK.ImportedModel.1](#mitigationbedrockimportedmodel1), [Mitigation.BEDROCK.MarketplaceModelEndpoint.5](#mitigationbedrockmarketplacemodelendpoint5), [Mitigation.BEDROCK.ModelInvocationJob.3](#mitigationbedrockmodelinvocationjob3), [Mitigation.BEDROCK.OrganizationDataRetentionStorage.1](#mitigationbedrockorganizationdataretentionstorage1) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | yes | [Mitigation.BEDROCK.MarketplaceModelEndpoint.3](#mitigationbedrockmarketplacemodelendpoint3) |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | yes | [Mitigation.BEDROCK.MarketplaceModelEndpoint.6](#mitigationbedrockmarketplacemodelendpoint6), [Mitigation.BEDROCK.ModelCustomizationJob.3](#mitigationbedrockmodelcustomizationjob3), [Mitigation.BEDROCK.ModelImportJob.3](#mitigationbedrockmodelimportjob3), [Mitigation.BEDROCK.ModelInvocationJob.4](#mitigationbedrockmodelinvocationjob4) |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | yes | [Mitigation.BEDROCK.MarketplaceModelEndpoint.1](#mitigationbedrockmarketplacemodelendpoint1) |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.BEDROCK.CustomModel.2](#mitigationbedrockcustommodel2), [Mitigation.BEDROCK.Guardrail.1](#mitigationbedrockguardrail1) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.BEDROCK.1](#mitigationbedrock1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.BEDROCK.AdvancedPromptOptimizationJob.2](#mitigationbedrockadvancedpromptoptimizationjob2), [Mitigation.BEDROCK.AutomatedReasoningPolicy.2](#mitigationbedrockautomatedreasoningpolicy2), [Mitigation.BEDROCK.AutomatedReasoningPolicyVersion.1](#mitigationbedrockautomatedreasoningpolicyversion1), [Mitigation.BEDROCK.CustomModel.5](#mitigationbedrockcustommodel5), [Mitigation.BEDROCK.CustomModelDeployment.1](#mitigationbedrockcustommodeldeployment1), [Mitigation.BEDROCK.EvaluationJob.3](#mitigationbedrockevaluationjob3), [Mitigation.BEDROCK.Guardrail.4](#mitigationbedrockguardrail4), [Mitigation.BEDROCK.ImportedModel.2](#mitigationbedrockimportedmodel2), [Mitigation.BEDROCK.InferenceProfile.1](#mitigationbedrockinferenceprofile1), [Mitigation.BEDROCK.MarketplaceModelEndpoint.7](#mitigationbedrockmarketplacemodelendpoint7), [Mitigation.BEDROCK.ModelCustomizationJob.4](#mitigationbedrockmodelcustomizationjob4), [Mitigation.BEDROCK.ModelImportJob.4](#mitigationbedrockmodelimportjob4), [Mitigation.BEDROCK.ModelInvocationJob.5](#mitigationbedrockmodelinvocationjob5), [Mitigation.BEDROCK.Project.1](#mitigationbedrockproject1), [Mitigation.BEDROCK.PromptRouter.1](#mitigationbedrockpromptrouter1), [Mitigation.BEDROCK.ProvisionedModelThroughput.1](#mitigationbedrockprovisionedmodelthroughput1) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.BEDROCK.CustomModel.1](#mitigationbedrockcustommodel1), [Mitigation.BEDROCK.EvaluationJob.1](#mitigationbedrockevaluationjob1), [Mitigation.BEDROCK.MarketplaceModelEndpoint.2](#mitigationbedrockmarketplacemodelendpoint2), [Mitigation.BEDROCK.ModelCustomizationJob.1](#mitigationbedrockmodelcustomizationjob1), [Mitigation.BEDROCK.ModelImportJob.1](#mitigationbedrockmodelimportjob1), [Mitigation.BEDROCK.ModelInvocationJob.1](#mitigationbedrockmodelinvocationjob1), [Mitigation.BEDROCK.ModelInvocationLoggingConfiguration.2](#mitigationbedrockmodelinvocationloggingconfiguration2) |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | yes | [Mitigation.BEDROCK.MarketplaceModelEndpoint.8](#mitigationbedrockmarketplacemodelendpoint8), [Mitigation.BEDROCK.ModelCustomizationJob.5](#mitigationbedrockmodelcustomizationjob5), [Mitigation.BEDROCK.ModelImportJob.5](#mitigationbedrockmodelimportjob5), [Mitigation.BEDROCK.ModelInvocationJob.6](#mitigationbedrockmodelinvocationjob6) |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | — |  |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | yes | [Mitigation.BEDROCK.MarketplaceModelEndpoint.4](#mitigationbedrockmarketplacemodelendpoint4), [Mitigation.BEDROCK.ModelCustomizationJob.2](#mitigationbedrockmodelcustomizationjob2), [Mitigation.BEDROCK.ModelImportJob.2](#mitigationbedrockmodelimportjob2), [Mitigation.BEDROCK.ModelInvocationJob.2](#mitigationbedrockmodelinvocationjob2) |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.BEDROCK.1](#threatbedrock1), [Threat.BEDROCK.2](#threatbedrock2), [Threat.BEDROCK.AccountDataRetentionStorage.2](#threatbedrockaccountdataretentionstorage2), [Threat.BEDROCK.AdvancedPromptOptimizationJob.3](#threatbedrockadvancedpromptoptimizationjob3), [Threat.BEDROCK.AdvancedPromptOptimizationJob.4](#threatbedrockadvancedpromptoptimizationjob4), [Threat.BEDROCK.AutomatedReasoningPolicy.3](#threatbedrockautomatedreasoningpolicy3), [Threat.BEDROCK.AutomatedReasoningPolicy.4](#threatbedrockautomatedreasoningpolicy4), [Threat.BEDROCK.AutomatedReasoningPolicy.5](#threatbedrockautomatedreasoningpolicy5), [Threat.BEDROCK.CustomModel.3](#threatbedrockcustommodel3), [Threat.BEDROCK.CustomModel.4](#threatbedrockcustommodel4), [Threat.BEDROCK.CustomModel.5](#threatbedrockcustommodel5), [Threat.BEDROCK.CustomModel.6](#threatbedrockcustommodel6), [Threat.BEDROCK.CustomModel.7](#threatbedrockcustommodel7), [Threat.BEDROCK.EvaluationJob.3](#threatbedrockevaluationjob3), [Threat.BEDROCK.EvaluationJob.4](#threatbedrockevaluationjob4), [Threat.BEDROCK.Guardrail.3](#threatbedrockguardrail3), [Threat.BEDROCK.Guardrail.4](#threatbedrockguardrail4), [Threat.BEDROCK.Guardrail.5](#threatbedrockguardrail5), [Threat.BEDROCK.Guardrail.6](#threatbedrockguardrail6), [Threat.BEDROCK.Guardrail.7](#threatbedrockguardrail7), [Threat.BEDROCK.ImportedModel.3](#threatbedrockimportedmodel3), [Threat.BEDROCK.ImportedModel.4](#threatbedrockimportedmodel4), [Threat.BEDROCK.ImportedModel.5](#threatbedrockimportedmodel5), [Threat.BEDROCK.MarketplaceModelEndpoint.5](#threatbedrockmarketplacemodelendpoint5), [Threat.BEDROCK.MarketplaceModelEndpoint.6](#threatbedrockmarketplacemodelendpoint6), [Threat.BEDROCK.ModelCustomizationJob.4](#threatbedrockmodelcustomizationjob4), [Threat.BEDROCK.ModelImportJob.4](#threatbedrockmodelimportjob4), [Threat.BEDROCK.ModelInvocationJob.4](#threatbedrockmodelinvocationjob4), [Threat.BEDROCK.ModelInvocationJob.6](#threatbedrockmodelinvocationjob6), [Threat.BEDROCK.OrganizationDataRetentionStorage.2](#threatbedrockorganizationdataretentionstorage2) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.BEDROCK.AccountDataRetentionStorage.1](#threatbedrockaccountdataretentionstorage1), [Threat.BEDROCK.AdvancedPromptOptimizationJob.1](#threatbedrockadvancedpromptoptimizationjob1), [Threat.BEDROCK.AutomatedReasoningPolicy.1](#threatbedrockautomatedreasoningpolicy1), [Threat.BEDROCK.CustomModel.1](#threatbedrockcustommodel1), [Threat.BEDROCK.EvaluationJob.1](#threatbedrockevaluationjob1), [Threat.BEDROCK.Guardrail.1](#threatbedrockguardrail1), [Threat.BEDROCK.ImportedModel.1](#threatbedrockimportedmodel1), [Threat.BEDROCK.MarketplaceModelEndpoint.2](#threatbedrockmarketplacemodelendpoint2), [Threat.BEDROCK.ModelInvocationJob.2](#threatbedrockmodelinvocationjob2), [Threat.BEDROCK.OrganizationDataRetentionStorage.1](#threatbedrockorganizationdataretentionstorage1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.BEDROCK.1](#threatbedrock1), [Threat.BEDROCK.2](#threatbedrock2), [Threat.BEDROCK.AdvancedPromptOptimizationJob.4](#threatbedrockadvancedpromptoptimizationjob4), [Threat.BEDROCK.AutomatedReasoningPolicy.4](#threatbedrockautomatedreasoningpolicy4), [Threat.BEDROCK.AutomatedReasoningPolicy.5](#threatbedrockautomatedreasoningpolicy5), [Threat.BEDROCK.CustomModel.5](#threatbedrockcustommodel5), [Threat.BEDROCK.CustomModel.6](#threatbedrockcustommodel6), [Threat.BEDROCK.CustomModel.7](#threatbedrockcustommodel7), [Threat.BEDROCK.EvaluationJob.4](#threatbedrockevaluationjob4), [Threat.BEDROCK.Guardrail.4](#threatbedrockguardrail4), [Threat.BEDROCK.Guardrail.5](#threatbedrockguardrail5), [Threat.BEDROCK.Guardrail.6](#threatbedrockguardrail6), [Threat.BEDROCK.Guardrail.7](#threatbedrockguardrail7), [Threat.BEDROCK.ImportedModel.4](#threatbedrockimportedmodel4), [Threat.BEDROCK.ImportedModel.5](#threatbedrockimportedmodel5), [Threat.BEDROCK.MarketplaceModelEndpoint.5](#threatbedrockmarketplacemodelendpoint5), [Threat.BEDROCK.MarketplaceModelEndpoint.6](#threatbedrockmarketplacemodelendpoint6), [Threat.BEDROCK.MarketplaceModelEndpoint.7](#threatbedrockmarketplacemodelendpoint7), [Threat.BEDROCK.ModelCustomizationJob.1](#threatbedrockmodelcustomizationjob1), [Threat.BEDROCK.ModelCustomizationJob.4](#threatbedrockmodelcustomizationjob4), [Threat.BEDROCK.ModelCustomizationJob.5](#threatbedrockmodelcustomizationjob5), [Threat.BEDROCK.ModelImportJob.4](#threatbedrockmodelimportjob4), [Threat.BEDROCK.ModelImportJob.5](#threatbedrockmodelimportjob5), [Threat.BEDROCK.ModelInvocationJob.1](#threatbedrockmodelinvocationjob1), [Threat.BEDROCK.ModelInvocationJob.6](#threatbedrockmodelinvocationjob6), [Threat.BEDROCK.ModelInvocationJob.7](#threatbedrockmodelinvocationjob7) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.BEDROCK.AccountDataRetentionStorage.2](#threatbedrockaccountdataretentionstorage2), [Threat.BEDROCK.AdvancedPromptOptimizationJob.2](#threatbedrockadvancedpromptoptimizationjob2), [Threat.BEDROCK.AdvancedPromptOptimizationJob.3](#threatbedrockadvancedpromptoptimizationjob3), [Threat.BEDROCK.AutomatedReasoningPolicy.2](#threatbedrockautomatedreasoningpolicy2), [Threat.BEDROCK.AutomatedReasoningPolicy.3](#threatbedrockautomatedreasoningpolicy3), [Threat.BEDROCK.AutomatedReasoningPolicyVersion.1](#threatbedrockautomatedreasoningpolicyversion1), [Threat.BEDROCK.CustomModel.2](#threatbedrockcustommodel2), [Threat.BEDROCK.CustomModel.3](#threatbedrockcustommodel3), [Threat.BEDROCK.CustomModelDeployment.1](#threatbedrockcustommodeldeployment1), [Threat.BEDROCK.EvaluationJob.2](#threatbedrockevaluationjob2), [Threat.BEDROCK.EvaluationJob.3](#threatbedrockevaluationjob3), [Threat.BEDROCK.Guardrail.2](#threatbedrockguardrail2), [Threat.BEDROCK.Guardrail.3](#threatbedrockguardrail3), [Threat.BEDROCK.ImportedModel.2](#threatbedrockimportedmodel2), [Threat.BEDROCK.ImportedModel.3](#threatbedrockimportedmodel3), [Threat.BEDROCK.InferenceProfile.1](#threatbedrockinferenceprofile1), [Threat.BEDROCK.MarketplaceModelEndpoint.1](#threatbedrockmarketplacemodelendpoint1), [Threat.BEDROCK.MarketplaceModelEndpoint.3](#threatbedrockmarketplacemodelendpoint3), [Threat.BEDROCK.MarketplaceModelEndpoint.7](#threatbedrockmarketplacemodelendpoint7), [Threat.BEDROCK.ModelCustomizationJob.1](#threatbedrockmodelcustomizationjob1), [Threat.BEDROCK.ModelCustomizationJob.2](#threatbedrockmodelcustomizationjob2), [Threat.BEDROCK.ModelCustomizationJob.5](#threatbedrockmodelcustomizationjob5), [Threat.BEDROCK.ModelImportJob.1](#threatbedrockmodelimportjob1), [Threat.BEDROCK.ModelImportJob.2](#threatbedrockmodelimportjob2), [Threat.BEDROCK.ModelImportJob.5](#threatbedrockmodelimportjob5), [Threat.BEDROCK.ModelInvocationJob.1](#threatbedrockmodelinvocationjob1), [Threat.BEDROCK.ModelInvocationJob.3](#threatbedrockmodelinvocationjob3), [Threat.BEDROCK.ModelInvocationJob.4](#threatbedrockmodelinvocationjob4), [Threat.BEDROCK.ModelInvocationJob.7](#threatbedrockmodelinvocationjob7), [Threat.BEDROCK.ModelInvocationLoggingConfiguration.1](#threatbedrockmodelinvocationloggingconfiguration1), [Threat.BEDROCK.ModelInvocationLoggingConfiguration.2](#threatbedrockmodelinvocationloggingconfiguration2), [Threat.BEDROCK.ModelInvocationLoggingConfiguration.3](#threatbedrockmodelinvocationloggingconfiguration3), [Threat.BEDROCK.OrganizationDataRetentionStorage.2](#threatbedrockorganizationdataretentionstorage2), [Threat.BEDROCK.Project.1](#threatbedrockproject1), [Threat.BEDROCK.PromptRouter.1](#threatbedrockpromptrouter1), [Threat.BEDROCK.ProvisionedModelThroughput.1](#threatbedrockprovisionedmodelthroughput1) |
| [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Threat.BEDROCK.MarketplaceModelEndpoint.4](#threatbedrockmarketplacemodelendpoint4), [Threat.BEDROCK.ModelCustomizationJob.3](#threatbedrockmodelcustomizationjob3), [Threat.BEDROCK.ModelImportJob.3](#threatbedrockmodelimportjob3), [Threat.BEDROCK.ModelInvocationJob.5](#threatbedrockmodelinvocationjob5) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.BEDROCK.AccountDataRetentionStorage.1](#threatbedrockaccountdataretentionstorage1), [Threat.BEDROCK.AutomatedReasoningPolicy.1](#threatbedrockautomatedreasoningpolicy1), [Threat.BEDROCK.CustomModel.1](#threatbedrockcustommodel1), [Threat.BEDROCK.Guardrail.1](#threatbedrockguardrail1), [Threat.BEDROCK.ImportedModel.1](#threatbedrockimportedmodel1), [Threat.BEDROCK.MarketplaceModelEndpoint.2](#threatbedrockmarketplacemodelendpoint2), [Threat.BEDROCK.OrganizationDataRetentionStorage.1](#threatbedrockorganizationdataretentionstorage1) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.BEDROCK.CustomModel.5](#threatbedrockcustommodel5), [Threat.BEDROCK.CustomModel.6](#threatbedrockcustommodel6), [Threat.BEDROCK.EvaluationJob.4](#threatbedrockevaluationjob4), [Threat.BEDROCK.Guardrail.6](#threatbedrockguardrail6), [Threat.BEDROCK.MarketplaceModelEndpoint.5](#threatbedrockmarketplacemodelendpoint5), [Threat.BEDROCK.ModelCustomizationJob.4](#threatbedrockmodelcustomizationjob4), [Threat.BEDROCK.ModelImportJob.4](#threatbedrockmodelimportjob4), [Threat.BEDROCK.ModelInvocationJob.6](#threatbedrockmodelinvocationjob6), [Threat.BEDROCK.ModelInvocationLoggingConfiguration.1](#threatbedrockmodelinvocationloggingconfiguration1) |
| [Lateral Movement](../threat-impacts.md#lateral-movement) | [Threat.BEDROCK.ModelImportJob.1](#threatbedrockmodelimportjob1) |
