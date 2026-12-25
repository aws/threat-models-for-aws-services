# Threat Models for AWS Services

Release version 1.4.0, 30 services.

## Layout

| Path | Contents |
|---|---|
| `manifest.json` | Release version, and the path and SHA-256 digest of every file listed here |
| `schema/manifest.schema.json` | JSON Schema of the manifest |
| `data/mitigation-goals.json` | Mitigation goal catalog (machine-readable) |
| `data/potential-threats.json` | Potential threat catalog (machine-readable) |
| `data/threat-impacts.json` | Threat impact catalog (machine-readable) |
| `data/services/` | Per-service threat models (machine-readable) |
| `schema/mitigation-goals.schema.json` | JSON Schema of the mitigation goal catalog |
| `schema/potential-threats.schema.json` | JSON Schema of the potential threat catalog |
| `schema/threat-impacts.schema.json` | JSON Schema of the threat impact catalog |
| `schema/threat-model.schema.json` | JSON Schema of the per-service threat models |
| `reports/` | Threat model catalog and per-service threat models (human-readable) |

## Reference catalogs

- [Mitigation goals](reports/mitigation-goals.md)
- [Potential threats](reports/potential-threats.md)
- [Threat impacts](reports/threat-impacts.md)

## Services

| Service | Threats | Mitigations | Implementations | Applicable mitigation goals |
|---|---|---|---|---|
| [appsync](reports/services/appsync.md) | 29 | 22 | 58 | 12 of 38 |
| [bedrock](reports/services/bedrock.md) | 71 | 54 | 109 | 13 of 38 |
| [bedrock-agent](reports/services/bedrock-agent.md) | 49 | 30 | 73 | 15 of 38 |
| [bedrock-agent-runtime](reports/services/bedrock-agent-runtime.md) | 12 | 6 | 11 | 5 of 38 |
| [bedrock-agentcore](reports/services/bedrock-agentcore.md) | 24 | 15 | 24 | 7 of 38 |
| [bedrock-agentcore-control](reports/services/bedrock-agentcore-control.md) | 148 | 117 | 300 | 24 of 38 |
| [bedrock-data-automation](reports/services/bedrock-data-automation.md) | 21 | 11 | 24 | 4 of 38 |
| [bedrock-data-automation-runtime](reports/services/bedrock-data-automation-runtime.md) | 5 | 4 | 5 | 4 of 38 |
| [bedrock-runtime](reports/services/bedrock-runtime.md) | 5 | 5 | 10 | 5 of 38 |
| [cloudtrail](reports/services/cloudtrail.md) | 35 | 27 | 88 | 13 of 38 |
| [directory-service](reports/services/directory-service.md) | 18 | 12 | 26 | 11 of 38 |
| [dsql](reports/services/dsql.md) | 17 | 14 | 37 | 13 of 38 |
| [dynamodb](reports/services/dynamodb.md) | 28 | 24 | 90 | 16 of 38 |
| [dynamodb-streams](reports/services/dynamodb-streams.md) | 3 | 3 | 4 | 3 of 38 |
| [ecr](reports/services/ecr.md) | 28 | 25 | 73 | 15 of 38 |
| [ecs](reports/services/ecs.md) | 93 | 59 | 160 | 17 of 38 |
| [efs](reports/services/efs.md) | 27 | 22 | 65 | 21 of 38 |
| [eks](reports/services/eks.md) | 64 | 45 | 122 | 20 of 38 |
| [grafana](reports/services/grafana.md) | 11 | 10 | 21 | 10 of 38 |
| [kafka](reports/services/kafka.md) | 43 | 31 | 93 | 20 of 38 |
| [kinesis](reports/services/kinesis.md) | 22 | 17 | 45 | 11 of 38 |
| [lambda](reports/services/lambda.md) | 52 | 39 | 116 | 21 of 38 |
| [redshift](reports/services/redshift.md) | 63 | 48 | 137 | 23 of 38 |
| [s3](reports/services/s3.md) | 41 | 32 | 124 | 20 of 38 |
| [s3-control](reports/services/s3-control.md) | 45 | 43 | 134 | 14 of 38 |
| [secrets-manager](reports/services/secrets-manager.md) | 16 | 11 | 33 | 11 of 38 |
| [sfn](reports/services/sfn.md) | 18 | 11 | 31 | 7 of 38 |
| [sns](reports/services/sns.md) | 26 | 21 | 65 | 16 of 38 |
| [sqs](reports/services/sqs.md) | 14 | 12 | 38 | 12 of 38 |
| [textract](reports/services/textract.md) | 40 | 20 | 32 | 6 of 38 |
