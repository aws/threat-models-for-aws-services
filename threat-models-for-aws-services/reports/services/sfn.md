# AWS Step Functions (sfn) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

AWS Step Functions is a serverless orchestration service for coordinating distributed applications, microservices, and automated processes as visual workflows. You define each workflow as a series of event-driven steps using a JSON-based language, or build it visually with a drag-and-drop designer.

18 threats and 11 mitigations across 6 resource types and 37 API operations. 7 of 38 mitigation goals are covered, implemented by 31 implementations.

Source service model: [sfn](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/sfn/service/2016-11-23/sfn-2016-11-23.json)

---

## Threat Summary

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.Activity.1](#threatsfnactivity1) | IAM principal, with IAM permissions to create an AWS Step Functions activity, can encrypt the activity's task inputs with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.SFN.Activity.1](#mitigationsfnactivity1) |
| [Threat.SFN.StateMachine.2](#threatsfnstatemachine2) | IAM principal, with IAM permissions to create or modify an AWS Step Functions state machine, can encrypt the state machine definition and execution history with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3) |

### [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.StateMachine.7](#threatsfnstatemachine7) | IAM principal, with IAM permissions to use an AWS Step Functions state machine, can start executions of the state machine without a record of execution events being persisted by execution history logging to CloudWatch Logs. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.1](#threatsfn1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS Step Functions service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SFN.2](#mitigationsfn2) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.State.2](#threatsfnstate2) | Untrusted IAM principal, that has been granted access to my AWS Step Functions state's IAM execution role through its trust policy, can assume my execution role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.SFN.State.1](#mitigationsfnstate1) |
| [Threat.SFN.StateMachine.6](#threatsfnstatemachine6) | Untrusted IAM principal, that has been granted access to my AWS Step Functions state machine's IAM execution role through its trust policy, can assume my execution role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.Activity.3](#threatsfnactivity3) | IAM principal, with IAM permissions to create an AWS Step Functions activity, can encrypt its task inputs with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SFN.Activity.1](#mitigationsfnactivity1) |
| [Threat.SFN.StateMachine.4](#threatsfnstatemachine4) | IAM principal, with IAM permissions to create or modify an AWS Step Functions state machine, can encrypt its definition and execution history with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3) |

### [Logging disablement](../potential-threats.md#logging-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.StateMachine.9](#threatsfnstatemachine9) | IAM principal, with IAM permissions to modify an AWS Step Functions state machine, can disable execution history logging to CloudWatch Logs for the state machine. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1) |

### [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.State.1](#threatsfnstate1) | My IAM principal, with IAM permissions to configure my AWS Step Functions state, can configure my state to use an untrusted HTTPS endpoint or Amazon API Gateway API to send task requests carrying data from the state input and, for an HTTP Task, the credentials of an Amazon EventBridge connection, and to receive the responses as the state output. | [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SFN.State.2](#mitigationsfnstate2) |
| [Threat.SFN.StateMachine.1](#threatsfnstatemachine1) | My IAM principal, with IAM permissions to configure my AWS Step Functions state machine, can configure my state machine to use an untrusted HTTPS endpoint or Amazon API Gateway API to send task requests carrying workflow state data and, for an HTTP Task, the credentials of an Amazon EventBridge connection, and to receive the responses as task output. | [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.Activity.2](#threatsfnactivity2) | IAM principal, with IAM permissions to create or modify an AWS Step Functions activity, can configure the activity without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SFN.Activity.2](#mitigationsfnactivity2) |
| [Threat.SFN.StateMachine.3](#threatsfnstatemachine3) | IAM principal, with IAM permissions to create or modify an AWS Step Functions state machine, can configure the state machine without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.2](#threatsfn2) | IAM principal, with IAM permissions on untrusted AWS Step Functions resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SFN.1](#mitigationsfn1) |

### [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.Activity.5](#threatsfnactivity5) | IAM principal, with unintended IAM permissions to read task inputs from an AWS Step Functions activity that has been encrypted with an AWS owned KMS key, can read task inputs in the activity. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SFN.Activity.1](#mitigationsfnactivity1) |
| [Threat.SFN.StateMachine.8](#threatsfnstatemachine8) | IAM principal, with unintended IAM permissions to read the definition from an AWS Step Functions state machine that has been encrypted with an AWS owned KMS key, can read the definition in the state machine. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SFN.Activity.4](#threatsfnactivity4) | IAM principal, with unintended IAM permissions to read task inputs from an AWS Step Functions activity that does not use a KMS customer managed key for encryption at rest, can read task inputs in the activity. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SFN.Activity.1](#mitigationsfnactivity1) |
| [Threat.SFN.StateMachine.5](#threatsfnstatemachine5) | IAM principal, with unintended IAM permissions to read the definition from an AWS Step Functions state machine that does not use a KMS customer managed key for encryption at rest, can read the definition in the state machine. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.SFN.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS Step Functions service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SFN.2](#mitigationsfn2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): AWS Step Functions is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make AWS Step Functions API calls with its own credentials. That access enables transfer of data from your VPC to AWS Step Functions state machines in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:GetActivityTask` | `$.activityArn` |
| `sfn:GetExecutionHistory` | `$.executionArn` |
| `sfn:SendTaskSuccess` | `$.output` |
| `sfn:StartExecution` | `$.input`, `$.stateMachineArn` |
| `sfn:StartSyncExecution` | `$.input`, `$.stateMachineArn` |

### Threat.SFN.2

IAM principal, with IAM permissions on untrusted AWS Step Functions resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SFN.1](#mitigationsfn1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): AWS Step Functions API calls from your VPCs can target state machines and activities in another account. Using that account's credentials, an IAM principal on your network can send your data to those state machines or pull tasks from those activities.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:GetActivityTask` | `$.activityArn` |
| `sfn:StartExecution` | `$.input`, `$.stateMachineArn` |
| `sfn:StartSyncExecution` | `$.input`, `$.stateMachineArn` |

### Threat.SFN.Activity.1

IAM principal, with IAM permissions to create an AWS Step Functions activity, can encrypt the activity's task inputs with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your AWS Step Functions activity chooses the KMS key that encrypts the activity's task inputs by setting `$.encryptionConfiguration.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those task inputs unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:CreateActivity` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.SFN.Activity.2

IAM principal, with IAM permissions to create or modify an AWS Step Functions activity, can configure the activity without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SFN.Activity.2](#mitigationsfnactivity2)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS Step Functions activity can omit the required tags, or remove them later through `UntagResource`. An activity left without those tags still hands tasks to your workers and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |
| `sfn:CreateActivity` | `$.tags[*].key` |
| `sfn:UntagResource` | `$.tagKeys[*]` |

### Threat.SFN.Activity.3

IAM principal, with IAM permissions to create an AWS Step Functions activity, can encrypt its task inputs with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your AWS Step Functions activity chooses whether the AWS owned key protects its task inputs at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:CreateActivity` | `$.encryptionConfiguration.kmsKeyId`, `$.encryptionConfiguration.type` |

### Threat.SFN.Activity.4

IAM principal, with unintended IAM permissions to read task inputs from an AWS Step Functions activity that does not use a KMS customer managed key for encryption at rest, can read task inputs in the activity.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1119](https://attack.mitre.org/techniques/T1119/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your activity's task inputs are encrypted under AWS owned keys that you cannot audit, disable, or control with a key policy. An IAM principal holding the permission to call `GetActivityTask` on your activity can read those task inputs in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:CreateActivity` | `$.encryptionConfiguration.kmsKeyId`, `$.encryptionConfiguration.type` |
| `sfn:GetActivityTask` | `$.activityArn` |

### Threat.SFN.Activity.5

IAM principal, with unintended IAM permissions to read task inputs from an AWS Step Functions activity that has been encrypted with an AWS owned KMS key, can read task inputs in the activity.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your AWS Step Functions activity's task inputs are encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve them in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:GetActivityTask` | `$.activityArn` |

### Threat.SFN.State.1

My IAM principal, with IAM permissions to configure my AWS Step Functions state, can configure my state to use an untrusted HTTPS endpoint or Amazon API Gateway API to send task requests carrying data from the state input and, for an HTTP Task, the credentials of an Amazon EventBridge connection, and to receive the responses as the state output.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SFN.State.2](#mitigationsfnstate2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1528](https://attack.mitre.org/techniques/T1528/), [T1555.006](https://attack.mitre.org/techniques/T1555/006/)

**Scoping** (for [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)): An IAM principal that calls `TestState` can set the `ApiEndpoint` of an HTTP Task or Amazon API Gateway task in `$.definition` to an HTTPS endpoint outside your organization or outside AWS. Step Functions sends that endpoint a request carrying data from your state input and, for an HTTP Task, the credentials of an Amazon EventBridge connection, then returns the response as the state output.

**Data perimeter:** `TestState` allows you to specify an HTTPS endpoint as the `ApiEndpoint` value in the `definition` request parameter. Because the subsequent requests against the HTTPS endpoint are not governed by IAM, they are not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:TestState` | `$.definition` |

### Threat.SFN.State.2

Untrusted IAM principal, that has been granted access to my AWS Step Functions state's IAM execution role through its trust policy, can assume my execution role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.SFN.State.1](#mitigationsfnstate1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): The caller of `TestState` designates an IAM execution role for the tested state through `$.roleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as calling the AWS services the tested state uses.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:TestState` | `$.roleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.SFN.StateMachine.1

My IAM principal, with IAM permissions to configure my AWS Step Functions state machine, can configure my state machine to use an untrusted HTTPS endpoint or Amazon API Gateway API to send task requests carrying workflow state data and, for an HTTP Task, the credentials of an Amazon EventBridge connection, and to receive the responses as task output.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1119](https://attack.mitre.org/techniques/T1119/), [T1528](https://attack.mitre.org/techniques/T1528/), [T1555.006](https://attack.mitre.org/techniques/T1555/006/)

**Scoping** (for [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)): An IAM principal that creates or modifies your AWS Step Functions state machine can set the `ApiEndpoint` of an HTTP Task or Amazon API Gateway task in `$.definition` to an HTTPS endpoint outside your organization or outside AWS. During executions, Step Functions sends that endpoint requests carrying workflow state data and, for an HTTP Task, the credentials of an Amazon EventBridge connection, then returns the responses to the workflow.

**Data perimeter:** `CreateStateMachine` allows you to specify an HTTPS endpoint as the `ApiEndpoint` value in the `definition` request parameter. Because the subsequent requests against the HTTPS endpoint are not governed by IAM, they are not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Data perimeter:** `UpdateStateMachine` allows you to specify an HTTPS endpoint as the `ApiEndpoint` value in the `definition` request parameter. Because the subsequent requests against the HTTPS endpoint are not governed by IAM, they are not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.definition` |
| `sfn:UpdateStateMachine` | `$.definition` |

### Threat.SFN.StateMachine.2

IAM principal, with IAM permissions to create or modify an AWS Step Functions state machine, can encrypt the state machine definition and execution history with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your state machine chooses the KMS key that encrypts its definition and execution history by setting `$.encryptionConfiguration.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.encryptionConfiguration.kmsKeyId` |
| `sfn:UpdateStateMachine` | `$.encryptionConfiguration.kmsKeyId` |

### Threat.SFN.StateMachine.3

IAM principal, with IAM permissions to create or modify an AWS Step Functions state machine, can configure the state machine without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS Step Functions state machine can omit the required tags, or remove them through `UntagResource`. A state machine left without those tags still runs executions and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |
| `sfn:CreateStateMachine` | `$.tags[*].key` |
| `sfn:UntagResource` | `$.tagKeys[*]` |

### Threat.SFN.StateMachine.4

IAM principal, with IAM permissions to create or modify an AWS Step Functions state machine, can encrypt its definition and execution history with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your AWS Step Functions state machine chooses whether the AWS owned key protects its definition and execution history at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.encryptionConfiguration.kmsKeyId`, `$.encryptionConfiguration.type` |
| `sfn:UpdateStateMachine` | `$.encryptionConfiguration.kmsKeyId`, `$.encryptionConfiguration.type` |

### Threat.SFN.StateMachine.5

IAM principal, with unintended IAM permissions to read the definition from an AWS Step Functions state machine that does not use a KMS customer managed key for encryption at rest, can read the definition in the state machine.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your state machine's definition is encrypted under AWS owned keys that you cannot audit, disable, or govern with a key policy. An IAM principal holding the permission to call `DescribeStateMachine` can read the definition in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.encryptionConfiguration.kmsKeyId`, `$.encryptionConfiguration.type` |
| `sfn:DescribeStateMachine` | `$.includedData`, `$.stateMachineArn` |
| `sfn:UpdateStateMachine` | `$.encryptionConfiguration.kmsKeyId`, `$.encryptionConfiguration.type` |

### Threat.SFN.StateMachine.6

Untrusted IAM principal, that has been granted access to my AWS Step Functions state machine's IAM execution role through its trust policy, can assume my execution role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your AWS Step Functions state machine designates an IAM execution role through `$.roleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as calling the services your state machine orchestrates.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.roleArn` |
| `sfn:UpdateStateMachine` | `$.roleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.SFN.StateMachine.7

IAM principal, with IAM permissions to use an AWS Step Functions state machine, can start executions of the state machine without a record of execution events being persisted by execution history logging to CloudWatch Logs.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When execution history logging is not configured on your state machine, no execution history events are written by execution history logging to CloudWatch Logs. An IAM principal with permissions to use the state machine can start its executions, leaving no record of those executions persisted by execution history logging.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:StartExecution` | `$.input`, `$.stateMachineArn` |
| `sfn:StartSyncExecution` | `$.input`, `$.stateMachineArn` |

### Threat.SFN.StateMachine.8

IAM principal, with unintended IAM permissions to read the definition from an AWS Step Functions state machine that has been encrypted with an AWS owned KMS key, can read the definition in the state machine.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3)

**Frameworks:** MITRE ATT&CK [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Unauthorized data access through AWS owned KMS key](../potential-threats.md#unauthorized-data-access-through-aws-owned-kms-key)): By default, your AWS Step Functions state machine's definition is encrypted at rest with an AWS owned key. That key type gives you no key policy to govern, no audit record of key use, and no control over the key lifecycle, so an IAM principal granted broader permissions than intended can retrieve it in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:DescribeStateMachine` | `$.includedData`, `$.stateMachineArn` |

### Threat.SFN.StateMachine.9

IAM principal, with IAM permissions to modify an AWS Step Functions state machine, can disable execution history logging to CloudWatch Logs for the state machine.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your AWS Step Functions state machine can set `$.loggingConfiguration.level` to `OFF` through `UpdateStateMachine`. That change stops the opt-in execution history events from reaching CloudWatch Logs while later executions continue to run.

**Request parameters**

| Operation | Parameters |
|---|---|
| `sfn:PublishStateMachineVersion` | *(any parameter)* |
| `sfn:UpdateStateMachine` | `$.loggingConfiguration.level`, `$.publish` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.SFN.1

AWS Step Functions service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.SFN.2](#threatsfn2)

**Implemented by:** [Implementation.SFN.1](#implementationsfn1), [Implementation.SFN.2](#implementationsfn2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): AWS Step Functions API calls from your VPCs can target state machines, executions, and activities in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.SFN.2

AWS Step Functions service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.SFN.1](#threatsfn1)

**Implemented by:** [Implementation.SFN.3](#implementationsfn3), [Implementation.SFN.4](#implementationsfn4)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): AWS Step Functions API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.SFN.Activity.1

An AWS Step Functions activity should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.SFN.Activity.1](#threatsfnactivity1), [Threat.SFN.Activity.3](#threatsfnactivity3), [Threat.SFN.Activity.4](#threatsfnactivity4), [Threat.SFN.Activity.5](#threatsfnactivity5)

**Implemented by:** [Implementation.SFN.Activity.1](#implementationsfnactivity1), [Implementation.SFN.Activity.2](#implementationsfnactivity2), [Implementation.SFN.Activity.3](#implementationsfnactivity3)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): The task inputs of an AWS Step Functions activity are encrypted with an AWS owned key by default. When you create the activity, the `$.encryptionConfiguration.kmsKeyId` request parameter identifies a symmetric customer managed AWS KMS key that adds a second layer of encryption. Using a customer managed key gives you control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `sfn:CreateActivity` | `$.encryptionConfiguration.kmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sfn:DescribeActivity` | `$.activityArn` |

### Mitigation.SFN.Activity.2

An AWS Step Functions activity should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.SFN.Activity.2](#threatsfnactivity2)

**Implemented by:** [Implementation.SFN.Activity.4](#implementationsfnactivity4), [Implementation.SFN.Activity.5](#implementationsfnactivity5), [Implementation.SFN.Activity.6](#implementationsfnactivity6)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your AWS Step Functions activity through `$.tags[*].key`, the tag keys of a list of key-value pairs, on `CreateActivity`, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each activity supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `sfn:CreateActivity` | `$.tags[*].key` |
| `sfn:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sfn:ListTagsForResource` | `$.resourceArn` |

### Mitigation.SFN.State.1

An AWS Step Functions state's execution role should be assumed only by AWS Step Functions acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.SFN.State.2](#threatsfnstate2)

**Implemented by:** [Implementation.SFN.State.1](#implementationsfnstate1), [Implementation.SFN.State.2](#implementationsfnstate2)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): The `$.roleArn` request parameter on `TestState` passes the execution role used for that test, and the role's trust policy specifies which principals can assume it. Allowing only AWS Step Functions, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `sfn:TestState` | `$.roleArn` |

### Mitigation.SFN.State.2

An AWS Step Functions state should only be configured with a trusted HTTPS endpoint or Amazon API Gateway API

**Goal:** [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)

**Addresses:** [Threat.SFN.State.1](#threatsfnstate1)

**Implemented by:** [Implementation.SFN.State.3](#implementationsfnstate3)

**Scoping** (for [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)): An AWS Step Functions state sets its HTTP Task and API Gateway task endpoints through `$.definition`, which can name HTTPS endpoints or Amazon API Gateway APIs in another account or outside AWS. Restricting the HTTP Task and API Gateway task endpoints helps keep the state data Step Functions sends flowing only to trusted targets.

**Configure via**

| Operation | Parameters |
|---|---|
| `sfn:TestState` | `$.definition` |

### Mitigation.SFN.StateMachine.1

An AWS Step Functions state machine should be configured to send execution history logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.SFN.StateMachine.7](#threatsfnstatemachine7), [Threat.SFN.StateMachine.9](#threatsfnstatemachine9)

**Implemented by:** [Implementation.SFN.StateMachine.1](#implementationsfnstatemachine1), [Implementation.SFN.StateMachine.2](#implementationsfnstatemachine2), [Implementation.SFN.StateMachine.3](#implementationsfnstatemachine3), [ManagedControl.SFN.StateMachine.1](#managedcontrolsfnstatemachine1), [ManagedControl.SFN.StateMachine.2](#managedcontrolsfnstatemachine2)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): Your state machine delivers execution history logs only when its logging configuration, off by default, sets a level: all events, errors only, or fatal errors only. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.loggingConfiguration.destinations[*].cloudWatchLogsLogGroup.logGroupArn`, `$.loggingConfiguration.level` |
| `sfn:UpdateStateMachine` | `$.loggingConfiguration.destinations[*].cloudWatchLogsLogGroup.logGroupArn`, `$.loggingConfiguration.level` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sfn:DescribeStateMachine` | `$.stateMachineArn` |

### Mitigation.SFN.StateMachine.2

An AWS Step Functions state machine's execution role should be assumed only by AWS Step Functions acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.SFN.StateMachine.6](#threatsfnstatemachine6)

**Implemented by:** [Implementation.SFN.StateMachine.4](#implementationsfnstatemachine4), [Implementation.SFN.StateMachine.5](#implementationsfnstatemachine5), [Implementation.SFN.StateMachine.6](#implementationsfnstatemachine6), [Implementation.SFN.StateMachine.7](#implementationsfnstatemachine7)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): Your state machine binds its IAM execution role through the `$.roleArn` request parameter on `CreateStateMachine` or `UpdateStateMachine`, and the role's trust policy specifies which principals can assume it. Allowing only AWS Step Functions, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.roleArn` |
| `sfn:UpdateStateMachine` | `$.roleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sfn:DescribeStateMachine` | `$.stateMachineArn` |

### Mitigation.SFN.StateMachine.3

An AWS Step Functions state machine should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.SFN.StateMachine.2](#threatsfnstatemachine2), [Threat.SFN.StateMachine.4](#threatsfnstatemachine4), [Threat.SFN.StateMachine.5](#threatsfnstatemachine5), [Threat.SFN.StateMachine.8](#threatsfnstatemachine8)

**Implemented by:** [Implementation.SFN.StateMachine.8](#implementationsfnstatemachine8), [Implementation.SFN.StateMachine.9](#implementationsfnstatemachine9)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Your state machine's definition and execution history are encrypted with an AWS owned key by default. AWS Step Functions supports a second layer of server-side encryption of that data with an AWS KMS customer managed key. Using a customer managed key gives you control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.encryptionConfiguration.kmsKeyId` |
| `sfn:UpdateStateMachine` | `$.encryptionConfiguration.kmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sfn:DescribeStateMachine` | `$.stateMachineArn` |

### Mitigation.SFN.StateMachine.4

An AWS Step Functions state machine should only be configured with a trusted HTTPS endpoint or Amazon API Gateway API

**Goal:** [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)

**Addresses:** [Threat.SFN.StateMachine.1](#threatsfnstatemachine1)

**Implemented by:** [Implementation.SFN.StateMachine.10](#implementationsfnstatemachine10), [Implementation.SFN.StateMachine.11](#implementationsfnstatemachine11), [Implementation.SFN.StateMachine.12](#implementationsfnstatemachine12)

**Scoping** (for [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)): An AWS Step Functions state machine sets its HTTP Task and API Gateway task endpoints through `$.definition`, which can name HTTPS endpoints or Amazon API Gateway APIs in another account or outside AWS. Restricting the HTTP Task and API Gateway task endpoints helps keep the state data Step Functions sends flowing only to trusted targets.

**Configure via**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.definition` |
| `sfn:UpdateStateMachine` | `$.definition` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sfn:DescribeStateMachine` | `$.stateMachineArn` |

### Mitigation.SFN.StateMachine.5

An AWS Step Functions state machine should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.SFN.StateMachine.3](#threatsfnstatemachine3)

**Implemented by:** [Implementation.SFN.StateMachine.13](#implementationsfnstatemachine13), [Implementation.SFN.StateMachine.14](#implementationsfnstatemachine14), [Implementation.SFN.StateMachine.15](#implementationsfnstatemachine15), [ManagedControl.SFN.StateMachine.3](#managedcontrolsfnstatemachine3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an AWS Step Functions state machine through `$.tags[*].key`, the tag keys of a list of key-value pairs, when you call `CreateStateMachine` or `TagResource`. Owner and purpose tags help track ownership and the business function each state machine supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `sfn:CreateStateMachine` | `$.tags[*].key` |
| `sfn:TagResource` | `$.tags[*].key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `sfn:ListTagsForResource` | `$.resourceArn` |

---

## Implementations

### Implementation.SFN.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.SFN.1](#mitigationsfn1)

**Scoping** (for [Mitigation.SFN.1](#mitigationsfn1)): This implementation guidance recommends using your VPC endpoint policy to govern AWS Step Functions API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to AWS Step Functions resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.SFN.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `sfn:GetActivityTask`
- `sfn:StartExecution`
- `sfn:StartSyncExecution`

**Implements:** [Mitigation.SFN.1](#mitigationsfn1)

**Scoping** (for [Mitigation.SFN.1](#mitigationsfn1)): This implementation guidance recommends recording AWS Step Functions API calls made through your VPC endpoints, which are logged with an `eventSource` of `states.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.SFN.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.SFN.2](#mitigationsfn2)

**Scoping** (for [Mitigation.SFN.2](#mitigationsfn2)): This implementation guidance recommends governing AWS Step Functions API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making AWS Step Functions API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.SFN.4

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `sfn:GetActivityTask`
- `sfn:GetExecutionHistory`
- `sfn:SendTaskSuccess`
- `sfn:StartExecution`
- `sfn:StartSyncExecution`

**Implements:** [Mitigation.SFN.2](#mitigationsfn2)

**Scoping** (for [Mitigation.SFN.2](#mitigationsfn2)): This implementation guidance recommends recording AWS Step Functions API calls made through your VPC endpoints, which are logged with an `eventSource` of `states.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.SFN.Activity.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::StepFunctions::Activity`: `$.EncryptionConfiguration.Type`, `$.EncryptionConfiguration.KmsKeyId`

**Implements:** [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)

**Scoping** (for [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)): This implementation guidance recommends validating `$.EncryptionConfiguration.KmsKeyId`, the KMS key that encrypts your activity's task inputs, and `$.EncryptionConfiguration.Type`, the encryption option, set to `CUSTOMER_MANAGED_KMS_KEY`, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an AWS Step Functions activity from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.SFN.Activity.2

*CloudTrail data event — Detective*

Monitors the API calls below in CloudTrail.

- `sfn:GetActivityTask` — `$.activityArn`

**Implements:** [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)

**Scoping** (for [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)): This implementation guidance recommends recording `GetActivityTask` calls against your AWS Step Functions activity, along with the identity that made each call. Recording those calls helps you detect and investigate authorized-but-unexpected access to the data protected by your customer managed key.

**Reference:** Enforcing a customer managed key governs which key protects the data. It does not record which permitted principals read that data. The data events this guide monitors record the calls it names. CloudTrail does not log data events by default, and they are high volume. To scope log volume and cost, add advanced event selectors to the trail or event data store. Filter `resources.ARN` to the governed resources, using `Equals` for exact ARNs or `StartsWith` for a naming prefix. Filter `eventName` to the operations this guide monitors. A `readOnly` filter selects by CloudTrail's read or write classification, not by this guide's operation set, so do not rely on it alone. A trail or event data store accepts at most 500 values across all advanced event selector conditions.
- [Filtering data events by using advanced event selectors](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/filtering-data-events.html)
- [Logging data events](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/logging-data-events-with-cloudtrail.html)
- [Quotas in AWS CloudTrail](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/WhatIsCloudTrail-Limits.html)

### Implementation.SFN.Activity.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `sfn:ListActivities`; check `$.activities[*].activityArn`
2. Call `sfn:DescribeActivity` with `$.activityArn`; check `$.encryptionConfiguration.type`, `$.encryptionConfiguration.kmsKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)

**Scoping** (for [Mitigation.SFN.Activity.1](#mitigationsfnactivity1)): This implementation guidance recommends reading `$.encryptionConfiguration.type`, the encryption type, and `$.encryptionConfiguration.kmsKeyId`, the key that encrypts the activity's task inputs, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging activities whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.SFN.Activity.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::StepFunctions::Activity`: `$.Tags[*].Key`

**Implements:** [Mitigation.SFN.Activity.2](#mitigationsfnactivity2)

**Scoping** (for [Mitigation.SFN.Activity.2](#mitigationsfnactivity2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an AWS Step Functions activity that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.SFN.Activity.5

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::StepFunctions::Activity`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.SFN.Activity.2](#mitigationsfnactivity2)

**Scoping** (for [Mitigation.SFN.Activity.2](#mitigationsfnactivity2)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Step Functions activity and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Step Functions activity to an accountable owner and the business function it supports.

### Implementation.SFN.Activity.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `states:CreateActivity` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `states:TagResource` | `arn:aws:states:*:*:activity:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `states:UntagResource` | `arn:aws:states:*:*:activity:*` | `aws:TagKeys` |

**Implements:** [Mitigation.SFN.Activity.2](#mitigationsfnactivity2)

**Scoping** (for [Mitigation.SFN.Activity.2](#mitigationsfnactivity2)): This implementation guidance recommends restricting `states:CreateActivity` and `states:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS Step Functions activity without the owner and purpose tag keys, or removing them through `states:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.SFN.State.1

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `states.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.SFN.State.1](#mitigationsfnstate1)

**Scoping** (for [Mitigation.SFN.State.1](#mitigationsfnstate1)): This implementation guidance recommends a trust policy that restricts assumption of your AWS Step Functions state's IAM execution role, `$.roleArn`, to the `states.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS Step Functions from assuming the role on behalf of state machines outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SFN.State.2

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.SFN.State.1](#mitigationsfnstate1)

**Scoping** (for [Mitigation.SFN.State.1](#mitigationsfnstate1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your AWS Step Functions state's execution role, `$.roleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.SFN.State.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `states:InvokeHTTPEndpoint` | `*` | `states:HTTPEndpoint` |

**Implements:** [Mitigation.SFN.State.2](#mitigationsfnstate2)

**Scoping** (for [Mitigation.SFN.State.2](#mitigationsfnstate2)): This implementation guidance recommends restricting `states:InvokeHTTPEndpoint` with the `states:HTTPEndpoint` condition key in a service control policy (SCP). This condition helps prevent an AWS Step Functions state from calling an HTTPS endpoint you have not designated as trusted.

**Data perimeter** (for [Mitigation.SFN.State.2](#mitigationsfnstate2)): An HTTP Task needs the `states:InvokeHTTPEndpoint` permission to call its HTTPS endpoint. Restricting this permission with the `states:HTTPEndpoint` condition key in a service control policy (SCP) helps prevent requests to endpoints you do not trust. This service-specific control extends your resource perimeter to non-AWS HTTPS endpoints. It helps your identities access only trusted resources.
- [Example SCP: restrict untrusted endpoints (data perimeter policy examples)](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_untrusted_endpoints_scp.json)

### Implementation.SFN.StateMachine.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::StepFunctions::StateMachine`: `$.LoggingConfiguration.Level`, `$.LoggingConfiguration.Destinations[*].CloudWatchLogsLogGroup.LogGroupArn`

**Implements:** [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)

**Scoping** (for [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)): This implementation guidance recommends validating that `$.LoggingConfiguration.Level`, the log level, is `ALL`, `ERROR` or `FATAL` and that `$.LoggingConfiguration.Destinations[*].CloudWatchLogsLogGroup.LogGroupArn`, the destination log group ARN, is set before provisioning. That check helps prevent an AWS Step Functions state machine from being provisioned without configured execution history logging to CloudWatch Logs, which helps you detect failed, aborted or timed-out executions.

### Implementation.SFN.StateMachine.2

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`
- `sfn:CreateStateMachine` — `$.loggingConfiguration.destinations[*].cloudWatchLogsLogGroup.logGroupArn`, `$.loggingConfiguration.level`
- `sfn:PublishStateMachineVersion`
- `sfn:UpdateStateMachine` — `$.loggingConfiguration.destinations[*].cloudWatchLogsLogGroup.logGroupArn`, `$.loggingConfiguration.level`, `$.publish`

**Implements:** [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)

**Scoping** (for [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)): This implementation guidance recommends recording `UpdateStateMachine` calls that set `$.loggingConfiguration.level`, the state machine's log level, or `$.loggingConfiguration.destinations[*].cloudWatchLogsLogGroup.logGroupArn`, the destination log group. Recording these calls alongside CloudWatch Logs `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` calls on the destination log group helps you detect changes that disable or weaken execution history logging or erase its log records. Recording `CreateStateMachine` as well lets you detect a state machine created without this logging.

### Implementation.SFN.StateMachine.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `sfn:ListStateMachines`; check `$.stateMachines[*].stateMachineArn`
2. Call `sfn:ListStateMachineVersions` with `$.stateMachineArn`; check `$.stateMachineVersions[*].stateMachineVersionArn`
3. Call `sfn:DescribeStateMachine` with `$.stateMachineArn`, `$.includedData` = `METADATA_ONLY`; check `$.loggingConfiguration.level`, `$.loggingConfiguration.destinations[*].cloudWatchLogsLogGroup.logGroupArn`

**Implements:** [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)

**Scoping** (for [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)): This implementation guidance recommends reading `$.loggingConfiguration.level`, the log level that selects which execution history events are logged, and `$.loggingConfiguration.destinations[*].cloudWatchLogsLogGroup.logGroupArn`, the CloudWatch Logs log group that receives them, as each state machine and each published version reports them. Flagging state machines that do not have logging enabled, or that log below the minimum level or outside the log groups you specify, helps you detect gaps in execution history logging to CloudWatch Logs.

### Implementation.SFN.StateMachine.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::StepFunctions::StateMachine`: `$.RoleArn`

**Implements:** [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2)

**Scoping** (for [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2)): This implementation guidance recommends validating the trust policy of `$.RoleArn`, your state machine's execution role, including source conditions on service principals, before provisioning. This helps prevent the state machine from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SFN.StateMachine.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `sfn:ListStateMachines`; check `$.stateMachines[*].stateMachineArn`
2. Call `sfn:ListStateMachineVersions` with `$.stateMachineArn`; check `$.stateMachineVersions[*].stateMachineVersionArn`
3. Call `sfn:DescribeStateMachine` with `$.stateMachineArn`, `$.includedData` = `METADATA_ONLY`; check `$.roleArn`
4. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
5. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
7. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2)

**Scoping** (for [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2)): This implementation guidance recommends reading `$.roleArn`, your state machine's execution role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SFN.StateMachine.6

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `states.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2)

**Scoping** (for [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2)): This implementation guidance recommends a trust policy that restricts assumption of your AWS Step Functions state machine's IAM execution role, `$.roleArn`, to the `states.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS Step Functions from assuming the role on behalf of state machines outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SFN.StateMachine.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2)

**Scoping** (for [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your state machine's execution role, `$.roleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.SFN.StateMachine.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::StepFunctions::StateMachine`: `$.EncryptionConfiguration.Type`, `$.EncryptionConfiguration.KmsKeyId`

**Implements:** [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3)

**Scoping** (for [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3)): This implementation guidance recommends validating `$.EncryptionConfiguration.KmsKeyId`, the KMS key that encrypts your state machine's definition and execution history, and `$.EncryptionConfiguration.Type`, the encryption option, set to `CUSTOMER_MANAGED_KMS_KEY` before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a Step Functions state machine from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.SFN.StateMachine.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `sfn:ListStateMachines`; check `$.stateMachines[*].stateMachineArn`
2. Call `sfn:ListStateMachineVersions` with `$.stateMachineArn`; check `$.stateMachineVersions[*].stateMachineVersionArn`
3. Call `sfn:DescribeStateMachine` with `$.stateMachineArn`, `$.includedData` = `METADATA_ONLY`; check `$.encryptionConfiguration.type`, `$.encryptionConfiguration.kmsKeyId`
4. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3)

**Scoping** (for [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3)): This implementation guidance recommends reading `$.encryptionConfiguration.type`, the encryption type, and `$.encryptionConfiguration.kmsKeyId`, the AWS KMS key that encrypts your state machine's definition and execution history, as each state machine and each published version reports them, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for each key. Flagging state machines whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.SFN.StateMachine.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::StepFunctions::StateMachine`: `$.Definition`, `$.DefinitionString`, `$.DefinitionSubstitutions{key}`, `$.DefinitionS3Location.Bucket`, `$.DefinitionS3Location.Key`, `$.DefinitionS3Location.Version`

**Implements:** [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4)

**Scoping** (for [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4)): This implementation guidance recommends validating `$.Definition` or `$.DefinitionString`, the definition holding each HTTP Task's and API Gateway task's `ApiEndpoint`, `$.DefinitionSubstitutions{key}`, its placeholder values, and `$.DefinitionS3Location.Bucket` and `$.DefinitionS3Location.Key`, the Amazon S3 object the hook reads with `GetObject` when the definition is stored there, before provisioning. That check helps prevent an AWS Step Functions state machine from being provisioned with an HTTPS endpoint URL or Amazon API Gateway API endpoint outside your organization's trust boundary.

**Data perimeter** (for [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4)): Each HTTP Task and API Gateway task in your state machine definition names an HTTPS endpoint that Step Functions calls during an execution. An HTTP Task endpoint can be a third-party API outside AWS. Your template supplies that definition inline through `$.Definition` or `$.DefinitionString`, or from the Amazon S3 object that `$.DefinitionS3Location.Bucket` and `$.DefinitionS3Location.Key` name. `$.DefinitionSubstitutions{key}` can fill the definition's placeholders with endpoint values. Validating these properties before provisioning helps prevent your developers from specifying HTTPS endpoints that do not belong to your organization.
- [AWS::StepFunctions::StateMachine Definition property](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-stepfunctions-statemachine.html#cfn-stepfunctions-statemachine-definition)
- [AWS::StepFunctions::StateMachine DefinitionString property](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-stepfunctions-statemachine.html#cfn-stepfunctions-statemachine-definitionstring)
- [AWS::StepFunctions::StateMachine DefinitionS3Location property](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-stepfunctions-statemachine.html#cfn-stepfunctions-statemachine-definitions3location)
- [AWS::StepFunctions::StateMachine DefinitionSubstitutions property](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-stepfunctions-statemachine.html#cfn-stepfunctions-statemachine-definitionsubstitutions)
- [AWS::StepFunctions::StateMachine resource type reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-stepfunctions-statemachine.html)

### Implementation.SFN.StateMachine.11

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `sfn:ListStateMachines`; check `$.stateMachines[*].stateMachineArn`
2. Call `sfn:ListStateMachineVersions` with `$.stateMachineArn`; check `$.stateMachineVersions[*].stateMachineVersionArn`
3. Call `sfn:DescribeStateMachine` with `$.stateMachineArn`; check `$.definition`

**Implements:** [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4)

**Scoping** (for [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4)): This implementation guidance recommends reading `$.definition`, the Amazon States Language definition whose HTTP Tasks and API Gateway tasks name an endpoint, recorded on each state machine and published version. Flagging an HTTP Task or API Gateway task endpoint you have not designated as trusted helps you detect state data sent to endpoints outside your organization's trust boundary.

### Implementation.SFN.StateMachine.12

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `states:InvokeHTTPEndpoint` | `*` | `states:HTTPEndpoint` |

**Implements:** [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4)

**Scoping** (for [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4)): This implementation guidance recommends restricting `states:InvokeHTTPEndpoint` with the `states:HTTPEndpoint` condition key in a service control policy (SCP). This condition helps prevent a state machine's HTTP Task from calling an HTTPS endpoint you have not designated as trusted.

**Data perimeter** (for [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4)): An HTTP Task needs the `states:InvokeHTTPEndpoint` permission to call its HTTPS endpoint. Restricting this permission with the `states:HTTPEndpoint` condition key in a service control policy (SCP) helps prevent requests to endpoints you do not trust. This service-specific control extends your resource perimeter to non-AWS HTTPS endpoints. It helps your identities access only trusted resources.
- [Data perimeter example SCP that restricts untrusted endpoints](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_untrusted_endpoints_scp.json)

### Implementation.SFN.StateMachine.13

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::StepFunctions::StateMachine`: `$.Tags[*].Key`

**Implements:** [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5)

**Scoping** (for [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent a state machine that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.SFN.StateMachine.14

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::StepFunctions::StateMachine`: `$.tags[*].key`

**Implements:** [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5)

**Scoping** (for [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5)): This implementation guidance recommends reading `$.tags[*].key` on each state machine and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each state machine to an accountable owner and the business function it supports.

### Implementation.SFN.StateMachine.15

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `states:CreateStateMachine` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `states:TagResource` | `arn:aws:states:*:*:stateMachine:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `states:UntagResource` | `arn:aws:states:*:*:stateMachine:*` | `aws:TagKeys` |

**Implements:** [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5)

**Scoping** (for [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5)): This implementation guidance recommends restricting `states:CreateStateMachine` and `states:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a state machine without the owner and purpose tag keys, or removing them through `states:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### ManagedControl.SFN.StateMachine.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if AWS Step Functions machine has logging enabled

**Aliases:** `CONFIG.STEPFUNCTIONS.DT.1`

**Identifier:** `STEP_FUNCTIONS_STATE_MACHINE_LOGGING_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/15ztbhagqqtdfir8jp8m1jkdk`

Checks if AWS Step Functions machine has logging enabled. The rule is NON_COMPLIANT if a state machine does not have logging enabled or the logging configuration is not at the minimum level provided.

**Implements:** [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)

### ManagedControl.SFN.StateMachine.2

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an AWS Step Functions state machine to have logging activated

**Aliases:** `CT.STEPFUNCTIONS.PR.1`

**ARN:** `arn:aws:controlcatalog:::control/df61o7uwv7t62vpg8378iqa1k`

This control checks whether an AWS Step Functions state machine has logging enabled.

**Implements:** [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1)

### ManagedControl.SFN.StateMachine.3

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if AWS Step Functions state machines have tags

**Aliases:** `CONFIG.STEPFUNCTIONS.DT.2`

**Identifier:** `STEPFUNCTIONS_STATE_MACHINE_TAGGED`

**ARN:** `arn:aws:controlcatalog:::control/8fwnlmzviri5g97hctlrlsjyt`

Checks if AWS Step Functions state machines have tags. Optionally, you can specify tag keys. The rule is NON_COMPLIANT if there are no tags or if the specified tag keys are not present. The rule does not check for tags starting with 'aws:'.

**Implements:** [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5)

---

## Appendix

### Resources

#### Activity

*INTEGRATION*

A Step Functions activity lets a workflow hand a task to worker code that you write and host yourself. Workers can run on Amazon EC2, in containers, in Lambda functions, on mobile devices, or anywhere with network access to the service.

- IAM resource ARN: `arn:${Partition}:states:${Region}:${Account}:activity:${ActivityName}`
- CloudFormation: `AWS::StepFunctions::Activity`
- AWS Config: `AWS::StepFunctions::Activity`
- 11 operations, 5 threats, 2 mitigations

#### Execution

*JOB_OR_WORKFLOW*

An execution is a single run of a Step Functions workflow. It receives JSON input, moves through the workflow's defined steps, and returns JSON output or an error. Many executions of the same workflow can run at the same time.

- IAM resource ARNs: `arn:${Partition}:states:${Region}:${Account}:execution:${StateMachineName}:${ExecutionId}`, `arn:${Partition}:states:${Region}:${Account}:express:${StateMachineName}:${ExecutionId}:${ExpressId}`, `arn:${Partition}:states:${Region}:${Account}:execution:${StateMachineName}/${MapRunLabel}:${ExecutionId}`, `arn:${Partition}:states:${Region}:${Account}:express:${StateMachineName}/${MapRunLabel}:${ExecutionId}:${ExpressId}`
- 7 operations, 0 threats, 0 mitigations

#### MapRun

*JOB_OR_WORKFLOW*

A Map Run represents a single run of a Distributed Map state within a Step Functions workflow execution. It groups the child workflow executions that process each item or batch from a dataset, together with the runtime settings that govern them.

- IAM resource ARN: `arn:${Partition}:states:${Region}:${Account}:mapRun:${StateMachineName}/${MapRunLabel}:${MapRunId}`
- CloudFormation: `AWS::StepFunctions::MapRun`
- 3 operations, 0 threats, 0 mitigations

#### State

*JOB_OR_WORKFLOW*

A state is a single step in an AWS Step Functions workflow. Each state receives JSON input, can filter or transform it, and passes output to the next step. Some states do work by calling AWS services or HTTPS endpoints, while others control branching, waiting, and completion.

- 1 operations, 2 threats, 2 mitigations

#### StateMachine

*JOB_OR_WORKFLOW*

A state machine defines a workflow as a series of steps written in a JSON-based language. Each step can call an AWS service, invoke an HTTPS API, make a decision, pause, or run branches in parallel.

- IAM resource ARNs: `arn:${Partition}:states:${Region}:${Account}:stateMachine:${StateMachineName}`, `arn:${Partition}:states:${Region}:${Account}:stateMachine:${StateMachineName}:${StateMachineVersionId}`
- CloudFormation: `AWS::StepFunctions::StateMachine`, `AWS::StepFunctions::StateMachineVersion`
- AWS Config: `AWS::StepFunctions::StateMachine`
- 13 operations, 9 threats, 5 mitigations

#### StateMachineAlias

*CONFIGURATION*

A state machine alias is a named pointer to one or two published versions of the same Step Functions state machine. Applications start workflow runs through the alias, so teams can change which version runs without changing client code.

- IAM resource ARN: `arn:${Partition}:states:${Region}:${Account}:stateMachine:${StateMachineName}:${StateMachineAliasName}`
- CloudFormation: `AWS::StepFunctions::StateMachineAlias`
- 5 operations, 0 threats, 0 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `CreateActivity` | DOCUMENTATION, DATA_PERIMETER | [Activity](#activity) | [Mitigation.SFN.Activity.1](#mitigationsfnactivity1), [Mitigation.SFN.Activity.2](#mitigationsfnactivity2) |
| `CreateStateMachine` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) | [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1), [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2), [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3), [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4), [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5) |
| `CreateStateMachineAlias` | DOCUMENTATION, DATA_PERIMETER | [StateMachineAlias](#statemachinealias) |  |
| `DeleteActivity` | DOCUMENTATION, DATA_PERIMETER | [Activity](#activity) |  |
| `DeleteStateMachine` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) |  |
| `DeleteStateMachineAlias` | DOCUMENTATION, DATA_PERIMETER | [StateMachineAlias](#statemachinealias) |  |
| `DeleteStateMachineVersion` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) |  |
| `DescribeActivity` | DOCUMENTATION, DATA_PERIMETER | [Activity](#activity) | [Mitigation.SFN.Activity.1](#mitigationsfnactivity1) |
| `DescribeExecution` | DOCUMENTATION, DATA_PERIMETER | [Execution](#execution) |  |
| `DescribeMapRun` | DOCUMENTATION, DATA_PERIMETER | [MapRun](#maprun) |  |
| `DescribeStateMachine` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) | [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1), [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2), [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3), [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4) |
| `DescribeStateMachineAlias` | DOCUMENTATION, DATA_PERIMETER | [StateMachineAlias](#statemachinealias) |  |
| `DescribeStateMachineForExecution` | DOCUMENTATION, DATA_PERIMETER | [Execution](#execution) |  |
| `GetActivityTask` | DOCUMENTATION | [Activity](#activity) | [Mitigation.SFN.1](#mitigationsfn1), [Mitigation.SFN.2](#mitigationsfn2), [Mitigation.SFN.Activity.1](#mitigationsfnactivity1) |
| `GetExecutionHistory` | DOCUMENTATION, DATA_PERIMETER | [Execution](#execution) | [Mitigation.SFN.2](#mitigationsfn2) |
| `ListActivities` | DOCUMENTATION, DATA_PERIMETER | [Activity](#activity) |  |
| `ListExecutions` | DOCUMENTATION, DATA_PERIMETER | [Execution](#execution) |  |
| `ListMapRuns` | DOCUMENTATION, DATA_PERIMETER | [MapRun](#maprun) |  |
| `ListStateMachineAliases` | DOCUMENTATION, DATA_PERIMETER | [StateMachineAlias](#statemachinealias) |  |
| `ListStateMachineVersions` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) |  |
| `ListStateMachines` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Activity](#activity), [StateMachine](#statemachine) | [Mitigation.SFN.Activity.2](#mitigationsfnactivity2), [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5) |
| `PublishStateMachineVersion` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) | [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1) |
| `RedriveExecution` | DOCUMENTATION, DATA_PERIMETER | [Execution](#execution) |  |
| `SendTaskFailure` | DOCUMENTATION | [Activity](#activity) |  |
| `SendTaskHeartbeat` | DOCUMENTATION | [Activity](#activity) |  |
| `SendTaskSuccess` | DOCUMENTATION | [Activity](#activity) | [Mitigation.SFN.2](#mitigationsfn2) |
| `StartExecution` | DOCUMENTATION, DATA_PERIMETER | [Execution](#execution) | [Mitigation.SFN.1](#mitigationsfn1), [Mitigation.SFN.2](#mitigationsfn2), [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1) |
| `StartSyncExecution` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) | [Mitigation.SFN.1](#mitigationsfn1), [Mitigation.SFN.2](#mitigationsfn2), [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1) |
| `StopExecution` | DOCUMENTATION, DATA_PERIMETER | [Execution](#execution) |  |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Activity](#activity), [StateMachine](#statemachine) | [Mitigation.SFN.Activity.2](#mitigationsfnactivity2), [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5) |
| `TestState` | DOCUMENTATION, DATA_PERIMETER | [State](#state) | [Mitigation.SFN.State.1](#mitigationsfnstate1), [Mitigation.SFN.State.2](#mitigationsfnstate2) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Activity](#activity), [StateMachine](#statemachine) | [Mitigation.SFN.Activity.2](#mitigationsfnactivity2), [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5) |
| `UpdateMapRun` | DOCUMENTATION | [MapRun](#maprun) |  |
| `UpdateStateMachine` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) | [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1), [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2), [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3), [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4) |
| `UpdateStateMachineAlias` | DOCUMENTATION, DATA_PERIMETER | [StateMachineAlias](#statemachinealias) |  |
| `ValidateStateMachineDefinition` | DOCUMENTATION, DATA_PERIMETER | [StateMachine](#statemachine) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (7 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | yes | [Mitigation.SFN.StateMachine.1](#mitigationsfnstatemachine1) |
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
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.SFN.2](#mitigationsfn2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | — |  |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.SFN.Activity.1](#mitigationsfnactivity1), [Mitigation.SFN.StateMachine.3](#mitigationsfnstatemachine3) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | yes | [Mitigation.SFN.State.2](#mitigationsfnstate2), [Mitigation.SFN.StateMachine.4](#mitigationsfnstatemachine4) |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | — |  |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.SFN.1](#mitigationsfn1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.SFN.Activity.2](#mitigationsfnactivity2), [Mitigation.SFN.StateMachine.5](#mitigationsfnstatemachine5) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.SFN.State.1](#mitigationsfnstate1), [Mitigation.SFN.StateMachine.2](#mitigationsfnstatemachine2) |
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
| [Credential Theft](../threat-impacts.md#credential-theft) | [Threat.SFN.State.1](#threatsfnstate1), [Threat.SFN.StateMachine.1](#threatsfnstatemachine1) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.SFN.1](#threatsfn1), [Threat.SFN.2](#threatsfn2), [Threat.SFN.Activity.3](#threatsfnactivity3), [Threat.SFN.Activity.4](#threatsfnactivity4), [Threat.SFN.Activity.5](#threatsfnactivity5), [Threat.SFN.State.1](#threatsfnstate1), [Threat.SFN.State.2](#threatsfnstate2), [Threat.SFN.StateMachine.1](#threatsfnstatemachine1), [Threat.SFN.StateMachine.4](#threatsfnstatemachine4), [Threat.SFN.StateMachine.5](#threatsfnstatemachine5), [Threat.SFN.StateMachine.6](#threatsfnstatemachine6), [Threat.SFN.StateMachine.8](#threatsfnstatemachine8) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.SFN.Activity.1](#threatsfnactivity1), [Threat.SFN.StateMachine.2](#threatsfnstatemachine2) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.SFN.1](#threatsfn1), [Threat.SFN.2](#threatsfn2), [Threat.SFN.Activity.4](#threatsfnactivity4), [Threat.SFN.Activity.5](#threatsfnactivity5), [Threat.SFN.State.1](#threatsfnstate1), [Threat.SFN.State.2](#threatsfnstate2), [Threat.SFN.StateMachine.1](#threatsfnstatemachine1), [Threat.SFN.StateMachine.5](#threatsfnstatemachine5), [Threat.SFN.StateMachine.6](#threatsfnstatemachine6), [Threat.SFN.StateMachine.8](#threatsfnstatemachine8) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.SFN.Activity.2](#threatsfnactivity2), [Threat.SFN.Activity.3](#threatsfnactivity3), [Threat.SFN.StateMachine.3](#threatsfnstatemachine3), [Threat.SFN.StateMachine.4](#threatsfnstatemachine4), [Threat.SFN.StateMachine.7](#threatsfnstatemachine7), [Threat.SFN.StateMachine.9](#threatsfnstatemachine9) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.SFN.Activity.1](#threatsfnactivity1), [Threat.SFN.StateMachine.2](#threatsfnstatemachine2) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.SFN.State.2](#threatsfnstate2), [Threat.SFN.StateMachine.6](#threatsfnstatemachine6) |
