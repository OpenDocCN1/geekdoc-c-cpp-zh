
使用 GENERATE_ONLY 时，我们可以在 demo1.log 文件中看到以下内容：

# 文件所需的 CREATE DIRECTORY 语句

```
CREATE DIRECTORY SYS_SQLLDR_XT_TMPDIR_00000 AS '/home/ktyte'
```

日志文件中可能会或不会出现 CREATE DIRECTORY 语句。SQLLDR 在外部表脚本生成期间连接到数据库，并查询数据字典以查看是否已存在合适的目录。在此示例中，没有合适的目录，因此 SQLLDR 为我们生成了一个 CREATE DIRECTORY 语句。接下来，它为我们的外部表生成了 CREATE TABLE 语句：

# 外部表的 CREATE TABLE 语句：

```
CREATE TABLE "SYS_SQLLDR_X_EXT_DEPT" (
    "DEPTNO" NUMBER(2),
    "DNAME" VARCHAR2(14),
    "LOC" VARCHAR2(13)
    )
```

SQLLDR 已登录到数据库；因此它知道此外部表定义中应使用的精确数据类型（例如，DEPTNO 是 NUMBER(2)）。它直接从数据字典中获取了这些信息。接下来，我们看到外部表定义的开头：

# ORGANIZATION external

```
(
    TYPE oracle_loader
    DEFAULT DIRECTORY SYS_SQLLDR_XT_TMPDIR_00000
    )
```

ORGANIZATION EXTERNAL 子句告诉 Oracle 这不是一张“普通”表。我们在第 10 章查看 IOT 时曾见过此子句。目前有三种组织类型：用于普通表的 HEAP、用于 IOT 的 INDEX，以及用于外部表的 EXTERNAL。其余文本开始向 Oracle 提供更多关于外部表的信息。ORACLE_LOADER 类型是两种支持的类型之一（在 Oracle9i 中它是唯一支持的类型）。另一种类型是 ORACLE_DATAPUMP，即 Oracle 在 Oracle 10g 及更高版本中使用的专有 Data Pump 格式。我们将在后续关于数据卸载的章节中介绍该类型——这是一种既可用于加载数据也可用于卸载数据的格式。外部表既可用于创建 Data Pump 格式文件，也可用于随后读取该文件。

我们接下来遇到的部分是外部表的 ACCESS PARAMETERS 部分。在这里，我们向数据库描述如何处理输入文件。当你查看此部分时，应该注意到它与 SQLLDR 控制文件的相似之处；这并非巧合。在大多数情况下，SQLLDR 和外部表使用非常相似的语法：

# ACCESS PARAMETERS

```
(
    RECORDS DELIMITED BY NEWLINE CHARACTERSET US7ASCII
    BADFILE 'SYS_SQLLDR_XT_TMPDIR_00000' : 'demo1.bad'
    LOGFILE 'demo1.log_xt'
    READSIZE 1048576
    SKIP 6
    FIELDS TERMINATED BY "," LDRTRIM
    REJECT ROWS WITH ALL NULL FIELDS
    )
```

```
(
 "DEPTNO" CHAR(255)
 "TERMINATED BY ",",
 "DNAME" CHAR(255)
 "TERMINATED BY ",",
 "LOC" CHAR(255)
 TERMINATED BY ",",
 )
)
```

这些访问参数展示了如何设置外部表，使其处理文件的方式与 SQLLDR 几乎完全相同：

- RECORDS: 默认情况下，记录由换行符终止，这与 SQLLDR 相同。
- BADFILE: 在我们刚刚创建的目录中设置了一个坏文件（用于记录处理失败的记录的文件）。
- LOGFILE: 在当前工作目录中设置了一个等效于 SQLLDR 日志文件的日志文件。
- READSIZE: 这是 Oracle 用于读取输入数据文件的默认缓冲区。在此示例中为 1MB。此内存来自专用服务器模式下的 PGA 和共享服务器模式下的 SGA，并用于为会话缓冲输入数据文件中的信息（请参阅第 4 章，我们在其中讨论了 PGA 和 SGA 内存）。如果您使用共享服务器，请牢记这一共享服务器事实：内存从 SGA 分配。
- SKIP 6: 这决定了输入文件中应跳过多少条记录。您可能会问，“为什么跳过 6？”嗯，在此示例中我们使用了 INFILE *；SKIP 6 用于跳过控制文件本身以访问嵌入的数据。如果我们不使用 INFILE *，则根本不会有 SKIP 子句。
- FIELDS TERMINATED BY: 这与我们在控制文件本身中使用的一样。但是，外部表添加了 LDTRIM，代表 LoaDek TRIM。这是一种修剪模式，模拟 SQLLDR 默认修剪数据的方式。其他选项包括 LRTRIM、LTRIM 和 RTRIM（用于左/右修剪空白）；以及 NOTRIM 以保留所有前导/尾随空白。
- REJECT ROWS WITH ALL NULL FIELDS: 这会导致外部表将任何完全空白的行记录到坏文件中，并且不加载该行。
- 列定义本身: 这是关于预期输入数据值的元数据。它们在要加载的数据文件中都是字符串，长度可达 255 个字符（SQLLDR 的默认大小），并由 , 终止，可选地用引号括起来。

注意：有关使用外部表时可用的所有选项的完整列表，请参阅 Oracle Utilities Guide。此参考指南包含专门介绍外部表的章节。Oracle SQL Language Reference Guide 提供了基本语法，但不包括 ACCESS PARAMETERS 部分的详细信息。

最后，我们来到外部表定义的 LOCATION 部分：

```
location
(
    'demo1.ctl'
)
) REJECT LIMIT UNLIMITED
```

这告诉 Oracle 要加载的文件名，在此示例中为 demo1.ctl，因为我们在原始控制文件中使用了 INFILE *。控制文件中的下一条语句是默认的 INSERT，可用于从外部表本身加载表：

# 用于加载内部表的 INSERT 语句：

```
INSERT /*+ append */ INTO DEPT
(
    DEPTNO,
    DNAME,
    LOC
)
SELECT
    "DEPTNO",
    "DNAME",
    "LOC"
FROM "SYS_SQLLDR_X_EXT_DEPT"
```

如果可能，这将执行直接路径加载的逻辑等效操作（假设 APPEND 提示可能被遵守；触发器或外键约束的存在可能会阻止直接路径操作的进行）。最后，在日志文件中，我们将看到可用于删除加载完成后 SQLLDR 让我们创建的对象的语句：

# 用于清理先前语句创建的对象的语句：

```
DROP TABLE "SYS_SQLLDR_X_EXT_DEPT"
DROP DIRECTORY SYS_SQLLDR_X_TMPDIR_00000
```

就这样。如果我们取该日志文件并在适当位置插入 / 以使其成为有效的 SQL*Plus 脚本，那么我们就应该准备就绪——或者不，这取决于现有的权限。例如，假设我登录的架构具有 CREATE ANY DIRECTORY 权限或对现有目录的 READ 和 WRITE 访问权限，我可能会观察到以下内容：

```
EODABORA12cR1> INSERT /*+ append */ INTO DEPT
2   (
3   DEPTNO,
4   DNAME,
5   LOC
6   )
7   SELECT
8   "DEPTNO",
9   "DNAME",
10  "LOC"
11 FROM "SYS_SQLLDR_X_EXT_DEPT"
12 /
INSERT /*+ append */ INTO DEPT
*
ERROR at line 1:
ORA-29913: error in executing ODCIEXTTABLEOPEN callout
ORA-29400: data cartridge error
KUP-04063: unable to open log file demo1.log_xt
OS error Permission denied
ORA-06512: at "SYS.ORACLE_LOADER", line 19
ORA-06512: at line 1
```

乍一看，这似乎不对。我以 KYTE 用户身份登录到操作系统，我登录的目录是 /home/kyte，并且我拥有该目录，因此我当然可以写入它（毕竟我在那里创建了 SQLLDR 日志文件）。发生了什么事？外部表代码在我的专用或共享服务器中的 Oracle 服务器软件中运行？试图读取输入数据文件的进程是 Oracle 软件所有者，而不是我的帐户。试图创建日志文件的进程是 Oracle 软件所有者，而不是我的帐户。显然，Oracle 没有写入我目录所需的权限，因此外部表的尝试访问失败。这是一个重要点。要读取表，数据库运行所在的帐户（Oracle 软件所有者）必须能够

- 读取我们指向的文件。在 UNIX/Linux 中，这意味着 Oracle 软件所有者必须对通往文件的所有目录路径具有读取和执行权限。在 Windows 中，Oracle 软件所有者必须能够读取该文件。
- 写入将写入日志文件的目录（或完全绕过日志文件生成；但这通常不推荐）。事实上，如果日志文件已存在，Oracle 软件所有者必须能够写入现有文件。
- 写入我们指定的任何坏文件，就像日志文件一样。

回到示例，以下命令授予 Oracle 写入我目录的能力：

```
EODA@ORA12CR1> host chmod a+rw .
```

> 注意 此命令实际上授予所有人写入我们目录的权限！这只是一个演示；通常，我们会使用一个特殊目录——也许由 Oracle 软件所有者本身拥有——来执行此操作。
