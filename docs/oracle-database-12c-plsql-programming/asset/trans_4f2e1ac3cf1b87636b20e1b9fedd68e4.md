

值得注意的是，在许多情况下，你会发现此参数文件的全部内容类似于

```
IFILE = /some/path/to/somewhere/init.ora
```

IFILE 指令的工作方式类似于 C 语言中的 #include 文件。它将指定文件的内容包含到当前文件中。在这里，此指令从非默认位置包含一个 init.ora 文件。

应当注意的是，参数文件不必位于任何特定位置。启动实例时，可以在启动命令中使用 pfile=filename 选项。当你想要在数据库上尝试不同的 init.ora 参数以查看不同设置的效果时，这非常有用。

旧式参数文件可以使用任何文本编辑器进行维护。例如，在 UNIX/Linux 上，我会使用 vi；在众多 Windows 操作系统版本上，我会使用 Notepad；在大型机上，我或许会使用 Xedit。重要的是，你要对编辑和维护此文件负全部责任。Oracle 数据库本身没有可用于维护 init.ora 文件中值的命令。例如，当你使用 init.ora 参数文件时，发出 ALTER SYSTEM 命令来更改 SGA 组件的大小，不会在该文件中体现为永久更改。如果你希望该更改成为永久更改——换句话说，如果你希望它成为数据库后续重启的默认设置——那么由你来确保所有可能用于启动此数据库的 init.ora 参数文件都已手动更新。

最值得注意的一点是，旧式参数文件不一定位于数据库服务器上。引入参数文件（我们稍后将讨论）的原因之一，就是为了解决这一情况。旧式参数文件必须存在于尝试启动数据库的客户端机器上，这意味着，如果你运行的是 UNIX/Linux 服务器，但通过网络从 Windows 桌面机器使用 SQL*Plus 进行管理，那么参数文件必须存在于你的 Windows 桌面机器上。

我仍然记得我是如何痛苦地发现参数文件并不存储在服务器上的。这要追溯到多年前，当时引入了一款名为 SQL*DBA 的全新（现已退役）工具。该工具允许我们执行远程操作，具体来说，就是远程管理操作。从我的服务器（当时运行的是 SunOS），我能够远程连接到大型机数据库服务器。我也能够发出 shutdown 命令。然而，正是在那一刻，我意识到自己陷入了困境——当我尝试启动实例时，SQL*DBA 会抱怨找不到参数文件。我了解到，这些参数文件——即 init.ora 纯文本文件——位于客户端机器上；它们必须存在于客户端机器上，而不是服务器上。SQL*DBA 正在我的本地系统上查找参数文件以启动大型机数据库。不仅我没有这样的文件，我甚至不知道往里面放什么才能让系统重新启动。我不知道 db_name 或控制文件的位置（即使只是弄清楚大型机文件的正确命名规范也有点勉强），而且我甚至没有权限登录到大型机系统本身。从那以后，我再也没有犯过同样的错误；这是一个痛苦的教训。

当 DBA 意识到 init.ora 参数文件必须位于启动数据库的客户端机器上时，这导致了这类文件的大量增多。每个 DBA 都希望从自己的桌面运行管理工具，因此每个 DBA 都需要在自己的桌面机器上保存一份参数文件的副本。Oracle Enterprise Manager (OEM) 等工具会再添加一个参数文件。这些工具试图将企业中所有数据库的管理集中到一台机器上，有时称为管理服务器。这台单机将运行所有 DBA 用于启动、关闭、备份以及以其他方式管理数据库的软件。这听起来像是一个完美的解决方案：将所有参数文件集中在一个位置，并使用 GUI 工具执行所有操作。但现实是，在执行某些管理任务时，直接在数据库服务器机器上的 SQL*Plus 中发出管理启动命令往往更加方便，因此我们最终又出现了多个参数文件：一个在管理服务器上，一个在数据库服务器上。这些参数文件随后就会彼此不同步，人们会纳为什么上个月做的参数更改可能会“消失”，然后以看似随机的方式重新出现。

登场的是服务器参数文件 (SPFILE)，它现在可以成为数据库的单一事实来源。

## 服务器参数文件 (SPFILES)

SPFILES 代表了 Oracle 访问和维护实例参数设置方式的根本性变化。SPFILE 消除了与旧式参数文件相关的两个严重问题：

- 它停止了参数文件的大量增多。SPFILE 始终存储在数据库服务器上；SPFILE 必须存在于服务器机器本身，不能位于客户端机器上。这使得在参数设置方面拥有单一“事实”来源变得切实可行。

- 它消除了（事实上，它取消了）使用文本编辑器在数据库外手动维护参数文件的需求（以及能力）。ALTER SYSTEM 命令允许你将值直接写入 SPFILE。管理员不再需要手动查找和维护所有参数文件。

此文件的默认命名约定为

```
$ORACLE_HOME/dbs/spfile$ORACLE_SID.ora (UNIX/Linux environment variable)
%ORACLE_HOME%\database\spfile%ORACLE_SID%.ora (Windows environment variable)
```

我强烈建议使用默认位置，否则就违背了 SPFILES 所代表的简单性。当 SPFILE 位于默认位置时，一切或多或少都已为你完成。将 SPFILE 移动到非默认位置意味着你必须告诉 Oracle 在哪里找到 SPFILE，这会导致旧式参数文件的原始问题再次出现！

## 转换为 SPFILEs

假设你有一个正在使用旧式参数文件的数据库。转移到 SPFILE 非常简单——你使用 CREATE SPFILE 命令。

> 注意 你也可以使用“反向”命令从 SPFILE 创建参数文件 (PFILE)。我将稍后解释你可能想要这样做的原因。

因此，假设你有一个 init.ora 参数文件，并且该 init.ora 参数文件位于服务器的默认位置，你只需发出 CREATE SPFILE 命令并重启服务器实例：

```
EODA@ORA12C1> show parameter spfile;
NAME TYPE VALUE
------------------------------------ ----------- ------------------------------
spfile string
EODA@ORA12C1> create spfile from pfile;
*
ERROR at line 1:
ORA-01031: insufficient privileges
```

嗯，那个 SHOW PARAMETER 命令显示我们没有创建 SPFILE：值为空。我们的权限不足以创建 SPFILE，尽管我以 DBA 身份登录。创建 SPFILE 被视为非常特权的操作，只有在使用允许启动和关闭数据库的凭据连接时才能执行。那么让我们这样做：

```
EODA@ORA12C1> connect / as sysoper;
Connected.
```

```
PUBLIC@ORA12C1> create spfile from pfile;
File created.
```

```
PUBLIC@ORA12C1> startup force;
ORACLE instance started.
Database mounted.
Database opened.
```

我使用了能执行该操作的最低权限账户，即使用 SYSOPER 管理员权限的账户（我的账户）。SYSOPER 被允许管理参数文件、启动和停止数据库，但不能做太多其他事情，这就是为什么 startup 命令的输出看起来不同——没有 SGA 报告，内存设置不可见，事实上：

```
PUBLIC@ORA12C1> show parameter spfile;
ORA-00942: table or view does not exist
```

虽然 SYSOPER 权限可以启动和停止数据库，但它无法访问 V$ 视图等等。它能做的事情非常有限。我们可以通过使用足够特权的账户连接来验证我们是否正在使用 SPFILE：

```
EODA@ORA12C1> show parameter spfile;
```

| 名称 | 类型 | 值 |
| --- | --- | --- |
| spfile | string | /home/oracle12c1/app/oracle12c1/product/12.1.0/dbhome_1/dbs/spfileora12c1.ora |

总结一下，我们在这里使用了 SHOW PARAMETER 命令来显示，最初我们没有使用 SPFILE，但在创建一个并重启实例后，我们正在使用一个，并且它具有默认名称。

注意 在集群环境中，使用 Oracle RAC 时，所有实例共享同一个 SPFILE，因此从 PFILE 转换为 SPFILE 的过程应以受控方式进行。单个 SPFILE 可以包含所有参数设置，甚至包括实例特定的设置，但你必须按照以下格式将所有必要的参数文件合并到一个 PFILE 中。

在集群环境中，为了从单独的 PFILE 转换为所有实例共享的 SPFILE，你需要将单独的 PFILE 合并到一个类似于以下内容的单一文件中：

```
*.cluster_database_instances=2
*.cluster_database=TRUE
*.cluster_interconnects='10.10.10.0'
```

