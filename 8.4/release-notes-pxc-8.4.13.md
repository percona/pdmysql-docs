> For the complete documentation index, see [llms.txt](https://docs.percona.com/percona-distribution-for-mysql/8.4/llms.txt).

# Percona Distribution for MySQL 8.4.13 using Percona XtraDB Cluster (2026-12-15)

Percona Distribution for MySQL is more than just a version of MySQL; it is a comprehensive solution that combines Percona Server for MySQL with additional tools to create a cohesive environment. This distribution is reliable, scalable, and secure, ensuring that all components have been tested to work seamlessly together. You can choose from two download options: one that uses Percona Server for MySQL and another that utilizes Percona XtraDB Cluster. Refer to [Install Percona Distribution for MySQL](https://docs.percona.com/percona-distribution-for-mysql/8.4/installing.md).

This release is based on [Percona XtraDB Cluster 8.4.13-13](https://docs.percona.com/percona-xtradb-cluster/8.4/release-notes/8.4.13-13.html).

Percona Server for MySQL 8.4.13-13 includes all the features and bug fixes available in the MySQL 8.4.13 Community edition and applicable security fixes from the MySQL 8.4.13.1 Critical Security Patch Update (CSPU). Find more information in the [Percona Server for MySQL 8.4.13-13 release notes](https://docs.percona.com/percona-server/8.4/release-notes/8.4.13-13.html).

## Release highlights

### Percona XtraDB Cluster 8.4.13-13

Percona XtraDB Cluster 8.4.13-13 introduces the following improvements:

- Reverts the behavior of `pxc_strict_mode` set to `ENFORCING` or `MASTER` to the behavior in Percona XtraDB Cluster 8.4.10-10. Percona XtraDB Cluster 8.4.11-11 enabled `sql_require_primary_key` globally in these modes, which broke backward compatibility. Percona XtraDB Cluster no longer enables `sql_require_primary_key` when `pxc_strict_mode` is `ENFORCING` or `MASTER`, and no longer rejects setting `sql_require_primary_key` to `OFF`. You can again create or alter a table without a primary key, but you still cannot run DML statements on it.
- Increases the `TimeoutStartSec` value in the `mysql@.service` systemd unit to give nodes more time to start.
- Prevents a node from aborting with the Galera error `unexpected trx release state` when the node replays a brute force (BF) aborted `INSERT ... ON DUPLICATE KEY UPDATE` statement that does not change any row.
- Updates Galera to version 26.4.29. Find the complete list of changes in the [Galera 26.4.29 release notes](https://mariadb.com/docs/release-notes/galera-cluster/26.4/26.4.29).

### Percona Server for MySQL 8.4.13-13

Percona Server for MySQL 8.4.13-13 introduces the following new features and improvements:

- Adds the [Keyring Encrypted File component](https://docs.percona.com/percona-server/8.4/use-percona-keyring-encrypted-file.html).
- Adds support for Password-Based Key Derivation Function 2 (PBKDF2), a stronger method for protecting passwords, backported from Percona Server for MySQL 9.7.
- Adds support for proxied users with long group names or IDs in the OpenID Connect (OIDC) authentication plugin. The OIDC plugin also ships with an installation script, so you no longer have to install and configure the plugin manually.
- Adds support for regular expressions in Audit Log Filter component filters. The Audit Log Filter also logs query text in UTF-8 instead of the client character set, so JSON logs and `audit_log_read()` output no longer contain invalid UTF-8.
- Adds a “dropping table” thread state, so `DROP TABLE` operations are no longer shown as “checking permissions”.
- Improves performance under heavy concurrent workloads by reducing contention on internal block mutexes and by improving how InnoDB tracks read-write lock holders.

### MySQL 8.4.13

Improvements and bug fixes introduced by Oracle for MySQL 8.4.13 and included in Percona Server for MySQL are the following:

- Fixed an issue where point lookups returned outdated data after a modified table’s tablespace was discarded and replaced with an older imported image. Outdated Adaptive Hash Index (AHI) entries are now bypassed as cache misses, and the server performs a standard B-tree traversal.
- Fixed an assertion error that could occur during page eviction if an `ALTER TABLE ... IMPORT TABLESPACE` command failed. The cleanup process now preserves the index space identifier, so leftover AHI entries can be purged.
- Fixed an issue where InnoDB ignored size discrepancies during page reorganization without logging the necessary redo data, which could cause database corruption or recovery failures after a crash. These mismatches are now treated as fatal errors.
- Fixed an issue that caused problems when renaming columns bound by self-referencing foreign key constraints.

Find the complete list of changes in the MySQL release notes:

- [MySQL 8.4.13 release notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-13.html): features and bug fixes
- [MySQL 8.4.13.1 release notes](https://dev.mysql.com/doc/relnotes/mysql/8.4/en/news-8-4-13-1.html): Critical Security Patch Update (CSPU)

## Supplied components

Review each component’s release notes for What’s new, improvements, or bug fixes. The following is a list of the components supplied with the Percona XtraDB Cluster-based variation of the Percona Distribution for MySQL:

| Component              | Version                                                                                             | Description                                                                                                  |
| ---------------------- | --------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Percona XtraBackup     | [8.4.0-8](https://docs.percona.com/percona-xtrabackup/8.4/release-notes/8.4.0-8.html)               | An open-source hot backup utility for MySQL-based servers that doesn’t lock your database during the backup. |
| HAProxy                | [2.8.33](https://git.haproxy.org/?p=haproxy-2.8.git;a=commit;h=refs/tags/v2.8.33)                   | A high-availability and load-balancing solution for Percona XtraDB Cluster. This is a default proxy.         |
| ProxySQL               | [2.7.3-1.6](https://docs.percona.com/proxysql/2.7.3.html)                                           | A high performance, high-availability, protocol-aware proxy for MySQL.                                       |
| Percona Toolkit        | [3.7.2](https://docs.percona.com/percona-toolkit/release_notes.html#v3-7-2-released-2026-10-22)     | The set of scripts to simplify and optimize database operation.                                              |
| replication_manager.sh | [1.0](https://docs.percona.com/percona-distribution-for-mysql/8.4/replication-manager-for-pxc.html) | A tool to manage multi-source replication between multiple Percona XtraDB Cluster clusters.                  |
