
The output from SHOW MASTER STATUS includes the following columns:

- **File**: 二进制日志文件名。
- **Position**: 服务器当前正在写入文件的位置。
- **Binlog_Do_DB**: 使用 --binlog-do-db 选项显式复制到二进制日志的数据库的逗号分隔列表，如果未给出此类选项，则为空白。
- **Binlog_Ignore_DB**: 使用 --binlog-ignore-db 选项显式从二进制日志中排除的数据库的逗号分隔列表，如果未给出此类选项，则为空白。

## SHOW MUTEX STATUS

```
SHOW MUTEX STATUS
```

此语句显示有关 InnoDB 互斥体的信息。它在 MySQL 5.0.3 中引入，并在 MySQL 5.1 中重命名为 SHOW ENGINE INNODB MUTEX。

## SHOW OPEN TABLES

```
SHOW OPEN TABLES [{FROM | IN} db_name]
[LIKE 'pattern' | WHERE where_expr]
```

显示表缓存中已注册且您拥有某些权限的打开的非 TEMPORARY 表列表。可以包含 LIKE 子句，仅显示名称与给定模式匹配的表的信息。WHERE 子句将输出限制为满足给定表达式的行。这些子句是在 MySQL 5.0.12 中引入的。

SHOW OPEN TABLES 的输出包含以下列：

- **Database**: 包含该表的数据库。
- **Table**: 表的名称。
- **In_use**: 表当前正在使用的次数。
- **Name_locked**: 指示表是否具有名称锁，例如在不访问其内容的情况下使用表所需的名称锁（例如，用于 RENAME TABLE）。

## SHOW PRIVILEGES

```
SHOW PRIVILEGES
```

显示可以授予的权限及每个权限的用途信息。

SHOW PRIVILEGES 的输出包含以下列：

- **Privilege**: 权限名称。
- **Context**: 权限的适用性，例如 Server Admin（服务器管理）、Databases 或 Tables。
- **Comment**: 对权限用途的描述。

## SHOW PROCESSLIST

```
SHOW [FULL] PROCESSLIST
```

显示当前正在执行的服务器活动的信息。如果您拥有 PROCESS 权限，该语句将显示所有信息。否则，它仅显示有关您自身活动的信息。

输出包含以下列：

- **Id**: 客户端的进程 ID 号。
- **User**: 与进程关联的帐户的用户名。
- **Host**: 客户端连接所来自的主机。
- **db**: 进程的默认数据库。
- **Command**: 正在执行的命令类型。
- **Time**: 进程处于当前状态的时间长度，以秒为单位。
- **State**: 关于 MySQL 在处理 SQL 语句时正在执行的操作的信息。该值在报告 MySQL 问题或在 MySQL 邮件列表上询问进程为何长时间处于某个状态时可能很有用。
- **Info**: 正在执行的语句。默认情况下，显示前 100 个字符。如果给出了 FULL 关键字，则显示整个语句。

## SHOW SLAVE HOSTS

```
SHOW SLAVE HOSTS
```

此语句用于复制主服务器。它显示当前与主服务器注册的从服务器的信息。除非使用 --report-host 选项启动，否则从服务器不会注册。即使对于已注册的从服务器，显示某些列也适用其他条件。除非使用 --report-port 选项启动，否则 Port 列的值为空白。除非使用 --report-user 和 --report-password 选项启动从服务器，并且主服务器使用 --show-slave-auth-info 选项启动，否则 User 和 Password 列的值为空白。

SHOW SLAVE HOSTS 的输出包含以下列：

- **Server_id**: 从服务器 ID。
- **Host**: 从服务器主机。
- **User**: 从服务器用于连接的帐户的用户名。
- **Password**: 从服务器用于连接的帐户的密码。
- **Port**: 从服务器连接到的端口。
- **Rpl_recovery_rank**: 复制恢复排名。
- **Master_id**: 主服务器 ID。

## SHOW SLAVE STATUS

```
SHOW SLAVE STATUS
```

此语句用于从服务器，并显示有关服务器复制状态的信息。输出包含以下列：

- **Slave_IO_State**: 从 I/O 线程的状态。这是 SHOW PROCESSLIST 将为该线程显示的相同值。
- **Master_Host**: 主服务器主机名或 IP 号。
- **Master_User**: 用于连接到主服务器的帐户的用户名。
- **Master_Port**: 用于连接到主服务器的端口号。
- **Connect_Retry**: 连接到主服务器的尝试之间等待的秒数。
- **Master_Log_File**: 当前主二进制日志文件的名称。
- **Read_Master_Log_Pos**: 从 I/O 线程正在读取的主二进制日志文件中的当前位置。
- **Relay_Log_File**: 当前中继日志文件的名称。
- **Relay_Log_Pos**: 从 SQL 线程在中继日志文件中的当前位置。
- **Relay_Master_Log_File**: 包含 SQL 线程最近执行的事件的主二进制日志文件的名称。
- **Slave_IO_Running**: 从 I/O 线程是否正在运行。
- **Slave_SQL_Running**: 从 SQL 线程是否正在运行。
- **Replicate_Do_DB**: 使用 --replicate-do-db 选项显式复制的数据库的逗号分隔列表，如果未给出此类选项，则为空白。
- **Replicate_Ignore_DB**: 使用 --replicate-ignore-db 选项显式从复制中排除的数据库的逗号分隔列表，如果未给出此类选项，则为空白。
- **Replicate_Do_Table**: 使用 --replicate-do-table 选项显式复制的表的逗号分隔列表，如果未给出此类选项，则为空白。
- **Replicate_Ignore_Table**: 使用 --replicate-ignore-table 选项显式从复制中排除的表的逗号分隔列表，如果未给出此类选项，则为空白。
- **Replicate_Wild_Do_Table**: 使用 --replicate-wild-do-table 选项显式复制的表模式的逗号分隔列表，如果未给出此类选项，则为空白。
- **Replicate_Wild_Ignore_Table**: 使用 --replicate-wild-ignore-table 选项显式从复制中排除的表模式的逗号分隔列表，如果未给出此类选项，则为空白。
- **Last_Errno**: 在 MySQL 5.1.20 之前，这是最后执行的语句的错误号。从 5.1.20 开始，此列是 Last_SQL_Errno 的别名。如果没有错误，则值为 0。
- **Last_Error**: 在 MySQL 5.1.20 之前，这是最后执行的语句的错误消息。从 5.1.20 开始，此列是 Last_SQL_Error 的别名。如果没有错误，则值为空白。服务器还会将非空值写入其错误日志。
- **Skip_Counter**: 从服务器应跳过的来自主服务器的事件数。（您可以通过设置其全局 sql_slave_skip_counter 系统变量来导致从服务器跳过事件。）
- **Exec_Master_Log_Pos**: 从 SQL 线程正在执行的主二进制日志文件中的当前位置。
- **Relay_Log_Space**: 中继日志文件的总大小。
- **Until_Condition**: START SLAVE 语句的 UNTIL 子句中指定的条件，用于指示 SQL 线程何时应停止读取和执行事件：
  - None: 未指定 UNTIL 子句。
  - Master: 从服务器正在读取，直到其 SQL 线程在主二进制日志中达到特定位置。
  - Relay: 从服务器正在读取，直到其 SQL 线程在其中继日志中达到特定位置。
  
  如果 Until_Condition 值为 Master 或 Relay，则 Until_Log_File 和 Until_Log_Pos 列值指示 SQL 线程将停止执行的文件名和位置。
- **Until_Log_File**: 请参阅 Until_Condition 的描述。
