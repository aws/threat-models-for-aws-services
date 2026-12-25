# AWS AppSync (appsync) Threat Model

[Threat Summary](#threat-summary) · [Threats](#threats) · [Mitigations](#mitigations) · [Implementations](#implementations) · [Appendix](#appendix)

## Overview

AWS AppSync is a fully managed, serverless service for building GraphQL and real-time publish/subscribe APIs. It helps developers connect web, mobile, and backend applications to data and events through secure, scalable endpoints.

29 threats and 22 mitigations across 11 resource types and 74 API operations. 12 of 38 mitigation goals are covered, implemented by 58 implementations.

Source service model: [appsync](https://github.com/aws/api-models-aws/blob/3d89dd029ebd13b775ab5d22e5075399f20b35e4/models/appsync/service/2017-07-25/appsync-2017-07-25.json)

---

## Threat Summary

### [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.GraphqlApi.6](#threatappsyncgraphqlapi6) | IAM principal, with IAM permissions to create or modify an AWS AppSync GraphQL API that supports enhanced metrics and cache health metrics, can create or configure the GraphQL API without enhanced metrics and cache health metrics enabled. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |

### [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.Api.5](#threatappsyncapi5) | IAM principal, with IAM permissions to use an AWS AppSync Event API, can interact with the Event API without a record of their activities being persisted by request-level and handler logging to Amazon CloudWatch Logs. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1) |
| [Threat.APPSYNC.GraphqlApi.11](#threatappsyncgraphqlapi11) | IAM principal, with IAM permissions to use an AWS AppSync GraphQL API, can interact with the GraphQL API without a record of their activities being persisted by request-level and field-level logging. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1) |

### [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.Api.2](#threatappsyncapi2) | Threat actor, with knowledge of a flawed inbound AWS AppSync API authorization configuration for OpenID Connect, Amazon Cognito user pools, or an AWS Lambda authorizer, can take advantage of the flawed authorization configuration to gain unauthorized access to the API. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3), [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4) |
| [Threat.APPSYNC.ChannelNamespace.3](#threatappsyncchannelnamespace3) | Threat actor, with knowledge of a flawed publish and subscribe authorization configuration on an AWS AppSync API's channel namespace, can take advantage of the flawed publish and subscribe authorization configuration to gain unauthorized access to the channel namespace. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1) |
| [Threat.APPSYNC.GraphqlApi.5](#threatappsyncgraphqlapi5) | Threat actor, with knowledge of a flawed inbound AWS AppSync GraphQL API authorization mode configuration, can take advantage of the flawed inbound GraphQL API authorization mode configuration to gain unauthorized access to the AWS AppSync GraphQL API and its data sources. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4), [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8) |

### [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.1](#threatappsync1) | Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS AppSync service API calls. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.APPSYNC.2](#mitigationappsync2) |

### [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.GraphqlApi.8](#threatappsyncgraphqlapi8) | Untrusted IAM principal, that has been granted access to my AWS AppSync GraphQL API through its resource-based policy, can use my GraphQL API. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.GraphqlApi.6](#mitigationappsyncgraphqlapi6) |

### [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.Api.4](#threatappsyncapi4) | Untrusted IAM principal, that has been granted access to my AWS AppSync API's IAM CloudWatch Logs service role through its trust policy, can assume my CloudWatch Logs service role and act with its permissions. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2) |
| [Threat.APPSYNC.GraphqlApi.10](#threatappsyncgraphqlapi10) | Untrusted IAM principal, that has been granted access to my AWS AppSync GraphQL API's IAM data source service role, CloudWatch Logs service role, and Merged API execution role through their trust policies, can assume my data source service role, CloudWatch Logs service role, and Merged API execution role and act with their permissions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2) |

### [Logging disablement](../potential-threats.md#logging-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.Api.7](#threatappsyncapi7) | IAM principal, with IAM permissions to modify an AWS AppSync API, can disable request-level and handler logging to Amazon CloudWatch Logs for the API. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1) |
| [Threat.APPSYNC.GraphqlApi.13](#threatappsyncgraphqlapi13) | IAM principal, with IAM permissions to modify an AWS AppSync GraphQL API, can disable request-level and field-level logging to Amazon CloudWatch Logs for the GraphQL API. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1) |

### [Monitoring disablement](../potential-threats.md#monitoring-disablement)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.GraphqlApi.3](#threatappsyncgraphqlapi3) | IAM principal, with IAM permissions to modify an AWS AppSync GraphQL API, can disable enhanced metrics, cache health metrics and X-Ray tracing for the GraphQL API. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |

### [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.GraphqlApi.1](#threatappsyncgraphqlapi1) | My IAM principal, with IAM permissions to configure my AWS AppSync GraphQL API's data source, can configure my data source to use an untrusted Lambda function to process resolver request payloads and return responses for GraphQL queries, mutations, and subscriptions. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5) |

### [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.Api.1](#threatappsyncapi1) | IAM principal, with IAM permissions to create or modify an AWS AppSync API, can configure the API without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5) |
| [Threat.APPSYNC.ChannelNamespace.2](#threatappsyncchannelnamespace2) | IAM principal, with IAM permissions to create or modify an AWS AppSync API's channel namespace, can configure the channel namespace without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3) |
| [Threat.APPSYNC.DomainName.1](#threatappsyncdomainname1) | IAM principal, with IAM permissions to create or modify an AWS AppSync domain name, can configure the domain name without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1) |
| [Threat.APPSYNC.GraphqlApi.4](#threatappsyncgraphqlapi4) | IAM principal, with IAM permissions to create or modify an AWS AppSync GraphQL API, can configure the GraphQL API without required tagging information. | [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9) |

### [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.2](#threatappsync2) | IAM principal, with IAM permissions on untrusted AWS AppSync resources, can interact with those untrusted resources from a governed VPC network. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.APPSYNC.1](#mitigationappsync1) |

### [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.GraphqlApi.7](#threatappsyncgraphqlapi7) | My IAM principal, with IAM permissions on an untrusted AWS AppSync GraphQL API, can interact with the untrusted GraphQL API, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.APPSYNC.GraphqlApi.3](#mitigationappsyncgraphqlapi3) |
| [Threat.APPSYNC.SourceApiAssociation.1](#threatappsyncsourceapiassociation1) | My IAM principal, with IAM permissions on an untrusted AWS AppSync GraphQL API's source API association, can interact with the untrusted source API association, including sending data to it or receiving data from it. | [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Mitigation.APPSYNC.SourceApiAssociation.1](#mitigationappsyncsourceapiassociation1) |

### [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.ChannelNamespace.1](#threatappsyncchannelnamespace1) | IAM principal, with IAM permissions to modify an AWS AppSync API's channel namespace that is not attached to a VPC, can use the channel namespace to send and receive traffic outside the network controls a VPC would enforce. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2) |
| [Threat.APPSYNC.GraphqlApi.2](#threatappsyncgraphqlapi2) | IAM principal, with IAM permissions to create an AWS AppSync GraphQL API's resolver that is not attached to a VPC, can use the resolver to send and receive traffic outside the network controls a VPC would enforce. | [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion) | [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7) |

### [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.Api.3](#threatappsyncapi3) | Threat actor, with knowledge of a vulnerable OpenID Connect (OIDC) issuer, or external identity provider connected to an Amazon Cognito user pool, that an AWS AppSync API trusts through its authorization provider configuration, can gain federated access to the API and its channels. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3), [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4) |
| [Threat.APPSYNC.ChannelNamespace.4](#threatappsyncchannelnamespace4) | Threat actor, with knowledge of a vulnerable OpenID Connect (OIDC) provider configuration, or external identity provider configuration in an Amazon Cognito user pool, that an AWS AppSync API's channel namespace uses for publish and subscribe authorization, can gain federated access to the channels in the channel namespace and the events published to them. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1) |
| [Threat.APPSYNC.GraphqlApi.9](#threatappsyncgraphqlapi9) | Threat actor, with knowledge of a vulnerable OpenID Connect (OIDC) identity provider configuration on an AWS AppSync GraphQL API, or of a vulnerable external SAML or OIDC identity provider configuration in the Amazon Cognito user pool that the GraphQL API uses, can gain federated access to the GraphQL API and the data sources behind its resolvers. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4), [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8) |

### [Weak authentication problem](../potential-threats.md#weak-authentication-problem)

| Threat | Summary | Impacts | Mitigated by |
|---|---|---|---|
| [Threat.APPSYNC.Api.6](#threatappsyncapi6) | Threat actor, with knowledge of an AWS AppSync API that has been configured to use API key authorization for connect, publish, or subscribe requests, can take advantage of the weak authentication mechanism to access the API. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3) |
| [Threat.APPSYNC.ChannelNamespace.5](#threatappsyncchannelnamespace5) | Threat actor, with knowledge of an AWS AppSync API's channel namespace that has been configured to use API key authorization for publish or subscribe requests, can take advantage of the weak authentication mechanism to access the channel namespace. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1) |
| [Threat.APPSYNC.GraphqlApi.12](#threatappsyncgraphqlapi12) | Threat actor, with knowledge of an AWS AppSync GraphQL API that has been configured to use static API key authorization, can take advantage of the weak authentication mechanism to access the GraphQL API. | [Initial Access](../threat-impacts.md#initial-access) | [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4) |

---

## Threats

Each scoping statement below describes the exposure the threat's mapped mitigations address. It assumes those mitigations are not applied and makes no claim about your resources.

### Threat.APPSYNC.1

Untrusted IAM principal, operating from a governed VPC network, can use the governed VPC network to make AWS AppSync service API calls.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.APPSYNC.2](#mitigationappsync2)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Identity Perimeter - Untrusted principal access from a governed VPC network](../potential-threats.md#identity-perimeter---untrusted-principal-access-from-a-governed-vpc-network)): AWS AppSync is reachable from your VPC through an interface VPC endpoint (powered by AWS PrivateLink), for management and Private API traffic. An IAM principal from outside your organization can use that network path to make AWS AppSync API calls with its own credentials. That access enables transfer of data from your VPC to AWS AppSync GraphQL APIs in an AWS account outside your organization.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:GetGraphqlApiEnvironmentVariables` | `$.apiId` |
| `appsync:PutGraphqlApiEnvironmentVariables` | `$.apiId`, `$.environmentVariables{key}` |

### Threat.APPSYNC.2

IAM principal, with IAM permissions on untrusted AWS AppSync resources, can interact with those untrusted resources from a governed VPC network.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.APPSYNC.1](#mitigationappsync1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Access to untrusted resource from a governed VPC network](../potential-threats.md#resource-perimeter---access-to-untrusted-resource-from-a-governed-vpc-network)): AWS AppSync API calls from your VPCs can target AWS AppSync resources in another account. An IAM principal operating from your VPC with credentials holding permissions on such a resource can write data into it, for example through `PutGraphqlApiEnvironmentVariables`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:GetGraphqlApiEnvironmentVariables` | `$.apiId` |
| `appsync:PutGraphqlApiEnvironmentVariables` | `$.apiId`, `$.environmentVariables{key}` |

### Threat.APPSYNC.Api.1

IAM principal, with IAM permissions to create or modify an AWS AppSync API, can configure the API without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS AppSync API can omit the required tags, or remove them later through `UntagResource`. An AWS AppSync API left without those tags still delivers events to subscribers and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateApi` | `$.tags{key}` |
| `appsync:UntagResource` | `$.tagKeys[*]` |

### Threat.APPSYNC.Api.2

Threat actor, with knowledge of a flawed inbound AWS AppSync API authorization configuration for OpenID Connect, Amazon Cognito user pools, or an AWS Lambda authorizer, can take advantage of the flawed authorization configuration to gain unauthorized access to the API.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3), [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4)

**Frameworks:** MITRE ATT&CK [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): Through its inbound authorization configuration, your AWS AppSync API admits users that your OpenID Connect provider or Amazon Cognito user pool authenticates, and callers that your AWS Lambda authorizer allows. A defect in that configuration can let a threat actor gain unauthorized access to the API.

### Threat.APPSYNC.Api.3

Threat actor, with knowledge of a vulnerable OpenID Connect (OIDC) issuer, or external identity provider connected to an Amazon Cognito user pool, that an AWS AppSync API trusts through its authorization provider configuration, can gain federated access to the API and its channels.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3), [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4)

**Frameworks:** MITRE ATT&CK [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An AWS AppSync API delegates authentication for connect, publish, and subscribe requests to an OpenID Connect (OIDC) issuer or Amazon Cognito user pool you configure as an authorization provider. If that identity provider or the external identity provider you connect to that user pool is vulnerable, a threat actor presenting a forged or replayed token can gain federated access to the API and its channels.

### Threat.APPSYNC.Api.4

Untrusted IAM principal, that has been granted access to my AWS AppSync API's IAM CloudWatch Logs service role through its trust policy, can assume my CloudWatch Logs service role and act with its permissions.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your AWS AppSync API designates an optional CloudWatch Logs service role through `$.eventConfig.logConfig.cloudWatchLogsRoleArn`, and you author its trust policy. That trust policy can allow identities outside your organization to assume the role and act with its permissions, including writing to your API's log group.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateApi` | `$.eventConfig.logConfig.cloudWatchLogsRoleArn` |
| `appsync:UpdateApi` | `$.eventConfig.logConfig.cloudWatchLogsRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.APPSYNC.Api.5

IAM principal, with IAM permissions to use an AWS AppSync Event API, can interact with the Event API without a record of their activities being persisted by request-level and handler logging to Amazon CloudWatch Logs.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When request-level and handler logging is not configured on your AWS AppSync Event API, no log events are written by request-level and handler logging to Amazon CloudWatch Logs. An IAM principal with permissions to use the Event API can interact with it, leaving no record of those interactions persisted by request-level and handler logging.

### Threat.APPSYNC.Api.6

Threat actor, with knowledge of an AWS AppSync API that has been configured to use API key authorization for connect, publish, or subscribe requests, can take advantage of the weak authentication mechanism to access the API.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3)

**Frameworks:** MITRE ATT&CK [T1550.001](https://attack.mitre.org/techniques/T1550/001/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Weak authentication problem](../potential-threats.md#weak-authentication-problem)): Your AWS AppSync API accepts a static, shared API key that clients send in the `x-api-key` header when you configure API key authorization. A threat actor with knowledge of your API and a valid key can present it over HTTPS or WebSocket and connect, publish, or subscribe where that authorization applies.

### Threat.APPSYNC.Api.7

IAM principal, with IAM permissions to modify an AWS AppSync API, can disable request-level and handler logging to Amazon CloudWatch Logs for the API.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your AWS AppSync API can call `UpdateApi` with an event configuration that omits `$.eventConfig.logConfig.cloudWatchLogsRoleArn` and `$.eventConfig.logConfig.logLevel`. Omitting them stops the opt-in request-level and handler logs from reaching Amazon CloudWatch Logs while the API keeps serving connect, publish, and subscribe requests; setting `$.eventConfig.logConfig.logLevel` to `NONE` stops handler logs, though request-level logs may still be delivered.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:UpdateApi` | `$.eventConfig.logConfig.cloudWatchLogsRoleArn`, `$.eventConfig.logConfig.logLevel` |

### Threat.APPSYNC.ChannelNamespace.1

IAM principal, with IAM permissions to modify an AWS AppSync API's channel namespace that is not attached to a VPC, can use the channel namespace to send and receive traffic outside the network controls a VPC would enforce.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)): Your AWS AppSync API's channel namespace does not run in your VPCs when its event handlers (`$.codeHandlers`) run on the managed `APPSYNC_JS` runtime. An IAM principal with modify permissions can then use it to send and receive traffic outside the network controls a VPC would enforce, reaching external hosts through HTTP data sources.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateChannelNamespace` | `$.codeHandlers`, `$.handlerConfigs.onPublish.behavior`, `$.handlerConfigs.onPublish.integration.dataSourceName`, `$.handlerConfigs.onSubscribe.behavior`, `$.handlerConfigs.onSubscribe.integration.dataSourceName` |
| `appsync:UpdateChannelNamespace` | `$.codeHandlers`, `$.handlerConfigs.onPublish.behavior`, `$.handlerConfigs.onPublish.integration.dataSourceName`, `$.handlerConfigs.onSubscribe.behavior`, `$.handlerConfigs.onSubscribe.integration.dataSourceName` |

### Threat.APPSYNC.ChannelNamespace.2

IAM principal, with IAM permissions to create or modify an AWS AppSync API's channel namespace, can configure the channel namespace without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS AppSync API's channel namespace can omit the required tags, by calling `CreateChannelNamespace` without `$.tags{key}`. A channel namespace left without those tags still defines its channels' behavior and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateChannelNamespace` | `$.tags{key}` |
| `appsync:UntagResource` | `$.tagKeys[*]` |

### Threat.APPSYNC.ChannelNamespace.3

Threat actor, with knowledge of a flawed publish and subscribe authorization configuration on an AWS AppSync API's channel namespace, can take advantage of the flawed publish and subscribe authorization configuration to gain unauthorized access to the channel namespace.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1)

**Frameworks:** MITRE ATT&CK [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): The publish and subscribe authorization configuration on your AWS AppSync API's channel namespace admits API key holders, IAM principals, Amazon Cognito user pool users, OpenID Connect users, or AWS Lambda-authorized callers to its channels. A defect in that configuration can let a threat actor gain unauthorized access to the channel namespace.

### Threat.APPSYNC.ChannelNamespace.4

Threat actor, with knowledge of a vulnerable OpenID Connect (OIDC) provider configuration, or external identity provider configuration in an Amazon Cognito user pool, that an AWS AppSync API's channel namespace uses for publish and subscribe authorization, can gain federated access to the channels in the channel namespace and the events published to them.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An AWS AppSync API's channel namespace delegates authentication for publish and subscribe requests on its channels to an external OpenID Connect (OIDC) provider or an Amazon Cognito user pool when its authorization modes select one. If that identity provider, or the external identity provider you connect to that user pool, is vulnerable, a threat actor presenting a token obtained through that weakness can gain federated access to the channels in the channel namespace and the events published to them.

### Threat.APPSYNC.ChannelNamespace.5

Threat actor, with knowledge of an AWS AppSync API's channel namespace that has been configured to use API key authorization for publish or subscribe requests, can take advantage of the weak authentication mechanism to access the channel namespace.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1)

**Frameworks:** MITRE ATT&CK [T1550.001](https://attack.mitre.org/techniques/T1550/001/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Weak authentication problem](../potential-threats.md#weak-authentication-problem)): Your AWS AppSync API's channel namespace accepts an API key in publish or subscribe requests when it is configured to use API key authorization. A threat actor with knowledge of the channel namespace and possession of the API key hard-coded in your client applications can present that key in those publish or subscribe requests and access the channel namespace.

### Threat.APPSYNC.DomainName.1

IAM principal, with IAM permissions to create or modify an AWS AppSync domain name, can configure the domain name without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS AppSync domain name can omit the required tags, or remove them through `UntagResource`. A domain name left without those tags still routes requests to its API and may fall outside ownership attribution and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateDomainName` | `$.tags{key}` |
| `appsync:UntagResource` | `$.tagKeys[*]` |

### Threat.APPSYNC.GraphqlApi.1

My IAM principal, with IAM permissions to configure my AWS AppSync GraphQL API's data source, can configure my data source to use an untrusted Lambda function to process resolver request payloads and return responses for GraphQL queries, mutations, and subscriptions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5)

**Frameworks:** MITRE ATT&CK [T1119](https://attack.mitre.org/techniques/T1119/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Configuration - Data movement through an untrusted configured target](../potential-threats.md#resource-configuration---data-movement-through-an-untrusted-configured-target)): An IAM principal that creates or modifies your AWS AppSync GraphQL API's data source can set `$.lambdaConfig.lambdaFunctionArn` to a Lambda function outside your organization. When that function's resource-based policy grants cross-account access, AWS AppSync invokes it with the request payload of each resolver that uses the data source.

**Data perimeter:** `CreateDataSource` allows you to specify a Lambda function that does not belong to your organization as the value for the `lambdaConfig` request parameter. Because the subsequent call against the Lambda function is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Data perimeter:** `UpdateDataSource` allows you to specify a Lambda function that does not belong to your organization as the value for the `lambdaConfig` request parameter. Because the subsequent call against the Lambda function is performed by the service principal, it is not restricted with `aws:ResourceOrgID` implemented in a service control policy.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateDataSource` | `$.lambdaConfig.lambdaFunctionArn` |
| `appsync:UpdateDataSource` | `$.lambdaConfig.lambdaFunctionArn` |

### Threat.APPSYNC.GraphqlApi.2

IAM principal, with IAM permissions to create an AWS AppSync GraphQL API's resolver that is not attached to a VPC, can use the resolver to send and receive traffic outside the network controls a VPC would enforce.

**Impacts:** [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/)

**Scoping** (for [Ungoverned network traffic from non-VPC resources](../potential-threats.md#ungoverned-network-traffic-from-non-vpc-resources)): Your AWS AppSync GraphQL API's resolver does not run in your VPCs when its code (`$.code` or `$.requestMappingTemplate`) runs on AWS-managed infrastructure with no VPC attachment option. An IAM principal with create permissions can then use it to send and receive traffic outside the network controls a VPC would enforce, reaching any public endpoint set in an HTTP data source's `$.httpConfig.endpoint`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateDataSource` | `$.httpConfig.endpoint`, `$.type` |
| `appsync:CreateResolver` | `$.code`, `$.dataSourceName`, `$.requestMappingTemplate` |
| `appsync:UpdateDataSource` | `$.httpConfig.endpoint`, `$.type` |
| `appsync:UpdateResolver` | `$.code`, `$.dataSourceName`, `$.requestMappingTemplate` |

### Threat.APPSYNC.GraphqlApi.3

IAM principal, with IAM permissions to modify an AWS AppSync GraphQL API, can disable enhanced metrics, cache health metrics and X-Ray tracing for the GraphQL API.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)

**Frameworks:** MITRE ATT&CK [T1562.001](https://attack.mitre.org/techniques/T1562/001/)

**Scoping** (for [Monitoring disablement](../potential-threats.md#monitoring-disablement)): Your GraphQL API's opt-in enhanced metrics, cache health metrics and X-Ray tracing provide per-resolver, per-data source, per-operation and API cache metrics and request traces. An IAM principal with permission to modify the GraphQL API or its resolvers, data sources or API cache can disable this monitoring, setting `$.xrayEnabled` to `false` and `$.enhancedMetricsConfig.operationLevelMetricsConfig`, `$.metricsConfig` and `$.healthMetricsConfig` to `DISABLED`.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:UpdateApiCache` | `$.healthMetricsConfig` |
| `appsync:UpdateDataSource` | `$.metricsConfig` |
| `appsync:UpdateGraphqlApi` | `$.enhancedMetricsConfig.dataSourceLevelMetricsBehavior`, `$.enhancedMetricsConfig.operationLevelMetricsConfig`, `$.enhancedMetricsConfig.resolverLevelMetricsBehavior`, `$.xrayEnabled` |
| `appsync:UpdateResolver` | `$.metricsConfig` |

### Threat.APPSYNC.GraphqlApi.4

IAM principal, with IAM permissions to create or modify an AWS AppSync GraphQL API, can configure the GraphQL API without required tagging information.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9)

**Frameworks:** MITRE ATT&CK [T1562](https://attack.mitre.org/techniques/T1562/)

**Scoping** (for [Resource missing required tags](../potential-threats.md#resource-missing-required-tags)): An IAM principal with permissions to create or modify an AWS AppSync GraphQL API can omit the required tags, or remove them through `UntagResource`. A GraphQL API left without those tags still serves client requests and may fall outside ownership attribution, cost allocation, and compliance inventory.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateGraphqlApi` | `$.tags{key}` |
| `appsync:UntagResource` | `$.tagKeys[*]` |
| `resource-groups-tagging-api:UntagResources` | `$.TagKeys[*]` |

### Threat.APPSYNC.GraphqlApi.5

Threat actor, with knowledge of a flawed inbound AWS AppSync GraphQL API authorization mode configuration, can take advantage of the flawed inbound GraphQL API authorization mode configuration to gain unauthorized access to the AWS AppSync GraphQL API and its data sources.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4), [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8)

**Frameworks:** MITRE ATT&CK [T1190](https://attack.mitre.org/techniques/T1190/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Flawed authentication model problem](../potential-threats.md#flawed-authentication-model-problem)): The inbound authorization mode configuration of your AWS AppSync GraphQL API admits callers to its GraphQL operations: OpenID Connect users, Amazon Cognito user pool users, or those your Lambda authorizer approves. A defect in that configuration can let a threat actor gain unauthorized access to your AWS AppSync GraphQL API and its data sources.

### Threat.APPSYNC.GraphqlApi.6

IAM principal, with IAM permissions to create or modify an AWS AppSync GraphQL API that supports enhanced metrics and cache health metrics, can create or configure the GraphQL API without enhanced metrics and cache health metrics enabled.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)

**Scoping** (for [Defense evasion through unconfigured enhanced monitoring](../potential-threats.md#defense-evasion-through-unconfigured-enhanced-monitoring)): An IAM principal can create or configure your AWS AppSync GraphQL API and its API cache without enhanced metrics or cache health metrics enabled. Without these metrics, anomalous activity concentrated on one resolver, data source, operation or the API cache blends into API-wide request, error and latency metrics.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateApiCache` | `$.healthMetricsConfig` |
| `appsync:CreateDataSource` | `$.metricsConfig` |
| `appsync:CreateGraphqlApi` | `$.enhancedMetricsConfig.dataSourceLevelMetricsBehavior`, `$.enhancedMetricsConfig.operationLevelMetricsConfig`, `$.enhancedMetricsConfig.resolverLevelMetricsBehavior` |
| `appsync:CreateResolver` | `$.metricsConfig` |
| `appsync:UpdateApiCache` | `$.healthMetricsConfig` |
| `appsync:UpdateDataSource` | `$.metricsConfig` |
| `appsync:UpdateGraphqlApi` | `$.enhancedMetricsConfig.dataSourceLevelMetricsBehavior`, `$.enhancedMetricsConfig.operationLevelMetricsConfig`, `$.enhancedMetricsConfig.resolverLevelMetricsBehavior` |
| `appsync:UpdateResolver` | `$.metricsConfig` |

### Threat.APPSYNC.GraphqlApi.7

My IAM principal, with IAM permissions on an untrusted AWS AppSync GraphQL API, can interact with the untrusted GraphQL API, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.3](#mitigationappsyncgraphqlapi3)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An AWS AppSync GraphQL API in an account outside your organization can grant your principals access through AWS Resource Access Manager (AWS RAM). When that API is a Merged API, your principals can associate your source API with it by calling `AssociateMergedGraphqlApi`, so that your source API's schema and resolvers can be merged into that API. When that API is a source API, your principals can associate it with your Merged API by calling `AssociateSourceGraphqlApi`, so that your Merged API can import and run that API's resolvers.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:AssociateMergedGraphqlApi` | `$.mergedApiIdentifier` |
| `appsync:AssociateSourceGraphqlApi` | `$.sourceApiIdentifier` |

### Threat.APPSYNC.GraphqlApi.8

Untrusted IAM principal, that has been granted access to my AWS AppSync GraphQL API through its resource-based policy, can use my GraphQL API.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.6](#mitigationappsyncgraphqlapi6)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/), [T1537](https://attack.mitre.org/techniques/T1537/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Identity Perimeter - Untrusted principal access to my resources](../potential-threats.md#identity-perimeter---untrusted-principal-access-to-my-resources)): The resource-based policy that AWS RAM generates on your GraphQL API can grant query, mutation and subscription access to principals outside your organization. When your GraphQL API uses `AWS_IAM` authorization, such a principal can send signed requests that run your resolvers against your data sources. Depending on the AWS RAM permissions granted, the principal can also call `AssociateMergedGraphqlApi` or `AssociateSourceGraphqlApi` to associate its own API with yours.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:AssociateMergedGraphqlApi` | `$.mergedApiIdentifier`, `$.sourceApiAssociationConfig.mergeType` |
| `appsync:AssociateSourceGraphqlApi` | `$.sourceApiAssociationConfig.mergeType`, `$.sourceApiIdentifier` |

### Threat.APPSYNC.GraphqlApi.9

Threat actor, with knowledge of a vulnerable OpenID Connect (OIDC) identity provider configuration on an AWS AppSync GraphQL API, or of a vulnerable external SAML or OIDC identity provider configuration in the Amazon Cognito user pool that the GraphQL API uses, can gain federated access to the GraphQL API and the data sources behind its resolvers.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4), [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8)

**Frameworks:** MITRE ATT&CK [T1078.004](https://attack.mitre.org/techniques/T1078/004/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Vulnerable identity provider problem](../potential-threats.md#vulnerable-identity-provider-problem)): An AWS AppSync GraphQL API delegates authentication for its queries, mutations, and subscriptions to an OpenID Connect (OIDC) identity provider or an Amazon Cognito user pool through the authorization modes you configure. If that identity provider or the external identity provider you connect to that user pool is vulnerable, a threat actor presenting a token obtained through that vulnerability can gain federated access to the GraphQL API and the data sources behind its resolvers.

### Threat.APPSYNC.GraphqlApi.10

Untrusted IAM principal, that has been granted access to my AWS AppSync GraphQL API's IAM data source service role, CloudWatch Logs service role, and Merged API execution role through their trust policies, can assume my data source service role, CloudWatch Logs service role, and Merged API execution role and act with their permissions.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration), [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)

**Frameworks:** MITRE ATT&CK [T1048](https://attack.mitre.org/techniques/T1048/), [T1078.004](https://attack.mitre.org/techniques/T1078/004/), [T1213.006](https://attack.mitre.org/techniques/T1213/006/)

**Scoping** (for [Identity Perimeter - Untrusted principal assumption of my IAM roles](../potential-threats.md#identity-perimeter---untrusted-principal-assumption-of-my-iam-roles)): Your AWS AppSync GraphQL API designates the data source service role, CloudWatch Logs service role, and Merged API execution role through `$.serviceRoleArn`, `$.logConfig.cloudWatchLogsRoleArn`, `$.mergedApiExecutionRoleArn`, and you author their trust policies. Those trust policies can allow identities outside your organization to assume the roles and act with their permissions, such as accessing your data sources.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:CreateDataSource` | `$.serviceRoleArn` |
| `appsync:CreateGraphqlApi` | `$.logConfig.cloudWatchLogsRoleArn`, `$.mergedApiExecutionRoleArn` |
| `appsync:UpdateDataSource` | `$.serviceRoleArn` |
| `appsync:UpdateGraphqlApi` | `$.logConfig.cloudWatchLogsRoleArn`, `$.mergedApiExecutionRoleArn` |
| `sts:AssumeRole` | `$.RoleArn` |

### Threat.APPSYNC.GraphqlApi.11

IAM principal, with IAM permissions to use an AWS AppSync GraphQL API, can interact with the GraphQL API without a record of their activities being persisted by request-level and field-level logging.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Defense evasion through unconfigured logging](../potential-threats.md#defense-evasion-through-unconfigured-logging)): When request-level and field-level logging are not configured on your AWS AppSync GraphQL API, no log events are written by request-level and field-level logging to CloudWatch Logs. An IAM principal with permissions to use the GraphQL API can send data plane requests to it, leaving no record of those requests persisted by request-level and field-level logging.

### Threat.APPSYNC.GraphqlApi.12

Threat actor, with knowledge of an AWS AppSync GraphQL API that has been configured to use static API key authorization, can take advantage of the weak authentication mechanism to access the GraphQL API.

**Impacts:** [Initial Access](../threat-impacts.md#initial-access)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4)

**Frameworks:** MITRE ATT&CK [T1550.001](https://attack.mitre.org/techniques/T1550/001/)

**Protocols:** `HTTPS`, `WSS`

**Scoping** (for [Weak authentication problem](../potential-threats.md#weak-authentication-problem)): Your AWS AppSync GraphQL API accepts a static API key that client applications present over HTTPS or WSS when you configure API key authorization. A threat actor with a copy of that key can replay it and run any query, mutation, or subscription that API key authorization permits.

### Threat.APPSYNC.GraphqlApi.13

IAM principal, with IAM permissions to modify an AWS AppSync GraphQL API, can disable request-level and field-level logging to Amazon CloudWatch Logs for the GraphQL API.

**Impacts:** [Defense Evasion](../threat-impacts.md#defense-evasion)

**Mitigations:** [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)

**Frameworks:** MITRE ATT&CK [T1562.008](https://attack.mitre.org/techniques/T1562/008/)

**Scoping** (for [Logging disablement](../potential-threats.md#logging-disablement)): An IAM principal with permissions to modify your AWS AppSync GraphQL API can remove the logging configuration by calling `UpdateGraphqlApi` without `$.logConfig.cloudWatchLogsRoleArn` and `$.logConfig.fieldLogLevel`. That change stops the opt-in request-level and field-level logs from reaching Amazon CloudWatch Logs while requests to the GraphQL API continue; setting `$.logConfig.fieldLogLevel` to `NONE` stops only the field-level logs.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:UpdateGraphqlApi` | `$.logConfig.cloudWatchLogsRoleArn`, `$.logConfig.fieldLogLevel` |

### Threat.APPSYNC.SourceApiAssociation.1

My IAM principal, with IAM permissions on an untrusted AWS AppSync GraphQL API's source API association, can interact with the untrusted source API association, including sending data to it or receiving data from it.

**Impacts:** [Data Collection](../threat-impacts.md#data-collection), [Data Exfiltration](../threat-impacts.md#data-exfiltration)

**Mitigations:** [Mitigation.APPSYNC.SourceApiAssociation.1](#mitigationappsyncsourceapiassociation1)

**Frameworks:** MITRE ATT&CK [T1537](https://attack.mitre.org/techniques/T1537/)

**Scoping** (for [Resource Perimeter - Data exfiltration to untrusted resource](../potential-threats.md#resource-perimeter---data-exfiltration-to-untrusted-resource)): An AWS AppSync GraphQL API in an account outside your organization can grant your principals access through AWS Resource Access Manager (AWS RAM). Your principals can create a source API association that merges your source API's schema and resolvers into that API, including later changes under `AUTO_MERGE`. Associating that API with your Merged API instead lets its IAM execution role send client request arguments to resolvers that account controls.

**Request parameters**

| Operation | Parameters |
|---|---|
| `appsync:AssociateSourceGraphqlApi` | `$.mergedApiIdentifier`, `$.sourceApiAssociationConfig.mergeType`, `$.sourceApiIdentifier` |

---

## Mitigations

Each scoping statement below names the capability the mitigation goal governs on the entity and the objective of governing it. Each mitigation's implementations describe how to govern or monitor that capability.

### Mitigation.APPSYNC.1

AWS AppSync service API calls on a governed VPC network should only be made against trusted resources

**Goal:** [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)

**Addresses:** [Threat.APPSYNC.2](#threatappsync2)

**Implemented by:** [Implementation.APPSYNC.1](#implementationappsync1)

**Scoping** (for [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network)): AWS AppSync API calls from your VPCs can target GraphQL APIs in another account. Restricting those calls to resources owned by your organization or by AWS services acting on your behalf enforces the resource perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.APPSYNC.2

AWS AppSync service API calls on a governed VPC network should only be made by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)

**Addresses:** [Threat.APPSYNC.1](#threatappsync1)

**Implemented by:** [Implementation.APPSYNC.2](#implementationappsync2)

**Scoping** (for [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network)): AWS AppSync API calls from your VPCs can be made by identities outside your organization. Restricting those calls to principals in your organization and AWS services acting on your behalf enforces the identity perimeter on your network.

**Configure via**

| Operation | Parameters |
|---|---|
| `ec2:CreateVpcEndpoint` | `$.PolicyDocument` |
| `ec2:ModifyVpcEndpoint` | `$.PolicyDocument` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ec2:DescribeVpcEndpoints` | `$.VpcEndpointId` |

### Mitigation.APPSYNC.Api.1

An AWS AppSync API should be configured to send request-level and handler logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.APPSYNC.Api.5](#threatappsyncapi5), [Threat.APPSYNC.Api.7](#threatappsyncapi7)

**Implemented by:** [Implementation.APPSYNC.Api.1](#implementationappsyncapi1), [Implementation.APPSYNC.Api.2](#implementationappsyncapi2), [Implementation.APPSYNC.Api.3](#implementationappsyncapi3)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): Your AWS AppSync API records request-level logs of HTTP headers and operation summaries, and handler logs of handler evaluation and errors, when you set its log configuration through `CreateApi` or `UpdateApi`. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateApi` | `$.eventConfig.logConfig.cloudWatchLogsRoleArn`, `$.eventConfig.logConfig.logLevel` |
| `appsync:UpdateApi` | `$.eventConfig.logConfig.cloudWatchLogsRoleArn`, `$.eventConfig.logConfig.logLevel` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetApi` | `$.apiId` |
| `appsync:ListApis` | *(any parameter)* |

### Mitigation.APPSYNC.Api.2

An AWS AppSync API's CloudWatch Logs service role should be assumed only by AWS AppSync acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.APPSYNC.Api.4](#threatappsyncapi4)

**Implemented by:** [Implementation.APPSYNC.Api.4](#implementationappsyncapi4), [Implementation.APPSYNC.Api.5](#implementationappsyncapi5), [Implementation.APPSYNC.Api.6](#implementationappsyncapi6), [Implementation.APPSYNC.Api.7](#implementationappsyncapi7)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You can pass a CloudWatch Logs service role to your AWS AppSync API through the `$.eventConfig.logConfig.cloudWatchLogsRoleArn` request parameter, and the role's trust policy specifies which principals can assume it. Allowing only AWS AppSync, acting on behalf of trusted resources, to assume the role helps prevent an unintended principal from assuming it.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateApi` | `$.eventConfig.logConfig.cloudWatchLogsRoleArn` |
| `appsync:UpdateApi` | `$.eventConfig.logConfig.cloudWatchLogsRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetApi` | `$.apiId` |
| `appsync:ListApis` | *(any parameter)* |

### Mitigation.APPSYNC.Api.3

An AWS AppSync API should use AWS IAM for authorization

**Goal:** [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)

**Addresses:** [Threat.APPSYNC.Api.2](#threatappsyncapi2), [Threat.APPSYNC.Api.3](#threatappsyncapi3), [Threat.APPSYNC.Api.6](#threatappsyncapi6)

**Implemented by:** [Implementation.APPSYNC.Api.8](#implementationappsyncapi8), [Implementation.APPSYNC.Api.9](#implementationappsyncapi9)

**Scoping** (for [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)): Your AWS AppSync API can authorize clients that connect, publish, and subscribe with API keys, Amazon Cognito user pools, OpenID Connect, or Lambda authorizers. AWS AppSync also supports IAM authorization for these clients.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateApi` | `$.eventConfig.authProviders[*].authType`, `$.eventConfig.connectionAuthModes[*].authType`, `$.eventConfig.defaultPublishAuthModes[*].authType`, `$.eventConfig.defaultSubscribeAuthModes[*].authType` |
| `appsync:UpdateApi` | `$.eventConfig.authProviders[*].authType`, `$.eventConfig.connectionAuthModes[*].authType`, `$.eventConfig.defaultPublishAuthModes[*].authType`, `$.eventConfig.defaultSubscribeAuthModes[*].authType` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetApi` | `$.apiId` |
| `appsync:ListApis` | *(any parameter)* |

### Mitigation.APPSYNC.Api.4

An AWS AppSync API that uses OIDC or Amazon Cognito user pools to authenticate principals should be configured only with trusted OIDC identity providers and Amazon Cognito user pools

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.APPSYNC.Api.2](#threatappsyncapi2), [Threat.APPSYNC.Api.3](#threatappsyncapi3)

**Implemented by:** [Implementation.APPSYNC.Api.10](#implementationappsyncapi10), [Implementation.APPSYNC.Api.11](#implementationappsyncapi11)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An AWS AppSync API can authenticate clients that connect, publish, and subscribe with tokens from the OIDC issuer named in `$.eventConfig.authProviders[*].openIDConnectConfig.issuer` or the Amazon Cognito user pool named in `$.eventConfig.authProviders[*].cognitoConfig.userPoolId`. Configuring only trusted OIDC identity providers and Amazon Cognito user pools helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateApi` | `$.eventConfig.authProviders[*].authType`, `$.eventConfig.authProviders[*].cognitoConfig.appIdClientRegex`, `$.eventConfig.authProviders[*].cognitoConfig.awsRegion`, `$.eventConfig.authProviders[*].cognitoConfig.userPoolId`, `$.eventConfig.authProviders[*].openIDConnectConfig.clientId`, `$.eventConfig.authProviders[*].openIDConnectConfig.issuer` |
| `appsync:UpdateApi` | `$.eventConfig.authProviders[*].authType`, `$.eventConfig.authProviders[*].cognitoConfig.appIdClientRegex`, `$.eventConfig.authProviders[*].cognitoConfig.awsRegion`, `$.eventConfig.authProviders[*].cognitoConfig.userPoolId`, `$.eventConfig.authProviders[*].openIDConnectConfig.clientId`, `$.eventConfig.authProviders[*].openIDConnectConfig.issuer` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetApi` | `$.apiId` |
| `appsync:ListApis` | *(any parameter)* |

### Mitigation.APPSYNC.Api.5

An AWS AppSync API should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.APPSYNC.Api.1](#threatappsyncapi1)

**Implemented by:** [Implementation.APPSYNC.Api.12](#implementationappsyncapi12), [Implementation.APPSYNC.Api.13](#implementationappsyncapi13), [Implementation.APPSYNC.Api.14](#implementationappsyncapi14)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an AWS AppSync API through the `$.tags{key}` key-to-value map in your `CreateApi` request, or later through `TagResource`. Owner and purpose tags help track ownership and the business function each API supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateApi` | `$.tags{key}` |
| `appsync:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetApi` | `$.apiId` |
| `appsync:ListApis` | *(any parameter)* |
| `appsync:ListTagsForResource` | `$.resourceArn` |

### Mitigation.APPSYNC.ChannelNamespace.1

An AWS AppSync API's channel namespace should use AWS IAM for authorization

**Goal:** [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)

**Addresses:** [Threat.APPSYNC.ChannelNamespace.3](#threatappsyncchannelnamespace3), [Threat.APPSYNC.ChannelNamespace.4](#threatappsyncchannelnamespace4), [Threat.APPSYNC.ChannelNamespace.5](#threatappsyncchannelnamespace5)

**Implemented by:** [Implementation.APPSYNC.ChannelNamespace.1](#implementationappsyncchannelnamespace1), [Implementation.APPSYNC.ChannelNamespace.2](#implementationappsyncchannelnamespace2)

**Scoping** (for [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)): Your API's channel namespace uses the API's default authorization modes unless it sets its own, and can authorize its publishers and subscribers with API keys, Amazon Cognito user pools, OpenID Connect, or AWS Lambda authorizers. AWS AppSync also supports IAM authorization for these publishers and subscribers.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateChannelNamespace` | `$.publishAuthModes[*].authType`, `$.subscribeAuthModes[*].authType` |
| `appsync:UpdateChannelNamespace` | `$.publishAuthModes[*].authType`, `$.subscribeAuthModes[*].authType` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetChannelNamespace` | `$.apiId`, `$.name` |
| `appsync:ListChannelNamespaces` | `$.apiId` |

### Mitigation.APPSYNC.ChannelNamespace.2

An AWS AppSync API's channel namespace should have code governance workflows implemented to control the content of the code you provide

**Goal:** [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content)

**Addresses:** [Threat.APPSYNC.ChannelNamespace.1](#threatappsyncchannelnamespace1)

**Implemented by:** [Implementation.APPSYNC.ChannelNamespace.3](#implementationappsyncchannelnamespace3), [Implementation.APPSYNC.ChannelNamespace.4](#implementationappsyncchannelnamespace4)

**Scoping** (for [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content)): Your AWS AppSync API's channel namespace holds the onPublish and onSubscribe JavaScript handlers that you provide in the `$.codeHandlers` request parameter. AWS AppSync runs this code on its APPSYNC_JS runtime, outside your Amazon VPC, when events are published or clients subscribe. Implementing code governance workflows helps you control the content of the code you provide.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateChannelNamespace` | `$.codeHandlers` |
| `appsync:UpdateChannelNamespace` | `$.codeHandlers` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetChannelNamespace` | `$.apiId`, `$.name` |

### Mitigation.APPSYNC.ChannelNamespace.3

An AWS AppSync API's channel namespace should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.APPSYNC.ChannelNamespace.2](#threatappsyncchannelnamespace2)

**Implemented by:** [Implementation.APPSYNC.ChannelNamespace.5](#implementationappsyncchannelnamespace5), [Implementation.APPSYNC.ChannelNamespace.6](#implementationappsyncchannelnamespace6), [Implementation.APPSYNC.ChannelNamespace.7](#implementationappsyncchannelnamespace7)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag an AWS AppSync API's channel namespace through the `$.tags{key}` key-to-value map on `CreateChannelNamespace` or later through `TagResource`, separately from the API's tags. Owner and purpose tags help track ownership and the business function each API's channel namespace supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateChannelNamespace` | `$.tags{key}` |
| `appsync:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetChannelNamespace` | `$.apiId`, `$.name` |
| `appsync:ListChannelNamespaces` | `$.apiId` |
| `appsync:ListTagsForResource` | `$.resourceArn` |

### Mitigation.APPSYNC.DomainName.1

An AWS AppSync domain name should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.APPSYNC.DomainName.1](#threatappsyncdomainname1)

**Implemented by:** [Implementation.APPSYNC.DomainName.1](#implementationappsyncdomainname1), [Implementation.APPSYNC.DomainName.2](#implementationappsyncdomainname2), [Implementation.APPSYNC.DomainName.3](#implementationappsyncdomainname3)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your AWS AppSync domain name with the `$.tags{key}` key-to-value map in your `CreateDomainName` request, or afterward by calling `TagResource`. Owner and purpose tags help track ownership and the business function each domain name supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateDomainName` | `$.tags{key}` |
| `appsync:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetDomainName` | `$.domainName` |
| `appsync:ListDomainNames` | *(any parameter)* |
| `appsync:ListTagsForResource` | `$.resourceArn` |

### Mitigation.APPSYNC.GraphqlApi.1

An AWS AppSync GraphQL API should be configured to send request-level and field-level logs to CloudWatch Logs

**Goal:** [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)

**Addresses:** [Threat.APPSYNC.GraphqlApi.11](#threatappsyncgraphqlapi11), [Threat.APPSYNC.GraphqlApi.13](#threatappsyncgraphqlapi13)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.1](#implementationappsyncgraphqlapi1), [Implementation.APPSYNC.GraphqlApi.2](#implementationappsyncgraphqlapi2), [Implementation.APPSYNC.GraphqlApi.3](#implementationappsyncgraphqlapi3), [ManagedControl.APPSYNC.GraphqlApi.1](#managedcontrolappsyncgraphqlapi1), [ManagedControl.APPSYNC.GraphqlApi.2](#managedcontrolappsyncgraphqlapi2)

**Scoping** (for [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery)): Your AWS AppSync GraphQL API can record request-level logs of each request and field-level logs of resolver mappings, tracing and errors, as its logging configuration specifies. Sending those logs to CloudWatch Logs provides security-relevant visibility for audit trails, access monitoring, or error detection.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateGraphqlApi` | `$.logConfig.cloudWatchLogsRoleArn`, `$.logConfig.excludeVerboseContent`, `$.logConfig.fieldLogLevel` |
| `appsync:UpdateGraphqlApi` | `$.logConfig.cloudWatchLogsRoleArn`, `$.logConfig.excludeVerboseContent`, `$.logConfig.fieldLogLevel` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetGraphqlApi` | `$.apiId` |

### Mitigation.APPSYNC.GraphqlApi.2

An AWS AppSync GraphQL API's data source service role, CloudWatch Logs service role, and Merged API execution role should be assumed only by AWS AppSync acting on behalf of trusted resources

**Goal:** [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)

**Addresses:** [Threat.APPSYNC.GraphqlApi.10](#threatappsyncgraphqlapi10)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.4](#implementationappsyncgraphqlapi4), [Implementation.APPSYNC.GraphqlApi.5](#implementationappsyncgraphqlapi5), [Implementation.APPSYNC.GraphqlApi.6](#implementationappsyncgraphqlapi6), [Implementation.APPSYNC.GraphqlApi.7](#implementationappsyncgraphqlapi7), [Implementation.APPSYNC.GraphqlApi.8](#implementationappsyncgraphqlapi8)

**Scoping** (for [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role)): You can pass your GraphQL API's data source service role, CloudWatch Logs service role, and Merged API execution role in the `$.serviceRoleArn`, `$.logConfig.cloudWatchLogsRoleArn`, and `$.mergedApiExecutionRoleArn` request parameters, and each role's trust policy specifies which principals can assume it. Allowing only AWS AppSync, acting on behalf of trusted resources, to assume those roles helps prevent an unintended principal from assuming them.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateDataSource` | `$.serviceRoleArn` |
| `appsync:CreateGraphqlApi` | `$.logConfig.cloudWatchLogsRoleArn`, `$.mergedApiExecutionRoleArn` |
| `appsync:UpdateDataSource` | `$.serviceRoleArn` |
| `appsync:UpdateGraphqlApi` | `$.logConfig.cloudWatchLogsRoleArn`, `$.mergedApiExecutionRoleArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetDataSource` | `$.apiId`, `$.name` |
| `appsync:GetGraphqlApi` | `$.apiId` |
| `appsync:ListDataSources` | `$.apiId` |

### Mitigation.APPSYNC.GraphqlApi.3

IAM principals should be restricted to accessing only trusted AWS AppSync GraphQL API resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.APPSYNC.GraphqlApi.7](#threatappsyncgraphqlapi7)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.9](#implementationappsyncgraphqlapi9)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): An AWS Resource Access Manager (AWS RAM) resource share on an AWS AppSync GraphQL API in another account can grant your principals access. That access can include GraphQL requests signed with Signature Version 4, source API associations, and requests from your Merged API execution role. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Mitigation.APPSYNC.GraphqlApi.4

An AWS AppSync GraphQL API should use AWS_IAM authorization integrated with AWS IAM

**Goal:** [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)

**Addresses:** [Threat.APPSYNC.GraphqlApi.5](#threatappsyncgraphqlapi5), [Threat.APPSYNC.GraphqlApi.9](#threatappsyncgraphqlapi9), [Threat.APPSYNC.GraphqlApi.12](#threatappsyncgraphqlapi12)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.10](#implementationappsyncgraphqlapi10), [Implementation.APPSYNC.GraphqlApi.11](#implementationappsyncgraphqlapi11), [ManagedControl.APPSYNC.GraphqlApi.3](#managedcontrolappsyncgraphqlapi3)

**Scoping** (for [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication)): Your GraphQL API can authorize applications that call its endpoints through the API key, Amazon Cognito user pool, OpenID Connect and Lambda authorization modes. AWS AppSync also supports AWS_IAM authorization for these applications.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateGraphqlApi` | `$.additionalAuthenticationProviders[*].authenticationType`, `$.authenticationType` |
| `appsync:UpdateGraphqlApi` | `$.additionalAuthenticationProviders[*].authenticationType`, `$.authenticationType` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetGraphqlApi` | `$.apiId` |
| `appsync:ListGraphqlApis` | *(any parameter)* |

### Mitigation.APPSYNC.GraphqlApi.5

An AWS AppSync GraphQL API's data source should only be configured with a trusted Lambda function

**Goal:** [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)

**Addresses:** [Threat.APPSYNC.GraphqlApi.1](#threatappsyncgraphqlapi1)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.12](#implementationappsyncgraphqlapi12), [Implementation.APPSYNC.GraphqlApi.13](#implementationappsyncgraphqlapi13), [Implementation.APPSYNC.GraphqlApi.14](#implementationappsyncgraphqlapi14)

**Scoping** (for [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets)): An AWS AppSync GraphQL API's data source sets its Lambda function through `$.lambdaConfig.lambdaFunctionArn`, which can name Lambda functions in another account. Restricting the Lambda function helps keep your resolver request payloads flowing only to trusted targets.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateDataSource` | `$.lambdaConfig.lambdaFunctionArn` |
| `appsync:UpdateDataSource` | `$.lambdaConfig.lambdaFunctionArn` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetDataSource` | `$.apiId`, `$.name` |
| `appsync:ListDataSources` | `$.apiId` |

### Mitigation.APPSYNC.GraphqlApi.6

An AWS AppSync GraphQL API should be accessed only by trusted identities

**Goal:** [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)

**Addresses:** [Threat.APPSYNC.GraphqlApi.8](#threatappsyncgraphqlapi8)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.15](#implementationappsyncgraphqlapi15), [ManagedControl.APPSYNC.GraphqlApi.3](#managedcontrolappsyncgraphqlapi3)

**Scoping** (for [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources)): An AWS AppSync GraphQL API supports an AWS RAM-generated resource-based policy that specifies who can access it through IAM authorization and what actions they can perform. The identity perimeter helps restrict access to your GraphQL APIs to principals in your organization and AWS services acting on your behalf.

**Configure via**

| Operation | Parameters |
|---|---|
| `ram:AssociateResourceShare` | `$.principals[*]` |
| `ram:CreateResourceShare` | `$.allowExternalPrincipals`, `$.principals[*]` |
| `ram:DisassociateResourceShare` | `$.principals[*]` |
| `ram:UpdateResourceShare` | `$.allowExternalPrincipals` |

**Verify via**

| Operation | Parameters |
|---|---|
| `ram:GetResourcePolicies` | `$.resourceArns[*]` |
| `ram:ListPrincipals` | `$.resourceArn` |

### Mitigation.APPSYNC.GraphqlApi.7

An AWS AppSync GraphQL API's resolver should have code governance workflows implemented to control the content of the code you provide

**Goal:** [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content)

**Addresses:** [Threat.APPSYNC.GraphqlApi.2](#threatappsyncgraphqlapi2)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.16](#implementationappsyncgraphqlapi16), [Implementation.APPSYNC.GraphqlApi.17](#implementationappsyncgraphqlapi17)

**Scoping** (for [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content)): Your AWS AppSync GraphQL API's resolver defines request and response handlers in JavaScript code or VTL mapping templates you provide through `CreateResolver` or `UpdateResolver`. AWS AppSync runs these handlers in its managed runtime, not within your Amazon VPC. Implementing code governance workflows helps you control the content of the custom code you provide.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateResolver` | `$.code`, `$.requestMappingTemplate`, `$.responseMappingTemplate` |
| `appsync:UpdateResolver` | `$.code`, `$.requestMappingTemplate`, `$.responseMappingTemplate` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetResolver` | `$.apiId`, `$.fieldName`, `$.typeName` |
| `appsync:ListResolvers` | `$.apiId`, `$.typeName` |

### Mitigation.APPSYNC.GraphqlApi.8

An AWS AppSync GraphQL API that uses OIDC or Amazon Cognito user pools to authenticate principals should be configured only with trusted OIDC identity providers and Amazon Cognito user pools

**Goal:** [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)

**Addresses:** [Threat.APPSYNC.GraphqlApi.5](#threatappsyncgraphqlapi5), [Threat.APPSYNC.GraphqlApi.9](#threatappsyncgraphqlapi9)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.18](#implementationappsyncgraphqlapi18), [Implementation.APPSYNC.GraphqlApi.19](#implementationappsyncgraphqlapi19)

**Scoping** (for [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration)): An AWS AppSync GraphQL API can authenticate callers of its GraphQL endpoints with tokens from the OIDC identity provider or Amazon Cognito user pool that its authorization modes designate. Configuring only trusted OIDC identity providers and Amazon Cognito user pools helps prevent an untrusted identity provider from being used to gain unintended access.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateGraphqlApi` | `$.additionalAuthenticationProviders[*].authenticationType`, `$.additionalAuthenticationProviders[*].openIDConnectConfig.clientId`, `$.additionalAuthenticationProviders[*].openIDConnectConfig.issuer`, `$.additionalAuthenticationProviders[*].userPoolConfig.appIdClientRegex`, `$.additionalAuthenticationProviders[*].userPoolConfig.awsRegion`, `$.additionalAuthenticationProviders[*].userPoolConfig.userPoolId`, `$.authenticationType`, `$.openIDConnectConfig.clientId`, `$.openIDConnectConfig.issuer`, `$.userPoolConfig.appIdClientRegex`, `$.userPoolConfig.awsRegion`, `$.userPoolConfig.userPoolId` |
| `appsync:UpdateGraphqlApi` | `$.additionalAuthenticationProviders[*].authenticationType`, `$.additionalAuthenticationProviders[*].openIDConnectConfig.clientId`, `$.additionalAuthenticationProviders[*].openIDConnectConfig.issuer`, `$.additionalAuthenticationProviders[*].userPoolConfig.appIdClientRegex`, `$.additionalAuthenticationProviders[*].userPoolConfig.awsRegion`, `$.additionalAuthenticationProviders[*].userPoolConfig.userPoolId`, `$.authenticationType`, `$.openIDConnectConfig.clientId`, `$.openIDConnectConfig.issuer`, `$.userPoolConfig.appIdClientRegex`, `$.userPoolConfig.awsRegion`, `$.userPoolConfig.userPoolId` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetGraphqlApi` | `$.apiId` |
| `appsync:ListGraphqlApis` | *(any parameter)* |

### Mitigation.APPSYNC.GraphqlApi.9

An AWS AppSync GraphQL API should be tagged with information that describes the owner and purpose

**Goal:** [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)

**Addresses:** [Threat.APPSYNC.GraphqlApi.4](#threatappsyncgraphqlapi4)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.20](#implementationappsyncgraphqlapi20), [Implementation.APPSYNC.GraphqlApi.21](#implementationappsyncgraphqlapi21), [Implementation.APPSYNC.GraphqlApi.22](#implementationappsyncgraphqlapi22)

**Scoping** (for [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose)): You tag your GraphQL API at creation through the `$.tags{key}` key-to-value map on `CreateGraphqlApi`, or afterwards by calling `TagResource` with the API's ARN. Owner and purpose tags help track ownership and the business function each GraphQL API supports.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateGraphqlApi` | `$.tags{key}` |
| `appsync:TagResource` | `$.tags{key}` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetGraphqlApi` | `$.apiId` |
| `appsync:ListTagsForResource` | `$.resourceArn` |

### Mitigation.APPSYNC.GraphqlApi.10

An AWS AppSync GraphQL API should have enhanced metrics and cache health metrics enabled to collect detailed CloudWatch metrics

**Goal:** [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)

**Addresses:** [Threat.APPSYNC.GraphqlApi.3](#threatappsyncgraphqlapi3), [Threat.APPSYNC.GraphqlApi.6](#threatappsyncgraphqlapi6)

**Implemented by:** [Implementation.APPSYNC.GraphqlApi.23](#implementationappsyncgraphqlapi23), [Implementation.APPSYNC.GraphqlApi.24](#implementationappsyncgraphqlapi24), [Implementation.APPSYNC.GraphqlApi.25](#implementationappsyncgraphqlapi25), [Implementation.APPSYNC.GraphqlApi.26](#implementationappsyncgraphqlapi26), [Implementation.APPSYNC.GraphqlApi.27](#implementationappsyncgraphqlapi27), [Implementation.APPSYNC.GraphqlApi.28](#implementationappsyncgraphqlapi28)

**Scoping** (for [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics)): Enhanced metrics, turned on through the `$.enhancedMetricsConfig.resolverLevelMetricsBehavior`, `$.enhancedMetricsConfig.dataSourceLevelMetricsBehavior` and `$.enhancedMetricsConfig.operationLevelMetricsConfig` settings, add resolver, data source and operation metrics for your AWS AppSync GraphQL API, and cache health metrics, turned on through your API cache's `$.healthMetricsConfig` setting, add the cache's EngineCPUUtilization and NetworkBandwidthOutAllowanceExceeded metrics. Collecting those metrics improves security visibility by providing finer-grained data for anomaly detection and incident response.

**Reference:** If another monitoring platform already collects equivalent detailed metrics for this resource, that platform can provide the same visibility for anomaly detection and incident response. Enable this feature when no equivalent collection is in place.

**Configure via**

| Operation | Parameters |
|---|---|
| `appsync:CreateApiCache` | `$.healthMetricsConfig` |
| `appsync:CreateDataSource` | `$.metricsConfig` |
| `appsync:CreateGraphqlApi` | `$.enhancedMetricsConfig.dataSourceLevelMetricsBehavior`, `$.enhancedMetricsConfig.operationLevelMetricsConfig`, `$.enhancedMetricsConfig.resolverLevelMetricsBehavior` |
| `appsync:CreateResolver` | `$.metricsConfig` |
| `appsync:UpdateApiCache` | `$.healthMetricsConfig` |
| `appsync:UpdateDataSource` | `$.metricsConfig` |
| `appsync:UpdateGraphqlApi` | `$.enhancedMetricsConfig.dataSourceLevelMetricsBehavior`, `$.enhancedMetricsConfig.operationLevelMetricsConfig`, `$.enhancedMetricsConfig.resolverLevelMetricsBehavior` |
| `appsync:UpdateResolver` | `$.metricsConfig` |

**Verify via**

| Operation | Parameters |
|---|---|
| `appsync:GetApiCache` | `$.apiId` |
| `appsync:GetDataSource` | `$.apiId`, `$.name` |
| `appsync:GetGraphqlApi` | `$.apiId` |
| `appsync:GetResolver` | `$.apiId`, `$.fieldName`, `$.typeName` |

### Mitigation.APPSYNC.SourceApiAssociation.1

IAM principals should be restricted to accessing only trusted AWS AppSync GraphQL API's source API association resources

**Goal:** [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)

**Addresses:** [Threat.APPSYNC.SourceApiAssociation.1](#threatappsyncsourceapiassociation1)

**Implemented by:** [Implementation.APPSYNC.SourceApiAssociation.1](#implementationappsyncsourceapiassociation1)

**Scoping** (for [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources)): An AWS RAM resource share on a GraphQL API in another account can grant your principals access to that GraphQL API's source API associations. When you associate a shared source API with your Merged API, its IAM execution role can also access the source API's fields at runtime. The resource perimeter helps restrict your identities to resources owned by your organization or by AWS services acting on your behalf.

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

### Implementation.APPSYNC.1

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.APPSYNC.1](#mitigationappsync1)

**Scoping** (for [Mitigation.APPSYNC.1](#mitigationappsync1)): This implementation guidance recommends using your VPC endpoint policy to govern AWS AppSync API calls made through the endpoint with the `aws:ResourceOrgID` condition key. As a result, calls to AWS AppSync resources outside your organization are restricted, while AWS services acting on your behalf (`aws:PrincipalIsAWSService`) remain exempt.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.APPSYNC.2

*Resource policy — Preventive*

Attaches to `AWS::EC2::VPCEndpoint` and governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:PrincipalIsAWSService` |
| `*` | `*` | `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |

**Implements:** [Mitigation.APPSYNC.2](#mitigationappsync2)

**Scoping** (for [Mitigation.APPSYNC.2](#mitigationappsync2)): This implementation guidance recommends governing AWS AppSync API calls with the `aws:PrincipalOrgID` condition key in your VPC endpoint policy, while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`). As a result, identities outside your organization are restricted from making AWS AppSync API calls through your network.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. Use `aws:PrincipalIsAWSService` to allow AWS services to use their service principals to send requests from your network. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [VPC endpoint policy sample: default data perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/vpc_endpoint_policies/default_endpoint_policy.json)

### Implementation.APPSYNC.Api.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::Api`: `$.EventConfig.LogConfig.CloudWatchLogsRoleArn`, `$.EventConfig.LogConfig.LogLevel`

**Implements:** [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1)

**Scoping** (for [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1)): This implementation guidance recommends validating that `$.EventConfig.LogConfig.CloudWatchLogsRoleArn`, the service role AWS AppSync assumes to publish logs, is set and that `$.EventConfig.LogConfig.LogLevel`, the logging level, is not `NONE` before provisioning. That check helps prevent an AWS AppSync API from being provisioned without configured request-level and handler logging to CloudWatch Logs, for reviewing request activity and handler errors.

### Implementation.APPSYNC.Api.2

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `appsync:CreateApi` — `$.eventConfig.logConfig.cloudWatchLogsRoleArn`, `$.eventConfig.logConfig.logLevel`
- `appsync:DeleteApi`
- `appsync:UpdateApi`
- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`

**Implements:** [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1)

**Scoping** (for [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1)): This implementation guidance recommends recording `UpdateApi` calls, which set `$.eventConfig.logConfig.cloudWatchLogsRoleArn`, the IAM service role for log delivery, and `$.eventConfig.logConfig.logLevel`, your Event API's log level. Recording these calls alongside `DeleteApi` and the `DeleteLogGroup`, `DeleteLogStream`, and `PutRetentionPolicy` calls on your API's log group helps you detect changes that disable or weaken request-level and handler logging or erase its log records. Recording `CreateApi` as well lets you detect an Event API created without this logging.

### Implementation.APPSYNC.Api.3

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::Api`: `$.configuration.EventConfig.LogConfig.CloudWatchLogsRoleArn`, `$.configuration.EventConfig.LogConfig.LogLevel`

**Implements:** [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1)

**Scoping** (for [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1)): This implementation guidance recommends reading `$.configuration.EventConfig.LogConfig.CloudWatchLogsRoleArn`, the IAM service role AWS AppSync assumes to publish logs, and `$.configuration.EventConfig.LogConfig.LogLevel`, your Event API's log level. Flagging Event APIs that lack a log configuration, or whose `NONE` log level captures no handler logs, helps you detect gaps in request-level and handler logging to CloudWatch Logs.

### Implementation.APPSYNC.Api.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::Api`: `$.EventConfig.LogConfig.CloudWatchLogsRoleArn`

**Implements:** [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2)

**Scoping** (for [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2)): This implementation guidance recommends validating the trust policy of `$.EventConfig.LogConfig.CloudWatchLogsRoleArn`, your AWS AppSync API's CloudWatch Logs service role, including source conditions on service principals, before provisioning. This helps prevent the AWS AppSync API from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.APPSYNC.Api.5

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `appsync:ListApis` with `$.nextToken`; check `$.apis[*].apiId`, `$.nextToken`
2. Call `appsync:GetApi` with `$.apiId`; check `$.api.eventConfig.logConfig.cloudWatchLogsRoleArn`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2)

**Scoping** (for [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2)): This implementation guidance recommends reading `$.api.eventConfig.logConfig.cloudWatchLogsRoleArn`, your API's CloudWatch Logs service role, then evaluating `$.Role.AssumeRolePolicyDocument`, that role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.APPSYNC.Api.6

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `appsync.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2)

**Scoping** (for [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2)): This implementation guidance recommends a trust policy that restricts assumption of your AWS AppSync API's CloudWatch Logs service role, `$.eventConfig.logConfig.cloudWatchLogsRoleArn`, to the `appsync.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS AppSync from assuming the role on behalf of APIs outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.APPSYNC.Api.7

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2)

**Scoping** (for [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your AWS AppSync API's CloudWatch Logs service role, `$.eventConfig.logConfig.cloudWatchLogsRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.APPSYNC.Api.8

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::Api`: `$.EventConfig.AuthProviders[*].AuthType`, `$.EventConfig.ConnectionAuthModes[*].AuthType`, `$.EventConfig.DefaultPublishAuthModes[*].AuthType`, `$.EventConfig.DefaultSubscribeAuthModes[*].AuthType`

**Implements:** [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3)

**Scoping** (for [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3)): This implementation guidance recommends validating that `$.EventConfig.AuthProviders[*].AuthType`, `$.EventConfig.ConnectionAuthModes[*].AuthType`, `$.EventConfig.DefaultPublishAuthModes[*].AuthType`, and `$.EventConfig.DefaultSubscribeAuthModes[*].AuthType`, the authorization types of your Event API's providers, connection modes, and default publish and subscribe modes, each include `AWS_IAM` before provisioning. This validation helps prevent an AWS AppSync Event API that relies only on API keys, Amazon Cognito user pools, OpenID Connect providers, or Lambda authorizers for connections, publishing, or subscriptions from being provisioned.

### Implementation.APPSYNC.Api.9

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::Api`: `$.configuration.EventConfig.AuthProviders[*].AuthType`, `$.configuration.EventConfig.ConnectionAuthModes[*].AuthType`, `$.configuration.EventConfig.DefaultPublishAuthModes[*].AuthType`, `$.configuration.EventConfig.DefaultSubscribeAuthModes[*].AuthType`

**Implements:** [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3)

**Scoping** (for [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3)): This implementation guidance recommends flagging an AWS AppSync API whose `$.configuration.EventConfig.ConnectionAuthModes[*].AuthType`, `$.configuration.EventConfig.DefaultPublishAuthModes[*].AuthType`, or `$.configuration.EventConfig.DefaultSubscribeAuthModes[*].AuthType`, the API's connection, default publish, and default subscribe authorization modes, includes an authorization type other than `AWS_IAM`. Flagging these AWS AppSync APIs helps you detect where clients can connect, publish, or subscribe without IAM permissions for `appsync:EventConnect`, `appsync:EventPublish`, or `appsync:EventSubscribe`.

### Implementation.APPSYNC.Api.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::Api`: `$.EventConfig.AuthProviders[*].AuthType`, `$.EventConfig.AuthProviders[*].OpenIDConnectConfig.Issuer`, `$.EventConfig.AuthProviders[*].OpenIDConnectConfig.ClientId`, `$.EventConfig.AuthProviders[*].CognitoConfig.UserPoolId`, `$.EventConfig.AuthProviders[*].CognitoConfig.AwsRegion`, `$.EventConfig.AuthProviders[*].CognitoConfig.AppIdClientRegex`

**Implements:** [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4)

**Scoping** (for [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4)): This implementation guidance recommends validating `$.EventConfig.AuthProviders[*].OpenIDConnectConfig.Issuer` and `$.EventConfig.AuthProviders[*].CognitoConfig.UserPoolId`, the OIDC identity provider and Amazon Cognito user pool whose tokens authenticate clients to your Event API, before provisioning. Requiring trusted OIDC identity providers and Amazon Cognito user pools helps prevent an AWS AppSync API that designates an untrusted provider from being provisioned.

### Implementation.APPSYNC.Api.11

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::Api`: `$.configuration.EventConfig.AuthProviders[*].AuthType`, `$.configuration.EventConfig.AuthProviders[*].OpenIDConnectConfig.Issuer`, `$.configuration.EventConfig.AuthProviders[*].OpenIDConnectConfig.ClientId`, `$.configuration.EventConfig.AuthProviders[*].CognitoConfig.UserPoolId`, `$.configuration.EventConfig.AuthProviders[*].CognitoConfig.AwsRegion`, `$.configuration.EventConfig.AuthProviders[*].CognitoConfig.AppIdClientRegex`

**Implements:** [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4)

**Scoping** (for [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4)): This implementation guidance recommends reading `$.configuration.EventConfig.AuthProviders[*].OpenIDConnectConfig.Issuer` and `$.configuration.EventConfig.AuthProviders[*].CognitoConfig.UserPoolId` and `$.configuration.EventConfig.AuthProviders[*].CognitoConfig.AwsRegion`, the OpenID Connect (OIDC) issuer and Amazon Cognito user pool whose tokens your AWS AppSync Event API accepts to authenticate clients that connect, publish, and subscribe. Flagging an Event API whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access.

### Implementation.APPSYNC.Api.12

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::Api`: `$.Tags[*].Key`

**Implements:** [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5)

**Scoping** (for [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an AWS AppSync API that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.APPSYNC.Api.13

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::Api`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5)

**Scoping** (for [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each AWS AppSync API and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each AWS AppSync API to an accountable owner and the business function it supports.

### Implementation.APPSYNC.Api.14

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `appsync:CreateApi` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `appsync:TagResource` | `arn:aws:appsync:*:*:apis/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `appsync:UntagResource` | `arn:aws:appsync:*:*:apis/*` | `aws:TagKeys` |

**Implements:** [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5)

**Scoping** (for [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5)): This implementation guidance recommends restricting `appsync:CreateApi` and `appsync:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS AppSync API without the owner and purpose tag keys, or removing them through `appsync:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.APPSYNC.ChannelNamespace.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::ChannelNamespace`: `$.PublishAuthModes[*].AuthType`, `$.SubscribeAuthModes[*].AuthType`

**Implements:** [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1)

**Scoping** (for [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1)): This implementation guidance recommends validating that `$.PublishAuthModes[*].AuthType` and `$.SubscribeAuthModes[*].AuthType`, the publish and subscribe authorization types for your channel namespace, each include `AWS_IAM` before provisioning. This validation helps prevent a channel namespace that relies only on non-IAM authorization, such as API keys, for publishing or subscribing from being provisioned.

### Implementation.APPSYNC.ChannelNamespace.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::ChannelNamespace`: `$.configuration.PublishAuthModes[*].AuthType`, `$.configuration.SubscribeAuthModes[*].AuthType`

**Implements:** [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1)

**Scoping** (for [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1)): This implementation guidance recommends flagging a channel namespace whose `$.configuration.PublishAuthModes[*].AuthType` or `$.configuration.SubscribeAuthModes[*].AuthType`, the namespace-level publish or subscribe authorization types, includes a value other than `AWS_IAM`. Flagging these channel namespaces helps you detect where clients can publish or subscribe without being granted `appsync:EventPublish` or `appsync:EventSubscribe` in an IAM policy.

### Implementation.APPSYNC.ChannelNamespace.3

*Guidance — Directive*

Implement code governance workflows to help keep unvetted or unapproved code out of the event handlers of your AWS AppSync channel namespace. AWS AppSync runs the `onPublish` and `onSubscribe` JavaScript in `$.codeHandlers` on its APPSYNC_JS runtime as clients publish and subscribe. Because you cannot run this code within your VPC, you cannot network-isolate its execution environment. Controlling which code is allowed to run is therefore the primary compensating control. AWS AppSync does not offer a code-signing or provenance check for handler code. The code that reaches `$.codeHandlers` is the code that runs.

Route all handler code through a controlled deployment pipeline. Require code review and approval before deployment. Deploy only from approved source repositories or artifact stores by using CI/CD automation. For example, AWS CloudFormation can load handler code from an approved Amazon S3 location through the `CodeS3Location` property of `AWS::AppSync::ChannelNamespace`. Restrict the `appsync:CreateChannelNamespace` and `appsync:UpdateChannelNamespace` permissions to the IAM role that your pipeline uses. This helps prevent other IAM principals from changing handler code outside the pipeline.

If your namespace's handlers call AWS Lambda functions, or use a direct Lambda integration, apply native code-integrity features to that function code. Lambda code signing configurations with AWS Signer help verify that code deployed to those functions is signed by trusted publishers. For functions packaged as container images, Amazon ECR basic scanning or enhanced scanning with Amazon Inspector helps detect known vulnerabilities. Your pipeline can use those findings to block an image before it runs.

Complement the workflow with static analysis and secrets scanning in your pipeline, for example by using third-party scanners. These scans help catch vulnerable code or embedded credentials before the code reaches your namespace.

- [Configuring code signing for AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/configuration-codesigning.html)
- [What is AWS Signer?](https://docs.aws.amazon.com/signer/latest/developerguide/Welcome.html)
- [Image scanning in Amazon ECR](https://docs.aws.amazon.com/AmazonECR/latest/userguide/image-scanning.html)

**Implements:** [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2)

**Scoping** (for [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2)): This implementation guidance recommends deploying `$.codeHandlers`, the event handler code that AWS AppSync runs for your channel namespace, only through a controlled deployment pipeline. AWS AppSync offers no code-signing check for this code and cannot run it in your VPC. Pipeline review, scanning, and restricted deployment permissions therefore help keep unvetted code from running.

### Implementation.APPSYNC.ChannelNamespace.4

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `appsync:CreateChannelNamespace`, `appsync:UpdateChannelNamespace` | `*` | `aws:PrincipalTag/${TagKey}` (alternatives: `aws:PrincipalArn`) |

**Implements:** [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2)

**Scoping** (for [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2)): This implementation guidance recommends applying the `aws:PrincipalTag/${TagKey}` condition key in a service control policy (SCP) to govern `appsync:CreateChannelNamespace` and `appsync:UpdateChannelNamespace`. These actions authorize the calls that set `$.codeHandlers`, the onPublish and onSubscribe handler code that AWS AppSync runs for your channel namespace. As a result, IAM principals without your approval tag are restricted from these actions, which helps keep handler code within your code governance workflow.

**Reference:** To restrict access to select principals, use the `aws:PrincipalArn` or `aws:PrincipalTag/tag-key` condition keys. Use `aws:PrincipalArn` to specify the Amazon Resource Names (ARNs) of the principals. Those ARNs can follow a naming convention or an IAM path that scopes the restriction to a set of principals without enumerating each one. Use `aws:PrincipalTag/tag-key` to identify those principals by a tag attached to them. Choose the condition key that matches your IAM policy management strategy.

### Implementation.APPSYNC.ChannelNamespace.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::ChannelNamespace`: `$.Tags[*].Key`

**Implements:** [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3)

**Scoping** (for [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent a channel namespace that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.APPSYNC.ChannelNamespace.6

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::ChannelNamespace`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3)

**Scoping** (for [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each AWS AppSync channel namespace and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each AWS AppSync channel namespace to an accountable owner and the business function it supports.

### Implementation.APPSYNC.ChannelNamespace.7

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `appsync:CreateChannelNamespace` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `appsync:TagResource` | `arn:aws:appsync:*:*:apis/*/channelNamespace/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `appsync:UntagResource` | `arn:aws:appsync:*:*:apis/*/channelNamespace/*` | `aws:TagKeys` |

**Implements:** [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3)

**Scoping** (for [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3)): This implementation guidance recommends restricting `appsync:CreateChannelNamespace` and `appsync:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS AppSync API's channel namespace without the owner and purpose tag keys, or removing them through `appsync:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.APPSYNC.DomainName.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::DomainName`: `$.Tags[*].Key`

**Implements:** [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1)

**Scoping** (for [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an AWS AppSync domain name that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.APPSYNC.DomainName.2

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::DomainName`: `$.configuration.Tags[*].Key`

**Implements:** [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1)

**Scoping** (for [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1)): This implementation guidance recommends reading `$.configuration.Tags[*].Key` on each AWS AppSync domain name and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each AWS AppSync domain name to an accountable owner and the business function it supports.

### Implementation.APPSYNC.DomainName.3

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `appsync:CreateDomainName` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `appsync:TagResource` | `arn:aws:appsync:*:*:domainnames/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `appsync:UntagResource` | `arn:aws:appsync:*:*:domainnames/*` | `aws:TagKeys` |

**Implements:** [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1)

**Scoping** (for [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1)): This implementation guidance recommends restricting `appsync:CreateDomainName` and `appsync:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS AppSync domain name without the owner and purpose tag keys, or removing them through `appsync:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.APPSYNC.GraphqlApi.1

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::GraphQLApi`: `$.LogConfig.CloudWatchLogsRoleArn`, `$.LogConfig.FieldLogLevel`, `$.LogConfig.ExcludeVerboseContent`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)): This implementation guidance recommends validating that `$.LogConfig.CloudWatchLogsRoleArn` (the log delivery role) is set, `$.LogConfig.FieldLogLevel` (the field logging level) is not `NONE`, and `$.LogConfig.ExcludeVerboseContent` (the verbose-content exclusion) is not `true` before provisioning. That check helps prevent an AWS AppSync GraphQL API from being provisioned without configured request-level and field-level logging to CloudWatch Logs, which lets you review its requests and field-level errors.

### Implementation.APPSYNC.GraphqlApi.2

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `appsync:CreateGraphqlApi` — `$.logConfig.cloudWatchLogsRoleArn`, `$.logConfig.excludeVerboseContent`, `$.logConfig.fieldLogLevel`
- `appsync:UpdateGraphqlApi`
- `cloudwatch-logs:DeleteLogGroup` — `$.logGroupName`
- `cloudwatch-logs:DeleteLogStream` — `$.logGroupName`
- `cloudwatch-logs:PutRetentionPolicy` — `$.logGroupName`, `$.retentionInDays`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)): This implementation guidance recommends recording `UpdateGraphqlApi` calls, which set the GraphQL API's log configuration through `$.logConfig.cloudWatchLogsRoleArn` (the service role AWS AppSync assumes to publish logs), `$.logConfig.fieldLogLevel` (the field resolver log level) and `$.logConfig.excludeVerboseContent` (whether verbose request-level content is excluded). Recording these calls alongside the CloudWatch Logs `DeleteLogGroup`, `DeleteLogStream` and `PutRetentionPolicy` calls on the GraphQL API's log group helps you detect changes that disable or weaken request-level and field-level logging or erase its log records. Recording `CreateGraphqlApi` as well lets you detect a GraphQL API created without this logging.

### Implementation.APPSYNC.GraphqlApi.3

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::GraphQLApi`: `$.configuration.LogConfig.CloudWatchLogsRoleArn`, `$.configuration.LogConfig.FieldLogLevel`, `$.configuration.LogConfig.ExcludeVerboseContent`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)): This implementation guidance recommends reading `$.configuration.LogConfig.CloudWatchLogsRoleArn`, the service role that AWS AppSync assumes to publish logs, `$.configuration.LogConfig.FieldLogLevel`, the field resolver log level, and `$.configuration.LogConfig.ExcludeVerboseContent`, the setting that excludes verbose request-level content, from each GraphQL API's configuration item. Flagging GraphQL APIs that have no logging service role, a field log level of `NONE`, or verbose content excluded helps you detect gaps in request-level and field-level logging to CloudWatch Logs.

### Implementation.APPSYNC.GraphqlApi.4

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::DataSource`: `$.ServiceRoleArn`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)): This implementation guidance recommends validating the trust policy of `$.ServiceRoleArn`, your GraphQL API's data source service role, including source conditions on service principals, before provisioning. This helps prevent the GraphQL API from being provisioned when that trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain.

The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.APPSYNC.GraphqlApi.5

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::GraphQLApi`: `$.LogConfig.CloudWatchLogsRoleArn`, `$.MergedApiExecutionRoleArn`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)): This implementation guidance recommends validating the trust policies of `$.LogConfig.CloudWatchLogsRoleArn` and `$.MergedApiExecutionRoleArn`, your GraphQL API's CloudWatch Logs service role and Merged API execution role, including source conditions on service principals, before provisioning. This helps prevent the GraphQL API from being provisioned when any trust policy can grant public access, or role assumption beyond the reference policies you maintain.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks.

Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain.

The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository.

The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.APPSYNC.GraphqlApi.6

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `appsync:ListGraphqlApis` with `$.nextToken`; check `$.graphqlApis[*].apiId`, `$.graphqlApis[*].logConfig.cloudWatchLogsRoleArn`, `$.graphqlApis[*].mergedApiExecutionRoleArn`, `$.nextToken`
2. Call `appsync:ListDataSources` with `$.apiId`, `$.nextToken`; check `$.dataSources[*].serviceRoleArn`, `$.nextToken`
3. Call `iam:GetRole` with `$.RoleName`; check `$.Role.AssumeRolePolicyDocument`
4. Call `accessanalyzer:CheckNoPublicAccess` with `$.policyDocument`, `$.resourceType` = `AWS::IAM::AssumeRolePolicyDocument`; check `$.result` = `PASS`
5. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`
6. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result` = `PASS`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)): This implementation guidance recommends reading `$.dataSources[*].serviceRoleArn` and `$.graphqlApis[*].logConfig.cloudWatchLogsRoleArn` and `$.graphqlApis[*].mergedApiExecutionRoleArn`, your GraphQL API's data source service role, CloudWatch Logs service role, and Merged API execution role, then evaluating `$.Role.AssumeRolePolicyDocument`, each role's trust policy, with IAM Access Analyzer. Flagging trust policies that allow public role assumption, or assumption beyond your reference policies, helps you detect overly permissive role assumption.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoPublicAccess`, `CheckNoNewAccess`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant public access or grant new access beyond a reference policy you maintain. The first reference policy for `CheckNoNewAccess` allowlists the principals this role's trust policy may grant assumption to. The check fails when the trust policy grants role assumption beyond that allowlist. Example reference policies for role trust policies are available in the IAM Access Analyzer custom policy checks samples repository. The second reference policy for `CheckNoNewAccess` encodes the source conditions you accept when the service principal assumes the role: one role-assumption statement per accepted combination of the `aws:SourceArn`, `aws:SourceAccount`, `aws:SourceOrgID`, or `aws:SourceOrgPaths` condition keys, with placeholders for your account, organization, and resource values. The check fails when the trust policy grants role assumption that no statement of the reference allows, including grants that omit the condition keys or weaken them with `IfExists`.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.APPSYNC.GraphqlApi.7

*IAM role trust policy — Preventive*

Governs the IAM role trust policy statements below (the role is the resource).

| Principal | Actions | Condition keys |
|---|---|---|
| `appsync.amazonaws.com` | `sts:AssumeRole` | `aws:SourceAccount` (alternatives: `aws:SourceOrgID`, `aws:SourceOrgPaths`), `aws:SourceArn` |

**Implements:** [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)): This implementation guidance recommends a trust policy that restricts assumption of your AWS AppSync GraphQL API's CloudWatch Logs service role, `$.logConfig.cloudWatchLogsRoleArn`, to the `appsync.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS AppSync from assuming the role on behalf of GraphQL APIs outside the sources you specify.

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)): This implementation guidance recommends a trust policy that restricts assumption of your AWS AppSync GraphQL API's Merged API execution role, `$.mergedApiExecutionRoleArn`, to the `appsync.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS AppSync from assuming the role on behalf of GraphQL APIs outside the sources you specify.

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)): This implementation guidance recommends a trust policy that restricts assumption of your AWS AppSync GraphQL API's data source service role, `$.serviceRoleArn`, to the `appsync.amazonaws.com` service principal with the `aws:SourceArn` and `aws:SourceAccount` condition keys. These conditions help prevent AWS AppSync from assuming the role on behalf of GraphQL APIs outside the sources you specify.

**Reference:** Confirm that IAM role trust policies grant access only to the AWS service principals you intend. Review the `Principal` element of each policy and verify it names only the service principals your workload requires. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)

### Implementation.APPSYNC.GraphqlApi.8

*Resource control policy (RCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:PrincipalOrgID` (alternatives: `aws:PrincipalAccount`, `aws:PrincipalOrgPaths`) |
| `sts:AssumeRole` | `*` | `aws:PrincipalIsAWSService`, `aws:SourceAccount`, `aws:SourceOrgID` (alternatives: `aws:SourceOrgPaths`) |

**Implements:** [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2)): This implementation guidance recommends restricting `sts:AssumeRole` with the `aws:PrincipalOrgID` condition key in a resource control policy (RCP), while exempting AWS services acting on your behalf (`aws:PrincipalIsAWSService`) and scoping those service requests with `aws:SourceOrgID`. These conditions help prevent principals outside your organization from assuming your GraphQL API's data source service, CloudWatch Logs service, and Merged API execution roles, `$.serviceRoleArn` and `$.logConfig.cloudWatchLogsRoleArn` and `$.mergedApiExecutionRoleArn`.

**Reference:** To restrict access to trusted identities, use the `aws:PrincipalOrgID`, `aws:PrincipalOrgPaths`, or `aws:PrincipalAccount` condition keys. These scope access to IAM principals within a particular organization, specific organizational units, or a specific AWS account, respectively. These keys do not contain your organization or account values for requests by AWS service principals, so apply them only when `aws:PrincipalIsAWSService` is `false`. As a defense-in-depth measure, use the `aws:SourceOrgID`, `aws:SourceOrgPaths`, `aws:SourceAccount`, or `aws:SourceArn` condition keys to restrict service access to your roles. These scope access performed on behalf of resources within a particular organization, specific organizational units, a specific AWS account, or a particular resource, respectively. Apply them only when `aws:PrincipalIsAWSService` is `true`. Also require that `aws:SourceAccount` is present in the request context, because not every service integration populates these keys. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing an identity perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-identity)
- [RCP sample: identity perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/resource_control_policies/identity_perimeter_rcp.json)

### Implementation.APPSYNC.GraphqlApi.9

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.APPSYNC.GraphqlApi.3](#mitigationappsyncgraphqlapi3)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.3](#mitigationappsyncgraphqlapi3)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern AWS AppSync API calls. As a result, your identities are restricted from invoking or associating GraphQL APIs outside your organization, except through non-IAM authorization such as API keys.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### Implementation.APPSYNC.GraphqlApi.10

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::GraphQLApi`: `$.AuthenticationType`, `$.AdditionalAuthenticationProviders[*].AuthenticationType`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4)): This implementation guidance recommends validating that `$.AuthenticationType`, the default authorization mode of your GraphQL API, is `AWS_IAM` or that `$.AdditionalAuthenticationProviders[*].AuthenticationType` includes `AWS_IAM` before provisioning. This validation helps prevent a GraphQL API that relies only on API key, Amazon Cognito user pool, OpenID Connect, or Lambda authorization from being provisioned.

### Implementation.APPSYNC.GraphqlApi.11

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::GraphQLApi`: `$.configuration.AuthenticationType`, `$.configuration.AdditionalAuthenticationProviders[*].AuthenticationType`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4)): This implementation guidance recommends flagging a GraphQL API whose `$.configuration.AuthenticationType` or `$.configuration.AdditionalAuthenticationProviders[*].AuthenticationType`, its default and additional authorization modes, includes an authorization type other than `AWS_IAM`. Flagging these GraphQL APIs helps you detect where callers with API keys or tokens can run GraphQL operations without IAM policies that grant `appsync:GraphQL`.

### Implementation.APPSYNC.GraphqlApi.12

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::DataSource`: `$.LambdaConfig.LambdaFunctionArn`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5)): This implementation guidance recommends validating `$.LambdaConfig.LambdaFunctionArn`, the Lambda function ARN for your data source, before provisioning. That check helps prevent an AWS AppSync GraphQL API's data source from being provisioned with a Lambda function ARN outside your organization's trust boundary.

**Data perimeter** (for [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5)): The Lambda configuration of `AWS::AppSync::DataSource` accepts the ARN of a Lambda function in your account or in another account. A CloudFormation Hook that checks `$.LambdaConfig.LambdaFunctionArn` helps prevent developers from provisioning a data source with a Lambda function outside your organization.
- [AWS::AppSync::DataSource (CloudFormation Template Reference)](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-appsync-datasource.html)
- [AWS::AppSync::DataSource LambdaConfig property (CloudFormation Template Reference)](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-appsync-datasource.html#cfn-appsync-datasource-lambdaconfig)
- [AWS::AppSync::DataSource (CloudFormation User Guide)](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-appsync-datasource.html)
- [AWS::AppSync::DataSource LambdaConfig property (CloudFormation User Guide)](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-resource-appsync-datasource.html#cfn-appsync-datasource-lambdaconfig)

### Implementation.APPSYNC.GraphqlApi.13

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `appsync:CreateDataSource` — `$.lambdaConfig.lambdaFunctionArn`
- `appsync:UpdateDataSource` — `$.lambdaConfig.lambdaFunctionArn`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5)): This implementation guidance recommends recording `CreateDataSource` and `UpdateDataSource` calls together with `$.lambdaConfig.lambdaFunctionArn`, the Lambda function that AWS AppSync invokes for the data source's resolvers. Recording those calls helps you detect a GraphQL API configured with a Lambda function ARN outside your organization, to which it sends resolver request payloads.

**Data perimeter** (for [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5)): Monitoring `CreateDataSource` and `UpdateDataSource` management events for the `$.lambdaConfig.lambdaFunctionArn` request parameter helps you detect data sources configured with a Lambda function outside your organization. When you detect one, you can remediate with the responsive controls of your choice.
- [CreateDataSource lambdaConfig request parameter](https://docs.aws.amazon.com/appsync/latest/APIReference/API_CreateDataSource.html#appsync-CreateDataSource-request-lambdaConfig)
- [AWS AppSync CreateDataSource API reference](https://docs.aws.amazon.com/appsync/latest/APIReference/API_CreateDataSource.html)
- [UpdateDataSource lambdaConfig request parameter](https://docs.aws.amazon.com/appsync/latest/APIReference/API_UpdateDataSource.html#appsync-UpdateDataSource-request-lambdaConfig)
- [AWS AppSync UpdateDataSource API reference](https://docs.aws.amazon.com/appsync/latest/APIReference/API_UpdateDataSource.html)

### Implementation.APPSYNC.GraphqlApi.14

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::DataSource`: `$.configuration.Type`, `$.configuration.LambdaConfig.LambdaFunctionArn`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5)): This implementation guidance recommends reading `$.configuration.LambdaConfig.LambdaFunctionArn`, the Lambda function AWS AppSync invokes to resolve fields, recorded on each AWS AppSync GraphQL API data source whose `$.configuration.Type`, the data source type, is `AWS_LAMBDA`. Flagging a Lambda function ARN you have not designated as trusted helps you detect resolver payloads sent to functions outside your trusted set.

### Implementation.APPSYNC.GraphqlApi.15

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `appsync:ListGraphqlApis` with `$.owner` = `CURRENT_ACCOUNT`, `$.nextToken`; check `$.graphqlApis[*].arn`, `$.nextToken`
2. Call `ram:GetResourcePolicies` with `$.resourceArns[*]`, `$.nextToken`; check `$.policies[*]`, `$.nextToken`
3. Call `accessanalyzer:CheckNoNewAccess` with `$.newPolicyDocument`, `$.existingPolicyDocument`, `$.policyType` = `RESOURCE_POLICY`; check `$.result`
4. Call `accessanalyzer:CheckAccessNotGranted` with `$.policyDocument`, `$.policyType` = `RESOURCE_POLICY`, `$.access[*].actions[*]`; check `$.result`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.6](#mitigationappsyncgraphqlapi6)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.6](#mitigationappsyncgraphqlapi6)): This implementation guidance recommends reading `$.policies[*]`, each resource-based policy that AWS RAM attaches to your GraphQL API, and evaluating it for access beyond your reference policy and for permissions you specify. Flagging those grants helps you detect IAM-authorized access to your GraphQL API that extends beyond trusted identities.

**Reference:** This implementation recommends using IAM Access Analyzer custom policy checks. Custom policy checks (`CheckNoNewAccess`, `CheckAccessNotGranted`) use automated reasoning to provide a higher level of assurance. They provably verify that a policy does not grant new access beyond a reference policy you maintain or grant specified permissions. The reference policy for `CheckNoNewAccess` allowlists the principals that may be granted access to the resource. The check fails when the resource-based policy grants access beyond that allowlist. Example reference policies for resource-based policies are available in the IAM Access Analyzer custom policy checks samples repository.
- [IAM Access Analyzer custom policy checks](https://docs.aws.amazon.com/IAM/latest/UserGuide/access-analyzer-custom-policy-checks.html)
- [IAM Access Analyzer custom policy checks samples](https://github.com/aws-samples/iam-access-analyzer-custom-policy-check-samples)

### Implementation.APPSYNC.GraphqlApi.16

*Guidance — Directive*

Implement a code governance workflow so that only vetted, approved code reaches the resolvers of your AWS AppSync GraphQL API. Resolver code is the `APPSYNC_JS` code or the Apache Velocity Template Language (VTL) mapping templates that define how your API resolves a field. A pipeline resolver also runs the code of the functions it lists, which you save through `CreateFunction` and `UpdateFunction`. AWS AppSync runs this code in its managed runtime, and you can't run it within your Amazon VPC. Controlling which code runs is therefore your primary compensating control.

Route all resolver code through a controlled deployment pipeline. Keep the code in approved source repositories, and require code review and approval before deployment. Deploy resolver changes only from those repositories through CI/CD automation. Restrict direct, ad-hoc resolver changes by individual principals outside the pipeline. Because the `appsync:CreateResolver`, `appsync:UpdateResolver`, `appsync:CreateFunction`, and `appsync:UpdateFunction` actions don't support resource-level permissions, grant them only to the identities that your pipeline uses. A Merged API imports its resolvers from its associated source APIs. With auto-merge, a resolver update in a source API also updates the Merged API. Apply the same workflow to each source API.

AWS AppSync doesn't offer a native code-signing feature for resolver code. For AWS Lambda functions that your API invokes as data sources or authorizers, use Lambda code signing with AWS Signer to verify code integrity. Complement the workflow with static analysis and secrets scanning in your pipeline. These checks help catch vulnerable code or embedded credentials before the code reaches your resolvers.

- [Configuring code signing for AWS Lambda](https://docs.aws.amazon.com/lambda/latest/dg/configuration-codesigning.html)
- [What is AWS Signer?](https://docs.aws.amazon.com/signer/latest/developerguide/Welcome.html)

**Implements:** [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7)): This implementation guidance recommends routing resolver code through a reviewed CI/CD pipeline before `CreateResolver` or `UpdateResolver` saves it to your GraphQL API. That code is `$.code`, the resolver's `APPSYNC_JS` handlers, or `$.requestMappingTemplate` and `$.responseMappingTemplate`, its VTL mapping templates. Because AWS AppSync runs this code outside your VPC and offers no native code signing, the pipeline helps you govern what your resolvers run.

### Implementation.APPSYNC.GraphqlApi.17

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `appsync:CreateFunction`, `appsync:CreateResolver`, `appsync:UpdateFunction`, `appsync:UpdateResolver` | `*` | `aws:PrincipalTag/${TagKey}` (alternatives: `aws:PrincipalArn`) |

**Implements:** [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7)): This implementation guidance recommends applying the `aws:PrincipalTag/${TagKey}` condition key in a service control policy (SCP) to govern `appsync:CreateResolver`, `appsync:UpdateResolver`, `appsync:CreateFunction`, and `appsync:UpdateFunction`. These conditions help keep changes to resolver code and to the pipeline function code that resolvers run within your code governance workflow by restricting them to principals that carry your approval tag. You can use the `aws:PrincipalArn` condition key instead to match approved principal ARNs.

**Reference:** To restrict access to select principals, use the `aws:PrincipalArn` or `aws:PrincipalTag/tag-key` condition keys. Use `aws:PrincipalArn` to specify the Amazon Resource Names (ARNs) of the principals. Those ARNs can follow a naming convention or an IAM path that scopes the restriction to a set of principals without enumerating each one. Use `aws:PrincipalTag/tag-key` to identify those principals by a tag attached to them. Choose the condition key that matches your IAM policy management strategy.

### Implementation.APPSYNC.GraphqlApi.18

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::GraphQLApi`: `$.AuthenticationType`, `$.OpenIDConnectConfig.Issuer`, `$.OpenIDConnectConfig.ClientId`, `$.UserPoolConfig.UserPoolId`, `$.UserPoolConfig.AwsRegion`, `$.UserPoolConfig.AppIdClientRegex`, `$.AdditionalAuthenticationProviders[*].AuthenticationType`, `$.AdditionalAuthenticationProviders[*].OpenIDConnectConfig.Issuer`, `$.AdditionalAuthenticationProviders[*].OpenIDConnectConfig.ClientId`, `$.AdditionalAuthenticationProviders[*].UserPoolConfig.UserPoolId`, `$.AdditionalAuthenticationProviders[*].UserPoolConfig.AwsRegion`, `$.AdditionalAuthenticationProviders[*].UserPoolConfig.AppIdClientRegex`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8)): This implementation guidance recommends validating `$.OpenIDConnectConfig.Issuer`, `$.UserPoolConfig.UserPoolId`, `$.AdditionalAuthenticationProviders[*].OpenIDConnectConfig.Issuer`, and `$.AdditionalAuthenticationProviders[*].UserPoolConfig.UserPoolId`, the OpenID Connect (OIDC) providers and Amazon Cognito user pools that authenticate callers to your AWS AppSync GraphQL API, before provisioning. Requiring trusted OIDC identity providers and Amazon Cognito user pools helps prevent a GraphQL API that designates an untrusted provider from being provisioned.

### Implementation.APPSYNC.GraphqlApi.19

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::GraphQLApi`: `$.configuration.AuthenticationType`, `$.configuration.OpenIDConnectConfig.Issuer`, `$.configuration.OpenIDConnectConfig.ClientId`, `$.configuration.UserPoolConfig.UserPoolId`, `$.configuration.UserPoolConfig.AwsRegion`, `$.configuration.UserPoolConfig.AppIdClientRegex`, `$.configuration.AdditionalAuthenticationProviders[*].AuthenticationType`, `$.configuration.AdditionalAuthenticationProviders[*].OpenIDConnectConfig.Issuer`, `$.configuration.AdditionalAuthenticationProviders[*].OpenIDConnectConfig.ClientId`, `$.configuration.AdditionalAuthenticationProviders[*].UserPoolConfig.UserPoolId`, `$.configuration.AdditionalAuthenticationProviders[*].UserPoolConfig.AwsRegion`, `$.configuration.AdditionalAuthenticationProviders[*].UserPoolConfig.AppIdClientRegex`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8)): This implementation guidance recommends reading `$.configuration.OpenIDConnectConfig.Issuer`, `$.configuration.UserPoolConfig.UserPoolId`, `$.configuration.AdditionalAuthenticationProviders[*].OpenIDConnectConfig.Issuer`, and `$.configuration.AdditionalAuthenticationProviders[*].UserPoolConfig.UserPoolId`, the OpenID Connect (OIDC) issuers and Amazon Cognito user pools that authenticate callers to your GraphQL API. Flagging a GraphQL API whose recorded provider you do not trust helps you detect an authentication path that could allow unintended access.

### Implementation.APPSYNC.GraphqlApi.20

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::GraphQLApi`: `$.Tags[*].Key`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9)): This implementation guidance recommends validating, before provisioning, that `$.Tags[*].Key` declares owner and purpose tags. Requiring those tags helps prevent an AWS AppSync GraphQL API that omits them from being provisioned and helps keep ownership and business function attributable.

### Implementation.APPSYNC.GraphqlApi.21

*AWS Config rule — Detective*

A change-triggered rule that evaluates configuration item properties on change.

- `AWS::AppSync::GraphQLApi`: `$.tags[*].key`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9)): This implementation guidance recommends reading `$.tags[*].key` on each GraphQL API and flagging any that omit your required owner and purpose tag keys. Surfacing those resources helps you attribute each GraphQL API to an accountable owner and the business function it supports.

### Implementation.APPSYNC.GraphqlApi.22

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `appsync:CreateGraphqlApi` | `*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `appsync:TagResource` | `arn:aws:appsync:*:*:apis/*` | `aws:RequestTag/owner`, `aws:RequestTag/purpose`, `aws:TagKeys` |
| `appsync:UntagResource` | `arn:aws:appsync:*:*:apis/*` | `aws:TagKeys` |

**Implements:** [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9)): This implementation guidance recommends restricting `appsync:CreateGraphqlApi` and `appsync:TagResource` with the `aws:RequestTag/owner`, `aws:RequestTag/purpose`, and `aws:TagKeys` condition keys in a service control policy (SCP). These conditions help prevent creating or tagging an AWS AppSync GraphQL API without the owner and purpose tag keys, or removing them through `appsync:UntagResource`.

**Reference:** Use `aws:RequestTag/owner` and `aws:RequestTag/purpose` so that a request omitting either one is denied. Use `aws:TagKeys` to require each key in its exact case because the tag-key portion of `aws:RequestTag/tag-key` is not case-sensitive. Also use `aws:TagKeys` on the untag action so that a request removing either key is denied.

### Implementation.APPSYNC.GraphqlApi.23

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::ApiCache`: `$.HealthMetricsConfig`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)): This implementation guidance recommends validating `$.HealthMetricsConfig`, the cache health metrics setting, set to `ENABLED` before provisioning. That validation helps address the mitigation by preventing an AWS AppSync GraphQL API's cache from being provisioned without detailed CloudWatch metrics.

### Implementation.APPSYNC.GraphqlApi.24

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::DataSource`: `$.MetricsConfig`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)): This implementation guidance recommends validating `$.MetricsConfig`, the enhanced data source metrics setting that AWS AppSync uses when the GraphQL API's data source metrics behavior is `PER_DATA_SOURCE_METRICS`, set to `ENABLED` before provisioning. That validation helps address the mitigation by preventing an AWS AppSync GraphQL API's data source from being provisioned without detailed CloudWatch metrics.

### Implementation.APPSYNC.GraphqlApi.25

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::GraphQLApi`: `$.EnhancedMetricsConfig.ResolverLevelMetricsBehavior`, `$.EnhancedMetricsConfig.DataSourceLevelMetricsBehavior`, `$.EnhancedMetricsConfig.OperationLevelMetricsConfig`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)): This implementation guidance recommends validating `$.EnhancedMetricsConfig.ResolverLevelMetricsBehavior`, `$.EnhancedMetricsConfig.DataSourceLevelMetricsBehavior` and `$.EnhancedMetricsConfig.OperationLevelMetricsConfig`, the API's enhanced metrics settings, set to a full-request or per-resource behavior with operation metrics `ENABLED` before provisioning. That validation helps address the mitigation by preventing an AWS AppSync GraphQL API from being provisioned without detailed CloudWatch metrics.

### Implementation.APPSYNC.GraphqlApi.26

*CloudFormation hook — Proactive*

Validates template properties before provisioning.

- `AWS::AppSync::Resolver`: `$.MetricsConfig`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)): This implementation guidance recommends validating `$.MetricsConfig`, the enhanced resolver metrics setting that AWS AppSync uses when the GraphQL API's resolver metrics behavior is `PER_RESOLVER_METRICS`, set to `ENABLED` before provisioning. That validation helps address the mitigation by preventing a GraphQL API's resolver from being provisioned without detailed CloudWatch metrics.

### Implementation.APPSYNC.GraphqlApi.27

*CloudTrail management event — Detective*

Monitors the API calls below in CloudTrail.

- `appsync:UpdateApiCache`
- `appsync:UpdateDataSource`
- `appsync:UpdateGraphqlApi`
- `appsync:UpdateResolver`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)): This implementation guidance recommends recording `UpdateGraphqlApi`, `UpdateResolver`, `UpdateDataSource` and `UpdateApiCache` calls. Watching those calls helps address the mitigation by surfacing attempts to stop the enhanced metrics and cache health metrics for your GraphQL API.

### Implementation.APPSYNC.GraphqlApi.28

*AWS Config rule — Detective*

A periodic rule that evaluates via the API operation chain below.

1. Call `appsync:ListGraphqlApis` with `$.nextToken`; check `$.graphqlApis[*].apiId`, `$.graphqlApis[*].enhancedMetricsConfig.resolverLevelMetricsBehavior`, `$.graphqlApis[*].enhancedMetricsConfig.dataSourceLevelMetricsBehavior`, `$.graphqlApis[*].enhancedMetricsConfig.operationLevelMetricsConfig`, `$.nextToken`
2. Call `appsync:GetApiCache` with `$.apiId`; check `$.apiCache.healthMetricsConfig`
3. Call `appsync:ListDataSources` with `$.apiId`, `$.nextToken`; check `$.dataSources[*].metricsConfig`, `$.nextToken`
4. Call `appsync:ListTypes` with `$.apiId`, `$.format`, `$.nextToken`; check `$.types[*].name`, `$.nextToken`
5. Call `appsync:ListResolvers` with `$.apiId`, `$.typeName`, `$.nextToken`; check `$.resolvers[*].metricsConfig`, `$.nextToken`

**Implements:** [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)

**Scoping** (for [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10)): This implementation guidance recommends reading `$.graphqlApis[*].enhancedMetricsConfig.resolverLevelMetricsBehavior`, the resolver metrics behavior; `$.graphqlApis[*].enhancedMetricsConfig.dataSourceLevelMetricsBehavior`, the data source metrics behavior; `$.graphqlApis[*].enhancedMetricsConfig.operationLevelMetricsConfig`, the operation metrics setting; `$.resolvers[*].metricsConfig`, each resolver's enhanced metrics setting; `$.dataSources[*].metricsConfig`, each data source's enhanced metrics setting; and `$.apiCache.healthMetricsConfig`, the cache health metrics setting. Flagging any GraphQL API that omits resolver, data source or operation metrics, or whose cache, where the API has one, has health metrics turned off, helps address the mitigation by identifying where per-resolver, per-data source and per-operation request, error, latency and cache hit/miss metrics, or the cache's `NetworkBandwidthOutAllowanceExceeded` and `EngineCPUUtilization` metrics, are not collected.

### Implementation.APPSYNC.SourceApiAssociation.1

*Service control policy (SCP) — Preventive*

Governs the IAM permissions below.

| Actions | Resources | Condition keys |
|---|---|---|
| `*` | `*` | `aws:ResourceOrgID` (alternatives: `aws:ResourceAccount`, `aws:ResourceOrgPaths`) |

**Implements:** [Mitigation.APPSYNC.SourceApiAssociation.1](#mitigationappsyncsourceapiassociation1)

**Scoping** (for [Mitigation.APPSYNC.SourceApiAssociation.1](#mitigationappsyncsourceapiassociation1)): This implementation guidance recommends applying the `aws:ResourceOrgID` condition key in a service control policy (SCP) to govern AWS AppSync API calls. As a result, your identities are restricted from accessing source API associations outside your organization.

**Reference:** To restrict access to trusted resources, use the `aws:ResourceOrgID`, `aws:ResourceOrgPaths`, or `aws:ResourceAccount` condition keys. These scope access to resources that belong to a particular organization, specific organizational units, or a specific AWS account, respectively. Choose the condition key that matches the granularity of the restriction you want to enforce.
- [Establishing a resource perimeter](https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_data-perimeters.html#access_policies_data-perimeters-resource)
- [SCP sample: resource perimeter policy](https://github.com/aws-samples/data-perimeter-policy-examples/blob/main/service_control_policies/resource_perimeter_scp.json)

### ManagedControl.APPSYNC.GraphqlApi.1

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require an AWS AppSync GraphQL API to have logging enabled

**Aliases:** `CT.APPSYNC.PR.1`

**ARN:** `arn:aws:controlcatalog:::control/4myj2a2bif40a8svxn02bdd4w`

This control checks whether an AWS AppSync GraphQL API has been configured to send request-level and field-level logs to Amazon CloudWatch Logs.

**Implements:** [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)

### ManagedControl.APPSYNC.GraphqlApi.2

*AWS Config rule — Detective*

AWS managed control from Controls governing this resource/service.

**Title:** Checks if an AWS AppSync API has logging enabled

**Aliases:** `CONFIG.APPSYNC.DT.5`

**Identifier:** `APPSYNC_LOGGING_ENABLED`

**ARN:** `arn:aws:controlcatalog:::control/7l040cp0g4fx022ns53hgoy5c`

Checks if an AWS AppSync API has logging enabled. The rule is NON_COMPLIANT if logging is not enabled, or if the field logging levels for the AWS AppSync API do not match the values specified in the 'fieldLoggingLevel' rule parameter.

**Implements:** [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1)

### ManagedControl.APPSYNC.GraphqlApi.3

*CloudFormation hook — Proactive*

AWS managed control from Controls governing this resource/service.

**Title:** Require that an AWS AppSync GraphQL API is not authenticated with API keys

**Aliases:** `CT.APPSYNC.PR.3`

**ARN:** `arn:aws:controlcatalog:::control/b27fgmmkovbup1b43ixni2vtv`

This control checks that an AWS AppSync GraphQL API has been configured with an authentication type other than API_KEY authentication.

**Implements:** [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4), [Mitigation.APPSYNC.GraphqlApi.6](#mitigationappsyncgraphqlapi6)

---

## Appendix

### Resources

#### Api

*INTEGRATION*

An AppSync API configured as an Event API delivers serverless, real-time publish and subscribe messaging for web and mobile applications. Publishers send events over HTTP or WebSocket, and subscribers receive them over WebSocket connections. AWS manages connection handling and scaling, so teams avoid running their own WebSocket infrastructure.

- IAM resource ARN: `arn:${Partition}:appsync:${Region}:${Account}:apis/${ApiId}`
- CloudFormation: `AWS::AppSync::Api`
- AWS Config: `AWS::AppSync::Api`
- 8 operations, 7 threats, 5 mitigations

#### ApiKey

*CRYPTOGRAPHIC_MATERIAL*

An AWS AppSync API key is a secret value generated by the service that lets clients call a single GraphQL or Event API. Clients present the key in a request header, and AppSync accepts requests while the key exists and has not expired.

- CloudFormation: `AWS::AppSync::ApiKey`
- 4 operations, 0 threats, 0 mitigations

#### ChannelNamespace

*INTEGRATION*

A channel namespace defines a group of channels on an AWS AppSync Event API and the shared behavior of those channels. Its name forms the first segment of every channel path that belongs to it. Clients can publish and subscribe only to channels inside a defined namespace, and channels are created on demand.

- IAM resource ARN: `arn:${Partition}:appsync:${Region}:${Account}:apis/${ApiId}/channelNamespace/${ChannelNamespaceName}`
- CloudFormation: `AWS::AppSync::ChannelNamespace`
- AWS Config: `AWS::AppSync::ChannelNamespace`
- 8 operations, 5 threats, 3 mitigations

#### Code

*COMPUTE_RESOURCE*

AWS AppSync code is the JavaScript request and response handler logic written for GraphQL resolvers and functions. You can evaluate it on demand in the AppSync JavaScript runtime against a mock context you supply.

- 1 operations, 0 threats, 0 mitigations

#### DataSourceIntrospection

*JOB_OR_WORKFLOW*

A data source introspection examines an existing Amazon Aurora MySQL or PostgreSQL database and proposes GraphQL types that match its tables. It connects through the RDS Data API, using database credentials stored in AWS Secrets Manager.

- 2 operations, 0 threats, 0 mitigations

#### DomainName

*NETWORK*

An AWS AppSync domain name lets you serve your AppSync APIs from a hostname you own instead of the service-generated endpoints. A single custom domain covers both the HTTPS endpoint and the real-time WebSocket endpoint of the associated API.

- IAM resource ARN: `arn:${Partition}:appsync:${Region}:${Account}:domainnames/${DomainName}`
- CloudFormation: `AWS::AppSync::DomainName`, `AWS::AppSync::DomainNameApiAssociation`
- AWS Config: `AWS::AppSync::DomainName`
- 11 operations, 1 threats, 1 mitigations

#### Function

*COMPUTE_RESOURCE*

An AWS AppSync function is a reusable unit of resolver logic within a GraphQL API. Each function pairs request and response handlers with one data source, such as a database table, HTTP endpoint, or Lambda function.

- IAM resource ARN: `arn:${Partition}:appsync:${Region}:${Account}:apis/${GraphQLAPIId}/functions/${FunctionId}`
- CloudFormation: `AWS::AppSync::FunctionConfiguration`
- 5 operations, 0 threats, 0 mitigations

#### GraphqlApi

*INTEGRATION*

A GraphQL API in AWS AppSync gives web, mobile, and backend applications a single endpoint for reading, writing, and subscribing to data. Clients request exactly the fields they need. The API retrieves results from one or more connected backends, such as databases, functions, or HTTP services.

- IAM resource ARNs: `arn:${Partition}:appsync:${Region}:${Account}:apis/${GraphQLAPIId}`, `arn:${Partition}:appsync:${Region}:${Account}:apis/${GraphQLAPIId}/datasources/${DatasourceName}`, `arn:${Partition}:appsync:${Region}:${Account}:apis/${GraphQLAPIId}/types/${TypeName}`, `arn:${Partition}:appsync:${Region}:${Account}:apis/${GraphQLAPIId}/types/${TypeName}/fields/${FieldName}`
- CloudFormation: `AWS::AppSync::GraphQLApi`, `AWS::AppSync::ApiCache`, `AWS::AppSync::DataSource`, `AWS::AppSync::GraphQLSchema`, `AWS::AppSync::Resolver`, `AWS::AppSync::Type`
- AWS Config: `AWS::AppSync::GraphQLApi`, `AWS::AppSync::ApiCache`, `AWS::AppSync::DataSource`
- 38 operations, 13 threats, 10 mitigations

#### MappingTemplate

*CONFIGURATION*

A mapping template is a request or response template, written in Apache Velocity Template Language (VTL), that drives AWS AppSync resolver logic. Request templates convert a parsed GraphQL operation into instructions for a data source. Response templates shape the data source's reply into the GraphQL field's output type.

- 1 operations, 0 threats, 0 mitigations

#### MergedApiAssociation

*CONFIGURATION*

A merged API association links an AWS AppSync source GraphQL API to the Merged API that incorporates it. It represents that link from the source API's side. It gives the team that owns a source API a handle on that API's participation in a unified GraphQL endpoint.

- IAM resource ARN: `arn:${Partition}:appsync:${Region}:${Account}:apis/${SourceGraphQLAPIId}/mergedApiAssociations/${Associationid}`
- 1 operations, 0 threats, 0 mitigations

#### SourceApiAssociation

*CONFIGURATION*

A source API association links an AWS AppSync GraphQL API to a Merged API. Through the association, the source API's schema and backing resolver logic become part of one unified GraphQL endpoint. This helps separate teams build and deploy their own APIs independently while clients use a single GraphQL API.

- IAM resource ARN: `arn:${Partition}:appsync:${Region}:${Account}:apis/${MergedGraphQLAPIId}/sourceApiAssociations/${Associationid}`
- CloudFormation: `AWS::AppSync::SourceApiAssociation`
- AWS Config: `AWS::AppSync::SourceApiAssociation`
- 6 operations, 1 threats, 1 mitigations

### Operations

| Operation | Analyses | Resources | Mitigations |
|---|---|---|---|
| `AssociateApi` | DOCUMENTATION | [DomainName](#domainname) |  |
| `AssociateMergedGraphqlApi` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.3](#mitigationappsyncgraphqlapi3), [Mitigation.APPSYNC.GraphqlApi.6](#mitigationappsyncgraphqlapi6) |
| `AssociateSourceGraphqlApi` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi), [SourceApiAssociation](#sourceapiassociation) | [Mitigation.APPSYNC.GraphqlApi.3](#mitigationappsyncgraphqlapi3), [Mitigation.APPSYNC.GraphqlApi.6](#mitigationappsyncgraphqlapi6), [Mitigation.APPSYNC.SourceApiAssociation.1](#mitigationappsyncsourceapiassociation1) |
| `CreateApi` | DOCUMENTATION, DATA_PERIMETER | [Api](#api) | [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1), [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2), [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3), [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4), [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5) |
| `CreateApiCache` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `CreateApiKey` | DOCUMENTATION, DATA_PERIMETER | [ApiKey](#apikey) |  |
| `CreateChannelNamespace` | DOCUMENTATION, DATA_PERIMETER | [ChannelNamespace](#channelnamespace) | [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1), [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2), [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3) |
| `CreateDataSource` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2), [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5), [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7), [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `CreateDomainName` | DOCUMENTATION | [DomainName](#domainname) | [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1) |
| `CreateFunction` | DOCUMENTATION, DATA_PERIMETER | [Function](#function) |  |
| `CreateGraphqlApi` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1), [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2), [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4), [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8), [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9), [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `CreateResolver` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7), [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `CreateType` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `DeleteApi` | DOCUMENTATION, DATA_PERIMETER | [Api](#api) |  |
| `DeleteApiCache` | DOCUMENTATION | [GraphqlApi](#graphqlapi) |  |
| `DeleteApiKey` | DOCUMENTATION, DATA_PERIMETER | [ApiKey](#apikey) |  |
| `DeleteChannelNamespace` | DOCUMENTATION, DATA_PERIMETER | [ChannelNamespace](#channelnamespace) |  |
| `DeleteDataSource` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `DeleteDomainName` | DOCUMENTATION | [DomainName](#domainname) |  |
| `DeleteFunction` | DOCUMENTATION, DATA_PERIMETER | [Function](#function) |  |
| `DeleteGraphqlApi` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `DeleteResolver` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `DeleteType` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `DisassociateApi` | DOCUMENTATION | [DomainName](#domainname) |  |
| `DisassociateMergedGraphqlApi` | DOCUMENTATION, DATA_PERIMETER | [MergedApiAssociation](#mergedapiassociation) |  |
| `DisassociateSourceGraphqlApi` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi), [SourceApiAssociation](#sourceapiassociation) |  |
| `EvaluateCode` | DOCUMENTATION | [Code](#code) |  |
| `EvaluateMappingTemplate` | DOCUMENTATION | [MappingTemplate](#mappingtemplate) |  |
| `FlushApiCache` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `GetApi` | DOCUMENTATION, DATA_PERIMETER | [Api](#api) | [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1), [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2), [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3), [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4), [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5) |
| `GetApiAssociation` | DOCUMENTATION, DATA_PERIMETER | [DomainName](#domainname) |  |
| `GetApiCache` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `GetChannelNamespace` | DOCUMENTATION, DATA_PERIMETER | [ChannelNamespace](#channelnamespace) | [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1), [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2), [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3) |
| `GetDataSource` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2), [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5), [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `GetDataSourceIntrospection` | DOCUMENTATION, DATA_PERIMETER | [DataSourceIntrospection](#datasourceintrospection) |  |
| `GetDomainName` | DOCUMENTATION, DATA_PERIMETER | [DomainName](#domainname) | [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1) |
| `GetFunction` | DOCUMENTATION, DATA_PERIMETER | [Function](#function) |  |
| `GetGraphqlApi` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1), [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2), [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4), [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8), [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9), [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `GetGraphqlApiEnvironmentVariables` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.1](#mitigationappsync1), [Mitigation.APPSYNC.2](#mitigationappsync2) |
| `GetIntrospectionSchema` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `GetResolver` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7), [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `GetSchemaCreationStatus` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `GetSourceApiAssociation` | DOCUMENTATION, DATA_PERIMETER | [SourceApiAssociation](#sourceapiassociation) |  |
| `GetType` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `ListApiKeys` | DOCUMENTATION, DATA_PERIMETER | [ApiKey](#apikey) |  |
| `ListApis` | DOCUMENTATION, DATA_PERIMETER | [Api](#api) | [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1), [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2), [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3), [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4), [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5) |
| `ListChannelNamespaces` | DOCUMENTATION, DATA_PERIMETER | [ChannelNamespace](#channelnamespace) | [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1), [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3) |
| `ListDataSources` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2), [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5) |
| `ListDomainNames` | DOCUMENTATION, DATA_PERIMETER | [DomainName](#domainname) | [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1) |
| `ListFunctions` | DOCUMENTATION, DATA_PERIMETER | [Function](#function) |  |
| `ListGraphqlApis` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4), [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8) |
| `ListResolvers` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7) |
| `ListResolversByFunction` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `ListSourceApiAssociations` | DOCUMENTATION, DATA_PERIMETER | [SourceApiAssociation](#sourceapiassociation) |  |
| `ListTagsForResource` | DOCUMENTATION, DATA_PERIMETER | [Api](#api), [ChannelNamespace](#channelnamespace), [DomainName](#domainname), [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5), [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3), [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1), [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9) |
| `ListTypes` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `ListTypesByAssociation` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `PutGraphqlApiEnvironmentVariables` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.1](#mitigationappsync1), [Mitigation.APPSYNC.2](#mitigationappsync2) |
| `StartDataSourceIntrospection` | DOCUMENTATION, DATA_PERIMETER | [DataSourceIntrospection](#datasourceintrospection) |  |
| `StartSchemaCreation` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |
| `StartSchemaMerge` | DOCUMENTATION, DATA_PERIMETER | [SourceApiAssociation](#sourceapiassociation) |  |
| `TagResource` | DOCUMENTATION, DATA_PERIMETER | [Api](#api), [ChannelNamespace](#channelnamespace), [DomainName](#domainname), [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5), [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3), [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1), [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9) |
| `UntagResource` | DOCUMENTATION, DATA_PERIMETER | [Api](#api), [ChannelNamespace](#channelnamespace), [DomainName](#domainname), [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5), [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3), [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1), [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9) |
| `UpdateApi` | DOCUMENTATION, DATA_PERIMETER | [Api](#api) | [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1), [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2), [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3), [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4) |
| `UpdateApiCache` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `UpdateApiKey` | DOCUMENTATION, DATA_PERIMETER | [ApiKey](#apikey) |  |
| `UpdateChannelNamespace` | DOCUMENTATION, DATA_PERIMETER | [ChannelNamespace](#channelnamespace) | [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1), [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2) |
| `UpdateDataSource` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2), [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5), [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7), [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `UpdateDomainName` | DOCUMENTATION, DATA_PERIMETER | [DomainName](#domainname) |  |
| `UpdateFunction` | DOCUMENTATION, DATA_PERIMETER | [Function](#function) |  |
| `UpdateGraphqlApi` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1), [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2), [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4), [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8), [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `UpdateResolver` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) | [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7), [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| `UpdateSourceApiAssociation` | DOCUMENTATION, DATA_PERIMETER | [SourceApiAssociation](#sourceapiassociation) |  |
| `UpdateType` | DOCUMENTATION, DATA_PERIMETER | [GraphqlApi](#graphqlapi) |  |

Mitigations attach to an operation directly (the operation appears in the mitigation's request parameters) or through a threat whose request parameters include the operation.

### Goal Coverage (12 of 38)

| Mitigation Goal | Covered | Mitigations |
|---|---|---|
| [AI Services Opt-Out Policy](../mitigation-goals.md#ai-services-opt-out-policy) | — |  |
| [Automated Backups - AWS Backup](../mitigation-goals.md#automated-backups---aws-backup) | — |  |
| [Automated Backups - Service-Native](../mitigation-goals.md#automated-backups---service-native) | — |  |
| [CloudWatch Logging - Custom and V1 Vended Log Delivery](../mitigation-goals.md#cloudwatch-logging---custom-and-v1-vended-log-delivery) | yes | [Mitigation.APPSYNC.Api.1](#mitigationappsyncapi1), [Mitigation.APPSYNC.GraphqlApi.1](#mitigationappsyncgraphqlapi1) |
| [CloudWatch Logging - Vended Logs Delivery V2](../mitigation-goals.md#cloudwatch-logging---vended-logs-delivery-v2) | — |  |
| [Configure Optional Encryption at Rest](../mitigation-goals.md#configure-optional-encryption-at-rest) | — |  |
| [Cross-Region Replication](../mitigation-goals.md#cross-region-replication) | — |  |
| [Cross-Service Confused Deputy Prevention - Resource-based policies](../mitigation-goals.md#cross-service-confused-deputy-prevention---resource-based-policies) | — |  |
| [Customer Code Execution - Govern Code Content](../mitigation-goals.md#customer-code-execution---govern-code-content) | yes | [Mitigation.APPSYNC.ChannelNamespace.2](#mitigationappsyncchannelnamespace2), [Mitigation.APPSYNC.GraphqlApi.7](#mitigationappsyncgraphqlapi7) |
| [Default Customer Managed Key Usage](../mitigation-goals.md#default-customer-managed-key-usage) | — |  |
| [Deletion/Termination Protection](../mitigation-goals.md#deletiontermination-protection) | — |  |
| [Detailed CloudWatch Metrics](../mitigation-goals.md#detailed-cloudwatch-metrics) | yes | [Mitigation.APPSYNC.GraphqlApi.10](#mitigationappsyncgraphqlapi10) |
| [Detailed Non-CloudWatch Metrics](../mitigation-goals.md#detailed-non-cloudwatch-metrics) | — |  |
| [Encryption in Transit - Resource Policy](../mitigation-goals.md#encryption-in-transit---resource-policy) | — |  |
| [Encryption in Transit - Service Feature](../mitigation-goals.md#encryption-in-transit---service-feature) | — |  |
| [IAM Integration for Service Authentication](../mitigation-goals.md#iam-integration-for-service-authentication) | yes | [Mitigation.APPSYNC.Api.3](#mitigationappsyncapi3), [Mitigation.APPSYNC.ChannelNamespace.1](#mitigationappsyncchannelnamespace1), [Mitigation.APPSYNC.GraphqlApi.4](#mitigationappsyncgraphqlapi4) |
| [Identity Perimeter - Only trusted identities are allowed from my network](../mitigation-goals.md#identity-perimeter---only-trusted-identities-are-allowed-from-my-network) | yes | [Mitigation.APPSYNC.2](#mitigationappsync2) |
| [Identity Perimeter - Only trusted identities can access my resources](../mitigation-goals.md#identity-perimeter---only-trusted-identities-can-access-my-resources) | yes | [Mitigation.APPSYNC.GraphqlApi.6](#mitigationappsyncgraphqlapi6) |
| [KMS Customer Managed Key Encryption](../mitigation-goals.md#kms-customer-managed-key-encryption) | — |  |
| [Multi-AZ Deployment](../mitigation-goals.md#multi-az-deployment) | — |  |
| [Multi-AZ ENI Deployment](../mitigation-goals.md#multi-az-eni-deployment) | — |  |
| [Network Perimeter - My identities can access resources only from expected networks](../mitigation-goals.md#network-perimeter---my-identities-can-access-resources-only-from-expected-networks) | — |  |
| [Network Perimeter - My resources can only be accessed from expected networks](../mitigation-goals.md#network-perimeter---my-resources-can-only-be-accessed-from-expected-networks) | — |  |
| [Private Subnet Placement](../mitigation-goals.md#private-subnet-placement) | — |  |
| [Resource Configuration - Trusted Targets](../mitigation-goals.md#resource-configuration---trusted-targets) | yes | [Mitigation.APPSYNC.GraphqlApi.5](#mitigationappsyncgraphqlapi5) |
| [Resource Perimeter - My identities can access only trusted resources](../mitigation-goals.md#resource-perimeter---my-identities-can-access-only-trusted-resources) | yes | [Mitigation.APPSYNC.GraphqlApi.3](#mitigationappsyncgraphqlapi3), [Mitigation.APPSYNC.SourceApiAssociation.1](#mitigationappsyncsourceapiassociation1) |
| [Resource Perimeter - Only trusted resources can be accessed from my network](../mitigation-goals.md#resource-perimeter---only-trusted-resources-can-be-accessed-from-my-network) | yes | [Mitigation.APPSYNC.1](#mitigationappsync1) |
| [Resource Policy - Enforce Explicit Principal Definition](../mitigation-goals.md#resource-policy---enforce-explicit-principal-definition) | — |  |
| [Resource Policy Lockout Prevention](../mitigation-goals.md#resource-policy-lockout-prevention) | — |  |
| [Resource Tagging - Owner and Purpose](../mitigation-goals.md#resource-tagging---owner-and-purpose) | yes | [Mitigation.APPSYNC.Api.5](#mitigationappsyncapi5), [Mitigation.APPSYNC.ChannelNamespace.3](#mitigationappsyncchannelnamespace3), [Mitigation.APPSYNC.DomainName.1](#mitigationappsyncdomainname1), [Mitigation.APPSYNC.GraphqlApi.9](#mitigationappsyncgraphqlapi9) |
| [Restrict IAM Role Assumption - Service or Execution Role](../mitigation-goals.md#restrict-iam-role-assumption---service-or-execution-role) | yes | [Mitigation.APPSYNC.Api.2](#mitigationappsyncapi2), [Mitigation.APPSYNC.GraphqlApi.2](#mitigationappsyncgraphqlapi2) |
| [Restrict Security Group Access](../mitigation-goals.md#restrict-security-group-access) | — |  |
| [Service Principal Presigned URL](../mitigation-goals.md#service-principal-presigned-url) | — |  |
| [Trusted SSO Configuration](../mitigation-goals.md#trusted-sso-configuration) | yes | [Mitigation.APPSYNC.Api.4](#mitigationappsyncapi4), [Mitigation.APPSYNC.GraphqlApi.8](#mitigationappsyncgraphqlapi8) |
| [Turn on Block Public Access (BPA)](../mitigation-goals.md#turn-on-block-public-access-bpa) | — |  |
| [Unauthenticated Access Prevention](../mitigation-goals.md#unauthenticated-access-prevention) | — |  |
| [Use Nitro instances](../mitigation-goals.md#use-nitro-instances) | — |  |
| [VPC Deployment](../mitigation-goals.md#vpc-deployment) | — |  |

### Impact Rollup

| Impact | Threats |
|---|---|
| [Data Collection](../threat-impacts.md#data-collection) | [Threat.APPSYNC.1](#threatappsync1), [Threat.APPSYNC.2](#threatappsync2), [Threat.APPSYNC.GraphqlApi.1](#threatappsyncgraphqlapi1), [Threat.APPSYNC.GraphqlApi.7](#threatappsyncgraphqlapi7), [Threat.APPSYNC.GraphqlApi.8](#threatappsyncgraphqlapi8), [Threat.APPSYNC.GraphqlApi.10](#threatappsyncgraphqlapi10), [Threat.APPSYNC.SourceApiAssociation.1](#threatappsyncsourceapiassociation1) |
| [Data Exfiltration](../threat-impacts.md#data-exfiltration) | [Threat.APPSYNC.1](#threatappsync1), [Threat.APPSYNC.2](#threatappsync2), [Threat.APPSYNC.ChannelNamespace.1](#threatappsyncchannelnamespace1), [Threat.APPSYNC.GraphqlApi.1](#threatappsyncgraphqlapi1), [Threat.APPSYNC.GraphqlApi.2](#threatappsyncgraphqlapi2), [Threat.APPSYNC.GraphqlApi.7](#threatappsyncgraphqlapi7), [Threat.APPSYNC.GraphqlApi.8](#threatappsyncgraphqlapi8), [Threat.APPSYNC.GraphqlApi.10](#threatappsyncgraphqlapi10), [Threat.APPSYNC.SourceApiAssociation.1](#threatappsyncsourceapiassociation1) |
| [Defense Evasion](../threat-impacts.md#defense-evasion) | [Threat.APPSYNC.Api.1](#threatappsyncapi1), [Threat.APPSYNC.Api.5](#threatappsyncapi5), [Threat.APPSYNC.Api.7](#threatappsyncapi7), [Threat.APPSYNC.ChannelNamespace.1](#threatappsyncchannelnamespace1), [Threat.APPSYNC.ChannelNamespace.2](#threatappsyncchannelnamespace2), [Threat.APPSYNC.DomainName.1](#threatappsyncdomainname1), [Threat.APPSYNC.GraphqlApi.2](#threatappsyncgraphqlapi2), [Threat.APPSYNC.GraphqlApi.3](#threatappsyncgraphqlapi3), [Threat.APPSYNC.GraphqlApi.4](#threatappsyncgraphqlapi4), [Threat.APPSYNC.GraphqlApi.6](#threatappsyncgraphqlapi6), [Threat.APPSYNC.GraphqlApi.11](#threatappsyncgraphqlapi11), [Threat.APPSYNC.GraphqlApi.13](#threatappsyncgraphqlapi13) |
| [Initial Access](../threat-impacts.md#initial-access) | [Threat.APPSYNC.Api.2](#threatappsyncapi2), [Threat.APPSYNC.Api.3](#threatappsyncapi3), [Threat.APPSYNC.Api.4](#threatappsyncapi4), [Threat.APPSYNC.Api.6](#threatappsyncapi6), [Threat.APPSYNC.ChannelNamespace.3](#threatappsyncchannelnamespace3), [Threat.APPSYNC.ChannelNamespace.4](#threatappsyncchannelnamespace4), [Threat.APPSYNC.ChannelNamespace.5](#threatappsyncchannelnamespace5), [Threat.APPSYNC.GraphqlApi.5](#threatappsyncgraphqlapi5), [Threat.APPSYNC.GraphqlApi.8](#threatappsyncgraphqlapi8), [Threat.APPSYNC.GraphqlApi.9](#threatappsyncgraphqlapi9), [Threat.APPSYNC.GraphqlApi.10](#threatappsyncgraphqlapi10), [Threat.APPSYNC.GraphqlApi.12](#threatappsyncgraphqlapi12) |
