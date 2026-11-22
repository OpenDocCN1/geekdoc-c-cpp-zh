
The output from SHOW MASTER STATUS includes the following columns:

- **File**: The binary log filename.
- **Position**: The current position at which the server is writing to the file.
- **Binlog_Do_DB**: A comma-separated list of databases that are explicitly replicated to the binary log with --binlog-do-db options, blank if no such options were given.
- **Binlog_Ignore_DB**: A comma-separated list of databases that are explicitly excluded from the binary log with --binlog-ignore-db options, blank if no such options were given.

## SHOW MUTEX STATUS

```
SHOW MUTEX STATUS
```

This statement displays information about InnoDB mutexes. It was introduced in MySQL 5.0.3 and renamed to SHOW ENGINE INNODB MUTEX in MySQL 5.1.

## SHOW OPEN TABLES

```
SHOW OPEN TABLES [{FROM | IN} db_name]
[LIKE 'pattern' | WHERE where_expr]
```

Displays the list of open non-TEMPORARY tables that are registered in the table cache and for which you have some privilege. The LIKE clause may be included to display information only for tables with names that match the given pattern. A WHERE clause restricts output to rows that satisfy the given expression. These clauses were introduced in MySQL 5.0.12.

The output from SHOW OPEN TABLES includes the following columns:

- **Database**: The database that contains the table.
- **Table**: The name of the table.
- **In_use**: The number of times the table currently is in use.
- **Name_locked**: Indicates whether the table has a name lock such as is required to use the table without accessing its contents (for example, for RENAME TABLE).

## SHOW PRIVILEGES

```
SHOW PRIVILEGES
```

Displays the privileges that can be granted and information about the purpose of each one.

The output from SHOW PRIVILEGES includes the following columns:

- **Privilege**: The privilege name.
- **Context**: The applicability of the privilege, such as Server Admin (server administration), Databases, or Tables.
- **Comment**: A description of the purpose of the privilege.

## SHOW PROCESSLIST

```
SHOW [FULL] PROCESSLIST
```

Displays information about the currently executing server activity. If you have the PROCESS privilege, the statement displays all information. Otherwise, it displays information only about your own activity.

The output includes the following columns:

- **Id**: The process ID number for the client.
- **User**: The username for the account associated with the process.
- **Host**: The host from which the client is connected.
- **db**: The default database for the process.
- **Command**: The type of command being executed.
- **Time**: The amount of time that the process has been in the current state, in seconds.
- **State**: Information about what MySQL is doing while processing an SQL statement. The value may be useful for reporting a problem with MySQL or when asking a question on the MySQL mailing list about why a process stays in some state for a long time.
- **Info**: The statement being executed. By default, the first 100 characters are displayed. If the FULL keyword is given, the entire statement is displayed.

## SHOW SLAVE HOSTS

```
SHOW SLAVE HOSTS
```

This statement is used on replication master servers. It displays information about the slave servers that are currently registered with the master. A slave is not registered unless it is started with the --report-host option. Even for a registered slave, other conditions apply for display of certain columns. The Port column value is blank unless the slave is started with the --report-port option. The User and Password column values are blank unless the slave is started with the --report-user and --report-password options and the master is started with the --show-slave-auth-info option.

The output from SHOW SLAVE HOSTS includes the following columns:

- **Server_id**: The slave server ID.
- **Host**: The slave host.
- **User**: The username for the account that the slave used to connect.
- **Password**: The password for the account that the slave used to connect.
- **Port**: The port to which the slave is connected.
- **Rpl_recovery_rank**: The replication recovery rank.
- **Master_id**: The master server ID.

## SHOW SLAVE STATUS

```
SHOW SLAVE STATUS
```

This statement is used on slave servers and displays information about the replication status of the server. The output includes the following columns:

- **Slave_IO_State**: The state of the slave I/O thread. This is the same value that SHOW PROCESSLIST will display for the thread.
- **Master_Host**: The master hostname or IP number.
- **Master_User**: The username of the account used for connecting to the master.
- **Master_Port**: The port number for connecting to the master.
- **Connect_Retry**: The number of seconds to wait between attempts to connect to the master.
- **Master_Log_File**: The name of the current master binary log file.
- **Read_Master_Log_Pos**: The current position within the master binary log file where the slave I/O thread is reading.
- **Relay_Log_File**: The name of the current relay log file.
- **Relay_Log_Pos**: The current position of the slave SQL thread within the relay log file.
- **Relay_Master_Log_File**: The name of the master binary log file that contains the event most recently executed by the SQL thread.
- **Slave_IO_Running**: Whether the slave I/O thread is running.
- **Slave_SQL_Running**: Whether the slave SQL thread is running.
- **Replicate_Do_DB**: A comma-separated list of databases that are explicitly replicated with --replicate-do-db options, blank if no such options were given.
- **Replicate_Ignore_DB**: A comma-separated list of databases that are explicitly excluded from replication with --replicate-ignore-db options, blank if no such options were given.
- **Replicate_Do_Table**: A comma-separated list of tables that are explicitly replicated with --replicate-do-table options, blank if no such options were given.
- **Replicate_Ignore_Table**: A comma-separated list of tables that are explicitly excluded from replication with --replicate-ignore-table options, blank if no such options were given.
- **Replicate_Wild_Do_Table**: A comma-separated list of table patterns that are explicitly replicated with --replicate-wild-do-table options, blank if no such options were given.
- **Replicate_Wild_Ignore_Table**: A comma-separated list of table patterns that are explicitly excluded from replication with --replicate-wild-ignore-table options, blank if no such options were given.
- **Last_Errno**: Before MySQL 5.1.20, this is the error number for the last executed statement. As of 5.1.20, this column is an alias for Last_SQL_Errno. The value is 0 if there was no error.
- **Last_Error**: Before MySQL 5.1.20, this is the error message for the last executed statement. As of 5.1.20, this column is an alias for Last_SQL_Error. The value is blank if there was no error. The server also writes non-empty values to its error log.
- **Skip_Counter**: The number of events from the master that the slave should skip. (You cause the slave to skip events by setting its global sql_slave_skip_counter system variable.)
- **Exec_Master_Log_Pos**: The current position within the master binary log file where the slave SQL thread is executing.
- **Relay_Log_Space**: The combined size of the relay log files.
- **Until_Condition**: The condition specified in an UNTIL clause of a START SLAVE statement to indicate when the SQL thread should stop reading and executing events:
  - None: No UNTIL clause was specified.
  - Master: The slave is reading until its SQL thread reaches a specific position in the master binary log.
  - Relay: The slave is reading until its SQL thread reaches a specific position in its relay log.
  
  If the Until_Condition value is Master or Relay, the Until_Log_File and Until_Log_Pos column values indicate the filename and position at which the SQL thread will stop executing.
- **Until_Log_File**: See the description of Until_Condition.
