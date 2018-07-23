# Zenko Changelog

## NOTES:
When upgrading, be sure to clean up the old tarballs in `Zenko/charts/zenko/charts` and rebuild using `helm dependency build zenko` as there may be conflicts that occur because of the changes in [#205](https://github.com/scality/zenko/pull/205)

Zenko download available at [Zenko-1.0.0-RC3](https://github.com/scality/Zenko/archive/1.0.0-RC3.tar.gz).

* Merge pull request [#212](https://github.com/scality/zenko/pull/212) from scality/improvement/bump-nfs-rc3
* chore: bump nfs to rc3
* Merge pull request [#189](https://github.com/scality/zenko/pull/189) from scality/improvement/ZENKO-744-renameLifecycleProducerAndConsumer
* Merge pull request [#211](https://github.com/scality/zenko/pull/211) from scality/feature/ZENKO-814-soft-anti-affinity
* ft: cloudserver soft anti-affinity
* feat: update backbeat image tag to 8.0.6-RC3
* rf: ZENKO-744 rename lifecycle producer and consumer
* Merge pull request [#205](https://github.com/scality/zenko/pull/205) from scality/feature/ZENKO-779-cloudserver-refactor
* chore: move storage limit to orbit context
* chore: update ci values with updated orbit mode
* chore: update requirements.lock
* chore: rename cloudserver-front to cloudserver
* ft: add cloudserver manager
* chore: remove optional mongodb
* Merge pull request [#209](https://github.com/scality/zenko/pull/209) from scality/feature/ZENKO-695-helm-lint-on-ci
* Merge pull request [#210](https://github.com/scality/zenko/pull/210) from scality/improvement/bump-cloudserver-image
* chore: bump cloudserver to rc3
* Merge pull request [#207](https://github.com/scality/zenko/pull/207) from scality/bugfix/ZENKO-795-authenticateTestHTTPRequests
* ci: add helm lint step
* bugfix: helm lint errors
* bugfix: ZENKO-795 auth backbeat api requests
* Merge pull request [#206](https://github.com/scality/zenko/pull/206) from scality/feature/ZENKO-367/backbeat-end-to-end-tests-gcp
* Merge pull request [#204](https://github.com/scality/zenko/pull/204) from scality/feature/ZENKO-737-CRR-Pause-Resume-tests
* ZENKO-737: CRR Pause Resume e2e tests
* feature: ZENKO-367 CRR to GCP end-to-end tests
* Merge pull request [#203](https://github.com/scality/zenko/pull/203) from scality/bugfix/ZENKO-789-re-enable-grafana-tests
* Merge pull request [#199](https://github.com/scality/zenko/pull/199) from scality/feature/ZENKO-367/backbeat-end-to-end-tests-azure
* ci: re-enable grafana tests
* feature: ZENKO-367 CRR to Azure end-to-end tests
* Merge pull request [#154](https://github.com/scality/zenko/pull/154) from scality/feature/ZENKO-466-add-grafana-chart
* ci: disable grafana tests
* feat: optional prometheus chart
* feat: add grafana chart
* Merge pull request [#200](https://github.com/scality/zenko/pull/200) from scality/feature/ZENKO-740-crrMetricE2ETests
* ft: add e2e tests crr metrics/healthcheck
* Merge pull request [#198](https://github.com/scality/zenko/pull/198) from scality/feature/ZENKO-704/crr-object-monitor
* feature: ZENKO-704 Backbeat object monitor tests
* Merge pull request [#197](https://github.com/scality/zenko/pull/197) from scality/bugfix/ZENKO-772_Improve_CI_flakiness
* add retries to MPUs
* Merge pull request [#196](https://github.com/scality/zenko/pull/196) from scality/feature/ZENKO-605_Transient_source_endend_tests
* Merge pull request [#195](https://github.com/scality/zenko/pull/195) from scality/feature/ZENKO-367/backbeat-end-to-end-tests
* feat(zenko-739): Add Transient source test
* bf(zenko-772): Improve CI Flakiness
* feature: ZENKO-367 CRR to AWS end-to-end tests
* Merge pull request [#192](https://github.com/scality/zenko/pull/192) from scality/bugfix/ZENKO-566-re-enable-prometheus-tests
* bugfix: re-enable prometheus tests
* Merge pull request [#194](https://github.com/scality/zenko/pull/194) from scality/improvement/ZENKO-758-renameBackbeatReplicationPods
* Merge pull request [#188](https://github.com/scality/zenko/pull/188) from scality/improvement/ZENKO-738-rename-filer-to-nfs
* rf: ZENKO-758 rename replication pods
* Merge pull request [#191](https://github.com/scality/zenko/pull/191) from scality/bugfix/E2ETestMarkTypo
* bf: typo in wasabi 1-1 replication test mark
* Merge pull request [#193](https://github.com/scality/zenko/pull/193) from scality/bugfix/ZENKO-755_Fix_CRR_Creds
* bf(zenko-755): Fix crr credentials
* chore: rename zenko-filer to zenko-nfs
* Merge pull request [#187](https://github.com/scality/zenko/pull/187) from scality/bugfix/ZENKO-723_Explicit_MPU
* bugfix(zenko-723): Explicitly define when MPUs happen
* Merge pull request [#185](https://github.com/scality/zenko/pull/185) from scality/feature/ZENKO-702_Add_MPU_to_CRR
* feat(zenko-702) Add MPU to CRR tests

## Cloudserver Changelog
Link to container image of [cloudserver](https://hub.docker.com/r/zenko/cloudserver/).

* Merge branch 'improvement/ZENKO-760-no-cluster' into q/8.0
* Merge branch 'bugfix/ZENKO-745-uniqueLocationMetricsRedisKeys' into q/8.0
* improvement: ZENKO-760 prepare setup to work without cluster
* Merge branch 'improvement/ZENKO-780-configure-push-stats' into q/8.0
* Merge branch 'w/8.0/improvement/debug-s3-logs' into tmp/octopus/q/8.0
* bf: ZENKO-745 unique location metrics redis keys
* rf: configure push stats in poll mode
* bf: ZENKO 790 redis limit return
* Merge branch 'improvement/ZENKO-749-removeS3toS3ObjectTestFrom-aws-node-sdk' into q/8.0
* Merge branch 'development/8.0' into tmp/octopus/w/8.0/improvement/debug-s3-logs
* Merge remote-tracking branch 'origin/improvement/debug-s3-logs' into w/8.0/improvement/debug-s3-logs
* improvement: ZENKO-749 removed crr s3 to s3 object test from aws-node-sdk
* bf: ZENKO-660 api proxy fixes
* bf: ZENKO 773 failing lifecycle unit tests
* bf: bump arsenal version changes
* ft: improving debug of container logs
* bf(zenko-473): Handle a unspecified storage quota correctly
* bf: ZENKO 726 storage limit
* bf: ZENKO 726 storage limit config level

## Backbeat Changelog
Link to container image of [backbeat](https://hub.docker.com/r/zenko/backbeat/).
* bugfix: ZENKO-818 sensitive config in debug log
* Merge branch 'bugfix/ZENKO-812-fixesInLifecycleTagMatching' into q/8.0
* bf: ZENKO-812 fix LifecycleTask tags matching
* bugfix: ZENKO-808 add sub parts info azure crr
* bugfix: ZENKO-793 GCP MPU range calculation
* Merge branch 'improvement/ZENKO-744-renameLifecycleProducerAndConsumer' into q/8.0
* bugfix: ZENKO-623 Use range for external backend
* Merge branch 'bugfix/S3C-1550-zkProvisioningRaceCondition' into tmp/octopus/w/8.0/bugfix/S3C-1550-zkProvisioningRaceCondition
* bf: S3C-1550 race condition with raft session provisioning
* test: S3C-1550 add random delay <100ms in raft id provisioning
* Merge remote-tracking branch 'origin/improvement/CIEnvironmentVariableForTests' into w/8.0/improvement/CIEnvironmentVariableForTests
* test: use standard CI=true env var
* rf: ZENKO-744 more renaming of lifecycle component strings
* rf: ZENKO-744 update run target names in package.json
* rf: ZENKO-744 small JSDoc update
* rf: ZENKO-744 rename lifecycle classes
* rf: ZENKO-744 rename lifecycle producer and consumer files
* doc: transient CRR source
* Merge branch 'improvement/ZENKO-647-backbeat_API_Routes_Doc' into q/8.0
* improvement: ZENKO-647 update backbeat api doc
