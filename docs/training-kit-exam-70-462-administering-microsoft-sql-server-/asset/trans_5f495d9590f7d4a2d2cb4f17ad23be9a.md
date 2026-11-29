

## 建议做法

为了帮助您成功掌握本章中介绍的考试目标，请完成以下任务。

### 配置实例

在完成以下练习中的每个任务之前，列出您完成该任务所需的步骤。完成任务后，评估您预测必要步骤的准确性。

- **练习 1** 在 SQL-B 上的 ALTERNATE 实例上配置适当的系统数据库，以便该实例上新创建的数据库将使用简单恢复模型。

- **练习 2** 在 SQL-A 和 SQL-B 服务器上配置 ALTERNATE 实例，使其使用最小服务器内存 512 MB。

### 安装和管理多个实例

在完成以下练习中的每个任务之前，列出您完成该任务所需的步骤。完成任务后，评估您预测必要步骤的准确性。

- **练习 1** 向 SQL-A、SQL-B 和 SQL-CORE 添加名为 DEVELOPMENT 的其他数据库引擎实例。

- **练习 2** 在 SQL-B 上安装 WSRM。为服务器上安装的每个实例配置三个进程匹配条件。创建但不要应用自定义资源分配策略，该策略将 30% 的处理器资源分配给代表数据库引擎实例的三个进程匹配条件中的每一个。

## 答案

本节包含本章课程复习问题的答案和案例场景的解决方案。

### 课程 1

- 1. 正确答案：A

- A. 正确：ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = AUTO 语句将配置实例以使用所有可用处理器。

- B. 错误：ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 2,3 语句将配置实例以使用处理器 2 和 3，而不是所有可用处理器。

- C. 错误：ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 0,1 语句将配置实例以使用处理器 0 和 1，而不是所有可用处理器。

- D. 错误：ALTER SERVER CONFIGURATION SET PROCESS AFFINITY CPU = 0,4 语句将配置实例以使用处理器 0 和 4，而不是所有可用处理器。

- 2. 正确答案：A 和 D

- A. 正确：您需要执行以下语句：
```
RECONFIGURE;
GO
```
以使用新的最大服务器内存设置重新配置实例。

- B. 错误：您不应执行以下语句：
```
EXEC sys.sp_configure 'min server memory', 1024;
GO
```
此语句配置的是最小而非最大实例内存。

- C. 错误：您不应执行以下语句：
```
EXEC sys.sp_configure 'min server memory', 4096;
GO
```
此语句配置的是最小而非最大实例内存。

- D. 正确：您需要执行以下语句：
```
EXEC sys.sp_configure 'max server memory', 4096;
GO
```
此语句正确配置了最大实例内存。

- 3. 正确答案：D

- A. 错误：最小服务器内存允许您指定分配给实例的最小内存量。

- B. 正确：最大服务器内存允许您指定分配给实例的最大内存量。

- C. 错误：处理器相关性允许您将实例 CPU 流量绑定到特定进程，但不能绑定到磁盘 I/O 活动。

- D. 正确：I/O 相关性允许您将磁盘输入/输出操作绑定到特定处理器。

- 4. 正确答案：B

- A. 错误：master 系统数据库记录所有系统级信息。

- B. 正确：model 系统数据库用作所有新创建数据库的模板。

- C. 错误：msdb 系统数据库由 SQL Server Agent 用于计划警报和作业。

- D. 错误：tempdb 系统数据库保存临时对象和中间结果集。

- 5. 正确答案：A

- A. 正确：您使用 sp_configure 在 SQL 实例上启用数据库邮件。

- B. 错误：使用 sp_rename 存储过程更改当前数据库中用户创建对象的名称。

- C. 错误：使用 sp_monitor 存储过程显示有关 SQL Server 的统计信息。

- D. 错误：使用 sp_depends 存储过程显示有关数据库对象依赖项的信息。

### 课程 2

- 1. 正确答案：B

- A. 错误：您必须从 msdb 系统数据库而不是 master 系统数据库运行 sp_cycle_agent_errorlog 存储过程。

- B. 正确：您必须从 msdb 系统数据库运行 sp_cycle_agent_errorlog 存储过程以轮换 SQL Server Agent 错误日志文件。

- C. 错误：您必须从 msdb 系统数据库而不是 model 系统数据库运行 sp_cycle_agent_errorlog 存储过程。

- D. 错误：您必须从 msdb 系统数据库而不是 tempdb 系统数据库运行 sp_cycle_agent_errorlog 存储过程。

- 2. 正确答案：A

- A. 正确：资源调控器允许您根据会话请求属性的特征将会话请求分配到不同资源。

- B. 错误：WSRM 允许您将不同资源分配给不同实例，但不允许您根据会话请求分配不同资源。

- C. 错误：处理器相关性允许您配置实例以使用特定处理器，但不允许您根据会话请求属性区分资源。

- D. 错误：I/O 相关性允许您配置磁盘 I/O 以使用特定处理器进行，但不允许您根据会话请求属性区分资源。

- 3. 正确答案：C

- A. 错误：您可以在运行 Windows Server 2008 R2 Enterprise 的非群集服务器上部署最多 50 个 SQL Server 2012 数据库引擎实例。10 个实例少于 50 个。

- B. 错误：您可以在运行 Windows Server 2008 R2 Enterprise 的非群集服务器上部署最多 50 个 SQL Server 2012 数据库引擎实例。部署到群集主机时适用 25 个实例的限制。非群集环境中的 25 个实例少于 50 个。

- C. 正确：您可以在运行 Windows Server 2008 R2 Enterprise 的非群集服务器上部署最多 50 个 SQL Server 2012 数据库引擎实例。

- D. 错误：您可以在运行 Windows Server 2008 R2 Enterprise 的非群集服务器上部署最多 50 个 SQL Server 2012 数据库引擎实例。100 个实例超过了此值。

- 4. 正确答案：B

- A. 错误：分配给第三个池的最大资源值为 100%；分配给其他池的最小资源值之和为 50%。30% 小于此值。

- B. 正确：分配给第三个池的最大资源值为 100%；分配给其他池的最小资源值之和为 50%。

- C. 错误：分配给第三个池的最大资源值为 100%；分配给其他池的最小资源值之和为 50%。您不能向此池分配 70%。

- D. 错误：分配给第三个池的最大资源值为 100%；分配给其他池的最小资源值之和为 50%。您不能向此池分配 100%。

- 5. 正确答案：B

- A. 错误：您只能使用资源调控器在实例内部分配资源。您不能使用它跨实例分配资源。

- B. 正确：您可以使用 WSRM 将处理器资源分配给不同实例。

- C. 错误：虽然您可以使用处理器相关性分配资源，但使用处理器只能以总 CPU 带宽的 25% 为单位将资源分配给实例。这不符合问题要求；因此，您应使用 WSRM。

- D. 错误：I/O 相关性允许您将专用处理器分配给磁盘 I/O。您不能使用此功能在实例之间分配 CPU 带宽。

### 案例场景 1

- 1. 连接到 SQL Server Management Studio 中的 Instance-A 时，使用以下 Transact-SQL 代码将实例配置为使用最小服务器内存 512 MB 和最大服务器内存 8192 MB。

```
EXEC sys.sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
EXEC sys.sp_configure 'min server memory', 512;
GO
EXEC sys.sp_configure 'max server memory', 8192;
GO
RECONFIGURE;
GO
```

- 2. 连接到 SQL Server Management Studio 中的 Instance-A 时，使用以下 Transact-SQL 代码为 CPU 0 和 1 配置处理器相关性。

```
ALTER SERVER CONFIGURATION SET PROCESSOR AFFINITY CPU = 0,1
```

- 3. 连接到 SQL Server Management Studio 中的 Instance-A 时，使用以下 Transact-SQL 代码将默认填充因子设置为 95%。

```
sp_configure 'show advanced options', 1;
GO
RECONFIGURE;
GO
sp_configure 'fill factor', 95;
GO
RECONFIGURE;
GO
```

