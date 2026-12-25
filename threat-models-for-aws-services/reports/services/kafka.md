# Amazon Managed Streaming for Apache Kafka (kafka) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Managed Streaming for Apache Kafka (Amazon MSK) is a fully managed service for running Apache Kafka applications that process streaming data. It runs open-source Apache Kafka, so existing applications, tools, and plugins work without code changes.

43 threats and 31 mitigations across 6 resource types and 64 API operations. 20 of 38 mitigation goals are covered, implemented by 93 implementations.

Source service model: [kafka](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/kafka/service/2018-11-14/kafka-2018-11-14.json)

---

## Threat Summary

### [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.19](#threatkafkacluster19) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon MSK cluster through its resource-based policy, may be able to cause that AWS service to interact with the cluster using the principal's data or context. | [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12) |

### [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Replicator.8](#threatkafkareplicator8) | Threat actor, with control of an Amazon MSK cluster's replicator configured with overly permissive outbound security group rules, can use the replicator to interact with ungoverned network destinations. | [Credential Theft](../threat-impacts.md#credential-theft), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6) |

### [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.22](#threatkafkacluster22) | Threat actor, with network adjacency to the connection path between clients and an Amazon MSK cluster that has not been configured to encrypt data in transit, can capture cluster network traffic and read data in transit that has not been encrypted. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Channel.1](#threatkafkachannel1) | IAM principal, with IAM permissions to create an Amazon MSK cluster's channel, can encrypt the delivered Amazon S3 objects or Apache Iceberg table data with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3) |
| [Threat.KAFKA.Cluster.2](#threatkafkacluster2) | IAM principal, with IAM permissions to create an Amazon MSK cluster, can encrypt the topic data on the cluster's broker storage with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7) |

### [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.7](#threatkafkacluster7) | IAM principal, with IAM permissions to create or modify an Amazon MSK cluster that supports enhanced monitoring and open monitoring with Prometheus, can create or configure the cluster without enhanced monitoring or open monitoring with Prometheus enabled. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3), [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14) |

### [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Channel.4](#threatkafkachannel4) | IAM principal, with IAM permissions to use an Amazon MSK cluster's channel, can deliver Kafka topic records through the channel to Amazon S3 general purpose buckets or Apache Iceberg tables without a record of those deliveries being persisted by channel log delivery. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1) |
| [Threat.KAFKA.Cluster.17](#threatkafkacluster17) | IAM principal, with IAM permissions to use an Amazon MSK cluster, can interact with the Amazon MSK cluster without a record of their activities being persisted by broker log delivery and authorizer log delivery. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1) |
| [Threat.KAFKA.Replicator.6](#threatkafkareplicator6) | IAM principal, with IAM permissions to use an Amazon MSK cluster's replicator, can replicate topics from a source cluster to a target cluster without a record of that replication activity being persisted by replicator log delivery. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1) |

### [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.4](#threatkafkacluster4) | Threat actor, with knowledge of a flawed Amazon MSK cluster mutual TLS client authentication and Apache Kafka ACL configuration, can take advantage of the flawed mutual TLS client authentication and Apache Kafka ACL configuration to gain unauthorized access to the cluster. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8) |
| [Threat.KAFKA.Replicator.2](#threatkafkareplicator2) | Threat actor, with knowledge of a flawed SASL/OAUTHBEARER authentication configuration that an Amazon MSK cluster's replicator uses to connect to a self-managed Apache Kafka cluster, can take advantage of the flawed SASL/OAUTHBEARER authentication configuration to gain unauthorized access to the self-managed Apache Kafka cluster and the data the replicator copies. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.1](#threatkafka1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon MSK service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KAFKA.2](#mitigationkafka2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.14](#threatkafkacluster14) | Untrusted IAM principal, that has been granted access to my Amazon MSK cluster through its resource-based policy, can use my Amazon MSK cluster. | [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Channel.3](#threatkafkachannel3) | Untrusted IAM principal, that has been granted access to my Amazon MSK cluster's channel's IAM service execution role through its trust policy, can assume my service execution role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2) |
| [Threat.KAFKA.Replicator.5](#threatkafkareplicator5) | Untrusted IAM principal, that has been granted access to my Amazon MSK cluster's replicator's IAM service execution role through its trust policy, can assume my service execution role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2) |

### [Lateral movement through permissive network rules](../potential-threats.md#lateral-movement-through-permissive-network-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.12](#threatkafkacluster12) | Threat actor, who controls a VPC-connected resource in the same VPC as an Amazon MSK cluster, can interact with the Amazon MSK cluster over its elastic network interfaces through overly permissive network rules and move laterally within the VPC. | [Lateral Movement](../threat-impacts.md#lateral-movement) | [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15) |
| [Threat.KAFKA.VpcConnection.2](#threatkafkavpcconnection2) | Threat actor, who controls a VPC-connected resource in the same VPC as an Amazon MSK cluster's VPC connection, can interact with the interface VPC endpoint of the VPC connection through overly permissive network rules and move laterally within the VPC. | [Lateral Movement](../threat-impacts.md#lateral-movement) | [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.5](#threatkafkacluster5) | IAM principal, with IAM permissions to create an Amazon MSK cluster, can encrypt its broker data with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7) |

### [Logging disablement](../potential-threats.md#logging-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.21](#threatkafkacluster21) | IAM principal, with IAM permissions to modify an Amazon MSK cluster and to delete its broker log delivery to Amazon CloudWatch Logs, can disable broker log delivery and authorizer log delivery to Amazon CloudWatch Logs, Amazon S3, and Amazon Data Firehose for the cluster. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1) |
| [Threat.KAFKA.Replicator.7](#threatkafkareplicator7) | IAM principal, with IAM permissions to modify an Amazon MSK cluster's replicator and to delete its log delivery to Amazon CloudWatch Logs, can disable log delivery to Amazon CloudWatch Logs, Amazon S3, and Amazon Data Firehose for the replicator. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1) |

### [Monitoring disablement](../potential-threats.md#monitoring-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.1](#threatkafkacluster1) | IAM principal, with IAM permissions to modify an Amazon MSK cluster, can disable enhanced monitoring and open monitoring with Prometheus for the cluster. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3), [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14) |

### [Network exposure through overly-permissive inbound security group rules](../potential-threats.md#network-exposure-through-overly-permissive-inbound-security-group-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.13](#threatkafkacluster13) | Threat actor, with network access to an Amazon MSK cluster that permits traffic to services and administrative ports from unrestricted sources, can reach listening services and administrative ports on the Amazon MSK cluster. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15) |
| [Threat.KAFKA.VpcConnection.3](#threatkafkavpcconnection3) | Threat actor, with network access to an Amazon MSK cluster's VPC connection that permits traffic to services and administrative ports from unrestricted sources, can reach listening services and administrative ports on the VPC connection. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3) |

### [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.10](#threatkafkacluster10) | IAM principal, with IAM permissions on my Amazon MSK cluster and access to an unexpected network, can interact with my Amazon MSK cluster from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4) |

### [Network traffic interception through AWS network-inspection features](../potential-threats.md#network-traffic-interception-through-aws-network-inspection-features)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.20](#threatkafkacluster20) | Threat actor, with permissions to configure AWS network-inspection resources that target the network interfaces used by the Amazon MSK cluster in a VPC, or to redirect traffic to or from those interfaces through an inspection appliance they control, can capture network traffic at the network interfaces used by the cluster or at the redirected path, and read data in transit that has not been encrypted. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |

### [Public subnet resource exposure](../potential-threats.md#public-subnet-resource-exposure)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.15](#threatkafkacluster15) | Threat actor, with network access to an Amazon MSK cluster that has been placed in a public subnet, can access the cluster directly from an ungoverned network. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2) |
| [Threat.KAFKA.Replicator.4](#threatkafkareplicator4) | Threat actor, with network access to an Amazon MSK cluster's replicator that has been placed in a public subnet, can access the replicator directly from an ungoverned network. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Channel.2](#threatkafkachannel2) | IAM principal, with IAM permissions to create or modify an Amazon MSK cluster's channel, can configure the channel without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4) |
| [Threat.KAFKA.Cluster.3](#threatkafkacluster3) | IAM principal, with IAM permissions to create or modify an Amazon MSK cluster, can configure the cluster without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13) |
| [Threat.KAFKA.Replicator.1](#threatkafkareplicator1) | IAM principal, with IAM permissions to create or modify an Amazon MSK cluster's replicator, can configure the replicator without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5) |
| [Threat.KAFKA.VpcConnection.1](#threatkafkavpcconnection1) | IAM principal, with IAM permissions to create or modify an Amazon MSK cluster's VPC connection, can configure the VPC connection without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.2](#threatkafka2) | IAM principal, with IAM permissions on untrusted Amazon MSK resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KAFKA.1](#mitigationkafka1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.9](#threatkafkacluster9) | My IAM principal, with IAM permissions on an untrusted Amazon MSK cluster, can interact with the untrusted cluster, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KAFKA.Cluster.6](#mitigationkafkacluster6) |

### [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Topic.1](#threatkafkatopic1) | IAM principal, with IAM permissions to create an Amazon MSK cluster's topic, can create the topic with its partitions each in a single Availability Zone. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1) |

### [System capacity exhaustion](../potential-threats.md#system-capacity-exhaustion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.23](#threatkafkacluster23) | Threat actor, with access to an Amazon MSK cluster, can submit a volume of requests that exceeds the capacity of the cluster or the network it is connected to. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service), [Network Denial of Service](../threat-impacts.md#network-denial-of-service) | [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2) |

### [Unauthenticated access from connected networks](../potential-threats.md#unauthenticated-access-from-connected-networks)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.11](#threatkafkacluster11) | Threat actor, with network access to an Amazon MSK cluster that does not require authentication for data plane operations, can access the cluster without presenting valid credentials. | [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8) |

### [Unauthorized data access through service-managed KMS grants](../potential-threats.md#unauthorized-data-access-through-service-managed-kms-grants)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.8](#threatkafkacluster8) | IAM principal, with unintended IAM permissions to read topic records from an Amazon MSK cluster where the service decrypts the data under a KMS grant, can read topic records in the Amazon MSK cluster because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2), [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10), [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15) |

### [Uncontrolled internet egress through public-subnet routing](../potential-threats.md#uncontrolled-internet-egress-through-public-subnet-routing)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Replicator.9](#threatkafkareplicator9) | Threat actor, who can control the outbound connections of an Amazon MSK cluster's replicator that is attached to a subnet with a route to an internet gateway, can send the replicator's outbound traffic directly to the public internet instead of through a governed network egress path. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3) |

### [Unencrypted instance-to-instance traffic through instance type selection](../potential-threats.md#unencrypted-instance-to-instance-traffic-through-instance-type-selection)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.16](#threatkafkacluster16) | IAM principal, with IAM permissions to create or update an Amazon MSK cluster's broker node, can configure the broker node to use an instance type that does not provide automatic encryption of instance-to-instance traffic. | [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5) |

### [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.6](#threatkafkacluster6) | Threat actor, with a method for enumerating public Amazon MSK clusters, or prior knowledge of an existing public Amazon MSK cluster, can access an Amazon MSK cluster that has been configured to allow public access. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9) |

### [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Replicator.3](#threatkafkareplicator3) | Threat actor, with knowledge of a vulnerable OAuth identity provider in the SASL/OAUTHBEARER client authentication configuration of an Amazon MSK cluster's replicator, can gain federated access to the self-managed Apache Kafka cluster that the replicator authenticates to and the topics it replicates. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4) |

### [Weak authentication problem](../potential-threats.md#weak-authentication-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.KAFKA.Cluster.18](#threatkafkacluster18) | Threat actor, with knowledge of an Amazon MSK cluster that has been configured to use SASL/SCRAM authentication with password-only sign-in credentials, can take advantage of the weak authentication mechanism to access the cluster. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8) |
| [Threat.KAFKA.VpcConnection.4](#threatkafkavpcconnection4) | Threat actor, with knowledge of an Amazon MSK cluster's VPC connection that has been configured to use SASL/SCRAM authentication with password-only sign-in credentials, can take advantage of the weak authentication mechanism to access the VPC connection. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.KAFKA.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon MSK service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KAFKA.2](#mitigationkafka2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon MSK is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for control plane API calls. An IAM principal from outside your organization can use that network path to make Amazon MSK API calls with its own credentials.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateConfiguration` | `$.ServerProperties` |
| `kafka:CreateTopic` | `$.ClusterArn`, `$.Configs` |
| `kafka:DescribeConfigurationRevision` | `$.Arn`, `$.Revision` |
| `kafka:GetClusterPolicy` | `$.ClusterArn` |
| `kafka:PutClusterPolicy` | `$.ClusterArn`, `$.Policy` |
| `kafka:UpdateConfiguration` | `$.Arn`, `$.ServerProperties` |

### Threat.KAFKA.2

IAM principal, with IAM permissions on untrusted Amazon MSK resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KAFKA.1](#mitigationkafka1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon MSK API calls from your VPCs can target clusters in another account. From those VPCs, an IAM principal can use credentials with permissions on such a cluster to perform operations such as creating topics or retrieving its broker connection strings.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateTopic` | `$.ClusterArn`, `$.Configs`, `$.TopicName` |
| `kafka:GetBootstrapBrokers` | `$.ClusterArn` |

### Threat.KAFKA.Channel.1

IAM principal, with IAM permissions to create an Amazon MSK cluster's channel, can encrypt the delivered Amazon S3 objects or Apache Iceberg table data with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon MSK cluster's channel chooses the KMS key that encrypts its delivered data by setting `$.EncryptionConfiguration.KmsKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave that delivered data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateChannel` | `$.EncryptionConfiguration.KmsKeyArn` |

### Threat.KAFKA.Channel.2

IAM principal, with IAM permissions to create or modify an Amazon MSK cluster's channel, can configure the channel without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon MSK cluster's channel can omit the required tags, or remove them later through `UntagResource`. An Amazon MSK cluster's channel left without those tags still streams topic records and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateChannel` | `$.Tags{key}` |
| `kafka:UntagResource` | `$.TagKeys[*]` |

### Threat.KAFKA.Channel.3

Untrusted IAM principal, that has been granted access to my Amazon MSK cluster's channel's IAM service execution role through its trust policy, can assume my service execution role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon MSK cluster's channel designates a service execution role through `$.S3DestinationConfiguration.ServiceExecutionRoleArn` or `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateChannel` | `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn`, `$.S3DestinationConfiguration.ServiceExecutionRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.KAFKA.Channel.4

IAM principal, with IAM permissions to use an Amazon MSK cluster's channel, can deliver Kafka topic records through the channel to Amazon S3 general purpose buckets or Apache Iceberg tables without a record of those deliveries being persisted by channel log delivery.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1)

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When log delivery is not configured on your Amazon MSK cluster's channel, no operational logs are written by log delivery to Amazon CloudWatch Logs. An IAM principal with permissions to use the Amazon MSK cluster's channel can deliver Kafka topic records to Amazon S3 general purpose buckets or Apache Iceberg tables, leaving no record of those deliveries persisted by log delivery.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateChannel` | `$.IcebergDestinationConfiguration.Catalog.CatalogArn`, `$.IcebergDestinationConfiguration.Catalog.WarehouseLocation`, `$.S3DestinationConfiguration.Storage.BucketArn`, `$.TopicConfigurationList[*].TopicArn` |

### Threat.KAFKA.Cluster.1

IAM principal, with IAM permissions to modify an Amazon MSK cluster, can disable enhanced monitoring and open monitoring with Prometheus for the cluster.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3), [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14)

**Frameworks:** MITRE ATT&CK [T1562.001](https://attack.mitre.org/techniques/T1562/001/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): Beyond the `DEFAULT` level metrics for your Amazon MSK cluster, enhanced monitoring adds broker-level, topic-level and partition-level Amazon CloudWatch metrics, and open monitoring with Prometheus exposes Apache Kafka JMX metrics and broker CPU and disk metrics. An IAM principal with permission to modify the cluster can disable this monitoring, setting `$.EnhancedMonitoring` to `DEFAULT` or setting `$.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker` or `$.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker` to `false`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:UpdateMonitoring` | `$.EnhancedMonitoring`, `$.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, `$.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker` |

### Threat.KAFKA.Cluster.2

IAM principal, with IAM permissions to create an Amazon MSK cluster, can encrypt the topic data on the cluster's broker storage with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon MSK cluster chooses the KMS key that encrypts the topic data on the cluster's broker storage by setting `$.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId` and `$.Provisioned.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave the topic data on broker volumes awaiting reattachment unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId` |
| `kafka:CreateClusterV2` | `$.Provisioned.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId` |

### Threat.KAFKA.Cluster.3

IAM principal, with IAM permissions to create or modify an Amazon MSK cluster, can configure the cluster without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon MSK cluster can omit the required tags, or remove them later through `UntagResource`. An Amazon MSK cluster left without those tags still stores your streaming data and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.Tags{key}` |
| `kafka:CreateClusterV2` | `$.Tags{key}` |
| `kafka:UntagResource` | `$.TagKeys[*]` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.KAFKA.Cluster.4

Threat actor, with knowledge of a flawed Amazon MSK cluster mutual TLS client authentication and Apache Kafka ACL configuration, can take advantage of the flawed mutual TLS client authentication and Apache Kafka ACL configuration to gain unauthorized access to the cluster.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Protocols:** `Kafka`

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): On your Amazon MSK cluster, mutual TLS client authentication admits clients with certificates from AWS Private CAs you specify, and Apache Kafka ACLs map certificate distinguished names to operations on topics and consumer groups. A defect in that CA trust or those ACLs can let a threat actor gain unauthorized access to the cluster.

### Threat.KAFKA.Cluster.5

IAM principal, with IAM permissions to create an Amazon MSK cluster, can encrypt its broker data with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon MSK cluster chooses whether the AWS managed key protects its broker data at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId` |
| `kafka:CreateClusterV2` | `$.Provisioned.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId` |

### Threat.KAFKA.Cluster.6

Threat actor, with a method for enumerating public Amazon MSK clusters, or prior knowledge of an existing public Amazon MSK cluster, can access an Amazon MSK cluster that has been configured to allow public access.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9)

**Frameworks:** MITRE ATT&CK [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `Kafka`

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An Amazon MSK cluster can be configured to allow access from any AWS account through a cluster policy that grants actions such as `kafka:CreateVpcConnection` and `kafka-cluster:ReadData` to a wildcard principal. A threat actor with knowledge of such an Amazon MSK cluster can then call `GetBootstrapBrokers` to get its public SASL/IAM bootstrap brokers and consume topic records over the Apache Kafka protocol if public access is turned on.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:GetBootstrapBrokers` | *(any parameter)* |

### Threat.KAFKA.Cluster.7

IAM principal, with IAM permissions to create or modify an Amazon MSK cluster that supports enhanced monitoring and open monitoring with Prometheus, can create or configure the cluster without enhanced monitoring or open monitoring with Prometheus enabled.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3), [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14)

**Scoping** (for [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)): An IAM principal that creates your Amazon MSK cluster through `CreateCluster` or `CreateClusterV2` can leave enhanced monitoring and open monitoring with Prometheus turned off. Without their broker, topic, and partition metrics, anomalous activity, such as connection floods, repeated authentication attempts, or unusual consumption, blends into aggregate basic metrics.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.EnhancedMonitoring`, `$.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, `$.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker` |
| `kafka:CreateClusterV2` | `$.Provisioned.EnhancedMonitoring`, `$.Provisioned.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, `$.Provisioned.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker` |

### Threat.KAFKA.Cluster.8

IAM principal, with unintended IAM permissions to read topic records from an Amazon MSK cluster where the service decrypts the data under a KMS grant, can read topic records in the Amazon MSK cluster because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2), [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10), [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1213](https://attack.mitre.org/techniques/T1213/)

**Protocols:** `Kafka`

**Scoping** (for [Unauthorized data access through service-managed KMS grants](../potential-threats.md#unauthorized-data-access-through-service-managed-kms-grants)): Amazon MSK decrypts your topic records under a KMS grant it holds, so the key policy cannot restrict which principals read them through it. An IAM principal with unintended read permissions and network access to your cluster's brokers can read the decrypted records over the Apache Kafka protocol.

**Data perimeter:** `PutClusterPolicy` allows you to apply a resource-based policy to grant access to a cluster. The service currently does not support resource control policies.

### Threat.KAFKA.Cluster.9

My IAM principal, with IAM permissions on an untrusted Amazon MSK cluster, can interact with the untrusted cluster, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.KAFKA.Cluster.6](#mitigationkafkacluster6)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon MSK cluster in an account outside your organization can grant your principals access through its cluster policy, a resource-based policy. Your principals can then call `GetBootstrapBrokers` with `$.ClusterArn` set to that cluster's ARN to retrieve its bootstrap broker strings. When the cluster uses IAM client authentication, they can connect to its brokers to produce or consume records on topics its owner controls.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:GetBootstrapBrokers` | `$.ClusterArn` |

### Threat.KAFKA.Cluster.10

IAM principal, with IAM permissions on my Amazon MSK cluster and access to an unexpected network, can interact with my Amazon MSK cluster from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your Amazon MSK cluster through the public Regional Amazon MSK API endpoint or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your Amazon MSK cluster can call `GetBootstrapBrokers` from an unexpected network.

**Data perimeter:** `PutClusterPolicy` allows you to apply a resource-based policy to grant access to a cluster. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:GetBootstrapBrokers` | *(any parameter)* |

### Threat.KAFKA.Cluster.11

Threat actor, with network access to an Amazon MSK cluster that does not require authentication for data plane operations, can access the cluster without presenting valid credentials.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8)

**Protocols:** `Apache Kafka`

**Scoping** (for [Unauthenticated access from connected networks](../potential-threats.md#unauthenticated-access-from-connected-networks)): Your Amazon MSK cluster exposes an Apache Kafka data plane on TCP port 9092 (plaintext) or 9094 (TLS) at each broker's elastic network interface, reachable from your VPC and networks connected to it through VPC peering, AWS Transit Gateway, VPN, or AWS Direct Connect. If unauthenticated access is turned on, or the cluster allows plaintext client traffic, any client connecting as the anonymous Apache Kafka user can perform operations such as consuming records, producing records, and deleting topics or records.

### Threat.KAFKA.Cluster.12

Threat actor, who controls a VPC-connected resource in the same VPC as an Amazon MSK cluster, can interact with the Amazon MSK cluster over its elastic network interfaces through overly permissive network rules and move laterally within the VPC.

**Impacts:** [Lateral Movement](../threat-impacts.md#lateral-movement)

**Mitigations:** [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)

**Frameworks:** MITRE ATT&CK [T1021](https://attack.mitre.org/techniques/T1021/)

**Protocols:** `Kafka`, `ZooKeeper`, `HTTP`

**Scoping** (for [Lateral movement through permissive network rules](../potential-threats.md#lateral-movement-through-permissive-network-rules)): Your Amazon MSK cluster has elastic network interfaces in your VPC subnets. A threat actor controlling another resource in that VPC can reach those interfaces through overly permissive network rules and move laterally.

### Threat.KAFKA.Cluster.13

Threat actor, with network access to an Amazon MSK cluster that permits traffic to services and administrative ports from unrestricted sources, can reach listening services and administrative ports on the Amazon MSK cluster.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)

**Frameworks:** MITRE ATT&CK [T1046](https://attack.mitre.org/techniques/T1046/), [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `Kafka`, `ZooKeeper`, `HTTP`

**Scoping** (for [Network exposure through overly-permissive inbound security group rules](../potential-threats.md#network-exposure-through-overly-permissive-inbound-security-group-rules)): The inbound rules of the security groups associated with your Amazon MSK cluster admit traffic to its network interfaces in your subnets, which can carry Elastic IP addresses when you turn on public access. An unrestricted source range in those rules lets any host that can route to those interfaces reach their listening services and administrative ports.

### Threat.KAFKA.Cluster.14

Untrusted IAM principal, that has been granted access to my Amazon MSK cluster through its resource-based policy, can use my Amazon MSK cluster.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)

**Frameworks:** MITRE ATT&CK [T1199](https://attack.mitre.org/techniques/T1199/), [T1213](https://attack.mitre.org/techniques/T1213/), [T1485](https://attack.mitre.org/techniques/T1485/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Protocols:** `Apache Kafka`

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your Amazon MSK cluster can grant connectivity and Apache Kafka data-plane permissions to principals outside your organization. If your cluster has multi-VPC private connectivity turned on, such a principal can create a managed VPC connection to it in the same Region. On provisioned clusters with IAM access control, the principal can use that connection to read, write, or delete topic records within its granted permissions.

**Data perimeter:** `PutClusterPolicy` allows you to apply a resource-based policy to grant access to a cluster. The service currently does not support resource control policies.

### Threat.KAFKA.Cluster.15

Threat actor, with network access to an Amazon MSK cluster that has been placed in a public subnet, can access the cluster directly from an ungoverned network.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)

**Frameworks:** MITRE ATT&CK [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `Kafka`

**Scoping** (for [Public subnet resource exposure](../potential-threats.md#public-subnet-resource-exposure)): An Amazon MSK cluster receives elastic network interfaces for its brokers in the subnets you choose for it. An Amazon MSK cluster placed in a subnet that routes to an internet gateway can be reached directly from an ungoverned network when those interfaces have a public IP address.

### Threat.KAFKA.Cluster.16

IAM principal, with IAM permissions to create or update an Amazon MSK cluster's broker node, can configure the broker node to use an instance type that does not provide automatic encryption of instance-to-instance traffic.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5)

**Scoping** (for [Unencrypted instance-to-instance traffic through instance type selection](../potential-threats.md#unencrypted-instance-to-instance-traffic-through-instance-type-selection)): An Amazon MSK cluster's broker size settings, `$.BrokerNodeGroupInfo.InstanceType` and `$.TargetInstanceType`, accept Amazon EC2 instance types that do not provide automatic encryption of instance-to-instance traffic. If such a type is selected, traffic between the cluster's instances themselves is carried without that encryption.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.BrokerNodeGroupInfo.InstanceType` |
| `kafka:CreateClusterV2` | `$.Provisioned.BrokerNodeGroupInfo.InstanceType` |
| `kafka:UpdateBrokerType` | `$.TargetInstanceType` |

### Threat.KAFKA.Cluster.17

IAM principal, with IAM permissions to use an Amazon MSK cluster, can interact with the Amazon MSK cluster without a record of their activities being persisted by broker log delivery and authorizer log delivery.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1)

**Protocols:** `Kafka`

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When broker log delivery and authorizer log delivery are not configured on your Amazon MSK cluster, no broker logs or authorizer logs are written by log delivery to CloudWatch Logs. An IAM principal with permissions to use the Amazon MSK cluster can interact with it, leaving no record of those interactions persisted by log delivery.

### Threat.KAFKA.Cluster.18

Threat actor, with knowledge of an Amazon MSK cluster that has been configured to use SASL/SCRAM authentication with password-only sign-in credentials, can take advantage of the weak authentication mechanism to access the cluster.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Protocols:** `Kafka`

**Scoping** (for [Weak authentication problem](../potential-threats.md#weak-authentication-problem)): Your Amazon MSK cluster accepts password-only SASL/SCRAM sign-in credentials, a static username and password that any Apache Kafka client can present. A threat actor with network reach to its SASL/SCRAM listeners and a user's guessed or reused password can sign in and access the cluster as that user.

### Threat.KAFKA.Cluster.19

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon MSK cluster through its resource-based policy, may be able to cause that AWS service to interact with the cluster using the principal's data or context.

**Impacts:** [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12)

**Frameworks:** MITRE ATT&CK [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your Amazon MSK cluster's resource-based policy can grant permissions such as `kafka:CreateVpcConnection`, `kafka:GetBootstrapBrokers` and `kafka:DescribeClusterV2` to an AWS service such as `firehose.amazonaws.com` or `kafka.amazonaws.com`. An untrusted IAM principal who can configure that service may cause it to create a VPC connection to your cluster on their behalf.

**Request parameters**

| Operation | Parameters |
|---|---|
| `firehose:CreateDeliveryStream` | `$.MSKSourceConfiguration.AuthenticationConfiguration.Connectivity`, `$.MSKSourceConfiguration.MSKClusterARN` |
| `kafka:CreateReplicator` | `$.KafkaClusters[*].AmazonMskCluster.MskClusterArn`, `$.ReplicationInfoList[*].SourceKafkaClusterArn` |
| `kafka:PutClusterPolicy` | `$.Policy` |
| `osis:CreatePipeline` | `$.PipelineConfigurationBody` |
| `osis:UpdatePipeline` | `$.PipelineConfigurationBody` |

### Threat.KAFKA.Cluster.20

Threat actor, with permissions to configure AWS network-inspection resources that target the network interfaces used by the Amazon MSK cluster in a VPC, or to redirect traffic to or from those interfaces through an inspection appliance they control, can capture network traffic at the network interfaces used by the cluster or at the redirected path, and read data in transit that has not been encrypted.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)

**Frameworks:** MITRE ATT&CK [T1040](https://attack.mitre.org/techniques/T1040/)

**Scoping** (for [Network traffic interception through AWS network-inspection features](../potential-threats.md#network-traffic-interception-through-aws-network-inspection-features)): Your Amazon MSK cluster's Kafka data plane runs over the broker elastic network interfaces that Amazon MSK creates in your VPC subnets. Each broker network interface is a customer-visible elastic network interface that can be named as a flow log or route target.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ec2:CreateFlowLogs` | `$.DeliverCrossAccountRole`, `$.LogDestination`, `$.ResourceId[*]`, `$.ResourceType` |
| `ec2:CreateRoute` | `$.VpcEndpointId`, `$.destinationCidrBlock`, `$.networkInterfaceId`, `$.routeTableId` |
| `ec2:CreateTransitGatewayRoute` | `$.DestinationCidrBlock`, `$.TransitGatewayAttachmentId`, `$.TransitGatewayRouteTableId` |
| `ec2:CreateVpcEndpoint` | `$.ServiceName`, `$.SubnetId[*]`, `$.VpcEndpointType` |
| `ec2:ModifyTransitGatewayVpcAttachment` | `$.Options.ApplianceModeSupport` |
| `ec2:ReplaceRoute` | `$.VpcEndpointId`, `$.destinationCidrBlock`, `$.networkInterfaceId`, `$.routeTableId` |
| `network-firewall:StartFlowCapture` | `$.FirewallArn`, `$.FlowFilters[*].DestinationAddress.AddressDefinition`, `$.FlowFilters[*].DestinationPort` |

### Threat.KAFKA.Cluster.21

IAM principal, with IAM permissions to modify an Amazon MSK cluster and to delete its broker log delivery to Amazon CloudWatch Logs, can disable broker log delivery and authorizer log delivery to Amazon CloudWatch Logs, Amazon S3, and Amazon Data Firehose for the cluster.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your Amazon MSK cluster and to delete its broker log delivery to Amazon CloudWatch Logs can call `UpdateMonitoring` to set `$.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.BrokerLogs.S3.Enabled`, `$.LoggingInfo.BrokerLogs.Firehose.Enabled`, `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.AuthorizerLogs.S3.Enabled`, and `$.LoggingInfo.AuthorizerLogs.Firehose.Enabled` to false. That change stops the broker logs and authorizer logs you enabled from reaching Amazon CloudWatch Logs, Amazon S3, or Amazon Data Firehose while later client activity goes unrecorded there; setting only the three authorizer log flags to false stops authorizer logs but not broker logs.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:UpdateMonitoring` | `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.AuthorizerLogs.Firehose.Enabled`, `$.LoggingInfo.AuthorizerLogs.S3.Enabled`, `$.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.BrokerLogs.Firehose.Enabled`, `$.LoggingInfo.BrokerLogs.S3.Enabled` |

### Threat.KAFKA.Cluster.22

Threat actor, with network adjacency to the connection path between clients and an Amazon MSK cluster that has not been configured to encrypt data in transit, can capture cluster network traffic and read data in transit that has not been encrypted.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)

**Frameworks:** MITRE ATT&CK [T1040](https://attack.mitre.org/techniques/T1040/)

**Protocols:** `Kafka`, `ZooKeeper`

**Scoping** (for [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)): Kafka clients connect to your Amazon MSK cluster through broker network interfaces in your VPC, including over VPC peering, VPN or AWS Direct Connect. A network-adjacent threat actor can capture unencrypted Kafka traffic on port 9092, or 20092 for IPv6, and read the topic records and metadata it carries.

### Threat.KAFKA.Cluster.23

Threat actor, with access to an Amazon MSK cluster, can submit a volume of requests that exceeds the capacity of the cluster or the network it is connected to.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service), [Network Denial of Service](../threat-impacts.md#network-denial-of-service)

**Mitigations:** [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)

**Frameworks:** MITRE ATT&CK [T1498.001](https://attack.mitre.org/techniques/T1498/001/), [T1499.002](https://attack.mitre.org/techniques/T1499/002/)

**Protocols:** `Kafka`

**Scoping** (for [System capacity exhaustion](../potential-threats.md#system-capacity-exhaustion)): Each broker in your Amazon MSK cluster receives Kafka protocol requests through network interfaces or VPC endpoints in your subnets and has finite capacity. A threat actor who can reach it can send request volume that exhausts that capacity or the network it connects to.

### Threat.KAFKA.Replicator.1

IAM principal, with IAM permissions to create or modify an Amazon MSK cluster's replicator, can configure the replicator without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon MSK cluster's replicator can omit the required tags, or remove them later through `UntagResource`. A replicator left without those tags still copies topic data between clusters and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.Tags{key}` |
| `kafka:UntagResource` | `$.TagKeys[*]` |

### Threat.KAFKA.Replicator.2

Threat actor, with knowledge of a flawed SASL/OAUTHBEARER authentication configuration that an Amazon MSK cluster's replicator uses to connect to a self-managed Apache Kafka cluster, can take advantage of the flawed SASL/OAUTHBEARER authentication configuration to gain unauthorized access to the self-managed Apache Kafka cluster and the data the replicator copies.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): Your Amazon MSK cluster's replicator uses its SASL/OAUTHBEARER authentication configuration to obtain OAuth bearer tokens that admit it as a Kafka principal on your self-managed Apache Kafka cluster. A defect in that configuration can let a threat actor gain unauthorized access to the self-managed Apache Kafka cluster and the data the replicator copies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.KafkaClusters[*].ApacheKafkaCluster.BootstrapBrokerString`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.ClientCredentialsAssertion.Audience`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.IamJwtBearer.Audience`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.Scope`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointUrl`, `$.ServiceExecutionRoleArn` |
| `sts:GetWebIdentityToken` | `$.Audience[*]` |

### Threat.KAFKA.Replicator.3

Threat actor, with knowledge of a vulnerable OAuth identity provider in the SASL/OAUTHBEARER client authentication configuration of an Amazon MSK cluster's replicator, can gain federated access to the self-managed Apache Kafka cluster that the replicator authenticates to and the topics it replicates.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Protocols:** `Kafka`

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An Amazon MSK cluster's replicator delegates authentication for its connection to a self-managed Apache Kafka cluster to an external OAuth identity provider through the token endpoint you supply. If that identity provider is vulnerable, a threat actor obtaining or replaying its access tokens can gain federated access to that self-managed cluster and the replicated topics.

### Threat.KAFKA.Replicator.4

Threat actor, with network access to an Amazon MSK cluster's replicator that has been placed in a public subnet, can access the replicator directly from an ungoverned network.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3)

**Frameworks:** MITRE ATT&CK [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `Kafka`

**Scoping** (for [Public subnet resource exposure](../potential-threats.md#public-subnet-resource-exposure)): An Amazon MSK cluster's replicator connects to its source and target clusters through network interfaces in the subnets you choose for it. An Amazon MSK cluster's replicator placed in a subnet that routes to an internet gateway can be reached directly from an ungoverned network when those interfaces have a public IP address.

### Threat.KAFKA.Replicator.5

Untrusted IAM principal, that has been granted access to my Amazon MSK cluster's replicator's IAM service execution role through its trust policy, can assume my service execution role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213](https://attack.mitre.org/techniques/T1213/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon MSK cluster's replicator designates a service execution role through `$.ServiceExecutionRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.ServiceExecutionRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.KAFKA.Replicator.6

IAM principal, with IAM permissions to use an Amazon MSK cluster's replicator, can replicate topics from a source cluster to a target cluster without a record of that replication activity being persisted by replicator log delivery.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1)

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When replicator log delivery is not configured on your Amazon MSK cluster's replicator, no replicator logs are written by log delivery to CloudWatch Logs. An IAM principal with permissions to use the Amazon MSK cluster's replicator can replicate topics from a source cluster to a target cluster, leaving no record of that replication activity persisted by replicator log delivery.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.KafkaClusters[*].AmazonMskCluster.MskClusterArn`, `$.KafkaClusters[*].ApacheKafkaCluster.BootstrapBrokerString`, `$.ReplicationInfoList[*].TopicReplication.TopicsToReplicate[*]` |
| `kafka:UpdateReplicationInfo` | `$.TopicReplication.TopicsToReplicate[*]` |

### Threat.KAFKA.Replicator.7

IAM principal, with IAM permissions to modify an Amazon MSK cluster's replicator and to delete its log delivery to Amazon CloudWatch Logs, can disable log delivery to Amazon CloudWatch Logs, Amazon S3, and Amazon Data Firehose for the replicator.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your Amazon MSK cluster's replicator and to delete its log delivery to Amazon CloudWatch Logs can set `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, `$.LogDelivery.ReplicatorLogDelivery.S3.Enabled`, and `$.LogDelivery.ReplicatorLogDelivery.Firehose.Enabled` to false in an `UpdateReplicationInfo` request. That change stops the replicator's opt-in operational logs from reaching Amazon CloudWatch Logs, Amazon S3, or Amazon Data Firehose while replication between your source and target clusters continues; setting only `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled` to false stops the logs from reaching CloudWatch Logs while any other enabled destination keeps receiving them.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:UpdateReplicationInfo` | `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, `$.LogDelivery.ReplicatorLogDelivery.Firehose.Enabled`, `$.LogDelivery.ReplicatorLogDelivery.S3.Enabled` |

### Threat.KAFKA.Replicator.8

Threat actor, with control of an Amazon MSK cluster's replicator configured with overly permissive outbound security group rules, can use the replicator to interact with ungoverned network destinations.

**Impacts:** [Credential Theft](../threat-impacts.md#credential-theft), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1555.006](https://attack.mitre.org/techniques/T1555/006/)

**Scoping** (for [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)): The outbound rules of the security groups you specify when creating your Amazon MSK cluster's replicator govern the connections it initiates from network interfaces in your subnets. Where those rules permit an unrestricted destination range, a threat actor controlling the replicator can use it to interact with ungoverned network destinations.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.KafkaClusters[*].ApacheKafkaCluster.BootstrapBrokerString`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointUrl`, `$.ReplicationInfoList[*].SourceKafkaClusterArn`, `$.ReplicationInfoList[*].TargetKafkaClusterId`, `$.ReplicationInfoList[*].TopicReplication.StartingPosition.Type`, `$.ReplicationInfoList[*].TopicReplication.TopicsToReplicate[*]` |

### Threat.KAFKA.Replicator.9

Threat actor, who can control the outbound connections of an Amazon MSK cluster's replicator that is attached to a subnet with a route to an internet gateway, can send the replicator's outbound traffic directly to the public internet instead of through a governed network egress path.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Uncontrolled internet egress through public-subnet routing](../potential-threats.md#uncontrolled-internet-egress-through-public-subnet-routing)): Through `CreateReplicator`, the Amazon MSK cluster's replicator is placed, with the network interfaces that start its connections to each cluster you configure, in the subnets you specify. Where those subnets route to an internet gateway, the replicator's connections can reach the public internet directly when those interfaces have a public IP address.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.KafkaClusters[*].ApacheKafkaCluster.BootstrapBrokerString`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointUrl`, `$.ReplicationInfoList[*].SourceKafkaClusterArn`, `$.ReplicationInfoList[*].TargetKafkaClusterId`, `$.ReplicationInfoList[*].TopicReplication.StartingPosition.Type`, `$.ReplicationInfoList[*].TopicReplication.TopicsToReplicate[*]` |
| `kafka:UpdateReplicationInfo` | `$.TopicReplication.TopicsToReplicate[*]` |

### Threat.KAFKA.Topic.1

IAM principal, with IAM permissions to create an Amazon MSK cluster's topic, can create the topic with its partitions each in a single Availability Zone.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service)

**Mitigations:** [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1)

**Scoping** (for [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)): An IAM principal with permissions to create an Amazon MSK cluster's topic can set `$.ReplicationFactor` to 1 on Standard brokers, leaving each partition in a single Availability Zone. An impairment of that zone can then take the partitions stored there offline and interrupt the producers and consumers that use them.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateTopic` | `$.ReplicationFactor` |

### Threat.KAFKA.VpcConnection.1

IAM principal, with IAM permissions to create or modify an Amazon MSK cluster's VPC connection, can configure the VPC connection without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon MSK cluster's VPC connection can omit the required tags, or remove them later through `UntagResource`. A VPC connection left without those tags still connects clients to the cluster and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `kafka:CreateVpcConnection` | `$.Tags{key}` |
| `kafka:UntagResource` | `$.TagKeys[*]` |

### Threat.KAFKA.VpcConnection.2

Threat actor, who controls a VPC-connected resource in the same VPC as an Amazon MSK cluster's VPC connection, can interact with the interface VPC endpoint of the VPC connection through overly permissive network rules and move laterally within the VPC.

**Impacts:** [Lateral Movement](../threat-impacts.md#lateral-movement)

**Mitigations:** [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3)

**Frameworks:** MITRE ATT&CK [T1021](https://attack.mitre.org/techniques/T1021/)

**Protocols:** `Kafka`

**Scoping** (for [Lateral movement through permissive network rules](../potential-threats.md#lateral-movement-through-permissive-network-rules)): An Amazon MSK cluster's VPC connection uses an interface VPC endpoint with network interfaces in your VPC subnets. A threat actor controlling another resource in that VPC can reach that endpoint through overly permissive network rules and move laterally.

### Threat.KAFKA.VpcConnection.3

Threat actor, with network access to an Amazon MSK cluster's VPC connection that permits traffic to services and administrative ports from unrestricted sources, can reach listening services and administrative ports on the VPC connection.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3)

**Frameworks:** MITRE ATT&CK [T1046](https://attack.mitre.org/techniques/T1046/)

**Protocols:** `Kafka`

**Scoping** (for [Network exposure through overly-permissive inbound security group rules](../potential-threats.md#network-exposure-through-overly-permissive-inbound-security-group-rules)): The security groups you specify for an Amazon MSK cluster's VPC connection attach to the network interfaces of its interface VPC endpoint (powered by AWS PrivateLink). An inbound rule permitting an unrestricted source range lets any host that can route to those interfaces reach their listening services.

### Threat.KAFKA.VpcConnection.4

Threat actor, with knowledge of an Amazon MSK cluster's VPC connection that has been configured to use SASL/SCRAM authentication with password-only sign-in credentials, can take advantage of the weak authentication mechanism to access the VPC connection.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Protocols:** `Kafka`

**Scoping** (for [Weak authentication problem](../potential-threats.md#weak-authentication-problem)): Your Amazon MSK cluster's VPC connection accepts password-only SASL/SCRAM sign-in credentials from Apache Kafka clients when you configure it for SASL/SCRAM authentication. A threat actor with network reach to the connection and a SASL/SCRAM user's password can authenticate to the cluster and act as that user.

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.KAFKA.1

Amazon MSK service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.KAFKA.2](#threatkafka2)

**Implemented by:** [Implementation.KAFKA.1](#implementationkafka1)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon MSK API calls from your VPCs can target clusters in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.KAFKA.2

Amazon MSK service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.KAFKA.1](#threatkafka1)

**Implemented by:** [Implementation.KAFKA.2](#implementationkafka2)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon MSK API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.KAFKA.Channel.1

An Amazon MSK cluster's channel should be configured to send logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.KAFKA.Channel.4](#threatkafkachannel4)

**Implemented by:** [Implementation.KAFKA.Channel.1](#implementationkafkachannel1), [Implementation.KAFKA.Channel.2](#implementationkafkachannel2), [Implementation.KAFKA.Channel.3](#implementationkafkachannel3)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): Through its `CreateChannel` logging configuration, your Amazon MSK cluster's channel publishes operational logs that record schema resolution events, delivery attempts and outcomes, and delivery errors. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateChannel` | `$.LoggingInfo.CloudWatchLogs.Enabled`, `$.LoggingInfo.CloudWatchLogs.LogGroup` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeChannel` | `$.ChannelArn` |

### Mitigation.KAFKA.Channel.2

An Amazon MSK cluster's channel's service execution role should be assumed only by Amazon MSK acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.KAFKA.Channel.3](#threatkafkachannel3)

**Implemented by:** [Implementation.KAFKA.Channel.4](#implementationkafkachannel4), [Implementation.KAFKA.Channel.5](#implementationkafkachannel5), [Implementation.KAFKA.Channel.6](#implementationkafkachannel6), [Implementation.KAFKA.Channel.7](#implementationkafkachannel7)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): Your cluster's channel binds a service execution role through the `$.S3DestinationConfiguration.ServiceExecutionRoleArn` or `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon MSK, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateChannel` | `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn`, `$.S3DestinationConfiguration.ServiceExecutionRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeChannel` | `$.ChannelArn` |

### Mitigation.KAFKA.Channel.3

An Amazon MSK cluster's channel's delivered data should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.KAFKA.Channel.1](#threatkafkachannel1)

**Implemented by:** [Implementation.KAFKA.Channel.8](#implementationkafkachannel8), [Implementation.KAFKA.Channel.9](#implementationkafkachannel9), [Implementation.KAFKA.Channel.10](#implementationkafkachannel10)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): When you create your Amazon MSK cluster's channel, the `$.EncryptionConfiguration.KmsKeyArn` request parameter specifies the AWS KMS key that encrypts the delivered data at rest. Encrypting this data with a customer managed key gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateChannel` | `$.EncryptionConfiguration.KmsKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeChannel` | `$.ChannelArn` |

### Mitigation.KAFKA.Channel.4

An Amazon MSK cluster's channel should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.KAFKA.Channel.2](#threatkafkachannel2)

**Implemented by:** [Implementation.KAFKA.Channel.11](#implementationkafkachannel11), [Implementation.KAFKA.Channel.12](#implementationkafkachannel12), [Implementation.KAFKA.Channel.13](#implementationkafkachannel13)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your cluster's channel when you call `CreateChannel`, through the `$.Tags{key}` request parameter, a key-to-value map separate from the cluster's own tags, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each cluster's channel supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateChannel` | `$.Tags{key}` |
| `kafka:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeChannel` | `$.ChannelArn` |

### Mitigation.KAFKA.Cluster.1

An Amazon MSK cluster should be configured to send broker and authorizer logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.KAFKA.Cluster.17](#threatkafkacluster17), [Threat.KAFKA.Cluster.21](#threatkafkacluster21)

**Implemented by:** [Implementation.KAFKA.Cluster.1](#implementationkafkacluster1), [Implementation.KAFKA.Cluster.2](#implementationkafkacluster2), [Implementation.KAFKA.Cluster.3](#implementationkafkacluster3)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): Your provisioned Amazon MSK cluster records broker activity in broker logs and authorization decisions in authorizer logs, and its logging configuration controls their delivery. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.LogGroup`, `$.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.BrokerLogs.CloudWatchLogs.LogGroup` |
| `kafka:CreateClusterV2` | `$.Provisioned.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, `$.Provisioned.LoggingInfo.AuthorizerLogs.CloudWatchLogs.LogGroup`, `$.Provisioned.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`, `$.Provisioned.LoggingInfo.BrokerLogs.CloudWatchLogs.LogGroup` |
| `kafka:UpdateMonitoring` | `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.LogGroup`, `$.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.BrokerLogs.CloudWatchLogs.LogGroup` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.2

An Amazon MSK cluster should be placed only in private subnets

**Goal:** [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)

**Addresses:** [Threat.KAFKA.Cluster.8](#threatkafkacluster8), [Threat.KAFKA.Cluster.15](#threatkafkacluster15), [Threat.KAFKA.Cluster.23](#threatkafkacluster23)

**Implemented by:** [Implementation.KAFKA.Cluster.4](#implementationkafkacluster4), [Implementation.KAFKA.Cluster.5](#implementationkafkacluster5), [Implementation.KAFKA.Cluster.6](#implementationkafkacluster6), [ManagedControl.KAFKA.Cluster.1](#managedcontrolkafkacluster1), [ManagedControl.KAFKA.Cluster.2](#managedcontrolkafkacluster2)

**Scoping** (for [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)): The required `$.BrokerNodeGroupInfo.ClientSubnets[*]` request parameter (`$.Serverless.VpcConfigs[*].SubnetIds[*]` for a serverless cluster) sets your cluster's client subnets, where Amazon MSK creates the elastic network interfaces that client applications use to produce and consume data. Private subnet placement helps prevent direct internet routing to those elastic network interfaces, reducing their network exposure.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.BrokerNodeGroupInfo.ClientSubnets[*]`, `$.BrokerNodeGroupInfo.ConnectivityInfo.NetworkType`, `$.BrokerNodeGroupInfo.ConnectivityInfo.PublicAccess.Type` |
| `kafka:CreateClusterV2` | `$.Provisioned.BrokerNodeGroupInfo.ClientSubnets[*]`, `$.Provisioned.BrokerNodeGroupInfo.ConnectivityInfo.NetworkType`, `$.Provisioned.BrokerNodeGroupInfo.ConnectivityInfo.PublicAccess.Type`, `$.Serverless.VpcConfigs[*].SubnetIds[*]` |
| `kafka:UpdateConnectivity` | `$.ConnectivityInfo.NetworkType`, `$.ConnectivityInfo.PublicAccess.Type` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |
| `kafka:ListNodes` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.3

An Amazon MSK cluster should have open monitoring with Prometheus (JMX Exporter and Node Exporter) enabled to collect detailed non-CloudWatch metrics

**Goal:** [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)

**Addresses:** [Threat.KAFKA.Cluster.1](#threatkafkacluster1), [Threat.KAFKA.Cluster.7](#threatkafkacluster7)

**Implemented by:** [Implementation.KAFKA.Cluster.7](#implementationkafkacluster7), [Implementation.KAFKA.Cluster.8](#implementationkafkacluster8), [Implementation.KAFKA.Cluster.9](#implementationkafkacluster9)

**Scoping** (for [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)): Your provisioned Amazon MSK cluster supports open monitoring with Prometheus (JMX Exporter and Node Exporter) by running both exporters in its brokers. This feature captures detailed operational telemetry, such as Apache Kafka JMX metrics and broker CPU and disk metrics, kept outside Amazon CloudWatch Metrics.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, `$.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker` |
| `kafka:CreateClusterV2` | `$.Provisioned.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, `$.Provisioned.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker` |
| `kafka:UpdateMonitoring` | `$.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, `$.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.4

An Amazon MSK cluster should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.KAFKA.Cluster.10](#threatkafkacluster10)

**Implemented by:** [Implementation.KAFKA.Cluster.10](#implementationkafkacluster10), [Implementation.KAFKA.Cluster.11](#implementationkafkacluster11), [Implementation.KAFKA.Cluster.12](#implementationkafkacluster12), [Implementation.KAFKA.Cluster.13](#implementationkafkacluster13), [Implementation.KAFKA.Cluster.14](#implementationkafkacluster14)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Amazon MSK API calls to your cluster can originate from any network, including unexpected networks, and your cluster's resource-based policy, the cluster policy, can authorize some of them. A network perimeter helps you confirm that your cluster can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:PutClusterPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:GetClusterPolicy` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.5

An Amazon MSK cluster's broker node should use an EC2 instance type that supports automatic encryption of instance-to-instance traffic

**Goal:** [Use Nitro instances](../mitigation-goals.md#use-nitro-instances)

**Addresses:** [Threat.KAFKA.Cluster.16](#threatkafkacluster16)

**Implemented by:** [Implementation.KAFKA.Cluster.15](#implementationkafkacluster15), [Implementation.KAFKA.Cluster.16](#implementationkafkacluster16)

**Scoping** (for [Use Nitro instances](../mitigation-goals.md#use-nitro-instances)): Amazon MSK runs your MSK Provisioned cluster's broker nodes on Amazon EC2 instances in a service-managed VPC dedicated to that cluster. The instance type that your broker size selects determines whether traffic between your cluster's broker nodes can be automatically encrypted in transit, which applies between supported instance types in the same Region on a direct network path.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.BrokerNodeGroupInfo.InstanceType` |
| `kafka:CreateClusterV2` | `$.Provisioned.BrokerNodeGroupInfo.InstanceType` |
| `kafka:UpdateBrokerType` | `$.TargetInstanceType` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterOperation` | `$.ClusterOperationArn` |
| `kafka:DescribeClusterOperationV2` | `$.ClusterOperationArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |
| `kafka:ListNodes` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.6

IAM principals should be restricted to accessing only trusted Amazon MSK cluster resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.KAFKA.Cluster.9](#threatkafkacluster9)

**Implemented by:** [Implementation.KAFKA.Cluster.17](#implementationkafkacluster17)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A cluster policy on an Amazon MSK cluster in another account can grant your principals access to that cluster. That access can include describing the cluster, retrieving its bootstrap brokers and creating VPC connections, plus Apache Kafka data-plane actions under IAM access control. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.KAFKA.Cluster.7

An Amazon MSK cluster should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.KAFKA.Cluster.2](#threatkafkacluster2), [Threat.KAFKA.Cluster.5](#threatkafkacluster5)

**Implemented by:** [Implementation.KAFKA.Cluster.18](#implementationkafkacluster18), [Implementation.KAFKA.Cluster.19](#implementationkafkacluster19)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): A provisioned Amazon MSK cluster encrypts its broker data at rest with an AWS KMS key that you can set only at cluster creation. MSK Serverless clusters use service-managed keys and have no key setting. Unlike the default AWS managed key, a customer managed key lets you control its lifecycle, including disabling it to make the cluster's data unavailable.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId` |
| `kafka:CreateClusterV2` | `$.Provisioned.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.8

An Amazon MSK cluster should use AWS IAM for access control

**Goal:** [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)

**Addresses:** [Threat.KAFKA.Cluster.4](#threatkafkacluster4), [Threat.KAFKA.Cluster.11](#threatkafkacluster11), [Threat.KAFKA.Cluster.18](#threatkafkacluster18)

**Implemented by:** [Implementation.KAFKA.Cluster.20](#implementationkafkacluster20), [Implementation.KAFKA.Cluster.21](#implementationkafkacluster21)

**Scoping** (for [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)): Your provisioned Amazon MSK cluster can authenticate Apache Kafka clients with SASL/SCRAM sign-in credentials or mutual TLS and authorize them with Apache Kafka ACLs. Amazon MSK also supports IAM access control for Apache Kafka clients.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.ClientAuthentication.Sasl.Iam.Enabled` |
| `kafka:CreateClusterV2` | `$.Provisioned.ClientAuthentication.Sasl.Iam.Enabled` |
| `kafka:UpdateConnectivity` | `$.ConnectivityInfo.VpcConnectivity.ClientAuthentication.Sasl.Iam.Enabled` |
| `kafka:UpdateSecurity` | `$.ClientAuthentication.Sasl.Iam.Enabled` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |
| `kafka:GetBootstrapBrokers` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.9

An Amazon MSK cluster policy should limit permissions to a subset of IAM principals, rather than granting access to all IAM principals

**Goal:** [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)

**Addresses:** [Threat.KAFKA.Cluster.6](#threatkafkacluster6)

**Implemented by:** [Implementation.KAFKA.Cluster.12](#implementationkafkacluster12), [Implementation.KAFKA.Cluster.22](#implementationkafkacluster22), [Implementation.KAFKA.Cluster.23](#implementationkafkacluster23)

**Scoping** (for [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)): An Amazon MSK cluster can carry its own cluster policy that names the IAM principals allowed to access the cluster, set through `$.Policy`. Requiring explicit principal definitions rather than wildcard principals helps prevent the cluster from inadvertently being made public or accessible to unintended actors.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:PutClusterPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:GetClusterPolicy` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.10

An Amazon MSK cluster should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.KAFKA.Cluster.8](#threatkafkacluster8), [Threat.KAFKA.Cluster.14](#threatkafkacluster14)

**Implemented by:** [Implementation.KAFKA.Cluster.13](#implementationkafkacluster13), [Implementation.KAFKA.Cluster.14](#implementationkafkacluster14), [Implementation.KAFKA.Cluster.24](#implementationkafkacluster24), [Implementation.KAFKA.Cluster.25](#implementationkafkacluster25), [Implementation.KAFKA.Cluster.26](#implementationkafkacluster26), [ManagedControl.KAFKA.Cluster.3](#managedcontrolkafkacluster3)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): Your Amazon MSK cluster supports a resource-based policy, the cluster policy, that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your Amazon MSK clusters to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:PutClusterPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:GetClusterPolicy` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.11

An Amazon MSK cluster should use client-broker encryption and in-cluster encryption with a TLS security policy in its Amazon MSK configuration to require encryption of data in transit

**Goal:** [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature)

**Addresses:** [Threat.KAFKA.Cluster.20](#threatkafkacluster20), [Threat.KAFKA.Cluster.22](#threatkafkacluster22)

**Implemented by:** [Implementation.KAFKA.Cluster.27](#implementationkafkacluster27), [Implementation.KAFKA.Cluster.28](#implementationkafkacluster28), [Implementation.KAFKA.Cluster.29](#implementationkafkacluster29), [ManagedControl.KAFKA.Cluster.4](#managedcontrolkafkacluster4), [ManagedControl.KAFKA.Cluster.5](#managedcontrolkafkacluster5)

**Scoping** (for [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature)): Your provisioned Amazon MSK cluster has three encryption-in-transit settings: client-broker encryption (TLS only, TLS and plaintext, or plaintext only), in-cluster encryption (encrypted or plaintext broker-to-broker communication), and a TLS security policy in its Amazon MSK configuration (the TLS protocol versions and cipher suites that every encrypted link accepts). Choosing TLS-only client-broker encryption and in-cluster encryption with a TLS security policy helps protect your Apache Kafka records in transit.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.ConfigurationInfo.Arn`, `$.ConfigurationInfo.Revision`, `$.EncryptionInfo.EncryptionInTransit.ClientBroker`, `$.EncryptionInfo.EncryptionInTransit.InCluster` |
| `kafka:CreateClusterV2` | `$.Provisioned.ConfigurationInfo.Arn`, `$.Provisioned.ConfigurationInfo.Revision`, `$.Provisioned.EncryptionInfo.EncryptionInTransit.ClientBroker`, `$.Provisioned.EncryptionInfo.EncryptionInTransit.InCluster` |
| `kafka:CreateConfiguration` | `$.ServerProperties` |
| `kafka:UpdateClusterConfiguration` | `$.ConfigurationInfo.Arn`, `$.ConfigurationInfo.Revision` |
| `kafka:UpdateClusterKafkaVersion` | `$.ConfigurationInfo.Arn`, `$.ConfigurationInfo.Revision` |
| `kafka:UpdateConfiguration` | `$.ServerProperties` |
| `kafka:UpdateSecurity` | `$.EncryptionInfo.EncryptionInTransit.ClientBroker` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |
| `kafka:DescribeConfigurationRevision` | `$.Arn`, `$.Revision` |
| `kafka:GetBootstrapBrokers` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.12

An Amazon MSK cluster should be accessed by an AWS service principal, such as the Amazon Data Firehose service principal, only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.KAFKA.Cluster.19](#threatkafkacluster19)

**Implemented by:** [Implementation.KAFKA.Cluster.30](#implementationkafkacluster30), [Implementation.KAFKA.Cluster.31](#implementationkafkacluster31), [Implementation.KAFKA.Cluster.32](#implementationkafkacluster32)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your Amazon MSK cluster can grant an AWS service principal, such as the Amazon Data Firehose service principal (`firehose.amazonaws.com`), the `kafka:CreateVpcConnection` action, which Firehose needs to connect to your cluster through private bootstrap brokers. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:PutClusterPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:GetClusterPolicy` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.13

An Amazon MSK cluster should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.KAFKA.Cluster.3](#threatkafkacluster3)

**Implemented by:** [Implementation.KAFKA.Cluster.33](#implementationkafkacluster33), [Implementation.KAFKA.Cluster.34](#implementationkafkacluster34), [Implementation.KAFKA.Cluster.35](#implementationkafkacluster35), [Implementation.KAFKA.Cluster.36](#implementationkafkacluster36), [Implementation.KAFKA.Cluster.37](#implementationkafkacluster37), [ManagedControl.KAFKA.Cluster.6](#managedcontrolkafkacluster6)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your Amazon MSK cluster at creation through the `$.Tags{key}` request parameter, a key-to-value map, on `CreateCluster` or `CreateClusterV2`, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each cluster supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.Tags{key}` |
| `kafka:CreateClusterV2` | `$.Tags{key}` |
| `kafka:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |
| `kafka:ListTagsForResource` | `$.ResourceArn` |

### Mitigation.KAFKA.Cluster.14

An Amazon MSK cluster should have enhanced monitoring enabled to collect detailed CloudWatch metrics

**Goal:** [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)

**Addresses:** [Threat.KAFKA.Cluster.1](#threatkafkacluster1), [Threat.KAFKA.Cluster.7](#threatkafkacluster7)

**Implemented by:** [Implementation.KAFKA.Cluster.38](#implementationkafkacluster38), [Implementation.KAFKA.Cluster.39](#implementationkafkacluster39), [Implementation.KAFKA.Cluster.40](#implementationkafkacluster40), [ManagedControl.KAFKA.Cluster.7](#managedcontrolkafkacluster7)

**Scoping** (for [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)): Enhanced monitoring, turned on by raising the `$.EnhancedMonitoring` monitoring level above `DEFAULT`, adds broker-level, topic-level and partition-level Apache Kafka metrics in Amazon CloudWatch for your provisioned Amazon MSK cluster. Collecting those metrics improves security visibility by providing finer-grained data for anomaly detection and incident response.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.EnhancedMonitoring` |
| `kafka:CreateClusterV2` | `$.Provisioned.EnhancedMonitoring` |
| `kafka:UpdateMonitoring` | `$.EnhancedMonitoring` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |

### Mitigation.KAFKA.Cluster.15

An Amazon MSK cluster should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.KAFKA.Cluster.8](#threatkafkacluster8), [Threat.KAFKA.Cluster.12](#threatkafkacluster12), [Threat.KAFKA.Cluster.13](#threatkafkacluster13)

**Implemented by:** [Implementation.KAFKA.Cluster.41](#implementationkafkacluster41), [Implementation.KAFKA.Cluster.42](#implementationkafkacluster42), [Implementation.KAFKA.Cluster.43](#implementationkafkacluster43), [Implementation.KAFKA.Cluster.44](#implementationkafkacluster44)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): The security groups you specify through `$.BrokerNodeGroupInfo.SecurityGroups[*]` or `$.Provisioned.BrokerNodeGroupInfo.SecurityGroups[*]` for a provisioned cluster (the VPC's default security group when you specify none), or through `$.Serverless.VpcConfigs[*].SecurityGroupIds[*]` for a serverless cluster, control traffic for the elastic network interfaces that Amazon MSK creates in your client subnets for the brokers. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your cluster.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateCluster` | `$.BrokerNodeGroupInfo.SecurityGroups[*]` |
| `kafka:CreateClusterV2` | `$.Provisioned.BrokerNodeGroupInfo.SecurityGroups[*]`, `$.Serverless.VpcConfigs[*].SecurityGroupIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeCluster` | `$.ClusterArn` |
| `kafka:DescribeClusterV2` | `$.ClusterArn` |
| `kafka:ListNodes` | `$.ClusterArn` |

### Mitigation.KAFKA.Replicator.1

An Amazon MSK cluster's replicator should be configured to send logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.KAFKA.Replicator.6](#threatkafkareplicator6), [Threat.KAFKA.Replicator.7](#threatkafkareplicator7)

**Implemented by:** [Implementation.KAFKA.Replicator.1](#implementationkafkareplicator1), [Implementation.KAFKA.Replicator.2](#implementationkafkareplicator2), [Implementation.KAFKA.Replicator.3](#implementationkafkareplicator3)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): An Amazon MSK cluster's replicator records its replication activity in logs, and the `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled` request parameter on `CreateReplicator` or `UpdateReplicationInfo` controls their delivery. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.LogGroup` |
| `kafka:UpdateReplicationInfo` | `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.LogGroup` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeReplicator` | `$.ReplicatorArn` |

### Mitigation.KAFKA.Replicator.2

An Amazon MSK cluster's replicator's service execution role should be assumed only by Amazon MSK acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.KAFKA.Replicator.5](#threatkafkareplicator5)

**Implemented by:** [Implementation.KAFKA.Replicator.4](#implementationkafkareplicator4), [Implementation.KAFKA.Replicator.5](#implementationkafkareplicator5), [Implementation.KAFKA.Replicator.6](#implementationkafkareplicator6), [Implementation.KAFKA.Replicator.7](#implementationkafkareplicator7)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): The `$.ServiceExecutionRoleArn` request parameter binds your Amazon MSK cluster's replicator to its service execution role, whose trust policy specifies which principals can assume it. Allowing only Amazon MSK, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.ServiceExecutionRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeReplicator` | `$.ReplicatorArn` |

### Mitigation.KAFKA.Replicator.3

An Amazon MSK cluster's replicator should be placed only in private subnets

**Goal:** [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)

**Addresses:** [Threat.KAFKA.Replicator.4](#threatkafkareplicator4), [Threat.KAFKA.Replicator.9](#threatkafkareplicator9)

**Implemented by:** [Implementation.KAFKA.Replicator.8](#implementationkafkareplicator8), [Implementation.KAFKA.Replicator.9](#implementationkafkareplicator9)

**Scoping** (for [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)): The required `$.KafkaClusters[*].VpcConfig.SubnetIds[*]` request parameter on `CreateReplicator` sets the client VPC subnets that hold your cluster's replicator's network interfaces. Private subnet placement helps prevent direct internet routing to your cluster's replicator's network interfaces, reducing their network exposure.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.KafkaClusters[*].VpcConfig.SubnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeReplicator` | `$.ReplicatorArn` |

### Mitigation.KAFKA.Replicator.4

An Amazon MSK cluster's replicator should be configured only with trusted OAuth identity providers

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.KAFKA.Replicator.2](#threatkafkareplicator2), [Threat.KAFKA.Replicator.3](#threatkafkareplicator3)

**Implemented by:** [Implementation.KAFKA.Replicator.10](#implementationkafkareplicator10), [Implementation.KAFKA.Replicator.11](#implementationkafkareplicator11)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An Amazon MSK cluster's replicator can authenticate to a self-managed Apache Kafka cluster with an access token from the OAuth identity provider whose token endpoint you set in the `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointUrl` request parameter. Configuring only trusted OAuth identity providers helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.ClientCredentialsAssertion.Audience`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.IamJwtBearer.Audience`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointTlsCertificateArn`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointUrl` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeReplicator` | `$.ReplicatorArn` |

### Mitigation.KAFKA.Replicator.5

An Amazon MSK cluster's replicator should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.KAFKA.Replicator.1](#threatkafkareplicator1)

**Implemented by:** [Implementation.KAFKA.Replicator.12](#implementationkafkareplicator12), [Implementation.KAFKA.Replicator.13](#implementationkafkareplicator13), [Implementation.KAFKA.Replicator.14](#implementationkafkareplicator14)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon MSK cluster's replicator through the `CreateReplicator` request parameter `$.Tags{key}`, a key-to-value map of tags separate from the cluster's tags, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each cluster's replicator supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.Tags{key}` |
| `kafka:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeReplicator` | `$.ReplicatorArn` |

### Mitigation.KAFKA.Replicator.6

An Amazon MSK cluster's replicator should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.KAFKA.Replicator.8](#threatkafkareplicator8)

**Implemented by:** [Implementation.KAFKA.Replicator.15](#implementationkafkareplicator15), [Implementation.KAFKA.Replicator.16](#implementationkafkareplicator16), [Implementation.KAFKA.Replicator.17](#implementationkafkareplicator17)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): The security groups you set through the `$.KafkaClusters[*].VpcConfig.SecurityGroupIds[*]` request parameter govern traffic on the elastic network interfaces your cluster's replicator places in your subnets. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your cluster's replicator.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateReplicator` | `$.KafkaClusters[*].VpcConfig.SecurityGroupIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeReplicator` | `$.ReplicatorArn` |

### Mitigation.KAFKA.Topic.1

An Amazon MSK cluster's topic should be deployed across more than one Availability Zone with the replication factor

**Goal:** [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment)

**Addresses:** [Threat.KAFKA.Topic.1](#threatkafkatopic1)

**Implemented by:** [Implementation.KAFKA.Topic.1](#implementationkafkatopic1), [Implementation.KAFKA.Topic.2](#implementationkafkatopic2)

**Scoping** (for [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment)): The `$.ReplicationFactor` request parameter on `CreateTopic` sets the replication factor of your cluster's topic on Standard brokers, and Amazon MSK spreads each partition's replicas across Availability Zones. Deploying an Amazon MSK cluster's topic across more than one Availability Zone helps keep it and its data available when one Availability Zone fails.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateTopic` | `$.ReplicationFactor` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeTopic` | `$.ClusterArn`, `$.TopicName` |
| `kafka:DescribeTopicPartitions` | `$.ClusterArn`, `$.TopicName` |
| `kafka:ListTopics` | `$.ClusterArn` |

### Mitigation.KAFKA.VpcConnection.1

An Amazon MSK cluster's VPC connection should use AWS IAM for access control

**Goal:** [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)

**Addresses:** [Threat.KAFKA.VpcConnection.4](#threatkafkavpcconnection4)

**Implemented by:** [Implementation.KAFKA.VpcConnection.1](#implementationkafkavpcconnection1), [Implementation.KAFKA.VpcConnection.2](#implementationkafkavpcconnection2)

**Scoping** (for [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)): Apache Kafka clients that connect privately through an Amazon MSK cluster's VPC connection can authenticate with SASL/SCRAM sign-in credentials or mutual TLS client certificates. Amazon MSK also supports IAM access control for these Apache Kafka clients.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateVpcConnection` | `$.Authentication` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeVpcConnection` | `$.Arn` |
| `kafka:ListClientVpcConnections` | `$.ClusterArn` |
| `kafka:ListVpcConnections` | *(any parameter)* |

### Mitigation.KAFKA.VpcConnection.2

An Amazon MSK cluster's VPC connection should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.KAFKA.VpcConnection.1](#threatkafkavpcconnection1)

**Implemented by:** [Implementation.KAFKA.VpcConnection.3](#implementationkafkavpcconnection3), [Implementation.KAFKA.VpcConnection.4](#implementationkafkavpcconnection4), [Implementation.KAFKA.VpcConnection.5](#implementationkafkavpcconnection5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a cluster's VPC connection through the `$.Tags{key}` key-to-value map when you call `CreateVpcConnection`, or later through `TagResource`, independently of the cluster's tags. Owner and purpose tags help track ownership and the business function each cluster's VPC connection supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateVpcConnection` | `$.Tags{key}` |
| `kafka:TagResource` | `$.Tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeVpcConnection` | `$.Arn` |

### Mitigation.KAFKA.VpcConnection.3

An Amazon MSK cluster's VPC connection should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.KAFKA.VpcConnection.2](#threatkafkavpcconnection2), [Threat.KAFKA.VpcConnection.3](#threatkafkavpcconnection3)

**Implemented by:** [Implementation.KAFKA.VpcConnection.6](#implementationkafkavpcconnection6), [Implementation.KAFKA.VpcConnection.7](#implementationkafkavpcconnection7), [Implementation.KAFKA.VpcConnection.8](#implementationkafkavpcconnection8)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): The security groups you associate with your cluster's VPC connection through `$.SecurityGroups[*]` govern traffic on the network interfaces of its interface VPC endpoint. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your cluster's VPC connection.

**Configure via**

| Operation | Parameters |
|---|---|
| `kafka:CreateVpcConnection` | `$.SecurityGroups[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `kafka:DescribeVpcConnection` | `$.Arn` |

---

## Implementations

### Implementation.KAFKA.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.KAFKA.1](#mitigationkafka1)

**Scoping** (for [Mitigation.KAFKA.1](#mitigationkafka1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon MSK API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon MSK resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.KAFKA.2

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.KAFKA.2](#mitigationkafka2)

**Scoping** (for [Mitigation.KAFKA.2](#mitigationkafka2)): This implementation guidance recommends governing Amazon MSK API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon MSK API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.KAFKA.Channel.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Channel`: `$.LoggingInfo.CloudWatchLogs.Enabled`, `$.LoggingInfo.CloudWatchLogs.LogGroup`

**Implements:** [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1)

**Scoping** (for [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1)): This implementation guidance recommends validating that `$.LoggingInfo.CloudWatchLogs.Enabled`, the CloudWatch Logs delivery flag, is true and `$.LoggingInfo.CloudWatchLogs.LogGroup`, the destination log group, is specified before provisioning. That check helps prevent an Amazon MSK cluster's channel from being provisioned without configured operational logging to CloudWatch Logs, for reviewing delivery outcomes and errors.

### Implementation.KAFKA.Channel.2

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`
- `kafka:CreateChannel` — `$.LoggingInfo.CloudWatchLogs.Enabled`, `$.LoggingInfo.CloudWatchLogs.LogGroup`
- `kafka:DeleteChannel`

**Implements:** [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1)

**Scoping** (for [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1)): This implementation guidance recommends recording `CreateChannel` calls that set `$.LoggingInfo.CloudWatchLogs.Enabled`, the setting that enables CloudWatch Logs delivery, and `$.LoggingInfo.CloudWatchLogs.LogGroup`, the destination log group. Recording these calls alongside `DeleteChannel` and the CloudWatch Logs `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` operations helps you detect changes that disable or weaken operational logging or erase its log records.

### Implementation.KAFKA.Channel.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListClustersV2`; check `$.ClusterInfoList[*].ClusterArn`
2. Call `kafka:ListChannels` with `$.ClusterArn`; check `$.Channels[*].ChannelArn`
3. Call `kafka:DescribeChannel` with `$.ClusterArn`, `$.ChannelArn`; check `$.LoggingInfo.CloudWatchLogs.Enabled`, `$.LoggingInfo.CloudWatchLogs.LogGroup`

**Implements:** [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1)

**Scoping** (for [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1)): This implementation guidance recommends reading `$.LoggingInfo.CloudWatchLogs.Enabled`, whether the channel sends logs to CloudWatch Logs, and `$.LoggingInfo.CloudWatchLogs.LogGroup`, the log group that receives them, through `DescribeChannel` for each channel that `ListChannels` returns in each of your clusters. Flagging channels not set to send logs to a named log group helps you detect gaps in channel operational logging to CloudWatch Logs.

### Implementation.KAFKA.Channel.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Channel`: `$.S3DestinationConfiguration.ServiceExecutionRoleArn`, `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn`

**Implements:** [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2)

**Scoping** (for [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2)): This implementation guidance recommends validating the trust policy of `$.S3DestinationConfiguration.ServiceExecutionRoleArn` or `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn`, your channel's service execution role, including source conditions on service principals, before provisioning. This helps prevent the channel from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KAFKA.Channel.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListClustersV2`; check `$.ClusterInfoList[*].ClusterArn`
2. Call `kafka:ListChannels` with `$.ClusterArn`; check `$.Channels[*].ChannelArn`
3. Call `kafka:DescribeChannel` with `$.ClusterArn`, `$.ChannelArn`; check `$.S3DestinationConfiguration.ServiceExecutionRoleArn`, `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn`
4. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
5. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
7. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2)

**Scoping** (for [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2)): This implementation guidance recommends reading `$.S3DestinationConfiguration.ServiceExecutionRoleArn` or `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn`, your channel's service execution role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain.

The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KAFKA.Channel.6

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `kafka.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2)

**Scoping** (for [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon MSK cluster's channel's service execution role, `$.S3DestinationConfiguration.ServiceExecutionRoleArn` or `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn`, to the `kafka.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon MSK from assuming the role on behalf of channels outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.KAFKA.Channel.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2)

**Scoping** (for [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon MSK cluster's channel's service execution role, `$.S3DestinationConfiguration.ServiceExecutionRoleArn` or `$.IcebergDestinationConfiguration.ServiceExecutionRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.KAFKA.Channel.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Channel`: `$.EncryptionConfiguration.KmsKeyArn`

**Implements:** [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3)

**Scoping** (for [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3)): This implementation guidance recommends validating `$.EncryptionConfiguration.KmsKeyArn`, the key that encrypts the data your channel delivers to its destination, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon MSK cluster's channel from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.KAFKA.Channel.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListClustersV2`; check `$.ClusterInfoList[*].ClusterArn`
2. Call `kafka:ListChannels` with `$.ClusterArn`; check `$.Channels[*].ChannelArn`
3. Call `kafka:DescribeChannel` with `$.ClusterArn`, `$.ChannelArn`; check `$.EncryptionConfiguration.KmsKeyArn`
4. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3)

**Scoping** (for [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3)): This implementation guidance recommends reading `$.EncryptionConfiguration.KmsKeyArn`, the key that encrypts your channel's delivered data, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging channels whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.KAFKA.Channel.10

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3tables:CreateTable` | `arn:aws:s3tables:*:*:bucket/*` | `aws:RequestTag/TableName`, `s3tables:KMSKeyArn` |

**Implements:** [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3)

**Scoping** (for [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3)): This implementation guidance recommends applying the `s3tables:KMSKeyArn` condition key in a service control policy (SCP) to govern `s3tables:CreateTable`, scoped by `aws:RequestTag/TableName`. This condition helps prevent creating a channel's Apache Iceberg table without an approved customer managed key at `$.EncryptionConfiguration.KmsKeyArn`, the key that encrypts delivered data.

**Reference:** Requests that `s3tables:CreateTable` authorizes accept only customer managed keys, not AWS managed keys, for server-side encryption with AWS KMS keys (SSE-KMS). This native restriction concerns the key type, not which customer managed key encrypts the table. The `s3tables:KMSKeyArn` condition adds that limit by restricting table creation to the customer managed keys you approve. The condition evaluates on the table-creation request that Amazon MSK makes with your channel's service execution role on first delivery.

### Implementation.KAFKA.Channel.11

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Channel`: `$.Tags{key}`

**Implements:** [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4)

**Scoping** (for [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon MSK channel that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.KAFKA.Channel.12

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListClustersV2`; check `$.ClusterInfoList[*].ClusterArn`
2. Call `kafka:ListChannels` with `$.ClusterArn`; check `$.Channels[*].ChannelArn`
3. Call `kafka:DescribeChannel` with `$.ClusterArn`, `$.ChannelArn`; check `$.Tags{key}`

**Implements:** [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4)

**Scoping** (for [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4)): This implementation guidance recommends reading `$.Tags{key}` on each channel listed through `$.Channels[*].ChannelArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each channel to an accountable owner and the business function it supports.

### Implementation.KAFKA.Channel.13

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kafka:CreateChannel` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kafka:TagResource` | `arn:aws:kafka:*:*:channel/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kafka:UntagResource` | `arn:aws:kafka:*:*:channel/*` | `aws:TagKeys` |

**Implements:** [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4)

**Scoping** (for [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4)): This implementation guidance recommends restricting `kafka:CreateChannel` and `kafka:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon MSK cluster's channel without the owner and purpose tag keys, or removing them through `kafka:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.KAFKA.Cluster.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.BrokerLogs.CloudWatchLogs.LogGroup`, `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.LogGroup`

**Implements:** [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1)

**Scoping** (for [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1)): This implementation guidance recommends validating that `$.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled` and `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, the settings that turn on CloudWatch Logs delivery for broker and authorizer logs, are true and that `$.LoggingInfo.BrokerLogs.CloudWatchLogs.LogGroup` and `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.LogGroup`, their destination log groups, are specified before provisioning. That check helps prevent an Amazon MSK cluster from being provisioned without configured broker and authorizer logging to CloudWatch Logs, which lets you review the cluster's authorization decisions and client communications.

### Implementation.KAFKA.Cluster.2

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`
- `kafka:CreateCluster` — `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`
- `kafka:CreateClusterV2` — `$.Provisioned.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, `$.Provisioned.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`
- `kafka:UpdateMonitoring` — `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, `$.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`

**Implements:** [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1)

**Scoping** (for [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1)): This implementation guidance recommends recording `UpdateMonitoring` calls that set `$.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`, the CloudWatch Logs delivery setting for broker logs, and `$.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, the same setting for authorizer logs. Recording these calls alongside `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` calls on the destination log group helps you detect changes that disable or weaken broker and authorizer logging or erase its log records. Recording `CreateCluster` and `CreateClusterV2` as well lets you detect an Amazon MSK cluster created without this logging.

### Implementation.KAFKA.Cluster.3

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::Cluster`: `$.configuration.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`, `$.configuration.LoggingInfo.BrokerLogs.CloudWatchLogs.LogGroup`, `$.configuration.Arn`

**Implements:** [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1)

**Scoping** (for [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1)): This implementation guidance recommends reading each cluster's CloudWatch Logs delivery settings, such as `$.configuration.LoggingInfo.BrokerLogs.CloudWatchLogs.Enabled`, the broker log setting on its configuration item, and `$.ClusterInfo.LoggingInfo.AuthorizerLogs.CloudWatchLogs.Enabled`, the authorizer log setting that `DescribeCluster` returns for `$.configuration.Arn`, the cluster's ARN. Flagging clusters where either setting is not `true` or no log group is named helps you detect gaps in broker and authorizer logging to CloudWatch Logs. It does not flag a broker log level that you set dynamically to `WARN` or `ERROR`, which stops `INFO`-level broker log records while the broker log delivery settings remain configured.

### Implementation.KAFKA.Cluster.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.BrokerNodeGroupInfo.ClientSubnets[*]`

**Implements:** [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)

**Scoping** (for [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)): This implementation guidance recommends validating `$.BrokerNodeGroupInfo.ClientSubnets[*]`, the client subnets hosting the cluster's network interfaces, by resolving each subnet's route table for a default route to an internet gateway before provisioning. Subnets carrying that route fail validation, which helps prevent an Amazon MSK cluster from being provisioned in a public subnet.

### Implementation.KAFKA.Cluster.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::ServerlessCluster`: `$.VpcConfigs[*].SubnetIds[*]`

**Implements:** [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)

**Scoping** (for [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)): This implementation guidance recommends validating `$.VpcConfigs[*].SubnetIds[*]`, the subnets hosting the serverless cluster's VPC endpoints, by resolving each subnet's route table for a default route to an internet gateway before provisioning. Subnets carrying that route fail validation, which helps prevent an Amazon MSK Serverless cluster from being provisioned in a public subnet.

### Implementation.KAFKA.Cluster.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListClustersV2`; check `$.ClusterInfoList[*].Provisioned.BrokerNodeGroupInfo.ClientSubnets[*]`, `$.ClusterInfoList[*].Serverless.VpcConfigs[*].SubnetIds[*]`
2. Call `ec2:DescribeSubnets` with `$.SubnetId[*]`; check `$.subnetSet[*].subnetId`, `$.subnetSet[*].vpcId`
3. Call `ec2:DescribeRouteTables` with `$.Filter`; check `$.routeTableSet[*].routeSet[*].gatewayId`, `$.routeTableSet[*].routeSet[*].destinationCidrBlock` = `0.0.0.0/0`, `$.routeTableSet[*].routeSet[*].destinationIpv6CidrBlock` = `::/0`

**Implements:** [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)

**Scoping** (for [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)): This implementation guidance recommends reading `$.ClusterInfoList[*].Provisioned.BrokerNodeGroupInfo.ClientSubnets[*]` or `$.ClusterInfoList[*].Serverless.VpcConfigs[*].SubnetIds[*]`, the subnets holding your cluster's network interfaces, then resolving each subnet's route table. Flagging an Amazon MSK cluster with a subnet whose default route targets an internet gateway, read at `$.routeTableSet[*].routeSet[*].gatewayId`, helps you detect placement in a public subnet.

### Implementation.KAFKA.Cluster.7

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, `$.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker`

**Implements:** [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3)

**Scoping** (for [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3)): This implementation guidance recommends validating that `$.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, the JMX Exporter setting, and `$.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker`, the Node Exporter setting, are both set to `true` before provisioning. That validation helps prevent an Amazon MSK cluster without open monitoring with Prometheus (JMX Exporter and Node Exporter) from being provisioned.

### Implementation.KAFKA.Cluster.8

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `kafka:UpdateMonitoring` — `$.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, `$.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker`

**Implements:** [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3)

**Scoping** (for [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3)): This implementation guidance recommends recording the `UpdateMonitoring` calls on your Amazon MSK cluster that rewrite `$.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, whether the JMX Exporter runs, and `$.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker`, whether the Node Exporter runs. Recording those calls and their calling identity helps you detect a change that stops the detailed telemetry collected outside Amazon CloudWatch Metrics.

### Implementation.KAFKA.Cluster.9

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::Cluster`: `$.configuration.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, `$.configuration.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker`

**Implements:** [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3)

**Scoping** (for [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3)): This implementation guidance recommends flagging each Amazon MSK cluster whose `$.configuration.OpenMonitoring.Prometheus.JmxExporter.EnabledInBroker`, the JMX Exporter setting, or `$.configuration.OpenMonitoring.Prometheus.NodeExporter.EnabledInBroker`, the Node Exporter setting, is missing or not set to true for open monitoring with Prometheus. Flagging them helps you detect resources whose recorded configuration does not enable open monitoring with Prometheus (JMX Exporter and Node Exporter).

### Implementation.KAFKA.Cluster.10

*Guidance — Directive*

Consider implementing standard infrastructure security controls to restrict which networks and IP addresses can access your Amazon MSK clusters. These controls include security groups, network access control lists (network ACLs), and firewalls such as AWS Network Firewall. For a provisioned cluster, the security groups on the brokers' elastic network interfaces control which traffic can reach the brokers. If you don't specify a security group when you create the cluster, Amazon MSK uses the default security group associated with the VPC.

- [Amazon VPC security groups](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-security-groups.html)
- [Amazon VPC network access control lists](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-network-acls.html)
- [AWS Network Firewall](https://aws.amazon.com/network-firewall/)

**Implements:** [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4)

**Scoping** (for [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4)): This implementation guidance recommends restricting which networks and IP addresses can reach your Amazon MSK cluster by using standard infrastructure security controls. Security groups, network access control lists (network ACLs), and firewalls such as AWS Network Firewall filter traffic before it reaches your brokers. Whichever client authentication method you use, restricting that traffic helps your cluster be accessed only from expected networks.

### Implementation.KAFKA.Cluster.11

*Resource policy — Preventive*

Attaches to `AWS::MSK::Cluster` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kafka:*` | `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${Uuid}` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:SourceVpc` (alternatives: `aws:SourceVpce`), `aws:ViaAWSService` |
| `kafka:*` | `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${Uuid}` | `aws:RequestedRegion`, `aws:SourceVpc` |

**Implements:** [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4)

**Scoping** (for [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4)): This implementation guidance recommends governing Amazon MSK API calls against your cluster with the `aws:SourceIp`, `aws:SourceVpc`, and `aws:RequestedRegion` condition keys in its resource-based policy. These conditions help restrict `kafka:GetBootstrapBrokers` and the other Amazon MSK API actions that the cluster policy governs to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys. These scope access to a specific VPC or VPC endpoint. Because VPC IDs are unique only within a Region, pair `aws:SourceVpc` with `aws:RequestedRegion`. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.KAFKA.Cluster.12

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::ClusterPolicy`: `$.Policy`

**Implements:** [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4), [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9)

**Scoping** (for [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9)): This implementation guidance recommends validating the cluster policy declared in `$.Policy` for your MSK cluster with a public-access check before provisioning the policy resource. A policy that can grant public access fails this check, helping prevent a public-access grant on your MSK cluster from being provisioned.

**Scoping** (for [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4)): This implementation guidance recommends validating `$.Policy`, your cluster's resource-based policy, for the `aws:SourceIp`, `aws:SourceVpc`, and `aws:SourceVpce` condition keys before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your Amazon MSK cluster.

**Data perimeter** (for [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4)): A CloudFormation Hook on the `AWS::MSK::ClusterPolicy` resource type helps prevent your developers from specifying a `$.Policy` value that grants permissions to unexpected networks. The hook can fail the provisioning operation when that policy does not restrict access to expected networks.
- [AWS::MSK::ClusterPolicy resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-msk-clusterpolicy.html)
- [Policy property of AWS::MSK::ClusterPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-msk-clusterpolicy.html#cfn-msk-clusterpolicy-policy)

### Implementation.KAFKA.Cluster.13

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `kafka:PutClusterPolicy` — `$.Policy`

**Implements:** [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4), [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)

**Scoping** (for [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)): This implementation guidance recommends monitoring CloudTrail management events for `PutClusterPolicy` calls against your Amazon MSK clusters. Reviewing `$.Policy`, the cluster policy document that each call applies, helps you detect grants to identities outside your organization.

**Scoping** (for [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4)): This implementation guidance recommends monitoring CloudTrail management events for `PutClusterPolicy` and reviewing `$.Policy`, the resource-based policy each call sets on your Amazon MSK cluster. Reviewing each change helps you detect cluster policy updates that may allow access to your cluster from unexpected networks.

**Data perimeter:** The identity perimeter objective is that only trusted identities can access your resources. A cluster policy can grant access to your Amazon MSK cluster from other AWS accounts. Monitoring `PutClusterPolicy` calls through CloudTrail management events, specifically the `$.Policy` request parameter, helps you detect changes that extend access beyond trusted identities. If a change grants access to identities outside your organization, remediate with the responsive controls of your choice.
- [Amazon MSK API Reference: PutClusterPolicy](https://docs.aws.amazon.com/msk/1.0/apireference/clusters-clusterarn-policy.html#PutClusterPolicy)
- [Amazon MSK API Reference: PutClusterPolicy request schema and Policy parameter](https://docs.aws.amazon.com/msk/1.0/apireference/clusters-clusterarn-policy.html#clusters-clusterarn-policy-schemas)

**Data perimeter:** To complement your network perimeter, monitor `PutClusterPolicy` calls in your environment, specifically the `$.Policy` request parameter that carries the cluster policy. When a change may let your cluster be accessed from unexpected networks, remediate it with the responsive controls of your choice.
- [PutClusterPolicy request body schema: the policy parameter](https://docs.aws.amazon.com/msk/1.0/apireference/clusters-clusterarn-policy.html#clusters-clusterarn-policy-schemas)
- [Amazon MSK API Reference: PutClusterPolicy](https://docs.aws.amazon.com/msk/1.0/apireference/clusters-clusterarn-policy.html#PutClusterPolicy)

### Implementation.KAFKA.Cluster.14

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kafka:PutClusterPolicy` | `arn:aws:kafka:*:*:cluster/*/*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4), [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)

**Scoping** (for [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to restrict `kafka:PutClusterPolicy` permissions on your Amazon MSK clusters. As a result, principals in your organization that you have not designated are restricted from setting a cluster policy. Because a cluster policy can grant other AWS accounts access to your cluster, the restriction helps prevent unintended grants to identities outside your organization.

**Scoping** (for [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4)): This implementation guidance recommends restricting `kafka:PutClusterPolicy` in a service control policy (SCP) while exempting IAM principals you tag to manage cluster policies (`aws:PrincipalTag/dp:exclude:identity`). Network perimeter conditions in a cluster policy can help your Amazon MSK cluster be accessed only from expected networks. The restriction helps prevent other IAM principals from replacing those conditions.

**Data perimeter:** Amazon MSK is not among the services that support resource control policies (RCPs). You can instead apply network perimeter conditions to your cluster in its cluster policy, a resource-based policy. An IAM principal that can call `PutClusterPolicy` can replace that policy document. Restricting `kafka:PutClusterPolicy` permissions to select principals helps protect the conditions you set there.
- [Amazon MSK API Reference: PutClusterPolicy](https://docs.aws.amazon.com/msk/1.0/apireference/clusters-clusterarn-policy.html#PutClusterPolicy)
- [Example SCP: Restrict resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

**Data perimeter:** Resource control policies (RCPs) do not currently apply to Amazon MSK actions. You therefore cannot use an RCP to set the maximum permissions available on your clusters. Restricting `kafka:PutClusterPolicy` permissions in a service control policy (SCP) to principals you designate helps you govern cluster policy grants centrally. You designate those principals through the `aws:PrincipalTag/dp:exclude:identity` condition key.
- [PutClusterPolicy – Amazon MSK API Reference](https://docs.aws.amazon.com/msk/1.0/apireference/clusters-clusterarn-policy.html#PutClusterPolicy)
- [Example SCP: restrict resource-based policy configurations](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.KAFKA.Cluster.15

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.BrokerNodeGroupInfo.InstanceType`

**Implements:** [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5)

**Scoping** (for [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5)): This implementation guidance recommends validating `$.BrokerNodeGroupInfo.InstanceType`, the instance type of your broker nodes, before provisioning, which helps prevent an Amazon MSK cluster configured with instance types without automatic instance-to-instance encryption from being provisioned. That helps provide an additional layer of encryption in transit between your broker nodes without application changes.

### Implementation.KAFKA.Cluster.16

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::Cluster`: `$.configuration.BrokerNodeGroupInfo.InstanceType`

**Implements:** [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5)

**Scoping** (for [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5)): This implementation guidance recommends comparing the broker instance type of your Amazon MSK cluster at `$.configuration.BrokerNodeGroupInfo.InstanceType` with EC2 encryption-in-transit support at `$.instanceTypeSet[*].networkInfo.encryptionInTransitSupported`. That comparison flags an Amazon MSK cluster configured with instance types without automatic encryption of instance-to-instance traffic.

### Implementation.KAFKA.Cluster.17

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.KAFKA.Cluster.6](#mitigationkafkacluster6)

**Scoping** (for [Mitigation.KAFKA.Cluster.6](#mitigationkafkacluster6)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon MSK API calls. As a result, your identities are restricted from accessing clusters outside your organization, except through SASL/SCRAM, mutual TLS, or unauthenticated Apache Kafka connections.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.KAFKA.Cluster.18

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId`

**Implements:** [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7)

**Scoping** (for [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7)): This implementation guidance recommends validating `$.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId`, the AWS KMS key that encrypts your Amazon MSK cluster's broker data at rest, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon MSK cluster from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.KAFKA.Cluster.19

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::Cluster`: `$.configuration.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId`

**Implements:** [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7)

**Scoping** (for [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7)): This implementation guidance recommends reading `$.configuration.EncryptionInfo.EncryptionAtRest.DataVolumeKMSKeyId`, the AWS KMS key that encrypts your cluster's data at rest, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging Amazon MSK clusters whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.KAFKA.Cluster.20

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.ClientAuthentication.Sasl.Iam.Enabled`, `$.BrokerNodeGroupInfo.ConnectivityInfo.VpcConnectivity.ClientAuthentication.Sasl.Iam.Enabled`

**Implements:** [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8)

**Scoping** (for [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8)): This implementation guidance recommends validating that `$.ClientAuthentication.Sasl.Iam.Enabled`, the cluster's SASL/IAM client authentication setting, is `true` to enable IAM access control before provisioning, and that `$.BrokerNodeGroupInfo.ConnectivityInfo.VpcConnectivity.ClientAuthentication.Sasl.Iam.Enabled`, its SASL/IAM setting for multi-VPC private connectivity, is `true` when your template turns that connectivity on. This validation helps prevent an Amazon MSK cluster that relies only on SASL/SCRAM, mutual TLS, or unauthenticated access from being provisioned.

### Implementation.KAFKA.Cluster.21

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::Cluster`: `$.configuration.ClientAuthentication.Sasl.Iam.Enabled`

**Implements:** [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8)

**Scoping** (for [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8)): This implementation guidance recommends flagging an Amazon MSK cluster whose `$.configuration.ClientAuthentication.Sasl.Iam.Enabled`, the IAM access control setting for client authentication, is false or absent. Flagging these clusters helps you detect where Apache Kafka clients can connect, read, and write data without IAM policies authorizing actions such as `kafka-cluster:Connect`, `kafka-cluster:ReadData`, and `kafka-cluster:WriteData`.

### Implementation.KAFKA.Cluster.22

*Resource policy — Preventive*

Attaches to `AWS::MSK::Cluster` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kafka:CreateVpcConnection`, `kafka:DescribeCluster`, `kafka:DescribeClusterV2`, `kafka:GetBootstrapBrokers` | `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${Uuid}` | `aws:PrincipalAccount` |

**Implements:** [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9)

**Scoping** (for [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9)): This implementation guidance recommends governing multi-VPC private connectivity actions in your Amazon MSK cluster's cluster policy, `$.Policy`, with the `aws:PrincipalAccount` condition key. As a result, principals outside the accounts you name are restricted from setting up private connectivity to your cluster, even when multi-VPC connectivity is turned on.

**Reference:** Confirm that resource-based policies grant access only to authorized identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.KAFKA.Cluster.23

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::ClusterPolicy`: `$.configuration.Policy`

**Implements:** [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9)

**Scoping** (for [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9)): This implementation guidance recommends evaluating the cluster policy at `$.configuration.Policy` of your Amazon MSK cluster for grants to a wildcard principal. Flagging an Amazon MSK cluster whose policy grants access to a wildcard principal without an organization condition helps you detect a policy that can make the cluster public or accessible to unintended actors.

### Implementation.KAFKA.Cluster.24

*Resource policy — Preventive*

Attaches to `AWS::MSK::Cluster` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kafka-cluster:*` | `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${ClusterUuid}`, `arn:${Partition}:kafka:${Region}:${Account}:group/${ClusterName}/${ClusterUuid}/${GroupName}`, `arn:${Partition}:kafka:${Region}:${Account}:topic/${ClusterName}/${ClusterUuid}/${TopicName}`, `arn:${Partition}:kafka:${Region}:${Account}:transactional-id/${ClusterName}/${ClusterUuid}/${TransactionalId}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `kafka-cluster:*` | `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${ClusterUuid}`, `arn:${Partition}:kafka:${Region}:${Account}:group/${ClusterName}/${ClusterUuid}/${GroupName}`, `arn:${Partition}:kafka:${Region}:${Account}:topic/${ClusterName}/${ClusterUuid}/${TopicName}`, `arn:${Partition}:kafka:${Region}:${Account}:transactional-id/${ClusterName}/${ClusterUuid}/${TransactionalId}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |
| `kafka:*` | `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${Uuid}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `kafka:*` | `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${Uuid}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)

**Scoping** (for [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)): This implementation guidance recommends governing Amazon MSK API calls against your cluster with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your cluster.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.KAFKA.Cluster.25

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::ClusterPolicy`: `$.Policy`

**Implements:** [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)

**Scoping** (for [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)): This implementation guidance recommends validating `$.Policy`, the resource-based policy on your Amazon MSK cluster, before provisioning the cluster policy. The hook helps prevent a policy that can grant access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Data perimeter** (for [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)): The `$.Policy` property of an `AWS::MSK::ClusterPolicy` resource holds the cluster policy that can grant other AWS accounts access to your Amazon MSK cluster. A CloudFormation hook helps prevent developers from specifying a `$.Policy` value that grants permissions to identities other than your trusted identities. This check supports the identity perimeter objective that only trusted identities can access your resources.
- [AWS::MSK::ClusterPolicy resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-msk-clusterpolicy.html)
- [Policy property of AWS::MSK::ClusterPolicy](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-msk-clusterpolicy.html#cfn-msk-clusterpolicy-policy)

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KAFKA.Cluster.26

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::ClusterPolicy`: `$.configuration.Policy`

**Implements:** [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)

**Scoping** (for [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)): This implementation guidance recommends reading `$.configuration.Policy`, the resource-based policy (cluster policy) attached to your cluster, and evaluating it for access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect IAM-authorized access to your Amazon MSK cluster that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KAFKA.Cluster.27

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.EncryptionInfo.EncryptionInTransit.ClientBroker`, `$.EncryptionInfo.EncryptionInTransit.InCluster`

**Implements:** [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)

**Scoping** (for [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)): This implementation guidance recommends validating that `$.EncryptionInfo.EncryptionInTransit.ClientBroker`, the client-broker encryption setting, is `TLS` and `$.EncryptionInfo.EncryptionInTransit.InCluster`, the in-cluster encryption setting, is `true` before provisioning an Amazon MSK cluster. This check helps prevent an Amazon MSK cluster from being provisioned with plaintext allowed for client-broker or in-cluster communication, leaving that traffic in cleartext.

### Implementation.KAFKA.Cluster.28

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Configuration`: `$.ServerProperties`

**Implements:** [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)

**Scoping** (for [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)): This implementation guidance recommends validating that `$.ServerProperties`, the `server.properties` contents, sets `tls.security.policy` to your chosen TLS security policy before provisioning an Amazon MSK configuration. This check helps prevent an Amazon MSK configuration from being provisioned without that policy for the encrypted links of the clusters that use it.

### Implementation.KAFKA.Cluster.29

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::Cluster`: `$.configuration.EncryptionInfo.EncryptionInTransit.ClientBroker`, `$.configuration.EncryptionInfo.EncryptionInTransit.InCluster`, `$.configuration.ConfigurationInfo.Arn`, `$.configuration.ConfigurationInfo.Revision`

**Implements:** [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)

**Scoping** (for [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)): This implementation guidance recommends reading `$.configuration.EncryptionInfo.EncryptionInTransit.ClientBroker`, the client-broker encryption setting, `$.configuration.EncryptionInfo.EncryptionInTransit.InCluster`, the in-cluster (broker-to-broker) encryption setting, `$.configuration.ConfigurationInfo.Arn`, the Amazon MSK configuration the cluster uses, and `$.configuration.ConfigurationInfo.Revision`, the revision it applies, recorded for your Amazon MSK clusters, and then `$.ServerProperties`, the `server.properties` contents of that revision, which can set `tls.security.policy`. Flagging Amazon MSK clusters that allow plaintext client-broker communication (`TLS_PLAINTEXT` or `PLAINTEXT`), or that turn off in-cluster encryption, helps you detect Apache Kafka traffic that travels between clients and brokers, or among broker nodes, without TLS protection. Flagging Amazon MSK clusters whose applied configuration omits the `tls.security.policy` value you require helps you detect encrypted links whose configuration does not set that policy.

### Implementation.KAFKA.Cluster.30

*Resource policy — Preventive*

Attaches to `AWS::MSK::Cluster` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kafka:CreateVpcConnection`, `kafka:DescribeClusterV2`, `kafka:GetBootstrapBrokers` | `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${Uuid}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12)

**Scoping** (for [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12)): This implementation guidance recommends governing `kafka:CreateVpcConnection`, `kafka:GetBootstrapBrokers`, and `kafka:DescribeClusterV2` on your Amazon MSK cluster with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from setting up private connectivity to your Amazon MSK cluster and reading its broker endpoints and configuration.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.KAFKA.Cluster.31

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::ClusterPolicy`: `$.Policy`

**Implements:** [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12)

**Scoping** (for [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12)): This implementation guidance recommends validating `$.Policy`, your Amazon MSK cluster's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KAFKA.Cluster.32

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::ClusterPolicy`: `$.configuration.Policy`

**Implements:** [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12)

**Scoping** (for [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12)): This implementation guidance recommends reading `$.configuration.Policy`, your Amazon MSK cluster's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KAFKA.Cluster.33

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.Tags{key}`

**Implements:** [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)

**Scoping** (for [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon MSK cluster that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.KAFKA.Cluster.34

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::ServerlessCluster`: `$.Tags{key}`

**Implements:** [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)

**Scoping** (for [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon MSK cluster that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.KAFKA.Cluster.35

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::Cluster`: `$.tags[*].key`

**Implements:** [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)

**Scoping** (for [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon MSK cluster and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon MSK cluster to an accountable owner and the business function it supports.

### Implementation.KAFKA.Cluster.36

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::ServerlessCluster`: `$.configuration.Tags`

**Implements:** [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)

**Scoping** (for [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)): This implementation guidance recommends reading `$.configuration.Tags` on each Amazon MSK cluster and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon MSK cluster to an accountable owner and the business function it supports.

### Implementation.KAFKA.Cluster.37

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kafka:CreateCluster`, `kafka:CreateClusterV2` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kafka:TagResource` | `arn:aws:kafka:*:*:cluster/*/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kafka:UntagResource` | `arn:aws:kafka:*:*:cluster/*/*` | `aws:TagKeys` |

**Implements:** [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)

**Scoping** (for [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)): This implementation guidance recommends restricting `kafka:CreateCluster`, `kafka:CreateClusterV2`, and `kafka:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon MSK cluster without the owner and purpose tag keys, or removing them through `kafka:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.KAFKA.Cluster.38

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.EnhancedMonitoring`

**Implements:** [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14)

**Scoping** (for [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14)): This implementation guidance recommends validating `$.EnhancedMonitoring`, the cluster's enhanced monitoring level, set to `PER_BROKER`, `PER_TOPIC_PER_BROKER`, or `PER_TOPIC_PER_PARTITION` before provisioning. That validation helps address the mitigation by preventing an Amazon MSK cluster from being provisioned without detailed CloudWatch metrics.

### Implementation.KAFKA.Cluster.39

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `kafka:CreateCluster` — `$.EnhancedMonitoring`
- `kafka:CreateClusterV2` — `$.Provisioned.EnhancedMonitoring`
- `kafka:UpdateMonitoring` — `$.EnhancedMonitoring`

**Implements:** [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14)

**Scoping** (for [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14)): This implementation guidance recommends recording `UpdateMonitoring`, `CreateCluster`, and `CreateClusterV2` calls carrying `$.EnhancedMonitoring` or `$.Provisioned.EnhancedMonitoring`, the enhanced monitoring level of your cluster. Watching those calls helps address the mitigation by surfacing attempts to stop the enhanced broker-level, topic-level, and partition-level CloudWatch metrics for your cluster.

### Implementation.KAFKA.Cluster.40

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::Cluster`: `$.configuration.EnhancedMonitoring`

**Implements:** [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14)

**Scoping** (for [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14)): This implementation guidance recommends reading `$.configuration.EnhancedMonitoring`, the cluster's enhanced monitoring level. Flagging any Amazon MSK cluster whose monitoring level is `DEFAULT` helps address the mitigation by identifying where the enhanced broker-level metrics are not collected.

### Implementation.KAFKA.Cluster.41

*Guidance — Directive*

Configure the security groups that govern network access to your Amazon MSK cluster following least-privilege best practices. For a provisioned cluster, these are the groups set in `$.BrokerNodeGroupInfo.SecurityGroups[*]` on `CreateCluster` or `$.Provisioned.BrokerNodeGroupInfo.SecurityGroups[*]` on `CreateClusterV2`. Amazon MSK associates them with the elastic network interfaces for your brokers. It uses the VPC's default security group when you don't specify one. For a serverless cluster, these are the groups set in `$.Serverless.VpcConfigs[*].SecurityGroupIds[*]` for each client VPC. Restrict both inbound and outbound rules to only the required sources and destinations (IP address ranges, referenced security groups, or prefix lists), protocols, and ports. For example, open only the broker ports for the access-control methods your clients use. Where the peer is an AWS resource in a security group, such as a Kafka client in the same VPC, reference that security group instead of its address range. The rule then follows the peer's network interfaces rather than addresses that can change.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. You can scope these policies by account, organizational unit (OU), or tag. A common security group policy applies a baseline security group. A content audit security group policy audits inbound and outbound rules against an allow list or a block list. It flags noncompliant groups in a central dashboard, notifies you, and can automatically remediate noncompliant rules. A usage audit security group policy can remove unused or redundant security groups. Firewall Manager doesn't update security groups on requester-managed network interfaces, which include the network interfaces of an interface VPC endpoint. A serverless cluster reaches each client VPC through such an endpoint, so a common security group policy may not associate a baseline group with it. A content audit policy scoped to your security groups can still audit the rules inside the groups that you specify for your serverless cluster.

To verify unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Define a Network Access Scope for the access you consider unintended, for example any path that reaches your broker ports from an unrestricted address. Create the scope with `CreateNetworkInsightsAccessScope`, run an analysis with `StartNetworkInsightsAccessScopeAnalysis`, and review the findings. Network Access Analyzer evaluates the security group together with the route table, network ACL, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)

**Scoping** (for [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)): This implementation guidance recommends restricting the inbound and outbound rules on your Amazon MSK cluster's security groups to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of your Amazon MSK cluster.

### Implementation.KAFKA.Cluster.42

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Cluster`: `$.BrokerNodeGroupInfo.SecurityGroups[*]`

**Implements:** [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)

**Scoping** (for [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)): This implementation guidance recommends validating the inbound and outbound rules of the security groups resolved from `$.BrokerNodeGroupInfo.SecurityGroups[*]` before provisioning. Checking for rules that allow any address on unintended ports, directly or through a prefix list, helps prevent an Amazon MSK cluster from being provisioned with such groups.

### Implementation.KAFKA.Cluster.43

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::ServerlessCluster`: `$.VpcConfigs[*].SecurityGroups[*]`

**Implements:** [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)

**Scoping** (for [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)): This implementation guidance recommends validating the inbound and outbound rules of the security groups resolved from `$.VpcConfigs[*].SecurityGroups[*]` before provisioning. Checking for rules that allow any address on unintended ports, directly or through a prefix list, helps prevent an Amazon MSK cluster from being provisioned with such groups.

### Implementation.KAFKA.Cluster.44

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListClustersV2`; check `$.ClusterInfoList[*].ClusterArn`, `$.ClusterInfoList[*].ClusterType`, `$.ClusterInfoList[*].Provisioned.BrokerNodeGroupInfo.SecurityGroups[*]`, `$.ClusterInfoList[*].Serverless.VpcConfigs[*].SecurityGroupIds[*]`
2. Call `kafka:ListNodes` with `$.ClusterArn`; check `$.NodeInfoList[*].BrokerNodeInfo.AttachedENIId`
3. Call `ec2:DescribeNetworkInterfaces` with `$.NetworkInterfaceId[*]`; check `$.networkInterfaceSet[*].groupSet[*].groupId`
4. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
5. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)

**Scoping** (for [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15)): This implementation guidance recommends resolving the security groups recorded at `$.ClusterInfoList[*].Provisioned.BrokerNodeGroupInfo.SecurityGroups[*]` or `$.ClusterInfoList[*].Serverless.VpcConfigs[*].SecurityGroupIds[*]`, and behind the broker interfaces at `$.NodeInfoList[*].BrokerNodeInfo.AttachedENIId`, and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your Amazon MSK clusters with broader network exposure than they need.

### Implementation.KAFKA.Replicator.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Replicator`: `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.LogGroup`

**Implements:** [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1)

**Scoping** (for [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1)): This implementation guidance recommends validating that `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, the CloudWatch Logs delivery setting, is `true` and that `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.LogGroup`, the destination log group, is specified before provisioning. That check helps prevent an Amazon MSK cluster's replicator from being provisioned without configured operational logging to CloudWatch Logs, which lets you review authorization failures and connectivity errors.

### Implementation.KAFKA.Replicator.2

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`
- `kafka:CreateReplicator` — `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`
- `kafka:DeleteReplicator`
- `kafka:UpdateReplicationInfo` — `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.LogGroup`

**Implements:** [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1)

**Scoping** (for [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1)): This implementation guidance recommends recording `UpdateReplicationInfo` calls that set `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, whether your replicator delivers logs to CloudWatch Logs, and `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.LogGroup`, the destination log group. Recording these calls alongside `DeleteReplicator` and the CloudWatch Logs `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` calls on that log group helps you detect changes that disable or weaken MSK Replicator logging or erase its log records. Recording `CreateReplicator` as well lets you detect a replicator created without this logging.

### Implementation.KAFKA.Replicator.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListReplicators`; check `$.Replicators[*].ReplicatorArn`, `$.Replicators[*].IsReplicatorReference`
2. Call `kafka:DescribeReplicator` with `$.ReplicatorArn`; check `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.LogGroup`

**Implements:** [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1)

**Scoping** (for [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1)): This implementation guidance recommends reading `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.Enabled`, the CloudWatch Logs delivery setting, and `$.LogDelivery.ReplicatorLogDelivery.CloudWatchLogs.LogGroup`, the destination log group, from `DescribeReplicator` for each replicator that `ListReplicators` returns, skipping entries that `$.Replicators[*].IsReplicatorReference` marks as replicator references. Flagging replicators with CloudWatch Logs delivery disabled or without a log group helps you detect gaps in MSK Replicator operational logging to CloudWatch Logs.

### Implementation.KAFKA.Replicator.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Replicator`: `$.ServiceExecutionRoleArn`

**Implements:** [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2)

**Scoping** (for [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2)): This implementation guidance recommends validating the trust policy of `$.ServiceExecutionRoleArn`, your replicator's service execution role, including source conditions on service principals, before provisioning. This helps prevent the replicator from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain.

The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KAFKA.Replicator.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListReplicators`; check `$.Replicators[*].ReplicatorArn`
2. Call `kafka:DescribeReplicator` with `$.ReplicatorArn`; check `$.ServiceExecutionRoleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2)

**Scoping** (for [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2)): This implementation guidance recommends reading `$.ServiceExecutionRoleArn`, your replicator's service execution role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.KAFKA.Replicator.6

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `kafka.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2)

**Scoping** (for [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2)): This implementation guidance recommends a trust policy that restricts assumption of your replicator's service execution role, `$.ServiceExecutionRoleArn`, to the `kafka.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon MSK from assuming the role on behalf of replicators outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.KAFKA.Replicator.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2)

**Scoping** (for [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Replicator's service execution role, `$.ServiceExecutionRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.KAFKA.Replicator.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Replicator`: `$.KafkaClusters[*].VpcConfig.SubnetIds[*]`

**Implements:** [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3)

**Scoping** (for [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3)): This implementation guidance recommends validating `$.KafkaClusters[*].VpcConfig.SubnetIds[*]`, the subnets that hold the replicator's network interfaces, by resolving each subnet's route table for a default route to an internet gateway before provisioning. Subnets carrying that route fail validation, which helps prevent a replicator's network interface from being provisioned in a public subnet.

### Implementation.KAFKA.Replicator.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListReplicators`; check `$.Replicators[*].ReplicatorArn`
2. Call `kafka:DescribeReplicator` with `$.ReplicatorArn`; check `$.KafkaClusters[*].VpcConfig.SubnetIds[*]`
3. Call `ec2:DescribeSubnets` with `$.SubnetId`; check `$.subnetSet[*].vpcId`
4. Call `ec2:DescribeRouteTables` with `$.Filter`; check `$.routeTableSet[*].routeSet[*].gatewayId`, `$.routeTableSet[*].routeSet[*].destinationCidrBlock` = `0.0.0.0/0`, `$.routeTableSet[*].routeSet[*].destinationIpv6CidrBlock` = `::/0`

**Implements:** [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3)

**Scoping** (for [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3)): This implementation guidance recommends reading `$.KafkaClusters[*].VpcConfig.SubnetIds[*]`, the subnets for your replicator's network interfaces, then resolving each subnet's route table. Flagging a replicator with a subnet whose default route targets an internet gateway, read at `$.routeTableSet[*].routeSet[*].gatewayId`, helps you detect placement in a public subnet.

### Implementation.KAFKA.Replicator.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Replicator`: `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointUrl`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointTlsCertificateArn`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.IamJwtBearer.Audience`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.ClientCredentialsAssertion.Audience`

**Implements:** [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4)

**Scoping** (for [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4)): This implementation guidance recommends validating `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointUrl`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointTlsCertificateArn`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.IamJwtBearer.Audience`, and `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.ClientCredentialsAssertion.Audience`, the settings that designate the OAuth identity provider whose access token your replicator presents to a self-managed Apache Kafka cluster, before provisioning. Requiring trusted OAuth identity providers helps prevent an Amazon MSK cluster's replicator that designates an untrusted provider from being provisioned.

### Implementation.KAFKA.Replicator.11

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListReplicators`; check `$.Replicators[*].ReplicatorArn`
2. Call `kafka:DescribeReplicator` with `$.ReplicatorArn`; check `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointUrl`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointTlsCertificateArn`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.IamJwtBearer.Audience`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.ClientCredentialsAssertion.Audience`

**Implements:** [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4)

**Scoping** (for [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4)): This implementation guidance recommends reading `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointUrl`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.TokenEndpointTlsCertificateArn`, `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.IamJwtBearer.Audience`, and `$.KafkaClusters[*].ClientAuthentication.SaslOAuthBearer.ClientCredentialsAssertion.Audience`, the token endpoint, custom CA certificate, and JWT assertion audience of the identity provider that issues the access token your replicator presents to your self-managed Apache Kafka cluster during the SASL/OAUTHBEARER handshake. Flagging a replicator whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access.

### Implementation.KAFKA.Replicator.12

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Replicator`: `$.Tags[*].Key`

**Implements:** [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5)

**Scoping** (for [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon MSK cluster's replicator that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.KAFKA.Replicator.13

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListReplicators`; check `$.Replicators[*].ReplicatorArn`
2. Call `kafka:DescribeReplicator` with `$.ReplicatorArn`; check `$.Tags{key}`

**Implements:** [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5)

**Scoping** (for [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5)): This implementation guidance recommends reading `$.Tags{key}` on each replicator listed through `$.Replicators[*].ReplicatorArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each replicator to an accountable owner and the business function it supports.

### Implementation.KAFKA.Replicator.14

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kafka:CreateReplicator` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kafka:TagResource` | `arn:aws:kafka:*:*:replicator/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kafka:UntagResource` | `arn:aws:kafka:*:*:replicator/*` | `aws:TagKeys` |

**Implements:** [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5)

**Scoping** (for [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5)): This implementation guidance recommends restricting `kafka:CreateReplicator` and `kafka:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a replicator without the owner and purpose tag keys, or removing them through `kafka:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.KAFKA.Replicator.15

*Guidance — Directive*

Follow least-privilege best practices for the security groups that you specify in `$.KafkaClusters[*].VpcConfig.SecurityGroupIds[*]` when you call `CreateReplicator`. Restrict both inbound and outbound rules to the required sources and destinations (IP address ranges, referenced security groups, or prefix lists), protocols, and ports. Where the peer is an AWS resource in a security group, reference that security group instead of its address range. The rule then follows the peer's network interfaces rather than addresses that can change. For an Amazon MSK cluster, allow outbound TCP port 9098 (IAM access control) to that cluster's security group. For a self-managed Apache Kafka cluster, allow the port that its authentication listener uses. Avoid rules that allow unrestricted access from or to any address (0.0.0.0/0 or ::/0). The security group association is fixed when you create the replicator. Changing it later requires a replacement replicator.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. You can scope these policies by account, organizational unit (OU), or tag. A common security group policy applies a baseline security group. A content audit security group policy audits inbound and outbound rules against an allow list or a deny list. It flags noncompliant security groups in a central dashboard, sends notifications, and can automatically remediate noncompliant rules. Before you enable automatic remediation, review the policy's effects on the rules that your replicator depends on. A usage audit security group policy identifies unused and redundant security groups and, with automatic remediation enabled, can consolidate redundant groups and delete unused ones. Firewall Manager doesn't update security groups on requester-managed network interfaces. If the network interfaces of your replicator are requester-managed, a common security group policy may not associate a baseline group with them. A content audit policy scoped to your security groups can still audit the rules inside the groups that you specify for your replicator.

To verify unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Define a Network Access Scope that describes the access you consider unintended. For example, a scope can match any path from your replicator's network interfaces to an internet gateway. Create the scope by calling `CreateNetworkInsightsAccessScope`, run an analysis by calling `StartNetworkInsightsAccessScopeAnalysis`, and review the findings. Network Access Analyzer evaluates the security group together with the route table, network ACL, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6)

**Scoping** (for [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6)): This implementation guidance recommends restricting the inbound and outbound rules on the security groups in `$.KafkaClusters[*].VpcConfig.SecurityGroupIds[*]` to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of your replicator.

### Implementation.KAFKA.Replicator.16

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Replicator`: `$.KafkaClusters[*].VpcConfig.SecurityGroupIds[*]`

**Implements:** [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6)

**Scoping** (for [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6)): This implementation guidance recommends validating the inbound and outbound rules of the security groups resolved from `$.KafkaClusters[*].VpcConfig.SecurityGroupIds[*]` before provisioning. Checking for rules that allow any address on unintended ports, directly or through a prefix list, helps prevent an Amazon MSK cluster's replicator from being provisioned with such groups.

### Implementation.KAFKA.Replicator.17

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListReplicators`; check `$.Replicators[*].ReplicatorArn`, `$.Replicators[*].IsReplicatorReference`
2. Call `kafka:DescribeReplicator` with `$.ReplicatorArn`; check `$.KafkaClusters[*].VpcConfig.SecurityGroupIds[*]`
3. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
4. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6)

**Scoping** (for [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6)): This implementation guidance recommends resolving the security groups recorded at `$.KafkaClusters[*].VpcConfig.SecurityGroupIds[*]` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your replicators with broader network exposure than they need.

### Implementation.KAFKA.Topic.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::Topic`: `$.ReplicationFactor`

**Implements:** [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1)

**Scoping** (for [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1)): This implementation guidance recommends validating before provisioning that `$.ReplicationFactor`, the number of replicas for each partition, is at least 2. This helps prevent an Amazon MSK topic with each partition stored in a single Availability Zone from being provisioned.

### Implementation.KAFKA.Topic.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListClustersV2` with `$.ClusterTypeFilter`, `$.NextToken`; check `$.ClusterInfoList[*].ClusterArn`, `$.NextToken`
2. Call `kafka:ListTopics` with `$.ClusterArn`, `$.NextToken`; check `$.Topics[*].TopicName`, `$.Topics[*].ReplicationFactor`, `$.NextToken`
3. Call `kafka:DescribeTopicPartitions` with `$.ClusterArn`, `$.TopicName`, `$.NextToken`; check `$.Partitions[*].Replicas[*]`, `$.NextToken`

**Implements:** [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1)

**Scoping** (for [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1)): This implementation guidance recommends reading `$.Topics[*].ReplicationFactor`, each topic's replication factor, and `$.Partitions[*].Replicas[*]`, each partition's replica brokers. Flagging topics with a replication factor or partition replica count below two helps you detect partition data held in a single Availability Zone.

### Implementation.KAFKA.VpcConnection.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::VpcConnection`: `$.Authentication`

**Implements:** [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1)

**Scoping** (for [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1)): This implementation guidance recommends validating that `$.Authentication`, the authentication type of the VPC connection, is set to `SASL_IAM` for IAM access control before provisioning. This validation helps prevent an Amazon MSK cluster's VPC connection that relies only on SASL/SCRAM or mutual TLS client authentication from being provisioned.

### Implementation.KAFKA.VpcConnection.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::VpcConnection`: `$.configuration.Authentication`

**Implements:** [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1)

**Scoping** (for [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1)): This implementation guidance recommends flagging an Amazon MSK cluster's VPC connection whose `$.configuration.Authentication`, the connection's authentication type, is `SASL_SCRAM` or `TLS` rather than `SASL_IAM`. Flagging these VPC connections helps you detect where Kafka clients can gain cluster and topic access without IAM policies governing actions such as `kafka-cluster:Connect`, `kafka-cluster:ReadData`, or `kafka-cluster:WriteData`.

### Implementation.KAFKA.VpcConnection.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::VpcConnection`: `$.Tags{key}`

**Implements:** [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2)

**Scoping** (for [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2)): This implementation guidance recommends validating, before provisioning, that `$.Tags{key}` declares owner and purpose tags. Requiring those tags helps prevent an Amazon MSK cluster's VPC connection that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.KAFKA.VpcConnection.4

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::MSK::VpcConnection`: `$.configuration.Tags{key}`, `$.tags[*].key`

**Implements:** [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2)

**Scoping** (for [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2)): This implementation guidance recommends reading `$.configuration.Tags{key}` and `$.tags[*].key` on each Amazon MSK cluster's VPC connection and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon MSK cluster's VPC connection to an accountable owner and the business function it supports.

### Implementation.KAFKA.VpcConnection.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `kafka:CreateVpcConnection` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kafka:TagResource` | `arn:aws:kafka:*:*:vpc-connection/*/*/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `kafka:UntagResource` | `arn:aws:kafka:*:*:vpc-connection/*/*/*` | `aws:TagKeys` |

**Implements:** [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2)

**Scoping** (for [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2)): This implementation guidance recommends restricting `kafka:CreateVpcConnection` and `kafka:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a VPC connection without the owner and purpose tag keys, or removing them through `kafka:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.KAFKA.VpcConnection.6

*Guidance — Directive*

Configure the security groups that you associate with your Amazon MSK VPC connection by following least-privilege best practices. Amazon MSK associates the security groups in `$.SecurityGroups[*]` of `CreateVpcConnection` with the network interfaces of an interface VPC endpoint (powered by AWS PrivateLink). Amazon MSK creates that endpoint in your client VPC. Restrict both inbound and outbound rules to only the required sources and destinations (IP address ranges, referenced security groups, or prefix lists), protocols, and ports. The multi-VPC Network Load Balancer listens on TCP ports 14001-14100. Allow inbound traffic only on that port range and only from your Apache Kafka clients, rather than all traffic from your client network's IP range. Scope outbound rules to the same port range instead of allowing all outbound traffic. Avoid rules that permit unrestricted access from or to 0.0.0.0/0 or ::/0. Where your Kafka clients are AWS resources in a security group, reference that security group instead of its address range. The rule then follows the clients' network interfaces rather than addresses that can change.

Avoid using the VPC default security group for the connection. Its default rules allow all outbound traffic and all inbound traffic from resources assigned to the same group. You specify the connection's security groups when you create it. Changing them in CloudFormation requires replacing the connection. Choose least-privilege groups at creation, and then review and maintain their rules over time.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. You can scope these policies by account, organizational unit (OU), or tag. A common security group policy applies a baseline security group. A content audit security group policy audits inbound and outbound rules against an allow list or a block list. It flags noncompliant security groups in a central dashboard, can send notifications, and can automatically remediate noncompliant rules. Start with automatic remediation turned off, and review the policy's findings before you turn it on. A usage audit security group policy helps you remove unused or redundant security groups. Firewall Manager doesn't update security groups on requester-managed network interfaces, which include the network interfaces of an interface VPC endpoint. As a result, a common security group policy may not associate a baseline group with your VPC connection's endpoint. A content audit policy scoped to your security groups can still audit the rules inside the groups on your connection.

To verify unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Define a Network Access Scope for the access that you consider unintended. For example, match paths that reach your VPC connection's endpoint from sources other than your Kafka clients. Create the scope by calling `CreateNetworkInsightsAccessScope`. Then run an analysis by calling `StartNetworkInsightsAccessScopeAnalysis`, and review the findings. Network Access Analyzer reasons about security groups together with route tables, network ACLs, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [Auditing and limiting security groups with AWS Firewall Manager (AWS Security Blog)](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3)

**Scoping** (for [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3)): This implementation guidance recommends restricting the inbound and outbound rules on your VPC connection's security groups to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of your VPC connection.

### Implementation.KAFKA.VpcConnection.7

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::MSK::VpcConnection`: `$.SecurityGroups[*]`

**Implements:** [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3)

**Scoping** (for [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3)): This implementation guidance recommends validating the inbound and outbound rules of the security groups resolved from `$.SecurityGroups[*]` before provisioning. Checking for rules that allow any address on unintended ports, directly or through a prefix list, helps prevent an Amazon MSK VPC connection from being provisioned with such groups.

### Implementation.KAFKA.VpcConnection.8

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `kafka:ListVpcConnections`; check `$.VpcConnections[*].VpcConnectionArn`
2. Call `kafka:DescribeVpcConnection` with `$.Arn`; check `$.SecurityGroups[*]`
3. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions`, `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
4. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3)

**Scoping** (for [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3)): This implementation guidance recommends resolving the security groups recorded at `$.SecurityGroups[*]` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your VPC connections with broader network exposure than they need.

### ManagedControl.KAFKA.Cluster.1

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an Amazon Managed Streaming for Apache Kafka (MSK) cluster to be configured with PublicAccess disabled

**Aliases:** `CT.MSK.PR.2`

**ARN:** `arn:aws:controlcatalog:::control/e7mqi0w2ywbmn42t0qjoduqic`

This control checks whether an Amazon MSK cluster is configured to disallow public access to cluster brokers by means of the PublicAccess property.

**Implements:** [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)

### ManagedControl.KAFKA.Cluster.2

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if public access is disabled on Amazon MSK clusters

**Aliases:** `CONFIG.MSK.DT.3`

**Identifier:** `MSK_CLUSTER_PUBLIC_ACCESS_DISABLED`

**ARN:** `arn:aws:controlcatalog:::control/eymvfub5wdcuiph3sjhlpxiod`

Checks if public access is disabled on Amazon MSK clusters. The rule is NON_COMPLIANT if public access on an Amazon MSK cluster is not disabled.

**Implements:** [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2)

### ManagedControl.KAFKA.Cluster.3

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if an Amazon MSK Cluster has unauthenticated access disabled

**Aliases:** `CONFIG.MSK.DT.4`

**Identifier:** `MSK_UNRESTRICTED_ACCESS_CHECK`

**ARN:** `arn:aws:controlcatalog:::control/2d7hrli9udvn48uebl4evmrde`

Checks if an Amazon MSK Cluster has unauthenticated access disabled. The rule is NON_COMPLIANT if Amazon MSK Cluster has unauthenticated access enabled.

**Implements:** [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10)

### ManagedControl.KAFKA.Cluster.4

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an Amazon Managed Streaming for Apache Kafka (MSK) cluster to enforce encryption in transit between cluster broker nodes

**Aliases:** `CT.MSK.PR.1`

**ARN:** `arn:aws:controlcatalog:::control/cnf3685ffa97dj0w9bvpsi8ty`

This control checks whether an Amazon MSK cluster is configured to encrypt data in transit between broker nodes of the cluster.

**Implements:** [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)

### ManagedControl.KAFKA.Cluster.5

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if an Amazon MSK cluster enforces encryption in transit using HTTPS (TLS) with the broker nodes of the cluster

**Aliases:** `CONFIG.MSK.DT.5`

**Identifier:** `MSK_IN_CLUSTER_NODE_REQUIRE_TLS`

**ARN:** `arn:aws:controlcatalog:::control/ld3b6fk2215jn9op0jlk15e2`

Checks if an Amazon MSK cluster enforces encryption in transit using HTTPS (TLS) with the broker nodes of the cluster. The rule is NON_COMPLIANT if plain text communication is enabled for in-cluster broker node connections.

**Implements:** [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11)

### ManagedControl.KAFKA.Cluster.6

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if Amazon MSK clusters have tags

**Aliases:** `CONFIG.MSK.DT.2`

**Identifier:** `MSK_CLUSTER_TAGGED`

**ARN:** `arn:aws:controlcatalog:::control/8gwhofmr8a71am8kj039bhpww`

Checks if Amazon MSK clusters have tags. Optionally, you can specify tag keys. The rule is NON_COMPLIANT if there are no tags or if the specified tag keys are not present. The rule does not check for tags starting with 'aws:'.

**Implements:** [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13)

### ManagedControl.KAFKA.Cluster.7

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if enhanced monitoring is enabled for an Amazon MSK cluster set to PER_TOPIC_PER_BROKER or PER_TOPIC_PER_PARTITION

**Aliases:** `CONFIG.MSK.DT.1`

**Identifier:** `MSK_ENHANCED_MONITORING_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/6bjpsl8klig54g5eahg3mx2ms`

Checks if enhanced monitoring is enabled for an Amazon MSK cluster set to PER_TOPIC_PER_BROKER or PER_TOPIC_PER_PARTITION. The rule is NON_COMPLIANT if enhanced monitoring is enabled and set to DEFAULT or PER_BROKER.

**Implements:** [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14)

---

## Appendix

### Resources

#### Channel

*INTEGRATION*

A channel is a managed pipeline that continuously delivers records from a Kafka topic on an Amazon MSK Express cluster to Amazon S3. It writes records as objects to a general purpose bucket, or as Apache Iceberg tables in an Amazon S3 Tables bucket.

- IAM resource ARN: `arn:${Partition}:kafka:${Region}:${Account}:channel/${ClusterName}/${ClusterUuid}/${ChannelName}/${Uuid}`
- CloudFormation: `AWS::MSK::Channel`
- 8 operations, 4 threats, 4 mitigations

#### Cluster

*DATA_STORE*

An Amazon MSK cluster runs Apache Kafka for you, so applications can produce, store, and consume streaming data without operating Kafka infrastructure. AWS provisions the brokers and metadata nodes, detects broker failures, and replaces unhealthy brokers. It runs open-source Apache Kafka, so existing clients and tools are designed to work without code changes.

- IAM resource ARNs: `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${Uuid}`, `arn:${Partition}:kafka:${Region}:${Account}:cluster/${ClusterName}/${ClusterUuid}`, `arn:${Partition}:kafka:${Region}:${Account}:group/${ClusterName}/${ClusterUuid}/${GroupName}`, `arn:${Partition}:kafka:${Region}:${Account}:transactional-id/${ClusterName}/${ClusterUuid}/${TransactionalId}`
- CloudFormation: `AWS::MSK::Cluster`, `AWS::MSK::ServerlessCluster`, `AWS::MSK::ClusterPolicy`, `AWS::MSK::BatchScramSecret`
- AWS Config: `AWS::MSK::Cluster`, `AWS::MSK::ServerlessCluster`, `AWS::MSK::ClusterPolicy`, `AWS::MSK::BatchScramSecret`
- 37 operations, 23 threats, 15 mitigations

#### Configuration

*CONFIGURATION*

An Amazon MSK configuration is a reusable set of Apache Kafka broker properties that you apply to MSK Provisioned clusters. It lets you tune broker behavior and topic defaults instead of relying only on service defaults.

- IAM resource ARN: `arn:${Partition}:kafka:${Region}:${Account}:configuration/${ConfigurationName}/${Uuid}`
- CloudFormation: `AWS::MSK::Configuration`
- AWS Config: `AWS::MSK::Configuration`
- 10 operations, 0 threats, 0 mitigations

#### Replicator

*INTEGRATION*

An Amazon MSK replicator continuously copies data from a source Apache Kafka cluster to a target cluster. It works between Amazon MSK clusters in the same or different AWS Regions. It also helps migrate self-managed Kafka workloads to Amazon MSK.

- IAM resource ARN: `arn:${Partition}:kafka:${Region}:${Account}:replicator/${ReplicatorName}/${Uuid}`
- CloudFormation: `AWS::MSK::Replicator`
- 8 operations, 9 threats, 6 mitigations

#### Topic

*DATA_STORE*

A topic is a named, partitioned stream of records inside an Amazon MSK Provisioned cluster. Producers write records to a topic, and consumers read them in order within each partition. Records stay in the topic for the configured retention period, whether or not they have been consumed.

- IAM resource ARN: `arn:${Partition}:kafka:${Region}:${Account}:topic/${ClusterName}/${ClusterUuid}/${TopicName}`
- CloudFormation: `AWS::MSK::Topic`
- 6 operations, 1 threats, 1 mitigations

#### VpcConnection

*NETWORK*

An Amazon MSK VPC connection lets Apache Kafka clients in another VPC privately reach an MSK cluster. The clients can sit in the same AWS account as the cluster or in a different account within the same Region. It is built on AWS PrivateLink, so client traffic remains within the AWS network and the cluster does not need public access.

- IAM resource ARN: `arn:${Partition}:kafka:${Region}:${VpcOwnerAccount}:vpc-connection/${ClusterOwnerAccount}/${ClusterName}/${Uuid}`
- CloudFormation: `AWS::MSK::VpcConnection`
- AWS Config: `AWS::MSK::VpcConnection`
- 8 operations, 4 threats, 3 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `BatchAssociateScramSecret` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `BatchDisassociateScramSecret` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `CreateChannel` | DOCUMENTATION | [Channel](#channel) | [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1), [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2), [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3), [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4) |
| `CreateCluster` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1), [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2), [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3), [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5), [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7), [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8), [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11), [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13), [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14), [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15) |
| `CreateClusterV2` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1), [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2), [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3), [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5), [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7), [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8), [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11), [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13), [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14), [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15) |
| `CreateConfiguration` | DOCUMENTATION, DATA_PERIMETER | [Configuration](#configuration) | [Mitigation.KAFKA.2](#mitigationkafka2), [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |
| `CreateReplicator` | DOCUMENTATION | [Replicator](#replicator) | [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12), [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1), [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2), [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3), [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4), [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5), [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6) |
| `CreateTopic` | DOCUMENTATION | [Topic](#topic) | [Mitigation.KAFKA.1](#mitigationkafka1), [Mitigation.KAFKA.2](#mitigationkafka2), [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1) |
| `CreateVpcConnection` | DOCUMENTATION, DATA_PERIMETER | [VpcConnection](#vpcconnection) | [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1), [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2), [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3) |
| `DeleteChannel` | DOCUMENTATION | [Channel](#channel) |  |
| `DeleteCluster` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DeleteClusterPolicy` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DeleteConfiguration` | DOCUMENTATION, DATA_PERIMETER | [Configuration](#configuration) |  |
| `DeleteReplicator` | DOCUMENTATION | [Replicator](#replicator) |  |
| `DeleteTopic` | DOCUMENTATION | [Topic](#topic) |  |
| `DeleteVpcConnection` | DOCUMENTATION, DATA_PERIMETER | [VpcConnection](#vpcconnection) |  |
| `DescribeChannel` | DOCUMENTATION | [Channel](#channel) | [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1), [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2), [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3), [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4) |
| `DescribeCluster` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1), [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2), [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3), [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5), [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7), [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8), [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11), [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13), [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14), [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15) |
| `DescribeClusterOperation` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5) |
| `DescribeClusterOperationV2` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5) |
| `DescribeClusterV2` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1), [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2), [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3), [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5), [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7), [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8), [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11), [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13), [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14), [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15) |
| `DescribeConfiguration` | DOCUMENTATION, DATA_PERIMETER | [Configuration](#configuration) |  |
| `DescribeConfigurationRevision` | DOCUMENTATION, DATA_PERIMETER | [Configuration](#configuration) | [Mitigation.KAFKA.2](#mitigationkafka2), [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |
| `DescribeReplicator` | DOCUMENTATION, DATA_PERIMETER | [Replicator](#replicator) | [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1), [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2), [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3), [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4), [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5), [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6) |
| `DescribeTopic` | DOCUMENTATION | [Topic](#topic) | [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1) |
| `DescribeTopicPartitions` | DOCUMENTATION | [Topic](#topic) | [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1) |
| `DescribeVpcConnection` | DOCUMENTATION, DATA_PERIMETER | [VpcConnection](#vpcconnection) | [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1), [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2), [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3) |
| `GetBootstrapBrokers` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.1](#mitigationkafka1), [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4), [Mitigation.KAFKA.Cluster.6](#mitigationkafkacluster6), [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8), [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9), [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |
| `GetClusterPolicy` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.2](#mitigationkafka2), [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4), [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9), [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10), [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12) |
| `GetCompatibleKafkaVersions` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [Configuration](#configuration) |  |
| `ListChannels` | DOCUMENTATION | [Channel](#channel) |  |
| `ListClientVpcConnections` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [VpcConnection](#vpcconnection) | [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1) |
| `ListClusterOperations` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `ListClusterOperationsV2` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `ListClusters` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `ListClustersV2` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `ListConfigurationRevisions` | DOCUMENTATION, DATA_PERIMETER | [Configuration](#configuration) |  |
| `ListConfigurations` | DOCUMENTATION, DATA_PERIMETER | [Configuration](#configuration) |  |
| `ListKafkaVersions` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [Configuration](#configuration) |  |
| `ListNodes` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2), [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5), [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15) |
| `ListReplicators` | DOCUMENTATION, DATA_PERIMETER | [Replicator](#replicator) |  |
| `ListScramSecrets` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Cluster](#cluster), [Replicator](#replicator) | [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13) |
| `ListTopics` | DOCUMENTATION | [Topic](#topic) | [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1) |
| `ListVpcConnections` | DOCUMENTATION, DATA_PERIMETER | [VpcConnection](#vpcconnection) | [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1) |
| `PutClusterPolicy` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.2](#mitigationkafka2), [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4), [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9), [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10), [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12) |
| `RebootBroker` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `RejectClientVpcConnection` | DOCUMENTATION | [Cluster](#cluster), [VpcConnection](#vpcconnection) |  |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Cluster](#cluster), [Replicator](#replicator), [VpcConnection](#vpcconnection) | [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4), [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13), [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5), [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Channel](#channel), [Cluster](#cluster), [Replicator](#replicator), [VpcConnection](#vpcconnection) | [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4), [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13), [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5), [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2) |
| `UpdateBrokerCount` | DOCUMENTATION | [Cluster](#cluster) |  |
| `UpdateBrokerStorage` | DOCUMENTATION | [Cluster](#cluster) |  |
| `UpdateBrokerType` | DOCUMENTATION | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5) |
| `UpdateChannel` | DOCUMENTATION | [Channel](#channel) |  |
| `UpdateClusterConfiguration` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [Configuration](#configuration) | [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |
| `UpdateClusterKafkaVersion` | DOCUMENTATION | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |
| `UpdateConfiguration` | DOCUMENTATION, DATA_PERIMETER | [Configuration](#configuration) | [Mitigation.KAFKA.2](#mitigationkafka2), [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |
| `UpdateConnectivity` | DOCUMENTATION | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2), [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8) |
| `UpdateMonitoring` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1), [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3), [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14) |
| `UpdateRebalancing` | DOCUMENTATION | [Cluster](#cluster) |  |
| `UpdateReplicationInfo` | DOCUMENTATION | [Replicator](#replicator) | [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1), [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3) |
| `UpdateSecurity` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8), [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |
| `UpdateStorage` | DOCUMENTATION | [Cluster](#cluster) |  |
| `UpdateTopic` | DOCUMENTATION | [Topic](#topic) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (20 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | yes | [Mitigation.KAFKA.Channel.1](#mitigationkafkachannel1), [Mitigation.KAFKA.Cluster.1](#mitigationkafkacluster1), [Mitigation.KAFKA.Replicator.1](#mitigationkafkareplicator1) |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | — |  |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | — |  |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | yes | [Mitigation.KAFKA.Cluster.12](#mitigationkafkacluster12) |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | yes | [Mitigation.KAFKA.Cluster.14](#mitigationkafkacluster14) |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | yes | [Mitigation.KAFKA.Cluster.3](#mitigationkafkacluster3) |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | yes | [Mitigation.KAFKA.Cluster.11](#mitigationkafkacluster11) |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | yes | [Mitigation.KAFKA.Cluster.8](#mitigationkafkacluster8), [Mitigation.KAFKA.VpcConnection.1](#mitigationkafkavpcconnection1) |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.KAFKA.2](#mitigationkafka2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.KAFKA.Cluster.10](#mitigationkafkacluster10) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.KAFKA.Channel.3](#mitigationkafkachannel3), [Mitigation.KAFKA.Cluster.7](#mitigationkafkacluster7) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | yes | [Mitigation.KAFKA.Topic.1](#mitigationkafkatopic1) |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | yes | [Mitigation.KAFKA.Cluster.4](#mitigationkafkacluster4) |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | yes | [Mitigation.KAFKA.Cluster.2](#mitigationkafkacluster2), [Mitigation.KAFKA.Replicator.3](#mitigationkafkareplicator3) |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.KAFKA.Cluster.6](#mitigationkafkacluster6) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.KAFKA.1](#mitigationkafka1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | yes | [Mitigation.KAFKA.Cluster.9](#mitigationkafkacluster9) |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.KAFKA.Channel.4](#mitigationkafkachannel4), [Mitigation.KAFKA.Cluster.13](#mitigationkafkacluster13), [Mitigation.KAFKA.Replicator.5](#mitigationkafkareplicator5), [Mitigation.KAFKA.VpcConnection.2](#mitigationkafkavpcconnection2) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.KAFKA.Channel.2](#mitigationkafkachannel2), [Mitigation.KAFKA.Replicator.2](#mitigationkafkareplicator2) |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | yes | [Mitigation.KAFKA.Cluster.15](#mitigationkafkacluster15), [Mitigation.KAFKA.Replicator.6](#mitigationkafkareplicator6), [Mitigation.KAFKA.VpcConnection.3](#mitigationkafkavpcconnection3) |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | yes | [Mitigation.KAFKA.Replicator.4](#mitigationkafkareplicator4) |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | yes | [Mitigation.KAFKA.Cluster.5](#mitigationkafkacluster5) |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | — |  |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery) | [Threat.KAFKA.Cluster.13](#threatkafkacluster13), [Threat.KAFKA.Cluster.15](#threatkafkacluster15), [Threat.KAFKA.Cluster.20](#threatkafkacluster20), [Threat.KAFKA.Cluster.22](#threatkafkacluster22), [Threat.KAFKA.Replicator.4](#threatkafkareplicator4), [Threat.KAFKA.VpcConnection.3](#threatkafkavpcconnection3) |
| [Credential Theft](../threat-impacts.md#credential-theft) | [Threat.KAFKA.Replicator.8](#threatkafkareplicator8) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.KAFKA.1](#threatkafka1), [Threat.KAFKA.2](#threatkafka2), [Threat.KAFKA.Channel.3](#threatkafkachannel3), [Threat.KAFKA.Cluster.8](#threatkafkacluster8), [Threat.KAFKA.Cluster.9](#threatkafkacluster9), [Threat.KAFKA.Cluster.14](#threatkafkacluster14), [Threat.KAFKA.Cluster.16](#threatkafkacluster16), [Threat.KAFKA.Cluster.20](#threatkafkacluster20), [Threat.KAFKA.Cluster.22](#threatkafkacluster22), [Threat.KAFKA.Replicator.5](#threatkafkareplicator5) |
| [Data Destruction](../threat-impacts.md#data-destruction) | [Threat.KAFKA.Cluster.11](#threatkafkacluster11), [Threat.KAFKA.Cluster.14](#threatkafkacluster14) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.KAFKA.Channel.1](#threatkafkachannel1), [Threat.KAFKA.Cluster.2](#threatkafkacluster2) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.KAFKA.1](#threatkafka1), [Threat.KAFKA.2](#threatkafka2), [Threat.KAFKA.Channel.3](#threatkafkachannel3), [Threat.KAFKA.Cluster.6](#threatkafkacluster6), [Threat.KAFKA.Cluster.8](#threatkafkacluster8), [Threat.KAFKA.Cluster.9](#threatkafkacluster9), [Threat.KAFKA.Cluster.10](#threatkafkacluster10), [Threat.KAFKA.Cluster.11](#threatkafkacluster11), [Threat.KAFKA.Cluster.14](#threatkafkacluster14), [Threat.KAFKA.Replicator.5](#threatkafkareplicator5), [Threat.KAFKA.Replicator.8](#threatkafkareplicator8), [Threat.KAFKA.Replicator.9](#threatkafkareplicator9) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.KAFKA.Channel.2](#threatkafkachannel2), [Threat.KAFKA.Channel.4](#threatkafkachannel4), [Threat.KAFKA.Cluster.1](#threatkafkacluster1), [Threat.KAFKA.Cluster.3](#threatkafkacluster3), [Threat.KAFKA.Cluster.5](#threatkafkacluster5), [Threat.KAFKA.Cluster.7](#threatkafkacluster7), [Threat.KAFKA.Cluster.10](#threatkafkacluster10), [Threat.KAFKA.Cluster.17](#threatkafkacluster17), [Threat.KAFKA.Cluster.21](#threatkafkacluster21), [Threat.KAFKA.Replicator.1](#threatkafkareplicator1), [Threat.KAFKA.Replicator.6](#threatkafkareplicator6), [Threat.KAFKA.Replicator.7](#threatkafkareplicator7), [Threat.KAFKA.Replicator.8](#threatkafkareplicator8), [Threat.KAFKA.Replicator.9](#threatkafkareplicator9), [Threat.KAFKA.VpcConnection.1](#threatkafkavpcconnection1) |
| [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Threat.KAFKA.Cluster.23](#threatkafkacluster23), [Threat.KAFKA.Topic.1](#threatkafkatopic1) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.KAFKA.Channel.1](#threatkafkachannel1), [Threat.KAFKA.Cluster.2](#threatkafkacluster2) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.KAFKA.Channel.3](#threatkafkachannel3), [Threat.KAFKA.Cluster.4](#threatkafkacluster4), [Threat.KAFKA.Cluster.6](#threatkafkacluster6), [Threat.KAFKA.Cluster.10](#threatkafkacluster10), [Threat.KAFKA.Cluster.11](#threatkafkacluster11), [Threat.KAFKA.Cluster.13](#threatkafkacluster13), [Threat.KAFKA.Cluster.14](#threatkafkacluster14), [Threat.KAFKA.Cluster.15](#threatkafkacluster15), [Threat.KAFKA.Cluster.18](#threatkafkacluster18), [Threat.KAFKA.Replicator.2](#threatkafkareplicator2), [Threat.KAFKA.Replicator.3](#threatkafkareplicator3), [Threat.KAFKA.Replicator.4](#threatkafkareplicator4), [Threat.KAFKA.Replicator.5](#threatkafkareplicator5), [Threat.KAFKA.VpcConnection.3](#threatkafkavpcconnection3), [Threat.KAFKA.VpcConnection.4](#threatkafkavpcconnection4) |
| [Lateral Movement](../threat-impacts.md#lateral-movement) | [Threat.KAFKA.Cluster.12](#threatkafkacluster12), [Threat.KAFKA.VpcConnection.2](#threatkafkavpcconnection2) |
| [Network Denial of Service](../threat-impacts.md#network-denial-of-service) | [Threat.KAFKA.Cluster.23](#threatkafkacluster23) |
| [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Threat.KAFKA.Cluster.19](#threatkafkacluster19) |
