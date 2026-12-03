# AWS Secrets Manager (secrets-manager) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

AWS Secrets Manager helps you store, retrieve, and rotate credentials such as database passwords, API keys, OAuth tokens, and other application secrets. It helps teams remove hardcoded credentials from source code and configuration by letting applications fetch secrets at runtime. Many AWS services also use it to store and manage the credentials they depend on.

16 threats and 11 mitigations across 2 resource types and 23 API operations. 11 of 38 mitigation goals are covered, implemented by 33 implementations.

Source service model: [secrets-manager](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/secrets-manager/service/2017-10-17/secrets-manager-2017-10-17.json)

---

## Threat Summary

### [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.14](#threatsecrets-managersecret14) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an AWS Secrets Manager secret through its resource-based policy, may be able to cause that AWS service to interact with the secret using the principal's data or context. | [Credential Theft](../threat-impacts.md#credential-theft), [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8) |

### [Data loss through encryption key deletion](../potential-threats.md#data-loss-through-encryption-key-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.3](#threatsecrets-managersecret3) | IAM principal, with IAM permissions to delete the customer managed AWS KMS key used by an AWS Secrets Manager secret, can delete the customer managed AWS KMS key used by the secret. | [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.4](#threatsecrets-managersecret4) | IAM principal, with IAM permissions to create or modify an AWS Secrets Manager secret, can encrypt the secret values in its versions and replicas with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4), [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6) |

### [Data loss through resource deletion](../potential-threats.md#data-loss-through-resource-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.1](#threatsecrets-managersecret1) | IAM principal, with IAM permissions to delete an AWS Secrets Manager secret, can delete the secret and all secret versions that the secret contains. | [Data Destruction](../threat-impacts.md#data-destruction) | [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.1](#threatsecrets-manager1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS Secrets Manager service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.11](#threatsecrets-managersecret11) | Untrusted IAM principal, that has been granted access to my AWS Secrets Manager secret through its resource-based policy, can use my secret. | [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access), [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.12](#threatsecrets-managersecret12) | Untrusted IAM principal, that has been granted access to my AWS Secrets Manager secret's IAM external secret rotation role through its trust policy, can assume my external secret rotation role and act with its permissions. | [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.6](#threatsecrets-managersecret6) | IAM principal, with IAM permissions to create or modify an AWS Secrets Manager secret, can encrypt its secret value with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4) |

### [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.9](#threatsecrets-managersecret9) | IAM principal, with IAM permissions on my AWS Secrets Manager secret and access to an unexpected network, can interact with my secret from an unexpected network. | [Credential Theft](../threat-impacts.md#credential-theft), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.5](#threatsecrets-managersecret5) | IAM principal, with IAM permissions to create or modify an AWS Secrets Manager secret, can configure the secret without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.2](#threatsecrets-manager2) | IAM principal, with IAM permissions on untrusted AWS Secrets Manager resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.8](#threatsecrets-managersecret8) | My IAM principal, with IAM permissions on an untrusted AWS Secrets Manager secret, can interact with the untrusted secret, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SECRETS-MANAGER.Secret.3](#mitigationsecrets-managersecret3) |

### [Service disruption through resource deletion](../potential-threats.md#service-disruption-through-resource-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.2](#threatsecrets-managersecret2) | IAM principal, with IAM permissions to delete an AWS Secrets Manager secret, can delete the secret. | [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery), [Service Stop](../threat-impacts.md#service-stop) | [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6) |

### [Unauthorized data access through AWS managed KMS key](../potential-threats.md#unauthorized-data-access-through-aws-managed-kms-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.13](#threatsecrets-managersecret13) | IAM principal, with unintended IAM permissions to read secret values from an AWS Secrets Manager secret that is encrypted with an AWS managed KMS key in the same account as the principal, can read secret values in the secret. | [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4) |

### [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.10](#threatsecrets-managersecret10) | IAM principal, with unintended IAM permissions to read secret values from an AWS Secrets Manager secret that has not been encrypted at rest with a KMS customer managed key, can read plaintext secret values in the secret. | [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4) |

### [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.SECRETS-MANAGER.Secret.7](#threatsecrets-managersecret7) | Threat actor, with a method for enumerating public AWS Secrets Manager secrets, or prior knowledge of an existing public AWS Secrets Manager secret, can access an AWS Secrets Manager secret that has been configured to allow public access. | [Credential Theft](../threat-impacts.md#credential-theft), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.SECRETS-MANAGER.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS Secrets Manager service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): AWS Secrets Manager is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make AWS Secrets Manager API calls with its own credentials. That access enables transfer of data from your VPC to AWS Secrets Manager secrets in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:BatchGetSecretValue` | `$.SecretIdList[*]` |
| `secrets-manager:CreateSecret` | `$.SecretBinary`, `$.SecretString` |
| `secrets-manager:GetSecretValue` | `$.SecretId` |
| `secrets-manager:PutSecretValue` | `$.SecretId`, `$.SecretString` |

### Threat.SECRETS-MANAGER.2

IAM principal, with IAM permissions on untrusted AWS Secrets Manager resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): AWS Secrets Manager API calls from your VPCs can target secrets in another account. Using credentials with permissions on such a secret, an IAM principal in your VPCs can write your data into it or read its values.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:GetSecretValue` | `$.SecretId` |
| `secrets-manager:PutSecretValue` | `$.SecretBinary`, `$.SecretId`, `$.SecretString` |
| `secrets-manager:UpdateSecret` | `$.SecretId`, `$.SecretString` |

### Threat.SECRETS-MANAGER.Secret.1

IAM principal, with IAM permissions to delete an AWS Secrets Manager secret, can delete the secret and all secret versions that the secret contains.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6)

**Frameworks:** MITRE ATT&CK [T1485](https://attack.mitre.org/techniques/T1485/)

**Scoping** (for [Data loss through resource deletion](../potential-threats.md#data-loss-through-resource-deletion)): An AWS Secrets Manager secret holds your secret versions. An IAM principal with permission to delete the secret can delete that data along with it through the `DeleteSecret` operation, without permissions such as `secretsmanager:GetSecretValue` or `secretsmanager:PutSecretValue`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:DeleteSecret` | `$.ForceDeleteWithoutRecovery`, `$.RecoveryWindowInDays` |
| `secrets-manager:RemoveRegionsFromReplication` | `$.RemoveReplicaRegions[*]` |

### Threat.SECRETS-MANAGER.Secret.2

IAM principal, with IAM permissions to delete an AWS Secrets Manager secret, can delete the secret.

**Impacts:** [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery), [Service Stop](../threat-impacts.md#service-stop)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6)

**Frameworks:** MITRE ATT&CK [T1489](https://attack.mitre.org/techniques/T1489/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Service disruption through resource deletion](../potential-threats.md#service-disruption-through-resource-deletion)): An IAM principal with permissions to delete an AWS Secrets Manager secret can call `DeleteSecret` with a 7–30 day recovery window or with none. That call deletes the secret and makes its credential unavailable to your applications, its rotation and dependent AWS services, even during the recovery window.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:DeleteSecret` | `$.ForceDeleteWithoutRecovery`, `$.RecoveryWindowInDays` |
| `secrets-manager:RemoveRegionsFromReplication` | `$.RemoveReplicaRegions[*]` |

### Threat.SECRETS-MANAGER.Secret.3

IAM principal, with IAM permissions to delete the customer managed AWS KMS key used by an AWS Secrets Manager secret, can delete the customer managed AWS KMS key used by the secret.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6)

**Frameworks:** MITRE ATT&CK [T1485](https://attack.mitre.org/techniques/T1485/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Data loss through encryption key deletion](../potential-threats.md#data-loss-through-encryption-key-deletion)): Your AWS Secrets Manager secret protects its value with the customer managed AWS KMS key you specify when you create or update the secret. An IAM principal with permissions to delete that key can render the secret's value and its versions inaccessible as soon as the key is scheduled for deletion, and permanently once the deletion waiting period ends.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kms:DeleteImportedKeyMaterial` | `$.KeyId`, `$.KeyMaterialId` |
| `kms:DisconnectCustomKeyStore` | `$.CustomKeyStoreId` |
| `kms:ScheduleKeyDeletion` | `$.KeyId` |

### Threat.SECRETS-MANAGER.Secret.4

IAM principal, with IAM permissions to create or modify an AWS Secrets Manager secret, can encrypt the secret values in its versions and replicas with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4), [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create, update, or replicate your secret chooses the KMS key that encrypts its secret values by setting `$.KmsKeyId` and `$.AddReplicaRegions[*].KmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those secret values unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:CreateSecret` | `$.AddReplicaRegions[*].KmsKeyId`, `$.KmsKeyId` |
| `secrets-manager:ReplicateSecretToRegions` | `$.AddReplicaRegions[*].KmsKeyId` |
| `secrets-manager:UpdateSecret` | `$.KmsKeyId` |

### Threat.SECRETS-MANAGER.Secret.5

IAM principal, with IAM permissions to create or modify an AWS Secrets Manager secret, can configure the secret without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS Secrets Manager secret can omit the required tags, or remove them through `UntagResource`. A secret left without those tags still holds credentials or API keys and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `resource-groups-tagging-api:TagResources` | `$.Tags{key}` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |
| `secrets-manager:CreateSecret` | `$.Tags[*].Key`, `$.Tags[*].Value` |
| `secrets-manager:TagResource` | `$.Tags[*].Key`, `$.Tags[*].Value` |
| `secrets-manager:UntagResource` | `$.TagKeys[*]` |

### Threat.SECRETS-MANAGER.Secret.6

IAM principal, with IAM permissions to create or modify an AWS Secrets Manager secret, can encrypt its secret value with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your AWS Secrets Manager secret chooses whether the AWS managed key protects its secret value at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:CreateSecret` | `$.AddReplicaRegions[*].KmsKeyId`, `$.KmsKeyId` |
| `secrets-manager:ReplicateSecretToRegions` | `$.AddReplicaRegions[*].KmsKeyId` |
| `secrets-manager:UpdateSecret` | `$.KmsKeyId` |

### Threat.SECRETS-MANAGER.Secret.7

Threat actor, with a method for enumerating public AWS Secrets Manager secrets, or prior knowledge of an existing public AWS Secrets Manager secret, can access an AWS Secrets Manager secret that has been configured to allow public access.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1555.006](https://attack.mitre.org/techniques/T1555/006/)

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An AWS Secrets Manager secret can be configured to allow access from any AWS account through a resource-based policy that grants actions such as `secretsmanager:GetSecretValue` to a wildcard principal. A threat actor with knowledge of such a secret can then call operations such as `DescribeSecret`, `ListSecretVersionIds`, and `GetSecretValue` to read its metadata and, where its KMS key permits cross-account decryption, its current and earlier values.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:DescribeSecret` | `$.SecretId` |
| `secrets-manager:GetSecretValue` | `$.VersionId`, `$.VersionStage` |
| `secrets-manager:ListSecretVersionIds` | `$.IncludeDeprecated` |

### Threat.SECRETS-MANAGER.Secret.8

My IAM principal, with IAM permissions on an untrusted AWS Secrets Manager secret, can interact with the untrusted secret, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.3](#mitigationsecrets-managersecret3)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An AWS Secrets Manager secret in an account outside your organization can grant your principals access through its resource-based policy. Your principals can then write your data into that secret or read its value with operations such as `PutSecretValue` and `GetSecretValue`. Reading or writing the value also requires that the secret uses a customer managed KMS key whose key policy admits your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:GetSecretValue` | `$.SecretId` |
| `secrets-manager:PutSecretValue` | `$.SecretBinary`, `$.SecretId`, `$.SecretString` |

### Threat.SECRETS-MANAGER.Secret.9

IAM principal, with IAM permissions on my AWS Secrets Manager secret and access to an unexpected network, can interact with my secret from an unexpected network.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1555.006](https://attack.mitre.org/techniques/T1555/006/), [T1556.009](https://attack.mitre.org/techniques/T1556/009/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your secret through the AWS Secrets Manager public endpoints or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your secret can perform operations such as retrieving or replacing its value, deleting it, or rewriting its resource-based policy from an unexpected network.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:DeleteSecret` | `$.ForceDeleteWithoutRecovery` |
| `secrets-manager:GetSecretValue` | `$.VersionId`, `$.VersionStage` |
| `secrets-manager:PutResourcePolicy` | `$.ResourcePolicy` |
| `secrets-manager:PutSecretValue` | `$.SecretString` |

### Threat.SECRETS-MANAGER.Secret.10

IAM principal, with unintended IAM permissions to read secret values from an AWS Secrets Manager secret that has not been encrypted at rest with a KMS customer managed key, can read plaintext secret values in the secret.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)

**Frameworks:** MITRE ATT&CK [T1555.006](https://attack.mitre.org/techniques/T1555/006/)

**Scoping** (for [Unauthorized data access without customer managed KMS key encryption](../potential-threats.md#unauthorized-data-access-without-customer-managed-kms-key-encryption)): Without a customer managed key, your secret's value is encrypted under the AWS managed key `aws/secretsmanager`, which you cannot disable and whose key policy you cannot change. An IAM principal holding the permission to call `GetSecretValue` on your secret, directly or through `BatchGetSecretValue`, can read that value in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:BatchGetSecretValue` | `$.Filters[*].Key`, `$.Filters[*].Values[*]` |
| `secrets-manager:CreateSecret` | `$.AddReplicaRegions[*].KmsKeyId`, `$.KmsKeyId` |
| `secrets-manager:GetSecretValue` | `$.VersionId`, `$.VersionStage` |
| `secrets-manager:ReplicateSecretToRegions` | `$.AddReplicaRegions[*].KmsKeyId` |
| `secrets-manager:UpdateSecret` | `$.KmsKeyId` |

### Threat.SECRETS-MANAGER.Secret.11

Untrusted IAM principal, that has been granted access to my AWS Secrets Manager secret through its resource-based policy, can use my secret.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access), [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7)

**Frameworks:** MITRE ATT&CK [T1098.003](https://attack.mitre.org/techniques/T1098/003/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1485](https://attack.mitre.org/techniques/T1485/), [T1555.006](https://attack.mitre.org/techniques/T1555/006/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): A resource-based policy on your AWS Secrets Manager secret can grant read, write, and delete access to principals outside your organization. Depending on the granted actions, such a principal can call operations such as `DeleteSecret` to delete the secret or `PutResourcePolicy` to rewrite the policy and widen its access. If that principal can also use the secret's customer managed KMS key, it can call operations such as `GetSecretValue` or `PutSecretValue` to read or overwrite the secret value.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:DeleteSecret` | `$.ForceDeleteWithoutRecovery` |
| `secrets-manager:GetSecretValue` | `$.VersionStage` |
| `secrets-manager:PutResourcePolicy` | `$.ResourcePolicy` |
| `secrets-manager:PutSecretValue` | `$.SecretString` |

### Threat.SECRETS-MANAGER.Secret.12

Untrusted IAM principal, that has been granted access to my AWS Secrets Manager secret's IAM external secret rotation role through its trust policy, can assume my external secret rotation role and act with its permissions.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1555.006](https://attack.mitre.org/techniques/T1555/006/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your AWS Secrets Manager secret designates an optional external secret rotation role through `$.ExternalSecretRotationRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as reading or changing your secret's third-party credentials.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:RotateSecret` | `$.ExternalSecretRotationRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.SECRETS-MANAGER.Secret.13

IAM principal, with unintended IAM permissions to read secret values from an AWS Secrets Manager secret that is encrypted with an AWS managed KMS key in the same account as the principal, can read secret values in the secret.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)

**Frameworks:** MITRE ATT&CK [T1555.006](https://attack.mitre.org/techniques/T1555/006/)

**Scoping** (for [Unauthorized data access through AWS managed KMS key](../potential-threats.md#unauthorized-data-access-through-aws-managed-kms-key)): By default, your AWS Secrets Manager secret's secret values are encrypted with the AWS managed key `aws/secretsmanager`, whose key policy AWS establishes and you do not manage and which admits every same-account principal using the key through the service. A same-account IAM principal with unintended read permissions on the secret, such as `secretsmanager:GetSecretValue`, receives secret values in plaintext.

**Request parameters**

| Operation | Parameters |
|---|---|
| `secrets-manager:BatchGetSecretValue` | `$.Filters[*].Key`, `$.Filters[*].Values[*]` |
| `secrets-manager:GetSecretValue` | `$.VersionId`, `$.VersionStage` |

### Threat.SECRETS-MANAGER.Secret.14

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an AWS Secrets Manager secret through its resource-based policy, may be able to cause that AWS service to interact with the secret using the principal's data or context.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8)

**Frameworks:** MITRE ATT&CK [T1548.005](https://attack.mitre.org/techniques/T1548/005/), [T1555.006](https://attack.mitre.org/techniques/T1555/006/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your AWS Secrets Manager secret's resource-based policy can grant the `secretsmanager:GetSecretValue` permission to an AWS service such as `connect.amazonaws.com` or `mediatailor.amazonaws.com`. An untrusted IAM principal who can configure that service may cause it to retrieve your secret's value for a resource they control.

**Request parameters**

| Operation | Parameters |
|---|---|
| `connect:CreateContactFlow` | `$.Content` |
| `connect:UpdateContactFlowContent` | `$.Content` |
| `lex-models-v2:CreateBotLocale` | `$.speechRecognitionSettings.speechModelConfig.deepgramConfig.apiTokenSecretArn` |
| `lex-models-v2:UpdateBotLocale` | `$.speechRecognitionSettings.speechModelConfig.deepgramConfig.apiTokenSecretArn` |
| `mediatailor:CreateSourceLocation` | `$.AccessConfiguration.SecretsManagerAccessTokenConfiguration.SecretArn` |
| `mediatailor:UpdateSourceLocation` | `$.AccessConfiguration.SecretsManagerAccessTokenConfiguration.SecretArn` |
| `rds:CreateDBInstance` | `$.DomainAuthSecretArn` |
| `rds:ModifyDBInstance` | `$.DomainAuthSecretArn` |
| `secrets-manager:PutResourcePolicy` | `$.ResourcePolicy` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.SECRETS-MANAGER.1

AWS Secrets Manager service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.SECRETS-MANAGER.2](#threatsecrets-manager2)

**Implemented by:** [Implementation.SECRETS-MANAGER.1](#implementationsecrets-manager1), [Implementation.SECRETS-MANAGER.2](#implementationsecrets-manager2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): AWS Secrets Manager API calls from your VPCs can target secrets in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.SECRETS-MANAGER.2

AWS Secrets Manager service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.SECRETS-MANAGER.1](#threatsecrets-manager1)

**Implemented by:** [Implementation.SECRETS-MANAGER.3](#implementationsecrets-manager3), [Implementation.SECRETS-MANAGER.4](#implementationsecrets-manager4)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): AWS Secrets Manager API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.SECRETS-MANAGER.Secret.1

An AWS Secrets Manager secret's external secret rotation role should be assumed only by AWS Secrets Manager acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.SECRETS-MANAGER.Secret.12](#threatsecrets-managersecret12)

**Implemented by:** [Implementation.SECRETS-MANAGER.Secret.1](#implementationsecrets-managersecret1), [Implementation.SECRETS-MANAGER.Secret.2](#implementationsecrets-managersecret2), [Implementation.SECRETS-MANAGER.Secret.3](#implementationsecrets-managersecret3), [Implementation.SECRETS-MANAGER.Secret.4](#implementationsecrets-managersecret4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): For a managed external secret, you can pass `$.ExternalSecretRotationRoleArn` to set the external secret rotation role, whose trust policy specifies which principals can assume it. Allowing only AWS Secrets Manager, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `secrets-manager:RotateSecret` | `$.ExternalSecretRotationRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `secrets-manager:DescribeSecret` | `$.SecretId` |
| `secrets-manager:ListSecrets` | *(any parameter)* |

### Mitigation.SECRETS-MANAGER.Secret.2

An AWS Secrets Manager secret should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.SECRETS-MANAGER.Secret.9](#threatsecrets-managersecret9)

**Implemented by:** [Implementation.SECRETS-MANAGER.Secret.5](#implementationsecrets-managersecret5), [Implementation.SECRETS-MANAGER.Secret.6](#implementationsecrets-managersecret6), [Implementation.SECRETS-MANAGER.Secret.7](#implementationsecrets-managersecret7)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): AWS Secrets Manager API calls to your secret can originate from any network location, and a resource-based policy on your secret can authorize them. A network perimeter helps you confirm that your secret can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `secrets-manager:PutResourcePolicy` | `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `secrets-manager:GetResourcePolicy` | `$.SecretId` |

### Mitigation.SECRETS-MANAGER.Secret.3

IAM principals should be restricted to accessing only trusted AWS Secrets Manager secret resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.SECRETS-MANAGER.Secret.8](#threatsecrets-managersecret8)

**Implemented by:** [Implementation.SECRETS-MANAGER.Secret.8](#implementationsecrets-managersecret8)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on a secret in another account can grant your principals permissions to retrieve its value, write new versions, or manage it. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.SECRETS-MANAGER.Secret.4

An AWS Secrets Manager secret should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.SECRETS-MANAGER.Secret.4](#threatsecrets-managersecret4), [Threat.SECRETS-MANAGER.Secret.6](#threatsecrets-managersecret6), [Threat.SECRETS-MANAGER.Secret.10](#threatsecrets-managersecret10), [Threat.SECRETS-MANAGER.Secret.13](#threatsecrets-managersecret13)

**Implemented by:** [Implementation.SECRETS-MANAGER.Secret.9](#implementationsecrets-managersecret9), [Implementation.SECRETS-MANAGER.Secret.10](#implementationsecrets-managersecret10), [Implementation.SECRETS-MANAGER.Secret.11](#implementationsecrets-managersecret11), [ManagedControl.SECRETS-MANAGER.Secret.1](#managedcontrolsecrets-managersecret1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): You can choose which AWS KMS key encrypts your secret value and which key encrypts each replica secret in its Region. Using a customer managed key instead of the AWS managed key `aws/secretsmanager` gives you full control over key lifecycle and permissions. With a customer managed key, each principal that retrieves the secret value also needs permission to use that key.

**Configure via**

| Operation | Parameters |
|---|---|
| `secrets-manager:CreateSecret` | `$.AddReplicaRegions[*].KmsKeyId`, `$.KmsKeyId` |
| `secrets-manager:ReplicateSecretToRegions` | `$.AddReplicaRegions[*].KmsKeyId` |
| `secrets-manager:UpdateSecret` | `$.KmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `secrets-manager:DescribeSecret` | `$.SecretId` |
| `secrets-manager:ListSecrets` | *(any parameter)* |

### Mitigation.SECRETS-MANAGER.Secret.5

An AWS Secrets Manager secret's resource policy should limit permissions to a subset of IAM principals, rather than granting access to all IAM principals

**Goal:** [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)

**Addresses:** [Threat.SECRETS-MANAGER.Secret.7](#threatsecrets-managersecret7)

**Implemented by:** [Implementation.SECRETS-MANAGER.Secret.12](#implementationsecrets-managersecret12), [Implementation.SECRETS-MANAGER.Secret.13](#implementationsecrets-managersecret13), [Implementation.SECRETS-MANAGER.Secret.14](#implementationsecrets-managersecret14), [Implementation.SECRETS-MANAGER.Secret.15](#implementationsecrets-managersecret15)

**Scoping** (for [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)): A secret can carry its own resource-based policy that names the IAM principals allowed to access the secret, set through `$.ResourcePolicy`. Requiring explicit principal definitions rather than wildcard principals helps prevent the secret from inadvertently being made public or accessible to unintended actors.

**Configure via**

| Operation | Parameters |
|---|---|
| `secrets-manager:PutResourcePolicy` | `$.BlockPublicPolicy`, `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `secrets-manager:GetResourcePolicy` | `$.SecretId` |

### Mitigation.SECRETS-MANAGER.Secret.6

An AWS Secrets Manager secret should be replicated to at least one other AWS Region

**Goal:** [Cross-Region Replication](../mitigation-goals.md#cross-region-replication)

**Addresses:** [Threat.SECRETS-MANAGER.Secret.1](#threatsecrets-managersecret1), [Threat.SECRETS-MANAGER.Secret.2](#threatsecrets-managersecret2), [Threat.SECRETS-MANAGER.Secret.3](#threatsecrets-managersecret3), [Threat.SECRETS-MANAGER.Secret.4](#threatsecrets-managersecret4)

**Implemented by:** [Implementation.SECRETS-MANAGER.Secret.16](#implementationsecrets-managersecret16), [Implementation.SECRETS-MANAGER.Secret.17](#implementationsecrets-managersecret17)

**Scoping** (for [Cross-Region Replication](../mitigation-goals.md#cross-region-replication)): Multi-Region replication copies your encrypted secret data and metadata, including tags and resource-based policies, to linked replica secrets in the AWS Regions you specify. Automated replication of that data to a different AWS Region supports multi-Region resiliency.

**Configure via**

| Operation | Parameters |
|---|---|
| `secrets-manager:CreateSecret` | `$.AddReplicaRegions[*].Region` |
| `secrets-manager:ReplicateSecretToRegions` | `$.AddReplicaRegions[*].Region` |

**Verify via**

| Operation | Parameters |
|---|---|
| `secrets-manager:DescribeSecret` | `$.SecretId` |

### Mitigation.SECRETS-MANAGER.Secret.7

An AWS Secrets Manager secret should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.SECRETS-MANAGER.Secret.11](#threatsecrets-managersecret11)

**Implemented by:** [Implementation.SECRETS-MANAGER.Secret.18](#implementationsecrets-managersecret18), [Implementation.SECRETS-MANAGER.Secret.19](#implementationsecrets-managersecret19), [Implementation.SECRETS-MANAGER.Secret.20](#implementationsecrets-managersecret20), [Implementation.SECRETS-MANAGER.Secret.21](#implementationsecrets-managersecret21)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An AWS Secrets Manager secret supports a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your secrets to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `secrets-manager:DeleteResourcePolicy` | `$.SecretId` |
| `secrets-manager:PutResourcePolicy` | `$.BlockPublicPolicy`, `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `secrets-manager:GetResourcePolicy` | `$.SecretId` |

### Mitigation.SECRETS-MANAGER.Secret.8

An AWS Secrets Manager secret should be accessed by an AWS service principal, such as the Amazon Connect service principal, only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.SECRETS-MANAGER.Secret.14](#threatsecrets-managersecret14)

**Implemented by:** [Implementation.SECRETS-MANAGER.Secret.22](#implementationsecrets-managersecret22), [Implementation.SECRETS-MANAGER.Secret.23](#implementationsecrets-managersecret23), [Implementation.SECRETS-MANAGER.Secret.24](#implementationsecrets-managersecret24), [Implementation.SECRETS-MANAGER.Secret.25](#implementationsecrets-managersecret25)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your secret can grant an AWS service principal, such as the Amazon Connect service principal (`connect.amazonaws.com`), the `secretsmanager:GetSecretValue` action. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `secrets-manager:PutResourcePolicy` | `$.ResourcePolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `secrets-manager:GetResourcePolicy` | `$.SecretId` |

### Mitigation.SECRETS-MANAGER.Secret.9

An AWS Secrets Manager secret should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.SECRETS-MANAGER.Secret.5](#threatsecrets-managersecret5)

**Implemented by:** [Implementation.SECRETS-MANAGER.Secret.26](#implementationsecrets-managersecret26), [Implementation.SECRETS-MANAGER.Secret.27](#implementationsecrets-managersecret27), [Implementation.SECRETS-MANAGER.Secret.28](#implementationsecrets-managersecret28)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your secret at creation through the `CreateSecret` request parameters `$.Tags[*].Key` and `$.Tags[*].Value`, a list of key/value pairs, or afterward by calling `TagResource`. Owner and purpose tags help track ownership and the business function each secret supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `secrets-manager:CreateSecret` | `$.Tags[*].Key`, `$.Tags[*].Value` |
| `secrets-manager:TagResource` | `$.Tags[*].Key`, `$.Tags[*].Value` |

**Verify via**

| Operation | Parameters |
|---|---|
| `secrets-manager:DescribeSecret` | `$.SecretId` |
| `secrets-manager:ListSecrets` | `$.Filters[*].Key`, `$.Filters[*].Values[*]` |

---

## Implementations

### Implementation.SECRETS-MANAGER.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1)

**Scoping** (for [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1)): This implementation guidance recommends using your VPC endpoint policy to govern AWS Secrets Manager API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to AWS Secrets Manager resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.SECRETS-MANAGER.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `secrets-manager:GetSecretValue`
- `secrets-manager:PutSecretValue`
- `secrets-manager:UpdateSecret`

**Implements:** [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1)

**Scoping** (for [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1)): This implementation guidance recommends recording AWS Secrets Manager API calls made through your VPC endpoints, which are logged with an `eventSource` of `secretsmanager.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.SECRETS-MANAGER.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2)

**Scoping** (for [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2)): This implementation guidance recommends governing AWS Secrets Manager API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making AWS Secrets Manager API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.SECRETS-MANAGER.4

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `secrets-manager:BatchGetSecretValue`
- `secrets-manager:CreateSecret`
- `secrets-manager:GetSecretValue`
- `secrets-manager:PutSecretValue`

**Implements:** [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2)

**Scoping** (for [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2)): This implementation guidance recommends recording AWS Secrets Manager API calls made through your VPC endpoints, which are logged with an `eventSource` of `secretsmanager.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.SECRETS-MANAGER.Secret.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SecretsManager::RotationSchedule`: `$.ExternalSecretRotationRoleArn`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1)): This implementation guidance recommends validating the trust policy of `$.ExternalSecretRotationRoleArn`, your secret's external secret rotation role, including source conditions on service principals, before provisioning. This helps prevent the secret from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain.

The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SECRETS-MANAGER.Secret.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `secrets-manager:ListSecrets`; check `$.SecretList[*].ExternalSecretRotationRoleArn`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1)): This implementation guidance recommends reading `$.SecretList[*].ExternalSecretRotationRoleArn`, your secret's external secret rotation role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SECRETS-MANAGER.Secret.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `secretsmanager.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1)): This implementation guidance recommends a trust policy that restricts assumption of your AWS Secrets Manager secret's external secret rotation role, `$.ExternalSecretRotationRoleArn`, to the `secretsmanager.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS Secrets Manager from assuming the role on behalf of secrets outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SECRETS-MANAGER.Secret.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your AWS Secrets Manager secret's external secret rotation role, `$.ExternalSecretRotationRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.SECRETS-MANAGER.Secret.5

*Resource policy — Preventive*

Attaches to `AWS::SecretsManager::Secret` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:*` | `arn:${Partition}:secretsmanager:${Region}:${Account}:secret:${SecretId}` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2)): This implementation guidance recommends governing AWS Secrets Manager API calls against your secret with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in its resource-based policy. These conditions help restrict those calls to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** Confirm that resource-based policies grant access only to expected networks. As a defense-in-depth measure, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.SECRETS-MANAGER.Secret.6

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SecretsManager::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2)): This implementation guidance recommends validating `$.ResourcePolicy`, your secret's resource-based policy, for network condition keys such as `aws:SourceIp` and `aws:VpceOrgID` before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your secret.

### Implementation.SECRETS-MANAGER.Secret.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2)): This implementation guidance recommends governing AWS Secrets Manager API calls against your secrets with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in a resource control policy (RCP). These conditions help restrict access to your secrets to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks at scale, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)
- [RCP sample: network perimeter policy with aws:VpceOrgID](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/network_perimeter_vpceorgid_rcp.json)

### Implementation.SECRETS-MANAGER.Secret.8

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.3](#mitigationsecrets-managersecret3)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.3](#mitigationsecrets-managersecret3)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern AWS Secrets Manager API calls. As a result, your identities are restricted from accessing secrets outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.SECRETS-MANAGER.Secret.9

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SecretsManager::Secret`: `$.KmsKeyId`, `$.ReplicaRegions[*].KmsKeyId`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)): This implementation guidance recommends validating `$.KmsKeyId`, the KMS key that encrypts the secret value, and `$.ReplicaRegions[*].KmsKeyId`, the KMS key that encrypts each replica secret, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an AWS Secrets Manager secret from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.SECRETS-MANAGER.Secret.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `secrets-manager:ListSecrets`; check `$.SecretList[*].ARN`
2. Call `secrets-manager:DescribeSecret` with `$.SecretId`; check `$.KmsKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)): This implementation guidance recommends reading `$.KmsKeyId`, the KMS key that encrypts your secret value, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging Secrets Manager secrets whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.SECRETS-MANAGER.Secret.11

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:CreateSecret` | `*` | `secretsmanager:KmsKeyArn` |
| `secretsmanager:UpdateSecret` | `*` | `secretsmanager:KmsKeyArn` |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)): This implementation guidance recommends applying the `secretsmanager:KmsKeyArn` condition key in a service control policy (SCP) to govern `secretsmanager:CreateSecret` and `secretsmanager:UpdateSecret`. This condition helps prevent creating or modifying a secret without an approved customer managed key at `$.KmsKeyId`, the KMS key that encrypts the secret value. No condition key in the policy governs `$.AddReplicaRegions[*].KmsKeyId`, the KMS key that encrypts each replica secret in its Region.

**Reference:** Secrets Manager accepts only symmetric encryption KMS keys on `CreateSecret` and `UpdateSecret` requests. For a secret in a different account from your credentials, both operations require a customer managed key rather than the AWS managed key `aws/secretsmanager`. Requests made with credentials from the secret's own account can still use `aws/secretsmanager`, which Secrets Manager applies when `CreateSecret` names no key. On `secretsmanager:CreateSecret` and `secretsmanager:UpdateSecret`, the `secretsmanager:KmsKeyArn` condition adds a restriction to the customer managed keys you approve.

### Implementation.SECRETS-MANAGER.Secret.12

*Resource policy — Preventive*

Attaches to `AWS::SecretsManager::Secret` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:DescribeSecret`, `secretsmanager:GetSecretValue`, `secretsmanager:ListSecretVersionIds` | `arn:${Partition}:secretsmanager:${Region}:${Account}:secret:${SecretId}` | `aws:PrincipalAccount` |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5)): This implementation guidance recommends governing read access in your secret's resource-based policy with the `aws:PrincipalAccount` condition key. As a result, principals outside the accounts you name are restricted from reading the secret's value and metadata, even when they know its ARN.

**Reference:** Confirm that resource-based policies grant access only to authorized identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SECRETS-MANAGER.Secret.13

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SecretsManager::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5)): This implementation guidance recommends validating the resource-based policy declared in `$.ResourcePolicy` for your secret with a public-access check before provisioning the policy resource. A policy that can grant public access fails this check, helping prevent a public-access grant on your secret from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`) use automated reasoning to provide a higher level of assurance, provably verifying that a policy does not grant public access.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)

### Implementation.SECRETS-MANAGER.Secret.14

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `secrets-manager:ListSecrets`; check `$.SecretList[*].ARN`
2. Call `secrets-manager:GetResourcePolicy` with `$.SecretId`; check `$.ResourcePolicy`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::SecretsManager::Secret`; check `$.result` = `PASS`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5)): This implementation guidance recommends evaluating the resource-based policy of each listed secret at `$.ResourcePolicy` through an IAM Access Analyzer public-access check. Flagging a secret whose public-access verdict at `$.result` is not `PASS` helps you detect a policy that can grant public access.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`) use automated reasoning to provide a higher level of assurance, provably verifying that a policy does not grant public access.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)

### Implementation.SECRETS-MANAGER.Secret.15

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5)): This implementation guidance recommends governing AWS Secrets Manager API calls against your Secrets Manager resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services that access them on your behalf (`aws:PrincipalIsAWSService`). As a result, principals outside your organization are restricted from accessing your Secrets Manager resources, even when a secret's resource-based policy specifies a wildcard principal.

**Reference:** To restrict access to trusted identities at scale, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)
- [RCP sample: restrict resource access to principals in the same organizational unit](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Establish-intra-organization-boundaries/Deny-access-to-resources-in-an-organizational-unit%2Cexcept-for-principals-from-the-same-or-specified-organizational-unit.json)

### Implementation.SECRETS-MANAGER.Secret.16

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SecretsManager::Secret`: `$.ReplicaRegions[*].Region`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6)): This implementation guidance recommends validating, before provisioning, that `$.ReplicaRegions[*].Region`, the Region of each replica secret, names an AWS Region other than the stack's own. This helps address the mitigation by preventing the Secrets Manager secret from being provisioned without a replica in another AWS Region.

### Implementation.SECRETS-MANAGER.Secret.17

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `secrets-manager:ListSecrets`; check `$.SecretList[*].ARN`
2. Call `secrets-manager:DescribeSecret` with `$.SecretId`; check `$.PrimaryRegion`, `$.ReplicationStatus[*].Region`, `$.ReplicationStatus[*].Status`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6)): This implementation guidance recommends flagging a secret whose `$.ReplicationStatus[*].Region`, the Regions that hold its replica secrets, names no AWS Region other than `$.PrimaryRegion`, the Region that holds the primary secret. The check also reads `$.ReplicationStatus[*].Status`, the replication status of each replica secret, so a replica secret that has stopped replicating is reported instead of counting toward your multi-Region resiliency. Flagging those secrets helps address the mitigation by surfacing data that has no replica in another AWS Region.

### Implementation.SECRETS-MANAGER.Secret.18

*Resource policy — Preventive*

Attaches to `AWS::SecretsManager::Secret` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:*` | `arn:${Partition}:secretsmanager:${Region}:${Account}:secret:${SecretId}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `secretsmanager:*` | `arn:${Partition}:secretsmanager:${Region}:${Account}:secret:${SecretId}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7)): This implementation guidance recommends governing AWS Secrets Manager API calls against your secret with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your secret.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SECRETS-MANAGER.Secret.19

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SecretsManager::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7)): This implementation guidance recommends validating `$.ResourcePolicy`, the resource-based policy document, before provisioning the resource-based policy on your AWS Secrets Manager secret. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify such as `secretsmanager:PutResourcePolicy`, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SECRETS-MANAGER.Secret.20

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `secrets-manager:ListSecrets`; check `$.SecretList[*].ARN`
2. Call `secrets-manager:GetResourcePolicy` with `$.SecretId`; check `$.ResourcePolicy`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::SecretsManager::Secret`; check `$.result` = `PASS`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
7. Call `accessanalyzer:ListFindingsV2` with `$.analyzerArn`, `$.filter`; check `$.findings`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7)): This implementation guidance recommends reading `$.ResourcePolicy`, the resource-based policy attached to your AWS Secrets Manager secret, and evaluating it for public access, access beyond your reference policy, grants of actions you specify such as `secretsmanager:PutResourcePolicy`, AWS service grants beyond a reference policy containing the source conditions you accept, and access from outside your zone of trust. Flagging those grants helps you detect access to your secret that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions.

The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.

External access findings, generated by an external access analyzer, use automated reasoning. They identify resource-based policies that allow access from outside your zone of trust.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SECRETS-MANAGER.Secret.21

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `secretsmanager:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7)): This implementation guidance recommends governing AWS Secrets Manager API calls against your secrets with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your secrets.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.SECRETS-MANAGER.Secret.22

*Resource policy — Preventive*

Attaches to `AWS::SecretsManager::Secret` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:DescribeSecret`, `secretsmanager:GetSecretValue` | `arn:${Partition}:secretsmanager:${Region}:${Account}:secret:${SecretId}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8)): This implementation guidance recommends governing `secretsmanager:GetSecretValue` and `secretsmanager:DescribeSecret` on your AWS Secrets Manager secret with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from retrieving your secret's value and metadata.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.SECRETS-MANAGER.Secret.23

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SecretsManager::ResourcePolicy`: `$.ResourcePolicy`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8)): This implementation guidance recommends validating `$.ResourcePolicy`, your secret's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SECRETS-MANAGER.Secret.24

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `secrets-manager:ListSecrets`; check `$.SecretList[*].ARN`
2. Call `secrets-manager:GetResourcePolicy` with `$.SecretId`; check `$.ResourcePolicy`
3. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8)): This implementation guidance recommends reading `$.ResourcePolicy`, your AWS Secrets Manager secret's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.SECRETS-MANAGER.Secret.25

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8)): This implementation guidance recommends restricting Secrets Manager API calls AWS services make against your secrets on your behalf (`aws:PrincipalIsAWSService`) with the `aws:SourceOrgID` and `aws:SourceAccount` condition keys in a resource control policy (RCP). These conditions help prevent AWS services from accessing your secrets on behalf of resources outside your organization, regardless of what each secret's resource-based policy grants.

**Reference:** To restrict service access to your resources at scale, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. These keys are included in the request context only for requests by AWS service principals, so apply them when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: enforce controls on AWS services that use service principals](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Restrict-resource-access-patterns/Enforce-controls-on-AWS-services-that-use-service-principals-to-access-your-resources.json)

### Implementation.SECRETS-MANAGER.Secret.26

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::SecretsManager::Secret`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an AWS Secrets Manager secret that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.SECRETS-MANAGER.Secret.27

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::SecretsManager::Secret`: `$.tags[*].key`, `$.tags[*].value`

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9)): This implementation guidance recommends reading `$.tags[*].key` on each AWS Secrets Manager secret and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each AWS Secrets Manager secret to an accountable owner and the business function it supports.

### Implementation.SECRETS-MANAGER.Secret.28

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `secretsmanager:CreateSecret` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `secretsmanager:TagResource` | `arn:aws:secretsmanager:*:*:secret:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `secretsmanager:UntagResource` | `arn:aws:secretsmanager:*:*:secret:*` | `aws:TagKeys` |

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9)

**Scoping** (for [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9)): This implementation guidance recommends restricting `secretsmanager:CreateSecret` and `secretsmanager:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS Secrets Manager secret without the owner and purpose tag keys, or removing them through `secretsmanager:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### ManagedControl.SECRETS-MANAGER.Secret.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if all secrets in AWS Secrets Manager are encrypted using an AWS Key Management Service (AWS KMS) customer master key (CMK)

**Aliases:** `CONFIG.SECRETSMANAGER.DT.1`

**Identifier:** `SECRETSMANAGER_USING_CMK`

**ARN:** `arn:aws:controlcatalog:::control/cvyb00yl82opa9octif63s9b1`

Checks if all secrets in AWS Secrets Manager are encrypted using an AWS Key Management Service (AWS KMS) customer master key (CMK). This rule is NON_COMPLIANT if a secret is encrypted using the default AWS KMS key

**Implements:** [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4)

---

## Appendix

### Resources

#### RandomPassword

*CRYPTOGRAPHIC_MATERIAL*

A random password is a randomly generated string that AWS Secrets Manager produces on request, with complexity you configure, for use as a credential. It helps replace weak or manually chosen passwords for databases, services, and applications.

- 1 operations, 0 threats, 0 mitigations

#### Secret

*CRYPTOGRAPHIC_MATERIAL*

A secret in AWS Secrets Manager stores sensitive values such as database credentials, API keys, OAuth tokens, and application passwords in encrypted form. Applications retrieve the value at runtime instead of embedding credentials in source code or configuration files.

- IAM resource ARN: `arn:${Partition}:secretsmanager:${Region}:${Account}:secret:${SecretId}`
- CloudFormation: `AWS::SecretsManager::Secret`, `AWS::SecretsManager::ResourcePolicy`, `AWS::SecretsManager::RotationSchedule`, `AWS::SecretsManager::SecretTargetAttachment`
- AWS Config: `AWS::SecretsManager::Secret`
- 22 operations, 14 threats, 9 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `BatchGetSecretValue` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2), [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4) |
| `CancelRotateSecret` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) |  |
| `CreateSecret` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2), [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4), [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6), [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9) |
| `DeleteResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7) |
| `DeleteSecret` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2), [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6), [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7) |
| `DescribeSecret` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1), [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4), [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5), [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6), [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9) |
| `GetRandomPassword` | DOCUMENTATION, DATA_PERIMETER | [RandomPassword](#randompassword) |  |
| `GetResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2), [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5), [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7), [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8) |
| `GetSecretValue` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1), [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2), [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2), [Mitigation.SECRETS-MANAGER.Secret.3](#mitigationsecrets-managersecret3), [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4), [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5), [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7) |
| `ListSecretVersionIds` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5) |
| `ListSecrets` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1), [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4), [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9) |
| `PutResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2), [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5), [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7), [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8) |
| `PutSecretValue` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1), [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2), [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2), [Mitigation.SECRETS-MANAGER.Secret.3](#mitigationsecrets-managersecret3), [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7) |
| `RemoveRegionsFromReplication` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6) |
| `ReplicateSecretToRegions` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4), [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6) |
| `RestoreSecret` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) |  |
| `RotateSecret` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1) |
| `StopReplicationToReplica` | DOCUMENTATION | [Secret](#secret) |  |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9) |
| `UpdateSecret` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) | [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1), [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4), [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6) |
| `UpdateSecretVersionStage` | DOCUMENTATION | [Secret](#secret) |  |
| `ValidateResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Secret](#secret) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (11 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | — |  |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | — |  |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | yes | [Mitigation.SECRETS-MANAGER.Secret.6](#mitigationsecrets-managersecret6) |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | yes | [Mitigation.SECRETS-MANAGER.Secret.8](#mitigationsecrets-managersecret8) |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | — |  |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | — |  |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | — |  |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | — |  |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.SECRETS-MANAGER.2](#mitigationsecrets-manager2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.SECRETS-MANAGER.Secret.7](#mitigationsecrets-managersecret7) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.SECRETS-MANAGER.Secret.4](#mitigationsecrets-managersecret4) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | yes | [Mitigation.SECRETS-MANAGER.Secret.2](#mitigationsecrets-managersecret2) |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.SECRETS-MANAGER.Secret.3](#mitigationsecrets-managersecret3) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.SECRETS-MANAGER.1](#mitigationsecrets-manager1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | yes | [Mitigation.SECRETS-MANAGER.Secret.5](#mitigationsecrets-managersecret5) |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.SECRETS-MANAGER.Secret.9](#mitigationsecrets-managersecret9) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.SECRETS-MANAGER.Secret.1](#mitigationsecrets-managersecret1) |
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
| [Credential Theft](../threat-impacts.md#credential-theft) | [Threat.SECRETS-MANAGER.Secret.7](#threatsecrets-managersecret7), [Threat.SECRETS-MANAGER.Secret.9](#threatsecrets-managersecret9), [Threat.SECRETS-MANAGER.Secret.10](#threatsecrets-managersecret10), [Threat.SECRETS-MANAGER.Secret.11](#threatsecrets-managersecret11), [Threat.SECRETS-MANAGER.Secret.12](#threatsecrets-managersecret12), [Threat.SECRETS-MANAGER.Secret.13](#threatsecrets-managersecret13), [Threat.SECRETS-MANAGER.Secret.14](#threatsecrets-managersecret14) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.SECRETS-MANAGER.1](#threatsecrets-manager1), [Threat.SECRETS-MANAGER.2](#threatsecrets-manager2), [Threat.SECRETS-MANAGER.Secret.6](#threatsecrets-managersecret6), [Threat.SECRETS-MANAGER.Secret.8](#threatsecrets-managersecret8), [Threat.SECRETS-MANAGER.Secret.10](#threatsecrets-managersecret10), [Threat.SECRETS-MANAGER.Secret.11](#threatsecrets-managersecret11), [Threat.SECRETS-MANAGER.Secret.12](#threatsecrets-managersecret12), [Threat.SECRETS-MANAGER.Secret.13](#threatsecrets-managersecret13) |
| [Data Destruction](../threat-impacts.md#data-destruction) | [Threat.SECRETS-MANAGER.Secret.1](#threatsecrets-managersecret1), [Threat.SECRETS-MANAGER.Secret.3](#threatsecrets-managersecret3), [Threat.SECRETS-MANAGER.Secret.11](#threatsecrets-managersecret11) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.SECRETS-MANAGER.Secret.4](#threatsecrets-managersecret4) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.SECRETS-MANAGER.1](#threatsecrets-manager1), [Threat.SECRETS-MANAGER.2](#threatsecrets-manager2), [Threat.SECRETS-MANAGER.Secret.7](#threatsecrets-managersecret7), [Threat.SECRETS-MANAGER.Secret.8](#threatsecrets-managersecret8), [Threat.SECRETS-MANAGER.Secret.9](#threatsecrets-managersecret9), [Threat.SECRETS-MANAGER.Secret.10](#threatsecrets-managersecret10), [Threat.SECRETS-MANAGER.Secret.11](#threatsecrets-managersecret11), [Threat.SECRETS-MANAGER.Secret.12](#threatsecrets-managersecret12), [Threat.SECRETS-MANAGER.Secret.13](#threatsecrets-managersecret13) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.SECRETS-MANAGER.Secret.5](#threatsecrets-managersecret5), [Threat.SECRETS-MANAGER.Secret.6](#threatsecrets-managersecret6), [Threat.SECRETS-MANAGER.Secret.9](#threatsecrets-managersecret9) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.SECRETS-MANAGER.Secret.2](#threatsecrets-managersecret2), [Threat.SECRETS-MANAGER.Secret.3](#threatsecrets-managersecret3), [Threat.SECRETS-MANAGER.Secret.4](#threatsecrets-managersecret4) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.SECRETS-MANAGER.Secret.7](#threatsecrets-managersecret7), [Threat.SECRETS-MANAGER.Secret.9](#threatsecrets-managersecret9), [Threat.SECRETS-MANAGER.Secret.11](#threatsecrets-managersecret11), [Threat.SECRETS-MANAGER.Secret.12](#threatsecrets-managersecret12) |
| [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Threat.SECRETS-MANAGER.Secret.11](#threatsecrets-managersecret11), [Threat.SECRETS-MANAGER.Secret.14](#threatsecrets-managersecret14) |
| [Service Stop](../threat-impacts.md#service-stop) | [Threat.SECRETS-MANAGER.Secret.2](#threatsecrets-managersecret2) |
