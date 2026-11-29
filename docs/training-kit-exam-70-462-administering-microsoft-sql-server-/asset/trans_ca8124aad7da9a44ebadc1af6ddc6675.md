

![](img/05f0b38c2e0ae151aa45ed17b07ef887_119_0.png)

图 2-19 存储的错误日志

sysadmin 固定服务器角色的成员能够通过运行 sp_cycle_errorlog 存储过程来触发错误日志循环。例如，您可以在不重新启动数据库引擎实例的情况下，通过运行以下 Transact-SQL 代码来强制错误日志循环：

```
EXEC sp_cycle_errorlog;
GO
```

存在类似的存储过程，可让您循环 SQL Server Agent 错误日志文件。您必须从 msdb 数据库运行 sp_cycle_agent_errorlog 存储过程。您可以通过使用以下 Transact-SQL 代码来完成此操作：

```
USE msdb;
GO
EXEC dbo.sp_cycle_agent_errorlog;
GO
```

更多信息 SP_CYCLE_ERRORLOG
您可以在 http://msdn.microsoft.com/en-us/library/ms188512(v=SQL.110).aspx 上了解有关 sp_cycle_errorlog 的更多信息。

## 实践 部署和配置其他 SQL Server 2012 实例

在本实践中，应用您关于部署实例所学的知识。

## 练习 1 在计算机 SQL-A、SQL-B 和 SQL-CORE 上部署其他实例

在本练习中，您将在计算机 SQL-A、SQL-B 和 SQL-CORE 上安装 SQL Server 数据库引擎的其他实例。要完成本练习，请执行以下步骤：

- 1. 使用 Kim_Akers 用户帐户登录到计算机 SQL-A。
- 2. 使用 SQL Server 安装中心安装名为 ALTERNATE 的新数据库引擎实例，使用默认设置。
- 3. 使用 Kim_Akers 用户帐户登录到计算机 SQL-B。
- 4. 从提升的命令提示符处，安装名为 ALTERNATE 的新数据库引擎实例，使用默认设置。
- 5. 使用 Kim_Akers 用户帐户登录到计算机 SQL-CORE。
- 6. 从命令提示符处，安装名为 ALTERNATE 的新数据库引擎实例，使用默认设置。
- 7. 登录到服务器 DC。编辑 SQL-POLICY GPO。在计算机配置\Windows 设置\安全设置节点的带高级安全性的 Windows 防火墙节点中创建入站规则。此入站规则应具有以下属性：
  - 程序规则
  - 程序路径：C:\Program Files\Microsoft SQL Server\MSSQL11.ALTERNATE\MSSQL\Binn\sqlservr.exe
  - 允许连接
  - 域、专用和公共配置文件
  - 名称：SQL-AlternateManagement-Inbound
- 8. 右键单击 SQL-AlternateManagement-Inbound 规则。在“范围”选项卡上，在“远程 IP 地址”部分，选择“这些 IP 地址”并输入 10.10.10.0/24 子网。

## 练习 2 资源调控器配置

在本练习中，您将在实例 SQL-A\Alternate 上配置资源调控器。要完成本练习，请执行以下步骤：

- 1. 登录到服务器 SQL-A 并使用 SQL Server Management Studio 连接到实例 ALTERNATE。
- 2. 在实例 ALTERNATE 上启用资源调控器。
- 3. 使用适当的 Transact-SQL 代码创建名为 poolAlpha 的资源池。将此池的最小 CPU 分配设置为 5%。
- 4. 使用适当的 Transact-SQL 代码创建与池 poolAlpha 关联的名为 workAlpha 的工作负载组。

## 练习 3 错误日志配置

在本练习中，您将重新配置 SQL Server 错误日志的属性，以便保留最后 20 个错误日志，然后循环日志。要完成本练习，请执行以下步骤：

- 1. 使用 SQL Server Management Studio 连接到 SQL-A\ALTERNATE 实例。
- 2. 配置 SQL Server 错误日志，以便在循环前保留 20 个错误日志文件。
- 3. 使用 Transact-SQL 循环 SQL Server 错误日志。

## 课程摘要

- SQL Server 2012 在单个主机上支持最多 50 个实例，在故障转移群集上支持最多 25 个实例。
- 必须同时更新与 SQL Server 2012 实例关联的所有功能。
- 共享功能必须更新到最新更新。
- 使用 /InstanceName 参数运行软件更新以更新特定实例；使用 /AllInstances 参数运行更新以更新所有实例。
- 资源调控器使您能够管理数据库引擎实例内的处理和内存资源。
- 您不能使用资源调控器来管理 Analysis Services、Integration Services 或 Reporting Services。
- 资源池托管工作负载组。分类器将特定会话分配给工作负载组。
- 您通过为处理器和内存资源指定最小值或最大值来向资源池分配资源。
- Windows 系统资源管理器使您能够跨实例管理和分配处理器和内存资源。
- 您可以使用 sp_cycle_errorlog 存储过程来循环 SQL Server 错误日志。
- 您可以使用来自 msdb 系统数据库的 sp_cycle_agent_errorlog 来循环 SQL Server Agent 错误日志。

## 课程复习

回答以下问题以测试您对本课信息的了解。您可以在本章末尾的“答案”部分找到这些问题的答案以及解释每个答案选项正确或不正确的原因。

- 1. 您想要循环 SQL Server Agent 错误日志。为了实现此目标，必须从以下哪个系统数据库运行 sp_cycle_agent_errorlog 存储过程？

- A. master
- B. msdb
- C. model
- D. tempdb

2. 应启用和配置哪个功能，以便针对特定实例的会话请求可以根据会话请求属性分配不同的处理器资源？

- A. 资源调控器
- B. Windows 系统资源管理器
- C. 处理器亲和性
- D. I/O 亲和性

3. 在运行 Windows Server 2008 R2 企业版的非群集服务器上，最多可以部署多少个 SQL Server 2012 企业版数据库引擎实例？

- A. 10
- B. 25
- C. 50
- D. 100

4. 您已配置带有三个资源池的资源调控器。您已将第一个资源池分配了 20% 的最小 CPU 和内存值。您已将第二个资源池分配了 30% 的最小 CPU 和内存值。您想要向第三个资源池分配最大 CPU 和内存值。您可以向此资源池分配的最大 CPU 和内存值是多少？

- A. 30%
- B. 50%
- C. 70%
- D. 100%

5. 一台带有四个处理器的服务器上安装了三个 SQL Server 2012 数据库引擎实例。应配置哪个功能，以便将主机服务器 60% 的处理器资源分配给第一个实例，20% 分配给第二个实例，15% 分配给第三个实例？

- A. 资源调控器
- B. Windows 系统资源管理器
- C. 处理器亲和性
- D. I/O 亲和性

## 案例场景

在以下案例场景中，应用您关于规划服务器安装和升级所学的知识。您可以在本章末尾的“答案”部分找到这些问题的答案。

## 案例场景 1：实例配置

您正在准备一台运行 Windows Server 2008 R2 的服务器，其上已安装三个 SQL 2012 数据库引擎实例。这些实例是默认实例、Instance-A 和 Instance-B。主机服务器有 32 GB 的 RAM。主机服务器有八个处理器核心。

您希望确保 Instance-A 按以下方式配置：

- 最小服务器内存：512 MB
- 最大服务器内存：8,192 MB
- CPU 0 和 1 的亲和性
- 默认填充因子为 95%

考虑到这些信息，请回答以下问题：

- 1. 当在 SQL Server Management Studio 中连接到 Instance-A 时，应使用什么 Transact-SQL 代码来配置最小和最大内存设置？
- 2. 当在 SQL Server Management Studio 中连接到 Instance-A 时，应使用什么 Transact-SQL 代码来配置适当的处理器亲和性？
- 3. 当在 SQL Server Management Studio 中连接到 Instance-A 时，应使用什么 Transact-SQL 代码来配置适当的填充因子？

## 案例场景 2：其他实例和错误日志循环

您正在更新一台托管 SQL Server 2012 实例的远程分支办公室计算机。您想要向服务器添加一个新实例并将其命名为 MELBOURNE。您还想要手动循环 SQL Server 错误日志和 SQL Server Agent 错误日志。考虑到这一点，请回答以下问题：

- 1. 如果您想要将帐户 ADATUM\sam_abolrous 配置为 SQL Server 管理员，将使用哪个命令行命令来添加新实例？
- 2. 应使用哪个 Transact-SQL 语句来循环 SQL Server Agent 错误日志？
- 3. 应使用哪个 Transact-SQL 语句来循环 SQL Server 错误日志？

