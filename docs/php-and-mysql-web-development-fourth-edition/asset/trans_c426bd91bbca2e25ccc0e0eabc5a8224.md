

- **Handler_discover**

  与 NDBCLUSTER 存储引擎一起使用。它指示服务器询问 NDB 关于表名并成功找到（发现）表的次数。

- **Handler_prepare**

  二阶段提交的 prepare 次数。该变量在 MySQL 5.0.3 中引入。

- **Handler_read_first**

  从索引读取第一行的请求数。

- **Handler_read_key**

  基于索引值读取行的请求数。

- **Handler_read_next**

  按索引顺序读取下一行的请求数。

- **Handler_read_prev**

  按降序索引顺序读取上一行的请求数。

- **Handler_read_rnd**

  基于位置读取行的请求数。

- **Handler_read_rnd_next**

  读取下一行的请求数。如果此数值较高，您可能正在执行许多需要全表扫描或未正确使用索引的语句。

- **Handler_rollback**

  回滚事务的请求数。

- **Handler_savepoint**

  创建事务保存点的请求数。该变量在 MySQL 5.0.3 中引入。

- **Handler_savepoint_rollback**

  回滚到事务保存点的请求数。该变量在 MySQL 5.0.3 中引入。

- **Handler_update**

  更新表中行的请求数。

- **Handler_write**

  向表中插入行的请求数。

- **Innodb_xxx**

  参见第 D.3.1 节，“InnoDB 状态变量。”

- **Key_blocks_not_flushed**

  键缓存中已修改但尚未刷新到磁盘的块数。

- **Key_blocks_unused**

  键缓存中未使用的块数。

- **Key_blocks_used**

  键缓存中曾同时使用过的最大块数。

- **Key_read_requests**

  从键缓存读取块的请求数。

- **Key_reads**

  从磁盘读取索引块的次数。

- **Key_write_requests**

  将块写入键缓存的请求数。

- **Key_writes**

  将索引块写入磁盘的次数。

- **Last_query_cost**

  查询优化器最近一次的查询成本计算。该值仅对不使用 UNION 或子查询的查询有用。如果尚未计算查询成本，则值为 0，或在 MySQL 5.0.7 之前为 -1。从 5.0.16 开始，该值用于通过查询缓存提供服务的查询。该变量在 MySQL 5.0.1 中引入。

- **Max_used_connections**

  曾同时打开的最大连接数。

- **Not_flushed_delayed_rows**

  等待为 INSERT DELAYED 语句写入的行数。

- **Open_files**

  打开的文件数。

- **Open_streams**

  打开的流数。流是使用 fopen() 打开的文件；这仅适用于日志文件。

- **Open_table_definitions**

  缓存的 .frm 文件数。该变量在 MySQL 5.1.3 中引入。

- **Open_tables**

  打开的表数。不计算 TEMPORARY 表。

- **Opened_files**

  服务器打开的文件总数。（某些存储引擎可能不递增此计数器。）该变量在 MySQL 5.5.121 中引入。

- **Opened_tables**

  服务器打开的表总数。如果此数值较高，增大表缓存大小可能是个好主意。

- **Prepared_stmt_count**

  预处理语句的数量。该变量最初在 MySQL 5.0.21/5.1.10 中作为 prepared_stmt_count 系统变量引入，并在 5.0.32/5.1.11 中转换为 Prepared_stmt_count 状态变量。

- **Qcache_xxx**

  参见第 D.3.2 节，“查询缓存状态变量。”

- **Questions**

  服务器接收到的语句数（包括成功和不成功的语句）。Questions 与 Update 的比率得出每秒的语句数。

- **Rpl_status**

  该变量未使用。

- **Select_full_join**

  “全连接”的数量；即未使用索引执行的连接。

- **Select_full_range_join**

  在引用表上使用范围搜索执行的连接数。

- **Select_range**

  在第一个表上使用范围执行的连接数。

- **Select_range_check**

  必须使用范围搜索从次要表获取行的连接数。

- **Select_scan**

  对第一个表使用全表扫描的连接数。

- **Slave_open_temp_tables**

  从库 SQL 线程打开的临时表数。

- **Slave_retried_transactions**

  从库 SQL 线程重试事务的次数。该变量在 MySQL 5.0.4 中引入。

- **Slave_running**

  从库 I/O 和 SQL 线程是否都在运行。

- **Slow_launch_threads**

  创建时间超过 `slow_launch_time` 秒的线程数。

- **Slow_queries**

  执行时间超过 `long_query_time` 秒的查询数。

- **Sort_merge_passes**

  排序算法执行的归并次数。

- **Sort_range**

  使用范围执行的排序操作数。

- **Sort_rows**

  排序的行数。

- **Sort_scan**

  使用全表扫描执行的排序操作数。

- **Ssl_xxx**

  参见第 D.3.3 节，“SSL 状态变量。”

- **Table_locks_immediate**

  可立即满足且无需等待的表锁请求数。

- **Table_locks_waited**

  仅在等待后才能满足的表锁请求数。如果此值较高，则表示表锁竞争激烈。

- **Tc_log_max_pages_used**

  事务协调器恢复日志文件已使用的最大页数。该变量在 MySQL 5.0.3 中引入。

- **Tc_log_page_size**

  事务协调器恢复日志文件的页大小。该变量在 MySQL 5.0.3 中引入。

- **Tc_log_page_waits**

  二阶段提交在事务协调器恢复日志文件中等待空闲页的次数。该变量在 MySQL 5.0.3 中引入。

- **Threads_cached**

  线程缓存中的线程数。

- **Threads_connected**

  打开的连接数。

- **Threads_created**

  为处理客户端连接而创建的线程总数。

- **Threads_running**

  活跃（非休眠）的线程数。

- **Uptime**

  服务器运行的秒数。

- **Uptime_since_flush_status**

  自上次执行 FLUSH STATUS 以来的秒数。该变量在 MySQL 5.0.35 中引入。这是 MySQL Community Server 的专有功能。

## D.3.1 InnoDB 状态变量

以下变量显示有关 InnoDB 存储引擎运行的信息。其中许多变量可在 SHOW ENGINE INNODB STATUS 的输出中找到，但在 SHOW STATUS 的输出中更易于解析。这些变量大多在 MySQL 5.0.2 中引入；例外情况已注明。

- **Innodb_buffer_pool_pages_data**

  InnoDB 缓冲池中包含数据的页数。这包括未修改的干净页和包含修改数据的脏页。

- **Innodb_buffer_pool_pages_dirty**

  InnoDB 缓冲池中包含修改数据的页数。

- **Innodb_buffer_pool_pages_flushed**

  已发出刷新请求的 InnoDB 缓冲池页数。

- **Innodb_buffer_pool_pages_free**

  InnoDB 缓冲池中的空闲页数。

- **Innodb_buffer_pool_pages_latched**

  InnoDB 缓冲池中正在读取或写入，或因其他原因无法刷新并释放以供重用的页数。

- **Innodb_buffer_pool_pages_misc**

  分配给内部操作的 InnoDB 缓冲池页数。

- **Innodb_buffer_pool_pages_total**

  InnoDB 缓冲池中的总页数。

