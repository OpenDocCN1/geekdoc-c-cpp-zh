

本节为您介绍了Oracle数据库架构的摘要，并指向了一些其他有用的参考资料。您还可以查看发布在http://otn.oracle.com上的白皮书和与管理相关的数据库架构说明，以获取更多信息。在接下来的章节中，您将学习如何启动和停止数据库和监听器，并学习如何访问SQL*Plus来运行SQL语句。

## Starting and Stopping the Oracle Database 12c Server
## 启动和停止Oracle Database 12c服务器

本节介绍如何启动和停止Oracle Database 12c服务器。命令行实用程序是sqlplus，在Unix、Linux和Microsoft Windows版本中工作方式相同。唯一的区别与数据库的帐户所有权相关。这种差异之所以存在，是因为Unix、Linux和Microsoft Windows中的文件系统和所有权模型的工作方式不同。

Oracle数据库管理系统可以支持多个数据库实例。每个实例是一个独立的CDB。此功能使得有必要为每个实例分配一个唯一的系统标识符（SID）。安装Oracle Database 12c服务器时，通用数据库SID值为orcl。无论平台如何，SID的分配都是相同的。

PDB是实例中实例的私有上下文。因此，PDB有自己的SID值。PDB的SID值是在您配置PDB时的PDB名称。与CDB的外部SID值不同，您不需要为PDB设置环境变量，因为PDB的解析由Oracle Database 12c数据库在内部管理。您通过Oracle监听器配置访问。

使用CREATE PLUGGABLE DATABASE语句配置videoDB PDB后，必须向Oracle的listener.ora文件添加SID_DESC定义，如下所示：

```
SID_LIST_LISTENER =
  (SID_LIST =
    (SID_DESC =
      (SID_NAME = CLRExtProc)
      (ORACLE_HOME = C:\app\oracle\product\12.1.0\dbhome_1)
      (PROGRAM = extproc)
      (ENVS = "EXTPROC_DLLS=ONLY:<oracle_home_dir>\bin\oraclr12.dll")
    )
  )
  (SID_DESC =
    (SID_NAME = VIDEODB)
    (ORACLE_HOME = <oracle_home>)
  )
)
```

SID_NAME被分配为PDB的数据库名称，ORACLE_HOME变量被分配为物理目录的完全限定路径。此配置对于为videoDB PDB提供sysdba角色访问权限是必要的。对listener.ora文件进行这些更改后，需要停止并启动监听器以使更改生效。您可以在本附录稍后的“启动和停止Oracle监听器”部分中阅读有关如何启动、停止和查询Oracle监听器状态的更多信息。

虽然向listener.ora文件添加SID_DESC定义可以提供对数据库的访问，但您还需要配置tnsnames.ora文件。tnsnames.ora文件就像指挥交通的警察一样，它将TNS别名映射到Oracle数据库SID值。以下video TNS别名通过端口映射到videodb PDB的访问：

```
VIDEO =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = localhost)(PORT = 1521))
    (CONNECT_DATA =
      (SERVER = DEDICATED)
      (SERVICE_NAME = videodb)
    )
  )
```

这些更改共同使您能够从命令行访问videodb PDB。它们对于启动和停止videodb PDB是必要的，该PDB可以独立于CDB停止。以下小节分别解释了如何在Unix/Linux和Microsoft Windows环境中启动和关闭Oracle Database 12c服务器。

## Unix or Linux Operations
## Unix或Linux操作

Oracle Database 12c在Unix或Linux系统上作为dba组中的oracle用户安装，并设置为开机启动。当系统启动后要关闭或启动数据库时，请使用替换用户su命令。su命令允许您成为另一个用户并继承该用户的环境变量。例如，以下命令允许您从权限较低的用户切换到oracle所有者：

```
su - oracle
```

通过向该帐户提供正确的密码，您将承担oracle的角色。然后，如何启动或停止数据库取决于您使用的Oracle Database 12c版本。作为Oracle Database 12c XE用户（在Release 2之后发布时），您可以键入以下内容，使用安装期间构建的脚本来启动、停止、重新启动、配置或检查数据库及所有相关服务的状态：

```
/etc/init.d/oracle-xe {start|stop|restart|configure|status}
```

或者，使用Oracle Database 12c SE或EE安装时，您可以使用sqlplus实用程序来启动、停止、重新启动、配置或查询数据库状态，或者启动Oracle监听器，然后使用Oracle Enterprise Manager (OEM) Database Control实用程序来启动、停止、重新启动或检查数据库状态。

您需要创建一个环境文件并将其加载到您的环境中。以下值是环境文件所需的最小值：

```
export set ORACLE_HOME=/mount_point/12.1.0/db_1
export set PATH=$PATH:$ORACLE_HOME/bin:.
export set ORACLE_SID=videodb
export set LD_LIBRARY_PATH=/usr/lib/openwin/lib:$ORACLE_HOME/lib
```

假设您与环境文件位于同一目录中，您可以在Bash或Korn shell中按以下方式加载环境：

```
./12c.env
```

## Starting Oracle Enterprise Manager
## 启动Oracle Enterprise Manager

如果控制台提示找不到emctl程序，很可能是因为它不在您的路径语句中。您可以使用which实用程序来确定可执行文件是否在当前路径中：

```
which -a emctl
```

-a选项按其在$PATH环境变量中的优先顺序返回所有emctl程序的列表。您可以通过添加找到可执行文件的所需目录路径来修复$PATH环境变量。在环境文件中修复$PATH环境变量后，请再次加载环境文件。

然后，您可以按以下方式启动Oracle Enterprise Manager Database Control实用程序：

```
# emctl start dbconsole
```

您还可以发出sqlplus命令以特权用户sys身份连接到Oracle Database 12c实例，使用用于启动和停止数据库的专用角色。连接到sysdba角色的命令是

```
sqlplus ' / as sysdba'
```

**注意** 只有当您是Oracle数据库的所有者时，才能直接连接到Oracle数据库。这种连接是shell进程与数据库之间的直接连接，这意味着通信不通过Net8和Oracle监听器路由，并且不需要监听器运行。

连接到SQL>提示符后，您需要提供Oracle超级用户密码。身份验证通过后，您将以名为sysdba的专用角色成为sys用户。sysdba角色用于启动和停止数据库实例以及执行其他管理任务。您可以通过发出以下SQL*Plus命令来查看当前的Oracle用户名：

```
SQL> show user
USER is "SYS"
```

假设数据库已启动，您可以使用以下命令查看当前SGA值：

```
SQL> show sga
```

| 系统全局区总大小 | 1233514976 字节 |
| 固定大小 | 1297104 字节 |
| 可变大小 | 935765296 字节 |
| 数据库缓冲区 | 285212672 字节 |
| 重做缓冲区 | 11259904 字节 |

您可以在shutdown命令后选择abort、immediate、transactional或normal来关闭数据库。只有abort方法无法保证事务完整性，这意味着重新启动数据库时需要进行数据库恢复。其他三种关闭方法在重新启动数据库时不需要恢复。可选参数执行以下类型的关闭操作：

- Shutdown normal 停止对数据库的任何新连接，并等待所有已连接的用户断开连接；然后，Oracle实例将重做缓冲区中的已完成数据库事务写入数据文件并将其标记为已关闭，终止后台进程，关闭数据库，并卸载数据库。

- Shutdown transactional 停止对数据库的任何新连接，并在当前事务完成后立即断开用户连接；当所有事务完成时，Oracle实例将数据库和重做缓冲区写入数据文件并将其标记为已关闭，终止后台进程，关闭数据库，并卸载数据库。

- Shutdown immediate 停止所有当前SQL语句，回滚所有活动事务，并立即将用户从数据库断开连接；然后，Oracle实例将数据库和重做缓冲区写入数据文件并将其标记为已关闭，终止后台进程，关闭数据库，并卸载数据库。

- Shutdown abort 停止所有当前SQL语句并立即关闭，而不将数据库和重做缓冲区写入数据文件；Oracle实例不回滚未提交的事务，但会在不关闭物理文件和数据库的情况下终止运行中的进程，并使数据库保持装载状态，重新启动时需要恢复。

以下示例说明在数据库实例上使用shutdown immediate语句：

```
SQL> shutdown immediate
Database closed.
Database dismounted.
ORACLE instance shut down.
```

当您想要启动数据库时，有三个选项。您可以使用startup命令以及nomount、mount或open（默认）选项来启动数据库。可选参数执行以下类型的启动操作：

- Startup nomount 通过读取$ORACLE_HOME/dbs目录中的参数文件来启动实例。该文件可以命名为spfile.ora或pfile.ora。前者无法在文本编辑器中读取，但它是从Oracle 9i Database开始的默认参数文件选项。您可以从打开的数据库以sysdba角色的sys用户身份使用SQL创建可编辑的pfile.ora文件。此启动选项启动后台进程，分配SGA共享内存段，并打开alertSID.log和跟踪文件。SID是Oracle数据库实例的名称。该值存储在数据目录和控制文件中。仅在创建新数据库或在备份和恢复操作期间重建控制文件时才应执行此类启动。

- Startup mount 执行nomount过程所做的一切，然后继续通过查找、打开和读取控制文件和参数文件来确定数据文件和联机重做日志文件的状态，但它不执行任何检查来验证存在性

