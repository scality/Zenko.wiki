## Zenko

Zenko download available at [Zenko-1.0.0-RC2](https://github.com/scality/Zenko/archive/1.0.0-RC2.tar.gz).

* Merge pull request [#186](https://github.com/scality/zenko/pull/186) from scality/bugfix/ZENKO-710-https-proxy
* bf: allow optional proxy certs
* Merge pull request [#184](https://github.com/scality/zenko/pull/184) from scality/improvement/ZENKO-709-delete-cert-configuration
* chore: delete unnecessary cert configuration var
* Merge pull request [#183](https://github.com/scality/zenko/pull/183) from scality/bugfix/ZENKO-709-fix-azure-https-proxy
* Merge pull request [#170](https://github.com/scality/zenko/pull/170) from scality/DOC/discourse
* DOC: adding template to show Zenko forums in pages
* Merge pull request [#182](https://github.com/scality/zenko/pull/182) from scality/bugfix/ZENKO-699_Fix_Lifecycle_Test
* bugfix: azure behind an https proxy
* bug(zenko-699): Fix Lifecycle Test
* Merge pull request [#180](https://github.com/scality/zenko/pull/180) from scality/bugfix/ZENKO-696_Fix_E2E_CRR_Tests
* bug(zenko-696): Fix CRR Tests
* Merge pull request [#181](https://github.com/scality/zenko/pull/181) from scality/feature/rc2-bump
* chore: bump zenko filer to rc2
* chore: bump backbeat to rc2
* chore: bump cloudserver and s3-data to rc2
* Merge pull request [#179](https://github.com/scality/zenko/pull/179) from scality/feature/ZENKO-679-storage-limit
* chore: cloudserver image bump
* ft: add options for storage limits
* Merge pull request [#178](https://github.com/scality/zenko/pull/178) from scality/bugfix/ZENKO-652-hide-ci-configuration
* Merge pull request [#176](https://github.com/scality/zenko/pull/176) from scality/feature/ZENKO-691-basic-upgrade-procedure
* docs: Add info on upgrading Zenko
* Merge pull request [#177](https://github.com/scality/zenko/pull/177) from scality/improvement/zenko-filer-node-port
* ci: remove configuration from user-observable part
* chore: zenko-filer NodePort service
* Merge pull request [#175](https://github.com/scality/zenko/pull/175) from scality/chore/ZENKO-651_enable_e2e_linting
* chore(zenko-651): Fix formatting and enable linting for e2e tests
* Merge pull request [#174](https://github.com/scality/zenko/pull/174) from scality/feature/ZENKO-596-add-redis-ha-option
* Merge pull request [#173](https://github.com/scality/zenko/pull/173) from scality/feature/ZENKO-637-add-proxy-cert-config
* feat: add support for https proxy certificate
* Merge pull request [#172](https://github.com/scality/zenko/pull/172) from scality/feature/ZENKO-633-update-redis-ha
* Merge pull request [#171](https://github.com/scality/zenko/pull/171) from scality/feature/ZENKO-645/addOrbitManagementConfigurables
* ft: Update redis-ha to latest version
* ft: change README endpoint
* ft: ZENKO-645 add additional orbit managment vars
* feature: add redis ha connectivity to cloudserver

## Cloudserver
* bugfix: gcp behind an https proxy
* bugfix: ZENKO-315 Update create NFS bucket script
* bugfix: ZENKO-665 Only create version for replica
* bf: ZENKO 646 allow mdsearch by replication status
* ft: add "no_proxy" environment variables
* Merge branch 'feature/ZENKO-679-utapi-config' into q/8.0
* Merge branch 'bugfix/ZENKO-632-readable-destroy' into q/8.0
* ft: Add storage quota config
* bugfix: ZENKO-632 avoid process crash
* Merge branch 'bugfix/ZENKO-635-deleteMarkerReplicatedToRoot' into q/8.0
* bf: ZENKO-635 delete marker not replicated correctly
* Merge branch 'feature/ZENKO-562' into q/8.0
* bf: ZENKO 676 - only location metric
* feat: set replication endpoints config file path
* Merge branch 'bugfix/ZENKO-659-getReplicationInfoWithPreferredRead' into q/8.0
* Merge branch 'improvement/ZENKO-641-websocket-exception' into q/8.0
* improvement: log errors to avoid ws throwing exceptions
* bf: ZENKO-659 fix "storageType" in object replicationInfo
* Merge branch 'w/8.0/improvement/using-vault-on-all-secrets' into tmp/octopus/q/8.0
* Merge branch 'improvement/using-vault-on-all-secrets' into tmp/octopus/w/8.0/improvement/using-vault-on-all-secrets
* ci: improving secret handling in CI
* ft: ZENKO 637 add proxy cert env var
* Fix: Add Accept-Ranges header to response

## Backbeat

* bugfix: ZENKO-621 Check redis command error
* bugfix: ZENKO-621 Failed CRR metrics retry
* Merge branch 'bugfix/ZENKO-688-exitProcessesWhenSetupFails' into q/8.0
* bugfix: ZENKO-684 change log lvl to debug
* improvement: ZENKO-483 Monitor CRR Upload doc
* bf: ZENKO-688 exit backbeat processes when start() fails
* Merge branch 'bugfix/ZENKO-683/check-array-length' into q/8.0
* bugfix: ZENKO-683 Check length of array
* Merge remote-tracking branch 'origin/bugfix/set-dependencies' into w/8.0/bugfix/set-dependencies
* Merge branch 'development/7.4' into feature/forward-port-7.4-to-8.0
* Merge branch 'feature/ZENKO-562' into q/8.0
* feat: extend bootstrap list and account configuration
* bf: ZENKO 617 mongo ingestion on qp startup
* Merge branch 'bugfix/ZENKO-620_Fix_GC_Readiness_Probe' into q/8.0
* improvement: Add dump.rdb to gitignore
* feat(zenko-620): Fix GC Readiness Probes
* feature: ZENKO-483 Monitor CRR upload
* Merge branch 'improvement/ZENKO-631/preferred_read' into q/8.0
* bugfix: ZENKO-638 Use query params for API route
* TEST: ZENKO-631 replication to preferred_read location
* FX: ZENKO-631 replication to preferred_read location
* [Workflow] First branching: Use commit hashs instead of tags for dependencies
* Freeze dependencies to 7.4.0.3
* Merge pull request [#304](https://github.com/scality/backbeat/pull/304) from scality/backport/S3C-1473-z/1.0
* chore: reflect metrics in bytes
* bf: fix/convert to bytes for crr size stats