

- **--sort-records=n, -R n**

  按照索引 n 中列出行的顺序对数据行进行排序。基于给定索引的后续检索应该会更快。第一次对表执行此操作时可能会非常慢，因为您的行是无序的。ALTER TABLE ... ORDER BY 与 --sort-records 完成相同的操作，并且通常速度更快。

- **--sort-recover, -n**

  即使执行操作所需的临时文件会变得非常大，也强制进行排序恢复。

- **--start-checkpoint-pos=#**

  开始读取数据文件的位置 n。此选项仅用于调试。

- **--tmpdir=dir_name, -t dir_name**

  用于临时文件的目录路径名。默认值为 TMPDIR 环境变量的值，如果未设置该变量，则为 /tmp。选项值可以是目录列表，以循环方式使用。在 Unix 下，用冒号分隔目录名；在 Windows 或 NetWare 下，用分号分隔。

- **--unpack, -u**

  解包由 myisampack 打包的打包表。此选项可用于将压缩的只读表转换为可修改形式。它不能与 --quick 或 --sort-records 一起使用。

- **--update-state, -U**

  更新存储在表中的内部标志以指示其状态。状态正常的表会被标记为正常，发生错误的表会被标记为需要修复。使用此选项可使对状态正常的表后续使用 --check-only-changed 选项调用 myisamchk 时更高效。

- **--wait, -w**

  如果表被锁定，则等待直到可用。如果不使用 --wait，myisamchk 会等待 10 秒钟以获取锁，如果无法获取锁，则打印错误消息。

### F.3.3 Variables for myisamchk

以下 myisamchk 变量可使用第 F.2.1.2 节“设置程序变量”中给出的说明进行设置。

对于包含 FULLTEXT 索引的表，请注意 myisamchk 程序介绍中描述的注意事项。

- **decode_bits** 解码压缩表时使用的位数。较大的值可能会加快操作速度，但需要更多内存。默认值 9 通常足够。

- **ft_max_word_len** 可以包含在 FULLTEXT 索引中的单词的最大长度。较长的单词会被忽略。默认值为 84。

- **ft_min_word_len** 可以包含在 FULLTEXT 索引中的单词的最小长度。较短的单词会被忽略。默认值为 4。

- **ft_stopword_file** FULLTEXT 索引的停用词文件。没有默认值，这意味着“使用内置停用词列表”。

- **key_buffer_size** 用于索引块的缓冲区大小。（这用于 --safe-recover，但不用于 --recover 或 --sort-recover。）默认值为 512KB。

- **key_cache_block_size** 密钥缓冲区中块的大小。默认值为 1MB。

- **myisam_block_size** 用于 .MYI 文件中索引块的块大小。默认值为 1MB。

- **read_buffer_size** 读取缓冲区大小。默认值为 256KB。

- **sort_buffer_size** 用于键值排序操作的缓冲区大小。（这用于 --recover 或 --sort-recover，但不用于 --safe-recover。）默认值为 2MB。

- **sort_key_blocks** 此变量与用于索引的 B 树结构的深度相关。默认值为 16；您不应该需要更改它。

- **stats_method** 是否在计算索引键值分布统计信息时将 NULL 值视为相等或不同。值可以是 nulls_equal（所有 NULL 值在同一组中）或 nulls_unequal（每个 NULL 值形成一个不同的组）。此变量在 MySQL 5.0.14 中引入。在此之前，统计计算与 nulls_equal 相同。

- **write_buffer_size** 写入缓冲区大小。默认值为 256KB。

## F4 myisampack

myisampack 实用程序生成压缩的只读表。它在保持快速行访问的同时，实现了典型的 40% 到 70% 的存储需求减少。myisampack 打包 MyISAM 表并适用于所有数据类型。

读取已使用 myisampack 打包的表不需要特殊版本的 MySQL 服务器。这使得它们特别适用于您希望分发包含存档或百科全书信息的只读表且无需嵌入的应用程序。例如，如果您正在为使用嵌入式服务器的应用程序设置 CD-ROM，则可以通过使用压缩的 MyISAM 表在磁盘上打包更多数据。

使用要打包的表名调用 myisampack：

```
myisampack [options] tbl_name ...
```

tbl_name 参数可以是表名或表的索引文件名。（对于 MyISAM 表，索引文件的扩展名为 .MYI。）如果表不在当前目录中，名称必须包含表所在目录的路径名。

myisampack 打包数据文件但不触及索引文件，因此使用它后，必须通过运行 myisamchk --recover --quick 来更新索引。

要将打包文件转换为未打包且可修改的形式，请使用 myisamchk --unpack。

### F4.1 Standard Options Supported by myisampack

- --character-sets-dir --help --verbose
- --debug --silent --version

### F4.2 Options Specific to myisampack

- **--backup, -b**

  在打包每个 tbl_name 参数之前，为其数据文件创建名为 tbl_name.OLD 的备份。

- **--force, -f**

  即使生成的打包文件大于原始文件或表的临时文件已存在，也强制打包表。通常，如果 myisampack 发现名为 tbl_name.TMD 的文件，则在打印错误消息后直接退出，因为这可能表明程序的另一个实例正在运行。但是，该文件也可能存在是因为您在 myisampack 运行时终止了之前的调用，在这种情况下可以安全地删除该文件。如果您知道情况属实，请使用 --force 告诉 myisampack 即使临时文件存在也要打包表。（或者，手动删除临时文件。）

- **--join=tbl_name, -j tbl_name**

  将命令行中命名的所有表合并（合并）为一个名为 join_tbl 的打包表。要合并的所有表必须具有相同的结构。（列名、类型和索引必须相同。）此选项与 MERGE 表无关。该操作不会为输出表创建 .frm 文件。您可以在 myisampack 完成后，通过从其中一个源表复制 .frm 文件来创建它。

- **--test, -t**

  导致 myisampack 以测试模式运行。将运行打包测试，并打印有关如果实际打包表将获得的结果的信息。

- **--tmpdir=dir_name, -T dir_name**

  用于临时文件的目录路径名。

- **--wait, -w (boolean)**

  如果表正在使用，则等待并重试。（如果表在打包过程中可能被更新，则不应打包表。）

## F5 mysql

mysql 客户端程序使您能够连接到服务器、发出 SQL 语句并查看结果。

```
mysql [options] [db_name]
```

如果指定 db_name 参数，则该数据库成为会话的默认数据库。如果未指定 db_name 参数，mysql 将在没有默认数据库的情况下启动，您需要将所有表引用限定为数据库名，或发出 USE db_name 语句以选择默认数据库。

mysql 可以交互式运行。您也可以使用它以批处理模式执行存储在文件中的语句，方法是将命令的输入重定向到从该文件读取。例如：

```
% mysql -u sampadm -p -h cobra.snake.net sampdb < my_sql_file
```

在交互模式下，mysql 启动时会显示 mysql> 提示符，以指示它正在等待输入。要发出语句，请键入它（如果需要可使用多行），然后通过键入 ;（分号）或 \g 来指示语句结束。mysql 将语句发送到服务器，显示结果，然后打印另一个提示符以指示它已准备好处理另一条语句。\G 也终止语句，但会导致语句结果垂直显示（即，每行输出一个列值）。

