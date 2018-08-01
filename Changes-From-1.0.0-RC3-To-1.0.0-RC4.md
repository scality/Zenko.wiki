# Zenko Changelog

## NOTES:
When upgrading, be sure to clean up the old tarballs in `Zenko/charts/zenko/charts` and rebuild using `helm dependency build zenko` as there may be conflicts that occur from charts that have been removed. See #232 #246 

## Notable Fixes/Updates:
* Race conditions that were causing installation problems because of the redis-ha chart have been fixed #246 
* Offline configuration options #150 
* CI stabilization and increased test coverage #245 #235 #227 #231 #228 #214 
* Removes "localCache" redis in favor of redis-ha #232
* More detailed install documentation #135

## Merges
Full changelog for Zenko and dependencies changes from 1.0.0-RC3 to 1.0.0-RC4 can be found [here](https://github.com/scality/Zenko/wiki/Changes-From-1.0.0-RC3-To-1.0.0-RC4).

* Merge pull request [#247](https://github.com/scality/zenko/pull/247) from scality/bugfix/ZENKO-897-s3data
* bf: revert to default storage values
* Merge pull request [#233](https://github.com/scality/zenko/pull/233) from scality/feature/ZENKO-846/add-retry-test
* bugfix: ZENKO-881 Delete blobs before source
* feature: ZENKO-846 Add retry test
* Merge pull request [#232](https://github.com/scality/zenko/pull/232) from scality/ft/ZENKO-759
* ft: remove redis local cache
* feat: update backbeat to 8.0.7-RC4
* Merge pull request [#239](https://github.com/scality/zenko/pull/239) from scality/feature/ZENKO-788-crrMetricE2E
* feat: update cloudserver to 8.0.8-RC4
* ft: ZENKO-788 update crr metrics e2e tests
* Merge pull request [#234](https://github.com/scality/zenko/pull/234) from scality/feature/ZENKO-805/CRR-one-to-many
* Merge pull request [#246](https://github.com/scality/zenko/pull/246) from scality/ft/ZENKO-875
* ft: update ci with scality repo
* ft: use zenko redis image
* chore: update requirements for new redis-ha
* feature: ZENKO-805 CRR one-to-many
* docs: update docs for scality helm repo
* Merge pull request [#245](https://github.com/scality/zenko/pull/245) from scality/bugfix/ZENKO-888_Fix_GCP_object_deletion_bug
* Merge pull request [#150](https://github.com/scality/zenko/pull/150) from scality/feature/ZENKO-562-orbit-disabled
* Merge pull request [#221](https://github.com/scality/zenko/pull/221) from scality/feature/ZENKO-845/object-monitor-throughput-route
* bf(ZENKO-888): Fixd GCP object deletion bug
* Merge pull request [#135](https://github.com/scality/zenko/pull/135) from scality/DocReview
* feat: extend support without orbit
* feature: ZENKO-845 Object monitor throughput test
* feat: add zenko tools Dockerfile
* Merge pull request [#237](https://github.com/scality/zenko/pull/237) from scality/bugfix/ZENKO-884_Honor_PUSH_STATS_in_push_mode
* Merge pull request [#235](https://github.com/scality/zenko/pull/235) from scality/bugfix/ZENKO-881_Reduce_Azure_E2E_Flakiness
* Doc: New RST files, extensive rework
* bf(ZENKO-881): Reduce Azure Test Flakiness add a prefix checking to cleanup_azure_bucket, similar to cleanup_bucket
* Merge pull request [#230](https://github.com/scality/zenko/pull/230) from scality/improvement/ZENKO-865-e2e-setup-documentation
* bf(ZENKO-884): Honor PUSH_STATS in push management mode
* ZENKO-865 - clarify setup for e2e CRR tests
* Merge pull request [#227](https://github.com/scality/zenko/pull/227) from scality/bugfix/ZENKO-763-objectTagsAreNotReplicated
* Merge pull request [#229](https://github.com/scality/zenko/pull/229) from scality/feature/ZENKO-782
* Merge pull request [#231](https://github.com/scality/zenko/pull/231) from scality/feature/ZENKO-850-Enable_GCP_CRR_Tests
* bf: ZENKO-763 re-enable tags replication tests
* Merge pull request [#226](https://github.com/scality/zenko/pull/226) from scality/feature/ZENKO-855_Enable_one_to_many_tests_in_eve
* feat(ZENKO-850): Enable GCP CRR test in eve
* ft: add replication factor to cloud server
* feature(ZENKO-855): Enable one to many replication tests in eve
* Merge pull request [#228](https://github.com/scality/zenko/pull/228) from scality/bugfix/ZENKO-862-ci-timeout
* bf: Fix timeout not correctly being set
* Merge pull request [#218](https://github.com/scality/zenko/pull/218) from scality/improvement/https-proxy-note
* chore: add note about http(s) proxies
* Merge pull request [#224](https://github.com/scality/zenko/pull/224) from scality/bugfix/ZENKO-853_Prevent_CI_name_clash
* bf(ZENKO-853): Prevent CI object name conflicts
* Merge pull request [#223](https://github.com/scality/zenko/pull/223) from scality/feature/ZENKO-841_Enable_pause_resume_tests_in_eve
* Merge pull request [#222](https://github.com/scality/zenko/pull/222) from scality/feature/ZENKO-767_Add_MPU_TESTING_flag
* Merge pull request [#202](https://github.com/scality/zenko/pull/202) from scality/feature/ZENKO-781-scaleOutBackbeatServices
* ft: increase install timeout
* Merge pull request [#215](https://github.com/scality/zenko/pull/215) from scality/bugfix/remove-bad-cloudserver-dashboard-stat
* feat(ZENKO-841): Enable Backbeat CRR pause/resume tests
* Add MPU_TESTING flag to ci-values.yml
* Merge pull request [#219](https://github.com/scality/zenko/pull/219) from scality/feature/ZENKO-367_Backbeat_tests_in_eve
* feat(zenko-367): Enable Backbeat AWS & Azure tests in eve
* ft: ZENKO-781 scale out backbeat services
* Merge pull request [#220](https://github.com/scality/zenko/pull/220) from scality/improvement/ZENKO-834
* rf: remove wait flags and programatically wait
* Merge pull request [#214](https://github.com/scality/zenko/pull/214) from scality/improvement/ci-secrets-update
* Merge pull request [#217](https://github.com/scality/zenko/pull/217) from scality/feature/ZENKO-822-fix-e2e-backbeat-api-env
* ZENKO-822: fix env for backbeat api e2e test
* bugfix: remove bad cloudserver dashboard stat
* ci: update method to fetch secrets


# Cloudserver Changelog
Link to container image of [s3](https://hub.docker.com/r/zenko/cloudserver/).
* chore: update arsenal commit hash
* feat: check metadata in non-deep healthchecks
* Merge branch 'bugfix/ZENKO-791-quota-update-on-putfail' into q/8.0
* Merge branch 'bugfix/ZENKO-884_Honor_PUSH_STATS_in_push_mode' into q/8.0
* bf: ZENKO-751 update arsenal package
* bf: ZENKO 791 quota update on put fail
* bf(ZENKO-884): Honor PUSH_STATS in push management mode
* bf: ZENKO-835 do not replicate lifecycle actions
* Merge branch 'feature/S3C-1602-logEndMessageInBackbeatRoutes' into tmp/octopus/w/8.0/feature/S3C-1602-logEndMessageInBackbeatRoutes
* bf: S3C-1602 log end message in backbeat routes
* improvement: ZENKO-762 read crr stats from Redis HA
* improvement: ZENKO-819 use regional endpoints
* feature: ZENKO 829 bump utapi for rc4
* Merge branch 'feature/ZENKO-777/addLocReplicationReports' into q/8.0
* ft: ZENKO-777 add pause/resume status reports


# Backbeat Changelog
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
