# Amazon Managed Grafana (grafana) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Managed Grafana is a fully managed service for running open source Grafana, a widely used data visualization and analytics tool. It helps teams query, correlate, and visualize operational metrics, logs, and traces from many sources in one place. AWS handles provisioning, scaling, security patching, and maintenance of the underlying Grafana servers.

11 threats and 10 mitigations across 3 resource types and 25 API operations. 10 of 38 mitigation goals are covered, implemented by 21 implementations.

Source service model: [grafana](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/grafana/service/2020-08-18/grafana-2020-08-18.json)

---

## Threat Summary

### [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.Workspace.8](#threatgrafanaworkspace8) | Threat actor, with control of an Amazon Managed Grafana workspace configured with overly permissive outbound security group rules, can use the workspace to interact with ungoverned network destinations. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.Workspace.2](#threatgrafanaworkspace2) | IAM principal, with IAM permissions to create an Amazon Managed Grafana workspace, can encrypt the workspace data, including dashboard and alert configurations, dashboard snapshots, and the IAM Identity Center user list, with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.GRAFANA.Workspace.4](#mitigationgrafanaworkspace4) |

### [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.Workspace.4](#threatgrafanaworkspace4) | Threat actor, with knowledge of a flawed Amazon Managed Grafana workspace SAML configuration, can take advantage of the flawed workspace SAML configuration to gain unauthorized access to the workspace and its data sources. | [Initial Access](../threat-impacts.md#initial-access), [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5), [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.1](#threatgrafana1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Managed Grafana service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.GRAFANA.2](#mitigationgrafana2) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.Workspace.7](#threatgrafanaworkspace7) | Untrusted IAM principal, that has been granted access to my Amazon Managed Grafana workspace IAM role through its trust policy, can assume my IAM role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.Workspace.5](#threatgrafanaworkspace5) | IAM principal, with IAM permissions to create an Amazon Managed Grafana workspace, can encrypt its workspace data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.GRAFANA.Workspace.4](#mitigationgrafanaworkspace4) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.Workspace.3](#threatgrafanaworkspace3) | IAM principal, with IAM permissions to create or modify an Amazon Managed Grafana workspace, can configure the workspace without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.2](#threatgrafana2) | IAM principal, with IAM permissions on untrusted Amazon Managed Grafana resources, can interact with those untrusted resources from a governed VPC network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.GRAFANA.1](#mitigationgrafana1) |

### [Uncontrolled internet egress through public-subnet routing](../potential-threats.md#uncontrolled-internet-egress-through-public-subnet-routing)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.Workspace.9](#threatgrafanaworkspace9) | Threat actor, who can control the outbound connections of an Amazon Managed Grafana workspace that is attached to a subnet with a route to an internet gateway, can send the workspace's outbound traffic directly to the public internet instead of through a governed network egress path. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2) |

### [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.Workspace.1](#threatgrafanaworkspace1) | IAM principal, with IAM permissions to create or modify an Amazon Managed Grafana workspace that is not attached to a VPC, can use the workspace to send and receive traffic outside the network controls a VPC would enforce. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Lateral Movement](../threat-impacts.md#lateral-movement) | [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3) |

### [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.GRAFANA.Workspace.6](#threatgrafanaworkspace6) | Threat actor, with knowledge of a vulnerable SAML 2.0 identity provider named in the SAML configuration of an Amazon Managed Grafana workspace, or of a vulnerable external identity provider configured as the identity source of the AWS IAM Identity Center instance that the workspace uses, can gain federated access to the workspace and the data sources behind it. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.GRAFANA.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Managed Grafana service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.GRAFANA.2](#mitigationgrafana2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Managed Grafana is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for workspace management API calls. An IAM principal from outside your organization can use that network path to make Amazon Managed Grafana API calls with its own credentials.

**Request parameters**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspaceServiceAccountToken` | `$.serviceAccountId`, `$.workspaceId` |
| `grafana:DescribeWorkspaceConfiguration` | `$.workspaceId` |
| `grafana:UpdateWorkspaceConfiguration` | `$.configuration`, `$.workspaceId` |

### Threat.GRAFANA.2

IAM principal, with IAM permissions on untrusted Amazon Managed Grafana resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.GRAFANA.1](#mitigationgrafana1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Managed Grafana API calls from your VPCs can target workspaces in another account. From your network, an IAM principal with permissions on such a workspace can create a service account token for the workspace's Grafana HTTP API.

**Request parameters**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspaceServiceAccountToken` | `$.serviceAccountId`, `$.workspaceId` |
| `grafana:UpdateWorkspaceConfiguration` | `$.configuration`, `$.workspaceId` |

### Threat.GRAFANA.Workspace.1

IAM principal, with IAM permissions to create or modify an Amazon Managed Grafana workspace that is not attached to a VPC, can use the workspace to send and receive traffic outside the network controls a VPC would enforce.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Lateral Movement](../threat-impacts.md#lateral-movement)

**Mitigations:** [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3)

**Frameworks:** MITRE ATT&CK [T1562.007](https://attack.mitre.org/techniques/T1562/007/), [T1567.004](https://attack.mitre.org/techniques/T1567/004/)

**Scoping** (for [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)): Your Amazon Managed Grafana workspace does not run in your VPCs when it is created without an outbound VPC connection or detached with `$.removeVpcConfiguration`. An IAM principal with create or modify permissions can then use it to send and receive traffic outside the network controls a VPC would enforce, reaching internet hosts configured in its data sources and notification channels.

**Request parameters**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | *(any parameter)* |
| `grafana:UpdateWorkspace` | `$.removeVpcConfiguration` |

### Threat.GRAFANA.Workspace.2

IAM principal, with IAM permissions to create an Amazon Managed Grafana workspace, can encrypt the workspace data, including dashboard and alert configurations, dashboard snapshots, and the IAM Identity Center user list, with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.GRAFANA.Workspace.4](#mitigationgrafanaworkspace4)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon Managed Grafana workspace chooses the KMS key that encrypts the workspace data by setting `$.kmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that data in a `FAILED` workspace and unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.kmsKeyId` |

### Threat.GRAFANA.Workspace.3

IAM principal, with IAM permissions to create or modify an Amazon Managed Grafana workspace, can configure the workspace without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Managed Grafana workspace can omit the required tags, or remove them through `UntagResource`. A workspace left without those tags still holds your data source configurations and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.tags{key}` |
| `grafana:UntagResource` | `$.tagKeys[*]` |

### Threat.GRAFANA.Workspace.4

Threat actor, with knowledge of a flawed Amazon Managed Grafana workspace SAML configuration, can take advantage of the flawed workspace SAML configuration to gain unauthorized access to the workspace and its data sources.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access), [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5), [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Protocols:** `HTTPS`

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): Your Amazon Managed Grafana workspace SAML configuration admits users from the identity provider it trusts and maps their assertion attributes to Grafana roles. A defect in that configuration can let a threat actor gain unauthorized access to the workspace and its data sources.

### Threat.GRAFANA.Workspace.5

IAM principal, with IAM permissions to create an Amazon Managed Grafana workspace, can encrypt its workspace data with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.GRAFANA.Workspace.4](#mitigationgrafanaworkspace4)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Managed Grafana workspace chooses whether the AWS owned key protects its workspace data at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.kmsKeyId` |

### Threat.GRAFANA.Workspace.6

Threat actor, with knowledge of a vulnerable SAML 2.0 identity provider named in the SAML configuration of an Amazon Managed Grafana workspace, or of a vulnerable external identity provider configured as the identity source of the AWS IAM Identity Center instance that the workspace uses, can gain federated access to the workspace and the data sources behind it.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6)

**Frameworks:** MITRE ATT&CK [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `SAML 2.0`

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An Amazon Managed Grafana workspace delegates authentication for its Grafana console to the authentication providers you select: a SAML 2.0 identity provider named in your SAML configuration, AWS IAM Identity Center, or both. If that identity provider or the external identity provider you connect to IAM Identity Center is vulnerable, a threat actor presenting a forged or replayed SAML assertion can gain federated access to the workspace and the data sources behind it.

### Threat.GRAFANA.Workspace.7

Untrusted IAM principal, that has been granted access to my Amazon Managed Grafana workspace IAM role through its trust policy, can assume my IAM role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Managed Grafana workspace designates an IAM role for AWS data sources and notification channels through `$.workspaceRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as reading your metrics and logs.

**Request parameters**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.workspaceRoleArn` |
| `grafana:UpdateWorkspace` | `$.workspaceRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.GRAFANA.Workspace.8

Threat actor, with control of an Amazon Managed Grafana workspace configured with overly permissive outbound security group rules, can use the workspace to interact with ungoverned network destinations.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8)

**Frameworks:** MITRE ATT&CK [T1567.004](https://attack.mitre.org/techniques/T1567/004/)

**Protocols:** `HTTPS`, `HTTP`

**Scoping** (for [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)): The outbound rules of the security groups you associate with your Amazon Managed Grafana workspace govern the connections it starts from network interfaces in your subnets. Where those rules permit an unrestricted destination range, a threat actor controlling the workspace can use it to interact with ungoverned network destinations.

### Threat.GRAFANA.Workspace.9

Threat actor, who can control the outbound connections of an Amazon Managed Grafana workspace that is attached to a subnet with a route to an internet gateway, can send the workspace's outbound traffic directly to the public internet instead of through a governed network egress path.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2)

**Frameworks:** MITRE ATT&CK [T1567.004](https://attack.mitre.org/techniques/T1567/004/)

**Protocols:** `HTTPS`, `HTTP`

**Scoping** (for [Uncontrolled internet egress through public-subnet routing](../potential-threats.md#uncontrolled-internet-egress-through-public-subnet-routing)): With an outbound VPC connection, your Amazon Managed Grafana workspace sends its outbound traffic through network interfaces in the subnets you specify. Where those subnets route to an internet gateway, the workspace's outbound connections can reach the public internet directly when those interfaces have a public IP address.

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.GRAFANA.1

Amazon Managed Grafana service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.GRAFANA.2](#threatgrafana2)

**Implemented by:** [Implementation.GRAFANA.1](#implementationgrafana1)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon Managed Grafana API calls from your VPCs can target workspaces in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.GRAFANA.2

Amazon Managed Grafana service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.GRAFANA.1](#threatgrafana1)

**Implemented by:** [Implementation.GRAFANA.2](#implementationgrafana2)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon Managed Grafana API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.GRAFANA.Workspace.1

An Amazon Managed Grafana workspace IAM role should be assumed only by Amazon Managed Grafana acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.GRAFANA.Workspace.7](#threatgrafanaworkspace7)

**Implemented by:** [Implementation.GRAFANA.Workspace.1](#implementationgrafanaworkspace1), [Implementation.GRAFANA.Workspace.2](#implementationgrafanaworkspace2), [Implementation.GRAFANA.Workspace.3](#implementationgrafanaworkspace3), [Implementation.GRAFANA.Workspace.4](#implementationgrafanaworkspace4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): The `$.workspaceRoleArn` request parameter sets your Amazon Managed Grafana workspace IAM role, and that role's trust policy specifies which principals can assume it. Allowing only Amazon Managed Grafana, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.workspaceRoleArn` |
| `grafana:UpdateWorkspace` | `$.workspaceRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `grafana:DescribeWorkspace` | `$.workspaceId` |

### Mitigation.GRAFANA.Workspace.2

An Amazon Managed Grafana workspace's network interfaces should be placed only in private subnets

**Goal:** [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)

**Addresses:** [Threat.GRAFANA.Workspace.9](#threatgrafanaworkspace9)

**Implemented by:** [Implementation.GRAFANA.Workspace.5](#implementationgrafanaworkspace5), [Implementation.GRAFANA.Workspace.6](#implementationgrafanaworkspace6)

**Scoping** (for [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)): You choose the subnets for your workspace through the `$.vpcConfiguration.subnetIds[*]` setting of its outbound VPC connection, and each subnet holds an elastic network interface for traffic to data sources and notification channels. Private subnet placement helps prevent direct internet routing to your workspace's network interfaces, reducing their network exposure.

**Configure via**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.ipAddressType`, `$.vpcConfiguration.subnetIds[*]` |
| `grafana:UpdateWorkspace` | `$.ipAddressType`, `$.vpcConfiguration.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `grafana:DescribeWorkspace` | `$.workspaceId` |

### Mitigation.GRAFANA.Workspace.3

An Amazon Managed Grafana workspace should be in an Amazon VPC

**Goal:** [VPC Deployment](../mitigation-goals.md#vpc-deployment)

**Addresses:** [Threat.GRAFANA.Workspace.1](#threatgrafanaworkspace1)

**Implemented by:** [Implementation.GRAFANA.Workspace.7](#implementationgrafanaworkspace7), [Implementation.GRAFANA.Workspace.8](#implementationgrafanaworkspace8)

**Scoping** (for [VPC Deployment](../mitigation-goals.md#vpc-deployment)): An outbound VPC connection places elastic network interfaces for your workspace in the `$.vpcConfiguration.subnetIds[*]` subnets and associates them with the `$.vpcConfiguration.securityGroupIds[*]` security groups, and without one your workspace's traffic to data sources and notification channels does not pass through your VPC. Placing an Amazon Managed Grafana workspace in a VPC is optional and enables network-level isolation and access controls.

**Configure via**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.vpcConfiguration.securityGroupIds[*]`, `$.vpcConfiguration.subnetIds[*]` |
| `grafana:UpdateWorkspace` | `$.removeVpcConfiguration`, `$.vpcConfiguration.securityGroupIds[*]`, `$.vpcConfiguration.subnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `grafana:DescribeWorkspace` | `$.workspaceId` |

### Mitigation.GRAFANA.Workspace.4

An Amazon Managed Grafana workspace should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.GRAFANA.Workspace.2](#threatgrafanaworkspace2), [Threat.GRAFANA.Workspace.5](#threatgrafanaworkspace5)

**Implemented by:** [Implementation.GRAFANA.Workspace.9](#implementationgrafanaworkspace9)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): An Amazon Managed Grafana workspace encrypts its dashboard and alert configurations, dashboard snapshots, and IAM Identity Center user list at rest. You can choose a customer managed key instead of the default AWS owned key only at creation, through the `$.kmsKeyId` request parameter of `CreateWorkspace`. A customer managed key helps you gain control over its lifecycle, audit its use, and make that data unavailable by disabling the key.

**Configure via**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.kmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `grafana:DescribeWorkspace` | `$.workspaceId` |

### Mitigation.GRAFANA.Workspace.5

An Amazon Managed Grafana workspace should use AWS IAM Identity Center authentication integrated with AWS IAM

**Goal:** [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)

**Addresses:** [Threat.GRAFANA.Workspace.4](#threatgrafanaworkspace4)

**Implemented by:** [Implementation.GRAFANA.Workspace.10](#implementationgrafanaworkspace10), [Implementation.GRAFANA.Workspace.11](#implementationgrafanaworkspace11)

**Scoping** (for [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)): Your Amazon Managed Grafana workspace can use a SAML 2.0 identity provider to authenticate the users who sign in to its Grafana console. Amazon Managed Grafana also supports AWS IAM Identity Center authentication for those Grafana console users.

**Configure via**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.authenticationProviders[*]` |
| `grafana:UpdateWorkspaceAuthentication` | `$.authenticationProviders[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `grafana:DescribeWorkspace` | `$.workspaceId` |
| `grafana:DescribeWorkspaceAuthentication` | `$.workspaceId` |

### Mitigation.GRAFANA.Workspace.6

An Amazon Managed Grafana workspace that uses SAML or IAM Identity Center to authenticate principals should be configured only with trusted identity providers

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.GRAFANA.Workspace.4](#threatgrafanaworkspace4), [Threat.GRAFANA.Workspace.6](#threatgrafanaworkspace6)

**Implemented by:** [Implementation.GRAFANA.Workspace.12](#implementationgrafanaworkspace12), [Implementation.GRAFANA.Workspace.13](#implementationgrafanaworkspace13)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An Amazon Managed Grafana workspace signs your users in to its Grafana console through SAML, IAM Identity Center or both, as the `$.authenticationProviders[*]` request parameter selects, with the SAML identity provider designated by its IdP metadata. Configuring only trusted identity providers helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.authenticationProviders[*]` |
| `grafana:UpdateWorkspaceAuthentication` | `$.authenticationProviders[*]`, `$.samlConfiguration.idpMetadata.url`, `$.samlConfiguration.idpMetadata.xml` |

**Verify via**

| Operation | Parameters |
|---|---|
| `grafana:DescribeWorkspace` | `$.workspaceId` |
| `grafana:DescribeWorkspaceAuthentication` | `$.workspaceId` |

### Mitigation.GRAFANA.Workspace.7

An Amazon Managed Grafana workspace should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.GRAFANA.Workspace.3](#threatgrafanaworkspace3)

**Implemented by:** [Implementation.GRAFANA.Workspace.14](#implementationgrafanaworkspace14), [Implementation.GRAFANA.Workspace.15](#implementationgrafanaworkspace15), [Implementation.GRAFANA.Workspace.16](#implementationgrafanaworkspace16)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag your Amazon Managed Grafana workspace at creation through the `$.tags{key}` key-to-value map on `CreateWorkspace`, or afterward by calling `TagResource`. Owner and purpose tags help track ownership and the business function each workspace supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.tags{key}` |
| `grafana:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `grafana:DescribeWorkspace` | `$.workspaceId` |
| `grafana:ListTagsForResource` | `$.resourceArn` |
| `grafana:ListWorkspaces` | *(any parameter)* |

### Mitigation.GRAFANA.Workspace.8

An Amazon Managed Grafana workspace should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.GRAFANA.Workspace.8](#threatgrafanaworkspace8)

**Implemented by:** [Implementation.GRAFANA.Workspace.17](#implementationgrafanaworkspace17), [Implementation.GRAFANA.Workspace.18](#implementationgrafanaworkspace18), [Implementation.GRAFANA.Workspace.19](#implementationgrafanaworkspace19)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): With an outbound VPC connection, you can use `$.vpcConfiguration.securityGroupIds[*]` to associate your workspace with security groups that govern its network interfaces in your private subnets. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your workspace's network interfaces.

**Configure via**

| Operation | Parameters |
|---|---|
| `grafana:CreateWorkspace` | `$.vpcConfiguration.securityGroupIds[*]` |
| `grafana:UpdateWorkspace` | `$.vpcConfiguration.securityGroupIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `grafana:DescribeWorkspace` | `$.workspaceId` |

---

## Implementations

### Implementation.GRAFANA.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.GRAFANA.1](#mitigationgrafana1)

**Scoping** (for [Mitigation.GRAFANA.1](#mitigationgrafana1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Managed Grafana API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon Managed Grafana resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt. It does not govern requests sent through grafana-workspace VPC endpoints, which carry traffic to workspace URLs and do not support endpoint policies.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.GRAFANA.2

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.GRAFANA.2](#mitigationgrafana2)

**Scoping** (for [Mitigation.GRAFANA.2](#mitigationgrafana2)): This implementation guidance recommends governing Amazon Managed Grafana API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Managed Grafana API calls through your network. It does not govern requests sent through grafana-workspace VPC endpoints, which carry traffic to workspace URLs and do not support endpoint policies.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.GRAFANA.Workspace.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Grafana::Workspace`: `$.RoleArn`

**Implements:** [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1)

**Scoping** (for [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1)): This implementation guidance recommends validating the trust policy of `$.RoleArn`, your workspace IAM role, including source conditions on service principals, before provisioning. This helps prevent the workspace from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.GRAFANA.Workspace.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `grafana:ListWorkspaces` with `$.nextToken`; check `$.workspaces[*].id`, `$.nextToken`
2. Call `grafana:DescribeWorkspace` with `$.workspaceId`; check `$.workspace.workspaceRoleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1)

**Scoping** (for [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1)): This implementation guidance recommends reading `$.workspace.workspaceRoleArn`, your workspace IAM role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.GRAFANA.Workspace.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `grafana.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1)

**Scoping** (for [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Managed Grafana workspace IAM role, `$.workspaceRoleArn`, to the `grafana.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Managed Grafana from assuming the role on behalf of workspaces outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.GRAFANA.Workspace.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1)

**Scoping** (for [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Managed Grafana workspace IAM role, `$.workspaceRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.GRAFANA.Workspace.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Grafana::Workspace`: `$.VpcConfiguration.SubnetIds[*]`

**Implements:** [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2)

**Scoping** (for [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2)): This implementation guidance recommends validating `$.VpcConfiguration.SubnetIds[*]`, the subnets for your workspace's elastic network interfaces, by resolving each subnet's route table for a default route to an internet gateway before provisioning. Subnets carrying that route fail validation, which helps prevent an Amazon Managed Grafana workspace's elastic network interfaces from being provisioned in a public subnet.

### Implementation.GRAFANA.Workspace.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `grafana:ListWorkspaces` with `$.nextToken`; check `$.workspaces[*].id`, `$.nextToken`
2. Call `grafana:DescribeWorkspace` with `$.workspaceId`; check `$.workspace.vpcConfiguration.subnetIds[*]`
3. Call `ec2:DescribeSubnets` with `$.SubnetId[*]`; check `$.subnetSet[*].vpcId`
4. Call `ec2:DescribeRouteTables` with `$.Filter[*].Name`, `$.Filter[*].Value[*]`; check `$.routeTableSet[*].routeSet[*].destinationCidrBlock` = `0.0.0.0/0`, `$.routeTableSet[*].routeSet[*].destinationIpv6CidrBlock` = `::/0`, `$.routeTableSet[*].routeSet[*].gatewayId`

**Implements:** [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2)

**Scoping** (for [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2)): This implementation guidance recommends reading `$.workspace.vpcConfiguration.subnetIds[*]`, the subnets hosting the workspace's network interfaces, then resolving each subnet's route table. Flagging a workspace with a subnet whose default route targets an internet gateway, read at `$.routeTableSet[*].routeSet[*].gatewayId`, helps you detect placement in a public subnet.

### Implementation.GRAFANA.Workspace.7

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Grafana::Workspace`: `$.VpcConfiguration.SubnetIds[*]`, `$.VpcConfiguration.SecurityGroupIds[*]`

**Implements:** [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3)

**Scoping** (for [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3)): This implementation guidance recommends validating `$.VpcConfiguration.SubnetIds[*]` and `$.VpcConfiguration.SecurityGroupIds[*]`, the workspace's outbound VPC connection, before provisioning. That check helps prevent an Amazon Managed Grafana workspace from being provisioned without that VPC configuration, so its outbound traffic traverses your VPC subnets under your security groups.

### Implementation.GRAFANA.Workspace.8

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `grafana:ListWorkspaces` with `$.nextToken`; check `$.workspaces[*].id`, `$.nextToken`
2. Call `grafana:DescribeWorkspace` with `$.workspaceId`; check `$.workspace.vpcConfiguration.subnetIds[*]`, `$.workspace.vpcConfiguration.securityGroupIds[*]`

**Implements:** [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3)

**Scoping** (for [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3)): This implementation guidance recommends flagging Amazon Managed Grafana workspaces whose `$.workspace.vpcConfiguration.subnetIds[*]` and `$.workspace.vpcConfiguration.securityGroupIds[*]`, the outbound VPC connection settings, are absent or empty. Surfacing them helps you detect workspaces that run without network interfaces in your VPC subnets.

### Implementation.GRAFANA.Workspace.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `grafana:ListWorkspaces` with `$.nextToken`; check `$.workspaces[*].id`, `$.nextToken`
2. Call `grafana:DescribeWorkspace` with `$.workspaceId`; check `$.workspace.kmsKeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.GRAFANA.Workspace.4](#mitigationgrafanaworkspace4)

**Scoping** (for [Mitigation.GRAFANA.Workspace.4](#mitigationgrafanaworkspace4)): This implementation guidance recommends reading `$.workspace.kmsKeyId`, the key that encrypts your Amazon Managed Grafana workspace data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging workspaces whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.GRAFANA.Workspace.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Grafana::Workspace`: `$.AuthenticationProviders[*]`

**Implements:** [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5)

**Scoping** (for [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5)): This implementation guidance recommends validating that `$.AuthenticationProviders[*]`, the workspace's user authentication methods, includes `AWS_SSO` for AWS IAM Identity Center before provisioning. This validation helps prevent an Amazon Managed Grafana workspace that authenticates users only through a SAML 2.0 identity provider from being provisioned.

### Implementation.GRAFANA.Workspace.11

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `grafana:ListWorkspaces` with `$.nextToken`; check `$.workspaces[*].id`, `$.nextToken`
2. Call `grafana:DescribeWorkspaceAuthentication` with `$.workspaceId`; check `$.authentication.providers[*]` = `AWS_SSO`

**Implements:** [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5)

**Scoping** (for [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5)): This implementation guidance recommends flagging an Amazon Managed Grafana workspace whose `$.authentication.providers[*]`, its user authentication methods, does not include `AWS_SSO` for AWS IAM Identity Center. Flagging these workspaces helps you detect where SAML is the only user authentication method and assertion attributes alone define which users receive the Grafana Admin or Editor role.

### Implementation.GRAFANA.Workspace.12

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Grafana::Workspace`: `$.AuthenticationProviders[*]`, `$.SamlConfiguration.IdpMetadata.Url`, `$.SamlConfiguration.IdpMetadata.Xml`

**Implements:** [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6)

**Scoping** (for [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6)): This implementation guidance recommends validating `$.AuthenticationProviders[*]` and `$.SamlConfiguration.IdpMetadata.Url` or `$.SamlConfiguration.IdpMetadata.Xml`, the SAML identity provider or IAM Identity Center that authenticates users to your workspace's Grafana console, before provisioning. Requiring trusted identity providers helps prevent an Amazon Managed Grafana workspace that designates an untrusted provider from being provisioned. It does not validate the identity source configured in IAM Identity Center.

### Implementation.GRAFANA.Workspace.13

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `grafana:ListWorkspaces` with `$.nextToken`; check `$.workspaces[*].id`, `$.nextToken`
2. Call `grafana:DescribeWorkspaceAuthentication` with `$.workspaceId`; check `$.authentication.providers[*]`, `$.authentication.saml.configuration.idpMetadata.url`, `$.authentication.saml.configuration.idpMetadata.xml`

**Implements:** [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6)

**Scoping** (for [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6)): This implementation guidance recommends reading `$.authentication.providers[*]` and `$.authentication.saml.configuration.idpMetadata.url` or `$.authentication.saml.configuration.idpMetadata.xml`, the SAML identity provider or IAM Identity Center that authenticates users to your workspace's Grafana console. Flagging an Amazon Managed Grafana workspace whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access. It does not read the identity source configured in IAM Identity Center.

### Implementation.GRAFANA.Workspace.14

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Grafana::Workspace`: `$.Tags[*].Key`

**Implements:** [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7)

**Scoping** (for [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Managed Grafana workspace that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.GRAFANA.Workspace.15

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `grafana:ListWorkspaces` with `$.nextToken`; check `$.workspaces[*].id`, `$.nextToken`
2. Call `grafana:DescribeWorkspace` with `$.workspaceId`; check `$.workspace.tags{key}`

**Implements:** [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7)

**Scoping** (for [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7)): This implementation guidance recommends reading `$.workspace.tags{key}` on each Amazon Managed Grafana workspace listed through `$.workspaces[*].id` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Managed Grafana workspace to an accountable owner and the business function it supports.

### Implementation.GRAFANA.Workspace.16

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `grafana:CreateWorkspace` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `grafana:TagResource` | `arn:aws:grafana:*:*:/workspaces/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `grafana:UntagResource` | `arn:aws:grafana:*:*:/workspaces/*` | `aws:TagKeys` |

**Implements:** [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7)

**Scoping** (for [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7)): This implementation guidance recommends restricting `grafana:CreateWorkspace` and `grafana:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Managed Grafana workspace without the owner and purpose tag keys, or removing them through `grafana:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.GRAFANA.Workspace.17

*Guidance — Directive*

Configure the security groups for your Amazon Managed Grafana workspace following least-privilege best practices. When you connect the workspace to a VPC, you associate security groups with its outbound VPC connection. Their rules control the traffic between your VPC and the workspace, including data source and alert notification traffic. Amazon Managed Grafana manages this VPC configuration for you. Set or change the associated groups through `$.vpcConfiguration.securityGroupIds[*]` on `CreateWorkspace` or `UpdateWorkspace`, or through the Amazon Managed Grafana console. Changing these associations through Amazon EC2 instead can put the workspace's VPC settings out of sync.

Restrict both inbound and outbound rules to only the required sources and destinations (IP address ranges, referenced security groups, or prefix lists), protocols, and ports. Allow only the connectivity that your data sources and notification channels require. Avoid rules that permit unrestricted access from or to any address, such as 0.0.0.0/0 or ::/0, particularly on administrative or sensitive ports. Where the peer is an AWS resource in a security group, such as a data source in your VPC, reference that security group. Referencing the group instead of its address range lets the rule follow the peer's network interfaces rather than addresses that can change.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. You can scope these policies by account, organizational unit (OU), or tag. A common security group policy associates a baseline security group with in-scope resources. A content audit security group policy audits inbound and outbound rules against an allow list or a block list. It flags noncompliant security groups in a central dashboard, can notify you, and can automatically remediate them. Review the findings before you enable automatic remediation, because remediation updates or removes noncompliant rules. A usage audit security group policy identifies unused or redundant security groups and can remove them. Common and usage audit policies can change security group associations on network interfaces. Account for the workspace's network interfaces when you scope those policies.

To verify unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Define a Network Access Scope (`CreateNetworkInsightsAccessScope`) for the access you consider unintended, covering paths to or from the workspace's network interfaces. For example, match any path from the workspace's network interfaces to an internet gateway. Then run an analysis (`StartNetworkInsightsAccessScopeAnalysis`) and review the findings. Network Access Analyzer evaluates the security group together with the route table, network ACL, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8)

**Scoping** (for [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8)): This implementation guidance recommends restricting the inbound and outbound rules on your Amazon Managed Grafana workspace's security groups to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of your Amazon Managed Grafana workspace.

### Implementation.GRAFANA.Workspace.18

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Grafana::Workspace`: `$.VpcConfiguration.SecurityGroupIds[*]`

**Implements:** [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8)

**Scoping** (for [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8)): This implementation guidance recommends validating the inbound and outbound rules of the security groups resolved from `$.VpcConfiguration.SecurityGroupIds[*]` before provisioning. Checking for rules that allow any address on unintended ports, directly or through a prefix list, helps prevent an Amazon Managed Grafana workspace from being provisioned with such groups.

### Implementation.GRAFANA.Workspace.19

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `grafana:ListWorkspaces` with `$.nextToken`; check `$.workspaces[*].id`, `$.nextToken`
2. Call `grafana:DescribeWorkspace` with `$.workspaceId`; check `$.workspace.vpcConfiguration.securityGroupIds[*]`
3. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions`, `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
4. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8)

**Scoping** (for [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8)): This implementation guidance recommends resolving the security groups recorded at `$.workspace.vpcConfiguration.securityGroupIds[*]` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your Amazon Managed Grafana workspaces with broader network exposure than they need.

---

## Appendix

### Resources

#### Workspace

*MONITORING*

An Amazon Managed Grafana workspace is a logically isolated Grafana server that AWS provisions, scales, and maintains for you. Teams use it to query, correlate, visualize, and alert on operational metrics, logs, and traces from AWS and third-party sources. It helps teams monitor workloads without running their own Grafana infrastructure.

- IAM resource ARN: `arn:${Partition}:grafana:${Region}:${Account}:/workspaces/${ResourceId}`
- CloudFormation: `AWS::Grafana::Workspace`
- AWS Config: `AWS::Grafana::Workspace`
- 19 operations, 9 threats, 8 mitigations

#### WorkspaceServiceAccount

*IDENTITY*

A workspace service account is a non-human identity inside an Amazon Managed Grafana workspace. It lets scripts, pipelines, and infrastructure-as-code tools work with Grafana without a person signing in.

- 3 operations, 0 threats, 0 mitigations

#### WorkspaceServiceAccountToken

*CRYPTOGRAPHIC_MATERIAL*

A workspace service account token is a credential that lets applications call the Grafana HTTP API of an Amazon Managed Grafana workspace. It belongs to a service account and works in place of a password. Automation tools can then manage dashboards, folders, data sources, and alerts without a person signing in.

- 3 operations, 0 threats, 0 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AssociateLicense` | DOCUMENTATION | [Workspace](#workspace) |  |
| `CreateWorkspace` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1), [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2), [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3), [Mitigation.GRAFANA.Workspace.4](#mitigationgrafanaworkspace4), [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5), [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6), [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7), [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8) |
| `CreateWorkspaceApiKey` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) |  |
| `CreateWorkspaceServiceAccount` | DOCUMENTATION, DATA_PERIMETER | [WorkspaceServiceAccount](#workspaceserviceaccount) |  |
| `CreateWorkspaceServiceAccountToken` | DOCUMENTATION, DATA_PERIMETER | [WorkspaceServiceAccountToken](#workspaceserviceaccounttoken) | [Mitigation.GRAFANA.1](#mitigationgrafana1), [Mitigation.GRAFANA.2](#mitigationgrafana2) |
| `DeleteWorkspace` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) |  |
| `DeleteWorkspaceApiKey` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) |  |
| `DeleteWorkspaceServiceAccount` | DOCUMENTATION, DATA_PERIMETER | [WorkspaceServiceAccount](#workspaceserviceaccount) |  |
| `DeleteWorkspaceServiceAccountToken` | DOCUMENTATION, DATA_PERIMETER | [WorkspaceServiceAccountToken](#workspaceserviceaccounttoken) |  |
| `DescribeWorkspace` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1), [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2), [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3), [Mitigation.GRAFANA.Workspace.4](#mitigationgrafanaworkspace4), [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5), [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6), [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7), [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8) |
| `DescribeWorkspaceAuthentication` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5), [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6) |
| `DescribeWorkspaceConfiguration` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.2](#mitigationgrafana2) |
| `DisassociateLicense` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) |  |
| `ListPermissions` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7) |
| `ListVersions` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) |  |
| `ListWorkspaceServiceAccountTokens` | DOCUMENTATION, DATA_PERIMETER | [WorkspaceServiceAccountToken](#workspaceserviceaccounttoken) |  |
| `ListWorkspaceServiceAccounts` | DOCUMENTATION, DATA_PERIMETER | [WorkspaceServiceAccount](#workspaceserviceaccount) |  |
| `ListWorkspaces` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7) |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7) |
| `UpdatePermissions` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) |  |
| `UpdateWorkspace` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1), [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2), [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3), [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8) |
| `UpdateWorkspaceAuthentication` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5), [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6) |
| `UpdateWorkspaceConfiguration` | DOCUMENTATION, DATA_PERIMETER | [Workspace](#workspace) | [Mitigation.GRAFANA.1](#mitigationgrafana1), [Mitigation.GRAFANA.2](#mitigationgrafana2) |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (10 of 38)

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
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | yes | [Mitigation.GRAFANA.Workspace.5](#mitigationgrafanaworkspace5) |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.GRAFANA.2](#mitigationgrafana2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | — |  |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.GRAFANA.Workspace.4](#mitigationgrafanaworkspace4) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | yes | [Mitigation.GRAFANA.Workspace.2](#mitigationgrafanaworkspace2) |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | — |  |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.GRAFANA.1](#mitigationgrafana1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.GRAFANA.Workspace.7](#mitigationgrafanaworkspace7) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.GRAFANA.Workspace.1](#mitigationgrafanaworkspace1) |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | yes | [Mitigation.GRAFANA.Workspace.8](#mitigationgrafanaworkspace8) |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | yes | [Mitigation.GRAFANA.Workspace.6](#mitigationgrafanaworkspace6) |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | yes | [Mitigation.GRAFANA.Workspace.3](#mitigationgrafanaworkspace3) |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.GRAFANA.1](#threatgrafana1), [Threat.GRAFANA.Workspace.5](#threatgrafanaworkspace5), [Threat.GRAFANA.Workspace.7](#threatgrafanaworkspace7) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.GRAFANA.Workspace.2](#threatgrafanaworkspace2) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.GRAFANA.1](#threatgrafana1), [Threat.GRAFANA.2](#threatgrafana2), [Threat.GRAFANA.Workspace.1](#threatgrafanaworkspace1), [Threat.GRAFANA.Workspace.7](#threatgrafanaworkspace7), [Threat.GRAFANA.Workspace.8](#threatgrafanaworkspace8), [Threat.GRAFANA.Workspace.9](#threatgrafanaworkspace9) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.GRAFANA.Workspace.1](#threatgrafanaworkspace1), [Threat.GRAFANA.Workspace.3](#threatgrafanaworkspace3), [Threat.GRAFANA.Workspace.5](#threatgrafanaworkspace5), [Threat.GRAFANA.Workspace.8](#threatgrafanaworkspace8), [Threat.GRAFANA.Workspace.9](#threatgrafanaworkspace9) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.GRAFANA.Workspace.2](#threatgrafanaworkspace2) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.GRAFANA.Workspace.4](#threatgrafanaworkspace4), [Threat.GRAFANA.Workspace.6](#threatgrafanaworkspace6), [Threat.GRAFANA.Workspace.7](#threatgrafanaworkspace7) |
| [Lateral Movement](../threat-impacts.md#lateral-movement) | [Threat.GRAFANA.Workspace.1](#threatgrafanaworkspace1) |
| [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Threat.GRAFANA.Workspace.4](#threatgrafanaworkspace4) |
