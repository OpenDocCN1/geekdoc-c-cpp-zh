
- **max_sort_length** (startup: set directly; runtime: global, session)

BLOB or TEXT values are sorted using the first max_sort_length bytes of each value. The default value is 1024. Decreasing the variable value yields shorter comparison times without loss of accuracy if sorted values are unique within this many bytes. If sorted values are not unique within this many bytes, increasing this variable enables them to be better distinguished.

- **max_sp_recursion_depth** (startup: set directly; runtime: global, session)

The maximum depth to which stored procedures may recurse. This is a limit per procedure, not across all procedures collectively: The default is 0 (no recursion allowed) and the maximum is 255. This variable was introduced in MySQL 5.0.17.

- **max_tmp_tables** (startup: set directly; runtime: global, session)

The maximum number of temporary tables a client can have open simultaneously. This variable currently is unused.

- **max_user_connections** (startup: set directly; runtime: global, session)

The maximum number of simultaneous client connections allowed to any single account. The default value is zero, which means "no limit." The number of per-account connections is bound in any case by the value of max_connections.

The session value for this variable exists only as of MySQL 5.0.3 and is read-only. The session value is the same as the global value unless the account row in the user table has a non-zero MAX_USER_CONNECTIONS value. In that case, the session value is taken from the account record.

To specify connection limits for specific accounts, use the GRANT statement.

- **max_write_lock_count** (startup: set directly; runtime: global)

After this many write locks to a table, the server begins to elevate the priority of statements that are attempting to acquire a read lock for the table.

- **min_examined_row_limit** (startup: set directly; runtime: global, session)

The minimum number of rows that a query must examine to qualify for logging to the slow-query log. The default is 0. This variable was introduced in MySQL 5.1.21.

- **myisam_block_size** (startup: set directly)

The block size for MyISAM table index blocks.

- **myisam_data_pointer_size** (startup: set directly; runtime: global)

The size in bytes to use for row pointers in MyISAM index files. The value may range from 2 to 7. The default is 6 as of MySQL 5.0.6 and 4 for older versions.

The pointer size can be influenced for individual tables by specifying the MAX_ROWS table option.

- **myisam_max_sort_file_size** (startup: set directly; runtime: global)

MyISAM table index rebuilding for statements such as REPAIR TABLE, ALTER TABLE, or LOAD DATA can use a temporary file or the key cache. The value of this variable determines which method is used; if the temporary file would be larger than this value, the key cache is used instead.

- **myisam_recover_options** (startup: use --myisam-recover)

The value of the --myisam-recover option that the server was started with to specify the MyISAM auto-repair mode.

- **myisam_repair_threads** (startup: set directly; runtime: global, session)

The number of threads to use for creating MyISAM table indexes during repair operations. (Flushing applies only to repairing by sorting, not to repairing using the key cache.) The default value is 1 for single-threaded repair. Setting the value higher than 1 for multi-threaded repair should be considered experimental.

- **myisam_sort_buffer_size** (startup: set directly; runtime: global, session)

The size of the buffer that is allocated to sort an index for MyISAM tables during operations such as ALTER TABLE, CREATE INDEX, and REPAIR TABLE.

- **myisam_stats_method** (startup: set directly; runtime: global, session)

Whether the server should consider NULL values equal or distinct when calculating index key value distribution statistics for MyISAM tables. The value can be nulls_equal (all NULL values are in the same group) or nulls_unequal (each NULL value forms a distinct group). This variable was introduced in MySQL 5.0.14. Before that, statistics calculation is the same as nulls_equal.

- **myisam_use_mmap** (startup: use --myisam_use_mmap; runtime: global)

ON or OFF (the default) to indicate whether the server uses memory mapping to read and write MyISAM tables. This variable was introduced in MySQL 5.1.4.

- **named_pipe** (startup: --enable-named-pipe)

Whether support for named-pipe connections is enabled. Such connections are supported only on Windows.

- **net_buffer_length** (startup: set directly; runtime: global, session)

The initial size of the connection and result buffers used for communication between the server and the client. This value may be expanded up to max_allowed_packet bytes long. The value may range from 1KB to 1MB; the default is 16KB.

- **net_read_timeout** (startup: set directly; runtime: global, session)

The number of seconds to wait for data from a client connection before timing out. This timeout applies only to TCP/IP connections.

- **net_retry_count** (startup: set directly; runtime: global, session)

The number of times to retry an interrupted read.

- **net_write_timeout** (startup: set directly; runtime: global, session)

The number of seconds to wait while writing a block to a client connection before timing out. This timeout applies only to TCP/IP connections.

- **new** (startup: set directly; runtime: global, session)

This variable was used in MySQL 4.0 to cause the server to use certain 4.1 behaviors. It is now unused.

- **old** (startup: set directly)

A compatibility option that enables older behavior for some features. Currently this causes index hints not to apply to ORDER BY or GROUP BY execution. This variable was introduced in MySQL 5.1.18.

- **old_passwords** (startup: set directly; runtime: global, session)

The password hashing algorithm used for user authentication changed in MySQL 4.1. old_passwords indicates whether the server should use the older pre-4.1 hashing algorithm.

- **open_files_limit** (startup: set directly)

This variable is the number of file descriptors the server will attempt to reserve. If you set it to a non-zero value at startup time, but the actual value displayed by the server is smaller than specified, the value indicates the maximum number of file descriptors allowed by the operating system. (In the case that the server displays a value of zero, it means the operating system didn't allow mysqld to change the number of descriptors.) If you don't set the value at startup or set it to zero, the server uses the larger of max_connections x 5 and max_connections + table_cache x 2 as the number of descriptors to reserve. open_files_limit controls allocation of file descriptors separate from those controlled by innodb_open_files.

- **optimizer_prune_level** (startup: set directly; runtime: global, session)

The query optimizer examines multiple execution plans to determine the best one. This variable determines how the optimizer handles intermediate plans. If optimizer_prune_level is 1 (the default), the optimizer discards intermediate plans based on estimates of the number of rows they will require to be examined. If the variable is set to 0, it performs an exhaustive search of all plans. This variable was introduced in MySQL 5.0.1.

- **optimizer_search_depth** (startup: set directly; runtime: global, session)

Controls the depth to which the optimizer searches for execution plans. A value of 0 causes the optimizer to pick a reasonable value automatically. The default is to use the pre-MySQL 5.0 behavior, which is to do an exhaustive search. This variable was introduced in MySQL 5.0.1.

- **pid_file** (startup: set directly)

The pathname of the file into which the server writes its process ID number.
