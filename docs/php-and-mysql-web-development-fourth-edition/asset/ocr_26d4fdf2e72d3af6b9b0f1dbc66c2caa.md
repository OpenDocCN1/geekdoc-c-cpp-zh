InnoDB to wait until no other thread has a lock for the table. Disabling this variable can prevent some deadlocks for applications that use LOCK TABLES with auto-commit mode disabled.

+   • **innodb_thread_concurrency** (startup: set directly; runtime: global)
+   
+   The limit on the number of threads that InnoDB tries to maintain. This variable can be set as a global runtime variable as of MySQL 5.0.3.

+   • **innodb_thread_sleep_delay** (startup: set directly; runtime: global)
+   
+   The time in microseconds that InnoDB threads sleep before being placed in the InnoDB queue. The default value is 10,000 (10 seconds); a value of 0 means “don’t sleep.” This variable was introduced in MySQL 5.0.3.

+   • **interactive_timeout** (startup: set directly; runtime: global, session)
+   
+   The number of seconds an interactive client can remain idle before the server considers itself free to close it. For non-interactive clients, the value of the wait_timeout variable is used instead.

+   • **join_buffer_size** (startup: set directly; runtime: global, session)
+   
+   The size of the buffer that is used for joins that are performed without use of indexes and require a table scan.

+   • **keep_files_on_create** (startup: set directly; runtime: global, session)
+   
+   If an explicit data DIRECTORY or INDEX DIRECTORY option is given for a CREATE TABLE statement for a MyISAM table and the server finds an existing data or index file, respectively, in the named directory, it returns an error. The keep_files_on_create variable controls how the server handles MyISAM table creation when no data DIRECTORY or INDEX DIRECTORY option specifies where to place the data or index file. If keep_files_on_create is OFF (the default), and the server finds an existing .MYD data file or .MYI index file, it overwrites it. If the variable is on, the server returns an error. This variable was introduced in MySQL 5.0.48/5.1.21.

+   • **key_buffer_size** (startup: set directly; runtime: global)
+   
+   The size of the buffer used for caching index blocks for MyISAM tables. This buffer is shared among connection-handler threads.
+   
+   This variable and the other key cache variables (key_cache_age_threshold, key_cache_block_size, and key_cache_limit) exist as a group and can be accessed as components of a structured system variable. Multiple key caches can be created for finer control over key cache use. For more information, see Section 12.7.2, “Configuring the MyISAM Storage Engine.”

+   • **key_cache_age_threshold** (startup: set directly; runtime: global)
+   
+   How long buffers stay unused in the hot sub-chain of the key cache before being moved to the warm sub-chain. Higher values enable blocks to remain in the hot sub-chain longer. The default is 300. The minimum value is 100.