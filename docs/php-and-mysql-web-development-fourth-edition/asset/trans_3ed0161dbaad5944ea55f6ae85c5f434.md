

SHOW DATABASES 语句只能由拥有 SHOW DATABASES 权限的用户使用，在这种情况下，它会显示所有数据库。

- --skip-stack-trace
  发生故障时跳过堆栈跟踪打印。

- --skip-symlink
  此选项已弃用，改用 --skip-symbolic-links。有关详细信息，请参阅 --symbolic-links 的描述。

- --skip-thread-priority
  通常，更新（修改表的语句）的优先级高于检索数据的语句。如果这不可取，此选项会导致服务器不对不同类型的语句赋予不同的优先级。

- --slow-query-log [= {bool}]
  为 --log-output 选项选择的日志目标启用慢查询日志，或者如果指定为 --slow-query-log 则禁用该日志。此选项在 MySQL 5.1.12 中引入。

- --sql-bin-update-same (boolean)
  将 sql_log_bin 和 sql_log_update 绑定在一起，以便设置其中一个（使用 SET 语句）也会设置另一个。此选项自 MySQL 5.0 起已过时，因为更新日志不再存在。应改用二进制日志。

- --sql-mode=mode_list
  此选项修改服务器行为的某些方面，使其按照标准 SQL 运行，或与其他数据库服务器或旧版 MySQL 服务器兼容。mode_list 应为一个或多个模式值的逗号分隔列表，或为空字符串以清除模式。允许的模式值在附录 D“系统、状态和用户变量参考”中 sql_mode 系统变量的描述中给出。

- --symbolic-links (boolean)
  对于 Unix，此选项启用 MyISAM 表数据和索引文件的符号链接（使用 DATA DIRECTORY 和 INDEX DIRECTORY 表创建选项）。对于 Windows，它启用数据库目录的符号链接。这些技术在第 11 章“MySQL 数据目录”中讨论。Windows 上的数据库符号链接支持默认启用；使用 --skip-symbolic-links 禁用它。

- --sync-frm (boolean)
  告诉服务器在创建每个 .frm 文件时将其同步到磁盘。此选项默认启用；使用 --skip-sync-frm 禁用它。

- --sysdate-is-now (boolean)
  自 MySQL 5.0.13 起，SYSDATE() 返回调用它时的日期和时间，而 NOW() 返回语句开始执行时的时间。
  --sysdate-is-now 导致 SYSDATE() 的行为类似于 NOW()。此选项在 MySQL 5.0.20 中引入。

- --tc-heuristic-recover=str

  用于从崩溃的两阶段提交中恢复的策略。值可以是 COMMIT 或 ROLLBACK。此选项未使用。它在 MySQL 5.0.3 中引入。

- --temp-pool (boolean)

  使用此选项，服务器为临时文件使用一小组名称，而不是为每个文件创建唯一名称。这避免了 Linux 上的一些缓存问题。此选项默认启用；使用 --skip-temp-pool 禁用它。

- --timed-mutexes (boolean)

  导致服务器收集 InnoDB 互斥体时序信息。此选项在 MySQL 5.0.3 中引入。

- --transaction-isolation-level

  设置默认事务隔离级别。允许的级别值为 READ-UNCOMMITTED、READ-COMMITTED、REPEATABLE-READ 和 SERIALIZABLE。

- --tmpdir=dir_name, -t dir_name

  用于临时文件的目录路名。选项值可以是目录列表，以循环方式使用。在 Unix 下，用冒号分隔目录名；在 Windows 或 NetWare 下，用分号分隔。

- --warnings[=n]

  此选项已弃用，改用 --log-warnings。

### F.12.2.1 Windows 选项

本节中的选项仅适用于在 Windows 下运行的服务器。服务名和命名管道名不区分大小写。共享内存名区分大小写。

- --console (boolean)

  为错误消息显示控制台窗口。

- --enable-named-pipe (boolean)

  对于包含命名管道支持的 MySQL 服务器，命名管道连接默认禁用。此选项启用命名管道连接。默认管道名为 MySQL。名称可以通过 --socket 选项更改。

  启用命名管道可能会在服务器关闭时造成问题。请测试您的系统，以确保此选项对您正常工作。

- --install [service_name]

  将服务器安装为在 Windows 启动时自动运行的服务。如果未给出 service_name，默认服务名为 MySQL。

- --install-manual [service_name]

  将服务器安装为在 Windows 启动时不自动运行的服务。您必须显式启动该服务。如果未给出 service_name，默认服务名为 MySQL。

- --remove [service_name]

  将服务器作为服务删除。如果未给出 service_name，默认服务名为 MySQL。

- --shared-memory (boolean)

  启用共享内存连接支持。默认共享内存名为 MySQL。名称可以通过 --shared-memory-base-name 选项更改。

- --standalone

  将服务器作为独立程序运行，而不是作为服务。

### F.12.2.2 InnoDB 选项

本节中的选项特定于 InnoDB 存储引擎。

- --innodb (boolean)

  启用 InnoDB 存储引擎。如果编译了 InnoDB，则默认启用。如果不使用 InnoDB 表，可以使用 --skip-innodb 禁用 InnoDB，从而节省内存。

- --innodb_autoextend_increment=size

  如果 InnoDB 共享表空间配置为自动扩展，此选项控制扩展的增量大小。值以兆字节指定。默认值为 8MB。

- --innodb_data_file_path=filespec_list

  InnoDB 表空间组件文件的规范。选项值的格式在第 12.6.3.1 节“配置 InnoDB 表空间”中讨论。

- --innodb_data_home_dir=dir_name

  包含 InnoDB 表空间组件的目录的路名。

- --innodb_fast_shutdown (boolean)

  加快服务器关闭过程；InnoDB 存储引擎跳过其正常执行的一些操作。

- --innodb_file_per_table (boolean)

  如果启用此选项，InnoDB 会使用单独的表空间文件创建新表。也就是说，每个 InnoDB 表都有一个位于其数据库目录中的 .ibd 表空间文件。共享表空间仅用于 InnoDB 数据字典条目，而不用于数据或索引存储。该选项默认禁用。

- --innodb_flush_log_at_trx_commit=n

  此选项默认值为 1，这会导致 InnoDB 在提交事务时刷新日志，从而保证 ACID 属性。将选项设置为 0 会减少 InnoDB 执行的磁盘刷新量。但是，如果发生崩溃，这会略微增加丢失最近几个已提交事务的潜在风险。下表显示了可能的值。

| 值 | 含义 |
|---|---|
| 0 | 每秒写入日志一次并刷新到磁盘 |
| 1 | 每次提交时写入日志并刷新到磁盘 |
| 2 | 每次提交时写入日志，但每秒只刷新到磁盘一次 |

- --innodb_log_arch_dir=dir_name

  此选项未使用，并在 MySQL 5.1.21 中删除。

- --innodb_log_archive=n

  此选项未使用。

- --innodb_log_group_home_dir=dir_name

  InnoDB 存储引擎应写入其日志文件的目录的路名。

- --innodb_max_dirty_pages_pct=n

  InnoDB 在其缓冲池中允许的脏页百分比，超过此百分比后认为有必要将日志刷新到磁盘。允许的值范围是 0 到 100；默认值为 90。

- --innodb_safe_binlog

  在 InnoDB 崩溃恢复之后，将二进制日志截断到未回滚的最后一个语句或事务。

- --innodb_status_file (boolean)

  定期将 SHOW INNODB STATUS 信息写入数据目录中名为 innodb_status.nnnnn 的文件。nnnnn 是服务器进程 ID 号。这些状态文件仅在干净关闭时才会被删除。您应定期删除不再需要的文件。

