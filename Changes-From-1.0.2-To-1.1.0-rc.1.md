# Zenko
* improvement: bump backbeat
* feat: add cosmos e2e tests
* Merge branch 'improvement/ZENKO-1592-rc-1' into q/1.1
* improvement: increase replication timeouts
* bf: revert deletion of upgrade info
* ci: enable trace logs in aws mock
* release: rc.1
* Merge branch 'feature/ZENKO-1486_KMIP_deployment_with_Zenko' into q/1.1
* ft(ZENKO-1486): Add KMIP support to clodserver chart
* Merge branch 'feature/ZENKO-1238-ingestion-E2E-misc-tests' into q/1.1
* bugfix: ZENKO-1677 increase lifecycle cron delay to 1mn
* feature: ZENKO-1238 detailed tests for ingestion and OOB on S3C
* Merge branch 'feature/ZENKO-1595_Crosspost_nightly_failures_to_hippo' into q/1.1
* Merge branch 'development/1.1' into documentation/ZENKO-1667_remove_scality-zenko_instances
* ft(ZENKO-1595): Crosspost nightly failures to hippo
* documentation: ZENKO-1667_remove_scality-zenko_instances
* chore: release 1.1-beta.0
* Merge branches 'development/1.1' and 'bugfix/ZENKO-1634' into tmp/octopus/w/1.1/bugfix/ZENKO-1634
* bf: missing service account file
* Merge branch 'documentation/ZENKO-1517_single_server_deployment' into q/1.1
* Merge branch 'documentation/ZENKO-1599_remove_glacier_references' into q/1.1
* documentation: ZENKO-1599_remove_glacier_references
* Merge branch 'feature/ZENKO-1383/transition-integration-tests-extra' into q/1.1
* Merge branch 'w/1.1/bugfix/ZENKO-1660-backport-ci-fixes' into tmp/octopus/q/1.1
* Merge branch 'documentation/ZENKO-1519_document_lifecycle_transition_REVISED' into q/1.1
* Merge branch 'bugfix/ZENKO-1665-file-backend' into q/1.1
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1660-backport-ci-fixes' into w/1.1/bugfix/ZENKO-1660-backport-ci-fixes
* Merge remote-tracking branch 'refs/remotes/origin/documentation/ZENKO-1519_document_lifecycle_transition' into documentation/ZENKO-1519_document_lifecycle_transition_REVISED
* ci: backport changes to CI
* [workaround] S3C-1383: reduce parallelism on MPU putPart
* Merge branch 'documentation/ZENKO-1636_get_rid_of_Enterprise' into q/1.1
* bugfix: explicit file backend
* Merge branch 'bugfix/ZENKO-1634-only-1-1' into q/1.1
* feature: ZENKO-1383 enable and extend lifecycle transition tests
* documentation: ZENKO-1636_get_rid_of_Enterprise
* documentation: ZENKO-1519_document_lifecycle_transition_REVISED
* Merge branch 'bugfix/ZENKO-1634' into w/1.1/bugfix/ZENKO-1634
* bf: missing service account file
* documentation: ZENKO-1519_document_lifecycle_transition
* documentation: ZENKO-1517_single_server_deployment
* ft: ZENKO-1238 E2E s3c ingestion tests
* Merge branch 'documentation/ZENKO-1046_add_Ceph_backend' into q/1.1
* Merge pull request [#610](https://github.com/scality/zenko/pull/610) from scality/bugfix/ZENKO-1630_Fix_invalid_ci_crontab
* bf(ZENKO-1630): Fix invalid CI crontab
* Merge branch 'development/1.1' into documentation/ZENKO-1517_single_server_deployment
* documentation: ZENKO-1517_single_server_deployment
* documentation: ZENKO-1046_add_Ceph_backend
* ft: add aws mocks
* docs: additional 1.1 upgrade info
* ft: upgrade mongo capabilities from 3.4
* Merge branch 'documentation/ZENKO-1519_document_lifecycle_transition' into q/1.1
* Merge branch 'documentation/ZENKO-1549_add_GET_bucket_list_objects_v2' into q/1.1
* Merge branch 'documentation/ZENKO-1569_add_upgrade_information' into q/1.1
* documentation: ZENKO-1549_add_GET_bucket_list_objects_v2
* documentation: ZENKO-1519_document_lifecycle_transition
* documentation: ZENKO-1569_add_upgrade_information
* ft: bump zenko version to 1.1.0-alpha.0
* ci: always pull backbeat image
* Merge branches 'w/1.1/bugfix/ZENKO-1576' and 'q/568/1.0/bugfix/ZENKO-1576' into tmp/octopus/q/1.1
* Merge branch 'bugfix/ZENKO-1576' into q/1.0
* Merge branch 'bugfix/ZENKO-1576' into tmp/octopus/w/1.1/bugfix/ZENKO-1576
* Merge branch 'bugfix/ZENKO-1600' into tmp/octopus/w/1.1/bugfix/ZENKO-1600
* ci: bump releng image
* Merge branch 'bugfix/ZENKO-1600' into tmp/octopus/w/1.1/bugfix/ZENKO-1600
* ci: fix namespace overlap
* Merge branch 'feature/ZENKO-1596-bump-kafka-manager' into q/1.1
* ft: expose rclone tunables
* chore: update redis-ha chart
* Merge pull request [#562](https://github.com/scality/zenko/pull/562) from fabriziofortino/kafka-manager-1.3.3.23
* chore: bump kafka-manager version
* Merge branch 'bugfix/ZENKO-1584_Remove_pinned_cloudserver_image' into q/1.1
* Merge branch 'bugfix/ZENKO-1530_Fix_flakey_object_monitor_test' into q/1.1
* bf(ZENKO-1530): Fix flakey object monitor test
* bf(ZENKO-1584): Remove pinned cloudserver image
* Merge branch 'bugfix/ZENKO-1581_Switch_to_sf-devops' into q/1.1
* bugfix: add proper ACLs for rclone
* bf(ZENKO-1581): Switch channel to #sf-devsop
* Merge branch 'documentation/ZENKO-1574_move_tox.ini_out_of_top_dir' into q/1.1
* documentation: ZENKO-1574_move_tox.ini_out_of_top_dir
* feat(ZENKO-1555): Move Nightlies to RelEng
* Merge branch 'bugfix/ZENKO-1450_Fix_s3_fuzzer' into q/1.1
* chore: add vendor dependencies
* bf(ZENKO-1450): Refactor and fix nightly s3-fuzzer run
* ft: add scheduler service account
* Merge branch 'improvement/ZENKO-1562_HTML_date' into q/1.1
* Merge branch 'feature/ZENKO-1503-add-the-cosmos-scheduler' into q/1.1
* Merge branch 'feature/ZENKO-1557-initial-ingestion' into q/1.1
* feat: add Cosmos scheduler
* Merge branch 'bugfix/ZENKO-1513-flakyTestCRRDeleteMarker' into q/1.0
* Merge branches 'w/1.1/bugfix/ZENKO-1513-flakyTestCRRDeleteMarker' and 'q/528/1.0/bugfix/ZENKO-1513-flakyTestCRRDeleteMarker' into tmp/octopus/q/1.1
* ft: template common labels
* ft: add initial ingestion job
* improvement: ZENKO-1562 add HTML date
* Merge branch 'feature/ZENKO-1556-pv-guarantees' into q/1.1
* feat: add Cosmos Go client
* ft: guarantee a pvc will attach to the corresponding pv
* docs: update docs to reflect chart changes
* ft: use comma separated mount options
* Merge branch 'feature/ZENKO-1383/transition-integration-tests' into q/1.1
* feature: ZENKO-1383 transtion integration tests
* Merge branch 'bugfix/ZENKO-1550-zenko-versions' into q/1.1
* bf: fix developmental Chart version and requirements
* bf: fix crd install on upgrades
* Merge branch 'documentation/ZENKO-1544_review_installation_steps_for_1.1' into q/1.1
* Merge branch 'development/1.1' into documentation/ZENKO-1544_review_installation_steps_for_1.1
* Merge branch 'documentation/ZENKO-1544_review_installation_steps_for_1.1' into q/1.1
* documentation: ZENKO-1546_Clarify_proxies_in_Installation_Guide
* documentation: ZENKO-1544_review_installation_steps_for_1.1
* Merge branch 'feature/ZENKO-1358-operator-changes' into q/1.1
* ci: configure ci values
* improvement: enable usage of existing claims
* improvement: make rbac optional and namespaced options
* improvement: add ability to use existing storage class
* improvement: update operator example
* improvement: make cosmos optional
* improvement: static storage class
* docs: update relevant docs
* revert: revert credentials sub object
* improvements: modifications to cosmos chart
* feat: add cosmos helm operator
* feat: cosmos chart enhancement
* chore: bumped kafka-manager version ([#532](https://github.com/scality/zenko/pull/532))
* Merge branch 'bugfix/ZENKO-1513-flakyTestCRRDeleteMarker' into tmp/octopus/w/1.1/bugfix/ZENKO-1513-flakyTestCRRDeleteMarker
* bugfix: ZENKO-1513 remove flaky sanity check
* Merge branch 'improvement/ZENKO-1523-renameBackbeatVariables_S3_To_Cloudserver' into q/1.1
* Merge branch 'documentation/ZENKO-1487_ingress_and_egress_ports' into q/1.0
* Merge branches 'w/1.1/documentation/ZENKO-1487_ingress_and_egress_ports' and 'q/523/1.0/documentation/ZENKO-1487_ingress_and_egress_ports' into tmp/octopus/q/1.1
* Merge branch 'bugfix/ZENKO-1527-fix-logs' into q/1.0
* Merge branches 'w/1.1/bugfix/ZENKO-1527-fix-logs' and 'q/524/1.0/bugfix/ZENKO-1527-fix-logs' into tmp/octopus/q/1.1
* Merge branch 'documentation/ZENKO-1487_ingress_and_egress_ports' into w/1.1/documentation/ZENKO-1487_ingress_and_egress_ports
* documentation: ZENKO-1487_ingress_and_egress_ports
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1527-fix-logs' into w/1.1/bugfix/ZENKO-1527-fix-logs
* bf: fix ci log dump
* rf: ZENKO-1523 backbeat template env name change
* Merge branch 'w/1.1/documentation/ZENKO-1459_Typo_in_Using_search_bucket.html' into tmp/octopus/q/1.1
* Merge branch 'feature/ZENKO-1232-updateIngestionPods' into q/1.1
* Merge branch 'documentation/ZENKO-1459_Typo_in_Using_search_bucket.html' into tmp/octopus/w/1.1/documentation/ZENKO-1459_Typo_in_Using_search_bucket.html
* documentation: ZENKO-1459 Typo in Operation-Architecture/Metadata_Search/Using_search_bucket.html
* ft: ZENKO-1232 update backbeat ingestion pods
* Merge branch 'bugfix/ZENKO-1477_Fix_Nightly_Builds' into q/1.1
* Merge branch 'feature/ZENKO-1420-dataMover' into q/1.1
* bf(ZENKO-1450): Fix Nightly Builds
* feature: ZENKO-1420 create topic backbeat-data-mover
* Merge branch 'w/1.1/documentation/ZENKO-1485_fix_typo' into tmp/octopus/q/1.1
* bugfix: Fixes issue where CI doesn't always cleanup after a build
* Merge branch 'documentation/ZENKO-1485_fix_typo' into tmp/octopus/w/1.1/documentation/ZENKO-1485_fix_typo
* ci: add documentation branch to eve
* Merge branch 'documentation/ZENKO-1485_fix_typo' into tmp/octopus/w/1.1/documentation/ZENKO-1485_fix_typo
* documentation: ZENKO-1485 Typo in in Installation Guide.
* ft: upgrade to mongo 3.6.8
* charts: bump to newer version of mongodb chart
* Merge branch 'development/1.1' of https://github.com/scality/Zenko into improvement/ZENKO-1407_rationalize_HTML-PDF_outputs
* improvement: ZENKO-1407_rationalize_HTML-PDF_outputs
* Doc: ZENKO-1468 update lifecycle screenshots/texts
* ci: add documentation branches to eve build
* documentation: ZENKO-1458 Orbit Lifecycle chapter missing from RST
* feat(ZENKO-1361): Mock Azure in end to end tests
* Merge branch 'development/1.1' into improvement/ZENKO-1417_Fix_PDF_tables
* bf(ZENKO-1444): Refactoring and small bugfixes
* documentation: ZENKO-1417 Fix PDF tables
* Merge branch 'bugfix/ZENKO-1328-Fix-nightly-cosbench' into q/1.1
* Merge branch 'bugfix/ZENKO-1356-split-brain' into q/1.0
* Merge branches 'w/1.1/bugfix/ZENKO-1356-split-brain' and 'q/498/1.0/bugfix/ZENKO-1356-split-brain' into tmp/octopus/q/1.1
* fix(ZENKO-1328): Fix cosbench nightly run
* Merge branch 'improvement/ZENKO-1431-move-to-scality-cloud' into q/1.0
* Merge branches 'w/1.1/improvement/ZENKO-1431-move-to-scality-cloud' and 'q/501/1.0/improvement/ZENKO-1431-move-to-scality-cloud' into tmp/octopus/q/1.1
* Merge branch 'bugfix/ZENKO-1356-split-brain' into tmp/octopus/w/1.1/bugfix/ZENKO-1356-split-brain
* bugfix: disable quorum check
* Merge remote-tracking branch 'origin/improvement/ZENKO-1431-move-to-scality-cloud' into w/1.1/improvement/ZENKO-1431-move-to-scality-cloud
* Merge branch 'bugfix/ZENKO-1356-split-brain' into tmp/octopus/w/1.1/bugfix/ZENKO-1356-split-brain
* bugfix: fix upgrades from unhealthy redis quorum
* Merge branch 'documentation/ZENKO-1416_Update_copyright_to_2019' into q/1.1
* Merge branch 'bugfix/ZENKO-1356-split-brain' into tmp/octopus/w/1.1/bugfix/ZENKO-1356-split-brain
* charts: default redis production settings
* charts: remove outdated zenko values
* charts: update redis-ha with upstream
* ci: Disable Prometheus tests
* ci: Move tests to Scality Cloud
* Merge branch 'w/1.1/bugfix/ZENKO-1369-no-cache-no-sync' into tmp/octopus/q/1.1
* docs: copyedit/format changes
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1369-no-cache-no-sync' into w/1.1/bugfix/ZENKO-1369-no-cache-no-sync
* bugfix(s3-data): add noCache and noSync options
* docs: fix NFS install issues
* docs: add manual CIFS setup
* ft: Allow for more PV options
* Merge branch 'documentation/ZENKO-1357_Fix_PDF_Output' into q/1.1
* documentation: ZENKO-1357 Fix_PDF_Output
* Merge branch 'feature/ZENKO-1405-setup-doc-env' into q/1.0
* Merge branches 'w/1.1/feature/ZENKO-1405-setup-doc-env' and 'q/477/1.0/feature/ZENKO-1405-setup-doc-env' into tmp/octopus/q/1.1
* documentation: ZENKO-1416 Update_copyright_to_2019
* Merge branch 'improvement/ZENKO-1415-cosmos-with-orbit-instructions' into q/1.1
* docs(README.md): add cosmos installation process with Orbit
* Merge remote-tracking branch 'origin/development/1.1' into HEAD
* documentation: ZENKO-1412_Add_Cosmos_Helm_instructions
* Merge branch 'documentation/ZENKO-1408_duplicate_ingress_section' into q/1.0
* Merge branches 'w/1.1/documentation/ZENKO-1408_duplicate_ingress_section' and 'q/480/1.0/documentation/ZENKO-1408_duplicate_ingress_section' into tmp/octopus/q/1.1
* Merge branch 'documentation/ZENKO-1408_duplicate_ingress_section' into tmp/octopus/w/1.1/documentation/ZENKO-1408_duplicate_ingress_section
* feat: add nfs-mount-v1 support in cloudserver
* feat: add delete support for cosmos
* chore: fix image names and versions
* Merge branch 'documentation/ZENKO-1409_remove_sphinxjunk' into q/1.0
* Merge branches 'w/1.1/documentation/ZENKO-1409_remove_sphinxjunk' and 'q/481/1.0/documentation/ZENKO-1409_remove_sphinxjunk' into tmp/octopus/q/1.1
* Merge branch 'w/1.1/bugfix/ZENKO-1393_TP20-5_fix_disappearing_link_text_in_WARNINGs' into tmp/octopus/q/1.1
* Merge branch 'documentation/ZENKO-1409_remove_sphinxjunk' into tmp/octopus/w/1.1/documentation/ZENKO-1409_remove_sphinxjunk
* bugfix: restart rclone job on failure
* documentation: ZENKO-1409 delete Sphinxjunk
* documentation: ZENKO-1408_remove_duplicate_ingress_configuration
* Merge branch 'feature/ZENKO-1405-setup-doc-env' into tmp/octopus/w/1.1/feature/ZENKO-1405-setup-doc-env
* feature: ZENKO-1405 building and upload pdf in CI
* feature: ZENKO-1405 setting up docker env for docs
* Merge branch 'bugfix/ZENKO-1393_TP20-5_fix_disappearing_link_text_in_WARNINGs' into tmp/octopus/w/1.1/bugfix/ZENKO-1393_TP20-5_fix_disappearing_link_text_in_WARNINGs
* bugfix: ZENKO-1393 Clone of TP20-5. Fixes HTML output.
* Merge branch 'bugfix/ZENKO-1375-update-nightly-target-branches' into q/1.1
* bf(ZENKO-1375): change nightly target branches to development/8.1
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1365' into w/1.1/bugfix/ZENKO-1365
* chore: bump cloudserver to 8.0.21
* Merge branch 'feature/ZENKO-1329-Nightly-s3-fuzzer' into q/1.1
* feat(ZENKO-1329): Add s3 fuzzer to eve
* Merge branch 'feature/ZENKO-1313-add-cosmos-chart' into q/1.1
* Merge branch 'w/1.1/documentation/ZENKO-1353_Harmonize_zenko-s3c-docs-appearance' into tmp/octopus/q/1.1
* feat(ZENKO-1313): add Cosmos chart
* Merge branch 'documentation/ZENKO-1353_Harmonize_zenko-s3c-docs-appearance' into tmp/octopus/w/1.1/documentation/ZENKO-1353_Harmonize_zenko-s3c-docs-appearance
* Merge branch 'feature/ZENKO-1045-Ceph-end-to-end-tests' into q/1.1
* feat(rclone): add system attribute patch
* feat(ZENKO-1045): Use Ceph as a backend in end-to-end tests
* Merge remote-tracking branch 'origin/development/1.0' into HEAD
* Merge branches 'improvement/doc-ZENKO-1301-fix-RST' and 'development/1.1' into tmp/octopus/w/1.1/improvement/doc-ZENKO-1301-fix-RST
* Merge branch 'development/1.0' into improvement/doc-ZENKO-1301-fix-RST
* Merge branch 'development/1.0' into documentation/ZENKO-1353_Harmonize_zenko-s3c-docs-appearance
* Merge branch 'improvement/doc-ZENKO-1301-fix-RST' into tmp/octopus/w/1.1/improvement/doc-ZENKO-1301-fix-RST
* Merge branches 'w/1.1/feature/ZENKO-558/Ref_Guide_initial_merge' and 'q/441/1.0/feature/ZENKO-558/Ref_Guide_initial_merge' into tmp/octopus/q/1.1
* Merge branch 'feature/ZENKO-558/Ref_Guide_initial_merge' into q/1.0
* improvement: ZENKO-1301 removed vestigial commented lines.
* improvement: ZENKO-1301 edited remaining css files and conf.py
* documentation: ZENKO-1353 removed a lot of junk.
* Merge branches 'w/1.1/improvement/doc-ZENKO-1224' and 'q/425/1.0/improvement/doc-ZENKO-1224' into tmp/octopus/q/1.1
* Merge branch 'improvement/doc-ZENKO-1224' into q/1.0
* Merge branch 'improvement/doc-ZENKO-1224' into tmp/octopus/w/1.1/improvement/doc-ZENKO-1224
* improvement: ZENKO-1224 Make S3Utils Delete script available This change also incorporates instructions for enabling the s3utils pod. ...and a fix to one tocree declaration
* Merge branches 'w/1.1/improvement/doc-ZENKO-1293-add-logos2' and 'q/451/1.0/improvement/doc-ZENKO-1293-add-logos2' into tmp/octopus/q/1.1
* Merge branch 'improvement/doc-ZENKO-1293-add-logos2' into q/1.0
* Merge branch 'improvement/doc-ZENKO-1293-add-logos2' into tmp/octopus/w/1.1/improvement/doc-ZENKO-1293-add-logos2
* Merge branch 'bugfix/ZENKO-1312-reduceNumberOfBackbeatProcessorPods' into tmp/octopus/w/1.1/bugfix/ZENKO-1312-reduceNumberOfBackbeatProcessorPods
* bugfix: ZENKO-1312 reduce replicaFactor of backbeat processor
* feat(ZENKO-1336): add rclone submodule
* chore(stale.yml): reduce time to stale
* chore(kafka-manager): add curl to Dockerfile
* Merge branch 'feature/ZENKO-558/Ref_Guide_initial_merge' into tmp/octopus/w/1.1/feature/ZENKO-558/Ref_Guide_initial_merge
* feature: ZENKO-558/Ref_Guide_initial_merge
* Merge branch 'improvement/lightweight-kafka-manager-image' into q/1.1
* chore(zenko-queue-manager): bump image tag
* chore(kafka-manager): make image more lightweight
* chore: bump backbeat to 8.1.0
* Merge branch 'improvement/bump-chart' into tmp/octopus/w/1.1/improvement/bump-chart
* Merge branch 'improvement/bump-images' into q/1.1
* chore(helm): Bump cloudserver image to 8.1.1
* Merge branches 'w/1.1/improvement/bump-cloudserver-image' and 'q/436/1.0/improvement/bump-cloudserver-image' into tmp/octopus/q/1.1
* Merge remote-tracking branch 'origin/improvement/bump-cloudserver-image' into w/1.1/improvement/bump-cloudserver-image
* Merge branch 'improvement/ZENKO-1291-extBackends-keepAlive' into tmp/octopus/w/1.1/improvement/ZENKO-1291-extBackends-keepAlive
* doc: change the logo
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1295-s3utils-image' into w/1.1/bugfix/ZENKO-1295-s3utils-image
* cloudserver: bump image
* Merge branch 'improvement/bump-images' into tmp/octopus/w/1.1/improvement/bump-images
* Merge branch 'w/1.1/improvement/doc-ZENKO-559' into tmp/octopus/q/1.1
* Merge branch 'improvement/doc-ZENKO-559' into tmp/octopus/w/1.1/improvement/doc-ZENKO-559
* Merge branch 'feature/ZENKO-1227-kafka-manager-chart' into q/1.1
* feat: add zenko-queue-manager chart
* Merge branch 'improvement/doc-ZENKO-1206-5' into tmp/octopus/w/1.1/improvement/doc-ZENKO-1206-5
* Merge branches 'w/1.1/improvement/debug-pods' and 'q/404/1.0/improvement/debug-pods' into tmp/octopus/q/1.1
* Merge branch 'improvement/disable-flaky-test' into tmp/octopus/w/1.1/improvement/disable-flaky-test
* Merge branches 'development/1.1' and 'improvement/debug-pods' into tmp/octopus/w/1.1/improvement/debug-pods
* Merge branch 'feature/ZENKO-1220-SFKO' into q/1.1
* Update README.md
* address reviewer comments
* Merge branch 'feature/ZENKO-1222-listv2-e2e' into tmp/octopus/w/1.1/feature/ZENKO-1222-listv2-e2e
* Add SFKO 0.1.3
* Merge branch 'improvement/debug-pods' into tmp/octopus/w/1.1/improvement/debug-pods
* Merge branch 'improvement/ZENKO-1258-rety-failed' into tmp/octopus/w/1.1/improvement/ZENKO-1258-rety-failed
* Merge branch 'improvement/bump-backbeat-image' into tmp/octopus/w/1.1/improvement/bump-backbeat-image
* Merge branches 'w/1.1/feature/ZENKO-1217-tuneable-backoff-clouds' and 'q/396/1.0/feature/ZENKO-1217-tuneable-backoff-clouds' into tmp/octopus/q/1.1
* Merge branch 'feature/ZENKO-1217-tuneable-backoff-clouds' into tmp/octopus/w/1.1/feature/ZENKO-1217-tuneable-backoff-clouds
* Merge branch 'improvement/ZENKO-1193-pdb-info' into tmp/octopus/w/1.1/improvement/ZENKO-1193-pdb-info
* ft: fall back to logs on error

# Cloudserver
* bugfix: ZENKO-1583 Azure err code, add log detail
* bugfix: ZENKO-1583 Add if-unmodified-since check
* ft: ZENKO-1661 rename ingestion status report var
* ft: ZENKO-1661 add ingestion data to reporthandler
* Merge branch 'w/8.0/feature/S3C-2035/tls-files-loading' into tmp/octopus/w/8.1/feature/S3C-2035/tls-files-loading
* Merge branch 'feature/S3C-2035/tls-files-loading' into tmp/octopus/w/8.0/feature/S3C-2035/tls-files-loading
* Merge branch 'bugfix/ZENKO-1610/disable-non-current-version-in-api' into q/8.1
* bugfix: ZENKO-1610 Non-current version transition
* Merge branch 'feature/ZENKO-1585-replication-group-id' into q/8.1
* feature: ZENKO-1529 Add managed transition report
* bf: ZENKO 1598 bb routes regression
* feature: S3C-2035: KMIP, TLS files from env
* feature: ZENKO-1585 configure replication group id
* Merge branch 'bugfix/ZENKO-1568-lc-update-crash' into q/8.1
* Merge branch 'feature/ZENKO-1420-returnLocationFromMultipleBackendPutObject' into q/8.1
* bf: ZENKO 1402 location constraint update event
* feature: ZENKO-1420 return locations from backbeat PUT routes
* Merge remote-tracking branch 'origin/w/8.0/feature/S3C-2032/update-arsenal-deps' into w/8.1/feature/S3C-2032/update-arsenal-deps
* Merge remote-tracking branch 'origin/feature/S3C-2032/update-arsenal-deps' into w/8.0/feature/S3C-2032/update-arsenal-deps
* feature: S3C-2032: update arsenal dep
* feature: ZENKO-1570 enable versioning for ingestion
* Merge branch 'w/8.0/bugfix/S3C-1396-website-redirect-header-response' into tmp/octopus/w/8.1/bugfix/S3C-1396-website-redirect-header-response
* Merge remote-tracking branch 'origin/w/7.5/bugfix/S3C-1396-website-redirect-header-response' into w/8.0/bugfix/S3C-1396-website-redirect-header-response
* Merge branch 'bugfix/S3C-1396-website-redirect-header-response' into tmp/octopus/w/7.5/bugfix/S3C-1396-website-redirect-header-response
* bugfix: WebsiteRedirectLocation header response
* Merge remote-tracking branch 'origin/w/8.0/bugfix/S3C-2002-restricted-admin-access' into w/8.1/bugfix/S3C-2002-restricted-admin-access
* Merge remote-tracking branch 'origin/w/7.5/bugfix/S3C-2002-restricted-admin-access' into w/8.0/bugfix/S3C-2002-restricted-admin-access
* Merge remote-tracking branch 'origin/w/7.4/bugfix/S3C-2002-restricted-admin-access' into w/7.5/bugfix/S3C-2002-restricted-admin-access
* bugfix: restrict metadata proxy routes to policy
* Merge branch 'w/8.0/feature/S3C-1969/kmip-cloudserver-integration' into tmp/octopus/w/8.1/feature/S3C-1969/kmip-cloudserver-integration
* Merge branch 'feature/S3C-1969/kmip-cloudserver-integration' into tmp/octopus/w/8.0/feature/S3C-1969/kmip-cloudserver-integration
* feature: S3C-1969: KMIP Cloudserver Integration
* Merge branch 'feature/ZENKO-1402-move-data-wrapper' into q/8.1
* bf(ZENKO-1511): Update Ceph CI Image
* Merge remote-tracking branch 'origin/w/8.0/improvement/S3C-2005-updateVaultClient' into w/8.1/improvement/S3C-2005-updateVaultClient
* Merge remote-tracking branch 'origin/improvement/S3C-2005-updateVaultClient' into w/8.0/improvement/S3C-2005-updateVaultClient
* improvement:S3C-1561- update vaultclient version
* [chore] update arsenal
* ft: ZENKO 1402 move data wrapper to arsenal
* Spawn file operations syncronously
* Bump test pod memory limits
* merge
* feat(ZENKO-1508): Add Ceph Orbit support
* feat(ZENKO-1508): Add Ceph Orbit support
* ci: update mongo to 3.6.8
* Merge branch 'w/8.1/bugfix/ZENKO-1460-maven-fix' into tmp/octopus/q/8.1
* Merge branch 'w/7.5/bugfix/ZENKO-1460-maven-fix' into tmp/octopus/w/8.0/bugfix/ZENKO-1460-maven-fix
* Merge branch 'w/8.0/bugfix/ZENKO-1460-maven-fix' into tmp/octopus/w/8.1/bugfix/ZENKO-1460-maven-fix
* bugfix: ZENKO-1460 maven fix for ci upgrade
* [chore] increase test aggressor mem
* update Arsenal version
* ft: ZENKO 1402 move data backends to arsenal
* Merge branch 'bugfix/ZENKO-1453-ci-proxyvars' into tmp/octopus/w/8.1/bugfix/ZENKO-1453-ci-proxyvars
* bugfix: ZENKO-1452 avoid proxy conflicts in ci
* bugfix: S3C-1922_Remove_scality/s3server_refs
* feature: ZENKO-1466 convert md search doc to rst
* improvement: ZENKO-1465 avoid overlogging
* Disable failing (or possibly flaky) tests ZENKO-1445
* Buffer.byteLength doesn't accept null or undefined
* Move to new docker image based on node:8-alpine
* Merge branch 'bugfix/ZENKO-1435-pathstyle-https' into q/8.1
* bugfix: ZENKO-1435 use CI_CEPH has test flag
* bugfix: ZENKO-1435 remove coverage commands
* Merge branch 'w/8.0/bugfix/S3C-1933-remove-pod-ttl' into tmp/octopus/w/8.1/bugfix/S3C-1933-remove-pod-ttl
* Merge branch 'bugfix/S3C-1933-remove-pod-ttl' into tmp/octopus/w/8.0/bugfix/S3C-1933-remove-pod-ttl
* ci: S3C-1933 remove active deadline on ci workers
* bugfix(pfsd): add noCache and noSync options
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1369-no-cache-option' into w/8.1/bugfix/ZENKO-1369-no-cache-option
* bugfix(s3-data): add noCache option
* improvement: ZENKO-1421 ignore new rules for now
* improvement: ZENKO-1421 update eslint modules
* feat: add nfs-mount-v1 support
* feature: ZENKO-1399 Update Arsenal dependency
* Merge branch 'w/8.1/feature/S3C-1903-public-read' into tmp/octopus/q/8.1
* Merge branch 'improvement/ZENKO-1362-bump-arsenal' into q/8.1
* Merge branch 'w/8.0/feature/S3C-1903-public-read' into tmp/octopus/w/8.1/feature/S3C-1903-public-read
* Merge remote-tracking branch 'origin/feature/S3C-1903-public-read' into w/8.0/feature/S3C-1903-public-read
* ZENKO-1343: include md-ingestion as valid bb acc  - move list of service accounts to constants.js
* feature: S3C-1903 allow public reads on buckets
* chore: bump arsenal
* feature: ZENKO-1388 Versioning for MD updates
* Merge branch 'feature/ZENKO-1317/aws-lifecycle-compat' into q/8.1
* Merge remote-tracking branch 'origin/w/8.0/bugfix/ZENKO-1337-escape-char' into w/8.1/bugfix/ZENKO-1337-escape-char
* Merge branch 'bugfix/ZENKO-1337-escape-char' into tmp/octopus/w/8.0/bugfix/ZENKO-1337-escape-char
* ci: missing escape characters
* feature: ZENKO-1317 AWS lifecycle compat
* Merge branch 'bugfix/ZENKO-1365-orbit-ring-s3-https' into tmp/octopus/w/8.1/bugfix/ZENKO-1365-orbit-ring-s3-https
* feature: ZENKO-733 Lifecycle non-versioned buckets
* Merge branch 'feature/ZENKO-557-gcCloudLocations' into q/8.1
* Merge branch 'bugfix/ZENKO-1290-Add-CEPH-copy-object-support' into q/8.1
* feature: ZENKO-732 Lifecycle transition policies
* ZENKO-557 pass 'deleteVersion' param to backend
* bugfix(ZENKO-1290): Add CEPH copy object support
* Merge branch 'feature/ZENKO-1351-pfs-client-delete' into q/8.1
* feat(PfsClient): add delete functionality
* feature: ZENKO-1359 add ingestion capability
* Make CI env var force path style buckets
* Merge branch 'w/8.0/bugfix/S3C-1843-fix-npm-dependency-vuln' into tmp/octopus/w/8.1/bugfix/S3C-1843-fix-npm-dependency-vuln
* Merge branch 'feature/ZENKO-717' into q/8.1
* ft: ZENKO-717: replicationBackends constant moved to Arsenal
* Merge branch 'improvement/update-python-dependencies' into tmp/octopus/w/8.1/improvement/update-python-dependencies
* ZENKO-833: include ingestion option for bucket creation
* Merge remote-tracking branch 'origin/w/8.0/feature/S3C-1807-MD-admin-routes' into w/8.1/feature/S3C-1807-MD-admin-routes
* feat(ZENKO-1270): pfs external backend
* feat(ZENKO-1270): pfs daemon
* Merge branch 'w/8.1/bugfix/ZENKO-1311-ci-fixes' into tmp/octopus/q/8.1
* improvement: push to latest tag
* Merge remote-tracking branch 'origin/w/8.0/bugfix/ZENKO-1311-ci-fixes' into w/8.1/bugfix/ZENKO-1311-ci-fixes
* Merge branch 'feature/ZENKO-1044-Ceph-backend-tests' into q/8.1
* feat(ZENKO-1044): Add ceph backend tests
* improvement: use Arsenal BucketClientInterface
* cleanup: Remove duplicated code   Bucketclient and bucketfile seem to be identical to Arsenal.   We need to keep a dependency on bucket client lib for avoiding   circular dependency.
* Merge branches 'w/8.1/bugfix/S3C-1752-legacy-mpu' and 'q/1618/8.0/bugfix/S3C-1752-legacy-mpu' into tmp/octopus/q/8.1
* Merge branch 'w/8.0/bugfix/S3C-1752-legacy-mpu' into tmp/octopus/w/8.1/bugfix/S3C-1752-legacy-mpu
* Merge branch 'w/8.0/improvement/simplify-ci-unit-test' into tmp/octopus/w/8.1/improvement/simplify-ci-unit-test
* Merge remote-tracking branch 'origin/improvement/ZENKO-1291-extBackends-keepAlive' into w/8.1/improvement/ZENKO-1291-extBackends-keepAlive
* Merge branch 'improvement/ZENKO-1281-logGCPRequestIds' into tmp/octopus/w/8.1/improvement/ZENKO-1281-logGCPRequestIds
* Merge branch 'feature/ua-tagging' into tmp/octopus/w/8.1/feature/ua-tagging
* Merge branches 'w/8.1/improvement/ZENKO-1281-logRequestIds' and 'q/1599/8.0/improvement/ZENKO-1281-logRequestIds' into tmp/octopus/q/8.1
* Merge branch 'improvement/ZENKO-1281-logRequestIds' into tmp/octopus/w/8.1/improvement/ZENKO-1281-logRequestIds
* Merge branch 'bugfix/ZENKO-1274-fixLogProperty' into q/8.1
* Merge branch 'w/8.0/improvement/S3C-1745-bucket-deletion' into tmp/octopus/w/8.1/improvement/S3C-1745-bucket-deletion
* Merge branch 'bugfix/wait-for-local-port-fix' into tmp/octopus/w/8.1/bugfix/wait-for-local-port-fix
* ft: ZENKO 390 aws user-agent tagging
* ft: ZENKO 1042 azure user-agent tagging"
* bf: ZENKO-1274 fix log property name
* bugfix: ZENKO-1269 fix undefined callback
* Merge branch 'w/8.0/feature/S3C-1499-apiv2' into tmp/octopus/w/8.1/feature/S3C-1499-apiv2
* bugfix: ZENKO-697 Add abort MPU in route backbeat
* ft: ZENKO-714: management agent client in S3.
* ft: ZENKO-714: export applyAndSaveOverlay
* ft: ZENKO-713: save and patch role
* ft: ZENKO-713: fix msg format
* ft: ZENKO-713: fix management process shutdown
* Merge branch 'feature/ZENKO-1186/stalledSanityCheck' into tmp/octopus/w/8.1/feature/ZENKO-1186/stalledSanityCheck
* Merge branch 'improvement/arsenalUpdate' into tmp/octopus/w/8.1/improvement/arsenalUpdate
* Merge branch 'bugfix/ZENKO-1146-localReadUntilReplicatedToPreferredRead' into tmp/octopus/w/8.1/bugfix/ZENKO-1146-localReadUntilReplicatedToPreferredRead
* Merge branch 'bugfix/ZENKO-1124-bump-arsenal-version' into tmp/octopus/w/8.1/bugfix/ZENKO-1124-bump-arsenal-version
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1112/log' into w/8.1/bugfix/ZENKO-1112/log
* Merge branch 'bugfix/ZENKO-1113-gcp-del-204' into tmp/octopus/w/8.1/bugfix/ZENKO-1113-gcp-del-204
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1123/report' into w/8.1/bugfix/ZENKO-1123/report
* Merge branch 'feature/ZENKO-1108/set-region-for-AWS-locations' into tmp/octopus/w/8.1/feature/ZENKO-1108/set-region-for-AWS-locations
* Merge branch 'bugfix/ZENKO-1091-redirect-payload' into tmp/octopus/w/8.1/bugfix/ZENKO-1091-redirect-payload
* Merge branch 'improvement/ZENKO-1100-invalid-loc-metric' into tmp/octopus/w/8.1/improvement/ZENKO-1100-invalid-loc-metric
* ft: ZENKO-713: management agent websocket server
* ft: ZENKO-713: metadata.setup in initManagement.
* ft: ZENKO-713: overlay event listener
* ft: ZENKO-713: management agent message type definition.
* ft: ZENKO-713: fix management::SaveconfigurationVersion error handling
* ft: ZENKO-713: add callback to initManagement
* ft: ZENKO-713: log msg improvement
* ft: ZENKO-712: linter errors.
* Merge branch 'bugfix/ZENKO-1024/addPendingFieldReportHandler' into tmp/octopus/w/8.1/bugfix/ZENKO-1024/addPendingFieldReportHandler
* Merge branches 'w/8.1/bugfix/ZENKO-1051_Add_sentinel_support_to_redis_config' and 'q/1500/8.0/bugfix/ZENKO-1051_Add_sentinel_support_to_redis_config' into tmp/octopus/q/8.1
* Merge branch 'bugfix/ZENKO-1051_Add_sentinel_support_to_redis_config' into tmp/octopus/w/8.1/bugfix/ZENKO-1051_Add_sentinel_support_to_redis_config
* Merge branches 'w/8.1/bugfix/ZENKO-1013/useBackbeatApiMetrics' and 'q/1490/8.0/bugfix/ZENKO-1013/useBackbeatApiMetrics' into tmp/octopus/q/8.1
* Merge branch 'bugfix/ZENKO-1013/useBackbeatApiMetrics' into tmp/octopus/w/8.1/bugfix/ZENKO-1013/useBackbeatApiMetrics
* Merge branch 'bugfix/ZENKO-876-flaky-mpu-test' into tmp/octopus/w/8.1/bugfix/ZENKO-876-flaky-mpu-test
* Merge branch 'w/8.0/bugfix/ZENKO-945-arsenal-fix-in-s3' into tmp/octopus/w/8.1/bugfix/ZENKO-945-arsenal-fix-in-s3
* Merge branch 'w/8.0/bugfix/ZENKO-1018/use-disabled-status' into tmp/octopus/w/8.1/bugfix/ZENKO-1018/use-disabled-status
* Merge branches 'w/8.1/feature/ZENKO-925-increaseMetricsExpiry' and 'q/1475/8.0/feature/ZENKO-925-increaseMetricsExpiry' into tmp/octopus/q/8.1
* Merge branch 'feature/ZENKO-925-increaseMetricsExpiry' into tmp/octopus/w/8.1/feature/ZENKO-925-increaseMetricsExpiry
* Merge branch 'feature/ZNC-22-developer-docs' into tmp/octopus/w/8.1/feature/ZNC-22-developer-docs
* Merge branches 'w/8.1/bugfix/ZENKO-903/getBucketListOnReport' and 'q/1473/8.0/bugfix/ZENKO-903/getBucketListOnReport' into tmp/octopus/q/8.1
* Merge branch 'bugfix/ZENKO-903/getBucketListOnReport' into tmp/octopus/w/8.1/bugfix/ZENKO-903/getBucketListOnReport
* Merge branches 'w/8.1/bugfix/ZENKO-916-doNotReplicateACLChange' and 'q/1465/8.0/bugfix/ZENKO-916-doNotReplicateACLChange' into tmp/octopus/q/8.1
* Merge branch 'bugfix/ZENKO-922/addRedisDisconnect' into tmp/octopus/w/8.1/bugfix/ZENKO-922/addRedisDisconnect
* Merge branch 'bugfix/ZENKO-916-doNotReplicateACLChange' into tmp/octopus/w/8.1/bugfix/ZENKO-916-doNotReplicateACLChange
* Merge branch 'w/8.0/bugfix/S3C-1586/listing_while_upgrade' into tmp/octopus/w/8.1/bugfix/S3C-1586/listing_while_upgrade
* Merge branch 'feature/ZENKO-785-metadata-healthcheck' into tmp/octopus/w/8.1/feature/ZENKO-785-metadata-healthcheck
* Merge branches 'w/8.1/bugfix/ZENKO-791-quota-update-on-putfail' and 'q/1448/8.0/bugfix/ZENKO-791-quota-update-on-putfail' into tmp/octopus/q/8.1
* Merge branch 'bugfix/ZENKO-791-quota-update-on-putfail' into tmp/octopus/w/8.1/bugfix/ZENKO-791-quota-update-on-putfail
* Merge branches 'w/8.1/bugfix/ZENKO-884_Honor_PUSH_STATS_in_push_mode' and 'q/1452/8.0/bugfix/ZENKO-884_Honor_PUSH_STATS_in_push_mode' into tmp/octopus/q/8.1
* Merge branch 'bugfix/ZENKO-751-maxObjectKeyLimitVersionBump' into tmp/octopus/w/8.1/bugfix/ZENKO-751-maxObjectKeyLimitVersionBump
* Merge branch 'bugfix/ZENKO-884_Honor_PUSH_STATS_in_push_mode' into tmp/octopus/w/8.1/bugfix/ZENKO-884_Honor_PUSH_STATS_in_push_mode
* Merge branch 'bugfix/ZENKO-835-lifecycleShouldNotReplicateDeleteMarkers' into tmp/octopus/w/8.1/bugfix/ZENKO-835-lifecycleShouldNotReplicateDeleteMarkers
* Merge branch 'w/8.0/feature/S3C-1602-logEndMessageInBackbeatRoutes' into tmp/octopus/w/8.1/feature/S3C-1602-logEndMessageInBackbeatRoutes
* Merge branch 'improvement/ZENKO-762-redis-ha-metrics' into tmp/octopus/w/8.1/improvement/ZENKO-762-redis-ha-metrics
* Merge branch 'improvement/ZENKO-819-regional-endpoints' into tmp/octopus/w/8.1/improvement/ZENKO-819-regional-endpoints
* Merge branch 'feature/ZENKO-829-update-utapi-version' into tmp/octopus/w/8.1/feature/ZENKO-829-update-utapi-version
* Merge branch 'q/1393/8.0/feature/ZENKO-777/addLocReplicationReports' into tmp/octopus/q/8.1
* Merge branch 'feature/ZENKO-712-management-agent' into q/8.1
* ft: ZENKO-712: remove unused configuration item.
* ft: ZENKO-712: new process to handle management.
* ft: ZENKO-712: management push stat, add an error handling
* ft: ZENKO-712: handle net error event for management.
* Merge branches 'w/8.1/improvement/ZENKO-760-no-cluster' and 'q/1404/8.0/improvement/ZENKO-760-no-cluster' into tmp/octopus/q/8.1
* Merge branch 'improvement/ZENKO-760-no-cluster' into tmp/octopus/w/8.1/improvement/ZENKO-760-no-cluster
* Merge branches 'w/8.1/bugfix/ZENKO-745-uniqueLocationMetricsRedisKeys' and 'q/1413/8.0/bugfix/ZENKO-745-uniqueLocationMetricsRedisKeys' into tmp/octopus/q/8.1
* Merge branch 'bugfix/ZENKO-745-uniqueLocationMetricsRedisKeys' into tmp/octopus/w/8.1/bugfix/ZENKO-745-uniqueLocationMetricsRedisKeys
* Merge branches 'w/8.1/improvement/ZENKO-780-configure-push-stats' and 'q/1407/8.0/improvement/ZENKO-780-configure-push-stats' into tmp/octopus/q/8.1
* Merge branch 'improvement/ZENKO-780-configure-push-stats' into tmp/octopus/w/8.1/improvement/ZENKO-780-configure-push-stats
* Merge branch 'q/1374/8.0/improvement/debug-s3-logs' into tmp/octopus/q/8.1
* bumping cloudserver version to 8.1

# Backbeat
* Merge branch 'bugfix/ZENKO-1629-ingestionRepInfoMDUpdates' into q/8.1
* bf: ZENKO-1629 ingestion repInfo md only updates
* Merge branch 'bugfix/ZENKO-1688-0byteIngestionLocationMD' into q/8.1
* Merge branch 'bugfix/ZENKO-1587-fixIngestionPendingMetrics' into q/8.1
* bf: ZENKO-1688 set location info for 0byte objs
* Merge branch 'bugfix/ZENKO-1583/add-header-check' into q/8.1
* bf: ZENKO-1587 fix ingestion pending metrics
* bugfix: ZENKO-1583 Add if-unmodified-since check
* Merge branch 'improvement/ZENKO-1586-moveIngestionBucketFilters' into q/8.1
* rf: ZENKO-1586 filter ingestion bucket entries
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1684-doNotWaitGCMessageDelivery' into w/8.1/bugfix/ZENKO-1684-doNotWaitGCMessageDelivery
* bugfix: ZENKO-1684 do not wait for GC message delivery
* Merge branch 'improvement/ZENKO-1678-removeMultipleMongoQueueProcessors' into q/8.1
* Merge branch 'bugfix/ZENKO-1683-newIngestionLocationPauseState' into q/8.1
* bf: ZNEKO-1683 ingestion location pause state fix
* bf: ZENKO-1679 ingestion populator crashes for nfs
* rf: ZENKO-1678 single mongo queue processor
* Merge branch 'bugfix/ZENKO-1583/add-last-modified-for-versions' into q/8.1
* bugfix: ZENKO-1583 Check LastModified for versions
* ft: ZENKO-1661 add ingestion all metric route
* Merge branch 'bugfix/ZENKO-1583/do-not-garbage-collect-modified-objects' into q/8.1
* bugfix: ZENKO-1583 Non-versioned cloud transition
* Merge branch 'feature/ZENKO-1448-ingestionLocationCleanup' into q/8.1
* Merge branch 'feature/ZENKO-1441-editableIngestionLocations' into q/8.1
* ft: ZENKO-1448 cleanup ingestion state on removal
* ft: ZENKO-1448 update ingestion close process
* Merge branch 'feature/ZENKO-1585-replication-group-id' into q/8.1
* Merge branch 'bugfix/ZENKO-1605-fixNullVersionObjMDFetches' into q/8.1
* Merge branch 'feature/ZENKO-1283-ingestionPauseResume' into q/8.1
* rf: ZENKO-1605 remove unused md route
* bf: ZENKO-1605 object md fetch fix
* feature: ZENKO-1585 configure replication group id
* ft: ZENKO-1441 allow updating ingestion locations
* Merge branch 'bugfix/ZENKO-1601-doNotSkipDuplicatesInRSP' into q/8.1
* bugfix: ZENKO-1601 fix replication status processor skipping entries
* ft: ZENKO-1283 ingestion pause resume tests
* ft: ZENKO-1283 update pause/resume readme
* ft: ZENKO-1283 add ingestion pause/resume
* rf: ZENKO-1608 error handling ingestion populator
* Merge branch 'feature/ZENKO-1566-addIngestionMetrics' into q/8.1
* Merge branch 'improvement/ZENKO-1566-adjustMetricsConsumer' into q/8.1
* Merge branch 'bugfix/ZENKO-1593-objectMonitorMetricFix' into tmp/octopus/w/8.1/bugfix/ZENKO-1593-objectMonitorMetricFix
* bf: ZENKO-1593 queue object pending metric
* ft: ZENKO-1566 ingestion metrics producer/consumer
* rf: ZENKO-1566 adjust metrics consumer
* doc: ZENKO-1566 add ingestion metric routes
* ft: ZENKO-1566 add ingestion metric routes
* Merge branch 'bugfix/ZENKO-1560-ingestionLocationFixAPI' into q/8.1
* bugfix: ZENKO-1591 missing `getKey` function for `getLogInfo`
* bf: ZENKO-1560 update api ingestion sites + tests
* bugfix: ZENKO-1582 skip update if new location == old location
* Merge branch 'bugfix/ZENKO-1582-checkETagBeforeMetadataUpdate' into q/8.1
* feature: ZENKO-1387 filter transition entries
* bugfix: ZENKO-1582 check ETag before updating md on transition
* feature: ZENKO-1520 transition policies metrics
* feature: ZENKO-1420 update bucket processor as data mover client
* feature: ZENKO-1420 data mover service
* Merge branch 'feature/ZENKO-734-updateLifecycleObjectProcessorForTransitions' into q/8.1
* rf: ZENKO-1566 api route parser map datapoint keys
* Merge branch 'improvement/ZENKO-1283-addIngestionConstantsFile' into q/8.1
* Merge branch 'bugfix/ZENKO-1560-ingestionLocationsConfig' into q/8.1
* ft: ZENKO-1560 add unit tests patchConfiguration
* bf: ZENKO-1560 get ingestion locations in initMgmt
* rf: ZENKO-1283 add ingestion constants file
* feature: ZENKO-734 lifecycle object processor for transitions
* ZENKO-1377: tests for ingestionReader - make sure we can ingest objects with null version id and   real version id - read objects with tags
* Merge branch 'feature/ZENKO-1377-ingestion-reader-backbeat-test-consumer' into q/8.1
* ZENKO-1558: fix ingestionReader crash when empty snapshot listing
* ZENKO-1377: additional tests for ingestionReader - validate tests through kafka
* Merge branch 'feature/ZENKO-1531-updateIngestionReplicationInfo' into q/8.1
* ZENKO-1377: move MetadataMock backend to backbeat repo - This will allow for easier changes for the backbeat ingestion   tests, as the mock is not used elsewhere - E2E tests will be using an existing RING instead of a mock   metadata backend
* ft: ZENKO-1531 add replication info from Zenko
* Merge branch 'bugfix/ZENKO-1553/check-during-deletion-of-lifecycle-config' into q/8.0
* Merge branches 'w/8.1/bugfix/ZENKO-1553/check-during-deletion-of-lifecycle-config' and 'q/630/8.0/bugfix/ZENKO-1553/check-during-deletion-of-lifecycle-config' into tmp/octopus/q/8.1
* Merge branch 'bugfix/ZENKO-1553/check-during-deletion-of-lifecycle-config' into tmp/octopus/w/8.1/bugfix/ZENKO-1553/check-during-deletion-of-lifecycle-config
* bugfix: ZENKO-1553 Add check for config deletion
* Merge branch 'feature/ZENKO-1529/add-transition-to-lifecycle-manager' into q/8.1
* feature: ZENKO-1529 Add transition to manager
* Merge branch 'feature/ZENKO-1531-resetIngestionReplicationInfo' into q/8.1
* Merge branch 'bugfix/ZENKO-1424-bucketInitialCseq' into q/8.1
* bf: ZENKO-1424 bucket cseq snapshot
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1522-copyObjectMPUAndCRRMisbehavior' into w/8.1/bugfix/ZENKO-1522-copyObjectMPUAndCRRMisbehavior
* ft: ZENKO-1531 on ingest, reset crr and acl info
* ft: ZENKO-1452 support pagination of version list
* bugfix: ZENKO-1522 fix CRR on copied MPU object
* ft: ZENKO-1452 use s3 api for ingestion snapshot
* ZENKO-1377: tests for IngestionReader  - functional tests for IngestionReader class  - fix BackbeatClient tests to use Arsenal metadata mock
* rf: ZENKO-1531 mongo processor use public methods
* refactor: ZENKO-734 remove destEntry from MultipleBackendTask
* ft: move ft_tests to kube worker
* rf: ZENKO-1523 rename docker env: s3_host, s3_port
* Merge branch 'bugfix/ZENKO-1464-mdLogStreamSyncLoop' into q/8.1
* bf: ZENKO-1464 ingestion log stream sync loop fix
* Merge branch 'feature/ZENKO-1420-crrAgnosticCanary' into q/8.1
* cleanup: ZENKO-1420 CRR-agnostic canary in BackbeatConsumer
* Update docs/oob-s3-ring.md
* improvement: ZENKO-203 update image
* feature: ZENKO-203 update links from readme
* feature: ZENKO-203 oob from ring design document
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1386-bumpNodeRdkafkaVersion' into w/8.1/bugfix/ZENKO-1386-bumpNodeRdkafkaVersion
* bugfix: ZENKO-1386 bump node-rdkafka version to 2.5.1
* Merge branch 'feature/ZENKO-1420-bucketProcessorSingleProducer' into q/8.1
* Merge branch 'bugfix/ZENKO-1470/attempt-to-abort-mpu-on-failure' into q/8.1
* refactor: ZENKO-1420 only one producer in bucket processor
* bugfix: ZENKO-1470 Attempt to abort MPU on failure
* Merge branch 'feature/ZENKO-1420-moreGenericPutMetadataProxyAPI' into q/8.1
* cleanup: ZENKO-1420 more generic BackbeatMetadataProxy.putMetadata()
* Merge branch 'feature/ZENKO-1420-selectProduceTopicPerMessage' into q/8.1
* Merge branch 'feature/ZENKO-1420-removePOCTransitionPoliciesCode' into q/8.1
* cleanup: ZENKO-1420 remove transition policies legacy code
* Merge branch 'feature/ZENKO-1420-actionQueueEntryHelper' into q/8.1
* ZENKO-1451: use arsenal metadatamock for backbeat tests
* refactor: ZENKO-1420 remove ObjectQueueEntry.getUserMetadata()
* feature: ZENKO-1420 topic per message in BackbeatProducer
* Merge branch 'bugfix/ZENKO-1414-lifecycleReplicationAccountCrash' into q/8.1
* ft: ZENKO-1420 ActionQueueEntry model for background jobs
* Merge branch 'bugfix/ZENKO-1447-limitParamGetRaftLog' into q/8.1
* ZENKO-1451: fix QueueEntry tests to use newer version of Arsenal
* bf: ZENKO-1447 use getRaftLog Limit param
* Merge branch 'feature/ZENKO-1342-removeIngestionProvisionDispatcher' into q/8.1
* ft: ZENKO-1342 rm ingestion provision dispatcher
* rf: ZENKO-1342 cleanup IngestionPopulator
* Merge remote-tracking branch 'origin/w/8.0/bugfix/ZENKO-1430/initiate-mpu-does-not-use-backoff' into w/8.1/bugfix/ZENKO-1430/initiate-mpu-does-not-use-backoff
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1430/initiate-mpu-does-not-use-backoff' into w/8.0/bugfix/ZENKO-1430/initiate-mpu-does-not-use-backoff
* bugfix: ZENKO-1430 Pass correct arguments
* bf: ZENKO-1419 ingestion use transform stream
* Merge branch 'bugfix/ZENKO-1428-removeBucketFilter' into q/8.1
* bf: ZENKO-1428 remove mongoProcessor bucket filter
* improvement: ZENKO-1421 ignore new rules
* improvement: ZENKO-1421 update eslint packages
* Merge branch 'bugfix/ZENKO-1418-Dockerfile2' into tmp/octopus/w/8.1/bugfix/ZENKO-1418-Dockerfile2
* bugfix: ZENKO-1418 update Dockerfile
* Merge branch 'bugfix/ZENKO-1418-Dockerfile' into tmp/octopus/w/8.1/bugfix/ZENKO-1418-Dockerfile
* bugfix: ZENKO-1418 update Dockerfile
* ZENKO-1414 avoid replication service account in lifecycle
* ft: ZENKO-1346 update ingestion object metadata
* feature: ZENKO-1343 add owner info to object attributes
* ft: ZENKO-1343 update ingestion owner metadata
* rf: ZENKO-1343 ingestion processor helper methods
* Merge branch 'feature/ZENKO-1343-useIngestionServiceAccount' into q/8.1
* ft: ZENKO-1343 use ingestion service account
* Merge branch 'bugfix/ZENKO-1398-ignoreBucketEntriesIngestionPopulator' into q/8.1
* ZENKO-1391: bucket filter using wrong name to match
* bf: ZENKO-1378 fix zk path in Reader, rf configs
* bf: ZENKO-1398 ignore ingestion bucket put entries
* Merge branch 'bugfix/ZENKO-1391-raftLog-error-416' into q/8.1
* Merge branch 'bugfix/ZENKO-1374-fixIngestionProvisioner' into q/8.1
* ZENKO-1391: skip 404 and 416 errors when reading raft logs for ing
* ZENKO-1391: fix bucketname format to match mongodb format
* Merge branch 'bugfix/ZENKO-1392-backbeatClientGetObjectMetadata' into q/8.1
* Merge branches 'w/8.0/bugfix/S3C-1904-fixFlakyTest' and 'q/559/7.4/bugfix/S3C-1904-fixFlakyTest' into tmp/octopus/q/8.0
* Merge branches 'w/8.1/bugfix/S3C-1904-fixFlakyTest' and 'q/559/8.0/bugfix/S3C-1904-fixFlakyTest' into tmp/octopus/q/8.1
* Merge branch 'bugfix/S3C-1904-fixFlakyTest' into q/7.4
* Merge branch 'w/8.0/bugfix/S3C-1904-fixFlakyTest' into tmp/octopus/w/8.1/bugfix/S3C-1904-fixFlakyTest
* bf: noop
* Merge branch 'w/8.0/bugfix/S3C-1904-fixFlakyTest' into tmp/octopus/w/8.1/bugfix/S3C-1904-fixFlakyTest
* Merge branch 'bugfix/S3C-1904-fixFlakyTest' into tmp/octopus/w/8.0/bugfix/S3C-1904-fixFlakyTest
* bf: ZENKO-1392 BackbeatClient getObjectMetadata
* Merge branch 'w/8.1/bugfix/S3C-1886-crrMetricsMissProcessedEvents' into tmp/octopus/q/8.1
* bf: ZENKO-1385 flaky test normalize fail entries
* Merge branch 'bugfix/ZENKO-1390-fix-logger-and-getRaftLog-res' into q/8.1
* ft: ZENKO-1380 source credentials for ingestion
* ZENKO-1390: fix ingestionProducer.getRaftLog bugs a. 'this.logger' is undefined b. 'info' in response from getRaftLog was formatted incorrectly
* Merge branch 'w/8.0/bugfix/S3C-1886-crrMetricsMissProcessedEvents' into tmp/octopus/w/8.1/bugfix/S3C-1886-crrMetricsMissProcessedEvents
* Merge remote-tracking branch 'origin/bugfix/S3C-1886-crrMetricsMissProcessedEvents' into w/8.0/bugfix/S3C-1886-crrMetricsMissProcessedEvents
* bf: S3C-1886 fix "processing" metrics retention
* feature: ZENKO-1376 tests for bbClient ingestion methods
* post-review changes
* feature: ZENKO-1382 Lifecycle Auth
* bf: ZENKO-1374 ingestion provisioner cb fix
* feature: ZENKO-733 Lifecycle transition ft tests
* Merge branch 'bugfix/ZENKO-1373-ingestionPopulatorZkPath' into q/8.1
* bf: ZENKO-1373 create necessary zk paths ingestion
* bf: ZENKO-1374 do not escalate error provisioning
* Merge branch 'feature/ZENKO-557-gcCloudLocations' into q/8.1
* bf: ZENKO-1373 fix zkClient in Ingestion Extension
* bf: ZENKO-1373 fix ingestion zk provision path
* ZENKO-1235: remove unused var, update log
* Merge branch 'feature/ZENKO-1235-logreader-bucket-filter' into q/8.1
* ZENKO-1235: logreader to filter by bucket
* feature: ZENKO-733 Lifecycle transitions policies
* Merge branch 'feature/ZENKO-1240-ingestionMgmtProcessor' into q/8.1
* Merge branch 'feature/ZENKO-1347-use-backbeatclient-for-raftlog' into q/8.1
* ft: ZENKO-1240 ingestion init management populator
* ft: ZENKO-1240 method to update ingestion readers
* ZENKO-1347: B. add getRaftLog to iProducer
* ft: ZENKO-1240 ingestion init management processor
* Merge branch 'improvement/ZENKO-1302-addRemoveIngestionReaders' into q/8.1
* ft: ZENKO-1302 allow adding/removing IngestionReaders
* ft: ZENKO-1302 separate crr and ingestion logs
* ZENKO-557 GC cloud locations
* Merge branch 'w/8.0/bugfix/ZENKO-860-backoff-block' into tmp/octopus/w/8.1/bugfix/ZENKO-860-backoff-block
* Merge remote-tracking branch 'origin/bugfix/ZENKO-860-backoff-block' into w/8.0/bugfix/ZENKO-860-backoff-block
* ft: ZENKO-860 improve replication task pool efficiency
* bf: ZENKO-860 replace replication batching by continuous task flow
* rf: ZENKO-1302 update logger in IngestionReader
* rf: ZENKO-1302 cleanup IngestionPopulator
* ZENKO-1347: A. update BackbeatClient to support GetRaftLog
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1355-updateCloudserverVersion' into w/8.1/bugfix/ZENKO-1355-updateCloudserverVersion
* bf: ZENKO-1355 ci fix, cloudserver version update
* bf: ZENKO-1240 mongo filter field for ingestion
* Merge branch 'feature/ZENKO-1240-ingestionConfigs' into q/8.1
* ft: ZENKO-1240 save location details to config
* ft: ZENKO-1240 ingestion bucket mongo search
* Merge branch 'bugfix/ZENKO-1338-flakyMetricTests' into tmp/octopus/w/8.1/bugfix/ZENKO-1338-flakyMetricTests
* bf: ZENKO-1338 fix flaky metrics tests
* bf: do not filter sites by service for api routes
* ft: ZENKO-1282 add ingestion schedule resume route
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1175-oplogSkipFix' into w/8.1/bugfix/ZENKO-1175-oplogSkipFix
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1306-eveTestFail' into w/8.1/bugfix/ZENKO-1306-eveTestFail
* Merge branch 'w/8.0/bugfix/S3C-1785-eveTestFail' into tmp/octopus/w/8.1/bugfix/S3C-1785-eveTestFail
* Merge remote-tracking branch 'origin/w/8.0/feature/S3C-1640-functional-tests' into w/8.1/feature/S3C-1640-functional-tests
* improvement: ZENKO-1132 healthcheck Arsenal errors
* ft: ZENKO-1282 add ingestion pause/resume routes
* rf: rename zk state path var name,add test timeout
* docs: ZENKO-1282 update backbeat api docs
* Merge remote-tracking branch 'origin/bugfix/ZENKO-1086-noScheduleResumeOnActiveSites' into w/8.1/bugfix/ZENKO-1086-noScheduleResumeOnActiveSites
* Merge branches 'w/8.1/bugfix/S3C-1749/include-role-in-post-request-response' and 'q/485/8.0/bugfix/S3C-1749/include-role-in-post-request-response' into tmp/octopus/q/8.1
* Merge branch 'w/8.0/bugfix/S3C-1749/include-role-in-post-request-response' into tmp/octopus/w/8.1/bugfix/S3C-1749/include-role-in-post-request-response
* Merge branch 'w/8.0/bugfix/S3C-1640-get-correct-member' into tmp/octopus/w/8.1/bugfix/S3C-1640-get-correct-member
* Merge branch 'w/8.0/feature/S3C-1640-CRRRetryBackport' into tmp/octopus/w/8.1/feature/S3C-1640-CRRRetryBackport
* Merge branch 'w/8.0/feature/S3C-1675-backbeatHttpsToBucketd' into tmp/octopus/w/8.1/feature/S3C-1675-backbeatHttpsToBucketd
* Merge branches 'w/8.1/feature/S3C-1643-backportNodeRdKafka' and 'q/406/8.0/feature/S3C-1643-backportNodeRdKafka' into tmp/octopus/q/8.1
* Merge branch 'improvement/ZENKO-1217-tuneable-backoff-clouds' into tmp/octopus/w/8.1/improvement/ZENKO-1217-tuneable-backoff-clouds
* Merge branch 'improvement/versionupdate' into q/8.1
* Merge branch 'w/8.0/feature/S3C-1643-backportNodeRdKafka' into tmp/octopus/w/8.1/feature/S3C-1643-backportNodeRdKafka
* Merge branch 'bugfix/ZENKO-697-invalid-non-version-CRR' into q/8.1
* Merge branches 'w/8.1/bugfix/topicParamsFieldKafkaConsumer' and 'q/446/8.0/bugfix/topicParamsFieldKafkaConsumer' into tmp/octopus/q/8.1
* Merge branch 'bugfix/topicParamsFieldKafkaConsumer' into tmp/octopus/w/8.1/bugfix/topicParamsFieldKafkaConsumer
* bugfix: ZENKO-697 Conditional status update NFS
* Merge branches 'w/8.1/feature/S3C-1376-httpsForCRR' and 'q/455/8.0/feature/S3C-1376-httpsForCRR' into tmp/octopus/q/8.1
* Merge branch 'w/8.0/feature/S3C-1376-httpsForCRR' into tmp/octopus/w/8.1/feature/S3C-1376-httpsForCRR
* Merge branch 'w/8.0/bugfix/S3C-1711-removeVaultAdminCredsFromLog' into tmp/octopus/w/8.1/bugfix/S3C-1711-removeVaultAdminCredsFromLog
* improvement: package-lock.json updated
* improvement: update version and dependencies
* bugfix: ZENKO-697 Check MD5 content for NFS CRR
