# Amazon Elastic Container Registry (ecr) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Elastic Container Registry is a managed registry for storing, sharing, and deploying container images and OCI-compatible artifacts. It is designed to remove the operational work of running and scaling your own registry infrastructure. Developers push and pull images with familiar Docker or OCI clients, and AWS container and serverless compute services can run those images directly.

28 threats and 25 mitigations across 11 resource types and 58 API operations. 15 of 38 mitigation goals are covered, implemented by 73 implementations.

Source service model: [ecr](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/ecr/service/2015-09-21/ecr-2015-09-21.json)

---

## Threat Summary

### [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Registry.7](#threatecrregistry7) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon ECR registry through its resource-based policy, may be able to cause that AWS service to interact with the registry using the principal's data or context. | [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.ECR.Registry.7](#mitigationecrregistry7) |
| [Threat.ECR.Repository.10](#threatecrrepository10) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon ECR repository through its resource-based policy, may be able to cause that AWS service to interact with the repository using the principal's data or context. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.ECR.Repository.6](#mitigationecrrepository6) |

### [Data inaccessibility through resource-based policy lockout](../potential-threats.md#data-inaccessibility-through-resource-based-policy-lockout)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Repository.1](#threatecrrepository1) | IAM principal, with IAM permissions to modify a repository policy governing an Amazon ECR repository, can make the repository inaccessible by modifying the repository resource-based policy. | [Account Access Removal](../threat-impacts.md#account-access-removal), [Data Destruction](../threat-impacts.md#data-destruction) | [Mitigation.ECR.Repository.9](#mitigationecrrepository9) |

### [Data loss through encryption key deletion](../potential-threats.md#data-loss-through-encryption-key-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Registry.2](#threatecrregistry2) | IAM principal, with IAM permissions to delete the AWS KMS customer managed key used by an Amazon ECR registry's container image, can delete the AWS KMS customer managed key used by the container image. | [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.ECR.Registry.4](#mitigationecrregistry4) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Repository.2](#threatecrrepository2) | IAM principal, with IAM permissions to create an Amazon ECR repository, can encrypt the repository's image layers and manifests with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.ECR.Repository.3](#mitigationecrrepository3) |
| [Threat.ECR.RepositoryCreationTemplate.1](#threatecrrepositorycreationtemplate1) | IAM principal, with IAM permissions to create or modify an Amazon ECR repository creation template, can encrypt the container images in the repositories created from the repository creation template with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.1](#threatecr1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon ECR service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.ECR.2](#mitigationecr2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Registry.6](#threatecrregistry6) | Untrusted IAM principal, that has been granted access to my Amazon ECR registry through its resource-based policy, can use my Amazon ECR registry. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.ECR.Registry.6](#mitigationecrregistry6) |
| [Threat.ECR.Repository.9](#threatecrrepository9) | Untrusted IAM principal, that has been granted access to my Amazon ECR repository through its resource-based policy, can use my repository. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.ECR.Repository.5](#mitigationecrrepository5) |
| [Threat.ECR.RepositoryCreationTemplate.5](#threatecrrepositorycreationtemplate5) | Untrusted IAM principal, that has been granted access to my Amazon ECR repository, created from a repository creation template, through its resource-based policy, can use my repository. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.PullThroughCacheRule.2](#threatecrpullthroughcacherule2) | Untrusted IAM principal, that has been granted access to my Amazon ECR pull through cache rule's IAM custom role through its trust policy, can assume my custom role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1) |
| [Threat.ECR.RepositoryCreationTemplate.6](#threatecrrepositorycreationtemplate6) | Untrusted IAM principal, that has been granted access to my Amazon ECR repository creation template's IAM role through its trust policy, can assume my repository creation role and act with its permissions. | [Initial Access](../threat-impacts.md#initial-access), [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Repository.4](#threatecrrepository4) | IAM principal, with IAM permissions to create an Amazon ECR repository, can encrypt its image layers and manifests with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.ECR.Repository.3](#mitigationecrrepository3) |
| [Threat.ECR.RepositoryCreationTemplate.2](#threatecrrepositorycreationtemplate2) | IAM principal, with IAM permissions to create or modify an Amazon ECR repository creation template, can encrypt the contents of new repositories created from the repository creation template with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2), [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5) |

### [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Registry.5](#threatecrregistry5) | IAM principal, with IAM permissions on my Amazon ECR registry and access to an unexpected network, can interact with my registry from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.ECR.Registry.1](#mitigationecrregistry1) |
| [Threat.ECR.Repository.8](#threatecrrepository8) | IAM principal, with IAM permissions on my Amazon ECR repository and access to an unexpected network, can interact with my repository from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.ECR.Repository.1](#mitigationecrrepository1) |

### [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.PullThroughCacheRule.1](#threatecrpullthroughcacherule1) | My IAM principal, with IAM permissions to configure my Amazon ECR pull through cache rule, can configure my pull through cache rule to use an untrusted upstream registry to pull container images and cache them in my Amazon ECR private registry. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2) |
| [Threat.ECR.Registry.1](#threatecrregistry1) | My IAM principal, with IAM permissions to configure my Amazon ECR registry, can configure my registry to use an untrusted Amazon ECR private registry to replicate the container images pushed to my repositories. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.ECR.Registry.5](#mitigationecrregistry5) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Repository.3](#threatecrrepository3) | IAM principal, with IAM permissions to create or modify an Amazon ECR repository, can configure the repository without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.ECR.Repository.8](#mitigationecrrepository8) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.2](#threatecr2) | IAM principal, with IAM permissions on untrusted Amazon ECR resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.ECR.1](#mitigationecr1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Registry.4](#threatecrregistry4) | My IAM principal, with IAM permissions on an untrusted Amazon ECR registry, can interact with the untrusted registry, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.ECR.Registry.2](#mitigationecrregistry2) |
| [Threat.ECR.Repository.7](#threatecrrepository7) | My IAM principal, with IAM permissions on an untrusted Amazon ECR repository, can interact with the untrusted repository, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.ECR.Repository.2](#mitigationecrrepository2) |

### [Unauthorized data access through service principal presigned URL](../potential-threats.md#unauthorized-data-access-through-service-principal-presigned-url)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Repository.11](#threatecrrepository11) | IAM principal, with permissions to create an Amazon S3 presigned URL signed by the Amazon ECR service principal for a service-owned Amazon S3 bucket, can use the presigned URL to read the Amazon ECR repository's image layer's data in the service-owned Amazon S3 bucket while on an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.ECR.Repository.7](#mitigationecrrepository7) |

### [Unauthorized data access through service-managed KMS grants](../potential-threats.md#unauthorized-data-access-through-service-managed-kms-grants)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Repository.6](#threatecrrepository6) | IAM principal, with unintended IAM permissions to read image manifests and layers from an Amazon ECR repository where the service decrypts the data under a KMS grant, can read image manifests and layers in the repository because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.ECR.Repository.1](#mitigationecrrepository1), [Mitigation.ECR.Repository.5](#mitigationecrrepository5) |
| [Threat.ECR.RepositoryCreationTemplate.4](#threatecrrepositorycreationtemplate4) | IAM principal, with unintended IAM permissions to read container images from an Amazon ECR repository created from a repository creation template where the service decrypts the data under a KMS grant, can read container images in the repository because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4) |

### [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.ECR.Registry.3](#threatecrregistry3) | Threat actor, with a method for enumerating publicly accessible repositories in Amazon ECR private registries, or prior knowledge of an existing publicly accessible repository in an Amazon ECR private registry, can access the repositories in an Amazon ECR private registry whose registry permissions policy has been configured to allow public access. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.ECR.Registry.3](#mitigationecrregistry3) |
| [Threat.ECR.Repository.5](#threatecrrepository5) | Threat actor, with a method for enumerating publicly accessible Amazon ECR private repositories, or prior knowledge of an existing publicly accessible Amazon ECR private repository, can access an Amazon ECR private repository that has been configured to allow public access. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.ECR.Repository.4](#mitigationecrrepository4) |
| [Threat.ECR.RepositoryCreationTemplate.3](#threatecrrepositorycreationtemplate3) | Threat actor, with a method for enumerating publicly accessible Amazon ECR private repositories created from a repository creation template, or prior knowledge of an existing publicly accessible Amazon ECR private repository created from a repository creation template, can access an Amazon ECR private repository, created from a repository creation template, that has been configured to allow public access. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.ECR.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon ECR service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.ECR.2](#mitigationecr2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon ECR is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for API calls and image push/pull. An IAM principal from outside your organization can use that network path to make Amazon ECR API calls with its own credentials. That access enables transfer of data from your VPC to Amazon ECR repositories in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.registryId`, `$.repositoryName` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |
| `ecr:PutImage` | `$.imageManifest`, `$.registryId`, `$.repositoryName` |
| `ecr:UploadLayerPart` | `$.layerPartBlob`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.2

IAM principal, with IAM permissions on untrusted Amazon ECR resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.ECR.1](#mitigationecr1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon ECR API calls from your VPCs can target repositories in another account. An IAM principal with permissions on such a repository can push your data to it as a container image or pull images from it.

**Data perimeter:** `BatchGetImage` might require access to service-owned repositories, which are repositories that are managed in service accounts.

**Data perimeter:** `GetDownloadUrlForLayer` might require access to service-owned repositories, which are repositories that are managed in service accounts.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.registryId`, `$.repositoryName` |
| `ecr:CompleteLayerUpload` | `$.registryId`, `$.repositoryName` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |
| `ecr:InitiateLayerUpload` | `$.registryId`, `$.repositoryName` |
| `ecr:PutImage` | `$.imageManifest`, `$.registryId`, `$.repositoryName` |
| `ecr:UploadLayerPart` | `$.layerPartBlob`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.PullThroughCacheRule.1

My IAM principal, with IAM permissions to configure my Amazon ECR pull through cache rule, can configure my pull through cache rule to use an untrusted upstream registry to pull container images and cache them in my Amazon ECR private registry.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)): An IAM principal that creates your Amazon ECR pull through cache rule can set its upstream registry to a container registry outside your organization or outside AWS. Amazon ECR then pulls images requested under the rule's repository prefix from that registry on your behalf and caches them in your private registry.

**Data perimeter:** `CreatePullThroughCacheRule` allows you to specify a non-AWS upstream registry, such as Docker Hub or GitHub Container Registry, as the value for the `upstreamRegistryUrl` request parameter. Because the subsequent requests against the non-AWS upstream registry are not governed by IAM, they are not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:CreatePullThroughCacheRule` | `$.credentialArn`, `$.customRoleArn`, `$.upstreamRegistry`, `$.upstreamRegistryUrl`, `$.upstreamRepositoryPrefix` |

### Threat.ECR.PullThroughCacheRule.2

Untrusted IAM principal, that has been granted access to my Amazon ECR pull through cache rule's IAM custom role through its trust policy, can assume my custom role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon ECR pull through cache rule designates a custom role for an Amazon ECR or Amazon ECR Public Premium upstream registry through `$.customRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:CreatePullThroughCacheRule` | `$.customRoleArn` |
| `ecr:UpdatePullThroughCacheRule` | `$.customRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.ECR.Registry.1

My IAM principal, with IAM permissions to configure my Amazon ECR registry, can configure my registry to use an untrusted Amazon ECR private registry to replicate the container images pushed to my repositories.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.ECR.Registry.5](#mitigationecrregistry5)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)): An IAM principal that modifies your Amazon ECR registry can set a replication destination to an Amazon ECR private registry outside your organization. When that registry's resource-based policy allows replication from your account, Amazon ECR copies each container image pushed to your replicated repositories into it.

**Data perimeter:** `PutReplicationConfiguration` allows you to specify a private registry that does not belong to your organization as the value for the `destinations` request parameter. Because the subsequent call against the private registry is performed by the service-linked role (SLR), it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:PutReplicationConfiguration` | `$.replicationConfiguration.rules[*].destinations[*].region`, `$.replicationConfiguration.rules[*].destinations[*].registryId`, `$.replicationConfiguration.rules[*].repositoryFilters[*].filter` |

### Threat.ECR.Registry.2

IAM principal, with IAM permissions to delete the AWS KMS customer managed key used by an Amazon ECR registry's container image, can delete the AWS KMS customer managed key used by the container image.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.ECR.Registry.4](#mitigationecrregistry4)

**Frameworks:** MITRE ATT&CK [T1485](https://attack.mitre.org/techniques/T1485/)

**Scoping** (for [Data loss through encryption key deletion](../potential-threats.md#data-loss-through-encryption-key-deletion)): Each repository in your Amazon ECR registry can encrypt its container images under an AWS KMS customer managed key selected only at creation. An IAM principal with permissions to delete that key can render every container image encrypted under it inaccessible as soon as the key is scheduled for deletion, and permanently once the deletion waiting period ends.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kms:DeleteImportedKeyMaterial` | `$.KeyId` |
| `kms:DisconnectCustomKeyStore` | `$.CustomKeyStoreId` |
| `kms:ScheduleKeyDeletion` | `$.KeyId` |

### Threat.ECR.Registry.3

Threat actor, with a method for enumerating publicly accessible repositories in Amazon ECR private registries, or prior knowledge of an existing publicly accessible repository in an Amazon ECR private registry, can access the repositories in an Amazon ECR private registry whose registry permissions policy has been configured to allow public access.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.ECR.Registry.3](#mitigationecrregistry3)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An Amazon ECR private registry can be configured to allow access to its repositories from any AWS account through a version 2 registry permissions policy that grants actions on them to a wildcard principal. A threat actor with knowledge of a repository in such a registry can then call operations such as `ListImages`, `BatchGetImage`, and `GetDownloadUrlForLayer` to list and pull its images.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.imageIds[*].imageDigest`, `$.imageIds[*].imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:DescribeRepositories` | `$.registryId` |
| `ecr:GetAuthorizationToken` | `$.registryIds[*]` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |
| `ecr:InitiateLayerUpload` | `$.registryId`, `$.repositoryName` |
| `ecr:ListImages` | `$.registryId`, `$.repositoryName` |
| `ecr:PutImage` | `$.imageManifest`, `$.imageTag`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.Registry.4

My IAM principal, with IAM permissions on an untrusted Amazon ECR registry, can interact with the untrusted registry, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.ECR.Registry.2](#mitigationecrregistry2)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon ECR registry in an account outside your organization can grant your principals access through its repository policies or its registry permissions policy. The registry permissions policy can grant push and pull access only under registry policy v2. Your principals can then push container images, and any data packaged into them, to that registry or pull images from it.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:CompleteLayerUpload` | `$.registryId` |
| `ecr:InitiateLayerUpload` | `$.registryId` |
| `ecr:PutImage` | `$.imageManifest`, `$.registryId` |
| `ecr:PutReplicationConfiguration` | `$.replicationConfiguration.rules[*].destinations[*].registryId`, `$.replicationConfiguration.rules[*].repositoryFilters[*].filter` |
| `ecr:UploadLayerPart` | `$.layerPartBlob`, `$.registryId` |

### Threat.ECR.Registry.5

IAM principal, with IAM permissions on my Amazon ECR registry and access to an unexpected network, can interact with my registry from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.ECR.Registry.1](#mitigationecrregistry1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1537](https://attack.mitre.org/techniques/T1537/), [T1556.009](https://attack.mitre.org/techniques/T1556/009/), [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your Amazon ECR registry through the public Amazon ECR endpoints or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your Amazon ECR registry can perform operations such as changing its replication configuration, deleting its signing configuration, or rewriting its registry policy from an unexpected network.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:DeleteSigningConfiguration` | *(any parameter)* |
| `ecr:PutRegistryPolicy` | `$.policyText` |
| `ecr:PutReplicationConfiguration` | `$.replicationConfiguration.rules[*].destinations[*].region`, `$.replicationConfiguration.rules[*].destinations[*].registryId` |

### Threat.ECR.Registry.6

Untrusted IAM principal, that has been granted access to my Amazon ECR registry through its resource-based policy, can use my Amazon ECR registry.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.ECR.Registry.6](#mitigationecrregistry6)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1530](https://attack.mitre.org/techniques/T1530/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The registry policy on your Amazon ECR registry can grant Amazon ECR permissions to principals outside your organization. An account granted `ecr:ReplicateImage` and `ecr:CreateRepository` can set your account ID in its `$.replicationConfiguration.rules[*].destinations[*].registryId` to replicate its images into same-named repositories in your registry. Under registry policy v2, such principals can also call operations such as `BatchGetImage` and `GetDownloadUrlForLayer` to pull your images, or `PutImage` to write image manifests and tags.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.registryId` |
| `ecr:CreateRepository` | `$.registryId` |
| `ecr:GetDownloadUrlForLayer` | `$.registryId` |
| `ecr:PutImage` | `$.registryId` |
| `ecr:PutReplicationConfiguration` | `$.replicationConfiguration.rules[*].destinations[*].registryId` |

### Threat.ECR.Registry.7

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon ECR registry through its resource-based policy, may be able to cause that AWS service to interact with the registry using the principal's data or context.

**Impacts:** [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.ECR.Registry.7](#mitigationecrregistry7)

**Frameworks:** MITRE ATT&CK [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your Amazon ECR registry's resource-based policy can grant permissions such as `ecr:CreateRepository` and `ecr:BatchImportUpstreamImage` to an AWS service such as `omics.amazonaws.com`. An untrusted IAM principal who can configure that service may cause it to create repositories and import upstream images into your registry on their behalf.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:PutRegistryPolicy` | `$.policyText` |

### Threat.ECR.Repository.1

IAM principal, with IAM permissions to modify a repository policy governing an Amazon ECR repository, can make the repository inaccessible by modifying the repository resource-based policy.

**Impacts:** [Account Access Removal](../threat-impacts.md#account-access-removal), [Data Destruction](../threat-impacts.md#data-destruction)

**Mitigations:** [Mitigation.ECR.Repository.9](#mitigationecrrepository9)

**Frameworks:** MITRE ATT&CK [T1531](https://attack.mitre.org/techniques/T1531/)

**Scoping** (for [Data inaccessibility through resource-based policy lockout](../potential-threats.md#data-inaccessibility-through-resource-based-policy-lockout)): An IAM principal with permissions to modify your repository policy (`ecr:SetRepositoryPolicy`) can replace that policy with one that denies policy-management and image pull actions to all principals. The repository remains in place but unmanageable because setting `$.force` to `true` bypasses the lockout check, leaving its stored images and artifacts unreachable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:SetRepositoryPolicy` | `$.force`, `$.policyText`, `$.repositoryName` |

### Threat.ECR.Repository.2

IAM principal, with IAM permissions to create an Amazon ECR repository, can encrypt the repository's image layers and manifests with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.ECR.Repository.3](#mitigationecrrepository3)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon ECR repository chooses the KMS key that encrypts the repository's images by setting `$.encryptionConfiguration.kmsKey`. If that key material sits outside your control, its holder can later revoke or delete it and leave those images unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepository` | `$.encryptionConfiguration.kmsKey` |

### Threat.ECR.Repository.3

IAM principal, with IAM permissions to create or modify an Amazon ECR repository, can configure the repository without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.ECR.Repository.8](#mitigationecrrepository8)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon ECR repository can omit the required tags, or remove them later through `UntagResource`. A repository left without those tags still stores and serves container images and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepository` | `$.repositoryName`, `$.tags[*].Key`, `$.tags[*].Value` |
| `ecr:UntagResource` | `$.resourceArn`, `$.tagKeys[*]` |
| `resource-groups-tagging-api:UntagResources` | `$.ResourceARNList[*]`, `$.TagKeys[*]` |

### Threat.ECR.Repository.4

IAM principal, with IAM permissions to create an Amazon ECR repository, can encrypt its image layers and manifests with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.ECR.Repository.3](#mitigationecrrepository3)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon ECR repository chooses whether the AWS managed key protects its image layers and manifests at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepository` | `$.encryptionConfiguration.encryptionType`, `$.encryptionConfiguration.kmsKey` |

### Threat.ECR.Repository.5

Threat actor, with a method for enumerating publicly accessible Amazon ECR private repositories, or prior knowledge of an existing publicly accessible Amazon ECR private repository, can access an Amazon ECR private repository that has been configured to allow public access.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.ECR.Repository.4](#mitigationecrrepository4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An Amazon ECR private repository can be configured to allow access from any AWS account through a repository policy that grants image pull or push actions to all authenticated AWS users. A threat actor with knowledge of such an Amazon ECR private repository can then call operations such as `ListImages`, `BatchGetImage`, and `GetDownloadUrlForLayer` to list and pull images whose layers may contain proprietary code or embedded secrets, or upload layers and call `PutImage` to push images that your workloads may run.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchCheckLayerAvailability` | `$.registryId`, `$.repositoryName` |
| `ecr:BatchGetImage` | `$.imageIds[*].imageDigest`, `$.imageIds[*].imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:CompleteLayerUpload` | `$.registryId`, `$.repositoryName` |
| `ecr:DescribeImages` | `$.registryId`, `$.repositoryName` |
| `ecr:GetAuthorizationToken` | `$.registryIds[*]` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |
| `ecr:InitiateLayerUpload` | `$.registryId`, `$.repositoryName` |
| `ecr:ListImages` | `$.registryId`, `$.repositoryName` |
| `ecr:PutImage` | `$.imageManifest`, `$.imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:UploadLayerPart` | `$.layerPartBlob`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.Repository.6

IAM principal, with unintended IAM permissions to read image manifests and layers from an Amazon ECR repository where the service decrypts the data under a KMS grant, can read image manifests and layers in the repository because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.ECR.Repository.1](#mitigationecrrepository1), [Mitigation.ECR.Repository.5](#mitigationecrrepository5)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access through service-managed KMS grants](../potential-threats.md#unauthorized-data-access-through-service-managed-kms-grants)): Amazon ECR decrypts your image manifests and layers under a KMS grant it holds, so the key policy cannot restrict which principals read them through it. A customer managed key gives you auditing of its use, lifecycle control, and availability control, not a per-principal gate on image pulls.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.imageIds[*].imageDigest`, `$.imageIds[*].imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.Repository.7

My IAM principal, with IAM permissions on an untrusted Amazon ECR repository, can interact with the untrusted repository, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.ECR.Repository.2](#mitigationecrrepository2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon ECR repository in an account outside your organization can grant your principals access through its resource-based policy, the repository policy. Your principals with push permissions can then upload your data to that repository as image layers by calling operations such as `UploadLayerPart` and `PutImage`. Your principals with pull permissions can also retrieve image manifests and layers from that repository by calling operations such as `BatchGetImage` and `GetDownloadUrlForLayer`.

**Data perimeter:** `BatchGetImage` might require access to service-owned repositories, which are repositories that are managed in service accounts.

**Data perimeter:** `GetDownloadUrlForLayer` might require access to service-owned repositories, which are repositories that are managed in service accounts.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.registryId`, `$.repositoryName` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |
| `ecr:PutImage` | `$.imageManifest`, `$.registryId`, `$.repositoryName` |
| `ecr:UploadLayerPart` | `$.layerPartBlob`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.Repository.8

IAM principal, with IAM permissions on my Amazon ECR repository and access to an unexpected network, can interact with my repository from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.ECR.Repository.1](#mitigationecrrepository1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your Amazon ECR repository through the public Amazon ECR endpoints or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your repository can perform operations such as pulling images with `BatchGetImage` and `GetDownloadUrlForLayer`, deleting the repository with `DeleteRepository`, or rewriting its resource-based policy with `SetRepositoryPolicy` from an unexpected network.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.imageIds[*].imageTag`, `$.repositoryName` |
| `ecr:DeleteRepository` | `$.force`, `$.repositoryName` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.repositoryName` |
| `ecr:PutImage` | `$.imageManifest`, `$.imageTag`, `$.repositoryName` |
| `ecr:SetRepositoryPolicy` | `$.policyText`, `$.repositoryName` |

### Threat.ECR.Repository.9

Untrusted IAM principal, that has been granted access to my Amazon ECR repository through its resource-based policy, can use my repository.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.ECR.Repository.5](#mitigationecrrepository5)

**Frameworks:** MITRE ATT&CK [T1199](https://attack.mitre.org/techniques/T1199/), [T1530](https://attack.mitre.org/techniques/T1530/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The repository policy on your Amazon ECR repository can grant pull, push, and administrative access to principals outside your organization. Such a principal can call operations such as `BatchGetImage` and `GetDownloadUrlForLayer` to pull your images, along with any code, configuration, or secrets they contain. Depending on the actions granted, it can also push images, delete the repository and its images, or rewrite the policy to widen its access.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.imageIds[*].imageDigest`, `$.imageIds[*].imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:DeleteRepository` | `$.force`, `$.registryId`, `$.repositoryName` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |
| `ecr:PutImage` | `$.imageManifest`, `$.imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:SetRepositoryPolicy` | `$.policyText`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.Repository.10

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon ECR repository through its resource-based policy, may be able to cause that AWS service to interact with the repository using the principal's data or context.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.ECR.Repository.6](#mitigationecrrepository6)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/), [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your Amazon ECR repository's resource-based policy can grant permissions such as `ecr:BatchGetImage` and `ecr:GetDownloadUrlForLayer` to an AWS service such as `codebuild.amazonaws.com` or `lambda.amazonaws.com`. An untrusted IAM principal who can configure that service may cause it to pull images from your repository on their behalf.

**Request parameters**

| Operation | Parameters |
|---|---|
| `codebuild:CreateProject` | `$.environment.image`, `$.environment.imagePullCredentialsType` |
| `codebuild:StartBuild` | `$.imageOverride`, `$.imagePullCredentialsTypeOverride` |
| `codebuild:StartBuildBatch` | `$.imageOverride`, `$.imagePullCredentialsTypeOverride` |
| `codebuild:UpdateProject` | `$.environment.image`, `$.environment.imagePullCredentialsType` |
| `ecr:SetRepositoryPolicy` | `$.policyText` |
| `emr-serverless:CreateApplication` | `$.imageConfiguration.imageUri`, `$.workerTypeSpecifications{key}.imageConfiguration.imageUri` |
| `emr-serverless:UpdateApplication` | `$.imageConfiguration.imageUri`, `$.workerTypeSpecifications{key}.imageConfiguration.imageUri` |
| `lambda:CreateFunction` | `$.Code.ImageUri` |
| `lambda:UpdateFunctionCode` | `$.ImageUri` |

### Threat.ECR.Repository.11

IAM principal, with permissions to create an Amazon S3 presigned URL signed by the Amazon ECR service principal for a service-owned Amazon S3 bucket, can use the presigned URL to read the Amazon ECR repository's image layer's data in the service-owned Amazon S3 bucket while on an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.ECR.Repository.7](#mitigationecrrepository7)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1550.001](https://attack.mitre.org/techniques/T1550/001/)

**Scoping** (for [Unauthorized data access through service principal presigned URL](../potential-threats.md#unauthorized-data-access-through-service-principal-presigned-url)): Calling `GetDownloadUrlForLayer` for the Amazon ECR repository named in `$.repositoryName` returns an Amazon S3 presigned URL that Amazon ECR creates with a service principal identity. Anyone in possession of the URL can download your repository's image layer from a service-owned Amazon S3 bucket.

**Data perimeter:** `GetDownloadUrlForLayer` returns an Amazon S3 presigned URL that users can use to download Amazon ECR private image layers from service-owned buckets. The presigned URL is created with the Amazon ECR service account identity.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.RepositoryCreationTemplate.1

IAM principal, with IAM permissions to create or modify an Amazon ECR repository creation template, can encrypt the container images in the repositories created from the repository creation template with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or update your Amazon ECR repository creation template chooses the KMS key that encrypts the container images in its created repositories by setting `$.encryptionConfiguration.kmsKey`. If that key material sits outside your control, its holder can later revoke or delete it and leave those container images unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepositoryCreationTemplate` | `$.encryptionConfiguration.kmsKey` |
| `ecr:UpdateRepositoryCreationTemplate` | `$.encryptionConfiguration.kmsKey` |

### Threat.ECR.RepositoryCreationTemplate.2

IAM principal, with IAM permissions to create or modify an Amazon ECR repository creation template, can encrypt the contents of new repositories created from the repository creation template with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2), [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon ECR repository creation template chooses whether the AWS managed key protects the contents of new repositories created under the template's prefix at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepositoryCreationTemplate` | `$.encryptionConfiguration.encryptionType`, `$.encryptionConfiguration.kmsKey` |
| `ecr:UpdateRepositoryCreationTemplate` | `$.encryptionConfiguration.encryptionType`, `$.encryptionConfiguration.kmsKey` |

### Threat.ECR.RepositoryCreationTemplate.3

Threat actor, with a method for enumerating publicly accessible Amazon ECR private repositories created from a repository creation template, or prior knowledge of an existing publicly accessible Amazon ECR private repository created from a repository creation template, can access an Amazon ECR private repository, created from a repository creation template, that has been configured to allow public access.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An Amazon ECR private repository created from a repository creation template can be configured to allow access from any AWS account through the repository policy that the template applies to it, granting pull or push actions to a wildcard principal. A threat actor with knowledge of such an Amazon ECR repository can then call operations such as `BatchGetImage`, `GetDownloadUrlForLayer`, or `PutImage` on it to pull images from it or push images to it.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.imageIds[*].imageDigest`, `$.imageIds[*].imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:GetAuthorizationToken` | *(any parameter)* |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |
| `ecr:ListImages` | `$.registryId`, `$.repositoryName` |
| `ecr:PutImage` | `$.imageManifest`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.RepositoryCreationTemplate.4

IAM principal, with unintended IAM permissions to read container images from an Amazon ECR repository created from a repository creation template where the service decrypts the data under a KMS grant, can read container images in the repository because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Unauthorized data access through service-managed KMS grants](../potential-threats.md#unauthorized-data-access-through-service-managed-kms-grants)): Amazon ECR decrypts your container images under a KMS grant it holds, so the key policy cannot restrict which principals read them through it. The customer managed key your template specifies gives you audit, lifecycle control, and availability control, not a per-principal gate on reading the images.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.imageIds[*].imageDigest`, `$.imageIds[*].imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.RepositoryCreationTemplate.5

Untrusted IAM principal, that has been granted access to my Amazon ECR repository, created from a repository creation template, through its resource-based policy, can use my repository.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4)

**Frameworks:** MITRE ATT&CK [T1199](https://attack.mitre.org/techniques/T1199/), [T1530](https://attack.mitre.org/techniques/T1530/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy that your Amazon ECR repository creation template applies to the repositories it creates can grant access to principals outside your organization. Using permissions in its account, such a principal can pull images through operations such as `BatchGetImage` and `GetDownloadUrlForLayer`, or push them through the layer-upload operations and `PutImage`. If the policy grants broader actions, the principal can also delete a repository by calling `DeleteRepository` or rewrite its policy by calling `SetRepositoryPolicy`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:BatchGetImage` | `$.imageIds[*].imageDigest`, `$.imageIds[*].imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:DeleteRepository` | `$.force`, `$.registryId`, `$.repositoryName` |
| `ecr:GetDownloadUrlForLayer` | `$.layerDigest`, `$.registryId`, `$.repositoryName` |
| `ecr:PutImage` | `$.imageManifest`, `$.imageTag`, `$.registryId`, `$.repositoryName` |
| `ecr:SetRepositoryPolicy` | `$.policyText`, `$.registryId`, `$.repositoryName` |

### Threat.ECR.RepositoryCreationTemplate.6

Untrusted IAM principal, that has been granted access to my Amazon ECR repository creation template's IAM role through its trust policy, can assume my repository creation role and act with its permissions.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access), [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon ECR repository creation template designates an optional repository creation role through `$.customRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as creating and tagging repositories.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepositoryCreationTemplate` | `$.customRoleArn` |
| `ecr:UpdateRepositoryCreationTemplate` | `$.customRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.ECR.1

Amazon ECR service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.ECR.2](#threatecr2)

**Implemented by:** [Implementation.ECR.1](#implementationecr1), [Implementation.ECR.2](#implementationecr2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon ECR API calls from your VPCs can target repositories in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.ECR.2

Amazon ECR service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.ECR.1](#threatecr1)

**Implemented by:** [Implementation.ECR.3](#implementationecr3), [Implementation.ECR.4](#implementationecr4)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon ECR API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.ECR.PullThroughCacheRule.1

An Amazon ECR pull through cache rule's custom role should be assumed only by Amazon ECR acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.ECR.PullThroughCacheRule.2](#threatecrpullthroughcacherule2)

**Implemented by:** [Implementation.ECR.PullThroughCacheRule.1](#implementationecrpullthroughcacherule1), [Implementation.ECR.PullThroughCacheRule.2](#implementationecrpullthroughcacherule2), [Implementation.ECR.PullThroughCacheRule.3](#implementationecrpullthroughcacherule3), [Implementation.ECR.PullThroughCacheRule.4](#implementationecrpullthroughcacherule4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): When Amazon ECR pulls through a pull through cache rule from an Amazon ECR private registry in another AWS account, or from Amazon ECR Public premium content entitled to another account, it authenticates by assuming the custom role you pass in the `$.customRoleArn` request parameter instead of its service-linked role, and the role's trust policy specifies which principals can assume it. Allowing only Amazon ECR, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:CreatePullThroughCacheRule` | `$.customRoleArn` |
| `ecr:UpdatePullThroughCacheRule` | `$.customRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribePullThroughCacheRules` | `$.ecrRepositoryPrefixes[*]` |

### Mitigation.ECR.PullThroughCacheRule.2

An Amazon ECR pull through cache rule should only be configured with a trusted upstream registry

**Goal:** [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)

**Addresses:** [Threat.ECR.PullThroughCacheRule.1](#threatecrpullthroughcacherule1)

**Implemented by:** [Implementation.ECR.PullThroughCacheRule.5](#implementationecrpullthroughcacherule5), [Implementation.ECR.PullThroughCacheRule.6](#implementationecrpullthroughcacherule6), [Implementation.ECR.PullThroughCacheRule.7](#implementationecrpullthroughcacherule7)

**Scoping** (for [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)): An Amazon ECR pull through cache rule sets its upstream registry at creation through `$.upstreamRegistryUrl`, which can name upstream registries in another account or outside AWS. Restricting the upstream registry helps keep the images Amazon ECR caches in your private registry flowing only from trusted targets.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:CreatePullThroughCacheRule` | `$.upstreamRegistryUrl` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribePullThroughCacheRules` | `$.ecrRepositoryPrefixes[*]`, `$.registryId` |

### Mitigation.ECR.Registry.1

An Amazon ECR registry should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.ECR.Registry.5](#threatecrregistry5)

**Implemented by:** [Implementation.ECR.Registry.1](#implementationecrregistry1), [Implementation.ECR.Registry.2](#implementationecrregistry2), [Implementation.ECR.Registry.3](#implementationecrregistry3)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Amazon ECR API calls to your registry can originate from public IP addresses or from VPCs through interface VPC endpoints (powered by AWS PrivateLink), and your registry policy grants registry-level permissions. A network perimeter helps you confirm that your registry can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:PutRegistryPolicy` | `$.policyText` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRegistryPolicy` | *(any parameter)* |

### Mitigation.ECR.Registry.2

IAM principals should be restricted to accessing only trusted Amazon ECR registry resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.ECR.Registry.4](#threatecrregistry4)

**Implemented by:** [Implementation.ECR.Registry.4](#implementationecrregistry4)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A registry permissions policy or repository policy in another account's Amazon ECR private registry can grant your principals access to its repositories. With such a grant, your Amazon ECR API calls and Docker registry push and pull requests can target repositories in accounts outside your organization. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.ECR.Registry.3

An Amazon ECR registry permissions policy should limit permissions to a subset of IAM principals, rather than granting access to all IAM principals

**Goal:** [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)

**Addresses:** [Threat.ECR.Registry.3](#threatecrregistry3)

**Implemented by:** [Implementation.ECR.Registry.2](#implementationecrregistry2), [Implementation.ECR.Registry.5](#implementationecrregistry5), [Implementation.ECR.Registry.6](#implementationecrregistry6), [Implementation.ECR.Registry.7](#implementationecrregistry7)

**Scoping** (for [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)): An Amazon ECR registry can carry its own registry permissions policy that names the IAM principals allowed to perform actions on its repositories, set through `$.policyText`. Requiring explicit principal definitions rather than wildcard principals helps prevent the registry from inadvertently being made public or accessible to unintended actors.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:PutRegistryPolicy` | `$.policyText` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRegistryPolicy` | *(any parameter)* |

### Mitigation.ECR.Registry.4

An Amazon ECR registry should replicate container images to at least one other AWS Region

**Goal:** [Cross-Region Replication](../mitigation-goals.md#cross-region-replication)

**Addresses:** [Threat.ECR.Registry.2](#threatecrregistry2)

**Implemented by:** [Implementation.ECR.Registry.8](#implementationecrregistry8), [Implementation.ECR.Registry.9](#implementationecrregistry9)

**Scoping** (for [Cross-Region Replication](../mitigation-goals.md#cross-region-replication)): Private image replication, defined in your registry's replication configuration, copies newly pushed or restored container images to destination registries in other AWS Regions. Automated replication of that data to a different AWS Region supports multi-Region resiliency.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:PutReplicationConfiguration` | `$.replicationConfiguration.rules[*].destinations[*].region`, `$.replicationConfiguration.rules[*].destinations[*].registryId`, `$.replicationConfiguration.rules[*].repositoryFilters[*].filter`, `$.replicationConfiguration.rules[*].repositoryFilters[*].filterType` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribeRegistry` | *(any parameter)* |

### Mitigation.ECR.Registry.5

An Amazon ECR registry should only be configured with a trusted Amazon ECR private registry

**Goal:** [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)

**Addresses:** [Threat.ECR.Registry.1](#threatecrregistry1)

**Implemented by:** [Implementation.ECR.Registry.10](#implementationecrregistry10), [Implementation.ECR.Registry.11](#implementationecrregistry11), [Implementation.ECR.Registry.12](#implementationecrregistry12)

**Scoping** (for [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)): An Amazon ECR registry sets its replication destinations through `$.replicationConfiguration.rules[*].destinations[*].registryId`, which can name Amazon ECR private registries in another account. Restricting the replication destinations helps keep images pushed to your repositories flowing only to trusted targets.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:PutReplicationConfiguration` | `$.replicationConfiguration.rules[*].destinations[*].registryId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribeRegistry` | *(any parameter)* |

### Mitigation.ECR.Registry.6

An Amazon ECR registry should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.ECR.Registry.6](#threatecrregistry6)

**Implemented by:** [Implementation.ECR.Registry.13](#implementationecrregistry13), [Implementation.ECR.Registry.14](#implementationecrregistry14), [Implementation.ECR.Registry.15](#implementationecrregistry15), [Implementation.ECR.Registry.16](#implementationecrregistry16)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): Your Amazon ECR registry supports a resource-based policy, the registry policy, that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your registry to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:PutRegistryPolicy` | `$.policyText` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRegistryPolicy` | *(any parameter)* |

### Mitigation.ECR.Registry.7

An Amazon ECR registry should be accessed by an AWS service principal, such as the AWS HealthOmics service principal, only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.ECR.Registry.7](#threatecrregistry7)

**Implemented by:** [Implementation.ECR.Registry.17](#implementationecrregistry17), [Implementation.ECR.Registry.18](#implementationecrregistry18), [Implementation.ECR.Registry.19](#implementationecrregistry19), [Implementation.ECR.Registry.20](#implementationecrregistry20)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your registry can grant an AWS service principal, such as the AWS HealthOmics service principal (`omics.amazonaws.com`), permissions such as `ecr:CreateRepository` and `ecr:BatchImportUpstreamImage`. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:PutRegistryPolicy` | `$.policyText` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRegistryPolicy` | *(any parameter)* |

### Mitigation.ECR.Repository.1

An Amazon ECR repository should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.ECR.Repository.6](#threatecrrepository6), [Threat.ECR.Repository.8](#threatecrrepository8)

**Implemented by:** [Implementation.ECR.Repository.1](#implementationecrrepository1), [Implementation.ECR.Repository.2](#implementationecrrepository2), [Implementation.ECR.Repository.3](#implementationecrrepository3)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Amazon ECR API calls to your repository can originate from public IP addresses or VPCs, and its repository policy specifies which principals can make those calls and under what conditions. A network perimeter helps you confirm that your repository can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:SetRepositoryPolicy` | `$.policyText`, `$.repositoryName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRepositoryPolicy` | `$.repositoryName` |

### Mitigation.ECR.Repository.2

IAM principals should be restricted to accessing only trusted Amazon ECR repository resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.ECR.Repository.7](#threatecrrepository7)

**Implemented by:** [Implementation.ECR.Repository.4](#implementationecrrepository4)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A repository policy on an Amazon ECR repository in another account can grant your principals image push, image pull, and repository management access. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.ECR.Repository.3

An Amazon ECR repository should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.ECR.Repository.2](#threatecrrepository2), [Threat.ECR.Repository.4](#threatecrrepository4)

**Implemented by:** [Implementation.ECR.Repository.5](#implementationecrrepository5), [Implementation.ECR.Repository.6](#implementationecrrepository6), [ManagedControl.ECR.Repository.1](#managedcontrolecrrepository1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): When you call `CreateRepository`, the `$.encryptionConfiguration.kmsKey` request parameter names the KMS key that encrypts your repository's image layers and manifests at rest. You cannot change this setting after the repository is created. Using a customer managed key lets you audit its use and control its lifecycle, including disabling it to make the repository's images unavailable.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepository` | `$.encryptionConfiguration.kmsKey` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribeRepositories` | `$.repositoryNames[*]` |

### Mitigation.ECR.Repository.4

An Amazon ECR repository's repository policy should limit permissions to a subset of IAM principals, rather than granting access to all IAM principals

**Goal:** [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)

**Addresses:** [Threat.ECR.Repository.5](#threatecrrepository5)

**Implemented by:** [Implementation.ECR.Repository.2](#implementationecrrepository2), [Implementation.ECR.Repository.7](#implementationecrrepository7), [Implementation.ECR.Repository.8](#implementationecrrepository8), [Implementation.ECR.Repository.9](#implementationecrrepository9)

**Scoping** (for [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)): A repository can carry its own repository policy that names the IAM principals allowed to perform Amazon ECR actions, set through `$.policyText`. Requiring explicit principal definitions rather than wildcard principals helps prevent the repository from inadvertently being made public or accessible to unintended actors.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:SetRepositoryPolicy` | `$.policyText`, `$.repositoryName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRepositoryPolicy` | `$.repositoryName` |

### Mitigation.ECR.Repository.5

An Amazon ECR repository should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.ECR.Repository.6](#threatecrrepository6), [Threat.ECR.Repository.9](#threatecrrepository9)

**Implemented by:** [Implementation.ECR.Repository.10](#implementationecrrepository10), [Implementation.ECR.Repository.11](#implementationecrrepository11), [Implementation.ECR.Repository.12](#implementationecrrepository12), [Implementation.ECR.Repository.13](#implementationecrrepository13)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): Your Amazon ECR repository supports a repository policy, a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your repositories to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:DeleteRepositoryPolicy` | `$.repositoryName` |
| `ecr:SetRepositoryPolicy` | `$.policyText` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRepositoryPolicy` | `$.repositoryName` |

### Mitigation.ECR.Repository.6

An Amazon ECR repository should be accessed by an AWS service principal, such as the AWS CodeBuild service principal, only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.ECR.Repository.10](#threatecrrepository10)

**Implemented by:** [Implementation.ECR.Repository.14](#implementationecrrepository14), [Implementation.ECR.Repository.15](#implementationecrrepository15), [Implementation.ECR.Repository.16](#implementationecrrepository16), [Implementation.ECR.Repository.17](#implementationecrrepository17)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your repository can grant an AWS service principal, such as the AWS CodeBuild service principal (`codebuild.amazonaws.com`), actions such as `ecr:BatchGetImage` and `ecr:GetDownloadUrlForLayer`. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:SetRepositoryPolicy` | `$.policyText` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRepositoryPolicy` | `$.repositoryName` |

### Mitigation.ECR.Repository.7

Permissions to generate presigned URLs signed by the Amazon ECR service principal that grant access to an Amazon ECR repository's image layer should be restricted to select principals

**Goal:** [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url)

**Addresses:** [Threat.ECR.Repository.11](#threatecrrepository11)

**Implemented by:** [Implementation.ECR.Repository.18](#implementationecrrepository18), [Implementation.ECR.Repository.19](#implementationecrrepository19)

**Scoping** (for [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url)): Amazon ECR repositories' image layers are stored in service-owned Amazon S3 buckets and hold your containers' contents, including application code and dependencies. Restricting access to the layers helps you control who can read your code.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:SetRepositoryPolicy` | `$.policyText`, `$.repositoryName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRepositoryPolicy` | `$.repositoryName` |

### Mitigation.ECR.Repository.8

An Amazon ECR repository should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.ECR.Repository.3](#threatecrrepository3)

**Implemented by:** [Implementation.ECR.Repository.20](#implementationecrrepository20), [Implementation.ECR.Repository.21](#implementationecrrepository21), [Implementation.ECR.Repository.22](#implementationecrrepository22), [ManagedControl.ECR.Repository.2](#managedcontrolecrrepository2)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon ECR repository at creation through `$.tags[*].Key` and `$.tags[*].Value`, a list of key/value pairs on `CreateRepository`, or later by calling `TagResource`. Owner and purpose tags help track ownership and the business function each repository supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepository` | `$.repositoryName`, `$.tags[*].Key`, `$.tags[*].Value` |
| `ecr:TagResource` | `$.resourceArn`, `$.tags[*].Key`, `$.tags[*].Value` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:ListTagsForResource` | `$.resourceArn` |

### Mitigation.ECR.Repository.9

An Amazon ECR repository should be configured to disallow repository policy modifications that would remove all policy-management access for the repository

**Goal:** [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention)

**Addresses:** [Threat.ECR.Repository.1](#threatecrrepository1)

**Implemented by:** [Implementation.ECR.Repository.2](#implementationecrrepository2), [Implementation.ECR.Repository.23](#implementationecrrepository23)

**Scoping** (for [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention)): An Amazon ECR repository carries a resource-based policy, known as a repository policy, that governs both who can change or delete that policy and who can push and pull the repository's images. A policy write that removes all policy-management access can leave the repository unmanageable and its stored data inaccessible.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:SetRepositoryPolicy` | `$.force`, `$.policyText`, `$.repositoryName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:GetRepositoryPolicy` | `$.repositoryName` |

### Mitigation.ECR.RepositoryCreationTemplate.1

An Amazon ECR repository creation template's IAM role should be assumed only by Amazon ECR acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.ECR.RepositoryCreationTemplate.6](#threatecrrepositorycreationtemplate6)

**Implemented by:** [Implementation.ECR.RepositoryCreationTemplate.1](#implementationecrrepositorycreationtemplate1), [Implementation.ECR.RepositoryCreationTemplate.2](#implementationecrrepositorycreationtemplate2), [Implementation.ECR.RepositoryCreationTemplate.3](#implementationecrrepositorycreationtemplate3), [Implementation.ECR.RepositoryCreationTemplate.4](#implementationecrrepositorycreationtemplate4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You can pass a repository creation role to your repository creation template in the `$.customRoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon ECR, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepositoryCreationTemplate` | `$.customRoleArn` |
| `ecr:UpdateRepositoryCreationTemplate` | `$.customRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribeRepositoryCreationTemplates` | `$.prefixes[*]` |

### Mitigation.ECR.RepositoryCreationTemplate.2

An Amazon ECR repository created from a repository creation template should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.ECR.RepositoryCreationTemplate.1](#threatecrrepositorycreationtemplate1), [Threat.ECR.RepositoryCreationTemplate.2](#threatecrrepositorycreationtemplate2)

**Implemented by:** [Implementation.ECR.RepositoryCreationTemplate.5](#implementationecrrepositorycreationtemplate5), [Implementation.ECR.RepositoryCreationTemplate.6](#implementationecrrepositorycreationtemplate6), [ManagedControl.ECR.RepositoryCreationTemplate.1](#managedcontrolecrrepositorycreationtemplate1)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Your repository creation template's encryption configuration can name a customer managed key for repositories created by pull through cache, create on push, or replication. Using a customer managed key gives you control over the key's lifecycle and lets you audit its use. By disabling the key, you can stop Amazon ECR from decrypting images in those repositories.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepositoryCreationTemplate` | `$.encryptionConfiguration.kmsKey` |
| `ecr:UpdateRepositoryCreationTemplate` | `$.encryptionConfiguration.kmsKey` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribeRepositoryCreationTemplates` | `$.prefixes[*]` |

### Mitigation.ECR.RepositoryCreationTemplate.3

An Amazon ECR repository creation template's repository policy should limit permissions to a subset of IAM principals, rather than granting access to all IAM principals

**Goal:** [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)

**Addresses:** [Threat.ECR.RepositoryCreationTemplate.3](#threatecrrepositorycreationtemplate3)

**Implemented by:** [Implementation.ECR.RepositoryCreationTemplate.7](#implementationecrrepositorycreationtemplate7), [Implementation.ECR.RepositoryCreationTemplate.8](#implementationecrrepositorycreationtemplate8), [Implementation.ECR.RepositoryCreationTemplate.9](#implementationecrrepositorycreationtemplate9), [Implementation.ECR.RepositoryCreationTemplate.10](#implementationecrrepositorycreationtemplate10)

**Scoping** (for [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)): A repository creation template can carry its own repository policy that names the IAM principals allowed to access repositories created from it, set through `$.repositoryPolicy`. Requiring explicit principal definitions rather than wildcard principals helps prevent the repositories it creates from inadvertently being made public or accessible to unintended actors.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepositoryCreationTemplate` | `$.prefix`, `$.repositoryPolicy` |
| `ecr:UpdateRepositoryCreationTemplate` | `$.prefix`, `$.repositoryPolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribeRepositoryCreationTemplates` | `$.prefixes[*]` |

### Mitigation.ECR.RepositoryCreationTemplate.4

An Amazon ECR repository created from a repository creation template should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.ECR.RepositoryCreationTemplate.4](#threatecrrepositorycreationtemplate4), [Threat.ECR.RepositoryCreationTemplate.5](#threatecrrepositorycreationtemplate5)

**Implemented by:** [Implementation.ECR.RepositoryCreationTemplate.11](#implementationecrrepositorycreationtemplate11), [Implementation.ECR.RepositoryCreationTemplate.12](#implementationecrrepositorycreationtemplate12), [Implementation.ECR.RepositoryCreationTemplate.13](#implementationecrrepositorycreationtemplate13)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): A repository creation template supports a repository policy that specifies who can access the repositories created from it and what actions they can perform. The identity perimeter helps restrict access to your repositories to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepositoryCreationTemplate` | `$.repositoryPolicy` |
| `ecr:UpdateRepositoryCreationTemplate` | `$.repositoryPolicy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribeRepositoryCreationTemplates` | `$.prefixes[*]` |

### Mitigation.ECR.RepositoryCreationTemplate.5

An Amazon ECR repository creation template should encrypt new repositories by default with a customer managed KMS key

**Goal:** [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage)

**Addresses:** [Threat.ECR.RepositoryCreationTemplate.2](#threatecrrepositorycreationtemplate2)

**Implemented by:** [Implementation.ECR.RepositoryCreationTemplate.14](#implementationecrrepositorycreationtemplate14), [Implementation.ECR.RepositoryCreationTemplate.15](#implementationecrrepositorycreationtemplate15), [Implementation.ECR.RepositoryCreationTemplate.16](#implementationecrrepositorycreationtemplate16), [ManagedControl.ECR.RepositoryCreationTemplate.1](#managedcontrolecrrepositorycreationtemplate1)

**Scoping** (for [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage)): An Amazon ECR repository creation template carries the default KMS key for private repositories that Amazon ECR creates on your behalf under its prefix. Once set, that default applies a customer managed key to new repositories created without an explicit key.

**Configure via**

| Operation | Parameters |
|---|---|
| `ecr:CreateRepositoryCreationTemplate` | `$.encryptionConfiguration.encryptionType`, `$.encryptionConfiguration.kmsKey`, `$.prefix` |
| `ecr:UpdateRepositoryCreationTemplate` | `$.encryptionConfiguration.encryptionType`, `$.encryptionConfiguration.kmsKey`, `$.prefix` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ecr:DescribeRepositoryCreationTemplates` | `$.prefixes[*]` |

---

## Implementations

### Implementation.ECR.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |
| `ecr:*` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` |  |

**Implements:** [Mitigation.ECR.1](#mitigationecr1)

**Scoping** (for [Mitigation.ECR.1](#mitigationecr1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon ECR API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon ECR resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Data perimeter** (for [Mitigation.ECR.1](#mitigationecr1)): Services such as Amazon EKS, Amazon GuardDuty, and Amazon SageMaker host container images in Amazon ECR repositories that AWS service accounts own. These repositories are outside your organization. To let your workloads pull these images through the endpoint, list the service-owned repositories in the `Resource` element of your endpoint policy. Because the owning account ID can vary by AWS Region, you might need to list several account IDs.
- [Amazon ECR VPC endpoint policy example](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/ecr.api_endpoint_policy.json)
- [Service-owned resources](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_owned_resources.md)

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: Amazon ECR data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/ecr.api_endpoint_policy.json)

### Implementation.ECR.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `ecr:BatchDeleteImage`
- `ecr:BatchGetImage`
- `ecr:CompleteLayerUpload`
- `ecr:GetDownloadUrlForLayer`
- `ecr:InitiateLayerUpload`
- `ecr:PutImage`
- `ecr:SetRepositoryPolicy`
- `ecr:UploadLayerPart`

**Implements:** [Mitigation.ECR.1](#mitigationecr1)

**Scoping** (for [Mitigation.ECR.1](#mitigationecr1)): This implementation guidance recommends recording Amazon ECR API calls made through your VPC endpoints, which are logged with an `eventSource` of `ecr.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.ECR.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.ECR.2](#mitigationecr2)

**Scoping** (for [Mitigation.ECR.2](#mitigationecr2)): This implementation guidance recommends governing Amazon ECR API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon ECR API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: Amazon ECR data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/ecr.api_endpoint_policy.json)

### Implementation.ECR.4

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `ecr:BatchGetImage`
- `ecr:DeleteRepository`
- `ecr:GetDownloadUrlForLayer`
- `ecr:PutImage`
- `ecr:SetRepositoryPolicy`
- `ecr:UploadLayerPart`

**Implements:** [Mitigation.ECR.2](#mitigationecr2)

**Scoping** (for [Mitigation.ECR.2](#mitigationecr2)): This implementation guidance recommends recording Amazon ECR API calls made through your VPC endpoints, which are logged with an `eventSource` of `ecr.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.ECR.PullThroughCacheRule.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::PullThroughCacheRule`: `$.CustomRoleArn`

**Implements:** [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1)

**Scoping** (for [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1)): This implementation guidance recommends validating the trust policy of `$.CustomRoleArn`, your pull through cache rule's custom role, including source conditions on service principals, before provisioning. This helps prevent the pull through cache rule from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.PullThroughCacheRule.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `ecr:DescribePullThroughCacheRules`; check `$.pullThroughCacheRules[*].customRoleArn`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1)

**Scoping** (for [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1)): This implementation guidance recommends reading `$.pullThroughCacheRules[*].customRoleArn`, your pull through cache rule's custom role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.PullThroughCacheRule.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `pullthroughcache.ecr.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1)

**Scoping** (for [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1)): This implementation guidance recommends a trust policy that restricts assumption of your pull through cache rule's custom role, `$.customRoleArn`, to the `pullthroughcache.ecr.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon ECR from assuming the role on behalf of Amazon ECR resources in accounts outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.ECR.PullThroughCacheRule.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1)

**Scoping** (for [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon ECR pull through cache rule's custom role, `$.customRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.ECR.PullThroughCacheRule.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::PullThroughCacheRule`: `$.UpstreamRegistryUrl`, `$.UpstreamRepositoryPrefix`

**Implements:** [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2)

**Scoping** (for [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2)): This implementation guidance recommends validating `$.UpstreamRegistryUrl`, the upstream registry host, and `$.UpstreamRepositoryPrefix`, the upstream repository path, before provisioning. That check helps prevent an Amazon ECR pull through cache rule from being provisioned with an upstream registry URL with its repository path outside your organization's trust boundary.

**Data perimeter** (for [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2)): When a principal pulls an image through the rule, Amazon ECR retrieves it from the configured upstream registry on your behalf. A CloudFormation Hook helps prevent developers from setting `$.UpstreamRegistryUrl` on `AWS::ECR::PullThroughCacheRule` resources to a registry that does not belong to your organization.
- [AWS::ECR::PullThroughCacheRule resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecr-pullthroughcacherule.html)
- [UpstreamRegistryUrl property of AWS::ECR::PullThroughCacheRule](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecr-pullthroughcacherule.html#cfn-ecr-pullthroughcacherule-upstreamregistryurl)

### Implementation.ECR.PullThroughCacheRule.6

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `ecr:CreatePullThroughCacheRule` — `$.upstreamRegistryUrl`

**Implements:** [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2)

**Scoping** (for [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2)): This implementation guidance recommends recording `CreatePullThroughCacheRule` calls together with `$.upstreamRegistryUrl`, the rule's upstream registry URL. Recording those calls helps you detect a pull through cache rule configured with an upstream registry URL outside your organization, from which it sources cached container images.

**Data perimeter** (for [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2)): Monitoring `CreatePullThroughCacheRule` management events and their `$.upstreamRegistryUrl` request parameter helps you find rules that source images from untrusted upstream registries. A rule's upstream registry is set only when the rule is created. `UpdatePullThroughCacheRule` calls can't change it. When a call names an untrusted upstream registry, you can remediate the rule with responsive controls of your choice.
- [CreatePullThroughCacheRule upstreamRegistryUrl request parameter](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_CreatePullThroughCacheRule.html#ECR-CreatePullThroughCacheRule-request-upstreamRegistryUrl)
- [CreatePullThroughCacheRule API reference](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_CreatePullThroughCacheRule.html)

### Implementation.ECR.PullThroughCacheRule.7

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::PullThroughCacheRule`: `$.configuration.UpstreamRegistryUrl`

**Implements:** [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2)

**Scoping** (for [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2)): This implementation guidance recommends reading `$.configuration.UpstreamRegistryUrl`, the upstream registry that Amazon ECR caches images from, recorded on each pull through cache rule. Flagging an upstream registry URL you have not designated as trusted helps you detect image caching from registries outside your trust boundary.

### Implementation.ECR.Registry.1

*Resource policy — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.ECR.Registry.1](#mitigationecrregistry1)

**Scoping** (for [Mitigation.ECR.Registry.1](#mitigationecrregistry1)): This implementation guidance recommends governing Amazon ECR API calls against your private registry with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in its resource-based policy. These conditions help restrict registry and repository access to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** Confirm that resource-based policies grant access only to expected networks. As a defense-in-depth measure, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.ECR.Registry.2

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::RegistryPolicy`: `$.PolicyText`

**Implements:** [Mitigation.ECR.Registry.1](#mitigationecrregistry1), [Mitigation.ECR.Registry.3](#mitigationecrregistry3)

**Scoping** (for [Mitigation.ECR.Registry.3](#mitigationecrregistry3)): This implementation guidance recommends validating the registry policy declared in `$.PolicyText` for your private registry with a public-access check before provisioning the policy resource. A policy that can grant public access fails this check, helping prevent a public-access grant on your private registry from being provisioned.

**Scoping** (for [Mitigation.ECR.Registry.1](#mitigationecrregistry1)): This implementation guidance recommends validating `$.PolicyText`, your registry's resource-based policy, for network condition keys such as `aws:SourceVpc` and `aws:VpceOrgID` before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your Amazon ECR registry.

### Implementation.ECR.Registry.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.ECR.Registry.1](#mitigationecrregistry1)

**Scoping** (for [Mitigation.ECR.Registry.1](#mitigationecrregistry1)): This implementation guidance recommends governing Amazon ECR API calls against your repositories in your registry, including access your registry permissions policy grants, with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in a resource control policy (RCP). These conditions help restrict access to your registry's repositories to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks at scale, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)
- [RCP sample: network perimeter policy with aws:VpceOrgID](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/network_perimeter_vpceorgid_rcp.json)

### Implementation.ECR.Registry.4

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.ECR.Registry.2](#mitigationecrregistry2)

**Scoping** (for [Mitigation.ECR.Registry.2](#mitigationecrregistry2)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon ECR API calls. As a result, your identities are restricted from accessing registries outside your organization, except through replication that uses a service-linked role, which SCPs do not restrict and your registry's replication configuration controls.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.ECR.Registry.5

*Resource policy — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:BatchCheckLayerAvailability`, `ecr:BatchGetImage`, `ecr:BatchImportUpstreamImage`, `ecr:CompleteLayerUpload`, `ecr:CreateRepository`, `ecr:DescribeImages`, `ecr:DescribeRepositories`, `ecr:GetDownloadUrlForLayer`, `ecr:GetImageCopyStatus`, `ecr:InitiateLayerUpload`, `ecr:ListImages`, `ecr:PutImage`, `ecr:ReplicateImage`, `ecr:UploadLayerPart` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:PrincipalAccount` |

**Implements:** [Mitigation.ECR.Registry.3](#mitigationecrregistry3)

**Scoping** (for [Mitigation.ECR.Registry.3](#mitigationecrregistry3)): This implementation guidance recommends governing pull, push, and replication access in your private registry's registry permissions policy, `$.policyText`, with the `aws:PrincipalAccount` condition key. As a result, principals outside the accounts you name are restricted from pulling, pushing, or replicating images through this policy.

**Reference:** Confirm that resource-based policies grant access only to authorized identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.ECR.Registry.6

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::RegistryPolicy`: `$.configuration.PolicyText`

**Implements:** [Mitigation.ECR.Registry.3](#mitigationecrregistry3)

**Scoping** (for [Mitigation.ECR.Registry.3](#mitigationecrregistry3)): This implementation guidance recommends evaluating the registry permissions policy of your private registry at `$.configuration.PolicyText` for grants to a wildcard principal. Flagging a registry whose policy grants access to a wildcard principal without an organization condition helps you detect a policy that can grant public access.

### Implementation.ECR.Registry.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.ECR.Registry.3](#mitigationecrregistry3)

**Scoping** (for [Mitigation.ECR.Registry.3](#mitigationecrregistry3)): This implementation guidance recommends governing Amazon ECR API calls against your Amazon ECR private registry resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services that access them on your behalf (`aws:PrincipalIsAWSService`). As a result, principals outside your organization are restricted from accessing your Amazon ECR private registry resources, even when a private registry's registry permissions policy specifies a wildcard principal.

**Reference:** To restrict access to trusted identities at scale, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)
- [RCP sample: restrict resource access to principals in the same organizational unit](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Establish-intra-organization-boundaries/Deny-access-to-resources-in-an-organizational-unit%2Cexcept-for-principals-from-the-same-or-specified-organizational-unit.json)

### Implementation.ECR.Registry.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::ReplicationConfiguration`: `$.ReplicationConfiguration.Rules[*].Destinations[*].Region`

**Implements:** [Mitigation.ECR.Registry.4](#mitigationecrregistry4)

**Scoping** (for [Mitigation.ECR.Registry.4](#mitigationecrregistry4)): This implementation guidance recommends validating, before provisioning, that `$.ReplicationConfiguration.Rules[*].Destinations[*].Region`, the destination Region of a replication rule, names an AWS Region other than the stack's own. This helps address the mitigation by preventing the Amazon ECR replication configuration from being provisioned without a replica in another AWS Region.

### Implementation.ECR.Registry.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `ecr:DescribeRegistry`; check `$.replicationConfiguration.rules[*].destinations[*].region`, `$.replicationConfiguration.rules[*].destinations[*].registryId`, `$.replicationConfiguration.rules[*].repositoryFilters[*].filter`

**Implements:** [Mitigation.ECR.Registry.4](#mitigationecrregistry4)

**Scoping** (for [Mitigation.ECR.Registry.4](#mitigationecrregistry4)): This implementation guidance recommends flagging a private registry whose `$.replicationConfiguration.rules[*].destinations[*].region`, the destination Regions of its replication rules, names no AWS Region other than the registry's own Region. Flagging those private registries helps address the mitigation by surfacing data that has no replica in another AWS Region.

### Implementation.ECR.Registry.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::ReplicationConfiguration`: `$.ReplicationConfiguration.Rules[*].Destinations[*].RegistryId`

**Implements:** [Mitigation.ECR.Registry.5](#mitigationecrregistry5)

**Scoping** (for [Mitigation.ECR.Registry.5](#mitigationecrregistry5)): This implementation guidance recommends validating `$.ReplicationConfiguration.Rules[*].Destinations[*].RegistryId`, the account ID of each destination registry, before provisioning. That check helps prevent an Amazon ECR registry from being provisioned with an Amazon ECR private registry outside your organization's trust boundary.

**Data perimeter** (for [Mitigation.ECR.Registry.5](#mitigationecrregistry5)): You can use CloudFormation Hooks on the `AWS::ECR::ReplicationConfiguration` resource to support your resource perimeter. The hook helps prevent developers from specifying replication destinations that do not belong to your organization. Service control policies (SCPs) do not restrict the image copy that Amazon ECR performs on your behalf. This check helps keep your replicated images on trusted resources.
- [AWS::ECR::ReplicationConfiguration resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecr-replicationconfiguration.html)
- [ReplicationConfiguration property of AWS::ECR::ReplicationConfiguration](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-ecr-replicationconfiguration.html#cfn-ecr-replicationconfiguration-replicationconfiguration)

### Implementation.ECR.Registry.11

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `ecr:PutReplicationConfiguration` — `$.replicationConfiguration.rules[*].destinations[*].registryId`

**Implements:** [Mitigation.ECR.Registry.5](#mitigationecrregistry5)

**Scoping** (for [Mitigation.ECR.Registry.5](#mitigationecrregistry5)): This implementation guidance recommends recording `PutReplicationConfiguration` calls together with `$.replicationConfiguration.rules[*].destinations[*].registryId`, the AWS account ID of each destination private registry. Recording those calls helps you detect an Amazon ECR registry configured with an Amazon ECR private registry account ID outside your organization, to which it replicates pushed images.

**Data perimeter** (for [Mitigation.ECR.Registry.5](#mitigationecrregistry5)): Use AWS CloudTrail management events to monitor `PutReplicationConfiguration` calls in every Region of your environment. Review the destinations each call sets, including `$.replicationConfiguration.rules[*].destinations[*].registryId`, the account ID of each receiving private registry. When a destination account is outside your organization, remediate with the responsive controls of your choice.
- [Amazon ECR API Reference: PutReplicationConfiguration](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_PutReplicationConfiguration.html)
- [Amazon ECR API Reference: ReplicationRule destinations](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_ReplicationRule.html#ECR-Type-ReplicationRule-destinations)

### Implementation.ECR.Registry.12

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::ReplicationConfiguration`: `$.configuration.ReplicationConfiguration.Rules[*].Destinations[*].RegistryId`

**Implements:** [Mitigation.ECR.Registry.5](#mitigationecrregistry5)

**Scoping** (for [Mitigation.ECR.Registry.5](#mitigationecrregistry5)): This implementation guidance recommends reading `$.configuration.ReplicationConfiguration.Rules[*].Destinations[*].RegistryId`, the account ID of each destination registry in your replication rules, recorded on each Amazon ECR registry. Flagging a destination Amazon ECR private registry you have not designated as trusted helps you detect image replication to registries outside your trust boundary.

### Implementation.ECR.Registry.13

*Resource policy — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.Registry.6](#mitigationecrregistry6)

**Scoping** (for [Mitigation.ECR.Registry.6](#mitigationecrregistry6)): This implementation guidance recommends governing Amazon ECR API calls against your registry with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your registry.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.ECR.Registry.14

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::RegistryPolicy`: `$.PolicyText`

**Implements:** [Mitigation.ECR.Registry.6](#mitigationecrregistry6)

**Scoping** (for [Mitigation.ECR.Registry.6](#mitigationecrregistry6)): This implementation guidance recommends validating `$.PolicyText`, the resource-based policy for your Amazon ECR private registry, before provisioning your private registry policy. The hook helps prevent a policy that can grant access beyond your reference policy, permissions you specify such as named Amazon ECR actions, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.Registry.15

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::RegistryPolicy`: `$.configuration.PolicyText`

**Implements:** [Mitigation.ECR.Registry.6](#mitigationecrregistry6)

**Scoping** (for [Mitigation.ECR.Registry.6](#mitigationecrregistry6)): This implementation guidance recommends reading `$.configuration.PolicyText`, your private registry's resource-based policy, and evaluating it for access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your Amazon ECR private registry that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.Registry.16

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.Registry.6](#mitigationecrregistry6)

**Scoping** (for [Mitigation.ECR.Registry.6](#mitigationecrregistry6)): This implementation guidance recommends governing Amazon ECR API calls against your resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your resources.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.ECR.Registry.17

*Resource policy — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:BatchImportUpstreamImage`, `ecr:CreateRepository` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.ECR.Registry.7](#mitigationecrregistry7)

**Scoping** (for [Mitigation.ECR.Registry.7](#mitigationecrregistry7)): This implementation guidance recommends governing `ecr:CreateRepository` and `ecr:BatchImportUpstreamImage` on your Amazon ECR registry with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from creating repositories and importing upstream images into your registry.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.ECR.Registry.18

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::RegistryPolicy`: `$.PolicyText`

**Implements:** [Mitigation.ECR.Registry.7](#mitigationecrregistry7)

**Scoping** (for [Mitigation.ECR.Registry.7](#mitigationecrregistry7)): This implementation guidance recommends validating `$.PolicyText`, your Amazon ECR registry's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.Registry.19

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::RegistryPolicy`: `$.configuration.PolicyText`

**Implements:** [Mitigation.ECR.Registry.7](#mitigationecrregistry7)

**Scoping** (for [Mitigation.ECR.Registry.7](#mitigationecrregistry7)): This implementation guidance recommends reading `$.configuration.PolicyText`, your Amazon ECR registry's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.Registry.20

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.Registry.7](#mitigationecrregistry7)

**Scoping** (for [Mitigation.ECR.Registry.7](#mitigationecrregistry7)): This implementation guidance recommends restricting Amazon ECR API calls AWS services make against your registries on your behalf (`aws:PrincipalIsAWSService`) with the `aws:SourceOrgID` and `aws:SourceAccount` condition keys in a resource control policy (RCP). These conditions help prevent AWS services from accessing your registries on behalf of resources outside your organization, regardless of what each registry's resource-based policy grants.

**Reference:** To restrict service access to your resources at scale, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. These keys are included in the request context only for requests by AWS service principals, so apply them when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: enforce controls on AWS services that use service principals](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Restrict-resource-access-patterns/Enforce-controls-on-AWS-services-that-use-service-principals-to-access-your-resources.json)

### Implementation.ECR.Repository.1

*Resource policy — Preventive*

Attaches to `AWS::ECR::Repository` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.ECR.Repository.1](#mitigationecrrepository1)

**Scoping** (for [Mitigation.ECR.Repository.1](#mitigationecrrepository1)): This implementation guidance recommends governing Amazon ECR API calls against your repository with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in its resource-based policy. These conditions help restrict those calls to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** Confirm that resource-based policies grant access only to expected networks. As a defense-in-depth measure, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.ECR.Repository.2

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::Repository`: `$.RepositoryPolicyText`

**Implements:** [Mitigation.ECR.Repository.1](#mitigationecrrepository1), [Mitigation.ECR.Repository.4](#mitigationecrrepository4), [Mitigation.ECR.Repository.9](#mitigationecrrepository9)

**Scoping** (for [Mitigation.ECR.Repository.9](#mitigationecrrepository9)): This implementation guidance recommends validating `$.RepositoryPolicyText`, the repository policy, before provisioning. When the policy removes all policy-management access, the AWS CloudFormation stack operation fails with an error that names the `force` parameter. Checking that the policy keeps `ecr:SetRepositoryPolicy` access in place helps prevent the stack operation from failing during provisioning.

**Scoping** (for [Mitigation.ECR.Repository.1](#mitigationecrrepository1)): This implementation guidance recommends validating `$.RepositoryPolicyText`, your repository's resource-based policy, for network condition keys such as `aws:SourceVpc` and `aws:VpceOrgID` before provisioning your repository. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your repository.

**Scoping** (for [Mitigation.ECR.Repository.4](#mitigationecrrepository4)): This implementation guidance recommends validating the repository policy declared in `$.RepositoryPolicyText` for your Amazon ECR repository with a public-access check before provisioning the repository. A policy that can grant public access fails this check, helping prevent a public-access grant on your repository from being provisioned.

### Implementation.ECR.Repository.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.ECR.Repository.1](#mitigationecrrepository1)

**Scoping** (for [Mitigation.ECR.Repository.1](#mitigationecrrepository1)): This implementation guidance recommends governing Amazon ECR API calls against your repositories with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in a resource control policy (RCP). These conditions help restrict access to your repositories to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks at scale, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)
- [RCP sample: network perimeter policy with aws:VpceOrgID](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/network_perimeter_vpceorgid_rcp.json)

### Implementation.ECR.Repository.4

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.ECR.Repository.2](#mitigationecrrepository2)

**Scoping** (for [Mitigation.ECR.Repository.2](#mitigationecrrepository2)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon ECR API calls. As a result, your identities are restricted from accessing repositories outside your organization, except through cross-account replication by a service-linked role, which SCPs do not restrict and your registry's replication configuration controls.

**Data perimeter** (for [Mitigation.ECR.Repository.2](#mitigationecrrepository2)): Services such as Amazon EKS, Amazon GuardDuty, and Amazon SageMaker AI host container images in Amazon ECR repositories that AWS service accounts own. Your identities pull these images from repositories outside your organization. Listing these service-owned repositories in the `NotResource` element, as the default resource perimeter service control policy (SCP) does, helps keep those pulls working. The owning account ID can vary by AWS Region.
- [Default resource perimeter SCP example](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)
- [Service-owned resources your identities might access](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_owned_resources.md)

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.ECR.Repository.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::Repository`: `$.EncryptionConfiguration.KmsKey`, `$.EncryptionConfiguration.EncryptionType`

**Implements:** [Mitigation.ECR.Repository.3](#mitigationecrrepository3)

**Scoping** (for [Mitigation.ECR.Repository.3](#mitigationecrrepository3)): This implementation guidance recommends validating `$.EncryptionConfiguration.KmsKey`, the KMS key that encrypts your repository contents, and `$.EncryptionConfiguration.EncryptionType` set to `KMS` or `KMS_DSSE` before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon ECR repository from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.ECR.Repository.6

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::Repository`: `$.configuration.RepositoryName`

**Implements:** [Mitigation.ECR.Repository.3](#mitigationecrrepository3)

**Scoping** (for [Mitigation.ECR.Repository.3](#mitigationecrrepository3)): This implementation guidance recommends reading `$.repositories[*].encryptionConfiguration.kmsKey`, the KMS key that encrypts your repository's image layers and manifests, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging Amazon ECR repositories whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.ECR.Repository.7

*Resource policy — Preventive*

Attaches to `AWS::ECR::Repository` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:BatchCheckLayerAvailability`, `ecr:BatchGetImage`, `ecr:BatchImportUpstreamImage`, `ecr:CompleteLayerUpload`, `ecr:DescribeImages`, `ecr:GetDownloadUrlForLayer`, `ecr:InitiateLayerUpload`, `ecr:ListImages`, `ecr:PutImage`, `ecr:UploadLayerPart` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:PrincipalAccount` |

**Implements:** [Mitigation.ECR.Repository.4](#mitigationecrrepository4)

**Scoping** (for [Mitigation.ECR.Repository.4](#mitigationecrrepository4)): This implementation guidance recommends governing pull, push, and listing access in your repository's repository policy, `$.policyText`, with the `aws:PrincipalAccount` condition key. As a result, principals outside the accounts you name are restricted from pulling, pushing, or listing your images.

**Reference:** Confirm that resource-based policies grant access only to authorized identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.ECR.Repository.8

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::Repository`: `$.configuration.RepositoryPolicyText`

**Implements:** [Mitigation.ECR.Repository.4](#mitigationecrrepository4)

**Scoping** (for [Mitigation.ECR.Repository.4](#mitigationecrrepository4)): This implementation guidance recommends evaluating the repository policy recorded at `$.configuration.RepositoryPolicyText` on your repository's configuration item for grants to a wildcard principal. Flagging an Amazon ECR repository whose policy grants access to a wildcard principal without an organization condition helps you detect a policy that can grant public access.

### Implementation.ECR.Repository.9

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.ECR.Repository.4](#mitigationecrrepository4)

**Scoping** (for [Mitigation.ECR.Repository.4](#mitigationecrrepository4)): This implementation guidance recommends governing Amazon Elastic Container Registry (Amazon ECR) API calls against your Amazon ECR private registry resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services that access them on your behalf (`aws:PrincipalIsAWSService`). As a result, principals outside your organization are restricted from accessing your Amazon ECR private registry resources, even when a repository's repository policy specifies a wildcard principal.

**Reference:** To restrict access to trusted identities at scale, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)
- [RCP sample: restrict resource access to principals in the same organizational unit](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Establish-intra-organization-boundaries/Deny-access-to-resources-in-an-organizational-unit%2Cexcept-for-principals-from-the-same-or-specified-organizational-unit.json)

### Implementation.ECR.Repository.10

*Resource policy — Preventive*

Attaches to `AWS::ECR::Repository` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `ecr:*` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.Repository.5](#mitigationecrrepository5)

**Scoping** (for [Mitigation.ECR.Repository.5](#mitigationecrrepository5)): This implementation guidance recommends governing Amazon ECR API calls against your repository with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your repository.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.ECR.Repository.11

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::Repository`: `$.RepositoryPolicyText`

**Implements:** [Mitigation.ECR.Repository.5](#mitigationecrrepository5)

**Scoping** (for [Mitigation.ECR.Repository.5](#mitigationecrrepository5)): This implementation guidance recommends validating `$.RepositoryPolicyText`, the repository policy that serves as your repository's resource-based policy, before provisioning an Amazon ECR private repository. The hook helps prevent a policy that can grant access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.Repository.12

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::Repository`: `$.configuration.RepositoryPolicyText`

**Implements:** [Mitigation.ECR.Repository.5](#mitigationecrrepository5)

**Scoping** (for [Mitigation.ECR.Repository.5](#mitigationecrrepository5)): This implementation guidance recommends reading `$.configuration.RepositoryPolicyText`, your repository's resource-based policy, and evaluating it for access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your Amazon ECR repository that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.Repository.13

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.Repository.5](#mitigationecrrepository5)

**Scoping** (for [Mitigation.ECR.Repository.5](#mitigationecrrepository5)): This implementation guidance recommends governing Amazon ECR API calls against your repositories with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your repositories.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.ECR.Repository.14

*Resource policy — Preventive*

Attaches to `AWS::ECR::Repository` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:BatchCheckLayerAvailability`, `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.ECR.Repository.6](#mitigationecrrepository6)

**Scoping** (for [Mitigation.ECR.Repository.6](#mitigationecrrepository6)): This implementation guidance recommends governing `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`, and `ecr:BatchCheckLayerAvailability` on your Amazon ECR repository with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from pulling images from your repository.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.ECR.Repository.15

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::Repository`: `$.RepositoryPolicyText`

**Implements:** [Mitigation.ECR.Repository.6](#mitigationecrrepository6)

**Scoping** (for [Mitigation.ECR.Repository.6](#mitigationecrrepository6)): This implementation guidance recommends validating `$.RepositoryPolicyText`, your Amazon ECR repository's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.Repository.16

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::Repository`: `$.configuration.RepositoryPolicyText`

**Implements:** [Mitigation.ECR.Repository.6](#mitigationecrrepository6)

**Scoping** (for [Mitigation.ECR.Repository.6](#mitigationecrrepository6)): This implementation guidance recommends reading `$.configuration.RepositoryPolicyText`, your Amazon ECR repository's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.Repository.17

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.Repository.6](#mitigationecrrepository6)

**Scoping** (for [Mitigation.ECR.Repository.6](#mitigationecrrepository6)): This implementation guidance recommends restricting Amazon ECR API calls AWS services make against your repositories on your behalf (`aws:PrincipalIsAWSService`) with the `aws:SourceOrgID` and `aws:SourceAccount` condition keys in a resource control policy (RCP). These conditions help prevent AWS services from accessing your repositories on behalf of resources outside your organization, regardless of what each repository's resource-based policy grants.

**Reference:** To restrict service access to your resources at scale, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. These keys are included in the request context only for requests by AWS service principals, so apply them when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: enforce controls on AWS services that use service principals](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Restrict-resource-access-patterns/Enforce-controls-on-AWS-services-that-use-service-principals-to-access-your-resources.json)

### Implementation.ECR.Repository.18

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `ecr:DeleteRepositoryPolicy`
- `ecr:GetDownloadUrlForLayer`
- `ecr:SetRepositoryPolicy` — `$.policyText`

**Implements:** [Mitigation.ECR.Repository.7](#mitigationecrrepository7)

**Scoping** (for [Mitigation.ECR.Repository.7](#mitigationecrrepository7)): This implementation guidance recommends flagging `SetRepositoryPolicy` calls that set `$.policyText`, the repository policy document, and `DeleteRepositoryPolicy` calls that remove it. Flagging these management events helps you detect repository policy changes that broaden which principals can download your container image layers through the presigned URLs that `GetDownloadUrlForLayer` returns.

**Data perimeter** (for [Mitigation.ECR.Repository.7](#mitigationecrrepository7)): This implementation guidance also recommends monitoring `GetDownloadUrlForLayer` calls, which return presigned URLs for downloading your container image layers. Amazon ECR signs these URLs, so anyone who obtains one may be able to download that image layer from an unexpected network. Review the `userIdentity` field of each event, and respond to principals you did not expect by using remediation controls you choose. These calls are read-only management events, so your trail needs to log read events to record them.
- [Amazon ECR GetDownloadUrlForLayer API reference](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_GetDownloadUrlForLayer.html)

### Implementation.ECR.Repository.19

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:GetDownloadUrlForLayer` | `*` | `aws:PrincipalTag/dp:exclude:network` (alternatives: `aws:PrincipalArn`) |

**Implements:** [Mitigation.ECR.Repository.7](#mitigationecrrepository7)

**Scoping** (for [Mitigation.ECR.Repository.7](#mitigationecrrepository7)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:network` condition key in a service control policy (SCP) to govern the `ecr:GetDownloadUrlForLayer` permission on your repositories. This condition helps prevent principals in your organization without this tag from obtaining the presigned Amazon S3 URLs that Amazon ECR signs for downloading your image layers. You can use `aws:PrincipalArn` instead to designate the principals that may obtain these URLs.

**Data perimeter** (for [Mitigation.ECR.Repository.7](#mitigationecrrepository7)): Amazon ECR, not your IAM principal, signs the layer download URL that a `GetDownloadUrlForLayer` call returns. Network perimeter conditions on your principals therefore do not apply when that URL is used. Principals in your organization without the `dp:exclude:network` tag, which marks principals exempt from your network perimeter, are restricted from obtaining these URLs. Each image pull calls `GetDownloadUrlForLayer` for every uncached layer, so apply this restriction when your images must be downloadable only from your expected networks. Because the `dp:exclude:network` tag also exempts a principal from your default network perimeter control, apply it only to principals you intend to exempt from both restrictions. Protect this tag from unauthorized changes because the policy relies on it for authorization.
- [Amazon ECR GetDownloadUrlForLayer API reference](https://docs.aws.amazon.com/AmazonECR/latest/APIReference/API_GetDownloadUrlForLayer.html)
- [Data perimeter example SCP: restrict_presignedURL_scp.json](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_presignedURL_scp.json)

**Reference:** To restrict access to select principals, use the `aws:PrincipalArn` or `aws:PrincipalTag/tag-key` condition keys. Use `aws:PrincipalArn` to specify the Amazon Resource Names (ARNs) of the principals. Those ARNs can follow a naming convention or an IAM path that scopes the restriction to a set of principals without enumerating each one. Use `aws:PrincipalTag/tag-key` to identify those principals by a tag attached to them. Choose the condition key that matches your IAM policy management strategy.

### Implementation.ECR.Repository.20

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::Repository`: `$.Tags[*].Key`, `$.Tags[*].Value`

**Implements:** [Mitigation.ECR.Repository.8](#mitigationecrrepository8)

**Scoping** (for [Mitigation.ECR.Repository.8](#mitigationecrrepository8)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` and `$.Tags[*].Value` declare owner and purpose tags. Requiring those tags helps prevent an Amazon ECR repository that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.ECR.Repository.21

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::Repository`: `$.configuration.Tags[*].Key`, `$.configuration.Tags[*].Value`

**Implements:** [Mitigation.ECR.Repository.8](#mitigationecrrepository8)

**Scoping** (for [Mitigation.ECR.Repository.8](#mitigationecrrepository8)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Amazon ECR repository and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon ECR repository to an accountable owner and the business function it supports.

### Implementation.ECR.Repository.22

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:CreateRepository` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `ecr:TagResource` | `arn:aws:ecr:*:*:repository/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `ecr:UntagResource` | `arn:aws:ecr:*:*:repository/*` | `aws:TagKeys` |

**Implements:** [Mitigation.ECR.Repository.8](#mitigationecrrepository8)

**Scoping** (for [Mitigation.ECR.Repository.8](#mitigationecrrepository8)): This implementation guidance recommends restricting `ecr:CreateRepository` and `ecr:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon ECR repository without the owner and purpose tag keys, or removing them through `ecr:UntagResource`. When no repository creation template matches, these conditions also help prevent the first pull through a pull through cache rule from creating a repository. That pull's `BatchGetImage` call returns `RepositoryNotFoundException`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.ECR.Repository.23

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `ecr:SetRepositoryPolicy` — `$.force` = `true`, `$.policyText`

**Implements:** [Mitigation.ECR.Repository.9](#mitigationecrrepository9)

**Scoping** (for [Mitigation.ECR.Repository.9](#mitigationecrrepository9)): This implementation guidance recommends recording `SetRepositoryPolicy` calls for your Amazon ECR repository that set `$.force`, the bypass flag, and capturing `$.policyText`, the policy document. Recording those calls helps you detect and respond to an attempt to leave your Amazon ECR repository unmanageable.

### Implementation.ECR.RepositoryCreationTemplate.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::RepositoryCreationTemplate`: `$.CustomRoleArn`

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1)): This implementation guidance recommends validating the trust policy of `$.CustomRoleArn`, your repository creation template's IAM role, before provisioning. This helps prevent the repository creation template from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policy you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.RepositoryCreationTemplate.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `ecr:DescribeRepositoryCreationTemplates`; check `$.repositoryCreationTemplates[*].customRoleArn`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1)): This implementation guidance recommends reading `$.repositoryCreationTemplates[*].customRoleArn`, your repository creation template's IAM role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policy, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.RepositoryCreationTemplate.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `ecr.amazonaws.com` | `sts:AssumeRole` |  |

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon ECR repository creation template's repository creation role, `$.customRoleArn`, to the `ecr.amazonaws.com` service principal.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

### Implementation.ECR.RepositoryCreationTemplate.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon ECR repository creation template's IAM role, `$.customRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.ECR.RepositoryCreationTemplate.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::RepositoryCreationTemplate`: `$.EncryptionConfiguration.KmsKey`, `$.EncryptionConfiguration.EncryptionType`

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2)): This implementation guidance recommends validating `$.EncryptionConfiguration.KmsKey`, the KMS key that encrypts repositories created from the template, and `$.EncryptionConfiguration.EncryptionType` set to `KMS` or `KMS_DSSE` before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon ECR repository creation template from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.ECR.RepositoryCreationTemplate.6

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::RepositoryCreationTemplate`: `$.configuration.EncryptionConfiguration.EncryptionType`, `$.configuration.EncryptionConfiguration.KmsKey`

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2)): This implementation guidance recommends reading `$.configuration.EncryptionConfiguration.KmsKey`, the KMS key that encrypts repositories created from the template, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging repository creation templates whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.ECR.RepositoryCreationTemplate.7

*Resource policy — Preventive*

Attaches to `AWS::ECR::Repository` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:BatchCheckLayerAvailability`, `ecr:BatchGetImage`, `ecr:BatchImportUpstreamImage`, `ecr:CompleteLayerUpload`, `ecr:DescribeImages`, `ecr:GetDownloadUrlForLayer`, `ecr:InitiateLayerUpload`, `ecr:ListImages`, `ecr:PutImage`, `ecr:UploadLayerPart` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:PrincipalAccount` |

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3)): This implementation guidance recommends governing pull, push, and list access in your repository creation template's repository policy, `$.repositoryPolicy`, with the `aws:PrincipalAccount` condition key. As a result, principals outside the accounts you name are restricted from accessing images in the repositories your template creates.

**Reference:** Confirm that resource-based policies grant access only to authorized identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.ECR.RepositoryCreationTemplate.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::RepositoryCreationTemplate`: `$.RepositoryPolicy`

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3)): This implementation guidance recommends validating the repository policy declared in `$.RepositoryPolicy` of your repository creation template with a public-access check before provisioning the creation template. A policy that can grant public access fails this check, helping prevent a public-access grant on your repository creation template from being provisioned.

### Implementation.ECR.RepositoryCreationTemplate.9

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::RepositoryCreationTemplate`: `$.configuration.RepositoryPolicy`

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3)): This implementation guidance recommends evaluating the repository policy at `$.configuration.RepositoryPolicy` on your repository creation template for grants to a wildcard principal. Flagging an Amazon ECR repository creation template whose policy grants access to a wildcard principal without an organization condition helps you detect a policy that can grant public access.

### Implementation.ECR.RepositoryCreationTemplate.10

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3)): This implementation guidance recommends governing Amazon ECR API calls against your Amazon ECR private registry resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services that access them on your behalf (`aws:PrincipalIsAWSService`). As a result, principals outside your organization are restricted from accessing your Amazon ECR private registry resources, even when a repository creation template's repository policy specifies a wildcard principal.

**Reference:** To restrict access to trusted identities at scale, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)
- [RCP sample: restrict resource access to principals in the same organizational unit](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Establish-intra-organization-boundaries/Deny-access-to-resources-in-an-organizational-unit%2Cexcept-for-principals-from-the-same-or-specified-organizational-unit.json)

### Implementation.ECR.RepositoryCreationTemplate.11

*Resource policy — Preventive*

Attaches to `AWS::ECR::Repository` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `ecr:*` | `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4)): This implementation guidance recommends governing Amazon ECR API calls against your repository, created from a repository creation template, with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your repository.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.ECR.RepositoryCreationTemplate.12

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::RepositoryCreationTemplate`: `$.RepositoryPolicy`

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4)): This implementation guidance recommends validating `$.RepositoryPolicy`, the repository policy for repositories that Amazon ECR creates on your behalf, before provisioning your repository creation template. The hook helps prevent a policy that can grant access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.ECR.RepositoryCreationTemplate.13

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `ecr:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4)): This implementation guidance recommends governing Amazon ECR API calls against your resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your resources.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.ECR.RepositoryCreationTemplate.14

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::ECR::RepositoryCreationTemplate`: `$.EncryptionConfiguration.EncryptionType`, `$.EncryptionConfiguration.KmsKey`

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5)): This implementation guidance recommends validating, before provisioning, that `$.EncryptionConfiguration.EncryptionType`, the repository encryption type, and `$.EncryptionConfiguration.KmsKey`, the repository KMS key, name a customer managed key. That check helps prevent an Amazon ECR repository creation template from being provisioned without a customer managed default key for new repositories created on your behalf.

### Implementation.ECR.RepositoryCreationTemplate.15

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::ECR::RepositoryCreationTemplate`: `$.configuration.EncryptionConfiguration.EncryptionType`, `$.configuration.EncryptionConfiguration.KmsKey`

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5)): This implementation guidance recommends reading each Amazon ECR repository creation template's `$.configuration.EncryptionConfiguration.EncryptionType`, its default encryption type, and `$.configuration.EncryptionConfiguration.KmsKey`, its default KMS key. Flagging repository creation templates missing a customer managed default key helps you detect new repositories that would be created without one.

### Implementation.ECR.RepositoryCreationTemplate.16

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ecr:CreateRepositoryCreationTemplate`, `ecr:DeleteRepositoryCreationTemplate`, `ecr:UpdateRepositoryCreationTemplate` | `*` | `aws:PrincipalArn` (alternatives: `aws:PrincipalTag/${TagKey}`) |

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5)

**Scoping** (for [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5)): This implementation guidance recommends applying the `aws:PrincipalArn` condition key in a service control policy (SCP) to govern `ecr:CreateRepositoryCreationTemplate`, `ecr:UpdateRepositoryCreationTemplate`, and `ecr:DeleteRepositoryCreationTemplate`. This condition helps prevent principals other than those you designate from changing your repository creation template's settings, including its encryption configuration through `$.encryptionConfiguration.encryptionType` and `$.encryptionConfiguration.kmsKey`.

**Reference:** To restrict access to select principals, use the `aws:PrincipalArn` or `aws:PrincipalTag/tag-key` condition keys. Use `aws:PrincipalArn` to specify the Amazon Resource Names (ARNs) of the principals. Those ARNs can follow a naming convention or an IAM path that scopes the restriction to a set of principals without enumerating each one. Use `aws:PrincipalTag/tag-key` to identify those principals by a tag attached to them. Choose the condition key that matches your IAM policy management strategy.

### ManagedControl.ECR.Repository.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if ECR repository is encrypted at rest using customer-managed KMS key

**Aliases:** `CONFIG.ECR.DT.5`

**Identifier:** `ECR_REPOSITORY_CMK_ENCRYPTION_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/efnewoe2nzlijl24b44jxk3xh`

Checks if ECR repository is encrypted at rest using customer-managed KMS key. This rule is NON_COMPLIANT if the repository is encrypted using AES256 or the default KMS key ('aws/ecr').

**Implements:** [Mitigation.ECR.Repository.3](#mitigationecrrepository3)

### ManagedControl.ECR.Repository.2

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if Amazon ECR repositories have tags

**Aliases:** `CONFIG.ECR.DT.3`

**Identifier:** `ECR_REPOSITORY_TAGGED`

**ARN:** `arn:aws:controlcatalog:::control/12op3d2b2g1omupl8ovqqfwfj`

Checks if Amazon ECR repositories have tags. Optionally, you can specify tag keys. The rule is NON_COMPLIANT if there are no tags or if the specified tag keys are not present. The rule does not check for tags starting with 'aws:'.

**Implements:** [Mitigation.ECR.Repository.8](#mitigationecrrepository8)

### ManagedControl.ECR.RepositoryCreationTemplate.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if ECR repository is encrypted at rest using customer-managed KMS key

**Aliases:** `CONFIG.ECR.DT.5`

**Identifier:** `ECR_REPOSITORY_CMK_ENCRYPTION_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/efnewoe2nzlijl24b44jxk3xh`

Checks if ECR repository is encrypted at rest using customer-managed KMS key. This rule is NON_COMPLIANT if the repository is encrypted using AES256 or the default KMS key ('aws/ecr').

**Implements:** [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2), [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5)

---

## Appendix

### Resources

#### AccountSetting

*CONFIGURATION*

An Amazon ECR account setting is a named value that controls a registry-wide behavior for your private registry in a Region. Each setting applies across the repositories in that registry, so you can adjust service behavior once rather than repository by repository.

- 2 operations, 0 threats, 0 mitigations

#### AuthorizationToken

*CRYPTOGRAPHIC_MATERIAL*

An Amazon ECR authorization token is a short-lived credential that lets Docker and other OCI-compatible clients authenticate to Amazon ECR private registries. These clients cannot use native IAM authentication, so the token links an IAM identity to the standard registry login.

- 1 operations, 0 threats, 0 mitigations

#### PullThroughCacheRule

*INTEGRATION*

A pull through cache rule links a namespace in your Amazon ECR private registry to an upstream container registry. When a client pulls through that namespace, Amazon ECR fetches the image upstream and stores a copy in a private repository.

- CloudFormation: `AWS::ECR::PullThroughCacheRule`
- AWS Config: `AWS::ECR::PullThroughCacheRule`
- 5 operations, 2 threats, 2 mitigations

#### PullTimeUpdateExclusion

*CONFIGURATION*

A pull time update exclusion names an IAM principal whose image pulls leave the recorded last pull time unchanged. It applies to images in an Amazon ECR private registry. Pulls by any principal not on the list continue to update the timestamp as usual. Pulls made by Amazon Inspector never update the timestamp.

- CloudFormation: `AWS::ECR::PullTimeUpdateExclusion`
- 3 operations, 0 threats, 0 mitigations

#### Registry

*RESOURCE_GROUPING*

An Amazon ECR private registry is the managed container image registry that AWS provides for each account in each Region. It hosts private repositories that store Docker images, OCI images, and OCI-compatible artifacts.

- 1 operations, 7 threats, 7 mitigations

#### RegistryPolicy

*ACCESS_CONTROL*

A registry policy is a resource-based permissions document attached to an Amazon ECR private registry in a specific Region. It lets registry owners grant other AWS accounts, IAM principals, or AWS services permission to perform Amazon ECR actions at the registry level.

- CloudFormation: `AWS::ECR::RegistryPolicy`
- AWS Config: `AWS::ECR::RegistryPolicy`
- 3 operations, 0 threats, 0 mitigations

#### RegistryScanningConfiguration

*CONFIGURATION*

A registry scanning configuration controls how Amazon ECR checks the container images in a private registry for software vulnerabilities. Each registry has one per Region. It sets the scanning mode and which repositories are covered.

- CloudFormation: `AWS::ECR::RegistryScanningConfiguration`
- 2 operations, 0 threats, 0 mitigations

#### ReplicationConfiguration

*CONFIGURATION*

An Amazon ECR replication configuration defines how images in a private registry are automatically copied to other AWS Regions and AWS accounts. It is a registry-level setting, configured separately in each Region. It consists of rules that pair destinations with optional repository name prefix filters.

- CloudFormation: `AWS::ECR::ReplicationConfiguration`
- AWS Config: `AWS::ECR::ReplicationConfiguration`
- 1 operations, 0 threats, 0 mitigations

#### Repository

*DATA_STORE*

An Amazon ECR repository is a private, Regional store for container images and related artifacts within your account's registry. It holds Docker and OCI images, plus artifacts such as Helm charts, signatures, and software bills of materials. Teams push and pull images with standard container clients. Amazon ECS, Amazon EKS, and AWS Lambda can run workloads from the images it stores.

- IAM resource ARN: `arn:${Partition}:ecr:${Region}:${Account}:repository/${RepositoryName}`
- CloudFormation: `AWS::ECR::Repository`
- AWS Config: `AWS::ECR::Repository`
- 33 operations, 11 threats, 9 mitigations

#### RepositoryCreationTemplate

*CONFIGURATION*

A repository creation template defines the settings Amazon ECR applies when it creates private repositories on your behalf. This includes repositories created by pull through cache rules, by replication, and on first push to a new repository name.

- CloudFormation: `AWS::ECR::RepositoryCreationTemplate`
- AWS Config: `AWS::ECR::RepositoryCreationTemplate`
- 4 operations, 6 threats, 5 mitigations

#### SigningConfiguration

*CONFIGURATION*

A signing configuration defines how Amazon ECR automatically signs container images in a private registry when they are pushed. It holds rules that each pair an AWS Signer signing profile with optional repository name filters. The filters decide which repositories a rule covers.

- CloudFormation: `AWS::ECR::SigningConfiguration`
- 3 operations, 0 threats, 0 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `BatchCheckLayerAvailability` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Repository.4](#mitigationecrrepository4) |
| `BatchDeleteImage` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `BatchGetImage` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.1](#mitigationecr1), [Mitigation.ECR.2](#mitigationecr2), [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Registry.6](#mitigationecrregistry6), [Mitigation.ECR.Repository.1](#mitigationecrrepository1), [Mitigation.ECR.Repository.2](#mitigationecrrepository2), [Mitigation.ECR.Repository.4](#mitigationecrrepository4), [Mitigation.ECR.Repository.5](#mitigationecrrepository5), [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3), [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4) |
| `BatchGetRepositoryScanningConfiguration` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `CompleteLayerUpload` | DOCUMENTATION | [Repository](#repository) | [Mitigation.ECR.1](#mitigationecr1), [Mitigation.ECR.Registry.2](#mitigationecrregistry2), [Mitigation.ECR.Repository.4](#mitigationecrrepository4) |
| `CreatePullThroughCacheRule` | DOCUMENTATION, DATA_PERIMETER | [PullThroughCacheRule](#pullthroughcacherule) | [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1), [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2) |
| `CreateRepository` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Registry.6](#mitigationecrregistry6), [Mitigation.ECR.Repository.3](#mitigationecrrepository3), [Mitigation.ECR.Repository.8](#mitigationecrrepository8) |
| `CreateRepositoryCreationTemplate` | DOCUMENTATION, DATA_PERIMETER | [RepositoryCreationTemplate](#repositorycreationtemplate) | [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1), [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2), [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3), [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4), [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5) |
| `DeleteLifecyclePolicy` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `DeletePullThroughCacheRule` | DOCUMENTATION, DATA_PERIMETER | [PullThroughCacheRule](#pullthroughcacherule) |  |
| `DeleteRegistryPolicy` | DOCUMENTATION, DATA_PERIMETER | [RegistryPolicy](#registrypolicy) |  |
| `DeleteRepository` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Repository.1](#mitigationecrrepository1), [Mitigation.ECR.Repository.5](#mitigationecrrepository5), [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4) |
| `DeleteRepositoryCreationTemplate` | DOCUMENTATION | [RepositoryCreationTemplate](#repositorycreationtemplate) |  |
| `DeleteRepositoryPolicy` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Repository.5](#mitigationecrrepository5) |
| `DeleteSigningConfiguration` | DOCUMENTATION, DATA_PERIMETER | [SigningConfiguration](#signingconfiguration) | [Mitigation.ECR.Registry.1](#mitigationecrregistry1) |
| `DeregisterPullTimeUpdateExclusion` | DOCUMENTATION, DATA_PERIMETER | [PullTimeUpdateExclusion](#pulltimeupdateexclusion) |  |
| `DescribeImageReplicationStatus` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `DescribeImageScanFindings` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `DescribeImageSigningStatus` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `DescribeImages` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Repository.4](#mitigationecrrepository4) |
| `DescribePullThroughCacheRules` | DOCUMENTATION, DATA_PERIMETER | [PullThroughCacheRule](#pullthroughcacherule) | [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1), [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2) |
| `DescribeRegistry` | DOCUMENTATION, DATA_PERIMETER | [Registry](#registry) | [Mitigation.ECR.Registry.4](#mitigationecrregistry4), [Mitigation.ECR.Registry.5](#mitigationecrregistry5) |
| `DescribeRepositories` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Repository.3](#mitigationecrrepository3) |
| `DescribeRepositoryCreationTemplates` | DOCUMENTATION, DATA_PERIMETER | [RepositoryCreationTemplate](#repositorycreationtemplate) | [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1), [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2), [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3), [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4), [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5) |
| `GetAccountSetting` | DOCUMENTATION, DATA_PERIMETER | [AccountSetting](#accountsetting) |  |
| `GetAuthorizationToken` | DOCUMENTATION, DATA_PERIMETER | [AuthorizationToken](#authorizationtoken) | [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Repository.4](#mitigationecrrepository4), [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3) |
| `GetDownloadUrlForLayer` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.1](#mitigationecr1), [Mitigation.ECR.2](#mitigationecr2), [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Registry.6](#mitigationecrregistry6), [Mitigation.ECR.Repository.1](#mitigationecrrepository1), [Mitigation.ECR.Repository.2](#mitigationecrrepository2), [Mitigation.ECR.Repository.4](#mitigationecrrepository4), [Mitigation.ECR.Repository.5](#mitigationecrrepository5), [Mitigation.ECR.Repository.7](#mitigationecrrepository7), [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3), [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4) |
| `GetLifecyclePolicy` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `GetLifecyclePolicyPreview` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `GetRegistryPolicy` | DOCUMENTATION, DATA_PERIMETER | [RegistryPolicy](#registrypolicy) | [Mitigation.ECR.Registry.1](#mitigationecrregistry1), [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Registry.6](#mitigationecrregistry6), [Mitigation.ECR.Registry.7](#mitigationecrregistry7) |
| `GetRegistryScanningConfiguration` | DOCUMENTATION, DATA_PERIMETER | [RegistryScanningConfiguration](#registryscanningconfiguration) |  |
| `GetRepositoryPolicy` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Repository.1](#mitigationecrrepository1), [Mitigation.ECR.Repository.4](#mitigationecrrepository4), [Mitigation.ECR.Repository.5](#mitigationecrrepository5), [Mitigation.ECR.Repository.6](#mitigationecrrepository6), [Mitigation.ECR.Repository.7](#mitigationecrrepository7), [Mitigation.ECR.Repository.9](#mitigationecrrepository9) |
| `GetSigningConfiguration` | DOCUMENTATION, DATA_PERIMETER | [SigningConfiguration](#signingconfiguration) |  |
| `InitiateLayerUpload` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.1](#mitigationecr1), [Mitigation.ECR.Registry.2](#mitigationecrregistry2), [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Repository.4](#mitigationecrrepository4) |
| `ListImageReferrers` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `ListImages` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Repository.4](#mitigationecrrepository4), [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3) |
| `ListPullTimeUpdateExclusions` | DOCUMENTATION, DATA_PERIMETER | [PullTimeUpdateExclusion](#pulltimeupdateexclusion) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Repository.8](#mitigationecrrepository8) |
| `PutAccountSetting` | DOCUMENTATION, DATA_PERIMETER | [AccountSetting](#accountsetting) |  |
| `PutImage` | DOCUMENTATION | [Repository](#repository) | [Mitigation.ECR.1](#mitigationecr1), [Mitigation.ECR.2](#mitigationecr2), [Mitigation.ECR.Registry.2](#mitigationecrregistry2), [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Registry.6](#mitigationecrregistry6), [Mitigation.ECR.Repository.1](#mitigationecrrepository1), [Mitigation.ECR.Repository.2](#mitigationecrrepository2), [Mitigation.ECR.Repository.4](#mitigationecrrepository4), [Mitigation.ECR.Repository.5](#mitigationecrrepository5), [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3), [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4) |
| `PutImageScanningConfiguration` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `PutImageTagMutability` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `PutLifecyclePolicy` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `PutRegistryPolicy` | DOCUMENTATION, DATA_PERIMETER | [RegistryPolicy](#registrypolicy) | [Mitigation.ECR.Registry.1](#mitigationecrregistry1), [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Registry.6](#mitigationecrregistry6), [Mitigation.ECR.Registry.7](#mitigationecrregistry7) |
| `PutRegistryScanningConfiguration` | DOCUMENTATION, DATA_PERIMETER | [RegistryScanningConfiguration](#registryscanningconfiguration) |  |
| `PutReplicationConfiguration` | DOCUMENTATION, DATA_PERIMETER | [ReplicationConfiguration](#replicationconfiguration) | [Mitigation.ECR.Registry.1](#mitigationecrregistry1), [Mitigation.ECR.Registry.2](#mitigationecrregistry2), [Mitigation.ECR.Registry.4](#mitigationecrregistry4), [Mitigation.ECR.Registry.5](#mitigationecrregistry5), [Mitigation.ECR.Registry.6](#mitigationecrregistry6) |
| `PutSigningConfiguration` | DOCUMENTATION, DATA_PERIMETER | [SigningConfiguration](#signingconfiguration) |  |
| `RegisterPullTimeUpdateExclusion` | DOCUMENTATION, DATA_PERIMETER | [PullTimeUpdateExclusion](#pulltimeupdateexclusion) |  |
| `SetRepositoryPolicy` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Repository.1](#mitigationecrrepository1), [Mitigation.ECR.Repository.4](#mitigationecrrepository4), [Mitigation.ECR.Repository.5](#mitigationecrrepository5), [Mitigation.ECR.Repository.6](#mitigationecrrepository6), [Mitigation.ECR.Repository.7](#mitigationecrrepository7), [Mitigation.ECR.Repository.9](#mitigationecrrepository9), [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4) |
| `StartImageScan` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `StartLifecyclePolicyPreview` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) |  |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Repository.8](#mitigationecrrepository8) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.Repository.8](#mitigationecrrepository8) |
| `UpdateImageStorageClass` | DOCUMENTATION | [Repository](#repository) |  |
| `UpdatePullThroughCacheRule` | DOCUMENTATION | [PullThroughCacheRule](#pullthroughcacherule) | [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1) |
| `UpdateRepositoryCreationTemplate` | DOCUMENTATION, DATA_PERIMETER | [RepositoryCreationTemplate](#repositorycreationtemplate) | [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1), [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2), [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3), [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4), [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5) |
| `UploadLayerPart` | DOCUMENTATION, DATA_PERIMETER | [Repository](#repository) | [Mitigation.ECR.1](#mitigationecr1), [Mitigation.ECR.2](#mitigationecr2), [Mitigation.ECR.Registry.2](#mitigationecrregistry2), [Mitigation.ECR.Repository.2](#mitigationecrrepository2), [Mitigation.ECR.Repository.4](#mitigationecrrepository4) |
| `ValidatePullThroughCacheRule` | DOCUMENTATION, DATA_PERIMETER | [PullThroughCacheRule](#pullthroughcacherule) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (15 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | — |  |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | — |  |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | yes | [Mitigation.ECR.Registry.4](#mitigationecrregistry4) |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | yes | [Mitigation.ECR.Registry.7](#mitigationecrregistry7), [Mitigation.ECR.Repository.6](#mitigationecrrepository6) |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | yes | [Mitigation.ECR.RepositoryCreationTemplate.5](#mitigationecrrepositorycreationtemplate5) |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | — |  |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | — |  |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | — |  |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | — |  |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.ECR.2](#mitigationecr2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.ECR.Registry.6](#mitigationecrregistry6), [Mitigation.ECR.Repository.5](#mitigationecrrepository5), [Mitigation.ECR.RepositoryCreationTemplate.4](#mitigationecrrepositorycreationtemplate4) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.ECR.Repository.3](#mitigationecrrepository3), [Mitigation.ECR.RepositoryCreationTemplate.2](#mitigationecrrepositorycreationtemplate2) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | yes | [Mitigation.ECR.Registry.1](#mitigationecrregistry1), [Mitigation.ECR.Repository.1](#mitigationecrrepository1) |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | yes | [Mitigation.ECR.PullThroughCacheRule.2](#mitigationecrpullthroughcacherule2), [Mitigation.ECR.Registry.5](#mitigationecrregistry5) |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.ECR.Registry.2](#mitigationecrregistry2), [Mitigation.ECR.Repository.2](#mitigationecrrepository2) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.ECR.1](#mitigationecr1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | yes | [Mitigation.ECR.Registry.3](#mitigationecrregistry3), [Mitigation.ECR.Repository.4](#mitigationecrrepository4), [Mitigation.ECR.RepositoryCreationTemplate.3](#mitigationecrrepositorycreationtemplate3) |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | yes | [Mitigation.ECR.Repository.9](#mitigationecrrepository9) |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.ECR.Repository.8](#mitigationecrrepository8) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.ECR.PullThroughCacheRule.1](#mitigationecrpullthroughcacherule1), [Mitigation.ECR.RepositoryCreationTemplate.1](#mitigationecrrepositorycreationtemplate1) |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | — |  |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | yes | [Mitigation.ECR.Repository.7](#mitigationecrrepository7) |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | — |  |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | — |  |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Account Access Removal](../threat-impacts.md#account-access-removal) | [Threat.ECR.Repository.1](#threatecrrepository1) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.ECR.1](#threatecr1), [Threat.ECR.2](#threatecr2), [Threat.ECR.PullThroughCacheRule.1](#threatecrpullthroughcacherule1), [Threat.ECR.PullThroughCacheRule.2](#threatecrpullthroughcacherule2), [Threat.ECR.Registry.1](#threatecrregistry1), [Threat.ECR.Registry.4](#threatecrregistry4), [Threat.ECR.Registry.6](#threatecrregistry6), [Threat.ECR.Repository.4](#threatecrrepository4), [Threat.ECR.Repository.6](#threatecrrepository6), [Threat.ECR.Repository.7](#threatecrrepository7), [Threat.ECR.Repository.9](#threatecrrepository9), [Threat.ECR.RepositoryCreationTemplate.2](#threatecrrepositorycreationtemplate2), [Threat.ECR.RepositoryCreationTemplate.4](#threatecrrepositorycreationtemplate4), [Threat.ECR.RepositoryCreationTemplate.5](#threatecrrepositorycreationtemplate5) |
| [Data Destruction](../threat-impacts.md#data-destruction) | [Threat.ECR.Registry.2](#threatecrregistry2), [Threat.ECR.Repository.1](#threatecrrepository1) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.ECR.Repository.2](#threatecrrepository2), [Threat.ECR.RepositoryCreationTemplate.1](#threatecrrepositorycreationtemplate1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.ECR.1](#threatecr1), [Threat.ECR.2](#threatecr2), [Threat.ECR.PullThroughCacheRule.1](#threatecrpullthroughcacherule1), [Threat.ECR.PullThroughCacheRule.2](#threatecrpullthroughcacherule2), [Threat.ECR.Registry.1](#threatecrregistry1), [Threat.ECR.Registry.3](#threatecrregistry3), [Threat.ECR.Registry.4](#threatecrregistry4), [Threat.ECR.Registry.5](#threatecrregistry5), [Threat.ECR.Registry.6](#threatecrregistry6), [Threat.ECR.Repository.5](#threatecrrepository5), [Threat.ECR.Repository.6](#threatecrrepository6), [Threat.ECR.Repository.7](#threatecrrepository7), [Threat.ECR.Repository.8](#threatecrrepository8), [Threat.ECR.Repository.9](#threatecrrepository9), [Threat.ECR.Repository.10](#threatecrrepository10), [Threat.ECR.Repository.11](#threatecrrepository11), [Threat.ECR.RepositoryCreationTemplate.3](#threatecrrepositorycreationtemplate3), [Threat.ECR.RepositoryCreationTemplate.4](#threatecrrepositorycreationtemplate4), [Threat.ECR.RepositoryCreationTemplate.5](#threatecrrepositorycreationtemplate5) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.ECR.Registry.5](#threatecrregistry5), [Threat.ECR.Repository.3](#threatecrrepository3), [Threat.ECR.Repository.4](#threatecrrepository4), [Threat.ECR.Repository.8](#threatecrrepository8), [Threat.ECR.Repository.11](#threatecrrepository11), [Threat.ECR.RepositoryCreationTemplate.2](#threatecrrepositorycreationtemplate2) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.ECR.Registry.2](#threatecrregistry2), [Threat.ECR.Repository.2](#threatecrrepository2), [Threat.ECR.RepositoryCreationTemplate.1](#threatecrrepositorycreationtemplate1) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.ECR.PullThroughCacheRule.2](#threatecrpullthroughcacherule2), [Threat.ECR.Registry.3](#threatecrregistry3), [Threat.ECR.Registry.5](#threatecrregistry5), [Threat.ECR.Registry.6](#threatecrregistry6), [Threat.ECR.Repository.5](#threatecrrepository5), [Threat.ECR.Repository.8](#threatecrrepository8), [Threat.ECR.Repository.9](#threatecrrepository9), [Threat.ECR.RepositoryCreationTemplate.3](#threatecrrepositorycreationtemplate3), [Threat.ECR.RepositoryCreationTemplate.5](#threatecrrepositorycreationtemplate5), [Threat.ECR.RepositoryCreationTemplate.6](#threatecrrepositorycreationtemplate6) |
| [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Threat.ECR.Registry.7](#threatecrregistry7), [Threat.ECR.Repository.10](#threatecrrepository10), [Threat.ECR.RepositoryCreationTemplate.6](#threatecrrepositorycreationtemplate6) |
