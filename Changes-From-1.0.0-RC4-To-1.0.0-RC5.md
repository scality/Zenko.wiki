* Merge branch 'feature/ZENKO-1029-prometheus-soft-anti-affinity' into q/0.9
* Merge branch 'bugfix/ZENKO-1032_Fix_redis_ha_PodDisruptionBudget' into q/0.9
* ZENKO-1029 feature: prometheus soft anti-affinity
* ft: update CI values to add cloudserver replicas
* ft: take out manager from service rotation
* flaky-test: Azure replication
* Add more specific label
* ft: update CI values to add cloudserver replicas
* ft: take out manager from service rotation
* flaky-test: Storage Location quota
* chore: bump mongodb chart
* bf: mongo init failure
* bf: update replicaset var name
* ZENKO-1027 bugfix: redis-ha volume node affinity conflict
* add link to ticket
* fix test-latest target to run all node tests
* update package.json scripts to include tag support
* Add flaky tags
* add support for mocha tags to Makefile
* Add mocha-tags dependency
* Bump Zenko chart to 1.0.0-RC5
* Bump cloudserver and s3-data to 8.0.10-RC5
* Bump backbeat to 8.0.8-RC5
* bugfix: Disable push stats
* ZENKO-1010 chore: delete outdated Makefile
* ZENKO-1010 docs: update for new chart structure
* ZENKO-1010 ci: updates for new structure
* ZENKO-1010 chore: update redis-ha to be disabled
* ZENKO-1010 chore: update zenko-nfs to be optional
* ZENKO-1010 refactor: update core chart structure
* chore: update single node values
* bump redis-ha chart version
* bugfix: fixes upgrades with persistence disabled
* feature: default to Parallel pod management
* bugfix: fixes upgradablity of the redis chart
* Merge branch 'bugfix/ZENKO-1007-mongodb-upgrades' into q/0.9
* bump mongo versions for bugfix
* bugfix: Fixes mongodb getting stuck on upgrades
* Merge branch 'improvement/Update_python_e2e_requirements' into q/0.9
* Merge branch 'bugfix/ZENKO-1003_Move_dump-logs_to_seperate_stage' into q/0.9
* Update python requirements
* Merge branch 'improvement/ZENKO-987-zenko-charts-refactor' into q/0.9
* ZENKO-987 chore: rename kafka and zookeeper
* ZENKO-987 feat: import upstream zookeeper chart
* ZENKO-987 feat: import upstream kafka chart
* ZENKO-987 feat: import upstream grafana chart
* Merge branch 'bugfix/ZENKO-1001-prometheus-upgrades' into q/0.9
* Merge branch 'bugfix/ZENKO-933-redis-chart' into q/0.9
* bf(ZENKO-1003): Move dump-logs to seperate ShellCommand
* bugfix: fix identation for options.yml code snippet
* chore: update redis links
* rf: Improve init script
* feat: add Prometheus test for mongodb
* ZENKO-1001 bugfix: Prometheus upgrades from RC4
* bugfix: productize redis chart
* Import stable/redis-ha chart v2.2.1
* ft: update docs with new repo
* ft: enable mongodb prometheus metrics
* Bump mongodb version
* ft: preserve ability to upgrade from 3.4 to 3.6
* ft: Revert chart to 3.4 compatibility
* import mongodb from upstream stable/charts
* Merge branch 'feature/ZENKO-949-prometheus-chart' into q/0.9
* feat(ZENKO-949): update default replicaCount for Prometheus
* feat(ZENKO-949): update Prometheus chart to use StatefulSets
* feat(ZENKO-949): add prometheus chart
* Merge branch 'improvement/ZENKO-934_Refactor_E2E_Makefile' into q/0.9
* ref(ZENKO-934): Refactor E2E main.yml and Makefile
* bf: ZENKO-968 expose NO_PROXY in values.yml
* chore: bump cloudserver and s3-data images
* bf: ZENKO-916 modify ACL replication test case
* Revert "bf: ZENKO-916 modify ACL replication test case"
* Merge branch 'bugfix/ZENKO-916-doNotReplicateACLChange' into q/0.9
* Merge branch 'improvement/ZENKO-628_Bump_charts_to_1.0.0' into q/0.9
* bf: ZENKO-916 modify ACL replication test case
* Merge branch 'improvement/ZENKO-944-grafana-readme-instructions' into q/0.9
* Merge branch 'bugfix/ZENKO-915/one-to-many-flakiness' into q/0.9
* Merge branch 'bugfix/ZENKO-799-drop-commit' into q/0.9
* bugfix: ZENKO-915 One-to-many CRR test flakiness
* Merge branch 'feature/ZENKO-449-single-node' into q/0.9
* ZENKO-628 Bump chart versions to 1.0.0
* ft: Update single node values
* ZENKO-944 docs: add instructions to expose Grafana
* Revert "[drop] orbit sim"
* Merge branch 'bugfix/ZENKO-915/one-to-many-flakiness' into q/0.9
* bugfix: ZENKO-915 One-to-many CRR test flakiness
* [drop] orbit sim
* ft: ZENKO 799 location quota e2e tests
* chore: create node_tests folder
* changes to Installation/Install_guide.rst ([#240](https://github.com/scality/zenko/pull/240))
