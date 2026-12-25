# Amazon S3 Control (s3-control) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

Amazon S3 Control provides the control plane for account-level and cross-bucket management capabilities of Amazon S3. Administrators use it to govern how stored data is accessed, processed, and analyzed at scale, rather than working with individual objects.

45 threats and 43 mitigations across 11 resource types and 97 API operations. 14 of 38 mitigation goals are covered, implemented by 134 implementations.

Source service model: [s3-control](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/s3-control/service/2018-08-20/s3-control-2018-08-20.json)

---

## Threat Summary

### [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.AccessPoint.6](#threats3-controlaccesspoint6) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon S3 access point through its resource-based policy, may be able to cause that AWS service to interact with the access point using the principal's data or context. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5) |
| [Threat.S3-CONTROL.MultiRegionAccessPoint.5](#threats3-controlmultiregionaccesspoint5) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon S3 Multi-Region Access Point through its resource-based policy, may be able to cause that AWS service to interact with the Multi-Region Access Point using the principal's data or context. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5) |
| [Threat.S3-CONTROL.ObjectLambdaAccessPoint.5](#threats3-controlobjectlambdaaccesspoint5) | Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon S3 Object Lambda Access Point through its resource-based policy, may be able to cause that AWS service to interact with the Object Lambda Access Point using the principal's data or context. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3) |

### [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.Job.1](#threats3-controljob1) | IAM principal, with IAM permissions to create an Amazon S3 job's generated manifest, object copy, and updated object, can encrypt the generated manifest, object copies, and updated objects with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2) |
| [Threat.S3-CONTROL.StorageLensConfiguration.2](#threats3-controlstoragelensconfiguration2) | IAM principal, with IAM permissions to create or modify an Amazon S3 Storage Lens configuration's default metrics report export file, default metrics report table, expanded prefixes metrics report export file, and expanded prefixes metrics report table, can encrypt the default and expanded prefixes metrics report export files and tables with key material outside the AWS account owner's control. | [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Mitigation.S3-CONTROL.StorageLensConfiguration.2](#mitigations3-controlstoragelensconfiguration2) |

### [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.Bucket.3](#threats3-controlbucket3) | IAM principal, with IAM permissions to create or modify an Amazon S3 on Outposts bucket that supports replication metrics, can create or configure the bucket without replication metrics enabled. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6) |
| [Threat.S3-CONTROL.ObjectLambdaAccessPoint.2](#threats3-controlobjectlambdaaccesspoint2) | IAM principal, with IAM permissions to create or modify an Amazon S3 Object Lambda Access Point that supports Amazon CloudWatch request metrics, can create or configure the Object Lambda Access Point without CloudWatch request metrics enabled. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4) |
| [Threat.S3-CONTROL.StorageLensConfiguration.4](#threats3-controlstoragelensconfiguration4) | IAM principal, with IAM permissions to create or modify an Amazon S3 Storage Lens configuration that supports advanced metrics, prefix aggregation and CloudWatch publishing, can create or configure the Storage Lens configuration without advanced metrics, prefix aggregation and CloudWatch publishing enabled. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1), [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4) |

### [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.AccessGrantsInstance.2](#threats3-controlaccessgrantsinstance2) | Threat actor, with knowledge of a flawed external identity provider configuration in IAM or IAM Identity Center that federates identities to the Amazon S3 Access Grants instance, can take advantage of the flawed external identity provider configuration to gain unauthorized access to the Access Grants instance and the Amazon S3 data its grants cover. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.1](#threats3-control1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon S3 service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.S3-CONTROL.2](#mitigations3-control2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.AccessGrant.2](#threats3-controlaccessgrant2) | Untrusted IAM principal, that has been granted access to my Amazon S3 Access Grants instance's access grant through its resource-based policy, can use my access grant. | [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1) |
| [Threat.S3-CONTROL.AccessGrantsInstance.5](#threats3-controlaccessgrantsinstance5) | Untrusted IAM principal, that has been granted access to my Amazon S3 Access Grants instance through its resource-based policy, can use my Access Grants instance. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3) |
| [Threat.S3-CONTROL.AccessPoint.5](#threats3-controlaccesspoint5) | Untrusted IAM principal, that has been granted access to my Amazon S3 access point through its resource-based policy, can use my access point. | [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4) |
| [Threat.S3-CONTROL.Bucket.6](#threats3-controlbucket6) | Untrusted IAM principal, that has been granted access to my Amazon S3 on Outposts bucket through its resource-based policy, can use my Amazon S3 on Outposts bucket. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4) |
| [Threat.S3-CONTROL.MultiRegionAccessPoint.4](#threats3-controlmultiregionaccesspoint4) | Untrusted IAM principal, that has been granted access to my Amazon S3 Multi-Region Access Point through its resource-based policy, can use my Multi-Region Access Point. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4) |
| [Threat.S3-CONTROL.ObjectLambdaAccessPoint.4](#threats3-controlobjectlambdaaccesspoint4) | Untrusted IAM principal, that has been granted access to my Amazon S3 Object Lambda Access Point through its resource-based policy, can use my Object Lambda Access Point. | [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.AccessGrantsLocation.2](#threats3-controlaccessgrantslocation2) | Untrusted IAM principal, that has been granted access to my Amazon S3 Access Grants instance's Access Grants location IAM role through its trust policy, can assume my IAM role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1) |
| [Threat.S3-CONTROL.Bucket.7](#threats3-controlbucket7) | Untrusted IAM principal, that has been granted access to my Amazon S3 on Outposts bucket's IAM replication service role through its trust policy, can assume my replication service role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1) |
| [Threat.S3-CONTROL.Job.4](#threats3-controljob4) | Untrusted IAM principal, that has been granted access to my Amazon S3 job's Batch Operations IAM role through its trust policy, can assume my Batch Operations IAM role and act with its permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1) |

### [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.Job.3](#threats3-controljob3) | IAM principal, with IAM permissions to create an Amazon S3 job's object copy, can encrypt the object copy with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle. | [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2) |

### [Monitoring disablement](../potential-threats.md#monitoring-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.Bucket.1](#threats3-controlbucket1) | IAM principal, with IAM permissions to modify an Amazon S3 on Outposts bucket's replication configuration, can disable replication metrics for the replication configuration. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6) |
| [Threat.S3-CONTROL.ObjectLambdaAccessPoint.1](#threats3-controlobjectlambdaaccesspoint1) | IAM principal, with IAM permissions to modify an Amazon S3 Object Lambda Access Point, can disable Amazon CloudWatch request metrics for the Object Lambda Access Point. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4) |
| [Threat.S3-CONTROL.StorageLensConfiguration.1](#threats3-controlstoragelensconfiguration1) | IAM principal, with IAM permissions to modify an Amazon S3 Storage Lens configuration, can disable advanced metrics, prefix aggregation, and CloudWatch publishing for the Storage Lens configuration. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1), [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4) |

### [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.AccessPoint.4](#threats3-controlaccesspoint4) | IAM principal, with IAM permissions on my Amazon S3 access point and access to an unexpected network, can interact with my access point from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1) |
| [Threat.S3-CONTROL.Bucket.5](#threats3-controlbucket5) | IAM principal, with IAM permissions on my Amazon S3 on Outposts bucket and access to an unexpected network, can interact with my bucket from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2) |
| [Threat.S3-CONTROL.MultiRegionAccessPoint.3](#threats3-controlmultiregionaccesspoint3) | IAM principal, with IAM permissions on my Amazon S3 Multi-Region Access Point and access to an unexpected network, can interact with my Multi-Region Access Point from an unexpected network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.AccessGrant.1](#threats3-controlaccessgrant1) | IAM principal, with IAM permissions to create or modify an Amazon S3 Access Grants instance's access grant, can configure the access grant without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2) |
| [Threat.S3-CONTROL.AccessGrantsInstance.1](#threats3-controlaccessgrantsinstance1) | IAM principal, with IAM permissions to create or modify an Amazon S3 Access Grants instance, can configure the Access Grants instance without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5) |
| [Threat.S3-CONTROL.AccessGrantsLocation.1](#threats3-controlaccessgrantslocation1) | IAM principal, with IAM permissions to create or modify an Amazon S3 Access Grants instance's Access Grants location, can configure the Access Grants location without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2) |
| [Threat.S3-CONTROL.AccessPoint.1](#threats3-controlaccesspoint1) | IAM principal, with IAM permissions to create or modify an Amazon S3 access point, can configure the access point without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7) |
| [Threat.S3-CONTROL.Bucket.2](#threats3-controlbucket2) | IAM principal, with IAM permissions to create or modify an Amazon S3 on Outposts bucket, can configure the bucket without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5) |
| [Threat.S3-CONTROL.Job.2](#threats3-controljob2) | IAM principal, with IAM permissions to create or modify an Amazon S3 job, can configure the job without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3) |
| [Threat.S3-CONTROL.StorageLensConfiguration.3](#threats3-controlstoragelensconfiguration3) | IAM principal, with IAM permissions to create or modify an Amazon S3 Storage Lens configuration, can configure the Storage Lens configuration without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3) |
| [Threat.S3-CONTROL.StorageLensGroup.1](#threats3-controlstoragelensgroup1) | IAM principal, with IAM permissions to create or modify an Amazon S3 Storage Lens group, can configure the Storage Lens group without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.2](#threats3-control2) | IAM principal, with IAM permissions on untrusted Amazon S3 resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.S3-CONTROL.1](#mitigations3-control1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.AccessGrantsInstance.4](#threats3-controlaccessgrantsinstance4) | My IAM principal, with IAM permissions on an untrusted Amazon S3 Access Grants instance, can interact with the untrusted Access Grants instance, including sending data to it or receiving data from it. | [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.S3-CONTROL.AccessGrantsInstance.1](#mitigations3-controlaccessgrantsinstance1) |
| [Threat.S3-CONTROL.AccessPoint.3](#threats3-controlaccesspoint3) | My IAM principal, with IAM permissions on an untrusted Amazon S3 access point, can interact with the untrusted access point, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.S3-CONTROL.AccessPoint.2](#mitigations3-controlaccesspoint2) |
| [Threat.S3-CONTROL.Bucket.4](#threats3-controlbucket4) | My IAM principal, with IAM permissions on an untrusted Amazon S3 on Outposts bucket, can interact with the untrusted Amazon S3 on Outposts bucket, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.S3-CONTROL.Bucket.3](#mitigations3-controlbucket3) |
| [Threat.S3-CONTROL.MultiRegionAccessPoint.2](#threats3-controlmultiregionaccesspoint2) | My IAM principal, with IAM permissions on an untrusted Amazon S3 Multi-Region Access Point, can interact with the untrusted Multi-Region Access Point, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.2](#mitigations3-controlmultiregionaccesspoint2) |
| [Threat.S3-CONTROL.ObjectLambdaAccessPoint.3](#threats3-controlobjectlambdaaccesspoint3) | My IAM principal, with IAM permissions on an untrusted Amazon S3 Object Lambda Access Point, can interact with the untrusted Object Lambda Access Point, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.1](#mitigations3-controlobjectlambdaaccesspoint1) |

### [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.AccessGrantsInstance.3](#threats3-controlaccessgrantsinstance3) | Threat actor, with a method for enumerating public Amazon S3 Access Grants instances, or prior knowledge of an existing public Amazon S3 Access Grants instance, can access an Amazon S3 Access Grants instance that has been configured to allow public access. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2) |
| [Threat.S3-CONTROL.AccessPoint.2](#threats3-controlaccesspoint2) | Threat actor, with a method for enumerating public Amazon S3 access points, or prior knowledge of an existing public Amazon S3 access point, can access an Amazon S3 access point that has been configured to allow public access. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3), [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6) |
| [Threat.S3-CONTROL.MultiRegionAccessPoint.1](#threats3-controlmultiregionaccesspoint1) | Threat actor, with a method for enumerating public Amazon S3 Multi-Region Access Points, or prior knowledge of an existing public Amazon S3 Multi-Region Access Point, can access an Amazon S3 Multi-Region Access Point that has been configured to allow public access. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6) |
| [Threat.S3-CONTROL.PublicAccessBlock.1](#threats3-controlpublicaccessblock1) | Threat actor, with a method for enumerating public Amazon S3 general purpose buckets, or prior knowledge of an existing public Amazon S3 general purpose bucket, can access an Amazon S3 general purpose bucket that has been configured to allow public access. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1) |

### [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.S3-CONTROL.AccessGrantsInstance.6](#threats3-controlaccessgrantsinstance6) | Threat actor, with knowledge of a vulnerable external identity provider configured as an IAM Identity Center identity source or trusted token issuer, or as a SAML or OIDC identity provider in IAM, for trusted identity propagation to an Amazon S3 Access Grants instance, can gain federated access to the Amazon S3 data covered by grants in the Access Grants instance. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.S3-CONTROL.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make Amazon S3 service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.S3-CONTROL.2](#mitigations3-control2)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): Amazon S3 is reachable from your VPC through a gateway VPC endpoint or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make Amazon S3 API calls with its own credentials. That access enables transfer of data from your VPC to Amazon S3 buckets in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateJob` | `$.Manifest.Location.ObjectArn`, `$.ManifestGenerator.S3JobManifestGenerator.SourceBucket`, `$.Operation.LambdaInvoke.FunctionArn`, `$.Operation.S3PutObjectCopy.TargetResource`, `$.Report.Bucket`, `$.x-amz-account-id` |
| `s3-control:GetDataAccess` | `$.InstanceScope`, `$.Permission`, `$.Target`, `$.x-amz-account-id` |

### Threat.S3-CONTROL.2

IAM principal, with IAM permissions on untrusted Amazon S3 resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.S3-CONTROL.1](#mitigations3-control1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): Amazon S3 API calls from your VPCs can target Amazon S3 resources in another account. With credentials that hold permissions on such a resource, an IAM principal on your network can send or receive data by calling operations such as `CreateJob` and `GetDataAccess`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateJob` | `$.Description`, `$.x-amz-account-id` |
| `s3-control:GetDataAccess` | `$.InstanceScope`, `$.Permission`, `$.Target`, `$.x-amz-account-id` |

### Threat.S3-CONTROL.AccessGrant.1

IAM principal, with IAM permissions to create or modify an Amazon S3 Access Grants instance's access grant, can configure the access grant without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon S3 Access Grants instance's access grant can omit the required tags, or remove them later through `UntagResource`. An access grant left without those tags still gives its grantee data access and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessGrant` | `$.Tags[*].Key` |
| `s3-control:UntagResource` | `$.TagKeys[*]` |

### Threat.S3-CONTROL.AccessGrant.2

Untrusted IAM principal, that has been granted access to my Amazon S3 Access Grants instance's access grant through its resource-based policy, can use my access grant.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1485](https://attack.mitre.org/techniques/T1485/), [T1530](https://attack.mitre.org/techniques/T1530/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your Amazon S3 Access Grants instance can grant `s3:GetDataAccess` to principals outside your organization. If your Amazon S3 Access Grants instance's access grant names such a principal, that principal's `GetDataAccess` call returns temporary credentials scoped to the grant. With those credentials, the principal can call operations such as `GetObject` and `PutObject` on your S3 data, as the grant's permission level allows.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Bucket`, `$.Key` |
| `s3:PutObject` | `$.Bucket`, `$.Key` |
| `s3-control:GetDataAccess` | `$.DurationSeconds`, `$.InstanceScope`, `$.Permission`, `$.Privilege`, `$.Target` |

### Threat.S3-CONTROL.AccessGrantsInstance.1

IAM principal, with IAM permissions to create or modify an Amazon S3 Access Grants instance, can configure the Access Grants instance without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon S3 Access Grants instance can omit the required tags, or remove them later through `UntagResource`. An Access Grants instance left without those tags still vends temporary credentials to grantees and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessGrantsInstance` | `$.Tags[*].Key` |
| `s3-control:UntagResource` | `$.TagKeys[*]` |

### Threat.S3-CONTROL.AccessGrantsInstance.2

Threat actor, with knowledge of a flawed external identity provider configuration in IAM or IAM Identity Center that federates identities to the Amazon S3 Access Grants instance, can take advantage of the flawed external identity provider configuration to gain unauthorized access to the Access Grants instance and the Amazon S3 data its grants cover.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): Through your external identity provider configuration, IAM or IAM Identity Center admits the identities that provider asserts for matching against grants in your Amazon S3 Access Grants instance. A defect in that configuration can let a threat actor gain unauthorized access to the Access Grants instance and the Amazon S3 data its grants cover.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:GetDataAccess` | `$.DurationSeconds`, `$.InstanceScope`, `$.Permission`, `$.Privilege`, `$.Target` |
| `sso-oidc:CreateTokenWithIAM` | `$.assertion`, `$.clientId` |
| `sts:AssumeRole` | `$.ProvidedContexts[*].ContextAssertion` |
| `sts:AssumeRoleWithSAML` | `$.PrincipalArn`, `$.RoleArn`, `$.SAMLAssertion` |
| `sts:AssumeRoleWithWebIdentity` | `$.RoleArn`, `$.WebIdentityToken` |

### Threat.S3-CONTROL.AccessGrantsInstance.3

Threat actor, with a method for enumerating public Amazon S3 Access Grants instances, or prior knowledge of an existing public Amazon S3 Access Grants instance, can access an Amazon S3 Access Grants instance that has been configured to allow public access.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1069.003](https://attack.mitre.org/techniques/T1069/003/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1580](https://attack.mitre.org/techniques/T1580/)

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An Amazon S3 Access Grants instance can be configured to allow access from any AWS account through a resource-based policy that grants its cross-account actions. A threat actor with knowledge of such an Amazon S3 Access Grants instance can then call operations such as `ListCallerAccessGrants` to list the grants that give the caller access and `GetDataAccess` to obtain temporary credentials for your S3 data that a matching grant covers.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Bucket`, `$.Key` |
| `s3-control:GetAccessGrantsInstanceForPrefix` | `$.S3Prefix` |
| `s3-control:GetDataAccess` | `$.DurationSeconds`, `$.Permission`, `$.Privilege`, `$.Target` |
| `s3-control:ListCallerAccessGrants` | `$.GrantScope` |

### Threat.S3-CONTROL.AccessGrantsInstance.4

My IAM principal, with IAM permissions on an untrusted Amazon S3 Access Grants instance, can interact with the untrusted Access Grants instance, including sending data to it or receiving data from it.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrantsInstance.1](#mitigations3-controlaccessgrantsinstance1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon S3 Access Grants instance in an account outside your organization can grant your principals access through its resource-based policy or AWS RAM. Your principals can then call `GetDataAccess` against that instance to receive temporary credentials scoped to a matching grant. They can use those credentials to send your data to that grant's S3 location or receive data from it.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:GetDataAccess` | `$.InstanceScope`, `$.Permission`, `$.Target`, `$.x-amz-account-id` |

### Threat.S3-CONTROL.AccessGrantsInstance.5

Untrusted IAM principal, that has been granted access to my Amazon S3 Access Grants instance through its resource-based policy, can use my Access Grants instance.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): A resource-based policy on your Amazon S3 Access Grants instance, or an AWS RAM share of it, can grant access to principals outside your organization. Such a principal can call `GetDataAccess` with a `$.Target` S3 URI and a `$.Permission` level to request temporary credentials. If a grant matches the principal's identity, it can use the returned credentials to read or write your S3 data within that grant's scope.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:GetDataAccess` | `$.DurationSeconds`, `$.InstanceScope`, `$.Permission`, `$.Privilege`, `$.Target` |

### Threat.S3-CONTROL.AccessGrantsInstance.6

Threat actor, with knowledge of a vulnerable external identity provider configured as an IAM Identity Center identity source or trusted token issuer, or as a SAML or OIDC identity provider in IAM, for trusted identity propagation to an Amazon S3 Access Grants instance, can gain federated access to the Amazon S3 data covered by grants in the Access Grants instance.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An Amazon S3 Access Grants instance delegates authentication for its grants to an IAM Identity Center identity source or trusted token issuer, or to a SAML or OIDC identity provider in IAM. If the external identity provider you connect to IAM Identity Center or IAM is vulnerable, a threat actor can gain federated access to the Amazon S3 data covered by grants in the Access Grants instance.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:GetDataAccess` | `$.InstanceScope`, `$.Permission`, `$.Privilege`, `$.Target` |
| `sso-oidc:CreateTokenWithIAM` | `$.assertion`, `$.grantType` |
| `sts:AssumeRole` | `$.ProvidedContexts[*].ContextAssertion` |
| `sts:AssumeRoleWithSAML` | `$.PrincipalArn`, `$.RoleArn`, `$.SAMLAssertion` |
| `sts:AssumeRoleWithWebIdentity` | `$.RoleArn`, `$.WebIdentityToken` |

### Threat.S3-CONTROL.AccessGrantsLocation.1

IAM principal, with IAM permissions to create or modify an Amazon S3 Access Grants instance's Access Grants location, can configure the Access Grants location without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon S3 Access Grants instance's Access Grants location can omit the required tags, or remove them later by calling `UntagResource`. An Access Grants location left without those tags still supports temporary credential vending and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessGrantsLocation` | `$.Tags[*].Key` |
| `s3-control:UntagResource` | `$.TagKeys[*]` |

### Threat.S3-CONTROL.AccessGrantsLocation.2

Untrusted IAM principal, that has been granted access to my Amazon S3 Access Grants instance's Access Grants location IAM role through its trust policy, can assume my IAM role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon S3 Access Grants instance's Access Grants location designates the IAM role that S3 Access Grants assumes through `$.IAMRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as reading and writing objects in the location scope.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessGrantsLocation` | `$.IAMRoleArn` |
| `s3-control:UpdateAccessGrantsLocation` | `$.IAMRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.S3-CONTROL.AccessPoint.1

IAM principal, with IAM permissions to create or modify an Amazon S3 access point, can configure the access point without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon S3 access point can omit the required tags, or remove them through `UntagResource`. An access point left without those tags still provides access to bucket data and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `backup:CreateBackupAccessPoint` | *(any parameter)* |
| `fsx:CreateAndAttachS3AccessPoint` | *(any parameter)* |
| `s3-control:CreateAccessPoint` | `$.Tags[*].Key` |
| `s3-control:UntagResource` | `$.TagKeys[*]` |

### Threat.S3-CONTROL.AccessPoint.2

Threat actor, with a method for enumerating public Amazon S3 access points, or prior knowledge of an existing public Amazon S3 access point, can access an Amazon S3 access point that has been configured to allow public access.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3), [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An Amazon S3 access point can be configured to allow public access through its access point policy when the access point is attached to a general purpose bucket. A threat actor with knowledge of such an Amazon S3 access point can then call operations such as `ListObjectsV2` and `GetObject` through it to list and download objects.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Key` |
| `s3:ListObjectsV2` | `$.Prefix` |

### Threat.S3-CONTROL.AccessPoint.3

My IAM principal, with IAM permissions on an untrusted Amazon S3 access point, can interact with the untrusted access point, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.S3-CONTROL.AccessPoint.2](#mitigations3-controlaccesspoint2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon S3 access point in an account outside your organization can grant your principals access through its access point policy. Your principals can then name that access point in `$.Bucket` of operations such as `PutObject` and `GetObject` to send data to it or receive data from it. The bucket or other data source behind the access point must also allow each request.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Bucket` |
| `s3:PutObject` | `$.Body`, `$.Bucket` |

### Threat.S3-CONTROL.AccessPoint.4

IAM principal, with IAM permissions on my Amazon S3 access point and access to an unexpected network, can interact with my access point from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1556.009](https://attack.mitre.org/techniques/T1556/009/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your Amazon S3 access point through the access point's own endpoint for object operations, the S3 Control endpoint for management operations, or a VPC endpoint. An IAM principal with permissions on your access point can call object operations such as `GetObject` and `PutObject`, or management operations such as `DeleteAccessPoint` and `PutAccessPointPolicy`, from an unexpected network.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Key` |
| `s3:PutObject` | `$.Body` |
| `s3-control:DeleteAccessPoint` | *(any parameter)* |
| `s3-control:PutAccessPointPolicy` | `$.Policy` |

### Threat.S3-CONTROL.AccessPoint.5

Untrusted IAM principal, that has been granted access to my Amazon S3 access point through its resource-based policy, can use my access point.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1485](https://attack.mitre.org/techniques/T1485/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your Amazon S3 access point can grant object access to principals outside your organization. Using their own credentials, those principals can call operations such as `GetObject` and `PutObject` through the access point to read, add, or overwrite objects. These requests succeed only when the underlying bucket or Amazon FSx volume also permits them.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Key` |
| `s3:PutObject` | `$.Body`, `$.Key` |

### Threat.S3-CONTROL.AccessPoint.6

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon S3 access point through its resource-based policy, may be able to cause that AWS service to interact with the access point using the principal's data or context.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/), [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your Amazon S3 access point's resource-based policy can grant access to an AWS service. An untrusted IAM principal who can configure that service may cause it to interact with your access point using their own data or context.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudfront:CreateDistribution` | `$.DistributionConfig.Origins.Items[*].DomainName`, `$.DistributionConfig.Origins.Items[*].OriginAccessControlId` |
| `cloudfront:CreateDistributionWithTags` | `$.DistributionConfigWithTags.DistributionConfig.Origins.Items[*].DomainName`, `$.DistributionConfigWithTags.DistributionConfig.Origins.Items[*].OriginAccessControlId` |
| `cloudfront:UpdateDistribution` | `$.DistributionConfig.Origins.Items[*].DomainName`, `$.DistributionConfig.Origins.Items[*].OriginAccessControlId` |
| `s3-control:PutAccessPointPolicy` | `$.Policy` |

### Threat.S3-CONTROL.Bucket.1

IAM principal, with IAM permissions to modify an Amazon S3 on Outposts bucket's replication configuration, can disable replication metrics for the replication configuration.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): Your bucket's replication configuration can enable replication metrics, an opt-in feature that publishes `BytesPendingReplication`, `OperationsPendingReplication` and `ReplicationLatency` to Amazon CloudWatch. An IAM principal with permission to modify the bucket's replication configuration can disable it, setting `$.ReplicationConfiguration.Rules[*].Destination.Metrics.Status` to `Disabled`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:DeleteBucketReplication` | *(any parameter)* |
| `s3-control:PutBucketReplication` | `$.ReplicationConfiguration.Rules[*].Destination.Metrics.Status` |

### Threat.S3-CONTROL.Bucket.2

IAM principal, with IAM permissions to create or modify an Amazon S3 on Outposts bucket, can configure the bucket without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon S3 on Outposts bucket can omit the required tags, or later delete them through `DeleteBucketTagging`. An Amazon S3 on Outposts bucket left without those tags still stores objects and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateBucket` | *(any parameter)* |
| `s3-control:DeleteBucketTagging` | *(any parameter)* |
| `s3-control:PutBucketTagging` | `$.Tagging.TagSet[*].Key` |

### Threat.S3-CONTROL.Bucket.3

IAM principal, with IAM permissions to create or modify an Amazon S3 on Outposts bucket that supports replication metrics, can create or configure the bucket without replication metrics enabled.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6)

**Scoping** (for [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)): An IAM principal with permission to call `PutBucketReplication` can apply replication rules to your Amazon S3 on Outposts bucket without replication metrics enabled. Without the per-rule `BytesPendingReplication`, `OperationsPendingReplication`, and `ReplicationLatency` metrics in Amazon CloudWatch, an unexpected surge or stall in object replication is harder to detect.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:PutBucketReplication` | `$.ReplicationConfiguration.Rules[*].Destination.Metrics.Status` |

### Threat.S3-CONTROL.Bucket.4

My IAM principal, with IAM permissions on an untrusted Amazon S3 on Outposts bucket, can interact with the untrusted Amazon S3 on Outposts bucket, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.S3-CONTROL.Bucket.3](#mitigations3-controlbucket3)

**Frameworks:** MITRE ATT&CK [T1530](https://attack.mitre.org/techniques/T1530/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon S3 on Outposts bucket in an account outside your organization can grant your principals access through its bucket policy and access point policy. Your principals can then call `PutBucketReplication` to set that bucket's access point as your bucket's replication destination in `$.ReplicationConfiguration.Rules[*].Destination.Bucket`. Amazon S3 on Outposts assumes the IAM role set in `$.ReplicationConfiguration.Role` and can copy new object versions into that bucket.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:PutBucketReplication` | `$.ReplicationConfiguration.Role`, `$.ReplicationConfiguration.Rules[*].Destination.Account`, `$.ReplicationConfiguration.Rules[*].Destination.Bucket` |

### Threat.S3-CONTROL.Bucket.5

IAM principal, with IAM permissions on my Amazon S3 on Outposts bucket and access to an unexpected network, can interact with my bucket from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1537](https://attack.mitre.org/techniques/T1537/), [T1556.009](https://attack.mitre.org/techniques/T1556/009/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your Amazon S3 on Outposts bucket through the public S3 on Outposts service endpoints, an interface VPC endpoint (powered by AWS PrivateLink), or, for object requests, an S3 on Outposts endpoint. An IAM principal with permissions on your bucket can call operations such as `PutBucketLifecycleConfiguration`, `DeleteBucket`, and `PutBucketPolicy` from an unexpected network.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:DeleteBucket` | *(any parameter)* |
| `s3-control:PutBucketLifecycleConfiguration` | `$.LifecycleConfiguration.Rules[*].Expiration.Days`, `$.LifecycleConfiguration.Rules[*].NoncurrentVersionExpiration.NoncurrentDays` |
| `s3-control:PutBucketPolicy` | `$.Policy` |
| `s3-control:PutBucketReplication` | `$.ReplicationConfiguration.Role`, `$.ReplicationConfiguration.Rules[*].Destination.Bucket` |

### Threat.S3-CONTROL.Bucket.6

Untrusted IAM principal, that has been granted access to my Amazon S3 on Outposts bucket through its resource-based policy, can use my Amazon S3 on Outposts bucket.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The bucket policy on your Amazon S3 on Outposts bucket can grant object access to principals outside your organization. Such a principal can call operations such as `GetObject` and `PutObject` to read your object data or write objects into the bucket.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Key` |
| `s3:PutObject` | `$.Body`, `$.Key` |

### Threat.S3-CONTROL.Bucket.7

Untrusted IAM principal, that has been granted access to my Amazon S3 on Outposts bucket's IAM replication service role through its trust policy, can assume my replication service role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon S3 on Outposts bucket designates a replication service role through `$.ReplicationConfiguration.Role`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, which cover reading and replicating your bucket's objects.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:PutBucketReplication` | `$.ReplicationConfiguration.Role` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.S3-CONTROL.Job.1

IAM principal, with IAM permissions to create an Amazon S3 job's generated manifest, object copy, and updated object, can encrypt the generated manifest, object copies, and updated objects with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create an Amazon S3 job chooses the KMS key that encrypts the objects the job writes or updates by setting `$.ManifestGenerator.S3JobManifestGenerator.ManifestOutputLocation.ManifestEncryption.SSE-KMS.KeyId`, `$.Operation.S3PutObjectCopy.SSEAwsKmsKeyId`, and `$.Operation.S3UpdateObjectEncryption.ObjectEncryption.SSE-KMS.KMSKeyArn`. If that key material sits outside your control, its holder can later revoke or delete it and leave those objects unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateJob` | `$.ManifestGenerator.S3JobManifestGenerator.ManifestOutputLocation.ManifestEncryption.SSE-KMS.KeyId`, `$.Operation.S3PutObjectCopy.SSEAwsKmsKeyId`, `$.Operation.S3UpdateObjectEncryption.ObjectEncryption.SSE-KMS.KMSKeyArn` |

### Threat.S3-CONTROL.Job.2

IAM principal, with IAM permissions to create or modify an Amazon S3 job, can configure the job without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon S3 job can omit the required tags, or remove them later with `PutJobTagging` or `DeleteJobTagging`. An Amazon S3 job left without those tags still processes your objects and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateJob` | `$.Tags[*].Key` |
| `s3-control:DeleteJobTagging` | *(any parameter)* |
| `s3-control:PutJobTagging` | `$.Tags[*].Key` |

### Threat.S3-CONTROL.Job.3

IAM principal, with IAM permissions to create an Amazon S3 job's object copy, can encrypt the object copy with an AWS managed KMS key, limiting your ability to govern the key's policy and lifecycle.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2)

**Frameworks:** MITRE ATT&CK [T1530](https://attack.mitre.org/techniques/T1530/), [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Limited encryption governance with AWS owned or managed KMS keys](../potential-threats.md#limited-encryption-governance-with-aws-owned-or-managed-kms-keys)): An IAM principal able to create your Amazon S3 job's object copy chooses whether the AWS managed key protects it at rest. You cannot govern that key's policy or lifecycle.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateJob` | `$.Operation.S3PutObjectCopy.NewObjectMetadata.SSEAlgorithm`, `$.Operation.S3PutObjectCopy.SSEAwsKmsKeyId` |

### Threat.S3-CONTROL.Job.4

Untrusted IAM principal, that has been granted access to my Amazon S3 job's Batch Operations IAM role through its trust policy, can assume my Batch Operations IAM role and act with its permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your Amazon S3 job designates a Batch Operations IAM role through `$.RoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, such as reading or modifying the objects your job processes.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateJob` | `$.RoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.S3-CONTROL.MultiRegionAccessPoint.1

Threat actor, with a method for enumerating public Amazon S3 Multi-Region Access Points, or prior knowledge of an existing public Amazon S3 Multi-Region Access Point, can access an Amazon S3 Multi-Region Access Point that has been configured to allow public access.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An Amazon S3 Multi-Region Access Point can be configured to allow public access. A threat actor with knowledge of such an Amazon S3 Multi-Region Access Point can then call operations such as `ListObjectsV2`, `GetObject`, and `PutObject` to list, read, or write objects in an underlying bucket whose permissions also allow the request.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Key` |
| `s3:ListObjectsV2` | `$.Prefix` |
| `s3:PutObject` | `$.Key` |

### Threat.S3-CONTROL.MultiRegionAccessPoint.2

My IAM principal, with IAM permissions on an untrusted Amazon S3 Multi-Region Access Point, can interact with the untrusted Multi-Region Access Point, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.2](#mitigations3-controlmultiregionaccesspoint2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon S3 Multi-Region Access Point in an account outside your organization can grant your principals access through its resource-based policy. The bucket policy of the underlying bucket that receives a request must also permit that request. Your principals with IAM permissions on that Multi-Region Access Point can then call operations such as `PutObject` and `GetObject` to send or receive data.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Bucket` |
| `s3:PutObject` | `$.Body`, `$.Bucket` |

### Threat.S3-CONTROL.MultiRegionAccessPoint.3

IAM principal, with IAM permissions on my Amazon S3 Multi-Region Access Point and access to an unexpected network, can interact with my Multi-Region Access Point from an unexpected network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Network Perimeter - Resource access from unexpected network](../potential-threats.md#network-perimeter---resource-access-from-unexpected-network)): An IAM principal can send requests to your Amazon S3 Multi-Region Access Point through its global endpoint for object operations, the Amazon S3 Control endpoint in US West (Oregon) for control-plane operations, or an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal with permissions on your Multi-Region Access Point can call operations such as `GetObject`, `DeleteMultiRegionAccessPoint`, and `PutMultiRegionAccessPointPolicy` from an unexpected network.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Key` |
| `s3:PutObject` | `$.Body` |
| `s3-control:DeleteMultiRegionAccessPoint` | *(any parameter)* |
| `s3-control:PutMultiRegionAccessPointPolicy` | `$.Details.Policy` |

### Threat.S3-CONTROL.MultiRegionAccessPoint.4

Untrusted IAM principal, that has been granted access to my Amazon S3 Multi-Region Access Point through its resource-based policy, can use my Multi-Region Access Point.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1199](https://attack.mitre.org/techniques/T1199/), [T1530](https://attack.mitre.org/techniques/T1530/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your Amazon S3 Multi-Region Access Point can grant object access to principals outside your organization. Such a principal can read or write objects by calling operations such as `GetObject` and `PutObject` when the routed bucket also permits the request. A bucket that delegates access control to your Multi-Region Access Point permits requests that arrive through it.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Key` |
| `s3:PutObject` | `$.Body`, `$.Key` |

### Threat.S3-CONTROL.MultiRegionAccessPoint.5

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon S3 Multi-Region Access Point through its resource-based policy, may be able to cause that AWS service to interact with the Multi-Region Access Point using the principal's data or context.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/), [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your Amazon S3 Multi-Region Access Point's resource-based policy can grant access to an AWS service. An untrusted IAM principal who can configure that service may cause it to interact with your Multi-Region Access Point using their own data or context.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudfront:CreateDistribution` | `$.DistributionConfig.Origins.Items[*].DomainName`, `$.DistributionConfig.Origins.Items[*].OriginAccessControlId` |
| `cloudfront:CreateDistributionWithTags` | `$.DistributionConfigWithTags.DistributionConfig.Origins.Items[*].DomainName`, `$.DistributionConfigWithTags.DistributionConfig.Origins.Items[*].OriginAccessControlId` |
| `cloudfront:UpdateDistribution` | `$.DistributionConfig.Origins.Items[*].DomainName`, `$.DistributionConfig.Origins.Items[*].OriginAccessControlId` |
| `s3-control:PutMultiRegionAccessPointPolicy` | `$.Details.Policy` |

### Threat.S3-CONTROL.ObjectLambdaAccessPoint.1

IAM principal, with IAM permissions to modify an Amazon S3 Object Lambda Access Point, can disable Amazon CloudWatch request metrics for the Object Lambda Access Point.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4)

**Frameworks:** MITRE ATT&CK [T1562.001](https://attack.mitre.org/techniques/T1562/001/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): Amazon CloudWatch request metrics are an opt-in feature that tracks requests, bytes transferred, latency, errors, and Lambda invocations for your Object Lambda Access Point. An IAM principal with permission to modify the Object Lambda Access Point can disable it, setting `$.Configuration.CloudWatchMetricsEnabled` to `false`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:PutAccessPointConfigurationForObjectLambda` | `$.Configuration.CloudWatchMetricsEnabled` |

### Threat.S3-CONTROL.ObjectLambdaAccessPoint.2

IAM principal, with IAM permissions to create or modify an Amazon S3 Object Lambda Access Point that supports Amazon CloudWatch request metrics, can create or configure the Object Lambda Access Point without CloudWatch request metrics enabled.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4)

**Scoping** (for [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)): An IAM principal can create or reconfigure your Amazon S3 Object Lambda Access Point without request metrics by omitting `$.Configuration.CloudWatchMetricsEnabled` or setting it to `false`. Without these 1-minute metrics, anomalous activity, such as bulk downloads, spikes in authorization failures or errors from the transformation function, is harder to detect.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessPointForObjectLambda` | `$.Configuration.CloudWatchMetricsEnabled` |
| `s3-control:PutAccessPointConfigurationForObjectLambda` | `$.Configuration.CloudWatchMetricsEnabled` |

### Threat.S3-CONTROL.ObjectLambdaAccessPoint.3

My IAM principal, with IAM permissions on an untrusted Amazon S3 Object Lambda Access Point, can interact with the untrusted Object Lambda Access Point, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.1](#mitigations3-controlobjectlambdaaccesspoint1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An Amazon S3 Object Lambda Access Point in an account outside your organization can grant your principals access through its resource-based policy. Your principals can then call operations such as `PutObject` and `GetObject` with its ARN or alias in `$.Bucket` to send or receive data. That account can control both the storage your principals write to and the AWS Lambda function that answers their read requests.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Bucket` |
| `s3:PutObject` | `$.Bucket` |

### Threat.S3-CONTROL.ObjectLambdaAccessPoint.4

Untrusted IAM principal, that has been granted access to my Amazon S3 Object Lambda Access Point through its resource-based policy, can use my Object Lambda Access Point.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Destruction](../threat-impacts.md#data-destruction), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1485](https://attack.mitre.org/techniques/T1485/), [T1530](https://attack.mitre.org/techniques/T1530/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy on your Object Lambda Access Point can grant object access to principals outside your organization. Such a principal can call operations such as `GetObject` and `PutObject` to retrieve transformed object data or overwrite stored objects. These calls succeed only if the supporting access point and, for transformed requests, your AWS Lambda function also permit that principal.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | *(any parameter)* |
| `s3:PutObject` | *(any parameter)* |

### Threat.S3-CONTROL.ObjectLambdaAccessPoint.5

Untrusted IAM principal, with access to configure an AWS service that has been granted access to an Amazon S3 Object Lambda Access Point through its resource-based policy, may be able to cause that AWS service to interact with the Object Lambda Access Point using the principal's data or context.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Privilege Escalation](../threat-impacts.md#privilege-escalation)

**Mitigations:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/), [T1548.005](https://attack.mitre.org/techniques/T1548/005/)

**Scoping** (for [Cross-service confused deputy problem through resource-based policies](../potential-threats.md#cross-service-confused-deputy-problem-through-resource-based-policies)): Your Amazon S3 Object Lambda Access Point's resource-based policy can grant the `s3-object-lambda:Get*` actions to an AWS service such as `cloudfront.amazonaws.com`. An untrusted IAM principal who can configure that service may cause it to read objects through your Object Lambda Access Point for their own distribution.

**Request parameters**

| Operation | Parameters |
|---|---|
| `cloudfront:CreateDistribution` | `$.DistributionConfig.Origins.Items[*].DomainName`, `$.DistributionConfig.Origins.Items[*].OriginAccessControlId` |
| `cloudfront:CreateDistributionWithTags` | `$.DistributionConfigWithTags.DistributionConfig.Origins.Items[*].DomainName`, `$.DistributionConfigWithTags.DistributionConfig.Origins.Items[*].OriginAccessControlId` |
| `cloudfront:UpdateDistribution` | `$.DistributionConfig.Origins.Items[*].DomainName`, `$.DistributionConfig.Origins.Items[*].OriginAccessControlId` |
| `s3-control:PutAccessPointPolicyForObjectLambda` | `$.Policy` |

### Threat.S3-CONTROL.PublicAccessBlock.1

Threat actor, with a method for enumerating public Amazon S3 general purpose buckets, or prior knowledge of an existing public Amazon S3 general purpose bucket, can access an Amazon S3 general purpose bucket that has been configured to allow public access.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Unintended public resource access](../potential-threats.md#unintended-public-resource-access)): An Amazon S3 general purpose bucket can be configured to allow public access through a public bucket policy or ACL that no account-wide or bucket-level setting blocks. A threat actor with knowledge of such an Amazon S3 general purpose bucket can then call operations such as `ListObjects`, `ListObjectsV2` and `GetObject` to list and download the objects that the policy or ACL exposes.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3:GetObject` | `$.Bucket`, `$.Key` |
| `s3:ListObjects` | `$.Bucket` |
| `s3:ListObjectsV2` | `$.Bucket` |

### Threat.S3-CONTROL.StorageLensConfiguration.1

IAM principal, with IAM permissions to modify an Amazon S3 Storage Lens configuration, can disable advanced metrics, prefix aggregation, and CloudWatch publishing for the Storage Lens configuration.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1), [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4)

**Frameworks:** MITRE ATT&CK [T1562.001](https://attack.mitre.org/techniques/T1562/001/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): Your Storage Lens configuration supports opt-in advanced metrics, prefix aggregation, and CloudWatch publishing, which provide daily request, status code, data protection, and prefix-level metrics. An IAM principal with permission to modify the Storage Lens configuration can disable this monitoring, stopping these daily metrics, including those published to CloudWatch.

**Request parameters**

| Operation | Parameters |
|---|---|
| `organizations:DeregisterDelegatedAdministrator` | `$.AccountId`, `$.ServicePrincipal` |
| `organizations:DisableAWSServiceAccess` | `$.ServicePrincipal` |
| `s3-control:DeleteStorageLensConfiguration` | *(any parameter)* |
| `s3-control:PutStorageLensConfiguration` | `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedCostOptimizationMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedCostOptimizationMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.PrefixLevel.StorageMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled`, `$.StorageLensConfiguration.Exclude.Buckets[*]`, `$.StorageLensConfiguration.Exclude.Regions[*]`, `$.StorageLensConfiguration.IsEnabled` |

### Threat.S3-CONTROL.StorageLensConfiguration.2

IAM principal, with IAM permissions to create or modify an Amazon S3 Storage Lens configuration's default metrics report export file, default metrics report table, expanded prefixes metrics report export file, and expanded prefixes metrics report table, can encrypt the default and expanded prefixes metrics report export files and tables with key material outside the AWS account owner's control.

**Impacts:** [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact)

**Mitigations:** [Mitigation.S3-CONTROL.StorageLensConfiguration.2](#mitigations3-controlstoragelensconfiguration2)

**Frameworks:** MITRE ATT&CK [T1486](https://attack.mitre.org/techniques/T1486/)

**Scoping** (for [Data loss through inaccessible encryption key](../potential-threats.md#data-loss-through-inaccessible-encryption-key)): An IAM principal able to create or modify your Amazon S3 Storage Lens configuration chooses the KMS key that encrypts its metrics report export files and tables by setting `$.StorageLensConfiguration.DataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.DataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId`, and `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId`. If that key material sits outside your control, its holder can later revoke or delete it and leave that metrics data unreadable.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:PutStorageLensConfiguration` | `$.StorageLensConfiguration.DataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.DataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId` |

### Threat.S3-CONTROL.StorageLensConfiguration.3

IAM principal, with IAM permissions to create or modify an Amazon S3 Storage Lens configuration, can configure the Storage Lens configuration without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon S3 Storage Lens configuration can omit the required tags, or remove them later through `DeleteStorageLensConfigurationTagging`. A Storage Lens configuration left without those tags still aggregates your storage metrics and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:DeleteStorageLensConfigurationTagging` | *(any parameter)* |
| `s3-control:PutStorageLensConfiguration` | `$.Tags[*].Key` |
| `s3-control:PutStorageLensConfigurationTagging` | `$.Tags[*].Key` |

### Threat.S3-CONTROL.StorageLensConfiguration.4

IAM principal, with IAM permissions to create or modify an Amazon S3 Storage Lens configuration that supports advanced metrics, prefix aggregation and CloudWatch publishing, can create or configure the Storage Lens configuration without advanced metrics, prefix aggregation and CloudWatch publishing enabled.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1), [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4)

**Scoping** (for [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)): An IAM principal can call `PutStorageLensConfiguration` to create or update your Amazon S3 Storage Lens configuration without advanced metrics, prefix aggregation and CloudWatch publishing. Without request, byte-transfer and status-code metrics, anomalous bucket activity, such as a bulk download, repeated denied requests or cross-Region transfer, is harder to detect.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:PutStorageLensConfiguration` | `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.PrefixLevel.StorageMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled` |

### Threat.S3-CONTROL.StorageLensGroup.1

IAM principal, with IAM permissions to create or modify an Amazon S3 Storage Lens group, can configure the Storage Lens group without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an Amazon S3 Storage Lens group can omit the required tags, or remove them through `UntagResource`. A Storage Lens group left without those tags still shapes dashboard metrics and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `s3-control:CreateStorageLensGroup` | `$.Tags[*].Key` |
| `s3-control:UntagResource` | `$.TagKeys[*]` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.S3-CONTROL.1

Amazon S3 service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.S3-CONTROL.2](#threats3-control2)

**Implemented by:** [Implementation.S3-CONTROL.1](#implementations3-control1), [Implementation.S3-CONTROL.2](#implementations3-control2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): Amazon S3 API calls from your VPCs can target resources in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.S3-CONTROL.2

Amazon S3 service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.S3-CONTROL.1](#threats3-control1)

**Implemented by:** [Implementation.S3-CONTROL.2](#implementations3-control2), [Implementation.S3-CONTROL.3](#implementations3-control3)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): Amazon S3 API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.S3-CONTROL.AccessGrant.1

An Amazon S3 Access Grants instance's access grant should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.S3-CONTROL.AccessGrant.2](#threats3-controlaccessgrant2)

**Implemented by:** [Implementation.S3-CONTROL.AccessGrant.1](#implementations3-controlaccessgrant1), [Implementation.S3-CONTROL.AccessGrant.2](#implementations3-controlaccessgrant2), [Implementation.S3-CONTROL.AccessGrant.3](#implementations3-controlaccessgrant3)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An Amazon S3 Access Grants instance's access grant specifies a grantee that can get temporary credentials for its grant scope through `GetDataAccess`. Sharing your S3 Access Grants instance through its resource-based policy or AWS RAM can let a grantee in another AWS account use the grant. Restricting access to your access grants to principals in your organization and AWS services acting on your behalf helps establish an identity perimeter.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessGrant` | `$.Grantee.GranteeIdentifier`, `$.Grantee.GranteeType` |
| `s3-control:DeleteAccessGrant` | `$.AccessGrantId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessGrant` | `$.AccessGrantId` |
| `s3-control:ListAccessGrants` | `$.GranteeIdentifier`, `$.GranteeType` |

### Mitigation.S3-CONTROL.AccessGrant.2

An Amazon S3 Access Grants instance's access grant should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.S3-CONTROL.AccessGrant.1](#threats3-controlaccessgrant1)

**Implemented by:** [Implementation.S3-CONTROL.AccessGrant.4](#implementations3-controlaccessgrant4), [Implementation.S3-CONTROL.AccessGrant.5](#implementations3-controlaccessgrant5), [Implementation.S3-CONTROL.AccessGrant.6](#implementations3-controlaccessgrant6)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Access Grants instance's access grant through `$.Tags[*].Key`, the tag keys of a list of key-value pairs, in a `CreateAccessGrant` or later `TagResource` request. Owner and purpose tags help track ownership and the business function each Access Grants instance's access grant supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessGrant` | `$.Tags[*].Key` |
| `s3-control:TagResource` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:ListTagsForResource` | `$.ResourceArn` |

### Mitigation.S3-CONTROL.AccessGrantsInstance.1

IAM principals should be restricted to accessing only trusted Amazon S3 Access Grants instance resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.S3-CONTROL.AccessGrantsInstance.4](#threats3-controlaccessgrantsinstance4)

**Implemented by:** [Implementation.S3-CONTROL.AccessGrantsInstance.1](#implementations3-controlaccessgrantsinstance1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy or an AWS RAM resource share on an Amazon S3 Access Grants instance in another account can grant your principals permissions such as `s3:GetDataAccess`, `s3:ListCallerAccessGrants` and `s3:GetAccessGrantsInstanceForPrefix`. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.S3-CONTROL.AccessGrantsInstance.2

An Amazon S3 Access Grants instance's resource policy should limit permissions to a subset of IAM principals, rather than granting access to all IAM principals

**Goal:** [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)

**Addresses:** [Threat.S3-CONTROL.AccessGrantsInstance.3](#threats3-controlaccessgrantsinstance3)

**Implemented by:** [Implementation.S3-CONTROL.AccessGrantsInstance.2](#implementations3-controlaccessgrantsinstance2), [Implementation.S3-CONTROL.AccessGrantsInstance.3](#implementations3-controlaccessgrantsinstance3), [Implementation.S3-CONTROL.AccessGrantsInstance.4](#implementations3-controlaccessgrantsinstance4)

**Scoping** (for [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)): An Access Grants instance can carry its own resource-based policy that names the IAM principals allowed to perform its cross-account actions, set through `$.Policy`. Requiring explicit principal definitions rather than wildcard principals helps prevent the Access Grants instance from inadvertently being made public or accessible to unintended actors.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutAccessGrantsInstanceResourcePolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessGrantsInstanceResourcePolicy` | `$.x-amz-account-id` |

### Mitigation.S3-CONTROL.AccessGrantsInstance.3

An Amazon S3 Access Grants instance should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.S3-CONTROL.AccessGrantsInstance.5](#threats3-controlaccessgrantsinstance5)

**Implemented by:** [Implementation.S3-CONTROL.AccessGrantsInstance.5](#implementations3-controlaccessgrantsinstance5), [Implementation.S3-CONTROL.AccessGrantsInstance.6](#implementations3-controlaccessgrantsinstance6), [Implementation.S3-CONTROL.AccessGrantsInstance.7](#implementations3-controlaccessgrantsinstance7)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): Your Amazon S3 Access Grants instance supports a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your Access Grants instance to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:DeleteAccessGrantsInstanceResourcePolicy` | `$.x-amz-account-id` |
| `s3-control:PutAccessGrantsInstanceResourcePolicy` | `$.Organization`, `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessGrantsInstanceResourcePolicy` | `$.x-amz-account-id` |

### Mitigation.S3-CONTROL.AccessGrantsInstance.4

An Amazon S3 Access Grants instance that uses trusted identity propagation to authenticate principals should be configured only with trusted identity providers and IAM Identity Center instances

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.S3-CONTROL.AccessGrantsInstance.2](#threats3-controlaccessgrantsinstance2), [Threat.S3-CONTROL.AccessGrantsInstance.6](#threats3-controlaccessgrantsinstance6)

**Implemented by:** [Implementation.S3-CONTROL.AccessGrantsInstance.8](#implementations3-controlaccessgrantsinstance8), [Implementation.S3-CONTROL.AccessGrantsInstance.9](#implementations3-controlaccessgrantsinstance9)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An Amazon S3 Access Grants instance serves data access requests from users who sign in through IAM federation with an external identity provider or through AWS IAM Identity Center, and the `$.IdentityCenterArn` request parameter sets that instance's association with an IAM Identity Center instance, an association that only the legacy experience requires. Configuring only trusted identity providers and IAM Identity Center instances helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:AssociateAccessGrantsIdentityCenter` | `$.IdentityCenterArn` |
| `s3-control:CreateAccessGrantsInstance` | `$.IdentityCenterArn` |
| `s3-control:PutAccessGrantsInstanceResourcePolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessGrantsInstance` | `$.x-amz-account-id` |
| `s3-control:GetAccessGrantsInstanceResourcePolicy` | `$.x-amz-account-id` |
| `s3-control:ListAccessGrantsInstances` | `$.x-amz-account-id` |

### Mitigation.S3-CONTROL.AccessGrantsInstance.5

An Amazon S3 Access Grants instance should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.S3-CONTROL.AccessGrantsInstance.1](#threats3-controlaccessgrantsinstance1)

**Implemented by:** [Implementation.S3-CONTROL.AccessGrantsInstance.10](#implementations3-controlaccessgrantsinstance10), [Implementation.S3-CONTROL.AccessGrantsInstance.11](#implementations3-controlaccessgrantsinstance11), [Implementation.S3-CONTROL.AccessGrantsInstance.12](#implementations3-controlaccessgrantsinstance12)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your Access Grants instance through `$.Tags[*].Key`, the tag keys of a list of key-value pairs, on `CreateAccessGrantsInstance` or `TagResource`. Owner and purpose tags help track ownership and the business function each Access Grants instance supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessGrantsInstance` | `$.Tags[*].Key` |
| `s3-control:TagResource` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:ListTagsForResource` | `$.ResourceArn` |

### Mitigation.S3-CONTROL.AccessGrantsLocation.1

An Amazon S3 Access Grants instance's Access Grants location IAM role should be assumed only by Amazon S3 acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.S3-CONTROL.AccessGrantsLocation.2](#threats3-controlaccessgrantslocation2)

**Implemented by:** [Implementation.S3-CONTROL.AccessGrantsLocation.1](#implementations3-controlaccessgrantslocation1), [Implementation.S3-CONTROL.AccessGrantsLocation.2](#implementations3-controlaccessgrantslocation2), [Implementation.S3-CONTROL.AccessGrantsLocation.3](#implementations3-controlaccessgrantslocation3), [Implementation.S3-CONTROL.AccessGrantsLocation.4](#implementations3-controlaccessgrantslocation4)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): Your Access Grants instance's Access Grants location binds an IAM role through the `$.IAMRoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only Amazon S3, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessGrantsLocation` | `$.IAMRoleArn` |
| `s3-control:UpdateAccessGrantsLocation` | `$.IAMRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessGrantsLocation` | `$.AccessGrantsLocationId` |
| `s3-control:ListAccessGrantsLocations` | `$.x-amz-account-id` |

### Mitigation.S3-CONTROL.AccessGrantsLocation.2

An Amazon S3 Access Grants instance's Access Grants location should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.S3-CONTROL.AccessGrantsLocation.1](#threats3-controlaccessgrantslocation1)

**Implemented by:** [Implementation.S3-CONTROL.AccessGrantsLocation.5](#implementations3-controlaccessgrantslocation5), [Implementation.S3-CONTROL.AccessGrantsLocation.6](#implementations3-controlaccessgrantslocation6), [Implementation.S3-CONTROL.AccessGrantsLocation.7](#implementations3-controlaccessgrantslocation7)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Access Grants instance's Access Grants location through `$.Tags[*].Key`, the tag keys of a list of key-value pairs, on `CreateAccessGrantsLocation` or through `TagResource`, independently of the instance's tags. Owner and purpose tags help track ownership and the business function each Access Grants instance's Access Grants location supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessGrantsLocation` | `$.Tags[*].Key` |
| `s3-control:TagResource` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:ListTagsForResource` | `$.ResourceArn` |

### Mitigation.S3-CONTROL.AccessPoint.1

An Amazon S3 access point should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.S3-CONTROL.AccessPoint.4](#threats3-controlaccesspoint4)

**Implemented by:** [Implementation.S3-CONTROL.AccessPoint.1](#implementations3-controlaccesspoint1), [Implementation.S3-CONTROL.AccessPoint.2](#implementations3-controlaccesspoint2), [Implementation.S3-CONTROL.AccessPoint.3](#implementations3-controlaccesspoint3), [Implementation.S3-CONTROL.AccessPoint.4](#implementations3-controlaccesspoint4), [Implementation.S3-CONTROL.AccessPoint.5](#implementations3-controlaccesspoint5), [ManagedControl.S3-CONTROL.AccessPoint.1](#managedcontrols3-controlaccesspoint1)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Requests to your access point can originate from any network or only from one VPC, depending on its network origin, and its access point policy specifies which principals can make them. A network perimeter helps you confirm that your access point can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessPoint` | `$.VpcConfiguration.VpcId` |
| `s3-control:PutAccessPointPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessPoint` | `$.Name` |
| `s3-control:GetAccessPointPolicy` | `$.Name` |
| `s3-control:ListAccessPoints` | `$.x-amz-account-id` |
| `s3-control:ListAccessPointsForDirectoryBuckets` | `$.x-amz-account-id` |

### Mitigation.S3-CONTROL.AccessPoint.2

IAM principals should be restricted to accessing only trusted Amazon S3 access point resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.S3-CONTROL.AccessPoint.3](#threats3-controlaccesspoint3)

**Implemented by:** [Implementation.S3-CONTROL.AccessPoint.6](#implementations3-controlaccesspoint6)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on an Amazon S3 access point in another account can grant your principals permissions such as `s3:GetObject`, `s3:PutObject`, and `s3:ListBucket`. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.S3-CONTROL.AccessPoint.3

An Amazon S3 access point's policy should limit permissions to a subset of IAM principals, rather than granting access to all IAM principals

**Goal:** [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)

**Addresses:** [Threat.S3-CONTROL.AccessPoint.2](#threats3-controlaccesspoint2)

**Implemented by:** [Implementation.S3-CONTROL.AccessPoint.7](#implementations3-controlaccesspoint7), [Implementation.S3-CONTROL.AccessPoint.8](#implementations3-controlaccesspoint8), [Implementation.S3-CONTROL.AccessPoint.9](#implementations3-controlaccesspoint9), [Implementation.S3-CONTROL.AccessPoint.10](#implementations3-controlaccesspoint10), [Implementation.S3-CONTROL.AccessPoint.11](#implementations3-controlaccesspoint11), [Implementation.S3-CONTROL.AccessPoint.12](#implementations3-controlaccesspoint12), [ManagedControl.S3-CONTROL.AccessPoint.2](#managedcontrols3-controlaccesspoint2), [ManagedControl.S3-CONTROL.AccessPoint.3](#managedcontrols3-controlaccesspoint3)

**Scoping** (for [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)): An Amazon S3 access point can carry its own access point policy that names the IAM principals allowed to use the access point, set through `$.Policy`. Requiring explicit principal definitions rather than wildcard principals helps prevent the access point from inadvertently being made public or accessible to unintended actors.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutAccessPointPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessPointPolicy` | `$.Name` |
| `s3-control:GetAccessPointPolicyStatus` | `$.Name` |

### Mitigation.S3-CONTROL.AccessPoint.4

An Amazon S3 access point should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.S3-CONTROL.AccessPoint.5](#threats3-controlaccesspoint5)

**Implemented by:** [Implementation.S3-CONTROL.AccessPoint.13](#implementations3-controlaccesspoint13), [Implementation.S3-CONTROL.AccessPoint.14](#implementations3-controlaccesspoint14), [Implementation.S3-CONTROL.AccessPoint.15](#implementations3-controlaccesspoint15), [Implementation.S3-CONTROL.AccessPoint.16](#implementations3-controlaccesspoint16), [Implementation.S3-CONTROL.AccessPoint.17](#implementations3-controlaccesspoint17), [Implementation.S3-CONTROL.AccessPoint.18](#implementations3-controlaccesspoint18), [ManagedControl.S3-CONTROL.AccessPoint.2](#managedcontrols3-controlaccesspoint2), [ManagedControl.S3-CONTROL.AccessPoint.3](#managedcontrols3-controlaccesspoint3)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An Amazon S3 access point supports an access point policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your access points to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutAccessPointPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessPointPolicy` | `$.Name` |
| `s3-control:GetAccessPointPolicyStatus` | `$.Name` |

### Mitigation.S3-CONTROL.AccessPoint.5

An Amazon S3 access point should be accessed by an AWS service principal, such as the Amazon CloudFront service principal, only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.S3-CONTROL.AccessPoint.6](#threats3-controlaccesspoint6)

**Implemented by:** [Implementation.S3-CONTROL.AccessPoint.19](#implementations3-controlaccesspoint19), [Implementation.S3-CONTROL.AccessPoint.20](#implementations3-controlaccesspoint20), [Implementation.S3-CONTROL.AccessPoint.21](#implementations3-controlaccesspoint21), [Implementation.S3-CONTROL.AccessPoint.22](#implementations3-controlaccesspoint22), [Implementation.S3-CONTROL.AccessPoint.23](#implementations3-controlaccesspoint23), [Implementation.S3-CONTROL.AccessPoint.24](#implementations3-controlaccesspoint24)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your access point can grant an AWS service principal, such as the Amazon CloudFront service principal (`cloudfront.amazonaws.com`), permission to read objects. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutAccessPointPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessPointPolicy` | `$.Name` |

### Mitigation.S3-CONTROL.AccessPoint.6

An Amazon S3 access point should be protected by Amazon S3 Block Public Access

**Goal:** [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa)

**Addresses:** [Threat.S3-CONTROL.AccessPoint.2](#threats3-controlaccesspoint2)

**Implemented by:** [Implementation.S3-CONTROL.AccessPoint.25](#implementations3-controlaccesspoint25), [Implementation.S3-CONTROL.AccessPoint.26](#implementations3-controlaccesspoint26), [Implementation.S3-CONTROL.AccessPoint.27](#implementations3-controlaccesspoint27), [Implementation.S3-CONTROL.AccessPoint.28](#implementations3-controlaccesspoint28), [Implementation.S3-CONTROL.AccessPoint.29](#implementations3-controlaccesspoint29), [ManagedControl.S3-CONTROL.AccessPoint.2](#managedcontrols3-controlaccesspoint2), [ManagedControl.S3-CONTROL.AccessPoint.3](#managedcontrols3-controlaccesspoint3)

**Scoping** (for [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa)): An Amazon S3 access point carries its own Amazon S3 Block Public Access settings, enabled by default and set only when you call `CreateAccessPoint`. These settings govern how Amazon S3 treats public policies and public ACLs for requests made through the access point. Keeping them enabled helps prevent public access without requiring additional network or IAM controls.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessPoint` | `$.PublicAccessBlockConfiguration.BlockPublicAcls`, `$.PublicAccessBlockConfiguration.BlockPublicPolicy`, `$.PublicAccessBlockConfiguration.IgnorePublicAcls`, `$.PublicAccessBlockConfiguration.RestrictPublicBuckets` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessPoint` | `$.Name` |

### Mitigation.S3-CONTROL.AccessPoint.7

An Amazon S3 access point should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.S3-CONTROL.AccessPoint.1](#threats3-controlaccesspoint1)

**Implemented by:** [Implementation.S3-CONTROL.AccessPoint.30](#implementations3-controlaccesspoint30), [Implementation.S3-CONTROL.AccessPoint.31](#implementations3-controlaccesspoint31), [Implementation.S3-CONTROL.AccessPoint.32](#implementations3-controlaccesspoint32), [Implementation.S3-CONTROL.AccessPoint.33](#implementations3-controlaccesspoint33)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an access point for a general purpose or directory bucket through `$.Tags[*].Key`, the tag keys of a list of key-value pairs, on `CreateAccessPoint` or `TagResource`. Owner and purpose tags help track ownership and the business function each access point supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessPoint` | `$.Tags[*].Key` |
| `s3-control:TagResource` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:ListTagsForResource` | `$.ResourceArn` |

### Mitigation.S3-CONTROL.Bucket.1

An Amazon S3 on Outposts bucket's replication service role should be assumed only by Amazon S3 on Outposts acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.S3-CONTROL.Bucket.7](#threats3-controlbucket7)

**Implemented by:** [Implementation.S3-CONTROL.Bucket.1](#implementations3-controlbucket1), [Implementation.S3-CONTROL.Bucket.2](#implementations3-controlbucket2), [Implementation.S3-CONTROL.Bucket.3](#implementations3-controlbucket3)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You can pass your Amazon S3 on Outposts bucket's replication service role in the `$.ReplicationConfiguration.Role` request parameter, and that role's trust policy specifies which principals can assume it. Allowing only Amazon S3 on Outposts, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutBucketReplication` | `$.ReplicationConfiguration.Role` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetBucketReplication` | `$.Bucket` |

### Mitigation.S3-CONTROL.Bucket.2

An Amazon S3 on Outposts bucket should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.S3-CONTROL.Bucket.5](#threats3-controlbucket5)

**Implemented by:** [Implementation.S3-CONTROL.Bucket.4](#implementations3-controlbucket4), [Implementation.S3-CONTROL.Bucket.5](#implementations3-controlbucket5)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Bucket management requests to your Amazon S3 on Outposts bucket can originate from public IP addresses, or from a VPC or your on-premises network through an interface VPC endpoint, and its bucket policy governs those requests. A network perimeter helps you confirm that your Amazon S3 on Outposts bucket can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutBucketPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetBucketPolicy` | `$.Bucket` |

### Mitigation.S3-CONTROL.Bucket.3

IAM principals should be restricted to accessing only trusted Amazon S3 on Outposts bucket resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.S3-CONTROL.Bucket.4](#threats3-controlbucket4)

**Implemented by:** [Implementation.S3-CONTROL.Bucket.6](#implementations3-controlbucket6)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A bucket policy on an Amazon S3 on Outposts bucket in another account can grant your principals permissions such as `s3-outposts:GetObject`, `s3-outposts:PutObject`, and `s3-outposts:ReplicateObject`. These permissions cover object calls and replication writes made through the bucket's access points. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.S3-CONTROL.Bucket.4

An Amazon S3 on Outposts bucket should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.S3-CONTROL.Bucket.6](#threats3-controlbucket6)

**Implemented by:** [Implementation.S3-CONTROL.Bucket.7](#implementations3-controlbucket7), [Implementation.S3-CONTROL.Bucket.8](#implementations3-controlbucket8), [Implementation.S3-CONTROL.Bucket.9](#implementations3-controlbucket9)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): Your Amazon S3 on Outposts bucket supports a bucket policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your bucket and its objects to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutBucketPolicy` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetBucketPolicy` | `$.Bucket` |

### Mitigation.S3-CONTROL.Bucket.5

An Amazon S3 on Outposts bucket should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.S3-CONTROL.Bucket.2](#threats3-controlbucket2)

**Implemented by:** [Implementation.S3-CONTROL.Bucket.10](#implementations3-controlbucket10), [Implementation.S3-CONTROL.Bucket.11](#implementations3-controlbucket11)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your bucket by calling `PutBucketTagging` with `$.Tagging.TagSet[*].Key`, the tag keys of the bucket's tag set, which is a list of key-value pairs. Owner and purpose tags help track ownership and the business function each bucket supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutBucketTagging` | `$.Tagging.TagSet[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetBucketTagging` | `$.Bucket` |

### Mitigation.S3-CONTROL.Bucket.6

An Amazon S3 on Outposts bucket should have replication metrics enabled to collect detailed CloudWatch metrics

**Goal:** [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)

**Addresses:** [Threat.S3-CONTROL.Bucket.1](#threats3-controlbucket1), [Threat.S3-CONTROL.Bucket.3](#threats3-controlbucket3)

**Implemented by:** [Implementation.S3-CONTROL.Bucket.12](#implementations3-controlbucket12), [Implementation.S3-CONTROL.Bucket.13](#implementations3-controlbucket13)

**Scoping** (for [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)): Enabling the `$.ReplicationConfiguration.Rules[*].Destination.Metrics.Status` replication metrics setting on your Amazon S3 on Outposts bucket adds per-rule `BytesPendingReplication`, `OperationsPendingReplication` and `ReplicationLatency` to the default Amazon CloudWatch metrics. Collecting those metrics improves security visibility by providing finer-grained data for anomaly detection and incident response.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutBucketReplication` | `$.ReplicationConfiguration.Rules[*].Destination.Metrics.Status` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetBucketReplication` | `$.Bucket` |

### Mitigation.S3-CONTROL.Job.1

An Amazon S3 job's Batch Operations IAM role should be assumed only by Amazon S3 acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.S3-CONTROL.Job.4](#threats3-controljob4)

**Implemented by:** [Implementation.S3-CONTROL.Job.1](#implementations3-controljob1), [Implementation.S3-CONTROL.Job.2](#implementations3-controljob2), [Implementation.S3-CONTROL.Job.3](#implementations3-controljob3)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): The `$.RoleArn` request parameter of `CreateJob` sets the job's Batch Operations IAM role, and the role's trust policy specifies which principals can assume it. Allowing only Amazon S3, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateJob` | `$.RoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:DescribeJob` | `$.JobId` |

### Mitigation.S3-CONTROL.Job.2

An Amazon S3 job's generated manifest, object copy, and updated object should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.S3-CONTROL.Job.1](#threats3-controljob1), [Threat.S3-CONTROL.Job.3](#threats3-controljob3)

**Implemented by:** [Implementation.S3-CONTROL.Job.4](#implementations3-controljob4), [Implementation.S3-CONTROL.Job.5](#implementations3-controljob5)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): When calling `CreateJob`, you can set server-side encryption with AWS KMS keys (SSE-KMS) for an Amazon S3 job's generated manifest, object copies, and the objects whose encryption it updates. Using customer managed keys for this encryption gives you full control over key lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateJob` | `$.ManifestGenerator.S3JobManifestGenerator.ManifestOutputLocation.ManifestEncryption.SSE-KMS.KeyId`, `$.Operation.S3PutObjectCopy.SSEAwsKmsKeyId`, `$.Operation.S3UpdateObjectEncryption.ObjectEncryption.SSE-KMS.KMSKeyArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:DescribeJob` | `$.JobId` |

### Mitigation.S3-CONTROL.Job.3

An Amazon S3 job should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.S3-CONTROL.Job.2](#threats3-controljob2)

**Implemented by:** [Implementation.S3-CONTROL.Job.6](#implementations3-controljob6), [Implementation.S3-CONTROL.Job.7](#implementations3-controljob7)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a job through `$.Tags[*].Key`, the tag keys of a list of key/value pairs, on `CreateJob`, or replace an existing job's tag set by calling `PutJobTagging`. Owner and purpose tags help track ownership and the business function each job supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateJob` | `$.Tags[*].Key` |
| `s3-control:PutJobTagging` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetJobTagging` | `$.JobId` |

### Mitigation.S3-CONTROL.MultiRegionAccessPoint.1

An Amazon S3 Multi-Region Access Point should be accessed only from expected networks

**Goal:** [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)

**Addresses:** [Threat.S3-CONTROL.MultiRegionAccessPoint.3](#threats3-controlmultiregionaccesspoint3)

**Implemented by:** [Implementation.S3-CONTROL.MultiRegionAccessPoint.1](#implementations3-controlmultiregionaccesspoint1), [Implementation.S3-CONTROL.MultiRegionAccessPoint.2](#implementations3-controlmultiregionaccesspoint2), [Implementation.S3-CONTROL.MultiRegionAccessPoint.3](#implementations3-controlmultiregionaccesspoint3)

**Scoping** (for [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks)): Requests to your Multi-Region Access Point can originate from the public internet or from your VPCs through an interface VPC endpoint (powered by AWS PrivateLink), and your Multi-Region Access Point policy specifies which IAM principals can make them and under what conditions. A network perimeter helps you confirm that your Multi-Region Access Point can be accessed only from expected networks.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutMultiRegionAccessPointPolicy` | `$.Details.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetMultiRegionAccessPointPolicy` | `$.Name` |

### Mitigation.S3-CONTROL.MultiRegionAccessPoint.2

IAM principals should be restricted to accessing only trusted Amazon S3 Multi-Region Access Point resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.S3-CONTROL.MultiRegionAccessPoint.2](#threats3-controlmultiregionaccesspoint2)

**Implemented by:** [Implementation.S3-CONTROL.MultiRegionAccessPoint.4](#implementations3-controlmultiregionaccesspoint4)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): Your principals can call object operations through an Amazon S3 Multi-Region Access Point outside your organization when its resource-based policy grants them access. Those calls also require permission in your identity-based policies. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.S3-CONTROL.MultiRegionAccessPoint.3

An Amazon S3 Multi-Region Access Point's policy should limit permissions to a subset of IAM principals, rather than granting access to all IAM principals

**Goal:** [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)

**Addresses:** [Threat.S3-CONTROL.MultiRegionAccessPoint.1](#threats3-controlmultiregionaccesspoint1)

**Implemented by:** [Implementation.S3-CONTROL.MultiRegionAccessPoint.2](#implementations3-controlmultiregionaccesspoint2), [Implementation.S3-CONTROL.MultiRegionAccessPoint.5](#implementations3-controlmultiregionaccesspoint5), [Implementation.S3-CONTROL.MultiRegionAccessPoint.6](#implementations3-controlmultiregionaccesspoint6), [Implementation.S3-CONTROL.MultiRegionAccessPoint.7](#implementations3-controlmultiregionaccesspoint7)

**Scoping** (for [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition)): A Multi-Region Access Point can carry its own Multi-Region Access Point policy that names the IAM principals allowed to access objects through it, set through `$.Details.Policy`. Requiring explicit principal definitions rather than wildcard principals helps prevent the Multi-Region Access Point from inadvertently being made public or accessible to unintended actors.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutMultiRegionAccessPointPolicy` | `$.Details.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetMultiRegionAccessPointPolicy` | `$.Name` |
| `s3-control:GetMultiRegionAccessPointPolicyStatus` | `$.Name` |

### Mitigation.S3-CONTROL.MultiRegionAccessPoint.4

An Amazon S3 Multi-Region Access Point should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.S3-CONTROL.MultiRegionAccessPoint.4](#threats3-controlmultiregionaccesspoint4)

**Implemented by:** [Implementation.S3-CONTROL.MultiRegionAccessPoint.8](#implementations3-controlmultiregionaccesspoint8), [Implementation.S3-CONTROL.MultiRegionAccessPoint.9](#implementations3-controlmultiregionaccesspoint9), [Implementation.S3-CONTROL.MultiRegionAccessPoint.10](#implementations3-controlmultiregionaccesspoint10), [Implementation.S3-CONTROL.MultiRegionAccessPoint.11](#implementations3-controlmultiregionaccesspoint11)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): Your Amazon S3 Multi-Region Access Point supports a Multi-Region Access Point policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your Multi-Region Access Points to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutMultiRegionAccessPointPolicy` | `$.Details.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetMultiRegionAccessPointPolicy` | `$.Name` |
| `s3-control:GetMultiRegionAccessPointPolicyStatus` | `$.Name` |

### Mitigation.S3-CONTROL.MultiRegionAccessPoint.5

An Amazon S3 Multi-Region Access Point should be accessed by an AWS service principal, such as the Amazon CloudFront service principal, only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.S3-CONTROL.MultiRegionAccessPoint.5](#threats3-controlmultiregionaccesspoint5)

**Implemented by:** [Implementation.S3-CONTROL.MultiRegionAccessPoint.12](#implementations3-controlmultiregionaccesspoint12), [Implementation.S3-CONTROL.MultiRegionAccessPoint.13](#implementations3-controlmultiregionaccesspoint13), [Implementation.S3-CONTROL.MultiRegionAccessPoint.14](#implementations3-controlmultiregionaccesspoint14), [Implementation.S3-CONTROL.MultiRegionAccessPoint.15](#implementations3-controlmultiregionaccesspoint15)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your Multi-Region Access Point can grant an AWS service principal, such as the Amazon CloudFront service principal (`cloudfront.amazonaws.com`), permission to read objects through it. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutMultiRegionAccessPointPolicy` | `$.Details.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetMultiRegionAccessPointPolicy` | `$.Name` |

### Mitigation.S3-CONTROL.MultiRegionAccessPoint.6

An Amazon S3 Multi-Region Access Point should be protected by Amazon S3 Block Public Access

**Goal:** [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa)

**Addresses:** [Threat.S3-CONTROL.MultiRegionAccessPoint.1](#threats3-controlmultiregionaccesspoint1)

**Implemented by:** [Implementation.S3-CONTROL.MultiRegionAccessPoint.16](#implementations3-controlmultiregionaccesspoint16), [Implementation.S3-CONTROL.MultiRegionAccessPoint.17](#implementations3-controlmultiregionaccesspoint17), [Implementation.S3-CONTROL.MultiRegionAccessPoint.18](#implementations3-controlmultiregionaccesspoint18), [Implementation.S3-CONTROL.MultiRegionAccessPoint.19](#implementations3-controlmultiregionaccesspoint19), [Implementation.S3-CONTROL.MultiRegionAccessPoint.20](#implementations3-controlmultiregionaccesspoint20)

**Scoping** (for [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa)): Each Amazon S3 Multi-Region Access Point has its own Block Public Access settings, which are enabled by default and can't be changed after creation. These settings block public access granted through access control lists (ACLs) and resource-based policies for requests made through the Multi-Region Access Point. Keeping them enabled helps prevent public access without requiring additional network or IAM controls.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateMultiRegionAccessPoint` | `$.Details.PublicAccessBlock.BlockPublicAcls`, `$.Details.PublicAccessBlock.BlockPublicPolicy`, `$.Details.PublicAccessBlock.IgnorePublicAcls`, `$.Details.PublicAccessBlock.RestrictPublicBuckets` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetMultiRegionAccessPoint` | `$.Name` |
| `s3-control:ListMultiRegionAccessPoints` | `$.x-amz-account-id` |

### Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.1

IAM principals should be restricted to accessing only trusted Amazon S3 Object Lambda Access Point resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.S3-CONTROL.ObjectLambdaAccessPoint.3](#threats3-controlobjectlambdaaccesspoint3)

**Implemented by:** [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.1](#implementations3-controlobjectlambdaaccesspoint1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A resource-based policy on an Object Lambda Access Point in another account can grant your principals permission to request objects through that access point. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2

An Amazon S3 Object Lambda Access Point should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.S3-CONTROL.ObjectLambdaAccessPoint.4](#threats3-controlobjectlambdaaccesspoint4)

**Implemented by:** [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.2](#implementations3-controlobjectlambdaaccesspoint2), [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.3](#implementations3-controlobjectlambdaaccesspoint3), [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.4](#implementations3-controlobjectlambdaaccesspoint4)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An Amazon S3 Object Lambda Access Point supports a resource-based policy that specifies who can access it and what actions they can perform. The identity perimeter helps restrict access to your Object Lambda Access Points to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutAccessPointPolicyForObjectLambda` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessPointPolicyForObjectLambda` | `$.Name` |
| `s3-control:GetAccessPointPolicyStatusForObjectLambda` | `$.Name` |

### Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3

An Amazon S3 Object Lambda Access Point should be accessed by an AWS service principal, such as the Amazon CloudFront service principal, only when the service principal is acting on behalf of a trusted resource, AWS account, or organization

**Goal:** [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)

**Addresses:** [Threat.S3-CONTROL.ObjectLambdaAccessPoint.5](#threats3-controlobjectlambdaaccesspoint5)

**Implemented by:** [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.5](#implementations3-controlobjectlambdaaccesspoint5), [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.6](#implementations3-controlobjectlambdaaccesspoint6), [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.7](#implementations3-controlobjectlambdaaccesspoint7)

**Scoping** (for [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies)): A resource-based policy on your Object Lambda Access Point can grant an AWS service principal, such as the Amazon CloudFront service principal (`cloudfront.amazonaws.com`), the `s3-object-lambda:Get*` actions. That policy should restrict which accounts or resources the service may act on behalf of.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutAccessPointPolicyForObjectLambda` | `$.Policy` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessPointPolicyForObjectLambda` | `$.Name` |

### Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4

An Amazon S3 Object Lambda Access Point should have request metrics enabled to collect detailed CloudWatch metrics

**Goal:** [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)

**Addresses:** [Threat.S3-CONTROL.ObjectLambdaAccessPoint.1](#threats3-controlobjectlambdaaccesspoint1), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.2](#threats3-controlobjectlambdaaccesspoint2)

**Implemented by:** [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.8](#implementations3-controlobjectlambdaaccesspoint8), [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.9](#implementations3-controlobjectlambdaaccesspoint9), [Implementation.S3-CONTROL.ObjectLambdaAccessPoint.10](#implementations3-controlobjectlambdaaccesspoint10)

**Scoping** (for [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)): Request metrics, turned on through the `$.Configuration.CloudWatchMetricsEnabled` request parameter, add Amazon CloudWatch metrics for your Object Lambda Access Point, such as request counts, errors, and Lambda invocations. Collecting those metrics improves security visibility by providing finer-grained data for anomaly detection and incident response.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateAccessPointForObjectLambda` | `$.Configuration.CloudWatchMetricsEnabled` |
| `s3-control:PutAccessPointConfigurationForObjectLambda` | `$.Configuration.CloudWatchMetricsEnabled` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetAccessPointConfigurationForObjectLambda` | `$.Name` |

### Mitigation.S3-CONTROL.PublicAccessBlock.1

An AWS account should be protected by Amazon S3 Block Public Access

**Goal:** [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa)

**Addresses:** [Threat.S3-CONTROL.PublicAccessBlock.1](#threats3-controlpublicaccessblock1)

**Implemented by:** [Implementation.S3-CONTROL.PublicAccessBlock.1](#implementations3-controlpublicaccessblock1), [Implementation.S3-CONTROL.PublicAccessBlock.2](#implementations3-controlpublicaccessblock2), [Implementation.S3-CONTROL.PublicAccessBlock.3](#implementations3-controlpublicaccessblock3), [Implementation.S3-CONTROL.PublicAccessBlock.4](#implementations3-controlpublicaccessblock4), [ManagedControl.S3-CONTROL.PublicAccessBlock.1](#managedcontrols3-controlpublicaccessblock1), [ManagedControl.S3-CONTROL.PublicAccessBlock.2](#managedcontrols3-controlpublicaccessblock2)

**Scoping** (for [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa)): Your AWS account holds four Block Public Access settings for the general purpose buckets and access points it owns. They make Amazon S3 block or ignore public ACLs and block or restrict public bucket and access point policies in all AWS Regions. Turning them on gives you a dedicated, centralized toggle that helps prevent public access without requiring additional network or IAM controls.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutPublicAccessBlock` | `$.PublicAccessBlockConfiguration.BlockPublicAcls`, `$.PublicAccessBlockConfiguration.BlockPublicPolicy`, `$.PublicAccessBlockConfiguration.IgnorePublicAcls`, `$.PublicAccessBlockConfiguration.RestrictPublicBuckets` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetPublicAccessBlock` | `$.x-amz-account-id` |

### Mitigation.S3-CONTROL.StorageLensConfiguration.1

An Amazon S3 Storage Lens configuration should have activity metrics, detailed status code metrics, advanced cost optimization metrics, advanced data protection metrics, advanced performance metrics, Intelligent-Tiering access tier metrics, prefix aggregation, Storage Lens group aggregation, and the expanded prefixes metrics report enabled to collect detailed non-CloudWatch metrics

**Goal:** [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)

**Addresses:** [Threat.S3-CONTROL.StorageLensConfiguration.1](#threats3-controlstoragelensconfiguration1), [Threat.S3-CONTROL.StorageLensConfiguration.4](#threats3-controlstoragelensconfiguration4)

**Implemented by:** [Implementation.S3-CONTROL.StorageLensConfiguration.1](#implementations3-controlstoragelensconfiguration1), [Implementation.S3-CONTROL.StorageLensConfiguration.2](#implementations3-controlstoragelensconfiguration2), [Implementation.S3-CONTROL.StorageLensConfiguration.3](#implementations3-controlstoragelensconfiguration3)

**Scoping** (for [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics)): Your Amazon S3 Storage Lens configuration supports activity metrics, detailed status code metrics, advanced cost optimization metrics, advanced data protection metrics, advanced performance metrics, Intelligent-Tiering access tier metrics, prefix aggregation, Storage Lens group aggregation, and the expanded prefixes metrics report through settings that determine which metrics S3 Storage Lens aggregates daily while the configuration is enabled. These features capture detailed operational and security telemetry, such as storage, request, status code, data protection, and performance metrics, kept outside Amazon CloudWatch Metrics.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutStorageLensConfiguration` | `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedCostOptimizationMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedCostOptimizationMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.PrefixLevel.StorageMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.StorageLensGroupLevel.SelectionCriteria.Include[*]`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Arn`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.IsEnabled`, `$.StorageLensConfiguration.IntAccessTiers.IsEnabled`, `$.StorageLensConfiguration.IsEnabled` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetStorageLensConfiguration` | `$.ConfigId` |
| `s3-control:ListStorageLensConfigurations` | `$.x-amz-account-id` |

### Mitigation.S3-CONTROL.StorageLensConfiguration.2

An Amazon S3 Storage Lens configuration's default metrics report export file, default metrics report table, expanded prefixes metrics report export file, and expanded prefixes metrics report table should be encrypted with an AWS KMS customer managed key

**Goal:** [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)

**Addresses:** [Threat.S3-CONTROL.StorageLensConfiguration.2](#threats3-controlstoragelensconfiguration2)

**Implemented by:** [Implementation.S3-CONTROL.StorageLensConfiguration.4](#implementations3-controlstoragelensconfiguration4), [Implementation.S3-CONTROL.StorageLensConfiguration.5](#implementations3-controlstoragelensconfiguration5)

**Scoping** (for [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption)): An Amazon S3 Storage Lens configuration can specify server-side encryption with AWS KMS keys (SSE-KMS) for its metrics export files and tables. Using a customer managed key for this encryption gives you full control over the key's lifecycle and permissions.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutStorageLensConfiguration` | `$.StorageLensConfiguration.DataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.DataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetStorageLensConfiguration` | `$.ConfigId` |

### Mitigation.S3-CONTROL.StorageLensConfiguration.3

An Amazon S3 Storage Lens configuration should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.S3-CONTROL.StorageLensConfiguration.3](#threats3-controlstoragelensconfiguration3)

**Implemented by:** [Implementation.S3-CONTROL.StorageLensConfiguration.6](#implementations3-controlstoragelensconfiguration6), [Implementation.S3-CONTROL.StorageLensConfiguration.7](#implementations3-controlstoragelensconfiguration7), [Implementation.S3-CONTROL.StorageLensConfiguration.8](#implementations3-controlstoragelensconfiguration8)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag a Storage Lens configuration through `$.Tags[*].Key`, the tag keys of a list of key-value pairs, on `PutStorageLensConfiguration`, or later through `PutStorageLensConfigurationTagging`. Owner and purpose tags help track ownership and the business function each Storage Lens configuration supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutStorageLensConfiguration` | `$.Tags[*].Key` |
| `s3-control:PutStorageLensConfigurationTagging` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetStorageLensConfigurationTagging` | `$.ConfigId` |

### Mitigation.S3-CONTROL.StorageLensConfiguration.4

An Amazon S3 Storage Lens configuration should have CloudWatch publishing, activity metrics, detailed status code metrics, and advanced data protection metrics enabled to collect detailed CloudWatch metrics

**Goal:** [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)

**Addresses:** [Threat.S3-CONTROL.StorageLensConfiguration.1](#threats3-controlstoragelensconfiguration1), [Threat.S3-CONTROL.StorageLensConfiguration.4](#threats3-controlstoragelensconfiguration4)

**Implemented by:** [Implementation.S3-CONTROL.StorageLensConfiguration.9](#implementations3-controlstoragelensconfiguration9), [Implementation.S3-CONTROL.StorageLensConfiguration.10](#implementations3-controlstoragelensconfiguration10), [Implementation.S3-CONTROL.StorageLensConfiguration.11](#implementations3-controlstoragelensconfiguration11)

**Scoping** (for [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)): CloudWatch publishing, turned on through the `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled` setting, sends your Amazon S3 Storage Lens configuration's daily metrics to the `AWS/S3/Storage-Lens` CloudWatch namespace, including request counts, HTTP status code counts, and unsupported TLS request counts when activity metrics, detailed status code metrics, and advanced data protection metrics are enabled. Collecting those metrics improves security visibility by providing finer-grained data for anomaly detection and incident response.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:PutStorageLensConfiguration` | `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled`, `$.StorageLensConfiguration.IsEnabled` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:GetStorageLensConfiguration` | `$.ConfigId` |
| `s3-control:ListStorageLensConfigurations` | *(any parameter)* |

### Mitigation.S3-CONTROL.StorageLensGroup.1

An Amazon S3 Storage Lens group should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.S3-CONTROL.StorageLensGroup.1](#threats3-controlstoragelensgroup1)

**Implemented by:** [Implementation.S3-CONTROL.StorageLensGroup.1](#implementations3-controlstoragelensgroup1), [Implementation.S3-CONTROL.StorageLensGroup.2](#implementations3-controlstoragelensgroup2), [Implementation.S3-CONTROL.StorageLensGroup.3](#implementations3-controlstoragelensgroup3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an Amazon S3 Storage Lens group by passing `$.Tags[*].Key`, the tag keys of a list of key-value pairs, to `CreateStorageLensGroup` or later to `TagResource`. Owner and purpose tags help track ownership and the business function each Storage Lens group supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `s3-control:CreateStorageLensGroup` | `$.Tags[*].Key` |
| `s3-control:TagResource` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `s3-control:ListTagsForResource` | `$.ResourceArn` |

---

## Implementations

### Implementation.S3-CONTROL.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.1](#mitigations3-control1)

**Scoping** (for [Mitigation.S3-CONTROL.1](#mitigations3-control1)): This implementation guidance recommends using your VPC endpoint policy to govern Amazon S3 API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: Amazon S3 data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/s3_endpoint_policy.json)

### Implementation.S3-CONTROL.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `s3-control:CreateJob`
- `s3-control:GetDataAccess`

**Implements:** [Mitigation.S3-CONTROL.1](#mitigations3-control1), [Mitigation.S3-CONTROL.2](#mitigations3-control2)

**Scoping** (for [Mitigation.S3-CONTROL.1](#mitigations3-control1)): This implementation guidance recommends recording Amazon S3 API calls made through your VPC endpoints, which are logged with an `eventSource` of `s3.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

**Scoping** (for [Mitigation.S3-CONTROL.2](#mitigations3-control2)): This implementation guidance recommends recording Amazon S3 API calls made through your VPC endpoints, which are logged with an `eventSource` of `s3.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.S3-CONTROL.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.2](#mitigations3-control2)

**Scoping** (for [Mitigation.S3-CONTROL.2](#mitigations3-control2)): This implementation guidance recommends governing Amazon S3 API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making Amazon S3 API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: Amazon S3 data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/s3_endpoint_policy.json)

### Implementation.S3-CONTROL.AccessGrant.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessGrant`: `$.Grantee.GranteeType`, `$.Grantee.GranteeIdentifier`

**Implements:** [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1)): This implementation guidance recommends validating `$.Grantee.GranteeType` and `$.Grantee.GranteeIdentifier`, the access grant's grantee, before provisioning an access grant in your S3 Access Grants instance. The hook helps prevent an access grant that grants a principal outside your zone of trust access to your S3 data from being provisioned.

### Implementation.S3-CONTROL.AccessGrant.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::AccessGrant`: `$.configuration.Grantee.GranteeType`, `$.configuration.Grantee.GranteeIdentifier`

**Implements:** [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1)): This implementation guidance recommends reading `$.configuration.Grantee.GranteeType` and `$.configuration.Grantee.GranteeIdentifier`, the grantee setting that names the identity your grant allows to request data access, and evaluating it for grants that allow access from outside your zone of trust. Flagging those grants helps you detect access to your access grant that extends beyond trusted identities.

### Implementation.S3-CONTROL.AccessGrant.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1)): This implementation guidance recommends governing Amazon S3 API calls against your resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your resources.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.S3-CONTROL.AccessGrant.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessGrant`: `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an access grant that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.S3-CONTROL.AccessGrant.5

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::AccessGrant`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each access grant and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each access grant to an accountable owner and the business function it supports.

### Implementation.S3-CONTROL.AccessGrant.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:CreateAccessGrant` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:TagResource` | `arn:aws:s3:*:*:access-grants/default/grant/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:UntagResource` | `arn:aws:s3:*:*:access-grants/default/grant/*` | `aws:TagKeys` |

**Implements:** [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2)): This implementation guidance recommends restricting `s3:CreateAccessGrant` and `s3:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an access grant without the owner and purpose tag keys, or removing them through `s3:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.S3-CONTROL.AccessGrantsInstance.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.1](#mitigations3-controlaccessgrantsinstance1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.1](#mitigations3-controlaccessgrantsinstance1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon S3 API calls. As a result, your identities are restricted from accessing Access Grants instances outside your organization, not from using credentials those instances vend.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.S3-CONTROL.AccessGrantsInstance.2

*Resource policy — Preventive*

Attaches to `AWS::S3::AccessGrantsInstance` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:GetAccessGrantsInstanceForPrefix`, `s3:GetDataAccess`, `s3:ListAccessGrants`, `s3:ListAccessGrantsLocations`, `s3:ListCallerAccessGrants` | `arn:${Partition}:s3:${Region}:${Account}:access-grants/default` | `aws:PrincipalAccount` |

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2)): This implementation guidance recommends governing credential requests and grant listings in your Amazon S3 Access Grants instance's resource-based policy, `$.Policy`, with the `aws:PrincipalAccount` condition key. As a result, principals outside the accounts you name are restricted from requesting credentials or listing grants, even when a grant matches their identity.

**Reference:** Confirm that resource-based policies grant access only to authorized identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.AccessGrantsInstance.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListAccessGrantsInstances` with `$.x-amz-account-id`, `$.NextToken`; check `$.AccessGrantsInstancesList[*].AccessGrantsInstanceArn`, `$.NextToken`
2. Call `s3-control:GetAccessGrantsInstanceResourcePolicy` with `$.x-amz-account-id`; check `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2)): This implementation guidance recommends evaluating the resource-based policy at `$.Policy` of your S3 Access Grants instance for grants to a wildcard principal. Flagging an S3 Access Grants instance whose policy grants access to a wildcard principal without an organization condition helps you detect a policy that can grant public access.

### Implementation.S3-CONTROL.AccessGrantsInstance.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2)): This implementation guidance recommends governing Amazon S3 API calls against your Amazon S3 resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services that access them on your behalf (`aws:PrincipalIsAWSService`). As a result, principals outside your organization are restricted from accessing your Amazon S3 resources, even when an S3 Access Grants instance's resource-based policy specifies a wildcard principal.

**Reference:** To restrict access to trusted identities at scale, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)
- [RCP sample: restrict resource access to principals in the same organizational unit](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Establish-intra-organization-boundaries/Deny-access-to-resources-in-an-organizational-unit%2Cexcept-for-principals-from-the-same-or-specified-organizational-unit.json)

### Implementation.S3-CONTROL.AccessGrantsInstance.5

*Resource policy — Preventive*

Attaches to `AWS::S3::AccessGrantsInstance` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `arn:${Partition}:s3:${Region}:${Account}:access-grants/default` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3:*` | `arn:${Partition}:s3:${Region}:${Account}:access-grants/default` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3)): This implementation guidance recommends governing Amazon S3 API calls against your Access Grants instance with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your Access Grants instance.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf.

As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`.

To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys.

Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.AccessGrantsInstance.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListAccessGrantsInstances` with `$.x-amz-account-id`, `$.NextToken`; check `$.AccessGrantsInstancesList[*].AccessGrantsInstanceArn`, `$.NextToken`
2. Call `s3-control:GetAccessGrantsInstanceResourcePolicy` with `$.x-amz-account-id`; check `$.Policy`
3. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
4. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3)): This implementation guidance recommends reading `$.Policy`, the resource-based policy returned by `GetAccessGrantsInstanceResourcePolicy`, and evaluating it for access beyond your reference policy, permissions you specify such as `s3:GetDataAccess` and `s3:ListAccessGrants`, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your Amazon S3 Access Grants instance that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessGrantsInstance.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3)): This implementation guidance recommends governing Amazon S3 API calls against your resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your resources.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.S3-CONTROL.AccessGrantsInstance.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessGrantsInstance`: `$.IdentityCenterArn`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4)): This implementation guidance recommends validating `$.IdentityCenterArn`, the IAM Identity Center instance associated with your Amazon S3 Access Grants instance for trusted identity propagation, before provisioning. Requiring trusted IAM Identity Center instances helps prevent an Amazon S3 Access Grants instance that designates an untrusted provider from being provisioned.

### Implementation.S3-CONTROL.AccessGrantsInstance.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListAccessGrantsInstances` with `$.x-amz-account-id`, `$.NextToken`; check `$.AccessGrantsInstancesList[*].AccessGrantsInstanceArn`, `$.AccessGrantsInstancesList[*].IdentityCenterInstanceArn`, `$.NextToken`
2. Call `s3-control:GetAccessGrantsInstanceResourcePolicy` with `$.x-amz-account-id`; check `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4)): This implementation guidance recommends reading `$.AccessGrantsInstancesList[*].IdentityCenterInstanceArn` and `$.Policy`, the IAM Identity Center instance whose users and groups your S3 Access Grants instance matches to its grants and the resource-based policy whose `aws:OriginIdentity/Issuer` and `aws:IdentityCenterInstanceArn` conditions name the sign-in sources it accepts. Flagging an S3 Access Grants instance whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access.

### Implementation.S3-CONTROL.AccessGrantsInstance.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessGrantsInstance`: `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon S3 Access Grants instance that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.S3-CONTROL.AccessGrantsInstance.11

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::AccessGrantsInstance`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Amazon S3 Access Grants instance and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each S3 Access Grants instance to an accountable owner and the business function it supports.

### Implementation.S3-CONTROL.AccessGrantsInstance.12

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:CreateAccessGrantsInstance` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:TagResource` | `arn:aws:s3:*:*:access-grants/default` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:UntagResource` | `arn:aws:s3:*:*:access-grants/default` | `aws:TagKeys` |

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5)): This implementation guidance recommends restricting `s3:CreateAccessGrantsInstance` and `s3:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an S3 Access Grants instance without the owner and purpose tag keys, or removing them through `s3:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.S3-CONTROL.AccessGrantsLocation.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessGrantsLocation`: `$.IamRoleArn`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1)): This implementation guidance recommends validating the trust policy of `$.IamRoleArn`, your Access Grants location's IAM role, including source conditions on service principals, before provisioning. This helps prevent the Access Grants location from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessGrantsLocation.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListAccessGrantsLocations` with `$.x-amz-account-id`, `$.NextToken`; check `$.AccessGrantsLocationsList[*].IAMRoleArn`, `$.NextToken`
2. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
3. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1)): This implementation guidance recommends reading `$.AccessGrantsLocationsList[*].IAMRoleArn`, your Access Grants location's IAM role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessGrantsLocation.3

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `access-grants.s3.amazonaws.com` | `sts:AssumeRole`, `sts:SetSourceIdentity` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1)): This implementation guidance recommends a trust policy that restricts assumption of your Access Grants location's IAM role, `$.IAMRoleArn` on `CreateAccessGrantsLocation` and `UpdateAccessGrantsLocation`, to the `access-grants.s3.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent Amazon S3 from assuming the role on behalf of S3 Access Grants instances outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.AccessGrantsLocation.4

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Access Grants location's IAM role, `$.IAMRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.S3-CONTROL.AccessGrantsLocation.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessGrantsLocation`: `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Access Grants location that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.S3-CONTROL.AccessGrantsLocation.6

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::AccessGrantsLocation`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Access Grants location and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Access Grants location to an accountable owner and the business function it supports.

### Implementation.S3-CONTROL.AccessGrantsLocation.7

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:CreateAccessGrantsLocation` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:TagResource` | `arn:aws:s3:*:*:access-grants/default/location/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:UntagResource` | `arn:aws:s3:*:*:access-grants/default/location/*` | `aws:TagKeys` |

**Implements:** [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2)): This implementation guidance recommends restricting `s3:CreateAccessGrantsLocation` and `s3:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Access Grants location without the owner and purpose tag keys, or removing them through `s3:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.S3-CONTROL.AccessPoint.1

*Resource policy — Preventive*

Attaches to `AWS::S3::AccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}`, `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}/object/*` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)): This implementation guidance recommends governing Amazon S3 API calls against your access point with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in its resource-based policy. These conditions help restrict access point and object access to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** Confirm that resource-based policies grant access only to expected networks. As a defense-in-depth measure, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.S3-CONTROL.AccessPoint.2

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessPoint`: `$.Policy`, `$.VpcConfiguration.VpcId`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)): This implementation guidance recommends validating `$.Policy`, your access point's resource-based policy, for network condition keys such as `aws:SourceVpc` and `aws:VpceOrgID`, and `$.VpcConfiguration.VpcId`, its VPC network origin, before provisioning your access point. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your access point.

### Implementation.S3-CONTROL.AccessPoint.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Express::AccessPoint`: `$.Policy`, `$.VpcConfiguration.VpcId`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)): This implementation guidance recommends validating `$.Policy`, your access point's resource-based policy, for the `aws:SourceVpc`, `aws:SourceVpce`, and `aws:SourceIp` condition keys, and `$.VpcConfiguration.VpcId`, its VPC network origin, before provisioning your access point. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your access point.

### Implementation.S3-CONTROL.AccessPoint.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Outposts::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)): This implementation guidance recommends validating `$.Policy`, your access point's resource-based policy, for the `aws:SourceIp` condition key before provisioning your access point. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your access point.

### Implementation.S3-CONTROL.AccessPoint.5

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)): This implementation guidance recommends governing Amazon S3 API calls against your access points with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in a resource control policy (RCP). These conditions help restrict access to your access points to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks at scale, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)
- [RCP sample: network perimeter policy with aws:VpceOrgID](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/network_perimeter_vpceorgid_rcp.json)

### Implementation.S3-CONTROL.AccessPoint.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.2](#mitigations3-controlaccesspoint2)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.2](#mitigations3-controlaccesspoint2)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon S3 API calls. As a result, your identities are restricted from sending object requests through access points outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.S3-CONTROL.AccessPoint.7

*Resource policy — Preventive*

Attaches to `AWS::S3::AccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:GetObject`, `s3:ListBucket`, `s3:PutObject` | `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}`, `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}/object/${ObjectName}` | `aws:PrincipalAccount` |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)): This implementation guidance recommends governing `s3:GetObject`, `s3:PutObject`, and `s3:ListBucket` in your access point's access point policy, `$.Policy`, with the `aws:PrincipalAccount` condition key. As a result, principals outside the accounts you name are restricted from accessing objects through the access point, even when they can reach its endpoint.

**Reference:** Confirm that resource-based policies grant access only to authorized identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.AccessPoint.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)): This implementation guidance recommends validating the access point policy declared in your access point's `$.Policy` with a public-access check before provisioning the access point. A policy that can grant public access fails this check, helping prevent a public-access grant on your access point from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`) use automated reasoning to provide a higher level of assurance, provably verifying that a policy does not grant public access.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)

### Implementation.S3-CONTROL.AccessPoint.9

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Express::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)): This implementation guidance recommends validating the access point policy declared in `$.Policy` on your directory bucket access point with a public-access check before provisioning the access point. A policy that can grant public access fails this check, helping prevent a public-access grant on your access point from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`) use automated reasoning to provide a higher level of assurance, provably verifying that a policy does not grant public access.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)

### Implementation.S3-CONTROL.AccessPoint.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Outposts::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)): This implementation guidance recommends validating the access point policy declared in `$.Policy` of your Outposts access point with a public-access check before provisioning the access point. A policy that can grant public access fails this check, helping prevent a public-access grant on your access point from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`) use automated reasoning to provide a higher level of assurance, provably verifying that a policy does not grant public access.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)

### Implementation.S3-CONTROL.AccessPoint.11

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::AccessPoint`: `$.configuration.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)): This implementation guidance recommends evaluating the access point policy recorded at `$.configuration.Policy` for your access point through an IAM Access Analyzer public-access check. Flagging an access point whose public-access verdict at `$.result` is not `PASS` helps you detect a policy that can grant public access.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`) use automated reasoning to provide a higher level of assurance, provably verifying that a policy does not grant public access.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)

### Implementation.S3-CONTROL.AccessPoint.12

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3)): This implementation guidance recommends governing Amazon S3 API calls against your Amazon S3 resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services that access them on your behalf (`aws:PrincipalIsAWSService`). As a result, principals outside your organization are restricted from accessing your Amazon S3 resources, even when an access point's access point policy specifies a wildcard principal.

**Reference:** To restrict access to trusted identities at scale, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)
- [RCP sample: restrict resource access to principals in the same organizational unit](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Establish-intra-organization-boundaries/Deny-access-to-resources-in-an-organizational-unit%2Cexcept-for-principals-from-the-same-or-specified-organizational-unit.json)

### Implementation.S3-CONTROL.AccessPoint.13

*Resource policy — Preventive*

Attaches to `AWS::S3::AccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}`, `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}/object/${ObjectName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3:*` | `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}`, `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}/object/${ObjectName}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |
| `s3express:CreateSession` | `arn:${Partition}:s3express:${Region}:${Account}:accesspoint/${AccessPointName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3express:CreateSession` | `arn:${Partition}:s3express:${Region}:${Account}:accesspoint/${AccessPointName}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)): This implementation guidance recommends governing Amazon S3 API calls against your access point with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your access point.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf.

As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`.

To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys.

Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.AccessPoint.14

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)): This implementation guidance recommends validating `$.Policy`, the resource-based policy on the access point, before provisioning an Amazon S3 access point for a general purpose bucket. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessPoint.15

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Express::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)): This implementation guidance recommends validating `$.Policy`, the resource-based policy on your access point, before provisioning an access point for your directory bucket. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessPoint.16

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Outposts::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)): This implementation guidance recommends validating `$.Policy`, the resource-based policy on the access point, before provisioning an S3 on Outposts access point. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify, such as a named action, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessPoint.17

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::AccessPoint`: `$.configuration.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)): This implementation guidance recommends reading `$.configuration.Policy`, the resource-based policy attached to your access point, and evaluating it for public access, access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your access point that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessPoint.18

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4)): This implementation guidance recommends governing Amazon S3 API calls against your resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your resources.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.S3-CONTROL.AccessPoint.19

*Resource policy — Preventive*

Attaches to `AWS::S3::AccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:GetObject`, `s3:PutObject` | `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}/object/${ObjectName}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)): This implementation guidance recommends governing `s3:GetObject` and `s3:PutObject` on your access point with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from reading or writing objects through your access point.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.AccessPoint.20

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)): This implementation guidance recommends validating `$.Policy`, your Amazon S3 access point's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessPoint.21

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Express::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)): This implementation guidance recommends validating `$.Policy`, your access point's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessPoint.22

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Outposts::AccessPoint`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)): This implementation guidance recommends validating `$.Policy`, your Amazon S3 access point's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessPoint.23

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::AccessPoint`: `$.configuration.Policy`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)): This implementation guidance recommends reading `$.configuration.Policy`, your access point's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain.

The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.AccessPoint.24

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5)): This implementation guidance recommends restricting Amazon S3 API calls AWS services make against your access points on your behalf (`aws:PrincipalIsAWSService`) with the `aws:SourceOrgID` and `aws:SourceAccount` condition keys in a resource control policy (RCP). These conditions help prevent AWS services from accessing your access points on behalf of resources outside your organization, regardless of what each access point's resource-based policy grants.

**Reference:** To restrict service access to your resources at scale, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. These keys are included in the request context only for requests by AWS service principals, so apply them when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: enforce controls on AWS services that use service principals](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Restrict-resource-access-patterns/Enforce-controls-on-AWS-services-that-use-service-principals-to-access-your-resources.json)

### Implementation.S3-CONTROL.AccessPoint.25

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessPoint`: `$.PublicAccessBlockConfiguration.BlockPublicAcls`, `$.PublicAccessBlockConfiguration.IgnorePublicAcls`, `$.PublicAccessBlockConfiguration.BlockPublicPolicy`, `$.PublicAccessBlockConfiguration.RestrictPublicBuckets`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)): This implementation guidance recommends validating your access point's four Block Public Access settings before provisioning. The check passes when all four settings are true or when the whole settings block is omitted, leaving the enabled defaults in place. Because you can set these settings only at creation, the check helps prevent an access point with any setting disabled from being provisioned.

### Implementation.S3-CONTROL.AccessPoint.26

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `s3-control:CreateAccessPoint` — `$.PublicAccessBlockConfiguration.BlockPublicAcls` = `false`, `$.PublicAccessBlockConfiguration.BlockPublicPolicy` = `false`, `$.PublicAccessBlockConfiguration.IgnorePublicAcls` = `false`, `$.PublicAccessBlockConfiguration.RestrictPublicBuckets` = `false`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)): This implementation guidance recommends flagging `CreateAccessPoint` management events that set any of the access point's Block Public Access settings to false. For an access point for a general purpose bucket, you can turn these settings off only at creation. Flagging these events helps you detect an access point created with weakened public access protection and review the principal that made the call.

### Implementation.S3-CONTROL.AccessPoint.27

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::AccessPoint`: `$.configuration.PublicAccessBlockConfiguration.BlockPublicAcls`, `$.configuration.PublicAccessBlockConfiguration.IgnorePublicAcls`, `$.configuration.PublicAccessBlockConfiguration.BlockPublicPolicy`, `$.configuration.PublicAccessBlockConfiguration.RestrictPublicBuckets`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)): This implementation guidance recommends flagging an Amazon S3 access point when its configuration item records any Block Public Access setting as disabled. You can choose these settings only when you create the access point. The resulting evaluations help you identify access points to review and recreate with all four settings turned on.

### Implementation.S3-CONTROL.AccessPoint.28

*Declarative policy — Preventive*

Governs the `S3_POLICY` declarative policy attributes below.

- `$.s3_attributes.public_access_block_configuration`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)): This implementation guidance recommends enabling `$.s3_attributes.public_access_block_configuration`, the organization-level S3 Block Public Access setting, in an Amazon S3 declarative policy. Amazon S3 enforces all four settings at the account level and applies the most restrictive combination with each access point's own settings. This helps protect your access points from public access, including those whose own settings were disabled at creation.

### Implementation.S3-CONTROL.AccessPoint.29

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:CreateAccessPoint` | `*` | `aws:PrincipalArn` (alternatives: `aws:PrincipalTag/${TagKey}`) |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)): This implementation guidance recommends applying the `aws:PrincipalArn` condition key in a service control policy (SCP) to govern `s3:CreateAccessPoint`. You can set an access point's Block Public Access settings only when you create it. As a result, principals you haven't approved are restricted from creating access points and choosing those settings.

**Reference:** To restrict access to select principals, use the `aws:PrincipalArn` or `aws:PrincipalTag/tag-key` condition keys. Use `aws:PrincipalArn` to specify the Amazon Resource Names (ARNs) of the principals. Those ARNs can follow a naming convention or an IAM path that scopes the restriction to a set of principals without enumerating each one. Use `aws:PrincipalTag/tag-key` to identify those principals by a tag attached to them. Choose the condition key that matches your IAM policy management strategy.

### Implementation.S3-CONTROL.AccessPoint.30

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::AccessPoint`: `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon S3 access point that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.S3-CONTROL.AccessPoint.31

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Express::AccessPoint`: `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon S3 access point that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.S3-CONTROL.AccessPoint.32

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListAccessPoints` with `$.x-amz-account-id`, `$.NextToken`; check `$.AccessPointList[*].AccessPointArn`, `$.NextToken`
2. Call `s3-control:ListAccessPointsForDirectoryBuckets` with `$.x-amz-account-id`, `$.NextToken`; check `$.AccessPointList[*].AccessPointArn`, `$.NextToken`
3. Call `s3-control:ListTagsForResource` with `$.ResourceArn`, `$.x-amz-account-id`; check `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7)): This implementation guidance recommends reading `$.Tags[*].Key` on each S3 access point listed through `$.AccessPointList[*].AccessPointArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each S3 access point to an accountable owner and the business function it supports.

### Implementation.S3-CONTROL.AccessPoint.33

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:CreateAccessPoint` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:TagResource` | `arn:aws:s3:*:*:accesspoint/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:UntagResource` | `arn:aws:s3:*:*:accesspoint/*` | `aws:TagKeys` |
| `s3express:CreateAccessPoint` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3express:TagResource` | `arn:aws:s3express:*:*:accesspoint/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3express:UntagResource` | `arn:aws:s3express:*:*:accesspoint/*` | `aws:TagKeys` |

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7)

**Scoping** (for [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7)): This implementation guidance recommends restricting `s3:CreateAccessPoint` and `s3express:CreateAccessPoint` and `s3:TagResource` and `s3express:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon S3 access point without the owner and purpose tag keys, or removing them through `s3:UntagResource` and `s3express:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.S3-CONTROL.Bucket.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3outposts:ListOutpostsWithS3` with `$.NextToken`; check `$.Outposts[*].OutpostId`, `$.NextToken`
2. Call `s3-control:ListRegionalBuckets` with `$.x-amz-account-id`, `$.x-amz-outpost-id`, `$.NextToken`; check `$.RegionalBucketList[*].BucketArn`, `$.NextToken`
3. Call `s3-control:GetBucketReplication` with `$.Bucket`, `$.x-amz-account-id`; check `$.ReplicationConfiguration.Role`
4. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
5. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1)): This implementation guidance recommends reading `$.ReplicationConfiguration.Role`, your bucket's replication service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policy, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.Bucket.2

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `s3-outposts.amazonaws.com` | `sts:AssumeRole` |  |

**Implements:** [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon S3 on Outposts bucket's replication service role, `$.ReplicationConfiguration.Role`, to the `s3-outposts.amazonaws.com` service principal.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

### Implementation.S3-CONTROL.Bucket.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon S3 on Outposts bucket's replication service role, `$.ReplicationConfiguration.Role`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.S3-CONTROL.Bucket.4

*Resource policy — Preventive*

Attaches to `AWS::S3Outposts::Bucket` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3-outposts:DeleteBucket`, `s3-outposts:DeleteBucketPolicy`, `s3-outposts:GetBucket`, `s3-outposts:GetBucketPolicy`, `s3-outposts:GetBucketTagging`, `s3-outposts:GetBucketVersioning`, `s3-outposts:GetLifecycleConfiguration`, `s3-outposts:GetReplicationConfiguration`, `s3-outposts:PutBucketPolicy`, `s3-outposts:PutBucketTagging`, `s3-outposts:PutBucketVersioning`, `s3-outposts:PutLifecycleConfiguration`, `s3-outposts:PutReplicationConfiguration` | `arn:${Partition}:s3-outposts:${Region}:${Account}:outpost/${OutpostId}/bucket/${BucketName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:SourceVpc` (alternatives: `aws:SourceVpce`), `aws:ViaAWSService` |
| `s3-outposts:DeleteBucket`, `s3-outposts:DeleteBucketPolicy`, `s3-outposts:GetBucket`, `s3-outposts:GetBucketPolicy`, `s3-outposts:GetBucketTagging`, `s3-outposts:GetBucketVersioning`, `s3-outposts:GetLifecycleConfiguration`, `s3-outposts:GetReplicationConfiguration`, `s3-outposts:PutBucketPolicy`, `s3-outposts:PutBucketTagging`, `s3-outposts:PutBucketVersioning`, `s3-outposts:PutLifecycleConfiguration`, `s3-outposts:PutReplicationConfiguration` | `arn:${Partition}:s3-outposts:${Region}:${Account}:outpost/${OutpostId}/bucket/${BucketName}` | `aws:RequestedRegion`, `aws:SourceVpc` |

**Implements:** [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2)): This implementation guidance recommends governing Amazon S3 on Outposts API calls against your Outposts bucket with the `aws:SourceIp`, `aws:SourceVpc`, and `aws:RequestedRegion` condition keys in its resource-based policy. These conditions help restrict bucket management requests (`PutBucketPolicy`) to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys. These scope access to a specific VPC or VPC endpoint. Because VPC IDs are unique only within a Region, pair `aws:SourceVpc` with `aws:RequestedRegion`. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.S3-CONTROL.Bucket.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Outposts::BucketPolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2)): This implementation guidance recommends validating `$.PolicyDocument`, your bucket's resource-based policy, for the `aws:SourceIp`, `aws:SourceVpc`, and `aws:SourceVpce` condition keys before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your bucket.

### Implementation.S3-CONTROL.Bucket.6

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.Bucket.3](#mitigations3-controlbucket3)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.3](#mitigations3-controlbucket3)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon S3 on Outposts API calls. As a result, your identities are restricted from accessing buckets outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.S3-CONTROL.Bucket.7

*Resource policy — Preventive*

Attaches to `AWS::S3Outposts::Bucket` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3-outposts:*` | `arn:${Partition}:s3-outposts:${Region}:${Account}:outpost/${OutpostId}/bucket/${BucketName}`, `arn:${Partition}:s3-outposts:${Region}:${Account}:outpost/${OutpostId}/bucket/${BucketName}/object/${ObjectName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3-outposts:*` | `arn:${Partition}:s3-outposts:${Region}:${Account}:outpost/${OutpostId}/bucket/${BucketName}`, `arn:${Partition}:s3-outposts:${Region}:${Account}:outpost/${OutpostId}/bucket/${BucketName}/object/${ObjectName}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4)): This implementation guidance recommends governing Amazon S3 on Outposts API calls against your bucket with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your bucket.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf.

As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`.

To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys.

Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.Bucket.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Outposts::BucketPolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4)): This implementation guidance recommends validating `$.PolicyDocument`, the resource-based policy on your Amazon S3 on Outposts bucket, before provisioning the bucket policy. The hook helps prevent a policy that can grant public access, access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.Bucket.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3outposts:ListOutpostsWithS3` with `$.NextToken`; check `$.Outposts[*].OutpostId`, `$.NextToken`
2. Call `s3-control:ListRegionalBuckets` with `$.x-amz-account-id`, `$.x-amz-outpost-id`, `$.NextToken`; check `$.RegionalBucketList[*].BucketArn`, `$.NextToken`
3. Call `s3-control:GetBucketPolicy` with `$.x-amz-account-id`, `$.Bucket`; check `$.Policy`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::S3Outposts::Bucket`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
6. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result`
7. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4)): This implementation guidance recommends reading `$.Policy`, the resource-based policy of your Outposts bucket, and evaluating it for public access, access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your S3 on Outposts bucket that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access, grant new access beyond a reference policy you maintain, or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.Bucket.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3Outposts::Bucket`: `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an S3 on Outposts bucket that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.S3-CONTROL.Bucket.11

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3outposts:ListOutpostsWithS3` with `$.NextToken`; check `$.Outposts[*].OutpostId`, `$.NextToken`
2. Call `s3-control:ListRegionalBuckets` with `$.x-amz-account-id`, `$.x-amz-outpost-id`, `$.NextToken`; check `$.RegionalBucketList[*].BucketArn`, `$.NextToken`
3. Call `s3-control:GetBucketTagging` with `$.Bucket`, `$.x-amz-account-id`; check `$.TagSet[*].Key`

**Implements:** [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5)): This implementation guidance recommends reading `$.TagSet[*].Key` on each S3 on Outposts bucket listed through `$.RegionalBucketList[*].BucketArn` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each S3 on Outposts bucket to an accountable owner and the business function it supports.

### Implementation.S3-CONTROL.Bucket.12

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `s3-control:DeleteBucketReplication`
- `s3-control:PutBucketReplication`

**Implements:** [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6)): This implementation guidance recommends recording `PutBucketReplication` and `DeleteBucketReplication` calls. Watching those calls helps address the mitigation by surfacing attempts to stop your Amazon S3 on Outposts bucket's CloudWatch metrics for pending replication and replication latency.

### Implementation.S3-CONTROL.Bucket.13

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3outposts:ListOutpostsWithS3` with `$.NextToken`; check `$.Outposts[*].OutpostId`, `$.NextToken`
2. Call `s3-control:ListRegionalBuckets` with `$.x-amz-account-id`, `$.x-amz-outpost-id`, `$.NextToken`; check `$.RegionalBucketList[*].BucketArn`, `$.NextToken`
3. Call `s3-control:GetBucketReplication` with `$.x-amz-account-id`, `$.Bucket`; check `$.ReplicationConfiguration.Rules[*].Destination.Metrics.Status` = `Enabled`

**Implements:** [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6)

**Scoping** (for [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6)): This implementation guidance recommends reading `$.ReplicationConfiguration.Rules[*].Destination.Metrics.Status`, the replication metrics setting of each replication rule. Flagging any Amazon S3 on Outposts bucket with a replication rule whose replication metrics are not enabled helps address the mitigation by identifying where the `BytesPendingReplication`, `OperationsPendingReplication`, and `ReplicationLatency` metrics are not collected.

### Implementation.S3-CONTROL.Job.1

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListJobs` with `$.x-amz-account-id`, `$.NextToken`; check `$.Jobs[*].JobId`, `$.NextToken`
2. Call `s3-control:DescribeJob` with `$.x-amz-account-id`, `$.JobId`; check `$.Job.RoleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1)

**Scoping** (for [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1)): This implementation guidance recommends reading `$.Job.RoleArn`, your job's Batch Operations IAM role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policy, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.Job.2

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `batchoperations.s3.amazonaws.com` | `sts:AssumeRole` |  |

**Implements:** [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1)

**Scoping** (for [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1)): This implementation guidance recommends a trust policy that restricts assumption of your Amazon S3 job's Batch Operations IAM role, `$.RoleArn`, to the `batchoperations.s3.amazonaws.com` service principal.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires.

### Implementation.S3-CONTROL.Job.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1)

**Scoping** (for [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your Amazon S3 job's Batch Operations IAM role, `$.RoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.S3-CONTROL.Job.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListJobs` with `$.x-amz-account-id`, `$.NextToken`; check `$.Jobs[*].JobId`, `$.Jobs[*].Operation`, `$.NextToken`
2. Call `s3-control:DescribeJob` with `$.JobId`, `$.x-amz-account-id`; check `$.Job.ManifestGenerator.S3JobManifestGenerator.EnableManifestOutput`, `$.Job.ManifestGenerator.S3JobManifestGenerator.ManifestOutputLocation.ManifestEncryption.SSE-KMS.KeyId`, `$.Job.Operation.S3PutObjectCopy.SSEAwsKmsKeyId`, `$.Job.Operation.S3UpdateObjectEncryption.ObjectEncryption.SSE-KMS.KMSKeyArn`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2)

**Scoping** (for [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2)): This implementation guidance recommends reading `$.Job.ManifestGenerator.S3JobManifestGenerator.ManifestOutputLocation.ManifestEncryption.SSE-KMS.KeyId` (the key that encrypts the job's generated manifest, written when `$.Job.ManifestGenerator.S3JobManifestGenerator.EnableManifestOutput` is true), `$.Job.Operation.S3PutObjectCopy.SSEAwsKmsKeyId` (the key that encrypts the job's object copies), and `$.Job.Operation.S3UpdateObjectEncryption.ObjectEncryption.SSE-KMS.KMSKeyArn` (the key that encrypts the job's updated objects) and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for each key. Flagging Amazon S3 jobs whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.S3-CONTROL.Job.5

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:PutObject`, `s3:UpdateObjectEncryption` | `*` | `s3:x-amz-server-side-encryption-aws-kms-key-id` |
| `s3express:CreateSession` | `*` | `s3express:x-amz-server-side-encryption-aws-kms-key-id` |

**Implements:** [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2)

**Scoping** (for [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2)): This implementation guidance recommends applying the `s3:x-amz-server-side-encryption-aws-kms-key-id` and `s3express:x-amz-server-side-encryption-aws-kms-key-id` condition keys in a service control policy (SCP) to govern `s3:PutObject`, `s3:UpdateObjectEncryption`, and `s3express:CreateSession`. These conditions help prevent creating or modifying an Amazon S3 job's generated manifest, object copy, or updated object without an approved customer managed key. These conditions apply to every principal in your organization's member accounts that names an AWS KMS key on these actions, not only to a job's Batch Operations IAM role.

**Reference:** `s3:PutObject` also authorizes `UploadPart` requests, which carry no KMS key setting of their own. The policy's condition does not evaluate on those requests. `CreateMultipartUpload` sets the key for the whole upload. The policy does govern `CreateMultipartUpload` requests. By default, Amazon S3 restricts `UpdateObjectEncryption` requests to KMS keys that the bucket owner's account owns. For `s3:UpdateObjectEncryption`, the policy's condition adds a narrower limit to the customer managed keys you approve.

### Implementation.S3-CONTROL.Job.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListJobs` with `$.x-amz-account-id`, `$.NextToken`; check `$.Jobs[*].JobId`, `$.NextToken`
2. Call `s3-control:GetJobTagging` with `$.JobId`, `$.x-amz-account-id`; check `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3)

**Scoping** (for [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3)): This implementation guidance recommends reading `$.Tags[*].Key` on each S3 Batch Operations job listed through `$.Jobs[*].JobId` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each S3 Batch Operations job to an accountable owner and the business function it supports.

### Implementation.S3-CONTROL.Job.7

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:CreateJob` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:PutJobTagging` | `arn:aws:s3:*:*:job/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3)

**Scoping** (for [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3)): This implementation guidance recommends restricting `s3:CreateJob` and `s3:PutJobTagging` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an S3 Batch Operations job without the owner and purpose tag keys.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive.

### Implementation.S3-CONTROL.MultiRegionAccessPoint.1

*Resource policy — Preventive*

Attaches to `AWS::S3::MultiRegionAccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}`, `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}/object/*` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1)): This implementation guidance recommends governing Amazon S3 API calls against your Multi-Region Access Point with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in its resource-based policy. These conditions help restrict those calls to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** Confirm that resource-based policies grant access only to expected networks. As a defense-in-depth measure, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.2

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::MultiRegionAccessPointPolicy`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1)): This implementation guidance recommends validating `$.Policy`, your Multi-Region Access Point's resource-based policy, for network condition keys such as `aws:SourceVpc` and `aws:VpceOrgID` before provisioning the policy resource. That check helps prevent a resource-based policy that does not restrict access to expected networks from being provisioned on your Amazon S3 Multi-Region Access Point.

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3)): This implementation guidance recommends validating the Multi-Region Access Point policy declared in `$.Policy` for your Multi-Region Access Point with a public-access check before provisioning the policy resource. A policy that can grant public access fails this check, helping prevent a public-access grant on your Multi-Region Access Point from being provisioned.

### Implementation.S3-CONTROL.MultiRegionAccessPoint.3

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalTag/dp:exclude:network`, `aws:SourceIp`, `aws:ViaAWSService`, `aws:VpceOrgID` (alternatives: `aws:SourceVpc`, `aws:SourceVpce`, `aws:VpceAccount`, `aws:VpceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1)): This implementation guidance recommends governing Amazon S3 API calls against your Multi-Region Access Points with the `aws:SourceIp` and `aws:VpceOrgID` condition keys in a resource control policy (RCP). These conditions help restrict access to your Multi-Region Access Points to expected networks, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`, `aws:ViaAWSService`) and tagged principals (`aws:PrincipalTag/dp:exclude:network`).

**Reference:** To restrict access to expected networks at scale, use the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys where supported. These scope access to VPC endpoints owned by accounts within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys are preferred for enforcing network perimeter controls across multiple accounts because they do not require you to enumerate individual VPCs or endpoints. For finer-grained control, use the `aws:SourceVpc` or `aws:SourceVpce` condition keys to restrict access to a specific VPC or VPC endpoint. Use them also for services that do not currently support the `aws:VpceOrgID`, `aws:VpceOrgPaths`, or `aws:VpceAccount` condition keys. Use `aws:SourceIp` with your public IP ranges for requests that do not traverse a VPC endpoint. Use `aws:ViaAWSService` to exempt AWS services that call with your credentials through forward access sessions (FAS). Use `aws:PrincipalIsAWSService` to exempt AWS services that access your resources with their service principals. Use `aws:PrincipalTag/tag-key` to exempt principals that must legitimately operate from outside your expected networks. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a network perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-network)
- [RCP sample: network perimeter policy with aws:VpceOrgID](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/network_perimeter_vpceorgid_rcp.json)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.4

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.2](#mitigations3-controlmultiregionaccesspoint2)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.2](#mitigations3-controlmultiregionaccesspoint2)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon S3 API calls. As a result, your identities are restricted from accessing Multi-Region Access Points outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.5

*Resource policy — Preventive*

Attaches to `AWS::S3::MultiRegionAccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:GetObject`, `s3:ListBucket`, `s3:PutObject` | `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}`, `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}/object/${ObjectName}` | `aws:PrincipalAccount` |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3)): This implementation guidance recommends governing `s3:GetObject`, `s3:ListBucket`, and `s3:PutObject` in your Multi-Region Access Point's Multi-Region Access Point policy, `$.Details.Policy`, with the `aws:PrincipalAccount` condition key. As a result, principals outside the accounts you name are restricted from accessing your Multi-Region Access Point, even when they reach its global endpoint.

**Reference:** Confirm that resource-based policies grant access only to authorized identities. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListMultiRegionAccessPoints` with `$.x-amz-account-id`; check `$.AccessPoints[*].Name`
2. Call `s3-control:GetMultiRegionAccessPointPolicy` with `$.Name`, `$.x-amz-account-id`; check `$.Policy.Established.Policy`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3)): This implementation guidance recommends evaluating the Multi-Region Access Point policy at `$.Policy.Established.Policy` for each listed Multi-Region Access Point for grants to a wildcard principal. Flagging a Multi-Region Access Point whose policy grants access to a wildcard principal without an organization condition helps you detect a policy that can grant public access.

### Implementation.S3-CONTROL.MultiRegionAccessPoint.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3)): This implementation guidance recommends governing Amazon S3 API calls against your Amazon S3 resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services that access them on your behalf (`aws:PrincipalIsAWSService`). As a result, principals outside your organization are restricted from accessing your Amazon S3 resources, even when a Multi-Region Access Point's Multi-Region Access Point policy specifies a wildcard principal.

**Reference:** To restrict access to trusted identities at scale, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)
- [RCP sample: restrict resource access to principals in the same organizational unit](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Establish-intra-organization-boundaries/Deny-access-to-resources-in-an-organizational-unit%2Cexcept-for-principals-from-the-same-or-specified-organizational-unit.json)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.8

*Resource policy — Preventive*

Attaches to `AWS::S3::MultiRegionAccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}`, `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}/object/*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3:*` | `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}`, `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}/object/*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4)): This implementation guidance recommends governing Amazon S3 API calls against your Multi-Region Access Point with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your Multi-Region Access Point.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.9

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::MultiRegionAccessPointPolicy`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4)): This implementation guidance recommends validating `$.Policy`, the resource-based policy on your Multi-Region Access Point, before provisioning your Multi-Region Access Point policy. The hook helps prevent a policy that can grant access beyond your reference policy, permissions you specify, such as a named action, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListMultiRegionAccessPoints` with `$.x-amz-account-id`; check `$.AccessPoints[*].Name`
2. Call `s3-control:GetMultiRegionAccessPointPolicy` with `$.x-amz-account-id`, `$.Name`; check `$.Policy.Established.Policy`
3. Call `s3-control:GetMultiRegionAccessPointPolicyStatus` with `$.x-amz-account-id`, `$.Name`; check `$.Established.IsPublic`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
5. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4)): This implementation guidance recommends reading `$.Policy.Established.Policy`, the established resource-based policy of your Multi-Region Access Point, and evaluating it for public access, access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your Multi-Region Access Point that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.11

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4)): This implementation guidance recommends governing Amazon S3 API calls against your resources with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your resources.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.12

*Resource policy — Preventive*

Attaches to `AWS::S3::MultiRegionAccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:GetObject`, `s3:PutObject` | `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}/object/${ObjectName}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5)): This implementation guidance recommends governing `s3:GetObject` and `s3:PutObject` on your Multi-Region Access Point with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from reading or writing objects through your Multi-Region Access Point.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.13

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::MultiRegionAccessPointPolicy`: `$.Policy`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5)): This implementation guidance recommends validating `$.Policy`, your Amazon S3 Multi-Region Access Point's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain.

The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.14

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListMultiRegionAccessPoints` with `$.x-amz-account-id`; check `$.AccessPoints[*].Name`
2. Call `s3-control:GetMultiRegionAccessPointPolicy` with `$.Name`, `$.x-amz-account-id`; check `$.Policy.Established.Policy`, `$.Policy.Proposed.Policy`
3. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5)): This implementation guidance recommends reading `$.Policy.Established.Policy`, your Multi-Region Access Point's resource-based policy, and `$.Policy.Proposed.Policy`, the update still being applied, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.15

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:*` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5)): This implementation guidance recommends restricting Amazon S3 API calls AWS services make against your Multi-Region Access Points on your behalf (`aws:PrincipalIsAWSService`) with the `aws:SourceOrgID` and `aws:SourceAccount` condition keys in a resource control policy (RCP). These conditions help prevent AWS services from accessing your Multi-Region Access Points on behalf of resources outside your organization, regardless of what each Multi-Region Access Point's resource-based policy grants.

**Reference:** To restrict service access to your resources at scale, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. These keys are included in the request context only for requests by AWS service principals, so apply them when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: enforce controls on AWS services that use service principals](https://github.com/aws-samples/resource-control-policy-examples/blob/main/Restrict-resource-access-patterns/Enforce-controls-on-AWS-services-that-use-service-principals-to-access-your-resources.json)

### Implementation.S3-CONTROL.MultiRegionAccessPoint.16

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::MultiRegionAccessPoint`: `$.PublicAccessBlockConfiguration.BlockPublicAcls`, `$.PublicAccessBlockConfiguration.IgnorePublicAcls`, `$.PublicAccessBlockConfiguration.BlockPublicPolicy`, `$.PublicAccessBlockConfiguration.RestrictPublicBuckets`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)): This implementation guidance recommends validating `$.PublicAccessBlockConfiguration.BlockPublicAcls`, `$.PublicAccessBlockConfiguration.IgnorePublicAcls`, `$.PublicAccessBlockConfiguration.BlockPublicPolicy`, and `$.PublicAccessBlockConfiguration.RestrictPublicBuckets`, the four Block Public Access settings of your Multi-Region Access Point, before provisioning. You can't change these settings after the Multi-Region Access Point is created. Failing provisioning when any of them is set to false helps prevent creating a Multi-Region Access Point with that setting turned off.

### Implementation.S3-CONTROL.MultiRegionAccessPoint.17

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `s3-control:CreateMultiRegionAccessPoint` — `$.Details.PublicAccessBlock.BlockPublicAcls`, `$.Details.PublicAccessBlock.BlockPublicPolicy`, `$.Details.PublicAccessBlock.IgnorePublicAcls`, `$.Details.PublicAccessBlock.RestrictPublicBuckets`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)): This implementation guidance recommends flagging `CreateMultiRegionAccessPoint` calls that turn off any Block Public Access setting on the new Multi-Region Access Point. These settings can't be changed after creation, so flagging those calls helps you detect and review an attempt to weaken public-access protection. Configure CloudTrail to record events in US West (Oregon), where requests to create Multi-Region Access Points are routed.

### Implementation.S3-CONTROL.MultiRegionAccessPoint.18

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::MultiRegionAccessPoint`: `$.configuration.PublicAccessBlockConfiguration.BlockPublicAcls`, `$.configuration.PublicAccessBlockConfiguration.IgnorePublicAcls`, `$.configuration.PublicAccessBlockConfiguration.BlockPublicPolicy`, `$.configuration.PublicAccessBlockConfiguration.RestrictPublicBuckets`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)): This implementation guidance recommends flagging any Multi-Region Access Point whose configuration item doesn't record all four Block Public Access settings as enabled. Flagging them helps you detect Multi-Region Access Points that rely on account-level or bucket-level settings to block public access. Because you can't change these settings after creation, you remediate a flagged Multi-Region Access Point by recreating it with all four settings enabled.

### Implementation.S3-CONTROL.MultiRegionAccessPoint.19

*Declarative policy — Preventive*

Governs the `S3_POLICY` declarative policy attributes below.

- `$.s3_attributes.public_access_block_configuration`

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)): This implementation guidance recommends turning on all four Block Public Access settings for your accounts through an AWS Organizations declarative policy for Amazon S3. Amazon S3 evaluates the owning account's settings for every request through a Multi-Region Access Point, even when its own settings are turned off. Enforcing the account settings centrally helps block public access through your Multi-Region Access Points, whose own settings cannot be changed after creation.

### Implementation.S3-CONTROL.MultiRegionAccessPoint.20

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:CreateMultiRegionAccessPoint` | `*` | `aws:PrincipalArn` (alternatives: `aws:PrincipalTag/${TagKey}`) |

**Implements:** [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)

**Scoping** (for [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6)): This implementation guidance recommends applying the `aws:PrincipalArn` condition key in a service control policy (SCP) to govern `s3:CreateMultiRegionAccessPoint`. You can choose a Multi-Region Access Point's Block Public Access settings only when you create it. As a result, principals you haven't approved are restricted from creating Multi-Region Access Points and choosing those settings.

**Reference:** To restrict access to select principals, use the `aws:PrincipalArn` or `aws:PrincipalTag/tag-key` condition keys. Use `aws:PrincipalArn` to specify the Amazon Resource Names (ARNs) of the principals. Those ARNs can follow a naming convention or an IAM path that scopes the restriction to a set of principals without enumerating each one. Use `aws:PrincipalTag/tag-key` to identify those principals by a tag attached to them. Choose the condition key that matches your IAM policy management strategy.

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.1](#mitigations3-controlobjectlambdaaccesspoint1)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.1](#mitigations3-controlobjectlambdaaccesspoint1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern Amazon S3 and S3 Object Lambda API calls. As a result, your identities are restricted from accessing Object Lambda Access Points outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.2

*Resource policy — Preventive*

Attaches to `AWS::S3ObjectLambda::AccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3-object-lambda:*` | `arn:${Partition}:s3-object-lambda:${Region}:${Account}:accesspoint/${AccessPointName}` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `s3-object-lambda:*` | `arn:${Partition}:s3-object-lambda:${Region}:${Account}:accesspoint/${AccessPointName}` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2)): This implementation guidance recommends governing Amazon S3 Object Lambda API calls against your Object Lambda Access Point with the `aws:PrincipalOrgID` condition key in its resource-based policy, while exempting AWS services that access it on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent identities outside your organization from accessing your Object Lambda Access Point.

**Reference:** Confirm that resource-based policies grant access only to principals in your organization and to AWS services acting on your behalf. As a defense-in-depth measure, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys to restrict access to trusted identities. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3ObjectLambda::AccessPointPolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2)): This implementation guidance recommends validating `$.PolicyDocument`, the resource-based policy on your Object Lambda Access Point, before provisioning your Object Lambda Access Point policy. The hook helps prevent a policy that can grant access beyond your reference policy, permissions you specify, or access to an AWS service principal beyond a reference policy containing the source conditions you accept from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.4

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListAccessPointsForObjectLambda` with `$.x-amz-account-id`, `$.NextToken`; check `$.ObjectLambdaAccessPointList[*].Name`, `$.NextToken`
2. Call `s3-control:GetAccessPointPolicyForObjectLambda` with `$.x-amz-account-id`, `$.Name`; check `$.Policy`
3. Call `s3-control:GetAccessPointPolicyStatusForObjectLambda` with `$.x-amz-account-id`, `$.Name`; check `$.PolicyStatus.IsPublic`
4. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
5. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2)): This implementation guidance recommends reading `$.Policy`, the resource-based policy of your Object Lambda Access Point, and evaluating it for public access, access beyond your reference policy, permissions you specify, and AWS service grants beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access to your Object Lambda Access Point that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The first reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.5

*Resource policy — Preventive*

Attaches to `AWS::S3ObjectLambda::AccessPoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3-object-lambda:GetObject` | `arn:${Partition}:s3-object-lambda:${Region}:${Account}:accesspoint/${AccessPointName}` | `aws:SourceAccount`, `aws:SourceArn` |

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3)): This implementation guidance recommends governing `s3-object-lambda:GetObject` on your Object Lambda Access Point with the `aws:SourceArn` and `aws:SourceAccount` condition keys. Enforce these keys only in resource-based policy statements that grant access to an AWS service principal. As a result, requests made on behalf of a resource or account you have not designated are restricted from retrieving objects through your Object Lambda Access Point.

**Reference:** To restrict service access to your resources, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.6

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3ObjectLambda::AccessPointPolicy`: `$.PolicyDocument`

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3)): This implementation guidance recommends validating `$.PolicyDocument`, your Amazon S3 Object Lambda Access Point's resource-based policy, before provisioning. When a grant to an AWS service principal extends beyond a reference policy containing the source conditions you accept, the hook fails the stack operation, which helps prevent such a grant from being provisioned.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.7

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListAccessPointsForObjectLambda` with `$.x-amz-account-id`, `$.NextToken`; check `$.ObjectLambdaAccessPointList[*].Name`, `$.NextToken`
2. Call `s3-control:GetAccessPointPolicyForObjectLambda` with `$.Name`, `$.x-amz-account-id`; check `$.Policy`
3. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3)): This implementation guidance recommends reading `$.Policy`, your Object Lambda Access Point's resource-based policy, and flagging grants to an AWS service principal that extend beyond a reference policy containing the source conditions you accept. Flagging those grants helps you detect access by AWS services acting on your behalf that lacks a source restriction you accept.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain. The reference policy for `CheckNoNewAccess` encodes the source conditions you accept on grants to an AWS service principal: one statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the policy grants a service principal access that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`. The IAM Access Analyzer custom policy checks samples repository shows the reference policy format; compose the policy from the key combinations you accept.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3ObjectLambda::AccessPoint`: `$.ObjectLambdaConfiguration.CloudWatchMetricsEnabled`

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4)): This implementation guidance recommends validating `$.ObjectLambdaConfiguration.CloudWatchMetricsEnabled`, the request metrics setting, set to `true` before provisioning. That validation helps address the mitigation by preventing an Object Lambda Access Point from being provisioned without detailed CloudWatch metrics.

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.9

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `s3-control:CreateAccessPointForObjectLambda` — `$.Configuration.CloudWatchMetricsEnabled`
- `s3-control:PutAccessPointConfigurationForObjectLambda` — `$.Configuration.CloudWatchMetricsEnabled`

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4)): This implementation guidance recommends recording `PutAccessPointConfigurationForObjectLambda` and `CreateAccessPointForObjectLambda` calls carrying `$.Configuration.CloudWatchMetricsEnabled`, the Object Lambda Access Point's request metrics setting. Watching those calls helps address the mitigation by surfacing attempts to stop the S3 Object Lambda request metrics for your Object Lambda Access Point.

### Implementation.S3-CONTROL.ObjectLambdaAccessPoint.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListAccessPointsForObjectLambda` with `$.x-amz-account-id`, `$.NextToken`; check `$.ObjectLambdaAccessPointList[*].Name`, `$.NextToken`
2. Call `s3-control:GetAccessPointConfigurationForObjectLambda` with `$.x-amz-account-id`, `$.Name`; check `$.Configuration.CloudWatchMetricsEnabled`

**Implements:** [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4)

**Scoping** (for [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4)): This implementation guidance recommends reading `$.Configuration.CloudWatchMetricsEnabled`, the request metrics setting of your Object Lambda Access Point. Flagging any Object Lambda Access Point that does not have request metrics enabled helps address the mitigation by identifying where S3 Object Lambda request metrics are not collected.

### Implementation.S3-CONTROL.PublicAccessBlock.1

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `s3-control:DeletePublicAccessBlock`
- `s3-control:PutPublicAccessBlock` — `$.PublicAccessBlockConfiguration.BlockPublicAcls`, `$.PublicAccessBlockConfiguration.BlockPublicPolicy`, `$.PublicAccessBlockConfiguration.IgnorePublicAcls`, `$.PublicAccessBlockConfiguration.RestrictPublicBuckets`

**Implements:** [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)

**Scoping** (for [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)): This implementation guidance recommends flagging the `PutAccountPublicAccessBlock` and `DeleteAccountPublicAccessBlock` management events, the names CloudTrail records for Amazon S3 Control `PutPublicAccessBlock` and `DeletePublicAccessBlock` calls. Review each `PutAccountPublicAccessBlock` event for any of your four account-level S3 Block Public Access settings turned off. Because public policies and ACLs persist under Block Public Access, flagging these events helps you detect changes that can re-expose resources that carry them.

### Implementation.S3-CONTROL.PublicAccessBlock.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:GetPublicAccessBlock` with `$.x-amz-account-id`; check `$.PublicAccessBlockConfiguration.BlockPublicAcls`, `$.PublicAccessBlockConfiguration.IgnorePublicAcls`, `$.PublicAccessBlockConfiguration.BlockPublicPolicy`, `$.PublicAccessBlockConfiguration.RestrictPublicBuckets`

**Implements:** [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)

**Scoping** (for [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)): This implementation guidance recommends flagging your account when `GetPublicAccessBlock` reports no configuration or any Block Public Access setting not set to true. Flagging these states helps you detect when the account-level Amazon S3 Block Public Access settings are turned off or removed.

### Implementation.S3-CONTROL.PublicAccessBlock.3

*Declarative policy — Preventive*

Governs the `S3_POLICY` declarative policy attributes below.

- `$.s3_attributes.public_access_block_configuration`

**Implements:** [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)

**Scoping** (for [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)): This implementation guidance recommends configuring `$.s3_attributes.public_access_block_configuration`, the organization-level Block Public Access setting, in an AWS Organizations Amazon S3 policy. Enabling it turns on all four Block Public Access settings together and overrides the account-level configuration in each account in scope. This helps keep the settings in place because calls to `PutPublicAccessBlock` and `DeletePublicAccessBlock` in those accounts fail while the policy applies.

### Implementation.S3-CONTROL.PublicAccessBlock.4

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:PutAccountPublicAccessBlock` | `*` | `aws:PrincipalArn` (alternatives: `aws:PrincipalTag/${TagKey}`) |

**Implements:** [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)

**Scoping** (for [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)): This implementation guidance recommends applying the `aws:PrincipalArn` condition key in a service control policy (SCP) to govern which principals can use the `s3:PutAccountPublicAccessBlock` permission. As a result, principals other than those you approve are restricted from changing or deleting your account-level Amazon S3 Block Public Access settings.

**Reference:** To restrict access to select principals, use the `aws:PrincipalArn` or `aws:PrincipalTag/tag-key` condition keys. Use `aws:PrincipalArn` to specify the Amazon Resource Names (ARNs) of the principals. Those ARNs can follow a naming convention or an IAM path that scopes the restriction to a set of principals without enumerating each one. Use `aws:PrincipalTag/tag-key` to identify those principals by a tag attached to them. Choose the condition key that matches your IAM policy management strategy.

### Implementation.S3-CONTROL.StorageLensConfiguration.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::StorageLens`: `$.StorageLensConfiguration.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedCostOptimizationMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedCostOptimizationMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.IntAccessTiers.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.PrefixLevel.StorageMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.StorageLensGroupLevel`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Arn`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.IsEnabled`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1)): This implementation guidance recommends validating that `$.StorageLensConfiguration.IsEnabled` (the configuration's enabled state) is true, that the account-level and bucket-level flags `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled` (activity metrics), `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled` (detailed status code metrics), `$.StorageLensConfiguration.AccountLevel.AdvancedCostOptimizationMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedCostOptimizationMetrics.IsEnabled` (advanced cost optimization metrics), `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled` (advanced data protection metrics), and `$.StorageLensConfiguration.AccountLevel.AdvancedPerformanceMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedPerformanceMetrics.IsEnabled` (advanced performance metrics) are true, that `$.StorageLensConfiguration.IntAccessTiers.IsEnabled` (Intelligent-Tiering access tier metrics) and `$.StorageLensConfiguration.AccountLevel.BucketLevel.PrefixLevel.StorageMetrics.IsEnabled` (prefix aggregation) are true, that `$.StorageLensConfiguration.AccountLevel.StorageLensGroupLevel` (Storage Lens group aggregation) is present, and that the expanded prefixes metrics report has a destination through `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Arn` (its destination bucket) or `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.IsEnabled` (its S3 Tables export) set to true before provisioning. That validation helps prevent an Amazon S3 Storage Lens configuration without activity metrics, detailed status code metrics, advanced cost optimization metrics, advanced data protection metrics, advanced performance metrics, Intelligent-Tiering access tier metrics, prefix aggregation, Storage Lens group aggregation, or the expanded prefixes metrics report from being provisioned.

### Implementation.S3-CONTROL.StorageLensConfiguration.2

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `organizations:DeregisterDelegatedAdministrator` — `$.AccountId`, `$.ServicePrincipal` = `storage-lens.s3.amazonaws.com`
- `organizations:DisableAWSServiceAccess` — `$.ServicePrincipal` = `storage-lens.s3.amazonaws.com`
- `s3-control:DeleteStorageLensConfiguration`
- `s3-control:PutStorageLensConfiguration`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1)): This implementation guidance recommends recording the `PutStorageLensConfiguration` and `DeleteStorageLensConfiguration` calls on your Amazon S3 Storage Lens configuration that disable its dashboard, turn off any of its activity metrics, detailed status code metrics, advanced cost optimization metrics, advanced data protection metrics, advanced performance metrics, Intelligent-Tiering access tier metrics, prefix aggregation, Storage Lens group aggregation, or expanded prefixes metrics report, change where that report goes, or delete the configuration. Recording those calls and their calling identity helps you detect a change that stops the detailed telemetry collected outside Amazon CloudWatch Metrics.

### Implementation.S3-CONTROL.StorageLensConfiguration.3

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListStorageLensConfigurations` with `$.x-amz-account-id`, `$.NextToken`; check `$.StorageLensConfiguration[*].Id`, `$.StorageLensConfiguration[*].HomeRegion`, `$.NextToken`
2. Call `s3-control:GetStorageLensConfiguration` with `$.ConfigId`, `$.x-amz-account-id`; check `$.StorageLensConfiguration.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedCostOptimizationMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedCostOptimizationMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedPerformanceMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.PrefixLevel.StorageMetrics.IsEnabled`, `$.StorageLensConfiguration.IntAccessTiers.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.StorageLensGroupLevel`, `$.StorageLensConfiguration.AccountLevel.StorageLensGroupLevel.SelectionCriteria.Include[*]`, `$.StorageLensConfiguration.AccountLevel.StorageLensGroupLevel.SelectionCriteria.Exclude[*]`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Arn`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.IsEnabled`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1)): This implementation guidance recommends flagging each S3 Storage Lens configuration whose `GetStorageLensConfiguration` response leaves any of these settings absent or false: `$.StorageLensConfiguration.IsEnabled` (the configuration's enabled state), `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled` (account-level and bucket-level activity metrics), `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled` (detailed status code metrics), `$.StorageLensConfiguration.AccountLevel.AdvancedCostOptimizationMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedCostOptimizationMetrics.IsEnabled` (advanced cost optimization metrics), `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled` (advanced data protection metrics), `$.StorageLensConfiguration.AccountLevel.AdvancedPerformanceMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedPerformanceMetrics.IsEnabled` (advanced performance metrics), `$.StorageLensConfiguration.AccountLevel.BucketLevel.PrefixLevel.StorageMetrics.IsEnabled` (prefix aggregation), and `$.StorageLensConfiguration.IntAccessTiers.IsEnabled` (Intelligent-Tiering access tier metrics), or carries no `$.StorageLensConfiguration.AccountLevel.StorageLensGroupLevel` (Storage Lens group aggregation), which selects groups through `$.StorageLensConfiguration.AccountLevel.StorageLensGroupLevel.SelectionCriteria.Include[*]` (included groups) and `$.StorageLensConfiguration.AccountLevel.StorageLensGroupLevel.SelectionCriteria.Exclude[*]` (excluded groups), or sets no expanded prefixes metrics report destination in `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Arn` (an S3 bucket) or `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.IsEnabled` (an S3 table). Flagging them helps you detect resources whose recorded configuration does not enable activity metrics, detailed status code metrics, advanced cost optimization metrics, advanced data protection metrics, advanced performance metrics, Intelligent-Tiering access tier metrics, prefix aggregation, Storage Lens group aggregation, and the expanded prefixes metrics report.

### Implementation.S3-CONTROL.StorageLensConfiguration.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::StorageLens`: `$.StorageLensConfiguration.DataExport.S3BucketDestination.Encryption.SSEKMS.KeyId`, `$.StorageLensConfiguration.DataExport.StorageLensTableDestination.Encryption.SSEKMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Encryption.SSEKMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.Encryption.SSEKMS.KeyId`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.2](#mitigations3-controlstoragelensconfiguration2)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.2](#mitigations3-controlstoragelensconfiguration2)): This implementation guidance recommends validating the AWS KMS key that encrypts your Storage Lens configuration's default and expanded prefixes metrics report export files and tables (`$.StorageLensConfiguration.DataExport.S3BucketDestination.Encryption.SSEKMS.KeyId`, `$.StorageLensConfiguration.DataExport.StorageLensTableDestination.Encryption.SSEKMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Encryption.SSEKMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.Encryption.SSEKMS.KeyId`) before provisioning. Requiring a customer managed key in your account, with key material that is neither imported nor held in an external key store, helps prevent a Storage Lens configuration from being provisioned without a key whose policy, lifecycle, and key material you control.

### Implementation.S3-CONTROL.StorageLensConfiguration.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListStorageLensConfigurations` with `$.x-amz-account-id`, `$.NextToken`; check `$.StorageLensConfiguration[*].Id`, `$.StorageLensConfiguration[*].HomeRegion`, `$.NextToken`
2. Call `s3-control:GetStorageLensConfiguration` with `$.ConfigId`, `$.x-amz-account-id`; check `$.StorageLensConfiguration.DataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.DataExport.StorageLensTableDestination.IsEnabled`, `$.StorageLensConfiguration.DataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.IsEnabled`, `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId`
3. Call `kms:DescribeKey` with `$.KeyId`; check `$.KeyMetadata.KeyManager` = `CUSTOMER`, `$.KeyMetadata.AWSAccountId`, `$.KeyMetadata.Origin`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.2](#mitigations3-controlstoragelensconfiguration2)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.2](#mitigations3-controlstoragelensconfiguration2)): This implementation guidance recommends reading `$.StorageLensConfiguration.DataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId` and `$.StorageLensConfiguration.ExpandedPrefixesDataExport.S3BucketDestination.Encryption.SSE-KMS.KeyId`, the keys that encrypt the default and expanded prefixes metrics report export files, and `$.StorageLensConfiguration.DataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId` and `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.Encryption.SSE-KMS.KeyId`, the keys that encrypt the default and expanded prefixes metrics report tables where `$.StorageLensConfiguration.DataExport.StorageLensTableDestination.IsEnabled` and `$.StorageLensConfiguration.ExpandedPrefixesDataExport.StorageLensTableDestination.IsEnabled` are true, and resolving `$.KeyMetadata.KeyManager`, `$.KeyMetadata.AWSAccountId`, and `$.KeyMetadata.Origin` for each key. Flagging S3 Storage Lens configurations whose key is not a customer managed key in your account, or whose key material is imported or held in an external key store, helps you detect where you do not control the key policy, lifecycle, or key material.

### Implementation.S3-CONTROL.StorageLensConfiguration.6

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::StorageLens`: `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon S3 Storage Lens configuration that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.S3-CONTROL.StorageLensConfiguration.7

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::StorageLens`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Amazon S3 Storage Lens configuration and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon S3 Storage Lens configuration to an accountable owner and the business function it supports.

### Implementation.S3-CONTROL.StorageLensConfiguration.8

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:PutStorageLensConfiguration` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:PutStorageLensConfigurationTagging` | `arn:aws:s3:*:*:storage-lens/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3)): This implementation guidance recommends restricting `s3:PutStorageLensConfiguration` and `s3:PutStorageLensConfigurationTagging` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon S3 Storage Lens configuration without the owner and purpose tag keys.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive.

### Implementation.S3-CONTROL.StorageLensConfiguration.9

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::StorageLens`: `$.StorageLensConfiguration.IsEnabled`, `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4)): This implementation guidance recommends validating `$.StorageLensConfiguration.IsEnabled` (the configuration's enabled setting), `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled` (the CloudWatch publishing setting), and `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled` (the account-level and bucket-level activity, detailed status code, and advanced data protection metrics settings), each set to `true` before provisioning. That validation helps address the mitigation by preventing a Storage Lens configuration from being provisioned without detailed CloudWatch metrics.

### Implementation.S3-CONTROL.StorageLensConfiguration.10

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `organizations:DeregisterDelegatedAdministrator` — `$.ServicePrincipal` = `storage-lens.s3.amazonaws.com`
- `organizations:DisableAWSServiceAccess` — `$.ServicePrincipal` = `storage-lens.s3.amazonaws.com`
- `s3-control:DeleteStorageLensConfiguration`
- `s3-control:PutStorageLensConfiguration` — `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled`, `$.StorageLensConfiguration.IsEnabled`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4)): This implementation guidance recommends recording `PutStorageLensConfiguration`, `DeleteStorageLensConfiguration`, `DisableAWSServiceAccess` and `DeregisterDelegatedAdministrator` calls carrying `$.StorageLensConfiguration.IsEnabled`, whether the configuration is enabled, `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled`, CloudWatch publishing, `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, activity metrics, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, detailed status code metrics, and `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`, advanced data protection metrics, on the put call, and `$.ServicePrincipal`, the S3 Storage Lens service principal, on the two AWS Organizations calls. Watching those calls helps address the mitigation by surfacing attempts to stop the activity metrics, detailed status code metrics and advanced data protection metrics that S3 Storage Lens publishes to CloudWatch.

### Implementation.S3-CONTROL.StorageLensConfiguration.11

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `s3-control:ListStorageLensConfigurations` with `$.x-amz-account-id`, `$.NextToken`; check `$.StorageLensConfiguration[*].Id`, `$.NextToken`
2. Call `s3-control:GetStorageLensConfiguration` with `$.ConfigId`, `$.x-amz-account-id`; check `$.StorageLensConfiguration.IsEnabled`, `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled`, `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled`

**Implements:** [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4)): This implementation guidance recommends reading `$.StorageLensConfiguration.IsEnabled` (the dashboard's enabled state), `$.StorageLensConfiguration.DataExport.CloudWatchMetrics.IsEnabled` (CloudWatch publishing), `$.StorageLensConfiguration.AccountLevel.ActivityMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.ActivityMetrics.IsEnabled` (account- and bucket-level activity metrics), `$.StorageLensConfiguration.AccountLevel.DetailedStatusCodesMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.DetailedStatusCodesMetrics.IsEnabled` (account- and bucket-level detailed status code metrics), and `$.StorageLensConfiguration.AccountLevel.AdvancedDataProtectionMetrics.IsEnabled` and `$.StorageLensConfiguration.AccountLevel.BucketLevel.AdvancedDataProtectionMetrics.IsEnabled` (account- and bucket-level advanced data protection metrics). Flagging any Storage Lens configuration that is disabled, has CloudWatch publishing turned off, or omits any of these metric categories helps address the mitigation by identifying where S3 Storage Lens CloudWatch metrics for request counts, bytes transferred, HTTP status codes, and unsupported TLS and signature requests are not collected.

### Implementation.S3-CONTROL.StorageLensGroup.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::S3::StorageLensGroup`: `$.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an Amazon S3 Storage Lens group that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.S3-CONTROL.StorageLensGroup.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::S3::StorageLensGroup`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each Amazon S3 Storage Lens group and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each Amazon S3 Storage Lens group to an accountable owner and the business function it supports.

### Implementation.S3-CONTROL.StorageLensGroup.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `s3:CreateStorageLensGroup` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:TagResource` | `arn:aws:s3:*:*:storage-lens-group/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `s3:UntagResource` | `arn:aws:s3:*:*:storage-lens-group/*` | `aws:TagKeys` |

**Implements:** [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1)

**Scoping** (for [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1)): This implementation guidance recommends restricting `s3:CreateStorageLensGroup` and `s3:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an Amazon S3 Storage Lens group without the owner and purpose tag keys, or removing them through `s3:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### ManagedControl.S3-CONTROL.AccessPoint.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if an Amazon S3 access point does not allow access from the internet (NetworkOrigin is VPC)

**Aliases:** `CONFIG.S3.DT.12`

**Identifier:** `S3_ACCESS_POINT_IN_VPC_ONLY`

**ARN:** `arn:aws:controlcatalog:::control/aje8qsnb8cjc8esi90e7z0dn2`

Checks if an Amazon S3 access point does not allow access from the internet (NetworkOrigin is VPC). The rule is NON_COMPLIANT if NetworkOrigin is Internet.

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1)

### ManagedControl.S3-CONTROL.AccessPoint.2

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if Amazon S3 access points have block public access settings enabled

**Aliases:** `CONFIG.S3.DT.11`

**Identifier:** `S3_ACCESS_POINT_PUBLIC_ACCESS_BLOCKS`

**ARN:** `arn:aws:controlcatalog:::control/euv1htbp1cymp2tymdxmt0k7r`

Checks if Amazon S3 access points have block public access settings enabled. The rule is NON_COMPLIANT if block public access settings are not enabled for S3 access points.

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3), [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4), [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)

### ManagedControl.S3-CONTROL.AccessPoint.3

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an Amazon S3 access point to have a Block Public Access (BPA) configuration with all options set to true

**Aliases:** `CT.S3.PR.12`

**ARN:** `arn:aws:controlcatalog:::control/k3d8si0zsxhlodnq4gehffpb`

This control checks whether an S3 access point has been configured with a Block Public Access (BPA) configuration that has all options set to true.

**Implements:** [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3), [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4), [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6)

### ManagedControl.S3-CONTROL.PublicAccessBlock.1

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Detect whether Amazon S3 settings to block public access are set as true for the account

**Aliases:** `AWS-GR_S3_ACCOUNT_LEVEL_PUBLIC_ACCESS_BLOCKS_PERIODIC`

**Identifier:** `S3_ACCOUNT_LEVEL_PUBLIC_ACCESS_BLOCKS_PERIODIC`

**ARN:** `arn:aws:controlcatalog:::control/6wmutsohbkwhfw6sf7cbt5e81`

Periodically detects whether the required Amazon S3 settings to block public access are configured as true for the account, rather than for a bucket or an access point.

**Implements:** [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)

### ManagedControl.S3-CONTROL.PublicAccessBlock.2

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks whether the required public access block settings are configured from account level

**Aliases:** `CONFIG.S3.DT.10`

**Identifier:** `S3_ACCOUNT_LEVEL_PUBLIC_ACCESS_BLOCKS`

**ARN:** `arn:aws:controlcatalog:::control/ada361r6yd8ce8z4a6j8fwjqi`

Checks whether the required public access block settings are configured from account level. The rule is NON_COMPLIANT when the public access block settings are not configured from account level.

**Implements:** [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1)

---

## Appendix

### Resources

#### AccessGrant

*ACCESS_CONTROL*

An access grant gives a specific identity read, write, or read-write access to Amazon S3 data at the bucket, prefix, or object level. The grantee can be an IAM user or role, a user or group from a corporate directory, or a federated identity provider attribute.

- IAM resource ARN: `arn:${Partition}:s3:${Region}:${Account}:access-grants/default/grant/${Token}`
- CloudFormation: `AWS::S3::AccessGrant`
- AWS Config: `AWS::S3::AccessGrant`
- 7 operations, 2 threats, 2 mitigations

#### AccessGrantsInstance

*ACCESS_CONTROL*

An S3 Access Grants instance is the regional container for S3 Access Grants in an AWS account. Each account can have one instance per AWS Region. It holds the data locations and permission grants that define who can read or write specific S3 buckets, prefixes, or objects.

- IAM resource ARN: `arn:${Partition}:s3:${Region}:${Account}:access-grants/default`
- CloudFormation: `AWS::S3::AccessGrantsInstance`
- AWS Config: `AWS::S3::AccessGrantsInstance`
- 15 operations, 6 threats, 5 mitigations

#### AccessGrantsLocation

*ACCESS_CONTROL*

An Access Grants location registers a portion of your Amazon S3 data with S3 Access Grants and maps it to an IAM role. A location can cover all buckets in a Region, one bucket, or a prefix within a bucket.

- IAM resource ARN: `arn:${Partition}:s3:${Region}:${Account}:access-grants/default/location/${Token}`
- CloudFormation: `AWS::S3::AccessGrantsLocation`
- AWS Config: `AWS::S3::AccessGrantsLocation`
- 8 operations, 2 threats, 2 mitigations

#### AccessPoint

*ACCESS_CONTROL*

An access point is a named network endpoint attached to a single data source, such as an Amazon S3 bucket. Applications use it to read and write objects without addressing the underlying bucket directly.

- IAM resource ARNs: `arn:${Partition}:s3:${Region}:${Account}:accesspoint/${AccessPointName}`, `arn:${Partition}:s3express:${Region}:${Account}:accesspoint/${AccessPointName}`, `arn:${Partition}:s3-outposts:${Region}:${Account}:outpost/${OutpostId}/accesspoint/${AccessPointName}`
- CloudFormation: `AWS::S3::AccessPoint`, `AWS::S3Express::AccessPoint`, `AWS::S3Outposts::AccessPoint`
- AWS Config: `AWS::S3::AccessPoint`
- 15 operations, 6 threats, 7 mitigations

#### Bucket

*DATA_STORE*

An S3 on Outposts bucket is an object storage container that resides on an AWS Outposts rack in your data center or co-location facility. It stores objects locally in the S3 Outposts storage class. This helps you meet data residency, local processing, and low-latency needs with familiar S3 tools.

- IAM resource ARN: `arn:${Partition}:s3-outposts:${Region}:${Account}:outpost/${OutpostId}/bucket/${BucketName}`
- CloudFormation: `AWS::S3Outposts::Bucket`, `AWS::S3Outposts::BucketPolicy`
- 21 operations, 7 threats, 6 mitigations

#### Job

*JOB_OR_WORKFLOW*

An S3 Batch Operations job applies one action to every object in a list of Amazon S3 objects. A single job can process billions of objects without any infrastructure to manage. Amazon S3 tracks progress, retries transient failures, and can write a completion report when the job ends.

- IAM resource ARN: `arn:${Partition}:s3:${Region}:${Account}:job/${JobId}`
- CloudFormation: `AWS::S3::Job`
- 8 operations, 4 threats, 3 mitigations

#### MultiRegionAccessPoint

*NETWORK*

A Multi-Region Access Point gives applications a single global endpoint for reaching Amazon S3 data stored in buckets across several AWS Regions. Requests to the endpoint travel over the AWS global network to the closest bucket that is set to receive traffic.

- IAM resource ARN: `arn:${Partition}:s3::${Account}:accesspoint/${AccessPointAlias}`
- CloudFormation: `AWS::S3::MultiRegionAccessPoint`, `AWS::S3::MultiRegionAccessPointPolicy`
- AWS Config: `AWS::S3::MultiRegionAccessPoint`
- 10 operations, 5 threats, 6 mitigations

#### ObjectLambdaAccessPoint

*INTEGRATION*

An Object Lambda Access Point is an Amazon S3 endpoint that runs your AWS Lambda code on object retrieval, metadata, and list requests. Applications send standard S3 requests to it and receive results that your function has filtered, redacted, resized, or otherwise transformed. The stored objects stay unchanged, which helps reduce the need for derivative copies or custom proxies.

- IAM resource ARN: `arn:${Partition}:s3-object-lambda:${Region}:${Account}:accesspoint/${AccessPointName}`
- CloudFormation: `AWS::S3ObjectLambda::AccessPoint`, `AWS::S3ObjectLambda::AccessPointPolicy`
- 10 operations, 5 threats, 4 mitigations

#### PublicAccessBlock

*ACCESS_CONTROL*

The account-level public access block is a single set of Amazon S3 Block Public Access settings for an AWS account. It applies to every general purpose bucket and access point the account owns, across all AWS Regions. It helps administrators prevent unintended public exposure of S3 data, regardless of how buckets, objects, or policies are created.

- AWS Config: `AWS::S3::AccountPublicAccessBlock`
- 3 operations, 1 threats, 1 mitigations

#### StorageLensConfiguration

*MONITORING*

An S3 Storage Lens configuration holds the settings behind a Storage Lens dashboard and its metrics exports. It defines which storage S3 Storage Lens analyzes and which metrics it collects. You can scope it to an account, to specific Regions or buckets, or to an entire organization in AWS Organizations.

- IAM resource ARN: `arn:${Partition}:s3:${Region}:${Account}:storage-lens/${ConfigId}`
- CloudFormation: `AWS::S3::StorageLens`
- AWS Config: `AWS::S3::StorageLens`
- 7 operations, 4 threats, 4 mitigations

#### StorageLensGroup

*CONFIGURATION*

An Amazon S3 Storage Lens group defines a custom slice of your S3 storage based on object metadata. Membership is defined by prefixes, suffixes, object tags, object age, or object size, alone or combined with AND or OR logic. A group holds only these filter definitions, not object data.

- IAM resource ARN: `arn:${Partition}:s3:${Region}:${Account}:storage-lens-group/${Name}`
- CloudFormation: `AWS::S3::StorageLensGroup`
- AWS Config: `AWS::S3::StorageLensGroup`
- 8 operations, 1 threats, 1 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AssociateAccessGrantsIdentityCenter` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4) |
| `CreateAccessGrant` | DOCUMENTATION, DATA_PERIMETER | [AccessGrant](#accessgrant) | [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1), [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2) |
| `CreateAccessGrantsInstance` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4), [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5) |
| `CreateAccessGrantsLocation` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsLocation](#accessgrantslocation) | [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1), [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2) |
| `CreateAccessPoint` | DOCUMENTATION, DATA_PERIMETER | [AccessPoint](#accesspoint) | [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1), [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6), [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7) |
| `CreateAccessPointForObjectLambda` | DOCUMENTATION | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4) |
| `CreateBucket` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5) |
| `CreateJob` | DOCUMENTATION, DATA_PERIMETER | [Job](#job) | [Mitigation.S3-CONTROL.1](#mitigations3-control1), [Mitigation.S3-CONTROL.2](#mitigations3-control2), [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1), [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2), [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3) |
| `CreateMultiRegionAccessPoint` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6) |
| `CreateStorageLensGroup` | DOCUMENTATION, DATA_PERIMETER | [StorageLensGroup](#storagelensgroup) | [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1) |
| `DeleteAccessGrant` | DOCUMENTATION, DATA_PERIMETER | [AccessGrant](#accessgrant) | [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1) |
| `DeleteAccessGrantsInstance` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) |  |
| `DeleteAccessGrantsInstanceResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3) |
| `DeleteAccessGrantsLocation` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsLocation](#accessgrantslocation) |  |
| `DeleteAccessPoint` | DOCUMENTATION, DATA_PERIMETER | [AccessPoint](#accesspoint) | [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1) |
| `DeleteAccessPointForObjectLambda` | DOCUMENTATION | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) |  |
| `DeleteAccessPointPolicy` | DOCUMENTATION, DATA_PERIMETER | [AccessPoint](#accesspoint) |  |
| `DeleteAccessPointPolicyForObjectLambda` | DOCUMENTATION | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) |  |
| `DeleteAccessPointScope` | DOCUMENTATION | [AccessPoint](#accesspoint) |  |
| `DeleteBucket` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2) |
| `DeleteBucketLifecycleConfiguration` | DOCUMENTATION | [Bucket](#bucket) |  |
| `DeleteBucketPolicy` | DOCUMENTATION | [Bucket](#bucket) |  |
| `DeleteBucketReplication` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6) |
| `DeleteBucketTagging` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5) |
| `DeleteJobTagging` | DOCUMENTATION, DATA_PERIMETER | [Job](#job) | [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3) |
| `DeleteMultiRegionAccessPoint` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1) |
| `DeletePublicAccessBlock` | DOCUMENTATION | [PublicAccessBlock](#publicaccessblock) |  |
| `DeleteStorageLensConfiguration` | DOCUMENTATION, DATA_PERIMETER | [StorageLensConfiguration](#storagelensconfiguration) | [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1), [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4) |
| `DeleteStorageLensConfigurationTagging` | DOCUMENTATION, DATA_PERIMETER | [StorageLensConfiguration](#storagelensconfiguration) | [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3) |
| `DeleteStorageLensGroup` | DOCUMENTATION, DATA_PERIMETER | [StorageLensGroup](#storagelensgroup) |  |
| `DescribeJob` | DOCUMENTATION, DATA_PERIMETER | [Job](#job) | [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1), [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2) |
| `DescribeMultiRegionAccessPointOperation` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) |  |
| `DissociateAccessGrantsIdentityCenter` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) |  |
| `GetAccessGrant` | DOCUMENTATION, DATA_PERIMETER | [AccessGrant](#accessgrant) | [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1) |
| `GetAccessGrantsInstance` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4) |
| `GetAccessGrantsInstanceForPrefix` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2) |
| `GetAccessGrantsInstanceResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2), [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3), [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4) |
| `GetAccessGrantsLocation` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsLocation](#accessgrantslocation) | [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1) |
| `GetAccessPoint` | DOCUMENTATION, DATA_PERIMETER | [AccessPoint](#accesspoint) | [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1), [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6) |
| `GetAccessPointConfigurationForObjectLambda` | DOCUMENTATION | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4) |
| `GetAccessPointForObjectLambda` | DOCUMENTATION | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) |  |
| `GetAccessPointPolicy` | DOCUMENTATION, DATA_PERIMETER | [AccessPoint](#accesspoint) | [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1), [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3), [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4), [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5) |
| `GetAccessPointPolicyForObjectLambda` | DOCUMENTATION | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2), [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3) |
| `GetAccessPointPolicyStatus` | DOCUMENTATION, DATA_PERIMETER | [AccessPoint](#accesspoint) | [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3), [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4) |
| `GetAccessPointPolicyStatusForObjectLambda` | DOCUMENTATION | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2) |
| `GetAccessPointScope` | DOCUMENTATION | [AccessPoint](#accesspoint) |  |
| `GetBucket` | DOCUMENTATION | [Bucket](#bucket) |  |
| `GetBucketLifecycleConfiguration` | DOCUMENTATION | [Bucket](#bucket) |  |
| `GetBucketPolicy` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2), [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4) |
| `GetBucketReplication` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1), [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6) |
| `GetBucketTagging` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5) |
| `GetBucketVersioning` | DOCUMENTATION | [Bucket](#bucket) |  |
| `GetDataAccess` | DOCUMENTATION | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.1](#mitigations3-control1), [Mitigation.S3-CONTROL.2](#mitigations3-control2), [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1), [Mitigation.S3-CONTROL.AccessGrantsInstance.1](#mitigations3-controlaccessgrantsinstance1), [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2), [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3), [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4) |
| `GetJobTagging` | DOCUMENTATION, DATA_PERIMETER | [Job](#job) | [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3) |
| `GetMultiRegionAccessPoint` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6) |
| `GetMultiRegionAccessPointPolicy` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5) |
| `GetMultiRegionAccessPointPolicyStatus` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4) |
| `GetMultiRegionAccessPointRoutes` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) |  |
| `GetPublicAccessBlock` | DOCUMENTATION | [PublicAccessBlock](#publicaccessblock) | [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1) |
| `GetStorageLensConfiguration` | DOCUMENTATION, DATA_PERIMETER | [StorageLensConfiguration](#storagelensconfiguration) | [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1), [Mitigation.S3-CONTROL.StorageLensConfiguration.2](#mitigations3-controlstoragelensconfiguration2), [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4) |
| `GetStorageLensConfigurationTagging` | DOCUMENTATION, DATA_PERIMETER | [StorageLensConfiguration](#storagelensconfiguration) | [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3) |
| `GetStorageLensGroup` | DOCUMENTATION, DATA_PERIMETER | [StorageLensGroup](#storagelensgroup) |  |
| `ListAccessGrants` | DOCUMENTATION, DATA_PERIMETER | [AccessGrant](#accessgrant) | [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1) |
| `ListAccessGrantsInstances` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4) |
| `ListAccessGrantsLocations` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsLocation](#accessgrantslocation) | [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1) |
| `ListAccessPoints` | DOCUMENTATION, DATA_PERIMETER | [AccessPoint](#accesspoint) | [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1) |
| `ListAccessPointsForDirectoryBuckets` | DOCUMENTATION, DATA_PERIMETER | [AccessPoint](#accesspoint) | [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1) |
| `ListAccessPointsForObjectLambda` | DOCUMENTATION, DATA_PERIMETER | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) |  |
| `ListCallerAccessGrants` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2) |
| `ListJobs` | DOCUMENTATION, DATA_PERIMETER | [Job](#job) |  |
| `ListMultiRegionAccessPoints` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6) |
| `ListRegionalBuckets` | DOCUMENTATION | [Bucket](#bucket) |  |
| `ListStorageLensConfigurations` | DOCUMENTATION, DATA_PERIMETER | [StorageLensConfiguration](#storagelensconfiguration) | [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1), [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4) |
| `ListStorageLensGroups` | DOCUMENTATION, DATA_PERIMETER | [StorageLensGroup](#storagelensgroup) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [AccessGrant](#accessgrant), [AccessGrantsInstance](#accessgrantsinstance), [AccessGrantsLocation](#accessgrantslocation), [AccessPoint](#accesspoint), [Bucket](#bucket), [StorageLensGroup](#storagelensgroup) | [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2), [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5), [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2), [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7), [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1) |
| `PutAccessGrantsInstanceResourcePolicy` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsInstance](#accessgrantsinstance) | [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2), [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3), [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4) |
| `PutAccessPointConfigurationForObjectLambda` | DOCUMENTATION | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4) |
| `PutAccessPointPolicy` | DOCUMENTATION, DATA_PERIMETER | [AccessPoint](#accesspoint) | [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1), [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3), [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4), [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5) |
| `PutAccessPointPolicyForObjectLambda` | DOCUMENTATION | [ObjectLambdaAccessPoint](#objectlambdaaccesspoint) | [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2), [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3) |
| `PutAccessPointScope` | DOCUMENTATION | [AccessPoint](#accesspoint) |  |
| `PutBucketLifecycleConfiguration` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2) |
| `PutBucketPolicy` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2), [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4) |
| `PutBucketReplication` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1), [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2), [Mitigation.S3-CONTROL.Bucket.3](#mitigations3-controlbucket3), [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6) |
| `PutBucketTagging` | DOCUMENTATION | [Bucket](#bucket) | [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5) |
| `PutBucketVersioning` | DOCUMENTATION | [Bucket](#bucket) |  |
| `PutJobTagging` | DOCUMENTATION, DATA_PERIMETER | [Job](#job) | [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3) |
| `PutMultiRegionAccessPointPolicy` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) | [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5) |
| `PutPublicAccessBlock` | DOCUMENTATION | [PublicAccessBlock](#publicaccessblock) | [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1) |
| `PutStorageLensConfiguration` | DOCUMENTATION, DATA_PERIMETER | [StorageLensConfiguration](#storagelensconfiguration) | [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1), [Mitigation.S3-CONTROL.StorageLensConfiguration.2](#mitigations3-controlstoragelensconfiguration2), [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3), [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4) |
| `PutStorageLensConfigurationTagging` | DOCUMENTATION, DATA_PERIMETER | [StorageLensConfiguration](#storagelensconfiguration) | [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3) |
| `SubmitMultiRegionAccessPointRoutes` | DOCUMENTATION | [MultiRegionAccessPoint](#multiregionaccesspoint) |  |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [AccessGrant](#accessgrant), [AccessGrantsInstance](#accessgrantsinstance), [AccessGrantsLocation](#accessgrantslocation), [AccessPoint](#accesspoint), [Bucket](#bucket), [StorageLensGroup](#storagelensgroup) | [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2), [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5), [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2), [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7), [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [AccessGrant](#accessgrant), [AccessGrantsInstance](#accessgrantsinstance), [AccessGrantsLocation](#accessgrantslocation), [AccessPoint](#accesspoint), [Bucket](#bucket), [StorageLensGroup](#storagelensgroup) | [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2), [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5), [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2), [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7), [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1) |
| `UpdateAccessGrantsLocation` | DOCUMENTATION, DATA_PERIMETER | [AccessGrantsLocation](#accessgrantslocation) | [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1) |
| `UpdateJobPriority` | DOCUMENTATION | [Job](#job) |  |
| `UpdateJobStatus` | DOCUMENTATION | [Job](#job) |  |
| `UpdateStorageLensGroup` | DOCUMENTATION, DATA_PERIMETER | [StorageLensGroup](#storagelensgroup) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (14 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | — |  |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | — |  |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | — |  |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | yes | [Mitigation.S3-CONTROL.AccessPoint.5](#mitigations3-controlaccesspoint5), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.5](#mitigations3-controlmultiregionaccesspoint5), [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.3](#mitigations3-controlobjectlambdaaccesspoint3) |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | yes | [Mitigation.S3-CONTROL.Bucket.6](#mitigations3-controlbucket6), [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.4](#mitigations3-controlobjectlambdaaccesspoint4), [Mitigation.S3-CONTROL.StorageLensConfiguration.4](#mitigations3-controlstoragelensconfiguration4) |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | yes | [Mitigation.S3-CONTROL.StorageLensConfiguration.1](#mitigations3-controlstoragelensconfiguration1) |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | — |  |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | — |  |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.S3-CONTROL.2](#mitigations3-control2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.S3-CONTROL.AccessGrant.1](#mitigations3-controlaccessgrant1), [Mitigation.S3-CONTROL.AccessGrantsInstance.3](#mitigations3-controlaccessgrantsinstance3), [Mitigation.S3-CONTROL.AccessPoint.4](#mitigations3-controlaccesspoint4), [Mitigation.S3-CONTROL.Bucket.4](#mitigations3-controlbucket4), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.4](#mitigations3-controlmultiregionaccesspoint4), [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.2](#mitigations3-controlobjectlambdaaccesspoint2) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | yes | [Mitigation.S3-CONTROL.Job.2](#mitigations3-controljob2), [Mitigation.S3-CONTROL.StorageLensConfiguration.2](#mitigations3-controlstoragelensconfiguration2) |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | yes | [Mitigation.S3-CONTROL.AccessPoint.1](#mitigations3-controlaccesspoint1), [Mitigation.S3-CONTROL.Bucket.2](#mitigations3-controlbucket2), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.1](#mitigations3-controlmultiregionaccesspoint1) |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.S3-CONTROL.AccessGrantsInstance.1](#mitigations3-controlaccessgrantsinstance1), [Mitigation.S3-CONTROL.AccessPoint.2](#mitigations3-controlaccesspoint2), [Mitigation.S3-CONTROL.Bucket.3](#mitigations3-controlbucket3), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.2](#mitigations3-controlmultiregionaccesspoint2), [Mitigation.S3-CONTROL.ObjectLambdaAccessPoint.1](#mitigations3-controlobjectlambdaaccesspoint1) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.S3-CONTROL.1](#mitigations3-control1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | yes | [Mitigation.S3-CONTROL.AccessGrantsInstance.2](#mitigations3-controlaccessgrantsinstance2), [Mitigation.S3-CONTROL.AccessPoint.3](#mitigations3-controlaccesspoint3), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.3](#mitigations3-controlmultiregionaccesspoint3) |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.S3-CONTROL.AccessGrant.2](#mitigations3-controlaccessgrant2), [Mitigation.S3-CONTROL.AccessGrantsInstance.5](#mitigations3-controlaccessgrantsinstance5), [Mitigation.S3-CONTROL.AccessGrantsLocation.2](#mitigations3-controlaccessgrantslocation2), [Mitigation.S3-CONTROL.AccessPoint.7](#mitigations3-controlaccesspoint7), [Mitigation.S3-CONTROL.Bucket.5](#mitigations3-controlbucket5), [Mitigation.S3-CONTROL.Job.3](#mitigations3-controljob3), [Mitigation.S3-CONTROL.StorageLensConfiguration.3](#mitigations3-controlstoragelensconfiguration3), [Mitigation.S3-CONTROL.StorageLensGroup.1](#mitigations3-controlstoragelensgroup1) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.S3-CONTROL.AccessGrantsLocation.1](#mitigations3-controlaccessgrantslocation1), [Mitigation.S3-CONTROL.Bucket.1](#mitigations3-controlbucket1), [Mitigation.S3-CONTROL.Job.1](#mitigations3-controljob1) |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | — |  |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | yes | [Mitigation.S3-CONTROL.AccessGrantsInstance.4](#mitigations3-controlaccessgrantsinstance4) |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | yes | [Mitigation.S3-CONTROL.AccessPoint.6](#mitigations3-controlaccesspoint6), [Mitigation.S3-CONTROL.MultiRegionAccessPoint.6](#mitigations3-controlmultiregionaccesspoint6), [Mitigation.S3-CONTROL.PublicAccessBlock.1](#mitigations3-controlpublicaccessblock1) |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | — |  |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery) | [Threat.S3-CONTROL.AccessGrantsInstance.3](#threats3-controlaccessgrantsinstance3) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.S3-CONTROL.1](#threats3-control1), [Threat.S3-CONTROL.2](#threats3-control2), [Threat.S3-CONTROL.AccessGrant.2](#threats3-controlaccessgrant2), [Threat.S3-CONTROL.AccessGrantsInstance.5](#threats3-controlaccessgrantsinstance5), [Threat.S3-CONTROL.AccessGrantsLocation.2](#threats3-controlaccessgrantslocation2), [Threat.S3-CONTROL.AccessPoint.3](#threats3-controlaccesspoint3), [Threat.S3-CONTROL.AccessPoint.5](#threats3-controlaccesspoint5), [Threat.S3-CONTROL.Bucket.4](#threats3-controlbucket4), [Threat.S3-CONTROL.Bucket.6](#threats3-controlbucket6), [Threat.S3-CONTROL.Bucket.7](#threats3-controlbucket7), [Threat.S3-CONTROL.Job.3](#threats3-controljob3), [Threat.S3-CONTROL.Job.4](#threats3-controljob4), [Threat.S3-CONTROL.MultiRegionAccessPoint.2](#threats3-controlmultiregionaccesspoint2), [Threat.S3-CONTROL.MultiRegionAccessPoint.4](#threats3-controlmultiregionaccesspoint4), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.3](#threats3-controlobjectlambdaaccesspoint3), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.4](#threats3-controlobjectlambdaaccesspoint4) |
| [Data Destruction](../threat-impacts.md#data-destruction) | [Threat.S3-CONTROL.AccessGrant.2](#threats3-controlaccessgrant2), [Threat.S3-CONTROL.AccessPoint.5](#threats3-controlaccesspoint5), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.4](#threats3-controlobjectlambdaaccesspoint4) |
| [Data Encrypted for Impact](../threat-impacts.md#data-encrypted-for-impact) | [Threat.S3-CONTROL.Job.1](#threats3-controljob1), [Threat.S3-CONTROL.StorageLensConfiguration.2](#threats3-controlstoragelensconfiguration2) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.S3-CONTROL.1](#threats3-control1), [Threat.S3-CONTROL.2](#threats3-control2), [Threat.S3-CONTROL.AccessGrant.2](#threats3-controlaccessgrant2), [Threat.S3-CONTROL.AccessGrantsInstance.3](#threats3-controlaccessgrantsinstance3), [Threat.S3-CONTROL.AccessGrantsInstance.4](#threats3-controlaccessgrantsinstance4), [Threat.S3-CONTROL.AccessGrantsInstance.5](#threats3-controlaccessgrantsinstance5), [Threat.S3-CONTROL.AccessGrantsLocation.2](#threats3-controlaccessgrantslocation2), [Threat.S3-CONTROL.AccessPoint.2](#threats3-controlaccesspoint2), [Threat.S3-CONTROL.AccessPoint.3](#threats3-controlaccesspoint3), [Threat.S3-CONTROL.AccessPoint.4](#threats3-controlaccesspoint4), [Threat.S3-CONTROL.AccessPoint.5](#threats3-controlaccesspoint5), [Threat.S3-CONTROL.AccessPoint.6](#threats3-controlaccesspoint6), [Threat.S3-CONTROL.Bucket.4](#threats3-controlbucket4), [Threat.S3-CONTROL.Bucket.5](#threats3-controlbucket5), [Threat.S3-CONTROL.Bucket.6](#threats3-controlbucket6), [Threat.S3-CONTROL.Bucket.7](#threats3-controlbucket7), [Threat.S3-CONTROL.Job.4](#threats3-controljob4), [Threat.S3-CONTROL.MultiRegionAccessPoint.1](#threats3-controlmultiregionaccesspoint1), [Threat.S3-CONTROL.MultiRegionAccessPoint.2](#threats3-controlmultiregionaccesspoint2), [Threat.S3-CONTROL.MultiRegionAccessPoint.3](#threats3-controlmultiregionaccesspoint3), [Threat.S3-CONTROL.MultiRegionAccessPoint.4](#threats3-controlmultiregionaccesspoint4), [Threat.S3-CONTROL.MultiRegionAccessPoint.5](#threats3-controlmultiregionaccesspoint5), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.3](#threats3-controlobjectlambdaaccesspoint3), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.4](#threats3-controlobjectlambdaaccesspoint4), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.5](#threats3-controlobjectlambdaaccesspoint5), [Threat.S3-CONTROL.PublicAccessBlock.1](#threats3-controlpublicaccessblock1) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.S3-CONTROL.AccessGrant.1](#threats3-controlaccessgrant1), [Threat.S3-CONTROL.AccessGrantsInstance.1](#threats3-controlaccessgrantsinstance1), [Threat.S3-CONTROL.AccessGrantsLocation.1](#threats3-controlaccessgrantslocation1), [Threat.S3-CONTROL.AccessPoint.1](#threats3-controlaccesspoint1), [Threat.S3-CONTROL.AccessPoint.4](#threats3-controlaccesspoint4), [Threat.S3-CONTROL.Bucket.1](#threats3-controlbucket1), [Threat.S3-CONTROL.Bucket.2](#threats3-controlbucket2), [Threat.S3-CONTROL.Bucket.3](#threats3-controlbucket3), [Threat.S3-CONTROL.Bucket.5](#threats3-controlbucket5), [Threat.S3-CONTROL.Job.2](#threats3-controljob2), [Threat.S3-CONTROL.Job.3](#threats3-controljob3), [Threat.S3-CONTROL.MultiRegionAccessPoint.3](#threats3-controlmultiregionaccesspoint3), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.1](#threats3-controlobjectlambdaaccesspoint1), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.2](#threats3-controlobjectlambdaaccesspoint2), [Threat.S3-CONTROL.StorageLensConfiguration.1](#threats3-controlstoragelensconfiguration1), [Threat.S3-CONTROL.StorageLensConfiguration.3](#threats3-controlstoragelensconfiguration3), [Threat.S3-CONTROL.StorageLensConfiguration.4](#threats3-controlstoragelensconfiguration4), [Threat.S3-CONTROL.StorageLensGroup.1](#threats3-controlstoragelensgroup1) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.S3-CONTROL.Job.1](#threats3-controljob1) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.S3-CONTROL.AccessGrant.2](#threats3-controlaccessgrant2), [Threat.S3-CONTROL.AccessGrantsInstance.2](#threats3-controlaccessgrantsinstance2), [Threat.S3-CONTROL.AccessGrantsInstance.3](#threats3-controlaccessgrantsinstance3), [Threat.S3-CONTROL.AccessGrantsInstance.5](#threats3-controlaccessgrantsinstance5), [Threat.S3-CONTROL.AccessGrantsInstance.6](#threats3-controlaccessgrantsinstance6), [Threat.S3-CONTROL.AccessGrantsLocation.2](#threats3-controlaccessgrantslocation2), [Threat.S3-CONTROL.AccessPoint.2](#threats3-controlaccesspoint2), [Threat.S3-CONTROL.AccessPoint.4](#threats3-controlaccesspoint4), [Threat.S3-CONTROL.AccessPoint.5](#threats3-controlaccesspoint5), [Threat.S3-CONTROL.Bucket.5](#threats3-controlbucket5), [Threat.S3-CONTROL.Bucket.6](#threats3-controlbucket6), [Threat.S3-CONTROL.Bucket.7](#threats3-controlbucket7), [Threat.S3-CONTROL.Job.4](#threats3-controljob4), [Threat.S3-CONTROL.MultiRegionAccessPoint.1](#threats3-controlmultiregionaccesspoint1), [Threat.S3-CONTROL.MultiRegionAccessPoint.3](#threats3-controlmultiregionaccesspoint3), [Threat.S3-CONTROL.MultiRegionAccessPoint.4](#threats3-controlmultiregionaccesspoint4), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.4](#threats3-controlobjectlambdaaccesspoint4), [Threat.S3-CONTROL.PublicAccessBlock.1](#threats3-controlpublicaccessblock1) |
| [Privilege Escalation](../threat-impacts.md#privilege-escalation) | [Threat.S3-CONTROL.AccessPoint.6](#threats3-controlaccesspoint6), [Threat.S3-CONTROL.MultiRegionAccessPoint.5](#threats3-controlmultiregionaccesspoint5), [Threat.S3-CONTROL.ObjectLambdaAccessPoint.5](#threats3-controlobjectlambdaaccesspoint5) |
