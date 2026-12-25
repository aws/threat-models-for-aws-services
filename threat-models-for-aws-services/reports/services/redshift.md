# Amazon Redshift (redshift) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon Redshift is a fully managed, petabyte-scale cloud data warehouse. It helps organizations store and analyze large volumes of structured and semi-structured data using standard SQL and familiar business intelligence tools.

63 threats and 48 mitigations across 23 resource types and 145 API operations. 23 of 38 mitigation goals are covered, implemented by 137 implementations.

Source service model: [redshift](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/redshift/service/2012-12-01/redshift-2012-12-01.json)

---

## Threat Summary

### [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Namespace.3](#threatredshiftnamespace3) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon Redshift namespace through its resource-based policy, may be able to cause that AWS service to interact with the namespace using the principal's data or context. | [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3) |

### [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.25](#threatredshiftcluster25) | Threat actor, with control of an Amazon Redshift cluster configured with overly permissive outbound security group rules, can use the cluster to interact with ungoverned network destinations. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |

### [Data exposure from missing encryption at rest](../potential-threats.md#data-exposure-from-missing-encryption-at-rest)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.9](#threatredshiftcluster9) | IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster, can create or modify the cluster to not use encryption at rest. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3), [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10) |

### [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.26](#threatredshiftcluster26) | Threat actor, with network adjacency to the connection path between clients and an Amazon Redshift cluster that has not been configured to encrypt data in transit, can capture cluster network traffic and read data in transit that has not been encrypted. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15) |

### [Data loss through encryption key deletion](../potential-threats.md#data-loss-through-encryption-key-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.3](#threatredshiftcluster3) | IAM principal, with IAM permissions to delete the AWS KMS customer managed key used by an Amazon Redshift cluster, can delete the AWS KMS customer managed key used by the Amazon Redshift cluster. | [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.5](#threatredshiftcluster5) | IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster, can encrypt the data in the cluster and its snapshots with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12) |
| [Threat.REDSHIFT.Integration.1](#threatredshiftintegration1) | IAM principal, with IAM permissions to create an Amazon Redshift integration, can encrypt the integration's zero-ETL replication data with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1) |
| [Threat.REDSHIFT.SnapshotCopyGrant.1](#threatredshiftsnapshotcopygrant1) | IAM principal, with IAM permissions to create an Amazon Redshift snapshot copy grant, can encrypt the copied snapshots in the destination Region with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1) |

### [Data loss through resource deletion](../potential-threats.md#data-loss-through-resource-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.1](#threatredshiftcluster1) | IAM principal, with IAM permissions to delete an Amazon Redshift cluster, can delete the cluster and the databases that the cluster contains. | [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12) |

### [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.UsageLimit.3](#threatredshiftusagelimit3) | IAM principal, with IAM permissions to create or modify an Amazon Redshift usage limit that supports the emit-metric breach action for Amazon CloudWatch metrics, can create or configure the usage limit without the emit-metric breach action enabled. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2) |

### [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.21](#threatredshiftcluster21) | IAM principal, with IAM permissions to use an Amazon Redshift cluster, can interact with the cluster without a record of their activities being persisted by database audit logging for connection, user, and user activity logs. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1) |

### [Direct data deletion](../potential-threats.md#direct-data-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.16](#threatredshiftcluster16) | IAM principal, with IAM permissions to delete database rows and tables from an Amazon Redshift cluster, can delete database rows and tables from the cluster. | [Data Destruction](../threat-impacts.md#data-destruction) | [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6), [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8) |

### [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.AuthenticationProfile.1](#threatredshiftauthenticationprofile1) | Threat actor, with knowledge of a flawed identity provider federation configuration in an Amazon Redshift authentication profile, can take advantage of the flawed identity provider federation configuration to gain unauthorized access to the Amazon Redshift cluster databases that users connect to with the profile. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1) |
| [Threat.REDSHIFT.Cluster.7](#threatredshiftcluster7) | Threat actor, with knowledge of a flawed identity provider federation configuration for an Amazon Redshift cluster, can take advantage of the flawed identity provider federation configuration to gain unauthorized access to the Amazon Redshift cluster. | [Initial Access](../threat-impacts.md#initial-access), [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11), [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16) |
| [Threat.REDSHIFT.RedshiftIdcApplication.2](#threatredshiftredshiftidcapplication2) | Threat actor, with knowledge of a flawed external identity provider or trusted token issuer configuration in AWS IAM Identity Center for the Amazon Redshift IAM Identity Center application, can take advantage of the flawed external identity provider or trusted token issuer configuration to gain unauthorized access to the Amazon Redshift clusters and Amazon Redshift Serverless workgroups connected to the IAM Identity Center application. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.1](#threatredshift1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Redshift service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.REDSHIFT.2](#mitigationredshift2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.15](#threatredshiftcluster15) | Untrusted IAM principal, that has been granted access to my Amazon Redshift cluster through its endpoint authorization, can use my Amazon Redshift cluster. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14) |
| [Threat.REDSHIFT.ClusterSnapshot.3](#threatredshiftclustersnapshot3) | Untrusted IAM principal, that has been granted access to my Amazon Redshift cluster snapshot through snapshot sharing, can use my Amazon Redshift cluster snapshot. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2) |
| [Threat.REDSHIFT.DataShare.2](#threatredshiftdatashare2) | Untrusted IAM principal, that has been granted access to my Amazon Redshift datashare through its consumer authorization, can use my Amazon Redshift datashare. | [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2) |
| [Threat.REDSHIFT.Namespace.2](#threatredshiftnamespace2) | Untrusted IAM principal, that has been granted access to my Amazon Redshift namespace through its resource-based policy, can use my namespace. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.20](#threatredshiftcluster20) | Untrusted IAM principal, that has been granted access to my Amazon Redshift cluster's associated IAM roles through their trust policies, can assume my associated IAM roles and act with their permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2) |
| [Threat.REDSHIFT.RedshiftIdcApplication.4](#threatredshiftredshiftidcapplication4) | Untrusted IAM principal, that has been granted access to my Amazon Redshift IAM Identity Center application's IAM role through its trust policy, can assume my IAM role and act with its permissions. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1) |
| [Threat.REDSHIFT.ScheduledAction.1](#threatredshiftscheduledaction1) | Untrusted IAM principal, that has been granted access to my Amazon Redshift scheduled action's IAM service role through its trust policy, can assume my service role and act with its permissions. | [Financial Theft](../threat-impacts.md#financial-theft), [Initial Access](../threat-impacts.md#initial-access), [Service Stop](../threat-impacts.md#service-stop) | [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1) |

### [Lateral movement through permissive network rules](../potential-threats.md#lateral-movement-through-permissive-network-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.13](#threatredshiftcluster13) | Threat actor, who controls a VPC-connected resource in the same VPC as an Amazon Redshift cluster, can interact with the cluster over its JDBC/ODBC endpoint through overly permissive network rules and move laterally within the VPC. | [Lateral Movement](../threat-impacts.md#lateral-movement) | [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.8](#threatredshiftcluster8) | IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster's admin credentials secret, can encrypt the admin credentials secret with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10) |
| [Threat.REDSHIFT.Integration.3](#threatredshiftintegration3) | IAM principal, with IAM permissions to create an Amazon Redshift integration, can encrypt the integration with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1) |
| [Threat.REDSHIFT.SnapshotCopyGrant.3](#threatredshiftsnapshotcopygrant3) | IAM principal, with IAM permissions to create an Amazon Redshift snapshot copy grant, can encrypt its copied snapshots with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1) |

### [Logging disablement](../potential-threats.md#logging-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.24](#threatredshiftcluster24) | IAM principal, with IAM permissions to modify an Amazon Redshift cluster, can disable database audit logging, including the user activity log, for the cluster. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1) |

### [Monitoring disablement](../potential-threats.md#monitoring-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.4](#threatredshiftcluster4) | IAM principal, with IAM permissions to modify an Amazon Redshift cluster, can disable system table integration with Amazon S3 Tables for the cluster. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5) |
| [Threat.REDSHIFT.UsageLimit.1](#threatredshiftusagelimit1) | IAM principal, with IAM permissions to modify an Amazon Redshift usage limit, can disable the emit-metric breach action and its CloudWatch metrics for the usage limit. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2) |

### [Network exposure through overly-permissive inbound security group rules](../potential-threats.md#network-exposure-through-overly-permissive-inbound-security-group-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.14](#threatredshiftcluster14) | Threat actor, with network access to an Amazon Redshift cluster that permits traffic to services and administrative ports from unrestricted sources, can reach listening services and administrative ports on the cluster. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |

### [Network traffic interception through AWS network-inspection features](../potential-threats.md#network-traffic-interception-through-aws-network-inspection-features)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.23](#threatredshiftcluster23) | Threat actor, with permissions to configure AWS network-inspection resources that target the network interfaces used by the Amazon Redshift cluster in a VPC, or to redirect traffic to or from those interfaces through an inspection appliance they control, can capture network traffic at the network interfaces used by the cluster or at the redirected path, and read data in transit that has not been encrypted. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15) |

### [Premature data deletion through retention policy modification](../potential-threats.md#premature-data-deletion-through-retention-policy-modification)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.17](#threatredshiftcluster17) | IAM principal, with IAM permissions to modify the automated snapshot, manual snapshot, or cross-Region snapshot copy retention period for an Amazon Redshift cluster, can reduce the number of days before Amazon Redshift deletes automated snapshots, newly created manual snapshots, or snapshots copied to another AWS Region. | [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12) |

### [Public subnet resource exposure](../potential-threats.md#public-subnet-resource-exposure)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.19](#threatredshiftcluster19) | Threat actor, with network access to an Amazon Redshift cluster that has been placed in a public subnet, can access the cluster directly from an ungoverned network. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4) |

### [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.2](#threatredshiftcluster2) | My IAM principal, with IAM permissions to configure my Amazon Redshift cluster's audit logging, can configure my audit logging to use an untrusted Amazon S3 bucket to store the connection log, user log, and user activity log files that Amazon Redshift uploads. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.6](#threatredshiftcluster6) | IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster, can configure the Amazon Redshift cluster without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17) |
| [Threat.REDSHIFT.ClusterParameterGroup.1](#threatredshiftclusterparametergroup1) | IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster parameter group, can configure the cluster parameter group without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1) |
| [Threat.REDSHIFT.ClusterSnapshot.1](#threatredshiftclustersnapshot1) | IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster snapshot, can configure the cluster snapshot without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3) |
| [Threat.REDSHIFT.ClusterSubnetGroup.1](#threatredshiftclustersubnetgroup1) | IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster subnet group, can configure the cluster subnet group without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2) |
| [Threat.REDSHIFT.EventSubscription.1](#threatredshifteventsubscription1) | IAM principal, with IAM permissions to create or modify an Amazon Redshift event subscription, can configure the event subscription without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1) |
| [Threat.REDSHIFT.HsmClientCertificate.1](#threatredshifthsmclientcertificate1) | IAM principal, with IAM permissions to create or modify an Amazon Redshift HSM client certificate, can configure the HSM client certificate without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1) |
| [Threat.REDSHIFT.HsmConfiguration.1](#threatredshifthsmconfiguration1) | IAM principal, with IAM permissions to create or modify an Amazon Redshift HSM configuration, can configure the HSM configuration without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1) |
| [Threat.REDSHIFT.Integration.2](#threatredshiftintegration2) | IAM principal, with IAM permissions to create or modify an Amazon Redshift integration, can configure the integration without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2) |
| [Threat.REDSHIFT.Qev2IdcApplication.1](#threatredshiftqev2idcapplication1) | IAM principal, with IAM permissions to create or modify an Amazon Redshift QEV2 IdC application, can configure the QEV2 IdC application without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2) |
| [Threat.REDSHIFT.RedshiftIdcApplication.1](#threatredshiftredshiftidcapplication1) | IAM principal, with IAM permissions to create or modify an Amazon Redshift IAM Identity Center application, can configure the IAM Identity Center application without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3) |
| [Threat.REDSHIFT.SnapshotCopyGrant.2](#threatredshiftsnapshotcopygrant2) | IAM principal, with IAM permissions to create or modify an Amazon Redshift snapshot copy grant, can configure the snapshot copy grant without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2) |
| [Threat.REDSHIFT.SnapshotSchedule.1](#threatredshiftsnapshotschedule1) | IAM principal, with IAM permissions to create or modify an Amazon Redshift snapshot schedule, can configure the snapshot schedule without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1) |
| [Threat.REDSHIFT.UsageLimit.2](#threatredshiftusagelimit2) | IAM principal, with IAM permissions to create or modify an Amazon Redshift usage limit, can configure the usage limit without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.2](#threatredshift2) | IAM principal, with IAM permissions on untrusted Amazon Redshift resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.REDSHIFT.1](#mitigationredshift1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.11](#threatredshiftcluster11) | My IAM principal, with IAM permissions on an untrusted Amazon Redshift cluster, can interact with the untrusted Amazon Redshift cluster, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.REDSHIFT.Cluster.7](#mitigationredshiftcluster7) |
| [Threat.REDSHIFT.ClusterSnapshot.2](#threatredshiftclustersnapshot2) | My IAM principal, with IAM permissions on an untrusted Amazon Redshift cluster snapshot, can interact with the untrusted cluster snapshot, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.REDSHIFT.ClusterSnapshot.1](#mitigationredshiftclustersnapshot1) |
| [Threat.REDSHIFT.DataShare.1](#threatredshiftdatashare1) | My IAM principal, with IAM permissions on an untrusted Amazon Redshift datashare, can interact with the untrusted datashare, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.REDSHIFT.DataShare.1](#mitigationredshiftdatashare1) |
| [Threat.REDSHIFT.Namespace.1](#threatredshiftnamespace1) | My IAM principal, with IAM permissions on an untrusted Amazon Redshift namespace, can interact with the untrusted Amazon Redshift namespace, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.REDSHIFT.Namespace.1](#mitigationredshiftnamespace1) |

### [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.12](#threatredshiftcluster12) | IAM principal, with IAM permissions to create an Amazon Redshift cluster, can create the cluster in a single Availability Zone. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9) |
| [Threat.REDSHIFT.ClusterSubnetGroup.2](#threatredshiftclustersubnetgroup2) | IAM principal, with IAM permissions to create an Amazon Redshift cluster subnet group, can create the cluster subnet group with its subnets in a single Availability Zone. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1) |

### [System capacity exhaustion](../potential-threats.md#system-capacity-exhaustion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.28](#threatredshiftcluster28) | Threat actor, with access to an Amazon Redshift cluster, can submit a volume of requests that exceeds the capacity of the cluster or the network it is connected to. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4) |

### [Unauthorized data access through service-managed KMS grants](../potential-threats.md#unauthorized-data-access-through-service-managed-kms-grants)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.10](#threatredshiftcluster10) | IAM principal, with unintended IAM permissions to read database data from an Amazon Redshift cluster where the service decrypts the data under a KMS grant, can read database data in the cluster because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4), [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14), [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |

### [Uncontrolled internet egress through public-subnet routing](../potential-threats.md#uncontrolled-internet-egress-through-public-subnet-routing)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.27](#threatredshiftcluster27) | Threat actor, who can control the outbound connections of an Amazon Redshift cluster that is attached to a subnet with a route to an internet gateway, can send the cluster's outbound traffic directly to the public internet instead of through a governed network egress path. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4) |

### [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.AuthenticationProfile.2](#threatredshiftauthenticationprofile2) | Threat actor, with knowledge of a vulnerable SAML or OIDC identity provider configuration in the credentials provider plugin options of an Amazon Redshift authentication profile, can gain federated access to the AWS account or organization. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1) |
| [Threat.REDSHIFT.Cluster.18](#threatredshiftcluster18) | Threat actor, with knowledge of a vulnerable external identity provider configured as the identity source or a trusted token issuer in the AWS IAM Identity Center instance that an Amazon Redshift cluster uses, can gain federated access to the databases in the cluster. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16) |
| [Threat.REDSHIFT.Qev2IdcApplication.2](#threatredshiftqev2idcapplication2) | Threat actor, with knowledge of a vulnerable external SAML 2.0 identity provider configured as the identity source of the AWS IAM Identity Center instance that an Amazon Redshift QEV2 IdC application uses, can gain federated access to query editor v2 and the Amazon Redshift databases behind it. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.Qev2IdcApplication.1](#mitigationredshiftqev2idcapplication1) |
| [Threat.REDSHIFT.RedshiftIdcApplication.3](#threatredshiftredshiftidcapplication3) | Threat actor, with knowledge of a vulnerable external identity provider or trusted token issuer configuration in the AWS IAM Identity Center instance used by an Amazon Redshift IAM Identity Center application, can gain federated access to the Amazon Redshift clusters and Serverless workgroups connected to the IAM Identity Center application, and the data behind them. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2) |

### [Weak authentication problem](../potential-threats.md#weak-authentication-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.REDSHIFT.Cluster.22](#threatredshiftcluster22) | Threat actor, with knowledge of an Amazon Redshift cluster that has been configured to use password-only database user authentication, can take advantage of the weak authentication mechanism to access the cluster. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.REDSHIFT.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon Redshift service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.REDSHIFT.2](#mitigationredshift2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon Redshift is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make Amazon Redshift API calls with its own credentials.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateAuthenticationProfile` | `$.AuthenticationProfileContent`, `$.AuthenticationProfileName` |
| `redshift:DescribeAuthenticationProfiles` | `$.AuthenticationProfileName` |
| `redshift:GetClusterCredentials` | `$.ClusterIdentifier`, `$.DbUser` |
| `redshift:GetClusterCredentialsWithIAM` | `$.ClusterIdentifier` |
| `redshift:PutResourcePolicy` | `$.Policy`, `$.ResourceArn` |

### Threat.REDSHIFT.2

IAM principal, with IAM permissions on untrusted Amazon Redshift resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.REDSHIFT.1](#mitigationredshift1)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon Redshift API calls from your VPCs can target Amazon Redshift resources in another account. If that account authorizes yours in a namespace's resource-based policy or on a datashare or snapshot, an IAM principal operating from your VPCs can perform operations such as replicating your data into the namespace, enabling writes through the datashare, or restoring the snapshot.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:AssociateDataShareConsumer` | `$.AllowWrites`, `$.DataShareArn` |
| `redshift:CreateIntegration` | `$.SourceArn`, `$.TargetArn` |
| `redshift:RestoreFromClusterSnapshot` | `$.OwnerAccount`, `$.SnapshotArn` |

### Threat.REDSHIFT.AuthenticationProfile.1

Threat actor, with knowledge of a flawed identity provider federation configuration in an Amazon Redshift authentication profile, can take advantage of the flawed identity provider federation configuration to gain unauthorized access to the Amazon Redshift cluster databases that users connect to with the profile.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): The identity provider federation configuration in your Amazon Redshift authentication profile consists of stored driver connection options that designate the identity provider that authenticates your users, while IAM, AWS IAM Identity Center, or your Amazon Redshift cluster admits the identities that provider asserts. A defect in that configuration can let a threat actor gain unauthorized access to the Amazon Redshift cluster databases that users connect to with the profile.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:GetClusterCredentials` | `$.AutoCreate`, `$.ClusterIdentifier`, `$.DbGroups[*]`, `$.DbUser` |
| `redshift:GetClusterCredentialsWithIAM` | `$.ClusterIdentifier` |
| `sts:AssumeRoleWithSAML` | `$.PrincipalArn`, `$.RoleArn`, `$.SAMLAssertion` |
| `sts:AssumeRoleWithWebIdentity` | `$.RoleArn`, `$.WebIdentityToken` |

### Threat.REDSHIFT.AuthenticationProfile.2

Threat actor, with knowledge of a vulnerable SAML or OIDC identity provider configuration in the credentials provider plugin options of an Amazon Redshift authentication profile, can gain federated access to the AWS account or organization.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An Amazon Redshift authentication profile delegates authentication for the driver connections that use it to the SAML or OIDC identity provider set in its credentials provider plugin options. If that identity provider is vulnerable, a threat actor presenting a signed assertion or token from that provider can gain federated access to the AWS account or organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:GetClusterCredentials` | `$.AutoCreate`, `$.ClusterIdentifier`, `$.DbGroups[*]`, `$.DbUser` |
| `redshift:GetClusterCredentialsWithIAM` | `$.ClusterIdentifier` |
| `sts:AssumeRoleWithSAML` | `$.PrincipalArn`, `$.RoleArn`, `$.SAMLAssertion` |
| `sts:AssumeRoleWithWebIdentity` | `$.RoleArn`, `$.WebIdentityToken` |

### Threat.REDSHIFT.Cluster.1

IAM principal, with IAM permissions to delete an Amazon Redshift cluster, can delete the cluster and the databases that the cluster contains.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12)

**Frameworks:** MITRE ATT&CK [T1485](https://attack.mitre.org/techniques/T1485/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Data loss through resource deletion](../potential-threats.md#data-loss-through-resource-deletion)): An Amazon Redshift cluster holds your databases. An IAM principal with permission to delete the cluster can delete that data along with it through the `DeleteCluster` operation, without permissions such as SQL DROP or DELETE privileges.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:DeleteCluster` | `$.SkipFinalClusterSnapshot` |

### Threat.REDSHIFT.Cluster.2

My IAM principal, with IAM permissions to configure my Amazon Redshift cluster's audit logging, can configure my audit logging to use an untrusted Amazon S3 bucket to store the connection log, user log, and user activity log files that Amazon Redshift uploads.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)): An IAM principal that creates or modifies your Amazon Redshift cluster can set its audit logging destination to an Amazon S3 bucket outside your organization. Amazon Redshift then uploads the cluster's connection, user, and user activity log files to that bucket through the access its bucket policy grants.

**Data perimeter:** `EnableLogging` allows you to specify an Amazon S3 bucket that does not belong to your organization as the value for the `BucketName` request parameter. Because the subsequent call against the Amazon S3 bucket is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:EnableLogging` | `$.BucketName`, `$.LogDestinationType`, `$.LogExports[*]` |

### Threat.REDSHIFT.Cluster.3

IAM principal, with IAM permissions to delete the AWS KMS customer managed key used by an Amazon Redshift cluster, can delete the AWS KMS customer managed key used by the Amazon Redshift cluster.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12)

**Frameworks:** MITRE ATT&CK [T1485](https://attack.mitre.org/techniques/T1485/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Data loss through encryption key deletion](../potential-threats.md#data-loss-through-encryption-key-deletion)): Your Amazon Redshift cluster uses the AWS KMS customer managed key you specify as the root key for its data and in-Region snapshots. An IAM principal with permissions to delete that key can render the cluster and those snapshots inaccessible permanently once the deletion waiting period ends. If your cluster uses an AWS CloudHSM Classic hardware security module (HSM) for key management instead, the HSM generates and stores the cluster encryption key and does not export it to Amazon Redshift. An IAM principal with permissions to delete that HSM can render the cluster inaccessible, because the key material cannot be recovered once the HSM is deleted.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudhsm:DeleteHsm` | `$.HsmArn` |
| `kms:DeleteImportedKeyMaterial` | `$.KeyId`, `$.KeyMaterialId` |
| `kms:DisconnectCustomKeyStore` | `$.CustomKeyStoreId` |
| `kms:ScheduleKeyDeletion` | `$.KeyId`, `$.PendingWindowInDays` |

### Threat.REDSHIFT.Cluster.4

IAM principal, with IAM permissions to modify an Amazon Redshift cluster, can disable system table integration with Amazon S3 Tables for the cluster.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): System table integration with Amazon S3 Tables publishes your cluster's query history and step-level query metrics for retention beyond the 7-day in-cluster window. An IAM principal with permission to call `DisableLogging` can disable it, setting `$.LogDestinationType` to `s3table` for all system tables or only those in `$.LogExports[*]`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:DisableLogging` | `$.LogDestinationType`, `$.LogExports[*]` |

### Threat.REDSHIFT.Cluster.5

IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster, can encrypt the data in the cluster and its snapshots with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create, modify or restore your Amazon Redshift cluster chooses the KMS key that encrypts your cluster data by setting `$.KmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that data in a cluster in the `inaccessible-kms-key` state and unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.KmsKeyId` |
| `redshift:ModifyCluster` | `$.KmsKeyId` |
| `redshift:RestoreFromClusterSnapshot` | `$.KmsKeyId` |

### Threat.REDSHIFT.Cluster.6

IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster, can configure the Amazon Redshift cluster without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift cluster can omit the required tags, or remove them later through `DeleteTags`. An Amazon Redshift cluster left without those tags still stores your analytics data and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |
| `redshift:RestoreFromClusterSnapshot` | *(any parameter)* |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.REDSHIFT.Cluster.7

Threat actor, with knowledge of a flawed identity provider federation configuration for an Amazon Redshift cluster, can take advantage of the flawed identity provider federation configuration to gain unauthorized access to the Amazon Redshift cluster.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access), [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11), [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): Your identity provider federation configuration lets IAM, AWS IAM Identity Center, or your Amazon Redshift cluster admit identities your identity providers assert, and maps them to database users. A defect in that configuration's trust relationships or identity mappings can let a threat actor gain unauthorized access to the Amazon Redshift cluster.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:GetClusterCredentials` | `$.AutoCreate`, `$.DbGroups[*]`, `$.DbName`, `$.DbUser` |
| `redshift:GetClusterCredentialsWithIAM` | `$.DbName` |
| `redshift:GetIdentityCenterAuthToken` | *(any parameter)* |
| `sts:AssumeRole` | `$.RoleArn` |
| `sts:AssumeRoleWithSAML` | `$.PrincipalArn`, `$.RoleArn`, `$.SAMLAssertion` |
| `sts:AssumeRoleWithWebIdentity` | `$.RoleArn`, `$.WebIdentityToken` |

### Threat.REDSHIFT.Cluster.8

IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster's admin credentials secret, can encrypt the admin credentials secret with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create or modify your Amazon Redshift cluster's admin credentials secret chooses whether the AWS managed key protects it at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.MasterPasswordSecretKmsKeyId` |
| `redshift:ModifyCluster` | `$.MasterPasswordSecretKmsKeyId` |
| `redshift:RestoreFromClusterSnapshot` | `$.MasterPasswordSecretKmsKeyId` |

### Threat.REDSHIFT.Cluster.9

IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster, can create or modify the cluster to not use encryption at rest.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3), [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10)

**Scoping** (for [Data exposure from missing encryption at rest](../potential-threats.md#data-exposure-from-missing-encryption-at-rest)): Amazon Redshift encrypts a new cluster by default, and `CreateCluster` fails a request that sets `$.Encrypted` to false. An IAM principal with permissions to create or modify the cluster can still leave its data without encryption at rest by restoring an unencrypted snapshot with `RestoreFromClusterSnapshot` or by setting `$.Encrypted` to false on `ModifyCluster`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:ModifyCluster` | `$.Encrypted` |
| `redshift:RestoreFromClusterSnapshot` | `$.Encrypted`, `$.KmsKeyId` |

### Threat.REDSHIFT.Cluster.10

IAM principal, with unintended IAM permissions to read database data from an Amazon Redshift cluster where the service decrypts the data under a KMS grant, can read database data in the cluster because AWS KMS authorizes the decrypting service rather than the IAM principal reading the data, so the KMS key policy cannot restrict which IAM principals read the data through that service.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4), [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14), [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/)

**Protocols:** `JDBC/ODBC`

**Scoping** (for [Unauthorized data access through service-managed KMS grants](../potential-threats.md#unauthorized-data-access-through-service-managed-kms-grants)): Amazon Redshift decrypts your database data under a KMS grant it holds, so the key policy cannot restrict which principals read the data through it. An IAM principal with unintended read permissions can read the plaintext data over JDBC or ODBC from any network that reaches your Amazon Redshift cluster.

**Data perimeter:** `AuthorizeEndpointAccess` allows you to share a cluster with another account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift-data:BatchExecuteStatement` | `$.ClusterIdentifier`, `$.Sqls[*]` |
| `redshift-data:ExecuteStatement` | `$.ClusterIdentifier`, `$.Database`, `$.DbUser`, `$.SecretArn`, `$.Sql` |
| `redshift-data:GetStatementResult` | `$.Id` |
| `redshift-data:GetStatementResultV2` | `$.Id` |

### Threat.REDSHIFT.Cluster.11

My IAM principal, with IAM permissions on an untrusted Amazon Redshift cluster, can interact with the untrusted Amazon Redshift cluster, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.7](#mitigationredshiftcluster7)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon Redshift cluster in an account outside your organization can grant your principals access through an endpoint authorization that names your account. Your principals can interact with that cluster through Amazon Redshift API calls that name it. Your workloads that connect by using that cluster's database user credentials can send your data to it or receive data from it.

**Data perimeter:** `AuthorizeEndpointAccess` allows you to share a cluster with another account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateEndpointAccess` | `$.ClusterIdentifier`, `$.ResourceOwner`, `$.SubnetGroupName`, `$.VpcSecurityGroupIds[*]` |

### Threat.REDSHIFT.Cluster.12

IAM principal, with IAM permissions to create an Amazon Redshift cluster, can create the cluster in a single Availability Zone.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9)

**Scoping** (for [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)): An IAM principal with permissions to create an Amazon Redshift cluster can leave `$.MultiAZ` unset to place the cluster's leader and compute nodes in a single Availability Zone. An impairment of that zone can then make the cluster unavailable and interrupt the queries that your applications and users run against it.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.AvailabilityZone`, `$.ClusterSubnetGroupName`, `$.MultiAZ` |
| `redshift:ModifyCluster` | `$.AvailabilityZone`, `$.MultiAZ` |
| `redshift:ModifyClusterSubnetGroup` | `$.SubnetIds[*]` |
| `redshift:RestoreFromClusterSnapshot` | `$.AvailabilityZone`, `$.ClusterSubnetGroupName`, `$.MultiAZ` |

### Threat.REDSHIFT.Cluster.13

Threat actor, who controls a VPC-connected resource in the same VPC as an Amazon Redshift cluster, can interact with the cluster over its JDBC/ODBC endpoint through overly permissive network rules and move laterally within the VPC.

**Impacts:** [Lateral Movement](../threat-impacts.md#lateral-movement)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)

**Frameworks:** MITRE ATT&CK [T1021](https://attack.mitre.org/techniques/T1021/)

**Protocols:** `PostgreSQL wire protocol (Amazon Redshift JDBC/ODBC)`

**Scoping** (for [Lateral movement through permissive network rules](../potential-threats.md#lateral-movement-through-permissive-network-rules)): Your Amazon Redshift cluster places its JDBC/ODBC endpoint in your VPC subnets. A threat actor controlling another resource in that VPC can reach that endpoint through overly permissive network rules and move laterally.

### Threat.REDSHIFT.Cluster.14

Threat actor, with network access to an Amazon Redshift cluster that permits traffic to services and administrative ports from unrestricted sources, can reach listening services and administrative ports on the cluster.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)

**Frameworks:** MITRE ATT&CK [T1046](https://attack.mitre.org/techniques/T1046/), [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `PostgreSQL wire protocol (Amazon Redshift JDBC/ODBC)`

**Scoping** (for [Network exposure through overly-permissive inbound security group rules](../potential-threats.md#network-exposure-through-overly-permissive-inbound-security-group-rules)): The VPC security groups associated with your Amazon Redshift cluster hold the inbound rules for its endpoint, which carries an Elastic IP address when the cluster is publicly accessible. An unrestricted source range in those rules lets any host that can route to the endpoint reach its listening services.

### Threat.REDSHIFT.Cluster.15

Untrusted IAM principal, that has been granted access to my Amazon Redshift cluster through its endpoint authorization, can use my Amazon Redshift cluster.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)

**Frameworks:** MITRE ATT&CK [T1199](https://attack.mitre.org/techniques/T1199/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): An endpoint authorization on your Amazon Redshift cluster can grant Redshift-managed VPC endpoint access to principals outside your organization. Such a principal can call `CreateEndpointAccess` with your account ID in `$.ResourceOwner` to place an endpoint in its own VPC. Through `$.VpcSecurityGroupIds[*]`, the principal chooses which sources can reach your cluster's database port over that endpoint.

**Data perimeter:** `AuthorizeEndpointAccess` allows you to share a cluster with another account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateEndpointAccess` | `$.ResourceOwner`, `$.SubnetGroupName`, `$.VpcSecurityGroupIds[*]` |

### Threat.REDSHIFT.Cluster.16

IAM principal, with IAM permissions to delete database rows and tables from an Amazon Redshift cluster, can delete database rows and tables from the cluster.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6), [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8)

**Frameworks:** MITRE ATT&CK [T1485](https://attack.mitre.org/techniques/T1485/)

**Scoping** (for [Direct data deletion](../potential-threats.md#direct-data-deletion)): Your Amazon Redshift cluster holds database rows and tables that SQL `DELETE`, `TRUNCATE` and `DROP TABLE` statements remove through `ExecuteStatement`, `BatchExecuteStatement` or a JDBC/ODBC session using credentials from `GetClusterCredentials`, `GetClusterCredentialsWithIAM` or `GetIdentityCenterAuthToken`. An IAM principal authorized to delete that data can remove chosen rows or whole tables while the cluster remains intact and keeps running.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:GetClusterCredentials` | `$.ClusterIdentifier`, `$.DbName`, `$.DbUser` |
| `redshift:GetClusterCredentialsWithIAM` | `$.ClusterIdentifier`, `$.DbName` |
| `redshift:GetIdentityCenterAuthToken` | `$.ClusterIds[*]` |
| `redshift-data:BatchExecuteStatement` | `$.ClusterIdentifier`, `$.Database`, `$.Sqls[*]` |
| `redshift-data:ExecuteStatement` | `$.ClusterIdentifier`, `$.Database`, `$.Sql` |

### Threat.REDSHIFT.Cluster.17

IAM principal, with IAM permissions to modify the automated snapshot, manual snapshot, or cross-Region snapshot copy retention period for an Amazon Redshift cluster, can reduce the number of days before Amazon Redshift deletes automated snapshots, newly created manual snapshots, or snapshots copied to another AWS Region.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12)

**Frameworks:** MITRE ATT&CK [T1485](https://attack.mitre.org/techniques/T1485/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Premature data deletion through retention policy modification](../potential-threats.md#premature-data-deletion-through-retention-policy-modification)): An IAM principal with the `redshift:ModifyCluster` permission can lower `$.AutomatedSnapshotRetentionPeriod` or `$.ManualSnapshotRetentionPeriod` for your Amazon Redshift cluster. Amazon Redshift then immediately deletes existing automated snapshots that fall outside the new period, and newly created manual snapshots expire sooner. A principal with the `redshift:ModifySnapshotCopyRetentionPeriod` permission can also lower `$.RetentionPeriod`, deleting copied automated snapshots outside the new period in the destination AWS Region.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:ModifyCluster` | `$.AutomatedSnapshotRetentionPeriod`, `$.ManualSnapshotRetentionPeriod` |
| `redshift:ModifySnapshotCopyRetentionPeriod` | `$.Manual`, `$.RetentionPeriod` |

### Threat.REDSHIFT.Cluster.18

Threat actor, with knowledge of a vulnerable external identity provider configured as the identity source or a trusted token issuer in the AWS IAM Identity Center instance that an Amazon Redshift cluster uses, can gain federated access to the databases in the cluster.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An Amazon Redshift cluster delegates authentication for your cluster's databases to AWS IAM Identity Center through the Amazon Redshift IAM Identity Center application you associate with it. If the external identity provider you connect to IAM Identity Center is vulnerable, a threat actor presenting a forged or replayed assertion can gain federated access to the databases in your cluster.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:GetClusterCredentials` | `$.AutoCreate`, `$.DbGroups[*]`, `$.DbName`, `$.DbUser` |
| `redshift:GetClusterCredentialsWithIAM` | `$.DbName` |
| `redshift:GetIdentityCenterAuthToken` | *(any parameter)* |
| `sts:AssumeRole` | `$.ProvidedContexts[*].ContextAssertion` |
| `sts:AssumeRoleWithSAML` | `$.PrincipalArn`, `$.RoleArn`, `$.SAMLAssertion` |
| `sts:AssumeRoleWithWebIdentity` | `$.RoleArn`, `$.WebIdentityToken` |

### Threat.REDSHIFT.Cluster.19

Threat actor, with network access to an Amazon Redshift cluster that has been placed in a public subnet, can access the cluster directly from an ungoverned network.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4)

**Frameworks:** MITRE ATT&CK [T1078.001](https://attack.mitre.org/techniques/T1078/001/), [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `PostgreSQL wire protocol (JDBC/ODBC)`

**Scoping** (for [Public subnet resource exposure](../potential-threats.md#public-subnet-resource-exposure)): An Amazon Redshift cluster places its compute nodes and its cluster endpoint in the subnets you choose for it. An Amazon Redshift cluster placed in a subnet that routes to an internet gateway can be reached directly from an ungoverned network when its endpoint has a public IP address.

### Threat.REDSHIFT.Cluster.20

Untrusted IAM principal, that has been granted access to my Amazon Redshift cluster's associated IAM roles through their trust policies, can assume my associated IAM roles and act with their permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Redshift cluster designates associated IAM roles through `$.IamRoles[*]`, `$.AddIamRoles[*]`, `$.DefaultIamRoleArn`, and you author their trust policies. Those trust policies can allow identities outside your organization to assume the roles and act with their permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.DefaultIamRoleArn`, `$.IamRoles[*]` |
| `redshift:ModifyClusterIamRoles` | `$.AddIamRoles[*]`, `$.DefaultIamRoleArn` |
| `redshift:RestoreFromClusterSnapshot` | `$.DefaultIamRoleArn`, `$.IamRoles[*]` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.REDSHIFT.Cluster.21

IAM principal, with IAM permissions to use an Amazon Redshift cluster, can interact with the cluster without a record of their activities being persisted by database audit logging for connection, user, and user activity logs.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1)

**Protocols:** `PostgreSQL wire protocol (JDBC/ODBC)`

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When database audit logging is not configured on your Amazon Redshift cluster, no connection, user, or user activity logs are written by audit logging to Amazon CloudWatch Logs. An IAM principal with permissions to use the cluster can connect, run queries, and change database user definitions as its privileges allow, leaving no record of those database activities persisted by audit logging.

### Threat.REDSHIFT.Cluster.22

Threat actor, with knowledge of an Amazon Redshift cluster that has been configured to use password-only database user authentication, can take advantage of the weak authentication mechanism to access the cluster.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11)

**Frameworks:** MITRE ATT&CK [T1078](https://attack.mitre.org/techniques/T1078/)

**Protocols:** `PostgreSQL wire protocol`

**Scoping** (for [Weak authentication problem](../potential-threats.md#weak-authentication-problem)): Your Amazon Redshift cluster accepts password-only database user authentication over the PostgreSQL wire protocol. A threat actor with knowledge of this password-only configuration can connect with a guessed or stolen database user password and act as that user.

### Threat.REDSHIFT.Cluster.23

Threat actor, with permissions to configure AWS network-inspection resources that target the network interfaces used by the Amazon Redshift cluster in a VPC, or to redirect traffic to or from those interfaces through an inspection appliance they control, can capture network traffic at the network interfaces used by the cluster or at the redirected path, and read data in transit that has not been encrypted.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15)

**Frameworks:** MITRE ATT&CK [T1040](https://attack.mitre.org/techniques/T1040/)

**Scoping** (for [Network traffic interception through AWS network-inspection features](../potential-threats.md#network-traffic-interception-through-aws-network-inspection-features)): JDBC and ODBC client connections reach your Amazon Redshift cluster through network interfaces that Amazon Redshift creates in your subnets. Each network interface is a customer-visible elastic network interface that can be named as a flow log or route target.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ec2:AssociateRouteTable` | `$.GatewayId`, `$.routeTableId`, `$.subnetId` |
| `ec2:CreateFlowLogs` | `$.DeliverCrossAccountRole`, `$.LogDestination`, `$.LogDestinationType`, `$.ResourceId[*]`, `$.ResourceType` |
| `ec2:CreateRoute` | `$.VpcEndpointId`, `$.destinationCidrBlock`, `$.instanceId`, `$.networkInterfaceId`, `$.routeTableId` |
| `ec2:CreateTransitGatewayRoute` | `$.DestinationCidrBlock`, `$.TransitGatewayAttachmentId` |
| `ec2:CreateVpcEndpoint` | `$.ServiceName`, `$.SubnetId[*]`, `$.VpcEndpointType` |
| `ec2:ModifyTransitGatewayVpcAttachment` | `$.Options.ApplianceModeSupport` |
| `ec2:ReplaceRoute` | `$.VpcEndpointId`, `$.destinationCidrBlock`, `$.networkInterfaceId`, `$.routeTableId` |
| `ec2:ReplaceRouteTableAssociation` | `$.associationId`, `$.routeTableId` |
| `network-firewall:CreateFirewall` | `$.SubnetMappings[*].SubnetId`, `$.VpcId` |
| `network-firewall:UpdateLoggingConfiguration` | `$.LoggingConfiguration.LogDestinationConfigs[*].LogDestination{key}`, `$.LoggingConfiguration.LogDestinationConfigs[*].LogType` |

### Threat.REDSHIFT.Cluster.24

IAM principal, with IAM permissions to modify an Amazon Redshift cluster, can disable database audit logging, including the user activity log, for the cluster.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your Amazon Redshift cluster can call `DisableLogging` to turn off database audit logging. That change stops your opt-in connection, user and user activity log records from reaching CloudWatch Logs or Amazon S3 while connections and database user changes are still recorded in the cluster's system tables, which keep seven days of history; setting `enable_user_activity_logging` to `false` stops only the user activity log after the next reboot.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:DisableLogging` | `$.LogDestinationType`, `$.LogExports[*]` |
| `redshift:EnableLogging` | `$.LogExports[*]` |
| `redshift:ModifyCluster` | `$.ClusterParameterGroupName` |
| `redshift:ModifyClusterParameterGroup` | `$.Parameters[*].ParameterName`, `$.Parameters[*].ParameterValue` |
| `redshift:ResetClusterParameterGroup` | `$.Parameters[*].ParameterName`, `$.ResetAllParameters` |

### Threat.REDSHIFT.Cluster.25

Threat actor, with control of an Amazon Redshift cluster configured with overly permissive outbound security group rules, can use the cluster to interact with ungoverned network destinations.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)): The VPC security groups associated with your Amazon Redshift cluster have outbound rules that govern connections it opens from network interfaces in your VPC. Where those rules permit an unrestricted destination range, a threat actor controlling the cluster can use it to interact with ungoverned network destinations.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift-data:BatchExecuteStatement` | `$.Sqls[*]` |
| `redshift-data:ExecuteStatement` | `$.Sql` |

### Threat.REDSHIFT.Cluster.26

Threat actor, with network adjacency to the connection path between clients and an Amazon Redshift cluster that has not been configured to encrypt data in transit, can capture cluster network traffic and read data in transit that has not been encrypted.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15)

**Frameworks:** MITRE ATT&CK [T1040](https://attack.mitre.org/techniques/T1040/)

**Protocols:** `PostgreSQL wire protocol`

**Scoping** (for [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)): JDBC, ODBC, and other SQL clients connect to your Amazon Redshift cluster from VPCs, on-premises networks, or the internet when the cluster is publicly accessible. A network-adjacent threat actor can capture unencrypted PostgreSQL wire protocol traffic on the cluster port and read user and database names, SQL statements, and query results.

### Threat.REDSHIFT.Cluster.27

Threat actor, who can control the outbound connections of an Amazon Redshift cluster that is attached to a subnet with a route to an internet gateway, can send the cluster's outbound traffic directly to the public internet instead of through a governed network egress path.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Uncontrolled internet egress through public-subnet routing](../potential-threats.md#uncontrolled-internet-egress-through-public-subnet-routing)): Through your cluster subnet group, Amazon Redshift places your cluster, with the network interfaces that carry its COPY and UNLOAD traffic under enhanced VPC routing, in the subnets you specify. Where those subnets route to an internet gateway, the connections your cluster opens for COPY and UNLOAD can reach the public internet directly when those interfaces have a public IP address.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift-data:BatchExecuteStatement` | `$.Sqls[*]` |
| `redshift-data:ExecuteStatement` | `$.Sql` |

### Threat.REDSHIFT.Cluster.28

Threat actor, with access to an Amazon Redshift cluster, can submit a volume of requests that exceeds the capacity of the cluster or the network it is connected to.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service)

**Mitigations:** [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4)

**Frameworks:** MITRE ATT&CK [T1499.002](https://attack.mitre.org/techniques/T1499/002/)

**Protocols:** `PostgreSQL wire protocol (JDBC/ODBC)`

**Scoping** (for [System capacity exhaustion](../potential-threats.md#system-capacity-exhaustion)): The leader node of your Amazon Redshift cluster runs in your subnets, receives client connections and queries over the PostgreSQL wire protocol, and has finite capacity. A threat actor who can reach it can send request volume that exhausts that capacity or the network it connects to.

### Threat.REDSHIFT.ClusterParameterGroup.1

IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster parameter group, can configure the cluster parameter group without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift cluster parameter group can omit the required tags, or remove them later through `DeleteTags`. A cluster parameter group left without those tags may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateClusterParameterGroup` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.REDSHIFT.ClusterSnapshot.1

IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster snapshot, can configure the cluster snapshot without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift cluster snapshot can omit the required tags, or remove them through `DeleteTags`. A cluster snapshot left without those tags still contains your cluster's data and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CopyClusterSnapshot` | *(any parameter)* |
| `redshift:CreateClusterSnapshot` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.REDSHIFT.ClusterSnapshot.2

My IAM principal, with IAM permissions on an untrusted Amazon Redshift cluster snapshot, can interact with the untrusted cluster snapshot, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.REDSHIFT.ClusterSnapshot.1](#mitigationredshiftclustersnapshot1)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An account outside your organization can grant your principals access to its Amazon Redshift cluster snapshot through a restore-access authorization made with `AuthorizeSnapshotAccess`. Your principals can then call `RestoreFromClusterSnapshot` to receive data from that cluster snapshot into a new cluster in your account. They cannot send data to that cluster snapshot, because your account can only describe or restore it.

**Data perimeter:** `AuthorizeSnapshotAccess` allows you to share a cluster snapshot with another account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:RestoreFromClusterSnapshot` | `$.OwnerAccount`, `$.SnapshotArn`, `$.SnapshotIdentifier` |

### Threat.REDSHIFT.ClusterSnapshot.3

Untrusted IAM principal, that has been granted access to my Amazon Redshift cluster snapshot through snapshot sharing, can use my Amazon Redshift cluster snapshot.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2)

**Frameworks:** MITRE ATT&CK [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): Snapshot sharing on your manual Amazon Redshift cluster snapshot can grant describe and restore access to principals outside your organization. Such a principal can call `RestoreFromClusterSnapshot` with your account ID in `$.OwnerAccount` to create a cluster in its own account. That cluster holds every database in your snapshot, along with cluster metadata such as the admin user name.

**Data perimeter:** `AuthorizeSnapshotAccess` allows you to share a cluster snapshot with another account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:RestoreFromClusterSnapshot` | `$.ClusterIdentifier`, `$.KmsKeyId`, `$.OwnerAccount` |

### Threat.REDSHIFT.ClusterSubnetGroup.1

IAM principal, with IAM permissions to create or modify an Amazon Redshift cluster subnet group, can configure the cluster subnet group without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift cluster subnet group can omit the required tags, or remove them later through `DeleteTags` or `UntagResources`. A cluster subnet group left without those tags still determines cluster network placement and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateClusterSubnetGroup` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.REDSHIFT.ClusterSubnetGroup.2

IAM principal, with IAM permissions to create an Amazon Redshift cluster subnet group, can create the cluster subnet group with its subnets in a single Availability Zone.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service)

**Mitigations:** [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1)

**Scoping** (for [Service disruption from single availability zone dependency](../potential-threats.md#service-disruption-from-single-availability-zone-dependency)): An IAM principal with permissions to create an Amazon Redshift cluster subnet group can set the group's subnet list in `$.SubnetIds[*]` to confine its clusters and Redshift-managed VPC endpoints to subnets in a single Availability Zone. An impairment of that zone can then make those clusters and Redshift-managed VPC endpoints unreachable for your applications and analysts that connect to them.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateClusterSubnetGroup` | `$.SubnetIds[*]` |
| `redshift:ModifyClusterSubnetGroup` | `$.SubnetIds[*]` |

### Threat.REDSHIFT.DataShare.1

My IAM principal, with IAM permissions on an untrusted Amazon Redshift datashare, can interact with the untrusted datashare, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.REDSHIFT.DataShare.1](#mitigationredshiftdatashare1)

**Frameworks:** MITRE ATT&CK [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon Redshift datashare in an account outside your organization can grant your principals access through a service-managed grant to your AWS account. After your principals associate that datashare by calling `AssociateDataShareConsumer`, your database users with the required privileges can query a database created from it. Database users with write privileges can also write your data into the producer's tables if the producer allows writes and `$.AllowWrites` is true.

**Data perimeter:** `AuthorizeDataShare` allows you to share a datashare with another account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:AssociateDataShareConsumer` | `$.AllowWrites`, `$.AssociateEntireAccount`, `$.ConsumerArn`, `$.ConsumerRegion`, `$.DataShareArn` |

### Threat.REDSHIFT.DataShare.2

Untrusted IAM principal, that has been granted access to my Amazon Redshift datashare through its consumer authorization, can use my Amazon Redshift datashare.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2)

**Frameworks:** MITRE ATT&CK [T1199](https://attack.mitre.org/techniques/T1199/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1485](https://attack.mitre.org/techniques/T1485/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): Consumer authorization on your Amazon Redshift datashare can grant read access, and optionally write access, to principals outside your organization. Such a principal can call `AssociateDataShareConsumer` with `$.ConsumerArn`, `$.AssociateEntireAccount` or `$.ConsumerRegion` to attach your datashare to namespaces in its account. From its own warehouse, it can then query the live data you shared and, if it accepted writes through `$.AllowWrites`, modify write-enabled objects.

**Data perimeter:** `AuthorizeDataShare` allows you to share a datashare with another account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:AssociateDataShareConsumer` | `$.AllowWrites`, `$.AssociateEntireAccount`, `$.ConsumerArn`, `$.ConsumerRegion` |
| `redshift-data:ExecuteStatement` | `$.Database`, `$.Sql` |

### Threat.REDSHIFT.EventSubscription.1

IAM principal, with IAM permissions to create or modify an Amazon Redshift event subscription, can configure the event subscription without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift event subscription can omit the required tags, or remove them later through `DeleteTags`. An event subscription left without those tags still controls event notification delivery and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateEventSubscription` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |

### Threat.REDSHIFT.HsmClientCertificate.1

IAM principal, with IAM permissions to create or modify an Amazon Redshift HSM client certificate, can configure the HSM client certificate without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift HSM client certificate can omit the required tags, or remove them later through `DeleteTags`. An HSM client certificate left without those tags still authenticates clusters to their HSM and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateHsmClientCertificate` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.REDSHIFT.HsmConfiguration.1

IAM principal, with IAM permissions to create or modify an Amazon Redshift HSM configuration, can configure the HSM configuration without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift HSM configuration can omit the required tags, or remove them through `DeleteTags`. An HSM configuration left without those tags still holds your HSM connection details and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateHsmConfiguration` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |

### Threat.REDSHIFT.Integration.1

IAM principal, with IAM permissions to create an Amazon Redshift integration, can encrypt the integration's zero-ETL replication data with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon Redshift integration chooses the KMS key that encrypts the integration's zero-ETL replication data by setting `$.KMSKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that replication data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateIntegration` | `$.KMSKeyId` |

### Threat.REDSHIFT.Integration.2

IAM principal, with IAM permissions to create or modify an Amazon Redshift integration, can configure the integration without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift integration can omit the required tags, or remove them later through `DeleteTags`. An Amazon Redshift integration left without those tags still feeds your data warehouse and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateIntegration` | `$.TagList[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |

### Threat.REDSHIFT.Integration.3

IAM principal, with IAM permissions to create an Amazon Redshift integration, can encrypt the integration with an AWS owned KMS key, limiting your ability to govern the key's policy and lifecycle and to audit key usage through CloudTrail.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Redshift integration chooses whether the AWS owned key protects it at rest. You cannot govern that key's policy or lifecycle, and the service's use of it produces no CloudTrail events in your account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateIntegration` | `$.KMSKeyId` |

### Threat.REDSHIFT.Namespace.1

My IAM principal, with IAM permissions on an untrusted Amazon Redshift namespace, can interact with the untrusted Amazon Redshift namespace, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.REDSHIFT.Namespace.1](#mitigationredshiftnamespace1)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon Redshift namespace in an account outside your organization can grant your principals access through its resource-based policy. Your principals with integration permissions can then create zero-ETL integrations that target the namespace. Those integrations can replicate data from your Amazon Aurora, Amazon RDS, or Amazon DynamoDB sources into a data warehouse outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `rds:CreateIntegration` | `$.TargetArn` |
| `redshift:CreateIntegration` | `$.TargetArn` |

### Threat.REDSHIFT.Namespace.2

Untrusted IAM principal, that has been granted access to my Amazon Redshift namespace through its resource-based policy, can use my namespace.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your Amazon Redshift namespace can grant the `redshift:CreateInboundIntegration` permission to principals outside your organization. Such a principal can create a zero-ETL integration into your namespace by calling `CreateIntegration` with `$.SourceArn` set to the ARN of a source database it controls, when the same policy also names that database as an authorized integration source.

**Data perimeter:** `PutResourcePolicy` allows you to apply a resource-based policy to grant access to a namespace. The service currently does not support resource control policies.

**Request parameters**

| Operation | Parameters |
|---|---|
| `rds:CreateIntegration` | `$.SourceArn` |
| `redshift:AssociateDataShareConsumer` | `$.ConsumerArn` |
| `redshift:CreateIntegration` | `$.SourceArn` |

### Threat.REDSHIFT.Namespace.3

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon Redshift namespace through its resource-based policy, may be able to cause that AWS service to interact with the namespace using the principal's data or context.

**Impacts:** [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3)

**Frameworks:** MITRE ATT&CK [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your Amazon Redshift namespace's resource-based policy can grant the `redshift:AuthorizeInboundIntegration` permission to an AWS service such as `redshift.amazonaws.com`. An untrusted IAM principal who can configure that service may cause it to replicate data into your namespace from a source they control.

**Request parameters**

| Operation | Parameters |
|---|---|
| `glue:CreateIntegration` | `$.SourceArn`, `$.TargetArn` |
| `rds:CreateIntegration` | `$.SourceArn`, `$.TargetArn` |
| `redshift:CreateIntegration` | `$.SourceArn`, `$.TargetArn` |
| `redshift:PutResourcePolicy` | `$.Policy` |

### Threat.REDSHIFT.Qev2IdcApplication.1

IAM principal, with IAM permissions to create or modify an Amazon Redshift QEV2 IdC application, can configure the QEV2 IdC application without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift QEV2 IdC application can omit the required tags, because `$.Tags[*].Key` on `CreateQev2IdcApplication` is optional. A QEV2 IdC application left without those tags may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateQev2IdcApplication` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |

### Threat.REDSHIFT.Qev2IdcApplication.2

Threat actor, with knowledge of a vulnerable external SAML 2.0 identity provider configured as the identity source of the AWS IAM Identity Center instance that an Amazon Redshift QEV2 IdC application uses, can gain federated access to query editor v2 and the Amazon Redshift databases behind it.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.Qev2IdcApplication.1](#mitigationredshiftqev2idcapplication1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Protocols:** `SAML 2.0`

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An Amazon Redshift QEV2 IdC application delegates authentication for query editor v2 to the AWS IAM Identity Center instance you specify at creation. If the external identity provider you connect to that IAM Identity Center instance is vulnerable, a threat actor presenting a forged or replayed SAML assertion can gain federated access to query editor v2 and the Amazon Redshift databases behind it.

### Threat.REDSHIFT.RedshiftIdcApplication.1

IAM principal, with IAM permissions to create or modify an Amazon Redshift IAM Identity Center application, can configure the IAM Identity Center application without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift IAM Identity Center application can omit the required tags, because tags are optional on `CreateRedshiftIdcApplication`. An IAM Identity Center application left without those tags still enables IAM Identity Center sign-in and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateRedshiftIdcApplication` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |

### Threat.REDSHIFT.RedshiftIdcApplication.2

Threat actor, with knowledge of a flawed external identity provider or trusted token issuer configuration in AWS IAM Identity Center for the Amazon Redshift IAM Identity Center application, can take advantage of the flawed external identity provider or trusted token issuer configuration to gain unauthorized access to the Amazon Redshift clusters and Amazon Redshift Serverless workgroups connected to the IAM Identity Center application.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): Through the external identity provider and trusted token issuer configuration for your IAM Identity Center application, AWS IAM Identity Center admits the identities those providers assert for sign-in to your connected clusters and workgroups. A defect in that configuration can let a threat actor gain unauthorized access to the Amazon Redshift clusters and Amazon Redshift Serverless workgroups connected to the IAM Identity Center application.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:GetIdentityCenterAuthToken` | `$.ClusterIds[*]` |
| `redshift-serverless:GetIdentityCenterAuthToken` | `$.workgroupNames[*]` |
| `sts:AssumeRole` | `$.ProvidedContexts[*].ContextAssertion`, `$.RoleArn` |

### Threat.REDSHIFT.RedshiftIdcApplication.3

Threat actor, with knowledge of a vulnerable external identity provider or trusted token issuer configuration in the AWS IAM Identity Center instance used by an Amazon Redshift IAM Identity Center application, can gain federated access to the Amazon Redshift clusters and Serverless workgroups connected to the IAM Identity Center application, and the data behind them.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An Amazon Redshift IAM Identity Center application delegates authentication for your clusters and workgroups to the AWS IAM Identity Center instance and trusted token issuers it names. If the external identity provider you connect to IAM Identity Center is vulnerable, a threat actor replaying or forging that provider's tokens or assertions can gain federated access to those clusters and workgroups, and the data behind them.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:GetIdentityCenterAuthToken` | `$.ClusterIds[*]` |
| `redshift-serverless:GetIdentityCenterAuthToken` | `$.workgroupNames[*]` |
| `sts:AssumeRole` | `$.ProvidedContexts[*].ContextAssertion`, `$.ProvidedContexts[*].ProviderArn` |

### Threat.REDSHIFT.RedshiftIdcApplication.4

Untrusted IAM principal, that has been granted access to my Amazon Redshift IAM Identity Center application's IAM role through its trust policy, can assume my IAM role and act with its permissions.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1526](https://attack.mitre.org/techniques/T1526/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Redshift IAM Identity Center application designates an IAM role through `$.IamRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateRedshiftIdcApplication` | `$.IamRoleArn` |
| `redshift:ModifyRedshiftIdcApplication` | `$.IamRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.REDSHIFT.ScheduledAction.1

Untrusted IAM principal, that has been granted access to my Amazon Redshift scheduled action's IAM service role through its trust policy, can assume my service role and act with its permissions.

**Impacts:** [Financial Theft](../threat-impacts.md#financial-theft), [Initial Access](../threat-impacts.md#initial-access), [Service Stop](../threat-impacts.md#service-stop)

**Mitigations:** [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1489](https://attack.mitre.org/techniques/T1489/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon Redshift scheduled action designates an IAM service role for the Amazon Redshift scheduler through `$.IamRole`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as pausing, resuming, or resizing your clusters.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateScheduledAction` | `$.IamRole` |
| `redshift:ModifyScheduledAction` | `$.IamRole` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.REDSHIFT.SnapshotCopyGrant.1

IAM principal, with IAM permissions to create an Amazon Redshift snapshot copy grant, can encrypt the copied snapshots in the destination Region with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create your Amazon Redshift snapshot copy grant chooses the KMS key that encrypts the copied snapshots in the destination Region by setting `$.KmsKeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave those copied snapshots unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateSnapshotCopyGrant` | `$.KmsKeyId` |

### Threat.REDSHIFT.SnapshotCopyGrant.2

IAM principal, with IAM permissions to create or modify an Amazon Redshift snapshot copy grant, can configure the snapshot copy grant without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift snapshot copy grant can omit the required tags, or remove them later through `DeleteTags`. A snapshot copy grant left without those tags still authorizes encryption of copied snapshots and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateSnapshotCopyGrant` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |

### Threat.REDSHIFT.SnapshotCopyGrant.3

IAM principal, with IAM permissions to create an Amazon Redshift snapshot copy grant, can encrypt its copied snapshots with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon Redshift snapshot copy grant chooses whether the AWS managed key protects its copied snapshots at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateSnapshotCopyGrant` | `$.KmsKeyId` |

### Threat.REDSHIFT.SnapshotSchedule.1

IAM principal, with IAM permissions to create or modify an Amazon Redshift snapshot schedule, can configure the snapshot schedule without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift snapshot schedule can omit the required tags, or remove them through `DeleteTags`. A snapshot schedule left without those tags still triggers attached clusters' automated snapshots and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateSnapshotSchedule` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |

### Threat.REDSHIFT.UsageLimit.1

IAM principal, with IAM permissions to modify an Amazon Redshift usage limit, can disable the emit-metric breach action and its CloudWatch metrics for the usage limit.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2)

**Frameworks:** MITRE ATT&CK [T1562.001](https://attack.mitre.org/techniques/T1562/001/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): The opt-in `emit-metric` breach action makes Amazon Redshift publish CloudWatch metrics on the time or data available and consumed against your usage limit. An IAM principal with permission to modify or delete the usage limit can disable it, stopping the `UsageLimitAvailable` and `UsageLimitConsumed` metrics.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:DeleteUsageLimit` | *(any parameter)* |
| `redshift:ModifyUsageLimit` | `$.BreachAction` |

### Threat.REDSHIFT.UsageLimit.2

IAM principal, with IAM permissions to create or modify an Amazon Redshift usage limit, can configure the usage limit without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon Redshift usage limit can omit the required tags, or remove them through `DeleteTags`. A usage limit left without those tags still monitors your cluster's feature usage and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateUsageLimit` | `$.Tags[*].Key` |
| `redshift:DeleteTags` | `$.TagKeys[*]` |

### Threat.REDSHIFT.UsageLimit.3

IAM principal, with IAM permissions to create or modify an Amazon Redshift usage limit that supports the emit-metric breach action for Amazon CloudWatch metrics, can create or configure the usage limit without the emit-metric breach action enabled.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2)

**Scoping** (for [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)): An IAM principal can create an Amazon Redshift usage limit with the default `log` breach action, or switch an existing limit to `log`. Without the `UsageLimitAvailable` and `UsageLimitConsumed` Amazon CloudWatch metrics, anomalous consumption, such as unusually large Redshift Spectrum scans or concurrency scaling bursts, is harder to detect.

**Request parameters**

| Operation | Parameters |
|---|---|
| `redshift:CreateUsageLimit` | `$.BreachAction` |
| `redshift:ModifyUsageLimit` | `$.BreachAction` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.REDSHIFT.1

Amazon Redshift service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.REDSHIFT.2](#threatredshift2)

**Implemented by:** [Implementation.REDSHIFT.1](#implementationredshift1)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon Redshift API calls from your VPCs can target clusters, snapshots, and datashares in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.REDSHIFT.2

Amazon Redshift service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.REDSHIFT.1](#threatredshift1)

**Implemented by:** [Implementation.REDSHIFT.2](#implementationredshift2)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon Redshift API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.REDSHIFT.AuthenticationProfile.1

An Amazon Redshift authentication profile should be configured only with trusted identity providers

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.REDSHIFT.AuthenticationProfile.1](#threatredshiftauthenticationprofile1), [Threat.REDSHIFT.AuthenticationProfile.2](#threatredshiftauthenticationprofile2)

**Implemented by:** [Implementation.REDSHIFT.AuthenticationProfile.1](#implementationredshiftauthenticationprofile1)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An Amazon Redshift authentication profile stores connection options that can designate the identity provider that authenticates your users for JDBC, ODBC, and Python driver connections, through the credentials provider plugin and identity provider settings in the `$.AuthenticationProfileContent` request parameter. Configuring only trusted identity providers helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateAuthenticationProfile` | `$.AuthenticationProfileContent` |
| `redshift:ModifyAuthenticationProfile` | `$.AuthenticationProfileContent` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeAuthenticationProfiles` | `$.AuthenticationProfileName` |

### Mitigation.REDSHIFT.Cluster.1

An Amazon Redshift cluster should be configured to send connection, user, and user activity logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.REDSHIFT.Cluster.21](#threatredshiftcluster21), [Threat.REDSHIFT.Cluster.24](#threatredshiftcluster24)

**Implemented by:** [Implementation.REDSHIFT.Cluster.1](#implementationredshiftcluster1), [Implementation.REDSHIFT.Cluster.2](#implementationredshiftcluster2), [Implementation.REDSHIFT.Cluster.3](#implementationredshiftcluster3), [Implementation.REDSHIFT.Cluster.4](#implementationredshiftcluster4), [ManagedControl.REDSHIFT.Cluster.1](#managedcontrolredshiftcluster1)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): Your Amazon Redshift cluster can record connection attempts, database user changes, and queries in its connection, user, and user activity logs, with delivery controlled by its audit logging destination and log export settings. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:EnableLogging` | `$.LogDestinationType`, `$.LogExports[*]` |
| `redshift:ModifyClusterParameterGroup` | `$.Parameters[*].ParameterName`, `$.Parameters[*].ParameterValue` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |
| `redshift:DescribeLoggingStatus` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.2

An Amazon Redshift cluster's associated IAM roles should be assumed only by Amazon Redshift acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.REDSHIFT.Cluster.20](#threatredshiftcluster20)

**Implemented by:** [Implementation.REDSHIFT.Cluster.5](#implementationredshiftcluster5), [Implementation.REDSHIFT.Cluster.6](#implementationredshiftcluster6), [Implementation.REDSHIFT.Cluster.7](#implementationredshiftcluster7), [Implementation.REDSHIFT.Cluster.8](#implementationredshiftcluster8)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You can pass your Amazon Redshift cluster's associated IAM roles in the `$.IamRoles[*]`, `$.AddIamRoles[*]`, and `$.DefaultIamRoleArn` request parameters, and each role's trust policy specifies which principals can assume it. Allowing only Amazon Redshift, acting on behalf of trusted resources, to assume those roles helps prevent an unintended principal from assuming them.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.DefaultIamRoleArn`, `$.IamRoles[*]` |
| `redshift:ModifyClusterIamRoles` | `$.AddIamRoles[*]`, `$.DefaultIamRoleArn` |
| `redshift:RestoreFromClusterSnapshot` | `$.DefaultIamRoleArn`, `$.IamRoles[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.3

An Amazon Redshift cluster should have encryption at rest enabled

**Goal:** [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest)

**Addresses:** [Threat.REDSHIFT.Cluster.9](#threatredshiftcluster9)

**Implemented by:** [Implementation.REDSHIFT.Cluster.9](#implementationredshiftcluster9), [Implementation.REDSHIFT.Cluster.10](#implementationredshiftcluster10), [ManagedControl.REDSHIFT.Cluster.2](#managedcontrolredshiftcluster2), [ManagedControl.REDSHIFT.Cluster.3](#managedcontrolredshiftcluster3)

**Scoping** (for [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest)): An Amazon Redshift cluster contains your databases and is encrypted by default when you create it, and setting the `$.Encrypted` request parameter to true on `ModifyCluster` or `RestoreFromClusterSnapshot` migrates your data or restores a snapshot to a cluster with database encryption. Enabling it helps protect the data in your cluster and its snapshots.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.Encrypted` |
| `redshift:ModifyCluster` | `$.Encrypted` |
| `redshift:RestoreFromClusterSnapshot` | `$.Encrypted`, `$.KmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.4

An Amazon Redshift cluster should be placed only in private subnets

**Goal:** [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)

**Addresses:** [Threat.REDSHIFT.Cluster.10](#threatredshiftcluster10), [Threat.REDSHIFT.Cluster.19](#threatredshiftcluster19), [Threat.REDSHIFT.Cluster.27](#threatredshiftcluster27), [Threat.REDSHIFT.Cluster.28](#threatredshiftcluster28)

**Implemented by:** [Implementation.REDSHIFT.Cluster.11](#implementationredshiftcluster11), [Implementation.REDSHIFT.Cluster.12](#implementationredshiftcluster12), [Implementation.REDSHIFT.Cluster.13](#implementationredshiftcluster13)

**Scoping** (for [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)): The `$.ClusterSubnetGroupName` request parameter names the cluster subnet group whose VPC subnets hold your Amazon Redshift cluster's compute nodes and cluster endpoint. Private subnet placement helps prevent direct internet routing to your cluster, reducing its network exposure.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.ClusterSubnetGroupName`, `$.IpAddressType`, `$.PubliclyAccessible` |
| `redshift:ModifyCluster` | `$.IpAddressType`, `$.PubliclyAccessible` |
| `redshift:ModifyClusterSubnetGroup` | `$.SubnetIds[*]` |
| `redshift:RestoreFromClusterSnapshot` | `$.ClusterSubnetGroupName`, `$.IpAddressType`, `$.PubliclyAccessible` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.5

An Amazon Redshift cluster should have system table integration with Amazon S3 Tables enabled to collect detailed non-CloudWatch metrics

**Goal:** [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)

**Addresses:** [Threat.REDSHIFT.Cluster.4](#threatredshiftcluster4)

**Implemented by:** [Implementation.REDSHIFT.Cluster.14](#implementationredshiftcluster14), [Implementation.REDSHIFT.Cluster.15](#implementationredshiftcluster15)

**Scoping** (for [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)): An Amazon Redshift cluster that uses an RA3 or RG node type supports system table integration with Amazon S3 Tables through its `EnableLogging` operation. This feature captures detailed operational telemetry, such as query history, step-level query detail, and optimizer explain plans, kept outside Amazon CloudWatch Metrics.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:EnableLogging` | `$.LogDestinationType`, `$.LogExports[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |
| `redshift:DescribeLoggingStatus` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.6

An Amazon Redshift cluster should have automated snapshots enabled

**Goal:** [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native)

**Addresses:** [Threat.REDSHIFT.Cluster.16](#threatredshiftcluster16)

**Implemented by:** [Implementation.REDSHIFT.Cluster.16](#implementationredshiftcluster16), [Implementation.REDSHIFT.Cluster.17](#implementationredshiftcluster17), [Implementation.REDSHIFT.Cluster.18](#implementationredshiftcluster18), [ManagedControl.REDSHIFT.Cluster.4](#managedcontrolredshiftcluster4), [ManagedControl.REDSHIFT.Cluster.5](#managedcontrolredshiftcluster5)

**Scoping** (for [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native)): Amazon Redshift provides automated snapshots for the databases the cluster contains, as a native setting on the cluster itself, on by default with a one-day retention period. Enabling automated snapshots creates recovery points without manual intervention.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.AutomatedSnapshotRetentionPeriod` |
| `redshift:ModifyCluster` | `$.AutomatedSnapshotRetentionPeriod` |
| `redshift:RestoreFromClusterSnapshot` | `$.AutomatedSnapshotRetentionPeriod` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.7

IAM principals should be restricted to accessing only trusted Amazon Redshift cluster resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.REDSHIFT.Cluster.11](#threatredshiftcluster11)

**Implemented by:** [Implementation.REDSHIFT.Cluster.19](#implementationredshiftcluster19), [Implementation.REDSHIFT.Cluster.20](#implementationredshiftcluster20)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): An endpoint authorization on an Amazon Redshift cluster in another account can grant your principals access to create Redshift-managed VPC endpoints to that cluster. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.REDSHIFT.Cluster.8

An Amazon Redshift cluster should be protected by an AWS Backup backup plan

**Goal:** [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup)

**Addresses:** [Threat.REDSHIFT.Cluster.1](#threatredshiftcluster1), [Threat.REDSHIFT.Cluster.16](#threatredshiftcluster16), [Threat.REDSHIFT.Cluster.17](#threatredshiftcluster17)

**Implemented by:** [Implementation.REDSHIFT.Cluster.21](#implementationredshiftcluster21), [Implementation.REDSHIFT.Cluster.22](#implementationredshiftcluster22), [Implementation.REDSHIFT.Cluster.23](#implementationredshiftcluster23), [ManagedControl.REDSHIFT.Cluster.6](#managedcontrolredshiftcluster6)

**Scoping** (for [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup)): An Amazon Redshift cluster stores your data in one or more databases. AWS Backup supports the cluster as an independently protectable resource type and captures its contents in recovery points.

**Configure via**

| Operation | Parameters |
|---|---|
| `backup:CreateBackupPlan` | `$.BackupPlan.Rules[*].Lifecycle.DeleteAfterDays`, `$.BackupPlan.Rules[*].ScheduleExpression`, `$.BackupPlan.Rules[*].TargetBackupVaultName` |
| `backup:CreateBackupSelection` | `$.BackupPlanId`, `$.BackupSelection.Conditions.StringEquals[*].ConditionKey`, `$.BackupSelection.Conditions.StringEquals[*].ConditionValue`, `$.BackupSelection.ListOfTags[*].ConditionKey`, `$.BackupSelection.ListOfTags[*].ConditionValue`, `$.BackupSelection.NotResources[*]`, `$.BackupSelection.Resources[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `backup:DescribeProtectedResource` | `$.ResourceArn` |
| `backup:GetBackupSelection` | `$.BackupPlanId`, `$.SelectionId` |
| `backup:ListProtectedResources` | *(any parameter)* |
| `backup:ListRecoveryPointsByResource` | `$.ResourceArn` |

### Mitigation.REDSHIFT.Cluster.9

An Amazon Redshift cluster should be deployed across more than one Availability Zone with the Multi-AZ deployment feature

**Goal:** [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment)

**Addresses:** [Threat.REDSHIFT.Cluster.12](#threatredshiftcluster12)

**Implemented by:** [Implementation.REDSHIFT.Cluster.24](#implementationredshiftcluster24), [Implementation.REDSHIFT.Cluster.25](#implementationredshiftcluster25), [ManagedControl.REDSHIFT.Cluster.7](#managedcontrolredshiftcluster7)

**Scoping** (for [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment)): When you turn on Multi-AZ deployment through the `$.MultiAZ` request parameter, an Amazon Redshift cluster with RG or RA3 nodes runs on equal compute resources in two Availability Zones that can both reach its data in Redshift Managed Storage. Deploying an Amazon Redshift cluster across more than one Availability Zone helps keep it and its data available when one Availability Zone fails.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.MultiAZ` |
| `redshift:ModifyCluster` | `$.MultiAZ` |
| `redshift:RestoreFromClusterSnapshot` | `$.MultiAZ` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.10

An Amazon Redshift cluster should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.REDSHIFT.Cluster.5](#threatredshiftcluster5), [Threat.REDSHIFT.Cluster.8](#threatredshiftcluster8), [Threat.REDSHIFT.Cluster.9](#threatredshiftcluster9)

**Implemented by:** [Implementation.REDSHIFT.Cluster.26](#implementationredshiftcluster26), [Implementation.REDSHIFT.Cluster.27](#implementationredshiftcluster27), [Implementation.REDSHIFT.Cluster.28](#implementationredshiftcluster28), [ManagedControl.REDSHIFT.Cluster.3](#managedcontrolredshiftcluster3)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Database encryption uses an AWS KMS key as the root of the key hierarchy that encrypts your Amazon Redshift cluster's data blocks and snapshots. Separate settings let you choose the AWS KMS keys that encrypt your Amazon Redshift cluster's admin credentials secret and system table S3 table. Using customer managed keys gives you full control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.KmsKeyId`, `$.MasterPasswordSecretKmsKeyId` |
| `redshift:EnableLogging` | `$.S3TableKmsKeyId` |
| `redshift:ModifyCluster` | `$.KmsKeyId`, `$.MasterPasswordSecretKmsKeyId` |
| `redshift:RestoreFromClusterSnapshot` | `$.KmsKeyId`, `$.MasterPasswordSecretKmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |
| `redshift:DescribeLoggingStatus` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.11

An Amazon Redshift cluster should use AWS IAM Identity Center authentication integrated with AWS IAM

**Goal:** [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)

**Addresses:** [Threat.REDSHIFT.Cluster.7](#threatredshiftcluster7), [Threat.REDSHIFT.Cluster.22](#threatredshiftcluster22)

**Implemented by:** [Implementation.REDSHIFT.Cluster.29](#implementationredshiftcluster29)

**Scoping** (for [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)): Your Amazon Redshift cluster authenticates its database users with database passwords. Amazon Redshift also supports AWS IAM Identity Center authentication for database users.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.RedshiftIdcApplicationArn` |
| `redshift:ModifyLakehouseConfiguration` | `$.LakehouseIdcApplicationArn`, `$.LakehouseIdcRegistration` |
| `redshift:RestoreFromClusterSnapshot` | `$.RedshiftIdcApplicationArn` |

### Mitigation.REDSHIFT.Cluster.12

An Amazon Redshift cluster should be replicated to at least one other AWS Region

**Goal:** [Cross-Region Replication](../mitigation-goals.md#cross-region-replication)

**Addresses:** [Threat.REDSHIFT.Cluster.1](#threatredshiftcluster1), [Threat.REDSHIFT.Cluster.3](#threatredshiftcluster3), [Threat.REDSHIFT.Cluster.5](#threatredshiftcluster5), [Threat.REDSHIFT.Cluster.17](#threatredshiftcluster17)

**Implemented by:** [Implementation.REDSHIFT.Cluster.30](#implementationredshiftcluster30), [Implementation.REDSHIFT.Cluster.31](#implementationredshiftcluster31)

**Scoping** (for [Cross-Region Replication](../mitigation-goals.md#cross-region-replication)): Cross-Region snapshot copy automatically copies your cluster's new automated and manual snapshots to a destination AWS Region, where you can restore the cluster. Automated replication of that data to a different AWS Region supports multi-Region resiliency.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:EnableSnapshotCopy` | `$.DestinationRegion` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.13

An Amazon Redshift cluster's audit logging should only be configured with a trusted Amazon S3 bucket

**Goal:** [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)

**Addresses:** [Threat.REDSHIFT.Cluster.2](#threatredshiftcluster2)

**Implemented by:** [Implementation.REDSHIFT.Cluster.32](#implementationredshiftcluster32), [Implementation.REDSHIFT.Cluster.33](#implementationredshiftcluster33), [Implementation.REDSHIFT.Cluster.34](#implementationredshiftcluster34), [Implementation.REDSHIFT.Cluster.35](#implementationredshiftcluster35), [ManagedControl.REDSHIFT.Cluster.1](#managedcontrolredshiftcluster1)

**Scoping** (for [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)): An Amazon Redshift cluster's audit logging sets its log destination through `$.BucketName`, which can name Amazon S3 buckets in another account. Restricting the log destination helps keep your cluster's audit log files flowing only to trusted targets.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:EnableLogging` | `$.BucketName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeLoggingStatus` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.14

An Amazon Redshift cluster should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.REDSHIFT.Cluster.10](#threatredshiftcluster10), [Threat.REDSHIFT.Cluster.15](#threatredshiftcluster15)

**Implemented by:** [Implementation.REDSHIFT.Cluster.36](#implementationredshiftcluster36), [Implementation.REDSHIFT.Cluster.37](#implementationredshiftcluster37), [Implementation.REDSHIFT.Cluster.38](#implementationredshiftcluster38), [Implementation.REDSHIFT.Cluster.39](#implementationredshiftcluster39)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): Your Amazon Redshift cluster supports endpoint authorizations that specify which other AWS accounts can create Redshift-managed VPC endpoints to access it. The identity perimeter helps restrict access to your Amazon Redshift clusters to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:AuthorizeEndpointAccess` | `$.Account` |
| `redshift:RevokeEndpointAccess` | `$.Account`, `$.Force` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeEndpointAuthorization` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.15

An Amazon Redshift cluster should require encryption in transit

**Goal:** [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature)

**Addresses:** [Threat.REDSHIFT.Cluster.23](#threatredshiftcluster23), [Threat.REDSHIFT.Cluster.26](#threatredshiftcluster26)

**Implemented by:** [Implementation.REDSHIFT.Cluster.2](#implementationredshiftcluster2), [Implementation.REDSHIFT.Cluster.40](#implementationredshiftcluster40), [ManagedControl.REDSHIFT.Cluster.8](#managedcontrolredshiftcluster8), [ManagedControl.REDSHIFT.Cluster.9](#managedcontrolredshiftcluster9)

**Scoping** (for [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature)): Your Amazon Redshift cluster accepts JDBC/ODBC client connections with or without SSL unless the `require_ssl` parameter in its cluster parameter group is `true`, as it is in the `default.redshift-2.0` parameter group that a new or restored cluster uses when you name no other group. Choosing to require encryption helps protect JDBC/ODBC client traffic in transit, because the cluster then rejects connections that do not use SSL.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.ClusterParameterGroupName` |
| `redshift:ModifyCluster` | `$.ClusterParameterGroupName` |
| `redshift:ModifyClusterParameterGroup` | `$.Parameters[*].ParameterName`, `$.Parameters[*].ParameterValue` |
| `redshift:ResetClusterParameterGroup` | `$.Parameters[*].ParameterName`, `$.ResetAllParameters` |
| `redshift:RestoreFromClusterSnapshot` | `$.ClusterParameterGroupName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |

### Mitigation.REDSHIFT.Cluster.16

An Amazon Redshift cluster that uses AWS IAM Identity Center to authenticate principals should be configured only with trusted IAM Identity Center instances

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.REDSHIFT.Cluster.7](#threatredshiftcluster7), [Threat.REDSHIFT.Cluster.18](#threatredshiftcluster18)

**Implemented by:** [Implementation.REDSHIFT.Cluster.41](#implementationredshiftcluster41)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An Amazon Redshift cluster authenticates users of an IAM Identity Center instance to its databases through the Amazon Redshift IAM Identity Center application that the `$.RedshiftIdcApplicationArn` or `$.LakehouseIdcApplicationArn` request parameter names. Configuring only trusted IAM Identity Center instances helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.RedshiftIdcApplicationArn` |
| `redshift:ModifyLakehouseConfiguration` | `$.LakehouseIdcApplicationArn`, `$.LakehouseIdcRegistration` |
| `redshift:RestoreFromClusterSnapshot` | `$.RedshiftIdcApplicationArn` |

### Mitigation.REDSHIFT.Cluster.17

An Amazon Redshift cluster should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.Cluster.6](#threatredshiftcluster6)

**Implemented by:** [Implementation.REDSHIFT.Cluster.42](#implementationredshiftcluster42), [Implementation.REDSHIFT.Cluster.43](#implementationredshiftcluster43), [Implementation.REDSHIFT.Cluster.44](#implementationredshiftcluster44)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your Amazon Redshift cluster through the `$.Tags[*].Key` parameter of `CreateCluster`, which sets the tag keys of a list of key-value pairs, or afterward through `CreateTags`. Owner and purpose tags help track ownership and the business function each cluster supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.Tags[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.Cluster.18

An Amazon Redshift cluster should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.REDSHIFT.Cluster.10](#threatredshiftcluster10), [Threat.REDSHIFT.Cluster.13](#threatredshiftcluster13), [Threat.REDSHIFT.Cluster.14](#threatredshiftcluster14), [Threat.REDSHIFT.Cluster.25](#threatredshiftcluster25)

**Implemented by:** [Implementation.REDSHIFT.Cluster.45](#implementationredshiftcluster45), [Implementation.REDSHIFT.Cluster.46](#implementationredshiftcluster46), [Implementation.REDSHIFT.Cluster.47](#implementationredshiftcluster47), [Implementation.REDSHIFT.Cluster.48](#implementationredshiftcluster48), [ManagedControl.REDSHIFT.Cluster.10](#managedcontrolredshiftcluster10)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): You associate VPC security groups through `$.VpcSecurityGroupIds[*]` with your cluster in a VPC (the default VPC security group if you specify none), where they control client connections on the cluster port and outbound connections through the VPC, and with each Redshift-managed VPC endpoint for the cluster, where they control inbound traffic. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your cluster.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateCluster` | `$.VpcSecurityGroupIds[*]` |
| `redshift:CreateEndpointAccess` | `$.VpcSecurityGroupIds[*]` |
| `redshift:ModifyCluster` | `$.VpcSecurityGroupIds[*]` |
| `redshift:ModifyEndpointAccess` | `$.VpcSecurityGroupIds[*]` |
| `redshift:RestoreFromClusterSnapshot` | `$.VpcSecurityGroupIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusters` | `$.ClusterIdentifier` |
| `redshift:DescribeEndpointAccess` | `$.ClusterIdentifier`, `$.EndpointName` |

### Mitigation.REDSHIFT.ClusterParameterGroup.1

An Amazon Redshift cluster parameter group should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.ClusterParameterGroup.1](#threatredshiftclusterparametergroup1)

**Implemented by:** [Implementation.REDSHIFT.ClusterParameterGroup.1](#implementationredshiftclusterparametergroup1), [Implementation.REDSHIFT.ClusterParameterGroup.2](#implementationredshiftclusterparametergroup2), [Implementation.REDSHIFT.ClusterParameterGroup.3](#implementationredshiftclusterparametergroup3), [ManagedControl.REDSHIFT.ClusterParameterGroup.1](#managedcontrolredshiftclusterparametergroup1)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a cluster parameter group through the `$.Tags[*].Key` tag keys of a list of key/value pairs on `CreateClusterParameterGroup` or later through `CreateTags`, separately from its associated clusters. Owner and purpose tags help track ownership and the business function each cluster parameter group supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateClusterParameterGroup` | `$.Tags[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusterParameterGroups` | `$.ParameterGroupName` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.ClusterSnapshot.1

IAM principals should be restricted to accessing only trusted Amazon Redshift cluster snapshot resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.REDSHIFT.ClusterSnapshot.2](#threatredshiftclustersnapshot2)

**Implemented by:** [Implementation.REDSHIFT.ClusterSnapshot.1](#implementationredshiftclustersnapshot1), [Implementation.REDSHIFT.ClusterSnapshot.2](#implementationredshiftclustersnapshot2)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A snapshot access authorization on a manual Amazon Redshift cluster snapshot in another account can grant your principals access to restore it. A `RestoreFromClusterSnapshot` call that names such a snapshot creates a new cluster in your account. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.REDSHIFT.ClusterSnapshot.2

An Amazon Redshift cluster snapshot should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.REDSHIFT.ClusterSnapshot.3](#threatredshiftclustersnapshot3)

**Implemented by:** [Implementation.REDSHIFT.ClusterSnapshot.3](#implementationredshiftclustersnapshot3), [Implementation.REDSHIFT.ClusterSnapshot.4](#implementationredshiftclustersnapshot4), [Implementation.REDSHIFT.ClusterSnapshot.5](#implementationredshiftclustersnapshot5)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): A manual Amazon Redshift cluster snapshot supports snapshot sharing that specifies which other AWS accounts can describe and restore it. The identity perimeter helps restrict access to your cluster snapshots to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:AuthorizeSnapshotAccess` | `$.AccountWithRestoreAccess` |
| `redshift:RevokeSnapshotAccess` | `$.AccountWithRestoreAccess` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusterSnapshots` | `$.SnapshotArn`, `$.SnapshotIdentifier` |

### Mitigation.REDSHIFT.ClusterSnapshot.3

An Amazon Redshift cluster snapshot should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.ClusterSnapshot.1](#threatredshiftclustersnapshot1)

**Implemented by:** [Implementation.REDSHIFT.ClusterSnapshot.6](#implementationredshiftclustersnapshot6), [Implementation.REDSHIFT.ClusterSnapshot.7](#implementationredshiftclustersnapshot7), [Implementation.REDSHIFT.ClusterSnapshot.8](#implementationredshiftclustersnapshot8), [Implementation.REDSHIFT.ClusterSnapshot.9](#implementationredshiftclustersnapshot9)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a manual cluster snapshot at creation with `$.Tags[*].Key`, the tag keys of a list of key-value pairs, on `CreateClusterSnapshot`, or an existing cluster snapshot by calling `CreateTags`. Owner and purpose tags help track ownership and the business function each cluster snapshot supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateClusterSnapshot` | `$.Tags[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusterSnapshots` | `$.SnapshotIdentifier` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.ClusterSubnetGroup.1

An Amazon Redshift cluster subnet group should include subnets in more than one Availability Zone

**Goal:** [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)

**Addresses:** [Threat.REDSHIFT.ClusterSubnetGroup.2](#threatredshiftclustersubnetgroup2)

**Implemented by:** [Implementation.REDSHIFT.ClusterSubnetGroup.1](#implementationredshiftclustersubnetgroup1), [Implementation.REDSHIFT.ClusterSubnetGroup.2](#implementationredshiftclustersubnetgroup2), [Implementation.REDSHIFT.ClusterSubnetGroup.3](#implementationredshiftclustersubnetgroup3), [ManagedControl.REDSHIFT.ClusterSubnetGroup.1](#managedcontrolredshiftclustersubnetgroup1)

**Scoping** (for [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment)): Amazon Redshift places your cluster in a subnet from the cluster subnet group's `$.SubnetIds[*]` list. Including subnets in more than one Availability Zone, at least three for a Multi-AZ deployment, lets you use cluster relocation and Multi-AZ deployments, which help keep your clusters available when one zone is disrupted.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateClusterSubnetGroup` | `$.SubnetIds[*]` |
| `redshift:ModifyClusterSubnetGroup` | `$.SubnetIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusterSubnetGroups` | `$.ClusterSubnetGroupName` |

### Mitigation.REDSHIFT.ClusterSubnetGroup.2

An Amazon Redshift cluster subnet group should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.ClusterSubnetGroup.1](#threatredshiftclustersubnetgroup1)

**Implemented by:** [Implementation.REDSHIFT.ClusterSubnetGroup.4](#implementationredshiftclustersubnetgroup4), [Implementation.REDSHIFT.ClusterSubnetGroup.5](#implementationredshiftclustersubnetgroup5), [Implementation.REDSHIFT.ClusterSubnetGroup.6](#implementationredshiftclustersubnetgroup6)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your cluster subnet group with `$.Tags[*].Key`, the tag keys of a list of key/value pairs, through `CreateClusterSubnetGroup` at creation or `CreateTags` afterward. Owner and purpose tags help track ownership and the business function each cluster subnet group supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateClusterSubnetGroup` | `$.Tags[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeClusterSubnetGroups` | `$.ClusterSubnetGroupName` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.DataShare.1

IAM principals should be restricted to accessing only trusted Amazon Redshift datashare resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.REDSHIFT.DataShare.1](#threatredshiftdatashare1)

**Implemented by:** [Implementation.REDSHIFT.DataShare.1](#implementationredshiftdatashare1), [Implementation.REDSHIFT.DataShare.2](#implementationredshiftdatashare2)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A producer authorization on an Amazon Redshift datashare in another account can grant your principals access to associate that datashare for reads or writes. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.REDSHIFT.DataShare.2

An Amazon Redshift datashare should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.REDSHIFT.DataShare.2](#threatredshiftdatashare2)

**Implemented by:** [Implementation.REDSHIFT.DataShare.3](#implementationredshiftdatashare3), [Implementation.REDSHIFT.DataShare.4](#implementationredshiftdatashare4), [Implementation.REDSHIFT.DataShare.5](#implementationredshiftdatashare5)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An Amazon Redshift datashare supports consumer authorization that can extend it to other AWS accounts, directly or through AWS Data Exchange. Restricting which consumers you authorize helps limit access to your datashares to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:AuthorizeDataShare` | `$.ConsumerIdentifier` |
| `redshift:DeauthorizeDataShare` | `$.ConsumerIdentifier` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeDataShares` | `$.DataShareArn` |
| `redshift:DescribeDataSharesForProducer` | `$.ProducerArn` |

### Mitigation.REDSHIFT.EventSubscription.1

An Amazon Redshift event subscription should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.EventSubscription.1](#threatredshifteventsubscription1)

**Implemented by:** [Implementation.REDSHIFT.EventSubscription.1](#implementationredshifteventsubscription1), [Implementation.REDSHIFT.EventSubscription.2](#implementationredshifteventsubscription2), [Implementation.REDSHIFT.EventSubscription.3](#implementationredshifteventsubscription3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Redshift event subscription by passing `$.Tags[*].Key`, the tag keys of a list of key-value pairs, to `CreateEventSubscription`, or later to `CreateTags`. Owner and purpose tags help track ownership and the business function each event subscription supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateEventSubscription` | `$.Tags[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeEventSubscriptions` | `$.SubscriptionName` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.HsmClientCertificate.1

An Amazon Redshift HSM client certificate should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.HsmClientCertificate.1](#threatredshifthsmclientcertificate1)

**Implemented by:** [Implementation.REDSHIFT.HsmClientCertificate.1](#implementationredshifthsmclientcertificate1), [Implementation.REDSHIFT.HsmClientCertificate.2](#implementationredshifthsmclientcertificate2)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your HSM client certificate through the `$.Tags[*].Key` request parameter, the tag keys of a list of key-value pairs, on `CreateHsmClientCertificate` or afterward on `CreateTags`. Owner and purpose tags help track ownership and the business function each HSM client certificate supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateHsmClientCertificate` | `$.Tags[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeHsmClientCertificates` | `$.HsmClientCertificateIdentifier` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.HsmConfiguration.1

An Amazon Redshift HSM configuration should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.HsmConfiguration.1](#threatredshifthsmconfiguration1)

**Implemented by:** [Implementation.REDSHIFT.HsmConfiguration.1](#implementationredshifthsmconfiguration1), [Implementation.REDSHIFT.HsmConfiguration.2](#implementationredshifthsmconfiguration2)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an HSM configuration through `$.Tags[*].Key`, the tag keys of a list of key/value pairs, on `CreateHsmConfiguration`, or later by calling `CreateTags` with its ARN. Owner and purpose tags help track ownership and the business function each HSM configuration supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateHsmConfiguration` | `$.Tags[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeHsmConfigurations` | `$.HsmConfigurationIdentifier` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.Integration.1

An Amazon Redshift integration should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.REDSHIFT.Integration.1](#threatredshiftintegration1), [Threat.REDSHIFT.Integration.3](#threatredshiftintegration3)

**Implemented by:** [Implementation.REDSHIFT.Integration.1](#implementationredshiftintegration1), [Implementation.REDSHIFT.Integration.2](#implementationredshiftintegration2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): Your Amazon Redshift integration from an Amazon DynamoDB table is encrypted with the default AWS owned key unless the `$.KMSKeyId` request parameter on `CreateIntegration` specifies a customer managed key. You can set that key only when you create the integration, and you cannot set a key for an S3 event integration. A customer managed key gives you control over the key's lifecycle and lets you audit how Amazon Redshift uses it.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateIntegration` | `$.KMSKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeIntegrations` | `$.IntegrationArn` |

### Mitigation.REDSHIFT.Integration.2

An Amazon Redshift integration should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.Integration.2](#threatredshiftintegration2)

**Implemented by:** [Implementation.REDSHIFT.Integration.3](#implementationredshiftintegration3), [Implementation.REDSHIFT.Integration.4](#implementationredshiftintegration4), [Implementation.REDSHIFT.Integration.5](#implementationredshiftintegration5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You can tag an Amazon Redshift integration through the `CreateIntegration` request parameter `$.TagList[*].Key`, the tag keys of a list of key-value pairs, or later through `CreateTags`. Owner and purpose tags help track ownership and the business function each integration supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateIntegration` | `$.TagList[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeIntegrations` | `$.IntegrationArn` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.Namespace.1

IAM principals should be restricted to accessing only trusted Amazon Redshift namespace resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.REDSHIFT.Namespace.1](#threatredshiftnamespace1)

**Implemented by:** [Implementation.REDSHIFT.Namespace.1](#implementationredshiftnamespace1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on an Amazon Redshift namespace in another account can grant your principals access to create zero-ETL integrations into that namespace. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.REDSHIFT.Namespace.2

An Amazon Redshift namespace should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.REDSHIFT.Namespace.2](#threatredshiftnamespace2)

**Implemented by:** [Implementation.REDSHIFT.Namespace.2](#implementationredshiftnamespace2), [Implementation.REDSHIFT.Namespace.3](#implementationredshiftnamespace3), [Implementation.REDSHIFT.Namespace.4](#implementationredshiftnamespace4), [Implementation.REDSHIFT.Namespace.5](#implementationredshiftnamespace5)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An Amazon Redshift namespace supports a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your namespaces to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:DeregisterNamespace` | `$.ConsumerIdentifiers[*]` |
| `redshift:PutResourcePolicy` | `$.Policy` |
| `redshift:RegisterNamespace` | `$.ConsumerIdentifiers[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:GetResourcePolicy` | `$.ResourceArn` |

### Mitigation.REDSHIFT.Namespace.3

An Amazon Redshift namespace should be accessed by an AWS service principal only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.REDSHIFT.Namespace.3](#threatredshiftnamespace3)

**Implemented by:** [Implementation.REDSHIFT.Namespace.6](#implementationredshiftnamespace6), [Implementation.REDSHIFT.Namespace.7](#implementationredshiftnamespace7)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your namespace can grant an AWS service principal the `redshift:AuthorizeInboundIntegration` action. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:PutResourcePolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:GetResourcePolicy` | `$.ResourceArn` |

### Mitigation.REDSHIFT.Qev2IdcApplication.1

An Amazon Redshift QEV2 IdC application should be configured only with trusted IAM Identity Center instances

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.REDSHIFT.Qev2IdcApplication.2](#threatredshiftqev2idcapplication2)

**Implemented by:** [Implementation.REDSHIFT.Qev2IdcApplication.1](#implementationredshiftqev2idcapplication1), [Implementation.REDSHIFT.Qev2IdcApplication.2](#implementationredshiftqev2idcapplication2)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An Amazon Redshift QEV2 IdC application lets your users sign in to query editor v2 through the IAM Identity Center instance named in the `$.IdcInstanceArn` request parameter. Configuring only trusted IAM Identity Center instances helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateQev2IdcApplication` | `$.IdcInstanceArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeQev2IdcApplications` | `$.Qev2IdcApplicationArn` |

### Mitigation.REDSHIFT.Qev2IdcApplication.2

An Amazon Redshift QEV2 IdC application should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.Qev2IdcApplication.1](#threatredshiftqev2idcapplication1)

**Implemented by:** [Implementation.REDSHIFT.Qev2IdcApplication.3](#implementationredshiftqev2idcapplication3), [Implementation.REDSHIFT.Qev2IdcApplication.4](#implementationredshiftqev2idcapplication4), [Implementation.REDSHIFT.Qev2IdcApplication.5](#implementationredshiftqev2idcapplication5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your Amazon Redshift QEV2 IdC application at creation by calling `CreateQev2IdcApplication` with `$.Tags[*].Key`, the tag keys of a list of key-value pairs. Owner and purpose tags help track ownership and the business function each QEV2 IdC application supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateQev2IdcApplication` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeQev2IdcApplications` | `$.Qev2IdcApplicationArn` |

### Mitigation.REDSHIFT.RedshiftIdcApplication.1

An Amazon Redshift IAM Identity Center application's IAM role should be assumed only by Amazon Redshift and Amazon Redshift Serverless acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.REDSHIFT.RedshiftIdcApplication.4](#threatredshiftredshiftidcapplication4)

**Implemented by:** [Implementation.REDSHIFT.RedshiftIdcApplication.1](#implementationredshiftredshiftidcapplication1), [Implementation.REDSHIFT.RedshiftIdcApplication.2](#implementationredshiftredshiftidcapplication2), [Implementation.REDSHIFT.RedshiftIdcApplication.3](#implementationredshiftredshiftidcapplication3), [Implementation.REDSHIFT.RedshiftIdcApplication.4](#implementationredshiftredshiftidcapplication4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): Your IAM Identity Center application's IAM role is bound through the `$.IamRoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon Redshift and Amazon Redshift Serverless, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateRedshiftIdcApplication` | `$.IamRoleArn` |
| `redshift:ModifyRedshiftIdcApplication` | `$.IamRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeRedshiftIdcApplications` | `$.RedshiftIdcApplicationArn` |

### Mitigation.REDSHIFT.RedshiftIdcApplication.2

An Amazon Redshift IAM Identity Center application should be configured only with trusted IAM Identity Center instances and token issuers

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.REDSHIFT.RedshiftIdcApplication.2](#threatredshiftredshiftidcapplication2), [Threat.REDSHIFT.RedshiftIdcApplication.3](#threatredshiftredshiftidcapplication3)

**Implemented by:** [Implementation.REDSHIFT.RedshiftIdcApplication.5](#implementationredshiftredshiftidcapplication5), [Implementation.REDSHIFT.RedshiftIdcApplication.6](#implementationredshiftredshiftidcapplication6)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An Amazon Redshift IAM Identity Center application lets users sign in to your linked data warehouses through the IAM Identity Center instance in `$.IdcInstanceArn` and the token issuers in `$.AuthorizedTokenIssuerList[*].TrustedTokenIssuerArn`. Configuring only trusted IAM Identity Center instances and token issuers helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateRedshiftIdcApplication` | `$.AuthorizedTokenIssuerList[*].AuthorizedAudiencesList[*]`, `$.AuthorizedTokenIssuerList[*].TrustedTokenIssuerArn`, `$.IdcInstanceArn` |
| `redshift:ModifyRedshiftIdcApplication` | `$.AuthorizedTokenIssuerList[*].AuthorizedAudiencesList[*]`, `$.AuthorizedTokenIssuerList[*].TrustedTokenIssuerArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeRedshiftIdcApplications` | `$.RedshiftIdcApplicationArn` |

### Mitigation.REDSHIFT.RedshiftIdcApplication.3

An Amazon Redshift IAM Identity Center application should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.RedshiftIdcApplication.1](#threatredshiftredshiftidcapplication1)

**Implemented by:** [Implementation.REDSHIFT.RedshiftIdcApplication.7](#implementationredshiftredshiftidcapplication7), [Implementation.REDSHIFT.RedshiftIdcApplication.8](#implementationredshiftredshiftidcapplication8), [Implementation.REDSHIFT.RedshiftIdcApplication.9](#implementationredshiftredshiftidcapplication9)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Redshift IAM Identity Center application through the `CreateRedshiftIdcApplication` request parameter `$.Tags[*].Key`, which carries the tag keys of a list of key-value pairs. Owner and purpose tags help track ownership and the business function each Amazon Redshift IAM Identity Center application supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateRedshiftIdcApplication` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeRedshiftIdcApplications` | `$.RedshiftIdcApplicationArn` |

### Mitigation.REDSHIFT.ScheduledAction.1

An Amazon Redshift scheduled action's service role should be assumed only by Amazon Redshift acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.REDSHIFT.ScheduledAction.1](#threatredshiftscheduledaction1)

**Implemented by:** [Implementation.REDSHIFT.ScheduledAction.1](#implementationredshiftscheduledaction1), [Implementation.REDSHIFT.ScheduledAction.2](#implementationredshiftscheduledaction2), [Implementation.REDSHIFT.ScheduledAction.3](#implementationredshiftscheduledaction3), [Implementation.REDSHIFT.ScheduledAction.4](#implementationredshiftscheduledaction4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): Your scheduled action binds its service role through the `$.IamRole` request parameter, and that role's trust policy specifies which principals can assume it. Allowing only Amazon Redshift, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateScheduledAction` | `$.IamRole` |
| `redshift:ModifyScheduledAction` | `$.IamRole` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeScheduledActions` | `$.Filters[*].Name`, `$.Filters[*].Values[*]`, `$.ScheduledActionName` |

### Mitigation.REDSHIFT.SnapshotCopyGrant.1

An Amazon Redshift snapshot copy grant's copied snapshot should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.REDSHIFT.SnapshotCopyGrant.1](#threatredshiftsnapshotcopygrant1), [Threat.REDSHIFT.SnapshotCopyGrant.3](#threatredshiftsnapshotcopygrant3)

**Implemented by:** [Implementation.REDSHIFT.SnapshotCopyGrant.1](#implementationredshiftsnapshotcopygrant1), [Implementation.REDSHIFT.SnapshotCopyGrant.2](#implementationredshiftsnapshotcopygrant2)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): A snapshot copy grant lets Amazon Redshift encrypt your provisioned cluster's copied snapshots with a symmetric AWS KMS key in the destination AWS Region. If you name no key in the `$.KmsKeyId` request parameter, the grant uses the default key. Encrypting your copied snapshots with a customer managed key gives you control over the key's lifecycle and lets you audit its use.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateSnapshotCopyGrant` | `$.KmsKeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeSnapshotCopyGrants` | `$.SnapshotCopyGrantName` |

### Mitigation.REDSHIFT.SnapshotCopyGrant.2

An Amazon Redshift snapshot copy grant should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.SnapshotCopyGrant.2](#threatredshiftsnapshotcopygrant2)

**Implemented by:** [Implementation.REDSHIFT.SnapshotCopyGrant.3](#implementationredshiftsnapshotcopygrant3), [Implementation.REDSHIFT.SnapshotCopyGrant.4](#implementationredshiftsnapshotcopygrant4), [Implementation.REDSHIFT.SnapshotCopyGrant.5](#implementationredshiftsnapshotcopygrant5)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon Redshift snapshot copy grant through `$.Tags[*].Key`, the tag keys of a list of key-value pairs, on `CreateSnapshotCopyGrant` or afterward on `CreateTags`. Owner and purpose tags help track ownership and the business function each snapshot copy grant supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateSnapshotCopyGrant` | `$.Tags[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeSnapshotCopyGrants` | `$.SnapshotCopyGrantName` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.SnapshotSchedule.1

An Amazon Redshift snapshot schedule should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.SnapshotSchedule.1](#threatredshiftsnapshotschedule1)

**Implemented by:** [Implementation.REDSHIFT.SnapshotSchedule.1](#implementationredshiftsnapshotschedule1), [Implementation.REDSHIFT.SnapshotSchedule.2](#implementationredshiftsnapshotschedule2), [Implementation.REDSHIFT.SnapshotSchedule.3](#implementationredshiftsnapshotschedule3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a snapshot schedule through the `$.Tags[*].Key` tag keys of a list of key-value pairs on `CreateSnapshotSchedule`, or later by calling `CreateTags` on the schedule's ARN. Owner and purpose tags help track ownership and the business function each snapshot schedule supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateSnapshotSchedule` | `$.Tags[*].Key` |
| `redshift:CreateTags` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeSnapshotSchedules` | `$.ScheduleIdentifier` |
| `redshift:DescribeTags` | `$.ResourceName` |

### Mitigation.REDSHIFT.UsageLimit.1

An Amazon Redshift usage limit should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.REDSHIFT.UsageLimit.2](#threatredshiftusagelimit2)

**Implemented by:** [Implementation.REDSHIFT.UsageLimit.1](#implementationredshiftusagelimit1), [Implementation.REDSHIFT.UsageLimit.2](#implementationredshiftusagelimit2), [Implementation.REDSHIFT.UsageLimit.3](#implementationredshiftusagelimit3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a usage limit by calling `CreateUsageLimit` or `CreateTags` with `$.Tags[*].Key`, the tag keys of a list of key-value pairs separate from its cluster's tags. Owner and purpose tags help track ownership and the business function each usage limit supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateTags` | `$.Tags[*].Key` |
| `redshift:CreateUsageLimit` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeTags` | `$.ResourceName` |
| `redshift:DescribeUsageLimits` | `$.UsageLimitId` |

### Mitigation.REDSHIFT.UsageLimit.2

An Amazon Redshift usage limit should have the emit-metric breach action enabled to collect detailed CloudWatch metrics

**Goal:** [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)

**Addresses:** [Threat.REDSHIFT.UsageLimit.1](#threatredshiftusagelimit1), [Threat.REDSHIFT.UsageLimit.3](#threatredshiftusagelimit3)

**Implemented by:** [Implementation.REDSHIFT.UsageLimit.4](#implementationredshiftusagelimit4), [Implementation.REDSHIFT.UsageLimit.5](#implementationredshiftusagelimit5), [Implementation.REDSHIFT.UsageLimit.6](#implementationredshiftusagelimit6)

**Scoping** (for [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)): The emit-metric breach action, set through the `$.BreachAction` request parameter, adds `UsageLimitAvailable` and `UsageLimitConsumed` CloudWatch metrics for your Amazon Redshift usage limit. Collecting those metrics improves security visibility by providing finer-grained data for anomaly detection and incident response.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `redshift:CreateUsageLimit` | `$.BreachAction` |
| `redshift:ModifyUsageLimit` | `$.BreachAction` |

**Verify via**

| Operation | Parameters |
|---|---|
| `redshift:DescribeUsageLimits` | `$.UsageLimitId` |

---

## Implementations

### Implementation.REDSHIFT.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.1](#mitigationredshift1)

**Scoping** (for [Mitigation.REDSHIFT.1](#mitigationredshift1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon Redshift API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to Amazon Redshift resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.REDSHIFT.2

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.2](#mitigationredshift2)

**Scoping** (for [Mitigation.REDSHIFT.2](#mitigationredshift2)): This implementation guidance recommends governing Amazon Redshift API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon Redshift API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.REDSHIFT.AuthenticationProfile.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeAuthenticationProfiles`; check `$.AuthenticationProfiles[*].AuthenticationProfileName`, `$.AuthenticationProfiles[*].AuthenticationProfileContent`

**Implements:** [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1)

**Scoping** (for [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1)): This implementation guidance recommends reading `$.AuthenticationProfiles[*].AuthenticationProfileContent`, the stored driver connection options whose credentials provider plugin and identity provider settings designate the identity provider your users authenticate with to connect to Amazon Redshift. Flagging an authentication profile whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access.

### Implementation.REDSHIFT.Cluster.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.LoggingProperties.LogDestinationType`, `$.LoggingProperties.LogExports[*]`

**Implements:** [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1)): This implementation guidance recommends validating that `$.LoggingProperties.LogDestinationType`, the audit log destination, is `cloudwatch` and that `$.LoggingProperties.LogExports[*]`, the exported audit log types, includes `connectionlog`, `userlog`, and `useractivitylog` before provisioning. That check helps prevent an Amazon Redshift cluster from being provisioned without configured connection, user, and user activity logging to CloudWatch Logs, for reviewing authentication attempts, database user changes, and queries.

### Implementation.REDSHIFT.Cluster.2

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::ClusterParameterGroup`: `$.Parameters[*].ParameterName`, `$.Parameters[*].ParameterValue`

**Implements:** [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1), [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1)): This implementation guidance recommends validating that `$.Parameters[*].ParameterName` and `$.Parameters[*].ParameterValue`, a cluster parameter group's parameter names and values, include `enable_user_activity_logging` set to `true` before provisioning. That check helps prevent an Amazon Redshift cluster parameter group from being provisioned without `enable_user_activity_logging` set to `true`, which leaves the user activity log unrecorded.

**Scoping** (for [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15)): This implementation guidance recommends validating that `$.Parameters[*].ParameterName`, the parameter name, and `$.Parameters[*].ParameterValue`, its value, set `require_ssl` to `true` before provisioning an Amazon Redshift cluster parameter group. This check helps prevent an Amazon Redshift cluster parameter group from being provisioned without `require_ssl` set to `true`, which can leave SQL client connections to the associated cluster unencrypted.

### Implementation.REDSHIFT.Cluster.3

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`
- `redshift:CreateCluster`
- `redshift:DisableLogging`
- `redshift:EnableLogging` — `$.LogDestinationType`, `$.LogExports[*]`
- `redshift:ModifyCluster` — `$.ClusterParameterGroupName`
- `redshift:ModifyClusterParameterGroup` — `$.Parameters[*].ParameterName` = `enable_user_activity_logging`, `$.Parameters[*].ParameterValue`
- `redshift:ResetClusterParameterGroup`
- `redshift:RestoreFromClusterSnapshot`

**Implements:** [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1)): This implementation guidance recommends recording `DisableLogging`, `ResetClusterParameterGroup`, `EnableLogging` with `$.LogDestinationType` (the log destination type) and `$.LogExports[*]` (the exported log types), `ModifyCluster` with `$.ClusterParameterGroupName` (the parameter group applied to the cluster), and `ModifyClusterParameterGroup` with `$.Parameters[*].ParameterName` (the `enable_user_activity_logging` parameter) and `$.Parameters[*].ParameterValue` (its value). Recording these calls alongside `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` with `$.logGroupName` (the destination log group) helps you detect changes that disable or weaken database audit logging or erase its log records. Recording `CreateCluster` and `RestoreFromClusterSnapshot` as well lets you detect a cluster created without this logging.

### Implementation.REDSHIFT.Cluster.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].ClusterIdentifier`, `$.Clusters[*].ClusterParameterGroups[*].ParameterGroupName`, `$.Clusters[*].ClusterParameterGroups[*].ClusterParameterStatusList[*].ParameterName` = `enable_user_activity_logging`, `$.Clusters[*].ClusterParameterGroups[*].ClusterParameterStatusList[*].ParameterApplyStatus` = `in-sync`
2. Call `redshift:DescribeLoggingStatus` with `$.ClusterIdentifier`; check `$.LoggingEnabled`, `$.LogDestinationType` = `cloudwatch`, `$.LogExports[*]` = `connectionlog`, `$.LogExports[*]` = `userlog`, `$.LogExports[*]` = `useractivitylog`
3. Call `redshift:DescribeClusterParameters` with `$.ParameterGroupName`; check `$.Parameters[*].ParameterName` = `enable_user_activity_logging`, `$.Parameters[*].ParameterValue`

**Implements:** [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1)): This implementation guidance recommends reading `$.LoggingEnabled` (whether audit logging is on), `$.LogDestinationType` (the log destination), and `$.LogExports[*]` (the exported log types) from `DescribeLoggingStatus` for each cluster that `DescribeClusters` lists, plus `$.Parameters[*].ParameterValue` (the `enable_user_activity_logging` value in the parameter group that `$.Clusters[*].ClusterParameterGroups[*].ParameterGroupName` names) and `$.Clusters[*].ClusterParameterGroups[*].ClusterParameterStatusList[*].ParameterApplyStatus` (whether that value is in sync with the cluster's databases). Flagging clusters whose audit logging is off, whose log destination is not `cloudwatch`, whose exported log types omit `connectionlog`, `userlog`, or `useractivitylog`, or whose `enable_user_activity_logging` value is not `true` or is not `in-sync` helps you detect gaps in connection, user, and user activity logging to CloudWatch Logs.

### Implementation.REDSHIFT.Cluster.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.IamRoles[*]`

**Implements:** [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2)): This implementation guidance recommends validating the trust policies of `$.IamRoles[*]`, your cluster's associated IAM roles, including source conditions on service principals, before provisioning. This helps prevent the cluster from being provisioned when any trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.REDSHIFT.Cluster.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].IamRoles[*].IamRoleArn`, `$.Clusters[*].DefaultIamRoleArn`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2)): This implementation guidance recommends reading `$.Clusters[*].IamRoles[*].IamRoleArn` and `$.Clusters[*].DefaultIamRoleArn`, your cluster's associated IAM roles, then evaluating `$.Role.AssumeRolePolicyDocument`, each role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.REDSHIFT.Cluster.7

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `redshift.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Redshift cluster's associated IAM roles, `$.IamRoles[*]` and `$.AddIamRoles[*]` and `$.DefaultIamRoleArn`, to the `redshift.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon Redshift from assuming those roles on behalf of clusters outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.REDSHIFT.Cluster.8

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Redshift cluster's associated IAM roles, `$.IamRoles[*]` and `$.DefaultIamRoleArn` and `$.AddIamRoles[*]`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.REDSHIFT.Cluster.9

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.Encrypted`

**Implements:** [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3)): This implementation guidance recommends validating that `$.Encrypted`, the cluster's encryption-at-rest setting, is set to true before provisioning an Amazon Redshift cluster. This helps prevent the Amazon Redshift cluster from being provisioned without encryption at rest.

### Implementation.REDSHIFT.Cluster.10

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::Cluster`: `$.configuration.encrypted`

**Implements:** [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3)): This implementation guidance recommends flagging an Amazon Redshift cluster whose `$.configuration.encrypted`, the database encryption setting, is not true. Surfacing those clusters helps you detect where the data in your clusters and their snapshots is stored unencrypted.

### Implementation.REDSHIFT.Cluster.11

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.ClusterSubnetGroupName`

**Implements:** [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4)): This implementation guidance recommends validating `$.ClusterSubnetGroupName`, the cluster subnet group that places your cluster, by resolving each subnet's route table for a default route to an internet gateway before provisioning. Subnets carrying that route fail validation, which helps prevent an Amazon Redshift cluster from being provisioned in a public subnet. A template that omits the property fails validation too, because it names no cluster subnet group for the hook to resolve.

### Implementation.REDSHIFT.Cluster.12

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::ClusterSubnetGroup`: `$.SubnetIds[*]`

**Implements:** [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4)): This implementation guidance recommends validating `$.SubnetIds[*]`, the subnet group's subnets for your cluster nodes, by resolving each subnet's route table for a default route to an internet gateway before provisioning. Subnets carrying that route fail validation, which helps prevent an Amazon Redshift cluster from being provisioned in a public subnet.

### Implementation.REDSHIFT.Cluster.13

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].ClusterIdentifier`, `$.Clusters[*].ClusterSubnetGroupName`
2. Call `redshift:DescribeClusterSubnetGroups` with `$.ClusterSubnetGroupName`; check `$.ClusterSubnetGroups[*].Subnets[*].SubnetIdentifier`, `$.ClusterSubnetGroups[*].VpcId`
3. Call `ec2:DescribeRouteTables` with `$.Filter[*].Name` = `association.subnet-id`, `$.Filter[*].Value[*]`; check `$.routeTableSet[*].routeSet[*].gatewayId`, `$.routeTableSet[*].routeSet[*].destinationCidrBlock` = `0.0.0.0/0`, `$.routeTableSet[*].routeSet[*].destinationIpv6CidrBlock` = `::/0`
4. Call `ec2:DescribeRouteTables` with `$.Filter[*].Name` = `association.main`, `$.Filter[*].Name` = `vpc-id`, `$.Filter[*].Value[*]`; check `$.routeTableSet[*].routeSet[*].gatewayId`, `$.routeTableSet[*].routeSet[*].destinationCidrBlock` = `0.0.0.0/0`, `$.routeTableSet[*].routeSet[*].destinationIpv6CidrBlock` = `::/0`

**Implements:** [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4)): This implementation guidance recommends reading `$.ClusterSubnetGroups[*].Subnets[*].SubnetIdentifier`, the subnet group's subnets hosting the cluster, then resolving each subnet's route table, or its VPC's main route table where the subnet has no explicit association. Flagging an Amazon Redshift cluster with a subnet whose default route targets an internet gateway, read at `$.routeTableSet[*].routeSet[*].gatewayId`, helps you detect placement in a public subnet.

### Implementation.REDSHIFT.Cluster.14

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `redshift:DisableLogging` — `$.LogDestinationType` = `s3table`, `$.LogExports[*]`

**Implements:** [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5)): This implementation guidance recommends recording the `DisableLogging` calls on your Amazon Redshift cluster that turn off system table integration with Amazon S3 Tables. Recording those calls and their calling identity helps you detect a change that stops the detailed telemetry collected outside Amazon CloudWatch Metrics.

### Implementation.REDSHIFT.Cluster.15

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].LoggingPublishStatus.S3Tables.S3Tables[*]`, `$.Clusters[*].LoggingPublishStatus.S3Tables.EnabledAll`

**Implements:** [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5)): This implementation guidance recommends flagging each Amazon Redshift cluster whose `DescribeClusters` response records no entries in `$.Clusters[*].LoggingPublishStatus.S3Tables.S3Tables[*]`, the system tables published to Amazon S3 Tables, and does not report `$.Clusters[*].LoggingPublishStatus.S3Tables.EnabledAll`, the cluster's enrollment in all current and future system tables, as true. Flagging them helps you detect resources whose recorded configuration does not enable system table integration with Amazon S3 Tables.

### Implementation.REDSHIFT.Cluster.16

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.AutomatedSnapshotRetentionPeriod`

**Implements:** [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6)): This implementation guidance recommends validating that `$.AutomatedSnapshotRetentionPeriod`, the automated snapshot retention period, is set to a value from 1 to 35 days before provisioning. That check helps prevent a cluster from being provisioned with automated snapshots turned off.

### Implementation.REDSHIFT.Cluster.17

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `redshift:CreateCluster` — `$.AutomatedSnapshotRetentionPeriod`
- `redshift:ModifyCluster` — `$.AutomatedSnapshotRetentionPeriod`
- `redshift:ModifyClusterSnapshotSchedule`
- `redshift:RestoreFromClusterSnapshot` — `$.AutomatedSnapshotRetentionPeriod`

**Implements:** [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6)): This implementation guidance recommends recording `CreateCluster`, `ModifyCluster` and `RestoreFromClusterSnapshot` calls that set `$.AutomatedSnapshotRetentionPeriod`, the automated snapshot retention period, to 0 (not allowed on RG or RA3 node types) or to a lower value, and `ModifyClusterSnapshotSchedule` calls that detach or change the cluster's snapshot schedule. Recording those calls helps you detect lost or weakened backup coverage, because Amazon Redshift immediately deletes existing automated snapshots that fall outside a decreased retention period.

### Implementation.REDSHIFT.Cluster.18

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::Cluster`: `$.configuration.automatedSnapshotRetentionPeriod`

**Implements:** [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6)): This implementation guidance recommends flagging your Amazon Redshift clusters whose `$.configuration.automatedSnapshotRetentionPeriod`, the automated snapshot retention period in days, is `0`. That check addresses the mitigation by identifying Amazon Redshift clusters where Amazon Redshift is not maintaining automatic recovery points for restore.

### Implementation.REDSHIFT.Cluster.19

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeEndpointAuthorization` with `$.Grantee` = `true`; check `$.EndpointAuthorizationList[*].Grantor`, `$.EndpointAuthorizationList[*].ClusterIdentifier`, `$.EndpointAuthorizationList[*].Status`, `$.EndpointAuthorizationList[*].EndpointCount`
2. Call `redshift:DescribeDataSharesForConsumer`; check `$.DataShares[*].ProducerArn`, `$.DataShares[*].DataShareArn`, `$.DataShares[*].DataShareAssociations[*].ConsumerIdentifier`, `$.DataShares[*].DataShareAssociations[*].Status`
3. Call `redshift:DescribeClusterSnapshots` with `$.OwnerAccount`; check `$.Snapshots[*].OwnerAccount`, `$.Snapshots[*].SnapshotArn`, `$.Snapshots[*].SnapshotIdentifier`

**Implements:** [Mitigation.REDSHIFT.Cluster.7](#mitigationredshiftcluster7)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.7](#mitigationredshiftcluster7)): This implementation guidance recommends periodically flagging Amazon Redshift clusters, datashares, and snapshots that accounts outside your organization share with you. The rule compares `$.EndpointAuthorizationList[*].Grantor`, the cluster owner account, `$.DataShares[*].ProducerArn`, the producer namespace, and `$.Snapshots[*].OwnerAccount`, the snapshot owner account, with your trusted accounts. Flagging these shares helps you detect resources outside your organization that your identities may be able to access, so you can review them.

**Data perimeter:** Monitoring the Amazon Redshift resources shared with your accounts supports a resource perimeter in which your identities can access only trusted resources. Call `DescribeEndpointAuthorization` with `$.Grantee` set to `true` to list the endpoint authorizations other accounts have granted to your account. Use `DescribeDataSharesForConsumer` to list the datashares shared with you. `DescribeClusterSnapshots` returns the snapshots that your account owns unless `$.OwnerAccount` names another account, so the rule calls it once for each account whose shared snapshots it lists. When a share comes from an account outside your organization, you can remediate it with responsive controls of your choice.
- [DescribeEndpointAuthorization API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_DescribeEndpointAuthorization.html)
- [EndpointAuthorization data type](https://docs.aws.amazon.com/redshift/latest/APIReference/API_EndpointAuthorization.html)
- [DescribeDataSharesForConsumer API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_DescribeDataSharesForConsumer.html)
- [DataShare data type](https://docs.aws.amazon.com/redshift/latest/APIReference/API_DataShare.html)
- [DescribeClusterSnapshots API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_DescribeClusterSnapshots.html)
- [Snapshot data type](https://docs.aws.amazon.com/redshift/latest/APIReference/API_Snapshot.html)

### Implementation.REDSHIFT.Cluster.20

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.Cluster.7](#mitigationredshiftcluster7)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.7](#mitigationredshiftcluster7)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Redshift API calls. As a result, your identities are restricted from accessing clusters outside your organization, except through JDBC or ODBC sessions that the cluster's database authorizes.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.REDSHIFT.Cluster.21

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `backup:DeleteBackupPlan` — `$.BackupPlanId`
- `backup:DeleteBackupSelection` — `$.BackupPlanId`, `$.SelectionId`
- `backup:DeleteRecoveryPoint` — `$.RecoveryPointArn`
- `backup:StopBackupJob`
- `backup:UpdateBackupPlan` — `$.BackupPlanId`
- `backup:UpdateRecoveryPointLifecycle` — `$.Lifecycle.DeleteAfterDays`, `$.RecoveryPointArn`
- `backup:UpdateRegionSettings` — `$.ResourceTypeOptInPreference{key}`
- `redshift:CreateTags` — `$.ResourceName`, `$.Tags[*].Key`
- `redshift:DeleteTags` — `$.ResourceName`, `$.TagKeys[*]`

**Implements:** [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8)): This implementation guidance recommends recording the AWS Backup `DeleteBackupPlan`, `DeleteBackupSelection`, `DeleteRecoveryPoint`, `StopBackupJob`, `UpdateBackupPlan`, `UpdateRecoveryPointLifecycle`, and `UpdateRegionSettings` calls, and Amazon Redshift `CreateTags` and `DeleteTags` calls. Recording these calls helps you detect deleted plans, selections, or recovery points, attempted stops of in-progress backup jobs, shortened retention, or a service opt-out or tag change that removes coverage for your cluster.

### Implementation.REDSHIFT.Cluster.22

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].ClusterIdentifier`, `$.Clusters[*].Tags[*].Key`, `$.Clusters[*].Tags[*].Value`
2. Call `backup:ListBackupPlans`; check `$.BackupPlansList[*].BackupPlanId`
3. Call `backup:ListBackupSelections` with `$.BackupPlanId`; check `$.BackupSelectionsList[*].SelectionId`
4. Call `backup:GetBackupSelection` with `$.BackupPlanId`, `$.SelectionId`; check `$.BackupSelection.Resources[*]`, `$.BackupSelection.NotResources[*]`, `$.BackupSelection.ListOfTags[*]`, `$.BackupSelection.Conditions`

**Implements:** [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8)): This implementation guidance recommends comparing your Amazon Redshift clusters against each backup selection's `$.BackupSelection.Resources[*]` (resource ARN patterns), `$.BackupSelection.NotResources[*]` (excluded ARN patterns), `$.BackupSelection.ListOfTags[*]` (tag inclusion conditions), and `$.BackupSelection.Conditions` (tag refinement conditions). Flagging any Amazon Redshift cluster that no selection covers helps you detect databases left without a centrally governed recovery point.

### Implementation.REDSHIFT.Cluster.23

*Declarative policy — Preventive*

Governs the `BACKUP_POLICY` declarative policy attributes below.

- `$.plans.redshift_backup_plan.selections.resources.redshift_clusters.not_resource_types`
- `$.plans.redshift_backup_plan.selections.resources.redshift_clusters.resource_types`

**Implements:** [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8)): This implementation guidance recommends an AWS Organizations backup policy that declares `$.plans.redshift_backup_plan.selections.resources.redshift_clusters.resource_types`, the list of resource types a backup plan protects, and `$.plans.redshift_backup_plan.selections.resources.redshift_clusters.not_resource_types`, the resource types it excludes. Listing the Amazon Redshift cluster resource type without excluding it assigns matching resources to the plan for scheduled, centrally governed recovery points.

### Implementation.REDSHIFT.Cluster.24

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.MultiAZ`

**Implements:** [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9)): This implementation guidance recommends validating before provisioning that `$.MultiAZ`, the cluster's Multi-AZ deployment setting, is present and set to `true`. This helps prevent an Amazon Redshift cluster with its compute pinned to one Availability Zone from being provisioned.

### Implementation.REDSHIFT.Cluster.25

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::Cluster`: `$.configuration.clusterIdentifier`

**Implements:** [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9)): This implementation guidance recommends resolving `$.configuration.clusterIdentifier`, the cluster identifier, through `DescribeClusters` to `$.Clusters[*].MultiAZ`, its Multi-AZ setting. Flagging clusters with Multi-AZ deployment turned off helps you detect compute confined to a single Availability Zone.

### Implementation.REDSHIFT.Cluster.26

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.KmsKeyId`, `$.MasterPasswordSecretKmsKeyId`, `$.ManageMasterPassword`

**Implements:** [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10)): This implementation guidance recommends validating `$.KmsKeyId`, the key that encrypts the data in your cluster, `$.MasterPasswordSecretKmsKeyId`, the key that encrypts your cluster's admin credentials secret, and `$.ManageMasterPassword` set to true before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon Redshift cluster from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.REDSHIFT.Cluster.27

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].KmsKeyId`, `$.Clusters[*].MasterPasswordSecretArn`, `$.Clusters[*].MasterPasswordSecretKmsKeyId`, `$.Clusters[*].LoggingPublishStatus.S3Tables.S3TableNamespace`, `$.Clusters[*].LoggingPublishStatus.S3Tables.S3Tables[*]`
2. Call `s3tables:ListTableBuckets` with `$.prefix`; check `$.tableBuckets[*].name`, `$.tableBuckets[*].arn`
3. Call `s3tables:GetTableEncryption` with `$.tableBucketARN`, `$.namespace`, `$.name`; check `$.encryptionConfiguration.sseAlgorithm`, `$.encryptionConfiguration.kmsKeyArn`
4. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10)): This implementation guidance recommends reading `$.Clusters[*].KmsKeyId`, the key that encrypts the data in your cluster, `$.Clusters[*].MasterPasswordSecretKmsKeyId`, the key that encrypts your cluster's admin credentials secret, and `$.encryptionConfiguration.kmsKeyArn`, the key that encrypts your cluster's system table data in the S3 tables that receive it, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for each key. Flagging Amazon Redshift clusters whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.REDSHIFT.Cluster.28

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3tables:CreateTableBucket`, `s3tables:PutTableBucketEncryption` | `arn:aws:s3tables:*:*:bucket/aws-redshift` | `s3tables:KMSKeyArn` |
| `secretsmanager:CreateSecret` | `arn:aws:secretsmanager:*:*:secret:redshift!*` | `secretsmanager:KmsKeyArn` |
| `secretsmanager:UpdateSecret` | `arn:aws:secretsmanager:*:*:secret:redshift!*` | `secretsmanager:KmsKeyArn` |

**Implements:** [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10)): This implementation guidance recommends applying the `secretsmanager:KmsKeyArn` and `s3tables:KMSKeyArn` condition keys in a service control policy (SCP) to govern `secretsmanager:CreateSecret`, `secretsmanager:UpdateSecret`, `s3tables:CreateTableBucket`, and `s3tables:PutTableBucketEncryption`. These conditions help prevent creating or modifying an Amazon Redshift cluster's admin credentials secret or system table S3 table bucket without an approved customer managed key. No condition key in the policy governs `$.KmsKeyId`, the key that encrypts the data in the cluster.

**Reference:** For SSE-KMS, `s3tables:CreateTableBucket` and `s3tables:PutTableBucketEncryption` requests can use only customer managed keys, because S3 Tables doesn't support AWS managed keys. The `s3tables:KMSKeyArn` condition adds a restriction to the customer managed key ARNs you approve. It also restricts table bucket configurations that use Amazon S3 managed keys (SSE-S3), which carry no key ARN.

### Implementation.REDSHIFT.Cluster.29

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].ClusterIdentifier`, `$.Clusters[*].DBName`, `$.Clusters[*].NodeType`
2. Call `redshift-data:ExecuteStatement` with `$.ClusterIdentifier`, `$.Database`, `$.DbUser`, `$.Sql`; check `$.Id`
3. Call `redshift-data:GetStatementResult` with `$.Id`; check `$.Records[*][*].stringValue`, `$.Records[*][*].booleanValue`

**Implements:** [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11)): This implementation guidance recommends flagging an RG or RA3 cluster whose `$.Records[*][*].stringValue`, the identity provider types in its `SVV_IDENTITY_PROVIDERS` view, includes no enabled `awsidc` provider. Flagging these clusters helps you detect where database users can sign in with database passwords rather than with IAM Identity Center identities.

### Implementation.REDSHIFT.Cluster.30

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.DestinationRegion`

**Implements:** [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12)): This implementation guidance recommends validating, before provisioning, that `$.DestinationRegion`, the cluster's cross-Region snapshot copy destination, names an AWS Region other than the stack's own. This helps address the mitigation by preventing the Amazon Redshift cluster from being provisioned without a replica in another AWS Region.

### Implementation.REDSHIFT.Cluster.31

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::Cluster`: `$.configuration.clusterSnapshotCopyStatus.destinationRegion`, `$.awsRegion`

**Implements:** [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12)): This implementation guidance recommends flagging an Amazon Redshift cluster whose `$.configuration.clusterSnapshotCopyStatus.destinationRegion`, the destination AWS Region of its cross-Region snapshot copy, names no AWS Region other than `$.awsRegion`, the cluster's own Region. Flagging those clusters helps address the mitigation by surfacing data that has no replica in another AWS Region.

### Implementation.REDSHIFT.Cluster.32

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.LoggingProperties.BucketName`

**Implements:** [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)): This implementation guidance recommends validating `$.LoggingProperties.BucketName`, the bucket that receives your cluster's audit logs, before provisioning. That check helps prevent an Amazon Redshift cluster from being provisioned with an Amazon S3 bucket outside your organization's trust boundary.

**Data perimeter** (for [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)): A CloudFormation Hook can fail provisioning when your template names an audit log bucket that does not belong to your organization. Another AWS account can re-create a deleted bucket name in the shared global namespace. Your hook function can call `HeadBucket` with the template's bucket name as `$.Bucket` and a trusted account ID as `$.x-amz-expected-bucket-owner`. Amazon S3 fails that request when a different account owns the bucket.
- [AWS::Redshift::Cluster resource reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-redshift-cluster.html)
- [AWS::Redshift::Cluster LoggingProperties BucketName property](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-redshift-cluster-loggingproperties.html#cfn-redshift-cluster-loggingproperties-bucketname)

### Implementation.REDSHIFT.Cluster.33

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `redshift:EnableLogging` — `$.BucketName`

**Implements:** [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)): This implementation guidance recommends recording `EnableLogging` calls together with `$.BucketName`, the name of the Amazon S3 bucket that stores your cluster's audit log files. Recording those calls helps you detect an Amazon Redshift cluster configured with an Amazon S3 bucket outside your organization, to which it uploads its connection log, user log, and user activity log files.

**Data perimeter** (for [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)): Monitoring `EnableLogging` management events, and specifically the `$.BucketName` request parameter, helps you identify audit logging configured with a bucket outside your organization. When the named bucket does not belong to an account in your organization, you can remediate with the responsive controls of your choice.
- [EnableLogging request parameters, including BucketName](https://docs.aws.amazon.com/redshift/latest/APIReference/API_EnableLogging.html#API_EnableLogging_RequestParameters)
- [Amazon Redshift EnableLogging API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_EnableLogging.html)

### Implementation.REDSHIFT.Cluster.34

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::Cluster`: `$.supplementaryConfiguration.LoggingStatus.bucketName`, `$.supplementaryConfiguration.LoggingStatus.loggingEnabled`

**Implements:** [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)): This implementation guidance recommends reading `$.supplementaryConfiguration.LoggingStatus.bucketName`, the Amazon S3 bucket that receives your audit log files, recorded on each Amazon Redshift cluster whose `$.supplementaryConfiguration.LoggingStatus.loggingEnabled`, the audit logging setting, is true. Flagging an Amazon S3 bucket you have not designated as trusted helps you detect audit log delivery to buckets outside your trusted list.

### Implementation.REDSHIFT.Cluster.35

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:PutObject` | `*` | `aws:ResourceOrgID` |

**Implements:** [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)): This implementation guidance recommends restricting `s3:PutObject` with the `aws:ResourceOrgID` condition key in a service control policy (SCP). This condition helps prevent an Amazon Redshift cluster's audit logging from being configured with an Amazon S3 bucket you have not designated as trusted.

**Data perimeter** (for [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)): When you call `EnableLogging`, Amazon Redshift uses forward access sessions (FAS) to confirm that your identity has `s3:PutObject` permission on the destination bucket. Using the `aws:ResourceOrgID` condition key on that permission in a service control policy (SCP) applies your resource perimeter to this check. As a result, your identities are restricted from configuring audit logging with Amazon S3 buckets outside your organization.
- [Resource perimeter SCP example (resource_perimeter_scp.json)](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.REDSHIFT.Cluster.36

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::EndpointAuthorization`: `$.Account`

**Implements:** [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)): This implementation guidance recommends validating `$.Account`, the grantee account named in the endpoint authorization, before provisioning an endpoint authorization for your cluster. The hook helps prevent an endpoint authorization that grants a principal outside your zone of trust access to your cluster from being provisioned.

**Data perimeter** (for [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)): No resource-based policy governs cross-account endpoint authorization for your Amazon Redshift cluster. Instead, `$.Account` names the AWS account that the endpoint authorization permits to create Redshift-managed VPC endpoints to your cluster. A hook that validates `$.Account` against the trusted accounts you supply helps prevent developers from granting this access to identities outside your organization.
- [AWS::Redshift::EndpointAuthorization resource type reference](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-redshift-endpointauthorization.html)
- [Account property of AWS::Redshift::EndpointAuthorization](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-redshift-endpointauthorization.html#cfn-redshift-endpointauthorization-account)

### Implementation.REDSHIFT.Cluster.37

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `redshift:AuthorizeDataShare` — `$.ConsumerIdentifier`
- `redshift:AuthorizeEndpointAccess` — `$.Account`
- `redshift:AuthorizeSnapshotAccess` — `$.AccountWithRestoreAccess`

**Implements:** [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)): This implementation guidance recommends flagging CloudTrail management events for `AuthorizeEndpointAccess`, `AuthorizeDataShare`, and `AuthorizeSnapshotAccess` so you can review the grantee each call names. This review helps you detect when an account outside your organization is granted access to your cluster, its datashares, or its snapshots.

**Data perimeter:** In `AuthorizeEndpointAccess` events, review `$.Account`, the account allowed to create Redshift-managed VPC endpoints to access your cluster. In `AuthorizeDataShare` events, review `$.ConsumerIdentifier`, the account or keyword, such as `ADX`, authorized to access your datashare. In `AuthorizeSnapshotAccess` events, review `$.AccountWithRestoreAccess`, the account authorized to restore your snapshot. If a grantee is outside your organization or otherwise unexpected, remediate the grant with the responsive controls of your choice.
- [Amazon Redshift AuthorizeEndpointAccess API Reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeEndpointAccess.html)
- [AuthorizeEndpointAccess Account request parameter](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeEndpointAccess.html#redshift-AuthorizeEndpointAccess-request-Account)
- [Amazon Redshift AuthorizeDataShare API Reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeDataShare.html)
- [AuthorizeDataShare ConsumerIdentifier request parameter](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeDataShare.html#API_AuthorizeDataShare_RequestParameters)
- [Amazon Redshift AuthorizeSnapshotAccess API Reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeSnapshotAccess.html)
- [AuthorizeSnapshotAccess AccountWithRestoreAccess request parameter](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeSnapshotAccess.html#API_AuthorizeSnapshotAccess_RequestParameters)

### Implementation.REDSHIFT.Cluster.38

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::EndpointAuthorization`: `$.configuration.Grantee`

**Implements:** [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)): This implementation guidance recommends reading `$.configuration.Grantee`, the grantee account of an endpoint authorization on your cluster, and evaluating it for grants to accounts outside your trusted account list. Flagging those grants helps you detect Redshift-managed VPC endpoint access to your Amazon Redshift cluster that extends beyond trusted identities.

### Implementation.REDSHIFT.Cluster.39

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:AuthorizeEndpointAccess`, `redshift:AuthorizeSnapshotAccess` | `*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern the `redshift:AuthorizeEndpointAccess` and `redshift:AuthorizeSnapshotAccess` actions. Restricting which principals can grant other AWS accounts access to your cluster or its snapshots helps keep data access within trusted accounts.

**Data perimeter:** Endpoint access grants and snapshot sharing are built into Amazon Redshift and use neither AWS RAM nor a resource-based policy. Calling `AuthorizeEndpointAccess` lets another AWS account create Redshift-managed VPC endpoints (powered by AWS PrivateLink) to access your cluster. Calling `AuthorizeSnapshotAccess` lets another account restore a manual snapshot of your cluster as a new cluster in that account. Restricting the `redshift:AuthorizeEndpointAccess` and `redshift:AuthorizeSnapshotAccess` permissions to select principals helps prevent other principals from sharing your cluster or snapshots with other accounts.
- [AuthorizeEndpointAccess API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeEndpointAccess.html)
- [AuthorizeSnapshotAccess API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeSnapshotAccess.html)
- [Data perimeter governance SCP example](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json)
- [PreventExternalResourceShare statement and resources that can be shared across accounts](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#sidpreventexternalresourceshare)

### Implementation.REDSHIFT.Cluster.40

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].ClusterParameterGroups[*].ParameterGroupName`, `$.Clusters[*].ClusterParameterGroups[*].ClusterParameterStatusList[*].ParameterName` = `require_ssl`, `$.Clusters[*].ClusterParameterGroups[*].ClusterParameterStatusList[*].ParameterApplyStatus`
2. Call `redshift:DescribeClusterParameters` with `$.ParameterGroupName`; check `$.Parameters[*].ParameterName` = `require_ssl`, `$.Parameters[*].ParameterValue`

**Implements:** [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15)): This implementation guidance recommends reading `$.Clusters[*].ClusterParameterGroups[*].ParameterGroupName`, the parameter group associated with each of your Amazon Redshift clusters, `$.Parameters[*].ParameterName` and `$.Parameters[*].ParameterValue`, the name and value of the `require_ssl` parameter in that group, and `$.Clusters[*].ClusterParameterGroups[*].ClusterParameterStatusList[*].ParameterName` and `$.Clusters[*].ClusterParameterGroups[*].ClusterParameterStatusList[*].ParameterApplyStatus`, whether that value is in sync with the cluster's databases or waits for a reboot. Flagging Amazon Redshift clusters whose parameter group does not set `require_ssl` to `true`, or whose databases do not yet use that value, helps you detect JDBC and ODBC client traffic that travels to the cluster's leader node without TLS protection.

### Implementation.REDSHIFT.Cluster.41

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].ClusterIdentifier`, `$.Clusters[*].DBName`, `$.Clusters[*].ClusterStatus`
2. Call `redshift-data:ExecuteStatement` with `$.ClusterIdentifier`, `$.Database`, `$.Sql`; check `$.Id`
3. Call `redshift-data:GetStatementResult` with `$.Id`; check `$.Records[*][*].stringValue`, `$.Records[*][*].booleanValue`

**Implements:** [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16)): This implementation guidance recommends reading `$.Records[*][*].stringValue`, the IAM Identity Center application and instance that your cluster's `SVV_IDENTITY_PROVIDERS` view records for database sign-in. Flagging a cluster whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access.

### Implementation.REDSHIFT.Cluster.42

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Redshift cluster that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.Cluster.43

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::Cluster`: `$.tags[*].key`

**Implements:** [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Redshift cluster and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Redshift cluster to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.Cluster.44

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateCluster` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:cluster:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:cluster:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17)): This implementation guidance recommends restricting `redshift:CreateCluster` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift cluster without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A Deny on the untag action conditioned only on `aws:TagKeys` is therefore evaluated against your own tagging calls as well. Pair `aws:TagKeys` with Null conditions on `aws:RequestTag/owner` and `aws:RequestTag/purpose`. Tagging calls that set either tag carry those keys, and untag requests do not. As a result, the Deny applies to untag requests only.

### Implementation.REDSHIFT.Cluster.45

*Guidance — Directive*

Configure the VPC security groups associated with your Amazon Redshift cluster following least-privilege best practices. These include the groups in `$.VpcSecurityGroupIds`, which you set when you create, modify, or restore the cluster. They also include the groups on each Redshift-managed VPC endpoint for the cluster. If you don't specify a group, Amazon Redshift associates the cluster with the default VPC security group. Review that group's rules too. Restrict both inbound and outbound rules to the required sources and destinations (IP address ranges, referenced security groups, or prefix lists), protocols, and ports. For client connections, allow TCP on your cluster port (5439 by default) only from the sources that need it. Where the peer is an AWS resource in a security group, reference that security group instead of its address range. For example, reference the security group of the Amazon EC2 instances that run your SQL clients. The rule then follows the peer's network interfaces rather than addresses that can change.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. You can scope these policies by account, organizational unit (OU), or resource tag. A content audit security group policy audits inbound and outbound rules against an allow list or a block list. It flags noncompliant groups in a central dashboard, sends notifications, and can automatically remediate noncompliant rules. A usage audit security group policy identifies unused or redundant security groups and can clean them up. Both policy types support the Amazon VPC security group resource type, so their scope can include the groups associated with your cluster. Common security group policies, which apply a baseline security group, don't support Amazon Redshift clusters as a resource type. Review a policy's findings before you turn on automatic remediation.

To verify unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Define a Network Access Scope (`CreateNetworkInsightsAccessScope`) for the access you consider unintended. For example, match any path that reaches your cluster port from an unrestricted address. Then run an analysis (`StartNetworkInsightsAccessScopeAnalysis`) and review the findings. Network Access Analyzer reasons about the security group together with the route table, network ACL, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)): This implementation guidance recommends restricting the inbound and outbound rules on your Amazon Redshift cluster's security groups to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of your Amazon Redshift cluster.

### Implementation.REDSHIFT.Cluster.46

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Cluster`: `$.VpcSecurityGroupIds[*]`

**Implements:** [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)): This implementation guidance recommends validating the inbound and outbound rules of the security groups resolved from `$.VpcSecurityGroupIds[*]` before provisioning. Checking for rules that allow any address on unintended ports, directly or through a prefix list, helps prevent an Amazon Redshift cluster from being provisioned with such groups.

### Implementation.REDSHIFT.Cluster.47

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::EndpointAccess`: `$.VpcSecurityGroupIds[*]`

**Implements:** [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)): This implementation guidance recommends validating the inbound and outbound rules of the security groups resolved from `$.VpcSecurityGroupIds[*]` before provisioning. Checking for rules that allow any address on unintended ports, directly or through a prefix list, helps prevent a Redshift-managed VPC endpoint from being provisioned with such groups.

### Implementation.REDSHIFT.Cluster.48

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].ClusterIdentifier`, `$.Clusters[*].VpcSecurityGroups[*].VpcSecurityGroupId`, `$.Clusters[*].Endpoint.Port`
2. Call `redshift:DescribeEndpointAccess` with `$.ClusterIdentifier`; check `$.EndpointAccessList[*].VpcSecurityGroups[*].VpcSecurityGroupId`, `$.EndpointAccessList[*].Port`
3. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
4. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)

**Scoping** (for [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)): This implementation guidance recommends resolving the security groups recorded at `$.Clusters[*].VpcSecurityGroups[*].VpcSecurityGroupId` and, for Redshift-managed VPC endpoints, at `$.EndpointAccessList[*].VpcSecurityGroups[*].VpcSecurityGroupId` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your Amazon Redshift clusters and their Redshift-managed VPC endpoints with broader network exposure than they need.

### Implementation.REDSHIFT.ClusterParameterGroup.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::ClusterParameterGroup`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1)

**Scoping** (for [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Redshift cluster parameter group that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.ClusterParameterGroup.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::ClusterParameterGroup`: `$.configuration.tags[*].key`

**Implements:** [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1)

**Scoping** (for [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1)): This implementation guidance recommends reading `$.configuration.tags[*].key` on each cluster parameter group and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each cluster parameter group to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.ClusterParameterGroup.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateClusterParameterGroup` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:parametergroup:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:parametergroup:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1)

**Scoping** (for [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1)): This implementation guidance recommends restricting `redshift:CreateClusterParameterGroup` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging a cluster parameter group without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A Deny on the untag action conditioned only on `aws:TagKeys` is therefore evaluated against your own tagging calls as well. Pair `aws:TagKeys` with Null conditions on `aws:RequestTag/owner` and `aws:RequestTag/purpose`. Tagging calls carry those keys and untag requests do not, so the Deny applies to untag requests only.

### Implementation.REDSHIFT.ClusterSnapshot.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusterSnapshots` with `$.OwnerAccount`; check `$.Snapshots[*].OwnerAccount`, `$.Snapshots[*].SnapshotArn`, `$.Snapshots[*].SnapshotIdentifier`

**Implements:** [Mitigation.REDSHIFT.ClusterSnapshot.1](#mitigationredshiftclustersnapshot1)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSnapshot.1](#mitigationredshiftclustersnapshot1)): This implementation guidance recommends periodically calling `DescribeClusterSnapshots` and flagging each snapshot whose `$.Snapshots[*].OwnerAccount`, the account that owns it, is outside your organization. Flagging them helps you detect resources outside your organization that your identities may describe or restore, so you can review them.

**Data perimeter:** Only the account that owns a manual cluster snapshot can share it with your account or revoke that access. IAM policies cannot scope `redshift:DescribeClusterSnapshots` to a snapshot resource. `DescribeClusterSnapshots` returns the snapshots that your account owns unless `$.OwnerAccount` names another account, so the rule calls it once for each account whose shared snapshots it lists. Monitoring `$.Snapshots[*].OwnerAccount` in `DescribeClusterSnapshots` responses helps you detect snapshots that accounts outside your organization share with your account. You can then respond with the controls of your choice.
- [Amazon Redshift DescribeClusterSnapshots API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_DescribeClusterSnapshots.html)
- [Amazon Redshift Snapshot data type](https://docs.aws.amazon.com/redshift/latest/APIReference/API_Snapshot.html)

### Implementation.REDSHIFT.ClusterSnapshot.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.ClusterSnapshot.1](#mitigationredshiftclustersnapshot1)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSnapshot.1](#mitigationredshiftclustersnapshot1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Redshift API calls. As a result, your identities are restricted from accessing cluster snapshots outside your organization, except for the shared snapshot metadata that `DescribeClusterSnapshots` returns.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.REDSHIFT.ClusterSnapshot.3

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `redshift:AuthorizeDataShare` — `$.ConsumerIdentifier`
- `redshift:AuthorizeEndpointAccess` — `$.Account`
- `redshift:AuthorizeSnapshotAccess` — `$.AccountWithRestoreAccess`

**Implements:** [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2)): This implementation guidance recommends monitoring CloudTrail management events for `AuthorizeSnapshotAccess` calls and reviewing `$.AccountWithRestoreAccess`, the account authorized to restore your cluster snapshot. Flagging grants to accounts outside your organization helps you detect unintended restore access to your snapshot data.

**Data perimeter:** CloudTrail records each `AuthorizeSnapshotAccess`, `AuthorizeEndpointAccess`, and `AuthorizeDataShare` call with its request parameters, including the account the call authorizes. Monitor those values in your environment for accounts outside your organization. When a call authorizes such an account, remediate the grant with the responsive controls of your choice. Each event's `userIdentity` field also records which identity made the call.
- [AuthorizeSnapshotAccess API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeSnapshotAccess.html)
- [AuthorizeSnapshotAccess AccountWithRestoreAccess request parameter](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeSnapshotAccess.html#API_AuthorizeSnapshotAccess_RequestParameters)
- [AuthorizeEndpointAccess API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeEndpointAccess.html)
- [AuthorizeEndpointAccess Account request parameter](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeEndpointAccess.html#redshift-AuthorizeEndpointAccess-request-Account)
- [AuthorizeDataShare API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeDataShare.html)
- [AuthorizeDataShare ConsumerIdentifier request parameter](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeDataShare.html#API_AuthorizeDataShare_RequestParameters)

### Implementation.REDSHIFT.ClusterSnapshot.4

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::ClusterSnapshot`: `$.configuration.accountsWithRestoreAccess[*].accountId`, `$.configuration.accountsWithRestoreAccess[*].accountAlias`

**Implements:** [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2)): This implementation guidance recommends reading `$.configuration.accountsWithRestoreAccess[*].accountId` and `$.configuration.accountsWithRestoreAccess[*].accountAlias`, the snapshot's restore-access list, and evaluating it for grants to accounts outside a trusted account list you maintain. Flagging those grants helps you detect restore access to your Amazon Redshift cluster snapshot that extends beyond trusted identities.

### Implementation.REDSHIFT.ClusterSnapshot.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:AuthorizeEndpointAccess` | `*` | `aws:PrincipalTag/dp:exclude:identity` |
| `redshift:AuthorizeSnapshotAccess` | `arn:aws:redshift:*:*:snapshot:*/*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `redshift:AuthorizeSnapshotAccess` and `redshift:AuthorizeEndpointAccess`. As a result, principals in your organization without this exception tag are restricted from authorizing other accounts to restore your cluster snapshots. The same restriction applies to authorizing Redshift-managed VPC endpoint access to your clusters from other accounts.

**Data perimeter:** Cluster snapshots carry no resource-based policy. Instead, calling `AuthorizeSnapshotAccess` authorizes another AWS account to restore a cluster snapshot. Calling `AuthorizeEndpointAccess` authorizes Redshift-managed VPC endpoint access to a cluster from another account. Restricting `redshift:AuthorizeSnapshotAccess` and `redshift:AuthorizeEndpointAccess` to select principals in a service control policy (SCP) helps keep data access within trusted accounts.
- [AuthorizeSnapshotAccess API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeSnapshotAccess.html)
- [AuthorizeEndpointAccess API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeEndpointAccess.html)
- [Data perimeter governance SCP example](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json)
- [PreventExternalResourceShare: resource-sharing actions that can grant cross-account access](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#sidpreventexternalresourceshare)

### Implementation.REDSHIFT.ClusterSnapshot.6

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Snapshot`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Redshift cluster snapshot that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.ClusterSnapshot.7

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::ClusterSnapshot`: `$.tags[*].key`

**Implements:** [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3)): This implementation guidance recommends reading `$.tags[*].key` on each Amazon Redshift cluster snapshot and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Redshift cluster snapshot to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.ClusterSnapshot.8

*Declarative policy — Preventive*

Governs the `BACKUP_POLICY` declarative policy attributes below.

- `$.plans.Redshift_Backup_Plan.rules.Daily.recovery_point_tags.owner.tag_key`
- `$.plans.Redshift_Backup_Plan.rules.Daily.recovery_point_tags.owner.tag_value`
- `$.plans.Redshift_Backup_Plan.rules.Daily.recovery_point_tags.purpose.tag_key`
- `$.plans.Redshift_Backup_Plan.rules.Daily.recovery_point_tags.purpose.tag_value`

**Implements:** [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3)): This implementation guidance recommends setting owner and purpose tags in the `recovery_point_tags` attribute of an AWS Organizations backup policy. AWS Backup adds these tags to each Amazon Redshift manual cluster snapshot that the policy's backup plan creates. Automated snapshots and snapshots that you create outside AWS Backup don't receive these tags.

### Implementation.REDSHIFT.ClusterSnapshot.9

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateClusterSnapshot` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:snapshot:*/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:snapshot:*/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3)): This implementation guidance recommends restricting `redshift:CreateClusterSnapshot` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift cluster snapshot without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A Deny on the untag action conditioned only on `aws:TagKeys` is therefore evaluated against your own tagging calls as well. Pair `aws:TagKeys` with Null conditions on `aws:RequestTag/owner` and `aws:RequestTag/purpose`. Tagging calls carry those keys, and untag requests do not. As a result, the Deny applies to untag requests only.

### Implementation.REDSHIFT.ClusterSubnetGroup.1

*Guidance — Directive*

Configure each Amazon Redshift cluster subnet group with two or more subnets in different Availability Zones. Supply these subnets in the `SubnetIds` list when you call `CreateClusterSubnetGroup` or `ModifyClusterSubnetGroup`. Amazon Redshift places provisioned cluster compute nodes in the group's subnets. It also picks the Availability Zones for cluster relocation and Multi-AZ deployments from those subnets. A group that spans multiple zones lets Amazon Redshift relocate a Single-AZ RG or RA3 cluster to another zone while keeping its endpoint. Relocation is turned on by default for newly created or restored RG and RA3 clusters whose subnet group includes multiple Availability Zones. A Multi-AZ deployment runs compute nodes in two Availability Zones simultaneously. It requires a subnet configuration that supports at least three Availability Zones. Choose subnets that share the same network ACL rules and route-table routes. Amazon Redshift might move compute nodes to another subnet in the group during maintenance operations and Multi-AZ failovers.

Each subnet resides entirely within one Availability Zone. The group's zone coverage therefore comes from the subnets you choose. Before you supply subnet IDs, call the Amazon EC2 `DescribeSubnets` operation and confirm that the chosen subnets return at least two distinct `AvailabilityZone` values. Standardize on infrastructure-as-code review so that every template or module that creates a cluster subnet group supplies subnets from at least two Availability Zones. In AWS CloudFormation, this list is the `SubnetIds` property of the `AWS::Redshift::ClusterSubnetGroup` resource.

To verify the deployed state, call `DescribeClusterSubnetGroups` and confirm that the `SubnetAvailabilityZone` names of the group's subnets span more than one zone. You can also list the network interfaces in those subnets with the Amazon EC2 `DescribeNetworkInterfaces` operation. For a Multi-AZ deployment, confirm that the cluster's network interfaces span two Availability Zones. A Single-AZ cluster runs its compute nodes in one zone by design. For that cluster, rely on the group's subnet coverage instead.

To assess and track multi-AZ posture at scale, you can use AWS Resilience Hub. Include the resources of the application that uses your clusters in a Resilience Hub application. Then run a resiliency assessment, which can flag single-AZ concentration against your resiliency policy. Resilience Hub application assessments don't include Amazon Redshift among their supported services. Confirm coverage before you rely on an assessment for your clusters.

- [Subnets for your VPC](https://docs.aws.amazon.com/vpc/latest/userguide/configure-subnets.html)
- [DescribeSubnets (Amazon EC2 API Reference)](https://docs.aws.amazon.com/AWSEC2/latest/APIReference/API_DescribeSubnets.html)
- [What is AWS Resilience Hub?](https://docs.aws.amazon.com/resilience-hub/latest/userguide/what-is.html)

**Implements:** [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1)): This implementation guidance recommends supplying two or more subnets from different Availability Zones in `$.SubnetIds[*]`, the VPC subnet IDs of your cluster subnet group. Spreading the network interfaces Amazon Redshift creates for your clusters across zones helps client access survive the loss of a single Availability Zone.

### Implementation.REDSHIFT.ClusterSubnetGroup.2

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::ClusterSubnetGroup`: `$.SubnetIds[*]`

**Implements:** [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1)): This implementation guidance recommends validating, before provisioning, that `$.SubnetIds[*]`, your cluster subnet group's VPC subnets, lists two or more subnet entries. That check helps prevent a single-subnet cluster subnet group from being provisioned, so your clusters' network interfaces can span more than one Availability Zone.

### Implementation.REDSHIFT.ClusterSubnetGroup.3

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::ClusterSubnetGroup`: `$.configuration.subnets[*].subnetIdentifier`, `$.configuration.subnets[*].subnetAvailabilityZone.name`

**Implements:** [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1)): This implementation guidance recommends reading `$.configuration.subnets[*].subnetIdentifier`, the subnets in your cluster subnet group, then resolving each subnet's Availability Zone. Flagging a cluster subnet group confined to a single Availability Zone helps you detect the network interfaces of your clusters and Redshift-managed VPC endpoints that lack multi-zone redundancy.

### Implementation.REDSHIFT.ClusterSubnetGroup.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::ClusterSubnetGroup`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Redshift cluster subnet group that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.ClusterSubnetGroup.5

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::ClusterSubnetGroup`: `$.configuration.tags[*].key`

**Implements:** [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2)): This implementation guidance recommends reading `$.configuration.tags[*].key` on each Amazon Redshift cluster subnet group and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each cluster subnet group to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.ClusterSubnetGroup.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateClusterSubnetGroup` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:subnetgroup:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:subnetgroup:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2)

**Scoping** (for [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2)): This implementation guidance recommends restricting `redshift:CreateClusterSubnetGroup` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift cluster subnet group without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A Deny on the untag action conditioned only on `aws:TagKeys` is therefore evaluated against your own tagging calls as well. Pair `aws:TagKeys` with `Null` conditions on `aws:RequestTag/owner` and `aws:RequestTag/purpose`, so that the Deny applies only when both keys are absent. Tagging calls carry those keys, and untag requests do not. As a result, the Deny applies to untag requests only.

### Implementation.REDSHIFT.DataShare.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeDataSharesForConsumer`; check `$.DataShares[*].ProducerArn`, `$.DataShares[*].DataShareArn`, `$.DataShares[*].DataShareAssociations[*].Status`
2. Call `redshift:DescribeEndpointAuthorization` with `$.Grantee` = `true`; check `$.EndpointAuthorizationList[*].Grantor`, `$.EndpointAuthorizationList[*].ClusterIdentifier`, `$.EndpointAuthorizationList[*].Status`
3. Call `redshift:DescribeClusterSnapshots` with `$.OwnerAccount`; check `$.Snapshots[*].OwnerAccount`, `$.Snapshots[*].SnapshotArn`

**Implements:** [Mitigation.REDSHIFT.DataShare.1](#mitigationredshiftdatashare1)

**Scoping** (for [Mitigation.REDSHIFT.DataShare.1](#mitigationredshiftdatashare1)): This implementation guidance recommends a periodic AWS Config custom rule that flags Amazon Redshift resources that accounts outside your organization share with your account. It compares `$.DataShares[*].ProducerArn`, the namespace that shared each datashare, `$.EndpointAuthorizationList[*].Grantor`, the cluster owner, and `$.Snapshots[*].OwnerAccount`, the snapshot owner, with the accounts in your organization. Flagging these entries helps you detect and review resources outside your organization that your identities may access.

**Data perimeter:** Other AWS accounts can share datashares and manual cluster snapshots with your accounts. They can also authorize your accounts to create Redshift-managed VPC endpoints to access their clusters. `DescribeClusterSnapshots` returns the snapshots that your account owns unless `$.OwnerAccount` names another account, so the rule calls it once for each account whose shared snapshots it lists. Monitoring these inbound shares supports your resource perimeter by helping you verify that your identities access only trusted resources. You can remediate entries from accounts outside your organization with the responsive controls of your choice.
- [Amazon Redshift API Reference: DescribeDataSharesForConsumer](https://docs.aws.amazon.com/redshift/latest/APIReference/API_DescribeDataSharesForConsumer.html)
- [Amazon Redshift API Reference: DataShare data type](https://docs.aws.amazon.com/redshift/latest/APIReference/API_DataShare.html)
- [Amazon Redshift API Reference: DescribeEndpointAuthorization](https://docs.aws.amazon.com/redshift/latest/APIReference/API_DescribeEndpointAuthorization.html)
- [Amazon Redshift API Reference: EndpointAuthorization data type](https://docs.aws.amazon.com/redshift/latest/APIReference/API_EndpointAuthorization.html)
- [Amazon Redshift API Reference: DescribeClusterSnapshots](https://docs.aws.amazon.com/redshift/latest/APIReference/API_DescribeClusterSnapshots.html)
- [Amazon Redshift API Reference: Snapshot data type](https://docs.aws.amazon.com/redshift/latest/APIReference/API_Snapshot.html)

### Implementation.REDSHIFT.DataShare.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.DataShare.1](#mitigationredshiftdatashare1)

**Scoping** (for [Mitigation.REDSHIFT.DataShare.1](#mitigationredshiftdatashare1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Redshift API calls. As a result, your identities are restricted from accessing datashares outside your organization, except through SQL queries on a consumer database.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.REDSHIFT.DataShare.3

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `redshift:AuthorizeDataShare` — `$.ConsumerIdentifier`
- `redshift:AuthorizeEndpointAccess` — `$.Account`
- `redshift:AuthorizeSnapshotAccess` — `$.AccountWithRestoreAccess`

**Implements:** [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2)

**Scoping** (for [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2)): This implementation guidance recommends monitoring CloudTrail management events for `AuthorizeDataShare` calls on your Amazon Redshift datashare. Reviewing `$.ConsumerIdentifier`, the account or managing entity authorized to access your datashare, helps you detect authorizations for accounts outside your organization.

**Data perimeter:** `$.ConsumerIdentifier` on `AuthorizeDataShare` names the AWS account or managing entity, such as ADX, authorized to access your datashare. `$.Account` on `AuthorizeEndpointAccess` names the account allowed to create a Redshift-managed VPC endpoint (powered by AWS PrivateLink) to your cluster. `$.AccountWithRestoreAccess` on `AuthorizeSnapshotAccess` names the account authorized to restore your snapshot. When an event names an account outside your organization, you can remediate with the responsive controls of your choice.
- [AuthorizeDataShare ConsumerIdentifier request parameter](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeDataShare.html#API_AuthorizeDataShare_RequestParameters)
- [AuthorizeDataShare API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeDataShare.html)
- [AuthorizeEndpointAccess Account request parameter](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeEndpointAccess.html#redshift-AuthorizeEndpointAccess-request-Account)
- [AuthorizeEndpointAccess API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeEndpointAccess.html)
- [AuthorizeSnapshotAccess AccountWithRestoreAccess request parameter](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeSnapshotAccess.html#API_AuthorizeSnapshotAccess_RequestParameters)
- [AuthorizeSnapshotAccess API reference](https://docs.aws.amazon.com/redshift/latest/APIReference/API_AuthorizeSnapshotAccess.html)

### Implementation.REDSHIFT.DataShare.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeDataSharesForProducer`; check `$.DataShares[*].DataShareAssociations[*].ConsumerIdentifier`, `$.DataShares[*].DataShareAssociations[*].Status`, `$.DataShares[*].ManagedBy`

**Implements:** [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2)

**Scoping** (for [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2)): This implementation guidance recommends reading `$.DataShares[*].DataShareAssociations[*].ConsumerIdentifier`, the consumer on each datashare association whose `$.DataShares[*].DataShareAssociations[*].Status` is `AUTHORIZED` or `ACTIVE`, and `$.DataShares[*].ManagedBy`, the entity that manages the datashare, and evaluating it for authorizations to consumers or managing entities outside the trusted list you provide. Flagging those grants helps you detect consumer access to your Amazon Redshift datashares that extends beyond trusted identities.

### Implementation.REDSHIFT.DataShare.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:AuthorizeDataShare` | `arn:aws:redshift:*:*:datashare:*/*` | `aws:PrincipalTag/dp:exclude:identity`, `redshift:ConsumerIdentifier` |

**Implements:** [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2)

**Scoping** (for [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2)): This implementation guidance recommends applying the `redshift:ConsumerIdentifier` condition key in a service control policy (SCP) to govern the `redshift:AuthorizeDataShare` action on your datashares. Restricting the consumers that principals in your organization can authorize helps keep data access within trusted accounts, while exempting principals you tag for exclusion (`aws:PrincipalTag/dp:exclude:identity`).

**Data perimeter:** Datashares have no resource-based policy, and Amazon Redshift does not support resource control policies (RCPs). Sharing a datashare with another account, or with a managing entity such as AWS Data Exchange, requires authorization through `AuthorizeDataShare` in your producer account. Applying the `redshift:ConsumerIdentifier` condition key in a service control policy (SCP) at that step helps restrict sharing to consumers you trust.
- [Data perimeter governance SCP example](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json)

### Implementation.REDSHIFT.EventSubscription.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::EventSubscription`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1)

**Scoping** (for [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Redshift event subscription that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.EventSubscription.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::EventSubscription`: `$.configuration.tags[*].key`

**Implements:** [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1)

**Scoping** (for [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1)): This implementation guidance recommends reading `$.configuration.tags[*].key` on each Amazon Redshift event subscription and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Redshift event subscription to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.EventSubscription.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateEventSubscription` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:eventsubscription:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:eventsubscription:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1)

**Scoping** (for [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1)): This implementation guidance recommends restricting `redshift:CreateEventSubscription` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift event subscription without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A Deny on the untag action conditioned only on `aws:TagKeys` is therefore evaluated against your own tagging calls as well. Pair `aws:TagKeys` with Null conditions on `aws:RequestTag/owner` and `aws:RequestTag/purpose`. Tagging calls carry those keys, and untag requests do not. The Deny therefore applies to untag requests only.

### Implementation.REDSHIFT.HsmClientCertificate.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeHsmClientCertificates`; check `$.HsmClientCertificates[*].HsmClientCertificateIdentifier`, `$.HsmClientCertificates[*].Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1)

**Scoping** (for [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1)): This implementation guidance recommends reading `$.HsmClientCertificates[*].Tags[*].Key` on each Amazon Redshift HSM client certificate listed through `$.HsmClientCertificates[*].HsmClientCertificateIdentifier` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Redshift HSM client certificate to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.HsmClientCertificate.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateHsmClientCertificate` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:hsmclientcertificate:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:hsmclientcertificate:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1)

**Scoping** (for [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1)): This implementation guidance recommends restricting `redshift:CreateHsmClientCertificate` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift HSM client certificate without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A restriction on the untag action that tests only `aws:TagKeys` is therefore also evaluated against your own tagging calls. Pair `aws:TagKeys` with checks that `aws:RequestTag/owner` and `aws:RequestTag/purpose` are absent. Tagging calls carry those keys, and untag requests do not. As a result, the restriction on the untag action applies to untag requests only.

### Implementation.REDSHIFT.HsmConfiguration.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeHsmConfigurations`; check `$.HsmConfigurations[*].HsmConfigurationIdentifier`, `$.HsmConfigurations[*].Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1)

**Scoping** (for [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1)): This implementation guidance recommends reading `$.HsmConfigurations[*].Tags[*].Key` on each Amazon Redshift HSM configuration listed through `$.HsmConfigurations[*].HsmConfigurationIdentifier` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each HSM configuration to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.HsmConfiguration.2

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateHsmConfiguration` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:hsmconfiguration:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:hsmconfiguration:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1)

**Scoping** (for [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1)): This implementation guidance recommends restricting `redshift:CreateHsmConfiguration` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift HSM configuration without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A deny statement on the untag action that tests only `aws:TagKeys` is therefore evaluated against your own tagging calls as well. Pair `aws:TagKeys` with `Null` conditions on `aws:RequestTag/owner` and `aws:RequestTag/purpose`. Tagging calls carry those keys, and untag requests do not. The deny statement then applies to untag requests only.

### Implementation.REDSHIFT.Integration.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Integration`: `$.KMSKeyId`, `$.SourceArn`

**Implements:** [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1)

**Scoping** (for [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1)): This implementation guidance recommends validating `$.KMSKeyId`, the AWS KMS key that encrypts your Amazon Redshift integration whose `$.SourceArn` names an Amazon DynamoDB table, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent an Amazon Redshift integration from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.REDSHIFT.Integration.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::Integration`: `$.configuration.SourceArn`, `$.configuration.KMSKeyId`

**Implements:** [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1)

**Scoping** (for [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1)): This implementation guidance recommends reading `$.configuration.KMSKeyId`, the key that encrypts your Amazon Redshift integration whose `$.configuration.SourceArn` names an Amazon DynamoDB table, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging Amazon Redshift integrations whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.REDSHIFT.Integration.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::Integration`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2)

**Scoping** (for [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Redshift integration that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.Integration.4

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::Redshift::Integration`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2)

**Scoping** (for [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Amazon Redshift integration and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Redshift integration to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.Integration.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateIntegration` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:integration:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:integration:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2)

**Scoping** (for [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2)): This implementation guidance recommends restricting `redshift:CreateIntegration` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift integration without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). An untag statement conditioned only on `aws:TagKeys` is therefore also evaluated against your own tagging calls. Pair `aws:TagKeys` on the untag action with checks that `aws:RequestTag/owner` and `aws:RequestTag/purpose` are absent. Your tagging calls carry those keys, and untag requests do not. The untag statement then applies to untag requests only.

### Implementation.REDSHIFT.Namespace.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.Namespace.1](#mitigationredshiftnamespace1)

**Scoping** (for [Mitigation.REDSHIFT.Namespace.1](#mitigationredshiftnamespace1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon Redshift API calls. As a result, your identities are restricted from creating zero-ETL integrations into namespaces outside your organization, when IAM evaluates the request.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.REDSHIFT.Namespace.2

*Resource policy — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:*` | `arn:${Partition}:redshift:${Region}:${Account}:namespace:${ClusterNamespace}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `redshift:*` | `arn:${Partition}:redshift:${Region}:${Account}:namespace:${ClusterNamespace}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2)

**Scoping** (for [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2)): This implementation guidance recommends governing Amazon Redshift API calls against your namespace with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your namespace.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.REDSHIFT.Namespace.3

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `redshift:PutResourcePolicy` — `$.Policy`

**Implements:** [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2)

**Scoping** (for [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2)): This implementation guidance recommends monitoring AWS CloudTrail management events for `PutResourcePolicy` calls against your Amazon Redshift namespace. Reviewing `$.Policy`, the resource-based policy that names who can create zero-ETL integrations into your namespace, helps you detect grants to principals outside your organization.

**Data perimeter:** Monitoring `PutResourcePolicy` calls, and specifically their `$.Policy` request parameter, lets you review changes to the principals that your namespace's resource-based policy authorizes. Each event also records the identity that made the call. If a change grants access to identities outside your organization, you can remediate it with the responsive controls you choose.
- [PutResourcePolicy request parameters (Amazon Redshift API Reference)](https://docs.aws.amazon.com/redshift/latest/APIReference/API_PutResourcePolicy.html#API_PutResourcePolicy_RequestParameters)
- [PutResourcePolicy (Amazon Redshift API Reference)](https://docs.aws.amazon.com/redshift/latest/APIReference/API_PutResourcePolicy.html)

### Implementation.REDSHIFT.Namespace.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].ClusterNamespaceArn`
2. Call `redshift:GetResourcePolicy` with `$.ResourceArn`; check `$.ResourcePolicy.Policy`
3. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
4. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2)

**Scoping** (for [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2)): This implementation guidance recommends reading `$.ResourcePolicy.Policy`, your namespace's resource-based policy, and evaluating it for access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect zero-ETL integration access to your Amazon Redshift namespace that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions.

The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.REDSHIFT.Namespace.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:PutResourcePolicy` | `*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2)

**Scoping** (for [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `redshift:PutResourcePolicy` on your namespaces. IAM principals that you have not designated with that tag are restricted from writing the namespace's resource-based policy. This helps prevent them from granting identities outside your organization access to create zero-ETL integrations into the namespace.

**Data perimeter:** Amazon Redshift is not among the services that support resource control policies (RCPs). An identity perimeter built on RCPs therefore does not cover your namespaces. Restricting `redshift:PutResourcePolicy` to select principals in a service control policy (SCP) helps prevent other principals from granting namespace access to identities outside your organization. The linked example exempts IAM principals tagged with `dp:exclude:identity`, a tag you should protect from unauthorized changes.
- [Amazon Redshift API Reference: PutResourcePolicy](https://docs.aws.amazon.com/redshift/latest/APIReference/API_PutResourcePolicy.html)
- [Data perimeter policy example: Restrict resource-based policy configurations (SCP)](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/service_specific_controls/restrict_resource_policy_configurations_scp.json)

### Implementation.REDSHIFT.Namespace.6

*Resource policy — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:AuthorizeInboundIntegration` | `arn:${Partition}:redshift:${Region}:${Account}:namespace:${ClusterNamespace}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3)

**Scoping** (for [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3)): This implementation guidance recommends governing `redshift:AuthorizeInboundIntegration` on your Amazon Redshift namespace with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from replicating data into your namespace.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.REDSHIFT.Namespace.7

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeClusters`; check `$.Clusters[*].ClusterNamespaceArn`
2. Call `redshift:GetResourcePolicy` with `$.ResourceArn`; check `$.ResourcePolicy.Policy`
3. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3)

**Scoping** (for [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3)): This implementation guidance recommends reading `$.ResourcePolicy.Policy`, your Amazon Redshift namespace's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.REDSHIFT.Qev2IdcApplication.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::QEV2IdcApplication`: `$.IdcInstanceArn`

**Implements:** [Mitigation.REDSHIFT.Qev2IdcApplication.1](#mitigationredshiftqev2idcapplication1)

**Scoping** (for [Mitigation.REDSHIFT.Qev2IdcApplication.1](#mitigationredshiftqev2idcapplication1)): This implementation guidance recommends validating `$.IdcInstanceArn`, the IAM Identity Center instance that authenticates your users to Amazon Redshift query editor v2, before provisioning. Requiring trusted IAM Identity Center instances helps prevent an Amazon Redshift QEV2 IdC application that designates an untrusted provider from being provisioned.

### Implementation.REDSHIFT.Qev2IdcApplication.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeQev2IdcApplications`; check `$.Qev2IdcApplications[*].IdcInstanceArn`

**Implements:** [Mitigation.REDSHIFT.Qev2IdcApplication.1](#mitigationredshiftqev2idcapplication1)

**Scoping** (for [Mitigation.REDSHIFT.Qev2IdcApplication.1](#mitigationredshiftqev2idcapplication1)): This implementation guidance recommends reading `$.Qev2IdcApplications[*].IdcInstanceArn`, the IAM Identity Center instance that authenticates query editor v2 users who sign in through IAM Identity Center. Flagging a QEV2 IdC application whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access.

### Implementation.REDSHIFT.Qev2IdcApplication.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::QEV2IdcApplication`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2)

**Scoping** (for [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Redshift QEV2 IdC application that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.Qev2IdcApplication.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeQev2IdcApplications`; check `$.Qev2IdcApplications[*].Qev2IdcApplicationArn`, `$.Qev2IdcApplications[*].Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2)

**Scoping** (for [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2)): This implementation guidance recommends reading `$.Qev2IdcApplications[*].Tags[*].Key` on each Amazon Redshift QEV2 IdC application listed through `$.Qev2IdcApplications[*].Qev2IdcApplicationArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Redshift QEV2 IdC application to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.Qev2IdcApplication.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateQev2IdcApplication` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:qev2idcapplication:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:qev2idcapplication:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2)

**Scoping** (for [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2)): This implementation guidance recommends restricting `redshift:CreateQev2IdcApplication` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift QEV2 IdC application without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A restriction on the untag action that tests only `aws:TagKeys` is therefore also evaluated against your own tagging calls. Pair `aws:TagKeys` with checks that `aws:RequestTag/owner` and `aws:RequestTag/purpose` are absent. Tagging calls carry those keys, and untag requests do not. As a result, the restriction on the untag action applies to untag requests only.

### Implementation.REDSHIFT.RedshiftIdcApplication.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::RedshiftIdcApplication`: `$.IamRoleArn`

**Implements:** [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1)

**Scoping** (for [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1)): This implementation guidance recommends validating the trust policy of `$.IamRoleArn`, your IAM Identity Center application's IAM role, before provisioning. This helps prevent the IAM Identity Center application from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policy you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.REDSHIFT.RedshiftIdcApplication.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeRedshiftIdcApplications`; check `$.RedshiftIdcApplications[*].IamRoleArn`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1)

**Scoping** (for [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1)): This implementation guidance recommends reading `$.RedshiftIdcApplications[*].IamRoleArn`, your IAM Identity Center application's IAM role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policy, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.REDSHIFT.RedshiftIdcApplication.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `redshift-serverless.amazonaws.com` | `sts:AssumeRole`, `sts:SetContext` |  |
| `redshift.amazonaws.com` | `sts:AssumeRole`, `sts:SetContext` |  |

**Implements:** [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1)

**Scoping** (for [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1)): This implementation guidance recommends a trust policy that restricts assumption of your IAM Identity Center application's IAM role, `$.IamRoleArn`, to the `redshift.amazonaws.com` and `redshift-serverless.amazonaws.com` service principals.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

### Implementation.REDSHIFT.RedshiftIdcApplication.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1)

**Scoping** (for [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your IAM Identity Center application's IAM role, `$.IamRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.REDSHIFT.RedshiftIdcApplication.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::RedshiftIdcApplication`: `$.IdcInstanceArn`, `$.AuthorizedTokenIssuerList[*].TrustedTokenIssuerArn`, `$.AuthorizedTokenIssuerList[*].AuthorizedAudiencesList[*]`

**Implements:** [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2)

**Scoping** (for [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2)): This implementation guidance recommends validating `$.IdcInstanceArn` and `$.AuthorizedTokenIssuerList[*].TrustedTokenIssuerArn` and `$.AuthorizedTokenIssuerList[*].AuthorizedAudiencesList[*]`, the IAM Identity Center instance and the trusted token issuers, with the audiences accepted from each issuer, that authenticate your users to Amazon Redshift, before provisioning. The hook resolves the instance to its owner account in `$.OwnerAccountId` and each issuer to its issuer URL in `$.TrustedTokenIssuerConfiguration.OidcJwtConfiguration.IssuerUrl`. Requiring trusted IAM Identity Center instances and token issuers helps prevent an IAM Identity Center application that designates an untrusted provider from being provisioned.

### Implementation.REDSHIFT.RedshiftIdcApplication.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeRedshiftIdcApplications`; check `$.RedshiftIdcApplications[*].IdcInstanceArn`, `$.RedshiftIdcApplications[*].AuthorizedTokenIssuerList[*].TrustedTokenIssuerArn`, `$.RedshiftIdcApplications[*].AuthorizedTokenIssuerList[*].AuthorizedAudiencesList[*]`

**Implements:** [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2)

**Scoping** (for [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2)): This implementation guidance recommends reading `$.RedshiftIdcApplications[*].IdcInstanceArn` and `$.RedshiftIdcApplications[*].AuthorizedTokenIssuerList[*].TrustedTokenIssuerArn` and `$.RedshiftIdcApplications[*].AuthorizedTokenIssuerList[*].AuthorizedAudiencesList[*]`, the IAM Identity Center instance and the trusted token issuers, with the audiences accepted from each issuer, that authenticate users to your Amazon Redshift IAM Identity Center application. Flagging an IAM Identity Center application whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access.

### Implementation.REDSHIFT.RedshiftIdcApplication.7

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::RedshiftIdcApplication`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3)

**Scoping** (for [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an IAM Identity Center application that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.RedshiftIdcApplication.8

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeRedshiftIdcApplications`; check `$.RedshiftIdcApplications[*].RedshiftIdcApplicationArn`, `$.RedshiftIdcApplications[*].Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3)

**Scoping** (for [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3)): This implementation guidance recommends reading `$.RedshiftIdcApplications[*].Tags[*].Key` on each IAM Identity Center application listed through `$.RedshiftIdcApplications[*].RedshiftIdcApplicationArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each IAM Identity Center application to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.RedshiftIdcApplication.9

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateRedshiftIdcApplication` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:redshiftidcapplication:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:redshiftidcapplication:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3)

**Scoping** (for [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3)): This implementation guidance recommends restricting `redshift:CreateRedshiftIdcApplication` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift IAM Identity Center application without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A restriction on the untag action that tests only `aws:TagKeys` is therefore also evaluated against your own tagging calls. Pair `aws:TagKeys` with checks that `aws:RequestTag/owner` and `aws:RequestTag/purpose` are absent. Tagging calls carry those keys, and untag requests do not. As a result, the restriction on the untag action applies to untag requests only.

### Implementation.REDSHIFT.ScheduledAction.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::ScheduledAction`: `$.IamRole`

**Implements:** [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1)

**Scoping** (for [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1)): This implementation guidance recommends validating the trust policy of `$.IamRole`, your scheduled action's service role, before provisioning. This helps prevent the scheduled action from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policy you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.REDSHIFT.ScheduledAction.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeScheduledActions`; check `$.ScheduledActions[*].IamRole`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1)

**Scoping** (for [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1)): This implementation guidance recommends reading `$.ScheduledActions[*].IamRole`, your scheduled action's service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policy, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.REDSHIFT.ScheduledAction.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `scheduler.redshift.amazonaws.com` | `sts:AssumeRole` |  |

**Implements:** [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1)

**Scoping** (for [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon Redshift scheduled action's service role, `$.IamRole`, to the `scheduler.redshift.amazonaws.com` service principal.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

### Implementation.REDSHIFT.ScheduledAction.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1)

**Scoping** (for [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon Redshift scheduled action's service role, `$.IamRole`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.REDSHIFT.SnapshotCopyGrant.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::SnapshotCopyGrant`: `$.KmsKeyId`

**Implements:** [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1)

**Scoping** (for [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1)): This implementation guidance recommends validating `$.KmsKeyId`, the destination Region key that Amazon Redshift uses to encrypt snapshots copied under the grant, before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a snapshot copy grant from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.REDSHIFT.SnapshotCopyGrant.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeSnapshotCopyGrants`; check `$.SnapshotCopyGrants[*].SnapshotCopyGrantName`, `$.SnapshotCopyGrants[*].KmsKeyId`
2. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1)

**Scoping** (for [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1)): This implementation guidance recommends reading `$.SnapshotCopyGrants[*].KmsKeyId`, the key that encrypts a snapshot copy grant's copied snapshots, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for that key. Flagging snapshot copy grants whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.REDSHIFT.SnapshotCopyGrant.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::SnapshotCopyGrant`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2)

**Scoping** (for [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Redshift snapshot copy grant that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.SnapshotCopyGrant.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeSnapshotCopyGrants`; check `$.SnapshotCopyGrants[*].SnapshotCopyGrantName`, `$.SnapshotCopyGrants[*].Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2)

**Scoping** (for [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2)): This implementation guidance recommends reading `$.SnapshotCopyGrants[*].Tags[*].Key` on each Amazon Redshift snapshot copy grant listed through `$.SnapshotCopyGrants[*].SnapshotCopyGrantName` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon Redshift snapshot copy grant to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.SnapshotCopyGrant.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateSnapshotCopyGrant` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:snapshotcopygrant:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:snapshotcopygrant:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2)

**Scoping** (for [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2)): This implementation guidance recommends restricting `redshift:CreateSnapshotCopyGrant` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift snapshot copy grant without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A Deny on the untag action conditioned only on `aws:TagKeys` is therefore evaluated against your own tagging calls as well. Pair `aws:TagKeys` with Null conditions on `aws:RequestTag/owner` and `aws:RequestTag/purpose`. Tagging calls that set the owner and purpose tags carry those keys. Untag requests do not carry them. The Deny therefore applies to untag requests only.

### Implementation.REDSHIFT.SnapshotSchedule.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::SnapshotSchedule`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1)

**Scoping** (for [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon Redshift snapshot schedule that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.SnapshotSchedule.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeSnapshotSchedules`; check `$.SnapshotSchedules[*].ScheduleIdentifier`, `$.SnapshotSchedules[*].Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1)

**Scoping** (for [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1)): This implementation guidance recommends reading `$.SnapshotSchedules[*].Tags[*].Key` on each Amazon Redshift snapshot schedule listed through `$.SnapshotSchedules[*].ScheduleIdentifier` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each snapshot schedule to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.SnapshotSchedule.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateSnapshotSchedule` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateTags` | `arn:aws:redshift:*:*:snapshotschedule:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:snapshotschedule:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1)

**Scoping** (for [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1)): This implementation guidance recommends restricting `redshift:CreateSnapshotSchedule` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift snapshot schedule without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A Deny on the untag action conditioned only on `aws:TagKeys` is therefore evaluated against your own tagging calls as well. Pair `aws:TagKeys` with Null conditions on `aws:RequestTag/owner` and `aws:RequestTag/purpose`. Tagging calls carry those condition keys, and untag requests do not. As a result, the Deny applies to untag requests only.

### Implementation.REDSHIFT.UsageLimit.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::UsageLimit`: `$.Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1)

**Scoping** (for [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent a usage limit that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.REDSHIFT.UsageLimit.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeUsageLimits`; check `$.UsageLimits[*].UsageLimitId`, `$.UsageLimits[*].Tags[*].Key`

**Implements:** [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1)

**Scoping** (for [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1)): This implementation guidance recommends reading `$.UsageLimits[*].Tags[*].Key` on each Amazon Redshift usage limit listed through `$.UsageLimits[*].UsageLimitId` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each usage limit to an accountable owner and the business function it supports.

### Implementation.REDSHIFT.UsageLimit.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `redshift:CreateTags` | `arn:aws:redshift:*:*:usagelimit:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:CreateUsageLimit` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `redshift:DeleteTags` | `arn:aws:redshift:*:*:usagelimit:*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1)

**Scoping** (for [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1)): This implementation guidance recommends restricting `redshift:CreateUsageLimit` and `redshift:CreateTags` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon Redshift usage limit without the owner and purpose tag keys, or removing them through `redshift:DeleteTags`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied. The `CreateTags` operation also authorizes `redshift:DeleteTags` (see the Service Authorization Reference). A Deny on the untag action conditioned only on `aws:TagKeys` is therefore evaluated against your own tagging calls as well. Pair `aws:TagKeys` with Null conditions on `aws:RequestTag/owner` and `aws:RequestTag/purpose`. Your tagging calls carry those keys, but untag requests do not. As a result, the Deny applies to untag requests only.

### Implementation.REDSHIFT.UsageLimit.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::Redshift::UsageLimit`: `$.BreachAction`

**Implements:** [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2)

**Scoping** (for [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2)): This implementation guidance recommends validating `$.BreachAction`, the usage limit's breach action, set to `emit-metric` before provisioning. That validation helps address the mitigation by preventing an Amazon Redshift usage limit from being provisioned without detailed CloudWatch metrics.

### Implementation.REDSHIFT.UsageLimit.5

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `redshift:CreateUsageLimit` — `$.BreachAction`
- `redshift:DeleteUsageLimit`
- `redshift:ModifyUsageLimit` — `$.BreachAction`

**Implements:** [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2)

**Scoping** (for [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2)): This implementation guidance recommends recording `ModifyUsageLimit`, `DeleteUsageLimit`, and `CreateUsageLimit` calls carrying `$.BreachAction`, the usage limit's breach action that the modify and create calls set. Watching those calls helps address the mitigation by surfacing attempts to stop the `UsageLimitAvailable` and `UsageLimitConsumed` CloudWatch metrics for your usage limit.

### Implementation.REDSHIFT.UsageLimit.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `redshift:DescribeUsageLimits`; check `$.UsageLimits[*].UsageLimitId`, `$.UsageLimits[*].BreachAction` = `emit-metric`

**Implements:** [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2)

**Scoping** (for [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2)): This implementation guidance recommends reading `$.UsageLimits[*].BreachAction`, the action Amazon Redshift takes when a usage limit is reached. Flagging any usage limit whose breach action is not `emit-metric` helps address the mitigation by identifying where `UsageLimitAvailable` and `UsageLimitConsumed` metrics are not collected.

### ManagedControl.REDSHIFT.Cluster.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if Amazon Redshift clusters are logging audits to a specific bucket

**Aliases:** `CONFIG.REDSHIFT.DT.3`

**Identifier:** `REDSHIFT_AUDIT_LOGGING_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/adj33e6m5rftzqprcwpkyp5op`

Checks if Amazon Redshift clusters are logging audits to a specific bucket. The rule is NON_COMPLIANT if audit logging is not enabled for a Redshift cluster or if the 'bucketNames' parameter is provided but the audit logging destination does not match.

**Implements:** [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1), [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13)

### ManagedControl.REDSHIFT.Cluster.2

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an Amazon Redshift cluster to be encrypted

**Aliases:** `CT.REDSHIFT.PR.8`

**ARN:** `arn:aws:controlcatalog:::control/1w1btibtrddu9hmsgmdtxsocz`

This control checks whether an Amazon Redshift cluster is encrypted.

**Implements:** [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3)

### ManagedControl.REDSHIFT.Cluster.3

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if Amazon Redshift clusters are encrypted

**Aliases:** `CONFIG.REDSHIFT.DT.8`

**Identifier:** `REDSHIFT_CLUSTER_KMS_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/7a1sn8cow33mgz8w5pp5hoyqr`

Checks if Amazon Redshift clusters are encrypted. The rule is COMPLIANT if encryption is enabled. The rule is NON_COMPLIANT if the cluster is not encrypted or if the encryption key is different from the key provided in the rule parameter.

**Implements:** [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3), [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10)

### ManagedControl.REDSHIFT.Cluster.4

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks that Amazon Redshift automated snapshots are enabled for clusters

**Aliases:** `CONFIG.REDSHIFT.DT.4`

**Identifier:** `REDSHIFT_BACKUP_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/5raetjvvorzp8ch7z179frg7i`

Checks that Amazon Redshift automated snapshots are enabled for clusters.

**Implements:** [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6)

### ManagedControl.REDSHIFT.Cluster.5

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an Amazon Redshift cluster to have automatic snapshots configured

**Aliases:** `CT.REDSHIFT.PR.2`

**ARN:** `arn:aws:controlcatalog:::control/84umarzxwkkkdirmeyh0i214l`

This control checks whether Amazon Redshift clusters have automated snapshots enabled, and set with an automated snapshot retention period greater than or equal to seven (7) days.

**Implements:** [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6)

### ManagedControl.REDSHIFT.Cluster.6

*AWS Config rule — Detective*

AWS managed control from General controls (service-agnostic — no governed resource).

**Title:** Checks if a recovery point expires no earlier than after the specified period

**Aliases:** `BACKUP_RECOVERY_POINT_MINIMUM_RETENTION_CHECK`

**Identifier:** `BACKUP_RECOVERY_POINT_MINIMUM_RETENTION_CHECK`

**ARN:** `arn:aws:controlcatalog:::control/m7a5gbdf08wg2o0en010mkng`

Checks if a recovery point expires no earlier than after the specified period. The rule is NON_COMPLIANT if the recovery point has a retention point that is less than the required retention period.

**Implements:** [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8)

### ManagedControl.REDSHIFT.Cluster.7

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if an Amazon Redshift cluster has multiple Availability Zones deployments enabled

**Aliases:** `CONFIG.REDSHIFT.DT.7`

**Identifier:** `REDSHIFT_CLUSTER_MULTI_AZ_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/c0pobaerus32qoezlbnbfuxf2`

Checks if an Amazon Redshift cluster has multiple Availability Zones deployments enabled. This rule is NON_COMPLIANT if Amazon Redshift cluster does not have multiple Availability Zones deployments enabled.

**Implements:** [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9)

### ManagedControl.REDSHIFT.Cluster.8

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require that an Amazon Redshift cluster parameter group is configured to use Secure Sockets Layer (SSL) for encryption of data in transit

**Aliases:** `CT.REDSHIFT.PR.9`

**ARN:** `arn:aws:controlcatalog:::control/af64faj0u894zyrn7ulkuh480`

This control checks whether an Amazon Redshift cluster parameter group is configured to require encryption by means of Secure Sockets Layer (SSL), for data in transit.

**Implements:** [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15)

### ManagedControl.REDSHIFT.Cluster.9

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if Amazon Redshift clusters require TLS/SSL encryption to connect to SQL clients

**Aliases:** `CONFIG.REDSHIFT.DT.9`

**Identifier:** `REDSHIFT_REQUIRE_TLS_SSL`

**ARN:** `arn:aws:controlcatalog:::control/dfbp3c8jerraflh2g68427p4k`

Checks if Amazon Redshift clusters require TLS/SSL encryption to connect to SQL clients. The rule is NON_COMPLIANT if any Amazon Redshift cluster has parameter require_SSL not set to true.

**Implements:** [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15)

### ManagedControl.REDSHIFT.Cluster.10

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if security groups associated with an Amazon Redshift cluster have inbound rules that allow unrestricted incoming traffic

**Aliases:** `CONFIG.REDSHIFT.DT.1`

**Identifier:** `REDSHIFT_UNRESTRICTED_PORT_ACCESS`

**ARN:** `arn:aws:controlcatalog:::control/3ljdl1ch0ivyofn3z1ai9hcki`

Checks if security groups associated with an Amazon Redshift cluster have inbound rules that allow unrestricted incoming traffic. The rule is NON_COMPLIANT if there are inbound rules that allow unrestricted incoming traffic to the Redshift cluster port.

**Implements:** [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18)

### ManagedControl.REDSHIFT.ClusterParameterGroup.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if Amazon Redshift cluster parameter groups have tags

**Aliases:** `CONFIG.REDSHIFT.DT.12`

**Identifier:** `REDSHIFT_CLUSTER_PARAMETER_GROUP_TAGGED`

**ARN:** `arn:aws:controlcatalog:::control/ggnih8aftluqytoxcu0uzttw`

Checks if Amazon Redshift cluster parameter groups have tags. Optionally, you can specify tag keys. The rule is NON_COMPLIANT if there are no tags or if the specified tag keys are not present. The rule does not check for tags starting with 'aws:'.

**Implements:** [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1)

### ManagedControl.REDSHIFT.ClusterSubnetGroup.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks If Amazon Redshift subnet groups contain subnets from more than one Availability Zone

**Aliases:** `CONFIG.REDSHIFT.DT.2`

**Identifier:** `REDSHIFT_CLUSTER_SUBNET_GROUP_MULTI_AZ`

**ARN:** `arn:aws:controlcatalog:::control/e80u9c02pw1rc31imhbzms6jc`

Checks If Amazon Redshift subnet groups contain subnets from more than one Availability Zone. The rule is NON_COMPLIANT if an Amazon Redshift subnet group does not contain subnets from at least two different Availability Zones.

**Implements:** [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1)

---

## Appendix

### Resources

#### AccountAttribute

*CONFIGURATION*

An account attribute is a service-defined name and value pair that describes an aspect of your AWS account's Amazon Redshift configuration. Amazon Redshift maintains these values, and you can view them but cannot create, rename, or change them.

- 1 operations, 0 threats, 0 mitigations

#### AuthenticationProfile

*CONFIGURATION*

An Amazon Redshift authentication profile is a named set of client connection options that the service stores as a JSON document. It helps administrators define how JDBC, ODBC, and Python drivers connect to a data warehouse for different roles and use cases.

- 4 operations, 2 threats, 1 mitigations

#### Cluster

*DATA_STORE*

An Amazon Redshift cluster is a provisioned data warehouse built from a leader node and one or more compute nodes. The leader node accepts client connections, plans queries, and coordinates parallel execution across the compute nodes. Each cluster runs the Amazon Redshift engine and hosts one or more databases.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:cluster:${ClusterName}`
- CloudFormation: `AWS::Redshift::Cluster`, `AWS::Redshift::EndpointAccess`, `AWS::Redshift::EndpointAuthorization`
- AWS Config: `AWS::Redshift::Cluster`, `AWS::Redshift::EndpointAccess`, `AWS::Redshift::EndpointAuthorization`
- 56 operations, 28 threats, 18 mitigations

#### ClusterParameterGroup

*CONFIGURATION*

A cluster parameter group is a named collection of database settings that Amazon Redshift applies to every database in an associated provisioned cluster. It shapes behavior such as query timeouts, date formatting, identifier case sensitivity, and how workload management queues and prioritizes queries.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:parametergroup:${ParameterGroupName}`
- CloudFormation: `AWS::Redshift::ClusterParameterGroup`
- AWS Config: `AWS::Redshift::ClusterParameterGroup`
- 12 operations, 1 threats, 1 mitigations

#### ClusterSecurityGroup

*NETWORK*

An Amazon Redshift cluster security group controls inbound network access to provisioned clusters that run outside a virtual private cloud (VPC). These clusters use the EC2-Classic networking platform. Clusters are locked down by default, and a cluster security group grants connectivity to approved clients.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:securitygroup:${SecurityGroupName}/ec2securitygroup/${Owner}/${Ec2SecurityGroupId}`
- CloudFormation: `AWS::Redshift::ClusterSecurityGroup`
- AWS Config: `AWS::Redshift::ClusterSecurityGroup`
- 10 operations, 0 threats, 0 mitigations

#### ClusterSnapshot

*DATA_STORE*

A cluster snapshot is a point-in-time backup of an Amazon Redshift provisioned cluster. It captures the data in every database on the cluster. It also records cluster details, such as node configuration and the admin user name.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:snapshot:${ClusterName}/${SnapshotName}`
- CloudFormation: `AWS::Redshift::Snapshot`
- AWS Config: `AWS::Redshift::ClusterSnapshot`
- 16 operations, 3 threats, 3 mitigations

#### ClusterSubnetGroup

*NETWORK*

A cluster subnet group is a named set of subnets from a single virtual private cloud (VPC). It tells Amazon Redshift where a provisioned cluster's compute resources can run on your network. When you launch or restore a cluster, Amazon Redshift places it in one of the subnets in the group.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:subnetgroup:${SubnetGroupName}`
- CloudFormation: `AWS::Redshift::ClusterSubnetGroup`
- AWS Config: `AWS::Redshift::ClusterSubnetGroup`
- 7 operations, 2 threats, 2 mitigations

#### DataShare

*ACCESS_CONTROL*

A data share is how Amazon Redshift shares live data between data warehouses without copying or moving it. A producer groups objects from one database, such as schemas, tables, views, and functions, and chooses which consumers may use them.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:datashare:${ProducerClusterNamespace}/${DataShareName}`
- CloudFormation: `AWS::Redshift::DataShare`
- 8 operations, 2 threats, 2 mitigations

#### EventSubscription

*MONITORING*

An Amazon Redshift event subscription sends notifications about provisioned clusters and related resources to an Amazon SNS topic. You choose which events to receive by source type, specific resources, event category, and severity. When a matching event occurs, Amazon Redshift publishes a message to the topic for delivery to its subscribers.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:eventsubscription:${EventSubscriptionName}`
- CloudFormation: `AWS::Redshift::EventSubscription`
- AWS Config: `AWS::Redshift::EventSubscription`
- 7 operations, 1 threats, 1 mitigations

#### HsmClientCertificate

*CRYPTOGRAPHIC_MATERIAL*

An HSM client certificate lets an Amazon Redshift provisioned cluster authenticate to the hardware security module that manages its top-level encryption key. Amazon Redshift generates the key pair, stores it encrypted internally, and gives you a public certificate to register in your HSM partition.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:hsmclientcertificate:${HSMClientCertificateId}`
- 6 operations, 1 threats, 1 mitigations

#### HsmConfiguration

*CONFIGURATION*

An HSM configuration stores the connection details an Amazon Redshift provisioned cluster needs to reach a hardware security module. It records the HSM's network address, the partition that holds the cluster's keys, the partition credentials, and the HSM server certificate.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:hsmconfiguration:${HSMConfigurationId}`
- 6 operations, 1 threats, 1 mitigations

#### Integration

*INTEGRATION*

An Amazon Redshift integration connects a supported data source to a Redshift provisioned cluster or Redshift Serverless namespace. It brings data into the warehouse without a customer-built extract, transform, and load pipeline. Zero-ETL integrations from Amazon DynamoDB tables load the full table first and then replicate ongoing changes incrementally. S3 event integrations notify the warehouse about files arriving in an Amazon S3 bucket so that automatic copy jobs can load them.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:integration:${IntegrationIdentifier}`
- CloudFormation: `AWS::Redshift::Integration`
- AWS Config: `AWS::Redshift::Integration`
- 8 operations, 3 threats, 2 mitigations

#### Namespace

*RESOURCE_GROUPING*

An Amazon Redshift namespace uniquely identifies the collection of databases, schemas, and users in a data warehouse. Each provisioned cluster receives its namespace automatically at creation, and the namespace stays attached to that cluster. Amazon Redshift Serverless namespaces support the same authorization and catalog registration capabilities.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:namespace:${ClusterNamespace}`
- 5 operations, 3 threats, 3 mitigations

#### Qev2IdcApplication

*IDENTITY*

A query editor v2 IAM Identity Center application registers Amazon Redshift query editor v2 with an IAM Identity Center instance. It lets workforce users connect to Redshift data warehouses from the query editor with single sign-on credentials from their identity provider.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:qev2idcapplication:${Qev2IdcApplicationId}`
- CloudFormation: `AWS::Redshift::QEV2IdcApplication`
- 4 operations, 2 threats, 2 mitigations

#### RedshiftIdcApplication

*IDENTITY*

A Redshift IdC application registers Amazon Redshift as a managed application in AWS IAM Identity Center. It lets workforce users access provisioned clusters and Redshift Serverless workgroups using their organization's single sign-on identities.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:redshiftidcapplication:${RedshiftIdcApplicationId}`
- CloudFormation: `AWS::Redshift::RedshiftIdcApplication`
- 4 operations, 4 threats, 3 mitigations

#### ReservedNode

*OTHER*

A reserved node is a term-based commitment for Amazon Redshift provisioned compute nodes of a specific node type within a single AWS Region. It suits steady, long-running data warehouse workloads whose node footprint is predictable over a one-year or three-year term.

- 7 operations, 0 threats, 0 mitigations

#### ScheduledAction

*JOB_OR_WORKFLOW*

An Amazon Redshift scheduled action automates routine operations on a provisioned cluster on a time-based schedule. You can schedule a cluster to pause, resume, or change its node type or node count at specific times.

- CloudFormation: `AWS::Redshift::ScheduledAction`
- AWS Config: `AWS::Redshift::ScheduledAction`
- 6 operations, 1 threats, 1 mitigations

#### SecuritygroupingressCidr

*NETWORK*

A CIDR/IP ingress rule lets clients from a specific IP address range connect to Amazon Redshift clusters. It belongs to a single cluster security group and takes effect once that group is associated with a cluster. Clusters are closed to inbound connections by default; these rules define which address ranges SQL clients may connect from.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:securitygroupingress:${SecurityGroupName}/cidrip/${IpRange}`
- AWS Config: `AWS::Redshift::ClusterSecurityGroup`
- 3 operations, 0 threats, 0 mitigations

#### SecuritygroupingressEc2securitygroup

*NETWORK*

An EC2 security group ingress rule is an inbound entry within an Amazon Redshift cluster security group. It allows instances in a specified Amazon EC2 security group to connect to the associated clusters. The source group is identified by its name and the AWS account that owns it.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:securitygroupingress:${SecurityGroupName}/ec2securitygroup/${Owner}/${Ece2SecuritygroupId}`
- CloudFormation: `AWS::Redshift::ClusterSecurityGroupIngress`
- AWS Config: `AWS::Redshift::ClusterSecurityGroup`
- 5 operations, 0 threats, 0 mitigations

#### SnapshotCopyGrant

*ACCESS_CONTROL*

A snapshot copy grant lets Amazon Redshift use your AWS KMS key in another AWS Region to encrypt copied cluster snapshots. Because KMS keys are Regional, the key that protects a source cluster cannot protect its copies in a different Region.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:snapshotcopygrant:${SnapshotCopyGrantName}`
- CloudFormation: `AWS::Redshift::SnapshotCopyGrant`
- 6 operations, 3 threats, 2 mitigations

#### SnapshotSchedule

*CONFIGURATION*

A snapshot schedule defines when Amazon Redshift takes automated snapshots of provisioned clusters. It replaces the default backup cadence with rules you control, helping align recovery points with business needs.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:snapshotschedule:${ScheduleIdentifier}`
- CloudFormation: `AWS::Redshift::SnapshotSchedule`
- 7 operations, 1 threats, 1 mitigations

#### Storage

*MONITORING*

Amazon Redshift storage is an account-level summary of the storage your provisioned data warehouses consume. It reports the total space used by cluster snapshots and the total storage currently provisioned for clusters.

- 1 operations, 0 threats, 0 mitigations

#### UsageLimit

*CONFIGURATION*

A usage limit sets a ceiling on how much a provisioned Amazon Redshift cluster can consume of selected on-demand features. Supported features include concurrency scaling, Redshift Spectrum scans, cross-Region data sharing, and extra compute for automatic optimizations.

- IAM resource ARN: `arn:${Partition}:redshift:${Region}:${Account}:usagelimit:${UsageLimitId}`
- CloudFormation: `AWS::Redshift::UsageLimit`
- 7 operations, 3 threats, 2 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AcceptReservedNodeExchange` | DOCUMENTATION | [ReservedNode](#reservednode) |  |
| `AddPartner` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `AssociateDataShareConsumer` | DOCUMENTATION, DATA_PERIMETER | [DataShare](#datashare) | [Mitigation.REDSHIFT.1](#mitigationredshift1), [Mitigation.REDSHIFT.DataShare.1](#mitigationredshiftdatashare1), [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2), [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2) |
| `AuthorizeClusterSecurityGroupIngress` | DOCUMENTATION | [ClusterSecurityGroup](#clustersecuritygroup), [SecuritygroupingressEc2securitygroup](#securitygroupingressec2securitygroup) |  |
| `AuthorizeDataShare` | DOCUMENTATION, DATA_PERIMETER | [DataShare](#datashare) | [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2) |
| `AuthorizeEndpointAccess` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14) |
| `AuthorizeSnapshotAccess` | DOCUMENTATION, DATA_PERIMETER | [ClusterSnapshot](#clustersnapshot) | [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2) |
| `BatchDeleteClusterSnapshots` | DOCUMENTATION, DATA_PERIMETER | [ClusterSnapshot](#clustersnapshot) |  |
| `BatchModifyClusterSnapshots` | DOCUMENTATION, DATA_PERIMETER | [ClusterSnapshot](#clustersnapshot) |  |
| `CancelResize` | DOCUMENTATION | [Cluster](#cluster) |  |
| `CopyClusterSnapshot` | DOCUMENTATION | [ClusterSnapshot](#clustersnapshot) | [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3) |
| `CreateAuthenticationProfile` | DOCUMENTATION, DATA_PERIMETER | [AuthenticationProfile](#authenticationprofile) | [Mitigation.REDSHIFT.2](#mitigationredshift2), [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1) |
| `CreateCluster` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2), [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3), [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4), [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6), [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9), [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10), [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12), [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15), [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16), [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17), [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |
| `CreateClusterParameterGroup` | DOCUMENTATION, DATA_PERIMETER | [ClusterParameterGroup](#clusterparametergroup) | [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1) |
| `CreateClusterSecurityGroup` | DOCUMENTATION | [ClusterSecurityGroup](#clustersecuritygroup) |  |
| `CreateClusterSnapshot` | DOCUMENTATION | [ClusterSnapshot](#clustersnapshot) | [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3) |
| `CreateClusterSubnetGroup` | DOCUMENTATION, DATA_PERIMETER | [ClusterSubnetGroup](#clustersubnetgroup) | [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1), [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2) |
| `CreateCustomDomainAssociation` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `CreateEndpointAccess` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.7](#mitigationredshiftcluster7), [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14), [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |
| `CreateEventSubscription` | DOCUMENTATION, DATA_PERIMETER | [EventSubscription](#eventsubscription) | [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1) |
| `CreateHsmClientCertificate` | DOCUMENTATION, DATA_PERIMETER | [HsmClientCertificate](#hsmclientcertificate) | [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1) |
| `CreateHsmConfiguration` | DOCUMENTATION | [HsmConfiguration](#hsmconfiguration) | [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1) |
| `CreateIntegration` | DOCUMENTATION | [Integration](#integration) | [Mitigation.REDSHIFT.1](#mitigationredshift1), [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1), [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2), [Mitigation.REDSHIFT.Namespace.1](#mitigationredshiftnamespace1), [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2), [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3) |
| `CreateQev2IdcApplication` | DOCUMENTATION | [Qev2IdcApplication](#qev2idcapplication) | [Mitigation.REDSHIFT.Qev2IdcApplication.1](#mitigationredshiftqev2idcapplication1), [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2) |
| `CreateRedshiftIdcApplication` | DOCUMENTATION, DATA_PERIMETER | [RedshiftIdcApplication](#redshiftidcapplication) | [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1), [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2), [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3) |
| `CreateScheduledAction` | DOCUMENTATION, DATA_PERIMETER | [ScheduledAction](#scheduledaction) | [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1) |
| `CreateSnapshotCopyGrant` | DOCUMENTATION, DATA_PERIMETER | [SnapshotCopyGrant](#snapshotcopygrant) | [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1), [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2) |
| `CreateSnapshotSchedule` | DOCUMENTATION, DATA_PERIMETER | [SnapshotSchedule](#snapshotschedule) | [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1) |
| `CreateTags` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [ClusterParameterGroup](#clusterparametergroup), [ClusterSecurityGroup](#clustersecuritygroup), [ClusterSnapshot](#clustersnapshot), [ClusterSubnetGroup](#clustersubnetgroup), [EventSubscription](#eventsubscription), [HsmClientCertificate](#hsmclientcertificate), [HsmConfiguration](#hsmconfiguration), [Integration](#integration), [SecuritygroupingressCidr](#securitygroupingresscidr), [SecuritygroupingressEc2securitygroup](#securitygroupingressec2securitygroup), [SnapshotCopyGrant](#snapshotcopygrant), [SnapshotSchedule](#snapshotschedule), [UsageLimit](#usagelimit) | [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17), [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1), [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3), [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2), [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1), [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1), [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1), [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2), [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2), [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1), [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1) |
| `CreateUsageLimit` | DOCUMENTATION, DATA_PERIMETER | [UsageLimit](#usagelimit) | [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1), [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2) |
| `DeauthorizeDataShare` | DOCUMENTATION, DATA_PERIMETER | [DataShare](#datashare) | [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2) |
| `DeleteAuthenticationProfile` | DOCUMENTATION, DATA_PERIMETER | [AuthenticationProfile](#authenticationprofile) |  |
| `DeleteCluster` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12) |
| `DeleteClusterParameterGroup` | DOCUMENTATION, DATA_PERIMETER | [ClusterParameterGroup](#clusterparametergroup) |  |
| `DeleteClusterSecurityGroup` | DOCUMENTATION | [ClusterSecurityGroup](#clustersecuritygroup) |  |
| `DeleteClusterSnapshot` | DOCUMENTATION | [ClusterSnapshot](#clustersnapshot) |  |
| `DeleteClusterSubnetGroup` | DOCUMENTATION, DATA_PERIMETER | [ClusterSubnetGroup](#clustersubnetgroup) |  |
| `DeleteCustomDomainAssociation` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DeleteEndpointAccess` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DeleteEventSubscription` | DOCUMENTATION, DATA_PERIMETER | [EventSubscription](#eventsubscription) |  |
| `DeleteHsmClientCertificate` | DOCUMENTATION, DATA_PERIMETER | [HsmClientCertificate](#hsmclientcertificate) |  |
| `DeleteHsmConfiguration` | DOCUMENTATION | [HsmConfiguration](#hsmconfiguration) |  |
| `DeleteIntegration` | DOCUMENTATION | [Integration](#integration) |  |
| `DeletePartner` | DOCUMENTATION | [Cluster](#cluster) |  |
| `DeleteQev2IdcApplication` | DOCUMENTATION | [Qev2IdcApplication](#qev2idcapplication) |  |
| `DeleteRedshiftIdcApplication` | DOCUMENTATION, DATA_PERIMETER | [RedshiftIdcApplication](#redshiftidcapplication) |  |
| `DeleteResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Namespace](#namespace) |  |
| `DeleteScheduledAction` | DOCUMENTATION, DATA_PERIMETER | [ScheduledAction](#scheduledaction) |  |
| `DeleteSnapshotCopyGrant` | DOCUMENTATION, DATA_PERIMETER | [SnapshotCopyGrant](#snapshotcopygrant) |  |
| `DeleteSnapshotSchedule` | DOCUMENTATION, DATA_PERIMETER | [SnapshotSchedule](#snapshotschedule) |  |
| `DeleteTags` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [ClusterParameterGroup](#clusterparametergroup), [ClusterSecurityGroup](#clustersecuritygroup), [ClusterSnapshot](#clustersnapshot), [ClusterSubnetGroup](#clustersubnetgroup), [EventSubscription](#eventsubscription), [HsmClientCertificate](#hsmclientcertificate), [HsmConfiguration](#hsmconfiguration), [Integration](#integration), [SecuritygroupingressCidr](#securitygroupingresscidr), [SecuritygroupingressEc2securitygroup](#securitygroupingressec2securitygroup), [SnapshotCopyGrant](#snapshotcopygrant), [SnapshotSchedule](#snapshotschedule), [UsageLimit](#usagelimit) | [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17), [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1), [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3), [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2), [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1), [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1), [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1), [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2), [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2), [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3), [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2), [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1), [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1) |
| `DeleteUsageLimit` | DOCUMENTATION, DATA_PERIMETER | [UsageLimit](#usagelimit) | [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2) |
| `DeregisterNamespace` | DOCUMENTATION, DATA_PERIMETER | [Namespace](#namespace) | [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2) |
| `DescribeAccountAttributes` | DOCUMENTATION, DATA_PERIMETER | [AccountAttribute](#accountattribute) |  |
| `DescribeAuthenticationProfiles` | DOCUMENTATION, DATA_PERIMETER | [AuthenticationProfile](#authenticationprofile) | [Mitigation.REDSHIFT.2](#mitigationredshift2), [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1) |
| `DescribeClusterDbRevisions` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DescribeClusterParameterGroups` | DOCUMENTATION, DATA_PERIMETER | [ClusterParameterGroup](#clusterparametergroup) | [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1) |
| `DescribeClusterParameters` | DOCUMENTATION, DATA_PERIMETER | [ClusterParameterGroup](#clusterparametergroup) |  |
| `DescribeClusterSecurityGroups` | DOCUMENTATION | [ClusterSecurityGroup](#clustersecuritygroup) |  |
| `DescribeClusterSnapshots` | DOCUMENTATION, DATA_PERIMETER | [ClusterSnapshot](#clustersnapshot) | [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2), [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3) |
| `DescribeClusterSubnetGroups` | DOCUMENTATION, DATA_PERIMETER | [ClusterSubnetGroup](#clustersubnetgroup) | [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1), [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2) |
| `DescribeClusterTracks` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DescribeClusterVersions` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DescribeClusters` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1), [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2), [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3), [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4), [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5), [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6), [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9), [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12), [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15), [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17), [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |
| `DescribeCustomDomainAssociations` | DOCUMENTATION | [Cluster](#cluster) |  |
| `DescribeDataShares` | DOCUMENTATION, DATA_PERIMETER | [DataShare](#datashare) | [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2) |
| `DescribeDataSharesForConsumer` | DOCUMENTATION, DATA_PERIMETER | [DataShare](#datashare) |  |
| `DescribeDataSharesForProducer` | DOCUMENTATION, DATA_PERIMETER | [DataShare](#datashare) | [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2) |
| `DescribeDefaultClusterParameters` | DOCUMENTATION, DATA_PERIMETER | [ClusterParameterGroup](#clusterparametergroup) |  |
| `DescribeEndpointAccess` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |
| `DescribeEndpointAuthorization` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14) |
| `DescribeEventCategories` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [ClusterParameterGroup](#clusterparametergroup), [ClusterSecurityGroup](#clustersecuritygroup), [ClusterSnapshot](#clustersnapshot), [ScheduledAction](#scheduledaction) |  |
| `DescribeEventSubscriptions` | DOCUMENTATION, DATA_PERIMETER | [EventSubscription](#eventsubscription) | [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1) |
| `DescribeEvents` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [ClusterParameterGroup](#clusterparametergroup), [ClusterSecurityGroup](#clustersecuritygroup), [ClusterSnapshot](#clustersnapshot), [ScheduledAction](#scheduledaction) |  |
| `DescribeHsmClientCertificates` | DOCUMENTATION, DATA_PERIMETER | [HsmClientCertificate](#hsmclientcertificate) | [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1) |
| `DescribeHsmConfigurations` | DOCUMENTATION, DATA_PERIMETER | [HsmConfiguration](#hsmconfiguration) | [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1) |
| `DescribeInboundIntegrations` | DOCUMENTATION, DATA_PERIMETER | [Integration](#integration) |  |
| `DescribeIntegrations` | DOCUMENTATION, DATA_PERIMETER | [Integration](#integration) | [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1), [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2) |
| `DescribeLoggingStatus` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1), [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5), [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10), [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13) |
| `DescribeNodeConfigurationOptions` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DescribeOrderableClusterOptions` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DescribePartners` | DOCUMENTATION | [Cluster](#cluster) |  |
| `DescribeQev2IdcApplications` | DOCUMENTATION | [Qev2IdcApplication](#qev2idcapplication) | [Mitigation.REDSHIFT.Qev2IdcApplication.1](#mitigationredshiftqev2idcapplication1), [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2) |
| `DescribeRedshiftIdcApplications` | DOCUMENTATION, DATA_PERIMETER | [RedshiftIdcApplication](#redshiftidcapplication) | [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1), [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2), [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3) |
| `DescribeReservedNodeExchangeStatus` | DOCUMENTATION | [ReservedNode](#reservednode) |  |
| `DescribeReservedNodeOfferings` | DOCUMENTATION, DATA_PERIMETER | [ReservedNode](#reservednode) |  |
| `DescribeReservedNodes` | DOCUMENTATION, DATA_PERIMETER | [ReservedNode](#reservednode) |  |
| `DescribeResize` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DescribeScheduledActions` | DOCUMENTATION, DATA_PERIMETER | [ScheduledAction](#scheduledaction) | [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1) |
| `DescribeSnapshotCopyGrants` | DOCUMENTATION, DATA_PERIMETER | [SnapshotCopyGrant](#snapshotcopygrant) | [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1), [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2) |
| `DescribeSnapshotSchedules` | DOCUMENTATION, DATA_PERIMETER | [SnapshotSchedule](#snapshotschedule) | [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1) |
| `DescribeStorage` | DOCUMENTATION, DATA_PERIMETER | [Storage](#storage) |  |
| `DescribeTableRestoreStatus` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DescribeTags` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [ClusterParameterGroup](#clusterparametergroup), [ClusterSecurityGroup](#clustersecuritygroup), [ClusterSnapshot](#clustersnapshot), [ClusterSubnetGroup](#clustersubnetgroup), [EventSubscription](#eventsubscription), [HsmClientCertificate](#hsmclientcertificate), [HsmConfiguration](#hsmconfiguration), [Integration](#integration), [SecuritygroupingressCidr](#securitygroupingresscidr), [SecuritygroupingressEc2securitygroup](#securitygroupingressec2securitygroup), [SnapshotCopyGrant](#snapshotcopygrant), [SnapshotSchedule](#snapshotschedule), [UsageLimit](#usagelimit) | [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17), [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1), [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3), [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2), [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1), [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1), [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1), [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2), [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2), [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1), [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1) |
| `DescribeUsageLimits` | DOCUMENTATION, DATA_PERIMETER | [UsageLimit](#usagelimit) | [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1), [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2) |
| `DisableLogging` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1), [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5) |
| `DisableSnapshotCopy` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `DisassociateDataShareConsumer` | DOCUMENTATION, DATA_PERIMETER | [DataShare](#datashare) |  |
| `EnableLogging` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1), [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5), [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10), [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13) |
| `EnableSnapshotCopy` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12) |
| `FailoverPrimaryCompute` | DOCUMENTATION | [Cluster](#cluster) |  |
| `GetClusterCredentials` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.2](#mitigationredshift2), [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1), [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6), [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11), [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16) |
| `GetClusterCredentialsWithIAM` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.2](#mitigationredshift2), [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1), [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6), [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11), [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16) |
| `GetIdentityCenterAuthToken` | DOCUMENTATION | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6), [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11), [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16), [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2) |
| `GetReservedNodeExchangeConfigurationOptions` | DOCUMENTATION | [ReservedNode](#reservednode) |  |
| `GetReservedNodeExchangeOfferings` | DOCUMENTATION | [ReservedNode](#reservednode) |  |
| `GetResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Namespace](#namespace) | [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2), [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3) |
| `ListRecommendations` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `ModifyAquaConfiguration` | DOCUMENTATION | [Cluster](#cluster) |  |
| `ModifyAuthenticationProfile` | DOCUMENTATION, DATA_PERIMETER | [AuthenticationProfile](#authenticationprofile) | [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1) |
| `ModifyCluster` | DOCUMENTATION | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1), [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3), [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4), [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6), [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9), [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12), [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15), [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |
| `ModifyClusterDbRevision` | DOCUMENTATION | [Cluster](#cluster) |  |
| `ModifyClusterIamRoles` | DOCUMENTATION | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2) |
| `ModifyClusterMaintenance` | DOCUMENTATION | [Cluster](#cluster) |  |
| `ModifyClusterParameterGroup` | DOCUMENTATION, DATA_PERIMETER | [ClusterParameterGroup](#clusterparametergroup) | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1), [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15) |
| `ModifyClusterSnapshot` | DOCUMENTATION, DATA_PERIMETER | [ClusterSnapshot](#clustersnapshot) |  |
| `ModifyClusterSnapshotSchedule` | DOCUMENTATION | [Cluster](#cluster) |  |
| `ModifyClusterSubnetGroup` | DOCUMENTATION, DATA_PERIMETER | [ClusterSubnetGroup](#clustersubnetgroup) | [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4), [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9), [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1) |
| `ModifyCustomDomainAssociation` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `ModifyEndpointAccess` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |
| `ModifyEventSubscription` | DOCUMENTATION, DATA_PERIMETER | [EventSubscription](#eventsubscription) |  |
| `ModifyIntegration` | DOCUMENTATION | [Integration](#integration) |  |
| `ModifyLakehouseConfiguration` | DOCUMENTATION | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11), [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16) |
| `ModifyQev2IdcApplication` | DOCUMENTATION | [Qev2IdcApplication](#qev2idcapplication) |  |
| `ModifyRedshiftIdcApplication` | DOCUMENTATION, DATA_PERIMETER | [RedshiftIdcApplication](#redshiftidcapplication) | [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1), [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2) |
| `ModifyScheduledAction` | DOCUMENTATION, DATA_PERIMETER | [ScheduledAction](#scheduledaction) | [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1) |
| `ModifySnapshotCopyRetentionPeriod` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12) |
| `ModifySnapshotSchedule` | DOCUMENTATION, DATA_PERIMETER | [SnapshotSchedule](#snapshotschedule) |  |
| `ModifyUsageLimit` | DOCUMENTATION, DATA_PERIMETER | [UsageLimit](#usagelimit) | [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2) |
| `PauseCluster` | DOCUMENTATION | [Cluster](#cluster) |  |
| `PurchaseReservedNodeOffering` | DOCUMENTATION | [ReservedNode](#reservednode) |  |
| `PutResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [Namespace](#namespace) | [Mitigation.REDSHIFT.2](#mitigationredshift2), [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2), [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3) |
| `RebootCluster` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster) |  |
| `RegisterNamespace` | DOCUMENTATION, DATA_PERIMETER | [Namespace](#namespace) | [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2) |
| `RejectDataShare` | DOCUMENTATION | [DataShare](#datashare) |  |
| `ResetClusterParameterGroup` | DOCUMENTATION, DATA_PERIMETER | [ClusterParameterGroup](#clusterparametergroup) | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1), [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15) |
| `ResizeCluster` | DOCUMENTATION | [Cluster](#cluster) |  |
| `RestoreFromClusterSnapshot` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [ClusterSnapshot](#clustersnapshot) | [Mitigation.REDSHIFT.1](#mitigationredshift1), [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2), [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3), [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4), [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6), [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9), [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10), [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11), [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12), [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15), [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16), [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17), [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18), [Mitigation.REDSHIFT.ClusterSnapshot.1](#mitigationredshiftclustersnapshot1), [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2) |
| `RestoreTableFromClusterSnapshot` | DOCUMENTATION, DATA_PERIMETER | [Cluster](#cluster), [ClusterSnapshot](#clustersnapshot) |  |
| `ResumeCluster` | DOCUMENTATION | [Cluster](#cluster) |  |
| `RevokeClusterSecurityGroupIngress` | DOCUMENTATION | [ClusterSecurityGroup](#clustersecuritygroup), [SecuritygroupingressEc2securitygroup](#securitygroupingressec2securitygroup) |  |
| `RevokeEndpointAccess` | DOCUMENTATION | [Cluster](#cluster) | [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14) |
| `RevokeSnapshotAccess` | DOCUMENTATION, DATA_PERIMETER | [ClusterSnapshot](#clustersnapshot) | [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2) |
| `RotateEncryptionKey` | DOCUMENTATION | [Cluster](#cluster) |  |
| `UpdatePartnerStatus` | DOCUMENTATION | [Cluster](#cluster) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (23 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | yes | [Mitigation.REDSHIFT.Cluster.8](#mitigationredshiftcluster8) |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | yes | [Mitigation.REDSHIFT.Cluster.6](#mitigationredshiftcluster6) |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | yes | [Mitigation.REDSHIFT.Cluster.1](#mitigationredshiftcluster1) |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | yes | [Mitigation.REDSHIFT.Cluster.3](#mitigationredshiftcluster3) |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | yes | [Mitigation.REDSHIFT.Cluster.12](#mitigationredshiftcluster12) |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | yes | [Mitigation.REDSHIFT.Namespace.3](#mitigationredshiftnamespace3) |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | yes | [Mitigation.REDSHIFT.UsageLimit.2](#mitigationredshiftusagelimit2) |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | yes | [Mitigation.REDSHIFT.Cluster.5](#mitigationredshiftcluster5) |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | yes | [Mitigation.REDSHIFT.Cluster.15](#mitigationredshiftcluster15) |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | yes | [Mitigation.REDSHIFT.Cluster.11](#mitigationredshiftcluster11) |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.REDSHIFT.2](#mitigationredshift2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.REDSHIFT.Cluster.14](#mitigationredshiftcluster14), [Mitigation.REDSHIFT.ClusterSnapshot.2](#mitigationredshiftclustersnapshot2), [Mitigation.REDSHIFT.DataShare.2](#mitigationredshiftdatashare2), [Mitigation.REDSHIFT.Namespace.2](#mitigationredshiftnamespace2) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.REDSHIFT.Cluster.10](#mitigationredshiftcluster10), [Mitigation.REDSHIFT.Integration.1](#mitigationredshiftintegration1), [Mitigation.REDSHIFT.SnapshotCopyGrant.1](#mitigationredshiftsnapshotcopygrant1) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | yes | [Mitigation.REDSHIFT.Cluster.9](#mitigationredshiftcluster9) |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | yes | [Mitigation.REDSHIFT.ClusterSubnetGroup.1](#mitigationredshiftclustersubnetgroup1) |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | yes | [Mitigation.REDSHIFT.Cluster.4](#mitigationredshiftcluster4) |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | yes | [Mitigation.REDSHIFT.Cluster.13](#mitigationredshiftcluster13) |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.REDSHIFT.Cluster.7](#mitigationredshiftcluster7), [Mitigation.REDSHIFT.ClusterSnapshot.1](#mitigationredshiftclustersnapshot1), [Mitigation.REDSHIFT.DataShare.1](#mitigationredshiftdatashare1), [Mitigation.REDSHIFT.Namespace.1](#mitigationredshiftnamespace1) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.REDSHIFT.1](#mitigationredshift1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.REDSHIFT.Cluster.17](#mitigationredshiftcluster17), [Mitigation.REDSHIFT.ClusterParameterGroup.1](#mitigationredshiftclusterparametergroup1), [Mitigation.REDSHIFT.ClusterSnapshot.3](#mitigationredshiftclustersnapshot3), [Mitigation.REDSHIFT.ClusterSubnetGroup.2](#mitigationredshiftclustersubnetgroup2), [Mitigation.REDSHIFT.EventSubscription.1](#mitigationredshifteventsubscription1), [Mitigation.REDSHIFT.HsmClientCertificate.1](#mitigationredshifthsmclientcertificate1), [Mitigation.REDSHIFT.HsmConfiguration.1](#mitigationredshifthsmconfiguration1), [Mitigation.REDSHIFT.Integration.2](#mitigationredshiftintegration2), [Mitigation.REDSHIFT.Qev2IdcApplication.2](#mitigationredshiftqev2idcapplication2), [Mitigation.REDSHIFT.RedshiftIdcApplication.3](#mitigationredshiftredshiftidcapplication3), [Mitigation.REDSHIFT.SnapshotCopyGrant.2](#mitigationredshiftsnapshotcopygrant2), [Mitigation.REDSHIFT.SnapshotSchedule.1](#mitigationredshiftsnapshotschedule1), [Mitigation.REDSHIFT.UsageLimit.1](#mitigationredshiftusagelimit1) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.REDSHIFT.Cluster.2](#mitigationredshiftcluster2), [Mitigation.REDSHIFT.RedshiftIdcApplication.1](#mitigationredshiftredshiftidcapplication1), [Mitigation.REDSHIFT.ScheduledAction.1](#mitigationredshiftscheduledaction1) |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | yes | [Mitigation.REDSHIFT.Cluster.18](#mitigationredshiftcluster18) |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | yes | [Mitigation.REDSHIFT.AuthenticationProfile.1](#mitigationredshiftauthenticationprofile1), [Mitigation.REDSHIFT.Cluster.16](#mitigationredshiftcluster16), [Mitigation.REDSHIFT.Qev2IdcApplication.1](#mitigationredshiftqev2idcapplication1), [Mitigation.REDSHIFT.RedshiftIdcApplication.2](#mitigationredshiftredshiftidcapplication2) |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | — |  |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery) | [Threat.REDSHIFT.Cluster.14](#threatredshiftcluster14), [Threat.REDSHIFT.Cluster.19](#threatredshiftcluster19), [Threat.REDSHIFT.Cluster.23](#threatredshiftcluster23), [Threat.REDSHIFT.Cluster.26](#threatredshiftcluster26), [Threat.REDSHIFT.RedshiftIdcApplication.4](#threatredshiftredshiftidcapplication4) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.REDSHIFT.1](#threatredshift1), [Threat.REDSHIFT.2](#threatredshift2), [Threat.REDSHIFT.Cluster.2](#threatredshiftcluster2), [Threat.REDSHIFT.Cluster.8](#threatredshiftcluster8), [Threat.REDSHIFT.Cluster.9](#threatredshiftcluster9), [Threat.REDSHIFT.Cluster.10](#threatredshiftcluster10), [Threat.REDSHIFT.Cluster.11](#threatredshiftcluster11), [Threat.REDSHIFT.Cluster.15](#threatredshiftcluster15), [Threat.REDSHIFT.Cluster.20](#threatredshiftcluster20), [Threat.REDSHIFT.Cluster.23](#threatredshiftcluster23), [Threat.REDSHIFT.Cluster.26](#threatredshiftcluster26), [Threat.REDSHIFT.ClusterSnapshot.2](#threatredshiftclustersnapshot2), [Threat.REDSHIFT.ClusterSnapshot.3](#threatredshiftclustersnapshot3), [Threat.REDSHIFT.DataShare.1](#threatredshiftdatashare1), [Threat.REDSHIFT.DataShare.2](#threatredshiftdatashare2), [Threat.REDSHIFT.Integration.3](#threatredshiftintegration3), [Threat.REDSHIFT.Namespace.1](#threatredshiftnamespace1), [Threat.REDSHIFT.Namespace.2](#threatredshiftnamespace2), [Threat.REDSHIFT.RedshiftIdcApplication.4](#threatredshiftredshiftidcapplication4), [Threat.REDSHIFT.SnapshotCopyGrant.3](#threatredshiftsnapshotcopygrant3) |
| [Data Destruction](../threat-impacts.md#data-destruction) | [Threat.REDSHIFT.Cluster.1](#threatredshiftcluster1), [Threat.REDSHIFT.Cluster.3](#threatredshiftcluster3), [Threat.REDSHIFT.Cluster.16](#threatredshiftcluster16), [Threat.REDSHIFT.Cluster.17](#threatredshiftcluster17), [Threat.REDSHIFT.DataShare.2](#threatredshiftdatashare2) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.REDSHIFT.Cluster.5](#threatredshiftcluster5), [Threat.REDSHIFT.Integration.1](#threatredshiftintegration1), [Threat.REDSHIFT.SnapshotCopyGrant.1](#threatredshiftsnapshotcopygrant1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.REDSHIFT.1](#threatredshift1), [Threat.REDSHIFT.2](#threatredshift2), [Threat.REDSHIFT.Cluster.2](#threatredshiftcluster2), [Threat.REDSHIFT.Cluster.9](#threatredshiftcluster9), [Threat.REDSHIFT.Cluster.10](#threatredshiftcluster10), [Threat.REDSHIFT.Cluster.11](#threatredshiftcluster11), [Threat.REDSHIFT.Cluster.15](#threatredshiftcluster15), [Threat.REDSHIFT.Cluster.20](#threatredshiftcluster20), [Threat.REDSHIFT.Cluster.25](#threatredshiftcluster25), [Threat.REDSHIFT.Cluster.27](#threatredshiftcluster27), [Threat.REDSHIFT.ClusterSnapshot.3](#threatredshiftclustersnapshot3), [Threat.REDSHIFT.DataShare.1](#threatredshiftdatashare1), [Threat.REDSHIFT.DataShare.2](#threatredshiftdatashare2), [Threat.REDSHIFT.Namespace.1](#threatredshiftnamespace1), [Threat.REDSHIFT.Namespace.2](#threatredshiftnamespace2), [Threat.REDSHIFT.RedshiftIdcApplication.4](#threatredshiftredshiftidcapplication4) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.REDSHIFT.Cluster.4](#threatredshiftcluster4), [Threat.REDSHIFT.Cluster.6](#threatredshiftcluster6), [Threat.REDSHIFT.Cluster.8](#threatredshiftcluster8), [Threat.REDSHIFT.Cluster.21](#threatredshiftcluster21), [Threat.REDSHIFT.Cluster.24](#threatredshiftcluster24), [Threat.REDSHIFT.Cluster.25](#threatredshiftcluster25), [Threat.REDSHIFT.Cluster.27](#threatredshiftcluster27), [Threat.REDSHIFT.ClusterParameterGroup.1](#threatredshiftclusterparametergroup1), [Threat.REDSHIFT.ClusterSnapshot.1](#threatredshiftclustersnapshot1), [Threat.REDSHIFT.ClusterSubnetGroup.1](#threatredshiftclustersubnetgroup1), [Threat.REDSHIFT.EventSubscription.1](#threatredshifteventsubscription1), [Threat.REDSHIFT.HsmClientCertificate.1](#threatredshifthsmclientcertificate1), [Threat.REDSHIFT.HsmConfiguration.1](#threatredshifthsmconfiguration1), [Threat.REDSHIFT.Integration.2](#threatredshiftintegration2), [Threat.REDSHIFT.Integration.3](#threatredshiftintegration3), [Threat.REDSHIFT.Qev2IdcApplication.1](#threatredshiftqev2idcapplication1), [Threat.REDSHIFT.RedshiftIdcApplication.1](#threatredshiftredshiftidcapplication1), [Threat.REDSHIFT.SnapshotCopyGrant.2](#threatredshiftsnapshotcopygrant2), [Threat.REDSHIFT.SnapshotCopyGrant.3](#threatredshiftsnapshotcopygrant3), [Threat.REDSHIFT.SnapshotSchedule.1](#threatredshiftsnapshotschedule1), [Threat.REDSHIFT.UsageLimit.1](#threatredshiftusagelimit1), [Threat.REDSHIFT.UsageLimit.2](#threatredshiftusagelimit2), [Threat.REDSHIFT.UsageLimit.3](#threatredshiftusagelimit3) |
| [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Threat.REDSHIFT.Cluster.12](#threatredshiftcluster12), [Threat.REDSHIFT.Cluster.28](#threatredshiftcluster28), [Threat.REDSHIFT.ClusterSubnetGroup.2](#threatredshiftclustersubnetgroup2) |
| [Financial Theft](../threat-impacts.md#financial-theft) | [Threat.REDSHIFT.ScheduledAction.1](#threatredshiftscheduledaction1) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.REDSHIFT.Cluster.1](#threatredshiftcluster1), [Threat.REDSHIFT.Cluster.3](#threatredshiftcluster3), [Threat.REDSHIFT.Cluster.5](#threatredshiftcluster5), [Threat.REDSHIFT.Cluster.17](#threatredshiftcluster17), [Threat.REDSHIFT.SnapshotCopyGrant.1](#threatredshiftsnapshotcopygrant1) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.REDSHIFT.AuthenticationProfile.1](#threatredshiftauthenticationprofile1), [Threat.REDSHIFT.AuthenticationProfile.2](#threatredshiftauthenticationprofile2), [Threat.REDSHIFT.Cluster.7](#threatredshiftcluster7), [Threat.REDSHIFT.Cluster.14](#threatredshiftcluster14), [Threat.REDSHIFT.Cluster.15](#threatredshiftcluster15), [Threat.REDSHIFT.Cluster.18](#threatredshiftcluster18), [Threat.REDSHIFT.Cluster.19](#threatredshiftcluster19), [Threat.REDSHIFT.Cluster.20](#threatredshiftcluster20), [Threat.REDSHIFT.Cluster.22](#threatredshiftcluster22), [Threat.REDSHIFT.DataShare.2](#threatredshiftdatashare2), [Threat.REDSHIFT.Namespace.2](#threatredshiftnamespace2), [Threat.REDSHIFT.Qev2IdcApplication.2](#threatredshiftqev2idcapplication2), [Threat.REDSHIFT.RedshiftIdcApplication.2](#threatredshiftredshiftidcapplication2), [Threat.REDSHIFT.RedshiftIdcApplication.3](#threatredshiftredshiftidcapplication3), [Threat.REDSHIFT.RedshiftIdcApplication.4](#threatredshiftredshiftidcapplication4), [Threat.REDSHIFT.ScheduledAction.1](#threatredshiftscheduledaction1) |
| [Lateral Movement](../threat-impacts.md#lateral-movement) | [Threat.REDSHIFT.Cluster.13](#threatredshiftcluster13) |
| [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Threat.REDSHIFT.Cluster.7](#threatredshiftcluster7), [Threat.REDSHIFT.Namespace.3](#threatredshiftnamespace3) |
| [Service Stop](../threat-impacts.md#service-stop) | [Threat.REDSHIFT.ScheduledAction.1](#threatredshiftscheduledaction1) |
