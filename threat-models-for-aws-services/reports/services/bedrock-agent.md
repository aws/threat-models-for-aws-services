# Agents for Amazon Bedrock (bedrock-agent) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Agents for Amazon Bedrock helps you create and manage generative AI applications that act on behalf of your users. It helps you configure agents that use a foundation model to interpret requests, plan steps, and complete tasks through your business systems.

49 threats and 30 mitigations across 12 resource types and 86 API operations. 15 of 38 mitigation goals are covered, implemented by 73 implementations.

Source service model: [bedrock-agent](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/bedrock-agent/service/2023-06-05/bedrock-agent-2023-06-05.json)

---

## Threat Summary

### [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.17](#threatbedrock-agentknowledgebase17) | Threat actor, with network adjacency to the connection path between a private resource and an Amazon Bedrock knowledge base's VPC configuration that has not been configured to encrypt data in transit, can capture the VPC configuration network traffic and read data in transit that has not been encrypted. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.Agent.1](#threatbedrock-agentagent1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock agent, can encrypt the agent's instructions, prompt templates, action group schemas, knowledge base association descriptions, and memory with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2) |
| [Threat.BEDROCK-AGENT.DataSource.2](#threatbedrock-agentdatasource2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock knowledge base's data source's transient data storage, can encrypt the transient ingestion data with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1) |
| [Threat.BEDROCK-AGENT.Flow.1](#threatbedrock-agentflow1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock flow, can encrypt the flow's working draft, subsequent flow versions, and flow execution data with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2) |
| [Threat.BEDROCK-AGENT.KnowledgeBase.2](#threatbedrock-agentknowledgebase2) | IAM principal, with IAM permissions to create an Amazon Bedrock knowledge base, can encrypt the knowledge base's transient ingestion data and Bedrock-managed datastore of embeddings, text, metadata and raw files with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5) |
| [Threat.BEDROCK-AGENT.Prompt.1](#threatbedrock-agentprompt1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt, can encrypt the prompt's variants and subsequent prompt versions with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1) |
| [Threat.BEDROCK-AGENT.RetrievalInstruction.1](#threatbedrock-agentretrievalinstruction1) | IAM principal, with IAM permissions to create an Amazon Bedrock retrieval instruction, can encrypt the retrieval guidance, persona, answer format, and answer policy content in the DRAFT and every numbered version of the retrieval instruction with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1) |

### [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.AgentAlias.2](#threatbedrock-agentagentalias2) | IAM principal, with IAM permissions to use an Amazon Bedrock agent alias, can interact with the agent alias without a record of their activities being persisted by vended application and event log delivery. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.AgentAlias.2](#mitigationbedrock-agentagentalias2) |
| [Threat.BEDROCK-AGENT.KnowledgeBase.13](#threatbedrock-agentknowledgebase13) | IAM principal, with IAM permissions to use an Amazon Bedrock knowledge base, can run data ingestion jobs that add, update or delete documents in the knowledge base without a record of those ingestion jobs and their document changes being persisted by vended application log delivery. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12) |

### [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.4](#threatbedrock-agentknowledgebase4) | Threat actor, with knowledge of a flawed federated identity provider configuration or application authentication logic that supplies the end-user identity an Amazon Bedrock knowledge base uses for ACL-aware retrieval, can take advantage of the flawed federated identity provider configuration or application authentication logic to gain unauthorized access to the knowledge base. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6), [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.1](#threatbedrock-agent1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.2](#mitigationbedrock-agent2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.10](#threatbedrock-agentknowledgebase10) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock knowledge base through its resource-based policy, can use my knowledge base. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.Agent.5](#threatbedrock-agentagent5) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock agent's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access), [Resource Hijacking](../threat-impacts.md#resource-hijacking) | [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1) |
| [Threat.BEDROCK-AGENT.Flow.5](#threatbedrock-agentflow5) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock flow's IAM execution role through its trust policy, can assume my execution role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1) |
| [Threat.BEDROCK-AGENT.KnowledgeBase.12](#threatbedrock-agentknowledgebase12) | Untrusted IAM principal, that has been granted access to my Amazon Bedrock knowledge base's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.Agent.3](#threatbedrock-agentagent3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock agent, can encrypt its information with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2) |
| [Threat.BEDROCK-AGENT.DataSource.3](#threatbedrock-agentdatasource3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock knowledge base's data source's transient data storage, can encrypt the transient data storage with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1) |
| [Threat.BEDROCK-AGENT.Flow.3](#threatbedrock-agentflow3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock flow, can encrypt its working draft, subsequent flow versions and flow execution data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2) |
| [Threat.BEDROCK-AGENT.KnowledgeBase.5](#threatbedrock-agentknowledgebase5) | IAM principal, with IAM permissions to create an Amazon Bedrock knowledge base, can encrypt its transient ingestion data and permanent indexed data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5) |
| [Threat.BEDROCK-AGENT.Prompt.3](#threatbedrock-agentprompt3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt, can encrypt the prompt with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1) |
| [Threat.BEDROCK-AGENT.RetrievalInstruction.3](#threatbedrock-agentretrievalinstruction3) | IAM principal, with IAM permissions to create an Amazon Bedrock retrieval instruction, can encrypt its content with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1) |

### [Logging disablement](../potential-threats.md#logging-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.AgentAlias.3](#threatbedrock-agentagentalias3) | IAM principal, with IAM permissions to modify an Amazon Bedrock agent alias's CloudWatch Logs vended log delivery, can disable application logging and event logging for the agent alias. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.AgentAlias.2](#mitigationbedrock-agentagentalias2) |
| [Threat.BEDROCK-AGENT.KnowledgeBase.16](#threatbedrock-agentknowledgebase16) | IAM principal, with IAM permissions to modify an Amazon Bedrock knowledge base's CloudWatch Logs vended log delivery, can disable APPLICATION_LOGS ingestion logging for the knowledge base. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12) |

### [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.9](#threatbedrock-agentknowledgebase9) | IAM principal, with IAM permissions on my Amazon Bedrock knowledge base and access to an unexpected network, can interact with my knowledge base from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2) |

### [Network traffic interception through AWS network-inspection features](../potential-threats.md#network-traffic-interception-through-aws-network-inspection-features)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.15](#threatbedrock-agentknowledgebase15) | Threat actor, with permissions to configure AWS network-inspection resources that target the network interfaces used by the Amazon Bedrock knowledge base's VPC configuration in a VPC, or to redirect traffic to or from those interfaces through an inspection appliance they control, can capture network traffic at the network interfaces used by the VPC configuration or at the redirected path, and read data in transit that has not been encrypted. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9) |

### [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.DataSource.1](#threatbedrock-agentdatasource1) | My IAM principal, with IAM permissions to configure my Amazon Bedrock knowledge base's data source, can configure my data source to use an untrusted Confluence, Microsoft SharePoint, Salesforce, or other third-party instance endpoint or website to connect to and crawl when syncing content into my knowledge base. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.Agent.2](#threatbedrock-agentagent2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock agent, can configure the agent without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3) |
| [Threat.BEDROCK-AGENT.AgentAlias.1](#threatbedrock-agentagentalias1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock agent alias, can configure the agent alias without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1) |
| [Threat.BEDROCK-AGENT.Flow.2](#threatbedrock-agentflow2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock flow, can configure the flow without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3) |
| [Threat.BEDROCK-AGENT.FlowAlias.1](#threatbedrock-agentflowalias1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock flow alias, can configure the flow alias without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1) |
| [Threat.BEDROCK-AGENT.KnowledgeBase.3](#threatbedrock-agentknowledgebase3) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock knowledge base, can configure the knowledge base without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11) |
| [Threat.BEDROCK-AGENT.Prompt.2](#threatbedrock-agentprompt2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt, can configure the prompt without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2) |
| [Threat.BEDROCK-AGENT.PromptVersion.1](#threatbedrock-agentpromptversion1) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt version, can configure the prompt version without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1) |
| [Threat.BEDROCK-AGENT.RetrievalInstruction.2](#threatbedrock-agentretrievalinstruction2) | IAM principal, with IAM permissions to create or modify an Amazon Bedrock retrieval instruction, can configure the retrieval instruction without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.2](#threatbedrock-agent2) | IAM principal, with IAM permissions on untrusted Amazon Bedrock resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.1](#mitigationbedrock-agent1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.7](#threatbedrock-agentknowledgebase7) | My IAM principal, with IAM permissions on an untrusted Amazon Bedrock knowledge base, can interact with the untrusted knowledge base, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.3](#mitigationbedrock-agentknowledgebase3) |

### [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.8](#threatbedrock-agentknowledgebase8) | IAM principal, with IAM permissions to create an Amazon Bedrock knowledge base's VPC configuration, can create the VPC configuration with its private gateway's network interfaces in a single Availability Zone. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.7](#mitigationbedrock-agentknowledgebase7) |

### [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.Agent.6](#threatbedrock-agentagent6) | IAM principal, with unintended IAM permissions to read instructions, prompt templates, knowledge base association descriptions, and memory session summaries from an Amazon Bedrock agent that has been encrypted with an AWS owned KMS key, can read instructions, prompt templates, knowledge base association descriptions, and memory session summaries in the agent. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2) |
| [Threat.BEDROCK-AGENT.Flow.6](#threatbedrock-agentflow6) | IAM principal, with unintended IAM permissions to read flow definitions from an Amazon Bedrock flow that has been encrypted with an AWS owned KMS key, can read flow definitions in the flow. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2) |
| [Threat.BEDROCK-AGENT.Prompt.5](#threatbedrock-agentprompt5) | IAM principal, with unintended IAM permissions to read prompt variants and their templates from an Amazon Bedrock prompt that has been encrypted with an AWS owned KMS key, can read prompt variants and their templates in the prompt. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1) |
| [Threat.BEDROCK-AGENT.RetrievalInstruction.5](#threatbedrock-agentretrievalinstruction5) | IAM principal, with unintended IAM permissions to read an Amazon Bedrock retrieval instruction that has been encrypted with an AWS owned KMS key, can read the persona, retrieval guidance, answer format, and answer policy in the retrieval instruction. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1) |

### [Unauthorized data access through service-managed KMS grants](../potential-threats.md#unauthorized-data-access-through-service-managed-kms-grants)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.6](#threatbedrock-agentknowledgebase6) | IAM principal, with unintended IAM permissions to read stored data from an Amazon Bedrock knowledge base where the service decrypts the data under a KMS grant, can read stored data in the knowledge base because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2), [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.Agent.4](#threatbedrock-agentagent4) | IAM principal, with unintended IAM permissions to read instructions, prompt templates, knowledge base association descriptions and memory session summaries from an Amazon Bedrock agent that does not use a KMS customer managed key for encryption at rest, can read instructions, prompt templates, knowledge base association descriptions and memory session summaries in the agent. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2) |
| [Threat.BEDROCK-AGENT.Flow.4](#threatbedrock-agentflow4) | IAM principal, with unintended IAM permissions to read flow definitions from an Amazon Bedrock flow that does not use a KMS customer managed key for encryption at rest, can read flow definitions in the flow. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2) |
| [Threat.BEDROCK-AGENT.Prompt.4](#threatbedrock-agentprompt4) | IAM principal, with unintended IAM permissions to read prompt variants and their templates from an Amazon Bedrock prompt that does not use a KMS customer managed key for encryption at rest, can read prompt variants and their templates in the prompt. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1) |
| [Threat.BEDROCK-AGENT.RetrievalInstruction.4](#threatbedrock-agentretrievalinstruction4) | IAM principal, with unintended IAM permissions to read an Amazon Bedrock retrieval instruction that does not use a KMS customer managed key for encryption at rest, can read the instruction content (retrieval guidance, persona, answer format, and answer policy) in the retrieval instruction. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1) |

### [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.1](#threatbedrock-agentknowledgebase1) | IAM principal, with IAM permissions to create an Amazon Bedrock knowledge base that is not attached to a VPC, can use the knowledge base to send and receive traffic outside the network controls a VPC would enforce. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4) |

### [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.11](#threatbedrock-agentknowledgebase11) | Threat actor, with knowledge of a vulnerable external identity provider configured in IAM or IAM Identity Center as a trusted identity source for an Amazon Bedrock knowledge base, can gain federated access to the documents that the knowledge base returns for another user. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10) |

### [Weak authentication problem](../potential-threats.md#weak-authentication-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.BEDROCK-AGENT.KnowledgeBase.14](#threatbedrock-agentknowledgebase14) | Threat actor, with knowledge of an Amazon Bedrock knowledge base that has been configured to use unverified, caller-asserted user context (`API_INPUT_ONLY`) for ACL-aware retrieval, can take advantage of the weak authentication mechanism to access the knowledge base. | [Data Collection](../threat-impacts.md#data-collection), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.BEDROCK-AGENT.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Bedrock service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.2](#mitigationbedrock-agent2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Bedrock is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for Agents build-time API calls. An IAM principal from outside your organization can use that network path to make Amazon Bedrock API calls with its own credentials. That access enables transfer of data from your VPC to Amazon Bedrock knowledge bases in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetPrompt` | `$.promptIdentifier` |
| `bedrock-agent:IngestKnowledgeBaseDocuments` | `$.dataSourceId`, `$.documents[*].content.custom.inlineContent.byteContent.data`, `$.documents[*].content.custom.inlineContent.textContent.data`, `$.knowledgeBaseId` |

### Threat.BEDROCK-AGENT.2

IAM principal, with IAM permissions on untrusted Amazon Bedrock resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.1](#mitigationbedrock-agent1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Bedrock API calls from your VPCs can target resources in another account. An IAM principal on your network using credentials with permissions on such a resource can ingest your documents into it or read its prompt templates.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetPrompt` | `$.promptIdentifier` |
| `bedrock-agent:IngestKnowledgeBaseDocuments` | `$.dataSourceId`, `$.documents[*].content.custom.inlineContent.byteContent.data`, `$.documents[*].content.custom.inlineContent.textContent.data`, `$.knowledgeBaseId` |

### Threat.BEDROCK-AGENT.Agent.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock agent, can encrypt the agent's instructions, prompt templates, action group schemas, knowledge base association descriptions, and memory with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your Amazon Bedrock agent chooses the KMS key that encrypts the agent's data by setting `$.customerEncryptionKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that agent data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgent` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:UpdateAgent` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.Agent.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock agent, can configure the agent without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock agent can omit the required tags, or remove them later through `UntagResource`. An agent left without those tags still carries out tasks and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgent` | `$.tags{key}` |
| `bedrock-agent:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-AGENT.Agent.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock agent, can encrypt its information with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock agent chooses whether the AWS owned key protects its information at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgent` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:UpdateAgent` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.Agent.4

IAM principal, with unintended IAM permissions to read instructions, prompt templates, knowledge base association descriptions and memory session summaries from an Amazon Bedrock agent that does not use a KMS customer managed key for encryption at rest, can read instructions, prompt templates, knowledge base association descriptions and memory session summaries in the agent.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your agent's information, such as its instructions, prompt templates and memory, is encrypted under an AWS owned key that you cannot audit or disable. An IAM principal holding the permission to call operations such as `GetAgent`, `GetAgentKnowledgeBase` and `GetAgentMemory` can read that information in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgent` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:GetAgent` | `$.agentId` |
| `bedrock-agent:GetAgentKnowledgeBase` | `$.agentId`, `$.agentVersion`, `$.knowledgeBaseId` |
| `bedrock-agent:GetAgentVersion` | `$.agentId`, `$.agentVersion` |
| `bedrock-agent:UpdateAgent` | `$.customerEncryptionKeyArn` |
| `bedrock-agent-runtime:GetAgentMemory` | `$.agentAliasId`, `$.agentId`, `$.memoryId` |

### Threat.BEDROCK-AGENT.Agent.5

Untrusted IAM principal, that has been granted access to my Amazon Bedrock agent's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access), [Resource Hijacking](../threat-impacts.md#resource-hijacking)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213](https://attack.mitre.org/techniques/T1213/), [T1496.004](https://attack.mitre.org/techniques/T1496/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock agent designates a service role through `$.agentResourceRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgent` | `$.agentResourceRoleArn` |
| `bedrock-agent:UpdateAgent` | `$.agentResourceRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK-AGENT.Agent.6

IAM principal, with unintended IAM permissions to read instructions, prompt templates, knowledge base association descriptions, and memory session summaries from an Amazon Bedrock agent that has been encrypted with an AWS owned KMS key, can read instructions, prompt templates, knowledge base association descriptions, and memory session summaries in the agent.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): Your Amazon Bedrock agent's instructions, prompt templates, knowledge base association descriptions, and memory session summaries can be encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetAgent` | `$.agentId` |
| `bedrock-agent:GetAgentKnowledgeBase` | `$.agentId`, `$.agentVersion`, `$.knowledgeBaseId` |
| `bedrock-agent:GetAgentVersion` | `$.agentId`, `$.agentVersion` |
| `bedrock-agent-runtime:GetAgentMemory` | `$.agentAliasId`, `$.agentId`, `$.memoryId` |

### Threat.BEDROCK-AGENT.AgentAlias.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock agent alias, can configure the agent alias without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock agent alias can omit the required tags, or remove them later through `UntagResource`. An agent alias left without those tags still serves invocations from your applications and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgentAlias` | `$.tags{key}` |
| `bedrock-agent:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-AGENT.AgentAlias.2

IAM principal, with IAM permissions to use an Amazon Bedrock agent alias, can interact with the agent alias without a record of their activities being persisted by vended application and event log delivery.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.AgentAlias.2](#mitigationbedrock-agentagentalias2)

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When vended application and event log delivery is not configured on your Amazon Bedrock agent alias, no application or event logs are written by vended log delivery to CloudWatch Logs, Amazon S3, or Firehose. An IAM principal with permissions to use the agent alias can interact with the agent alias, leaving no record of those interactions persisted by vended log delivery.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:InvokeAgent` | `$.inputText`, `$.sessionId` |

### Threat.BEDROCK-AGENT.AgentAlias.3

IAM principal, with IAM permissions to modify an Amazon Bedrock agent alias's CloudWatch Logs vended log delivery, can disable application logging and event logging for the agent alias.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.AgentAlias.2](#mitigationbedrock-agentagentalias2)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your Amazon Bedrock agent alias's CloudWatch Logs vended log delivery can delete its deliveries and delivery sources with `DeleteDelivery` and `DeleteDeliverySource`. Deleting them stops your agent alias's opt-in application and event logs from reaching CloudWatch Logs, Amazon S3, or Firehose while `InvokeAgent` calls on the agent alias continue.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudwatch-logs:DeleteDelivery` | `$.id` |
| `cloudwatch-logs:DeleteDeliverySource` | `$.name` |

### Threat.BEDROCK-AGENT.DataSource.1

My IAM principal, with IAM permissions to configure my Amazon Bedrock knowledge base's data source, can configure my data source to use an untrusted Confluence, Microsoft SharePoint, Salesforce, or other third-party instance endpoint or website to connect to and crawl when syncing content into my knowledge base.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)): An IAM principal that creates or modifies your Amazon Bedrock knowledge base's data source can set its connection configuration to an endpoint outside your organization or outside AWS. During each sync, Amazon Bedrock sends crawl requests that can carry your connector credentials to that endpoint and ingests the content it returns.

**Data perimeter:** `CreateDataSource` allows you to specify endpoints such as Confluence, Microsoft SharePoint, and Salesforce instances as the value for the `dataSourceConfiguration` request parameter. Because the subsequent requests against the endpoints are not governed by IAM, they are not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Data perimeter:** `UpdateDataSource` allows you to specify endpoints such as Confluence, Microsoft SharePoint, and Salesforce instances as the value for the `dataSourceConfiguration` request parameter. Because the subsequent requests against the endpoints are not governed by IAM, they are not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateDataSource` | `$.dataSourceConfiguration.confluenceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.managedKnowledgeBaseConnectorConfiguration.connectorParameters`, `$.dataSourceConfiguration.salesforceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.siteUrls[*]`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.tenantId`, `$.dataSourceConfiguration.webConfiguration.sourceConfiguration.urlConfiguration.seedUrls[*].url` |
| `bedrock-agent:UpdateDataSource` | `$.dataSourceConfiguration.confluenceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.managedKnowledgeBaseConnectorConfiguration.connectorParameters`, `$.dataSourceConfiguration.salesforceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.siteUrls[*]`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.tenantId`, `$.dataSourceConfiguration.webConfiguration.sourceConfiguration.urlConfiguration.seedUrls[*].url` |

### Threat.BEDROCK-AGENT.DataSource.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock knowledge base's data source's transient data storage, can encrypt the transient ingestion data with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your knowledge base's data source chooses the KMS key that encrypts the transient ingestion data by setting `$.serverSideEncryptionConfiguration.kmsKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that transient data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateDataSource` | `$.serverSideEncryptionConfiguration.kmsKeyArn` |
| `bedrock-agent:UpdateDataSource` | `$.serverSideEncryptionConfiguration.kmsKeyArn` |

### Threat.BEDROCK-AGENT.DataSource.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock knowledge base's data source's transient data storage, can encrypt the transient data storage with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock knowledge base's data source's transient data storage chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateDataSource` | `$.serverSideEncryptionConfiguration.kmsKeyArn` |
| `bedrock-agent:UpdateDataSource` | `$.serverSideEncryptionConfiguration.kmsKeyArn` |

### Threat.BEDROCK-AGENT.Flow.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock flow, can encrypt the flow's working draft, subsequent flow versions, and flow execution data with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your Amazon Bedrock flow chooses the KMS key that encrypts your flow data by setting `$.customerEncryptionKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that flow data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlow` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:UpdateFlow` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.Flow.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock flow, can configure the flow without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock flow can omit the required tags, on `CreateFlow` or later through `UntagResource`. An Amazon Bedrock flow left without those tags still runs when invoked and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlow` | `$.tags{key}` |
| `bedrock-agent:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-AGENT.Flow.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock flow, can encrypt its working draft, subsequent flow versions and flow execution data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock flow chooses whether the AWS owned key protects its working draft, subsequent flow versions and flow execution data at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlow` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:UpdateFlow` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.Flow.4

IAM principal, with unintended IAM permissions to read flow definitions from an Amazon Bedrock flow that does not use a KMS customer managed key for encryption at rest, can read flow definitions in the flow.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Your flow's working draft and version definitions are encrypted under the default AWS owned key, which you cannot disable or govern through a key policy. An IAM principal holding the permission to call operations such as `GetFlow` and `GetFlowVersion` can read those definitions in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlow` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:GetFlow` | `$.flowIdentifier`, `$.includedData` |
| `bedrock-agent:GetFlowVersion` | `$.flowIdentifier`, `$.flowVersion`, `$.includedData` |
| `bedrock-agent:UpdateFlow` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.Flow.5

Untrusted IAM principal, that has been granted access to my Amazon Bedrock flow's IAM execution role through its trust policy, can assume my execution role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1213](https://attack.mitre.org/techniques/T1213/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock flow designates an IAM execution role through `$.executionRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlow` | `$.executionRoleArn` |
| `bedrock-agent:UpdateFlow` | `$.executionRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK-AGENT.Flow.6

IAM principal, with unintended IAM permissions to read flow definitions from an Amazon Bedrock flow that has been encrypted with an AWS owned KMS key, can read flow definitions in the flow.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock flow's working draft and version definitions are encrypted at rest with an AWS owned key. That key type gives you no key policy to govern and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve them in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetFlow` | `$.flowIdentifier`, `$.includedData` |
| `bedrock-agent:GetFlowVersion` | `$.flowIdentifier`, `$.flowVersion`, `$.includedData` |

### Threat.BEDROCK-AGENT.FlowAlias.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock flow alias, can configure the flow alias without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock flow alias can omit the required tags, or remove them later through `UntagResource`. A flow alias left without those tags still accepts flow invocations and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlowAlias` | `$.tags{key}` |
| `bedrock-agent:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-AGENT.KnowledgeBase.1

IAM principal, with IAM permissions to create an Amazon Bedrock knowledge base that is not attached to a VPC, can use the knowledge base to send and receive traffic outside the network controls a VPC would enforce.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)): Your Amazon Bedrock knowledge base does not run in your VPCs when its data sources do not connect through a VPC configuration, which only managed knowledge bases support. An IAM principal with create permissions can then use it to send and receive traffic outside the network controls a VPC would enforce, reaching the public or third-party endpoint set in `$.storageConfiguration.pineconeConfiguration.connectionString`, `$.storageConfiguration.redisEnterpriseCloudConfiguration.endpoint`, `$.storageConfiguration.mongoDbAtlasConfiguration.endpoint` or `$.storageConfiguration.opensearchManagedClusterConfiguration.domainEndpoint`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.storageConfiguration.mongoDbAtlasConfiguration.endpoint`, `$.storageConfiguration.opensearchManagedClusterConfiguration.domainEndpoint`, `$.storageConfiguration.pineconeConfiguration.connectionString`, `$.storageConfiguration.redisEnterpriseCloudConfiguration.endpoint`, `$.storageConfiguration.type` |
| `bedrock-agent:IngestKnowledgeBaseDocuments` | `$.documents[*].content.custom.inlineContent.byteContent.data`, `$.documents[*].content.custom.inlineContent.textContent.data`, `$.documents[*].content.custom.s3Location.uri`, `$.documents[*].content.s3.s3Location.uri` |
| `bedrock-agent-runtime:Retrieve` | `$.retrievalQuery.text` |

### Threat.BEDROCK-AGENT.KnowledgeBase.2

IAM principal, with IAM permissions to create an Amazon Bedrock knowledge base, can encrypt the knowledge base's transient ingestion data and Bedrock-managed datastore of embeddings, text, metadata and raw files with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your knowledge base chooses the KMS key that encrypts its ingestion and stored data by setting `$.knowledgeBaseConfiguration.managedKnowledgeBaseConfiguration.serverSideEncryptionConfiguration.kmsKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that knowledge base data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.knowledgeBaseConfiguration.managedKnowledgeBaseConfiguration.serverSideEncryptionConfiguration.kmsKeyArn` |

### Threat.BEDROCK-AGENT.KnowledgeBase.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock knowledge base, can configure the knowledge base without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock knowledge base can omit the required tags, or remove them through `UntagResource`. A knowledge base left without those tags still searches your data when queried and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.tags{key}` |
| `bedrock-agent:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-AGENT.KnowledgeBase.4

Threat actor, with knowledge of a flawed federated identity provider configuration or application authentication logic that supplies the end-user identity an Amazon Bedrock knowledge base uses for ACL-aware retrieval, can take advantage of the flawed federated identity provider configuration or application authentication logic to gain unauthorized access to the knowledge base.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6), [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): For ACL-aware retrieval in your managed knowledge base, IAM or IAM Identity Center admits the identities your federated identity provider asserts, and your application authentication logic sets each user's email in `$.userContext.userId`. A defect in that provider's configuration or your authentication logic can let a threat actor gain unauthorized access to the knowledge base.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:AgenticRetrieveStream` | `$.userContext.userId` |
| `bedrock-agent-runtime:GetDocumentContent` | `$.userContext.userId` |
| `bedrock-agent-runtime:Retrieve` | `$.userContext.userId` |
| `sso-oidc:CreateTokenWithIAM` | `$.assertion` |
| `sts:AssumeRole` | `$.ProvidedContexts[*].ContextAssertion`, `$.RoleArn` |
| `sts:AssumeRoleWithSAML` | `$.PrincipalArn`, `$.RoleArn`, `$.SAMLAssertion` |
| `sts:AssumeRoleWithWebIdentity` | `$.RoleArn`, `$.WebIdentityToken` |

### Threat.BEDROCK-AGENT.KnowledgeBase.5

IAM principal, with IAM permissions to create an Amazon Bedrock knowledge base, can encrypt its transient ingestion data and permanent indexed data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock knowledge base chooses whether the AWS owned key protects its transient ingestion data and permanent indexed data at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.knowledgeBaseConfiguration.managedKnowledgeBaseConfiguration.serverSideEncryptionConfiguration.kmsKeyArn` |

### Threat.BEDROCK-AGENT.KnowledgeBase.6

IAM principal, with unintended IAM permissions to read stored data from an Amazon Bedrock knowledge base where the service decrypts the data under a KMS grant, can read stored data in the knowledge base because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2), [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1213](https://attack.mitre.org/techniques/T1213/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access through service-managed KMS grants](../potential-threats.md#unauthorized-data-access-through-service-managed-kms-grants)): Amazon Bedrock decrypts your stored data under a KMS grant it holds, so the key policy cannot restrict which principals read the data through it. For a managed knowledge base, your customer managed key provides auditing, lifecycle control, and availability control, not a per-principal gate on reading the data.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:AgenticRetrieveStream` | `$.messages[*].content.text`, `$.retrievers[*].configuration.knowledgeBase.knowledgeBaseId` |
| `bedrock-agent-runtime:GetDocumentContent` | `$.dataSourceId`, `$.documentId`, `$.knowledgeBaseId`, `$.outputFormat` |
| `bedrock-agent-runtime:Retrieve` | `$.knowledgeBaseId`, `$.retrievalQuery.text` |

### Threat.BEDROCK-AGENT.KnowledgeBase.7

My IAM principal, with IAM permissions on an untrusted Amazon Bedrock knowledge base, can interact with the untrusted knowledge base, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.3](#mitigationbedrock-agentknowledgebase3)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): A managed Amazon Bedrock knowledge base in an account outside your organization can grant your principals access through a resource-based policy. Your principals with IAM permissions on it can send data to it or receive data from it through operations such as `Retrieve` and `GetDocumentContent`. A `Retrieve` call to that knowledge base can carry your content in `$.retrievalQuery.text` and `$.retrievalQuery.image.inlineContent`, along with the requesting user's identifier in `$.userContext.userId`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:GetDocumentContent` | `$.documentId`, `$.knowledgeBaseId` |
| `bedrock-agent-runtime:Retrieve` | `$.knowledgeBaseId`, `$.retrievalQuery.image.inlineContent`, `$.retrievalQuery.text`, `$.userContext.userId` |

### Threat.BEDROCK-AGENT.KnowledgeBase.8

IAM principal, with IAM permissions to create an Amazon Bedrock knowledge base's VPC configuration, can create the VPC configuration with its private gateway's network interfaces in a single Availability Zone.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.7](#mitigationbedrock-agentknowledgebase7)

**Scoping** (for [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)): An IAM principal with permissions to create an Amazon Bedrock knowledge base's VPC configuration can set `$.subnetIds[*]` to place the network interfaces of the configuration's private gateway in a single Availability Zone. An impairment of that zone can then make your private resource unreachable for the syncs and query-time permission checks of every data source that uses the configuration.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateVpcConfiguration` | `$.subnetIds[*]` |

### Threat.BEDROCK-AGENT.KnowledgeBase.9

IAM principal, with IAM permissions on my Amazon Bedrock knowledge base and access to an unexpected network, can interact with my knowledge base from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your Amazon Bedrock knowledge base through the public Regional endpoints or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your knowledge base can call operations such as `Retrieve` and `GetDocumentContent` from an unexpected network.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:GetDocumentContent` | `$.documentId` |
| `bedrock-agent-runtime:Retrieve` | `$.retrievalQuery.text` |

### Threat.BEDROCK-AGENT.KnowledgeBase.10

Untrusted IAM principal, that has been granted access to my Amazon Bedrock knowledge base through its resource-based policy, can use my knowledge base.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1213](https://attack.mitre.org/techniques/T1213/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): A resource-based policy on your Amazon Bedrock managed knowledge base can grant permissions such as `bedrock:Retrieve` and `bedrock:GetDocumentContent` to principals outside your organization. Such a principal can then collect indexed passages and download your original documents when its own permissions also allow these actions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:GetDocumentContent` | `$.documentId`, `$.outputFormat`, `$.userContext.userId` |
| `bedrock-agent-runtime:Retrieve` | `$.retrievalQuery.text`, `$.userContext.userId` |

### Threat.BEDROCK-AGENT.KnowledgeBase.11

Threat actor, with knowledge of a vulnerable external identity provider configured in IAM or IAM Identity Center as a trusted identity source for an Amazon Bedrock knowledge base, can gain federated access to the documents that the knowledge base returns for another user.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An Amazon Bedrock knowledge base delegates authentication for your knowledge base to a trusted identity source in IAM or IAM Identity Center. If the external identity provider you connect to IAM or IAM Identity Center is vulnerable, a threat actor presenting a forged or replayed assertion can gain federated access to the documents that your knowledge base returns for another user.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:AgenticRetrieveStream` | *(any parameter)* |
| `bedrock-agent-runtime:GetDocumentContent` | *(any parameter)* |
| `bedrock-agent-runtime:Retrieve` | *(any parameter)* |
| `sso:GetRoleCredentials` | `$.x-amz-sso_bearer_token` |
| `sso-oidc:CreateTokenWithIAM` | `$.assertion`, `$.clientId` |
| `sts:AssumeRole` | `$.ProvidedContexts[*].ContextAssertion` |
| `sts:AssumeRoleWithSAML` | `$.PrincipalArn`, `$.RoleArn`, `$.SAMLAssertion` |
| `sts:AssumeRoleWithWebIdentity` | `$.RoleArn`, `$.WebIdentityToken` |

### Threat.BEDROCK-AGENT.KnowledgeBase.12

Untrusted IAM principal, that has been granted access to my Amazon Bedrock knowledge base's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Bedrock knowledge base designates a service role through `$.roleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as reading your data sources and vector store.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.roleArn` |
| `bedrock-agent:UpdateKnowledgeBase` | `$.roleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.BEDROCK-AGENT.KnowledgeBase.13

IAM principal, with IAM permissions to use an Amazon Bedrock knowledge base, can run data ingestion jobs that add, update or delete documents in the knowledge base without a record of those ingestion jobs and their document changes being persisted by vended application log delivery.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12)

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When vended application log delivery is not configured on your Amazon Bedrock knowledge base, no ingestion logs are written by log delivery to CloudWatch Logs. An IAM principal with permissions to use the Amazon Bedrock knowledge base can run data ingestion jobs that add, update or delete documents in the knowledge base, leaving no record of those ingestion jobs persisted by log delivery.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:StartIngestionJob` | `$.dataSourceId` |

### Threat.BEDROCK-AGENT.KnowledgeBase.14

Threat actor, with knowledge of an Amazon Bedrock knowledge base that has been configured to use unverified, caller-asserted user context (`API_INPUT_ONLY`) for ACL-aware retrieval, can take advantage of the weak authentication mechanism to access the knowledge base.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Weak authentication problem](../potential-threats.md#weak-authentication-problem)): By default, your Amazon Bedrock knowledge base trusts the end-user email that a caller asserts in `$.userContext.userId` for ACL-aware retrieval, which only managed knowledge bases support. A threat actor with IAM credentials authorized for retrieval can call `Retrieve`, `AgenticRetrieveStream` or `GetDocumentContent` with another user's email and access the knowledge base as that user.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent-runtime:AgenticRetrieveStream` | `$.userContext.userId` |
| `bedrock-agent-runtime:GetDocumentContent` | `$.userContext.userId` |
| `bedrock-agent-runtime:Retrieve` | `$.userContext.userId` |

### Threat.BEDROCK-AGENT.KnowledgeBase.15

Threat actor, with permissions to configure AWS network-inspection resources that target the network interfaces used by the Amazon Bedrock knowledge base's VPC configuration in a VPC, or to redirect traffic to or from those interfaces through an inspection appliance they control, can capture network traffic at the network interfaces used by the VPC configuration or at the redirected path, and read data in transit that has not been encrypted.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9)

**Frameworks:** MITRE ATT&CK [T1040](https://attack.mitre.org/techniques/T1040/)

**Scoping** (for [Network traffic interception through AWS network-inspection features](../potential-threats.md#network-traffic-interception-through-aws-network-inspection-features)): With your Amazon Bedrock knowledge base's VPC configuration, connector traffic reaches your private resource target only through resource gateway network interfaces in your subnets. Each resource gateway network interface is a customer-visible elastic network interface that can be named as a flow log or route target.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ec2:CreateFlowLogs` | `$.LogDestination`, `$.ResourceId[*]`, `$.ResourceType` |
| `ec2:CreateRoute` | `$.VpcEndpointId`, `$.destinationCidrBlock`, `$.networkInterfaceId`, `$.routeTableId` |
| `ec2:CreateTrafficMirrorSession` | `$.NetworkInterfaceId`, `$.TrafficMirrorFilterId`, `$.TrafficMirrorTargetId` |
| `ec2:CreateTrafficMirrorTarget` | `$.GatewayLoadBalancerEndpointId`, `$.NetworkInterfaceId`, `$.NetworkLoadBalancerArn` |
| `ec2:ModifyTrafficMirrorSession` | `$.TrafficMirrorTargetId` |
| `ec2:ReplaceRoute` | `$.VpcEndpointId`, `$.destinationCidrBlock`, `$.networkInterfaceId`, `$.routeTableId` |
| `network-firewall:StartFlowCapture` | `$.FirewallArn`, `$.FlowFilters[*].DestinationAddress.AddressDefinition` |
| `network-firewall:UpdateLoggingConfiguration` | `$.LoggingConfiguration.LogDestinationConfigs[*].LogDestination{key}`, `$.LoggingConfiguration.LogDestinationConfigs[*].LogType` |

### Threat.BEDROCK-AGENT.KnowledgeBase.16

IAM principal, with IAM permissions to modify an Amazon Bedrock knowledge base's CloudWatch Logs vended log delivery, can disable APPLICATION_LOGS ingestion logging for the knowledge base.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your Amazon Bedrock knowledge base's CloudWatch Logs vended log delivery can call `DeleteDelivery` with the delivery's `$.id` and then `DeleteDeliverySource` with the delivery source's `$.name`. Deleting the delivery stops the opt-in `APPLICATION_LOGS` ingestion records from reaching CloudWatch Logs, Amazon S3 or Amazon Data Firehose while data source syncs continue to add, overwrite or delete documents.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudwatch-logs:DeleteDelivery` | `$.id` |
| `cloudwatch-logs:DeleteDeliverySource` | `$.name` |

### Threat.BEDROCK-AGENT.KnowledgeBase.17

Threat actor, with network adjacency to the connection path between a private resource and an Amazon Bedrock knowledge base's VPC configuration that has not been configured to encrypt data in transit, can capture the VPC configuration network traffic and read data in transit that has not been encrypted.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9)

**Frameworks:** MITRE ATT&CK [T1040](https://attack.mitre.org/techniques/T1040/)

**Protocols:** `HTTP`

**Scoping** (for [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)): When your managed knowledge base's VPC configuration uses HTTP, Amazon Bedrock invokes your private resource in plaintext through an Amazon VPC Lattice resource gateway. A network-adjacent threat actor can capture unencrypted HTTP traffic on that path and read the content being ingested, internal host names and connector credentials.

### Threat.BEDROCK-AGENT.Prompt.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt, can encrypt the prompt's variants and subsequent prompt versions with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your Amazon Bedrock prompt chooses the KMS key that encrypts its variants and subsequent versions by setting `$.customerEncryptionKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that prompt data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreatePrompt` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:UpdatePrompt` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.Prompt.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt, can configure the prompt without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock prompt can omit the required tags, or remove them later through `UntagResource`. A prompt left without those tags still guides model responses and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreatePrompt` | `$.tags{key}` |
| `bedrock-agent:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-AGENT.Prompt.3

IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt, can encrypt the prompt with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Bedrock prompt chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreatePrompt` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:UpdatePrompt` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.Prompt.4

IAM principal, with unintended IAM permissions to read prompt variants and their templates from an Amazon Bedrock prompt that does not use a KMS customer managed key for encryption at rest, can read prompt variants and their templates in the prompt.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your prompt's variants and their templates are encrypted under an AWS owned key whose key policy you cannot change. An IAM principal holding the permission to call `GetPrompt` can read the variants and their templates in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreatePrompt` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:GetPrompt` | `$.includedData`, `$.promptIdentifier`, `$.promptVersion` |
| `bedrock-agent:UpdatePrompt` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.Prompt.5

IAM principal, with unintended IAM permissions to read prompt variants and their templates from an Amazon Bedrock prompt that has been encrypted with an AWS owned KMS key, can read prompt variants and their templates in the prompt.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock prompt's variants and their templates are encrypted at rest with an AWS owned key. That key type gives you no key policy to govern and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve them in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetPrompt` | `$.includedData`, `$.promptIdentifier`, `$.promptVersion` |

### Threat.BEDROCK-AGENT.PromptVersion.1

IAM principal, with IAM permissions to create or modify an Amazon Bedrock prompt version, can configure the prompt version without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock prompt version can omit the required tags, on `CreatePromptVersion` or later through `UntagResource`. A prompt version left without those tags still serves your applications and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreatePromptVersion` | `$.tags{key}` |
| `bedrock-agent:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-AGENT.RetrievalInstruction.1

IAM principal, with IAM permissions to create an Amazon Bedrock retrieval instruction, can encrypt the retrieval guidance, persona, answer format, and answer policy content in the DRAFT and every numbered version of the retrieval instruction with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon Bedrock retrieval instruction chooses the KMS key that encrypts its content in every version by setting `$.customerEncryptionKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that content unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateRetrievalInstruction` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.RetrievalInstruction.2

IAM principal, with IAM permissions to create or modify an Amazon Bedrock retrieval instruction, can configure the retrieval instruction without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Bedrock retrieval instruction can omit the required tags, or remove them through `UntagResource`. A retrieval instruction left without those tags still steers agentic retrieval and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateRetrievalInstruction` | `$.tags{key}` |
| `bedrock-agent:UntagResource` | `$.tagKeys[*]` |

### Threat.BEDROCK-AGENT.RetrievalInstruction.3

IAM principal, with IAM permissions to create an Amazon Bedrock retrieval instruction, can encrypt its content with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Bedrock retrieval instruction chooses whether the AWS owned key protects its content at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateRetrievalInstruction` | `$.customerEncryptionKeyArn` |

### Threat.BEDROCK-AGENT.RetrievalInstruction.4

IAM principal, with unintended IAM permissions to read an Amazon Bedrock retrieval instruction that does not use a KMS customer managed key for encryption at rest, can read the instruction content (retrieval guidance, persona, answer format, and answer policy) in the retrieval instruction.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your retrieval instruction's content, including every version, is encrypted under an AWS owned key you cannot audit or disable. An IAM principal holding the permission to call `GetRetrievalInstruction` can read that content in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateRetrievalInstruction` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:GetRetrievalInstruction` | `$.retrievalInstructionId`, `$.retrievalInstructionVersion` |

### Threat.BEDROCK-AGENT.RetrievalInstruction.5

IAM principal, with unintended IAM permissions to read an Amazon Bedrock retrieval instruction that has been encrypted with an AWS owned KMS key, can read the persona, retrieval guidance, answer format, and answer policy in the retrieval instruction.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your Amazon Bedrock retrieval instruction's persona, retrieval guidance, answer format, and answer policy are encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve them in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetRetrievalInstruction` | `$.retrievalInstructionId`, `$.retrievalInstructionVersion` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.BEDROCK-AGENT.1

Amazon Bedrock service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.BEDROCK-AGENT.2](#threatbedrock-agent2)

**Implemented by:** [Implementation.BEDROCK-AGENT.1](#implementationbedrock-agent1), [Implementation.BEDROCK-AGENT.2](#implementationbedrock-agent2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon Bedrock API calls from your VPCs can target resources such as agents, knowledge bases, and flows in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.BEDROCK-AGENT.2

Amazon Bedrock service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.BEDROCK-AGENT.1](#threatbedrock-agent1)

**Implemented by:** [Implementation.BEDROCK-AGENT.2](#implementationbedrock-agent2), [Implementation.BEDROCK-AGENT.3](#implementationbedrock-agent3)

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

### Mitigation.BEDROCK-AGENT.Agent.1

An Amazon Bedrock agent's service role should be assumed only by Amazon Bedrock acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK-AGENT.Agent.5](#threatbedrock-agentagent5)

**Implemented by:** [Implementation.BEDROCK-AGENT.Agent.1](#implementationbedrock-agentagent1), [Implementation.BEDROCK-AGENT.Agent.2](#implementationbedrock-agentagent2), [Implementation.BEDROCK-AGENT.Agent.3](#implementationbedrock-agentagent3), [Implementation.BEDROCK-AGENT.Agent.4](#implementationbedrock-agentagent4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You set your agent's service role in the `$.agentResourceRoleArn` request parameter on `CreateAgent` and `UpdateAgent`, and the role's trust policy specifies which principals can assume it. Allowing only Amazon Bedrock, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgent` | `$.agentResourceRoleArn` |
| `bedrock-agent:UpdateAgent` | `$.agentResourceRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetAgent` | `$.agentId` |
| `bedrock-agent:GetAgentVersion` | `$.agentId`, `$.agentVersion` |

### Mitigation.BEDROCK-AGENT.Agent.2

An Amazon Bedrock agent should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-AGENT.Agent.1](#threatbedrock-agentagent1), [Threat.BEDROCK-AGENT.Agent.3](#threatbedrock-agentagent3), [Threat.BEDROCK-AGENT.Agent.4](#threatbedrock-agentagent4), [Threat.BEDROCK-AGENT.Agent.6](#threatbedrock-agentagent6)

**Implemented by:** [Implementation.BEDROCK-AGENT.Agent.5](#implementationbedrock-agentagent5), [Implementation.BEDROCK-AGENT.Agent.6](#implementationbedrock-agentagent6), [Implementation.BEDROCK-AGENT.Agent.7](#implementationbedrock-agentagent7)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): You can encrypt your Amazon Bedrock agent with a symmetric customer managed key instead of the default AWS owned key. For an agent created after January 22, 2025, the key encrypts its memory and fields such as its instruction, prompt templates and action group schemas. Using a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgent` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:UpdateAgent` | `$.customerEncryptionKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetAgent` | `$.agentId` |
| `bedrock-agent:GetAgentVersion` | `$.agentId`, `$.agentVersion` |

### Mitigation.BEDROCK-AGENT.Agent.3

An Amazon Bedrock agent should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-AGENT.Agent.2](#threatbedrock-agentagent2)

**Implemented by:** [Implementation.BEDROCK-AGENT.Agent.8](#implementationbedrock-agentagent8), [Implementation.BEDROCK-AGENT.Agent.9](#implementationbedrock-agentagent9), [Implementation.BEDROCK-AGENT.Agent.10](#implementationbedrock-agentagent10)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Bedrock agent through `$.tags{key}`, the tag keys of a key-to-value map, when you call `CreateAgent` or later call `TagResource`. Owner and purpose tags help track ownership and the business function each agent supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgent` | `$.tags{key}` |
| `bedrock-agent:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:ListTagsForResource` | `$.resourceArn` |

### Mitigation.BEDROCK-AGENT.AgentAlias.1

An Amazon Bedrock agent alias should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-AGENT.AgentAlias.1](#threatbedrock-agentagentalias1)

**Implemented by:** [Implementation.BEDROCK-AGENT.AgentAlias.1](#implementationbedrock-agentagentalias1), [Implementation.BEDROCK-AGENT.AgentAlias.2](#implementationbedrock-agentagentalias2), [Implementation.BEDROCK-AGENT.AgentAlias.3](#implementationbedrock-agentagentalias3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an agent alias through `$.tags{key}`, the tag keys of a key-to-value map, on `CreateAgentAlias` or later through `TagResource`, separately from its agent. Owner and purpose tags help track ownership and the business function each agent alias supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateAgentAlias` | `$.tags{key}` |
| `bedrock-agent:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:ListTagsForResource` | `$.resourceArn` |

### Mitigation.BEDROCK-AGENT.AgentAlias.2

An Amazon Bedrock agent alias should be configured to send application and event logs to CloudWatch Logs using vended logs delivery

**Goal:** [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2)

**Addresses:** [Threat.BEDROCK-AGENT.AgentAlias.2](#threatbedrock-agentagentalias2), [Threat.BEDROCK-AGENT.AgentAlias.3](#threatbedrock-agentagentalias3)

**Implemented by:** [Implementation.BEDROCK-AGENT.AgentAlias.4](#implementationbedrock-agentagentalias4), [Implementation.BEDROCK-AGENT.AgentAlias.5](#implementationbedrock-agentagentalias5)

**Scoping** (for [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2)): For your agent alias, Amazon Bedrock produces event logs, whose records have session ID and request ID fields, and application logs for memory summarization failures. Sending those logs to CloudWatch Logs using vended logs delivery provides security-relevant visibility.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudwatch-logs:CreateDelivery` | `$.deliveryDestinationArn`, `$.deliverySourceName` |
| `cloudwatch-logs:PutDeliveryDestination` | `$.deliveryDestinationConfiguration.destinationResourceArn`, `$.deliveryDestinationType` |
| `cloudwatch-logs:PutDeliverySource` | `$.logType` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudwatch-logs:GetDelivery` | `$.id` |
| `cloudwatch-logs:GetDeliveryDestination` | `$.name` |
| `cloudwatch-logs:GetDeliverySource` | `$.name` |

### Mitigation.BEDROCK-AGENT.DataSource.1

An Amazon Bedrock knowledge base's data source's transient data storage should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-AGENT.DataSource.2](#threatbedrock-agentdatasource2), [Threat.BEDROCK-AGENT.DataSource.3](#threatbedrock-agentdatasource3)

**Implemented by:** [Implementation.BEDROCK-AGENT.DataSource.1](#implementationbedrock-agentdatasource1), [Implementation.BEDROCK-AGENT.DataSource.2](#implementationbedrock-agentdatasource2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.serverSideEncryptionConfiguration.kmsKeyArn` request parameter sets the AWS KMS key that encrypts transient data storage during data ingestion for a data source of a custom knowledge base with a vector store. Using a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateDataSource` | `$.serverSideEncryptionConfiguration.kmsKeyArn` |
| `bedrock-agent:UpdateDataSource` | `$.serverSideEncryptionConfiguration.kmsKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetDataSource` | `$.dataSourceId`, `$.knowledgeBaseId` |

### Mitigation.BEDROCK-AGENT.DataSource.2

An Amazon Bedrock knowledge base's data source should only be configured with a trusted Confluence, Microsoft SharePoint, Salesforce, or other third-party instance endpoint or website

**Goal:** [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)

**Addresses:** [Threat.BEDROCK-AGENT.DataSource.1](#threatbedrock-agentdatasource1)

**Implemented by:** [Implementation.BEDROCK-AGENT.DataSource.3](#implementationbedrock-agentdatasource3), [Implementation.BEDROCK-AGENT.DataSource.4](#implementationbedrock-agentdatasource4), [Implementation.BEDROCK-AGENT.DataSource.5](#implementationbedrock-agentdatasource5), [Implementation.BEDROCK-AGENT.DataSource.6](#implementationbedrock-agentdatasource6)

**Scoping** (for [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)): An Amazon Bedrock knowledge base's data source sets its source endpoints through `$.dataSourceConfiguration.confluenceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.domain`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.siteUrls[*]`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.tenantId`, `$.dataSourceConfiguration.salesforceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.managedKnowledgeBaseConnectorConfiguration.connectorParameters`, and `$.dataSourceConfiguration.webConfiguration.sourceConfiguration.urlConfiguration.seedUrls[*].url`, which can name Confluence, Microsoft SharePoint, Salesforce, or other third-party instance endpoints or websites outside AWS. Restricting the source endpoints helps keep the content synced into your knowledge base flowing only from trusted targets.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateDataSource` | `$.dataSourceConfiguration.confluenceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.managedKnowledgeBaseConnectorConfiguration.connectorParameters`, `$.dataSourceConfiguration.salesforceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.domain`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.siteUrls[*]`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.tenantId`, `$.dataSourceConfiguration.webConfiguration.sourceConfiguration.urlConfiguration.seedUrls[*].url` |
| `bedrock-agent:UpdateDataSource` | `$.dataSourceConfiguration.confluenceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.managedKnowledgeBaseConnectorConfiguration.connectorParameters`, `$.dataSourceConfiguration.salesforceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.domain`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.siteUrls[*]`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.tenantId`, `$.dataSourceConfiguration.webConfiguration.sourceConfiguration.urlConfiguration.seedUrls[*].url` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetDataSource` | `$.dataSourceId`, `$.knowledgeBaseId` |

### Mitigation.BEDROCK-AGENT.Flow.1

An Amazon Bedrock flow's execution role should be assumed only by Amazon Bedrock acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK-AGENT.Flow.5](#threatbedrock-agentflow5)

**Implemented by:** [Implementation.BEDROCK-AGENT.Flow.1](#implementationbedrock-agentflow1), [Implementation.BEDROCK-AGENT.Flow.2](#implementationbedrock-agentflow2), [Implementation.BEDROCK-AGENT.Flow.3](#implementationbedrock-agentflow3), [Implementation.BEDROCK-AGENT.Flow.4](#implementationbedrock-agentflow4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): The `$.executionRoleArn` request parameter on `CreateFlow` and `UpdateFlow` sets your flow's IAM execution role, whose trust policy specifies which principals can assume it. Allowing only Amazon Bedrock, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlow` | `$.executionRoleArn` |
| `bedrock-agent:UpdateFlow` | `$.executionRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetFlow` | `$.flowIdentifier` |
| `bedrock-agent:GetFlowVersion` | `$.flowIdentifier`, `$.flowVersion` |

### Mitigation.BEDROCK-AGENT.Flow.2

An Amazon Bedrock flow should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-AGENT.Flow.1](#threatbedrock-agentflow1), [Threat.BEDROCK-AGENT.Flow.3](#threatbedrock-agentflow3), [Threat.BEDROCK-AGENT.Flow.4](#threatbedrock-agentflow4), [Threat.BEDROCK-AGENT.Flow.6](#threatbedrock-agentflow6)

**Implemented by:** [Implementation.BEDROCK-AGENT.Flow.5](#implementationbedrock-agentflow5), [Implementation.BEDROCK-AGENT.Flow.6](#implementationbedrock-agentflow6), [Implementation.BEDROCK-AGENT.Flow.7](#implementationbedrock-agentflow7)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The `$.customerEncryptionKeyArn` request parameter on `CreateFlow` and `UpdateFlow` specifies the AWS KMS key that encrypts your Amazon Bedrock flow at rest. Using a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlow` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:UpdateFlow` | `$.customerEncryptionKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetFlow` | `$.flowIdentifier` |
| `bedrock-agent:GetFlowVersion` | `$.flowIdentifier`, `$.flowVersion` |

### Mitigation.BEDROCK-AGENT.Flow.3

An Amazon Bedrock flow should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-AGENT.Flow.2](#threatbedrock-agentflow2)

**Implemented by:** [Implementation.BEDROCK-AGENT.Flow.8](#implementationbedrock-agentflow8), [Implementation.BEDROCK-AGENT.Flow.9](#implementationbedrock-agentflow9), [Implementation.BEDROCK-AGENT.Flow.10](#implementationbedrock-agentflow10)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag a flow through the `$.tags{key}` key-to-value map in your `CreateFlow` request, or later by calling `TagResource` with the flow's ARN. Owner and purpose tags help track ownership and the business function each flow supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlow` | `$.tags{key}` |
| `bedrock-agent:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:ListTagsForResource` | `$.resourceArn` |

### Mitigation.BEDROCK-AGENT.FlowAlias.1

An Amazon Bedrock flow alias should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-AGENT.FlowAlias.1](#threatbedrock-agentflowalias1)

**Implemented by:** [Implementation.BEDROCK-AGENT.FlowAlias.1](#implementationbedrock-agentflowalias1), [Implementation.BEDROCK-AGENT.FlowAlias.2](#implementationbedrock-agentflowalias2), [Implementation.BEDROCK-AGENT.FlowAlias.3](#implementationbedrock-agentflowalias3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a flow alias through `$.tags{key}`, the tag keys of a key-to-value map, on `CreateFlowAlias` or later through `TagResource`, separately from its parent flow's tags. Owner and purpose tags help track ownership and the business function each flow alias supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateFlowAlias` | `$.tags{key}` |
| `bedrock-agent:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:ListTagsForResource` | `$.resourceArn` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.1

An Amazon Bedrock knowledge base's service role should be assumed only by Amazon Bedrock acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.12](#threatbedrock-agentknowledgebase12)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.1](#implementationbedrock-agentknowledgebase1), [Implementation.BEDROCK-AGENT.KnowledgeBase.2](#implementationbedrock-agentknowledgebase2), [Implementation.BEDROCK-AGENT.KnowledgeBase.3](#implementationbedrock-agentknowledgebase3), [Implementation.BEDROCK-AGENT.KnowledgeBase.4](#implementationbedrock-agentknowledgebase4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): The `$.roleArn` request parameter on `CreateKnowledgeBase` and `UpdateKnowledgeBase` binds your knowledge base's service role, whose trust policy specifies which principals can assume it. Allowing only Amazon Bedrock, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.roleArn` |
| `bedrock-agent:UpdateKnowledgeBase` | `$.roleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetKnowledgeBase` | `$.knowledgeBaseId` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.2

An Amazon Bedrock knowledge base should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.6](#threatbedrock-agentknowledgebase6), [Threat.BEDROCK-AGENT.KnowledgeBase.9](#threatbedrock-agentknowledgebase9)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.5](#implementationbedrock-agentknowledgebase5), [Implementation.BEDROCK-AGENT.KnowledgeBase.6](#implementationbedrock-agentknowledgebase6)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Amazon Bedrock API calls to your knowledge base can originate from any network, including unexpected networks, and only a managed knowledge base can carry a resource-based policy that governs actions such as `bedrock:Retrieve`, `bedrock:GetDocumentContent` and `bedrock:CheckIngestedDocumentAcl`. A network perimeter helps you confirm that your knowledge base can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:PutResourcePolicy` | `$.policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetResourcePolicy` | `$.resourceArn` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.3

IAM principals should be restricted to accessing only trusted Amazon Bedrock knowledge base resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.7](#threatbedrock-agentknowledgebase7)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.7](#implementationbedrock-agentknowledgebase7)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on a managed knowledge base in another account can grant your principals actions such as `bedrock:Retrieve`, `bedrock:GetDocumentContent` and `bedrock:CheckIngestedDocumentAcl`. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.BEDROCK-AGENT.KnowledgeBase.4

An Amazon Bedrock knowledge base should be in an Amazon VPC

**Goal:** [VPC Deployment](../mitigation-goals.md#vpc-deployment)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.1](#threatbedrock-agentknowledgebase1)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.8](#implementationbedrock-agentknowledgebase8)

**Scoping** (for [VPC Deployment](../mitigation-goals.md#vpc-deployment)): A VPC configuration places the network interfaces of a managed knowledge base's private gateway in `$.subnetIds[*]`, the subnets you choose in your VPC. Placing a knowledge base in a VPC is optional and enables network-level isolation and access controls.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateVpcConfiguration` | `$.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetVpcConfiguration` | `$.knowledgeBaseId`, `$.vpcConfigurationId` |
| `bedrock-agent:ListVpcConfigurations` | `$.knowledgeBaseId` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.5

An Amazon Bedrock knowledge base should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.2](#threatbedrock-agentknowledgebase2), [Threat.BEDROCK-AGENT.KnowledgeBase.5](#threatbedrock-agentknowledgebase5)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.9](#implementationbedrock-agentknowledgebase9), [Implementation.BEDROCK-AGENT.KnowledgeBase.10](#implementationbedrock-agentknowledgebase10)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Server-side encryption on an Amazon Bedrock knowledge base of type `MANAGED` uses one KMS key for its transient ingestion data and its stored data. You can specify that key only at creation, through the `$.knowledgeBaseConfiguration.managedKnowledgeBaseConfiguration.serverSideEncryptionConfiguration.kmsKeyArn` request parameter of `CreateKnowledgeBase`. A customer managed key lets you control its lifecycle, audit its use, and make the stored data unavailable by revoking Amazon Bedrock's access.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.knowledgeBaseConfiguration.managedKnowledgeBaseConfiguration.serverSideEncryptionConfiguration.kmsKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetKnowledgeBase` | `$.knowledgeBaseId` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.6

An Amazon Bedrock knowledge base should use identity-enhanced sessions integrated with AWS IAM

**Goal:** [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.4](#threatbedrock-agentknowledgebase4), [Threat.BEDROCK-AGENT.KnowledgeBase.14](#threatbedrock-agentknowledgebase14)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.11](#implementationbedrock-agentknowledgebase11)

**Scoping** (for [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)): By default, a managed knowledge base takes each end user's identity for ACL-aware retrieval from the email address that your application asserts. Amazon Bedrock also supports identity-enhanced sessions integrated with AWS IAM for end users.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.trustedIdentitySources[*].identityProviderArn`, `$.trustedIdentitySources[*].identityStoreArn`, `$.userContextModeForRetrieval` |
| `bedrock-agent:UpdateKnowledgeBase` | `$.trustedIdentitySources[*].identityProviderArn`, `$.trustedIdentitySources[*].identityStoreArn`, `$.userContextModeForRetrieval` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetKnowledgeBase` | `$.knowledgeBaseId` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.7

An Amazon Bedrock knowledge base's VPC configuration should have elastic network interfaces (ENIs) in more than one Availability Zone (AZ)

**Goal:** [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.8](#threatbedrock-agentknowledgebase8)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.12](#implementationbedrock-agentknowledgebase12), [Implementation.BEDROCK-AGENT.KnowledgeBase.13](#implementationbedrock-agentknowledgebase13)

**Scoping** (for [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)): Amazon Bedrock creates a private gateway for your managed knowledge base's VPC configuration, with network interfaces in the subnets listed in `$.subnetIds[*]`, the configuration's subnet IDs. Placing those network interfaces in more than one Availability Zone provides network-level redundancy and helps keep connectivity available when one zone is disrupted.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateVpcConfiguration` | `$.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetVpcConfiguration` | `$.knowledgeBaseId`, `$.vpcConfigurationId` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.8

An Amazon Bedrock knowledge base should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.6](#threatbedrock-agentknowledgebase6), [Threat.BEDROCK-AGENT.KnowledgeBase.10](#threatbedrock-agentknowledgebase10)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.14](#implementationbedrock-agentknowledgebase14), [Implementation.BEDROCK-AGENT.KnowledgeBase.15](#implementationbedrock-agentknowledgebase15), [Implementation.BEDROCK-AGENT.KnowledgeBase.16](#implementationbedrock-agentknowledgebase16)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An Amazon Bedrock knowledge base of type `MANAGED` supports a resource-based policy that specifies who can access it and what actions they can perform. This policy, set through the `$.policy` request parameter of `PutResourcePolicy`, can grant principals in other AWS accounts access to the knowledge base. Restricting that access to principals in your organization and AWS services acting on your behalf helps establish an identity perimeter on your knowledge base.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:DeleteResourcePolicy` | `$.resourceArn` |
| `bedrock-agent:PutResourcePolicy` | `$.policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetResourcePolicy` | `$.resourceArn` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.9

An Amazon Bedrock knowledge base's VPC configuration should use the HTTPS protocol to require encryption of data in transit

**Goal:** [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.15](#threatbedrock-agentknowledgebase15), [Threat.BEDROCK-AGENT.KnowledgeBase.17](#threatbedrock-agentknowledgebase17)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.17](#implementationbedrock-agentknowledgebase17)

**Scoping** (for [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature)): The `$.protocol` request parameter of an Amazon Bedrock knowledge base's VPC configuration sets whether managed knowledge base connectors reach a private resource in your VPC over plaintext HTTP or over HTTPS with TLS. Choosing the HTTPS protocol helps protect connector traffic in transit.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateVpcConfiguration` | `$.protocol`, `$.tlsServerName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetVpcConfiguration` | `$.knowledgeBaseId`, `$.vpcConfigurationId` |
| `bedrock-agent:ListVpcConfigurations` | `$.knowledgeBaseId` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.10

An Amazon Bedrock knowledge base that uses identity-enhanced sessions to authenticate principals should be configured only with trusted identity sources

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.4](#threatbedrock-agentknowledgebase4), [Threat.BEDROCK-AGENT.KnowledgeBase.11](#threatbedrock-agentknowledgebase11)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.18](#implementationbedrock-agentknowledgebase18)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An Amazon Bedrock knowledge base of the managed type can read each end user's identity for ACL-aware retrieval from identity-enhanced sessions, trusting the identity sources set in the `$.trustedIdentitySources[*].identityProviderArn` request parameter (IAM SAML or OIDC identity providers) and the `$.trustedIdentitySources[*].identityStoreArn` request parameter (IAM Identity Center identity stores). Configuring only trusted identity sources helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.trustedIdentitySources[*].identityProviderArn`, `$.trustedIdentitySources[*].identityStoreArn` |
| `bedrock-agent:UpdateKnowledgeBase` | `$.trustedIdentitySources[*].identityProviderArn`, `$.trustedIdentitySources[*].identityStoreArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetKnowledgeBase` | `$.knowledgeBaseId` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.11

An Amazon Bedrock knowledge base should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.3](#threatbedrock-agentknowledgebase3)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.19](#implementationbedrock-agentknowledgebase19), [Implementation.BEDROCK-AGENT.KnowledgeBase.20](#implementationbedrock-agentknowledgebase20), [Implementation.BEDROCK-AGENT.KnowledgeBase.21](#implementationbedrock-agentknowledgebase21)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Bedrock knowledge base through `$.tags{key}`, the keys of the key-to-value tag map on `CreateKnowledgeBase`, or later by calling `TagResource`. Owner and purpose tags help track ownership and the business function each knowledge base supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateKnowledgeBase` | `$.tags{key}` |
| `bedrock-agent:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:ListTagsForResource` | `$.resourceArn` |

### Mitigation.BEDROCK-AGENT.KnowledgeBase.12

An Amazon Bedrock knowledge base should be configured to send APPLICATION_LOGS logs to CloudWatch Logs using vended logs delivery

**Goal:** [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2)

**Addresses:** [Threat.BEDROCK-AGENT.KnowledgeBase.13](#threatbedrock-agentknowledgebase13), [Threat.BEDROCK-AGENT.KnowledgeBase.16](#threatbedrock-agentknowledgebase16)

**Implemented by:** [Implementation.BEDROCK-AGENT.KnowledgeBase.22](#implementationbedrock-agentknowledgebase22), [Implementation.BEDROCK-AGENT.KnowledgeBase.23](#implementationbedrock-agentknowledgebase23)

**Scoping** (for [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2)): Amazon Bedrock produces `APPLICATION_LOGS` during your knowledge base's ingestion jobs, recording each document's source location, indexing or deletion outcome, and any failure reasons. Sending those logs to CloudWatch Logs using vended logs delivery provides security-relevant visibility.

**Configure via**

| Operation | Parameters |
|---|---|
| `cloudwatch-logs:CreateDelivery` | `$.deliveryDestinationArn`, `$.deliverySourceName` |
| `cloudwatch-logs:PutDeliveryDestination` | `$.deliveryDestinationConfiguration.destinationResourceArn`, `$.deliveryDestinationType` |
| `cloudwatch-logs:PutDeliverySource` | `$.logType` |

**Verify via**

| Operation | Parameters |
|---|---|
| `cloudwatch-logs:GetDelivery` | `$.id` |
| `cloudwatch-logs:GetDeliveryDestination` | `$.name` |
| `cloudwatch-logs:GetDeliverySource` | `$.name` |

### Mitigation.BEDROCK-AGENT.Prompt.1

An Amazon Bedrock prompt should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-AGENT.Prompt.1](#threatbedrock-agentprompt1), [Threat.BEDROCK-AGENT.Prompt.3](#threatbedrock-agentprompt3), [Threat.BEDROCK-AGENT.Prompt.4](#threatbedrock-agentprompt4), [Threat.BEDROCK-AGENT.Prompt.5](#threatbedrock-agentprompt5)

**Implemented by:** [Implementation.BEDROCK-AGENT.Prompt.1](#implementationbedrock-agentprompt1), [Implementation.BEDROCK-AGENT.Prompt.2](#implementationbedrock-agentprompt2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The AWS KMS customer managed key that you set through the `$.customerEncryptionKeyArn` request parameter on `CreatePrompt` or `UpdatePrompt` encrypts your prompt at rest. Unlike the default AWS owned key, a customer managed key gives you control over its lifecycle and permissions. You can audit use of the key and disable it to make your stored prompt unavailable.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreatePrompt` | `$.customerEncryptionKeyArn` |
| `bedrock-agent:UpdatePrompt` | `$.customerEncryptionKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetPrompt` | `$.promptIdentifier`, `$.promptVersion` |

### Mitigation.BEDROCK-AGENT.Prompt.2

An Amazon Bedrock prompt should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-AGENT.Prompt.2](#threatbedrock-agentprompt2)

**Implemented by:** [Implementation.BEDROCK-AGENT.Prompt.3](#implementationbedrock-agentprompt3), [Implementation.BEDROCK-AGENT.Prompt.4](#implementationbedrock-agentprompt4), [Implementation.BEDROCK-AGENT.Prompt.5](#implementationbedrock-agentprompt5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your Amazon Bedrock prompt by setting the `$.tags{key}` tag keys of a key-to-value map on `CreatePrompt`, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each prompt supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreatePrompt` | `$.tags{key}` |
| `bedrock-agent:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:ListTagsForResource` | `$.resourceArn` |

### Mitigation.BEDROCK-AGENT.PromptVersion.1

An Amazon Bedrock prompt version should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-AGENT.PromptVersion.1](#threatbedrock-agentpromptversion1)

**Implemented by:** [Implementation.BEDROCK-AGENT.PromptVersion.1](#implementationbedrock-agentpromptversion1), [Implementation.BEDROCK-AGENT.PromptVersion.2](#implementationbedrock-agentpromptversion2), [Implementation.BEDROCK-AGENT.PromptVersion.3](#implementationbedrock-agentpromptversion3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a prompt version through `$.tags{key}`, the tag keys of a key-to-value map, on `CreatePromptVersion` or by calling `TagResource`, independently of its parent prompt. Owner and purpose tags help track ownership and the business function each prompt version supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreatePromptVersion` | `$.tags{key}` |
| `bedrock-agent:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:ListTagsForResource` | `$.resourceArn` |

### Mitigation.BEDROCK-AGENT.RetrievalInstruction.1

An Amazon Bedrock retrieval instruction should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.BEDROCK-AGENT.RetrievalInstruction.1](#threatbedrock-agentretrievalinstruction1), [Threat.BEDROCK-AGENT.RetrievalInstruction.3](#threatbedrock-agentretrievalinstruction3), [Threat.BEDROCK-AGENT.RetrievalInstruction.4](#threatbedrock-agentretrievalinstruction4), [Threat.BEDROCK-AGENT.RetrievalInstruction.5](#threatbedrock-agentretrievalinstruction5)

**Implemented by:** [Implementation.BEDROCK-AGENT.RetrievalInstruction.1](#implementationbedrock-agentretrievalinstruction1), [Implementation.BEDROCK-AGENT.RetrievalInstruction.2](#implementationbedrock-agentretrievalinstruction2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Your Amazon Bedrock retrieval instruction's content is encrypted at rest with an AWS owned key unless you specify a customer managed key at creation. Using an AWS KMS customer managed key gives you control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateRetrievalInstruction` | `$.customerEncryptionKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:GetRetrievalInstruction` | `$.retrievalInstructionId` |

### Mitigation.BEDROCK-AGENT.RetrievalInstruction.2

An Amazon Bedrock retrieval instruction should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.BEDROCK-AGENT.RetrievalInstruction.2](#threatbedrock-agentretrievalinstruction2)

**Implemented by:** [Implementation.BEDROCK-AGENT.RetrievalInstruction.3](#implementationbedrock-agentretrievalinstruction3), [Implementation.BEDROCK-AGENT.RetrievalInstruction.4](#implementationbedrock-agentretrievalinstruction4), [Implementation.BEDROCK-AGENT.RetrievalInstruction.5](#implementationbedrock-agentretrievalinstruction5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Bedrock retrieval instruction at creation through the `$.tags{key}` key-to-value map on `CreateRetrievalInstruction`, or afterward through `TagResource`. Owner and purpose tags help track ownership and the business function each retrieval instruction supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:CreateRetrievalInstruction` | `$.tags{key}` |
| `bedrock-agent:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `bedrock-agent:ListTagsForResource` | `$.resourceArn` |

---

## Implementations

### Implementation.BEDROCK-AGENT.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT.1](#mitigationbedrock-agent1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.1](#mitigationbedrock-agent1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Bedrock API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon Bedrock resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-AGENT.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-agent:GetPrompt`
- `bedrock-agent:IngestKnowledgeBaseDocuments`

**Implements:** [Mitigation.BEDROCK-AGENT.1](#mitigationbedrock-agent1), [Mitigation.BEDROCK-AGENT.2](#mitigationbedrock-agent2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.1](#mitigationbedrock-agent1)): This implementation guidance recommends recording Agents for Amazon Bedrock API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

**Scoping** (for [Mitigation.BEDROCK-AGENT.2](#mitigationbedrock-agent2)): This implementation guidance recommends recording Amazon Bedrock API calls made through your VPC endpoints, which are logged with an `eventSource` of `bedrock.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.BEDROCK-AGENT.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT.2](#mitigationbedrock-agent2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.2](#mitigationbedrock-agent2)): This implementation guidance recommends governing Amazon Bedrock API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Bedrock API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: Amazon Bedrock data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/bedrock_endpoint_policy.json)

### Implementation.BEDROCK-AGENT.Agent.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Agent`: `$.AgentResourceRoleArn`

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1)): This implementation guidance recommends validating the trust policy of `$.AgentResourceRoleArn`, your agent's service role, including source conditions on service principals, before provisioning. This helps prevent the agent from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK-AGENT.Agent.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListAgents`; check `$.agentSummaries[*].agentId`
2. Call `bedrock-agent:GetAgent` with `$.agentId`; check `$.agent.agentResourceRoleArn`
3. Call `bedrock-agent:ListAgentVersions` with `$.agentId`; check `$.agentVersionSummaries[*].agentVersion`
4. Call `bedrock-agent:GetAgentVersion` with `$.agentId`, `$.agentVersion`; check `$.agentVersion.agentResourceRoleArn`
5. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
6. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
7. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
8. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1)): This implementation guidance recommends reading `$.agent.agentResourceRoleArn` and `$.agentVersion.agentResourceRoleArn`, your agent's service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK-AGENT.Agent.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `bedrock.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Bedrock agent's service role, `$.agentResourceRoleArn`, to the `bedrock.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Bedrock from assuming the role on behalf of agents outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK-AGENT.Agent.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Bedrock agent's service role, `$.agentResourceRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK-AGENT.Agent.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Agent`: `$.CustomerEncryptionKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)): This implementation guidance recommends validating `$.CustomerEncryptionKeyArn`, the AWS KMS key that encrypts your agent, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon Bedrock agent from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-AGENT.Agent.6

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-agent-runtime:GetAgentMemory` — `$.agentId`

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)): This implementation guidance recommends recording `GetAgentMemory` calls against your Amazon Bedrock agent, along with the identity that made each call. Recording those calls helps you detect and investigate authorized-but-unexpected access to the data protected by your customer managed key.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record the calls it names. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.BEDROCK-AGENT.Agent.7

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListAgents`; check `$.agentSummaries[*].agentId`
2. Call `bedrock-agent:GetAgent` with `$.agentId`; check `$.agent.customerEncryptionKeyArn`
3. Call `bedrock-agent:ListAgentVersions` with `$.agentId`; check `$.agentVersionSummaries[*].agentVersion`
4. Call `bedrock-agent:GetAgentVersion` with `$.agentId`, `$.agentVersion`; check `$.agentVersion.customerEncryptionKeyArn`
5. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2)): This implementation guidance recommends reading `$.agent.customerEncryptionKeyArn` and `$.agentVersion.customerEncryptionKeyArn`, the KMS key that encrypts your agent's working draft and each numbered version, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for each key. Flagging agents whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-AGENT.Agent.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Agent`: `$.Tags`

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3)): This implementation guidance recommends validating, before provisioning, that `$.Tags` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock agent that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-AGENT.Agent.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListAgents`; check `$.agentSummaries[*].agentId`
2. Call `bedrock-agent:GetAgent` with `$.agentId`; check `$.agent.agentArn`
3. Call `bedrock-agent:ListTagsForResource` with `$.resourceArn`; check `$.tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3)): This implementation guidance recommends reading `$.tags{key}` on each Amazon Bedrock agent listed through `$.agentSummaries[*].agentId` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock agent to an accountable owner and the business function it supports.

### Implementation.BEDROCK-AGENT.Agent.10

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateAgent` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:agent/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:agent/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3)): This implementation guidance recommends restricting `bedrock:CreateAgent` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock agent without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-AGENT.AgentAlias.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::AgentAlias`: `$.Tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock agent alias that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-AGENT.AgentAlias.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListAgents`; check `$.agentSummaries[*].agentId`
2. Call `bedrock-agent:ListAgentAliases` with `$.agentId`; check `$.agentAliasSummaries[*].agentAliasId`
3. Call `bedrock-agent:GetAgentAlias` with `$.agentId`, `$.agentAliasId`; check `$.agentAlias.agentAliasArn`
4. Call `bedrock-agent:ListTagsForResource` with `$.resourceArn`; check `$.tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1)): This implementation guidance recommends reading `$.tags{key}` on each agent alias listed through `$.agentAliasSummaries[*].agentAliasId` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each agent alias to an accountable owner and the business function it supports.

### Implementation.BEDROCK-AGENT.AgentAlias.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateAgentAlias` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:agent-alias/*/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:agent-alias/*/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1)): This implementation guidance recommends restricting `bedrock:CreateAgentAlias` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock agent alias without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-AGENT.AgentAlias.4

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudwatch-logs:DeleteDelivery` — `$.id`
- `cloudwatch-logs:DeleteDeliveryDestination` — `$.name`
- `cloudwatch-logs:DeleteDeliverySource` — `$.name`
- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteResourcePolicy` — `$.policyName`, `$.resourceArn`
- `cloudwatch-logs:PutDeliveryDestination` — `$.deliveryDestinationConfiguration.destinationResourceArn`
- `cloudwatch-logs:PutDeliverySource` — `$.logType`, `$.resourceArn`
- `cloudwatch-logs:PutResourcePolicy` — `$.policyDocument`, `$.resourceArn`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`
- `cloudwatch-logs:UpdateDeliveryConfiguration` — `$.id`, `$.recordFields[*]`

**Implements:** [Mitigation.BEDROCK-AGENT.AgentAlias.2](#mitigationbedrock-agentagentalias2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.AgentAlias.2](#mitigationbedrock-agentagentalias2)): This implementation guidance recommends recording the CloudWatch Logs operations that can disable or weaken the vended logs delivery for your Amazon Bedrock agent alias. Recording calls such as `DeleteDelivery`, `DeleteDeliverySource`, and `PutRetentionPolicy`, together with the calling identity, helps you detect and attribute those changes.

### Implementation.BEDROCK-AGENT.AgentAlias.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListAgents`; check `$.agentSummaries[*].agentId`
2. Call `bedrock-agent:ListAgentAliases` with `$.agentId`; check `$.agentAliasSummaries[*].agentAliasId`
3. Call `bedrock-agent:GetAgentAlias` with `$.agentId`, `$.agentAliasId`; check `$.agentAlias.agentAliasArn`
4. Call `cloudwatch-logs:DescribeDeliverySources` with `$.resourceArns[*]`; check `$.deliverySources[*].resourceArns[*]`, `$.deliverySources[*].logType`, `$.deliverySources[*].name`
5. Call `cloudwatch-logs:DescribeDeliveries` with `$.deliverySourceNames[*]`; check `$.deliveries[*].deliverySourceName`, `$.deliveries[*].deliveryDestinationType` = `CWL`

**Implements:** [Mitigation.BEDROCK-AGENT.AgentAlias.2](#mitigationbedrock-agentagentalias2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.AgentAlias.2](#mitigationbedrock-agentagentalias2)): This implementation guidance recommends flagging an agent alias with no vended logs delivery to CloudWatch Logs, read from `$.deliveries[*].deliveryDestinationType`, the delivery's destination type. Surfacing that gap helps you detect agent alias application and event activity that is not being recorded for review.

### Implementation.BEDROCK-AGENT.DataSource.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::DataSource`: `$.ServerSideEncryptionConfiguration.KmsKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1)): This implementation guidance recommends validating `$.ServerSideEncryptionConfiguration.KmsKeyArn`, the key that encrypts transient data storage during ingestion for a data source of a custom knowledge base with a vector store, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a data source from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-AGENT.DataSource.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::DataSource`: `$.configuration.ServerSideEncryptionConfiguration.KmsKeyArn`, `$.configuration.DataSourceConfiguration.Type`

**Implements:** [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1)): This implementation guidance recommends reading `$.configuration.ServerSideEncryptionConfiguration.KmsKeyArn`, the key that encrypts transient data during ingestion for a data source of a custom knowledge base with a vector store, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging data sources whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-AGENT.DataSource.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::DataSource`: `$.DataSourceConfiguration.ConfluenceConfiguration.SourceConfiguration.HostUrl`, `$.DataSourceConfiguration.SalesforceConfiguration.SourceConfiguration.HostUrl`, `$.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.Domain`, `$.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.SiteUrls[*]`, `$.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.TenantId`, `$.DataSourceConfiguration.WebConfiguration.SourceConfiguration.UrlConfiguration.SeedUrls[*].Url`, `$.DataSourceConfiguration.ManagedKnowledgeBaseConnectorConfiguration.ConnectorParameters`

**Implements:** [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)): This implementation guidance recommends validating `$.DataSourceConfiguration.ConfluenceConfiguration.SourceConfiguration.HostUrl` (the Confluence instance URL), `$.DataSourceConfiguration.SalesforceConfiguration.SourceConfiguration.HostUrl` (the Salesforce instance URL), `$.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.Domain` (the SharePoint domain), `$.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.SiteUrls[*]` (the SharePoint site URLs), `$.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.TenantId` (the Microsoft 365 tenant ID), `$.DataSourceConfiguration.WebConfiguration.SourceConfiguration.UrlConfiguration.SeedUrls[*].Url` (the Web Crawler seed URLs), and `$.DataSourceConfiguration.ManagedKnowledgeBaseConnectorConfiguration.ConnectorParameters` (the managed connector's connection settings) before provisioning. That check helps prevent an Amazon Bedrock knowledge base data source from being provisioned with a Confluence, Microsoft SharePoint, Salesforce, or other third-party instance endpoint or website URL outside your organization's trust boundary.

**Data perimeter** (for [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)): A data source's connection configuration names the content repository that Amazon Bedrock connects to when it syncs content into your knowledge base. A CloudFormation Hook that validates this configuration helps prevent a data source from being provisioned with an endpoint outside your organization.
- [AWS::Bedrock::DataSource resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-bedrock-datasource.html)
- [AWS::Bedrock::DataSource DataSourceConfiguration property](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-bedrock-datasource.html#cfn-bedrock-datasource-datasourceconfiguration)

### Implementation.BEDROCK-AGENT.DataSource.4

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `bedrock-agent:CreateDataSource` — `$.dataSourceConfiguration.confluenceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.managedKnowledgeBaseConnectorConfiguration.connectorParameters`, `$.dataSourceConfiguration.salesforceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.domain`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.siteUrls[*]`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.tenantId`, `$.dataSourceConfiguration.webConfiguration.sourceConfiguration.urlConfiguration.seedUrls[*].url`
- `bedrock-agent:UpdateDataSource` — `$.dataSourceConfiguration.confluenceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.managedKnowledgeBaseConnectorConfiguration.connectorParameters`, `$.dataSourceConfiguration.salesforceConfiguration.sourceConfiguration.hostUrl`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.domain`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.siteUrls[*]`, `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.tenantId`, `$.dataSourceConfiguration.webConfiguration.sourceConfiguration.urlConfiguration.seedUrls[*].url`

**Implements:** [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)): This implementation guidance recommends recording `CreateDataSource` and `UpdateDataSource` calls together with `$.dataSourceConfiguration.confluenceConfiguration.sourceConfiguration.hostUrl`, the Confluence instance URL; `$.dataSourceConfiguration.salesforceConfiguration.sourceConfiguration.hostUrl`, the Salesforce instance URL; `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.domain`, the SharePoint domain; `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.siteUrls[*]`, the SharePoint site URLs; `$.dataSourceConfiguration.sharePointConfiguration.sourceConfiguration.tenantId`, the Microsoft 365 tenant ID; `$.dataSourceConfiguration.webConfiguration.sourceConfiguration.urlConfiguration.seedUrls[*].url`, the Web Crawler seed URLs; and `$.dataSourceConfiguration.managedKnowledgeBaseConnectorConfiguration.connectorParameters`, the connection settings for managed knowledge base connectors. Recording those calls helps you detect a data source configured with a Confluence, Microsoft SharePoint, Salesforce, or other third-party instance or website URL outside your organization, from which it syncs content into your knowledge base.

**Data perimeter** (for [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)): Monitoring the `$.dataSourceConfiguration` connection configuration in `CreateDataSource` and `UpdateDataSource` calls helps you identify a data source configured with an endpoint outside your organization. Each event also records the principal that made the call. You can then remediate with the responsive controls of your choice.
- [CreateDataSource API reference: dataSourceConfiguration request parameter](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_CreateDataSource.html#bedrock-agent_CreateDataSource-request-dataSourceConfiguration)
- [CreateDataSource API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_CreateDataSource.html)
- [UpdateDataSource API reference: dataSourceConfiguration request parameter](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_UpdateDataSource.html#bedrock-agent_UpdateDataSource-request-dataSourceConfiguration)
- [UpdateDataSource API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_UpdateDataSource.html)

### Implementation.BEDROCK-AGENT.DataSource.5

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::DataSource`: `$.configuration.DataSourceConfiguration.ConfluenceConfiguration.SourceConfiguration.HostUrl`, `$.configuration.DataSourceConfiguration.SalesforceConfiguration.SourceConfiguration.HostUrl`, `$.configuration.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.Domain`, `$.configuration.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.SiteUrls[*]`, `$.configuration.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.TenantId`, `$.configuration.DataSourceConfiguration.WebConfiguration.SourceConfiguration.UrlConfiguration.SeedUrls[*].Url`, `$.configuration.DataSourceConfiguration.ManagedKnowledgeBaseConnectorConfiguration.ConnectorParameters`

**Implements:** [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)): This implementation guidance recommends reading `$.configuration.DataSourceConfiguration.ConfluenceConfiguration.SourceConfiguration.HostUrl` (the Confluence instance URL), `$.configuration.DataSourceConfiguration.SalesforceConfiguration.SourceConfiguration.HostUrl` (the Salesforce instance URL), `$.configuration.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.Domain`, `$.configuration.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.SiteUrls[*]` and `$.configuration.DataSourceConfiguration.SharePointConfiguration.SourceConfiguration.TenantId` (the SharePoint domain, site URLs and Microsoft 365 tenant ID), `$.configuration.DataSourceConfiguration.WebConfiguration.SourceConfiguration.UrlConfiguration.SeedUrls[*].Url` (the Web Crawler seed URLs), and `$.configuration.DataSourceConfiguration.ManagedKnowledgeBaseConnectorConfiguration.ConnectorParameters` (the connection settings of a managed knowledge base connector) recorded on each data source. Flagging a third-party instance endpoint or website you have not designated as trusted helps you detect content ingestion into your knowledge base from endpoints outside your trust boundary.

### Implementation.BEDROCK-AGENT.DataSource.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateDataSource`, `bedrock:UpdateDataSource` | `*` | `aws:PrincipalTag/dp:exclude:resource` |

**Implements:** [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)): This implementation guidance recommends restricting `bedrock:CreateDataSource` and `bedrock:UpdateDataSource` to principals you designate with the `aws:PrincipalTag/dp:exclude:resource` condition key in a service control policy (SCP). This condition helps prevent an Amazon Bedrock knowledge base's data source from being configured with a Confluence, Microsoft SharePoint, Salesforce, or other third-party instance endpoint or website you have not designated as trusted.

**Data perimeter** (for [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2)): No Amazon Bedrock condition key carries the endpoint a data source connects to, such as a Confluence host URL or a web crawler seed URL. Restricting the `bedrock:CreateDataSource` and `bedrock:UpdateDataSource` permissions to select principals helps keep endpoint configuration with the identities you designate. Because `aws:PrincipalTag/dp:exclude:resource` identifies those principals, protect that tag from unauthorized changes.
- [Example SCP that restricts untrusted endpoints](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_untrusted_endpoints_scp.json)
- [CreateDataSource API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_CreateDataSource.html)
- [UpdateDataSource API reference](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_agent_UpdateDataSource.html)

### Implementation.BEDROCK-AGENT.Flow.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Flow`: `$.ExecutionRoleArn`

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1)): This implementation guidance recommends validating the trust policy of `$.ExecutionRoleArn`, your flow's execution role, including source conditions on service principals, before provisioning. This helps prevent the flow from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK-AGENT.Flow.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListFlows`; check `$.flowSummaries[*].id`
2. Call `bedrock-agent:GetFlow` with `$.flowIdentifier`; check `$.executionRoleArn`
3. Call `bedrock-agent:ListFlowVersions` with `$.flowIdentifier`; check `$.flowVersionSummaries[*].version`
4. Call `bedrock-agent:GetFlowVersion` with `$.flowIdentifier`, `$.flowVersion`; check `$.executionRoleArn`
5. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
6. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
7. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
8. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1)): This implementation guidance recommends reading `$.executionRoleArn`, your flow's execution role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain.

The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK-AGENT.Flow.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `bedrock.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Bedrock flow's IAM execution role, `$.executionRoleArn`, to the `bedrock.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Bedrock from assuming the role on behalf of flows outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK-AGENT.Flow.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Bedrock flow's execution role, `$.executionRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK-AGENT.Flow.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Flow`: `$.CustomerEncryptionKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)): This implementation guidance recommends validating `$.CustomerEncryptionKeyArn`, the AWS KMS key that encrypts your flow at rest, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon Bedrock flow from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-AGENT.Flow.6

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::Flow`: `$.configuration.CustomerEncryptionKeyArn`
- `AWS::Bedrock::FlowVersion`: `$.configuration.CustomerEncryptionKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)): This implementation guidance recommends reading `$.configuration.CustomerEncryptionKeyArn`, the KMS key that encrypts each flow and each of its versions, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for each key. Flagging Amazon Bedrock flows whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-AGENT.Flow.7

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::FlowVersion`: `$.configuration.CustomerEncryptionKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2)): This implementation guidance recommends reading `$.configuration.CustomerEncryptionKeyArn`, the KMS key that encrypts the flow version, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging flow versions whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-AGENT.Flow.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Flow`: `$.Tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock flow that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-AGENT.Flow.9

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::Flow`: `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock flow and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock flow to an accountable owner and the business function it supports.

### Implementation.BEDROCK-AGENT.Flow.10

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateFlow` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:flow/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:flow/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3)): This implementation guidance recommends restricting `bedrock:CreateFlow` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock flow without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-AGENT.FlowAlias.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::FlowAlias`: `$.Tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock flow alias that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-AGENT.FlowAlias.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::FlowAlias`: `$.configuration.Tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1)): This implementation guidance recommends reading `$.configuration.Tags{key}` on each Amazon Bedrock flow alias and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock flow alias to an accountable owner and the business function it supports.

### Implementation.BEDROCK-AGENT.FlowAlias.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateFlowAlias` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:*:bedrock:*:*:flow/*/alias/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:*:bedrock:*:*:flow/*/alias/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1)): This implementation guidance recommends restricting `bedrock:CreateFlowAlias` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock flow alias without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-AGENT.KnowledgeBase.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::KnowledgeBase`: `$.RoleArn`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1)): This implementation guidance recommends validating the trust policy of `$.RoleArn`, your knowledge base's service role, including source conditions on service principals, before provisioning. This helps prevent the knowledge base from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK-AGENT.KnowledgeBase.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListKnowledgeBases`; check `$.knowledgeBaseSummaries[*].knowledgeBaseId`
2. Call `bedrock-agent:GetKnowledgeBase` with `$.knowledgeBaseId`; check `$.knowledgeBase.roleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1)): This implementation guidance recommends reading `$.knowledgeBase.roleArn`, your knowledge base's service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK-AGENT.KnowledgeBase.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `bedrock.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1)): This implementation guidance recommends a trust policy that restricts assumption of your knowledge base's service role, `$.roleArn`, to the `bedrock.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Bedrock from assuming the role on behalf of knowledge bases outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK-AGENT.KnowledgeBase.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Bedrock knowledge base's service role, `$.roleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.BEDROCK-AGENT.KnowledgeBase.5

*Resource policy — Preventive*

Attaches to `AWS::Bedrock::KnowledgeBase` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CheckIngestedDocumentAcl`, `bedrock:GetDocumentContent`, `bedrock:Retrieve`, `bedrock:SendKnowledgeBaseEntities` | `arn:${Partition}:bedrock:${Region}:${Account}:knowledge-base/${KnowledgeBaseId}` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:SourceVpc` (alternatives: `aws:SourceVpce`), `aws:ViaAWSService` |
| `bedrock:CheckIngestedDocumentAcl`, `bedrock:GetDocumentContent`, `bedrock:Retrieve`, `bedrock:SendKnowledgeBaseEntities` | `arn:${Partition}:bedrock:${Region}:${Account}:knowledge-base/${KnowledgeBaseId}` | `aws:RequestedRegion`, `aws:SourceVpc` |

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2)): This implementation guidance recommends governing Amazon Bedrock API calls against your managed knowledge base with the `aws:SourceIp`, `aws:SourceVpc`, and `aws:RequestedRegion` condition keys in its resource-based policy. These conditions help restrict `bedrock:Retrieve` and the other Amazon Bedrock actions that the policy governs to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys. These scope access to a specific VPC or VPC endpoint. Because VPC IDs are unique only within a Region, pair `aws:SourceVpc` with `aws:RequestedRegion`. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.BEDROCK-AGENT.KnowledgeBase.6

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::KnowledgeBasePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2)): This implementation guidance recommends validating `$.PolicyDocument`, your knowledge base's resource-based policy, for the `aws:SourceIp`, `aws:SourceVpc`, and `aws:SourceVpce` condition keys before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your knowledge base.

### Implementation.BEDROCK-AGENT.KnowledgeBase.7

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.3](#mitigationbedrock-agentknowledgebase3)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.3](#mitigationbedrock-agentknowledgebase3)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Bedrock API calls. As a result, your identities are restricted from retrieving data from knowledge bases outside your organization, when IAM evaluates the request against the knowledge base.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.BEDROCK-AGENT.KnowledgeBase.8

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListKnowledgeBases`; check `$.knowledgeBaseSummaries[*].knowledgeBaseId`
2. Call `bedrock-agent:ListDataSources` with `$.knowledgeBaseId`; check `$.dataSourceSummaries[*].dataSourceId`
3. Call `bedrock-agent:GetDataSource` with `$.knowledgeBaseId`, `$.dataSourceId`; check `$.dataSource.dataSourceConfiguration.managedKnowledgeBaseConnectorConfiguration.connectorParameters`
4. Call `bedrock-agent:GetVpcConfiguration` with `$.knowledgeBaseId`, `$.vpcConfigurationId`; check `$.vpcConfiguration.subnetIds[*]`, `$.vpcConfiguration.vpcId`, `$.vpcConfiguration.status`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4)): This implementation guidance recommends flagging knowledge bases whose `$.vpcConfiguration.vpcId` and `$.vpcConfiguration.subnetIds[*]`, the VPC and subnet settings, are missing, including those whose data sources cannot connect through a VPC configuration. Surfacing them helps you detect knowledge bases that run without your VPC's network isolation.

### Implementation.BEDROCK-AGENT.KnowledgeBase.9

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::KnowledgeBase`: `$.KnowledgeBaseConfiguration.ManagedKnowledgeBaseConfiguration.ServerSideEncryptionConfiguration.KmsKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5)): This implementation guidance recommends validating `$.KnowledgeBaseConfiguration.ManagedKnowledgeBaseConfiguration.ServerSideEncryptionConfiguration.KmsKeyArn`, the key that encrypts the transient and stored data in your managed knowledge base, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a managed knowledge base from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-AGENT.KnowledgeBase.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListKnowledgeBases`; check `$.knowledgeBaseSummaries[*].knowledgeBaseId`
2. Call `bedrock-agent:GetKnowledgeBase` with `$.knowledgeBaseId`; check `$.knowledgeBase.knowledgeBaseConfiguration.type`, `$.knowledgeBase.knowledgeBaseConfiguration.managedKnowledgeBaseConfiguration.serverSideEncryptionConfiguration.kmsKeyArn`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5)): This implementation guidance recommends reading `$.knowledgeBase.knowledgeBaseConfiguration.managedKnowledgeBaseConfiguration.serverSideEncryptionConfiguration.kmsKeyArn`, the KMS key that encrypts your managed knowledge base's data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging knowledge bases whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-AGENT.KnowledgeBase.11

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::KnowledgeBase`: `$.configuration.KnowledgeBaseId`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6)): This implementation guidance recommends flagging a managed knowledge base whose `$.knowledgeBase.userContextModeForRetrieval`, the user context mode for ACL-aware retrieval, is absent or set to `API_INPUT_ONLY`. Flagging these managed knowledge bases helps you detect where callers granted `bedrock:Retrieve` can pass another user's email to retrieve documents that user can access.

### Implementation.BEDROCK-AGENT.KnowledgeBase.12

*Guidance — Directive*

When you call `CreateVpcConfiguration` for your managed knowledge base data sources, supply two or more subnets that resolve to different Availability Zones (AZs) in `subnetIds`. The field accepts one to six subnets from the VPC you specify. Amazon Bedrock places its private gateway, a VPC Lattice resource gateway with private network interfaces, into those subnets. Spreading the subnets across zones places the gateway's elastic network interfaces (ENIs) in more than one Availability Zone. This helps the private path that your data sources use to reach your resource survive the loss of a single zone. Confirm that your resource target is reachable from every subnet you supply, because the gateway connects to the target from those subnets.

Availability Zone membership is a property of each subnet, not of the VPC configuration, because each subnet resides entirely within one Availability Zone. Before you supply the subnet IDs, confirm that they belong to distinct Availability Zones. Call the Amazon EC2 `DescribeSubnets` operation and check each subnet's `AvailabilityZone` field. Standardize on infrastructure-as-code review so that the templates and modules that create VPC configurations supply at least two subnets from different Availability Zones.

To verify the deployed state, call `GetVpcConfiguration`, which returns the configuration's `subnetIds`, and check those subnets' Availability Zones with `DescribeSubnets`. `ListVpcConfigurations` summaries omit subnet IDs, so call `GetVpcConfiguration` for each configuration that it returns. You can also enumerate the gateway's network interfaces with `DescribeNetworkInterfaces` and confirm that their subnets span more than one Availability Zone. Resource gateway interfaces are requester-managed network interfaces whose description includes the resource gateway ID.

To assess and track multi-AZ posture at scale, you can use AWS Resilience Hub. Include the knowledge base's application resources in a Resilience Hub application and run a resiliency assessment, which flags single-AZ concentration against your resiliency policy. Resilience Hub assesses resources from its supported services, and Amazon Bedrock and Amazon VPC Lattice are not on that list. Confirm coverage before you rely on that assessment for this path.

- [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [DescribeSubnets (Amazon EC2 API Reference)](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeSubnets.html)
- [What is AWS Resilience Hub?](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html)

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.7](#mitigationbedrock-agentknowledgebase7)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.7](#mitigationbedrock-agentknowledgebase7)): This implementation guidance recommends supplying two or more subnets from different Availability Zones in `$.subnetIds[*]`, the subnet IDs of your managed knowledge base VPC configuration. Spreading the private gateway's network interfaces, which Amazon Bedrock provisions, across zones helps your data sources' VPC connectivity survive the loss of a single Availability Zone.

### Implementation.BEDROCK-AGENT.KnowledgeBase.13

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListKnowledgeBases`; check `$.knowledgeBaseSummaries[*].knowledgeBaseId`
2. Call `bedrock-agent:ListVpcConfigurations` with `$.knowledgeBaseId`; check `$.items[*].vpcConfigurationId`
3. Call `bedrock-agent:GetVpcConfiguration` with `$.knowledgeBaseId`, `$.vpcConfigurationId`; check `$.vpcConfiguration.subnetIds[*]`
4. Call `ec2:DescribeSubnets` with `$.SubnetId[*]`; check `$.subnetSet[*].availabilityZone`, `$.subnetSet[*].availabilityZoneId`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.7](#mitigationbedrock-agentknowledgebase7)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.7](#mitigationbedrock-agentknowledgebase7)): This implementation guidance recommends reading `$.vpcConfiguration.subnetIds[*]`, the subnets hosting the private gateway that managed knowledge base data sources use, then resolving each subnet's Availability Zone. Flagging a knowledge base VPC configuration confined to a single Availability Zone helps you detect the private gateway's network interfaces that lack multi-zone redundancy.

### Implementation.BEDROCK-AGENT.KnowledgeBase.14

*Resource policy — Preventive*

Attaches to `AWS::Bedrock::KnowledgeBase` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CheckIngestedDocumentAcl`, `bedrock:GetDocumentContent`, `bedrock:Retrieve`, `bedrock:SendKnowledgeBaseEntities` | `arn:${Partition}:bedrock:${Region}:${Account}:knowledge-base/${KnowledgeBaseId}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `bedrock:CheckIngestedDocumentAcl`, `bedrock:GetDocumentContent`, `bedrock:Retrieve`, `bedrock:SendKnowledgeBaseEntities` | `arn:${Partition}:bedrock:${Region}:${Account}:knowledge-base/${KnowledgeBaseId}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8)): This implementation guidance recommends governing Amazon Bedrock API calls against your managed knowledge base with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your managed knowledge base, including querying it, retrieving the full content of its documents, checking whether a user has access to an ingested document, and sending its content to AWS Context.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf.

As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`.

To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys.

Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.BEDROCK-AGENT.KnowledgeBase.15

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::KnowledgeBasePolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8)): This implementation guidance recommends validating `$.PolicyDocument`, the resource-based policy on your managed knowledge base, before provisioning a knowledge base resource policy. The hook helps prevent a policy that can grant access beyond your reference policy, permissions you specify, such as `bedrock:GetDocumentContent`, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK-AGENT.KnowledgeBase.16

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListKnowledgeBases`; check `$.knowledgeBaseSummaries[*].knowledgeBaseId`
2. Call `bedrock-agent:GetKnowledgeBase` with `$.knowledgeBaseId`; check `$.knowledgeBase.knowledgeBaseArn`, `$.knowledgeBase.knowledgeBaseConfiguration.type`
3. Call `bedrock-agent:GetResourcePolicy` with `$.resourceArn`; check `$.policy`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
5. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8)): This implementation guidance recommends reading `$.policy`, your managed knowledge base's resource-based policy, and evaluating it for access beyond your reference policy and for permissions you specify. Flagging those grants helps you detect access to your knowledge base that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.BEDROCK-AGENT.KnowledgeBase.17

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListKnowledgeBases`; check `$.knowledgeBaseSummaries[*].knowledgeBaseId`
2. Call `bedrock-agent:ListVpcConfigurations` with `$.knowledgeBaseId`; check `$.items[*].protocol`, `$.items[*].tlsServerName`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9)): This implementation guidance recommends reading `$.items[*].protocol`, the connection protocol, and `$.items[*].tlsServerName`, the expected TLS server name, for your managed knowledge base VPC configurations. Flagging knowledge base VPC configurations that specify `HTTP` for plaintext helps you detect data source crawl traffic that travels to your private resource without TLS protection.

### Implementation.BEDROCK-AGENT.KnowledgeBase.18

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListKnowledgeBases`; check `$.knowledgeBaseSummaries[*].knowledgeBaseId`
2. Call `bedrock-agent:GetKnowledgeBase` with `$.knowledgeBaseId`; check `$.knowledgeBase.trustedIdentitySources[*].identityProviderArn`, `$.knowledgeBase.trustedIdentitySources[*].identityStoreArn`, `$.knowledgeBase.userContextModeForRetrieval`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10)): This implementation guidance recommends reading `$.knowledgeBase.trustedIdentitySources[*].identityProviderArn` and `$.knowledgeBase.trustedIdentitySources[*].identityStoreArn`, the IAM identity providers and IAM Identity Center identity stores whose identity-enhanced sessions your managed knowledge base trusts for ACL-aware retrieval. Flagging a knowledge base whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access.

### Implementation.BEDROCK-AGENT.KnowledgeBase.19

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::KnowledgeBase`: `$.Tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock knowledge base that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-AGENT.KnowledgeBase.20

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::KnowledgeBase`: `$.configuration.Tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11)): This implementation guidance recommends reading `$.configuration.Tags{key}` on each knowledge base and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each knowledge base to an accountable owner and the business function it supports.

### Implementation.BEDROCK-AGENT.KnowledgeBase.21

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateKnowledgeBase` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:knowledge-base/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:knowledge-base/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11)): This implementation guidance recommends restricting `bedrock:CreateKnowledgeBase` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock knowledge base without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-AGENT.KnowledgeBase.22

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudwatch-logs:DeleteDelivery` — `$.id`
- `cloudwatch-logs:DeleteDeliveryDestination` — `$.name`
- `cloudwatch-logs:DeleteDeliverySource` — `$.name`
- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteResourcePolicy` — `$.policyName`, `$.resourceArn`
- `cloudwatch-logs:PutDeliveryDestination` — `$.deliveryDestinationConfiguration.destinationResourceArn`, `$.name`
- `cloudwatch-logs:PutDeliverySource` — `$.logType`, `$.name`, `$.resourceArn`
- `cloudwatch-logs:PutResourcePolicy` — `$.policyDocument`, `$.policyName`, `$.resourceArn`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`
- `cloudwatch-logs:UpdateDeliveryConfiguration` — `$.id`, `$.recordFields[*]`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12)): This implementation guidance recommends recording the CloudWatch Logs operations that can disable or weaken the vended logs delivery for your knowledge base. Recording calls such as `DeleteDelivery`, `DeleteLogGroup`, and `PutRetentionPolicy`, together with the calling identity, helps you detect and attribute those changes.

### Implementation.BEDROCK-AGENT.KnowledgeBase.23

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListKnowledgeBases`; check `$.knowledgeBaseSummaries[*].knowledgeBaseId`
2. Call `bedrock-agent:GetKnowledgeBase` with `$.knowledgeBaseId`; check `$.knowledgeBase.knowledgeBaseArn`, `$.knowledgeBase.knowledgeBaseConfiguration.type`
3. Call `cloudwatch-logs:DescribeDeliverySources` with `$.resourceArns[*]`; check `$.deliverySources[*].logType` = `APPLICATION_LOGS`, `$.deliverySources[*].name`
4. Call `cloudwatch-logs:DescribeDeliveries` with `$.deliverySourceNames[*]`; check `$.deliveries[*].deliveryDestinationType` = `CWL`

**Implements:** [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12)

**Scoping** (for [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12)): This implementation guidance recommends flagging a knowledge base with no vended logs delivery to CloudWatch Logs, read from `$.deliveries[*].deliveryDestinationType`, the delivery's destination type. Surfacing that gap helps you detect ingestion job and document processing activity that is not being recorded for review.

### Implementation.BEDROCK-AGENT.Prompt.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Prompt`: `$.CustomerEncryptionKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1)): This implementation guidance recommends validating `$.CustomerEncryptionKeyArn`, the KMS key that encrypts your prompt, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon Bedrock prompt from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-AGENT.Prompt.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::Prompt`: `$.configuration.Id`

**Implements:** [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1)): This implementation guidance recommends reading `$.customerEncryptionKeyArn`, the KMS key that encrypts your prompt, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging prompts whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-AGENT.Prompt.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::Prompt`: `$.Tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock prompt that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-AGENT.Prompt.4

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::Prompt`: `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Bedrock prompt and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock prompt to an accountable owner and the business function it supports.

### Implementation.BEDROCK-AGENT.Prompt.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreatePrompt` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:prompt/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:prompt/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2)): This implementation guidance recommends restricting `bedrock:CreatePrompt` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock prompt without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-AGENT.PromptVersion.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::PromptVersion`: `$.Tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Bedrock prompt version that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-AGENT.PromptVersion.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Bedrock::PromptVersion`: `$.tags[*].key`

**Implements:** [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1)): This implementation guidance recommends reading `$.tags[*].key` on each prompt version and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each prompt version to an accountable owner and the business function it supports.

### Implementation.BEDROCK-AGENT.PromptVersion.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreatePromptVersion` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:prompt/*:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:prompt/*:*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1)): This implementation guidance recommends restricting `bedrock:CreatePromptVersion` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock prompt version without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.BEDROCK-AGENT.RetrievalInstruction.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::RetrievalInstruction`: `$.CustomerEncryptionKeyArn`

**Implements:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1)): This implementation guidance recommends validating `$.CustomerEncryptionKeyArn`, the AWS KMS key that encrypts your retrieval instruction's content at rest, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon Bedrock retrieval instruction from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.BEDROCK-AGENT.RetrievalInstruction.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListRetrievalInstructions`; check `$.retrievalInstructionSummaries[*].retrievalInstructionId`
2. Call `bedrock-agent:GetRetrievalInstruction` with `$.retrievalInstructionId`; check `$.customerEncryptionKeyArn`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1)

**Scoping** (for [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1)): This implementation guidance recommends reading `$.customerEncryptionKeyArn`, the KMS key that encrypts your retrieval instruction's content, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging retrieval instructions whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.BEDROCK-AGENT.RetrievalInstruction.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Bedrock::RetrievalInstruction`: `$.Tags[*].Key`

**Implements:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent a retrieval instruction that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.BEDROCK-AGENT.RetrievalInstruction.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `bedrock-agent:ListRetrievalInstructions`; check `$.retrievalInstructionSummaries[*].retrievalInstructionArn`
2. Call `bedrock-agent:ListTagsForResource` with `$.resourceArn`; check `$.tags{key}`

**Implements:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2)): This implementation guidance recommends reading `$.tags{key}` on each Amazon Bedrock retrieval instruction listed through `$.retrievalInstructionSummaries[*].retrievalInstructionArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Bedrock retrieval instruction to an accountable owner and the business function it supports.

### Implementation.BEDROCK-AGENT.RetrievalInstruction.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `bedrock:CreateRetrievalInstruction` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:TagResource` | `arn:aws:bedrock:*:*:retrieval-instruction/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `bedrock:UntagResource` | `arn:aws:bedrock:*:*:retrieval-instruction/*` | `aws:TagKeys` |

**Implements:** [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2)

**Scoping** (for [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2)): This implementation guidance recommends restricting `bedrock:CreateRetrievalInstruction` and `bedrock:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Bedrock retrieval instruction without the owner and purpose tag keys, or removing them through `bedrock:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

---

## Appendix

### Resources

#### Agent

*AI_RESOURCE*

An Amazon Bedrock agent automates multi-step tasks for your application users. It pairs a foundation model with natural-language instructions that describe its purpose and how it should interact with users. At runtime, the agent interprets a request and breaks it into smaller steps. It asks follow-up questions when details are missing and calls your business systems to take action.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:agent/${AgentId}`
- CloudFormation: `AWS::Bedrock::Agent`
- 17 operations, 6 threats, 3 mitigations

#### AgentActionGroup

*CONFIGURATION*

An agent action group defines a set of related actions that an Amazon Bedrock agent can carry out on behalf of users. Each group describes its actions with an OpenAPI schema or with function details listing the parameters to collect from users.

- 5 operations, 0 threats, 0 mitigations

#### AgentAlias

*AI_RESOURCE*

An agent alias is the deployable, invocable handle for an Amazon Bedrock agent. Applications call the alias instead of a specific agent version, so they keep a stable target while the agent evolves.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:agent-alias/${AgentId}/${AgentAliasId}`
- CloudFormation: `AWS::Bedrock::AgentAlias`
- 8 operations, 3 threats, 2 mitigations

#### AgentCollaborator

*CONFIGURATION*

An agent collaborator links an existing Amazon Bedrock agent to a supervisor agent, forming a multi-agent team. The supervisor uses natural-language collaboration instructions to decide when to delegate work to each collaborator. It can then combine collaborator responses or route simple requests directly to one collaborator.

- 5 operations, 0 threats, 0 mitigations

#### DataSource

*INTEGRATION*

A data source connects an Amazon Bedrock knowledge base to the content that it retrieves from. It points to a location such as an Amazon S3 bucket, a collaboration or CRM application, a website, or a custom source. For third-party systems, it references credentials stored in AWS Secrets Manager rather than holding them directly.

- CloudFormation: `AWS::Bedrock::DataSource`
- AWS Config: `AWS::Bedrock::DataSource`
- 5 operations, 3 threats, 2 mitigations

#### Flow

*AI_RESOURCE*

An Amazon Bedrock flow defines a generative AI workflow as a graph of connected steps. Each step can run a prompt against a foundation model, query a knowledge base, call an agent, or apply custom business logic. Connections carry data between steps, while conditions, loops, and iterators decide which path each input follows.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:flow/${FlowId}`
- CloudFormation: `AWS::Bedrock::Flow`, `AWS::Bedrock::FlowVersion`
- AWS Config: `AWS::Bedrock::Flow`, `AWS::Bedrock::FlowVersion`
- 14 operations, 6 threats, 3 mitigations

#### FlowAlias

*AI_RESOURCE*

A flow alias is a named deployment target for an Amazon Bedrock flow. It maps to one version of the flow, either a published immutable version or the working draft. Applications invoke the flow through the alias instead of referencing a specific version.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:flow/${FlowId}/alias/${FlowAliasId}`
- CloudFormation: `AWS::Bedrock::FlowAlias`
- AWS Config: `AWS::Bedrock::FlowAlias`
- 8 operations, 1 threats, 1 mitigations

#### IngestionJob

*JOB_OR_WORKFLOW*

An ingestion job syncs content from a data source into an Amazon Bedrock knowledge base. Each run reads the connected source, then parses, chunks, embeds and indexes the content for retrieval. For structured data stores, a run ingests schema metadata that helps turn natural-language questions into database queries.

- 4 operations, 0 threats, 0 mitigations

#### KnowledgeBase

*AI_RESOURCE*

A knowledge base gives generative AI applications and agents access to your proprietary content through retrieval augmented generation. It searches your data for passages relevant to a query, helping ground model responses and cite the original sources.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:knowledge-base/${KnowledgeBaseId}`
- CloudFormation: `AWS::Bedrock::KnowledgeBase`, `AWS::Bedrock::KnowledgeBasePolicy`
- AWS Config: `AWS::Bedrock::KnowledgeBase`
- 24 operations, 17 threats, 12 mitigations

#### Prompt

*AI_RESOURCE*

A prompt is a reusable, managed template that tells a foundation model in Amazon Bedrock how to respond. It keeps the message text, optional system instructions, example conversation turns, tool definitions, and inference settings together in one place. Variables in double curly braces let one template adapt to different inputs at run time.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:prompt/${PromptId}`
- CloudFormation: `AWS::Bedrock::Prompt`
- AWS Config: `AWS::Bedrock::Prompt`
- 8 operations, 5 threats, 2 mitigations

#### PromptVersion

*AI_RESOURCE*

A prompt version is a fixed, numbered snapshot of a prompt in Amazon Bedrock Prompt management. It captures the prompt template, variables, model selection, and inference settings at the moment of creation.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:prompt/${PromptId}:${PromptVersion}`
- CloudFormation: `AWS::Bedrock::PromptVersion`
- AWS Config: `AWS::Bedrock::PromptVersion`
- 4 operations, 1 threats, 1 mitigations

#### RetrievalInstruction

*CONFIGURATION*

A retrieval instruction is a reusable set of guidance that shapes how agentic retrieval searches your managed knowledge bases and answers questions. It can describe what to prioritize when searching, who the assistant is, how answers are structured and cited, and when to decline.

- IAM resource ARN: `arn:${Partition}:bedrock:${Region}:${Account}:retrieval-instruction/${RetrievalInstructionId}`
- CloudFormation: `AWS::Bedrock::RetrievalInstruction`
- 10 operations, 5 threats, 2 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AssociateAgentCollaborator` | DOCUMENTATION | [AgentCollaborator](#agentcollaborator) |  |
| `AssociateAgentKnowledgeBase` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent), [KnowledgeBase](#knowledgebase) |  |
| `CreateAgent` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) | [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1), [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2), [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3) |
| `CreateAgentActionGroup` | DOCUMENTATION, DATA_PERIMETER | [AgentActionGroup](#agentactiongroup) |  |
| `CreateAgentAlias` | DOCUMENTATION, DATA_PERIMETER | [AgentAlias](#agentalias) | [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1) |
| `CreateDataSource` | DOCUMENTATION, DATA_PERIMETER | [DataSource](#datasource) | [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1), [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2) |
| `CreateFlow` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) | [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1), [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2), [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3) |
| `CreateFlowAlias` | DOCUMENTATION, DATA_PERIMETER | [FlowAlias](#flowalias) | [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1) |
| `CreateFlowVersion` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) |  |
| `CreateKnowledgeBase` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1), [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4), [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5), [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6), [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10), [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11) |
| `CreatePrompt` | DOCUMENTATION, DATA_PERIMETER | [Prompt](#prompt) | [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1), [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2) |
| `CreatePromptVersion` | DOCUMENTATION, DATA_PERIMETER | [PromptVersion](#promptversion) | [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1) |
| `CreateRetrievalInstruction` | DOCUMENTATION | [RetrievalInstruction](#retrievalinstruction) | [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1), [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2) |
| `CreateRetrievalInstructionVersion` | DOCUMENTATION | [RetrievalInstruction](#retrievalinstruction) |  |
| `CreateVpcConfiguration` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4), [Mitigation.BEDROCK-AGENT.KnowledgeBase.7](#mitigationbedrock-agentknowledgebase7), [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9) |
| `DeleteAgent` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) |  |
| `DeleteAgentActionGroup` | DOCUMENTATION, DATA_PERIMETER | [AgentActionGroup](#agentactiongroup) |  |
| `DeleteAgentAlias` | DOCUMENTATION, DATA_PERIMETER | [AgentAlias](#agentalias) |  |
| `DeleteAgentVersion` | DOCUMENTATION | [Agent](#agent) |  |
| `DeleteDataSource` | DOCUMENTATION, DATA_PERIMETER | [DataSource](#datasource) |  |
| `DeleteFlow` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) |  |
| `DeleteFlowAlias` | DOCUMENTATION, DATA_PERIMETER | [FlowAlias](#flowalias) |  |
| `DeleteFlowVersion` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) |  |
| `DeleteKnowledgeBase` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) |  |
| `DeleteKnowledgeBaseDocuments` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) |  |
| `DeletePrompt` | DOCUMENTATION, DATA_PERIMETER | [Prompt](#prompt) |  |
| `DeleteResourcePolicy` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8) |
| `DeleteRetrievalInstruction` | DOCUMENTATION | [RetrievalInstruction](#retrievalinstruction) |  |
| `DeleteVpcConfiguration` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) |  |
| `DisassociateAgentCollaborator` | DOCUMENTATION | [AgentCollaborator](#agentcollaborator) |  |
| `DisassociateAgentKnowledgeBase` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent), [KnowledgeBase](#knowledgebase) |  |
| `GetAgent` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) | [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1), [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2) |
| `GetAgentActionGroup` | DOCUMENTATION, DATA_PERIMETER | [AgentActionGroup](#agentactiongroup) |  |
| `GetAgentAlias` | DOCUMENTATION, DATA_PERIMETER | [AgentAlias](#agentalias) |  |
| `GetAgentCollaborator` | DOCUMENTATION | [AgentCollaborator](#agentcollaborator) |  |
| `GetAgentKnowledgeBase` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent), [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2) |
| `GetAgentVersion` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) | [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1), [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2) |
| `GetDataSource` | DOCUMENTATION, DATA_PERIMETER | [DataSource](#datasource) | [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1), [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2) |
| `GetFlow` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) | [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1), [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2) |
| `GetFlowAlias` | DOCUMENTATION, DATA_PERIMETER | [FlowAlias](#flowalias) |  |
| `GetFlowVersion` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) | [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1), [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2) |
| `GetIngestionJob` | DOCUMENTATION, DATA_PERIMETER | [IngestionJob](#ingestionjob) |  |
| `GetKnowledgeBase` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1), [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5), [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6), [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10) |
| `GetKnowledgeBaseDocuments` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) |  |
| `GetPrompt` | DOCUMENTATION, DATA_PERIMETER | [Prompt](#prompt) | [Mitigation.BEDROCK-AGENT.1](#mitigationbedrock-agent1), [Mitigation.BEDROCK-AGENT.2](#mitigationbedrock-agent2), [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1) |
| `GetResourcePolicy` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2), [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8) |
| `GetRetrievalInstruction` | DOCUMENTATION | [RetrievalInstruction](#retrievalinstruction) | [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1) |
| `GetVpcConfiguration` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4), [Mitigation.BEDROCK-AGENT.KnowledgeBase.7](#mitigationbedrock-agentknowledgebase7), [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9) |
| `IngestKnowledgeBaseDocuments` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.1](#mitigationbedrock-agent1), [Mitigation.BEDROCK-AGENT.2](#mitigationbedrock-agent2), [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4) |
| `ListAgentActionGroups` | DOCUMENTATION, DATA_PERIMETER | [AgentActionGroup](#agentactiongroup) |  |
| `ListAgentAliases` | DOCUMENTATION, DATA_PERIMETER | [AgentAlias](#agentalias) |  |
| `ListAgentCollaborators` | DOCUMENTATION, DATA_PERIMETER | [AgentCollaborator](#agentcollaborator) |  |
| `ListAgentKnowledgeBases` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent), [KnowledgeBase](#knowledgebase) |  |
| `ListAgentVersions` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) |  |
| `ListAgents` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) |  |
| `ListDataSources` | DOCUMENTATION, DATA_PERIMETER | [DataSource](#datasource) |  |
| `ListFlowAliases` | DOCUMENTATION, DATA_PERIMETER | [FlowAlias](#flowalias) |  |
| `ListFlowVersions` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) |  |
| `ListFlows` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) |  |
| `ListIngestionJobs` | DOCUMENTATION, DATA_PERIMETER | [IngestionJob](#ingestionjob) |  |
| `ListKnowledgeBaseDocuments` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) |  |
| `ListKnowledgeBases` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) |  |
| `ListPrompts` | DOCUMENTATION, DATA_PERIMETER | [Prompt](#prompt) |  |
| `ListRetrievalInstructionVersions` | DOCUMENTATION | [RetrievalInstruction](#retrievalinstruction) |  |
| `ListRetrievalInstructions` | DOCUMENTATION | [RetrievalInstruction](#retrievalinstruction) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent), [AgentAlias](#agentalias), [Flow](#flow), [FlowAlias](#flowalias), [KnowledgeBase](#knowledgebase), [Prompt](#prompt), [PromptVersion](#promptversion), [RetrievalInstruction](#retrievalinstruction) | [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3), [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1), [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3), [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1), [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11), [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2), [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1), [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2) |
| `ListVpcConfigurations` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4), [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9) |
| `PrepareAgent` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) |  |
| `PrepareFlow` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) |  |
| `PutResourcePolicy` | DOCUMENTATION | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2), [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8) |
| `StartIngestionJob` | DOCUMENTATION, DATA_PERIMETER | [IngestionJob](#ingestionjob) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12) |
| `StopIngestionJob` | DOCUMENTATION | [IngestionJob](#ingestionjob) |  |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent), [AgentAlias](#agentalias), [Flow](#flow), [FlowAlias](#flowalias), [KnowledgeBase](#knowledgebase), [Prompt](#prompt), [PromptVersion](#promptversion), [RetrievalInstruction](#retrievalinstruction) | [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3), [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1), [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3), [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1), [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11), [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2), [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1), [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent), [AgentAlias](#agentalias), [Flow](#flow), [FlowAlias](#flowalias), [KnowledgeBase](#knowledgebase), [Prompt](#prompt), [PromptVersion](#promptversion), [RetrievalInstruction](#retrievalinstruction) | [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3), [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1), [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3), [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1), [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11), [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2), [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1), [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2) |
| `UpdateAgent` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent) | [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1), [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2) |
| `UpdateAgentActionGroup` | DOCUMENTATION, DATA_PERIMETER | [AgentActionGroup](#agentactiongroup) |  |
| `UpdateAgentAlias` | DOCUMENTATION, DATA_PERIMETER | [AgentAlias](#agentalias) |  |
| `UpdateAgentCollaborator` | DOCUMENTATION | [AgentCollaborator](#agentcollaborator) |  |
| `UpdateAgentKnowledgeBase` | DOCUMENTATION, DATA_PERIMETER | [Agent](#agent), [KnowledgeBase](#knowledgebase) |  |
| `UpdateDataSource` | DOCUMENTATION, DATA_PERIMETER | [DataSource](#datasource) | [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1), [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2) |
| `UpdateFlow` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) | [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1), [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2) |
| `UpdateFlowAlias` | DOCUMENTATION, DATA_PERIMETER | [FlowAlias](#flowalias) |  |
| `UpdateKnowledgeBase` | DOCUMENTATION, DATA_PERIMETER | [KnowledgeBase](#knowledgebase) | [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1), [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6), [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10) |
| `UpdatePrompt` | DOCUMENTATION, DATA_PERIMETER | [Prompt](#prompt) | [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1) |
| `UpdateRetrievalInstruction` | DOCUMENTATION | [RetrievalInstruction](#retrievalinstruction) |  |
| `ValidateFlowDefinition` | DOCUMENTATION, DATA_PERIMETER | [Flow](#flow) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (15 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | — |  |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | yes | [Mitigation.BEDROCK-AGENT.AgentAlias.2](#mitigationbedrock-agentagentalias2), [Mitigation.BEDROCK-AGENT.KnowledgeBase.12](#mitigationbedrock-agentknowledgebase12) |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | — |  |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | — |  |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | — |  |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | — |  |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | — |  |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | yes | [Mitigation.BEDROCK-AGENT.KnowledgeBase.9](#mitigationbedrock-agentknowledgebase9) |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | yes | [Mitigation.BEDROCK-AGENT.KnowledgeBase.6](#mitigationbedrock-agentknowledgebase6) |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.BEDROCK-AGENT.2](#mitigationbedrock-agent2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.BEDROCK-AGENT.KnowledgeBase.8](#mitigationbedrock-agentknowledgebase8) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.BEDROCK-AGENT.Agent.2](#mitigationbedrock-agentagent2), [Mitigation.BEDROCK-AGENT.DataSource.1](#mitigationbedrock-agentdatasource1), [Mitigation.BEDROCK-AGENT.Flow.2](#mitigationbedrock-agentflow2), [Mitigation.BEDROCK-AGENT.KnowledgeBase.5](#mitigationbedrock-agentknowledgebase5), [Mitigation.BEDROCK-AGENT.Prompt.1](#mitigationbedrock-agentprompt1), [Mitigation.BEDROCK-AGENT.RetrievalInstruction.1](#mitigationbedrock-agentretrievalinstruction1) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | yes | [Mitigation.BEDROCK-AGENT.KnowledgeBase.7](#mitigationbedrock-agentknowledgebase7) |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | yes | [Mitigation.BEDROCK-AGENT.KnowledgeBase.2](#mitigationbedrock-agentknowledgebase2) |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | yes | [Mitigation.BEDROCK-AGENT.DataSource.2](#mitigationbedrock-agentdatasource2) |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.BEDROCK-AGENT.KnowledgeBase.3](#mitigationbedrock-agentknowledgebase3) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.BEDROCK-AGENT.1](#mitigationbedrock-agent1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.BEDROCK-AGENT.Agent.3](#mitigationbedrock-agentagent3), [Mitigation.BEDROCK-AGENT.AgentAlias.1](#mitigationbedrock-agentagentalias1), [Mitigation.BEDROCK-AGENT.Flow.3](#mitigationbedrock-agentflow3), [Mitigation.BEDROCK-AGENT.FlowAlias.1](#mitigationbedrock-agentflowalias1), [Mitigation.BEDROCK-AGENT.KnowledgeBase.11](#mitigationbedrock-agentknowledgebase11), [Mitigation.BEDROCK-AGENT.Prompt.2](#mitigationbedrock-agentprompt2), [Mitigation.BEDROCK-AGENT.PromptVersion.1](#mitigationbedrock-agentpromptversion1), [Mitigation.BEDROCK-AGENT.RetrievalInstruction.2](#mitigationbedrock-agentretrievalinstruction2) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.BEDROCK-AGENT.Agent.1](#mitigationbedrock-agentagent1), [Mitigation.BEDROCK-AGENT.Flow.1](#mitigationbedrock-agentflow1), [Mitigation.BEDROCK-AGENT.KnowledgeBase.1](#mitigationbedrock-agentknowledgebase1) |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | — |  |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | yes | [Mitigation.BEDROCK-AGENT.KnowledgeBase.10](#mitigationbedrock-agentknowledgebase10) |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | yes | [Mitigation.BEDROCK-AGENT.KnowledgeBase.4](#mitigationbedrock-agentknowledgebase4) |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery) | [Threat.BEDROCK-AGENT.KnowledgeBase.15](#threatbedrock-agentknowledgebase15), [Threat.BEDROCK-AGENT.KnowledgeBase.17](#threatbedrock-agentknowledgebase17) |
| [Credential Theft](../threat-impacts.md#credential-theft) | [Threat.BEDROCK-AGENT.KnowledgeBase.15](#threatbedrock-agentknowledgebase15), [Threat.BEDROCK-AGENT.KnowledgeBase.17](#threatbedrock-agentknowledgebase17) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.BEDROCK-AGENT.1](#threatbedrock-agent1), [Threat.BEDROCK-AGENT.2](#threatbedrock-agent2), [Threat.BEDROCK-AGENT.Agent.3](#threatbedrock-agentagent3), [Threat.BEDROCK-AGENT.Agent.4](#threatbedrock-agentagent4), [Threat.BEDROCK-AGENT.Agent.5](#threatbedrock-agentagent5), [Threat.BEDROCK-AGENT.Agent.6](#threatbedrock-agentagent6), [Threat.BEDROCK-AGENT.DataSource.1](#threatbedrock-agentdatasource1), [Threat.BEDROCK-AGENT.DataSource.3](#threatbedrock-agentdatasource3), [Threat.BEDROCK-AGENT.Flow.3](#threatbedrock-agentflow3), [Threat.BEDROCK-AGENT.Flow.4](#threatbedrock-agentflow4), [Threat.BEDROCK-AGENT.Flow.5](#threatbedrock-agentflow5), [Threat.BEDROCK-AGENT.Flow.6](#threatbedrock-agentflow6), [Threat.BEDROCK-AGENT.KnowledgeBase.5](#threatbedrock-agentknowledgebase5), [Threat.BEDROCK-AGENT.KnowledgeBase.6](#threatbedrock-agentknowledgebase6), [Threat.BEDROCK-AGENT.KnowledgeBase.7](#threatbedrock-agentknowledgebase7), [Threat.BEDROCK-AGENT.KnowledgeBase.10](#threatbedrock-agentknowledgebase10), [Threat.BEDROCK-AGENT.KnowledgeBase.12](#threatbedrock-agentknowledgebase12), [Threat.BEDROCK-AGENT.KnowledgeBase.14](#threatbedrock-agentknowledgebase14), [Threat.BEDROCK-AGENT.KnowledgeBase.15](#threatbedrock-agentknowledgebase15), [Threat.BEDROCK-AGENT.KnowledgeBase.17](#threatbedrock-agentknowledgebase17), [Threat.BEDROCK-AGENT.Prompt.3](#threatbedrock-agentprompt3), [Threat.BEDROCK-AGENT.Prompt.4](#threatbedrock-agentprompt4), [Threat.BEDROCK-AGENT.Prompt.5](#threatbedrock-agentprompt5), [Threat.BEDROCK-AGENT.RetrievalInstruction.3](#threatbedrock-agentretrievalinstruction3), [Threat.BEDROCK-AGENT.RetrievalInstruction.4](#threatbedrock-agentretrievalinstruction4), [Threat.BEDROCK-AGENT.RetrievalInstruction.5](#threatbedrock-agentretrievalinstruction5) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.BEDROCK-AGENT.Agent.1](#threatbedrock-agentagent1), [Threat.BEDROCK-AGENT.DataSource.2](#threatbedrock-agentdatasource2), [Threat.BEDROCK-AGENT.Flow.1](#threatbedrock-agentflow1), [Threat.BEDROCK-AGENT.KnowledgeBase.2](#threatbedrock-agentknowledgebase2), [Threat.BEDROCK-AGENT.Prompt.1](#threatbedrock-agentprompt1), [Threat.BEDROCK-AGENT.RetrievalInstruction.1](#threatbedrock-agentretrievalinstruction1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.BEDROCK-AGENT.1](#threatbedrock-agent1), [Threat.BEDROCK-AGENT.2](#threatbedrock-agent2), [Threat.BEDROCK-AGENT.Agent.4](#threatbedrock-agentagent4), [Threat.BEDROCK-AGENT.Agent.5](#threatbedrock-agentagent5), [Threat.BEDROCK-AGENT.Agent.6](#threatbedrock-agentagent6), [Threat.BEDROCK-AGENT.DataSource.1](#threatbedrock-agentdatasource1), [Threat.BEDROCK-AGENT.Flow.4](#threatbedrock-agentflow4), [Threat.BEDROCK-AGENT.Flow.5](#threatbedrock-agentflow5), [Threat.BEDROCK-AGENT.Flow.6](#threatbedrock-agentflow6), [Threat.BEDROCK-AGENT.KnowledgeBase.1](#threatbedrock-agentknowledgebase1), [Threat.BEDROCK-AGENT.KnowledgeBase.6](#threatbedrock-agentknowledgebase6), [Threat.BEDROCK-AGENT.KnowledgeBase.7](#threatbedrock-agentknowledgebase7), [Threat.BEDROCK-AGENT.KnowledgeBase.9](#threatbedrock-agentknowledgebase9), [Threat.BEDROCK-AGENT.KnowledgeBase.10](#threatbedrock-agentknowledgebase10), [Threat.BEDROCK-AGENT.KnowledgeBase.12](#threatbedrock-agentknowledgebase12), [Threat.BEDROCK-AGENT.Prompt.4](#threatbedrock-agentprompt4), [Threat.BEDROCK-AGENT.Prompt.5](#threatbedrock-agentprompt5), [Threat.BEDROCK-AGENT.RetrievalInstruction.4](#threatbedrock-agentretrievalinstruction4), [Threat.BEDROCK-AGENT.RetrievalInstruction.5](#threatbedrock-agentretrievalinstruction5) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.BEDROCK-AGENT.Agent.2](#threatbedrock-agentagent2), [Threat.BEDROCK-AGENT.Agent.3](#threatbedrock-agentagent3), [Threat.BEDROCK-AGENT.AgentAlias.1](#threatbedrock-agentagentalias1), [Threat.BEDROCK-AGENT.AgentAlias.2](#threatbedrock-agentagentalias2), [Threat.BEDROCK-AGENT.AgentAlias.3](#threatbedrock-agentagentalias3), [Threat.BEDROCK-AGENT.DataSource.3](#threatbedrock-agentdatasource3), [Threat.BEDROCK-AGENT.Flow.2](#threatbedrock-agentflow2), [Threat.BEDROCK-AGENT.Flow.3](#threatbedrock-agentflow3), [Threat.BEDROCK-AGENT.FlowAlias.1](#threatbedrock-agentflowalias1), [Threat.BEDROCK-AGENT.KnowledgeBase.1](#threatbedrock-agentknowledgebase1), [Threat.BEDROCK-AGENT.KnowledgeBase.3](#threatbedrock-agentknowledgebase3), [Threat.BEDROCK-AGENT.KnowledgeBase.5](#threatbedrock-agentknowledgebase5), [Threat.BEDROCK-AGENT.KnowledgeBase.9](#threatbedrock-agentknowledgebase9), [Threat.BEDROCK-AGENT.KnowledgeBase.13](#threatbedrock-agentknowledgebase13), [Threat.BEDROCK-AGENT.KnowledgeBase.16](#threatbedrock-agentknowledgebase16), [Threat.BEDROCK-AGENT.Prompt.2](#threatbedrock-agentprompt2), [Threat.BEDROCK-AGENT.Prompt.3](#threatbedrock-agentprompt3), [Threat.BEDROCK-AGENT.PromptVersion.1](#threatbedrock-agentpromptversion1), [Threat.BEDROCK-AGENT.RetrievalInstruction.2](#threatbedrock-agentretrievalinstruction2), [Threat.BEDROCK-AGENT.RetrievalInstruction.3](#threatbedrock-agentretrievalinstruction3) |
| [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Threat.BEDROCK-AGENT.KnowledgeBase.8](#threatbedrock-agentknowledgebase8) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.BEDROCK-AGENT.Agent.1](#threatbedrock-agentagent1), [Threat.BEDROCK-AGENT.Flow.1](#threatbedrock-agentflow1), [Threat.BEDROCK-AGENT.KnowledgeBase.2](#threatbedrock-agentknowledgebase2), [Threat.BEDROCK-AGENT.Prompt.1](#threatbedrock-agentprompt1), [Threat.BEDROCK-AGENT.RetrievalInstruction.1](#threatbedrock-agentretrievalinstruction1) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.BEDROCK-AGENT.Agent.5](#threatbedrock-agentagent5), [Threat.BEDROCK-AGENT.Flow.5](#threatbedrock-agentflow5), [Threat.BEDROCK-AGENT.KnowledgeBase.4](#threatbedrock-agentknowledgebase4), [Threat.BEDROCK-AGENT.KnowledgeBase.9](#threatbedrock-agentknowledgebase9), [Threat.BEDROCK-AGENT.KnowledgeBase.10](#threatbedrock-agentknowledgebase10), [Threat.BEDROCK-AGENT.KnowledgeBase.11](#threatbedrock-agentknowledgebase11), [Threat.BEDROCK-AGENT.KnowledgeBase.12](#threatbedrock-agentknowledgebase12), [Threat.BEDROCK-AGENT.KnowledgeBase.14](#threatbedrock-agentknowledgebase14) |
| [Resource Hijacking](../threat-impacts.md#resource-hijacking) | [Threat.BEDROCK-AGENT.Agent.5](#threatbedrock-agentagent5) |
