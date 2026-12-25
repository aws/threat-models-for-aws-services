# AWS Directory Service (directory-service) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

AWS Directory Service helps organizations use Microsoft Active Directory with AWS workloads and applications. It can run a managed Active Directory, extend an existing self-managed domain into AWS, or relay sign-in requests to an on-premises directory.

18 threats and 12 mitigations across 6 resource types and 80 API operations. 11 of 38 mitigation goals are covered, implemented by 26 implementations.

Source service model: [directory-service](https://github.com/aws/api-models-aws/blob/55c751ae4746cb336ca88feed4c6bbeb5553527e/models/directory-service/service/2015-04-16/directory-service-2015-04-16.json)

---

## Threat Summary

### [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.AdAssessment.1](#threatdirectory-serviceadassessment1) | Threat actor, with control of an AWS Directory Service AD assessment configured with overly permissive outbound security group rules, can use the AD assessment to interact with ungoverned network destinations. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.DIRECTORY-SERVICE.AdAssessment.1](#mitigationdirectory-serviceadassessment1) |
| [Threat.DIRECTORY-SERVICE.Directory.12](#threatdirectory-servicedirectory12) | Threat actor, with control of an AWS Directory Service directory configured with overly permissive outbound security group rules, can use the directory to interact with ungoverned network destinations. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |

### [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.13](#threatdirectory-servicedirectory13) | Threat actor, with network adjacency to the connection path between clients and an AWS Directory Service directory that has not been configured to encrypt data in transit, can capture directory network traffic and read data in transit that has not been encrypted. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7) |

### [Data loss through resource deletion](../potential-threats.md#data-loss-through-resource-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.1](#threatdirectory-servicedirectory1) | IAM principal, with IAM permissions to delete an AWS Directory Service directory, can delete the directory and the users, groups and other directory objects that the directory contains. | [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5) |

### [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.8](#threatdirectory-servicedirectory8) | IAM principal, with IAM permissions to use an AWS Directory Service directory, can interact with the directory without a record of their activities being persisted by log forwarding. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.1](#threatdirectory-service1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS Directory Service service API calls. | [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.DIRECTORY-SERVICE.2](#mitigationdirectory-service2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.7](#threatdirectory-servicedirectory7) | Untrusted IAM principal, that has been granted access to my AWS Directory Service directory through directory sharing, can use my directory. | [Data Collection](../threat-impacts.md#data-collection), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6) |

### [Lateral movement through permissive network rules](../potential-threats.md#lateral-movement-through-permissive-network-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.5](#threatdirectory-servicedirectory5) | Threat actor, who controls a VPC-connected resource in the same VPC as an AWS Directory Service directory, can interact with the directory's domain controller elastic network interfaces through overly permissive network rules and move laterally within the VPC. | [Lateral Movement](../threat-impacts.md#lateral-movement) | [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |

### [Logging disablement](../potential-threats.md#logging-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.11](#threatdirectory-servicedirectory11) | IAM principal, with IAM permissions to modify an AWS Directory Service directory's log subscription, can disable domain controller security log forwarding for the log subscription. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1) |

### [Network exposure through overly-permissive inbound security group rules](../potential-threats.md#network-exposure-through-overly-permissive-inbound-security-group-rules)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.6](#threatdirectory-servicedirectory6) | Threat actor, with network access to an AWS Directory Service directory that permits traffic to services and administrative ports from unrestricted sources, can reach listening services and administrative ports on the directory. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |

### [Network traffic interception through AWS network-inspection features](../potential-threats.md#network-traffic-interception-through-aws-network-inspection-features)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.10](#threatdirectory-servicedirectory10) | Threat actor, with permissions to configure AWS network-inspection resources that target the network interfaces used by the AWS Directory Service directory in a VPC, or to redirect traffic to or from those interfaces through an inspection appliance they control, can capture network traffic at the network interfaces used by the directory or at the redirected path, and read data in transit that has not been encrypted. | [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection) | [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.3](#threatdirectory-servicedirectory3) | IAM principal, with IAM permissions to create or modify an AWS Directory Service directory, can configure the directory without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.2](#threatdirectory-service2) | IAM principal, with IAM permissions on untrusted AWS Directory Service resources, can interact with those untrusted resources from a governed VPC network. | [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.4](#threatdirectory-servicedirectory4) | My IAM principal, with IAM permissions on an untrusted AWS Directory Service directory, can interact with the untrusted directory, including sending data to it or receiving data from it. | [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3) |

### [Service disruption through resource deletion](../potential-threats.md#service-disruption-through-resource-deletion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.2](#threatdirectory-servicedirectory2) | IAM principal, with IAM permissions to delete an AWS Directory Service directory, can delete the directory. | [Account Access Removal](../threat-impacts.md#account-access-removal), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery), [Service Stop](../threat-impacts.md#service-stop) | [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5) |

### [System capacity exhaustion](../potential-threats.md#system-capacity-exhaustion)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.15](#threatdirectory-servicedirectory15) | Threat actor, with access to an AWS Directory Service directory, can submit a volume of requests that exceeds the capacity of the directory or the network it is connected to. | [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service), [Network Denial of Service](../threat-impacts.md#network-denial-of-service) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2) |

### [Uncontrolled internet egress through public-subnet routing](../potential-threats.md#uncontrolled-internet-egress-through-public-subnet-routing)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.14](#threatdirectory-servicedirectory14) | Threat actor, who can control the outbound connections of an AWS Directory Service directory that is attached to a subnet with a route to an internet gateway, can send the directory's outbound traffic directly to the public internet instead of through a governed network egress path. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2) |

### [Weak authentication problem](../potential-threats.md#weak-authentication-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.DIRECTORY-SERVICE.Directory.9](#threatdirectory-servicedirectory9) | Threat actor, with knowledge of an AWS Directory Service directory that has been configured to use password-only Active Directory authentication over LDAP, Kerberos, or NTLM for the administrators who manage its users and groups, can take advantage of the weak authentication mechanism to access the directory. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.DIRECTORY-SERVICE.Directory.4](#mitigationdirectory-servicedirectory4) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.DIRECTORY-SERVICE.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS Directory Service service API calls.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.2](#mitigationdirectory-service2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): AWS Directory Service is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink). An IAM principal from outside your organization can use that network path to make AWS Directory Service API calls with its own credentials.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:CreateComputer` | `$.ComputerAttributes[*].Value`, `$.DirectoryId` |
| `directory-service:StartSchemaExtension` | `$.DirectoryId`, `$.LdifContent` |

### Threat.DIRECTORY-SERVICE.2

IAM principal, with IAM permissions on untrusted AWS Directory Service resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): AWS Directory Service API calls from your VPCs can target resources in another account. From your VPCs, an IAM principal with permissions on such a resource can send it your data through operations such as `StartSchemaExtension` and `CreateComputer`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:CreateComputer` | `$.ComputerAttributes[*].Value`, `$.DirectoryId` |
| `directory-service:RegisterCertificate` | `$.CertificateData`, `$.DirectoryId` |
| `directory-service:StartSchemaExtension` | `$.DirectoryId`, `$.LdifContent` |

### Threat.DIRECTORY-SERVICE.AdAssessment.1

Threat actor, with control of an AWS Directory Service AD assessment configured with overly permissive outbound security group rules, can use the AD assessment to interact with ungoverned network destinations.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.AdAssessment.1](#mitigationdirectory-serviceadassessment1)

**Scoping** (for [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)): The outbound rules of the security group you specify for an AD assessment, or of its AWS-created default security group, govern connections from the network interfaces the assessment creates in your subnets. Where those rules permit an unrestricted destination range, a threat actor controlling the AD assessment can use it to interact with ungoverned network destinations.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:StartADAssessment` | `$.AssessmentConfiguration.CustomerDnsIps[*]` |

### Threat.DIRECTORY-SERVICE.Directory.1

IAM principal, with IAM permissions to delete an AWS Directory Service directory, can delete the directory and the users, groups and other directory objects that the directory contains.

**Impacts:** [Data Destruction](../threat-impacts.md#data-destruction), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5)

**Frameworks:** MITRE ATT&CK [T1485](https://attack.mitre.org/techniques/T1485/), [T1490](https://attack.mitre.org/techniques/T1490/)

**Scoping** (for [Data loss through resource deletion](../potential-threats.md#data-loss-through-resource-deletion)): For AWS Managed Microsoft AD and Simple AD, an AWS Directory Service directory holds your users, groups and other directory objects. An IAM principal with permission to delete the directory can delete that data along with it through the `DeleteDirectory` operation, without permissions such as `ds:AccessDSData` or Active Directory rights to delete those objects.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:DeleteDirectory` | `$.DirectoryId` |

### Threat.DIRECTORY-SERVICE.Directory.2

IAM principal, with IAM permissions to delete an AWS Directory Service directory, can delete the directory.

**Impacts:** [Account Access Removal](../threat-impacts.md#account-access-removal), [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery), [Service Stop](../threat-impacts.md#service-stop)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5)

**Frameworks:** MITRE ATT&CK [T1489](https://attack.mitre.org/techniques/T1489/), [T1490](https://attack.mitre.org/techniques/T1490/), [T1531](https://attack.mitre.org/techniques/T1531/)

**Scoping** (for [Service disruption through resource deletion](../potential-threats.md#service-disruption-through-resource-deletion)): An IAM principal with permissions to delete an AWS Directory Service directory can call `DeleteDirectory`. That call deletes the directory and, for AWS Managed Microsoft AD and Simple AD, ends sign-in with directory credentials on instances joined to it.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:DeleteDirectory` | `$.DirectoryId` |

### Threat.DIRECTORY-SERVICE.Directory.3

IAM principal, with IAM permissions to create or modify an AWS Directory Service directory, can configure the directory without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS Directory Service directory can omit the required tags, or remove them through `RemoveTagsFromResource`. A directory left without those tags still serves dependent AWS services and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:ConnectDirectory` | `$.Tags[*].Key` |
| `directory-service:CreateDirectory` | `$.Tags[*].Key` |
| `directory-service:CreateHybridAD` | `$.Tags[*].Key` |
| `directory-service:CreateMicrosoftAD` | `$.Tags[*].Key` |
| `directory-service:RemoveTagsFromResource` | `$.TagKeys[*]` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.DIRECTORY-SERVICE.Directory.4

My IAM principal, with IAM permissions on an untrusted AWS Directory Service directory, can interact with the untrusted directory, including sending data to it or receiving data from it.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An AWS Directory Service directory in an account outside your organization can grant your principals access through directory sharing with the `HANDSHAKE` method, which AWS Managed Microsoft AD provides. Once a principal in your account accepts the share, your principals can seamlessly join Amazon EC2 instances to that directory from your account. The seamless join needs `ds:CreateComputer` permission, and `CreateComputer` takes the directory identifier in `$.DirectoryId`, the computer name in `$.ComputerName` and a one-time password in `$.Password`.

**Data perimeter:** `ShareDirectory` allows you to share a directory with another account.

**Data perimeter:** `AcceptSharedDirectory` does not currently support the `aws:ResourceOrgID` condition key for the `SharedDirectoryId` request parameter.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:CreateComputer` | `$.ComputerAttributes[*].Name`, `$.ComputerAttributes[*].Value`, `$.ComputerName`, `$.DirectoryId`, `$.Password` |

### Threat.DIRECTORY-SERVICE.Directory.5

Threat actor, who controls a VPC-connected resource in the same VPC as an AWS Directory Service directory, can interact with the directory's domain controller elastic network interfaces through overly permissive network rules and move laterally within the VPC.

**Impacts:** [Lateral Movement](../threat-impacts.md#lateral-movement)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9)

**Frameworks:** MITRE ATT&CK [T1021](https://attack.mitre.org/techniques/T1021/)

**Protocols:** `LDAP`, `LDAPS`, `Kerberos`, `SMB`, `MS-RPC`, `DNS`

**Scoping** (for [Lateral movement through permissive network rules](../potential-threats.md#lateral-movement-through-permissive-network-rules)): For AWS Managed Microsoft AD and Simple AD, your AWS Directory Service directory places domain controller elastic network interfaces in your VPC subnets. A threat actor controlling another resource in that VPC can reach those interfaces through overly permissive network rules and move laterally.

### Threat.DIRECTORY-SERVICE.Directory.6

Threat actor, with network access to an AWS Directory Service directory that permits traffic to services and administrative ports from unrestricted sources, can reach listening services and administrative ports on the directory.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9)

**Frameworks:** MITRE ATT&CK [T1046](https://attack.mitre.org/techniques/T1046/), [T1069](https://attack.mitre.org/techniques/T1069/), [T1087](https://attack.mitre.org/techniques/T1087/)

**Protocols:** `LDAP`, `LDAPS`, `Kerberos`, `SMB`, `DNS`, `RPC`

**Scoping** (for [Network exposure through overly-permissive inbound security group rules](../potential-threats.md#network-exposure-through-overly-permissive-inbound-security-group-rules)): For AWS Managed Microsoft AD and Simple AD, your AWS Directory Service directory's security group is attached to the domain controller network interfaces that the directory places in your VPC. An inbound rule permitting an unrestricted source range lets any host that can route to those interfaces reach their listening services and administrative ports.

### Threat.DIRECTORY-SERVICE.Directory.7

Untrusted IAM principal, that has been granted access to my AWS Directory Service directory through directory sharing, can use my directory.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6)

**Frameworks:** MITRE ATT&CK [T1199](https://attack.mitre.org/techniques/T1199/)

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): Directory sharing on your AWS Directory Service directory, a feature of AWS Managed Microsoft AD, can grant domain-join access to principals outside your organization by naming their AWS accounts. After accepting the share where required, those principals can call `CreateComputer` to add computer accounts to your AWS Managed Microsoft AD domain. The share can also let them join their Amazon RDS DB instances and Amazon FSx file systems to your domain.

**Data perimeter:** `ShareDirectory` allows you to share a directory with another account.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:AcceptSharedDirectory` | *(any parameter)* |
| `directory-service:CreateComputer` | `$.ComputerName`, `$.OrganizationalUnitDistinguishedName`, `$.Password` |

### Threat.DIRECTORY-SERVICE.Directory.8

IAM principal, with IAM permissions to use an AWS Directory Service directory, can interact with the directory without a record of their activities being persisted by log forwarding.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1)

**Protocols:** `Kerberos`, `LDAP`, `LDAPS`, `SMB`, `MS-RPC`

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When AWS Managed Microsoft AD log forwarding is not configured on your directory, no domain controller security logs are written by log forwarding to Amazon CloudWatch Logs. An IAM principal with permissions to use the directory can interact with the directory, leaving no record of those interactions persisted by log forwarding.

### Threat.DIRECTORY-SERVICE.Directory.9

Threat actor, with knowledge of an AWS Directory Service directory that has been configured to use password-only Active Directory authentication over LDAP, Kerberos, or NTLM for the administrators who manage its users and groups, can take advantage of the weak authentication mechanism to access the directory.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.4](#mitigationdirectory-servicedirectory4)

**Frameworks:** MITRE ATT&CK [T1078](https://attack.mitre.org/techniques/T1078/), [T1078.001](https://attack.mitre.org/techniques/T1078/001/)

**Protocols:** `LDAP`, `Kerberos`, `NTLM`, `SMB`, `HTTPS`

**Scoping** (for [Weak authentication problem](../potential-threats.md#weak-authentication-problem)): Your AWS Directory Service directory accepts password-only Active Directory authentication over LDAP, Kerberos, or NTLM from the administrators who manage its users and groups. A threat actor with network reach to your directory's domain controllers can authenticate as such an administrator with only a password over these protocols and access the directory.

### Threat.DIRECTORY-SERVICE.Directory.10

Threat actor, with permissions to configure AWS network-inspection resources that target the network interfaces used by the AWS Directory Service directory in a VPC, or to redirect traffic to or from those interfaces through an inspection appliance they control, can capture network traffic at the network interfaces used by the directory or at the redirected path, and read data in transit that has not been encrypted.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Credential Theft](../threat-impacts.md#credential-theft), [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7)

**Frameworks:** MITRE ATT&CK [T1040](https://attack.mitre.org/techniques/T1040/)

**Scoping** (for [Network traffic interception through AWS network-inspection features](../potential-threats.md#network-traffic-interception-through-aws-network-inspection-features)): Your directory's traffic in your VPC flows only through the directory network interfaces that AWS Directory Service creates in two of your subnets. Each directory network interface is a customer-visible elastic network interface that can be named as a flow log or route target.

**Request parameters**

| Operation | Parameters |
|---|---|
| `ec2:CreateFlowLogs` | `$.DeliverCrossAccountRole`, `$.LogDestination`, `$.ResourceId[*]`, `$.ResourceType` |
| `ec2:CreateRoute` | `$.VpcEndpointId`, `$.destinationCidrBlock`, `$.networkInterfaceId` |
| `ec2:CreateTransitGatewayRoute` | `$.DestinationCidrBlock`, `$.TransitGatewayAttachmentId` |
| `ec2:ModifyTransitGatewayVpcAttachment` | `$.Options.ApplianceModeSupport` |
| `ec2:ReplaceRoute` | `$.VpcEndpointId`, `$.destinationCidrBlock`, `$.networkInterfaceId` |
| `network-firewall:UpdateLoggingConfiguration` | `$.LoggingConfiguration.LogDestinationConfigs[*].LogDestination{key}`, `$.LoggingConfiguration.LogDestinationConfigs[*].LogType` |

### Threat.DIRECTORY-SERVICE.Directory.11

IAM principal, with IAM permissions to modify an AWS Directory Service directory's log subscription, can disable domain controller security log forwarding for the log subscription.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your AWS Directory Service directory's log subscription can call `DeleteLogSubscription` to delete the subscription. Deleting it stops the domain controller security logs you opted to forward from reaching CloudWatch Logs while directory authentication and account changes continue.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:DeleteLogSubscription` | *(any parameter)* |

### Threat.DIRECTORY-SERVICE.Directory.12

Threat actor, with control of an AWS Directory Service directory configured with overly permissive outbound security group rules, can use the directory to interact with ungoverned network destinations.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1556.006](https://attack.mitre.org/techniques/T1556/006/), [T1556.007](https://attack.mitre.org/techniques/T1556/007/)

**Scoping** (for [Data exfiltration through overly-permissive outbound security group rules](../potential-threats.md#data-exfiltration-through-overly-permissive-outbound-security-group-rules)): The outbound rules of the security group that AWS Directory Service attaches to your directory's domain controller or AD Connector network interfaces in your VPC govern the connections those interfaces open. Where those rules permit an unrestricted destination range, a threat actor controlling the directory can use it to interact with ungoverned network destinations.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:CreateConditionalForwarder` | `$.DnsIpAddrs[*]`, `$.DnsIpv6Addrs[*]`, `$.RemoteDomainName` |
| `directory-service:EnableRadius` | `$.RadiusSettings.RadiusPort`, `$.RadiusSettings.RadiusServersIpv6[*]`, `$.RadiusSettings.RadiusServers[*]` |
| `directory-service:UpdateConditionalForwarder` | `$.DnsIpAddrs[*]`, `$.DnsIpv6Addrs[*]` |
| `directory-service:UpdateDirectorySetup` | `$.NetworkUpdateSettings.CustomerDnsIpsV6[*]` |
| `directory-service:UpdateRadius` | `$.RadiusSettings.RadiusPort`, `$.RadiusSettings.RadiusServersIpv6[*]`, `$.RadiusSettings.RadiusServers[*]` |

### Threat.DIRECTORY-SERVICE.Directory.13

Threat actor, with network adjacency to the connection path between clients and an AWS Directory Service directory that has not been configured to encrypt data in transit, can capture directory network traffic and read data in transit that has not been encrypted.

**Impacts:** [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery), [Data Collection](../threat-impacts.md#data-collection)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7)

**Frameworks:** MITRE ATT&CK [T1040](https://attack.mitre.org/techniques/T1040/)

**Protocols:** `LDAP`, `SMB`

**Scoping** (for [Data in transit interception through unencrypted client connection](../potential-threats.md#data-in-transit-interception-through-unencrypted-client-connection)): Clients and AWS applications send LDAP requests on port 389 to your AWS Directory Service directory or through it to your self-managed Active Directory. A network-adjacent threat actor can capture unencrypted LDAP traffic and read the content of the requests and responses it carries.

### Threat.DIRECTORY-SERVICE.Directory.14

Threat actor, who can control the outbound connections of an AWS Directory Service directory that is attached to a subnet with a route to an internet gateway, can send the directory's outbound traffic directly to the public internet instead of through a governed network egress path.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Uncontrolled internet egress through public-subnet routing](../potential-threats.md#uncontrolled-internet-egress-through-public-subnet-routing)): Your directory is placed, with the network interfaces that carry its connections to the DNS servers you set through `$.DnsIpv6Addrs[*]` and, for AWS Managed Microsoft AD and AD Connector, to the RADIUS servers you set through `$.RadiusSettings.RadiusServersIpv6[*]`, in the subnets you specify. Where those subnets route to an internet gateway, your directory's connections can reach the public internet directly when those interfaces have a public IP address.

**Request parameters**

| Operation | Parameters |
|---|---|
| `directory-service:CreateConditionalForwarder` | `$.DnsIpv6Addrs[*]` |
| `directory-service:EnableRadius` | `$.RadiusSettings.RadiusServersIpv6[*]` |
| `directory-service:UpdateConditionalForwarder` | `$.DnsIpv6Addrs[*]` |
| `directory-service:UpdateRadius` | `$.RadiusSettings.RadiusServersIpv6[*]` |

### Threat.DIRECTORY-SERVICE.Directory.15

Threat actor, with access to an AWS Directory Service directory, can submit a volume of requests that exceeds the capacity of the directory or the network it is connected to.

**Impacts:** [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service), [Network Denial of Service](../threat-impacts.md#network-denial-of-service)

**Mitigations:** [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2)

**Frameworks:** MITRE ATT&CK [T1498.001](https://attack.mitre.org/techniques/T1498/001/), [T1499.002](https://attack.mitre.org/techniques/T1499/002/), [T1499.003](https://attack.mitre.org/techniques/T1499/003/)

**Protocols:** `LDAP`, `LDAPS`, `Kerberos`, `DNS`, `SMB`, `MS-RPC`

**Scoping** (for [System capacity exhaustion](../potential-threats.md#system-capacity-exhaustion)): For AWS Managed Microsoft AD and Simple AD, each domain controller of your AWS Directory Service directory receives LDAP, Kerberos, and DNS requests through a network interface in your subnet and has finite capacity. A threat actor who can reach it can send request volume that exhausts that capacity or the network it connects to.

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.DIRECTORY-SERVICE.1

AWS Directory Service service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.DIRECTORY-SERVICE.2](#threatdirectory-service2)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.1](#implementationdirectory-service1), [Implementation.DIRECTORY-SERVICE.2](#implementationdirectory-service2)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): AWS Directory Service API calls from your VPCs can target directories in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf helps enforce the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.DIRECTORY-SERVICE.2

AWS Directory Service service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.DIRECTORY-SERVICE.1](#threatdirectory-service1)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.3](#implementationdirectory-service3), [Implementation.DIRECTORY-SERVICE.4](#implementationdirectory-service4)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): AWS Directory Service API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.DIRECTORY-SERVICE.AdAssessment.1

An AWS Directory Service AD assessment should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.DIRECTORY-SERVICE.AdAssessment.1](#threatdirectory-serviceadassessment1)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.AdAssessment.1](#implementationdirectory-serviceadassessment1), [Implementation.DIRECTORY-SERVICE.AdAssessment.2](#implementationdirectory-serviceadassessment2)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): For a pre-join AD assessment, you can supply a security group through `$.AssessmentConfiguration.SecurityGroupIds[*]` instead of the group AWS attaches by default to the assessment's network interfaces in your VPC subnets. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your AD assessment.

**Configure via**

| Operation | Parameters |
|---|---|
| `directory-service:StartADAssessment` | `$.AssessmentConfiguration.SecurityGroupIds[*]` |

**Verify via**

| Operation | Parameters |
|---|---|
| `directory-service:DescribeADAssessment` | `$.AssessmentId` |

### Mitigation.DIRECTORY-SERVICE.Directory.1

An AWS Directory Service directory should be configured to send domain controller security logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.DIRECTORY-SERVICE.Directory.8](#threatdirectory-servicedirectory8), [Threat.DIRECTORY-SERVICE.Directory.11](#threatdirectory-servicedirectory11)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.Directory.1](#implementationdirectory-servicedirectory1), [Implementation.DIRECTORY-SERVICE.Directory.2](#implementationdirectory-servicedirectory2)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): For AWS Managed Microsoft AD, your directory records Windows security audit events in domain controller security logs, and its log subscription controls their delivery. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `directory-service:CreateLogSubscription` | `$.LogGroupName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `directory-service:ListLogSubscriptions` | `$.DirectoryId` |

### Mitigation.DIRECTORY-SERVICE.Directory.2

An AWS Directory Service directory should be placed only in private subnets

**Goal:** [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)

**Addresses:** [Threat.DIRECTORY-SERVICE.Directory.14](#threatdirectory-servicedirectory14), [Threat.DIRECTORY-SERVICE.Directory.15](#threatdirectory-servicedirectory15)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.Directory.3](#implementationdirectory-servicedirectory3), [Implementation.DIRECTORY-SERVICE.Directory.4](#implementationdirectory-servicedirectory4), [Implementation.DIRECTORY-SERVICE.Directory.5](#implementationdirectory-servicedirectory5)

**Scoping** (for [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement)): The request parameters `$.VpcSettings.SubnetIds[*]` on `CreateMicrosoftAD` and `CreateDirectory`, `$.ConnectSettings.SubnetIds[*]` on `ConnectDirectory`, and `$.VPCSettings.SubnetIds[*]` on `AddRegion` select the subnets where AWS Directory Service creates the elastic network interfaces of your directory's domain controllers or AD Connector servers. Private subnet placement helps prevent direct internet routing to your directory's network interfaces, reducing their network exposure.

**Configure via**

| Operation | Parameters |
|---|---|
| `directory-service:AddRegion` | `$.VPCSettings.SubnetIds[*]` |
| `directory-service:ConnectDirectory` | `$.ConnectSettings.SubnetIds[*]`, `$.NetworkType` |
| `directory-service:CreateDirectory` | `$.NetworkType`, `$.VpcSettings.SubnetIds[*]` |
| `directory-service:CreateMicrosoftAD` | `$.NetworkType`, `$.VpcSettings.SubnetIds[*]` |
| `directory-service:UpdateDirectorySetup` | `$.NetworkUpdateSettings.NetworkType` |

**Verify via**

| Operation | Parameters |
|---|---|
| `directory-service:DescribeDirectories` | `$.DirectoryIds[*]` |
| `directory-service:DescribeDomainControllers` | `$.DirectoryId` |
| `directory-service:DescribeRegions` | `$.DirectoryId` |

### Mitigation.DIRECTORY-SERVICE.Directory.3

IAM principals should be restricted to accessing only trusted AWS Directory Service directory resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.DIRECTORY-SERVICE.Directory.4](#threatdirectory-servicedirectory4)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.Directory.6](#implementationdirectory-servicedirectory6), [Implementation.DIRECTORY-SERVICE.Directory.7](#implementationdirectory-servicedirectory7), [Implementation.DIRECTORY-SERVICE.Directory.8](#implementationdirectory-servicedirectory8)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): A directory share on an AWS Managed Microsoft AD directory in another account can grant your principals use of that directory from your account. With the `HANDSHAKE` share method, the shared directory becomes usable in your account only after one of your principals calls `AcceptSharedDirectory`. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.DIRECTORY-SERVICE.Directory.4

An AWS Directory Service directory should use AWS Directory Service Data integrated with AWS IAM

**Goal:** [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)

**Addresses:** [Threat.DIRECTORY-SERVICE.Directory.9](#threatdirectory-servicedirectory9)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.Directory.9](#implementationdirectory-servicedirectory9)

**Scoping** (for [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)): Your AWS Managed Microsoft AD directory authenticates administrators who manage its users and groups with Active Directory credentials, such as the Admin account password. AWS Directory Service also supports AWS Directory Service Data integrated with AWS IAM for these administrators.

**Configure via**

| Operation | Parameters |
|---|---|
| `directory-service:EnableDirectoryDataAccess` | `$.DirectoryId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `directory-service:DescribeDirectoryDataAccess` | `$.DirectoryId` |

### Mitigation.DIRECTORY-SERVICE.Directory.5

An AWS Directory Service directory should be replicated to at least one other AWS Region

**Goal:** [Cross-Region Replication](../mitigation-goals.md#cross-region-replication)

**Addresses:** [Threat.DIRECTORY-SERVICE.Directory.1](#threatdirectory-servicedirectory1), [Threat.DIRECTORY-SERVICE.Directory.2](#threatdirectory-servicedirectory2)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.Directory.10](#implementationdirectory-servicedirectory10)

**Scoping** (for [Cross-Region Replication](../mitigation-goals.md#cross-region-replication)): Multi-Region replication, available only for the Enterprise Edition of AWS Managed Microsoft AD, copies your directory data to domain controllers in an additional AWS Region. Automated replication of that data to a different AWS Region supports multi-Region resiliency.

**Configure via**

| Operation | Parameters |
|---|---|
| `directory-service:AddRegion` | `$.RegionName` |

**Verify via**

| Operation | Parameters |
|---|---|
| `directory-service:DescribeDirectories` | `$.DirectoryIds[*]` |
| `directory-service:DescribeRegions` | `$.DirectoryId` |

### Mitigation.DIRECTORY-SERVICE.Directory.6

An AWS Directory Service directory should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.DIRECTORY-SERVICE.Directory.7](#threatdirectory-servicedirectory7)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.Directory.11](#implementationdirectory-servicedirectory11), [Implementation.DIRECTORY-SERVICE.Directory.12](#implementationdirectory-servicedirectory12), [Implementation.DIRECTORY-SERVICE.Directory.13](#implementationdirectory-servicedirectory13)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): For AWS Managed Microsoft AD, an AWS Directory Service directory supports directory sharing that specifies which AWS accounts can access it. The identity perimeter helps restrict access to your directories to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `directory-service:ShareDirectory` | `$.ShareMethod`, `$.ShareTarget.Id` |
| `directory-service:UnshareDirectory` | `$.UnshareTarget.Id` |

**Verify via**

| Operation | Parameters |
|---|---|
| `directory-service:DescribeSharedDirectories` | `$.OwnerDirectoryId` |

### Mitigation.DIRECTORY-SERVICE.Directory.7

An AWS Directory Service directory should use client-side LDAPS to require encryption of data in transit

**Goal:** [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature)

**Addresses:** [Threat.DIRECTORY-SERVICE.Directory.10](#threatdirectory-servicedirectory10), [Threat.DIRECTORY-SERVICE.Directory.13](#threatdirectory-servicedirectory13)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.Directory.14](#implementationdirectory-servicedirectory14), [Implementation.DIRECTORY-SERVICE.Directory.15](#implementationdirectory-servicedirectory15)

**Scoping** (for [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature)): For AWS Managed Microsoft AD and AD Connector, turning on client-side LDAPS for your AWS Directory Service directory by calling `EnableLDAPS` moves LDAP traffic between AWS applications and your self-managed Active Directory from port 389 to SSL/TLS on TCP port 636. Choosing client-side LDAPS helps protect your identity data in transit, because AWS application LDAP traffic then has no fallback to port 389.

**Configure via**

| Operation | Parameters |
|---|---|
| `directory-service:EnableLDAPS` | `$.Type` |
| `directory-service:UpdateSettings` | `$.Settings[*].Name`, `$.Settings[*].Value` |

**Verify via**

| Operation | Parameters |
|---|---|
| `directory-service:DescribeLDAPSSettings` | `$.DirectoryId` |
| `directory-service:DescribeSettings` | `$.DirectoryId` |

### Mitigation.DIRECTORY-SERVICE.Directory.8

An AWS Directory Service directory should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.DIRECTORY-SERVICE.Directory.3](#threatdirectory-servicedirectory3)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.Directory.16](#implementationdirectory-servicedirectory16), [Implementation.DIRECTORY-SERVICE.Directory.17](#implementationdirectory-servicedirectory17), [Implementation.DIRECTORY-SERVICE.Directory.18](#implementationdirectory-servicedirectory18)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your directory with `$.Tags[*].Key`, the tag keys of a list of key-value pairs, when you call `CreateMicrosoftAD`, `CreateDirectory`, `ConnectDirectory` or `CreateHybridAD`, or later through `AddTagsToResource`. Owner and purpose tags help track ownership and the business function each directory supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `directory-service:AddTagsToResource` | `$.Tags[*].Key` |
| `directory-service:ConnectDirectory` | `$.Tags[*].Key` |
| `directory-service:CreateDirectory` | `$.Tags[*].Key` |
| `directory-service:CreateHybridAD` | `$.Tags[*].Key` |
| `directory-service:CreateMicrosoftAD` | `$.Tags[*].Key` |

**Verify via**

| Operation | Parameters |
|---|---|
| `directory-service:ListTagsForResource` | `$.ResourceId` |

### Mitigation.DIRECTORY-SERVICE.Directory.9

An AWS Directory Service directory should be associated only with security groups whose inbound and outbound rules restrict traffic to only the required sources, destinations, protocols, and ports

**Goal:** [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)

**Addresses:** [Threat.DIRECTORY-SERVICE.Directory.5](#threatdirectory-servicedirectory5), [Threat.DIRECTORY-SERVICE.Directory.6](#threatdirectory-servicedirectory6), [Threat.DIRECTORY-SERVICE.Directory.12](#threatdirectory-servicedirectory12)

**Implemented by:** [Implementation.DIRECTORY-SERVICE.Directory.19](#implementationdirectory-servicedirectory19), [Implementation.DIRECTORY-SERVICE.Directory.20](#implementationdirectory-servicedirectory20)

**Scoping** (for [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access)): AWS Directory Service creates a directory security group in your VPC and attaches it to the ETH1 elastic network interfaces of your domain controllers or AD Connector. Restricting the inbound and outbound rules to the required sources, destinations, protocols, and ports helps reduce the network exposure of your directory.

**Configure via**

| Operation | Parameters |
|---|---|
| `directory-service:AddIpRoutes` | `$.UpdateSecurityGroupForDirectoryControllers` |

**Verify via**

| Operation | Parameters |
|---|---|
| `directory-service:DescribeDirectories` | `$.DirectoryIds[*]` |

---

## Implementations

### Implementation.DIRECTORY-SERVICE.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1)): This implementation guidance recommends using your VPC endpoint policy to govern AWS Directory Service API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to AWS Directory Service resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.DIRECTORY-SERVICE.2

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `directory-service:CreateComputer`
- `directory-service:RegisterCertificate`
- `directory-service:StartSchemaExtension`

**Implements:** [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1)): This implementation guidance recommends recording AWS Directory Service API calls made through your VPC endpoints, which are logged with an `eventSource` of `ds.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, helping you detect attempts to reach untrusted resources.

### Implementation.DIRECTORY-SERVICE.3

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.DIRECTORY-SERVICE.2](#mitigationdirectory-service2)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.2](#mitigationdirectory-service2)): This implementation guidance recommends governing AWS Directory Service API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making AWS Directory Service API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.DIRECTORY-SERVICE.4

*CloudTrail network activity event — Detective*

Monitors the API calls below in CloudTrail.

- `directory-service:CreateComputer`
- `directory-service:StartSchemaExtension`

**Implements:** [Mitigation.DIRECTORY-SERVICE.2](#mitigationdirectory-service2)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.2](#mitigationdirectory-service2)): This implementation guidance recommends recording AWS Directory Service API calls made through your VPC endpoints, which are logged with an `eventSource` of `ds.amazonaws.com`. Each event shows the account and principal that made the call, in `userIdentity`, and which operation they called, helping you detect calls made by untrusted identities. A call that violates your VPC endpoint policy carries an `errorCode` of `VpceAccessDenied`, which you can filter on.

### Implementation.DIRECTORY-SERVICE.AdAssessment.1

*Guidance — Directive*

Configure the security group for your AD assessment following least-privilege best practices. When you call `StartADAssessment`, you can supply your own security group in `$.AssessmentConfiguration.SecurityGroupIds[*]`. The group is attached to the network interfaces that the assessment creates in your VPC subnets. If you don't supply one, AWS creates a security group for you. Supplying your own group lets you define and review its rules.

Restrict both inbound and outbound rules to only the required sources and destinations (IP address ranges, referenced security groups, or prefix lists), protocols, and ports. For an AD assessment, allow only your VPC CIDR ranges and the address ranges of your self-managed domain controllers. Limit ports to the Active Directory ports that hybrid directories require between your VPC subnets and your domain controllers. Examples include TCP/UDP 53 for DNS, TCP/UDP 88 for Kerberos, and TCP/UDP 389 for LDAP. Don't permit unrestricted access from or to any IP address (0.0.0.0/0 or ::/0), particularly on administrative or sensitive ports. Your domain controllers might run on Amazon EC2 instances in a security group. In that case, reference that security group instead of their address ranges. The rule then follows the peers' network interfaces rather than addresses that can change.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations. Scope each policy by account, organizational unit (OU), or tag. A common security group policy applies a baseline group. A content audit security group policy audits inbound and outbound rules against an allow list or a block list. It flags noncompliant groups in a central dashboard, sends notifications, and can automatically remediate them. A usage audit security group policy removes unused or redundant groups. Firewall Manager doesn't update security groups on requester-managed network interfaces. Confirm whether the assessment's network interfaces are requester-managed before you rely on a common policy for them.

To verify unintended access that your security groups permit, use Amazon VPC Network Access Analyzer. Define a Network Access Scope for the access you consider unintended. For example, match any path that reaches administrative ports 22 or 3389 from an unrestricted address. Create the scope with `CreateNetworkInsightsAccessScope`, run an analysis with `StartNetworkInsightsAccessScopeAnalysis`, and review the findings. Network Access Analyzer reasons about the security group together with the route table, network ACL, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.DIRECTORY-SERVICE.AdAssessment.1](#mitigationdirectory-serviceadassessment1)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.AdAssessment.1](#mitigationdirectory-serviceadassessment1)): This implementation guidance recommends restricting the inbound and outbound rules on the security groups in `$.AssessmentConfiguration.SecurityGroupIds[*]` to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of the network interfaces that your AD assessment creates.

### Implementation.DIRECTORY-SERVICE.AdAssessment.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:ListADAssessments`; check `$.Assessments[*].AssessmentId`
2. Call `directory-service:DescribeADAssessment` with `$.AssessmentId`; check `$.Assessment.SecurityGroupIds[*]`
3. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions`, `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
4. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.DIRECTORY-SERVICE.AdAssessment.1](#mitigationdirectory-serviceadassessment1)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.AdAssessment.1](#mitigationdirectory-serviceadassessment1)): This implementation guidance recommends resolving the security groups recorded at `$.Assessment.SecurityGroupIds[*]` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your AD assessment network interfaces with broader network exposure than they need.

### Implementation.DIRECTORY-SERVICE.Directory.1

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`
- `directory-service:CreateLogSubscription` — `$.LogGroupName`
- `directory-service:CreateMicrosoftAD`
- `directory-service:DeleteDirectory`
- `directory-service:DeleteLogSubscription` — `$.DirectoryId`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1)): This implementation guidance recommends recording `CreateLogSubscription` with `$.LogGroupName`, the log group receiving forwarded logs, and `DeleteLogSubscription` with `$.DirectoryId`, the directory whose subscription is deleted. Recording these calls alongside `DeleteDirectory` and the CloudWatch Logs `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` calls on that log group helps you detect changes that disable or weaken domain controller security logging or erase its log records. Recording `CreateMicrosoftAD` as well lets you detect an AWS Managed Microsoft AD directory created without this logging.

### Implementation.DIRECTORY-SERVICE.Directory.2

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:DescribeDirectories`; check `$.DirectoryDescriptions[*].DirectoryId`, `$.DirectoryDescriptions[*].Type`
2. Call `directory-service:ListLogSubscriptions` with `$.DirectoryId`; check `$.LogSubscriptions[*].LogGroupName`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1)): This implementation guidance recommends reading `$.LogSubscriptions[*].LogGroupName`, the log group that receives forwarded security logs, from `ListLogSubscriptions` for each AWS Managed Microsoft AD directory that `DescribeDirectories` returns. Flagging directories with no active log subscription in the evaluated Region helps you detect gaps in domain controller security event logging to CloudWatch Logs. It does not flag a CloudWatch Logs resource-based policy that no longer grants write access, which stops security event delivery while your log subscriptions remain configured.

### Implementation.DIRECTORY-SERVICE.Directory.3

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::DirectoryService::MicrosoftAD`: `$.VpcSettings.SubnetIds[*]`, `$.VpcSettings.VpcId`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2)): This implementation guidance recommends validating `$.VpcSettings.SubnetIds[*]`, the subnets for your directory's domain controllers, by resolving each subnet's route table for a default route to an internet gateway before provisioning. Subnets carrying that route fail validation, which helps prevent a directory's domain controllers from being provisioned in a public subnet.

### Implementation.DIRECTORY-SERVICE.Directory.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::DirectoryService::SimpleAD`: `$.VpcSettings.SubnetIds[*]`, `$.VpcSettings.VpcId`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2)): This implementation guidance recommends validating `$.VpcSettings.SubnetIds[*]`, the subnets for your directory's domain controllers, by resolving each subnet's route table for a default route to an internet gateway before provisioning. Subnets carrying that route fail validation, which helps prevent a Simple AD directory's domain controllers from being provisioned in a public subnet.

### Implementation.DIRECTORY-SERVICE.Directory.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:DescribeDirectories`; check `$.DirectoryDescriptions[*].DirectoryId`, `$.DirectoryDescriptions[*].Type`, `$.DirectoryDescriptions[*].NetworkType`, `$.DirectoryDescriptions[*].VpcSettings.SubnetIds[*]`, `$.DirectoryDescriptions[*].VpcSettings.VpcId`, `$.DirectoryDescriptions[*].ConnectSettings.SubnetIds[*]`, `$.DirectoryDescriptions[*].ConnectSettings.VpcId`, `$.DirectoryDescriptions[*].RegionsInfo.AdditionalRegions[*]`
2. Call `directory-service:DescribeRegions` with `$.DirectoryId`; check `$.RegionsDescription[*].RegionName`, `$.RegionsDescription[*].VpcSettings.SubnetIds[*]`, `$.RegionsDescription[*].VpcSettings.VpcId`
3. Call `ec2:DescribeRouteTables` with `$.Filter`; check `$.routeTableSet[*].routeSet[*].gatewayId`, `$.routeTableSet[*].routeSet[*].destinationCidrBlock` = `0.0.0.0/0`, `$.routeTableSet[*].routeSet[*].destinationIpv6CidrBlock` = `::/0`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2)): This implementation guidance recommends reading `$.DirectoryDescriptions[*].VpcSettings.SubnetIds[*]` or `$.DirectoryDescriptions[*].ConnectSettings.SubnetIds[*]`, the subnets holding the directory's network interfaces, then resolving each subnet's route table. Flagging a directory with a subnet whose default route targets an internet gateway, read at `$.routeTableSet[*].routeSet[*].gatewayId`, helps you detect placement in a public subnet.

### Implementation.DIRECTORY-SERVICE.Directory.6

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `directory-service:AcceptSharedDirectory` — `$.SharedDirectoryId`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3)): This implementation guidance recommends flagging `AcceptSharedDirectory` management events and reviewing `$.SharedDirectoryId`, the identifier of the shared directory in your account. A directory that an account outside your organization shares with you requires your account to accept the sharing request. Flagging these calls helps you detect when your identities accept a directory that is not a trusted resource.

**Data perimeter:** To complement your resource perimeter, where your identities can access only trusted resources, you can monitor `AcceptSharedDirectory` calls through CloudTrail management events. Review the `$.SharedDirectoryId` request parameter to identify each shared directory that your identities accept. When an accepted directory is not a trusted resource, remediate with the responsive controls of your choice.
- [AcceptSharedDirectory SharedDirectoryId request parameter](https://docs.aws.amazon.com/directoryservice/latest/devguide/API_AcceptSharedDirectory.html#DirectoryService-AcceptSharedDirectory-request-SharedDirectoryId)
- [AWS Directory Service AcceptSharedDirectory API reference](https://docs.aws.amazon.com/directoryservice/latest/devguide/API_AcceptSharedDirectory.html)

### Implementation.DIRECTORY-SERVICE.Directory.7

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:DescribeDirectories`; check `$.DirectoryDescriptions[*].Type`, `$.DirectoryDescriptions[*].OwnerDirectoryDescription.AccountId`, `$.DirectoryDescriptions[*].ShareStatus`, `$.DirectoryDescriptions[*].ShareMethod`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3)): This implementation guidance recommends reading `$.DirectoryDescriptions[*].OwnerDirectoryDescription.AccountId`, the owner account of each directory shared with your account, and comparing it with your organization's accounts. Flagging a shared directory whose owner account is outside your organization helps you detect a directory that is not a trusted resource.

**Data perimeter:** To complement your resource perimeter, where your identities can access only trusted resources, you can monitor the AWS Managed Microsoft AD directories shared with your accounts. Review `$.DirectoryDescriptions[*].OwnerDirectoryDescription.AccountId` in the `DescribeDirectories` response to identify the account that owns each shared directory. When the owner account is not trusted, remediate with the responsive controls of your choice.
- [DescribeDirectories API reference](https://docs.aws.amazon.com/directoryservice/latest/devguide/API_DescribeDirectories.html)
- [DirectoryDescription data type](https://docs.aws.amazon.com/directoryservice/latest/devguide/API_DirectoryDescription.html)
- [OwnerDirectoryDescription data type](https://docs.aws.amazon.com/directoryservice/latest/devguide/API_OwnerDirectoryDescription.html)

### Implementation.DIRECTORY-SERVICE.Directory.8

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ds:AcceptSharedDirectory` | `*` | `aws:PrincipalTag/dp:exclude:resource` |

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:resource` condition key in a service control policy (SCP) to govern the `ds:AcceptSharedDirectory` action. As a result, IAM principals without this exemption tag are restricted from accepting directories shared by other accounts, including accounts outside your organization.

**Data perimeter:** Primary data perimeter controls do not cover accepting a directory sharing request, because `ds:AcceptSharedDirectory` does not support the `aws:ResourceOrgID` condition key. Restricting this action to select principals in a service control policy (SCP) helps limit who can accept directories owned by other accounts.
- [AcceptSharedDirectory API reference](https://docs.aws.amazon.com/directoryservice/latest/devguide/API_AcceptSharedDirectory.html)
- [Data perimeter governance SCP example](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json)
- [Actions not supported by primary data perimeter controls](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#sidprotectactionsnotsupportedbyprimarydpcontrols)

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.DIRECTORY-SERVICE.Directory.9

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:DescribeDirectories`; check `$.DirectoryDescriptions[*].DirectoryId`, `$.DirectoryDescriptions[*].Type`, `$.DirectoryDescriptions[*].RegionsInfo.PrimaryRegion`
2. Call `directory-service:DescribeDirectoryDataAccess` with `$.DirectoryId`; check `$.DataAccessStatus`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.4](#mitigationdirectory-servicedirectory4)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.4](#mitigationdirectory-servicedirectory4)): This implementation guidance recommends flagging an AWS Managed Microsoft AD directory whose `$.DataAccessStatus`, the status of its Directory Service Data access, is not `Enabled`. Flagging these directories helps you detect where administrators manage users and groups with Active Directory credentials rather than IAM permissions that include `ds:AccessDSData`.

### Implementation.DIRECTORY-SERVICE.Directory.10

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:DescribeDirectories`; check `$.DirectoryDescriptions[*].DirectoryId`, `$.DirectoryDescriptions[*].Type`, `$.DirectoryDescriptions[*].Edition`, `$.DirectoryDescriptions[*].RegionsInfo.PrimaryRegion`, `$.DirectoryDescriptions[*].RegionsInfo.AdditionalRegions[*]`
2. Call `directory-service:DescribeRegions` with `$.DirectoryId`; check `$.RegionsDescription[*].RegionName`, `$.RegionsDescription[*].RegionType`, `$.RegionsDescription[*].Status`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5)): This implementation guidance recommends flagging an Enterprise Edition AWS Managed Microsoft AD directory whose `$.DirectoryDescriptions[*].RegionsInfo.AdditionalRegions[*]`, the Regions where the directory has been replicated, names no AWS Region other than `$.DirectoryDescriptions[*].RegionsInfo.PrimaryRegion`, the Region where you originally created the directory. The check also reads `$.RegionsDescription[*].Status`, the status of the replication process in each Region, so a replicated Region that has stopped replicating is reported instead of counting toward your multi-Region resiliency. Flagging those Enterprise Edition AWS Managed Microsoft AD directories helps address the mitigation by surfacing data that has no replica in another AWS Region.

### Implementation.DIRECTORY-SERVICE.Directory.11

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `directory-service:ShareDirectory` — `$.ShareTarget.Id`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6)): This implementation guidance recommends monitoring CloudTrail management events for `ShareDirectory` calls on your AWS Managed Microsoft AD directories. Those events record `$.ShareTarget.Id`, the AWS account that each call shares your directory with. Flagging accounts that are not in your organization helps you detect shares that may let identities outside your organization use your directory.

**Data perimeter:** Use CloudTrail management events to monitor `ShareDirectory` calls in your environment. In each call, review the directory consumer account in `$.ShareTarget.Id`. If necessary, remediate with the responsive controls of your choice.
- [ShareDirectory - AWS Directory Service API Reference](https://docs.aws.amazon.com/directoryservice/latest/devguide/API_ShareDirectory.html)
- [ShareTarget data type - AWS Directory Service API Reference](https://docs.aws.amazon.com/directoryservice/latest/devguide/API_ShareTarget.html)

### Implementation.DIRECTORY-SERVICE.Directory.12

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:DescribeDirectories`; check `$.DirectoryDescriptions[*].DirectoryId`, `$.DirectoryDescriptions[*].Type`
2. Call `directory-service:DescribeSharedDirectories` with `$.OwnerDirectoryId`; check `$.SharedDirectories[*].SharedAccountId`, `$.SharedDirectories[*].ShareStatus`, `$.SharedDirectories[*].ShareMethod`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6)): This implementation guidance recommends reading `$.SharedDirectories[*].SharedAccountId`, the consumer accounts the directory is shared with, and evaluating it for shares with accounts outside the zone of trust you specify. Flagging those grants helps you detect access to your AWS Directory Service directory that extends beyond trusted identities.

### Implementation.DIRECTORY-SERVICE.Directory.13

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ds:ShareDirectory` | `arn:aws:ds:*:*:directory/*` | `aws:PrincipalTag/dp:exclude:identity` |

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6)): This implementation guidance recommends applying the `aws:PrincipalTag/dp:exclude:identity` condition key in a service control policy (SCP) to govern `ds:ShareDirectory` on your directories. Because AWS Directory Service supports no resource-based policy, sharing is the only way an AWS Managed Microsoft AD directory grants other AWS accounts access. Restricting sharing to IAM principals you designate with that tag helps keep access to your directory within trusted accounts.

**Data perimeter:** AWS Directory Service shares directories through a built-in capability instead of a resource-based policy or an AWS Resource Access Manager (AWS RAM) share. Primary data perimeter controls do not cover this sharing path. Restricting `ds:ShareDirectory` to select principals with the `aws:PrincipalTag/dp:exclude:identity` condition key helps extend your data perimeter to this path.
- [ShareDirectory API reference](https://docs.aws.amazon.com/directoryservice/latest/devguide/API_ShareDirectory.html)
- [Data perimeter governance SCP example](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/data_perimeter_governance_scp.json)
- [PreventExternalResourceShare statement: resources that can be shared across accounts](https://github.com/aws-samples/data-perimeter-policy-examples/tree/main/service_control_policies#sidpreventexternalresourceshare)

### Implementation.DIRECTORY-SERVICE.Directory.14

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:DescribeDirectories`; check `$.DirectoryDescriptions[*].DirectoryId`, `$.DirectoryDescriptions[*].Type`
2. Call `directory-service:DescribeLDAPSSettings` with `$.DirectoryId`, `$.Type`; check `$.LDAPSSettingsInfo[*].LDAPSStatus`
3. Call `directory-service:DescribeSettings` with `$.DirectoryId`; check `$.SettingEntries[*].Name`, `$.SettingEntries[*].AppliedValue`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7)): This implementation guidance recommends reading `$.DirectoryDescriptions[*].Type`, the directory type, to select your AWS Managed Microsoft AD and AD Connector directories, then `$.LDAPSSettingsInfo[*].LDAPSStatus`, their client-side LDAPS status, and, on AWS Managed Microsoft AD, `$.SettingEntries[*].Name`, each directory security setting, with `$.SettingEntries[*].AppliedValue`, its applied value. Flagging directories whose client-side LDAPS status is not `Enabled` or that keep legacy protocols such as `PCT_1_0` and `SSL_3_0` enabled helps you detect LDAP and secure channel traffic that travels to or from your directory without TLS protection.

### Implementation.DIRECTORY-SERVICE.Directory.15

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ds:DisableLDAPS` | `arn:aws:ds:*:*:directory/*` | `aws:PrincipalArn` |

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7)): This implementation guidance recommends restricting `ds:DisableLDAPS` with the `aws:PrincipalArn` condition key in a service control policy (SCP). This condition helps prevent an AWS Directory Service directory from being modified with client-side LDAPS set to `Disabled`.

### Implementation.DIRECTORY-SERVICE.Directory.16

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::DirectoryService::SimpleAD`: `$.Tags[*].Key`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent a Simple AD directory that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.DIRECTORY-SERVICE.Directory.17

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:DescribeDirectories`; check `$.DirectoryDescriptions[*].DirectoryId`
2. Call `directory-service:ListTagsForResource` with `$.ResourceId`; check `$.Tags[*].Key`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8)): This implementation guidance recommends reading `$.Tags[*].Key` on each directory listed through `$.DirectoryDescriptions[*].DirectoryId` and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each directory to an accountable owner and the business function it supports.

### Implementation.DIRECTORY-SERVICE.Directory.18

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `ds:AddTagsToResource` | `arn:aws:ds:*:*:directory/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `ds:ConnectDirectory`, `ds:CreateDirectory`, `ds:CreateHybridAD`, `ds:CreateMicrosoftAD` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `ds:RemoveTagsFromResource` | `arn:aws:ds:*:*:directory/*` | `aws:TagKeys` |

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8)): This implementation guidance recommends restricting `ds:CreateMicrosoftAD`, `ds:CreateDirectory`, `ds:ConnectDirectory`, and `ds:CreateHybridAD` and `ds:AddTagsToResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS Directory Service directory without the owner and purpose tag keys, or removing them through `ds:RemoveTagsFromResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.DIRECTORY-SERVICE.Directory.19

*Guidance — Directive*

Configure your directory's security group following least-privilege best practices. AWS Directory Service creates this group, named `<directory-id>_controllers`, and attaches it to your directory's domain controller or AD Connector network interfaces in your VPC. `DescribeDirectories` reports it as the directory's `SecurityGroupId`. Restrict its inbound and outbound rules to only the required sources and destinations, protocols, and ports. Express sources and destinations as IP address ranges, referenced security groups, or prefix lists. For example, replace broad inbound sources with the subnets, security groups, or prefix lists of the clients that use the directory. Limit outbound rules to the destinations the directory needs, such as your self-managed domain controllers, RADIUS servers, or certificate authority. Where the peer is an AWS resource in a security group, reference that security group instead of its address range. The rule then follows the peer's network interfaces rather than addresses that can change. Do not open additional ports. Change rules carefully, because improper changes can interrupt Active Directory communications. For AWS Managed Microsoft AD, calling `AddIpRoutes` with `UpdateSecurityGroupForDirectoryControllers` set to true adds an outbound rule that allows all traffic to 0.0.0.0/0 when the group has none. Review and restrict the rules again after such a call.

To govern security groups at scale, use AWS Firewall Manager security group policies across your organization in AWS Organizations, scoped by account, organizational unit (OU), or tag. A common policy applies a baseline security group. A content audit policy audits inbound and outbound rules against an allow list or block list. It flags noncompliant groups in a central dashboard, can notify you, and can automatically remediate them. A usage audit policy removes unused or redundant groups. Start audit policies with automatic remediation disabled, and review their effects before you enable it. AWS may modify the directory's security group without notice to address the directory's functional or security needs. Automatic remediation that removes required Active Directory rules can interrupt directory communications.

To verify unintended access permitted by your security groups, use Amazon VPC Network Access Analyzer. Define a Network Access Scope for the access you consider unintended. For example, match any path that reaches your directory's network interfaces on Active Directory ports from address ranges outside your expected networks. Create the scope with `CreateNetworkInsightsAccessScope`, run it with `StartNetworkInsightsAccessScopeAnalysis`, and review the findings. Network Access Analyzer reasons about the security group together with the route table, network ACL, and public IP assignment. This helps you identify unintended network access relative to your security and compliance requirements. The analysis covers IPv4 TCP and UDP paths within the analyzed account and Region.

- [Using content audit security group policies with Firewall Manager](https://docs.aws.amazon.com/waf/latest/developerguide/security-group-policies-audit.html)
- [How to continuously audit and limit security groups with AWS Firewall Manager](https://aws.amazon.com/blogs/security/how-to-continuously-audit-and-limit-security-groups-with-aws-firewall-manager/)
- [What is Network Access Analyzer?](https://docs.aws.amazon.com/vpc/latest/network-access-analyzer/what-is-network-access-analyzer.html)

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9)): This implementation guidance recommends restricting the inbound and outbound rules on your directory's security groups to the required addresses, protocols, and ports. Excluding unrestricted addresses such as 0.0.0.0/0 or ::/0 from those inbound and outbound rules helps reduce the network exposure of your directory.

### Implementation.DIRECTORY-SERVICE.Directory.20

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `directory-service:DescribeDirectories`; check `$.DirectoryDescriptions[*].VpcSettings.SecurityGroupId`, `$.DirectoryDescriptions[*].ConnectSettings.SecurityGroupId`
2. Call `ec2:DescribeSecurityGroups` with `$.GroupId[*]`; check `$.securityGroupInfo[*].ipPermissions[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissions[*].fromPort`, `$.securityGroupInfo[*].ipPermissions[*].toPort`, `$.securityGroupInfo[*].ipPermissions[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissions[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissions[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissions[*].prefixListIds[*].prefixListId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipProtocol` = `-1`, `$.securityGroupInfo[*].ipPermissionsEgress[*].fromPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].toPort`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipRanges[*].cidrIp` = `0.0.0.0/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].ipv6Ranges[*].cidrIpv6` = `::/0`, `$.securityGroupInfo[*].ipPermissionsEgress[*].groups[*].groupId`, `$.securityGroupInfo[*].ipPermissionsEgress[*].prefixListIds[*].prefixListId`
3. Call `ec2:GetManagedPrefixListEntries` with `$.PrefixListId`; check `$.entrySet[*].cidr` = `0.0.0.0/0`, `$.entrySet[*].cidr` = `::/0`

**Implements:** [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9)

**Scoping** (for [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9)): This implementation guidance recommends resolving the security groups recorded at `$.DirectoryDescriptions[*].VpcSettings.SecurityGroupId` or `$.DirectoryDescriptions[*].ConnectSettings.SecurityGroupId` and inspecting their inbound and outbound rules. Flagging rules that admit 0.0.0.0/0 or ::/0 on sensitive ports, broad port ranges, or all protocols helps you detect your directories with broader network exposure than they need.

---

## Appendix

### Resources

#### AdAssessment

*JOB_OR_WORKFLOW*

An AD assessment checks whether a self-managed Microsoft Active Directory domain is ready to be extended to AWS as a hybrid directory. It runs connectivity, configuration, and health tests against two of your domain controllers through AWS Systems Manager.

- 4 operations, 1 threats, 1 mitigations

#### Certificate

*CRYPTOGRAPHIC_MATERIAL*

A certificate is a certificate authority (CA) certificate that you register with an AWS Directory Service directory. The directory uses it as a trusted issuer when validating certificates from your self-managed Active Directory environment.

- 4 operations, 0 threats, 0 mitigations

#### Directory

*IDENTITY*

A directory in AWS Directory Service provides Active Directory capabilities for AWS workloads and applications. It stores or brokers identities for users, groups, and computers, and authenticates them using protocols such as Kerberos and LDAP.

- IAM resource ARN: `arn:${Partition}:ds:${Region}:${Account}:directory/${DirectoryId}`
- CloudFormation: `AWS::DirectoryService::MicrosoftAD`, `AWS::DirectoryService::SimpleAD`
- 60 operations, 15 threats, 9 mitigations

#### SchemaExtension

*JOB_OR_WORKFLOW*

A schema extension adds custom object classes and attributes to the Active Directory schema of an AWS Managed Microsoft AD directory. You supply the changes as an LDIF script, and the service applies them because customers cannot modify the schema directly.

- 3 operations, 0 threats, 0 mitigations

#### Snapshot

*DATA_STORE*

A directory snapshot is a point-in-time copy of the data in an AWS Managed Microsoft AD or Simple AD directory. You use it to return the directory to the state it was in when the snapshot was taken.

- 4 operations, 0 threats, 0 mitigations

#### Trust

*IDENTITY*

A trust links an AWS Managed Microsoft AD directory with another Active Directory domain or forest. The other side can be a self-managed directory, on premises or on Amazon EC2, or another AWS Managed Microsoft AD directory. Users from a trusted domain can then authenticate with their existing credentials and reach resources they are granted in the trusting domain.

- 5 operations, 0 threats, 0 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AcceptSharedDirectory` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6) |
| `AddIpRoutes` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |
| `AddRegion` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5) |
| `AddTagsToResource` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8) |
| `CancelSchemaExtension` | DOCUMENTATION | [SchemaExtension](#schemaextension) |  |
| `ConnectDirectory` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8) |
| `CreateAlias` | DOCUMENTATION | [Directory](#directory) |  |
| `CreateComputer` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1), [Mitigation.DIRECTORY-SERVICE.2](#mitigationdirectory-service2), [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3), [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6) |
| `CreateConditionalForwarder` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |
| `CreateDirectory` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8) |
| `CreateHybridAD` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8) |
| `CreateLogSubscription` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1) |
| `CreateMicrosoftAD` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8) |
| `CreateSnapshot` | DOCUMENTATION, DATA_PERIMETER | [Snapshot](#snapshot) |  |
| `CreateTrust` | DOCUMENTATION | [Trust](#trust) |  |
| `DeleteADAssessment` | DOCUMENTATION | [AdAssessment](#adassessment) |  |
| `DeleteConditionalForwarder` | DOCUMENTATION | [Directory](#directory) |  |
| `DeleteDirectory` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5) |
| `DeleteLogSubscription` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1) |
| `DeleteSnapshot` | DOCUMENTATION | [Snapshot](#snapshot) |  |
| `DeleteTrust` | DOCUMENTATION | [Trust](#trust) |  |
| `DeregisterCertificate` | DOCUMENTATION | [Certificate](#certificate) |  |
| `DeregisterEventTopic` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `DescribeADAssessment` | DOCUMENTATION | [AdAssessment](#adassessment) | [Mitigation.DIRECTORY-SERVICE.AdAssessment.1](#mitigationdirectory-serviceadassessment1) |
| `DescribeCAEnrollmentPolicy` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `DescribeCertificate` | DOCUMENTATION, DATA_PERIMETER | [Certificate](#certificate) |  |
| `DescribeClientAuthenticationSettings` | DOCUMENTATION | [Directory](#directory) |  |
| `DescribeConditionalForwarders` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `DescribeDirectories` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5), [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |
| `DescribeDirectoryDataAccess` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.4](#mitigationdirectory-servicedirectory4) |
| `DescribeDomainControllers` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2) |
| `DescribeEventTopics` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `DescribeHybridADUpdate` | DOCUMENTATION | [Directory](#directory) |  |
| `DescribeLDAPSSettings` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7) |
| `DescribeRegions` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5) |
| `DescribeSettings` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7) |
| `DescribeSharedDirectories` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6) |
| `DescribeSnapshots` | DOCUMENTATION, DATA_PERIMETER | [Snapshot](#snapshot) |  |
| `DescribeTrusts` | DOCUMENTATION, DATA_PERIMETER | [Trust](#trust) |  |
| `DescribeUpdateDirectory` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `DisableCAEnrollmentPolicy` | DOCUMENTATION | [Directory](#directory) |  |
| `DisableClientAuthentication` | DOCUMENTATION | [Directory](#directory) |  |
| `DisableDirectoryDataAccess` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `DisableLDAPS` | DOCUMENTATION | [Directory](#directory) |  |
| `DisableRadius` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `DisableSso` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `EnableCAEnrollmentPolicy` | DOCUMENTATION | [Directory](#directory) |  |
| `EnableClientAuthentication` | DOCUMENTATION | [Directory](#directory) |  |
| `EnableDirectoryDataAccess` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.4](#mitigationdirectory-servicedirectory4) |
| `EnableLDAPS` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7) |
| `EnableRadius` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |
| `EnableSso` | DOCUMENTATION | [Directory](#directory) |  |
| `GetDirectoryLimits` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `GetSnapshotLimits` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `ListADAssessments` | DOCUMENTATION, DATA_PERIMETER | [AdAssessment](#adassessment) |  |
| `ListCertificates` | DOCUMENTATION, DATA_PERIMETER | [Certificate](#certificate) |  |
| `ListIpRoutes` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `ListLogSubscriptions` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1) |
| `ListSchemaExtensions` | DOCUMENTATION, DATA_PERIMETER | [SchemaExtension](#schemaextension) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8) |
| `RegisterCertificate` | DOCUMENTATION | [Certificate](#certificate) | [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1) |
| `RegisterEventTopic` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `RejectSharedDirectory` | DOCUMENTATION | [Directory](#directory) |  |
| `RemoveIpRoutes` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `RemoveRegion` | DOCUMENTATION | [Directory](#directory) |  |
| `RemoveTagsFromResource` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8) |
| `ResetUserPassword` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `RestoreFromSnapshot` | DOCUMENTATION | [Snapshot](#snapshot) |  |
| `ShareDirectory` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6) |
| `StartADAssessment` | DOCUMENTATION | [AdAssessment](#adassessment) | [Mitigation.DIRECTORY-SERVICE.AdAssessment.1](#mitigationdirectory-serviceadassessment1) |
| `StartSchemaExtension` | DOCUMENTATION, DATA_PERIMETER | [SchemaExtension](#schemaextension) | [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1), [Mitigation.DIRECTORY-SERVICE.2](#mitigationdirectory-service2) |
| `UnshareDirectory` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6) |
| `UpdateConditionalForwarder` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |
| `UpdateDirectorySetup` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |
| `UpdateHybridAD` | DOCUMENTATION | [Directory](#directory) |  |
| `UpdateNumberOfDomainControllers` | DOCUMENTATION, DATA_PERIMETER | [Directory](#directory) |  |
| `UpdateRadius` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2), [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |
| `UpdateSettings` | DOCUMENTATION | [Directory](#directory) | [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7) |
| `UpdateTrust` | DOCUMENTATION | [Trust](#trust) |  |
| `VerifyTrust` | DOCUMENTATION | [Trust](#trust) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (11 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | yes | [Mitigation.DIRECTORY-SERVICE.Directory.1](#mitigationdirectory-servicedirectory1) |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | — |  |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | yes | [Mitigation.DIRECTORY-SERVICE.Directory.5](#mitigationdirectory-servicedirectory5) |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | — |  |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | — |  |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | — |  |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | — |  |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | yes | [Mitigation.DIRECTORY-SERVICE.Directory.7](#mitigationdirectory-servicedirectory7) |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | yes | [Mitigation.DIRECTORY-SERVICE.Directory.4](#mitigationdirectory-servicedirectory4) |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.DIRECTORY-SERVICE.2](#mitigationdirectory-service2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.DIRECTORY-SERVICE.Directory.6](#mitigationdirectory-servicedirectory6) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | — |  |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | yes | [Mitigation.DIRECTORY-SERVICE.Directory.2](#mitigationdirectory-servicedirectory2) |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | — |  |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.DIRECTORY-SERVICE.Directory.3](#mitigationdirectory-servicedirectory3) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.DIRECTORY-SERVICE.1](#mitigationdirectory-service1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.DIRECTORY-SERVICE.Directory.8](#mitigationdirectory-servicedirectory8) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | — |  |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | yes | [Mitigation.DIRECTORY-SERVICE.AdAssessment.1](#mitigationdirectory-serviceadassessment1), [Mitigation.DIRECTORY-SERVICE.Directory.9](#mitigationdirectory-servicedirectory9) |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | — |  |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | — |  |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Account Access Removal](../threat-impacts.md#account-access-removal) | [Threat.DIRECTORY-SERVICE.Directory.2](#threatdirectory-servicedirectory2) |
| [Account and Resource Discovery](../threat-impacts.md#account-and-resource-discovery) | [Threat.DIRECTORY-SERVICE.Directory.6](#threatdirectory-servicedirectory6), [Threat.DIRECTORY-SERVICE.Directory.10](#threatdirectory-servicedirectory10), [Threat.DIRECTORY-SERVICE.Directory.13](#threatdirectory-servicedirectory13) |
| [Credential Theft](../threat-impacts.md#credential-theft) | [Threat.DIRECTORY-SERVICE.Directory.10](#threatdirectory-servicedirectory10) |
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.DIRECTORY-SERVICE.Directory.7](#threatdirectory-servicedirectory7), [Threat.DIRECTORY-SERVICE.Directory.10](#threatdirectory-servicedirectory10), [Threat.DIRECTORY-SERVICE.Directory.13](#threatdirectory-servicedirectory13) |
| [Data Destruction](../threat-impacts.md#data-destruction) | [Threat.DIRECTORY-SERVICE.Directory.1](#threatdirectory-servicedirectory1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.DIRECTORY-SERVICE.1](#threatdirectory-service1), [Threat.DIRECTORY-SERVICE.2](#threatdirectory-service2), [Threat.DIRECTORY-SERVICE.AdAssessment.1](#threatdirectory-serviceadassessment1), [Threat.DIRECTORY-SERVICE.Directory.4](#threatdirectory-servicedirectory4), [Threat.DIRECTORY-SERVICE.Directory.12](#threatdirectory-servicedirectory12), [Threat.DIRECTORY-SERVICE.Directory.14](#threatdirectory-servicedirectory14) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.DIRECTORY-SERVICE.AdAssessment.1](#threatdirectory-serviceadassessment1), [Threat.DIRECTORY-SERVICE.Directory.3](#threatdirectory-servicedirectory3), [Threat.DIRECTORY-SERVICE.Directory.8](#threatdirectory-servicedirectory8), [Threat.DIRECTORY-SERVICE.Directory.11](#threatdirectory-servicedirectory11), [Threat.DIRECTORY-SERVICE.Directory.12](#threatdirectory-servicedirectory12), [Threat.DIRECTORY-SERVICE.Directory.14](#threatdirectory-servicedirectory14) |
| [Endpoint Denial of Service](../threat-impacts.md#endpoint-denial-of-service) | [Threat.DIRECTORY-SERVICE.Directory.15](#threatdirectory-servicedirectory15) |
| [Inhibit System Recovery](../threat-impacts.md#inhibit-system-recovery) | [Threat.DIRECTORY-SERVICE.Directory.1](#threatdirectory-servicedirectory1), [Threat.DIRECTORY-SERVICE.Directory.2](#threatdirectory-servicedirectory2) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.DIRECTORY-SERVICE.Directory.6](#threatdirectory-servicedirectory6), [Threat.DIRECTORY-SERVICE.Directory.7](#threatdirectory-servicedirectory7), [Threat.DIRECTORY-SERVICE.Directory.9](#threatdirectory-servicedirectory9) |
| [Lateral Movement](../threat-impacts.md#lateral-movement) | [Threat.DIRECTORY-SERVICE.Directory.5](#threatdirectory-servicedirectory5) |
| [Network Denial of Service](../threat-impacts.md#network-denial-of-service) | [Threat.DIRECTORY-SERVICE.Directory.15](#threatdirectory-servicedirectory15) |
| [Service Stop](../threat-impacts.md#service-stop) | [Threat.DIRECTORY-SERVICE.Directory.2](#threatdirectory-servicedirectory2) |
