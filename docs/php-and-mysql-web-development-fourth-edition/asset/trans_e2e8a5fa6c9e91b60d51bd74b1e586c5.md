

## F.16.1 mysqlhotcopy 支持的标准选项

- --debug
- --host
- --port
- --user
- --help
- --password
- --socket

如果给出 --host 选项，则其 _仅_ 用于指定本地主机的名称。通常，mysqlhotcopy 尝试使用 Unix 套接字文件连接到本地服务器。如果使用 --host 选项指定服务器的实际主机名或 IP 地址，则它改为通过 TCP/IP 连接。在此情况下，可以使用 --port 选项指定非默认端口号。对于 --password，密码值不是可选的。

## F.16.2 mysqlhotcopy 特定选项

- --addtodest
  如果目标目录已存在，则不重命名它，而是直接将备份文件添加到其中。

- --allowold
  如果目标目录已存在，则通过添加 .old 后缀对其重命名。如果复制失败，则将重命名的目录恢复到原始名称。如果复制操作成功，则删除重命名的目录，除非也给出了 --keepold 选项。

- --checkpoint=_db_name.tbl_name_
  将检查点记录写入给定表中，该表应预先使用以下结构创建：

  ```sql
  CREATE TABLE tbl_name
  (
   time_stamp TIMESTAMP NOT NULL,
   src VARCHAR(32),
   dest VARCHAR(60),
   msg VARCHAR(255)
   );
  ```

  其中 _src_ 是源数据库名称，_dest_ 是目标目录路径名，_msg_ 指示复制操作是否成功。

- --chroot=_dir_name_
  当 _mysqld_ 在 _chroot_ 监狱中运行时使用此选项。目录名是监狱的基目录。

- --dryrun, -n
  “不执行”模式。mysqlhotcopy 报告执行命令将采取的操作，而不实际执行它们。这对于检查 mysqlhotcopy 是否会按预期工作很有用，尤其是在学习如何使用它时。

- --flushlog
  在所有表被锁定且在复制它们之前刷新日志。这会将它们检查点到复制操作的时间。

- --keepold
  如果之前的目标目录存在，则在进行新复制之前通过添加 .old 后缀对其重命名。此选项隐含 --allowold。

- --method=copy_method
  用于复制文件的方法。值为 cp 时使用 cp 程序。也提供对 scp 方法的实验性支持。在此情况下，copy_method 值应为要使用的完整 scp 命令，且目标目录必须已存在。由于通过网络复制文件所需的额外时间，scp 方法可能导致表被锁定的时间比本地复制长得多。为避免此问题，请在本地进行备份，然后在 mysqlhotcopy 完成后将其复制到远程主机。

- --noindices
  导致不复制索引文件。（如果以后需要使用备份文件来恢复表，可以使用 myisamchk --recover 对 MyISAM 表重新创建索引。）

- --quiet, -q
  导致程序在发生错误时除外不产生任何输出。

- --record_log_pos=db_name.tbl_name
  在复制表之前，导致 mysqlhotcopy 发出 SHOW MASTER STATUS 和 SHOW SLAVE STATUS 语句并将结果记录在给定表中，该表应预先使用以下结构创建：

  ```sql
  CREATE TABLE tbl_name
  (
    host            VARCHAR(60) NOT NULL,
    time_stamp      TIMESTAMP NOT NULL,
    log_file        VARCHAR(32) NULL,
    log_pos         INT NULL,
    master_host     VARCHAR(60) NULL,
    master_log_file VARCHAR(32) NULL,
    master_log_pos  INT NULL,
    PRIMARY KEY (host)
  );
  ```

  SHOW MASTER STATUS 的结果记录在 log_file 和 log_pos 列中。此信息为二进制日志提供复制坐标；如果备份主机是复制主服务器，则从服务器应从这些坐标开始（如果它从备份文件初始化为主服务器的从服务器）。SHOW SLAVE STATUS 的结果记录在 master_host、master_log_file 和 master_log_pos 列中；如果备份主机是复制从服务器且您希望从备份文件初始化同一主服务器的另一个从服务器，则可以使用它们。

- --regexp-pattern
  复制所有名称与给定正则表达式匹配的数据库。命令的最后一个参数应为要复制数据库到的目录。

- --resetmaster
  在所有表被锁定且在复制它们之前，通过发出 RESET MASTER 语句重置二进制日志。

- --resetslave
  在所有表被锁定且在复制它们之前，通过发出 RESET SLAVE 语句重置 master.info 文件中的信息。

- --suffix=string
  在将数据库复制到数据库目录时使用此选项。每个新数据库目录名称与原始名称相同，只是添加了给定的后缀。

- --tmpdir=dir_name
  用于创建临时文件的目录的路径名。默认是使用 TMPDIR 环境变量指定的目录，如果未设置该变量，则使用 /tmp。

## F.17 mysqlimport

mysqlimport 客户端程序是一个批量加载器，用于将文本文件的内容读入现有表中。它充当 LOAD DATA SQL 语句的命令行界面，并且是向表中插入行的高效方式：

```
mysqlimport [options] db_name file_name ...
```

db_name 参数指定包含要加载数据的表的数据库。要加载的表由文件名参数确定。对于每个文件名，会去掉名称中第一个句点之后的任何扩展名，并将剩余的基本名用作应加载文件的表名。例如，mysqlimport 将名为 president.txt 的文件的内容加载到 president 表中。

mysqlimport 仅读取数据文件。它不用于读取 mysqldump 生成的 SQL 格式转储文件。请改用 mysql 读取此类文件。

## F.17.1 mysqlimport 支持的标准选项

- --character-sets-dir
- --help
- --shared-memory-base-name
- --compress
- --host
- --silent
- --debug
- --password
- --socket
- --debug-check
- --pipe
- --user
- --debug-info
- --port
- --verbose
- --default-character-set
- --protocol
- --version

--debug-info 和 --debug-check 分别从 MySQL 5.1.14 和 5.1.21 开始提供。

mysqlimport 还支持标准 SSL 选项。

## F.17.2 mysqlimport 特定选项

以下选项控制 mysqlimport 如何处理输入文件。第 E.17.3 节“mysqlimport 的数据格式选项”描述了可用于指示输入文件中数据格式的选项。

- --columns=col_list
  指定数据文件中的列对应的表中的列列表。输入行中的值将加载到指定的列中，其他列将设置为其默认值。col_list 是一个或多个由逗号分隔的列名列表。

- --delete, -d (布尔值)
  在加载任何数据之前清空每个表。

- --force, -f (布尔值)
  即使发生错误也继续加载行。

- --ignore, -i
  当输入行包含表中已存在的唯一键值时，保留现有行并丢弃输入行。--ignore 和 --replace 选项互斥。

- --ignore-lines=n
  忽略数据文件的前 n 行。例如，可以用于跳过初始的列标签行。

- --local, -L (布尔值)
  默认情况下，mysqlimport 让服务器读取数据文件，这意味着文件必须位于服务器主机上并且您必须拥有 FILE 权限。指定 --local 选项会告诉 mysqlimport 自行读取数据文件并将其发送到服务器。这较慢，但在不同于服务器主机的机器上运行 mysqlimport 时有效，也适用于服务器主机本身，即使您没有 FILE 权限。

