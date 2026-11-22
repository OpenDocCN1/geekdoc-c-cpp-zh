

sql_big_tables 是 big_tables 的已弃用同义词。

- **error_count**

  这是一个只读变量，指示上一条可生成错误的语句所产生的错误数量。

- **foreign_key_checks**

  将此变量设置为 0 或 1 可禁用或启用 InnoDB 表的外键检查。默认情况下执行检查。禁用键检查可能很有用，例如，在恢复创建和加载表的顺序与其外键关系要求不同的转储文件时。加载表后，可以重新启用键检查。

- **identity**

  这是 last_insert_id 会话变量的同义词。

- **insert_id**

  设置此变量指定下一条 INSERT 语句在插入 AUTO_INCREMENT 列时使用的值。这用于二进制日志处理。

- **last_insert_id**

  设置此变量指定 LAST_INSERT_ID() 返回的值。这用于二进制日志处理。

- **sql_auto_is_null**

  如果将此变量设置为 1（默认值），则可以使用形式为 WHERE col_name IS NULL 的 WHERE 子句选择最近生成的 AUTO_INCREMENT 值，其中 col_name 是 AUTO_INCREMENT 列的名称。某些 ODBC 程序使用此功能。要禁用它，请将变量设置为 0。

- **sql_big_selects**

  服务器将此变量与 max_join_size 系统变量配合使用。如果 sql_big_selects 设置为 1（默认值），服务器允许返回任何大小结果集的查询。如果 sql_big_selects 设置为 0，服务器不允许可能返回大量行的查询。在这种情况下，执行连接时使用 max_join_size 的值：服务器会估计需要检查的行组合数量，如果该值超过 max_join_size 的值，服务器会返回错误而不是执行查询。

  将 max_join_size 设置为 DEFAULT 以外的值会自动将 sql_big_selects 设置为 0。

- **sql_buffer_result**

  将此变量设置为 1 会导致服务器使用内部临时表保存 SELECT 语句的结果。其效果是，服务器可以更快地释放生成结果的表上持有的锁。默认值为 0。

- **sql_log_bin**

  将此变量设置为 0 或 1 可禁用或启用当前客户端连接的二进制日志记录。客户端必须拥有 `SUPER` 权限，此语句才能生效。如果服务器的二进制日志未启用，此变量无效。

- **sql_log_off**

  将此变量设置为 0 或 1 可启用或禁用当前客户端连接的语句到常规查询日志的记录。客户端必须拥有 `SUPER` 权限，此语句才能生效。如果服务器的常规日志未启用，此变量无效。

- **sql_log_update**

  此变量自 MySQL 5.0 起已过时，因为更新日志已被删除。

- **sql_notes**

  将此变量设置为 0 或 1（默认值）控制服务器是抑制还是记录 Note 级别的警告。此变量在 MySQL 5.0.3 中引入。

- **sql_quote_show_create**

  此变量控制是否在 `SHOW CREATE TABLE` 和 `SHOW CREATE DATABASE` 语句的输出中引用标识符（数据库、表、列和索引名称）。默认值为 1（使用引用）。将变量设置为 0 以关闭引用可能很有用，例如，在生成用于其他数据库服务器或非常旧的 MySQL 服务器（不理解反引号引用）的 `CREATE TABLE` 语句时。如果关闭引用，请确保表不使用保留字或包含特殊字符的名称。

  如果禁用 `ANSI_QUOTES` SQL 模式，标识符用反引号 ("`") 字符引用；如果启用，则用双引号 ("") 字符引用。

- **sql_safe_updates**

  如果将此变量设置为 1，服务器仅允许在要修改的行由键值标识或使用 `LIMIT` 子句时执行 `UPDATE` 和 `DELETE` 语句。默认值 0 不强制执行此类限制。

- **sql_warnings**

  如果设置为 1，MySQL 即使对单行插入也会报告警告计数。默认值为 0。仅对插入多行的 `INSERT` 语句报告警告计数。

- **timestamp**

  设置此变量指定当前连接的 `TIMESTAMP` 值。这用于二进制日志处理。`timestamp` 值会影响 `NOW()` 返回的值，但不影响 `SYSDATE()` 返回的值。

- **unique_checks**

  将此变量设置为 0 或 1 可禁用或启用 InnoDB 表中辅助索引的唯一性检查。禁用这些检查可以在将数据导入 InnoDB 表时提高性能，但除非你知道数据值不违反唯一性要求，否则不应这样做。

- **warning_count**

  这是一个只读变量，指示上一条可生成此类消息的语句所产生的错误、警告和注释的数量。

### D.3 状态变量

状态变量提供有关服务器当前运行状态的信息。这些变量可以通过 SHOW STATUS 语句或执行 mysqladmin extended-status 命令显示。从 MySQL 5.0.2 开始，状态变量（如系统变量）具有全局值和会话特定值。这些值分别表示所有客户端的总和和当前客户端的值。如果变量仅具有全局值，则全局变量和会话变量返回相同的值。从 MySQL 5.1.12 开始，还可以查询名为 GLOBAL_STATUS 和 SESSION_STATUS 的 INFORMATION_SCHEMA 表以获取状态变量信息。

有关在运行时检查状态变量的更多信息，请参见第 12.6.3 节，“检查状态变量值”。

状态变量名称不区分大小写。

以下列表描述了更通用的变量。之后的单独部分描述了一组相互关联的变量。这些包括用于语句计数器、InnoDB 存储引擎、查询缓存和 SSL 的变量。

- **Aborted_clients**

  由于客户端未正确关闭连接而中止的客户端连接数量。

- **Aborted_connects**

  连接到服务器失败的尝试次数。

- **Binlog_cache_disk_use**

  由于大小超过 binlog_cache_size 系统变量的值而不得不使用临时磁盘文件的事务数量。

- **Binlog_cache_use**

  由于大小未超过 binlog_cache_size 系统变量的值而可以保留在二进制日志缓存中的事务数量。

- **Bytes_received**

  从所有客户端接收的字节总数。

- **Bytes_sent**

  发送到所有客户端的字节总数。

- **Com_ xxx**

  服务器维护一组状态变量，用作计数器以指示特定类型的语句（命令）执行的次数。此类变量有几十个，且名称相似，因此此处不单独列出。每个语句计数器变量名以 Com_ 开头，并带有指示计数器对应语句类型的后缀。例如，Com_select 和 Com_drop_table 分别指示服务器执行了多少条 SELECT 和 DROP TABLE 语句。

- **Compression**

  通过客户端/服务器协议发送的流量是否使用压缩。此变量在 MySQL 5.0.16 中引入。

- **Connections**

  连接到服务器的尝试次数（包括成功和不成功）。

- **Created_tmp_disk_tables**

  服务器在处理语句时创建的磁盘临时表数量。

- **Created_tmp_files**

  服务器创建的临时文件数量。

- **Created_tmp_tables**

  服务器在处理语句时创建的内存临时表数量。

- **Delayed_errors**

  处理 INSERT DELAYED 行时发生的错误数量。

- **Delayed_insert_threads**

  INSERT DELAYED 处理程序的数量。

- **Delayed_writes**

  已写入的 INSERT DELAYED 行数量。

- **Flush_commands**

  已执行的 FLUSH 语句数量。

- **Handler_commit**

  提交事务的请求数量。

- **Handler_delete**

  从表中删除行的请求数量。

