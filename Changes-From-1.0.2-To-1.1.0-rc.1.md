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