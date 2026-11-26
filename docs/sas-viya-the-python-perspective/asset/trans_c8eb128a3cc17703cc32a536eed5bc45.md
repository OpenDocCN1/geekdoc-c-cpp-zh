

maxtablemem : int64, 可选
指定用于为表分配的最大物理内存量（以字节为单位）。达到此阈值后，服务器将使用临时文件和操作系统设施进行内存管理。
默认值：16777216

metrics : boolean, 可选
设置为 True 时，将显示操作指标。
默认值：False

... 已截断 ...

有用于设置会话区域设置、排序顺序、超时、内存限制等的选项。metrics 选项简单易演示。
让我们使用 getsessopt 获取其当前值：

```
In [99]: out = conn.getsessopt('metrics')
```

```
In [100]: out
Out[100]:
[metrics]

0
```

+ Elapsed: 0.000365s, mem: 0.0626mb

输出是我们常用的 CASResults 对象，其中包含与请求的选项名称匹配的键。在此示例中，metrics 选项作为整数值零返回（对应布尔值 false）。您可以通过访问 CASResults 对象的该键来获取 metrics 选项的实际值。

```
In [101]: out.metrics
Out[101]: 0
```

设置选项值是通过使用 setsessopt 并为选项名称提供关键字参数来完成的。您可以在 setsessopt 中指定所需的任意多个选项。

```
In [102]: conn.setsessopt(metrics=True, collate='MVA')
NOTE: Executing action 'sessionProp.setSessOpt'.
NOTE: Action 'sessionprop.setsessopt' used (Total process
time):
NOTE:         real time       0.000370 seconds
NOTE:         cpu time        0.000000 seconds
(0.00%)
NOTE:         total nodes     1 (32 cores)
NOTE:         total memory    188.99G
NOTE:         memory          98.19K (0.00%)
Out[102]: + Elapsed: 0.000334s, mem: 0.0959mb
```

请注意，metrics 选项立即生效。我们现在会在输出中打印操作的性能指标。检查 collate 的值，您会发现它已设置为 MVA。

```
In [103]: conn.getsessopt('collate').collate
NOTE: Executing action 'sessionProp.getSessOpt'.
NOTE: Action 'sessionprop.getsessopt' used (Total process
time):
NOTE:         real time       0.000302 seconds
NOTE:         cpu time        0.000000 seconds
(0.00%)
NOTE:         total nodes     1 (32 cores)
NOTE:         total memory    188.99G
NOTE:         memory          49.91K (0.00%)
Out[103]: 'MVA'
```

## 结论

本章我们涵盖了大量内容，但现在您应该已具备连接到 CAS、调用 CAS 操作并遍历结果所需的工具。我们还介绍了可能遇到的错误条件以及发生错误时应采取的措施。最后，我们演示了一些 SWAT 客户端和 CAS 会话选项，用于控制两个区域的某些行为。既然这些都已说明完毕，我们可以进入更有趣的内容：数据以及如何将数据加载到 CAS 中。

- 1 从技术上讲，这些参数也可以通过设置环境变量 CASHOST 和 CASPORT 来指定，而无需在 CAS 构造函数中指定。
- 2 名称 _self_ 用于代替更典型的 self 参数，以防止与操作参数发生可能的名称冲突。

## 第 4 章：在 CAS 中管理您的数据

### 概述

### Caslibs 和 CAS 表入门

- 将数据加载到 CAS 表中
- 在 CAS 表中显示数据
- 计算简单统计信息
- 删除 CAS 表
- CAS 数据类型
- Caslib 和 CAS 表可见性
- 活动 Caslib

### 将数据文件上传到 CAS 表

### 将数据从 URL 上传到 CAS 表

### 将数据从 Pandas DataFrame 上传到 CAS 表

### 使用数据消息处理程序

- HTML 数据消息处理程序
- Excel 数据消息处理程序
- PandasDataFrame 数据消息处理程序
- 将数据消息处理程序与数据库一起使用

### 编写您自己的数据消息处理程序

- 变量定义详细信息
- 添加数据转换器

### 管理 Caslibs

- 创建 Caslib
- 设置活动 Caslib
- 删除 Caslib

### 结论

在 CAS 中进行任何类型的分析之前，您需要一些可用于处理的数据。CAS 中的数据访问包含两个组件：caslibs 和 CAS 表。Caslibs 是提供对包含数据的资源的访问权限的定义。这些资源可以是位于文件系统中的文件、数据库、来自 ESP（事件流处理）服务器的流式数据，或 SAS 可访问的其他数据源。Caslibs 包含所有连接信息以及身份验证和授权设置。此外，caslibs 是服务器中已加载表的容器，实际上使您能够为表创建命名空间。

当您想要分析来自某个 caslib 资源的数据时，会将数据加载到 CAS 表中。CAS 表包含数据列以及有关列中数据的信息（包括列标签、数据类型、数据格式等）。

CAS 表和 caslibs 是本章的主题。

### 概述

Caslibs 和 CAS 表的主题相当广泛，尤其是在考虑从各种来源加载和解析数据的多种方式时。我们尝试将其浓缩为一个简单的图表，以便您了解所涉及的流程和组件的总体情况。

![](img/69849ce92238e837aae657650debea64_90_0.png)

从前面的图中可以看出，SWAT 具有多种加载数据的方法，用于加载数据的 CAS 操作也各不相同。每个会话可以有一个或多个 caslibs，每个 caslib 连接到不同的数据源。Caslibs 及其中的表可能具有会话范围或全局范围，具体取决于创建时使用的选项。这些详细信息将在以下部分中介绍。

### Caslibs 和 CAS 表入门

由于 CAS 访问的所有数据都必须位于 caslib 中，因此在讨论如何将数据加载到 CAS 时，从这里开始是合理的。取决于您的 CAS 服务器设置，您可能已经配置好了一个或多个可直接使用的 caslibs。要了解有哪些 caslibs 可用，请使用 caslibinfo 操作。

```
In [1]: import swat

In [2]: conn = swat.CAS('server-name.mycompany.com', 5570,
    ...:     'username', 'password')

In [3]: conn.caslibinfo()
Out[3]:
[CASLibInfo]
```

| 名称 | 类型 | 描述 | 定义 | 子目录 | 本地 | 活动 | 个人 | 隐藏 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CASUSER(username) | PATH | 个人文件系统 Caslib | /u/username/ | 1.0 | 0.0 | 1.0 | 1.0 | 0.0 |
| Formats | PATH | 格式 Caslib | /bigdisk/lax/formats/ | 1.0 | 0.0 | 0.0 | 0.0 | 0.0 |

+ Elapsed: 0.000434s, mem: 0.0971mb

从中可以看出，我们已经定义了两个 caslibs。第一个 caslib 指向我们的主目录。第二个 caslib 用于存储用户定义的数据格式。这两个初始 caslibs 由系统管理员设置。取决于您的权限，您可能可以根据需要添加其他 caslibs。您会发现，描述 caslibs 的表还包含每个 caslib 的其他信息。

创建 caslib 时，可以添加人类可读的描述以及有关 caslib 广度和范围的信息。Subdirs 列指示是否可以访问 caslib 指定路径的子目录。值 0 表示否，1 表示是。Local 列指示 caslib 是否在当前会话中可见（由 1 表示），或是否对所有会话可见（由 0 表示）。Active 列指示哪个 caslib 处于活动状态。当 caslib 处于活动状态时，如果在需要 caslib 的任何操作中未显式指定 caslib，则将使用它。Personal 列指示 caslib 是否特定于用户。无论 caslib 的范围是本地还是全局，这些 caslibs 仅当前用户可见。最后，Hidden 列指示是否应在 caslib 列表中显示 caslib。仅当 caslibinfo 操作中的 showhidden 参数设置为 True 时，才会显示 caslib。

既然我们知道有哪些 caslibs 可用，让我们看看它们包含什么。我们的主目录的 data 子目录中存储了一些数据文件，该目录由 caslib Casuser 指向。让我们使用 fileinfo 操作列出该目录的内容。

```
In [4]: conn.fileinfo('data', caslib='casuser')
Out[4]:
[FileInfo]
```

| 权限 | 所有者 | 组 | 大小 | 加密 | 时间 |
| --- | --- | --- | --- | --- | --- |
| -rw-r--r-- | username | users | 3716 | | 18Feb2016:17:25:43 |
| -rw-r--r-- | username | users | 42177 | | 18Feb2016:17:25:49 |
| -rw-r--r-- | username | users | 82136 | NONE | 19Feb2016:17:02:37 |
| -rw-r--r-- | username | users | 519 | | 14Apr2016:10:39:02 |

+ Elapsed: 0.016s, user: 0.001s, sys: 0.003s, mem:

