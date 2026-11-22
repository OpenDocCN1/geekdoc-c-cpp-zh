
Microsoft Windows 系统属性对话框中的变量。您可以在 Oracle Database 2 Day DBA 12c Release 手册中找到设置环境变量的说明。

提示 若要在 Microsoft Windows 7 中设置环境变量，请打开控制面板，启动系统图标（经典视图下），单击高级系统设置以显示高级选项卡的系统属性对话框，然后单击环境变量按钮。

示例 listener.ora 文件是一个配置文件。安装 Oracle Database 12c 后，会存在 listener.ora 文件。您会发现 listener.ora 文件包含 Oracle 产品主目录、服务器主机名和端口号，如以下示例所示。这些值是关键信息，可使监听器找到 Oracle 数据库安装。这些数据组件镜像了使 Apache 能够将 HTTP 请求转交给相应服务的配置指令。Unix 或 Linux 操作系统版本与 Microsoft Windows 操作系统版本之间的唯一区别在于 Oracle 产品主目录的路径语句不同，以及主机名的大小写敏感性或不敏感性。Unix 或 Linux 系统的主机名为小写，Microsoft Windows 系统的主机名为大写。

listener.ora 文件使用粗体文本突出显示通用组件，例如主机名、port_number、oracle_product_home_directory 和监听器名称。通用名称允许您提供特定值。唯一的例外是监听器名称，其默认值为 LISTENER。

```
-- An example of a default listener.ora file.
LISTENER =
(DESCRIPTION_LIST =
(DESCRIPTION =
(ADDRESS = (PROTOCOL = IPC)(KEY = EXTPROC1))
(ADDRESS = (PROTOCOL = TCP)(HOST = hostname)(PORT = port_number))
)
)
SID_LIST_LISTENER =
(SID_LIST =
(SID_DESC =
(SID_NAME = PLSExtProc)
(ORACLE_HOME = oracle_product_home_directory)
(PROGRAM = extproc)
)
)
```

listener.ora 有两个关键寻址组件。第一个是实际监听器名称，默认情况下不太重要，因为它是大写字符串 LISTENER。除非您向任何 lsnrctl 命令提供覆盖的监听器名称，否则会隐式假定默认监听器名称。当您使用非默认名称作为实际监听器名称时，必须显式提供监听器名称。

监听器名称还会附加到 SID_LIST_ 描述符，该描述符为外部过程和 Oracle 异构服务器注册静态映射。Oracle Database 12c 使用一个外部过程配置——PLSExtProc。Oracle 建议为 IPC 和 TCP 流量使用独立的监听器，但在标准监听器配置文件中，它们共享一个监听器。除非更改监听器文件，否则您会遇到 ORA-28595 错误，因为用户定义的共享库（在 Windows 中称为动态链接库）必须通过 IPC 通道进行通信。

DEFAULT_SERVICE_LISTENER 参数在 listener.ora 文件中设置为 orcl。ORCL 也是当前数据库实例的全局名称。当 spfile.ora 或 pfile.ora 文件中未指定时，SERVICE_NAME 参数默认为全局数据库名称。任何 Oracle 数据库的服务名都是数据库名称与数据库域连接而成。Oracle Database 12c 将默认数据库名定义为 ORCL，且不分配数据库域。您可以以 sysdba 角色连接为 sys 用户，格式化返回值，并运行以下查询来查找此信息：

```
COL name FORMAT A30
COL value FORMAT A30
```

```
SELECT       name
             , value
FROM         v$parameter
WHERE        name LIKE '%name'
             OR name LIKE '%domain';
```

| 名称 | 值 |
| :--- | :--- |
| db_domain | |
| instance_name | orcl |
| db_name | orcl |
| db_unique_name | orcl |

Net8 旨在支持客户端负载平衡和连接时故障切换。SERVICE_NAME 参数替换了以前启用这些功能的 SID 参数。tnsnames.ora 文件是一个映射文件，使客户端请求能够找到 Oracle 监听器。tnsnames.ora 文件包含一个网络别名，该别名映射到 Oracle SERVICE_NAME 和连接配置，以便访问外部过程。主机名和 port_number 使网络别名 orcl 能够找到 Oracle 监听器。自然，这里假设您的主机名通过 DNS 解析或本地主机文件映射到物理 IP 地址。

提示 当您无法通过 DNS 解析到服务器时，可以将主机名和 IP 地址添加到本地主机文件中。/etc/hosts 文件是 Linux 主机文件，而 C:\\WINDOWS\\system32\\drivers\\etc\\hosts 文件是 Microsoft Windows 主机文件。

以下是 tnsnames.ora 文件的示例：

```
-- An example of a default tnsnames.ora file.
ORCL =
  (DESCRIPTION =
    (ADDRESS = (PROTOCOL = TCP)(HOST = hostname)(PORT = port_number))
```

```
(CONNECT_DATA =
  (SERVER = DEDICATED)
  (SERVICE_NAME = ORCL)
)
```

```
EXTPROC_CONNECTION_DATA =
  (DESCRIPTION =
    (ADDRESS_LIST =
      (ADDRESS = (PROTOCOL = IPC) (KEY = EXTPROC1521))
    )
    (CONNECT_DATA =
      (SID = PLSExtProc)
      (PRESENTATION = RO)
    )
  )
```

当将 PROTOCOL 从 TCP 更改为 IPC 时，HOST 和 PORT 值将被 KEY 值替换。这些配置文件中的某些字符串区分大小写，例如 listener.ora 文件中的 PROGRAM 值和 tnsnames.ora 文件中的 KEY 值。这些值在文件之间必须完全匹配，否则在访问外部过程时会收到 ORA-28576 错误。

这些文件支持 lsnrctl 实用程序，无论平台如何。lsnrctl 实用程序可让您启动、停止和查询监听器进程状态。如前所述，在启动和停止数据库实例时，您需要在 Linux 环境中以 oracle 用户身份，在 Microsoft Windows 环境中以 Administrator 用户身份操作。

默认安装在系统启动时启动 Oracle 监听器，但在尝试将其关闭之前，您应检查它是否正在运行。您可以使用以下命令检查 Oracle 监听器的状态：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_647_0.png)

如前所述，该命令会隐式将 LISTENER 作为默认第二个参数。如果您更改了默认监听器名称，则在启动、停止或检查监听器状态时，需要显式提供监听器名称。在检查正在运行的 Oracle Database 12c 监听器状态时，Windows 系统上应显示以下内容（Unix 系统或 Windows 系统上只有细微差别）：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_647_1.png)

```
SNMP                                         OFF
Listener Parameter File  C:\app\oracledba\product\12.1.0\dbhome_1\network\...
Listener Log File    C:\app\oracledba\diag\tnslsnr\betawin\listener\alert\...
Listening Endpoints Summary...
(DESCRIPTION=(ADDRESS=(PROTOCOL=ipc)(PIPENAME=\\.\pipe\EXTPROC1521ipc)))
(DESCRIPTION=(ADDRESS=(PROTOCOL=tcp)(HOST=mclaughlin12c)(PORT=1521)))
(DESCRIPTION=(ADDRESS=(PROTOCOL=tcps)(HOST=mclaughlin12c)(PORT=5500)))
Services Summary...
Service "CLRExtProc" has 1 instance(s).
Instance "CLRExtProc", status UNKNOWN, has 1 handler(s) for this service...
Service "orcl" has 1 instance(s).
Instance "orcl", status READY, has 1 handler(s) for this service...
Service "orclXDB" has 1 instance(s).
Instance "orcl", status READY, has 1 handler(s) for this service...
Service "pdborcl" has 1 instance(s).
Instance "orcl", status READY, has 1 handler(s) for this service...
Service "video2mall" has 1 instance(s).
Instance "orcl", status READY, has 1 handler(s) for this service...
The command completed successfully
```

您可以使用以下命令停止服务：

```
lsnrctl stop
```

您可以使用以下命令重启服务：

```
lsnrctl start
```

停止并启动监听器后，您应检查是否可以从用户帐户向监听器建立网络连接。这与网络 ping 操作的概念非常相似，只不过您是在 ping Oracle Net8 连接层。您可以使用 tnsping 实用程序验证 Oracle Net8 连接，方法如下：

```
tnsping orcl
```

如果您未更改默认网络端口号，则应看到以下类型的返回消息，但使用真实主机名而非替换的主机名值：

```
C:\>tnsping orcl
```

```
TNS Ping Utility for 64-bit Windows: Version 12.1.0.0.2 on 05-MAY-2013
Copyright (c) 1997, 2012, Oracle.  All rights reserved.

Used parameter files:
C:\app\oracledba\product\12.1.0\dbhome_1\network\admin\sqlnet.ora


Used TNSNAMES adapter to resolve the alias
Attempting to contact (DESCRIPTION = (ADDRESS = (PROTOCOL = TCP)
(HOST = hostname) (PORT = 1521)) (CONNECT_DATA = (SERVER = DEDICATED)
(SERVICE_NAME = orcl)))
OK (30 msec)
```
