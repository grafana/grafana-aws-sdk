# Change Log

All notable changes to this project will be documented in this file.

## Unreleased

- Assume roles through the STS endpoint of the configured region for opt-in regions, instead of always calling us-east-1 [#466](https://github.com/grafana/grafana-aws-sdk/issues/466)

## 1.5.8

- Report async query errors as downstream when sqlds wraps a downstream error in a plugin error, the same as the sync path [#496](https://github.com/grafana/grafana-aws-sdk/pull/496)
- Stop sending STS calls (Assume Role, web identity) to the custom service endpoint, which failed with a 404 when a datasource set both an Assume Role ARN and a custom endpoint [#375](https://github.com/grafana/grafana-aws-sdk/issues/375)
- Bump Go to 1.26.11 to address GO-2026-6859 in net/http [#508](https://github.com/grafana/grafana-aws-sdk/pull/508)
- Add an optional `stsEndpoint` setting for the STS endpoint used to assume the role. It is ignored for Grafana Assume Role [#494](https://github.com/grafana/grafana-aws-sdk/pull/494)
- Recover from panics in async query goroutines, so a panic fails only that query and does not stop the plugin process [#497](https://github.com/grafana/grafana-aws-sdk/pull/497)
- Fix security vulnerabilities in golang.org/x/net, golang.org/x/crypto, go.opentelemetry.io/otel and github.com/klauspost/compress [#507](https://github.com/grafana/grafana-aws-sdk/pull/507) [#509](https://github.com/grafana/grafana-aws-sdk/pull/509)
- Raise the go directive to 1.27.4. Modules that update to this version need Go 1.27.4 or later [#509](https://github.com/grafana/grafana-aws-sdk/pull/509)
- Dependency updates
  - Update backend dependencies [#501](https://github.com/grafana/grafana-aws-sdk/pull/501) [#506](https://github.com/grafana/grafana-aws-sdk/pull/506) [#509](https://github.com/grafana/grafana-aws-sdk/pull/509)
  - Update github.com/aws/smithy-go to v1.28.8 [#503](https://github.com/grafana/grafana-aws-sdk/pull/503)

## 1.5.7

- Bump Go to 1.26.9 and golang.org/x/net to v0.60.0 to address vulnerabilities [#498](https://github.com/grafana/grafana-aws-sdk/pull/498)
- Bump Go to 1.26.10 to address GO-2026-6809 in crypto/x509 [#502](https://github.com/grafana/grafana-aws-sdk/pull/502)
- Dependency updates
  - Update actions/setup-go action to v7 [#478](https://github.com/grafana/grafana-aws-sdk/pull/478)

## 1.5.6

- Load SigV4 per-datasource Grafana Assume Role external ID fields from plugin jsonData in the SigV4 middleware [#495](https://github.com/grafana/grafana-aws-sdk/pull/495)

## 1.5.5

- Re-read the mounted Grafana Assume Role source credentials instead of caching them for the lifetime of the process, so rotated keys are picked up without a restart [#485](https://github.com/grafana/grafana-aws-sdk/pull/485)
- Add metrics for Firehose Delivery to Iceberg [#491](https://github.com/grafana/grafana-aws-sdk/pull/491)

## 1.5.4

- Bump Go to 1.26.6 to address standard library vulnerabilities [#486](https://github.com/grafana/grafana-aws-sdk/pull/486)
- Dependency updates
  - Update backend dependencies [#487](https://github.com/grafana/grafana-aws-sdk/pull/487)

## 1.5.3

- Soft-fail async DB connect at datasource init so CallResource routes can register when AWS auth is not ready yet; connect on demand from query and health paths [#482](https://github.com/grafana/grafana-aws-sdk/pull/482)
- Rename Avails MediaTailor metrics to Avail [#481](https://github.com/grafana/grafana-aws-sdk/pull/481)
- Add missing metrics for Route 53 Resolver [#480](https://github.com/grafana/grafana-aws-sdk/pull/480)
- Add MSK Replicator metrics to AWS/Kafka [#479](https://github.com/grafana/grafana-aws-sdk/pull/479)

## 1.5.2

- Hash request body when GetBody is nil [#465](https://github.com/grafana/grafana-aws-sdk/pull/465)
- Mark SigV4 credential/config failures as downstream errors [#474](https://github.com/grafana/grafana-aws-sdk/pull/474)
- Add missing metrics for EC2, MemoryDB and ElastiCache [#477](https://github.com/grafana/grafana-aws-sdk/pull/477)
- Dependency updates
  - Update backend dependencies [#471](https://github.com/grafana/grafana-aws-sdk/pull/471)
  - Update backend dependencies [#473](https://github.com/grafana/grafana-aws-sdk/pull/473)

## 1.5.1

- Gate Grafana Assume Role external ID on `usePerDatasourceExternalId` [#470](https://github.com/grafana/grafana-aws-sdk/pull/470)

## 1.5.0

- Prefer per-datasource grafanaExternalId for Grafana Assume Role [#468](https://github.com/grafana/grafana-aws-sdk/pull/468)
- Dependency updates
  - Update actions/stale digest [#467](https://github.com/grafana/grafana-aws-sdk/pull/467)

## 1.4.7

- Security hardening for CI and dependencies [#457](https://github.com/grafana/grafana-aws-sdk/pull/457)
- Add add-to-project workflow and remove issue_commands [#461](https://github.com/grafana/grafana-aws-sdk/pull/461)
- Use shared data-sources Renovate base preset [#462](https://github.com/grafana/grafana-aws-sdk/pull/462)
- Dependency updates
  - Update github actions dependencies [#463](https://github.com/grafana/grafana-aws-sdk/pull/463)
  - Update actions/checkout action to v7 [#464](https://github.com/grafana/grafana-aws-sdk/pull/464)
  - Update backend dependencies [#451](https://github.com/grafana/grafana-aws-sdk/pull/451)

## 1.4.6
- Use GATB in GitHub workflows in [#445](https://github.com/grafana/grafana-aws-sdk/pull/445)
- Fix: restore s3 support for SigV4 in [#454](https://github.com/grafana/grafana-aws-sdk/pull/445)

## 1.4.5

- Add missing metrics for AWS/WorkSpaces and AWS/AppStream (aka WorkSpaces Applications) [#441](https://github.com/grafana/grafana-aws-sdk/pull/441)
- Add missing metrics for Aurora AWS/RDS [#439](https://github.com/grafana/grafana-aws-sdk/pull/439)
- Update response handler to deal with empty body [#438](https://github.com/grafana/grafana-aws-sdk/pull/438)
- Dependency updates
  - Update grafana/shared-workflows actions [#435](https://github.com/grafana/grafana-aws-sdk/pull/435)
  - Update module golang.org/x/net to v0.53.0 [security] [#440](https://github.com/grafana/grafana-aws-sdk/pull/440)

## 1.4.4

- Add missing metrics for AWS/NetworkELB [#432](https://github.com/grafana/grafana-aws-sdk/pull/432)
- Add new AWS/Bedrock CloudWatch metrics [#429](https://github.com/grafana/grafana-aws-sdk/pull/429)
- Add missing AWS/Prometheus metrics [#401](https://github.com/grafana/grafana-aws-sdk/pull/401)
- Add CacheReadInputTokenCount metric to AWS/Bedrock
- Update codeowners [#427](https://github.com/grafana/grafana-aws-sdk/pull/427)
- Update renovate config to use data-sources base preset [#415](https://github.com/grafana/grafana-aws-sdk/pull/415)
- Dependency updates
  - Update module github.com/grafana/grafana-plugin-sdk-go to v0.287.0 [#404](https://github.com/grafana/grafana-aws-sdk/pull/404)
  - Update module github.com/grafana/grafana-plugin-sdk-go to v0.288.0 [#405](https://github.com/grafana/grafana-aws-sdk/pull/405)
  - Update module github.com/grafana/grafana-plugin-sdk-go to v0.289.0 [#408](https://github.com/grafana/grafana-aws-sdk/pull/408)
  - Update module github.com/grafana/grafana-plugin-sdk-go to v0.290.0 [#411](https://github.com/grafana/grafana-aws-sdk/pull/411)
  - Update module github.com/grafana/grafana-plugin-sdk-go to v0.291.1 [#431](https://github.com/grafana/grafana-aws-sdk/pull/431)
  - Update module github.com/aws/smithy-go to v1.24.1 [#412](https://github.com/grafana/grafana-aws-sdk/pull/412)
  - Update module google.golang.org/grpc to v1.79.3 [security] [#420](https://github.com/grafana/grafana-aws-sdk/pull/420)
  - Update module go.opentelemetry.io/otel/sdk to v1.40.0 [security] [#407](https://github.com/grafana/grafana-aws-sdk/pull/407)
  - Update module go.opentelemetry.io/otel/sdk to v1.43.0 [security] [#430](https://github.com/grafana/grafana-aws-sdk/pull/430)
  - Update go patch updates [#409](https://github.com/grafana/grafana-aws-sdk/pull/409)
  - Update go patch updates [#410](https://github.com/grafana/grafana-aws-sdk/pull/410)
  - Update go patch updates [#413](https://github.com/grafana/grafana-aws-sdk/pull/413)
  - Update backend dependencies [#416](https://github.com/grafana/grafana-aws-sdk/pull/416)
  - Update backend dependencies [#418](https://github.com/grafana/grafana-aws-sdk/pull/418)
  - Update backend dependencies [#421](https://github.com/grafana/grafana-aws-sdk/pull/421)
  - Update backend dependencies [#423](https://github.com/grafana/grafana-aws-sdk/pull/423)
  - Update backend dependencies [#428](https://github.com/grafana/grafana-aws-sdk/pull/428)
  - Update backend dependencies [#433](https://github.com/grafana/grafana-aws-sdk/pull/433)
  - Update actions/checkout digest to de0fac2 [#403](https://github.com/grafana/grafana-aws-sdk/pull/403)
  - Update actions/setup-go action to v6.3.0 [#414](https://github.com/grafana/grafana-aws-sdk/pull/414)
  - Update actions/setup-go action to v6.4.0 [#424](https://github.com/grafana/grafana-aws-sdk/pull/424)
  - Update actions/stale digest to b5d41d4 [#406](https://github.com/grafana/grafana-aws-sdk/pull/406)
  - Update actions/create-github-app-token digest to fee1f7d [#417](https://github.com/grafana/grafana-aws-sdk/pull/417)
  - Update actions/create-github-app-token action to v3 [#419](https://github.com/grafana/grafana-aws-sdk/pull/419)
  - Update grafana/shared-workflows/ action [#422](https://github.com/grafana/grafana-aws-sdk/pull/422)
  - Update grafana/shared-workflows/ action [#425](https://github.com/grafana/grafana-aws-sdk/pull/425)
  - Update grafana/shared-workflows/ action [#426](https://github.com/grafana/grafana-aws-sdk/pull/426)
  - Update grafana/shared-workflows/ action [#434](https://github.com/grafana/grafana-aws-sdk/pull/434)

## 1.4.3

- Update to use self-hosted renovate and remove dependabot [#390](https://github.com/grafana/grafana-aws-sdk/pull/390)
- Support proxy http setting on backend [#400](https://github.com/grafana/grafana-aws-sdk/pull/400)
- Dependency updates
  - Update module github.com/aws/smithy-go to v1.24.0 [#393](https://github.com/grafana/grafana-aws-sdk/pull/393)
  - Update module github.com/aws/aws-sdk-go-v2/feature/ec2/imds to v1.18.16 [#392](https://github.com/grafana/grafana-aws-sdk/pull/392)
  - Update module golang.org/x/crypto to v0.45.0 [security] [#369](https://github.com/grafana/grafana-aws-sdk/pull/369)
  - Pin dependencies [#344](https://github.com/grafana/grafana-aws-sdk/pull/344)
  - Update aws-sdk-go-v2 monorepo [#364](https://github.com/grafana/grafana-aws-sdk/pull/364)
  - Update actions/checkout action to v6 [#374](https://github.com/grafana/grafana-aws-sdk/pull/374)
  - Update module github.com/grafana/grafana-plugin-sdk-go to v0.284.0 [#380](https://github.com/grafana/grafana-aws-sdk/pull/380)
  - Update go patch updates [#396](https://github.com/grafana/grafana-aws-sdk/pull/396)
  - Update actions/setup-go action to v6.2.0 [#397](https://github.com/grafana/grafana-aws-sdk/pull/397)
  - Update module github.com/grafana/sqlds/v5 to v5.0.4 [#398](https://github.com/grafana/grafana-aws-sdk/pull/398)
  - Update module github.com/grafana/grafana-plugin-sdk-go to v0.285.0 [#395](https://github.com/grafana/grafana-aws-sdk/pull/395)
  - Update module github.com/grafana/grafana-plugin-sdk-go to v0.286.0 [#399](https://github.com/grafana/grafana-aws-sdk/pull/399)

## 1.4.2

- Revert "Support proxy http setting on backend (#366)" [#389](https://github.com/grafana/grafana-aws-sdk/pull/389)

## 1.4.1

- Support proxy http setting on backend [#366](https://github.com/grafana/grafana-aws-sdk/pull/366)
- Fix push workflow by [#386](https://github.com/grafana/grafana-aws-sdk/pull/386)
- Add AWS Bedrock cache metrics support in [#383](https://github.com/grafana/grafana-aws-sdk/pull/383)
- add support for new EFS metrics by [#385](https://github.com/grafana/grafana-aws-sdk/pull/385)
- Remove plugin-platform internal setup step in [#387](https://github.com/grafana/grafana-aws-sdk/pull/387)

## 1.4.0

- Update sqlds to v5 [#359](https://github.com/grafana/grafana-aws-sdk/pull/359)
- Add AWS/Redshift metrics and dimensions for zero-ETL integrations [#365](https://github.com//grafana-aws-sdk/pull/365)
- Add missing ap-southeast-6 opt in region [#355](https://github.com//grafana-aws-sdk/pull/355)
- Add AWS/NetworkManager namespace metrics and dimensions [#358](https://github.com//grafana-aws-sdk/pull/358)
- fix bedrock metrics with split namespaces [#356](https://github.com//grafana-aws-sdk/pull/356)
- Dependency updates
  - Bump github.com/grafana/grafana-plugin-sdk-go from 0.282.0 to 0.283.0 [#373](https://github.com//grafana-aws-sdk/pull/373)
  - Bump github.com/grafana/grafana-plugin-sdk-go from 0.281.0 to 0.282.0 [#371](https://github.com//grafana-aws-sdk/pull/371)
  - Bump the aws-sdk-go-v2 group with 5 updates [#368](https://github.com//grafana-aws-sdk/pull/368)
  - Bump github.com/aws/smithy-go from 1.23.1 to 1.23.2 [#367](https://github.com//grafana-aws-sdk/pull/367)
  - Bump the aws-sdk-go-v2 group with 5 updates [#363](https://github.com//grafana-aws-sdk/pull/363)
  - Bump the aws-sdk-go-v2 group with 5 updates [#361](https://github.com//grafana-aws-sdk/pull/361)
  - Bump the aws-sdk-go-v2 group with 3 updates [#360](https://github.com//grafana-aws-sdk/pull/360)
  - Bump the aws-sdk-go-v2 group with 5 updates [#354](https://github.com//grafana-aws-sdk/pull/354)

## 1.3.2

- Add AWS/NetworkManager namespace metrics and dimensions [#358](https://github.com/grafana/grafana-aws-sdk/pull/358)
- fix bedrock metrics with split namespaces [#356](https://github.com/grafana/grafana-aws-sdk/pull/356)
- Add missing ap-southeast-6 opt in region [#355](https://github.com/grafana/grafana-aws-sdk/pull/355)
- Dependabot updates:
  - Bump the aws-sdk-go-v2 group with 5 updates [#354](https://github.com/grafana/grafana-aws-sdk/pull/354)

## 1.3.1

- Update bedrock support with new metrics and dimensions in [#350](https://github.com/grafana/grafana-aws-sdk/pull/350)
- Bump github.com/grafana/grafana-plugin-sdk-go from 0.280.0 to 0.281.0 in [#351](https://github.com/grafana/grafana-aws-sdk/pull/351)
- Fix typo in Route53Resolver metric name in [#349](https://github.com/grafana/grafana-aws-sdk/pull/349)
- Bump the aws-sdk-go-v2 group with 2 updates in [#343](https://github.com/grafana/grafana-aws-sdk/pull/343)
- Bump the aws-sdk-go-v2 group with 5 updates in [#342](https://github.com/grafana/grafana-aws-sdk/pull/342)

## 1.3.0

- Feat: add session token support for sigv4 (to support the auth service) in [#340](https://github.com/grafana/grafana-aws-sdk/pull/340)
- add error check to stop panic [#325](https://github.com/grafana/grafana-aws-sdk/pull/325)
- Update workflows and templates [#333](https://github.com/grafana/grafana-aws-sdk/pull/333)
- Update dependabot groups [#332](https://github.com/grafana/grafana-aws-sdk/pull/332)
- Dependency updates:
  - bump to match go.mod [#326](https://github.com/grafana/grafana-aws-sdk/pull/326)
  - Bump the aws-sdk-go-v2 group with 2 updates [#337](https://github.com/grafana/grafana-aws-sdk/pull/337)
  - Bump actions/stale from 9 to 10 [#327](https://github.com/grafana/grafana-aws-sdk/pull/327)
  - Bump actions/checkout from 4 to 5 [#298](https://github.com/grafana/grafana-aws-sdk/pull/298)
  - Bump github.com/aws/aws-sdk-go-v2/config from 1.31.7 to 1.31.8 [#334](https://github.com/grafana/grafana-aws-sdk/pull/334)
  - Bump github.com/aws/aws-sdk-go-v2/config from 1.31.6 to 1.31.7 [#329](https://github.com/grafana/grafana-aws-sdk/pull/329)
  - Bump github.com/aws/aws-sdk-go-v2/feature/ec2/imds from 1.18.6 to 1.18.7 [#328](https://github.com/grafana/grafana-aws-sdk/pull/328)
  - Bump github.com/aws/aws-sdk-go-v2/config from 1.31.5 to 1.31.6 [#324](https://github.com/grafana/grafana-aws-sdk/pull/324)
  - Bump github.com/aws/aws-sdk-go-v2/credentials from 1.18.9 to 1.18.10 [#323](https://github.com/grafana/grafana-aws-sdk/pull/323)
  - Bump github.com/aws/aws-sdk-go-v2 from 1.38.2 to 1.38.3 [#322](https://github.com/grafana/grafana-aws-sdk/pull/322)
  - Bump github.com/stretchr/testify from 1.11.0 to 1.11.1 [#319](https://github.com/grafana/grafana-aws-sdk/pull/319)
  - Bump github.com/aws/aws-sdk-go-v2/config from 1.31.2 to 1.31.5 [#321](https://github.com/grafana/grafana-aws-sdk/pull/321)
  - Bump github.com/grafana/grafana-plugin-sdk-go from 0.278.0 to 0.279.0 [#313](https://github.com/grafana/grafana-aws-sdk/pull/313)
  - Bump github.com/aws/aws-sdk-go-v2/credentials from 1.18.6 to 1.18.8 [#317](https://github.com/grafana/grafana-aws-sdk/pull/317)

## 1.2.0

- Add clusterId dimension to AWS/ElastiCache namespace in [#305](https://github.com/grafana/grafana-aws-sdk/pull/305)
- Bump github.com/stretchr/testify from 1.10.0 to 1.11.0 in [#312](https://github.com/grafana/grafana-aws-sdk/pull/312)
- Bump github.com/aws/aws-sdk-go-v2/config from 1.31.0 to 1.31.2 in [#308](https://github.com/grafana/grafana-aws-sdk/pull/308)
- Bump github.com/aws/aws-sdk-go-v2/config from 1.30.3 to 1.31.0 in [#304](https://github.com/grafana/grafana-aws-sdk/pull/304)
- Bump github.com/aws/aws-sdk-go-v2/service/sts from 1.37.0 to 1.37.1 in [#306](https://github.com/grafana/grafana-aws-sdk/pull/306)
- Bump github.com/aws/aws-sdk-go-v2/credentials from 1.18.3 to 1.18.4 in [#301](https://github.com/grafana/grafana-aws-sdk/pull/301)
- Bump github.com/aws/aws-sdk-go-v2/service/sts from 1.36.0 to 1.37.0 in [#303](https://github.com/grafana/grafana-aws-sdk/pull/303)

## 1.1.1

- Stop automatically setting us-gov endpoints as fips in [#302](https://github.com/grafana/grafana-aws-sdk/pull/302)
- Bump github.com/aws/aws-sdk-go-v2/config from 1.29.17 to 1.29.18 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/277
- Bump github.com/grafana/sqlds/v4 from 4.2.4 to 4.2.6 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/280
- Bump github.com/aws/smithy-go from 1.22.4 to 1.22.5 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/286
- Bump github.com/grafana/sqlds/v4 from 4.2.6 to 4.2.7 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/287
- Bump github.com/aws/aws-sdk-go-v2/feature/ec2/imds from 1.16.33 to 1.17.0 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/288
- Bump github.com/aws/aws-sdk-go-v2/service/sts from 1.34.1 to 1.35.0 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/289
- Bump github.com/aws/aws-sdk-go-v2/config from 1.29.18 to 1.30.1 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/293
- Bump github.com/aws/aws-sdk-go-v2 from 1.37.0 to 1.37.2 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/294
- Bump github.com/aws/aws-sdk-go-v2/service/sts from 1.35.0 to 1.35.1 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/295
- Bump github.com/aws/aws-sdk-go-v2/credentials from 1.17.71 to 1.18.1 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/296
- Bump github.com/aws/aws-sdk-go-v2/config from 1.30.1 to 1.30.3 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/297
- Bump github.com/aws/aws-sdk-go-v2/feature/ec2/imds from 1.18.2 to 1.18.3 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/300

## 1.1.0

- Bugifx: Fix custom sts endpoint in [#283](https://github.com/grafana/grafana-aws-sdk/pull/283)
- Add missing EMRServerless dimensions in [#282](https://github.com/grafana/grafana-aws-sdk/pull/282)

## 1.0.6

- Add support for auto-merging dependabot updates by @kevinwcyu in https://github.com/grafana/grafana-aws-sdk/pull/255
- Bump github.com/grafana/sqlds/v4 from 4.2.3 to 4.2.4 by @dependabot[bot] in https://github.com/grafana/grafana-aws-sdk/pull/271
- Add CloudWatch Network Monitor namespace by @jacobwoffenden in https://github.com/grafana/grafana-aws-sdk/pull/272
- Add Application Signals metrics by @iwysiu in https://github.com/grafana/grafana-aws-sdk/pull/273
- Mark unsupported auth type errors as downstream by @iwysiu in https://github.com/grafana/grafana-aws-sdk/pull/275

## 1.0.5

- Rerelease for internal reasons

## 1.0.4

- Fix: handle (and try to avoid) panic in sigv4 middleware by @njvrzm in [#269](https://github.com/grafana/grafana-aws-sdk/pull/269)
- Remove pr_commands by @kevinwcyu in [#266](https://github.com/grafana/grafana-aws-sdk/pull/266)

## 1.0.3

- Fix transport and cache bugs by @njvrzm in [#267](https://github.com/grafana/grafana-aws-sdk/pull/267)

## 1.0.2

- Add some missing auth config handling by @njvrzm in [#263](https://github.com/grafana/grafana-aws-sdk/pull/263)

## 1.0.1

- Fix: Use empty sha256 hash if request's GetBody method is nil by @njvrzm in [#262](https://github.com/grafana/grafana-aws-sdk/pull/262)

## 1.0.0

- Add SigV4 middleware for aws-sdk-go-v2 by @njvrzm in [#257](https://github.com/grafana/grafana-aws-sdk/pull/257)
- Remove aws-sdk-go v1 entirely )@njvrzm in [#258](https://github.com/grafana/grafana-aws-sdk/pull/258)
- Chore: Migrate to github actions for CI by @idastambuk in [#259](https://github.com/grafana/grafana-aws-sdk/pull/259)
- fix: bump to address vulnerabilities in go1.24.2 by @njvrzm in [#254](https://github.com/grafana/grafana-aws-sdk/pull/254)
- Add missing opt in regions (thailand/mexico/malaysia/taipei) by @chriscerie in [#250]
- Dependency updates:
  - Bump the all-go-dependencies group across 1 directory with 7 updates by @dependabot in [#256](https://github.com/grafana/grafana-aws-sdk/pull/256)

## 0.38.7

- Cloudwatch metrics: fix uppercase for metrics in [#252](https://github.com/grafana/grafana-aws-sdk/pull/252)

## 0.38.6

- Fix: use configured externalID when not using Grafana Assume Role by @njvrzm in [#248](https://github.com/grafana/grafana-aws-sdk/pull/248)

## 0.38.5

- Fix externalID handling by @njvrzm in [#246](https://github.com/grafana/grafana-aws-sdk/pull/246)
- Add CloudWatch AWS/EKS metrics and dimensions by @jangaraj in [#242](https://github.com/grafana/grafana-aws-sdk/pull/242)
- Bump github.com/grafana/grafana-plugin-sdk-go by @dependabot in [#241](https://github.com/grafana/grafana-aws-sdk/pull/241)

## 0.38.4

- Add AvailableMemory metric for the DMS service by @andriikushch in [#244](https://github.com/grafana/grafana-aws-sdk/pull/244)
- Github actions: Add token write permission by @idastambuk in [#243](https://github.com/grafana/grafana-aws-sdk/pull/243)
- Fix: Workspace IAM Role auth method does not need special handling by @njvrzm in [#245](https://github.com/grafana/grafana-aws-sdk/pull/245)

## 0.38.3

- Chore: add zizmore ignore rule in [#239](https://github.com/grafana/grafana-aws-sdk/pull/239)
- Bugfix: Sigv4: Use externalId when signing with sigv4 in [#238](https://github.com/grafana/grafana-aws-sdk/pull/238)
- Bump the all-go-dependencies with 9 updates, update go lint and vulnerability check image tags in [#232](https://github.com/grafana/grafana-aws-sdk/pull/232)
- Bump golang.org/x/net from 0.34.0 to 0.36.0 in the go_modules group in [#210](https://github.com/grafana/grafana-aws-sdk/pull/210)

## 0.38.2

- Support passing session token with v2 auth by @njvrzm in [#234](https://github.com/grafana/grafana-aws-sdk/pull/234)
- Add vault tokens and zizmor config by @katebrenner in [#236](https://github.com/grafana/grafana-aws-sdk/pull/236)
- Update network firewall metrics by @tristanburgess in [#237](https://github.com/grafana/grafana-aws-sdk/pull/237)

## 0.38.1

- Cleanup github actions files by @iwysiu in [#233](https://github.com/grafana/grafana-aws-sdk/pull/233)
- Fix check for multitenant temporary credentials by @iwysiu in [#235](https://github.com/grafana/grafana-aws-sdk/pull/235)

## 0.38.0

- Add support for multitenant temporary credentials to v1 path by @iwysiu in [#231](https://github.com/grafana/grafana-aws-sdk/pull/231)

## 0.37.0

- Fix: clone default transport instead of using it for PDC by @njvrzm in [#229](https://github.com/grafana/grafana-aws-sdk/pull/229)
- Fix paths for multitenant [#228](https://github.com/grafana/grafana-aws-sdk/pull/228)

## 0.36.0

- Add dimensions to msk connect and pipe metric namespaces by @rrhodes in [#223](https://github.com/grafana/grafana-aws-sdk/pull/223)
- Fix: Use DefaultClient in awsauth if given nil HTTPClient by @njvrzm in [#226](https://github.com/grafana/grafana-aws-sdk/pull/226)

## 0.35.0

- Update Namespace Metrics and Dimensions tests, add missing dimensions by @rrhodes in https://github.com/grafana/grafana-aws-sdk/pull/218
- Add DBLoadRelativeToNumVCPUs metric to RDS by @tristanburgess in https://github.com/grafana/grafana-aws-sdk/pull/219
- Add support for multi tenant temporary credentials by @iwysiu in https://github.com/grafana/grafana-aws-sdk/pull/213

## 0.34.0

- feat: Add metrics for lambda event source mappings by @rrhodes in https://github.com/grafana/grafana-aws-sdk/pull/216
- Enable dataproxy.row_limit configuration option from Grafana by @kevinwcyu in https://github.com/grafana/grafana-aws-sdk/pull/215

## 0.33.1

- Fix: use alternate STS endpoint for STS interaction if given by @njvrzm in https://github.com/grafana/grafana-aws-sdk/pull/214

## 0.33.0

- Update CodeBuild metrics and dimensions by @hectorruiz-it in https://github.com/grafana/grafana-aws-sdk/pull/209
- Add support for aws-sdk-go-v2 authentication by @njvrzm in https://github.com/grafana/grafana-aws-sdk/pull/202

## 0.32.0

- AWSDS: Add QueryExecutionError type

## 0.31.8

- Bump github.com/grafana/grafana-plugin-sdk-go from 0.265.0 to 0.266.0 in the all-go-dependencies group by @dependabot in https://github.com/grafana/grafana-aws-sdk/pull/204
- Bump the all-go-dependencies group across 1 directory with 2 updates by @dependabot in https://github.com/grafana/grafana-aws-sdk/pull/201
- Add missing LegacyModelInvocations AWS bedrock metric by @drmdrew in https://github.com/grafana/grafana-aws-sdk/pull/200
- Chore: add label to external contributions by @kevinwcyu in https://github.com/grafana/grafana-aws-sdk/pull/198
- Update CloudWatch AWS/EBS metrics and dimensions by @idastambuk in https://github.com/grafana/grafana-aws-sdk/pull/197
- Bump the all-go-dependencies group with 3 updates by @dependabot in https://github.com/grafana/grafana-aws-sdk/pull/194

## 0.31.7

- Bump the all-go-dependencies group across 1 directory with 4 updates by @dependabot in https://github.com/grafana/grafana-aws-sdk/pull/190
- Bump the all-go-dependencies group across 1 directory with 3 updates by @dependabot in https://github.com/grafana/grafana-aws-sdk/pull/193

## 0.31.6

- Add new SQS FIFO metrics by @thepalbi in https://github.com/grafana/grafana-aws-sdk/pull/187
- Add aws-sdk-go-v2 credentials provider (session wrapper) by @njvrzm in https://github.com/grafana/grafana-aws-sdk/pull/185

## 0.31.5

- Update dependencies in https://github.com/grafana/grafana-aws-sdk/pull/176
  - actions/checkout from 2 to 4
  - tibdex/github-app-token from 1.8.0 to 2.1.0
- Update github.com/grafana/sqlds/v4 from 4.1.2 to 4.1.3 in https://github.com/grafana/grafana-aws-sdk/pull/178
- Remove ReadAuthSettings deprecation warning in https://github.com/grafana/grafana-aws-sdk/pull/184
- Add metrics for elasticache serverless in https://github.com/grafana/grafana-aws-sdk/pull/183
- Update AWS/AmplifyHosting metrics in https://github.com/grafana/grafana-aws-sdk/pull/186

## 0.31.4

- Update dependencies in https://github.com/grafana/grafana-aws-sdk/pull/175
  - github.com/aws/aws-sdk-go from v1.51.31 to v1.55.5
  - github.com/grafana/grafana-plugin-sdk-go from v0.250.0 to v0.258.0
  - github.com/grafana/sqlds/v4 from v4.1.0 to v4.1.2
- Update AWS/SES metrics and dimensions in https://github.com/grafana/grafana-aws-sdk/pull/174

## 0.31.3

- Update CloudWatch Metrics for AWS IoT SiteWise in https://github.com/grafana/grafana-aws-sdk/pull/172

## 0.31.2

- Upgrade grafana-plugin-sdk-go to v0.250.0 in https://github.com/grafana/grafana-aws-sdk/pull/170

## 0.31.1

- Mark dowstream errors in sessions.go in https://github.com/grafana/grafana-aws-sdk/pull/169

## 0.31.0

- Update sqlds to v4.1.0 in https://github.com/grafana/grafana-aws-sdk/pull/166
- Add AmazonMWAA and missing Aurora RDS Metrics in https://github.com/grafana/grafana-aws-sdk/pull/165
- Add more metrics to the services in https://github.com/grafana/grafana-aws-sdk/pull/161

## 0.30.0

- Sort NamespaceMetricsMap by @andriikushch in https://github.com/grafana/grafana-aws-sdk/pull/156
- Add expected casing for AWS/Kafka TCPConnections by @kgeckhart in https://github.com/grafana/grafana-aws-sdk/pull/158
- Move AWS/DataLifeCycleManager metrics to AWS/EBS by @iwysiu in https://github.com/grafana/grafana-aws-sdk/pull/159

## 0.29.0

- Support errorsource by @njvrzm in https://github.com/grafana/grafana-aws-sdk/pull/155
- Add DatabaseCapacityUsageCountedForEvictPercentage for AWS/ElastiCache by @andriikushch in https://github.com/grafana/grafana-aws-sdk/pull/152
- Add some missing metrics to AWS/ElastiCache by @andriikushch in https://github.com/grafana/grafana-aws-sdk/pull/153

## 0.28.0

- Add SigV4MiddlewareWithAuthSettings and deprecate SigV4Middleware [#150](https://github.com/grafana/grafana-aws-sdk/pull/150)

[Breaking Change] `sigv4.New` now expects the auth settings to be passed in instead of fetched from environment variables.

## 0.27.1

- add case sensitive metric name millisBehindLatest for KinesisAnalytics by @tristanburgess in https://github.com/grafana/grafana-aws-sdk/pull/148

## v0.27.0

- Add GetSessionWithAuthSettings and Deprecate GetSession [#144](https://github.com/grafana/grafana-aws-sdk/pull/144)

## v0.26.1

- Add CloudWatch Metrics and Dimension Key maps by @iwysiu in [#142](https://github.com/grafana/grafana-aws-sdk/pull/142)

## v0.26.0

- **breaking**: Add more context handling @njvrzm in [#139](https://github.com/grafana/grafana-aws-sdk/pull/139)
- upgrade all deps by @tristanburgess in [#134](https://github.com/grafana/grafana-aws-sdk/pull/134)
- Cleanup: typos, unused methods & parameters, docstrings, etc. by @njvrzm in [#138](https://github.com/grafana/grafana-aws-sdk/pull/138)

## v0.25.1

- Fix: aws sts assume role with custom endpoint in [#136](https://github.com/grafana/grafana-aws-sdk/pull/136)

## v0.25.0

- Add SigV4 middleware from Grafana core.

## v0.24.0

- Sessions: Use STS regional endpoint in assume role for opt-in regions in [#129](https://github.com/grafana/grafana-aws-sdk/pull/129)
- Add health check for async queries in [#124](https://github.com/grafana/grafana-aws-sdk/pull/125)

## v0.23.1

-Fix warning for getting GF_SECURE_SOCKS_DATASOURCE_PROXY_SERVER_ENABLED env variable [#125](https://github.com/grafana/grafana-aws-sdk/pull/125)

## v0.23.0

- Deprecate using environment variables for auth settings in sessions [#121](https://github.com/grafana/grafana-aws-sdk/pull/121)

## v0.22.0

- Add ReadAuthSettings to get config settings from context [#118](https://github.com/grafana/grafana-aws-sdk/pull/118)

## v0.21.0

- Update grafana-plugin-sdk-go to v0.201.0
- Update sqlds to v3.2.0

## v0.20.0

- Add ca-west-1 to list of opt-in regions @zspeaks [#111](https://github.com/grafana/grafana-aws-sdk/pull/111)

## v0.19.3

- Fix assuming a role with an endpoint set
- Include invalid authType in error message
- Update go.opentelemetry.io/contrib/instrumentation/net/http/httptrace/otelhttptrace from 0.37.0 to 0.44.0

## v0.19.2

- Update grafana-plugin-sdk-go from v0.134.0 to v0.172.0
- Update go from 1.17 to 1.20
- Add AMAZON_MANAGED_GRAFANA to the UserAgent string header

## v0.19.1

- Update aws-sdk from v1.44.9 to v1.44.323

## v0.19.0

- Add `il-central-1` to opt-in region list

## v0.18.0

- Add Support for Temporary Credentials in Grafana Cloud @idastambuk @sarahzinger [84](https://github.com/grafana/grafana-aws-sdk/pull/84)
- Add Contributing.md file

## v0.17.0

- Add GetDatasourceLastUpdatedTime util for client caching @iwysiu in [#90](https://github.com/grafana/grafana-aws-sdk/pull/90)

## v0.16.1

- ShouldCacheQuery should handle nil responses @iwysiu in [#87](https://github.com/grafana/grafana-aws-sdk/pull/87)

## v0.16.0

- Add ShouldCacheQuery util for async caching @iwysiu in [#85](https://github.com/grafana/grafana-aws-sdk/pull/85)

## v0.15.1

- Fix expressions with async datasource @iwysiu in [#83](https://github.com/grafana/grafana-aws-sdk/pull/83)

## v0.15.0

Updating opt-in regions list by @eunice98k in https://github.com/grafana/grafana-aws-sdk/pull/80

## v0.13.0

- Fix connections for multiple async datasources @iwysiu in [#73](https://github.com/grafana/grafana-aws-sdk/pull/73)
- Pass query args to GetAsyncDB @kevinwcyu in [#71](https://github.com/grafana/grafana-aws-sdk/pull/71)

## v0.12.0

Updating opt-in regions list by @robbierolin in https://github.com/grafana/grafana-aws-sdk/pull/66

## v0.11.0

Switch ec2 role cred provider to remote cred provider https://github.com/grafana/grafana-aws-sdk/pull/62

## v0.9.0

[Breaking Change] Refactor `GetSession` method to allow adding the data source config and the user agent to configure the default HTTP client.

## v0.8.0

Added interfaces and functions for SQL data sources
