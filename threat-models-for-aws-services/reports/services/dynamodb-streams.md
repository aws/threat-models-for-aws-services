# Amazon DynamoDB Streams (dynamodb-streams) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon DynamoDB Streams is a change data capture capability for Amazon DynamoDB tables. When enabled on a table, it records item-level inserts, updates, and deletes in a time-ordered log. Each change is retained for 24 hours, giving applications a near-real-time view of how table data evolves.

3 threats and 3 mitigations across 1 resource type and 4 API operations. 3 of 38 mitigation goals are covered, implemented by 4 implementations.

Source service model: [dynamodb-streams](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/dynamodb-streams/service/2012-08-10/dynamodb-streams-2012-08-10.json)

---

## Threat Summary

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DYNAMODB-STREAMS.1](#threatdynamodb-streams1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon DynamoDB service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.DYNAMODB-STREAMS.2](#mitigationdynamodb-streams2) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DYNAMODB-STREAMS.2](#threatdynamodb-streams2) | IAM principal, with IAM permissions on untrusted Amazon DynamoDB resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.DYNAMODB-STREAMS.1](#mitigationdynamodb-streams1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DYNAMODB-STREAMS.Stream.1](#threatdynamodb-streamsstream1) | My IAM principal, with IAM permissions on an untrusted Amazon DynamoDB stream, can interact with the untrusted stream, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.DYNAMODB-STREAMS.Stream.1](#mitigationdynamodb-streamsstream1) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.DYNAMODB-STREAMS.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon DynamoDB service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.DYNAMODB-STREAMS.2](#mitigationdynamodb-streams2)

**Frameworks:** MITRE ATT&CK [T1213.006](https://attack.mitre.org/techniques/T1213/006/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon DynamoDB is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for the Amazon DynamoDB Streams API. An IAM principal from outside your organization can use that network path to make Amazon DynamoDB API calls with its own credentials.

**Request parameters**

| Operation | Parameters |
|---|---|
| `dynamodb-streams:GetRecords` | `$.ShardIterator` |

### Threat.DYNAMODB-STREAMS.2

IAM principal, with IAM permissions on untrusted Amazon DynamoDB resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.DYNAMODB-STREAMS.1](#mitigationdynamodb-streams1)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon DynamoDB API calls from your VPCs can target streams in another account. An IAM principal using that account's credentials, or access from the stream's resource-based policy, can pull its records into your network by calling `GetRecords`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `dynamodb-streams:GetRecords` | `$.ShardIterator` |

### Threat.DYNAMODB-STREAMS.Stream.1

My IAM principal, with IAM permissions on an untrusted Amazon DynamoDB stream, can interact with the untrusted stream, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.DYNAMODB-STREAMS.Stream.1](#mitigationdynamodb-streamsstream1)

**Frameworks:** MITRE ATT&CK [T1213.006](https://attack.mitre.org/techniques/T1213/006/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon DynamoDB stream in an account outside your organization can grant your principals access through its resource-based policy. Your principals can then call `GetRecords` with a shard iterator for that stream in `$.ShardIterator` and receive the stream's records into your environment. No DynamoDB Streams API operation sends data into a stream, so this exposure is limited to receiving data.

**Request parameters**

| Operation | Parameters |
|---|---|
| `dynamodb-streams:GetRecords` | `$.ShardIterator` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.DYNAMODB-STREAMS.1

Amazon DynamoDB service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.DYNAMODB-STREAMS.2](#threatdynamodb-streams2)

**Implemented by:** [Implementation.DYNAMODB-STREAMS.1](#implementationdynamodb-streams1), [Implementation.DYNAMODB-STREAMS.2](#implementationdynamodb-streams2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon DynamoDB API calls from your VPCs can target resources in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.DYNAMODB-STREAMS.2

Amazon DynamoDB service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.DYNAMODB-STREAMS.1](#threatdynamodb-streams1)

**Implemented by:** [Implementation.DYNAMODB-STREAMS.2](#implementationdynamodb-streams2), [Implementation.DYNAMODB-STREAMS.3](#implementationdynamodb-streams3)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon DynamoDB API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.DYNAMODB-STREAMS.Stream.1

IAM principals should be restricted to accessing only trusted Amazon DynamoDB stream resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.DYNAMODB-STREAMS.Stream.1](#threatdynamodb-streamsstream1)

**Implemented by:** [Implementation.DYNAMODB-STREAMS.Stream.1](#implementationdynamodb-streamsstream1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on an Amazon DynamoDB stream in another account can grant your principals permissions such as `dynamodb:DescribeStream`, `dynamodb:GetShardIterator`, and `dynamodb:GetRecords`. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

---

## Implementations

### Implementation.DYNAMODB-STREAMS.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.DYNAMODB-STREAMS.1](#mitigationdynamodb-streams1)

**Scoping** (for [Mitigation.DYNAMODB-STREAMS.1](#mitigationdynamodb-streams1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon DynamoDB API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon DynamoDB resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.DYNAMODB-STREAMS.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `dynamodb-streams:GetRecords`

**Implements:** [Mitigation.DYNAMODB-STREAMS.1](#mitigationdynamodb-streams1), [Mitigation.DYNAMODB-STREAMS.2](#mitigationdynamodb-streams2)

**Scoping** (for [Mitigation.DYNAMODB-STREAMS.1](#mitigationdynamodb-streams1)): This implementation guidance recommends recording Amazon DynamoDB API calls made through your VPC endpoints, which are logged with an `eventSource` of `dynamodb.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

**Scoping** (for [Mitigation.DYNAMODB-STREAMS.2](#mitigationdynamodb-streams2)): This implementation guidance recommends recording Amazon DynamoDB API calls made through your VPC endpoints, which are logged with an `eventSource` of `dynamodb.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.DYNAMODB-STREAMS.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.DYNAMODB-STREAMS.2](#mitigationdynamodb-streams2)

**Scoping** (for [Mitigation.DYNAMODB-STREAMS.2](#mitigationdynamodb-streams2)): This implementation guidance recommends governing Amazon DynamoDB API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon DynamoDB API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.DYNAMODB-STREAMS.Stream.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.DYNAMODB-STREAMS.Stream.1](#mitigationdynamodb-streamsstream1)

**Scoping** (for [Mitigation.DYNAMODB-STREAMS.Stream.1](#mitigationdynamodb-streamsstream1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon DynamoDB Streams API calls. As a result, your identities are restricted from accessing DynamoDB streams outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

---

## Appendix

### Resources

#### Stream

*INTEGRATION*

A DynamoDB stream captures item-level changes to a DynamoDB table as a time-ordered log. Each record describes an insert, update, or delete. It can include key attributes only, or the full item before and after the change. Records stay readable for 24 hours and are then removed automatically.

- IAM resource ARN: `arn:${Partition}:dynamodb:${Region}:${Account}:table/${TableName}/stream/${StreamLabel}`
- CloudFormation: `AWS::DynamoDB::Stream`
- 4 operations, 1 threats, 1 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `DescribeStream` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `GetRecords` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) | [Mitigation.DYNAMODB-STREAMS.1](#mitigationdynamodb-streams1), [Mitigation.DYNAMODB-STREAMS.2](#mitigationdynamodb-streams2), [Mitigation.DYNAMODB-STREAMS.Stream.1](#mitigationdynamodb-streamsstream1) |
| `GetShardIterator` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |
| `ListStreams` | DOCUMENTATION, DATA_PERIMETER | [Stream](#stream) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (3 of 38)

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
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.DYNAMODB-STREAMS.2](#mitigationdynamodb-streams2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | — |  |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | — |  |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.DYNAMODB-STREAMS.Stream.1](#mitigationdynamodb-streamsstream1) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.DYNAMODB-STREAMS.1](#mitigationdynamodb-streams1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | — |  |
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
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.DYNAMODB-STREAMS.1](#threatdynamodb-streams1), [Threat.DYNAMODB-STREAMS.2](#threatdynamodb-streams2), [Threat.DYNAMODB-STREAMS.Stream.1](#threatdynamodb-streamsstream1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.DYNAMODB-STREAMS.1](#threatdynamodb-streams1) |
