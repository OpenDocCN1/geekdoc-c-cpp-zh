# SAS Viya：Python 视角






## Foreword

SAS® Viya™ marks a new and important chapter in our ever-evolving SAS software. A unified, open, powerful, and cloud-ready platform built on excellence in data management, advanced analytics, and high-performance computing.

These pillars of SAS Viya are important individually, but it is through their combination that the platform comes to life. The ability to access a central data management and computing environment through public APIs and from multiple programming languages, with consistent security and data models is a core competency of the modern analytic platform.

The Python language has quickly grown into one of the important programming languages for data science and analytics. As the SAS R&D team embarked on building SAS Cloud Analytic Services (CAS), the engine of the SAS Viya platform, it was obvious that that access from Python would be important.

The Python client for SAS Viya was developed by Kevin Smith as a member of the core team that designed and developed SAS Cloud Analytic Services. This book by Kevin and Xiangxiang Meng takes you on a journey to learn and apply Python programming in the context of the SAS Viya platform. Their deep understanding of the SAS Viya server architecture, the client architecture, and the Python language implementation shines through in every chapter.

As a lifelong learner, I greatly enjoyed the journey and am sure that you will, too.

![](img/69849ce92238e837aae657650debea64_9_0.png)





Oliver Schabenberger, 博士
执行副总裁兼首席技术官
SAS

## 关于本书

### 本书涵盖哪些内容？

本书是使用SAS Viya平台上Python客户端的入门指南。SAS Viya是一种高性能、容错的分析架构，可部署在公共云和私有云基础架构上。虽然SAS Viya可被各种SAS应用程序使用，但它还使您能够从SAS、Python、Lua和Java访问分析方法，以及通过使用HTTP或HTTPS的REST接口访问。当然，在本书中，我们侧重于从Python角度探讨SAS Viya。

SAS Viya由多个组件组成。该生态系统的核心组件是SAS Cloud Analytic Services (CAS)。CAS是基于云的服务器，所有客户端都与其通信以运行分析方法。Python客户端用于使用Python程序员熟悉的对象和结构直接驱动CAS组件。

我们假设您在阅读本书涉及的主题之前已具备一些Python知识。但是，本书包含一个附录，介绍了CAS Python客户端中使用的Python功能。我们不假设您对CAS本身有任何了解。但是，您必须有一个已设置并正在运行的CAS服务器，才能执行本书中的示例。

本书前半部分的章节涵盖了从Python安装到连接、加载数据以及从CAS获取简单分析的基础知识。根据您对Python的熟悉程度，阅读“使用Python从CAS入门十分钟指南”后，您可能会觉得足够自信，可以跳转到本书后面专门介绍统计方法的章节。但是，本书中间部分的章节涵盖了有关使用CAS的更详细信息，例如构建对CAS的操作调用、处理结果、错误处理、在CAS中管理数据，以及使用CAS操作和CAS数据表的对象接口。最后，关于高级主题的最后一章涵盖了当您对Python客户端更有经验时可能希望利用的功能和工作流。

本书涵盖了对完全初学者和经验丰富的CAS用户都有用的主题。其示例范围从创建到CAS的连接到简单统计和机器学习。本书也可作为桌面参考。

## 本书适合你吗？

如果您在工作中使用SAS Viya平台，并希望使用Python从SAS Cloud Analytic Services (CAS)访问分析，那么本书是一个很好的起点。您将了解常规CAS工作流，以及用于与CAS通信的Python客户端。

## 阅读本书的先决条件是什么？

阅读本书时，具备一些Python经验肯定会有所帮助。如果您不了解Python，有一个附录提供了Python速成课程。互联网上也有大量学习Python的资源。本书后面的章节涵盖数据分析和建模主题。虽然示例提供了逐步代码演练，但事先对这些主题进行一些培训会有所帮助。

## 本书范围

本书涵盖了与CAS一起使用的Python客户端的安装和使用。它不涵盖CAS本身的安装、配置和维护。

## 您应该了解示例的哪些信息？

本书包含供您遵循的教程，以便获得SAS的“实践”经验。

## 开发本书内容所使用的软件

本书使用Python的SAS Scripting Wrapper for Analytics Transfer (SWAT)包版本1.0.0编写。使用了SAS Viya 3.1。还使用了各种Python资源和包。SWAT与这些包的多个版本兼容。SWAT和其他资源的URL如下：

**SAS Viya**
www.sas.com/en_us/software/viya.html

**SAS Scripting Wrapper for Analytics Transfer (SWAT) – Python client to CAS**
github.com/sassoftware/python-swat (GitHub repository)
sassoftware.github.io/python-swat/ (documentation)

**Python**
www.python.org/

**Anaconda – Data Science Python Distribution by Continuum Analytics**
www.continuum.io/

**Pandas – Python Data Analysis Library**
pandas.pydata.org/

**Jupyter – Scientific notebook application**
jupyter.org/

## 示例代码和数据

您可以通过链接到其作者页面https://support.sas.com/authors或在GitHub上https://github.com/sassoftware/sas-viya-the-python-perspective来访问本书的示例代码和数据。

## 我们希望听取您的意见

SAS Press图书由SAS用户为SAS用户编写。我们欢迎您参与其开发，并对您正在使用的SAS Press图书提供反馈。请访问https://support.sas.com/publishing执行以下操作：

- 注册审阅图书
- 推荐主题
- 请求有关如何成为SAS Press作者的信息
- 对图书提供反馈

您对正在阅读的SAS Press图书有疑问吗？请通过saspress@sas.com或https://support.sas.com/author feedback联系作者。

SAS拥有许多资源，可帮助您找到答案并扩展知识。如果您需要更多帮助，请参阅我们的资源列表：
https://support.sas.com/publishing。

## 关于这些作者

![](img/69849ce92238e837aae657650debea64_15_0.png)

Kevin D. Smith自1997年起一直是SAS的软件开发人员。在他的大部分任职期间，他一直参与PROC TEMPLATE和其他底层ODS技术的开发。他曾在众多SAS全球论坛会议上发表演讲，也曾在地区和本地SAS用户组上就“从零开始”系列演示进行演讲，该系列演示旨在帮助任何级别的用户掌握各种ODS技术。更近期，他一直参与创建SAS Viya平台上SAS Cloud Analytic Services的脚本语言接口。

![](img/69849ce92238e837aae657650debea64_15_1.png)

Xiangxiang Meng, 博士，是SAS的高级产品经理。他目前的工作重点是SAS Visual Statistics、认知计算、SAS Cloud Analytic Services的Python接口以及其他新产品计划。此前，Xiangxiang曾参与SAS LASR Analytic Server、SAS In-Memory Statistics for Hadoop、SAS Recommendation Systems和SAS Enterprise Miner的工作。他的研究兴趣包括决策树和树集成模型、用于商业智能和机器学习的自动化和认知管道，以及分布式数据上机器学习算法的并行化。Xiangxiang获得了辛辛那提大学的博士学位和硕士学位。

要了解这些作者的更多信息，请访问他们的作者页面，您可以在那里下载免费图书摘录、访问示例代码和数据、阅读最新评论、获取更新等：

- http://support.sas.com/smithkh
- http://support.sas.com/meng

## 第1章：安装Python、SAS SWAT和CAS

- 安装Python
- 安装SAS SWAT
- 安装CAS
- 建立您的第一个连接
- 结论

要使用Python从SAS Cloud Analytic Services (CAS)进行操作，必须安装三种主要软件：

- 如果您使用Python 2，则为Python 2.7；如果您使用Python 3，则至少为Python 3.4
- SAS SWAT Python包
- CAS服务器

本章将介绍安装每种软件的推荐方法。

### 安装Python

用于连接到CAS的Python包最低要求为Python 2.7。如果您使用的是Python 3版本，则需要至少Python 3.4。Python 2和Python 3之间存在一些显著差异，本书仅简要提及。我们建议您自行研究Python的两个主要版本，并选择适合您需求的版本。如果您不熟悉Python或没有版本偏好，我们建议您使用最新版本的Python 3。如果您有用于现有工作的Python 2安装，则可以继续使用它。用于连接到CAS的Python包与Python 2和Python 3兼容。





如果您计划将 Microsoft Windows 用作客户端操作系统，可能没有现有的 Python 安装。如果您使用 Linux 操作系统或 Macintosh 操作系统，可能已经安装了 Python。无论哪种情况，您可能需要安装一些先决软件包。我们建议您从 Continuum Analytics 的 Anaconda Python 发行版开始使用，网址为 www.continuum.io，它包含所有先决条件。

Anaconda Python 发行版包含几十个最流行的 Python 软件包，可以轻松在 Windows、Linux 和 Macintosh 平台上安装。它还允许您在系统上的任何位置（包括主目录）安装完整的 Python，因此不需要管理员权限。即使您拥有管理员权限并且在 Linux 或 Macintosh 平台上已有现有的 Python 安装，将 Anaconda 作为单独的 Python 安装也是个好主意，以防止在现有 Python 安装中安装软件包时可能出现的任何意外。

安装 Python 后，下一步是安装 SWAT 软件包。

### 安装 SAS SWAT

SAS SWAT 软件包是 SAS 创建的用于连接到 CAS 的 Python 软件包。SWAT 代表 SAS Scripting Wrapper for Analytics Transfer。它包含两个到 CAS 的接口：1) 用于二进制通信的本地编译客户端，以及 2) 用于基于 HTTP 连接的纯 Python REST 客户端。对不同协议的支持因所使用的平台而异。因此，您需要查看 GitHub 项目上的下载，以了解您的平台上有哪些可用内容。

要安装 SWAT，请使用标准 Python 安装工具 pip。在 Linux 和 Macintosh 上，pip 命令位于 Anaconda 安装的 bin 目录中。在 Windows 上，它位于 Anaconda 发行版的 Scripts 目录中。SWAT 安装程序位于 GitHub 上 sassoftware 账户的 python-swat 项目中。可用的版本列在以下链接中：

```
https://github.com/sassoftware/python-swat/releases
```

您可以按照以下方式使用 pip 直接从下载链接安装 SWAT。

```
pip install https://github.com/sassoftware/python-swat/releases/download/vX.X.X/python-swat-X.X.X-platform.tar.gz
```

其中 X.X.X 是版本号，_平台_ 是您正在安装的平台。如果您的平台不可用，您可以改用发布页面上的源代码 URL 进行安装，但仅限于通过 HTTP 或 HTTPS 使用 REST 接口。源代码版本是纯 Python 的，因此它将在 Python 和先决软件包受支持的任何位置运行。

请注意，如果您的系统上同时安装了 Python 2 和 Python 3（甚至特定 Python 版本的多个安装），则需要小心从安装了 SWAT 的安装中运行 pip 命令。无论如何，相同的 SWAT 软件包适用于 Python 2 和 Python 3。

安装 SWAT 后，您应该能够在 Python 中运行以下命令以加载 SWAT 软件包：

```
>>> import swat
```

使用 Anaconda，您可以通过多种方式提交前面的代码。您可以在命令行中使用 python 命令。但是，如果您打算使用命令行，我们建议您至少使用 ipython 命令，该命令更适合交互式使用。您还可以选择使用随 Anaconda 捆绑的 Spyder IDE。Spyder IDE 对于调试以及开发和交互式使用都很有用。您还可以使用流行的 Jupyter notebook，以前称为 IPython notebook。Jupyter 最常在 Web 浏览器中使用。它可以在命令行中使用 jupyter notebook 命令启动，或者您可以从 Anaconda Launcher 应用程序启动它。

在本书中，我们主要使用 IPython 解释器显示纯文本输出。但是，本书中的所有代码也以 Jupyter notebook 的形式在此处提供，

https://github.com/sassoftware/sas-viya-the-python-perspective

既然我们已安装 Python 和 SWAT，最后需要的是 CAS 服务器。

### 安装 CAS

CAS 的安装超出了本书的范围。在您自己的服务器上安装需要 CAS 软件许可证和系统管理员权限。您需要联系系统管理员关于安装、配置和运行 CAS 的事宜。

### 建立您的第一个连接

所有组件都已就绪，我们可以建立一个测试连接，以验证一切是否正常。从 Python 中，您应该能够运行以下命令：

```
>>> import swat
>>> conn = swat.CAS('server-name.mycompany.com', port-number,
'userid', 'password')
>>> conn.serverstatus()
>>> conn.close()
```

其中 server-name.mycompany.com 是您的 CAS 服务器的名称或 IP 地址，port-number 是 CAS 正在监听的端口号，userid 是您的 CAS 用户 ID，password 是您的 CAS 密码。serverstatus 方法应返回您连接到的 CAS 网格的信息，close 方法关闭连接。如果命令运行成功，则您可以继续下一步。否则，在继续之前，您需要先进行一些故障排除。

### 结论

此时，您应该已安装 Python 和 SWAT 软件包，并且有一个正在运行的 CAS 服务器。在下一章中，我们将简要介绍从 Python 使用 CAS 是什么样子。然后，我们将深入探讨详细介绍 SWAT 各个方面的章节。

## 第 2 章：从 Python 使用 CAS 的十分钟指南

- 导入 SWAT 并建立连接
- 运行 CAS 操作
- 加载数据
- 在 CAS 表上执行操作
- 数据可视化
- 关闭连接
- 结论

如果您已经熟悉 Python，有一个正在运行的 CAS 服务器，并且迫不及待地想要开始，那么我们专门为您编写了本章。本章是您可以使用 Python 与 CAS 进行操作的非常快速的摘要。我们不对示例提供大量解释；这将在后面的章节中介绍。本章适合那些想要深入并根据需要在本书其余部分中处理详细信息的读者。

在本章的所有示例代码中，我们都使用 Python 的 IPython 接口。

### 导入 SWAT 并建立连接

要建立连接，您需要知道的关于 CAS 服务器的唯一信息是主机名、端口号、用户名和密码。SWAT 软件包包含用于与服务器通信的 CAS 类。CAS 类的参数按顺序为 hostname、port、username 和 password。请注意，您可以通过指定 CAS 服务器使用的 HTTP 端口来使用 REST 接口。CAS 类可以为标准 CAS 端口和 HTTP 自动检测端口类型。但是，如果您使用 HTTPS，必须将 protocol = 'https' 作为关键字参数指定给 CAS 构造函数。您还可以指定 'cas' 或 'http' 以显式覆盖自动检测。

```
In [1]: import swat
```

```
In [2]: conn = swat.CAS('server-name.mycompany.com', 5570,
    ...: 'username', 'password')
```

连接到 CAS 时，它会在服务器上创建一个会话。默认情况下，所有资源（CAS 操作、数据表、选项等）仅对该会话可用。某些资源可以提升到全局范围，我们将在本书后面讨论。

要查看有哪些 CAS 操作可用，请在 CAS 连接对象上使用 help 方法，该方法会在 CAS 服务器上调用 help 操作。

```
In [3]: out = conn.help()
```

- 注意：可用的操作集和操作：
- 注意：accessControl
- 注意：assumeRole - 承担一个角色
- 注意：dropRole - 放弃一个角色
- 注意：showRolesIn - 显示当前活动的角色
- 注意：showRolesAllowed - 显示用户是其成员的角色
- 注意：isInRole - 显示是否已承担某个角色
- 注意：isAuthorized - 显示访问是否已获授权
- 注意：isAuthorizedActions - 显示对操作的访问是否已获授权
- 注意：isAuthorizedTables - 显示对表的访问是否已获授权
- 注意：isAuthorizedColumns - 显示对列的访问是否已获授权
- 注意：listAllPrincipals - 列出具有显式访问控制的所有主体
- 注意：whatIsEffective - 列出有效访问权限和解释（来源）
- 注意：partition - 分区表
- 注意：recordCount - 显示 Cloud Analytic Services 表中的行数





NOTE: loadDataSource - 加载一个或多个数据源接口
NOTE: update - 更新表中的行

打印的注释描述了所有 CAS 操作集及其中的操作。help 操作还将操作集和操作信息作为返回值返回。所有操作的返回值均为 CASResults 对象，它是 Python collections.OrderedDict 类的子类。要查看所有键的列表，请使用 keys 方法，就像使用任何 Python 字典一样。在此情况下，键对应 CAS 操作集的名称。

```
In [4]: list(out.keys())
Out[4]:
['accessControl',
 'builtins',
 'configuration',
 'dataPreprocess',
 'dataStep',
 'percentile',
 'search',
 'session',
 'sessionProp',
 'simple',
 'table']
```

打印返回值的内容会将所有顶级键显示为各个部分。在 help 操作的情况下，每个操作集的信息以各部分中的表格形式返回。这些表格作为 Pandas DataFrames 存储在字典中。

```
In [5]: out
Out[5]:
[accessControl]
```

| | 名称 | 描述 |
|---|---|---|
| 0 | assumeRole | 假设一个角色 |
| 1 | dropRole | 放弃一个角色 |
| 2 | showRolesIn | 显示当前活动的角色 |
| 3 | showRolesAllowed | 显示用户所属的角色 |
| 4 | isInRole | 显示是否已假设角色 |
| 5 | isAuthorized | 显示访问是否已获授权 |
| 6 | isAuthorizedActions | 显示访问是否已获授权 t... |
| 7 | isAuthorizedTables | 显示访问是否已获授权 t... |
| 8 | isAuthorizedColumns | 显示访问是否已获授权 t... |
| 9 | listAllPrincipals | 列出具有 expli... 的所有主体 |
| 10 | whatIsEffective | 列出有效访问权限和说明... |
| 11 | listAcsData | 列出 caslibs、t... 的访问控制 |
| 12 | listAcsActionSet | 列出操作 ... 的访问控制 |
| 13 | repAllAcsCaslib | 替换 c... 的所有访问控制 |
| 14 | repAllAcsTable | 替换 t... 的所有访问控制 |
| 15 | repAllAcsColumn | 替换 c... 的所有访问控制 |
| 16 | repAllAcsActionSet | 替换 ... 的所有访问控制 |
| 17 | repAllAcsAction | 替换 ... 的所有访问控制 |
| 18 | updSomeAcsCaslib | 添加、删除和修改一些 acc... |
| 19 | updSomeAcsTable | 添加、删除和修改一些 acc... |

... 已截断 ...

+ 已用时间: 0.0034s, 用户: 0.003s, 内存: 0.164mb

由于输出基于字典对象，您也可以单独访问每个键。

```
In [6]: out['builtins']
Out[6]:
```

| | 名称 | 描述 |
|---|---|---|
| 0 | addNode | 将计算机添加到 |
| 1 | removeNode | 从...删除一台或多台计算机 |
| 2 | help | 显示操作的参数 |
| 3 | listNodes | 显示...使用的主机名 |
| 4 | loadActionSet | 加载要在此...中使用的操作集 |
| 5 | installActionSet | 在新会话中加载操作集 |
| 6 | log | 显示和修改日志记录 |
| 7 | queryActionSet | 显示操作集是否... |
| 8 | queryName | 检查名称是否为操作 |
| 9 | reflect | 显示详细参数 |
| 10 | serverStatus | 显示...的状态 |
| 11 | about | 显示...的状态 |
| 12 | shutdown | 关闭... |
| 13 | userInfo | 显示您的用户信息 |
| 14 | actionSetInfo | 显示来自...的生成信息 |
| 15 | history | 显示在...中运行的操作 |
| 16 | casCommon | 提供常见...的参数 |
| 17 | ping | 向...发送单个请求 |
| 18 | echo | 将提供的参数打印到 |
| 19 | modifyQueue | 修改操作响应队列 |
| 20 | getLicenseInfo | 显示...的许可证信息 |

```
...
21 refreshLicense Refresh SAS license information
from...
22 httpAddress Shows the HTTP address for the
serve...
```

键通常为字母数字，因此扩展了 CASResults 对象，使您也可以将键作为属性来访问。这只是让您的代码更简洁一些。但是，您应该注意，如果结果键与 Python 字典方法同名，则字典方法优先。在以下代码中，我们再次访问 builtins 键，但这次将其作为属性来访问。

```
In [7]: out.builtins
Out[7]:
                   name                   description
0   addNode        Adds a machine to the
server
1   removeNode     Remove one or more machines from
the...
2   help           Shows the parameters for an action
o...
3   listNodes      Shows the host names used by the
server
4   loadActionSet  Loads an action set for use in this
...
5   installActionSet Loads an action set in new sessions
...
6   log            Shows and modifies logging
levels
7   queryActionSet Shows whether an action set is
loaded
8   queryName      Checks whether a name is an action
o...
9   reflect        Shows detailed parameter
information...
10  serverStatus   Shows the status of the
server
11  about          Shows the status of the
server
12  shutdown       Shuts down the
server
13  userInfo       Shows the user information for your
```

| 14 | actionSetInfo | 显示来自 loa... 的生成信息 |
| 15 | history | 显示在 t... 中运行的操作 |
| 16 | casCommon | 提供常见 ... 的参数 |
| 17 | ping | 向 server... 发送单个请求 |
| 18 | echo | 将提供的参数打印到 th... |
| 19 | modifyQueue | 修改操作响应队列 s... |
| 20 | getLicenseInfo | 显示 .. 的许可证信息 |
| 21 | refreshLicense | 从...刷新 SAS 许可证信息 |
| 22 | httpAddress | 显示 serve... 的 HTTP 地址 |

### 运行 CAS 操作

与 help 操作一样，所有操作集和操作均可作为 CAS 连接对象上的属性和方法使用。例如，userInfo 操作的调用方式如下。

```
In [8]: conn.userinfo()
Out[8]:
[userInfo]
{'anonymous': False,
 'groups': ['users'],
 'hostAccount': True,
 'providedName': 'username',
 'providerName': 'Active Directory',
 'uniqueId': 'username',
 'userId': 'username'}
+ Elapsed: 0.000291s, mem: 0.0826mb
```

此次结果是一个 CASResults 对象，其内容是一个位于单个键 (userInfo) 下的字典，其中包含有关您用户帐户的信息。虽然所有操作都返回 CASResults 对象，但该对象中包含哪些键和值没有严格规则。返回值由操作决定，并随所返回信息的类型而有所不同。分析操作通常返回一个或多个 DataFrames。如果您未使用 IPython 自动格式化结果，可以将结果转换为字典，然后使用 pprint 打印，以获得更友好的表示形式。

```
In [9]: from pprint import pprint
In [10]: pprint(dict(conn.userinfo()))
{'userInfo': {'anonymous': False,
              'groups': ['users'],
              'hostAccount': True,
              'providedName': 'username',
              'providerName': 'Active Directory',
              'uniqueId': 'username',
              'userId': 'username'}}
```

在调用 help 和 userinfo 操作时，我们实际上使用了快捷方式。在某些情况下，您可能需要指定操作的完全限定名称，其中包括操作集名称。如果两个操作集具有同名操作，或者操作名称与 CAS 对象上的现有方法或属性名称冲突，则可能发生这种情况。userinfo 操作包含在 builtins 操作集中。要使用完全限定名称调用它，请在 CAS 对象上使用 builtins.userinfo 而不是 userinfo。此调用中的 builtins 级别对应于包含 builtins 操作集中所有操作的 CASActionSet 对象。

```
In [11]: conn.builtins.userinfo()
```

前面的代码为您提供了与前一个示例相同的结果。

### 加载数据

将数据加载到 CAS 服务器的最简单方法是使用 CAS 连接对象上的 upload 方法。该方法使用文件路径或 URL，指向各种可能格式的文件，包括 CSV、Excel 和 SAS 数据集。您还可以将 Pandas DataFrame 对象传递给 upload 方法，以将该 DataFrame 中的数据上传到 CAS 表。我们在以下数据加载示例中使用经典的 Iris 数据集。

```
In [12]: out =
conn.upload('https://raw.githubusercontent.com/' +



    'pydata/pandas/master/pandas/tests',
    'data/iris.csv')

```
In [13]: out
Out[13]:
[caslib]

'CASUSER(username)'

[tableName]

'IRIS'

[casTable]

CASTable('IRIS', caslib='CASUSER(username)')

+ Elapsed: 0.0629s, user: 0.037s, sys: 0.021s, mem: 48.4mb
```

上传方法的输出同样是一个 CASResults 对象。输出包含创建的表名、创建表所在的 CASLib，以及一个可用于与服务器上的表进行交互的 CASTable 对象。CASTable 对象拥有创建它的连接的所有相同 CAS 动作集和动作方法。它们还包含许多由 Pandas DataFrames 定义的方法，因此你可以像操作本地 DataFrame 一样对它们进行操作。但是，除非你显式获取数据或调用从表中返回数据的方法（例如 head 或 tail），否则所有操作都只是在客户端上组合（本质上创建一个客户端视图），直到实际从服务器检索数据为止。

我们可以使用 tableinfo 和 columninfo 等动作来访问表本身及其列的一般信息。

```
# Store CASTable object in its own variable.
In [14]: iris = out.casTable

# Call the tableinfo action on the CASTable object.
In [15]: iris.tableinfo()
Out[15]:
[TableInfo]
```

| 名称 | 行数 | 列数 | 编码 | 创建时间（格式化） | 修改时间（格式化） | Java字符集 | 创建时间 | 修改时间 | 全局 | 重复 | 视图 | 源名称 | 源Caslib | 压缩 | 创建者 | 修改者 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| IRIS | 150 | 5 | utf-8 | 01Nov2016:16:38:59 | 01Nov2016:16:38:59 | UTF8 | 1.793638e+09 | 1.793638e+09 | 0 | 0 | 0 | 0 | | | | username |

```
# Call the columninfo action on the CASTable.
In [16]: iris.columninfo()
Out[16]:
[ColumnInfo]
```

| 列 | ID | 类型 | 原始长度 | 格式化长度 | NFI |
|---|---|---|---|---|---|
| 0 | SepalLength | 1 | double | 8 | 12 |
| 1 | SepalWidth | 2 | double | 8 | 12 |
| 2 | PetalLength | 3 | double | 8 | 12 |
| 3 | PetalWidth | 4 | double | 8 | 12 |
| 4 | Name | 5 | varchar | 15 | 15 |

现在我们有了一些数据，让我们在其上运行一些更有趣的 CAS 动作。

## 在 CAS 表上执行动作

CAS 自带的 simple 动作集包含一些基本的分析动作。你可以使用 help 动作或 IPython ? 运算符来查看可用的动作。

```
In [17]: conn.simple?
Type: Simple
String form: <swat.cas.actions.Simple object at 0x4582b10>
File: swat/cas/actions.py
```

### 定义: conn.simple(self, *args, **kwargs)

文档字符串: 分析

### 动作

- simple.correlation : 生成 Pearson 积矩相关系数矩阵
- simple.crosstab : 执行单向或双向列联表
- simple.distinct : 计算变量列表中变量的不同值的数量
- simple.freq : 生成频数分布
- simple.groupby : 根据变量列表中的变量组合构建 BY 组
- simple.mdsummary : 计算多维汇总变量
- simple.numrows : 显示云服务表中的行数
- simple.paracoord : 生成变量列表中变量的平行坐标图
- simple.regression : 执行多项式线性回归
- simple.summary : 生成变量的描述性统计量，如样本均值、方差、样本量、平方和等
- simple.topk : 根据用户指定的排名顺序，返回变量列表中每个变量的前 K 个和后 K 个不同值

## 让我们在我们的 CAS 表上运行 summary 动作。

```
In [18]: summ = iris.summary()
```

```
In [19]: summ
Out[19]:
[Summary]
```

### IRIS 的描述性统计

| | 列 | 最小值 | 最大值 | N | 缺失值数 | 均值 | 求和 | 标准误 | 方差 | USS | CSS | 变异系数 | T... | ProbT |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| 0 | SepalLength | 4.3 | 7.9 | 150.0 | 0.0 | 5.843333 | 876.5 | 0.067611 | 0.685694 | 5223.85 | 102.168333 | 14.171126 | 86.42 | 3.331256e-129 |
| 1 | SepalWidth | 2.0 | 4.4 | 150.0 | 0.0 | 3.054000 | 458.1 | 0.035403 | 0.188004 | 1427.05 | 28.012600 | 14.197587 | 86.26 | 4.374977e-129 |
| 2 | PetalLength | 1.0 | 6.9 | 150.0 | 0.0 | 3.758667 | 563.8 | 0.144064 | 3.113179 | 2583.00 | 463.863733 | 46.942721 | 26.05 | 1.994305e-57 |
| 3 | PetalWidth | 0.1 | 2.5 | 150.0 | 0.0 | 1.198667 | 179.8 | 0.062312 | 0.582414 | 302.30 | 86.779733 | 63.667470 | 19.2 | 3.209704e-42 |

summary 动作以 SAS 用户熟悉的形式显示汇总统计信息。如果你希望以 Pandas 用户习惯的形式获取它们，可以使用 describe 方法（就像在 DataFrames 上一样）。

```
In [20]: iris.describe()
Out[20]:
```

| | SepalLength | SepalWidth | PetalLength | PetalWidth |
|---|---|---|---|---|
| 计数 | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| 均值 | 5.843333 | 3.054000 | 3.758667 | 1.198667 |
| 标准差 | 0.828066 | 0.433594 | 1.764420 | 0.763161 |
| 最小值 | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 25% | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 75% | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| 最大值 | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

请注意，当你在 CASTable 对象上调用 describe 方法时，它会在后台调用各种 CAS 动作来进行计算。这包括 summary、percentile 和 topk 动作。这些动作的输出被组合成一个 DataFrame，形式与真正的 Pandas DataFrame describe 方法返回的相同。这使得你可以在此方法以及许多其他方法的工作流中互换使用 CASTable 对象和 DataFrame 对象。

## 数据可视化

由于从 CAS 服务器返回的表是 Pandas DataFrames 的子类，你可以对它们执行任何在 DataFrames 上有效的操作。你可以使用 plot 方法绘制动作的结果，或将它们作为输入用于更高级的包，例如 Matplotlib 和 Bokeh，这些内容将在后面的部分中详细介绍。

以下示例使用 plot 方法下载整个数据集，并使用默认选项对其进行绘图。

```
In [21]: iris.plot()
Out[21]: <matplotlib.axes.AxesSubplot at 0x5339050>
```

如果图表没有自动显示，你可能需要告诉 Matplotlib 显示它。

```
In [22]: import matplotlib.pyplot as plt
```

```
In [23]: plt.show()
```

plot 方法生成的输出如下。

![](img/69849ce92238e837aae657650debea64_34_0.png)

即使你加载了本示例中使用的相同数据集，你的图表也可能看起来不同，因为 CAS 以分布式方式存储数据。因此，除非在获取数据时对其进行排序，否则来自服务器的数据顺序不是确定的。如果你运行以下命令，你将按 SepalLength 和 SepalWidth 排序的数据进行绘图。

```
In [24]: iris.sort_values(['SepalLength', 'SepalWidth']).plot()
```

![](img/69849ce92238e837aae657650debea64_35_0.png)

## 关闭连接

与 Python 中的任何网络或文件资源一样，在使用完毕后应关闭 CAS 连接。如果保持打开，它们最终会超时并消失，但显式清理它们始终是个好主意。

```
In [25]: conn.close()
```

## 结论

希望这份 10 分钟指南足以让你了解 Python CAS 客户端的基本工作流程和功能。在接下来的章节中，我们将深入探讨 Python CAS 客户端的细节，以及如何将 SAS 分析的强大功能与 Python 环境中可用的工具相结合。

1 稍后在本书中，我们将向你展示如何存储密码，以便你不需要



在您的程序中指定它。

## 第3章：将Python与CAS一起使用的基础知识

### 连接到CAS

### 运行CAS操作
- 指定操作参数
- CAS操作结果
- 使用CAS操作集

### 详细信息
- 获取帮助
- 处理错误
- SWAT选项
- CAS会话选项

### 总结

SAS SWAT软件包包含一个面向对象的CAS接口，以及用于处理结果、格式化数据值和将数据上传到CAS的实用程序。我们已在前一章中介绍了SWAT的安装，因此让我们直接开始连接到CAS。

本章包含大量关于参数结构、错误处理和身份验证的详细信息。如果您觉得陷入困境，可以随时浏览本章，并在以后需要关于使用CAS接口进行编程的更正式信息时再回来查阅。

### 连接到CAS

要连接到CAS主机，您需要某种形式的身份验证。您可以与CAS一起使用各种身份验证机制。不同的身份验证形式超出了本书的范围，因此我们在所有示例中都使用用户名和密码身份验证。这种身份验证形式假设您在要连接的CAS服务器上有一个登录帐户。使用用户名和密码的缺点是，您通常会将密码包含在源代码中。但是，Authinfo是解决此问题的一个方案，因此我们还将向您展示如何使用Authinfo存储身份验证信息。

让我们使用显式用户名和密码连接到CAS。在本示例中，我们使用IPython shell。如前所述，要运行IPython，您可以从命令行shell或Windows的Anaconda菜单中使用ipython命令。

启动IPython后，您需要做的第一件事是导入SWAT软件包。该软件包包含一个名为CAS的类，它是连接到CAS服务器的主要接口。它至少需要两个参数：CAS主机名或IP地址，以及CAS运行所在的端口号。由于我们使用用户名和密码身份验证，必须将它们指定为接下来的两个参数。如果没有连接错误，您现在应该有一个由conn变量引用的打开的CAS会话。

```
In [1]: import swat

In [2]: conn = swat.CAS('server-name.mycompany.com', 5570,
    'username', 'password')

In [3]: conn
Out[3]: CAS('server-name.mycompany.com', 5570, 'username',
    protocol='cas', name='py-session-1',
    session='ffee6422-96b9-484f-a868-03505b320987')
```

如Out[3]所示，我们显示CAS对象的字符串表示形式。您可以看到它回显了主机名、端口、用户名以及几个未指定的字段。name和session字段在会话创建后生成。session值包含一个唯一ID，可用于建立到同一会话的其他连接。name字段是一个用户友好的名称，用于在服务器上标记会话，以便在查询当前会话信息时更容易区分。本章后面将更深入地讨论此问题。

我们提到过，在程序中使用Authinfo，而不是显式指定用户名和密码。Authinfo规范基于一种名为Netrc的旧文件格式。FTP程序使用Netrc来存储用户名和密码，因此您无需手动输入身份验证信息。Authinfo的工作方式相同，但添加了一些扩展。

Authinfo文件的基本格式如下：（该格式占用两行以提高可读性。）

```
host server-name.mycompany.com port 5570
user username password password
```

其中server-name.mycompany.com是您的CAS服务器的主机名（也可以使用IP地址），5570是CAS服务器的端口号，username是该机器上的用户ID，password是该机器上的密码。如果您不指定端口号，则该机器上的任何端口都将使用相同的用户名和密码。每个CAS主机都需要单独的主机定义行。此外，主机名必须与CAS构造函数中指定的内容完全匹配。如果使用server-name之类的缩写名称，则不会进行DNS名称扩展。

默认情况下，Authinfo文件从您的主目录下以.authinfo的名称访问（在Windows上，使用名称_authinfo）。它还必须设置权限，以便只有所有者可以读取它。在Linux上，可以使用以下命令完成此操作。

```
chmod 0600 ~/.authinfo
```

在Windows上，应设置文件权限，使Everyone组无法读取该文件。一旦该文件就位并具有正确的权限，您应该能够在不显式指定用户名和密码的情况下连接到CAS。

```
In [1]: import swat

In [2]: conn = swat.CAS('server-name.mycompany.com', 5570)

In [3]: conn
Out[3]: CAS('server-name.mycompany.com', 5570, 'username',
    protocol='cas', name='py-session-1',
    session='ffee6422-96b9-484f-a868-03505b320987')
```

连接到CAS后，我们可以继续讨论一个更有趣的话题：运行CAS操作。

### 运行CAS操作

在上一节中，我们建立了与CAS的连接，但没有显式执行任何操作。但是，建立连接后，执行了许多操作以获取有关服务器和CAS安装可用资源的信息。查询的内容之一是当前加载的操作集的信息。操作集是一组可执行的操作。操作可以执行各种任务，例如返回有关服务器设置的信息、加载数据和执行高级分析。要查看已加载哪些操作集和操作，可以在我们之前创建的CAS对象上调用help操作。

```
In [4]: out = conn.help()
NOTE: Available Action Sets and Actions:
NOTE: accessControl
NOTE: assumeRole - Assumes a role
NOTE: dropRole - Relinquishes a role
NOTE: showRolesIn - Shows the currently active role
NOTE: showRolesAllowed - Shows the roles that a user is a member of
NOTE: isInRole - Shows whether a role is assumed
NOTE: isAuthorized - Shows whether access is authorized
NOTE: isAuthorizedActions - Shows whether access is authorized to actions
NOTE: isAuthorizedTables - Shows whether access is authorized to tables
NOTE: isAuthorizedColumns - Shows whether access is authorized to columns
NOTE: listAllPrincipals - Lists all principals that have explicit access controls
NOTE: whatIsEffective - Lists effective access and explanations (Origins)
NOTE: listAcsData - Lists access controls for caslibs, tables, and columns
NOTE: listAcsActionSet - Lists access controls for an action or action set
NOTE: repAllAcsCaslib - Replaces all access controls for a caslib
NOTE: repAllAcsTable - Replaces all access controls for a table
NOTE: repAllAcsColumn - Replaces all access controls for a column
NOTE: repAllAcsActionSet - Replaces all access controls for an action set
NOTE: repAllAcsAction - Replaces all access controls for an action
NOTE: updSomeAcsCaslib - Adds, deletes, and modifies some access controls for a caslib
NOTE: updSomeAcsTable - Adds, deletes, and modifies some access controls for a table
NOTE: updSomeAcsColumn - Adds, deletes, and modifies some access controls for a column
NOTE: updSomeAcsActionSet - Adds, deletes, and modifies some access controls for an action set
NOTE: updSomeAcsAction - Adds, deletes, and modifies some access controls for an action
NOTE: remAllAcsData - Removes all access controls for a caslib, table, or column
```

... truncated ...

这将打印出所有已加载的操作集及其中操作的列表。它还返回一个CASResults结构，其中包含表格形式的操作集信息。CAS操作的结果将在后面讨论


稍后在本章中介绍。

help 操作接受参数，用于指定你想要获取信息的动作集和操作。要显示动作集的帮助，请使用 actionset 关键字参数。以下代码显示 builtins 动作集的帮助内容。

```
In [5]: out = conn.help(actionset='builtins')
NOTE: Information for action set 'builtins':
NOTE:     builtins
NOTE:         addNode - Adds a machine to the server
NOTE:         removeNode - Remove one or more machines from the server
NOTE:         help - Shows the parameters for an action or lists all available actions
NOTE:         listNodes - Shows the host names used by the server
NOTE:         loadActionSet - Loads an action set for use in this session
NOTE:         installActionSet - Loads an action set in new sessions automatically
NOTE:         log - Shows and modifies logging levels
NOTE:         queryActionSet - Shows whether an action set is loaded
NOTE:         queryName - Checks whether a name is an action or action set name
NOTE:         reflect - Shows detailed parameter information for an action or all actions in an action set
NOTE:         serverStatus - Shows the status of the server
NOTE:         about - Shows the status of the server
NOTE:         shutdown - Shuts down the server
NOTE:         userInfo - Shows the user information for your connection
NOTE:         actionSetInfo - Shows the build information from loaded action sets
NOTE:         history - Shows the actions that were run in this session
NOTE:         casCommon - Provides parameters that are common to many actions
NOTE:         ping - Sends a single request to the server to confirm that the connection is working
NOTE:         echo - Prints the supplied parameters to the client log
NOTE:         modifyQueue - Modifies the action response queue settings
NOTE:         getLicenseInfo - Shows the license information for a SAS product
NOTE:         refreshLicense - Refresh SAS license information from a file
NOTE:         httpAddress - Shows the HTTP address for the server monitor
```

请注意，help 是 builtins 动作集中的一个操作。要显示某个操作的帮助，请使用 action 关键字参数。你可以按如下方式显示 help 操作的帮助：

```
In [6]: out = conn.help(action='help')
NOTE: Information for action 'builtins.help':
NOTE: The following parameters are accepted. Default values are shown.
NOTE: string action=NULL,
NOTE: specifies the name of the action for which you want help.
The name can be in the form 'actionSetName.actionName' or just 'actionName'.
NOTE: string actionSet=NULL,
NOTE: specifies the name of the action set for which you want help. This parameter is ignored if the action parameter is specified.
NOTE: boolean verbose=true
NOTE: when set to True, provides more detail for each parameter.
```

查看打印的注释，你可以看到 help 操作接受 actionset、action 和 verbose 参数。我们之前已经见过 actionset 和 action 参数。verbose 参数已启用，这意味着你将获得该操作所有参数的完整描述。你可以通过指定 verbose=False 来抑制参数描述，如下所示：

```
In [7]: out = conn.help(action='help', verbose=False)
NOTE: Information for action 'builtins.help':
NOTE: The following parameters are accepted.
NOTE: Default values are shown.
NOTE: string action=NULL,
NOTE: string actionSet=NULL,
NOTE: boolean verbose=true
```

除了 CAS 提供的帮助系统外，SWAT 模块还允许你使用 Python 和 IPython 提供的机制来访问动作集和操作信息。Python 提供 help 函数来显示 Python 对象的信息。同一个函数也可用于显示 CAS 动作集和操作的信息。我们一直在我们的 CAS 对象上使用 help 操作。让我们看看 Python help 函数显示的内容。

```
In [8]: help(conn.help)
Help on builtins.Help in module swat.cas.actions object:
class builtins.Help(CASAction)
| Shows the parameters for an action or lists all available actions
| Parameters
| -------
| action : string, optional
| specifies the name of the action for which you want help.
| The name can be in the form 'actionSetName.actionName' or just 'actionName'.
| actionset : string, optional
| specifies the name of the action set for which you want help.
| This parameter is ignored if the action parameter is specified.
| verbose : boolean, optional
| when set to True, provides more detail for each parameter.
| Default: True
| Returns
| --------
| Help object
```

... 截断 ...

该代码片段有点令人困惑，因为 Python 中的函数名和操作名相同，但你可以看到 Python 帮助系统显示的信息与 CAS 显示的基本相同。你也可以在操作名称后跟一个问号来使用 IPython/Jupyter 帮助系统（我们推荐的方法）。

```
In [9]: conn.help?
Type: builtins.Help
String form: ?.builtins.Help()
File: swat/cas/actions.py
Definition: ?.help(_self_, action=None,
actionset=None,
verbose=True, **kwargs)
Docstring:
Shows the parameters for an action or lists all available actions
Parameters
----------
action : string, optional
specifies the name of the action for which you want help. The name can be in the form 'actionSetName.actionName' or just 'actionName'.
actionset : string, optional
specifies the name of the action set for which you want help. This parameter is ignored if the action parameter is specified.

verbose : boolean, optional
when set to True, provides more detail for each parameter.
Default: True

Returns
-------
Help object

... truncated ...
```

这些获取帮助的方法既适用于操作，也适用于动作集。例如，我们知道有一个 builtins 动作集，help 操作属于该动作集。CAS 对象有一个属性映射到 builtins 动作集，就像 help 操作一样。我们可以按如下方式显示 builtins 动作集的帮助：

```
In [10]: conn.builtins?
Type: Builtins
String form: <swat.cas.actions.Builtins object at 0x7f7ad35b9048>
File: swat/cas/actions.py
Docstring:
System
Actions
-------
builtins.about : Shows the status of the server
builtins.actionsetinfo : Shows the build information from loaded action sets
builtins.addnode : Adds a machine to the server
builtins.cascommon : Provides parameters that are common to many actions
builtins.echo : Prints the supplied parameters to the client log
builtins.getgroups : Shows the groups from the provider
builtins.getlicenseinfo : Shows the license information for a SAS product
builtins.getusers : Shows the users from the provider
builtins.help : Shows the parameters for an action or lists all available actions
builtins.history : Shows the actions that were run in this session
builtins.httpaddress : Shows the HTTP address for the server monitor
builtins.installactionset : Loads an action set in new sessions automatically
builtins.listactions : Shows the parameters for an action or lists all available actions
builtins.listnodes : Shows the host names used by the server
builtins.loadactionset : Loads an action set for use in this session
builtins.log : Shows and modifies logging levels
builtins.modifyqueue : Modifies the action response queue settings
builtins.ping : Sends a single request to the server to confirm that the connection is working
builtins.queryactionset : Shows whether an action set is loaded
builtins.queryname : Checks whether a name is an action or action set name
```


| Action | Description |
|---|---|
| builtins.reflect | 显示操作或操作集中所有操作的详细参数信息 |
| builtins.refreshlicense | 从文件刷新 SAS 许可证信息 |
| builtins.refreshtoken | 刷新此会话的身份验证令牌 |
| builtins.removenode | 从服务器中移除一台或多台机器 |
| builtins.serverstatus | 显示服务器的状态 |
| builtins.setlicenseinfo | 设置 SAS 产品的许可证信息 |
| builtins.shutdown | 关闭服务器 |
| builtins.userinfo | 显示您连接的用户信息 |

每次将操作集加载到服务器时，有关操作集及其操作的信息都会反射回 SWAT。SWAT 随后会在 CAS 对象上创建映射到新操作集和操作的属性，包括所有文档和帮助系统挂钩。其优势在于，Python 客户端中关于操作的文档永远不会过时。

除了文档之外，由于操作集和操作显示为 CAS 对象上的属性，您还可以使用制表符补全来显示操作集中包含的内容。

```
In [11]: conn.builtins.<tab>
conn.builtins.about                     conn.builtins.loadactionset
conn.builtins.actionsetinfo             conn.builtins.log
conn.builtins.addnode                   conn.builtins.modifyqueue
conn.builtins.cascommon                 conn.builtins.ping
conn.builtins.echo                      conn.builtins.queryactionset
conn.builtins.getgroups                 conn.builtins.queryname
conn.builtins.getlicenseinfo            conn.builtins.reflect
conn.builtins.getusers   conn.builtins.refreshlicense
conn.builtins.help   conn.builtins.refreshtoken
conn.builtins.history   conn.builtins.removenode
conn.builtins.httpaddress   conn.builtins.serverstatus
conn.builtins.installactionset   conn.builtins.setlicenseinfo
conn.builtins.listactions   conn.builtins.shutdown
conn.builtins.listnodes   conn.builtins.userinfo
```

现在我们已经了解了如何查询服务器中可用的操作集和操作，并且知道如何获取操作的帮助，可以继续学习一些更高级的操作调用了。

## 指定操作参数

我们已经在 help 操作中见过一些操作参数的使用（action、actionset 和 verbose）。当 CAS 操作添加到 CAS 对象时，所有操作参数都会映射到 Python 关键字参数。让我们查看 help 的函数签名，以了解支持的操作参数。

```
In [12]: conn.help?
Type:      builtins.Help
String form:   ?.builtins.Help()
File:      swat/cas/actions.py
Definition:  ?.help(_self_, action=None,
                   actionset=None,
                   verbose=True, **kwargs)
... truncated ...
```

您可以看到有一个位置参数 (_self_)。它只是 help 被调用的 Python 对象。其余参数是关键字参数，会被转换为操作参数并传递给操作。**kwargs 参数在操作中始终指定。它允许使用用于调试和系统用途的额外参数。现在让我们查看参数的描述（以下输出是从前面的 help? 调用继续的）。

```
Docstring:
Shows the parameters for an action or lists all available
actions

Parameters
----------

action : string, optional
specifies the name of the action for which you want help. The name can be in the form 'actionSetName.actionName' or just 'actionName'.

actionset : string, optional specifies the name of the action set for which you want help. This parameter is ignored if the action parameter is specified.

verbose : boolean, optional when set to True, provides more detail for each parameter. Default: True
```

您可以看到 action 和 actionset 被声明为字符串，而 verbose 被声明为布尔值。操作参数可以采用多种类型的值。下表显示了支持的类型：

| CAS 类型 | Python 类型 | 说明 |
|---|---|---|
| Boolean | bool | 指示 true 或 false 的值。应始终使用 Python 的 True 或 False 值来指定。 |
| double | float swat.float64 | 64 位浮点数 |
| int32 | int swat.int32 | 32 位整数 |
| int64 | long (Python 2) int (Python 3) swat.int64 | 64 位整数 |
| string | Unicode (Python 2) str (Python 3) | 字符内容。请注意，如果将字节字符串作为参数传递，SWAT 会尝试使用默认编码将其转换为 Unicode。 |
| value | list or dict | 项目集合。Python 列表将变为索引 CAS 值列表。Python 字典将变为键控 CAS 值列表。 |

练习更复杂参数的最简单方法是使用 echo 操作。该操作只是打印操作调用中指定的所有参数的值。以下代码演示了带有前表中所有参数类型的 echo 操作。

```
In [13]: out = conn.echo(
    ...:     boolean_true = True,
    ...:     boolean_false = False,
    ...:     double = 3.14159,
    ...:     int32 = 1776,
    ...:     int64 = 2**60,
    ...:     string = u'I like snowmen!
\u2603',
    ...:     list = [u'item1', u'item2',
u'item3'],
    ...:     dict = {'key1': 'value1',
    ...:           'key2': 'value2',
    ...:           'key3': 3}
    ...: )
```

```
NOTE: builtins.echo called with 8 parameters.
NOTE:     parameter 1: int32 = 1776
NOTE:     parameter 2: boolean_false = false
NOTE:     parameter 3: list = {'item1', 'item2', 'item3'}
NOTE:     parameter 4: boolean_true = true
NOTE:     parameter 5: int64 = 1152921504606846976
NOTE:     parameter 6: double = 3.14159
NOTE:     parameter 7: string = 'I like snowmen! '
NOTE:     parameter 8: dict = {'key1' = 'value1', key3 = 3,
key2 = 'value2'}
```

您可能会注意到，参数的打印顺序与 echo 调用中指定的顺序不同。这仅仅是因为 Python 中的关键字参数存储在字典中，而字典不会按指定顺序保留键。

您还可能会注意到，打印的语法不是 Python 语法。它是一种更类似于 Lua 编程语言的伪代码语法。Lua 也用于 CAS 的其他部分（例如 history 操作），因此从 CAS 打印的大多数类代码对象都是 Lua 或类似 Lua 的语法。然而，就参数数据结构而言，这两种语言的语法足够相似，可以轻松看出从一种到另一种的映射。最大的区别在于值列表参数。打印输出中的索引列表使用花括号，而 Python 使用方括号。另外，在键控列表中，Python 的键必须加引号，并且键与值之间使用的分隔符是冒号 (:) 而不是等号 (=)。

参数结构的复杂性是无限的。列表可以嵌套在字典中，字典可以嵌套在列表中。以下是 echo 中嵌套结构的演示：

```
In [14]: out = conn.echo(
    ...:     list = ['item1',
    ...:             'item2',
    ...:             {
    ...:                 'key1': 'value1',
    ...:                 'key2': {
    ...:                     'value2': [0, 1,
    1, 2, 3]
    ...:             }
    ...:         ]
    ...:     ])
NOTE: builtins.echo called with 1 parameters.
NOTE:     parameter 1: list = ('item1', 'item2',
    {key1 = 'value1',
    key2 = {value2 = (0, 1, 1,
    2, 3}}))
```

嵌套字典参数在 CAS 中非常常见，可能会在嵌套层级和关键字参数与字典字面量之间的差异方面造成一些混淆。因此，SWAT 中添加了一些实用函数来帮助构建嵌套参数。

## 构建嵌套操作参数

在指定字典参数时，您可能会遭受认知



从关键字参数切换到字典字面量时会产生歧义。在关键字参数中，你不需要给参数名称加引号，但在字典字面量中，你需要给键值加引号。另外，在关键字参数中，名称和值之间使用等号，而在字典字面量中，使用冒号。由于这种潜在的混淆，在嵌套动作参数时，我们更倾向于使用带关键字参数的 dict 构造函数。前面的代码如下所示，但改为在嵌套字典中使用 Python 的 dict 对象。

```
In [15]: out = conn.echo(
    ....:     list = ['item1',
    ....:                         'item2',
    ....:                         dict(
    ....:                         key1 = 'value1',
    ....:                         key2 = dict(
    ....:                         value2 = [0, 1, 1, 2, 3]
    ....:                         )
    ....:                         )
    ....:                     ])
    ....:             )
```
NOTE: 使用 1 个参数调用了 builtin.echo。
NOTE:     参数 1: list = {'item1', 'item2',
                                (key1 = 'value1',
                                key2 = {value2 = (0, 1, 1, 2, 3)}}})

SWAT 包还包含一个名为 vl（即“值列表”）的实用函数。该函数返回一种增强型字典，使你能够快速且轻松地构建嵌套结构。它可以直接用于替换前面代码中最简单形式的 dict 调用，但也可以在动作调用之外用于构建参数列表。

vl 返回的字典对象的主要特性是，在访问键时会自动将任何键添加到字典中。例如，以下代码构建了与前一个示例相同的嵌套结构。

```
In [16]: params = swat.vl()
In [17]: params.list[0] = 'item1'
In [18]: params.list[1] = 'item2'
In [19]: params.list[2].key1 = 'value1'
In [20]: params.list[2].key2.value2 = [0, 1, 1, 2, 3]
In [21]: params
Out[21]:
{'list': {0: 'item1', 1: 'item2', 2: {'key1': 'value1', 'key2': {'value2': [0, 1, 1, 2, 3]}}}}}
```

如 Out[21] 所示，只需像访问已存在的键名和索引值一样访问它们，嵌套参数结构就会在幕后自动创建。但是，请注意，这使得通过拼写错误向结构中引入错误变得相当容易。该对象会创建带有错误的键值，因为它无法区分好的键名和坏的键名。

使用 vl 返回的特殊字典确实会创建一些可能令人惊讶的结构。如果你查看 Out[21]，你会发现 list 参数（在前一个示例中是 Python 列表）现在是一个带有整数键的字典。这种差异对 SWAT 没有影响。它会自动将带有整数键的字典转换为 Python 列表。

使用 Python 的 **运算符** 将字典作为关键字参数传递时，如下所示，我们从 echo 动作获得的输出与之前使用 vl 对象内容时相同。

```
In [22]: out = conn.echo(**params)
NOTE: builtin.echo called with 1 parameters.
NOTE:   parameter 1: list = {'item1', 'item2',
                              {key2 = {value2 = (0, 1, 1, 2, 3)},
                              key1 = 'value1'}}}
```

除了构建参数之外，你还可以使用 Python 语法来拆解参数。例如，以下代码删除 list[2].key2 参数的 value2 键。

```
In [23]: del params.list[2].key2.value2
In [24]: params
Out[24]: {'list': {0: 'item1', 1: 'item2', 2: {'key1': 'value1', 'key2': {}}}}}
```

掌握构建 CAS 动作参数的能力后，CAS 参数处理器中有一些功能可以让你的生活更轻松一些。我们将在下一节中介绍这些功能。

## 自动类型转换

到目前为止，我们使用动作期望的精确数据类型或 echo 中的任意参数来构建参数。但是，服务器上的 CAS 动作参数处理器足够灵活，可以允许传入各种类型的参数。如果可能，这些参数会在被动作使用之前转换为适当的类型。

最容易演示的类型转换形式是字符串转数值。如果动作参数接受数值，但你传入的字符串内容包含数值表示，CAS 动作处理器会解析出数值并将其发送给动作。这种行为可以在以下对 history 的动作调用中看到，history 显示动作调用历史记录。第一个调用对 first 和 last 使用整数，但第二个调用使用字符串。无论哪种情况，由于服务器端的自动转换，结果都是相同的。

```
### Using integers
In [25]: out = conn.history(first=5, last=7)
NOTE: 5: action session.sessionname / name='py-session-1',
        _apptag='UI', _messageLevel='error'; /*
(SUCCESS) */
NOTE: 6: action builtins.echo...; /* (SUCCESS) */
NOTE: 7: action builtins.echo...; /* (SUCCESS) */
```

```
### Using strings as integer values
In [26]: out = conn.history(first='5', last='7')
NOTE: 5: action session.sessionname / name='py-session-1',
        _apptag='UI', _messageLevel='error'; /*
(SUCCESS) */
NOTE: 6: action builtins.echo...; /* (SUCCESS) */
NOTE: 7: action builtins.echo...; /* (SUCCESS) */
```

尽管服务器可以在类型之间进行一些转换，但通常最好使用正确的类型。还有一种自动转换为动作调用增加了语法增强。这是将标量值参数转换为字典值。这将在下一节中描述。

## 标量参数转字典转换

在使用需要字典作为参数的动作参数时，很多时候你只使用字典中的第一个键来指定参数。例如，history 动作接受一个名为 casout 的参数。该参数指定用于存储历史记录信息的输出表。该参数的规范如下：（你可以在 IPython 中使用 conn.history? 查看参数定义。）

| 参数 | 类型 | 说明 |
|------|------|-----|
| casout | dict 或 CASTable，可选 | 指定将动作历史记录保存到输出表的设置。 |
| casout.name | 字符串或 CASTable，可选 | 指定与表关联的名称。 |
| casout.caslib | 字符串，可选 | 指定要使用的 caslib 的名称。 |
| casout.timestamp | 字符串，可选 | 指定应用于表的时间戳。请以适合你会话区域设置的形式指定值。 |
| casout.compress | 布尔值，可选 | 设置为 True 时，对表应用数据压缩。默认值：False |
| casout.replace | 布尔值，可选 | 指定是否用同名表覆盖现有表。默认值：False |

... 已截断 ...

casout 参数中的第一个键是 name，表示要创建的 CAS 表的名称。仅使用 name 键指定此参数的完整方式如下：

```
In [27]: out = conn.history(casout=dict(name='hist'))
```

这是一种非常常见的惯用法，因此服务器允许你仅给出第一个指定的键（例如 name）来指定字典值，只需使用该键的值即可。这听起来有点绕，但实际上比听起来更简单。这只是意味着，你不必使用 dict 来创建嵌套字典，而可以简单地执行以下操作：

```
In [28]: out = conn.history(casout='hist')
```

当然，如果你需要使用 casout 参数中的任何其他键，则必须使用 dict 形式。将标量值转换为字典值的这种转换在指定输入表和表的变量列表时很常见，我们将在后面看到。

现在我们已经花了一些时间在 CAS 动作的输入方面，让我们来看看输出方面。

## CAS 动作结果

到目前为止，我们所有示例都将动作调用的结果存储在变量中，但尚未对结果做任何处理。让我们从使用所有 CAS 参数类型的示例开始。

```
In [29]: out = conn.echo(
......:     boolean_true = True,
......:     boolean_false = False,
......:     double = 3.14159,
......:     int32 = 1776,
......:     int64 = 2**60,
......:     string = u'I like snowmen!\u2603',
......:     list = [u'item1', u'item2',
......:             u'item3'],
......:     dict = {'key1': 'value1',
......:             'key2': 'value2',
......:             'key3': 3}
......: )
```

显示 out 变量的内容如下：



```
In [30]: out
Out[30]:
[int32]
1776
[boolean_false]
False
[list]
['item1', 'item2', 'item3']
[boolean_true]
True
[int64]
1152921504606846976
[double]
3.14159
[string]
'I like snowmen!'
[dict]
{'key1': 'value1', 'key2': 'value2', 'key3': 3}
+ Elapsed: 0.000494s, mem: 0.0546mb
```

out 变量中保存的对象是名为 CASResults 的 Python 类的实例。CASResults 类是 collections.OrderedDict 的子类。这个类是一个类似字典的对象，它保留其中项目的顺序。如果你只想要一个普通的 Python 字典，可以按如下方式转换，但会丢失项目的顺序。

```
In [31]: dict(out)
```

```
Out[31]:
{'boolean_false': False,
 'boolean_true': True,
 'dict': {'key1': 'value1', 'key2': 'value2', 'key3': 3},
 'double': 3.14159,
 'int32': 1776,
 'int64': 1152921504606846976,
 'list': ['item1', 'item2', 'item3'],
 'string': 'I like snowmen!'}
```

无论哪种情况，你都可以像处理其他 Python 字典一样遍历和修改结果。例如，如果你想遍历项目并显式打印每个键和值，可以执行以下操作：

```
In [32]: for key, value in out.items():
    ...:     print(key)
    ...:     print(value)
    ...:     print('')
```

```
int32
1776

boolean_false
False

list
['item1', 'item2', 'item3']

boolean_true
True

int64
1152921504606846976

double
3.14159

string
I like snowmen!

dict
{'key1': 'value1', 'key3': 3, 'key2': 'value2'}
```

虽然操作返回的对象始终是 CASResults 对象，但该对象的内容完全取决于该操作的目的。它可以简单到标量的键/值对，也可以复杂到像上一节中我们的参数那样复杂的嵌套字典结构。执行分析的操作通常返回一个或多个包含结果的 DataFrame。

由于结果对象只是 Python 字典，我们假设你能够处理它们上的操作。但我们将在下一节中更深入地了解 DataFrame。

## 使用 DataFrame

CAS 操作返回的 DataFrame 是 Pandas 包中定义的 DataFrame 的扩展。大体上，两者的工作方式相同。唯一的区别是，CAS 返回的 DataFrame 包含典型 SAS 数据集中才有的额外元数据。这些元数据包括 SAS 数据格式名称、SAS 数据类型以及列和表标签等内容。

返回 DataFrame 的内置操作之一是 help。该操作返回一个 DataFrame，其中填充了服务器上安装的所有操作的名称和描述。每个操作集在结果中都有自己的键。让我们来看看 help 的一些输出。

以下代码运行 help 操作，列出返回的 CASResults 对象中的键，使用 Python 的 type 函数验证它是 SASDataFrame 对象，并显示 DataFrame 的内容（部分输出已稍作重新格式化以提高可读性）：

```
In [33]: out = conn.help()
```

```
In [34]: list(out.keys())
Out[34]:
['accessControl',
 'builtins',
 'loadStreams',
 'search',
 'session',
 'sessionProp',
 'table',
 'tutorial']
```

```
In [35]: type(out['builtins'])
Out[35]: swat.dataframe.SASDataFrame
```

```
In [36]: out['builtins']
```

| | name | description |
|---|---|---|
| 0 | addNode | 向服务器添加一台机器 |
| 1 | removeNode | 从服务器中移除一台或多台机器... |
| 2 | help | 显示操作的参数 |
| 3 | listNodes | 显示服务器使用的主机名 |
| 4 | loadActionSet | 加载用于此会话的操作集... |
| 5 | installActionSet | 在新会话中加载操作集 |
| 6 | log | 显示并修改日志级别 |
| 7 | queryActionSet | 显示是否加载了操作集 |
| 8 | queryName | 检查名称是否为操作... |
| 9 | reflect | 显示详细的参数信息... |
| 10 | serverStatus | 显示服务器状态 |
| 11 | about | 显示服务器状态 |
| 12 | shutdown | 关闭服务器 |
| 13 | userInfo | 显示你的用户信息... |
| 14 | actionSetInfo | 显示加载的生成信息... |
| 15 | history | 显示在...中运行的操作 |
| 16 | casCommon | 提供常见的参数... |
| 17 | ping | 向服务器发送单个请求... |
| 18 | echo | 将提供的参数打印到... |
| 19 | modifyQueue | 修改操作响应队列大小... |
| 20 | getLicenseInfo | 显示...的许可证信息 |
| 21 | refreshLicense | 刷新 SAS 许可证信息... |
| 22 | httpAddress | 显示服务器的 HTTP 地址... |

我们可以将此 DataFrame 存储在另一个变量中，以便更轻松地处理。与 Pandas DataFrame 类似，CASResults 对象允许你将键作为属性访问（只要键名不与现有属性或方法冲突）。这意味着我们可以通过以下任一方式访问 out 变量的 builtins 键：

```
In [37]: blt = out['builtins']
```

```
In [38]: blt = out.builtins
```

使用哪种语法取决于个人偏好。点语法更简洁一些，但括号语法适用于任何键值（包括空格或与现有属性名称冲突的情况）。通常，你可能会在交互式编程中使用属性样式语法，但括号语法更适合生产代码。

现在我们已经掌握了 DataFrame，可以对其执行典型的 DataFrame 操作，例如排序和筛选。例如，要按 name 列对 builtins 操作进行排序，可以执行以下操作。

```
In [39]: blt.sort_values('name')
```

```
Out[39]:
```

| | name | description |
|---|---|---|
| 11 | about | 显示服务器状态 |
| 14 | actionSetInfo | 显示加载的生成信息... |
| 0 | addNode | 向服务器添加一台机器 |
| 16 | casCommon | 提供常见的参数... |
| 18 | echo | 将提供的参数打印到... |
| 20 | getLicenseInfo | 显示...的许可证信息 |
| 2 | help | 显示操作的参数 |
| 15 | history | 显示在...中运行的操作 |
| 22 | httpAddress | 显示服务器的 HTTP 地址... |
| 5 | installActionSet | 在新会话中加载操作集 |
| 3 | listNodes | 显示服务器使用的主机名 |
| 4 | loadActionSet | 加载用于此会话的操作集... |
| 6 | log | 显示并修改日志级别 |
| 19 | modifyQueue | 修改操作响应队列大小... |
| 17 | ping | 向服务器发送单个请求... |
| 7 | queryActionSet | 显示是否加载了操作集 |
| 8 | queryName | 检查名称是否为操作... |
| 9 | reflect | 显示详细的参数信息... |
| 21 | refreshLicense | 刷新 SAS 许可证信息... |
| 1 | removeNode | 从服务器中移除一台或多台机器... |
| 10 | serverStatus | 显示服务器状态 |
| 12 | shutdown | 关闭服务器 |
| 13 | userInfo | 显示你的用户信息... |

如果我们想将所有输出 DataFrame 合并为一个 DataFrame，可以使用 Pandas 包中的 concat 函数。我们使用 CASResults 对象的 values 方法获取字典中的所有值（在此例中，这些值是 DataFrame）。然后使用 concat 和 ignore_index=True 选项将它们连接起来，以便为每一行创建一个新的唯一索引。

```
In [40]: import pandas as pd
```

```
In [41]: pd.concat(out.values(), ignore_index=True)
```

| | name | description |
|---|---|---|
| 0 | assumeRole | 承担一个角色 |
| 1 | dropRole | 放弃一个角色 |
| 2 | showRolesIn | 显示当前活动角色 |
| 3 | showRolesAllowed | 显示用户是其成员的角色... |
| 4 | isInRole | 显示角色是否已赋... |
| 137 | queryCaslib | 检查 caslib 是否存在 |
| 138 | partition | 分区表 |
| 139 | recordCount | 显示 Cloud... 中的行数 |
| 140 | loadDataSource | 加载一个或多个数据源接口... |
| 141 | update | 更新表中的行 |

除了结果值之外，CASResults 对象还包含有关操作返回状态的信息。我们将在下一节中介绍这一点。

## 检查 CAS 操作的返回状态

在理想世界中，我们总是能正确地为 CAS 操作提供参数，并且总能返回我们想要的结果。然而，在现实世界中，错误会发生。CASResults 对象上有几个属性可以告诉你 CAS 操作的返回状态信息。它们在以下表格中描述：



| 属性名称 | 描述 |
|---|---|
| severity | 一个整数值，指示返回状态的严重程度。状态为零表示操作在没有错误或警告的情况下运行。值为 1 表示生成了警告。值为 2 表示生成了错误。 |
| reason | 一个字符串值，指示发生的错误类。原因代码在本章后面的“详细信息”部分中描述。 |
| status | 描述发生的错误的文本消息。 |
| status_code | 一个编码整数，包含技术支持可用于帮助确定错误原因的信息。 |

除了前面描述的属性之外，messages 属性包含操作执行期间打印的任何消息。虽然您可能在操作打印消息时就看到了它们，但有时将它们放在 CASResults 对象上以便以编程方式检查会很有用。让我们使用 help 操作来获取存在的操作和不存在的操作的帮助，以查看状态信息属性的实际效果。

下面的第一个示例请求对现有操作的帮助。返回的状态属性中，数值均为零，reason 和 status 为 None。messages 属性包含服务器打印的所有消息列表。

```
In [42]: out = conn.help(action='help')
NOTE: Information for action 'builtins.help':
NOTE: The following parameters are accepted.
NOTE: Default values are shown.
NOTE: string action=NULL,
NOTE: specifies the name of the action for which you want help.
The name can be in the form
'actionSetName.actionName'
or just 'actionName'.
NOTE:   string actionSet=NULL,
NOTE:   specifies the name of the action set for which
you
  want help. This parameter is ignored if the
action
  parameter is specified.
NOTE:   boolean verbose=true
NOTE:   when set to True, provides more detail for
each parameter.
```

```
In [43]: print(out.status)
None
```

```
In [44]: out.status_code
Out[44]: 0
```

```
In [45]: print(out.reason)
None
```

```
In [46]: out.severity
Out[46]: 0
```

```
In [47]: out.messages
Out[47]: ["NOTE: Information for action 'builtins.help':",
"NOTE: The following parameters are accepted. Default
values are shown.",
'NOTE: string action=NULL,',
"NOTE: specifies the name of the action for which
you want help. The name can be in the form
'actionSetName.actionName' or just 'actionName.'",
'NOTE: string actionSet=NULL,',
'NOTE: specifies the name of the action set for
which you want help. This parameter is ignored if the
action parameter is specified.',
'NOTE: boolean verbose=true',
'NOTE: when set to True, provides more detail for
each parameter.']
```

现在让我们请求对不存在的操作的帮助。

```
In [48]: out = conn.help(action='nonexistent')
ERROR: Action 'nonexistent' was not found.
ERROR: The action stopped due to errors.
```

```
In [49]: out.status
Out[49]: 'The specified action was not found.'
```

```
In [50]: out.status_code
Out[50]: 2720406
```

```
In [51]: out.reason
Out[51]: 'abort'
```

```
In [52]: out.severity
Out[52]: 2
```

```
In [53]: out.messages
Out[53]:
["ERROR: Action 'nonexistent' was not found.",
 'ERROR: The action stopped due to errors.']
```

在这种情况下，所有属性都包含关于生成的错误的信息。您可以使用关于 CASResults 对象的这些信息，在程序中更优雅地捕获和处理错误。

如果您更愿意使用异常而不是状态代码，可以将 cas.exception_on_severity 选项设置为 1 以在警告时引发异常，或将该选项设置为 2 以在错误时引发异常。选项系统将在本章后面详细介绍。

```
In [54]: swat.set_option('cas.exception_on_severity', 2)
```

```
In [55]: try:
     out = conn.help(action='nonexistent')
     ...: except swat.SWATCASActionError as err:
     ...:     print(err.response)
     ...:     print('')
     ...:     print(err.connection)
     ...:     print('')
     ...:     # Since this action call fails before
producing
     ...:     # results, this will be empty. In actions
that
     ...:     # fail partway through, this may contain
results
....: # up to the point of failure.
....: print(err.results)
....:
ERROR: Action 'nonexistent' was not found.
ERROR: The action stopped due to errors.
CASResponse(messages=[],
disposition=CASDisposition(
 debug=0x888bfc196:TKCASA_GEN_ACTION_NOT_FOUND,
 reason=abort,
 severity=2, status='The specified action was not
found,
status_code=2720406),
performance=CASPerformance(cpu_system_time=0.0,
cpu_user_time=0.0,
data_movement_bytes=0, data_movement_time=0.0,
elapsed_time=0.000279, memory=50080,
memory_os=8441856,
memory_quota=12111872, system_cores=32,
system_nodes=1,
system_total_memory=202931654656))
CAS ('server-name.mycompany.com', 5570, 'username',
 protocol='cas', name='py-session-1',
 session='292319d5-151f-f241-b27c-c3b6a93c1814')
```

由此可见，处理 CAS 操作的结果与使用任何其他 Python 框架的工作流相同。您连接到 CAS 主机，运行 CAS 操作（可以使用关键字参数、提前构建参数，或混合使用多种方法），检查返回状态，并处理返回的类字典 CASResults 对象。

现在我们了解了工作流的基础知识，让我们看看如何将其他操作集和操作添加到 CAS 会话中。

## 使用 CAS 操作集

在前面的章节中，我们已经看到 CAS 会话可以访问多个操作集，每个操作集包含多个操作。但是，我们迄今为止看到的所有操作集在连接到 CAS 时都是自动安装的。我们尚未展示如何加载其他操作集，以便执行高级分析、机器学习、流数据分析等其他操作。

为了加载新的操作集，我们首先必须查看服务器上有哪些操作集可用。我们可以使用 actionsetinfo 操作来完成此任务。我们将使用 all=True 选项来查看服务器上安装的所有操作集，而不仅仅是当前已加载的操作集。

```
# Run the actionsetinfo action.
In [56]: asinfo = conn.actionsetinfo(all=True)
```

```
# Filter the DataFrame to contain only action sets that
# have not been loaded yet.
In [57]: asinfo = asinfo.setinfo[asinfo.setinfo.loaded ==
0]
```

```
# Create a new DataFrame with only columns between
# actionset and label.
In [58]: asinfo = asinfo.ix[:, 'actionset':'label']
```

```
In [59]: asinfo
Out[59]:
Action set information
```

| 索引 | 操作集 | 标签 |
|---|---|---|
| 0 | access | |
| 1 | aggregation | |
| 2 | astore | |
| 3 | autotune | |
| 4 | boolRule | |
| 5 | cardinality | |
| 6 | clustering | |
| 7 | decisionTree | |
| ... | ... | ... |
| 41 | svm | |
| 42 | textMining | |
| 43 | textParse | |
| 44 | transpose | |
| 45 | varReduce | |
| 46 | casfors | 服务：简单预测 |
| 47 | tkcestst | 会话测试 |
| 48 | cmpcas | |
| 59 | tkovrd | 预测覆盖 |
| 50 | qlimreg | QLIMREG CAS 操作库 |
| 51 | panel | 面板数据 |
| 52 | mdchoice | MDCHOICE CAS 操作库 |
| 53 | copula | CAS Copula 模拟操作库 |
| 54 | optimization | 优化 |
| 55 | localsearch | 本地搜索优化 |

[56 行 x 2 列]

根据您的安装和许可，列表因系统而异。一个非常有用的操作集是 simple 操作集，它应该在所有系统上自动可用。此操作集包含用于简单统计的操作，例如汇总统计（最大值、最小值、平均值等）、直方图、相关性和频率。要加载操作集，请使用 loadactionset 操作：

```
In [60]: conn.loadactionset('simple')
```

NOTE: 已添加操作集 'simple'。

Out[60]:

[actionset]

'simple'

+ 已用时间：0.0175s，用户时间：0.017s，内存：0.255mb

由此可见，此操作返回前面章节中描述的 CASResults 对象。它包含一个名为 actionset 的单个键，其中包含已加载的操作集的名称。通常，您不需要此返回值，但可以使用它来验证操作集是否已加载。如果您尝试加载出于某种原因（例如名称不正确、无许可或无授权）无法加载的操作集，则 CASResults 对象为空。





现在我们已加载 simple 动作集，可以使用常规 Python 方法获取其帮助。

```
In [61]: conn.simple?
Type: Simple
String form: <swat.cas.actions.Simple object at
0x7f3cdcf7c0f0>
File: swat/cas/actions.py
Docstring:
Analytics
```

## 动作

- simple.correlation : 生成 Pearson 积矩相关系数矩阵
- simple.crosstab : 执行单向或双向列联表分析
- simple.distinct : 计算变量列表中变量的不同值的数量
- simple.freq : 为一个或多个变量生成频数分布
- simple.groupby : 根据变量列表中变量的组合构建 BY 组
- simple.mdsummary : 计算数值变量的多维汇总统计量
- simple.numrows : 显示 Cloud Analytic Services 表中的行数
- simple.paracoord : 为变量列表中的变量生成平行坐标图
- simple.regression : 执行最高 3 阶多项式的线性回归
- simple.summary : 生成数值变量的描述性统计量，例如样本均值、样本方差、样本量、平方和等等
- simple.topk : 基于用户指定的排序顺序，返回变量列表中每个变量的前 K 个和后 K 个不同值

加载动作集后，无法卸载。保持动作集加载的开销很小，因此此问题不会产生显著影响。

加载动作集基本上就是这些。我们的系统中仍然没有数据，因此暂时无法使用任何 simple 统计动作。让我们在下一节中回顾一些关于选项和错误处理的最终细节，随后的章节将介绍加载数据并在数据集上使用分析动作的方法。

## 详细信息

我们已介绍连接到 CAS 主机、运行 CAS 动作、处理 CAS 动作结果以及加载 CAS 动作集的总体工作原理。但是，还有一些我们未涉及的细节。虽然使用 SWAT 和 CAS 并非必须这些内容，但将它们纳入您的工具箱会非常有用。

## 获取帮助

尽管我们已经介绍了从 CAS 获取帮助的方法，但这是一个值得回顾的重要主题。SWAT 包中的每个对象都使用标准 Python 方法来公开文档。这包括 Python 中的 help 函数（例如 help(swat.CAS)）、IPython 和 Jupyter 中的 ? 后缀运算符（例如 swat.CAS?），以及任何使用 Python docstrings 的其他工具。

此外，动态加载的动作集和动作也支持相同的 Python、IPython 和 Jupyter 帮助系统钩子（例如 conn.summary?）。

请记住，对 CAS 对象和 SWAT 包中其他对象进行 Tab 键补全，可以快速提醒该对象的属性和方法。

这些帮助系统钩子应足以帮助您获取有关 SWAT 包中任何对象、CAS 动作集以及 CAS 动作及其参数的信息。如果需要更详细的信息，可在 SAS 网站上的官方 SAS Viya 文档中找到。

## 处理错误

本章前面已部分讨论过 CAS 动作错误的问题。处理 CAS 动作错误有两种方法：返回代码和异常。默认行为是公开返回代码，但可以将 SWAT 配置为引发异常。对于返回代码，它们可在 CAS 动作方法返回的 CASResults 对象的 severity 属性中找到。可能的值如下表所示：

| 严重程度 | 说明 |
| --- | --- |
| 0 | 动作执行时未生成警告或错误。 |
| 1 | 生成了警告。 |
| 2 | 发生了错误。 |

除了 severity 属性外，CASResults 对象还有一个名为 reason 的属性，它是一个字符串，包含警告或错误的一般原因。可能的原因如下表所示：

| 原因 | 说明 |
| --- | --- |
| ok | 动作执行时未生成警告或错误。 |
| abort | 动作已中止。 |
| authentication | 无法验证用户凭据。 |
| authorization | 由于权限设置，动作无法访问资源。 |
| exception | 动作执行期间发生了异常。 |
| expired-token | 身份验证令牌已过期。 |
| io | 发生了输入/输出错误。 |
| memory | 内存不足。 |
| network | 网络故障。 |
| session-retry | 动作已重新启动，已返回的结果应被忽略。 |
| unknown | 原因未知。 |

最后两个需要注意的属性是 status 和 status_code。CASResults 的 status 属性包含描述动作结果的人类可读格式消息。status_code 是一个数字代码，如果需要进一步协助，可以提供给技术支持。该代码包含可能对技术支持确定问题来源有用的信息。

## 使用 CAS 动作异常

如前所述，当 CAS 动作中发生错误或警告时，SWAT 可以引发异常。这是通过在 SWAT 包中设置选项来启用的。我们尚未介绍 SWAT 选项。这将在本章下一节中介绍。但是，启用异常的最简单方法是提交以下代码：

```
In [62]: swat.options.cas.exception_on_severity = 2
```

当响应的严重程度为 2 时，这会导致 SWAT 抛出 swat.SWATCASActionError 异常。要在警告和错误时引发异常，请将选项值设置为 1。将其设置为 None 会禁用此功能。

swat.SWATCASActionError 异常包含多个属性，这些属性包含引发异常时的上下文信息。属性如下表所示：

| 属性 | 说明 |
| --- | --- |
| message | CAS 动作的格式化状态消息。 |
| response | 包含来自 CAS 主机最终响应的 CASResponse 对象。 |
| connection | 动作运行所在的 CAS 连接对象。 |
| results | 直到异常发生点的编译结果。 |

message 属性只是响应的 status 属性的同一值。response 属性是我们尚未讨论过的一个对象：CASResponse。在对 CAS 对象使用 CAS 动作方法时，不会看到此对象。它在编译 CAS 动作结果时在幕后使用，然后被丢弃。可以使用更高级的方法来遍历来自 CAS 的响应，直接处理 CASResponse 对象，但这本书将在后面部分才会讨论。目前，只需知道 CASResponse 对象具有多个属性，包括名为 disposition 的属性，该属性包含与 CASResults 对象相同的结果代码字段。

swat.SWATCASActionError 的 connection 属性包含执行动作的 CAS 连接对象。最后，results 属性包含直到该点编译的结果。通常，这是一个 CASResults 对象，但 CAS 动作方法上还有我们尚未讨论的选项，会导致其他数据值插入到该属性中。

捕获 swat.SWATCASActionError 就像捕获任何其他 Python 异常一样。您使用 try/except 块，其中 except 语句指定 swat.SWATCASActionError（或其任何父类）。在以下代码中，我们尝试获取不存在动作的帮助。动作调用被包装在 try/except 块中，其中 except 语句将异常捕获为变量 err。在 except 部分，将打印异常的 message 属性。当然，您可以使用任何其他字段以您偏好的任何方式处理异常。

```
In [63]: try:
    ...:     out = conn.help(action='nonexistent')
    ...: except swat.SWATCASActionError as err:
```



...:     print(err.message)
...:
ERROR: 操作 'nonexistent' 未找到。
ERROR: 操作因错误而停止。
未找到指定的操作。

除了 CAS 操作错误之外，使用 CAS 时还可能遇到其他类型的错误。下一节将介绍如何解决 CAS 操作参数问题。但首先，让我们将异常选项重置回默认值。

```
In [64]:
swat.options.reset_option('cas.exception_on_severity')
```

## 解决 CAS 操作参数问题

CAS 操作参数问题可能以多种形式出现：无效的参数名称、无效的参数值、参数列表嵌套不正确，等等。有时很难立即识别问题。本节为您提供一些技巧，希望能简化您对 CAS 操作参数错误的更正。

让我们从一个会产生参数错误的操作调用开始。本示例中使用的操作我们尚未介绍，但您不需要知道它们的作用，就能看出错误是什么以及如何修复它。

```
In [65]: out = conn.summary(table=dict(name='test',
...:     groupby=['var1',
'var2', 3]))
ERROR: An attempt was made to convert parameter
'table.groupby[2]' from int64 to parameter list, but the
conversion failed.
ERROR: The action stopped due to errors.
```

在前面的操作调用中，我们看到关于 table.groupby[2] 的错误。当您开始构建深度嵌套的参数结构时，可能很难确切看出消息指的是哪个元素。追踪错误的最佳工具之一是 cas.trace_actions 选项。我们尚未介绍设置 SWAT 选项的章节，但您可以提交以下代码来启用此选项：

```
In [66]: swat.set_option('cas.trace_actions', True)
```

启用此选项后，我们会看到所有操作和操作参数以与服务器错误消息匹配的形式打印出来。让我们再次运行 In [65] 中的 summary 操作。

```
In [67]: out = conn.summary(table=dict(name='test',
   ...:
       groupby=['var1',
       'var2', 3]))
[simple.summary]
  table.groupby[0] = "var1" (string)
  table.groupby[1] = "var2" (string)
  table.groupby[2] = 3 (int64)
  table.name = "test" (string)
```

ERROR: 尝试将参数 'table.groupby[2]' 从 int64 转换为参数列表，但转换失败。ERROR: 操作因错误而停止。

这次我们可以从打印输出中看到 table.groupby[2] 的值是 3。根据 summary 操作的定义，这些值必须是字符串，因此这就是错误的根源。我们现在可以进入操作调用，将 3 更改为正确的值。

如果您仍然看不出问题，最好像在指定操作参数一节中看到的那样，将参数构建与操作调用分开。让我们一次构建一个操作参数，包括错误的值。

```
In [68]: params = swat.vl()
In [69]: params.table.name = 'test'
In [70]: params.table.groupby[0] = 'var1'
In [71]: params.table.groupby[1] = 'var2'
In [72]: params.table.groupby[2] = 3
In [73]: out = conn.summary(**params)
[simple.summary]
  table.groupby[0] = "var1" (string)
  table.groupby[1] = "var2" (string)
  table.groupby[2] = 3 (int64)
  table.name = "test" (string)
```

ERROR: 尝试将参数
'table.groupby[2]' 从 int64 转换为参数列表，但
转换失败。
ERROR: 操作因错误而停止。

当然，在这种情况下，错误很明显，因为我们将其单独输入了一行。但您可能以编程方式构建的参数并不那么明显。现在，我们的参数保存在一个对象中，其语法与 cas.trace_actions 选项生成的输出以及服务器的错误消息完美映射。当我们看到此错误消息时，可以直接从 params 变量显示它，以查看问题所在并进行更正。

```
In [74]: params.table.groupby[2]
Out[74]: 3
```

```
In [75]: params.table.groupby[2] = 'var3'
```

现在让我们继续介绍剩余的错误类别。

## 处理其他错误

在 SWAT 中遇到的所有其他错误都作为 swat.SWATErrors 引发。这些错误的原因包括无法连接到 CAS 主机、内存不足错误，以及网络环境中可能发生的任何其他错误。这些错误都可以使用标准 Python 方式（在代码中使用 try/except 块）来捕获和处理。

## SWAT 选项

正如本章中多次看到的，cas.exception_on_severity 选项是更改 SWAT 包行为的一种方式。但还有许多其他选项。SWAT 的选项系统是仿照 Pandas 包的选项系统建模的。两者的大多数函数名称和行为都相同。用于获取、设置和查询选项的主要函数如下表所示。

| 函数名称 | 描述 |
|---|---|
| describe_option | 打印一个或多个选项的描述。 |
| get_option | 获取选项的当前值。 |
| set_option | 设置一个或多个选项的值。 |
| reset_option | 将一个或多个选项的值重置回默认值。 |
| option_context | 创建一个上下文管理器，使您可以在特定上下文中临时设置选项。 |

您可能首先想做的是不带参数运行 swat.describe_option。这将打印所有可用选项的描述。打印所有选项的描述可能相当冗长。此处仅显示一部分：

```
In [76]: swat.describe_option()
cas.dataset.auto_castable : boolean
    Should a column of CASTable objects be automatically
    created if a CASLib and CAS table name are columns in
    the data?
    NOTE: This applies to all except the 'tuples' format.
    [default: True] [currently: True]

cas.dataset.bygroup_as_index : boolean
    If True, any by group columns are set as the DataFrame
    index.
    [default: True] [currently: True]

cas.dataset.bygroup_collision_suffix : string
    Suffix to use on the By group column name when a By
    group column
    is also included as a data column.
    [default: _by] [currently: _by]

... truncated ...
```

如您所见，选项信息的格式与 Pandas 中的选项非常相似。描述包括选项的完整名称、预期值或数据类型、选项的简短描述、默认值和当前值。

由于我们已经使用了 cas.exception_on_severity 选项，让我们使用 describe_option 查看其描述，如下所示：

```
In [77]: swat.describe_option('cas.exception_on_severity')
cas.exception_on_severity : int or None
    Indicates the CAS action severity level at which an
exception
should be raised. None means that no exception should
be raised.
1 would raise exceptions on warnings. 2 would raise
exceptions
on errors.
[default: None] [currently: None]
```

从描述中可以看出，默认情况下，此选项设置为 None，这意味着永远不会抛出异常。当前值为 2，用于在发生错误时抛出异常。我们也可以使用 swat.get_option 获取选项的当前值，如下所示：

```
In [78]:
print(swat.get_option('cas.exception_on_severity'))
Out[78]: None
```

设置选项是使用 swat.set_option 函数完成的。该函数接受多种形式的参数。设置选项的最明确方式是将选项名称作为字符串传入，然后在下一个参数中传入选项的值。我们在设置 cas.exception_on_severity 选项时已经见过这种方式。

```
In [79]: swat.set_option('cas.exception_on_severity', 2)
```

设置选项的另一种形式仅在选项名称的最后一段（例如 cas.exception_on_severity 中的 exception_on_severity）在所有选项中唯一时才有效。如果是这种情况，则可以将该名称用作 swat.set_option 的关键字参数。以下代码与上一个示例等效：

```
In [80]: swat.set_option(exception_on_severity=2)
```

无论使用哪种形式，都可以通过一次 swat.set_option 调用设置多个选项。在第一种形式中，您只需继续将选项名称和值作为连续参数添加。在第二种形式中，您添加


附加关键字参数。此外，您可以混合使用两者。唯一需要注意的是，如果混合使用，必须先放置位置参数，就像任何 Python 函数一样。

```
In [81]: swat.set_option('cas.dataset.index_name',
 'Variable',
 ....:
 'cas.dataset.format',
 'dataframe',
 ....:
 exception_on_severity=2,
 ....:
 print_messages=False)
```

下一个函数 swat.reset_option 将选项重置回其默认值：

```
In [82]: swat.reset_option('cas.exception_on_severity')
```

```
In [83]:
print(swat.get_option('cas.exception_on_severity'))
None
```

请注意，我们在前面的代码中使用了 print 函数，因为 IPython 不会将 None 值显示为结果。尽管如此，您可以看到 cas.exception_on_severity 的值已重置回默认值 None。

与 swat.describe_option 类似，您可以指定多个要重置的选项名称。此外，不带任何参数执行 swat.reset_option 会将所有选项值重置回其默认值。

最后一个选项函数是 swat.option_context。同样，它的工作方式与 Pandas 中的对应函数完全相同。它使您能够使用 Python 的 with 语句为特定上下文指定选项设置。例如，如果我们想要为一段代码启用 CAS 操作跟踪，swat.option_context 与 Python with 语句配合使用，会设置一个环境，在上下文开始时设置选项，并在上下文结束时将其重置回先前的值。让我们使用 cas.trace_actions 选项来看看实际效果：

```
In [84]: swat.reset_option('trace_actions')
```

```
In [85]: swat.get_option('trace_actions')
Out[85]: False
```

```
In [86]: with swat.option_context('cas.trace_actions',
     True):
     ....:     print(swat.get_option('cas.trace_actions'))
     ....:
 True
```

```
In [87]: swat.get_option('cas.trace_actions')
Out[87]: False
```

如在前面的示例中所示，在运行 with 上下文之前，cas.trace_actions 为 False。当它在 with 上下文内部时，cas.trace_actions 为 True，之后它又变回了 False。swat.option_context 的参数与 swat.set_option 的工作方式相同。因此，您可以为上下文指定任意数量的选项，并且它们甚至可以在多个 with 上下文中嵌套。

## 部分选项名称匹配

如我们在 swat.set_option 和 swat.option_context 中所见，如果选项名称的最后一个片段在所有选项中是唯一的，则可以使用关键字参数。您也可以对使用位置字符串参数的选项名称使用相同的技术。此外，在所有函数中，您可以指定任意数量的尾部片段，只要它们只匹配一个选项名称。例如，以下所有代码行都等效：

```
In [88]: swat.set_option('cas.dataset.max_rows_fetched', 500)
```

```
In [89]: swat.set_option('dataset.max_rows_fetched', 500)
```

```
In [90]: swat.set_option('max_rows_fetched', 500)
```

swat.describe_option 也适用于匹配多个选项名称开头的模式。这意味着您可以通过将 cas.dataset 前缀作为参数传递给 swat.describe_option 来显示所有 cas.dataset 选项。

```
In [91]: swat.describe_option('cas.dataset')
cas.dataset.max_rows_fetched : int
The maximum number of rows to fetch with methods that
use
the table.fetch action in the background (i.e. the
head, tail,
values, etc. of CASTable).
[default: 3000] [currently: 500]
cas.dataset.auto_castable : boolean
    Should a column of CASTable objects be automatically
    created if a CASLib and CAS table name are columns in
    the data?
    NOTE: This applies to all except the 'tuples' format.
    [default: True] [currently: True]
```

此技术也适用于使用 swat.reset_option 重置一组选项。在这两种情况下，您都必须指定完整的片段名称（例如，cas.dataset），而不仅仅是任何子字符串（例如，cas.data）。

## swat.options 对象

除了 SWAT 包中的选项函数外，还有一个基于对象的接口：swat.options。这种设置选项的方法就像使用 Pandas 选项对象一样。

与不带任何参数使用 describe_option 类似，使用 Python 的 Help 系统，您也可以使用 swat.options? 显示所有选项描述。

```
In [92]: swat.options?
Type:         AttrOption
String form:  <swat.utils.config.AttrOption object at
0x269a0d0>
File:         swat/utils/config.py
Definition:   swat.options(self, *args, **kwargs)
Docstring
cas.dataset.auto_castable : boolean
    Should a column of CASTable objects be automatically
    created if a CASLib and CAS table name are columns in
    the data?
    NOTE: This applies to all except the 'tuples' format.
    [default: True] [currently: True]
cas.dataset.bygroup_as_index : boolean
    If True, any by group columns are set as the DataFrame
    index.
    [default: True] [currently: True]
cas.dataset.bygroup_collision_suffix : string
Suffix to use on the By group column name when a By
group column
is also included as a data column.
[default: _by] [currently: _by]

... truncated ...
```

还可以使用 Tab 补全来查看可用的选项。

```
In [93]: swat.options.<tab>
swat.options.cas.dataset.auto_castable
swat.options.cas.dataset.bygroup_as_index
swat.options.cas.dataset.bygroup_collision_suffix
swat.options.cas.dataset.bygroup_columns
swat.options.cas.dataset.bygroup_formatted_suffix
swat.options.cas.dataset.drop_index_name
swat.options.cas.dataset.format
swat.options.cas.dataset.index_adjustment
swat.options.cas.dataset.index_name
swat.options.cas.dataset.max_rows_fetched
swat.options.cas.exception_on_severity
swat.options.cas.hostname
swat.options.cas.port
swat.options.cas.print_messages
swat.options.cas.protocol
swat.options.cas.trace_actions
swat.options.cas.trace_ui_actions
swat.options.encoding_errors
swat.options.interactive_mode
swat.options.tkpath
```

获取选项的值就像输入 Tab 补全输出中显示的选项完整名称一样简单。

```
In [94]: swat.options.cas.trace_actions
Out[94]: False
```

设置选项就像设置任何其他 Python 变量一样。

```
In [95]: swat.options.cas.trace_actions = True
```

与 set_option 和 get_option 类似，如果选项名称的最后一个片段在所有选项中是唯一的，您可以缩短 swat.options 调用以仅包含该片段。下面通过删除选项名称中的 cas 部分来演示这一点。

```
In [96]: swat.options.trace_actions = False
```

swat.options 对象还定义了一个可调用接口，它返回一个类似于 option_context 的上下文管理器。以下与使用 with swat.option_context(...) 等效。

```
In [97]: with swat.options(trace_actions=True):
    ....:     out = conn.help(action='loadactionset')
    ....:
[builtins.help]
action = "loadactionset" (string)
```

您使用的接口纯粹是个人偏好问题。swat.options 接口唯一缺少的是重置选项的方法。为此，您必须回退到 reset_option。

除了 SWAT 选项外，CAS 服务器会话也有选项。让我们在下一节中查看这些选项。

## CAS 会话选项

CAS 主机上的会话具有可以设置的选项，以更改当前会话的某些行为。这些选项使用 setsessopt 操作设置。您可以使用 listsessopt 和 getsessopt 查看它们并获取当前值。查看所有可用选项的最佳方法是在 setsessopt 操作上使用 Python 的 Help 系统。

```
In [98]: conn.setsessopt?

...

Docstring
Sets a session option

Parameters
--------
actionmaxtime : int64, optional
specifies the maximum action time.
Default: -1
Note: Value range is -1 <= n <= 86400
apptag : string, optional
specifies the string to prefix to log messages.
Default:

caslib : string, optional
specifies the caslib name to set as the active caslib.
Default:

collate : string, optional
specifies the collating sequence for sorting.
Default: UCA
Values: MVA, UCA

fmtcaslib : string, optional
specifies the caslib where persisted format libraries
are retained.
Default: FORMATS

fmtsearch : string, optional
specifies the format library search order.
Default:

fmtsearchposition : string, optional
specifies the position in the format library list
where additions
are made.
Default: APPEND
Values: APPEND, CLEAR, INSERT, REPLACE

locale : string, optional
specifies the locale to use for sorting and
formatting.
Default: en_US

logflushtime : int64, optional
specifies the log flush time, in milliseconds. A value
of -1
indicates to flush logs after each action completes. A
value of 0
indicates to flush logs as they are produced.
Default: 100
Note: Value range is -1 <= n <= 86400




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



当我们指定要查找的 caslib 时，您会注意到我们使用了 Casuser，但没有包含括号内的用户名。可以指定用户名部分，但它主要用于在列表中区分多个 Casuser caslib。您还会注意到，caslib 名称以及 CAS 表名称均不区分大小写。此外，由于 Casuser 是我们的活动 caslib，我们根本不需要指定 caslib 选项。

```
In [5]: conn.fileinfo('data')
Out[5]:
[FileInfo]
```

| | 权限 | 所有者 | 组 | | 大小 | 加密 | 时间 |
|---|---|---|---|---|---|---|---|
| 0 | -rw-r--r- | username | users | iris.csv | 3716 | | 18Feb2016:17:25:43 |
| 1 | -rw-r--r- | username | users | cars.csv | 42177 | | 18Feb2016:17:25:49 |
| 2 | -rw-r--r- | username | users | sashelp_class.sashdat | 82136 | NONE | 19Feb2016:17:02:37 |
| 3 | -rw-r--r- | username | users | class.csv | 519 | | 14Apr2016:10:39:02 |

```
+ Elapsed: 0.0103s, user: 0.003s, sys: 0.003s, mem:
0.118mb
```

虽然可以省略 caslib 选项，但通常最好还是包含它。当您创建更大的程序并开始移动代码时，您的活动 caslib 可能不是原始程序上下文中的那个。

除了此 caslib 可访问的文件外，还可以有已加载并可供 caslib 使用的表。可以使用 tableinfo 操作查看这些表。

```
In [6]: out = conn.tableinfo()
NOTE: No tables are available in caslib CASUSER(username)
```

```
of Cloud Analytic Services.
Out[6]: + Elapsed: 0.000399s, mem: 0.0749mb
```

此时，我们没有任何已加载的表。由于我们有位于可供我们的 Casuser caslib 访问的区域中的数据文件，让我们将其中一个加载到表中。

### 将数据加载到 CAS 表中

要将 caslib 中文件的数据加载到 CAS 表中，请使用 loadtable 操作，指定文件路径和 caslib 名称。

```
In [6]: out = conn.loadtable('data/iris.csv',
caslib='casuser')
NOTE: Cloud Analytic Services made the file data/iris.csv
available as table DATA.IRIS in caslib CASUSER(username).
```

```
In [7]: out
Out[7]:
[caslib]
'CASUSER(username)'
[tableName]
'DATA.IRIS'
[casTable]
CASTable('DATA.IRIS', caslib='CASUSER(username)')
+ Elapsed: 0.109s, user: 0.075s, sys: 0.036s, mem: 64.9mb
```

您可能记得在第 2 章中，我们使用 CAS 连接对象上的 upload 方法来加载数据。该方法从客户端加载数据，而 loadtable 操作从服务器端加载文件。我们将在本章后面详细介绍 upload 方法。

loadtable 操作的结果包括表名（tableName）、caslib（caslib）和 CAS 表对象（casTable）。我们将在后面的章节中更详细地讨论 CAS 表对象。目前，让我们关注表名和 caslib 输出。

从 loadtable 操作获得的表名是生成的，并基于加载的文件名。您可以使用 casout 选项更改加载表的名称。在以下示例中，我们指定了加载表写入的名称和 caslib：

```
In [8]: out = conn.loadtable('data/iris.csv',
    caslib='casuser',
    casout=dict(name='mydata',
                caslib='casuser'))
```

注意：Cloud Analytic Services 将文件 data/iris.csv 设置为 caslib CASUSER(username) 中的表 MYDATA。

```
In [9]: out
Out[9]:
[caslib]
'CASUSER(username)'
[tableName]
'MYDATA'
[casTable]
CASTable('MYDATA', caslib='CASUSER(username)')
+ Elapsed: 0.0907s, user: 0.054s, sys: 0.039s, mem: 64.7mb
```

现在我们的数据已加载到表中，让我们从服务器请求有关表的信息。您要使用的第一个操作是 tableinfo 操作。

```
In [10]: conn.tableinfo('data.iris', caslib='casuser')
Out[10]:
[TableInfo]
    Name  Rows  Columns Encoding
CreateTimeFormatted \
0  DATA.IRIS  150   5   utf-8  02Nov2016:11:54:28
ModTimeFormatted
JavaCharSet  CreateTime   ModTime \
0 02Nov2016:11:54:28      UTF8   1.793707e+09 1.793707e+09
    Global   Repeated   View      SourceName      SourceCaslib
0       0        0        0       data/iris.csv   CASUSER(username)
    Compressed   Creator   Modifier
0       0        username
+ Elapsed: 0.00101s, user: 0.000999s, mem: 0.104mb
```

从这些结果中，我们可以看到有 5 列中的 150 行数据。另一个值得注意的字段是 Global 值。它指示表是否可以在其他 CAS 会话中查看。在我们的例子中，值为 0，因此它仅限于此会话。

现在我们对表整体有一些了解，让我们看看可以获取哪些关于列的信息。要获取 CAS 表列的信息，请使用 columninfo 操作。由于 tableinfo 操作提供表信息的广泛视图，它只需要表名和 caslib 名称。columninfo 操作稍微复杂一些，并使用字典作为表参数。

```
In [11]: out =
conn.columninfo(table=dict(name='data.iris',
     caslib='casuser'))
```

```
In [12]: out
Out[12]:
[ColumnInfo]
```

| 列 | ID | 类型 | 原始长度 | 格式化长度 | NF |
|---|---|---|---|---|---|
| sepal_length | 1 | double | 8 | 12 | |
| sepal_width | 2 | double | 8 | 12 | |
| petal_length | 3 | double | 8 | 12 | |
| petal_width | 4 | double | 8 | 12 | |
| species | 5 | varchar | 10 | 10 | |

```
+ Elapsed: 0.000751s, mem: 0.168mb
```

从此输出中，您可以看到列名、数据类型、数据大小和各种格式化信息。

现在我们了解了数据，让我们来看看数据本身。

### 在 CAS 表中显示数据

当然，表中最重要的是数据本身。我们可以使用 fetch 操作获取数据样本。在此示例中，我们使用 to=5 参数仅获取五行。

```
In [13]: conn.fetch(table=dict(name='data.iris',
    caslib='casuser'),
    to=5)
Out[13]:
[Fetch]
```

Selected Rows from Table DATA.IRIS

sepal_length sepal_width petal_length petal_width
species
0 5.1 3.5 1.4 0.2 set
1 4.9 3.0 1.4 0.2 set
2 4.7 3.2 1.3 0.2 set
3 4.6 3.1 1.5 0.2 set
4 5.0 3.6 1.4 0.2 set

请注意，除非您指定排序选项，否则返回的数据顺序不保证与数据输入时的顺序相同。这是因为数据可以分布在 CAS 网格中，而您看到的结果是网格上各节点所有结果的汇编版本。在以下代码中，我们使用 sepal_length 和 sepal_width 排序键获取数据以保证顺序。

```
In [14]: conn.fetch(table=dict(name='data.iris',
    caslib='casuser'),
    to=5,
    sortby=['sepal_length',
    'sepal_width'])
Out[14]:
[Fetch]
```

Selected Rows from Table DATA.IRIS

sepal_length sepal_width petal_length petal_width
species

| 0 | 4.3 | 3.0 | 1.1 | 0.1 | set |
| 1 | 4.4 | 2.9 | 1.4 | 0.2 | set |
| 2 | 4.4 | 3.0 | 1.3 | 0.2 | set |
| 3 | 4.4 | 3.2 | 1.3 | 0.2 | set |
| 4 | 4.5 | 2.3 | 1.3 | 0.3 | set |

+ Elapsed: 0.0171s, user: 0.014s, sys: 0.003s, mem: 8.58mb

现在我们已经看到了数据样本，让我们计算一些简单的统计信息。

### 计算简单统计信息

为了稍微激发一下您的兴趣，让我们对刚刚加载的表获取一些汇总统计信息。我们将在后面的章节中深入探讨在数据上运行操作，但加载第一组数据却不进行任何分析似乎有点可惜。让我们在表上运行 summary 操作。

```
In [15]: conn.summary(table=dict(name='data.iris',
            caslib='casuser'))
Out[15]:
[Summary]
```

### DATA.IRIS 的描述性统计信息

| 列 | 最小值 | 最大值 | N | 缺失值 | 平均值 | 求和 |
|---|---|---|---|---|---|---|
| sepal_length | 4.3 | 7.9 | 150.0 | 0.0 | 5.843333 | 876.5 |
| sepal_width | 2.0 | 4.4 | 150.0 | 0.0 | 3.054000 | 458.1 |
| petal_length | 1.0 | 6.9 | 150.0 | 0.0 | 3.758667 | 563.8 |
| petal_width | 0.1 | 2.5 | 150.0 | 0.0 | 1.198667 | 179.8 |

| 标准误差 | 方差 | USS | CSS | CV | T |
|---|---|---|---|---|---|---|
| 0.067611 | 0.685694 | 5223.85 | 102.168333 | 14.171126 | 86.42537 |
| 0.035403 | 0.188004 | 1427.05 | 28.012600 | 14.197587 | 86.26... |
| 0.144064 | 3.113179 | 2583.00 | 463.863733 | 46.942721 | 26.0... |
| 0.062312 | 0.582414 | 302.30 | 86.779733 | 63.667470 | 19.2... |

### ProbT

| 0 | 3.331256e-129 |
| 1 | 4.374977e-129 |
| 2 | 1.994305e-57 |
| 3 | 3.209704e-42 |




当你使用完表格后，可以将其从内存中移除。让我们看看下一节如何操作。

### 删除 CAS 表

如果不再需要某个表，可以使用 droptable 操作将其移除。

```
In [16]: conn.droptable('data.iris', caslib='casuser')
NOTE: Cloud Analytic Services dropped table data.iris from
caslib CASUSER(username).
Out[16]: + Elapsed: 0.000332s, mem: 0.0535mb
```

在之前的示例中，你可能见过一些在 SAS 产品中此前不可用的数据类型。CAS 拥有比传统 SAS 更丰富的数据类型集，我们将在下一节介绍这些类型。

### CAS 数据类型

在之前的示例中解析 Iris CSV 文件时，字符数据被存储为 varchar（可变宽度字符）列。这意味着值不会像固定宽度字符列那样用额外空格填充。这只是 CAS 中一种传统 SAS 不具备的新数据类型。以下是 CAS 表中可用的完整数据类型列表。

| 名称 | 描述 |
|---|---|
| Double | 8 字节 IEEE 浮点数 |
| Int32 | 32 位整数 |
| Int64 | 64 位整数 |
| DecQuad | 128 位定点小数值 |
| DecSext | 192 位定点小数值 |
| Char | 固定宽度、空格填充的 UTF-8 编码字符数据 |
| Varchar | 可变宽度 UTF-8 编码字符数据 |
| Binary | 固定宽度二进制数据 |
| Varbinary | 可变宽度二进制数据 |
| Date | CAS 日期值（32 位整数，包含自 1960 年 1 月 1 日以来的天数） |
| Time | CAS 时间值（64 位整数，包含自午夜以来的微秒数） |
| Datetime | CAS 日期时间值（64 位整数，包含自 1960 年 1 月 1 日以来的微秒数） |

有了所有这些数据类型，就可以进行更具针对性的数据处理。

### Caslib 和 CAS 表可见性

在 CAS 中，caslibs 和 CAS 表有两个作用域：会话（或本地）和全局。默认情况下，caslibs 和 CAS 表都使用会话作用域创建。这意味着它们仅在创建它们的会话中可见。如果需要跨会话使用，则需要指定表示全局作用域的参数。addcaslib 操作使用 session 参数来指示会话或全局可见性。loadtable 和 addtable 操作使用 promote 参数来指示表是否应提升到全局作用域。CAS 表也可以在创建后使用 promote 操作进行提升。但是，请注意，表的提升仅在全局 caslib 中可能。

### 活动 Caslib

如前所述，任何时候都有一个被视为活动的 caslib。活动意味着，在未附带 caslib 名称的操作中的任何表引用都被假定位于活动 caslib 中。你可以使用 caslibinfo 操作查看哪个 caslib 是活动的。在以下输出中，Casuser caslib 被标记为活动 caslib。

```
In [17]: conn.caslibinfo()
Out[17]:
[CASLibInfo]
```

| | 名称 | 类型 | 描述 |
|---|---|---|---|
| 0 | CASUSER(username) | PATH | 个人文件系统 Caslib |
| 1 | Formats | PATH | 格式 Caslib |

| | 路径 | 子目录 | 本地 | 活动 |
|---|---|---|---|---|
| 0 | /users/username/ | 1.0 | 0.0 | 1.0 |
| 1 | /bigdisk/lax/formats/ | 1.0 | 0.0 | 0.0 |

| | 个人 | 隐藏 |
|---|---|---|
| 0 | 1.0 | 0.0 |
| 1 | 0.0 | 0.0 |

+ Elapsed: 0.000427s, mem: 0.095mb

或者，你可以使用 getsessopt 操作查询 caslib 选项。

```
In [18]: conn.getsessopt('caslib')
Out[18]:
[caslib]
'CASUSER(username)'
```

+ Elapsed: 0.000268s, mem: 0.0477mb

活动 caslib 可以在使用 addcaslib 的 activeonadd 参数创建时设置，也可以随时使用 setsessopt 操作设置。

```
In [19]: conn.setsessopt(caslib='formats')
NOTE: 'Formats' is now the active caslib.
Out[19]: + Elapsed: 0.000289s, mem: 0.0948mb
```

无论哪个 caslib 是活动的，始终指定加载表所在的 caslib 通常是个好主意。这种做法有助于避免因活动 caslib 在程序的其他位置被更改而导致的错误。

在继续之前，让我们将活动 caslib 设置回 casuser。

```
In [20]: conn.setsessopt(caslib='casuser')
```

根据本章到目前为止提供的信息，你应该能够将基本数据文件加载到 CAS 中。如果你有想要分析的数据，可以跳转到涵盖你感兴趣主题的章节。但是，如果你想了解将数据导入 CAS 的其他方法，请转到下一节。

### 将数据文件上传到 CAS 表

在上一节中，我们展示了如何从基于文件的 caslib 加载数据文件。但是，如果你无法直接访问运行 CAS 服务器的文件系统，或者只是想上传客户端上存在的文件中的数据，该怎么办呢？最简单的解决方案是使用 CAS 连接上的 upload 方法。

在最简单的形式中，upload 方法只接受文件名、URL 或 Pandas DataFrame 作为参数。文件中的数据类型根据文件扩展名推断，CAS 表名会自动生成。在撰写本文时，upload 方法支持的文件类型包括 sashdat、sas7bdat、XLS、CSV、DTA、JMP 和 SPSS。请注意，使用 upload 方法加载数据时，表仅存在于内存中。文件不会存储在服务器上的任何位置。让我们从本地文件而不是服务器上的文件加载 Iris 数据集。

```
In [21]: conn.upload('/u/username/data/iris.csv')
NOTE: Cloud Analytic Services made the uploaded file
available as table IRIS in caslib Formats.
NOTE: The table IRIS has been created in caslib Formats
from binary data uploaded to Cloud Analytic Services.
Out[21]:
[caslib]
'CASUSER'
[tableName]
'IRIS'
[casTable]
CASTable('IRIS', caslib='CASUSER(username)')
+ Elapsed: 0.0683s, user: 0.038s, sys: 0.024s, mem: 48.4mb
```

如你所见，upload 方法的输出与 loadtable 操作的输出非常相似。我们会得到一个包含 caslib 名称、表名和 CAS 表对象的结果对象。现在，我们可以像在上一节中一样查询表、列和数据信息。

```
In [22]: conn.columninfo(table=dict(name='iris',
    caslib='casuser'))
Out[22]:
[ColumnInfo]

| Column | ID | Type | RawLength | FormattedLength | NF |
|---|---|---|---|---|---|
| sepal_length | 1 | double | 8 | 12 | |
| sepal_width | 2 | double | 8 | 12 | |
| petal_length | 3 | double | 8 | 12 | |
| petal_width | 4 | double | 8 | 12 | |
| species | 5 | varchar | 10 | 10 | |

+ Elapsed: 0.000707s, mem: 0.17mb
```

同样，与 loadtable 操作一样，你可以指定 casout 选项以分配不同的表名或 caslib。

```
In [23]: conn.upload('/u/username/data/iris.csv',
    casout=dict(name='iris2',
    caslib='casuser'))
NOTE: Cloud Analytic Services made the uploaded file
available as table IRIS2 in caslib CASUSER(username).
NOTE: The table IRIS2 has been created in caslib
CASUSER(username) from binary data uploaded to Cloud
Analytic Services.
Out[23]:
[caslib]

'CASUSER(username)'

[tableName]

'IRIS2'

[casTable]

CASTable('IRIS2', caslib='CASUSER(username)')

+ Elapsed: 0.0614s, user: 0.037s, sys: 0.021s, mem: 48.4mb
```

到目前为止，我们一直对 CSV 文件使用默认的数据解析参数。upload 方法为每种受支持的文件类型支持各种选项。用于指定解析选项的参数是 importoptions 参数。该参数与 loadtable 操作中的相同，因此我们可以使用 loadtable 操作的帮助来查看可用选项。以下是部分列表。

```
In [24]: conn.loadtable?
```

...

从 caslib 的数据源加载表

### 参数
=========

path : string
指定文件、目录或表名。

read ahead : 布尔值，可选
设置为 True 时，立即将表加载到内存中。
默认情况下，表在首次使用时加载到内存中。
默认值：False

importoptions : 字典，可选
指定从数据源读取表的设置。

importoptions.filetype : 字符串
默认值：auto
值：auto, hdat, csv, delimited, excel, jmp,
spss, dta,
esp, lasr, basesas, mva, xls, fmt

如果 importoptions.filetype == hdat：

    importoptions.encryptionpassword : 字符串或 blob，可选
    指定用于加密或解密存储数据的密码。

如果 importoptions.filetype == csv:

importoptions.guessrows : int64, optional
指定用于确定变量数据类型的扫描行数。指定 0 以扫描所有行。
默认值：20
注意：取值范围是 1 <= n < 9223372036854775807

importoptions.delimiter : string, optional
指定用作字段分隔符的字符。
默认值：,

importoptions.vars : list of dicts, optional
指定变量的名称、类型、格式和其他元数据。

importoptions.vars[*].name : string, optional
指定变量的名称。

importoptions.vars[*].label : string, optional
指定变量的描述性标签。

... 已省略 ...

使用先前描述的 importoptions 参数，您可以通过更改分隔符来解析制表符分隔的文件，而不是逗号分隔的文件。

```
In [25]: out = conn.upload('/u/username/data/iris.tsv',
......: importoptions=dict(filetype='csv',
......: delimiter='\t')
......: casout=dict(name='iris_tsv',
......: caslib='casuser'))
```

NOTE: Cloud Analytic Services 已将上传的文件作为表 IRIS_TSV 在 caslib CASUSER(username) 中提供。
NOTE: 表 IRIS_TSV 已在 caslib CASUSER(username) 中从上传到 Cloud Analytic Services 的二进制数据创建。

```
In [26]: out
Out[26]:
[caslib]
'CASUSER(username)'
[tableName]
'IRIS_TSV'
[casTable]
CASTable('IRIS_TSV', caslib='CASUSER(username)')
+ Elapsed: 0.0918s, user: 0.051s, sys: 0.04s, mem: 64.7mb
```

现在我们已经了解了如何上传本地文件，让我们来看看从 URL 上传数据。

### 将数据从 URL 上传到 CAS 表

从 URL 上传数据的方式与从本地文件上传数据完全相同。唯一的区别是，您将 URL 指定为 upload 方法的第一个参数。

```
In [27]: out =
conn.upload('https://raw.githubusercontent.com/'
.....: 'sassoftware/sas-viya-
programming/',
.....: 'master/data/class.csv')
NOTE: Cloud Analytic Services made the uploaded file available as table CLASS in caslib CASUSER(username).
NOTE: The table CLASS has been created in caslib CASUSER(username) from binary data uploaded to Cloud Analytic Services.
```

```
In [28]: out
Out[28]:
[caslib]
'CASUSER(username)'
[tableName]
'CLASS'
[casTable]
CASTable('CLASS', caslib='CASUSER(username)')
+ Elapsed: 0.0948s, user: 0.06s, sys: 0.035s, mem: 64.7mb
```

关于从 URL 上传数据需要注意的一点是，文件不是由 CAS 服务器下载的。URL 会被下载到客户端的临时文件中，然后上传到服务器。虽然这种上传方式又快又方便，但在使用时请牢记这一事实。

### 将数据从 Pandas DataFrame 上传到 CAS 表

如果您已将数据存储在 Pandas DataFrame 中并希望将其上传到 CAS 表，那么 upload 方法同样是最快捷、最简单的方式。在处理 DataFrame 时，您将 DataFrame 对象作为第一个参数传递给 upload 方法，而不是文件名。在以下示例中，我们首先将 CSV 文件读入 DataFrame，然后将该 DataFrame 上传到 CAS。

```
# Read the CSV file with Pandas
In [29]: import pandas as pd

In [30]: df = pd.read_csv('/u/username/data/iris.csv')

# Quick check of data values
In [31]: df.head()
Out[31]:
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

```
# Upload the DataFrame
```

```
In [32]: conn.upload(df)
NOTE: Cloud Analytic Services made the uploaded file available as table TMPWZJKVO_1 in caslib CASUSER(username).
NOTE: The table TMPWZJKVO_1 has been created in caslib CASUSER(username) from binary data uploaded to Cloud Analytic Services.
Out[32]:
[caslib]
'CASUSER(username)'
[tableName]
'TMPWZJKVO_1'
[casTable]
CASTable('TMPWZJKVO_1', caslib='CASUSER(username)')
+ Elapsed: 0.0897s, user: 0.059s, sys: 0.031s, mem: 64.7mb
```

```
In [33]: conn.fetch(table=dict(name='TMPWZJKVO_1',
.....:
             caslib='casuser'), to=5)
Out[33]:
[Fetch]
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

您会发现，在 DataFrame 的情况下，表名始终是自动生成的，因为无法从文件名推断。当然，您始终可以使用 upload 方法的 casout 参数手动指定名称。

由于可以直接从 Pandas DataFrame 上传数据，您可以使用任何 Pandas 数据读取器来构建数据，然后将结果推送到 CAS。但是，尽管 DataFrame 上传器是上传数据的简单方法，但它也存在局限性。上传 DataFrame 时，它会先导出为 CSV，然后上传 CSV 文件。这对于字符和数值数据工作正常，但如果您的数据包含日期或时间，后台调用的 loadtable 操作始终会将它们视为字符数据。可以创建更自定义的数据加载器。这是下一节的主题。

### 使用数据消息处理程序

如果无法使用 loadtable 操作或 upload 方法等更简单的方法正确上传数据，您可能需要使用称为数据消息处理程序的更强大技术。数据消息处理程序是 Python 类，可以处理 CAS 服务器对数据批次的请求。在调用 addtable 操作时使用数据消息处理程序类。它们设置变量属性列表，并响应服务器对数据块的请求。

尽管数据消息处理程序比 upload 方法更强大，但它们仅适用于 CAS 的二进制协议。您无法将它们与 REST 接口一起使用。如果使用 REST 接口，则必须继续使用 upload 方法，或使用 loadtable 操作加载服务器端表。

SWAT 包包含三个主要的数据消息处理程序类：CASDataMsgHandler、PandasDataFrame 和 DBAPI。CASDataMsgHandler 类是一个抽象类，这意味着它不打算直接使用。它仅用作子类来创建具体的数据消息处理程序类，例如 PandasDataFrame 和 DBAPI。

正如您可能从名称中猜到的那样，PandasDataFrame 数据消息处理程序类支持 Pandas DataFrame 对象，而 DBAPI 数据消息处理程序类支持符合 DB-API 2.0 标准的数据库连接对象。PandasDataFrame 类有多个子类，对应于 Pandas 包提供的许多解析器和数据库连接。这些包括 CSV、Text、HTML、Excel、JSON、SQLQuery、SQLTable 和 Clipboard。这些类是方便的类，将数据解析和数据上传捆绑在一个类中。您也可以使用 Pandas 解析器创建自己的 DataFrame，然后使用通用的 PandasDataFrame 类上传结果。

所有数据消息处理程序类都包含在 swat.cas.datamsghandlers 包中。这需要输入的内容相当多，因此我们将按如下方式导入它，以便可以使用 dmh 别名。

```
In [34]: from swat.cas import datamsghandlers as dmh
```

要查看可用的数据消息处理程序类，可以使用 Python 的 __subclasses__ 方法。请注意，此方法仅打印直接子类。因此，您还必须遍历子类，以查看所有类。

```
In [35]: dmh.CASDataMsgHandler.__subclasses__()
Out[35]: [swat.cas.datamsghandlers.PandasDataFrame,
 swat.cas.datamsghandlers.DBAPI]
```

```
In [36]: dmh.PandasDataFrame.__subclasses__()
Out[36]:
[swat.cas.datamsghandlers.SQLTable,
 swat.cas.datamsghandlers.CSV,
 swat.cas.datamsghandlers.Text,
 swat.cas.datamsghandlers.JSON,
 swat.cas.datamsghandlers.HTML,
 swat.cas.datamsghandlers.SAS7BDAT,
 swat.cas.datamsghandlers.Clipboard,
 swat.cas.datamsghandlers.Excel,
 swat.cas.datamsghandlers.SQLQuery]
```

我们已经练习了加载 CSV 数据类型。现在让我们在下一个示例中看看另一种数据类型：HTML。

### HTML 数据消息处理程序

在此示例中，我们将查看从 HTML 文件加载数据。我们使用的 URL 是 https://www.fdic.gov/bank/individual/failed/banklist.html。该文档包含一个关于自 2000 年 10 月 1 日以来倒闭银行的详细信息表。这是一个特别好的示例，因为该表中的数据包括字符、数值和基于日期的列。




### 失败银行列表

FDIC 通常被指定为失败银行的清算人。本页面包含这些银行客户和供应商的有用信息。这包括有关收购银行（如适用）的信息、您的账户和贷款受到的影响，以及供应商如何针对清算程序提出索赔。失败金融机构联系人搜索显示与失败银行相关的联系人信息。此列表包括自 2000 年 10 月 1 日以来失败的银行。要搜索本页面上列出的银行之前失败的银行，请访问此链接：故障和援助交易。单击标题旁边的任意项以按升序或降序排序。显示 25 条条目 下载数据

| # | 银行名称 | 城市 | 州 | 证书编号 | 收购机构 | 关闭日期 | 更新日期 |
|---|---|---|---|---|---|---|---|
| 1 | Allied Bank | Mulberry | AR | 91 | Today's Bank | 2016 年 9 月 23 日 | 2016 年 11 月 17 日 |
| 2 | The Woodlands Banking Company | Woodlands | GA | 11207 | United Bank | 2016 年 8 月 19 日 | 2016 年 11 月 17 日 |
| 3 | First CornerStone Bank | King of Prussia | PA | 35312 | First-Citizens Bank & Trust Company | 2016 年 5 月 6 日 | 2016 年 9 月 8 日 |
| 4 | Trust Company Bank | Memphis | TN | 9066 | The Bank of Fayette County | 2016 年 4 月 29 日 | 2016 年 9 月 9 日 |
| 5 | North Milwaukee State Bank | Milwaukee | WI | 20364 | First-Citizens Bank & Trust Company | 2016 年 3 月 11 日 | 2016 年 6 月 16 日 |
| 6 | Hometown National Bank | Longview | WA | 35196 | Twin City Bank | 2015 年 10 月 2 日 | 2016 年 4 月 13 日 |
| 7 | The Bank of Georgia | Peachtree City | GA | 35259 | Fidelity Bank | 2015 年 10 月 2 日 | 2016 年 10 月 24 日 |
| 8 | Premier Bank | Denver | CO | 34112 | United Fidelity Bank, fsb | 2015 年 7 月 10 日 | 2016 年 8 月 17 日 |
| 9 | Edgebrook Bank | Chicago | IL | 57772 | Republic Bank of Chicago | 2015 年 5 月 8 日 | 2016 年 7 月 12 日 |
| 10 | Doral Bank | San Juan | PR | 32102 | Banco Popular de Puerto Rico | 2015 年 2 月 27 日 | 2015 年 5 月 13 日 |
| 11 | CapSouth Bank, D.B.A Trust Company | Atlanta | GA | 33938 | First-Citizens Bank & Trust Company | 2015 年 2 月 13 日 | 2015 年 4 月 21 日 |

HTML 数据消息处理程序有一个选项，用于指定应读取文件中的哪个表。在此示例中，银行信息的数据表恰好是文件中的第一个表。要使用 HTML 数据消息处理程序，请使用 HTML 文件的 URL 作为第一个参数来创建其实例。我们还指定 index=0 作为要加载的表的索引，这也是默认值。

```
In [37]: htmlldm = dmh.HTML('https://www.fdic.gov/bank/'
+
...... 'individual/failed/banklist.html'
...... index=0)
```

现在我们有了一个绑定到某些数据的数据消息处理程序实例，可以将其与 addtable 操作一起使用，以将数据上传到 CAS。addtable 操作采用各种描述数据的参数。这些参数由数据消息处理程序类生成。由于 addtable 操作可能不是唯一使用数据消息的操作，因此数据消息处理程序类被设置为支持各种参数集。addtable 操作的参数在 htmlldm.args.addtable 属性中访问。

```
In [38]: htmlldm.args.addtable
Out[38]:
```

```
{'datamsghandler': <swat.cas.datamsghandlers.HTML at
0x7f4d4ba20da20>,
'reclen': 104,
'vars': [{'length': 16,
'name': 'Bank Name',
'offset': 0,
'rtype': 'CHAR',
'type': 'VARCHAR'},
{'length': 16,
'name': 'City',
'offset': 16,
'rtype': 'CHAR',
'type': 'VARCHAR'},
{'length': 16,
'name': 'ST',
'offset': 32,
'rtype': 'CHAR',
'type': 'VARCHAR'},
{'length': 8,
'name': 'CERT',
'offset': 48,
'rtype': 'NUMERIC',
'type': 'INT64'},
{'length': 16,
'name': 'Acquiring Institution',
'offset': 56,
'rtype': 'CHAR',
'type': 'VARCHAR'},
{'length': 16,
'name': 'Closing Date',
'offset': 72,
'rtype': 'CHAR',
'type': 'VARCHAR'},
{'length': 16,
'name': 'Updated Date',
'offset': 88,
'rtype': 'CHAR',
'type': 'VARCHAR'}]}
```

从前面的冗长列表中可以看到，生成了大量信息来描述上传到 CAS 的列。您还可能注意到，此代码中的列可能比 HTML 表中显示的列更多。这是因为 HTML 表中的某些列被 CSS（层叠样式表）规则隐藏了。尽管这些列在视图中被隐藏，但它们仍然存在于 HTML 表中，并由 Pandas 解析。

要使用这些生成的参数，我们可以利用 Python ** 运算符，它将字典展开为方法调用中的关键字参数。由于我们使用的是 addtable 操作，调用方式如下所示。请注意，我们还必须为表指定一个名称，并且还要指定一个 caslib 名称，以明确表应该创建的位置。

```
In [39]: out = conn.addtable(table='banklist',
caslib='casuser',
......:
**htmlldm.args.addtable)
```

```
In [40]: out
Out[40]:
[caslib]
'CASUSER(username)'

[tableName]
'BANKLIST'

[casTable]
CASTable('BANKLIST', caslib='CASUSER(username)')

+ Elapsed: 0.109s, user: 0.003s, mem: 0.56mb
```

addtable 操作的输出与 loadtable 操作的输出类似。我们在结果中得到一个表名、一个 caslib 名称和一个 CASTable 对象。现在我们已将表加载到 CAS，可以查询它以验证其是否按预期加载。

```
In [41]: conn.columninfo(table=dict(name='banklist',
......:
caslib='casuser'))
Out[41]:
[ColumnInfo]
```

| | 列 | ID | 类型 | 原始长度 | 格式 |
|---|---|---|---|---|---|
| 0 | Bank Name | 1 | varchar | 90 | 90 |
| 1 | City | 2 | varchar | | 17 |
| 2 | ST | 3 | varchar | | 2 |
| 3 | CERT | 4 | int64 | | 8 |
| 4 | Acquiring Institution | 5 | varchar | 65 | 65 |
| 5 | Closing Date | 6 | varchar | 18 | 18 |
| 6 | Updated Date | 7 | varchar | 18 | 18 |

| | NFL | NFD |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 0 | 0 |
| 5 | 0 | 0 |
| 6 | 0 | 0 |

+ Elapsed: 0.000628s, mem: 0.172mb

您可能注意到，即使是 Pandas 也未自动检测日期列。您可以使用 Pandas HTML 读取器的 parse_dates 选项来指定在数据中查找日期的位置。在此示例中，日期列是第 5 列和第 6 列。在我们的数据消息处理程序参数中，我们添加 parse_dates=[5, 6] 以便正确输入日期列。

此外，为了重新加载数据，必须创建一个新的数据消息处理程序对象。一旦数据消息处理程序中的数据被耗尽，就不能再次使用它。

```
In [42]: htmlldm = dmh.HTML('https://www.fdic.gov/bank/' +
...... 'individual/failed/banklist.html'
...... index=0, parse_dates=[5, 6])
```

```
In [43]: out = conn.addtable(table='banklist',
caslib='casuser',
...... replace=True,
...... **htmlldm.args.addtable)
```

```
In [44]: conn.columninfo(table=dict(name='banklist',
 .....:
 caslib='casuser'))
```

| | 列 | ID | 类型 | 原始长度 | 格式 |
|---|---|---|---|---|---|
| 0 | Bank Name | 1 | varchar | 90 | 90 |
| 1 | City | 2 | varchar | | 17 |
| 2 | ST | 3 | varchar | | 2 |
| 3 | CERT | 4 | int64 | | 8 |
| 4 | Acquiring Institution | 5 | varchar | 65 | 65 |
| 5 | Closing Date | 6 | datetime | 8 | 20 |
| 6 | Updated Date | 7 | datetime | 8 | 20 |

| | NFL | NFD |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 0 | 0 |
| 5 | 0 | 0 |
| 6 | 0 | 0 |

+ Elapsed: 0.000638s, user: 0.001s, mem: 0.175mb

关于前面的输出，有几点需要注意。首先，第 5 列和第 6 列现在具有 datetime 类型和 DATETIME 格式。我们知道我们的日期解析选项生效了。其次，请注意我们第二次调用 addtable 操作中的 replace=True 选项。如果 CAS 中已存在具有给定名称的表，则会收到错误并且现有表不会被覆盖。为了使 addtable 操作覆盖现有表，必须提供 replace=True 选项。

我们可以获取数据样本以验证其是否正确。我们在 fetch 调用中指定 sastypes=False，以便以尽可能丰富的形式返回数据。

```
In [45]: conn.fetch(table=dict(name='banklist',
 .....:
 caslib='casuser'),
```





```
...: astype=False, to=3)
Out[45]:
[[Fetch]]

Selected Rows from Table BANKLIST

Bank
Name City ST CERT \\
0 Allied Bank Mulberry AR 91
1 The Woodbury Banking Company Woodbury GA 11297
2 First CornerStone Bank King of Prussia PA 35312

Acquiring Institution Closing Date Updated Date
0 Today's Bank 2016-09-23 2016-10-17
1 United Bank 2016-08-1 2016-10-17
19 First-Citizens Bank & Trust Company 2016-05-2 2016-09-06

+ Elapsed: 0.00369s, user: 0.001s, sys: 0.001s, mem: 1.69mb
```

除了 parse_dates 选项之外，您还可以指定任何处理解析的 Pandas read_html 选项，例如 header、index_col、thousands、encoding 等等。

现在我们已经看到了数据消息处理程序工作原理的一个示例，让我们来看一个可能很受欢迎的示例：Excel。

### Excel 数据消息处理程序

Excel 数据消息处理程序的工作方式与 HTML 数据消息处理程序类似。唯一的区别是，它在“底层”使用 Pandas read_excel 函数，而不是 read_html 函数。在此示例中，我们使用 USDA 网站上的 2014 年作物年度灾害声明：

http://www.fsa.usda.gov/Internet/FSA_File/disaster_cty_list_ytd_14.xls

![](img/69849ce92238e837aae657650debea64_117_0.png)

与前一个示例中的 HTML 类似，此文件包含混合的数据类型。

我们首先创建一个数据消息处理程序对象，就像在 HTML 部分中所做的那样。

```
In [46]: exceldmh =
dmh.Excel('http://www.fsa.usda.gov/Internet/' +
    'FSA_File/disaster_cty_list_ytd_14.xls')
```

现在我们可以使用 addtable 操作将表添加到服务器。

```
In [47]: out = conn.addtable(table='crops',
    caslib='casuser',
    **exceldmh.args.addtable)
```

```
In [48]: out
Out[48]:
[caslib]
'CASUSER(username) '
[tableName]
'CROPS'

[casTable]

CASTable('CROPS', caslib='CASUSER(username)')

+ Elapsed: 0.992s, user: 0.007s, sys: 0.013s, mem: 2.83mb
```

以下是对生成的表执行 columninfo 操作的部分输出：

```
In [49]: conn.columninfo(table=dict(name='crops',
caslib='casuser'))
Out[49]:
[ColumnInfo]
```

| | 列 | ID | 类型 | 原始长度 |
|---|---|---|---|---|
| 0 | FIPS | 1 | int64 | 8 |
| 1 | 县 | 2 | varchar | 17 |
| 2 | 州 | 3 | varchar | 14 |
| 3 | 指定代码 | 4 | int64 | 8 |
| 4 | 指定编号 | 5 | varchar | 5 |
| 5 | 干旱 | 6 | int64 | 8 |
| 6 | 洪水，突发洪水 | 7 | int64 | 8 |
| .. | ... | ... | ... | ... |
| 28 | 批准日期 | 29 | varchar | 0 |
| 29 | 开始日期 | 30 | datetime | 8 |
| 30 | 结束日期 | 31 | varchar | 10 |
| 31 | 灾害描述 | 32 | varchar | 251 |
| 32 | 作物灾害年份 | 33 | int64 | 8 |
| 33 | Unnamed: 33 | 34 | varchar | 101 |
| 34 | Unnamed: 34 | 35 | double | 8 |

| | 格式化长度 | 格式 | NFL | NFD |
|---|---|---|---|---|
| 0 | 12 | | 0 | 0 |
| 1 | 17 | | 0 | 0 |
| 2 | 14 | | 0 | 0 |
| 3 | 12 | | 0 | 0 |
| 4 | 5 | | 0 | 0 |
| 5 | 12 | | 0 | 0 |
| 6 | 12 | | 0 | 0 |
| .. | ... | ... | ... | ... |
| 28 | 0 | | 0 | 0 |
| 29 | 20 | DATETIME | 0 | 0 |
| 30 | 10 | | 0 | 0 |
| 31 | 251 | | 0 | 0 |
| 32 | 12 | | 0 | 0 |
| 33 | 101 | | 0 | 0 |
| 34 | 12 | | 0 | 0 |

```
[35 rows x 8 columns]

+ Elapsed: 0.00075s, user: 0.001s, mem: 0.166mb
```

您可以看到，与 HTML 不同，datetime 列已被自动检测并放入正确的列类型。同样，您可以将任何 Pandas read_excel 参数传递给 Excel 数据消息处理程序以修改解析行为。

如果您已经有 Pandas DataFrame，或者只是想直接使用 Pandas 文件读取函数，可以继续学习 PandasDataFrame 数据消息处理程序。

### PandasDataFrame 数据消息处理程序

SWAT 提供的大多数数据消息处理程序都是 PandasDataFrame 数据消息处理程序类的子类。此数据消息处理程序类处理计算 CAS 数据类型、构建数据缓冲区并将其传递给服务器的所有工作。子类只需将数据解析为 Pandas DataFrame，然后将其传递给 PandasDataFrame 类以处理向服务器传输数据。与使用便捷类不同，让我们直接使用 PandasDataFrame 类。

为了让您了解 Excel 数据消息处理程序背后的工作原理，让我们重复上一节的示例，但亲自解析 Excel 文件，然后将结果传递给 PandasDataFrame。此练习有助于了解如何编写自己的数据消息处理程序。

在以下示例中，我们首先将 Excel 文件解析为 DataFrame，然后将其加载到 CAS。

```
# Import Pandas
In [50]: import pandas as pd
```

```
# Read the Excel file into a DataFrame
In [51]: exceldf =
pd.read_excel('http://www.fsa.usda.gov/Internet/' +
'FSA_File/disaster_cty_list_ytd_14.xls')
```

```
# Create a PandasDataFrame data message handler
In [52]: exceldmh = dmh.PandasDataFrame(exceldf)
```

```
# Add the table to the server
In [53]: out = conn.addtable(table='crops_df',
caslib='casuser',
*exceldmh.args.addtable)
```

```
In [54]: out
Out[54]:
[caslib]
'CASUSER(username)'
[tableName]
'CROPS_DF'
[casTable]
CASTable('CROPS_DF', caslib='CASUSER(username)')
+ Elapsed: 0.993s, user: 0.032s, sys: 0.006s, mem: 3.07mb
```

如您所见，亲自解析 Excel 涉及几个额外步骤。但是，PandasDataFrame 数据消息处理程序为您提供了强大的功能，因为您可以将任何 DataFrame 传递给它以在服务器上加载，无论其来源如何。

除了文件和 URL 之外，Pandas DataFrames 还有其他方法可用于从数据库导入数据。我们将在下一节中探讨这些技术。

### 将数据消息处理程序与数据库一起使用

Pandas 包含一些用于从数据库导入数据的方法，包括 read_sql_table 和 read_sql_query。这些方法分别用于 SQLTable 和 SQLQuery 数据消息处理程序类。演示数据库连接性的最简单方法是使用 SQLite。SQLite 是一个自包含的 SQL 数据库引擎，无需配置或设置。它可以“开箱即用”。

在此示例中，我们再次使用 Iris 数据集。但是，在此情况下，我们将数据加载到 SQLite 数据库中，然后使用 SQLTable 和 SQLQuery 数据消息处理程序从数据库加载数据。当然，Python 支持许多其他商业和非商业数据库，因此此相同过程也适用于那些数据库。

```
# Import csv parser and sqlite3
In [55]: import csv

In [56]: import sqlite3
```

```
# Create an in-memory database
In [57]: sqlc = sqlite3.connect('iris.db')

In [58]: cur = sqlc.cursor()
```

```
# Define the table
In [59]: cur.execute('''CREATE TABLE iris (sepal_length
REAL,
sepal_width
REAL,
petal_length
REAL,
petal_width
REAL,
species
CHAR(10));''')
Out[59]: <sqlite3.Cursor at 0x7fbf3eedd810>
```

```
# Parse the iris CSV file and format it as tuples
In [60]: with open('/u/username/data/iris.csv', 'r') as iris:
    data = csv.DictReader(iris)
    rows = [(x['sepal_length'],
            x['sepal_width'],
            x['petal_length'],
            x['petal_width'],
            x['species']) for x in data]
```

```
# Load the data into the database
In [61]: cur.executemany('''INSERT INTO iris
(sepal_length,
sepal_width,
petal_length,
petal_width,
species)
VALUES (?, ?, ?, ?, ?);''',
rows)
Out[61]: <sqlite3.Cursor at 0x7fbf3eedd810>
```

```
In [62]: sqlc.commit()

# Verify that the data looks correct
In [63]: cur.execute('SELECT * from iris')
Out[63]: <sqlite3.Cursor at 0x7fbf3b9afb90>
```

```
In [64]: cur.fetchmany(5)
Out[64]:
[(5.1, 3.5, 1.4, 0.2, 'setosa'),
 (4.9, 3.0, 1.4, 0.2, 'setosa'),
 (4.7, 3.2, 1.3, 0.2, 'setosa'),
 (4.6, 3.1, 1.5, 0.2, 'setosa'),
 (5.0, 3.6, 1.4, 0.2, 'setosa')]
```

现在我们有了一个包含表的数据库，可以使用 SQLite 数据消息处理程序连接到该表并将 iris 表加载到 CAS。为此，我们需要创建一个 SQLAlchemy 引擎。然后，将该引擎和表名传递给 SQLiteTable。

```
# Create the SQLAlchemy database engine
In [65]: eng =
    dmh.SQLTable.create_engine('sqlite:///iris.db')

# Create the data message handler
In [66]: sqldmh = dmh.SQLTable('iris', eng)

# Load the database table into CAS
In [67]: out = conn.addtable(table='iris_sql',
    caslib='casuser',
    *sqldmh.args.addtable)
```





```python
In [68]: out
Out[68]:
[caslib]
'CASUSER(username)'
[tableName]
'IRIS_SQL'
[casTable]
CASTable('IRIS_SQL', caslib='CASUSER(username)')
+ Elapsed: 0.0585s, user: 0.002s, mem: 0.239mb
```

```python
# Reality check the data in the server
```

```python
In [69]: conn.columninfo(table=dict(name='iris_sql',
...:
caslib='casuser'))
Out[69]:
[ColumnInfo]
```

| 列 | ID | 类型 | 原始长度 | 格式化长度 | NF |
| :--- | :--- | :--- | :--- | :--- | :--- |
| sepal_length | 1 | double | 8 | 12 | |
| sepal_width | 2 | double | 8 | 12 | |
| petal_length | 3 | double | 8 | 12 | |
| petal_width | 4 | double | 8 | 12 | |
| species | 5 | varchar | 10 | 10 | |

+ 已用时间: 0.000665s, 内存: 0.155mb

```python
In [70]: conn.fetch(table=dict(name='iris_sql',
...:
caslib='casuser'), to=5)
Out[70]:
[Fetch]
Selected Rows from Table IRIS_SQL
```

| 索引 | sepal_length | sepal_width | petal_length | petal_width | species |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | set |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | set |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | set |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | set |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | set |

+ 已用时间: 0.00278s, 用户: 0.002s, 内存: 1.62mb

使用 SQLQuery 数据消息处理器，我们可以加载数据库中 SELECT 语句的结果。结果可能是表的子集，也可能是复杂合并操作的结果。由于我们的示例数据库中只有一个表，我们将仅使用 WHERE 子句对数据进行子集化，然后将数据上传到 CAS。

```python
# Set up the SQLQuery data message handler with a query
In [71]: sqldmh = dmh.SQLQuery('''SELECT * FROM iris
...:
WHERE species =
"versicolor"
...:
AND sepal_length > 6.6''',
eng)
```

```python
# Load the query result into CAS
In [72]: out = conn.addtable(table='iris_sql2',
caslib='casuser',
...: **sqldmh.args.addtable)
```

```python
In [73]: out
Out[73]:
[caslib]
'CASUSER(username)'
[tableName]
'IRIS_SQL2'
[casTable]
CASTable('IRIS_SQL2', caslib='CASUSER(username)')
```

+ 已用时间: 0.0121s, 用户: 0.001s, 内存: 0.212mb

```python
# Reality check the result
In [74]: conn.fetch(table=dict(name='iris_sql2',
...: caslib='casuser'))
```

```python
Out[74]:
[Fetch]
```

### 来自表 IRIS_SQL2 的选定行

| sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|
| 7.0 | 3.2 | 4.7 | 1.4 | ver |
| 6.9 | 3.1 | 4.9 | 1.5 | ver |
| 6.7 | 3.1 | 4.4 | 1.4 | ver |
| 6.8 | 2.8 | 4.8 | 1.4 | ver |
| 6.7 | 3.0 | 5.0 | 1.7 | ver |
| 6.7 | 3.1 | 4.7 | 1.5 | ver |

+ 已用时间: 0.00379s, 用户: 0.003s, 系统: 0.001s, 内存: 1.58mb

到目前为止，我们所看过的所有数据消息处理器在后台都使用 Pandas DataFrame。这意味着所有数据在发送到 CAS 之前都会先加载到内存中。对于小型表，这不是问题。但如果要加载大量数据，可能会遇到问题。

有一种数据消息处理器可以从符合 Python DB-API 2.0 标准的数据库将数据加载到 CAS，同时每次仅从数据库加载一个缓冲区的数据。这将是下一节的主题。

### 将数据库数据流式传输到 CAS 表中

DBAPI 数据消息处理器加载数据的方式与之前讨论的所有数据消息处理器略有不同。它连接到数据库，并请求足够填充一个缓冲区以传递给 CAS 的数据。然后，它将数据发送到 CAS，并用数据库中的下一组数据重新填充缓冲区。它会填充并重新填充缓冲区，直到查询中的所有数据都用完为止。这种数据加载方法防止数据消息处理器在将数据加载到 CAS 之前将所有数据存储在内存中。

在下面的代码中，我们加载之前创建的 SQLite 数据库，并在游标上执行查询。SQLite 模块和游标用于创建 DBAPI 数据消息处理器实例。然后，与所有其他数据消息处理器一样，数据消息处理器用于生成 addtable 操作的参数。

```python
# Import SQLite package and load database
```

```python
In [75]: import sqlite3

In [76]: sqlc = sqlite3.connect('iris.db')

# Perform query
In [77]: c = sqlc.cursor()

In [78]: c.execute('SELECT * FROM iris')
Out[78]: <sqlite3.Cursor at 0x7f44b98f3030>
```

```python
# Create data message handler with the current query
In [79]: dbdmh = dmh.DBAPI(sqlite3, c, nrecs=10)
```

```python
# Upload the data to the server
In [80]: conn.addtable(table='iris_db', caslib='casuser',
...:     **dbdmh.args.addtable)
Out[80]:
[caslib]
'CASUSER(username)'
[tableName]
'IRIS_DB'
[casTable]
CASTable('IRIS_DB', caslib='CASUSER(username)')
+ Elapsed: 0.0462s, user: 0.003s, mem: 0.239mb
```

```python
# Reality check the data
In [81]: conn.columninfo(table=dict(name='iris_db',
...:     caslib='casuser'))
Out[81]:
[ColumnInfo]
```

| | 列 | ID | 类型 | 原始长度 | 格式化长度 | NF |
|---|---|---|---|---|---|---|
| 0 | sepal_length | 1 | double | 8 | 12 | |
| 1 | sepal_width | 2 | double | 8 | 12 | |
| 2 | petal_length | 3 | double | 8 | 12 | |
| 3 | petal_width | 4 | double | 8 | 12 | |
| 4 | species | 5 | varchar | 10 | 10 | |

+ 已用时间: 0.000766s, 用户: 0.001s, 内存: 0.173mb

```python
In [82]: conn.fetch(table=dict(name='iris_db',
 caslib='casuser'), to=5)
```

```python
Out[82]:
```

```python
[Fetch]
```

### 来自表 IRIS_DB 的选定行

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | set |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | set |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | set |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | set |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | set |

+ 已用时间: 0.00347s, 用户: 0.003s, 内存: 1.58mb

您可能注意到，在前面的代码中，创建 DBAPI 数据消息处理器时，我们指定了 nrecs 关键字参数。该参数适用于所有数据消息处理器类，用于指定要包含在发送到 CAS 的缓冲区中的记录数。在此示例中，它还指定在将数据发送到 CAS 之前，一次可以在内存中存储的数据库行数。您可以根据需要调整此值，但大多数情况下默认值即可。

虽然使用此方法可以将所需的任意数据量流式传输到 CAS，但如果数据量非常大，此方法可能不是最佳方式。从数据库获取值、将其转换为 Python 对象、将其转换为 CAS 可读的格式，然后上传它们，存在大量开销。只有您自己可以决定前几节中描述的任何方法是否适合您的用例。

在本章中，我们迄今已介绍了从常见数据格式将数据上传到 CAS 的方法。如果您有想要从不太常见的来源访问的数据，可能需要考虑编写自定义数据消息处理器。这将在下一节中介绍。

### 编写您自己的数据消息处理器

尽管大多数人都能使用提供的数据消息处理器类满足需求，但您可能拥有想要用于将数据加载到 CAS 的自定义数据格式或不受支持的数据库。首先需要决定的是，使用基于 Python 的数据消息处理器是否是合适的选择。如前一节所述，将数据转换为 Python 对象及其逆转换存在大量开销，此外 Python 的循环结构也有性能限制。因此，如果您有大量数据需要移动到 CAS，可能需要考虑将其导出为 CSV 或其他可复制到服务器并通过 loadtable 操作加载的常见格式。但是，如果您为此技术拥有合理数量的数据，并且只是想要一种从 Python 加载自定义数据的方法，那么编写自己的数据消息处理器可能正是您要找的解决方案。

编写自定义数据消息处理器并不困难。大部分工作在 CASDataMsgHandler 类中已经为您完成。该类负责与服务器进行所有底层通信，并在幕后创建所有所需的数据结构。您只需为要上传的每个列创建属性，并实现一个 getrow 方法，该方法可以从底层数据存储中返回指定行的数据。

以下是一个简单示例，它从类定义中的硬编码结构加载数据：

```python
class MyDMH(dmh.CASDataMsgHandler):

    def __init__(self):
        self.data = [
            ('Alfred', 'M', 14, 69, 112.5),
            ('Alice', 'F', 13, 56.5, 84),
            ('Barbara', 'F', 13, 65.3, 98),
            ('Carol', 'F', 14, 62.8, 102.5),
            ('Henry', 'M', 14, 63.5, 102.5),
        ]

vars = [
    dict(name='name', label='Name',
    type='varchar'),
    dict(name='sex', label='Sex', type='varchar'),
    dict(name='age', label='Age', type='int32'),
```





```
dict(name='height', label='Height',
	type='double'),
	dict(name='weight', label='Weight',
	type='double'),
	]

super(MyDMH, self).__init__(vars)

def getrow(self, row):
	try:
		return self.data[row]
	except IndexError:
		return
```

这就全部了。__init__ 构造函数设置数据源和数据列的描述，而 getrow 方法返回请求的数据行。当没有更多数据时，getrow 方法返回 None。请注意，getrow 方法请求的是行号而不是仅仅下一行，因为如果在发送数据缓冲区时出错，同一行可能会被重复请求。

在此示例中，数据和变量定义是硬编码的，但您可以根据需要使用任何可用设施来生成数据和变量定义。

既然我们有了一个新的数据消息处理器可用，让我们试一下。

```
# Create an instance of the data message handler
In [83]: mydmh = MyDMH()
```

```
# Call addtable using the new data message handler
In [84]: conn.addtable(table='myclass', caslib='casuser',
	.....: **mydmh.args.addtable)
Out[84]:
[caslib]
'CASUSER(username)'
[tableName]
'MYCLASS'
```

```
[casTable]
CASTable('MYCLASS', caslib='CASUSER(username)')
```

```
+ Elapsed: 0.00909s, user: 0.002s, mem: 0.221mb
```

```
# Reality check the resulting table
```

```
In [85]: conn.columninfo(table=dict(name='myclass',
      ....:
                               caslib='casuser'))
Out[85]:
[ColumnInfo]
```

| 列 | 标签 | ID | 类型 | 原始长度 | 格式化长度 |
|---|---|---|---|---|---|
| name | 名称 | 1 | varchar | 7 | 7 |
| sex | 性别 | 2 | varchar | 1 | 1 |
| age | 年龄 | 3 | int32 | 4 | 12 |
| height | 身高 | 4 | double | 8 | 12 |
| weight | 体重 | 5 | double | 8 | 12 |

```
+ Elapsed: 0.000739s, user: 0.001s, mem: 0.173mb
```

```
In [86]: conn.fetch(table=dict(name='myclass',
      ....:
                               caslib='casuser'), to=5)
Out[86]:
[Fetch]
```

来自表 MYCLASS 的选定行

| name | sex | age | height | weight |
|---|---|---|---|---|
| Alfred | M | 14.0 | 69.0 | 112.5 |
| Alice | F | 13.0 | 56.5 | 84.0 |
| Barbara | F | 13.0 | 65.3 | 98.0 |
| Carol | F | 14.0 | 62.8 | 102.5 |
| Henry | M | 14.0 | 63.5 | 102.5 |

```
+ Elapsed: 0.00355s, user: 0.004s, mem: 1.58mb
```

从前面的输出可以看出，数据已上传且为指定类型。让我们仔细看看如何指定变量定义。

### 变量定义详情

在上一节中，我们创建了一个使用硬编码数据和变量定义的自定义数据消息处理器。如果您查看 addtable 操作的文档，会发现变量定义部分略有不同。SWAT 在一定程度上简化了变量定义，因为发送到 CAS 的缓冲区也是由 SWAT 客户端创建的。vars 参数中变量定义的唯一必填字段是 name 和 type。必填字段 name 指定列的名称，type 是 CAS 数据类型的名称。列的标签和 SAS 数据格式也可以使用 label、format 和 formattedlength 参数来指定。addtable 操作中的其余参数很少使用。

### 添加数据转换器

有时，您访问的数据在发送到 CAS 之前需要转换为另一种形式。处理日期和时间时这种情况很常见，它们可能被读取为字符数据，但应转换为 CAS 所需的适当数值。您可以在读取数据时自行执行此步骤，但数据消息处理器中还有一个功能可以为您“即时”完成此操作。这些称为数据转换器。

让我们使用上一节中的自定义数据消息处理器来演示转换器。我们将向表中添加一个名为 birthdate 的列。以下代码中的更改已强调。

```
class MyDMH(dmh.CASDataMsgHandler):
    def __init__(self):
        self.data = [
            ('Alfred', 'M', 14, 69, 112.5, '1987-03-01'),
            ('Alice', 'F', 13, 56.5, 84, '1988-06-12'),
            ('Barbara', 'F', 13, 65.3, 98, '1988-12-13'),
            ('Carol', 'F', 14, 62.8, 102.5, '1987-04-17'),
            ('Henry', 'M', 14, 63.5, 102.5, '1987-01-30'),
        ]
vars = [
dict(name='name', label='Name',
type='varchar'),
dict(name='sex', label='Sex', type='varchar'),
dict(name='age', label='Age', type='int32'),
dict(name='height', label='Height',
type='double'),
dict(name='weight', label='Weight',
type='double'),
dict(name='birthdate', label='Birth Date',
type='date', format='DATE',
formattedlength=12),
]
super(MyDMH, self).__init__(vars)
def getrow(self, row):
    try:
        return self.data[row]
    except IndexError:
        return
```

如果我们尝试不做修改就使用此类，它将失败，因为最后一列被定义为数值类型，但该列的数据是字符类型。我们需要能够在数据发送到 CAS 之前将字符数据转换为正确的数值。为此，我们可以使用 datamsghandlers 模块中的实用函数 str2cas_date。实用函数 str2cas_datetime 和 str2cas_time 也可用。

```
class MyDMH(dmh.CASDataMsgHandler):
    def __init__(self):
        self.data = [
            ('Alfred', 'M', 14, 69, 112.5, '1987-03-01'),
            ('Alice', 'F', 13, 56.5, 84, '1988-06-12'),
            ('Barbara', 'F', 13, 65.3, 98, '1988-12-13'),
            ('Carol', 'F', 14, 62.8, 102.5, '1987-04-17'),
            ('Henry', 'M', 14, 63.5, 102.5, '1987-01-30'),
        ]
```

```
vars = [
    dict(name='name', label='Name',
    type='varchar'),
    dict(name='sex', label='Sex', type='varchar'),
    dict(name='age', label='Age', type='int32'),
    dict(name='height', label='Height',
    type='double'),
    dict(name='weight', label='Weight',
    type='double'),
    dict(name='birthdate', label='Birth Date',
    type='date', format='DATE',
    formattedlength=12),
    ]
```

```
transformers = {
    'birthdate': dmh.str2cas_date,
}

super(MyDMH, self).__init__(vars,
transformers=transformers)
```

```
def getrow(self, row):
    try:
        return self.data[row]
    except IndexError:
        return
```

现在我们可以使用自定义数据消息处理器以上传正确格式的日期。

```
In [87]: mydmh = MyDMH()
```

```
In [88]: conn.addtable(table='myclass', caslib='casuser',
    ...:     replace=True,
    ...:     **mydmh.args.addtable)
```

```
Out[88]:
[caslib]
'CASUSER(username)'
[tableName]
'MYCLASS'
[casTable]
CASTable('MYCLASS', caslib='CASUSER(username)')
+ Elapsed: 0.0232s, sys: 0.001s, mem: 0.254mb
```

```
In [89]: conn.columninfo(table=dict(name='myclass',
......:                             caslib='casuser'))
Out[89]:
[ColumnInfo]
```

| 列 | 标签 | ID | 类型 | 原始长度 | 格式化长度 |
|---|---|---|---|---|---|
| 0 | name | 名称 | 1 | varchar | 7 |
| 1 | sex | 性别 | 2 | varchar | 1 |
| 2 | age | 年龄 | 3 | int32 | 4 |
| 3 | height | 身高 | 4 | double | 8 |
| 4 | weight | 体重 | 5 | double | 8 |
| 5 | birthdate | 出生日期 | 6 | date | 4 | 12 |

| 格式 | NFL | NFD |
|---|---|---|
| 0 | 0 | 0 |
| 1 | 0 | 0 |
| 2 | 0 | 0 |
| 3 | 0 | 0 |
| 4 | 0 | 0 |
| 5 | DATE | 0 | 0 |

+ Elapsed: 0.00105s, mem: 0.172mb

```
In [90]: conn.fetch(table=dict(name='myclass',
caslib='casuser'),
......:             sastypes=False)
Out[90]:
[Fetch]
```

来自表 MYCLASS 的选定行

| name | sex | age | height | weight | birthdate |
|---|---|---|---|---|---|
| 0 | Alfred | M | 14 | 69.0 | 112.5 | 1987-03-01 |
| 1 | Alice | F | 13 | 56.5 | 84.0 | 1988-06-12 |
| 2 | Barbara | F | 13 | 65.3 | 98.0 | 1988-12-13 |
| 3 | Carol | F | 14 | 62.8 | 102.5 | 1987-04-17 |
| 4 | Henry | M | 14 | 63.5 | 102.5 | 1987-01-30 |

```
+ Elapsed: 0.00363s, user: 0.001s, sys: 0.002s, mem: 1.58mb
```

虽然我们使用自定义数据消息处理器来演示数据转换器，但您可以使用构造函数上的 transformers 参数，将函数字典传递给本章中描述的任何数据消息处理器类。

编写自己的数据消息处理器就这些。您只需创建 CASDataMsgHandler 的子类并重写 __init__ 构造函数和 getrow 方法。构造函数创建变量属性列表并设置数据源，而 getrow 方法返回指定的数据行。转换器可以在构造函数中定义，以自动将数据值转换为 CAS 所需的适当形式。使用自定义数据消息处理器，您有能力将任何数据源中的数据加载到 CAS 中。

### 管理 Caslib

在本章中，我们一直使用基于文件系统路径的 Caslib。这是最常见的 Caslib 形式，但还有其他类型，例如 HDFS、DNFS、ESP 和 Hadoop。涵盖所有这些内容超出了本书的范围，但本节将介绍如何设置和管理新的 Caslib。

### 创建 Caslib

假设您在名为 /research/data/ 的目录中有一组数据文件，并希望创建一个 caslib，以便仅访问该目录中的文件（而非子目录）。该 caslib 应可供所有会话访问，且不应为活动 caslib。

查阅 addcaslib 操作的文档，您会发现我们需要使用 subdirs、session 和 activeonadd 参数。我们还将添加一个描述以确保完整。以下是代码：

```
In [91]: conn.addcaslib(path='/research/data',
    ....:     caslib='research',
    ....:     description='Research Data',
```





....:
    subdirs=False,
....:
    session=False,
....:
    activeonadd=False)

注意：Cloud Analytic Services 已添加 caslib 'research'。

```
Out[91]:
[CASLibInfo]
```

| | 名称 | 类型 | 描述 | 路径定义 |
|---|---|---|---|---|
| 0 | research | PATH | 研究数据 | /research/data/ |

| | 子目录 | 本地 | 活动 | 个人 | 隐藏 |
|---|---|---|---|---|---|
| 0 | 0.0 | 0.0 | 0.0 | 0.0 | 0.0 |

+ 已用时间：0.00125s，用户：0.001s，内存：0.12mb

从输出可以看出，我们现在有一个与所指定参数匹配的新 caslib。Subdirs 设置为 0，这表示无法访问子目录。Local 设置为 0，这意味着它可以在任何会话中查看。请注意，此设置可能需要为您的用户帐户提供额外权限。Active 设置为 0，这意味着它需要在操作调用中与路径和表名称一起显式指定。

### 设置活动 Caslib

如果您后来决定要将此 caslib 设为活动 caslib，可以将 caslib 参数与 setsessopt 操作一起使用。

```
In [92]: conn.setsessopt(caslib='research')
NOTE: 'research' is now the active caslib.
Out[92]: + Elapsed: 0.00039s, mem: 0.085mb
```

```
In [92]: conn.caslibinfo(caslib='research')
Out[92]:
[CASLibInfo]
```

| | 名称 | 类型 | 描述 | 路径定义 |
|---|---|---|---|---|
| 0 | research | PATH | 研究数据 | /research/data/ |

| | 子目录 | 本地 | **活动** | **1.0** | 0.0 | 0.0 |
|---|---|---|---|---|---|---|
| 0 | 0.0 | 0.0 | **活动** | **1.0** | 0.0 | 0.0 |

+ 已用时间：0.000553s，内存：0.0945mb

### 删除 Caslib

如果要删除 caslib，只需使用 dropcaslib 操作即可。

```
In [93]: conn.dropcaslib('research')
NOTE: 'CASUSER(username)' is now the active caslib.
NOTE: Cloud Analytic Services removed the caslib
'research'.
Out[93]: + Elapsed: 0.000631s, sys: 0.001s, mem: 0.0682mb
```

请注意，如果删除的是活动 caslib，则活动标志会设置在先前的活动 caslib 上。另外，如果删除全局 caslib，可能会影响多个用户。

### 结论

本章关于将数据导入 CAS 的内容涉及面很广。我们首先了解了什么是 caslib 和 CAS 表。然后我们使用 loadtable 操作加载存储在服务器上的数据文件。从客户端来看，我们使用 CAS 连接对象上的 upload 方法上传本地文件、URL 和 Pandas 数据框。下一步是使用数据消息处理程序从各种来源加载数据。最后，我们编写了自己的自定义数据消息处理程序。

我们还介绍了创建和删除 caslib 的过程，以便您可以创建自己的 caslib。

掌握所有这些技术后，您现在有能力以多种方式将数据导入 CAS 并对其进行组织。在下一章中，我们将介绍 CASAction 和 CASTable 对象。

- 1 支持的数据类型可能因您的 CAS 版本而异。
- 2 美国农业部。“2014 年作物年度灾害声明。”美国农业部数据目录。可用
- http://www.fsa.usda.gov/Internet/FSA_File/disaster_cty_list_ytd_14.xls。访问日期：2016 年 12 月 6 日。

## 第 5 章：CASAction 和 CASTable 对象

### 开始使用 CASAction 对象

- 设置嵌套参数
- 将参数设置为属性
- 检索和删除操作参数

### 开始使用 CASTable 对象

- 手动创建 CASTable 对象
- CASTable 操作接口
- 设置 CASTable 参数
- 使用方法接口管理参数
- 使用属性接口管理参数
- 实体化 CASTable 参数

### 结论

迄今为止我们介绍的所有 CAS 操作调用看起来都像是对象上的方法调用（例如 conn.loadtable(...)、conn.columninfo(...) 等等）。然而，表象可能具有欺骗性。Python 有能力使任何对象看起来像一个函数。所有这些操作调用实际上都是正在被调用的 CASAction 对象的实例。

SWAT 中另一个常用的对象是 CASTable 对象。除了 CAS 连接对象之外，CASTable 对象是 SWAT 包中最重要的对象。它将您的 CAS 表设置保存在一个对象中。此外，它使您能够直接在表对象上调用 CAS 操作，而不必始终将它们作为参数提供给操作。下一章将讨论其他一些更高级的功能。

CASAction 和 CASTable 对象都使用相同的方法来管理参数，这就是我们在此处将它们放在一起讨论的原因。在本章中，我们首先将查看如何手动创建 CASAction 实例并与之交互，然后再在服务器上调用操作。接着，我们将转向管理 CASTable 参数并直接在 CASTable 对象上运行操作。

### 开始使用 CASAction 对象

我们迄今为止使用过的、包含多个可供尝试选项的操作之一是 fetch 操作。以下是 IPython Help 功能中选项的部分列表。

```
In [1]: import swat

In [2]: conn = swat.CAS('server-name.mycompany.com', 5570)

In [3]: conn.fetch?
```

### 参数

table：dict 或 CASTable

指定表名称、caslib 和其他常见参数。

...

from，from_：int64，可选

指定要返回的第一行的序数位置。

默认值：1

to：int64，可选

指定要返回的最后一行的序数位置。

默认值：20

format：boolean，可选

设置为 True 时，将对变量应用格式。

默认值：False

maxrows：int32，可选
指定要返回的最大行数。
默认值：1000

sastypes：boolean，可选
设置为 True 时，将数据转换为定宽字符和双精度数据类型。
默认值：True

sortlocale：string，可选
排序比较期间使用的区域设置。

sortby：dict 列表，可选
指定用于排序结果的变量和变量设置。

sortby[*].name：string
指定用于排序的变量名。

sortby[*].order：string，可选
指定变量是使用升序还是降序值。
默认值：ASCENDING
值：ASCENDING, DESCENDING

sortby[*].formatted：string，可选
指定变量是使用格式化值还是原始值。
默认值：RAW
值：FORMATTED, RAW

usebinary：boolean，可选
默认值：False

index：boolean，可选
设置为 True 时，将一个名为 Index 的列添加到结果中，用于标识每一行。
默认值：True

```
fetchvars : list of dicts, optional
fetchvars[*].name : string
specifies the name for the variable.
... truncated ...
```

到目前为止，我们仅在操作调用本身中指定了这些选项。但是，另一种方法是手动创建 CASAction 实例，然后逐个应用参数。为此，您只需将操作名称的首字母大写即可。

```
In [4]: fa = conn.Fetch()
```

```
In [5]: type(fa)
Out[5]: swat.cas.actions.table.Fetch
```

```
In [6]: type(fa).__bases__
Out[6]: (swat.cas.actions.CASAction,)
```

我们创建的这个实例与通过访问 conn.fetch(...) 获得的实例等效。它只是尚未执行。让我们像之前的示例一样，使用 table 参数调用 Fetch 实例。

```
In [7]: out = conn.loadtable('data/iris.csv',
caslib='casuser')
```

```
In [8]: fa(table=dict(name='data.iris', caslib='casuser'),
to=5)
Out[8]:
[Fetch]
```

### 表 DATA.IRIS 中的选定行

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

+ 已用时间：0.00368s，用户：0.004s，内存：1.65mb

当然，该实例是可重用的，因此我们可以使用其他选项再次调用它。

```
In [9]: fa(table=dict(name='data.iris', caslib='casuser'),
to=5,
....:     sortby=['sepal_length', 'sepal_width'])
Out[9]:
[Fetch]
```

### 表 DATA.IRIS 中的选定行

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 4.3 | 3.0 | 1.1 | 0.1 | setosa |
| 1 | 4.4 | 2.9 | 1.4 | 0.2 | setosa |
| 2 | 4.4 | 3.0 | 1.3 | 0.2 | setosa |
| 3 | 4.4 | 3.2 | 1.3 | 0.2 | setosa |
| 4 | 4.5 | 2.3 | 1.3 | 0.3 | setosa |

+ 已用时间：0.0155s，用户：0.012s，系统：0.003s，内存：8.58mb

可以看出，操作的调用语法可能会很快变得冗长。另一种设置参数的方法可以提高可读性。

CASAction 类定义了两种用于设置和获取参数的方法：set_params 和 get_params。这些方法也以单数形式 set_param 和 get_param 存在，但它们共享完全相同的语法。要在操作实例上设置参数，请使用 set_params。set_params 的最基本用法是将参数名作为字符串指定，然后将参数值作为下一个参数。例如，要设置前面示例中 fetch 调用的 table 和 to 参数，我们执行以下操作：

```
In [10]: fa.set_params('table', dict(name='data.iris',
....:                                caslib='casuser'),
....:              'to', 5)
```

```
In [11]: fa
Out[11]: ?.table.Fetch(table=dict(caslib='casuser',
   name='data.iris'), to=5)
```

可以看出，当我们现在打印操作实例的结果时，我们设置的参数现在已嵌入到实例中。如果我们要



立即调用动作实例，这些参数将自动用于向服务器发出的动作调用。

```python
In [12]: fa()
Out[12]:
[Fetch]

Selected Rows from Table DATA.IRIS
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|--------------|-------------|--------------|-------------|---------|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

+ 耗时: 0.00317s, 用户: 0.002s, 内存: 1.64mb

除了“名称字符串后跟值”的形式之外，您还可以使用名称/值对的二元元组或名称/值对的字典来设置参数，或者直接使用关键字参数。使用哪一种是个人选择。以下每种方法都与前示例中用于设置参数的方法等效：

```python
# Tuples method
In [13]: fa.set_params(('table', dict(name='data.iris',
     caslib='casuser')),
     ('to', 5))
```

```python
# Dictionary method
In [14]: fa.set_params({'table': dict(name='data.iris',
     caslib='casuser'),
     'to': 5})
```

```python
# Keyword argument method
In [15]: fa.set_params(table=dict(name='data.iris',
     caslib='casuser'),
     to=5)
```

虽然您可以在单个调用中混合使用所有这些方法，但为了避免外观杂乱，不推荐这样做。

尽管以这种方式在 CASAction 对象上设置选项可以清理语法，但它无法解决诸如 table 参数之类的嵌套参数问题。此类参数仍然使用嵌套字典语法，可能变得难以阅读。好消息是，除了关键字参数方法之外，之前讨论的所有参数设置形式都支持嵌套键语法。让我们在下一节中查看嵌套参数。

### 设置嵌套参数

与我们之前的示例中仅设置顶级参数不同，我们可以使用点分隔表示法来指示子参数。例如，如果我们要设置表名 data.iris 和 caslib casuser，可以使用参数名 table.name 和 table.caslib 作为顶级参数名。

```python
In [16]: fa = conn.Fetch()
```

```python
In [17]: fa.set_params('table.name', 'data.iris',
     'table.caslib', 'casuser')
```

```python
In [18]: fa
```

```text
Out[18]: CAS.table.Fetch(table=dict(caslib='casuser',
name='data.iris'))
```

如您从前面的输出中可以看到，点分隔键名在参数结构中展开为层次结构的各级。我们也可以对 sortby 参数这样做。不过 sortby 有一个小技巧，因为它将字典列表用作其参数。要指定列表中的项目，您使用整数作为键名。

```python
In [19]: fa.set_params('sortby.0.name', 'petal_length',
     'sortby.0.formatted', 'raw',
     'sortby.1.name', 'petal_width',
     'sortby.1.formatted', 'raw')
```

```python
In [20]: fa
```

```text
Out[20]: CAS.table.Fetch(sortby=dict(0=dict(formatted='raw',
                                name='petal_length'),
                          1=dict(formatted='raw',
                                name='petal_width')),
              table=dict(caslib='casuser',
                         name='data.iris'))
```

打印生成的动作表示可能看起来有点奇怪，因为数字键实际上是插入到字典而不是列表中。但是，列表和数字索引的字典作为动作参数是等效的。

我们现在可以调用 Fetch 实例，并看到实例上设置的参数现在已应用。

```python
In [21]: fa(to=5)
Out[21]:
[Fetch]

Selected Rows from Table DATA.IRIS
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|--------------|-------------|--------------|-------------|---------|
| 0 | 4.6 | 3.6 | 1.0 | 0.2 | setosa |
| 1 | 4.3 | 3.0 | 1.1 | 0.1 | setosa |
| 2 | 5.0 | 3.2 | 1.2 | 0.2 | setosa |
| 3 | 5.8 | 4.0 | 1.2 | 0.2 | setosa |
| 4 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |

+ 耗时: 0.0141s, 用户: 0.012s, 系统: 0.002s, 内存: 8.58mb

您可能注意到在前面的代码中，我们在动作调用本身上使用了关键字参数，即使我们在 set_params 中设置了参数。这使您可以仅针对该调用添加或覆盖参数；这些参数不会嵌入到 CASAction 实例中。

尽管嵌套参数语法很方便并清理了语法，唯一的缺点是名称包含句点 (.)，而句点不允许在关键字参数名称中。但是，还有另一种指定参数的方法，它确实允许您使用点分隔名称。让我们接下来看看。

### 将参数设置为属性

与调用方法来在 CASAction 对象上设置参数不同，您可以直接设置属性。这实际上可以在动作实例的两个级别完成：1) 在动作实例的 params 属性上，或 2) 直接在动作实例上。让我们先看看 params 版本。

在上一节中，我们使用 set_params 方法设置顶级和嵌套动作参数。使用该节中的点分隔语法，并将该参数名称直接应用于动作实例的 params 属性，我们可以获得相同的效果。

```python
In [22]: fa = conn.Fetch()
```

```python
In [23]: fa.params.table.name = 'data.iris'
```

```python
In [24]: fa.params.table.caslib = 'casuser'
```

```python
In [25]: fa
Out[25]: CAS.table.Fetch(table=dict(caslib='casuser',
                                   name='data.iris'))
```

不幸的是，这不适用于 sortby 参数的列表语法，因为 Python 不会接受数字作为属性名。但是，您可以使用方括号表示法指定列表索引。

```python
In [26]: fa.params.sortby[0].name = 'petal_width'
```

```python
In [27]: fa.params.sortby[0].formatted = 'raw'
```

```python
In [28]: fa.params.sortby[1].name = 'petal_length'
```

```python
In [29]: fa.params.sortby[1].formatted = 'raw'
```

```python
In [30]: fa
Out[30]: CAS.table.Fetch(sortby=[dict(formatted='raw',
                                     name='petal_width'),
                                dict(formatted='raw',
                                     name='petal_length')],
                         table=dict(caslib='casuser',
                                    name='data.iris'))
```

为了避免反复输入“fa.params.sortby”，您可以将 sortby 参数存储在变量中并单独对其进行操作。由于变量包含对底层参数结构的引用，它将参数嵌入到动作实例中。

```python
In [31]: sortby = fa.params.sortby
```

```python
In [32]: sortby[0].name = 'petal_length'
```

```python
In [33]: sortby[0].formatted = 'raw'
```

```python
In [34]: sortby[1].name = 'petal_width'
```

```python
In [35]: sortby[1].formatted = 'raw'
```

尽管这种方法可能为设置动作参数产生最整洁的语法，但它也更容易因名称冲突而失败。params 属性是 Python 字典的子类。这意味着，如果动作参数名与字典方法或属性的名称匹配，您可能会看到一些令人惊讶的行为。以下是设置名为 pop 的虚构参数的示例，它也是字典方法。

```python
In [36]: fa.params.pop = 'corn'
```

```python
In [37]: fa
Out[37]: CAS.table.Fetch(pop='corn',
    table=dict(caslib='casuser',
        name='data.iris',
        sortby=[dict(formatted='raw',
            name='petal_length'),
            dict(formatted='raw',
            name='petal_width')]))
```

```python
In [38]: fa.params.pop
Out[38]: <bound method dict.pop of {'corn': 'foo',
'table': {'caslib': 'casuser', 'name': 'data.iris',
'sortby': {0: {'name': 'petal_length', 'formatted':
'raw'}, 1: {'name': 'petal_width', 'formatted': 'raw'}}}}>
```

尽管设置 pop 参数有效，但您会发现，如果尝试获取 pop 参数的值，您将得到字典方法而不是值。但是，如果您使用字典键语法（例如，fa.params[pop]），您将得到正确的值。这引出了将参数设置为属性的第二种方法。即，您可以直接在 CASAction 实例上设置它们。

我们刚刚在 params 属性上设置动作参数所涵盖的所有内容，也直接适用于 CASAction 实例。本质上，这只是在设置每个参数时无需输入 .params 的快捷方式。这只是一种稍微不那么正式的形式。





In [39]: fa
Out[39]: ?.table.Fetch()

In [40]: fa.table.name = 'data.iris'

In [41]: fa.table.caslib = 'casuser'

In [42]: fa
Out[42]: ?.table.Fetch(table=dict(caslib='casuser',
name='data.iris'))

In [43]: fa(to=5)
Out[43]:
[Fetch]

### 表 DATA.IRIS 中的选定行

| | 萼片长度 | 萼片宽度 | 花瓣长度 | 花瓣宽度 | 物种 |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

+ 已用时间：0.00447s, 用户时间：0.003s, 系统时间：0.002s, 内存：1.64mb

除了设置参数之外，我们还可以获取、删除或检查属性的存在性。让我们在下一节中看看如何操作。

### 检索和删除操作参数

就像 Python 字典一样，CASAction 对象上的参数可以被检索和删除。你也可以检查参数名称是否存在。用于按名称检索操作参数的方法是 get_params 和 get_param。要删除参数，请使用 del_params 或 del_param。最后，要检查参数的存在性，请使用 has_params 或 has_param。

之前提到的所有方法都接受任意数量的字符串作为参数名称。get_param 方法返回参数的值，而 get_params 返回请求的所有参数/值对的字典。参数名称可以是顶级名称，也可以使用从 set_params 来的点分隔表示法来指定子参数。

In [44]: fa = conn.Fetch(to=5,
table=dict(name='data.iris',
...: caslib='casuser'))

In [45]: fa
Out[45]: ?.table.Fetch(table=dict(caslib='casuser',
name='data.iris'),
to=5)

In [46]: fa.get_param('to')
Out[46]: 5

In [47]: fa.get_params('to', 'table.name')
Out[47]: {'table.name': 'data.iris', 'to': 5}

要删除操作参数，你只需在 del_param 或 del_params 中指定要删除的参数名称。同样，键名称可以是顶级名称或子参数的点分隔名称。

In [48]: fa.del_params('to', 'table.caslib')

In [49]: fa
Out[49]: ?.table.Fetch(table=dict(name='data.iris'))

最后，要检查参数的存在性，请使用 has_params 或 has_param。在每种情况下，所有请求的参数名称都必须存在，方法才会返回 True。

In [50]: fa.has_param('table.caslib')
Out[50]: False

In [51]: fa.has_param('table.name')
Out[51]: True

In [52]: fa.has_param('table.name', 'to')
Out[52]: False

也可以使用属性语法来检索和删除参数。我们在创建 sortby 的中间变量以尽量减少按键次数时，已经见过获取参数的示例。以下是一些其他示例：

In [53]: fa = conn.Fetch(to=5,
table=dict(name='data.iris',
...: caslib='casuser'))

In [54]: fa.table.name
Out[54]: 'data.iris'

In [55]: fa.table
Out[55]: {'caslib': 'casuser', 'name': 'data.iris'}

In [56]: del fa.table.caslib

In [57]: fa.table
Out[57]: {'name': 'data.iris'}

但是，使用属性语法来检查参数的存在性是不可靠的。参数字典有点神奇。每当你从字典中请求一个键时，参数字典会自动在幕后创建对象。如果没有这种魔法，属性设置方法将无法工作。它将始终抛出 Python 的属性异常。因此，要检查参数的存在性，请始终使用 has_param 或 has_params。

设置参数和调用 CAS 操作几乎就是 CASAction 对象的全部内容。让我们继续了解更有趣的内容：CASTable 对象。它支持与 CASAction 对象相同的参数设置和获取方法，但它还具有在操作调用中指定表参数时清理代码重复的能力。

### CASTable 对象的初步使用

在使用 CASTable 对象之前，我们需要先在 CAS 中创建一个数据表。让我们使用上一章中的一个 loadtable 示例，该示例加载一些数据并返回一个 CASTable 对象。

In [58]: out = conn.loadtable('data/iris.csv',
caslib='casuser')

注意：云分析服务将文件 data/iris.csv 作为表 DATA.IRIS 在 caslib CASUSER(username) 中提供。

In [59]: out
Out[59]:
[caslib]

'CASUSER(username)'

[tableName]

'DATA.IRIS'

[casTable]

CASTable('DATA.IRIS', caslib='CASUSER(username)')

+ 已用时间：0.000495s, 用户时间：0.001s, 内存：0.123mb

我们之前提到过，CASResults 对象是 Python OrderedDict 类的子类。因此，键/值对中出现的任何键都可以使用 Python 的字典语法来访问。

In [60]: out['tableName']
Out[60]: 'DATA.IRIS'

In [61]: out['caslib']
Out[61]: 'CASUSER(username)'

In [62]: out['casTable']
Out[62]: CASTable('DATA.IRIS', caslib='CASUSER(username)')

此外，CASResults 类允许你将键作为属性来访问，只要键是有效的属性名称且不与现有属性冲突。

In [63]: out.casTable
Out[63]: CASTable('DATA.IRIS', caslib='CASUSER(username)')

如果你查看前面代码的最后一个输出，你会看到 CASTable 对象指向 CASUSER(username) caslib 中的 DATA.IRIS 表。此外，CASTable 对象会自动绑定到运行 loadtable 操作的会话对象。这意味着在 CASTable 对象上执行的任何操作也会在该会话中运行。这也意味着加载到该会话中的任何操作集都会自动在 CASTable 对象上可用。

我们在上一章中频繁使用了 tableinfo、columninfo 和 fetch 操作。每次，我们都在在连接上执行的操作调用中指定了表。与其那样做，不如直接在 CASTable 对象上执行操作。

In [64]: out.casTable.tableinfo()
Out[64]:
[TableInfo]
Name Rows Columns Encoding
CreateTimeFormatted \
0 DATA.IRIS 150 \ 5 utf-8 03Nov2016:12:07:32
ModTimeFormatted
JavaCharSet CreateTime ModTime \
0 03Nov2016:12:07:32 UTF8 1.793794e+09 1.793794e+09
Global Repeated View SourceName SourceCaslib \
0 0 0 0 data/iris.csv CASUSER(username)
Compressed Creator Modifier
0 0 username
+ 已用时间：0.000651s, 内存：0.103mb

In [65]: out.casTable.columninfo()
Out[65]:
[ColumnInfo]
Column ID Type RawLength FormattedLength NF
0 sepal_length 1 double 8 12
1 sepal_width 2 double 8 12
2 petal_length 3 double 8 12
3 petal_width 4 double 8 12
4 species 5 varchar 10 10
+ 已用时间：0.00067s, 内存：0.169mb

In [66]: out.casTable.fetch(to=5)
Out[66]:
[Fetch]

### 表 DATA.IRIS 中的选定行

| 物种 | 萼片长度 | 萼片宽度 | 花瓣长度 | 花瓣宽度 | |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |
| 3 | 4.6 | 3.1 | 1.5 | 0.2 | setosa |
| 4 | 5.0 | 3.6 | 1.4 | 0.2 | setosa |

+ 已用时间：0.00349s, 用户时间：0.003s, 内存：1.64mb

如你所见，在表上调用操作要简洁得多，不需要知道表或 caslib 的名称。我们在上一章中也简要地向你展示了 summary 操作。现在在我们的表上执行 summary 操作如下所示：

In [67]: out.casTable.summary()
Out[67]:
[Summary]

### DATA.IRIS 的描述性统计

| | 列 | 最小值 | 最大值 | 计数 | 缺失值数 | 均值 | 求和 |
|---|---|---|---|---|---|---|---|
| 0 | sepal_length | 4.3 | 7.9 | 150.0 | 0.0 | 5.843333 | 876.5 |
| 1 | sepal_width | 2.0 | 4.4 | 150.0 | 0.0 | 3.054000 | 458.1 |
| 2 | petal_length | 1.0 | 6.9 | 150.0 | 0.0 | 3.758667 | 563.8 |
| 3 | petal_width | 0.1 | 2.5 | 150.0 | 0.0 | 1.198667 | 179.8 |

| | 标准误 | 方差 | USS | CSS | CV | T |
|---|---|---|---|---|---|---|---|
| 0 | 0.067611 | 0.685694 | 5223.85 | 102.168333 | 14.171126 | 86.42 |
| 1 | 0.035403 | 0.188004 | 1427.05 | 28.012600 | 14.197587 | 86.26 |
| 2 | 0.144064 | 3.113179 | 2583.00 | 463.863733 | 46.942721 | 26.05 |
| 3 | 0.062312 | 0.582414 | 302.30 | 86.779733 | 63.667470 | 19.23 |

### ProbT

| | |
|---|---|
| 0 | 3.331256e-129 |
| 1 | 4.374977e-129 |
| 2 | 1.994305e-57 |





既然你看到这工作得多么容易，我们可以尝试一个新操作：相关性分析。

```
In [68]: out.casTable.correlation()
Out[68]:
[CorrSimple]
```

### DATA.IRIS 相关性分析的汇总统计量

| 变量 | N | 均值 | 总和 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|
| sepal_length | 150.0 | 5.843333 | 876.5 | 0.828066 | 4.3 | |
| sepal_width | 150.0 | 3.054000 | 458.1 | 0.433594 | 2.0 | |
| petal_length | 150.0 | 3.758667 | 563.8 | 1.764420 | 1.0 | |
| petal_width | 150.0 | 1.198667 | 179.8 | 0.763161 | 0.1 | |

### [相关性]

### DATA.IRIS 的皮尔逊相关系数

| 变量 | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| sepal_length | 1.000000 | -0.109369 | 0.871754 | 0.817954 |
| sepal_width | -0.109369 | 1.000000 | -0.420516 | -0.356544 |
| petal_length | 0.871754 | -0.420516 | 1.000000 | 0.962757 |
| petal_width | 0.817954 | -0.356544 | 0.962757 | 1.000000 |

从这些示例中，你可以看到，任何将表定义作为参数的操作都可以直接在 CASTable 对象上执行。即使该操作不接受表参数，你也可以在表上调用它。CASTable 对象的行为类似于 CAS 连接对象。

```
In [69]: out.casTable.userinfo()
Out[69]:
[userInfo]

{'anonymous': False,
 'groups': ['users'],
 'hostAccount': True,
 'providedName': 'username',
 'providerName': 'Active Directory',
 'uniqueId': 'username',
 'userId': 'username'}

+ Elapsed: 0.000232s, mem: 0.0656mb
```

除了操作接口，你还可以调用许多 Pandas DataFrame 的方法和属性。例如，与其使用 columninfo 操作来获取列信息，不如使用 columns 和 dtypes 属性或 info 方法。我们将在此介绍其中几个。在下一章中，我们将更详细地讨论 DataFrame 兼容性功能。

```
In [70]: out.casTable.columns
Out[70]: Index(['sepal_length', 'sepal_width',
           'petal_length',
           'petal_width', 'species'], dtype='object')
```

```
In [71]: out.casTable.dtypes
Out[71]:
sepal_length    double
sepal_width     double
petal_length    double
petal_width     double
species         varchar
dtype: object
```

```
In [72]: out.casTable.info()
CASTable('DATA.IRIS', caslib='CASUSER(username)')
Data columns (total 5 columns):
   N  Miss  Type
sepal_length 150 False double
sepal_width  150 False double
petal_length 150 False double
petal_width  150 False double
species      150 False varchar
```

```
dtypes: double(4), varchar(1)
data size: 8450
vardata size: 1250
memory usage: 8528
```

即使 describe 方法的工作方式也与 DataFrame 对象相同，完备 percentiles、include 和 exclude 选项。当然，凭借 CAS 的强大功能，你可以检索由 describe 方法在远大于常规 Pandas DataFrame 所支持的数据集上计算的统计量。

```
In [73]: out.casTable.describe(include=['all'],
percentiles=[.4, .8])
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 计数 | 150 | 150 | 150 | 150 | |
| 唯一值 | 35 | 23 | 43 | 22 | |
| 众数 | 5 | 3 | 1.5 | 0.2 | vir |
| 频数 | 10 | 26 | 14 | 28 | |
| 均值 | 5.84333 | 3.054 | 3.75867 | 1.19867 | |
| 标准差 | 0.828066 | 0.433594 | 1.76442 | 0.763161 | |
| 最小值 | 4.3 | 2 | 1 | 0.1 | |
| 40% | 5.6 | 3 | 3.9 | 1.15 | |
| 50% | 5.8 | 3 | 4.35 | 1.3 | |
| 80% | 6.55 | 3.4 | 5.35 | 1.9 | |
| 最大值 | 7.9 | 4.4 | 6.9 | 2.5 | vir |

所有这些属性和方法在后台调用 CAS 操作，并将结果重新格式化为熟悉的 DataFrame 输出类型。因此，如果你熟悉 Pandas DataFrames，那么以这种方式使用 CASTable 对象应该会感到自在。

到目前为止，我们使用的每个表都是由加载表的 CAS 操作产生的。但是，如果你想将先前加载的表封装在 CASTable 对象中呢？继续阅读下一节。

### 手动创建 CASTable 对象

如果表已在 CAS 中加载，你可以将表封装在 CASTable 对象中。CAS 连接对象上有一个 CASTable 方法，用于创建与该连接注册的 CASTable 对象。因此，要创建引用我们 DATA.IRIS 表的 CASTable 对象，请执行以下操作。

```
# Create the CASTable object manually
In [74]: newtbl = conn.CASTable('data.iris',
caslib='casuser')
```

```
# Verify the result
In [75]: newtbl
Out[75]: CASTable('data.iris', caslib='casuser')
```

```
In [76]: newtbl.columninfo()
Out[76]:
```

| 列 | ID | 类型 | 原始长度 | 格式化长度 | NFI |
|---|---|---|---|---|---|
| sepal_length | 1 | double | 8 | 12 | |
| sepal_width | 2 | double | 8 | 12 | |
| petal_length | 3 | double | 8 | 12 | |
| petal_width | 4 | double | 8 | 12 | |
| species | 5 | varchar | 10 | 10 | |

现在我们已经展示了 CASTable 对象的基础知识，让我们深入了解操作和参数接口。

### CASTable 操作接口

CASTable 上的操作接口与 CAS 连接对象上的操作接口完全相同。唯一的区别是，如果你在 CASTable 上调用操作，任何标记为表定义或表名的参数都会自动使用 CASTable 参数中的信息填充。我们在之前的示例中已经见过这种情况，例如 tableinfo、columninfo 和 summary 操作。tableinfo 操作将表名和 caslib 名作为参数，而 columninfo 和 summary 操作将表定义作为参数。无论哪种情况，它们都已自动填充。

我们可以通过使用操作类来查看此参数填充的结果。如我们在本章开头提到的，你可以通过将操作名大写来创建操作的实例。

```
# Load the table
In [77]: out = conn.loadtable('data/iris.csv',
caslib='casuser')
NOTE: Cloud Analytic Services made the file data/iris.csv
available as table DATA.IRIS in caslib CASUSER(username).
```

```
# Store the CASTable object in a new variable
In [78]: iris = out.casTable
```

```
# Create an instance of the summary action
In [79]: summ = iris.Summary()
```

```
# Display the summary action definition
In [80]: summ
Out[80]: ?.simple.Summary(__table__=CASTable('DATA.IRIS',
    caslib='CASUSER(username)'))
```

如你所见，表现在是操作对象的一部分。然后你可以调用该操作以验证它在我们的表上执行。

```
In [81]: summ()
Out[81]:
[Summary]
```

DATA.IRIS 的描述性统计量

| | 列 | 最小值 | 最大值 | N | 缺失数 | 均值 | 总和 |
|---|---|---|---|---|---|---|---|
| 0 | sepal_length | 4.3 | 7.9 | 150.0 | 0.0 | 5.843333 | 876.5 |
| 1 | sepal_width | 2.0 | 4.4 | 150.0 | 0.0 | 3.054000 | 458.1 |
| 2 | petal_length | 1.0 | 6.9 | 150.0 | 0.0 | 3.758667 | 563.8 |
| 3 | petal_width | 0.1 | 2.5 | 150.0 | 0.0 | 1.198667 | 179.8 |

| | 标准误 | 方差 | USS | CSS | CV | T... |
|---|---|---|---|---|---|---|
| 0 | 0.067611 | 0.685694 | 5223.85 | 102.168333 | 14.171126 | 86.42 |
| 1 | 0.035403 | 0.188004 | 1427.05 | 28.012600 | 14.197587 | 86.26 |
| 2 | 0.144064 | 3.113179 | 2583.00 | 463.863733 | 46.942721 | 26.05 |
| 3 | 0.062312 | 0.582414 | 302.30 | 86.779733 | 63.667470 | 19.2... |

| | ProbT |
|---|---|
| 0 | 3.331256e-129 |
| 1 | 4.374977e-129 |
| 2 | 1.994305e-57 |
| 3 | 3.209704e-42 |

+ 耗时：0.00671s，用户：0.007s，系统：0.002s，内存：1.73mb

如前所述，就像 CASAction 对象一样，CASTable 对象支持相同的参数设置技术。让我们看看在 CASTable 对象上管理参数的一些示例。

### 设置 CASTable 参数

到目前为止，我们已演示如何设置 CASTable 的表名和 caslib。但是，输入表和输出表上还有更多可用参数。要查看可能参数的完整列表，请在现有 CASTable 对象上使用 IPython ? 运算符。以下是部分列表：

```
In [82]: iris?
```

...

### 参数

- **name** : string or CASTable
  指定要使用的表的名称。

- **caslib** : string, 可选
  指定包含要与操作一起使用的表的 caslib。默认情况下，使用活动 caslib。仅在需要从不同 caslib 访问表时才指定值。

- **where** : string, 可选
  指定用于对输入数据进行子集化的表达式。

- **groupby** : 字典列表，可选
  指定用于对结果进行分组的变量名称。

- **groupbyfmts** : 列表，可选
  指定要应用于每个分组变量的格式。要避免为分组变量指定格式，请使用 ""（无格式）。
  默认值：[]

- **orderby** : 字典列表，可选
  指定用于在分区内对观测值进行排序的变量。此参数适用于分区

tables 或可以与 groupBy 变量结合使用，当 groupByMode 设置为 REDISTRIBUTE 时。

### computedvars
字典列表，可选
指定要创建的计算变量的名称。为 computedvarsprogram 参数中的每个参数指定一个表达式。

### computedvarsprogram
字符串，可选
为 computedvars 参数中包含的每个变量指定一个表达式。

### groupbymode
字符串，可选
指定服务器如何创建组。
默认值：NOSORT
值：NOSORT, REDISTRIBUTE

### computedondemand
布尔值，可选
当设置为 True 时，computedvars 参数中指定的计算变量在表加载时创建，而不是在操作开始时创建。
默认值：False

### singlepass
布尔值，可选
当设置为 True 时，数据不会在服务器上创建临时表。将此参数设置为 True 可以提高效率，但重复运行时数据可能没有稳定的顺序。
默认值：False

### importoptions
字典，可选
指定从数据源读取表的设置。

让我们创建一个 CASTable 对象，其中包含 where 参数以对行进行子集化，并且还包含 computedvars 和 computedvarsprogram 参数以创建计算列。我们之前未使用过 computedvars 或 computedvarsprogram。computedvarsprogram 参数是一个字符串，包含用于创建计算列值的代码。computedvars 参数是一个变量名列表，这些变量由 computedvarsprogram 创建，并在表中显示为计算列。

将 CASTable 对象视为一种“客户端视图”是一种思考方式。尽管您正在对行进行子集化并创建计算列，但您完全不会修改服务器端的表。这些参数只是存储在 CASTable 对象上，并在对 CASTable 对象调用操作时自动作为表参数发送。引用的 CAS 表始终相同，但在 CASTable 对象上调用的任何方法或 CAS 操作都使用该对象的数据视图来执行。

```
In [83]: iris = conn.CASTable('data.iris',
   caslib='casuser',   where='''sepal_length > 6.8
   ....:   and
   ....:   species =
   "virginica''',
   ....:   computedvars=
   ['length_factor'],
   ....:   computedvarsprogram='''length_factor =
   ....:   sepal_length *
   ....:   petal_length;''')
```

```
In [84]: iris
Out[84]: CASTable('data.iris', caslib='casuser',
   where='sepal_length > 6.8 and
   species = "virginica",
   computedvars=['length_factor'],
   computedvarsprogram='length_factor =
   sepal_length * petal_length;')
```

### 使用 fetchvars= 参数仅获取指定列

```
In [85]: iris.fetch(fetchvars=['sepal_length',
'petal_length',
....:
'length_factor'])
Out[85]:
```

### [Fetch]

表 DATA.IRIS 中的选定行

| | sepal_length | petal_length | length_factor |
|---|---|---|---|
| 0 | 6.9 | 5.4 | 37.26 |
| 1 | 6.9 | 5.1 | 35.19 |
| 2 | 7.1 | 5.9 | 41.89 |
| 3 | 7.6 | 6.6 | 50.16 |
| 4 | 7.3 | 6.3 | 45.99 |
| 5 | 7.2 | 6.1 | 43.92 |
| 6 | 7.7 | 6.7 | 51.59 |
| 7 | 7.7 | 6.9 | 53.13 |
| 8 | 6.9 | 5.7 | 39.33 |
| 9 | 7.7 | 6.7 | 51.59 |
| 10 | 7.2 | 6.0 | 43.20 |
| 11 | 7.2 | 5.8 | 41.76 |
| 12 | 7.4 | 6.1 | 45.14 |
| 13 | 7.9 | 6.4 | 50.56 |
| 14 | 7.7 | 6.1 | 46.97 |

+ 耗时：0.0135s，用户：0.01s，系统：0.007s，内存：2.55mb

CASTable 对象也可用作输出表。

```
**In [86]:** outtbl = conn.CASTable('summout',
caslib='casuser',
......: promote=True)
```

```
**In [87]:** iris.summary(casout=outtbl)
```

```
**Out[87]:**
```

### [OutputCasTables]

| | casLib | Name | Rows | Columns |
|---|---|---|---|---|
| 0 | CASUSER(username) | summout | 5 | 15 |

casTable

0 CASTable('summout', caslib='CASUSER (...

+ 耗时：0.0179s，用户：0.012s，系统：0.011s，内存：2.72mb

```
**In [88]:** outtbl.fetch()
```

```
**Out[88]:**
```

```
[Fetch]
```

### 表 SUMMOUT 中的选定行

| | _Column_ | _Min_ | _Max_ | _NObs_ | _NMiss_ | _Mean_ |
|---|---|---|---|---|---|---|
| 0 | sepal_length | 6.90 | 7.90 | 15.0 | 0.0 | 7.360000 |
| 1 | sepal_width | 2.60 | 3.80 | 15.0 | 0.0 | 3.126667 |
| 2 | petal_length | 5.10 | 6.90 | 15.0 | 0.0 | 6.120000 |
| 3 | petal_width | 1.60 | 2.50 | 15.0 | 0.0 | 2.086667 |
| 4 | length_factor | 35.19 | 53.13 | 15.0 | 0.0 | 45.178667 |

| | _Std_ | _StdErr_ | _Var_ | _USS_ | _CSS_ |
|---|---|---|---|---|---|
| 0 | 0.337639 | 0.087178 | 0.114000 | 814.1400 | 1.596000 |
| 1 | 0.353486 | 0.091270 | 0.124952 | 148.3900 | 1.749333 |
| 2 | 0.501711 | 0.129541 | 0.251714 | 565.3400 | 3.524000 |
| 3 | 0.241622 | 0.062386 | 0.058381 | 66.1300 | 0.817333 |
| 4 | 5.527611 | 1.427223 | 30.554484 | 31044.4416 | 427.762773 |

| | _T_ | _PRT_ |
|---|---|---|
| 0 | 84.424990 | 2.332581e-20 |
| 1 | 34.257443 | 6.662768e-15 |
| 2 | 47.243615 | 7.680656e-17 |
| 3 | 33.447458 | 9.278838e-15 |
| 4 | 31.654945 | 1.987447e-14 |

+ 耗时：0.00403s，用户：0.003s，内存：1.67mb

您可能会注意到，即使 CASTable 对象包含输出表参数（例如 promote=True），outtbl 变量也能与 fetch 操作一起使用。CASTable 对象是多态的，仅发送适合当前上下文的参数。在此示例中，上下文是输入表参数，因此在进行操作调用之前，promote=True 参数已自动删除。

除了在构造函数中设置参数外，您还可以在现有实例上设置参数。与 CASAction 对象一样，这些选项可以使用以下方式设置：1) 函数接口，以及 2) 属性/字典接口。

### 使用方法接口管理参数

设置参数的正式方法是使用 set_param、get_param、has_param 和 del_param 方法。这些方法的工作方式与 CASAction 对象相同。

与 CAS 操作调用一样，CASTable 定义可能很冗长。以下是一个示例：

```
conn.CASTable('data.iris', caslib='casuser',
              where='''sepal_length > 6.8 and
"virginica''',
              computedvars=
['length_factor'],
              computedvarsprogram='''length_factor = sepal_length * petal_length;''')
```

此 CASTable 定义仅使用简单的 where 子句并指定一个计算列。但是，对于包含更多计算列和其他参数的表，可读性会很困难。我们可以使用 CASAction 部分中相同的技术来单独设置参数，以增强可读性。让我们先创建一个带有名称和 caslib 的 CASTable 对象。然后，我们分别添加 where 参数和计算列参数。

```
In [89]: iris = conn.CASTable('data.iris',
caslib='casuser')
```

```
In [90]: iris.set_param('where',
 'sepal_length > 6.8 and species = "virginica"')
```

```
In [91]: iris.set_param('computedvars', ['length_factor'])
```

```
In [92]: iris.set_param('computedvarsprogram',
 'length_factor = sepal_length *
petal_length;')
```

```
In [93]: iris
Out[93]: CASTable('data.iris', caslib='casuser',
             computedvars=['length_factor'],
             computedvarsprogram='length_factor =
             sepal_length *
petal_length;',
             where='sepal_length > 6.8 and species = "virginica"')
```

```
In [94]: iris.fetch(to=5, fetchvars=['sepal_length',
'petal_length',
'length_factor'])

Out[94]:
[Fetch]
```

表 DATA.IRIS 中的选定行

| | sepal_length | petal_length | length_factor |
|---|---|---|---|
| 0 | 6.9 | 5.4 | 37.26 |
| 1 | 6.9 | 5.1 | 35.19 |
| 2 | 7.1 | 5.9 | 41.89 |
| 3 | 7.6 | 6.6 | 50.16 |
| 4 | 7.3 | 6.3 | 45.99 |

+ 耗时：0.0167s，用户：0.015s，系统：0.004s，内存：2.48mb

CASAction 对象上的所有 set_param 形式也同样适用。这包括使用两元素元组、字典和关键字参数。因此，以下所有内容均等效：

```
# String / value pairs
In [95]: iris.set_params('where', ''''sepal_length > 6.8
and
.....:             species =
"virginica'''',
.....:             'computedvars',
['length_factor'],
.....:             'computedvarsprogram', ''''length_factor
=
.....:             sepal_length *
petal_length;'''')
```

```
# Tuples
In [95]: iris.set_params(('where', ''''sepal_length > 6.8
and
.....:             species =
"virginica''''),
.....:             ('computedvars',
['length_factor']),
.....:             ('computedvarsprogram',


'''length_factor =
...:
petal_length;'''))
sepal_length *

### 关键字参数

```
In [96]: iris.set_params(where='''sepal_length > 6.8 and
...:
species =
"virginica''',
...:
computedvars=['length_factor'],
...:
computedvarsprogram='''length_factor
=
...:
sepal_length *
petal_length;'''))
```

### 字典

```
In [97]: iris.set_params({'where': '''sepal_length > 6.8
and
...:
species =
"virginica''',
...:
'computedvars':
['length_factor'],
...:
'computedvarsprogram':
'''length_factor =
...:
sepal_length *
petal_length;'''})
```

您还可以检查参数是否存在，然后像在 CASAction 对象上一样检索它们。

```
In [98]: iris.has_param('where')
Out[98]: True
```

```
In [99]: iris.has_param('groupby')
Out[99]: False
```

```
In [100]: iris.get_param('where')
Out[100]: 'sepal_length > 6.8 and species = "virginica"'
```

```
In [101]: iris.get_params('where', 'computedvars')
Out[101]: {'computedvars': ['length_factor'],
'where': 'sepal_length > 6.8 and species =
"virginica"'}
```

最后，您可以使用 del_param 或 del_params 删除表参数。

```
In [102]: iris
Out[102]: CASTable('data.iris', caslib='casuser',
    computedvars=['length_factor'],
    computedvarsprogram='length_factor *
petal_length;',
    where='sepal_length > 6.8 and
    species = "virginica"')
```

```
In [103]: iris.del_params('computedvars',
'computedvarsprogram')
```

```
In [104]: iris
Out[104]: CASTable('data.iris', caslib='casuser',
    where='sepal_length > 6.8 and
    species = "virginica"')
```

您可能记得，除了函数接口外，CASAction 对象还允许您使用属性接口设置参数。CASTable 对象也是如此。

### 使用属性接口管理参数

CASTable 参数可以使用属性样式接口以及先前描述的函数样式接口进行更改。

```
In [105]: iris = conn.CASTable('data.iris',
caslib='casuser')
```

```
In [106]: iris
Out[106]: CASTable('data.iris', caslib='casuser')
```

```
In [107]: iris.params.where = '''sepal_length > 6.8 and
...: species = "virginica"''
```

```
In [108]: iris
Out[108]: CASTable('data.iris', caslib='casuser',
    where='sepal_length > 6.8 and
    species = "virginica"')
```

如果您的参数包含列表，可以使用数组索引语法单独设置它们。

```
In [109]: iris.params.groupby[0] = 'species'
```

```
In [110]: iris.params.groupby[1] = 'sepal_length'
```

```
In [111]: iris
Out[111]: CASTable('data.iris', caslib='casuser',
   groupby=['species', 'sepal_length'],
   where='sepal_length > 6.8 and
   species = "virginica"')
```

检索参数值和删除它们也适用于 Python 的属性语法。

```
In [112]: iris.params.groupby
Out[112]: {0: 'length_factor', 1: 'width_factor'}
```

```
In [113]: del iris.params.groupby
```

```
In [114]: del iris.params.where
```

```
In [115]: iris
Out[115]: CASTable('data.iris', caslib='casuser')
```

您可能会注意到 groupby 参数显示为字典。这仅仅是因为当您像在前面示例中那样单独添加有序列表的键时，底层结构最终会变成字典。当参数传递给 CAS 时，它们会自动转换为有序列表。因此，就 SWAT 而言，带有整数键的字典等同于列表。

参数也可以直接在 CASTable 对象上设置，而不是在 params 级别上设置。使用这种形式时必须更加小心，因为与 CASTable 对象上的其他方法和属性发生名称冲突的可能性要大得多。

```
In [116]: iris
Out[116]: CASTable('data.iris', caslib='casuser')
```

```
In [117]: iris.groupby = ['species']
```

```
In [118]: iris.where = '''sepal_length > 6.8 and
...: species = "virginica"'''
```

```
In [119]: iris
Out[119]: CASTable('data.iris', caslib='casuser',
    groupby=['species'],
    where='sepal_length > 6.8 and species =
"virginica"')
```

这涵盖了您需要对 CASTable 参数执行的几乎所有操作。我们将在下一节中向您展示如何将它们实体化为服务器上的实际表。

### 实体化 CASTable 参数

我们之前提到过，CASTable 对象本质上是 CAS 表中数据的客户端视图。在 CASTable 对象上设置参数不会影响服务器上的表。一旦您创建了带有所有计算列和筛选条件的 CASTable，您可能希望将它们实体化为服务器上的内存表，以便从其他 CASTable 引用中访问它。您可以使用 partition 操作来实现这一点。请注意，partition 操作不仅用于此目的，但也适用于此情况。与 loadtable 一样，partition 操作输出具有一个 casTable 键，其中包含对新 CASTable 对象的引用。

```
In [122]: sub_iris = iris.partition()
```

```
In [123]: sub_iris
[caslib]
'CASUSER(username)'
[tableName]
'_T_ZX6QZEVP_6FIIJT25_2EYMPQQARS'
[rowsTransferred]
0
[shuffleWaitTime]
0.0
[minShuffleWaitTime]
1e+300
[maxShuffleWaitTime]
0.0
[averageShuffleWaitTime]
0.0
[casTable]

CASTable('__T_ZX6QZEVP_6FIIJT25_2EYMPQQARS',
    caslib='CASUSER(username)')

+ Elapsed: 0.00355s, user: 0.003s, mem: 1.62mb
```

```
In [124]: sub_iris = sub_iris.casTable
```

```
In [125]: sub_iris.fetch()
Out[125]:
[Fetch]

Selected Rows from Table __T_ZX6QZEVP_6FIIJT25_2EYMPQQARS

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 6.9 | 3.1 | 5.4 | 2.1 | virginica |
| 1 | 6.9 | 3.1 | 5.1 | 2.3 | virginica |
| 2 | 7.1 | 3.0 | 5.9 | 2.1 | virginica |
| 3 | 7.6 | 3.0 | 6.6 | 2.1 | virginica |
| 4 | 7.3 | 2.9 | 6.3 | 1.8 | virginica |
| 5 | 7.2 | 3.6 | 6.1 | 2.5 | virginica |
| 6 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |
| 7 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 8 | 6.9 | 3.2 | 5.7 | 2.3 | virginica |
| 9 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 10 | 7.2 | 3.2 | 6.0 | 1.8 | virginica |
| 11 | 7.2 | 3.0 | 5.8 | 1.6 | virginica |
| 12 | 7.4 | 2.8 | 6.1 | 1.9 | virginica |
| 13 | 7.9 | 3.8 | 6.4 | 2.0 | virginica |
| 14 | 7.7 | 3.0 | 6.1 | 2.3 | virginica |
```

### 结论

在本章中，我们介绍了 CASAction 和 CASTable 对象，并向您展示了在 CASAction 和 CASTable 实例上设置参数的各种方法。根据您的编码风格或参数生成方式，您可以选择适当的方法来设置操作参数。既然我们已经了解了 CASAction 和 CASTable 对象的基础知识，让我们继续学习 CASTable 对象的高级用法。

## 第 6 章：使用 CAS 表

### 将 CASTable 对象用作 DataFrame

- CAS 表内省
- 计算简单统计量
- 从 CASTable 数据创建图表
- 将 CASTable 导出为其他格式

### 排序、数据选择和迭代

- 按排序顺序获取数据
- 遍历列和行
- 索引和选择数据的技术

### 即时数据处理

- 创建计算列
- 按组处理

### 结论

在上一章中，我们介绍了 CASAction 和 CASTable 对象。我们介绍了在 CASTable 对象上设置参数和调用操作的方法，但我们的介绍仅涵盖了基础知识。在本章中，我们将继续处理 CASTable 对象，涵盖多个主题，包括 DataFrame API、导出数据、创建可视化、获取和索引、创建临时列以及按组处理。

### 将 CASTable 对象用作 DataFrame

Pandas DataFrame 将 Python 编程语言的优雅性精美地应用于日常统计和数据分析中使用的数据结构。它支持对可装入计算机内存的数据集进行许多基本统计分析，并且还定义了使用 Python“花哨”的索引语法对数据集进行索引的有趣方式。CASTable 对象采用相同的 API 并将其应用于 CAS 中的表。这意味着您可以在 CAS 表上使用熟悉的 DataFrame API。CASTable 版本的 Pandas DataFrame 方法返回的结果类型在大多数情况下与同名 DataFrame 方法返回的结果类型相同。主要区别在于，CASTable 对象引用的数据量可能远大于单台台式机能够处理的数据量。

在以下部分中，我们将从描述 CAS 表本身的一些方法和属性开始，然后转向简单统计和 DataFrame API 的其他领域的方法。

### CAS 表内省

CAS 表的基本信息包括列名、数据类型和行数。到目前为止，我们一直使用 tableinfo 和 columninfo CAS 操作来获取这些信息。但是，我们也可以使用 DataFrame 属性和方法来达到同样的目的。可能最常用的获取此类信息的属性是 columns 属性。它只是列出表中所有列的名称。我们将 Iris 数据同时加载到 CAS 表和 DataFrame 中以进行比较。

```
# Import pandas
In [1]: import pandas as pd
```

```
# Read iris.csv into a DataFrame
In [2]: df = pd.read_csv('/u/username/data/iris.csv')
```

```
In [3]: df.columns
Out[3]: Index(['sepal_length', 'sepal_width',
'petal_length',
'petal_width', 'species']),
dtype='object')
```

```
# Load iris.csv into a CAS table
In [4]: tbl = conn.loadtable('data/iris.csv',
caslib='casuser').casTable
```

注意：Cloud Analytic Services 将文件 data/iris.csv 作为表 DATA.IRIS 在 caslib CASUSER(username) 中提供。

```
In [5]: tbl.columns
Out[5]: Index(['sepal_length', 'sepal_width',


'petal_length',
    'petal_width', 'species']),
dtype='object')

在这两种情况下，您会看到 columns 属性返回一个包含列名的 Pandas Index 对象。您也可以使用 dtypes 查看数据类型。

```
In [6]: df.dtypes
Out[6]:
sepal_length    float64
sepal_width     float64
petal_length    float64
petal_width     float64
species         object
dtype: object
```

```
In [7]: tbl.dtypes
Out[7]:
sepal_length    double
sepal_width     double
petal_length    double
petal_width     double
species         varchar
dtype: object
```

在这种情况下，您会看到一个细微的差别。DataFrame 支持的数据类型与 CAS 表支持的数据类型名称不同。名称不同无关紧要，因为 Python float64 类型等效于 CAS double 类型。但是，如果您在 API 的其他部分使用类型名称进行过滤，则应使用 CAS 类型名称。

您也可以使用 get_dtype_counts 方法获取每种数据类型的计数。

```
In [8]: df.get_dtype_counts()
Out[8]:
float64    4
object     1
dtype: int64
```

```
In [9]: tbl.get_dtype_counts()
Out[9]:
double   4
varchar   1
dtype: int64
```

要获取 CAS 表的大小或形状，请使用 size 和 shape 属性，这与在 DataFrame 中的用法相同。

```
In [10]: tbl.size
Out[10]: 750
```

```
In [11]: tbl.shape
Out[11]: (150, 5)
```

要快速查看整个表的信息摘要，可以使用 info 方法。

```
In [12]: tbl.info()
CASTable('DATA.IRIS', caslib='CASUSER(username)')
Data columns (total 5 columns):
sepal_length   150   False   double
sepal_width    150   False   double
petal_length   150   False   double
petal_width    150   False   double
species        150   False   varchar
dtypes: double(4), varchar(1)
data size: 8450
vardata size: 1250
memory usage: 8656
```

最后，要获取数据样本，可以使用 head 或 tail 方法。请记住，CAS 通常使用分布式数据存储，没有特定的排序顺序，因此 head 和 tail 方法返回的值不具有确定性，除非表具有指定的排序顺序（这将在本章后面介绍）。

```
In [13]: tbl.head(n=3)
Out[13]:
Selected Rows from Table DATA.IRIS

sepal_length sepal_width petal_length petal_width
species
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.1 | 3.5 | 1.4 | 0.2 | setosa |
| 1 | 4.9 | 3.0 | 1.4 | 0.2 | setosa |
| 2 | 4.7 | 3.2 | 1.3 | 0.2 | setosa |

如前面的代码所示，head 和 tail 方法接受 n 参数，用于指定要检索的记录数（默认值为 5）。CAS 通常处理大型数据集，您可能不想将所有变量都取回。使用 columns 参数，可以对要检索的列进行子集选择。

```
In [15]: tbl.head(columns=['sepal_length',
'petal_length'])
Out[15]:
Selected Rows from Table DATA.IRIS
```

| | sepal_length | petal_length |
|---|---|---|
| 0 | 5.1 | 1.4 |
| 1 | 4.9 | 1.4 |
| 2 | 4.7 | 1.3 |
| 3 | 4.6 | 1.5 |
| 4 | 5.0 | 1.4 |

尽管 DataFrame API 的这部分相当简单，但它已经表明使用 CASTable 对象非常容易。让我们继续计算一些基本统计信息。

### 计算简单统计信息

用于了解数据特征的常见 DataFrame 方法是 describe 方法。下面是一个简单示例，展示如何从 DataFrame 和 CASTable 中获取基本汇总统计信息，两者都使用 describe 方法。

```
# Run the describe method on a DataFrame
```

```
In [16]: desc = df.describe()
```

```
In [17]: desc
```

```
Out[17]:
```

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| count | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| mean | 5.843333 | 3.054000 | 3.758667 | 1.198667 |
| std | 0.828066 | 0.433594 | 1.764420 | 0.763161 |
| min | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 25% | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 75% | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| max | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

```
In [18]: type(desc)
```

```
Out[18]: pandas.core.frame.DataFrame
```

```
# Run the describe method on a CASTable
```

```
In [19]: casdesc = tbl.describe()
```

```
In [20]: casdesc
```

```
Out[20]:
```

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| count | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| mean | 5.843333 | 3.054000 | 3.758667 | 1.198667 |
| std | 0.828066 | 0.433594 | 1.764420 | 0.763161 |
| min | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 25% | 5.100000 | 2.800000 | 1.600000 | 0.300000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 75% | 6.400000 | 3.300000 | 5.100000 | 1.800000 |
| max | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

```
In [21]: type(casdesc)
```

```
Out[21]: pandas.core.frame.DataFrame
```

可以看到，在两种情况下，我们都运行了 describe 方法，并且得到的结果相同，甚至数据类型也相同。对于仅 150 条记录，这可能看起来不太令人印象深刻，但如果在更大的数据集上运行呢？我们的表包含 7000 万行和 46 列，其中 35 列是数值型。在 48 个节点的网格上运行 describe 方法只需几秒钟。

```
In [22]: conn.tableinfo('datasources.megacorp5m')
```

[TableInfo]

| Name | Rows | Columns | Encoding | CreateTimeFormatted | ModTimeFormatted | JavaCharSet | CreateTime | ModTime | Global | Repeated | View | Source | SourceCaslib | Compressed |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DATASOURCES.MEGACORP5M | 70732833 | 46 | utf-8 | 01Mar2016:12:57:08 | 01Mar2016:12:57:08 | UTF8 | 1.7724 | 1.772456e+09 | 0 | 0 | 0 | datasources/megacorp | CASTestTmp | 0 |

```
In [23]: %time mega.describe()
CPU times: user 261 ms, sys: 24 ms, total: 285 ms
Wall time: 12.1 s
Out[23]:
```

| | Date | DateByYear | DateByMonth |
|---|---|---|---|
| count | 70732833.000000 | 70732833.000000 | 70732833.000000 |
| mean | 14389.447935 | 14209.155789 | 14374.679408 |
| std | 2653.775328 | 2651.783194 | 2653.766319 |
| min | 7305.000000 | 7305.000000 | 7305.000000 |
| 25% | 12460.000000 | 12419.000000 | 12450.000000 |
| 50% | 14605.000000 | 14245.000000 | 14579.000000 |
| 75% | 16517.000000 | 16437.000000 | 16496.000000 |
| max | 18992.000000 | 18628.000000 | 18962.000000 |

...

| | StateLatitude | CityLongitude | CityLatitude |
|---|---|---|---|
| count | 70732833.000000 | 70119950.000000 | 70119950.000000 |
| mean | 35.090183 | -95.995716 | 34.365083 |
| std | 4.313599 | 12.363752 | 5.171787 |
| min | 31.051683 | -122.418330 | 27.800283 |
| 25% | 31.169358 | -97.396111 | 30.694170 |
| 50% | 32.615651 | -92.289440 | 33.509170 |
| 75% | 37.271892 | -88.043060 | 37.775000 |
| max | 47.272951 | -71.455280 | 47.606390 |

[8 rows x 35 columns]

现在我们已经看到，可以使用熟悉的 Pandas DataFrame API 分析小量和大量数据，那么让我们看看它还能做什么。

除了使用默认设置运行 describe 方法之外，您还可以使用它支持的任何选项（包括 percentiles、include 和 exclude）来修改输出。让我们回到 Iris 数据集并尝试这些选项。

使用默认选项获得的百分位数是 25%、50% 和 75%。我们可以通过向 percentiles 选项传入 0 到 1 之间的浮点值来自定义这些值。

```
In [24]: tbl
Out[24]: CASTable('DATA.IRIS', caslib='CASUSER(username)')
```

```
In [25]: tbl.describe(percentiles=[0.3, 0.8])
Out[25]:
```

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| count | 150.000000 | 150.000000 | 150.000000 | 150.000000 |
| mean | 5.843333 | 3.054000 | 3.758667 | 1.198667 |
| std | 0.828066 | 0.433594 | 1.764420 | 0.763161 |
| min | 4.300000 | 2.000000 | 1.000000 | 0.100000 |
| 30% | 5.250000 | 2.800000 | 1.700000 | 0.400000 |
| 50% | 5.800000 | 3.000000 | 4.350000 | 1.300000 |
| 80% | 6.550000 | 3.400000 | 5.350000 | 1.900000 |
| max | 7.900000 | 4.400000 | 6.900000 | 2.500000 |

可以看到，我们现在除了始终由 DataFrame 方法计算的 50% 之外，还得到了 30% 和 80% 的百分位数。include 和 exclude 选项使您能够指定分析中应包含的数据类型。您可以将它们指定为字符串列表，以指示应包含的 CAS 数据类型，也可以使用术语 'numeric'、'character' 和 'all' 分别引用所有数值类型、所有字符类型和所有变量。由于 Pandas 和 CAS 之间的数据类型名称不同，此选项的值与 DataFrame 方法略有不同，但选项的形式相同。在两种情况下，默认值是仅分析数值数据。

```
# Analyze only character data in the CAS table
In [26]: tbl.describe(include='character')
Out[26]:
```


| | species |
|---|---|
| 计数 | 150 |
| 唯一值 | 3 |
| 最高频值 | virginica |
| 频数 | 50 |

### 分析 CAS 表中的所有数据

```
In [27]: tbl.describe(include='all')
```

Out[27]:

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 计数 | 150 | 150 | 150 | 150 | |
| 唯一值 | 35 | 23 | 3 | | |
| 最高频值 | 43 | 22 | 3 | 1.5 | 0.2 vir |
| 频数 | 10 | 26 | 14 | 28 | |
| 均值 | 5.84333 | 3.054 | 3.75867 | 1.19867 | |
| 标准差 | 0.828066 | 0.433594 | 1.76442 | 0.763161 | |
| 最小值 | 4.3 | 2 | 1 | 0.1 | |
| 25% 分位数 | 5.1 | 2.8 | 1.6 | 0.3 | |
| 50% 分位数 | 5.8 | 3 | 4.35 | 1.3 | |
| 75% 分位数 | 6.4 | 3.3 | 5.1 | 1.8 | |
| 最大值 | 7.9 | 4.4 | 6.9 | 2.5 | vir |

### 与上述相同

```
In [28]: tbl.describe(include=['numeric', 'character'])
```

Out[28]:

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 计数 | 150 | 150 | 150 | 150 | |
| 唯一值 | 35 | 23 | 43 | 22 | |
| 最高频值 | 5 | 3 | 1.5 | 0.2 | vir |
| 频数 | 10 | 26 | 14 | 28 | |
| 均值 | 5.84333 | 3.054 | 3.75867 | 1.19867 | |
| 标准差 | 0.828066 | 0.433594 | 1.76442 | 0.763161 | |
| 最小值 | 4.3 | 2 | 1 | 0.1 | |
| 25% 分位数 | 5.1 | 2.8 | 1.6 | 0.3 | |
| 50% 分位数 | 5.8 | 3 | 4.35 | 1.3 | |
| 75% 分位数 | 6.4 | 3.3 | 5.1 | 1.8 | |
| 最大值 | 7.9 | 4.4 | 6.9 | 2.5 | |
| | 4.4 | 7.9 | 6.9 | 2.5 | virginica |

受支持的最后一个选项称为 stats。这不是 DataFrame 选项，而是添加此选项是为了允许将 summary 操作支持的统计量也包含在结果中。它接受一组字符串，包括 'count'、'std'、'min'、'pct'、'max'、'unique'、'top'、'freq'、'nmiss'、'sum'、'stderr'、'var'、'uss'、'cv'、'tvalue' 和 'probt'。'pct' 的值包括已计算的所有百分位数。如果指定 'all'，则会显示之前提到的所有统计量。

```
In [29]: tbl.describe(stats=['count', 'nmiss', 'sum',
....: 'probt', 'freq'])
```

Out[29]:

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| 计数 | 1.500000e+02 | 1.500000e+02 | 1.500000e+02 | 1.500000e+02 |
| 缺失值 | 0.000000e+00 | 0.000000e+00 | 0.000000e+00 | 0.000000e+00 |
| 求和 | 8.765000e+02 | 4.581000e+02 | 5.638000e+02 | 1.798000e+02 |
| p 值 | 3.331256e-129 | 4.374977e-129 | 1.994305e-57 | 3.209704e-42 |
| 频数 | 1.000000e+01 | 2.600000e+01 | 1.400000e+01 | 2.800000e+01 |

```
In [30]: tbl.describe(stats='all')
```

Out[30]:

| | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| 计数 | 1.500000e+02 | 1.500000e+02 | 1.500000e+02 | 1.500000e+02 |
| 唯一值 | 3.500000e+01 | 2.300000e+01 | 4.300000e+01 | 2.200000e+01 |
| 均值 | 5.843333e+00 | 3.054000e+00 | 3.758667e+00 | 1.198667e+00 |
| 标准差 | 8.280661e-01 | 4.335943e-01 | 1.764420e+00 | 7.631607e-01 |
| 最小值 | 4.300000e+00 | 2.000000e+00 | 1.000000e+00 | 1.000000e-01 |
| 25% 分位数 | 5.100000e+00 | 2.800000e+00 | 1.600000e+00 | 3.000000e-01 |
| 50% 分位数 | 5.800000e+00 | 3.000000e+00 | 4.350000e+00 | 1.300000e+00 |
| 75% 分位数 | 6.400000e+00 | 3.300000e+00 | 5.100000e+00 | 1.800000e+00 |
| 最大值 | 7.900000e+00 | 4.400000e+00 | 6.900000e+00 | 2.500000e+00 |
| 缺失值 | 0.000000e+00 | 0.000000e+00 | 0.000000e+00 | 0.000000e+00 |
| 求和 | 8.765000e+02 | 4.581000e+02 | 5.638000e+02 | 1.798000e+02 |
| 标准误 | 6.761132e-02 | 3.540283e-02 | 1.440643e-01 | 6.231181e-02 |
| 方差 | 6.856935e-01 | 1.880040e-01 | 3.113179e+00 | 5.824143e-01 |
| 未校正平方和 | 5.223850e+03 | 1.427050e+03 | 2.583000e+03 | 3.023000e+03 |
| 变异系数 | 1.417113e+01 | 1.419759e+01 | 4.694272e+01 | 6.366747e+01 |
| t 值 | 8.642537e+01 | 8.626430e+01 | 2.609020e+01 | 1.923659e+01 |
| p 值 | 3.331256e-129 | 4.374977e-129 | 1.994305e-57 | 3.209704e-42 |

也可以通过 DataFrame 方法 count、mean、std 和 max 来访问各个统计量。方法 nmiss、sum、stderr、var、uss、cv、tvalue 和 probt 也可用，以补充 summary 操作提供的集合。这些方法返回一个包含每个变量值的 Pandas Series 对象。

```
In [31]: tbl.count()
Out[31]:
sepal_length 150
sepal_width 150
petal_length 150
petal_width 150
species 150
dtype: int64
```

```
In [32]: tbl.mean()
Out[32]:
sepal_length 5.843333
sepal_width 3.054000
petal_length 3.758667
petal_width 1.198667
dtype: float64
```

```
In [33]: tbl.probt()
Out[33]:
sepal_length 3.331256e-129
sepal_width 4.374977e-129
petal_length 1.994305e-57
petal_width 3.209704e-42
dtype: float64
```

在撰写本文时，CASTable 对象尚不支持所有 DataFrame 方法。随着 SWAT 包的持续开发，更多 DataFrame 方法可能会变得可用。

现在我们已经了解了在 CASTable 对象上运行的一些基本 DataFrame 操作，接下来让我们学习一些绘图操作。

### 从 CASTable 数据创建图表

CASTable 对象支持与 DataFrame 对象相同的所有图表类型，因为它们使用相同的代码。绘图在客户端执行，因此所有要可视化的数据必须先下载。绘图 DataFrame 方法在 CASTable 对象中也有镜像，数据会自动下载。虽然这些方法很方便，但对于可能需要调整图表的迭代工作，您可能希望将数据带回本地 DataFrame，并在其上使用绘图方法，以避免在每次迭代时从服务器下载数据。

在 CASTable 中生成数据图表的最简单方法是使用 plot 方法。本示例将使用我们最初的 Iris 数据集。以下代码创建一个图表：

```
In [34]: tbl.plot()
Out[34]: <matplotlib.axes.AxesSubplot at 0x7f4b6650c4e0>
```

如果将 Jupyter Notebook 用作客户端，图表应当内联显示。如果未内联显示，您可以尝试运行以下 IPython 魔法命令，然后再次绘图：

```
In [35]: %matplotlib inline
```

如果您使用的不是 Jupyter Notebook 且图表未显示，可以尝试以下操作：

```
In [36]: from matplotlib.pyplot import show
```

```
In [37]: show()
```

show 函数会指示绘图包 Matplotlib 显示图形窗口。以下截图显示了在 Linux 机器上生成的图表：

![](img/69849ce92238e837aae657650debea64_184_0.png)

当然，您也可以使用标准 DataFrame 语法显示列的子集。

```
In [38]: tbl[['sepal_length', 'sepal_width']].plot()
Out[38]: <matplotlib.axes._subplots.AxesSubplot at
0x7fa3efc23240>

In [39]: show()
```

以下是 Iris 数据集中选定列的图表：

![](img/69849ce92238e837aae657650debea64_185_0.png)

其他图表类型包括 area、bar、horizontal bar、box plot、density、histogram、KDE 和 pie。具体可用方式取决于您的 Pandas 版本。传统的方法是在 plot 方法的 kind 参数中指定图表类型，如下所示：

```
In [40]: tbl[['sepal_length',
                      'sepal_width']].plot(kind='area')
Out[40]: <matplotlib.axes._subplots.AxesSubplot at
0x7f77480ce908>

In [41]: show()
```

以下是 Iris 数据集中选定列的区域图：

![](img/69849ce92238e837aae657650debea64_186_0.png)

在较新版本的 Pandas（0.17.0 及更高版本）中，您可以使用 plot 方法上的各个图表类型属性。

```
In [42]: tbl[['sepal_length', 'sepal_width']].plot.area()
Out[42]: <matplotlib.axes._subplots.AxesSubplot at 0x7f7747ealfd0>
```

```
In [43]: show()
```

可以使用绘图方法的选项来自定义输出（有关更多详细信息，请参阅 Pandas 文档）。但是，此界面不提供适合出版的图表。它主要用于探索。对于高度自定义的图形，您应该直接使用 Matplotlib 包。

### 将 CASTable 导出为其他格式

CA 表中的数据可以保存到所有支持的格式中，这些格式



由 Pandas DataFrame 的导出方法支持。它通过获取数据并使用 DataFrame 导出方法来保存数据来实现此功能。导出方法包括 to_pickle、to_csv、to_hdf、to_sql、to_dict、to_excel、to_json、to_html、to_latex、to_stata、to_msgpack、to_gbq、to_records、to_sparse、to_dense、to_string 和 to_clipboard。请记住，所有这些方法都将输出保存在客户端。要将 CAS 表中的数据保存到数据源，请使用 save CAS 操作。

save 操作将 CAS 表中的数据存储为数据所在 caslib 适合的格式。最基本的形式是基于文件的 caslib。您可以将 CAS 表中的数据存储为基于文件的 caslib 中的 CSV 形式或 SASHDAT 形式。要存储数据，只需指定应保存文件的 caslib，并在 name 参数中指定文件路径。

```
In [44]: tbl.save(name='data/irisout.csv',
    caslib='casuser')
NOTE: Cloud Analytic Services created the file
data/irisout.csv in caslib CASUSER(username) .
Out[44]:
[caslib]

'CASUSER(username)'

[name]

'data/irisout.csv'

+ Elapsed: 0.0143s, user: 0.004s, mem: 2.14mb
```

```
In [45]: tbl.save(name='data/irisout.sashdat',
    caslib='casuser')
NOTE: Cloud Analytic Services created the file
data/irisout.sashdat in caslib CASUSER(username) .
Out[45]:
[caslib]

'CASUSER(username)'

[name]

'data/irisout.sashdat'
```

对于其他数据源的 caslib，请参阅 SAS 文档，了解将数据导出到特定数据源类型所需的选项和参数。

### 排序、数据选择和迭代

### 按排序顺序获取数据

如前所述，CAS 表中的数据可能分布在网格中，或者可以通过不指定特定行顺序的方式访问。这意味着每次从 CAS 获取数据时，除非在检索时指定排序顺序，否则不能依赖顺序。可以在 fetch 操作上使用 sortby 参数指定排序顺序，但 DataFrame 使用不同的方法。DataFrame 方法保留顺序，并可以使用 sort_values 方法（或旧版 Pandas 中的 sort 方法）进行排序。为了模拟 DataFrame 行为，CASTable 对象也支持这些排序方法。

sort_values 最简单的形式是指定要排序的列名。默认顺序为升序。

```
In [46]: tbl.sort_values(['sepal_length', 'sepal_width'])
Out[46]: CASTable('DATA.IRIS',
        caslib='CASUSER(username)').sort_values(
        ['sepal_length', 'sepal_width'])
```

前面的代码中有一个微妙之处，如果您不熟悉 Pandas，可能没有注意到。在 DataFrame 上使用 sort_values 方法时，除非指定 inplace = True 选项，否则它会返回应用了排序顺序的新 DataFrame 对象。CASTable 对象也是如此。前面的代码可能未能实现其排序目标。相反，它创建了一个应用了排序顺序的新 CASTable 对象，但由于我们没有将其保存到变量中，它就消失了。我们有两种选择：可以在 sort_values 上使用 inplace = True 选项，或指定一个变量来存储返回的值。让我们在以下示例中将值存储在变量中：

```
In [47]: sorttbl = tbl.sort_values(['sepal_length',
 'sepal_width'])
```

```
In [48]: sorttbl
Out[48]: CASTable('DATA.IRIS',
 caslib='CASUSER(username)').sort_values(
 ['sepal_length',
 'sepal_width'])
```

现在我们有了一个新的 CASTable 对象，其中应用了排序顺序，如上述字符串表示中所示的 sort_values(...) 所示。为了澄清，这种排序在服务器端不执行任何操作。事实上，调用此操作时没有任何内容发送到服务器。sort_values 方法调用只是将排序顺序绑定到 CASTable 对象，每当使用 CASTable 对象从该 CAS 表检索数据时都会使用该顺序。

现在可以使用 head 或 tail 方法按指定的排序顺序检索数据样本。

```
In [50]: sorttbl.head(10)
Out[50]:
Selected Rows from Table DATA.IRIS
```

| species | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| 0 | 4.3 | 3.0 | 1.1 | 0.1 |
| 1 | 4.4 | 2.9 | 1.4 | 0.2 |
| 2 | 4.4 | 3.0 | 1.3 | 0.2 |
| 3 | 4.4 | 3.2 | 1.3 | 0.2 |
| 4 | 4.5 | 2.3 | 1.3 | 0.3 |
| 5 | 4.6 | 3.1 | 1.5 | 0.2 |
| 6 | 4.6 | 3.2 | 1.4 | 0.2 |
| 7 | 4.6 | 3.4 | 1.4 | 0.3 |
| 8 | 4.6 | 3.6 | 1.0 | 0.2 |
| 9 | 4.7 | 3.2 | 1.6 | 0.2 |

```
In [51]: sorttbl.tail(5)
Out[51]:
Selected Rows from Table DATA.IRIS
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 145 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 146 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 147 | 7.7 | 3.0 | 6.1 | 2.3 | virginica |
| 148 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |
| 149 | 7.9 | 3.8 | 6.4 | 2.0 | virginica |

要将顺序更改为降序，可以指定 ascending =False，也可以提供一个布尔值列表，以指示每列的升序或降序顺序。

```
In [52]: sorttbl = tbl.sort_values(['sepal_length',
    'sepal_width'],
    ascending=[False,
    True])
```

```
In [53]: sorttbl
Out[53]: CASTable('DATA.IRIS',
    caslib='CASUSER(username)').sort_values(
    ['sepal_length',
    'sepal_width'],
    ascending=[False, True])
```

如果使用混合降序/升序排序顺序获取数据样本，将得到以下结果。

```
In [54]: sorttbl.head(10)
Out[54]:
Selected Rows from Table DATA.IRIS
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 7.9 | 3.8 | 6.4 | 2.0 | virginica |
| 1 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 2 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 3 | 7.7 | 3.0 | 6.1 | 2.3 | virginica |
| 4 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |
| 5 | 7.6 | 3.0 | 6.6 | 2.1 | virginica |
| 6 | 7.4 | 2.8 | 6.1 | 1.9 | virginica |
| 7 | 7.3 | 2.9 | 6.3 | 1.8 | virginica |
| 8 | 7.2 | 3.0 | 5.8 | 1.6 | virginica |
| 9 | 7.2 | 3.2 | 6.0 | 1.8 | virginica |

现在我们已经了解了如何将排序顺序应用于 CASTable，可以转到下一组与迭代相关的 DataFrame 功能。

### 遍历列和行

CASTable 对象支持所有 DataFrame 迭代方法。但是，应谨慎使用迭代方法。虽然可以遍历 CAS 表的行，但如果表包含数百万行，您可能不想这样做。现实地说，应仅将迭代方法用于仅包含汇总数据或记录数量受限的 CAS 表。

### 基本迭代

遍历列名是 CASTable 对象上最基本的迭代形式。遍历列的方法是将表对象本身用作迭代器，就像使用 DataFrame 对象一样。

```
In [55]: for col in sorttbl:
    ...:     print(col)
    ...:
sepal_length
sepal_width
petal_length
petal_width
species
```

当然，也可以将表包装在各种 Python 迭代函数中以获得不同的行为。例如，可以使用 enumerate 函数为每个列名提供索引值，甚至可以使用 zip 函数遍历多个大小相同的列表。

```
In [56]: for i, col in enumerate(sorttbl):
    ...:     print(i, col)
    ...:
0 sepal_length
1 sepal_width
2 petal_length
3 petal_width
4 species
```

```
In [57]: for col, dtype in zip(sorttbl, sorttbl.dtypes):
    ...:     print(col, dtype)
    ...:
sepal_length double
sepal_width double
petal_length double
petal_width double
species varchar
```

### 遍历列

与基本迭代器类似，iteritems 方法也遍历列。但是，在这种情况下，返回的值是列名和 CASColumn 对象的配对。CASColumn 对象与 CASTable 对象类似，只是它们仅引用单个列。它们类似于 Pandas Series 对象，将在本章后面讨论。

```
In [58]: for col, obj in sorttbl.iteritems():
    .....:     print(col, obj)
    .....:     print('')
    .....:
sepal_length CASColumn('DATA.IRIS',
caslib='CASUSER(username)')
['sepal_length'].sort_values(['sepal_length',
'sepal_width'], ascending=[False, True])

sepal_width CASColumn('DATA.IRIS',
caslib='CASUSER(username)')
['sepal_width'].sort_values(['sepal_length',
'sepal_width'], ascending=[False, True])

petal_length CASColumn('DATA.IRIS',
caslib='CASUSER(username)')
['petal_length'].sort_values(['sepal_length',
'sepal_width'], ascending=[False, True])

petal_width CASColumn('DATA.IRIS',
caslib='CASUSER(username)')
['petal_width'].sort_values(['sepal_length',
'sepal_width'], ascending=[False, True])

species CASColumn('DATA.IRIS',
caslib='CASUSER(username)')
['species'].sort_values(['sepal_length',
'sepal_width'], ascending=[False, True])
```

虽然前两个迭代器可以安全地在大型表上运行（它们



不遍历数据行)，以下两个迭代器会遍历表中的所有行。iterrows 方法返回一个元组，其中包含行索引和一个包含行值的 Pandas Series 对象。

```
In [59]: for row in sorttbl.iterrows ():
    ...:     print(row)
    ...:

(0, sepal_length    4.3
sepal_width     3.0
petal_length    1.1
petal_width     0.1
species      setosa
Name: 0, dtype: object)
(1, sepal_length    4.4
sepal_width     2.9
petal_length    1.4
petal_width     0.2
species      setosa
Name: 1, dtype: object)

...

(149, sepal_length   7.9
sepal_width     3.8
petal_length    6.4
petal_width     2
species      virginica
Name: 149, dtype: object)
```

此方法使用 Python 生成器，表面上看似获取了所有数据并对其进行迭代。但是，iterrows 方法会分批次拉取数据（批次大小可通过 n 参数配置），并在需要新批次之前等待，然后再获取下一批次。itertuples 方法的工作方式非常相似，但它将每行作为值的元组返回，而不是 Series。可以通过传递 index=False 来禁用行索引值。

```
In [60]: for row in sorttbl.itertuples ():
    ...:     print(row)
    ...:

(0, 4.2999999999999998, 3.0, 1.1000000000000001,
0.10000000000000001,
'setosa')
(1, 4.4000000000000004, 2.8999999999999999,
1.3999999999999999,
0.20000000000000001, 'setosa')
(2, 4.4000000000000004, 3.0, 1.3, 0.20000000000000001,
'setosa')
. . .
(149, 7.9000000000000004, 3.7999999999999998,
6.4000000000000004, 2.0,
'virginica')
```

现在我们已经了解了如何遍历数据，接下来看看如何从数据中检索项目。

### 索引和选择数据的技术

在 DataFrame 中对数据进行索引和选择有多种形式。loc 和 iloc 属性使您可以根据标签和行索引选择行。at 和 iat 属性使您可以在给定标签和行索引（分别与列标识符配对）的特定位置选择标量值。ix 属性支持混合整数和标签访问。最后，在 DataFrame 本身上使用 Python __getitem__ 功能（通过方括号 [...] 语法）使您可以选择列和行范围。

### 按标签和位置选择列

您看到 Pandas DataFrame 被索引的最常见方式，可能是直接在 DataFrame 本身上进行索引。DataFrame 对象（同样适用于 CASTable 对象）使您可以按名称或索引选择列。要选择单个列，只需使用列名对 CASTable 进行索引即可。

```
In [61]: col = sorttbl['sepal_width']
```

```
In [62]: col
Out[62]: CASColumn('data.iris', caslib='casuser')
['sepal_width'].sort_values (['sepal_length',
'sepal_width'],
ascending=[False,
True])
```

```
In [63]: col.head()
Out[63]:
0    3.8
1    2.6
2    2.8
3    3.0
4    3.8
Name: sepal_width, dtype: float64
```

我们得到的对象是一个 CASColumn 对象。该对象类似于 Pandas Series。从技术上讲，CAS 不支持独立列。CASColumn 对象是 CASTable 对象的专用子类，用于引用表中的单个列。如您所见，当从 CASTable 检索列时，生成的 CASColumn 会携带父 CASTable 上的所有表和排序信息。我们将在本章后面介绍 CASColumn 对象的更高级用法。现在，让我们继续了解更多 CASTable 索引。

选择列的另一种方法是使用 Python 属性语法。您可以在 CASTable 上指定列名，以便它返回一个 CASColumn。

虽然这种访问列的方式比方括号语法更简洁，但它有一些限制。列名必须是合法的 Python 属性名称，且不能与 CASTable 对象上的任何现有属性或方法冲突。虽然这种语法适合交互式使用，但使用方括号语法编写程序要安全得多。

除了从 CASTable 检索列之外，我们还可以检索表的子集。为此，请使用列列表作为索引键。

```
In [65]: widths = sorttbl[['sepal_width', 'petal_width',
'species']]
In [66]: widths
Out[66]: CASTable('DATA.IRIS', caslib='CASUSER(username)')
[
    ['sepal_width', 'petal_width', 'species']
].sort_values(['sepal_length', 'sepal_width'],
              ascending=[False, True])
```

```
In [67]: widths.head()
Out[67]:
来自表 DATA.IRIS 的选定行
```

| | sepal_width | petal_width | species |
|---|---|---|---|
| 0 | 3.8 | 2.0 | virginica |
| 1 | 2.6 | 2.3 | virginica |
| 2 | 2.8 | 2.0 | virginica |
| 3 | 3.0 | 2.3 | virginica |
| 4 | 3.8 | 2.2 | virginica |

如果您指定列名列表（甚至是包含单个列名的列表），将得到一个仅包含引用列的新 CASTable 对象。此表中的数据仍与父表中的数据相同。本地 CASTable 对象只是引用其所需的列。

当然，既然有了这个新表，我们可以在其上使用之前描述的任何 CASTable 方法（包括 CAS 操作和 DataFrame 方法）。

```
In [68]: widths.describe()
Out[68]:
```

| | sepal_width | petal_width |
|---|---|---|
| 计数 | 150.000000 | 150.000000 |
| 平均值 | 3.054000 | 1.198667 |
| 标准差 | 0.433594 | 0.763161 |
| 最小值 | 2.000000 | 0.100000 |
| 25% | 2.800000 | 0.300000 |
| 50% | 3.000000 | 1.300000 |
| 75% | 3.300000 | 1.800000 |
| 最大值 | 4.400000 | 2.500000 |

```
In [69]: widths.columninfo()
Out[69]:
```

```
[ColumnInfo]

Column ID Type RawLength FormattedLength NFI

0 sepal_width 2 double 8 12 (
1 petal_width 4 double 8 12 (
2 species 5 varchar 10 10 (
+ Elapsed: 0.000839s, sys: 0.001s, mem: 0.188mb
```

除了像这里所示的基本列选择之外，您还可以使用 DataFrame 对象的各种访问器属性以其他方式选择列。这将在下一节中介绍。

### 按标签和位置选择数据

虽然 DataFrame 允许您使用 loc、iloc、at、iat 和 ix 访问器选择行，但 CAS 表没有行标签或索引的概念。这些访问器仍然存在于 CASTable 对象上，但仅限于列选择。

让我们使用上一示例中的排序表来选择一些数据点。

```
In [70]: sorttbl
Out[70]: CASTable('DATA.IRIS',
    caslib='CASUSER(username)').sort_values(
    ['sepal_length', 'sepal_width'],
    ascending=[False, True])
```

CASTable 对象上的 loc 和 iloc 数据访问器只能选择列。loc 访问器按名称选择列，而 iloc 访问器按索引选择列。您必须将空切片作为第一个索引参数。

```
# Select the petal_width column
In [71]: sorttbl.loc[:, 'petal_width'].head()
Out[71]:
0 2.0
1 2.3
2 2.0
3 2.3
4 2.2
Name: petal_width, dtype: float64
```

```
# Select a range of columns
In [72]: sorttbl.loc[:,
    'sepal_length':'petal_length'].head()
Out[72]:
来自表 DATA.IRIS 的选定行

| | sepal_length | sepal_width | petal_length |
|---|---|---|---|
| 0 | 7.9 | 3.8 | 6.4 |
| 1 | 7.7 | 2.6 | 6.9 |
| 2 | 7.7 | 2.8 | 6.7 |
| 3 | 7.7 | 3.0 | 6.1 |
| 4 | 7.7 | 3.8 | 6.7 |
```

```
# Select a list of columns
In [73]: sorttbl.loc[:, ['petal_width', 'sepal_width']].head()
Out[73]:
来自表 DATA.IRIS 的选定行

| | petal_width | sepal_width |
|---|---|---|
| 0 | 2.0 | 3.8 |
| 1 | 2.3 | 2.6 |
| 2 | 2.0 | 2.8 |
| 3 | 2.3 | 3.0 |
| 4 | 2.2 | 3.8 |
```

iloc 访问器的工作方式与 loc 非常相似，只是它使用整数索引。

```
In [74]: sorttbl.iloc[:, 3].head()
Out[74]:
0    2.0
1    2.3
2    2.0
3    2.3
4    2.2
Name: petal_width, dtype: float64
```

```
In [75]: sorttbl.iloc[:, 0:3].head()
Out[75]:
来自表 DATA.IRIS 的选定行

| | sepal_length | sepal_width | petal_length |
|---|---|---|---|
| 0 | 7.9 | 3.8 | 6.4 |
| 1 | 7.7 | 2.6 | 6.9 |
| 2 | 7.7 | 2.8 | 6.7 |
| 3 | 7.7 | 3.0 | 6.1 |
```



```
In [76]: sorttbl.iloc[:, [3, 1]].head()
Out[76]:
Selected Rows from Table DATA.IRIS

| | petal_width | sepal_width |
|---|---|---|
| 0 | 2.0 | 3.8 |
| 1 | 2.3 | 2.6 |
| 2 | 2.0 | 2.8 |
| 3 | 2.3 | 3.0 |
| 4 | 2.2 | 3.8 |
```

最后，ix 访问器使您可以混合使用标签和位置索引。

```
In [77]: sorttbl.ix[:, [3, 'sepal_width']].head()
Out[77]:
Selected Rows from Table DATA.IRIS

| | petal_width | sepal_width |
|---|---|---|
| 0 | 2.0 | 3.8 |
| 1 | 2.3 | 2.6 |
| 2 | 2.0 | 2.8 |
| 3 | 2.3 | 3.0 |
| 4 | 2.2 | 3.8 |
```

```
In [78]: sorttbl.ix[:, 'sepal_width'].head()
Out[78]:
0    3.8
1    2.6
2    2.8
3    3.0
4    3.8
Name: sepal_width, dtype: float64
```

```
In [79]: sorttbl.ix[:, 'sepal_width':-2].head()
Out[79]:
Selected Rows from Table DATA.IRIS

| | sepal_width | petal_length |
|---|---|---|
| 0 | 3.8 | 6.4 |
| 1 | 2.6 | 6.9 |
| 2 | 2.8 | 6.7 |
| 3 | 3.0 | 6.1 |
| 4 | 3.8 | 6.7 |
```

```
In [80]: sorttbl.ix[:, ['sepal_width', 3, 4]].head()
Out[80]:
Selected Rows from Table DATA.IRIS

| | sepal_width | petal_width | species |
|---|---|---|---|
| 0 | 3.8 | 2.0 | virginica |
| 1 | 2.6 | 2.3 | virginica |
| 2 | 2.8 | 2.0 | virginica |
| 3 | 3.0 | 2.3 | virginica |
| 4 | 3.8 | 2.2 | virginica |
```

虽然前面的访问器很有用，但它们有些局限，因为分布式数据的特性阻止了按行索引进行选择。然而，CASTable 对象上有一个更强大的索引功能，允许对数据进行各种形式的高级选择。

### 动态数据选择

与使用固定的行和列值来选择数据不同，我们可以创建基于表中数据的条件来确定选择哪些行。条件的指定使用与 DataFrame 对象相同的语法。CASTable 对象支持 Python 的各种比较运算符，并构建一个筛选器来对表中的行进行子集化。然后，您可以使用该比较的结果来对 CASTable 进行索引。这听起来比实际要复杂得多，所以让我们看一个示例。

如果我们想要获取一个仅包含 petal_length 大于 6.5 的值的 CASTable，可以使用以下表达式来创建筛选器：

```
In [81]: expr = sorttbl.petal_length > 6.5
```

此表达式创建一个计算列，用于 CASTable 上的 where 表达式。然后，此表达式可以用作 CASTable 的索引值。以这种方式索引本质上创建了一个布尔掩码。无论表达式值为 true 的位置，都会返回表格的行。无论表达式为 false 的位置，都会过滤掉行。

```
In [82]: newtbl = sorttbl[expr]
```

```
In [83]: newtbl.head()
Out[83]:
Selected Rows from Table DATA.IRIS

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 1 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 2 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |
| 3 | 7.6 | 3.0 | 6.6 | 2.1 | virginica |
```

这两个步骤通常写在同一行上。

```
In [84]: newtbl = sorttbl[sorttbl.petal_length > 6.5]
```

```
In [85]: newtbl.head()
Out[85]:
Selected Rows from Table DATA.IRIS

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 1 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 2 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |
| 3 | 7.6 | 3.0 | 6.6 | 2.1 | virginica |
```

我们可以通过对另一个比较表达式进行索引来进一步过滤行。

```
In [86]: newtbl2 = newtbl[newtbl.petal_width < 2.2]
```

```
In [87]: newtbl2.head()
Out[87]:
Selected Rows from Table DATA.IRIS

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 1 | 7.6 | 3.0 | 6.6 | 2.1 | virginica |
```

比较可以使用按位比较运算符 &（和）和 |（或）连接。不过，由于运算符优先级，您需要小心这些运算符。按位比较的优先级高于大于和小于等比较，因此需要将比较用括号括起来。

```
In [88]: sorttbl[(sorttbl.petal_length > 6.5) &
     (sorttbl.petal_width < 2.2)].head()
```

```
Out[88]:
Selected Rows from Table DATA.IRIS

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 1 | 7.6 | 3.0 | 6.6 | 2.1 | virginica |
```

在所有情况下，我们都没有更改 CAS 中底层数据的任何内容。我们只是构建一个查询，当 CASTable 用作 CAS 操作的参数时执行该查询。您可以通过显示生成的 CASTable 对象来查看幕后发生的情况。

```
In [89]: sorttbl[(sorttbl.petal_length > 6.5) &
     (sorttbl.petal_width < 2.2)]
Out[89]: CASTable('data.iris', caslib='casuser',
'lt_7_'],
computedvars=['_gt_6_', '_and_8_',
computedvarsprogram='gt_6_ = (petal_length
> 6.5);
_lt_7_ = (petal_width <
2.2);
_and_8 = (_gt_6_ and
_lt_7_); ',
where='(_and_8)')
[['sepal_length', 'sepal_width',
'petal_length', 'petal_width',
'species']].sort_values(['sepal_length',
'sepal_width'],
ascending=[False,
True])
```

您还可以对列与常量或比较中的其他列进行数学运算。

```
In [90]: sorttbl[(sorttbl.petal_length +
     sorttbl.petal_width)
     * 2 > 17.5].head()
Out[90]:
Selected Rows from Table DATA.IRIS

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
```

支持的运算符列表如下表所示：

| 运算符 | 数值型数据 | 字符型数据 |
|---|---|---|
| + (加法) | ✓ | ✓ |
| - (减法) | ✓ | |
| * (乘法) | ✓ | |
| / (除法) | ✓ | |
| % (取模) | ✓ | |
| ** (幂) | ✓ | |

支持的比较运算符如下表所示。

| 运算符 | 数值型数据 | 字符型数据 |
|---|---|---|
| == (相等) | ✓ | ✓ |
| != (不等) | ✓ | ✓ |
| < (小于) | ✓ | ✓ |
| > (大于) | ✓ | ✓ |
| <= (小于或等于) | ✓ | ✓ |
| >= (大于或等于) | ✓ | ✓ |

如您在前面的表格中所见，您也可以对字符列进行比较。还可以在列值上使用许多 Python 字符串方法。这些方法通过列的 str 属性访问，就像在 DataFrames 中一样。

```
In [91]:
sorttbl[sorttbl.species.str.upper().str.startswith('SET')
     ].head()
Out[91]:
Selected Rows from Table DATA.IRIS

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 5.8 | 4.0 | 1.2 | 0.2 | setosa |
| 1 | 5.7 | 3.8 | 1.7 | 0.3 | setosa |
| 2 | 5.7 | 4.4 | 1.5 | 0.4 | setosa |
| 3 | 5.5 | 3.5 | 1.3 | 0.2 | setosa |
| 4 | 5.5 | 4.2 | 1.4 | 0.2 | setosa |
```

下表显示了字符列上支持的字符串方法：

| 方法 | 描述 |
|---|---|
| `col.str.capitalize` | 大写第一个字符，并将其余字符小写。 |
| `col.str.contains` | 返回布尔值，指示模式是否存在于数据值中。 |
| `col.str.count` | 计算每个值中模式出现的次数。 |
| `col.str.endswith` | 返回布尔值，指示值是否以模式结尾。 |
| `col.str.find` | 返回每个值中模式的最低索引，如果未找到模式，则返回 -1。 |
| `col.str.index` | 与 find 方法（前一项）相同，但如果未找到模式，则引发 ValueError。 |
| `col.str.len` | 计算每个值的长度。 |
| `col.str.lower` | 将整个列小写。 |
| `col.str.lstrip` | 删除前导空格。 |
| `col.str.repeat` | 按指定次数重复值。 |





| 方法 | 描述 |
|---|---|
| col.str.rfind | 返回每个值中模式的最高索引，如果未找到模式，则返回 -1。 |
| col.str.rindex | 与 rfind 方法（前一项）相同，但如果未找到模式，则会引发 ValueError。 |
| col.str.rstrip | 删除尾部空白字符。 |
| col.str.slice | 从值中切片子字符串。 |
| col.str.startswith | 返回布尔值，指示值是否以模式开头。 |
| col.str.strip | 删除前导和尾部空白字符。 |
| col.str.title | 将值中每个单词大写，并将其余字符小写。 |
| col.str.upper | 将值大写。 |
| col.str.isalnum | 返回布尔值，指示值是否为字母数字值。 |
| col.str.isalpha | 返回布尔值，指示值是否为字母字符。 |
| col.str.isdigit | 返回布尔值，指示值是否为数字。 |
| col.str.isspace | 返回布尔值，指示值是否为空白字符。 |
| col.str.islower | 返回布尔值，指示值是否为小写。 |
| col.str.isupper | 返回布尔值，指示值是否为大写。 |
| col.str.istitle | 返回布尔值，指示值是否等效于标题表示形式。（请参阅 title 方法。） |
| col.str.isnumeric | 返回布尔值，指示值是否为数字表示形式。 |
| col.str.isdecimal | 返回布尔值，指示值是否为小数表示形式。 |

除字符串列方法外，您还可以在日期、时间和日期时间列上使用以下日期/时间属性。

| 属性 | 描述 |
|---|---|
| col.dt.year | 返回日期/时间/日期时间的年份。 |
| col.dt.month | 返回日期/时间/日期时间的月份，其中一月为 1，十二月为 12。 |
| col.dt.day | 返回日期/时间/日期时间的月份中的日期。 |
| col.dt.hour | 返回日期/时间/日期时间的小时（0-24）。 |
| col.dt.minute | 返回日期/时间/日期时间的分钟（0-59）。 |
| col.dt.second | 返回日期/时间/日期时间的秒（0-59）。 |
| col.dt.microsecond | 返回日期/时间/日期时间的微秒（0-999999）。 |
| col.dt.nanosecond | 返回日期/时间/日期时间的纳秒。由于 CAS 的分辨率仅为一微秒，此属性始终返回零。 |
| col.dt.week | 返回日期/时间/日期时间的年份中的周数。 |
| col.dt.weekofyear | 与 week 属性相同。 |
| col.dt.dayofweek | 返回日期/时间/日期时间的星期几。星期一为 0，星期日为 6。 |
| col.dt.weekday | 与 dayofweek 属性相同。 |
| col.dt.dayofyear | 返回日期/时间/日期时间的年份中的序数天数。 |
| col.dt.quarter | 返回日期/时间/日期时间的年份季度。 |
| col.dt.is_month_start | 布尔值，指示日期/时间/日期时间是否为月份的第一天。 |
| col.dt.is_month_end | 布尔值，指示日期/时间/日期时间是否为月份的最后一天。 |
| col.dt.is_quarter_start | 布尔值，指示日期/时间/日期时间是否为季度的第一天。 |
| col.dt.is_quarter_end | 布尔值，指示日期/时间/日期时间是否为季度的最后一天。 |
| col.dt.is_year_start | 布尔值，指示日期/时间/日期时间是否为年份的第一天。 |
| col.dt.is_year_end | 布尔值，指示日期/时间/日期时间是否为年份的最后一天。 |
| col.dt.daysinmonth | 返回日期/时间/日期时间月份中的天数。 |
| col.dt.days_in_month | 与 daysinmonth 相同。 |

请注意，在 CAS 时间值上调用任何前面的方法时，任何返回日期相关组件的方法都使用当前日期。在 CAS 日期上调用时间相关方法时，值始终为零。

使用 Python 语法在 CAS 中执行强大的过滤器非常简单。然而，与 DataFrames 的相似之处并未到此结束。CASTable 对象还可以使用类似技术创建计算列和分组。这些主题将在下一节中介绍。

### 即时数据整理

准备数据以用于报告或建模时，需要进行一定量的“数据整理”。数据整理是指数据操作，包括将数据从一种格式转换为另一种格式、分组处理以及数据聚合。在大型数据集上进行此类操作往往会成为理解数据的瓶颈，因为大多数数据操作步骤都要求您创建数据的新副本或在集群的节点之间移动数据。在 CAS 中，提供了多种方法来加快数据整理步骤，例如临时计算列和分组处理。这两种方法都不需要复制数据或移动数据。

### 创建计算列

您不仅可以使用基于 CASColumn 的表达式来过滤 CASTable 对象，还可以使用它们来构建计算列。与将表达式的结果与另一个值进行比较不同，您只需将其设置为 CASTable 对象上的键即可。下面是一个示例，它将 sepal_length 和 sepal_width 相加，然后将结果乘以 2。结果是一个 CASColumn 对象，我们将其设置为 sepal_factor。

```
In [92]: sorttbl['sepal_factor'] = ((sorttbl.sepal_length
+ sorttbl.sepal_width)
* 2)
```

```
In [93]: sorttbl.head()
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 7.9 | 3.8 | 6.4 | 2.0 | virginica |
| 1 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 2 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 3 | 7.7 | 3.0 | 6.1 | 2.3 | virginica |
| 4 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |

| | sepal_factor |
|---|---|
| 0 | 23.4 |
| 1 | 20.6 |
| 2 | 21.0 |
| 3 | 21.4 |
| 4 | 23.0 |

sepal_factor 列是一个计算列，不存在于原始 CAS 表中。它是在执行操作时“即时”生成的临时列。这些列仅在操作期间存在，对任何其他操作都不可见。计算列非常高效，因为您可以使用计算列动态过滤或扩展数据，而无需实际复制数据来创建这些额外的过滤器或列。您还可以从其他计算列创建计算列。在以下代码中，我们将使用之前计算的列作为新计算列表达式的一部分。

```
In [94]: sorttbl['total_factor'] = sorttbl.sepal_factor + \
    sorttbl.petal_width + \
    sorttbl.petal_length
```

```
In [95]: sorttbl.head()
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 7.9 | 3.8 | 6.4 | 2.0 | virginica |
| 1 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 2 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 3 | 7.7 | 3.0 | 6.1 | 2.3 | virginica |
| 4 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |

| | sepal_factor | total_factor |
|---|---|---|
| 0 | 23.4 | 31.8 |
| 1 | 20.6 | 29.8 |
| 2 | 21.0 | 29.7 |
| 3 | 21.4 | 29.8 |
| 4 | 23.0 | 31.9 |

head 方法的输出显示，额外的列现在已在表中可用。您甚至可以基于常量或 Python 表达式（在客户端上求值）而不是基于表中的数据来创建计算列。

```
In [96]: sorttbl['names'] = 'sepal / petal'
```

```
In [97]: sorttbl.head()
```

| | sepal_length | sepal_width | petal_length | petal_width | species |
|---|---|---|---|---|---|
| 0 | 7.9 | 3.8 | 6.4 | 2.0 | virginica |
| 1 | 7.7 | 2.6 | 6.9 | 2.3 | virginica |
| 2 | 7.7 | 2.8 | 6.7 | 2.0 | virginica |
| 3 | 7.7 | 3.0 | 6.1 | 2.3 | virginica |
| 4 | 7.7 | 3.8 | 6.7 | 2.2 | virginica |

| | sepal_factor | total_factor | names |
|---|---|---|---|
| 0 | 23.4 | 8.4 | sepal / petal |
| 1 | 20.6 | 9.2 | sepal / petal |
| 2 | 21.0 | 8.7 | sepal / petal |
| 3 | 21.4 | 8.4 | sepal / petal |
| 4 | 23.0 | 8.9 | sepal / petal |

您还可以使用过滤部分中描述的任何数值、字符串和日期/时间方法来构建计算列。

```
In [98]: sorttbl['cap_names'] = sorttbl.names.str.title()
```

```
In [99]: sorttbl.head()
```

| species | sepal_length | sepal_width | petal_length | petal_width |
|---|---|---|---|---|
| 0 | 4.3 | 3.0 | 1.1 | 0.1 |
| 1 | 4.4 | 2.9 | 1.4 | 0.2 |
| 2 | 4.4 | 3.0 | 1.3 | 0.2 |
| 3 | 4.4 | 3.2 | 1.3 | 0.2 |
| 4 | 4.5 | 2.3 | 1.3 | 0.3 |

| | sepal_factor | total_factor | names | cap_names |
|---|---|---|---|---|
| 0 | 14.6 | 15.8 | sepal / petal | Sepal / Petal |
| 1 | 14.6 | 16.2 | sepal / petal | Sepal / Petal |
| 2 | 14.8 | 16.3 | sepal / petal | Sepal / Petal |





| 花瓣 | 3 | 15.2 | 16.7 | 萼片 / 花瓣 | 萼片 / |
|---|---|---|---|---|---|
| 花瓣 | 4 | 13.6 | 15.2 | 萼片 / 花瓣 | 萼片 / |
| 花瓣 | | | | | |

现在我们已经了解了如何过滤数据并创建计算列，让我们来看看按数据值对数据进行分组的主题。

### 按组处理

许多分析操作和 Pandas DataFrame 方法都支持按表中一个或多个列的值进行分组。在 CASTable 对象中应用按组分组有几种方法，其中一种是从 DataFrame API 借用的。

将按组分组应用于 CASTable 对象的最直接方法是使用 groupby 参数。本示例将以 Iris 表为例。

```
In [100]: tbl.set_param('groupby', ['species'])
```

```
In [101]: tbl
Out[101]: CASTable('DATA.IRIS',
caslib='CASUSER(username)',
groupby=['species'])
```

现在我们已经设置了一些分组变量，将运行摘要操作。

```
In [102]: tbl.summary(subset=['min', 'max'])
Out[102]:
[ByGroupInfo]
```

| | 物种 | 物种_f | _key_ |
|---|---|---|---|
| 0 | setosa | setosa | setosa |
| 1 | versicolor | versicolor | versicolor |
| 2 | virginica | virginica | virginica |

### [ByGroup1.Summary]

### DATA.IRIS 的描述性统计

| 物种 | 列 | 最小值 | 最大值 |
|---|---|---|---|
| setosa | sepal_length | 4.3 | 5.8 |
| setosa | sepal_width | 2.3 | 4.4 |
| setosa | petal_length | 1.0 | 1.9 |
| setosa | petal_width | 0.1 | 0.6 |

### [ByGroup2.Summary]

### DATA.IRIS 的描述性统计

| 物种 | 列 | 最小值 | 最大值 |
|---|---|---|---|
| versicolor | sepal_length | 4.9 | 7.0 |
| versicolor | sepal_width | 2.0 | 3.4 |
| versicolor | petal_length | 3.0 | 5.1 |
| versicolor | petal_width | 1.0 | 1.8 |

### [ByGroup3.Summary]

### DATA.IRIS 的描述性统计

| 物种 | 列 | 最小值 | 最大值 |
|---|---|---|---|
| virginica | sepal_length | 4.9 | 7.9 |
| virginica | sepal_width | 2.2 | 3.8 |
| virginica | petal_length | 4.5 | 6.9 |
| virginica | petal_width | 1.4 | 2.5 |

+ 耗时: 0.0082s, 用户: 0.006s, 系统: 0.007s, 内存: 1.94mb

你可以看到，现在输出的是多个表，而不是在不使用分组时运行摘要操作所生成的单个表。第一个表名为 ByGroupInfo。该表包含后续所有按组分组表的信息。如果按组分组的数量很多，并且你希望提前了解它们以便为从服务器返回的表做好准备，则此信息更有用。其余表分别对应每个按组分组。

每个按组分组都会生成一个新的输出表。该输出的键名是表名加上标签 ByGroup# 作为前缀，其中 # 是分组的索引（从 1 开始）。未应用按组分组时，摘要操作会创建名为 Summary 的表。应用按组分组后，结果键为 ByGroup1.Summary、ByGroup2.Summary，依此类推。

我们提到，用于应用按组分组的 DataFrame 方法也适用于 CASTable 对象。DataFrame 的 groupby 方法用于对数据进行分组。在以下示例中，我们从表中删除 groupby 参数，然后改用 groupby 方法来应用按组分组。

```
In [103]: tbl.del_param('groupby')
```

```
In [104]: tbl
Out[104]: CASTable('DATA.IRIS',
caslib='CASUSER(username)')
```

```
In [105]: grptbl = tbl.groupby(['species'])
```

```
In [106]: grptbl
Out[106]: <swat.cas.table.CASTableGroupBy at 0x7f2148e12358>
```

你会注意到，使用此方法时，我们不会得到一个 CASTable 对象。相反，我们得到一个 CASTableGroupBy 对象。该对象对应于 Pandas GroupBy 对象。该对象在许多方面的工作方式都很像 DataFrame 对象。例如，你仍然可以调用大多数 DataFrame 方法、在其上调用 CAS 操作、访问列等等，但 CASTableGroupBy 对象还添加了用于以各种方式遍历按组分组的方法。

在 grptbl 变量上使用摘要操作表明，我们得到的结果与在 CASTable 对象上使用 groupby 参数时相同。

```
In [107]: grptbl.summary(subset=['min', 'max'])
Out[107]:
[ByGroupInfo]
```

| | 物种 | 物种_f | _key_ |
|---|---|---|---|
| 0 | setosa | setosa | setosa |
| 1 | versicolor | versicolor | versicolor |
| 2 | virginica | virginica | virginica |

### [ByGroup1.Summary]

### DATA.IRIS 的描述性统计

| 物种 | 列 | 最小值 | 最大值 |
|---|---|---|---|
| setosa | sepal_length | 4.3 | 5.8 |
| setosa | sepal_width | 2.3 | 4.4 |
| setosa | petal_length | 1.0 | 1.9 |
| setosa | petal_width | 0.1 | 0.6 |

### [ByGroup2.Summary]

### DATA.IRIS 的描述性统计

| 物种 | 列 | 最小值 | 最大值 |
|---|---|---|---|
| versicolor | sepal_length | 4.9 | 7.0 |
| versicolor | sepal_width | 2.0 | 3.4 |
| versicolor | petal_length | 3.0 | 5.1 |
| versicolor | petal_width | 1.0 | 1.8 |

### [ByGroup3.Summary]

### DATA.IRIS 的描述性统计

| 物种 | 列 | 最小值 | 最大值 |
|---|---|---|---|
| virginica | sepal_length | 4.9 | 7.9 |
| virginica | sepal_width | 2.2 | 3.8 |
| virginica | petal_length | 4.5 | 6.9 |
| virginica | petal_width | 1.4 | 2.5 |

```
+ Elapsed: 0.00862s, user: 0.008s, sys: 0.009s, mem: 1.98mb
```

### 合并按组分组

如果你已经在使用 Pandas，可能希望将所有按组分组表合并到一个 DataFrame 中，以便像往常一样继续工作流。幸运的是，CASResults 对象上有一个方法可用于将按组分组表合并到一个 DataFrame 中：concat_bygroups。

```
In [108]: grpsumm = grptbl.summary(subset=['min', 'max'])
```

```
In [109]: grpsumm.concat_bygroups()
```

```
Out[109]:
[Summary]
```

### DATA.IRIS 的描述性统计

| 物种 | 列 | 最小值 | 最大值 |
|---|---|---|---|
| setosa | sepal_length | 4.3 | 5.8 |
| setosa | sepal_width | 2.3 | 4.4 |
| setosa | petal_length | 1.0 | 1.9 |
| setosa | petal_width | 0.1 | 0.6 |
| versicolor | sepal_length | 4.9 | 7.0 |
| versicolor | sepal_width | 2.0 | 3.4 |
| versicolor | petal_length | 3.0 | 5.1 |
| versicolor | petal_width | 1.0 | 1.8 |
| virginica | sepal_length | 4.9 | 7.9 |
| virginica | sepal_width | 2.2 | 3.8 |
| virginica | petal_length | 4.5 | 6.9 |
| virginica | petal_width | 1.4 | 2.5 |

此方法保留所有 DataFrame 索引信息，因此可以将其视为启用按组分组的原生 DataFrame 方法的输出。

如果你更希望保持按组分组表分开，CASResults 对象上还有几个其他方法可用于查询特定表名或组。

### 按表名选择结果键

与摘要操作不同，某些 CAS 操作会返回多个结果表名，包括相关性操作。我们不会详细解释相关性操作，但在示例中使用它从结果集中选择特定表名。我们仍将使用前一个示例中的 grptbl 变量作为起点。

```
In [110]: grpcorr = grptbl.correlation()
```

```
In [111]: grpcorr
Out[111]:
[ByGroupInfo]
ByGroupInfo
```

| | 物种 | 物种_f | _key_ |
|---|---|---|---|
| 0 | setosa | setosa | setosa |
| 1 | versicolor | versicolor | versicolor |
| 2 | virginica | virginica | virginica |

### [ByGroup1.CorrSimple]

### DATA.IRIS 相关性分析中的汇总统计

| 物种 | 变量 | N | 均值 | 求和 | 标准差 | 最小值 |
|---|---|---|---|---|---|---|
| setosa | sepal_length | 50.0 | 5.006 | 250.3 | 0.352490 | 4.3 |
| setosa | sepal_width | 50.0 | 3.418 | 170.9 | 0.381024 | 2.3 |
| setosa | petal_length | 50.0 | 1.464 | 73.2 | 0.173511 | 1.0 |
| setosa | petal_width | 50.0 | 0.244 | 12.2 | 0.107210 | 0.1 |
| | 最大值 | | | | | |
| 物种 | | | | | | |
| setosa | | 5.8 | | | | |
| setosa | | 4.4 | | | | |
| setosa | | 1.9 | | | | |
| setosa | | 0.6 | | | | |

### [ByGroup1.Correlation]

### DATA.IRIS 的皮尔逊相关系数

| 物种 | 变量 | sepal_length | sepal_width | petal_length |
|---|---|---|---|---|
| setosa | sepal_length | 1.000000 | 0.746780 | 0.263... |
| setosa | sepal_width | 0.746780 | 1.000000 | 0.176... |
| setosa | petal_length | 0.263874 | 0.176695 | 1.000... |
| setosa | petal_width | 0.279092 | 0.279973 | 0.306... |
| | petal_width | | | | |
| 物种 | | | | |



| | |
|---|---|
| setosa | 0.279092 |
| setosa | 0.279973 |
| setosa | 0.306308 |
| setosa | 1.000000 |
| ... 已截断 ... | |

如您在前面的输出中所见，相关操作会生成名为 CorrSimple 和 Correlation 的表。这些表会出现在输出的每个 by 分组中。如果我们只想从输出中选择 Correlation 表，可以使用 get_tables 方法。该方法接受表名，并返回结果集中所有具有该名称的表列表。表名不应包含 ByGroup#. 前缀。

```
In [112]: grpcorr.get_tables('Correlation')
Out[112]:
[Pearson Correlation Coefficients for DATA.IRIS
```

| Variable | sepal_length | sepal_width | petal_length |
|---|---|---|---|
| species | | | |
| setosa sepal_length | 1.000000 | 0.746780 | 0.2638 |
| setosa sepal_width | 0.746780 | 1.000000 | 0.1766 |
| setosa petal_length | 0.263874 | 0.176695 | 1.0000 |
| setosa petal_width | 0.279092 | 0.279973 | 0.3068 |

| petal_width |
|---|
| species |
| setosa 0.279092 |
| setosa 0.279973 |
| setosa 0.306308 |
| setosa 1.000000 |

DATA.IRIS 的 Pearson 相关系数

| Variable | sepal_length | sepal_width | petal_length |
|---|---|---|---|
| species | | | |
| versicolor sepal_length | 1.000000 | 0.525911 | 0.7... |
| versicolor sepal_width | 0.525911 | 1.000000 | 0.5... |
| versicolor petal_length | 0.754049 | 0.560522 | 1.0... |
| versicolor petal_width | 0.546461 | 0.663999 | 0.7... |

| species petal_width |
|---|
| versicolor 0.546461 |
| versicolor 0.663999 |
| versicolor 0.786668 |
| versicolor 1.000000 |

DATA.IRIS 的 Pearson 相关系数

| Variable | sepal_length | sepal_width | petal_length |
|---|---|---|---|
| species | | | |
| virginica sepal_length | 1.000000 | 0.457228 | 0.8... |
| virginica sepal_width | 0.457228 | 1.000000 | 0.4... |
| virginica petal_length | 0.864225 | 0.401045 | 1.00 |
| virginica petal_width | 0.281108 | 0.537728 | 0.32 |

| petal_width |
|---|
| virginica 0.281108 |
| virginica 0.537728 |
| virginica 0.322108 |
| virginica 1.000000 |

在前面的代码中，您可以看到我们现在有一个与 Correlation 表对应的 DataFrames 列表。可以使用 SWAT 中的 concat 函数将 Correlation 表合并为单个 DataFrame。

```
In [113]: swat.concat(grpcorr.get_tables('Correlation'))
Out[113]:
Pearson Correlation Coefficients for DATA.IRIS
```

Variable sepal_length sepal_width petal_length
species setosa sepal_length 1.000000 0.746780 0.2...
setosa sepal_width 0.746780 1.000000 0.17...
setosa petal_length 0.263874 0.176695 1.00
setosa petal_width 0.279092 0.279973 0.30
versicolor sepal_length 1.000000 0.525911 0.75
versicolor sepal_width 0.525911 1.000000 0.56
versicolor petal_length 0.754049 0.560522 1.00
versicolor petal_width 0.546461 0.663999 0.78
virginica sepal_length 1.000000 0.457228 0.86
virginica sepal_width 0.457228 1.000000 0.40
virginica petal_length 0.864225 0.401045 1.00
virginica petal_width 0.281108 0.537728 0.32
petal_width

| species | |
|---|---|
| setosa | 0.279092 |
| setosa | 0.279973 |
| setosa | 0.306308 |
| setosa | 1.000000 |
| versicolor | 0.546461 |
| versicolor | 0.663999 |
| versicolor | 0.786668 |
| versicolor | 1.000000 |
| virginica | 0.281108 |
| virginica | 0.537728 |
| virginica | 0.322108 |
| virginica | 1.000000 |

我们已了解如何从结果集中选择特定的表名，但如果我们想选择特定的 by 组呢？这将在下一节中介绍。

### 选择特定的 By 组

CASResults 对象具有一个方法，可使用 by 分组变量的值从结果集中选择 by 组。此方法名为 get_group。如果指定一个值列表，get_group 将按通过 groupby 方法指定的方式匹配 by 分组变量。

```
In [114]: grpsumm.get_group(['versicolor'])
Out[114]:
[Summary]
Descriptive Statistics for DATA.IRIS
Column Min Max
species versicolor sepal_length 4.9 7.0
versicolor sepal_width 2.0 3.4
versicolor petal_length 3.0 5.1
versicolor petal_width 1.0 1.8
```

您还可以在 get_group 方法上使用关键字参数来指定所需的 by 分组变量。

```
In [115]: grpsumm.get_group(species='versicolor')
Out[115]:
[Summary]
```

### DATA.IRIS 的描述性统计

| species | Column | Min | Max |
|---|---|---|---|
| versicolor | sepal_length | 4.9 | 7.0 |
| versicolor | sepal_width | 2.0 | 3.4 |
| versicolor | petal_length | 3.0 | 5.1 |
| versicolor | petal_width | 1.0 | 1.8 |

关于 by 分组的最后一个讨论主题是，CAS 操作支持多组 by 分组的情况。

### 处理多组 By 分组

某些操作（例如 mdsummary）允许您指定多组 by 分组。此类操作的输出与前一节中示例所见的输出类似，只不过结果键会添加另一个前缀：ByGroupSet#。

```
In [116]: grpmdsumm = \
......: tbl.mdsummary(sets=[dict(groupby=
['sepal_length'])),
......: dict(groupby=
['petal_length']]))
```

```
In [117]: list(grpmdsumm.keys())
Out[117]:
['ByGroupSet1.ByGroupInfo',
'ByGroupSet1.ByGroup1.MDSummary',
'ByGroupSet1.ByGroup2.MDSummary',
'ByGroupSet1.ByGroup3.MDSummary',
...
'ByGroupSet2.ByGroupInfo',
'ByGroupSet2.ByGroup1.MDSummary',
'ByGroupSet2.ByGroup2.MDSummary',
'ByGroupSet2.ByGroup3.MDSummary',
...]
```

如您从前面的输出中所见，我们为每个 by 分组集获得一个 ByGroupSet#.ByGroupInfo 表，随后是该 by 分组集的所有表。可以使用 get_set 方法从结果中提取特定的 by 分组集。

```
In [118]: grpmdsumm.get_set(1)
```

```
Out[118]: [ByGroupInfo]
```

### ByGroupSet1.ByGroupInfo

| | sepal_length | sepal_length_f | _key_ |
|---|---|---|---|
| 0 | 5.0 | 5 | 5 |
| 1 | 6.0 | 6 | 6 |
| 2 | 7.0 | 7 | 7 |
| 3 | 4.3 | 4.3 | 4.3 |
| 4 | 4.4 | 4.4 | 4.4 |
| 5 | 4.5 | 4.5 | 4.5 |
| 6 | 4.6 | 4.6 | 4.6 |
| 7 | 4.7 | 4.7 | 4.7 |
| 8 | 4.8 | 4.8 | 4.8 |
| 9 | 4.9 | 4.9 | 4.9 |
| .. | ... | ... | ... |
| 25 | 6.7 | 6.7 | 6.7 |
| 26 | 6.8 | 6.8 | 6.8 |
| 27 | 6.9 | 6.9 | 6.9 |
| 28 | 7.1 | 7.1 | 7.1 |
| 29 | 7.2 | 7.2 | 7.2 |
| 30 | 7.3 | 7.3 | 7.3 |
| 31 | 7.4 | 7.4 | 7.4 |
| 32 | 7.6 | 7.6 | 7.6 |
| 33 | 7.7 | 7.7 | 7.7 |
| 34 | 7.9 | 7.9 | 7.9 |

[35 rows x 3 columns]

### [ByGroup1.MDSummary]

DATA.IRIS 的描述性统计

| | Column | Min | Max | N | NMiss | Mean | Std |
|---|---|---|---|---|---|---|---|
| sepal_length | sepal_length | 5.0 | 5.0 | 10.0 | 0.0 | 5.00 | 50. |
| 5 | sepal_width | 2.0 | 3.6 | 10.0 | 0.0 | 3.12 | 31. |
| 5 | petal_length | 1.2 | 3.5 | 10.0 | 0.0 | 1.84 | 18. |
| 5 | petal_width | 0.2 | 1.0 | 10.0 | 0.0 | 0.43 | 4. |

| | sepal_length | Std | StdErr | Var | USS | CSS |
|---|---|---|---|---|---|---|
| 5 | 0.000000 | 0.000000 | 0.000000 | 250.00 | 0.000 |
| 5 | 0.543241 | 0.171788 | 0.295111 | 100.00 | 2.656 |
| 5 | 0.834266 | 0.263818 | 0.696000 | 40.12 | 6.264 |
| 5 | 0.326769 | 0.103333 | 0.106778 | 2.81 | 0.961 |

| | sepal_length | CV | TValue | ProbT |
|---|---|---|---|---|
| 5 | 0.000000 | NaN | NaN |
| 5 | 17.411580 | 18.161922 | 2.121189e-08 |
| 5 | 45.340551 | 6.974502 | 6.505533e-05 |
| 5 | 75.992719 | 4.161290 | 2.443024e-03 |

### [ByGroup2.MDSummary]

DATA.IRIS 的描述性统计

| | Mean | Sum | Column | Min | Max | N | NMiss |
|---|---|---|---|---|---|---|---|
| sepal_length | 6 | sepal_length | 6.0 | 6.0 | 6.0 | 0.0 | 6.000000 |
| 6 | sepal_width | 2.2 | 3.4 | 6.0 | 0.0 | 2.733333 |
| 6 | petal_length | 4.0 | 5.1 | 6.0 | 0.0 | 4.650000 |
| 6 | petal_width | 1.0 | 1.8 | 6.0 | 0.0 | 1.500000 |

| | sepal_length | Std | StdErr | Var | USS | CSS |
|---|---|---|---|---|---|---|
| 6 | 0.000000 | 0.000000 | 0.000000 | 216.00 | 0.000000 |
| 6 | 0.471876 | 0.192642 | 0.222667 | 45.94 | 1.113333 |
| 6 | 0.403733 | 0.164823 | 0.163000 | 130.55 | 0.815000 |
| 6 | 0.268328 | 0.109545 | 0.072000 | 13.86 | 0.360000 |

| | sepal_length | CV | TValue | ProbT |
|---|---|---|---|---|
| 6 | 0.000000 | NaN | NaN |
| 6 | 17.263745 | 14.188635 | 0.000031 |
| 6 | 8.682421 | 28.212059 | 0.000001 |

... 已截断 ...

您会发现，使用 get_set 方法时，会返回一个新的 CASResults 对象，该对象对应于特定 by 分组集的输出。然后可以在该结果上使用 get_tables、concat_bygroups 或 get_group，就像我们在上一节的示例中所做的那样。

```
In [119]: grpmdsumm.get_set(1).concat_bygroups()
Out[119]:
[MDSummary]
```

### DATA.IRIS 的描述性统计

| | Column | Min | Max | N | NMiss | Mean |
|---|---|---|---|---|---|---|
| 5 | sepal_length | 5.0 | 5.0 | 10.0 | 0.0 | 5.000000 |
| 5 | sepal_width | 2.0 | 3.6 | 10.0 | 0.0 | 3.120000 |
| 5 | petal_length | 1.2 | 3.5 | 10.0 | 0.0 | 1.840000 |
| 5 | petal_width | 0.2 | 1.0 | 10.0 | 0.0 | 0.430000 |
| 6 | sepal_length | 6.0 | 6.0 | 6.0 | 0.0 | 6.000000 |
| 6 | sepal_width | 2.2 | 3.4 | 6.0 | 0.0 | 2.733333 |
| 6 | petal_length | 4.0 | 5.1 | 6.0 | 0.0 | 4.650000 |
| 6 | petal_width | 1.0 | 1.8 | 6.0 | 0.0 | 1.500000 |
| 7 | sepal_length | 7.0 | 7.0 | 1.0 | 0.0 | 7.000000 |
| 7 | sepal_width | 3.2 | 3.2 | 1.0 | 0.0 | 3.200000 |
| ... | ... | ... | ... | ... | ... | ... |
| 7.6 | petal_length | 6.6 | 6.6 | 1.0 | 0.0 | 6.600000 |
| 7.6 | petal_width | 2.1 | 2.1 | 1.0 | 0.0 | 2.100000 |
| 7.7 | sepal_length | 7.7 | 7.7 | 4.0 | 0.0 | 7.700000 |
| 7.7 | sepal_width | 2.6 | 3.8 | 4.0 | 0.0 | 3.050000 |
| 7.7 | petal_length | 6.1 | 6.9 | 4.0 | 0.0 | 6.600000 |
| 7.7 | petal_width | 2.0 | 2.3 | 4.0 | 0.0 | 2.200000 |
| 7.9 | sepal_length | 7.9 | 7.9 | 1.0 | 0.0 | 7.900000 |
| 7.9 | sepal_width | 3.8 | 3.8 | 1.0 | 0.0 | 3.800000 |
| 7.9 | petal_length | 6.4 | 6.4 | 1.0 | 0.0 | 6.400000 |
| 7.9 | petal_width | 2.0 | 2.0 | 1.0 | 0.0 | 2.000000 |

... 已截断 ...

## 结论




如果你熟悉 Pandas DataFrames，希望，CASTable 对象中大部分 API 的使用能帮助你过渡到 CAS 的世界。我们介绍了使用一些受支持的 DataFrame 方法的基础知识，使用各种形式的索引和迭代，使用表达式进行过滤，创建计算列，以及使用分组。有了所有这些“掌握在手中”，我们可以在接下来的章节中查看一些更高级的统计数据。

## 第 7 章：数据探索与汇总统计

### 概览

- 描述性统计
- 直方图
- 百分位数
- 相关性

### 分类变量汇总

- 不同值计数
- 频数
- Top K
- 交叉表

### 变量转换与维度缩减

- 变量分箱
- 变量填补

### 结论

### 概览

使用表格或可视化输出描述表中的列，通常是数据分析或统计建模过程的第一步。在本章中，你将学习如何使用 CAS 来探索和汇总数据。主题包括汇总连续变量和分类变量、数据转换、维度缩减，以及使用 Python Bokeh 包进行相关可视化。

让我们先将本地目录中的 Organics Purchase 数据集上传到 CAS。在本示例中，conn 是连接到 CAS 服务器上会话的 CAS 对象。有关在 CAS 中管理数据的更多信息，请参阅第 4 - 6 章。

```
In [1]: organics =
conn.upload('yourSamplePath/organics.sashdat')
```

我们还导入 Pandas 和 Bokeh 包：

```
In [2]: import pandas as pd
...: from bokeh.charts import Bar, Scatter,
output_file, show, Area
```

### 连续变量汇总

simple 动作集提供了几个有用的动作，用于单变量和多变量数据探索与汇总。类似于你在之前章节中了解的一些动作集，例如 builtins 和 table，当你启动新的 CAS 服务器时，simple 动作集也会预加载。因此，你可以在 organics 变量上使用它，该变量是你刚刚上传的数据集 organics.sashdat 的 CASTable 引用。

### 描述性统计

让我们从基本的 summary 动作开始：

```
In [3]: organics.summary()
Out[3]:
[Summary]
```

| 列 | 最小值 | 最大值 | 非缺失值数 | 缺失值数 |
|---|---|---|---|---|
| DemAffl | 0.00 | 34.00 | 1606488.0 | 82460.0 |
| DemAge | 18.00 | 79.00 | 1574340.0 | 114608.0 |
| PromTime | 0.00 | 39.00 | 1667592.0 | 21356.0 |
| purchase_3mon | 698.44 | 1188.06 | 1688948.0 | 0.0 |
| purchase_6mon | 1668.77 | 2370.87 | 1688948.0 | 0.0 |
| purchase_9mon | 2624.09 | 3468.72 | 1688948.0 | 0.0 |
| purchase_12mon | 3698.92 | 4684.88 | 1688948.0 | 0.0 |

| | 均值 | 求和 | 标准差 | 标准误 | 方差 |
|---|---|---|---|---|---|
| | 8.711893 | 1.399555e+07 | 3.421045 | 0.002699 | 11.7 |
| | 53.797152 | 8.469501e+07 | 13.205734 | 0.010525 | 174.3 |
| 2 | 6.564670 | 1.094719e+07 | 4.657008 | 0.003606 | 21.6 |
| 3 | 950.027539 | 1.604547e+09 | 50.067179 | 0.038525 | 2506.72 |
| 4 | 2049.979250 | 3.462308e+09 | 70.731010 | 0.054425 | 5002.8 |
| 5 | 3070.016785 | 5.185099e+09 | 86.588115 | 0.066627 | 7497.5 |
| 6 | 4189.994798 | 7.076683e+09 | 100.009042 | 0.076954 | 10001.8 |

| 索引 | 未校正平方和 | 校正平方和 | 变异系数 | T 统计量值 | p 值 |
|---|---|---|---|---|---|
| 0 | 1.407294e+08 | 1.880160e+07 | 39.268672 | 3227.695308 | 0.0 |
| 1 | 4.830901e+09 | 2.745512e+08 | 24.547273 | 5111.472302 | 0.0 |
| 2 | 1.080310e+08 | 3.616625e+07 | 70.940468 | 1820.333053 | 0.0 |
| 3 | 1.528598e+12 | 4.233721e+09 | 5.270077 | 24659.894243 | 0.0 |
| 4 | 7.106110e+12 | 8.449592e+09 | 3.450328 | 37665.847454 | 0.0 |
| 5 | 1.593100e+13 | 1.266288e+10 | 2.820444 | 46077.679978 | 0.0 |
| 6 | 2.966816e+13 | 1.689252e+10 | 2.386854 | 54448.053001 | 0.0 |

在本示例中，你执行 summary 动作以生成 organics 数据集中所有数值列的描述性统计信息。summary 动作生成的默认统计信息在下表中描述：

| 统计量 | 说明 |
|---|---|
| Min | 最小值 |
| Max | 最大值 |
| N | 具有非缺失值的观测值数量 |
| NMiss | 具有缺失值的观测值数量 |
| Sum | 求和 |
| Std | 标准差 |
| StdErr | 标准误 |
| Var | 方差 |
| USS | 未校正平方和 |
| CSS | 校正平方和 |
| CV | 变异系数 |
| TValue | 假设检验的 T 统计量值 |
| ProbT | T 统计量的 p 值 |

让我们处理特定的一组列。你可以设置 summary 动作的 inputs 参数，以获取指定列的描述性统计信息：

```
In [4]: varlist = ['DemAge', 'Purchase_12mon',
'Purchase_6mon']
...: organics.summary(inputs=varlist)
Out[4]:
[Summary]
```

### ORGANICS 的描述性统计

| 索引 | 列 | 最小值 | 最大值 | 非缺失值数 | 缺失值数 |
|---|---|---|---|---|---|
| 0 | DemAge | 18.00 | 79.00 | 1574340.0 | 114608.0 |
| 1 | purchase_12mon | 3698.92 | 4684.88 | 1688948.0 | 0.0 |
| 2 | purchase_6mon | 1668.77 | 2370.87 | 1688948.0 | 0.0 |

| 索引 | 均值 | 求和 | 标准差 | 标准误 |
|---|---|---|---|---|
| 0 | 53.797152 | 8.469501e+07 | 13.205734 | 0.010525 |
| 1 | 4189.994798 | 7.076683e+09 | 100.009042 | 0.076954 |
| 2 | 2049.979250 | 3.462308e+09 | 70.731010 | 0.054425 |

| 索引 | 未校正平方和 | 校正平方和 | 变异系数 | T 统计量值 | p 值 |
|---|---|---|---|---|---|
| 0 | 4.830901e+09 | 2.745512e+08 | 24.547273 | 5111.472302 | 0.0 |
| 1 | 2.966816e+13 | 1.689252e+10 | 2.386854 | 54448.053001 | 0.0 |
| 2 | 7.106110e+12 | 8.449592e+09 | 3.450328 | 37665.847454 | 0.0 |

此代码仅为你指定的列生成汇总统计信息：DemAge、Purchase_12mon 和 Purchase_6mon。在下一个示例中，我们计算最近购买金额列的汇总统计信息，并将结果保存在本地对象中。

```
In [5]: varlist = ['Purchase_3mon', 'Purchase_6mon',
'Purchase_9mon',
'Purchase_12mon']
...: result = organics.summary(inputs=varlist)
```

结果是一个 CASResults 对象，包含日志、性能数据、服务器信息以及提交的 CAS 动作的输出。

例如，你可以打印前面 summary 动作的运行时间：

```
In [6]: print(result.performance.cpu_system_time)
print(result.performance.cpu_user_time)
```

```
Out[6]:
0.766884
0.367944
```

CAS 动作可能返回一个或多个由 CASResult 对象的键引用的表。在本示例中，summary 动作仅返回了一个汇总表。

```
In [7]: list(result.keys())
```

```
Out[7]: ['Summary']
```

结果表以 SASDataFrame 对象的形式返回。因为 SASDataFrame 是 Pandas DataFrame 的子类，它可以与 Pandas 以及许多支持 DataFrame 的 Python 包无缝协作。例如，你可以使用 stack 方法重新排列输出的汇总表。

```
In [8]: df = result['Summary']
...: df.columns
```

```
Out[8]: Index((['Column', 'Min', 'Max', 'N', 'NMiss',
'Mean', 'Sum', 'Std', 'StdErr', 'Var', 'USS', 'CSS', 'CV',
'TValue', 'ProbT'], dtype='object'))
```

```
In [9]: df.index = df['Column']
...: stackedDf = df[['Min','Mean','Max']].stack()
...: print(stackedDf)
```

```
Out[9]:
Column
purchase_3mon Min 698.440000
Mean 950.006638
Max 1188.060000
purchase_6mon Min 1668.770000
Mean 2049.98809
```

| 变量 | 统计量 | 值 |
|---|---|---|
| purchase_9mon | 最大值 | 2370.870000 |
| | 最小值 | 2624.090000 |
| | 均值 | 3070.037322 |
| purchase_12mon | 最大值 | 3468.720000 |
| | 最小值 | 3704.700000 |
| | 均值 | 4190.004978 |
| | 最大值 | 4684.880000 |

你还可以使用 Bokeh 包，使用 summary 动作生成的汇总统计信息生成柱状图。

```
In [10]: p = Bar(df, 'Column', values='Mean',
    ...:     color='#1f77b4', agg='mean', title='',
    ...:     xlabel = '', ylabel = 'Frequency')
    ...: output_file('visuall.html')
    ...: show(p)




![](img/69849ce92238e837aae657650debea64_231_0.png)

有时按段汇总数据很有用，这通过 groupby 参数实现。

```python
In [11]: organics.groupby='DemGender'
   ...: result = organics.summary(inputs='DemAge')
```

groupby 参数将数据分为三个 DemGender 段：F、M 或 U。同时，它还会分别汇总每个数据段的 DemAge 列。汇总统计信息以三个不同的 DataFrame 形式返回。

```python
In [12]: list(result.keys())
Out[12]: ['ByGroupInfo', 'ByGroup1.Summary',
'ByGroup2.Summary',
'ByGroup3.Summary']
```

在此示例中，summary 动作还会返回一个名为 ByGroupInfo 的表，用于提供关于 by 组的基本信息。

```python
In [13]: result['ByGroupInfo']
Out[13]:
ByGroupInfo
```

| | DemGender | DemGender_f__key__ |
|---|---|---|
| 0 | F | F |
| 1 | M | M |
| 2 | U | U |

要将这些表合并为一个结果表，请使用 CASResults 的 concat_bygroups 方法。它会返回一个新的 CASResults 对象，其中包含所有已连接的 by 组表。

```python
In [14]: result2 = result.concat_bygroups()
....: result2['Summary']
[['N','Min','Mean','Max','Std']]
```

# Out[14]:
ORGANICS 的描述性统计

| DemGender | N | Min | Mean | Max | Std |
|---|---|---|---|---|---|
| F | 861460.0 | 18.0 | 52.880723 | 79.0 | 13.546649 |
| M | 411768.0 | 18.0 | 54.535807 | 79.0 | 12.817555 |
| U | 301112.0 | 18.0 | 55.408884 | 79.0 | 12.504695 |

当您指定分组变量时，summary 动作无需进行数据混洗即可按段汇总数据。事实上，您可以根据需要使用任意数量的分组变量。例如，下一个动作调用会按 DemGender 和 DemHomeowner 两列汇总 DemAge。

```python
In [15]: varlist='DemAge'
....: organics.groupby=['DemGender','DemHomeowner']
....: result =
organics.summary(inputs=varlist).concat_bygroups()
....: result['Summary'][['N','Min','Mean','Max','Std']]
```

Out[15]:

ORGANICS 的描述性统计

| | | N | Min | Mean | Max |
|---|---|---|---|---|---|
| DemGender | | | | | |
| DemHomeowner | | | | | |
| F | No | 560471.0 | 18.0 | 52.883482 | 79.0 |
| | Yes | 300989.0 | 18.0 | 52.875587 | 79.0 |
| M | No | 267238.0 | 18.0 | 54.525262 | 79.0 |
| | Yes | 144530.0 | 18.0 | 54.555303 | 79.0 |
| U | No | 195894.0 | 18.0 | 55.414745 | 79.0 |
| | Yes | 105218.0 | 18.0 | 55.397974 | 79.0 |

在此示例中，我们连接了 by 组表，并自动将分组变量的级别分配为底层 Pandas DataFrame 的索引。索引如下所示：

```python
In [16]: result['Summary'].index
Out[16]:
MultiIndex(levels=[['F', 'M', 'U'], ['No', 'Yes']],
           labels=[[0, 0, 1, 1, 2, 2], [0, 1, 0, 1, 0,
           1]],
           names=['DemGender', 'DemHomeowner'])
```

要从 CASTable 对象中删除分组变量，可以使用 Python del 语句或 CASTable 的 del_params 方法。删除分组变量后，summary 动作会针对整个数据集计算汇总统计信息。

```python
In [17]: del organics.groupby
```

您也可以使用

```python
In [18]: organics.del_param('groupby')
```

### 直方图

直方图是另一种用于汇总连续数据的有用可视化工具。直方图是通过 _等距分箱_ 对连续变量概率分布的估计。CAS dataPreprocess 动作集提供了一个 histogram 动作。在下一个示例中，我们针对 DemAge 列执行 histogram 动作：

```python
In [19]: result = organics.histogram(
   ...:     reqpacks=[{'nicebinning':False, 'nbins':10}],
   ...:     inputs=['Purchase_3mon']
   ...: )
```

```python
In [20]: result['BinDetails']
Out[20]:
```

ORGANICS 的分箱详细信息

| Variable | BinSetId | BinId | BinLowerBnd | BinUpperBnd |
|---|---|---|---|---|
| purchase_3mon | 1 | 1 | 698.440 | 747.402 |
| purchase_3mon | 1 | 2 | 747.402 | 796.364 |
| purchase_3mon | 1 | 3 | 796.364 | 845.326 |
| purchase_3mon | 1 | 4 | 845.326 | 894.288 |
| purchase_3mon | 1 | 5 | 894.288 | 943.250 |
| purchase_3mon | 1 | 6 | 943.250 | 992.212 |
| purchase_3mon | 1 | 7 | 992.212 | 1041.174 |
| purchase_3mon | 1 | 8 | 1041.174 | 1090.136 |
| purchase_3mon | 1 | 9 | 1090.136 | 1139.098 |
| purchase_3mon | 1 | 10 | 1139.098 | 1188.060 |

| BinWidth | NInBin | Mean | Std | Min | Max |
|---|---|---|---|---|---|
| 48.962 | 45 | 735.920444 | 11.629722 | 698.44 | 747.30 |
| 48.962 | 1802 | 783.902153 | 10.767204 | 747.72 | 796.3 |
| 48.962 | 28782 | 830.094716 | 12.081154 | 796.37 | 845.32 |
| 48.962 | 193828 | 875.761523 | 13.155664 | 845.33 | 894.26 |
| 48.962 | 529051 | 921.156725 | 13.782269 | 894.29 | 943.24 |
| 48.962 | 597872 | 966.341785 | 13.869978 | 943.25 | 992.21 |
| 48.962 | 279514 | 1011.694702 | 13.360849 | 992.22 | 1041.17 |
| 48.962 | 53719 | 1057.383763 | 12.429201 | 1041.18 | 1090.12 |
| 48.962 | 4214 | 1103.745873 | 11.365814 | 1090.14 | 1139.07 |
| 48.962 | 121 | 1151.365785 | 10.677088 | 1139.32 | 1188.06 |

| MidPoint | Percent |
|---|---|
| 722.921 | 0.002664 |
| 771.883 | 0.106694 |
| 820.845 | 1.704138 |
| 869.807 | 11.476256 |
| 918.769 | 31.324292 |
| 967.731 | 35.399077 |
| 1016.693 | 16.549592 |
| 1065.655 | 3.180619 |
| 1114.617 | 0.249504 |
| 1163.579 | 0.007164 |

BinDetails 输出的每一行都包含特定分箱的分箱信息，包括上下界、分箱宽度，以及每个分箱的汇总统计信息，例如计数、平均值、标准差、最小值、最大值和中点。您也可以使用 Bokeh 包来创建直方图。

```python
In [21]: p = Bar(result['BinDetails'], 'MidPoint',
values='Percent',
color='#1f77b4', agg='mean', title='',
legend=None,
xlabel = 'Purchase_3mon',
ylabel = 'Percent'
)
output_file('bar.html')
show(p)
```

![](img/69849ce92238e837aae657650debea64_236_0.png)

在前面的示例中，我们将 nicebinning 设置为 False，这是一个用于请求更粗略上下界的选项。此类计算通常会返回更适合可视化和解释的切分点。将 nicebinning 设置为 True 会生成以下 Bokeh 可视化：

![](img/69849ce92238e837aae657650debea64_237_0.png)

与前一个图表相比，nicebinning 选项仅允许在步长为 100 的位置设置边界，该步长由变量 Purchase_3mon 的范围自动确定。有时，当您使用 nicebinning 选项时，需要增加分箱数量以更好地了解数据。在此示例中，让我们将分箱数量从 10 更改为 25。

```python
In [22]: result= organics.histogram(
    ...:     reqpacks=[{'nicebinning':True, 'nbins':25}],
    ...:     inputs=['Purchase_3mon']
    ...: )
```

```python
In [23]: p = Bar(result['BinDetails'], 'MidPoint',
values='Percent',
color='#1f77b4', agg='mean', title='',
legend=None,
xlabel = 'Purchase_3mon',
ylabel = 'Percent'
)
output_file('bar.html')
show(p)
```

![](img/69849ce92238e837aae657650debea64_238_0.png)

在此示例中，25 被选为步长。histogram 动作还允许您手动设置分箱。例如，您可以强制设置固定分箱宽度为 50。在这种情况下，您无需指定分箱数量，因为它是自动确定的。

```python
In [24]: result = organics.histogram(
   ...:     reqpacks=[{'binwidth':50}],
   ...:     inputs=['Purchase_3mon']
   ...: )
```

```python
In [25]: p = Bar(result['BinDetails'], 'MidPoint',
values='Percent',
color='#1f77b4', agg='mean', title='',
legend=None,
xlabel='Purchase_3mon',
ylabel='Percent'
)
output_file('bar.html')
show(p)
```

![](img/69849ce92238e837aae657650debea64_239_0.png)

与 summary 动作类似，histogram 动作也支持分组处理。您可以针对由一组分组列定义的每个数据段请求直方图。

```python
In [26]: organics.groupby = ['DemGender', 'DemAgeGroup']
  ...: result = organics.histogram(
  ...:   reqpacks=[{'nicebinning':False, 'nbins':20}],
  ...:   inputs=['DemAffl'])
  ...: )
...: list(result.keys())
Out[26]:
['ByGroupInfo',
'ByGroup1.BinDetails',
'ByGroup2.BinDetails',
'ByGroup3.BinDetails',
'ByGroup4.BinDetails',
'ByGroup5.BinDetails',
'ByGroup6.BinDetails',
'ByGroup7.BinDetails',
'ByGroup8.BinDetails',
'ByGroup9.BinDetails',
'ByGroup10.BinDetails',
'ByGroup11.BinDetails',
'ByGroup12.BinDetails']
```

除了 ByGroupInfo 表之外，每个结果表都包含一个 by 组的直方图统计信息。ByGroupInfo 表提供了 by 组级别的概览：

```python
In [27]: result['ByGroupInfo']
Out[27]:
ByGroupInfo
```

| | DemGender | DemGender_f | DemAgeGroup | DemAgeGroup_f | _key_ |
|---|---|---|---|---|---|
| 0 | F | F | middle | middle | Fmiddle |
| 1 | F | F | senior | senior | Fsenior |
| 2 | F | F | unknown | unknown | Funknown |
| 3 | F | F | young | young | Fyoung |
| 4 | M | M | middle | middle | Mmiddle |
| 5 | M | M | senior | senior | Msenior |
| 6 | M | M | unknown | unknown | Munknown |
| 7 | M | M | young | young | Myoung |



| 8 | U | U | 中年 | 中年 | U中年 |
|---|---|---|---|---|---|
| 9 | U | U | 老年 | 老年 | U老年 |
| 10 | U | U | 未知 | 未知 | U未知 |
| 11 | U | U | 年轻 | 年轻 | U年轻 |

接下来，让我们从输出表中收集统计信息，并使用 Bokeh 生成直方图网格。all_df 字典包含每个直方图的标题及其数据。您必须使用 Bokeh 柱状图逐个生成可视化，然后使用 Bokeh 的 gridplot 函数定义网格布局。

```
In [28]: all_df = {
    ...:'Gender=Female, AgeGroup=Middle':
    result['ByGroup1.BinDetails'],
    ...:'Gender=Female, AgeGroup=Senior':
    result['ByGroup2.BinDetails'],
    ...:'Gender=Female, AgeGroup=Unknown':
    result['ByGroup3.BinDetails'],
    ...:'Gender=Female, AgeGroup=Young' :
    result['ByGroup4.BinDetails']
    ...}
    ... all_pic = []
    ... for this_title in all_df:
    ...     this_pic = Bar(all_df[this_title], 'MidPoint',
    ...                 values='Percent',
    ...                 color='#1f77b4', agg='mean',
    ...                 title=this_title, legend=None,
    ...                 xlabel='DemAffl',
    ...                 ylabel='Percent'
    ...     )
    ...     all_pic.append(this_pic)
    ... from bokeh.io import gridplot
    ... p = gridplot([[all_pic[0], all_pic[1]],
    ...               [all_pic[2], all_pic[3]]])
    ... output_file('grid.html')
    ... show(p)
```

![](img/69849ce92238e837aae657650debea64_242_0.png)

![](img/69849ce92238e837aae657650debea64_242_1.png)

![](img/69849ce92238e837aae657650debea64_242_2.png)

![](img/69849ce92238e837aae657650debea64_242_3.png)

### 百分位数

百分位数是数值数据探索的另一有用工具。百分位数是一种统计量，用于指示低于该百分位数值的观测值所占百分比的变量。在 CAS 中，此类统计量可在 percentile 动作集中获得。

```
In [29]: conn.loadactionset('percentile')
...:
...: del organics.groupby
...: organics.percentile(inputs='DemAge')
NOTE: Added action set 'percentile'.
Out[29]:
[Percentile]
```

### ORGANICS 的百分位数

| 变量 | 百分位数 | 值 | 是否收敛 |
|---|---|---|---|
| DemAge | 25.0 | 44.0 | 1.0 |
| DemAge | 50.0 | 54.0 | 1.0 |
| DemAge | 75.0 | 64.0 | 1.0 |

默认情况下，percentile 动作为所选列计算第 25、50 和 75 个百分位数。前面的结果显示，25% 的 DemAge 观测值小于 44，一半的 DemAge 观测值小于 54。最后，75% 的 DemAge 观测值小于 64。这三个百分位数也称为第一四分位数（Q1）、第二四分位数（中位数）和第三四分位数（Q3）。

输出表的最后一列指示百分位数计算是否已收敛。CAS percentile 动作不会对数据进行排序来查找百分位数。相反，它具有一个数值近似算法来估计百分位数，最后一列指示该算法是否已收敛。使用两个参数 maxiters 和 epsilon 来控制近似的精度。

您也可以使用 values 选项直接指定百分比值。例如，您可以按以下方式获取从 5% 到 90%、步长为 5% 的百分位数列表。

```
In [30]: result = organics.percentile(inputs='DemAge',
values=list(range(5,95,5)))
...: result
Out[30]:
[Percentile]
```

### ORGANICS 的百分位数

| 变量 | 百分位数 | 值 | 是否收敛 |
|---|---|---|---|
| DemAge | 5.0 | 32.0 | 1.0 |
| DemAge | 10.0 | 36.0 | 1.0 |
| DemAge | 15.0 | 39.0 | 1.0 |
| DemAge | 20.0 | 41.0 | 1.0 |
| DemAge | 25.0 | 44.0 | 1.0 |
| DemAge | 30.0 | 46.0 | 1.0 |
| DemAge | 35.0 | 48.0 | 1.0 |
| DemAge | 40.0 | 50.0 | 1.0 |
| DemAge | 45.0 | 52.0 | 1.0 |
| DemAge | 50.0 | 54.0 | 1.0 |
| DemAge | 55.0 | 56.0 | 1.0 |
| DemAge | 60.0 | 58.0 | 1.0 |
| DemAge | 65.0 | 60.0 | 1.0 |
| DemAge | 70.0 | 62.0 | 1.0 |
| DemAge | 75.0 | 64.0 | 1.0 |
| DemAge | 80.0 | 66.0 | 1.0 |
| DemAge | 85.0 | 69.0 | 1.0 |
| DemAge | 90.0 | 72.0 | 1.0 |

percentile 动作也支持分组处理：

```
In [31]: organics.groupby = ['DemGender']
   ...: result = organics.percentile(inputs='DemAge',
   ...: values=list(range(5, 95, 5)))
```

在此示例中，我们可以使用 Bokeh 包以直观方式比较 DemGender 列三个不同级别中 DemAge 的分布。

```
In [32]: df = result.concat_bygroups() ['Percentile']
   ...: df.reset_index(level=0, inplace=True)
```

```
In [33]: p = Scatter(df, x='Pctl', y='Value',
legend='top_center', marker='DemGender')
   ...: output_file('scatter.html')
   ...: show(p)
```

![](img/69849ce92238e837aae657650debea64_245_0.png)

### 相关性

simple 动作集还提供 correlation 动作，用于为一组变量生成 Pearson 积矩相关系数矩阵。

```
In [34]: organics = conn.CASTable('ORGANICS')
....: organics.correlation()
Out[34]:
[CorrSimple]
```

### ORGANICS 相关性分析中的汇总统计量

| | 变量 | 计数 | 均值 | 总和 | |
|---|---|---|---|---|---|
| | DemAffl | 1606488.0 | 8.711893 | 1.399555e+07 | |
| 1 | DemAge | 1574340.0 | 53.797152 | 8.469501e+07 | 1 |
| 2 | PromTime | 1667592.0 | 6.564670 | 1.094719e+07 | 4 |
| 3 | purchase_3mon | 1688948.0 | 950.027539 | 1.604547e+09 | 5 |
| 4 | purchase_6mon | 1688948.0 | 2049.979250 | 3.462308e+09 | 7 |
| 5 | purchase_9mon | 1688948.0 | 3070.016785 | 5.185099e+09 | 8 |
| 6 | purchase_12mon | 1688948.0 | 4189.994798 | 7.076683e+09 | 10 |

| | 最小值 | 最大值 |
|---|---|---|
| 0 | 0.00 | 34.00 |
| 1 | 18.00 | 79.00 |
| 2 | 0.00 | 39.00 |
| 3 | 698.44 | 1188.06 |
| 4 | 1668.77 | 2370.87 |
| 5 | 2624.09 | 3468.72 |
| 6 | 3698.92 | 4684.88 |

### [相关性]

### ORGANICS 的 Pearson 相关系数

| 变量 | DemAffl | DemAge | PromTime | purchase_3mon | purchase_6mon | purchase_9mon | purchase_12mon |
|---|---|---|---|---|---|---|---|
| DemAffl | 1.000000 | -0.137767 | -0.029736 | 0.001571 | 0.001686 | 0.001459 | 0.000965 |
| DemAge | -0.137767 | 1.000000 | 0.207221 | -0.001160 | -0.001008 | -0.000541 | -0.000587 |
| PromTime | -0.029736 | 0.207221 | 1.000000 | -0.000304 | -0.000564 | -0.001720 | -0.002255 |
| purchase_3mon | 0.001571 | -0.001160 | -0.000304 | 1.000000 | 0.707469 | 0.578367 | 0.500961 |
| purchase_6mon | 0.001686 | -0.001008 | -0.000564 | 0.707469 | 1.000000 | 0.816600 | 0.707387 |
| purchase_9mon | 0.001459 | -0.000541 | -0.001720 | 0.578367 | 0.816600 | 1.000000 | 0.866058 |
| purchase_12mon | 0.000965 | -0.000587 | -0.002255 | 0.500961 | 0.707387 | 0.866058 | 1.000000 |

默认情况下，correlation 动作使用所有数值列，并在计算 Pearson 相关系数的副产品中计算每个列的单变量统计量。它还提供一个简单标志以禁用单变量统计量的输出。要选择一组列而不是所有数值列，必须设置 correlation 动作的 inputs 选项。

```
In [35]: varlist = ['DemAffl', 'DemAge', 'purchase_3mon']
....: organics.correlation(inputs=varlist,
simple=False)
Out[35]:
[Correlation]
```

### ORGANICS 的 Pearson 相关系数

| 变量 | DemAffl | DemAge | purchase_3mon |
|---|---|---|---|
| DemAffl | 1.000000 | -0.137767 | 0.001571 |
| DemAge | -0.137767 | 1.000000 | -0.001160 |
| purchase_3mon | 0.001571 | -0.001160 | 1.000000 |

### 汇总分类变量

在上一节中，我们研究了 CAS 中 simple、dataPreprocess 和 percentile 动作集的一些有用动作，用于汇总和探索连续变量。simple 动作集还提供多个用于分类数据分析的动作，例如 distinct、freq、topk 和 crosstab。

### 不同值计数

在处理任何分类数据之前，首先使用 distinct 动作检查数据的基数（不同值数量）是很有用的。

```
In [1]: organics = conn.CASTable('ORGANICS')

In [2]: organics.distinct()
Out[2]:
[Distinct]
```

### ORGANICS 的不同值计数





| Column | NDistinct | NMiss | Trunc |
|---|---|---|---|
| ID | 1688948.0 | 0.0 | 0.0 |
| DemAffl | 34.0 | 82460.0 | 0.0 |
| DemAge | 63.0 | 114608.0 | 0.0 |
| DemGender | 3.0 | 0.0 | 0.0 |
| DemHomeowner | 2.0 | 0.0 | 0.0 |
| DemAgeGroup | 4.0 | 0.0 | 0.0 |
| DemCluster | 56.0 | 0.0 | 0.0 |
| DemReg | 6.0 | 0.0 | 0.0 |
| DemTVReg | 14.0 | 0.0 | 0.0 |
| DemFlag1 | 2.0 | 0.0 | 0.0 |
| DemFlag2 | 2.0 | 0.0 | 0.0 |
| DemFlag3 | 2.0 | 0.0 | 0.0 |
| DemFlag4 | 2.0 | 0.0 | 0.0 |
| DemFlag5 | 2.0 | 0.0 | 0.0 |
| DemFlag6 | 2.0 | 0.0 | 0.0 |
| DemFlag7 | 2.0 | 0.0 | 0.0 |
| DemFlag8 | 2.0 | 0.0 | 0.0 |
| PromClass | 4.0 | 0.0 | 0.0 |
| PromTime | 40.0 | 21356.0 | 0.0 |
| TargetBuy | 2.0 | 0.0 | 0.0 |
| Bought_Beverages | 2.0 | 0.0 | 0.0 |
| Bought_Bakery | 2.0 | 0.0 | 0.0 |
| Bought_Canned | 2.0 | 0.0 | 0.0 |
| Bought_Dairy | 2.0 | 0.0 | 0.0 |
| Bought_Baking | 2.0 | 0.0 | 0.0 |
| Bought_Frozen | 2.0 | 0.0 | 0.0 |
| Bought_Meat | 2.0 | 0.0 | 0.0 |
| Bought_Fruits | 2.0 | 0.0 | 0.0 |
| Bought_Vegetables | 2.0 | 0.0 | 0.0 |
| Bought_Cleaners | 2.0 | 0.0 | 0.0 |
| Bought_PaperGoods | 2.0 | 0.0 | 0.0 |
| Bought_Others | 2.0 | 0.0 | 0.0 |
| purchase_3mon | 32944.0 | 0.0 | 0.0 |
| purchase_6mon | 44997.0 | 0.0 | 0.0 |
| purchase_9mon | 54032.0 | 0.0 | 0.0 |
| purchase_12mon | 61444.0 | 0.0 | 0.0 |

默认情况下，distinct 操作会为表中的每个列计算两类信息：1) 不同值的数量，以及 2) 字符型和数值型列的缺失值数量。计算数值列和唯一标识符（例如 Organics 表中的 ID 列）的精确不同值计数可能会很慢，并且可能需要大量内存占用，但通常这些列的精确不同值计数并不有用，因为我们只需要知道某些变量的不同级别是否超过某个阈值。distinct 操作提供 maxnvals 选项，以跳过高基数变量的不同级别的精确计数。

```
In [3]: organics.distinct(maxnvals=500)
Out[3]:
[Distinct]
```

### ORGANICS 的不同值计数

| | Column | NDistinct | NMiss | Trunc |
|---|---|---|---|---|
| 0 | ID | 500.0 | 0.0 | 1.0 |
| 1 | DemAffl | 34.0 | 82460.0 | 0.0 |
| 2 | DemAge | 63.0 | 114608.0 | 0.0 |
| 3 | DemGender | 3.0 | 0.0 | 0.0 |
| 4 | DemHomeowner | 2.0 | 0.0 | 0.0 |
| 5 | DemAgeGroup | 4.0 | 0.0 | 0.0 |
| 6 | DemCluster | 56.0 | 0.0 | 0.0 |
| 7 | DemReg | 6.0 | 0.0 | 0.0 |
| 8 | DemTVReg | 14.0 | 0.0 | 0.0 |
| 9 | DemFlag1 | 2.0 | 0.0 | 0.0 |
| 10 | DemFlag2 | 2.0 | 0.0 | 0.0 |
| 11 | DemFlag3 | 2.0 | 0.0 | 0.0 |
| 12 | DemFlag4 | 2.0 | 0.0 | 0.0 |
| 13 | DemFlag5 | 2.0 | 0.0 | 0.0 |
| 14 | DemFlag6 | 2.0 | 0.0 | 0.0 |
| 15 | DemFlag7 | 2.0 | 0.0 | 0.0 |
| 16 | DemFlag8 | 2.0 | 0.0 | 0.0 |
| 17 | PromClass | 4.0 | 0.0 | 0.0 |
| 18 | PromTime | 40.0 | 21356.0 | 0.0 |
| 19 | TargetBuy | 2.0 | 0.0 | 0.0 |
| 20 | Bought_Beverages | 2.0 | 0.0 | 0.0 |
| 21 | Bought_Bakery | 2.0 | 0.0 | 0.0 |
| 22 | Bought_Canned | 2.0 | 0.0 | 0.0 |
| 23 | Bought_Dairy | 2.0 | 0.0 | 0.0 |
| 24 | Bought_Baking | 2.0 | 0.0 | 0.0 |
| 25 | Bought_Frozen | 2.0 | 0.0 | 0.0 |
| 26 | Bought_Meat | 2.0 | 0.0 | 0.0 |
| 27 | Bought_Fruits | 2.0 | 0.0 | 0.0 |
| 28 | Bought_Vegetables | 2.0 | 0.0 | 0.0 |
| 29 | Bought_Cleaners | 2.0 | 0.0 | 0.0 |
| 30 | Bought_PaperGoods | 2.0 | 0.0 | 0.0 |
| 31 | Bought_Others | 2.0 | 0.0 | 0.0 |
| 32 | purchase_3mon | 500.0 | 0.0 | 1.0 |
| 33 | purchase_6mon | 500.0 | 0.0 | 1.0 |
| 34 | purchase_9mon | 500.0 | 0.0 | 1.0 |
| 35 | purchase_12mon | 500.0 | 0.0 | 1.0 |

在此示例中，distinct 操作会遍历数据，并在以下列的当前不同值计数达到 500 后提前停止这些列的不同值计数计算：ID、purchase_3mon、purchase_6mon、purchase_9mon 和 purchase_12mon。因此，在输出表中，这些列的不同值数量显示为 500。新增了 Trunc 列作为二进制指标，用于指示不同值计数是否精确。

请注意，在此数据中，基数最高的分类变量是 DemCluster，它有 56 个不同级别。缺失值是 distinct 操作输出中可访问的另一项有用信息。在此示例中，三个列——DemAffl、DemAge 和 PromTime——包含大量缺失值。

在前面的示例中，我们请求将输出下载到 Python 客户端。您也可以将 distinct 操作的输出存储在 CAS 服务器上的表中。然后可以使用 head 方法从输出表下载结果。

```
In [4]: result = conn.CASTable('distinctOutput',
replace=True)
...: organics.distinct(maxnvals=500, casout=result)
...: result.head()
```

从表 CAS.DISTINCTOUTPUT 中选取的行

| | _Column_ | _NDis_ | _NMiss_ | _Truncated_ |
|---|---|---|---|---|
| 0 | ID | 0.0 | 0.0 | 1.0 |
| 1 | DemAffl | 34.0 | 82460.0 | 0.0 |
| 2 | DemAge | 63.0 | 114608.0 | 0.0 |
| 3 | DemGender | 3.0 | 0.0 | 0.0 |
| 4 | DemHomeowner | 2.0 | 0.0 | 0.0 |

columninfo 操作生成每个列的基本信息，例如它是数值型（double、int32 或 int64）还是字符型（char 或 varchar）。distinct 操作进一步计算列的基数。通常会将这两类信息结合起来，以确定某列应作为分类变量还是连续变量。以下示例使用 Pandas 的 merge 函数合并 columninfo 和 distinct 操作的输出表。然后，它将级别不超过 128 个的字符列和级别不超过 16 个的数值列选为分类变量。同时，它将级别超过 16 个的数值列选为连续变量。所有其他列都归入 Others 组。

```
In [5]: out1 = organics.columninfo() ['ColumnInfo']
....: out2 = organics.distinct(maxnvals=1000)['Distinct']
....: out3 = pd.merge(out1, out2, left_on='Column',
right_on='Column',
how='left')
....:
....: varlist = { 'cats': [], 'conts': [], 'others' : []
}
....:
....: for index, row in out3.iterrows():
....:     varname = row['Column'].lower()
....:     vartype = row['Type'].lower()
....:     if vartype == 'char' and row['NDistinct'] <= 128:
....:         varlist['cats'].append(varname)
....:     elif vartype == 'double' and row['NDistinct'] <= 16:
....:         varlist['conts'].append(varname)
....:     elif vartype == 'double' and row['NDistinct'] > 16:
....:         varlist['conts'].append(varname)
....:
....: print(varlist)
{'conts': ['demaffl', 'demage', 'promtime',
'purchase_3mon', 'purchase_6mon', 'purchase_9mon',
'purchase_12mon'],
'cats': ['demgender', 'demhomeowner', 'demagegroup',
'demcluster', 'demreg', 'demtvreg', 'demflag1',
'demflag2', 'demflag3', 'demflag4', 'demflag5',
'demflag6', 'demflag7', 'demflag8', 'promclass',
'targetbuy', 'bought_beverages', 'bought_bakery',
'bought_canned', 'bought_dairy', 'bought_baking',
'bought_frozen', 'bought_meat', 'bought_fruits',
'bought_vegetables', 'bought_cleaners',
'bought_papergoods', 'bought_others'],
'others': (['id'])
```

### 频数

distinct 操作仅计算分类变量的不同级别数量。要获取分类变量的频数分布，必须使用 simple 操作集中的 freq 操作。

```
In [6]: varlist=['TargetBuy']
...: organics.freq(inputs=varlist)
Out[6]:
[Frequency]
```

ORGANICS 的频数

| Column | CharVar | FmtVar | Level | Frequency |
|---|---|---|---|---|
| TargetBuy | Bought | Bought | 1 | 418380.0 |
| TargetBuy | No | No | 2 | 1270568.0 |

请注意，此方法等同于先使用列索引，然后调用 freq 操作：

```
In [7]: organics[['TargetBuy']].freq()
```

freq 操作的输出表为分类变量的每个级别包含一行，包括：

| 列名 | 列标签 | 描述 |
|---|---|---|
| Column | 分析变量 | 输入数据集中变量的列名 |
| CharVar | 字符 | 变量的未格式化值 |





| 列 | 标签 | 描述 |
|---|---|---|
| FmtVar | 格式化值 | 变量的格式化值（SAS 格式） |
| Level | 级别 | 不同变量值的索引 |
| Frequency | 频率 | 频率计数 |

接下来，让我们可视化 freq 操作的结果。与上一节中的数据探索类似，这里使用 Bokeh 柱状图。

```
In [8]: from bokeh.charts import Bar, output_file, show
...:
...: df = organics['TargetBuy'].freq()
...: p = Bar(df['Frequency'], 'FmtVar',
...:     values='Frequency',
...:     color='#1f77b4', agg='mean', title='',
...:     legend=None,
...:     xlabel='TargetBuy',
...:     ylabel='Frequency'
...: )
...: output_file('bar.html')
...: show(p)
```

您可以在单个 freq 调用中请求多个频率表，只需向 CASTable 对象的变量列表中添加更多变量即可。

```
In [9]:
organics[['TargetBuy', 'DemAgeGroup', 'DemHomeowner']].freq()
Out[9]:
[Frequency]
```

ORGANICS 的频率

| | 列 | 字符变量 | 格式化值 | 级别 | 频率 |
|---|---|---|---|---|---|
| 0 | TargetBuy | Bought | Bought | 1 | 418380.0 |
| 1 | TargetBuy | No | No | 2 | 1270568.0 |
| 2 | DemAgeGroup | middle | middle | 1 | 991800.0 |
| 3 | DemAgeGroup | senior | senior | 2 | 532456.0 |
| 4 | DemAgeGroup | unknown | unknown | 3 | 114608.0 |
| 5 | DemAgeGroup | young | young | 4 | 50084.0 |
| 6 | DemHomeowner | No | No | 1 | 1097860.0 |
| 7 | DemHomeowner | Yes | Yes | 2 | 591088.0 |

对数值变量使用 freq 操作也是有效的。下一个示例使用 freq 操作生成 DemAge 变量的频率表。在此示例中，freq 操作等同于一个直方图操作，具有整数分箱且步长设置为 1。

```
In [10]: df =
...: organics['DemAge'].freq(includemissing=False)
...:     p = Bar(df['Frequency'], 'FmtVar',
...:         values='Frequency',
...:         color='#1f77b4', agg='mean', title='',
...:         legend=None,
...:         xlabel='Age',
...:         ylabel='Frequency',
...:         bar_width=1,
...:         plot_width=1200, plot_height=600
...:     )
...:     output_file('bar.html')
...:     show(p)
```

![](img/69849ce92238e837aae657650debea64_255_0.png)

您可以看到，此数据集中客户的年龄众数为 51，且呈左偏分布。最小年龄为 18，最大年龄为 79。从 distinct 操作中，我们还了解到该变量有大量缺失值。因此，启用 includemissing 标志以在柱状图上显示缺失值柱也很有帮助。

```
In [11]: df =
...: organics['DemAge'].freq(includemissing=True)
...:
...: p = Bar(df['Frequency'], 'FmtVar',
...:     values='Frequency',
...:     color='#1f77b4', agg='mean', title='',
...:     xlabel='Age',
...:     ylabel='Frequency',
...:     bar_width=1,
...:     plot_width=1200, plot_height=600
...: )
...: output_file('bar.html')
...: show(p)
```

![](img/69849ce92238e837aae657650debea64_256_0.png)

### Top K

freq 操作返回完整的单向频率表。对于基数高的分类变量，计算整个频率表可能耗时较长。在这种情况下，simple 操作集还提供 topk 操作来生成部分频率表。

```
In [12]: organics['purchase_12mon'].topk(topk=5,
...: bottomk=0)
Out[12]:
[Topk]
```

### ORGANICS 的顶部和底部不同值

| | 列 | 格式化值 | 排名 |
|---|---|---|---|
| 0 | purchase_12mon | 4684.88 | 1 |
| 1 | purchase_12mon | 4653.49 | 2 |
| 2 | purchase_12mon | 4646.95 | 3 |
| 3 | purchase_12mon | 4641.13 | 4 |
| 4 | purchase_12mon | 4631.91 | 5 |

[TopkMisc]

### ORGANICS 不同值的杂项信息

| | 列 | N | 截断的 Topk | 截断的 Btmk | 分数 |
|---|---|---|---|---|---|
| 0 | purchase_12mon | 61444 | 0 | 0 | |

与 freq 操作不同，topk 操作生成两个输出表而不是一个输出表。第一个表包含输入变量的顶部或底部值，第二个表包含每个输入变量的简要报告。您可以遍历 CASResults 对象以获取每个表及其列的名称。

```
In [13]: result = organics['purchase_12mon'].topK(topk=5,
...: bottomk=0)
...: for df in result:
...:     print(df + ' table has: ' +
...:         ', '.join(result[df].columns.values))
```

Topk 表包含：Column, NumVar, Rank
TopkMisc 表包含：Column, N, TruncatedTopk, TruncatedBtmk, ScoreOther

与 freq 操作类似，topk 操作可用于处理多个变量并计算变量的顶部和底部值。只需在对 CASTable 对象进行子集时指定首选变量，并指定 topk 和 bottomk 参数即可。

```
In [14]:
organics[['purchase_12mon','DemAge']].topK(topk=5,
...: bottomk=5)
Out[14]:
[Topk]
```

### ORGANICS 的顶部和底部不同值

| | 列 | 格式化值 | 排名 |
|---|---|---|---|
| 0 | purchase_12mon | 4684.88 | 1 |
| 1 | purchase_12mon | 4653.49 | 2 |
| 2 | purchase_12mon | 4646.95 | 3 |
| 3 | purchase_12mon | 4641.13 | 4 |
| 4 | purchase_12mon | 4631.91 | 5 |
| 5 | purchase_12mon | 3826 | 61444 |
| 6 | purchase_12mon | 3833 | 61443 |
| 7 | purchase_12mon | 3849 | 61442 |
| 8 | purchase_12mon | 3850 | 61441 |
| 9 | purchase_12mon | 3851 | 61440 |
| 10 | DemAge | 79 | 1 |
| 11 | DemAge | 78 | 2 |
| 12 | DemAge | 77 | 3 |
| 13 | DemAge | 76 | 4 |
| 14 | DemAge | 75 | 5 |
| 15 | DemAge | . | 63 |
| 16 | DemAge | 18 | 62 |
| 17 | DemAge | 19 | 61 |
| 18 | DemAge | 20 | 60 |
| 19 | DemAge | 21 | 59 |

[TopkMisc]

### ORGANICS 不同值的杂项信息

| | 列 | N | 截断的 Topk | 截断的 Btmk | 分数 |
|---|---|---|---|---|---|
| 0 | purchase_12mon | 61444 | 0 | 0 | |
| 1 | DemAge | 63 | 0 | 0 | |

DemAge 的最小报告值为 NaN。默认情况下，topk 操作的 includemissing 标志已启用，且缺失值始终被 topk 视为最低机器值。这就是在前面的示例中 NaN 被报告为 DemAge 底部值的原因。要禁用将 NaN 报告为底部值，请将 includemissing 设置为 False。

topk 操作不仅用于报告变量的最小值和最大值，还用于报告分类变量相对于另一个评分变量的最大或最小值的级别。在以下示例中，topk 操作用于返回相对于客户富裕度评分的顶部和底部富裕电视区域：

```
In [15]: organics['DemTVReg'].topk(topk=3, bottomk=3,
...:     weight='DemAffl',
...:     agg='mean')
```

```
Out[15]:
[Topk]
```

### ORGANICS 的顶部和底部不同值

| | 列 | 格式化值 | 排名 | 分数 |
|---|---|---|---|---|
| 0 | DemTVReg | Unknown | 1 | 8.968397 |
| 1 | DemTVReg | East | 2 | 8.921506 |
| 2 | DemTVReg | Yorkshire | 3 | 8.752555 |
| 3 | DemTVReg | Ulster | 14 | 8.493976 |
| 4 | DemTVReg | N East | 13 | 8.512684 |
| 5 | DemTVReg | N West | 12 | 8.533601 |

[TopkMisc]

### ORGANICS 不同值的杂项信息

| 列 | N | 截断的 Topk | 截断的 Btmk | ScoreOther |
|---|---|---|---|---|
| DemTVReg | 14 | 0 | 0 | 8.716037 |

第一个结果表显示，Unknown、East 和 Yorkshire 是平均富裕度评分最高的前三个电视区域，分别为 8.97、8.92 和 8.75。电视区域 Ulster、N East 和 N West 是平均富裕度评分最低的底部三个电视区域，分别为 8.49、8.51 和 8.53。第二个表还表明，此数据集中有 14 个电视区域，其他电视区域（ScoreOther 列）的平均富裕度评分为 8.72。

您还可以在 topk 操作中应用样本平均值以外的聚合器。例如，让我们获取总销售额最高和最低的电视区域。

```
In [16]: organics['DemTVReg'].topK(topk=3, bottomk=3,
...:     weight='purchase_3mon',
...:     agg='sum')
```

```
Out[16]:
[Topk]
```

### ORGANICS 的顶部和底部不同值

| | 列 | 格式化值 | 排名 | 分数 |
|---|---|---|---|---|
| 0 | DemTVReg | London | 1 | 4.468443e+08 |
| 1 | DemTVReg | Midlands | 2 | 2.255111e+08 |
| 2 | DemTVReg | S & S East | 3 | 1.765412e+08 |
| 3 | DemTVReg | Border | 14 | 1.465313e+07 |
| 4 | DemTVReg | Ulster | 13 | 1.919992e+07 |
| 5 | DemTVReg | N Scot | 12 | 2.374323e+07 |

[TopkMisc]

### ORGANICS 不同值的杂项信息

| | 列 | N | 截断的 Topk | 截断的 Btmk | ScoreOther |
|---|---|---|---|---|---|
| 0 | DemTVReg | 14 | 0 | 0 | 6.980542e+08 |

topk 操作支持的聚合器有 max、mean、min、n 和 sum。

### 交叉表

交叉表是 simple 操作集中用于分类数据探索的另一个有用操作。此操作需要一个行变量和一个列变量来生成双向频率表。

```
In [17]: result = organics.crosstab(row='DemAgeGroup',
...:     col='DemGender')
...: result
```

```
Out[17]:
[Crosstab]
```

| | DemAgeGroup | Col1 | Col2 | Col3 |
|---|---|---|---|---|
| 0 | middle | 550240.0 | 258172.0 | 183388.0 |
| 1 | senior | 278312.0 | 143412.0 | 110732.0 |
| 2 | unknown | 61864.0 | 30172.0 | 22572.0 |
| 3 | young | 32908.0 | 10184.0 | 6992.0 |

crosstab 输出表具有一个 DemAgeGroup 列，该列指示双向频率中行变量（DemAgeGroup）的级别。




表。但是，输出表中未显示列变量（DemGender）的级别，因为 crosstab 操作将行变量的级别存储在标签中，而不是存储在输出列的名称中：

```
In [18]: result['Crosstab'].colinfo
...
Out[18]:
{'Col1': SASColumnSpec(attrs=dict(Template='Col'),
dtype='double', label='F', name='Col1', size=(1, 1),
width=8),
'Col2': SASColumnSpec(attrs=dict(Template='Col'),
dtype='double', label='M', name='Col2', size=(1, 1),
width=8),
'Col3': SASColumnSpec(attrs=dict(Template='Col'),
dtype='double', label='U', name='Col3', size=(1, 1),
width=8),
'DemAgeGroup': SASColumnSpec(attrs=dict(Template='Row'),
dtype='varchar', name='DemAgeGroup', size=(1, 1),
width=7)})
```

在第 3 章中，我们解释了 CAS 操作的输出表是 Pandas 包定义的 DataFrame 的扩展。此类扩展允许输出表包含典型 SAS 数据集中所含的额外元数据。元数据示例包括列标签、列格式和数据类型。此类信息存储在输出 DataFrame 的 colinfo 属性中。

在前面的 crosstab 示例中，行变量的级别主要存储在输出列标签中，而不是存储在列名中，主要是因为在某些情况下，级别可能包含列名中不允许的特殊字符。您可以从 colinfo 字典中检索级别，并可以使用 rename 函数来显示完整的双向频数表：

```
In [19]: df = result['Crosstab']
...: labels = {k: v.label for k, v in
...: df.colinfo.items() if v.label}
...: df = df.rename(columns = labels)
...: df
```

| DemAgeGroup | F | M | U |
|---|---|---|---|
| 0 中年 | 550240.0 | 258172.0 | 183388.0 |
| 1 老年 | 278312.0 | 143412.0 | 110732.0 |
| 2 未知 | 61864.0 | 30172.0 | 22572.0 |
| 3 年轻 | 32908.0 | 10184.0 | 6992.0 |

这与 SAS PROC FREQ 提供的非常相似，您可以请求齐次性卡方检验和关联度量。

```
In [20]: organics.crosstab(row='DemAgeGroup',
col='DemGender',
association=True, chisq=True)
```

Out[20]:
[交叉表]

| DemAgeGroup | Col1 | Col2 | Col3 |
|---|---|---|---|
| 0 中年 | 550240.0 | 258172.0 | 183388.0 |
| 1 老年 | 278312.0 | 143412.0 | 110732.0 |
| 2 未知 | 61864.0 | 30172.0 | 22572.0 |
| 3 年轻 | 32908.0 | 10184.0 | 6992.0 |

[关联度量]

| | 统计量 | 值 | ASE | 上置信限 |
|---|---|---|---|---|
| 0 | Gamma | 0.022513 | 0.001227 | 0.024919 |
| 1 | Kendall's Tau-b | 0.012913 | 0.000706 | 0.014296 |
| 2 | Stuart's Tau-c | 0.011092 | 0.000606 | 0.012280 |
| 3 | Somers' D | NaN | NaN | NaN |
| 4 | Somers' D (C|R) | 0.013438 | 0.000735 | 0.014877 |
| 5 | Somers' D (R|C) | 0.012408 | 0.000678 | 0.013737 |
| 6 | Lambda Asymmetric | NaN | NaN | NaN |
| 7 | Lambda Asymmetric (C|R) | 0.000000 | 0.000000 | 0.000000 |
| 8 | Lambda Asymmetric (R|C) | 0.000000 | 0.000000 | 0.000000 |
| 9 | Lambda Symmetric | 0.000000 | 0.000000 | 0.000000 |
| 10 | Uncertainty Coefficient | NaN | NaN | NaN |
| 11 | Uncertainty Coefficient (C|R) | 0.001286 | 0.000039 | 0.001362 |
| 12 | Uncertainty Coefficient (R|C) | 0.001332 | 0.000040 | 0.001411 |
| 13 | Uncertainty Coefficient Symmetric | 0.001309 | 0.000039 | 0.001386 |

| 统计量 | 自由度 | 值 | 概率 |
|---|---|---|---|
| 卡方 | 6.0 | 4284.485198 | 0.0 |
| 似然比卡方 | 6.0 | 4334.499685 | 0.0 |

双向频数表通常以分组或堆叠条形图显示。我们可以使用 Bokeh 包来可视化 crosstab 操作的输出。

```
In [21]: from bokeh.charts import Bar, output_file, show
    ...: from bokeh.charts.operations import blend
    ...: from bokeh.charts.attributes import cat, color
    ...: result1 = organics.crosstab(row='DemGender',
col='DemAgeGroup')
    ...: # rename output columns
    ...: dfl = result1['Crosstab']
    ...: dfl.columns =
['DemGender','middle','senior','unknown','young']
    ...:
    ...: bar = Bar(dfl,
    ...: values=blend('middle','senior','unknown',
```

```
labels_name='AgeGroup'),
name='counts',
...: label='DemGender',
...: group='AgeGroup',
...: xlabel='Gender',
...: ylabel='Frequency',
...: legend='top_right')
...: output_file('bar.html')
...: show(bar)
```

![](img/69849ce92238e837aae657650debea64_264_0.png)

请注意，我们使用 Bokeh 的 blend 函数将 Pandas DataFrame 从宽格式转换为长格式。同样，您可以在调用 Bokeh 包之前使用 Pandas 的 melt 函数来重塑数据。您还可以将 group 选项替换为 stack 选项，以生成堆叠条形图而不是分组条形图。

crosstab 操作不仅可以进行频数计数。与 topk 操作类似，crosstab 操作可用于指定双向表中每个单元格的聚合变量以及指定聚合类型。以下示例展示了如何计算与前面示例中所示相同双向频数表的最近三个月销售总额：

```
In [22]: result = organics.crosstab(row='DemAgeGroup',
col='DemGender',
			weight='purchase_3mon',
aggregators='sum')
...: df = result['Crosstab']
...: labels = {k: v.label for k, v in
df.colinfo.items() if v.label}
...: df = df.rename(columns = labels)
...: df
```

| DemAgeGroup | F | M | U |
|---|---|---|---|
| 0 中年 | 5.227447e+08 | 2.452811e+08 | 1.742326e+08 |
| 1 老年 | 2.643612e+08 | 1.362322e+08 | 1.052163e+08 |
| 2 未知 | 5.878180e+07 | 2.866586e+07 | 2.143959e+07 |
| 3 年轻 | 3.127620e+07 | 9.675101e+06 | 6.640414e+06 |

结果表明，中年女性客户在购买金额方面贡献最大。crosstab 操作与 SAS FREQ 过程的另一个区别是，crosstab 操作支持对数值变量进行分箱。

```
In [23]: result = organics.crosstab(row='DemAgeGroup',
	col='purchase_3mon', colnbins=4,
chisq=True)
...: df = result['Crosstab']
...: labels = {k: v.label for k, v in
df.colinfo.items() if v.label}
...: df = df.rename(columns = labels)
...: df
```

| DemAgeGroup | ( 500, 700 ] | ( 700, 900 ] | ( 900, 1100 ] | (1100, 1300] |
|---|---|---|---|---|
| 0 中年 | 1.0 | 157358.0 | 833045.0 | 1396.0 |
| 1 老年 | 0.0 | 84901.0 | 446820.0 | 735.0 |
| 2 未知 | 0.0 | 18225.0 | 96230.0 | 153.0 |
| 3 年轻 | 0.0 | 7835.0 | 42188.0 | 61.0 |

```
In [24]: result['ChiSq']
Out[24]:
       Statistic    DF     Value      Prob
0  Chi-Square   9.0  6.223867  0.717321
1 Likelihood Ratio Chi-Square  9.0  6.641251  0.674414
```

| | 统计量 | 自由度 | 值 | 概率 |
|---|---|---|---|---|
| 0 | 卡方 | 9.0 | 6.223867 | 0.717321 |
| 1 | 似然比卡方 | 9.0 | 6.641251 | 0.674414 |

在此示例中，行变量 DemAgeGroup 是分类变量，列变量 purchase_3mon 是数值变量。crosstab 操作使用等宽分箱将列变量 purchase_3mon 离散化为四个桶，然后再计算双向频数表。卡方检验的 p 值表明这两个变量不相关。

与 SAS FREQ 过程类似，crosstab 操作也支持超过两个维度的频数表。您必须将其他维度放入分组列表中。下一个示例将三向频数表作为五个不同双向频数表的集合返回。对于每个表，您还可以计算齐次性卡方检验。

```
In [25]: organics.groupby='DemReg'
....: result2 = organics.crosstab(row='DemAgeGroup',
....:                    col='DemGender', chisq=True)
....: for table_name in result2:
....:     df = result2[table_name]
....:     if 'ChiSq' in table_name:
....:         print(df[df['Statistic']=='Chi-Square'])
....:
```

| DemReg | 统计量 | 自由度 | 值 | 概率 |
|---|---|---|---|---|
| 中部 | 卡方 | 6.0 | 2256.130597 | 0.0 |
| 北部 | 卡方 | 6.0 | 1096.161298 | 1.412025e-233 |




| 统计量 | 自由度 | 值 | 概率 |
|---|---|---|---|
| DemReg 苏格兰 卡方 | 6.0 | 146.563561 | 4.120410e-29 |

| 统计量 | 自由度 | 值 | 概率 |
|---|---|---|---|
| DemReg 东南 卡方 | 6.0 | 2959.658738 | 0.0 |

| 统计量 | 自由度 | 值 | 概率 |
|---|---|---|---|
| DemReg 西南 卡方 | 6.0 | 1137.124002 | 1.935146e-242 |

| 统计量 | 自由度 | 值 | 概率 |
|---|---|---|---|
| DemReg 未知 卡方 | 6.0 | 913.565675 | 4.385563e-194 |

### 变量转换与降维

在使用前两部分介绍的数据探索操作对数据集有了一些了解后，由于“缺失性”或非线性原因，转换某些数据列通常很有用。datapreprocess 操作集提供了一组用于变量插补、变量分箱和降维的操作。

```
In [1]: conn.loadactionset('datapreprocess')
...: conn.help(actionset='dataPreprocess')
Out[1]:
```

| 名称 | 描述 |
|---|---|
| 0rustats | 计算稳健的单变量统计量、集中矩和分位数 |
| 1impute | 执行数据矩阵（变量）插补 |
| 2outlier | 执行异常值检测和处理 |
| 3binning | 将连续变量分类为箱 |
| 4discretize | 执行受监督和无监督的变量离散化 |
| 5catTrans | 使用无监督和受监督的分组技术对分类变量进行分组和编码 |
| 6histogram | 为数值变量生成直方图箱和基于箱的简单统计量 |
| 7transform | 执行流水线变量插补、异常值检测和处理、功能转换、分箱，以及稳健的单变量统计以评估转换质量 |

### 变量分箱

我们已展示 histogram 操作，它对一个或多个列执行等距分箱，并返回用于可视化目的的箱的下限、上限和频率。histogram 操作并不实际对数据进行分箱并存储分箱结果。这是由 datapreprocess 操作集中的 binning 操作完成的。

```
In [2]: out_data = conn.CASTable('binnedData',
replace=True)
....:
....:     result = organics.binning(
....:         inputs='purchase_3mon',
....:         tech='bucket',
....:         casout=out_data,
....:         nBinsArray=10
....:     )
....:     out_data.head(10)
```

Out[2]:
表 BINNEDDATA 中的选定行

| | BIN_purchase_3mon |
|---|---|
| 0 | 5.0 |
| 1 | 7.0 |
| 2 | 6.0 |
| 3 | 5.0 |
| 4 | 5.0 |
| 5 | 4.0 |
| 6 | 5.0 |
| 7 | 5.0 |
| 8 | 7.0 |
| 9 | 6.0 |

在此示例中，我们对 purchase_3mon 列执行桶分箱（也称为直方图分箱或等距分箱），箱数设为 10。您还必须指定一个包含分箱结果的输出 CAS 表。在大多数 CAS 操作中，用于指定 CAS 表的选项是 casout。在前面的示例中，结果表仅包含一列，即箱分配（BIN_purchase_3mon）。

结果对象是下载到 Python 客户端的 CASResults 对象，而 binnedData 实际上是存储在 CAS 服务器上的 CAS 表。如果 CAS 服务器是远程的，则 CAS 表不会下载到 Python 客户端。您可以始终使用 head 方法或 fetch 操作从 casout 表打印一些观察值。

与 histogram 操作不同，binning 操作生成多个结果表，包括用于变量转换信息的 VarTransInfo、用于实际分箱信息的 BinDetails 以及用于 casout 表的 OutputCasTables。最后一个表包含有关 CAS 表的信息，例如表名、库名、观察值数量和列数。

In [3]: result
Out[3]:
[VarTransInfo]

ORGANICS 的变量离散化信息

    变量      结果变量   箱数
0  purchase_3mon  BIN_purchase_3mon  10.0

[BinDetails]

ORGANICS 的箱详细信息

    变量  箱 ID  箱下限  箱上限  箱宽
0  purchase_3mon  1  698.440  747.402  48.962
1  purchase_3mon  2  747.402  796.364  48.962
2  purchase_3mon  3  796.364  845.326  48.962
3  purchase_3mon  4  845.326  894.288  48.962

| 4 | purchase_3mon | 5 | 894.288 | 943.250 | 48.962 |
| 5 | purchase_3mon | 6 | 943.250 | 992.212 | 48.962 |
| 6 | purchase_3mon | 7 | 992.212 | 1041.174 | 48.962 |
| 7 | purchase_3mon | 8 | 1041.174 | 1090.136 | 48.962 |
| 8 | purchase_3mon | 9 | 1090.136 | 1139.098 | 48.962 |
| 9 | purchase_3mon | 10 | 1139.098 | 1188.060 | 48.962 |

| | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|
| 0 | 735.920444 | 11.629722 | 698.44 | 747.30 |
| 1 | 783.902153 | 10.767204 | 747.72 | 796.36 |
| 2 | 830.094716 | 12.081154 | 796.37 | 845.32 |
| 3 | 875.761523 | 13.155664 | 845.33 | 894.28 |
| 4 | 921.156725 | 13.782269 | 894.29 | 943.24 |
| 5 | 966.341785 | 13.869978 | 943.25 | 992.21 |
| 6 | 1011.694702 | 13.360849 | 992.22 | 1041.17 |
| 7 | 1057.383763 | 12.429201 | 1041.18 | 1090.12 |
| 8 | 1103.745873 | 11.365814 | 1090.14 | 1139.07 |
| 9 | 1151.365785 | 10.677088 | 1139.32 | 1188.06 |

[OutputCasTables]

| | CAS 库 | 名称 | 行数 | 列数 |
|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | cas.binnedData | 1688948 | 1 |

casTable

```
0 CASTable('cas.binnedData', caslib='C...
```

您可以在 binning 操作中指定多个变量，并且可以为每个列使用不同的箱数。

```
In [4]: result = organics.binning(
    ...:     inputs=['purchase_3mon', 'purchase_6mon',
    ...:             'purchase_9mon', 'purchase_12mon'],
    ...:     tech='bucket',
    ...:     casout=out_data,
    ...:     nbinsarray=[4, 10, 20, 6]
    ...: );
    ...: out_data.head(10)
```

Out[4]:
表 CAS.BINNEDDATA 中的选定行

| | BIN_purchase_12mon | BIN_purchase_3mon | BIN_purchase_6mon |
|---|---|---|---|
| 0 | 3.0 | 2.0 | 6.0 |
| 1 | 5.0 | 3.0 | 7.0 |
| 2 | 3.0 | 3.0 | 6.0 |
| 3 | 3.0 | 2.0 | 6.0 |
| 4 | 3.0 | 2.0 | 4.0 |
| 5 | 3.0 | 2.0 | 5.0 |
| 6 | 3.0 | 2.0 | 5.0 |
| 7 | 3.0 | 2.0 | 5.0 |
| 8 | 4.0 | 3.0 | 7.0 |
| 9 | 4.0 | 3.0 | 6.0 |

| | BIN_purchase_9mon |
|---|---|
| 0 | 9.0 |
| 1 | 14.0 |
| 2 | 11.0 |
| 3 | 10.0 |
| 4 | 10.0 |
| 5 | 9.0 |
| 6 | 8.0 |
| 7 | 10.0 |
| 8 | 12.0 |
| 9 | 12.0 |

binning 操作支持以下三种分箱技术：

| 技术 | 描述 |
|---|---|
| Bucket | 等宽分箱。每个箱的宽度相同。 |
| Cutpts | 根据用户指定的切点创建箱。 |
| Quantile | 等频分箱。每个箱的观察值数量大致相同。 |

以下示例展示如何对四个购买金额列执行分位数分箱。此外，它使用 copyallvars 标志将输入表中的所有列传递到 casout 表。

```
In [5]: out_data2 = s.CASTable('binnedData2',
replace=True)
...: result = organics.binning(
...:     inputs = ['purchase_3mon', 'purchase_6mon',
...:             'purchase_9mon', 'purchase_12mon'],
...:     tech = 'Quantile',
...:     casout = out_data2,
...:     copyallvars = True,
...:     nbinsarray = [4, 4, 4, 4]
...: )
...: out_data2.columns
```

```
Out[5]:
Index([ 'ID', 'DemAffl', 'DemAge', 'DemGender',
    'DemHomeowner',
    'DemAgeGroup', 'DemCluster', 'DemReg', 'DemTVReg',
    'DemFlag1',
    'DemFlag2', 'DemFlag3', 'DemFlag4', 'DemFlag5',
    'DemFlag6',
    'DemFlag7', 'DemFlag8', 'PromClass', 'PromTime',
    'TargetBuy',
    'Bought_Beverages', 'Bought_Bakery',
    'Bought_Canned',
    'Bought_Dairy', 'Bought_Baking', 'Bought_Frozen',
    'Bought_Meat', 'Bought_Fruits',
    'Bought_Vegetables',
    'Bought_Cleaners', 'Bought_PaperGoods',
    'Bought_Others',
    'purchase_3mon', 'purchase_6mon', 'purchase_9mon',
    'purchase_12mon', 'BIN_purchase_12mon',
    'BIN_purchase_3mon',
    'BIN_purchase_6mon', 'BIN_purchase_9mon']),
 dtype='object')
```

您可以使用之前介绍的数据探索操作来了解分箱后的数据。例如，您可以生成两个分箱购买金额列的交叉表。

```
In [6]: out_data2.crosstab(row='bin_purchase_3mon',
             col='bin_purchase_12mon')
```

```
Out[6]:
[Crosstab]
 BIN_purchase_3mon  Col1    Col2    Col3    Col4
 0       1  203175.0 117851.0 70718.0 30483.0
 1       2  117668.0 124401.0 109169.0 70929.0
```





分箱操作还提供了一些用于切分点和观测值分配的选项。分箱选项列在以下表格中：

| Binning Options | Description | Default Value |
|---|---|---|
| binmapping = 'left' \| 'right' | Controls how to map values that fall at the boundary between consecutive bins. left enables you to express the bins with [ ), [ ), ..., [ ] notation. right enables ] (, ] (, ..., ] ( notation. | left |
| binmissing = True \| False | When set to True, bins missing values are stored in a separate bin. The ID for this bin is 0. | False |
| cutpts = list | Specifies the user-provided cutpoints for the cutpts binning technique. | Null |
| copyallvars = True \| False | When set to True, all the variables from the input table are copied to the scored output table. | False |
| copyvars = list | Specifies the names of the variables in the input table to use for identifying scored observations in the output table. The specified variables are copied to the output table. | Null |
| includeinputvars = True \| False | When set to True, the analysis variables from the input table that are specified in the vars parameter are copied to the | False |
| pctldef = integer | Specifies the percentile definition to use. The definitions are numbered from 1 to 5. The default value, 0, specifies not to use a percentile definition. | 0 |
| pctlmaxiters = integer | Specifies the maximum number of iterations for percentile computation. | |
| pctltol = double | Specifies the tolerance for percentile computation. | 1e-0 |

分箱操作与直方图操作的另一个区别在于，分箱操作可以生成表示分箱模型的 SAS DATA 步骤代码。此代码可以下载并保存，以便日后用于对新观测值进行评分。您也可以直接将代码应用于对 CAS 表进行评分。当此类 DATA 步骤代码用于表示数据转换或分析模型时，通常称为评分代码。

下一个示例请求 purchase_3mon 变量的桶分箱评分代码，然后将评分代码保存到本地结果表中。此外，您可以使用 Pandas 将存储在 result['CodeGen'] 中的评分代码转换为文本文件。

```python
In [7]: result = organics.binning(
    ...:     inputs='purchase_3mon',
    ...:     tech='bucket',
    ...:     casout='out_data',
    ...:     code={'comment':True, 'tabform':True},
    ...:     nBinsArray=10
    ...: )
    ...: # score code is saved in this table
    ...: # df = result['CodeGen']
```

### 变量插补

datapreprocess 操作集中的 impute 操作用于管理缺失值。您可以使用 distinct 操作来检查哪些列包含缺失值。

```
In [8]: df = organics.distinct()['Distinct']
...: df[df['NMiss'] > 0]
Out[8]:
```

| 不同值或变量 | 缺失值数量 | 截断 |
|---|---|---|
| 1 DemAffl | 34 | |
| 2 DemAge | 63 | |
| 18 PromTime | 40 | |

让我们对推广时间变量运行 impute 操作。

```
In [9]: organics[['PromTime']].impute()
Out[9]:
[ImputeInfo]
```

| 变量 | 插补技术 | 结果变量 | N | NMiss |
|---|---|---|---|---|
| 0 PromTime | Mean | IMP_PromTime | 1667592.0 | 21356.0 |
| ImputedValueContinuous | | | | |
| 0 | 6.56467 | | | |

impute 操作的结果表包含每个指定变量的缺失值处理信息。PromTime 是数值变量，默认情况下，impute 操作选择样本均值作为填充缺失 PromTime 的观测值的值。

前面的示例仅建议插补方法，但不会实际更改数据。您必须为 impute 操作指定一个 casout 表，以便创建包含插补值的新数据集。

```
In [10]: out_data = s.CASTable('cas.imputedData1',
replace=True)
...:
...: imputel = organics[['PromTime']].Impute()
...: imputel.methodcontinuous = 'Median'
...: imputel.copyallvars = True
...: imputel.casout = out_data
...: imputel()
```

```
Out[10]:
[ImputeInfo]

Imputation Information for ORGANICS

Variable
ImputeTech   ResultVar      N   NMiss \
0   PromTime   Median IMP_PromTime 1667592.0 21356.0

ImputedValueContinuous
0   5.0

[OutputCasTables]

casLib   Name   Rows Columns \
0 CASUSERHDFS(username) imputedData1 1688948 37

0 CASTable('imputedData1', caslib='CAS...
```

在此示例中，我们创建一个 CASAction 对象 imputel，向 impute 操作添加一个 casout 表，并请求将输入表的所有列复制到 casout 表。此外，插补技术已从均值更改为中位数。impute 操作还允许您指定要插补的值。

```
In [11]: imputel.methodcontinuous = 'Value'
...: imputel.valuescontinuous = [0]
...: imputel()
```

```
Out[11]:
[ImputeInfo]

Imputation Information for ORGANICS

Variable
ImputeTech   ResultVar      N   NMiss \
0   PromTime   Value IMP_PromTime 1667592.0 21356.0

ImputedValueContinuous
0 0.0

[OutputCasTables]

casLib Name Rows Columns \
0 CASUSERHDFS(username) imputedData1 1688948 37

casTable
0 CASTable('imputedData1', caslib='CAS...
```

methodcontinuous 选项和 methodnominal 选项定义了连续变量和分类变量的插补处理。默认插补为均值和众数。

| 技术 | 描述 |
|---|---|
| MAX | 将缺失值替换为最大值。 |
| MEAN | 将缺失值替换为均值。 |
| MEDIAN | 将缺失值替换为中位数。 |
| MIDRANGE | 将缺失值替换为最大值和最小值的平均值。 |
| MIN | 将缺失值替换为最小值。 |
| RANDOM | 将缺失值替换为均匀随机数。 |
| VALUE | 将缺失值替换为 valuescontinuous 参数中指定的值。 |

| 技术 | 描述 |
|---|---|
| MODE | 将缺失值替换为众数。 |
| VALUE | 将缺失值替换在 t 中指定的值。 |

与 datapreprocess 操作集中的其他操作类似，impute 操作也会生成您可以下载的评分代码，以便您可以为新数据源重复插补。

```
In [12]: imputel.techforcont = 'Median'
  ...: imputel.code = {'comment':True}
  ...: imputel()['CodeGen']
Out[12]:

            Score code for

Impute action                   SASCode

0 /*---------------------------------
--------------------------------------*/
1 SAS Code Generated by Cloud Analytic Server for Impute
Action
2 Date : 07Mar2016:11:12:45
3 Number of variables : 1
4 -------------------------------------*/
5
6 _igby_ = 0;
7 _tnn_ntrans_ = 1;
8

9 _fuzcmp_ = 0.000000000100;
10

11 array _tnn_vnames_(1) imp_PromTime ;
12

13 array _vnn_names_(1) PromTime ;
14

15 array _tnn_ntransvars_(1) _temporary_ (1 );
16

17 array _tv_nn_indices_(1) _temporary_ (1 );
18

19 imp_PromTime = .;
20

21 array _tnn_imputetype_(1) _temporary_ (2 );
22


23
24 array _tnn_imputeuniquevals_(1) _temporary_ (5 );
/*----------Iterate and score----------*/
/*----------Count variables----------*/
_ct = 0;
_impct = 0;
do _i = 1 to _tnn_ntrans;
do _j = 1 to _tnn_ntransvars(_i);
if (_tnn_imputetype(_i) ~= 0) then
_impct + 1;
_ct + 1;
_numval_ = _vnn_names(_tv_nn_indices(_ct));
/*----------Apply Imputation phase----------*/
if missing(_numval_) then
do;
if _tnn_imputetype(_i) = 0 then
goto _impute_done1;
else _numval_ = _tnn_imputeuniquevals_(1 *_igby_ +
_impct);
end;
_impute_done1:;
_tnn_vnames(_ct) = _numval_;
end;
end;
drop _igby_ _tnn_ntrans _fuzcmp _ct _impct _i _j _numval_;
```

### 结论

在本章中，我们介绍了 simple 和 dataPreprocess 操作集中的操作，用于数据探索、数据汇总和基本变量转换。这些操作使您能够使用不同的技术来汇总连续变量和分类变量，从而了解您的数据。您还可以应用分箱和插补等变量转换来重塑数据。既然您已了解数据，让我们继续学习第 8 章和第 9 章，以构建分析模型。





## 第 8 章：建模连续变量

### 线性回归
### 普通线性回归的扩展
- 广义线性模型
- 回归树
### 结论

在本章中，我们探讨了几种常用于连续因变量的预测模型，包括线性回归、广义线性模型和回归树。本章使用的数据集是 GitHub 上 sassoftware 账户的 sas-viya-programming 仓库中提供的 Cars 数据集。使用 CAS 连接的上传方法直接从 GitHub 上传数据集，如下所示：

```
In [1]: cars = conn.upload('https://raw.githubusercontent.com/sassoftware/sas-viya-programming/master/data/cars.csv').casTable
```

```
In [1]: cars.tableinfo()
Out[1]:
[TableInfo]
```

| 属性 | 值 |
|---|---|
| 名称 | CARS |
| 行数 | 428 |
| 列数 | 15 |
| 编码 | utf-8 |
| 创建时间（格式化） | 09Nov2016:10:32:02 |
| 修改时间（格式化） | 09Nov2016:10:32:02 |
| Java 字符集 | UTF8 |
| 创建时间 | 1.794307e+09 |
| 修改时间 | 1.794307e+09 |
| 全局 | 0 |
| 重复 | 1 |
| 视图 | 0 |
| 源名称 | |
| 源 Caslib | |
| 压缩 | 0 |

```
Creator Modifier
0 username
In [2]: cars.columninfo()
Out[2]:
[ColumnInfo]
```

| | 列 | 标签 | ID | 类型 | 原始长度 | 格式化长度 | 格式 | NFL | NFD |
|---|---|---|---|---|---|---|---|---|---|
| 0 | Make | | 1 | char | 13 | 13 | | 0 | 0 |
| 1 | Model | | 2 | char | 40 | 40 | | 0 | 0 |
| 2 | Type | | 3 | char | 8 | 8 | | 0 | 0 |
| 3 | Origin | | 4 | char | 6 | 6 | | 0 | 0 |
| 4 | DriveTrain | | 5 | char | 5 | 5 | | 0 | 0 |
| 5 | MSRP | | 6 | double | 8 | 8 | DOLLAR | 8 | 0 |
| 6 | Invoice | | 7 | double | 8 | 8 | DOLLAR | 8 | 0 |
| 7 | EngineSize | 发动机大小 | | double | 8 | 12 | | 0 | 0 |
| 8 | Cylinders | | 9 | double | 8 | 12 | | 0 | 0 |
| 9 | Horsepower | | 10 | double | 8 | 12 | | 0 | 0 |
| 10 | MPG_City | MPG | | double | 8 | 12 | | 0 | 0 |
| 11 | MPG_Highway | MPG | | double | 8 | 12 | | 0 | 0 |
| 12 | Weight | 重量 | | double | 8 | 12 | | 0 | 0 |
| 13 | Wheelbase | 轴距 | | double | 8 | 12 | | 0 | 0 |
| 14 | Length | 长度 | | double | 8 | 12 | | 0 | 0 |
| 15 | Length | | | double | 8 | 12 | | 0 | 0 |

### 线性回归

线性回归是预测建模中最广泛使用的统计模型之一。预测模型的基本思想是建立一个函数 \(y=f(x_1,x_2,...,x_K)\)，以基于预测变量 \(X_1, X_2, ..., X_K\) 的值来预测因变量 \(y\) 的值。线性回归假设函数 \(f\) 是预测变量和误差项 \(\epsilon\) 的线性组合。

\(y=a+b_1x_1+b_2x_2+\dots+b_Kx_K+\epsilon\)

通常，我们假设 \(\epsilon\) 服从均值为零、方差为 \(\sigma^2\) 的正态分布。线性模型中需要估计的参数包括截距 \(a\)、斜率 \(b_1, b_2, ..., b_K\) 以及误差项的方差 \(\sigma^2\)。这些参数使用最小二乘法进行估计。

回归动作集提供了一个 glm 动作，它使用最小二乘法拟合线性回归模型。在使用 glm 动作之前，必须先加载动作集。

```
In [3]: conn.loadactionset('regression')
...: conn.help(actionset='regression')

NOTE: Added action set 'regression'.

Out[3]:
Regression

                  regression

Name            Description
0 glm           Fits linear regression models using the
                  method of least squares
1 genmod        Fits generalized linear regression models
2 logistic      Fits logistic regression models
```

让我们使用 Cars 数据构建一个简单的回归模型，使用汽车的城市每加仑英里数（MPG）来预测 MSRP：

```
In [4]: cars.glm(
...:     target = 'MSRP',
...:     inputs = ['MPG_City']
... )
Out[4]:
[ModelInfo]
```

模型信息

| 行 ID | 描述 | 值 |
|---|---|---|
| 0 | DATA | 数据源 CARS |
| 1 | RESPONSEVAR | 响应变量 MSRP |

观测数

观测数量

| 行 ID | 描述 | 值 |
|---|---|---|
| 0 | NREAD | 读取的观测数 428.0 |
| 1 | NUSED | 使用的观测数 428.0 |

维度

| 行 ID | 描述 | 值 |
|---|---|---|
| 0 | NEFFECTS | 效应数 2 |
| 1 | NPARMS | 参数数 2 |

方差分析

方差分析

| 行 ID | 来源 | DF | SS | MS | F 值 | ProbF |
|---|---|---|---|---|---|---|
| 0 | 模型 模型 | 1.0 | 3.638090e+10 | 3.638090e+10 | 124.13436 | 1.783404e-25 |
| 1 | 错误 错误 | 426.0 | 1.248507e+11 | 2.930768e+08 | NaN | NaN |
| 2 | 总计 校正总计 | 427.0 | 1.612316e+11 | NaN | NaN | NaN |

拟合统计量

拟合统计量

| 行 ID | 描述 | 值 |
|---|---|---|
| 0 | RMSE 均方根误差 | 1.711949e+04 |
| 1 | RSQUARE R-Square | 2.256437e-01 |
| 2 | ADJRSQ Adj R-Sq | 2.238260e-01 |
| 3 | AIC AIC | 8.776260e+03 |
| 4 | AICC AICC | 8.776316e+03 |
| 5 | SBC SBC | 8.354378e+03 |
| 6 | TRAIN_ASE ASE | 2.917073e+08 |

参数估计

参数估计

| 效应 | 参数 | DF | 估计值 | 标准误 | t 值 | 概率 |
|---|---|---|---|---|---|---|
| 截距 | 截距 | 1 | 68124.606698 | 3278.919093 | 20.7 | 1.006169e-66 |
| MPG_City | MPG_City | 1 | -1762.135298 | 158.158758 | -11.141560 | 1.783404e-25 |

计时

任务计时

| 行 ID | 设置和解析 | 任务 | 时间 | 相对时间 |
|---|---|---|---|---|
| 0 | 设置 | | 0.027544 | 0.626975 |
| 1 | 水平化 | 水平化 | 0.007532 | 0.171444 |
| 2 | 初始化 模型初始化 | | 0.000371 | 0.008444 |
| 3 | SSCP 计算 | SSCP | 0.003291 | 0.074909 |
| 4 | 拟合 模型拟合 | | 0.000367 | 0.008352 |
| 5 | 清理 | 清理 | 0.002385 | 0.054286 |

ParameterEstimates 表包含线性回归模型的参数估计。在前面的示例中，glm 动作返回的模型显示如下：

MSRP = 68124.606698 + -1762.135298 × MPG_City

结果表还包含关于模型定义和模型拟合的有用信息。下表总结了结果表。

| 表名 | 描述 |
| :--- | :--- |
| NObs | 读取和使用的观测数量。默认情况下，缺失值被排除。 |
| Dimension | 模型的维度，包括效应数量和参数数量。 |
| ANOVA | 衡量整体模型拟合的方差分析表。 |
| FitStatistics | 模型的拟合统计量，例如 R-Square 和根均方误差。 |
| ParameterEstimates | 回归参数的估计。 |
| Timing | glm 动作调用的子任务计时。 |

与第 7 章介绍的数据探索动作相比，glm 动作需要更复杂、更深层的参数结构。在这种情况下，可能更方便先定义一个新模型，然后逐步指定模型参数。换句话说，前面示例中显示的第一个线性回归可以重写如下：

```
linear1 = cars.Glm()
linear1.target = 'MSRP'
linear1.inputs = ['MPG_City']
linear1()
```

这种方法使您在只需更改 glm 动作的少数选项时可以重用代码。例如，要仅显示参数估计表，请在 display 选项中指定输出表的名称，然后重新运行 linear1 模型：

```
In [4]: linear1.display.names = ['ParameterEstimates']
...: linear1()
Out[4]:
ParameterEstimates
```

| 效应 | 参数 | DF | 估计值 | 标准误 | t 值 | 概率 |
|---|---|---|---|---|---|---|
| 截距 | 截距 | 1 | 68124.606698 | 3278.9190925 | 20.776543969 | 1.006169E-66 |
| MPG_City | MPG_City | 1 | -1762.135298 | 158.15875785 | -11.14156005 | 1.783404E-25 |

到目前为止，我们仅使用了 glm 动作示例来估计线性回归模型的参数。我们尚未使用该模型来预测汽车的 MSRP 值。对于预测，必须使用 output 选项指定输出表。您也可以删除 display.names 选项以请求所有结果表：

```
In [5]: del linear1.display.names
...: result1 = conn.CASTable('cas.MSRPPrediction')
...: result1.replace = True
...: linear1.output.casout = result1
...: linear1.output.copyvars = 'all';
...: linear1()
```

```
Out[5]:
...output clipped...
```

[输出 Cas 表]

| 标签 | 行数 | 列数 | 名称 |
|---|---|---|---|
| MSRPPrediction | 428 | 1 | CASTable('MSRPPrediction', caslib='CASUSERHDFS(username)') |

在前面的示例中，定义了一个新的 CAS 表 MSRPPrediction，然后在 output 选项中使用它。提交代码时，glm 动作


首先拟合一个线性回归模型，然后使用拟合的模型对输入数据进行评分。此外，它会创建新的 CAS 表 MSRPPrediction，其中包含预测的 MSRP 值。copyvars='all' 选项请求 glm 操作将 CARS 表的所有列复制到 MSRPPrediction 表。

在前面的示例中，未指定预测 MSRP 的输出列名称。glm 操作会自动选择 Pred 作为名称。

可以使用 simple 动作集中的 summary 操作来汇总预测值。

```
In [6]: result1[['pred']].summary()
Out[6]:
[Summary]
```

### MSRPPREDICTION 的描述性统计

| | 列 | 最小值 | 最大值 | N | 缺失值数 | 均值 |
|---|---|---|---|---|---|---|
| 0 | Pred | -37603.511169 | 50503.25372 | 428.0 | 0.0 | 32774.85514 |

| | 总和 | 标准差 | 标准误 | 方差 |
|---|---|---|---|---|
| 0 | 14027638.0 | 9230.448198 | 446.170554 | 8.520117e+07 |

| | CSS | CV | TValue | ProbT |
|---|---|---|---|---|
| 0 | 3.638090e+10 | 28.163201 | 73.458131 | 2.182203e-244 |

glm 操作除了预测值之外还可以生成其他列。下表总结了 glm 操作可以生成的统计输出。

| 选项 | 说明 |
|---|---|
| pred | 预测值。如果未指定任何输出统计量，则预测值默认命名为 Pred。 |
| resid | 残差，计算方式为 ACTUAL 减去 PREDICTED |
| cooksd | Cook's D 影响统计量。 |
| covratio | 观测值对 beta 协方差的标准影响： |

COVRATIO 统计量通过删除当前观测值来衡量估计值协方差矩阵行列式的变化。

- **dfits** 删除第 i 个观测值后计算的观测值预测值变化的缩放度量。较大的值表明该观测值在 X 空间邻域中具有很大影响力。

- **h** 观测值的杠杆值。

- **lcl** 个体预测置信区间的下限。

- **ucl** 个体预测置信区间的上限。

- **lclm** 因变量期望值置信区间的下限。

- **uclm** 因变量期望值置信区间的上限。

- **likedist** 似然位移。

- **press** 第 i 个残差除以 1 - h，其中 h 是杠杆值，且模型在未包含第 i 个观测值的情况下重新拟合。

- **rstudent** 删除当前观测值后的学生化残差。

- **stdi** 个体预测值的标准误。

- **stdp** 平均预测值的标准误。

- **stdr** 残差的标准误。

- **student** 学生化残差，即残差除以标准误。

以下示例将残差值（观察到的 MSRP 值减去预测的 MSRP 值）和预测的置信区间添加到输出表中：

```
In [7]: result2 = conn.CASTable('cas.MSRPPrediction2',
replace=True)
....: linear1.output.casout = result2
....: linear1.output.pred = 'Predicted_MSRP'
....: linear1.output.resid = 'Residual_MSRP'
....: linear1.output.lcl = 'LCL_MSRP'
....: linear1.output.ucl = 'UCL_MSRP'
....: linear1()
```

输出表 MSRPPrediction2 是保存在 CAS 服务器上的 CAS 表。您有多种方法可以从 CAS 服务器获取或下载表。由于 CARS 数据相对较小，您可以使用 to_frame 方法将 MSRPPrediction2 中的所有观测值直接拉取到 Python 客户端。然后，您可以使用 Python 中的某些可视化包（例如 Bokeh）来观察和理解模型结果。

```
In [8]: from bokeh.charts import Scatter, output_file,
show
....: out1 = result2.to_frame()
....: p = Scatter(out1, x='Residual_MSRP',
y='Predicted_MSRP',
color='Origin', marker='Origin')
....: output_file('scatter.html')
....: show(p)
```

下图显示了预测 MSRP 值和残差的散点图。

![](img/69849ce92238e837aae657650debea64_290_0.png)

可以看到，模型对三个观测值预测了较大的负 MSRP 值。让我们打印这些观测值以了解发生了什么：

```
In [9]: result2[['Predicted_MSRP', 'MSRP', 'MPG_City',
'Make',
'Model']].query('Predicted_MSRP <
0').to_frame()
Out[9]:
表 MSRPPrediction2 中的选定行
```

| 预测 MSRP | MSRP | MPG_City | 制造商 | 型号 |
|---|---|---|---|---|
| 0 | -12933.617000 | 20140.0 | 46.0 | Honda | Civic Hybrid 4dr manual (gas/electric) |
| 1 | -35841.375871 | 20510.0 | 59.0 | Toyota | Prius 4dr (gas/electric) |
| 2 | -37603.511169 | 19110.0 | 60.0 | Honda | Insight 2dr (gas/electric) |

这些汽车均为燃油效率高且城市 MPG_City 相对较高的车型。如果绘制因变量 MSRP 与预测变量 MPG_City 的散点图，可以看到数据中存在一些极端异常值，其 MSRP 值或城市 MPG 较高，可能不符合这两个变量之间的线性关系假设。

```
In [10]: p = Scatter(out1, x='MPG_City', y='MSRP',
                   color='Origin', marker='Origin')
....: output_file('scatter.html')
....: show(p)
```

下图显示了 MPG_City 和 MSRP 的散点图。

![](img/69849ce92238e837aae657650debea64_292_0.png)

当 MSRP 值高于 100,000 美元或 MPG_City 高于 40 时，会观察到异常值。

线性回归模型对异常值敏感。有几种处理异常值的方法可以提高线性回归模型的预测准确性。最简单的方法是删除异常值。在下一个示例中，让我们添加一个过滤器来删除 MPG_City 大于 40 或 MSRP 大于 100,000 的汽车。模型的 R-Square 实际上从 0.22 提高到了 0.34。

```
In [11]: cars.where = 'MSRP < 100000 and MPG_City < 40'
...:
...: result2 = conn.CASTable('cas.MSRPPrediction2')
...: result2.replace = True
...:
...: linear2 = cars.Glm()
...: linear2.target = 'MSRP'
...: linear2.inputs = ['MPG_City']
...: linear2.output.casout = result2
...: linear2.output.copyVars = 'ALL';
...: linear2.output.pred = 'Predicted_MSRP'
...: linear2.output.resid = 'Residual_MSRP'
...: linear2.output.lcl = 'LCL_MSRP'
...: linear2.output.ucl = 'UCL_MSRP'
...: linear2()
```

您还可以使用 CASTable cars 的 DataFrame API 来应用过滤器。前面的模型也可以使用 CASTable 的 query 方法来定义：

```
linear2 = cars.query('MSRP < 100000 and MPG_City < 40').Glm()
```

可以看到，在从模型中删除异常值后，我们得到了更好的残差图。

```
In [12]: out2 = result2.to_frame()
...: p = Scatter(out2, x='Predicted_MSRP',
y='Residual_MSRP',
color='Origin', marker='Origin')
...: output_file('scatter.html')
...: show(p)
```

下图显示了排除异常值后的预测 MSRP 值和残差的散点图。

![](img/69849ce92238e837aae657650debea64_294_0.png)

让我们继续通过向模型中添加更多预测变量来改进用于预测 MSRP 的线性回归模型。在此示例中，我们添加了三个分类预测变量 Origin、Type 和 DriveTrain，以及两个连续预测变量 Weight 和 Length。分类预测变量必须同时在 inputs 和 nominals 参数中指定。R-Square 统计量再次得到改进（0.63）。

```
In [13]: nomList = ['Origin', 'Type', 'DriveTrain']
....: contList = ['MPG_City', 'Weight', 'Length']
...:
....: linear3 = CASTable('cars').Glm()
....: linear3.target = 'MSRP'
....: linear3.inputs = nomList + contList
....: linear3.nominals = nomList
...: linear3.display.names = 
['FitStatistics','ParameterEstimates']
...: linear3()
```

### 拟合统计

| 行 ID | 描述 | 数值 |
|---|---|---|
| 0 | RMSE 均方根误差 | 1.201514e+04 |
| 1 | R-Square 决定系数 | 6.284172e-01 |
| 2 | 调整后的 R-Square | 6.176727e-01 |
| 3 | AIC 赤池信息量准则 | 8.483996e+03 |
| 4 | AICC 修正的 AIC | 8.485013e+03 |
| 5 | SBC 贝叶斯信息量准则 | 8.106765e+03 |
| 6 | TRAIN_ASE 训练平均平方误差 | 1.399787e+08 |

### 参数估计

| 效应 | 水平 | 自由度 |
|---|---|---|
| DriveTrain | Intercept | |
| Origin | Asia | 1 |
| Origin | Europe | 1 |
| Origin | USA | 0 |
| Type | Hybrid | 1 |
| Type | SUV | 1 |
| Type | Sedan | 1 |
| Type | Sports | 1 |
| Type | Truck | 1 |
| Type | Wagon | |



| Wagon | 0 | | |
| --- | --- | --- | --- |
| 10 | DriveTrain | All | DriveTrain |
| All | 1 | Front | DriveTrain |
| 11 | DriveTrain | Rear | DriveTrain |
| Front | 1 | | |
| 12 | DriveTrain | | |
| Rear | 0 | | |
| 13 | MPG_City | | MPG_City |
| 14 | Weight | | Weight |
| 15 | Length | | Length |

| | Estimate | StdErr | tValue | Prob |
| --- | --- | --- | --- | --- |
| 0 | -23692.980669 | 16261.000069 | -1.457043 | 1.458607e-01 |
| 1 | 2191.206289 | 1479.756700 | 1.480788 | 1.394218e-01 |
| 2 | 17100.937866 | 1779.533025 | 9.609790 | 7.112423e-20 |
| 3 | 0.000000 | NaN | NaN | NaN |
| 4 | 26154.719438 | 10602.173003 | 2.466921 | 1.403098e-02 |
| 5 | -1016.065543 | 3083.503255 | -0.329517 | 7.419315e-01 |
| 6 | 2481.367175 | 2359.814614 | 1.051509 | 2.936366e-01 |
| 7 | 21015.571095 | 3065.180416 | 6.856226 | 2.572647e-11 |
| 8 | -12891.562541 | 3592.436933 | -3.588529 | 3.722560e-04 |
| 9 | 0.000000 | NaN | NaN | NaN |
| 10 | -7669.535987 | 1987.120548 | -3.859623 | 1.316520e-04 |
| 11 | -7699.083608 | 1722.883863 | -4.468719 | 1.016332e-05 |
| 12 | 0.000000 | NaN | NaN | NaN |
| 13 | -496.308946 | 266.606023 | -1.861582 | 6.336879e-02 |
| 14 | 9.171343 | 1.914672 | 4.790032 | 2.325015e-06 |
| 15 | 162.893307 | 82.088679 | 1.984358 | 4.787420e-02 |

带有分类效应的线性回归模型仍然假设方差齐性（即，所有观测值的随机误差具有相同的方差）。在前面的示例中，这意味着不同原产地、类型或驱动类型的MSRP值的变化大约相同。有时数据可能是异质的。例如，来自不同原产地的汽车可能在MSRP值上具有不同的变化，以及MSRP值的不同变化。

```
In [14]: cars = conn.CASTable('cars')
...: out = cars.groupby('Origin')[['MSRP']].summary()
...: out.concat_bygroups() ['Summary']
[['Column','Mean','Var','Std']]
...:
Out[14]:
```

### 汽车描述性统计

| 列 | 均值 | 方差 | 标准差 |
|---|---|---|---|
| 原产地 亚洲 MSRP | 24741.322785 | 1.281666e+08 | 11321.069675 |
| 欧洲 MSRP | 48349.796748 | 6.410315e+08 | 25318.600464 |
| 美国 MSRP | 28377.442177 | 1.371705e+08 | 11711.982506 |

汇总操作的输出显示，欧洲汽车不仅MSRP值更高，而且方差也更大。与亚洲和美国汽车的MSRP值样本标准差相比，欧洲汽车的MSRP值样本标准差翻了一番。处理方差异质性的一个简单补救方法是拟合多个模型，针对数据的每个细分部分各拟合一个。对于glm操作，可以使用groupby选项拟合多个模型：

```
In [15]: cars = conn.CASTable('cars')
    ....: cars.groupby = ['Origin']
    ....: cars.where = 'MSRP < 100000 and MPG_City < 40'
    ....: nomList = ['Type','DriveTrain']
    ....: contList = ['MPG_City','Weight','Length']
    ....: groupBYResult =
conn.CASTable('MSRPPredictionGroupBy')
    ....:
    ....: linear4 = cars.Glm()
    ....: linear4.target = 'MSRP'
    ....: linear4.inputs = nomList + contList
    ....: linear4.nominals = nomList
    ....: linear4.display.names =
['FitStatistics','ParameterEstimates']
    ....: linear4.output.casout = groupBYResult
    ....: linear4.output.copyVars = 'ALL';
    ....: linear4.output.pred = 'Predicted_MSRP'
    ....: linear4.output.resid = 'Residual_MSRP'
    ....: linear4.output.lcl = 'LCL_MSRP'
    ....: linear4.output.ucl = 'UCL_MSRP'
    ....: linear4()
    ....:
    ....: out = groupBYResult.to_frame()
    ....: p = Scatter(out, x='Predicted_MSRP',
y='Residual_MSRP',
    ....:             color='Origin', marker='Origin')
    ....: output_file('scatter.html')
...: show (p)
```

下图显示了针对每个原产地（亚洲、欧洲和美国）拟合的三个线性回归模型的预测MSRP值和残差的散点图：

![](img/69849ce92238e837aae657650debea64_298_0.png)

### 普通线性回归的扩展

普通线性回归的关键假设是：1）因变量的期望值可以通过一组预测变量的线性组合来预测；2）ε的误差分布函数服从正态分布。第二个假设在某些应用中可能不成立，例如估计呼叫中心在时间间隔内接收的呼叫数量。广义线性模型（GLM）和回归树是普通线性回归的常见推广类型，用于拟合不服从正态分布的数据。

### 广义线性模型

在广义线性模型中，假设因变量Y服从特定的概率分布，Y的期望值由预测变量线性组合的函数来预测，

\( E(y) = f(x_1, x_2, \cdots, x_K) = f(a + b_1 x_1 + b_2 x_2 + \cdots + b_K x_K) \)

其中，\( E(y) \) 是Y的期望值，\( x_1, ..., x_K \) 是预测变量 \( X_1, ..., X_K \) 的观测值，\( b_1, b_2, ..., b_K \) 是未知参数。更常见的做法是将Y的期望值与预测变量的线性组合关联起来，以表达GLM模型，

\( g[E[y]] = a + b_1 x_1 + b_2 x_2 + \cdots + b_K x_K \)

链接函数g()是f()的反函数。Y的概率分布通常来自指数族分布，如正态分布、二项分布、指数分布、伽马分布、泊松分布和零膨胀分布。链接函数的选择通常取决于概率分布的假设。例如，对于呼叫中心数据，通常假设时间间隔内的呼叫数量服从泊松分布

\( P(k calls in interval) = \frac{\lambda^k e^{-\lambda}}{k!} k = 0, 1, 2 \dots \)

以及预期呼叫数量\( \lambda \)与预测变量线性组合之间的对数链接函数。

\( \log(\lambda) = a + b_1 x_1 + b_2 x_2 + \cdots + b_K x_K \)

还值得一提的是，普通线性回归是GLM的一种特殊类型，其中目标变量服从正态分布，链接函数是恒等函数 \( E(y) = a + b_1 x_1 + b_2 x_2 + \cdots + b_K x_K \)。有关广义线性模型的更多详细信息，请参阅[1]和[2]。

广义线性模型可用于回归CAS操作集。让我们继续使用汽车数据示例，构建一个简单的广义线性模型，使用MPG_City来预测汽车的MSRP值。

```
In [1]: cars = conn.CASTable('cars')
    ...: genmodModel1 = cars.Genmod()
    ...: genmodModel1.model.depvars = 'MSRP'
    ...: genmodModel1.model.effects = ['MPG_City']
    ...: genmodModel1.model.dist = 'gamma'
    ...: genmodModel1.model.link = 'log'
    ...: genmodModel1()
```

注意：收敛准则（GCONV=1E-8）已满足。

### Out[1]:

### [模型信息]

| RowId | Description | |
|---|---|---|
| 0 | DATA | 数据 |
| Source | | CARS |
| 1 | RESPONSEVAR | 响应 |
| Variable | | MSRP |
| 2 | DIST | 分布 |
| 3 | LINK | 链接 |
| Function | | Log |
| 4 | TECH | 优化技术 |
| with Ridging | | Newton-Raphson |

### [观测数]

观测数

| RowId | | Description | Value |
|---|---|---|---|
| 0 | NREAD | 读取的观测数 | 428.0 |
| 1 | NUSED | 使用的观测数 | 428.0 |

### [收敛状态]

收敛状态

| Reason | Status | MaxGrad |
|---|---|---|
| 收敛准则 (GCONV=1E-8) | 0 | 1.068483e-09 |

### [维度]

维度

| RowId | | Description | Value |
|---|---|---|---|
| 0 | NDESIGNCOLS | 设计中的列数 | 2 |
| 1 | NEFFECTS | 效应数量 | 2 |
| 2 | MAXEFCOLS | 最大效应列数 | 1 |
| 3 | DESIGNRANK | 设计秩 | 2 |
| 4 | OPTPARM | 优化中的参数数 | 3 |

### [拟合统计量]

### 拟合统计量

| RowId | | Description | Value |
|---|---|---|---|
| 0 | M2LL | -2 Log Likelihood | 9270.853164 |
| 1 | AIC | AIC（越小越好） | 9276.853164 |
| 2 | AICC | AICC（越小越好） | 9276.909768 |
| 3 | SBC | SBC（越小越好） | 9289.030533 |

### [参数估计]

### 参数估计

| 效应 | 参数 | 参数名 | DF | 估计值 | StdF | 卡方 | ProbChiSq |
|---|---|---|---|---|---|---|---|
| 0 | 截距 | 截距 | 截距 | 1 | 11.307790 | 0.059 | 35983.929066 | 0.000000e+00 |
| 1 | MPG_City | MPG_City | MPG_City | 1 | -0.047400 | 0.002 | 286.445370 | 2.958655e-64 |
| 2 | 离散度 | 离散度 | 离散度 | 1 | 5.886574 | 0.391 | NaN | NaN |

### [计时]

### 任务计时

| RowId | Task | Time | RelTime |
|---|---|---|---|
| 0 | 设置 | 设置和解析 0.008891 | 0.257967 |
| 1 | 水平化 | 水平化 0.005668 | 0.164454 |
| 2 | 初始化 | 模型初始化 0.000360 | 0.010446 |




| 3 | SSCP | SSCP | | 计算 | 0.001076 | 0.031220 |
| 4 | FITTING | 模型 | | 拟合 | 0.014661 | 0.425389 |
| 5 | CLEANUP | | | 清理 | 0.002235 | 0.064853 |
| 6 | TOTAL | | | 总计 | 0.034465 | 1.000000 |

在前面的示例中，我们使用伽马分布和对数链接函数来拟合广义线性模型，因为汽车的 MSRP 值是非负连续值。分布的类型通常由数据的范围和形状决定。例如，指数分布、伽马分布和逆高斯分布是拟合非负连续值（如汽车的 MSRP 值、销售收入、保险索赔金额等）的常见选择。二项分布和多项分布是拟合整数响应的有效分布假设。在下一个示例中，我们拟合一个多项回归模型，以根据 MPG_City 预测车辆的气缸数量。

```
In [2]: genmodModel1.model.depvars = 'Cylinders'
....: genmodModel1.model.dist = 'multinomial'
....: genmodModel1.model.link = 'logit'
....: genmodModel1.model.effects = ['MPG_City']
....: genmodModel1.display.names = ['ModelInfo',
'ParameterEstimates']
....: genmodModel1()
....:
NOTE: Convergence criterion (GCONV=1E-8) satisfied.
Out[2]:
```

| RowId | 描述 | 值 |
|---|---|---|
| 0 | 数据 | CARS |
| 1 | 响应变量 | Cylinders |
| 2 | 级别数 | 7 |
| 3 | 分布 | Multinomial |
| 4 | 链接类型 | Cumulative |
| 5 | 链接 | Logit |
| 6 | 优化技术 | Newton-Raphson with Ridging |

### 参数估计

| 效应 | 参数 | DF_参数名 | | | |
|---|---|---|---|---|---|
| 截距 | 截距 | Intercept_3 | 3 | 3.0 | 1 |
| 截距 | 截距 | Intercept_4 | 4 | 4.0 | 1 |
| 截距 | 截距 | Intercept_5 | 5 | 5.0 | 1 |
| 截距 | 截距 | Intercept_6 | 6 | 6.0 | 1 |
| 截距 | 截距 | Intercept_8 | 8 | 8.0 | 1 |
| 截距 | 截距 | Intercept_10 | 10 | 10.0 | 1 |
| MPG_City | MPG_City | MPG_City | NaN | 1 | |

| 估计值 | 标准误 | ChiSq | ProbChiSq |
|---|---|---|---|
| -60.329075 | 4.829533 | 156.042532 | 8.286542e-36 |
| -21.461149 | 1.584887 | 183.361936 | 8.941488e-42 |
| -21.233691 | 1.575766 | 181.579751 | 2.190306e-41 |
| -16.632445 | 1.337275 | 154.693103 | 1.634032e-35 |
| -10.988487 | 1.139470 | 92.997190 | 5.236863e-22 |
| -10.314220 | 1.186541 | 75.562638 | 3.539969e-18 |
| 1.013934 | 0.077371 | 171.734698 | 3.092446e-39 |

在前面的示例中，多项模型使用累积 Logit 链接函数。对于使用多项分布的广义线性模型，我们估计一个观测值（一辆汽车）可能落入七种可能气缸数（Cylinder=3、4、5、6、8、10、12）中的哪一种。在这种情况下，累积 Logit 链接假设累积概率与预测变量的线性组合之间存在 Logit 链接函数：

Pr(Cylinders = 3) = f(-60.329075 + 1.013934× MPG_City)
Pr(Cylinders = 3) + Pr(Cylinders = 4) = f(-21.461149 + 1.013934× MPG_City)
......
Pr(Cylinders = 3) + ... + Pr(Cylinders = 10) = f(-10.314220 + 1.013934× MPG_City)

其中 f(u) = exp(u) / (1 + exp(u)) 是标准逆 Logit 链接函数。您可以使用参数估计值直接对新观测值进行评分。例如，当汽车的 MPG_CITY = 20 时，该车为 4 缸车的概率约为 23.5%：

Pr(Cylinders = 4 | MPG_CITY = 20) = f(-21.461149 + 1.013934 × 20) - f(-60.329075 + 1.013934 × 20) = 0.235

与同一回归动作集中的 glm 动作类似，genmod 动作从广义线性模型生成预测。您无需使用前面公式中的参数估计值手动计算预测，而是可以使用 genmod 通过输出选项对数据集进行评分。

```
In [3]: result = conn.CASTable('CylinderPredicted', replace=True)
    ...: genmodModel1.output.casout = genmodResult
    ...: genmodModel1.output.copyVars = 'ALL';
    ...: genmodModel1.output.pred = 'Prob_Cylinders'
    ...: genmodModel1()
    ...:
result[['Prob_Cylinders','_level_','Cylinders','MPG_City']].head()
    ...:
NOTE: Convergence criterion (GCONV=1E-8) satisfied.
Out[3]:
```

### 表 CYLINDERPREDICTED 中的选定行

| | Prob_Cylinders | _LEVEL_ | Cylinders | MPG_City |
|---|---|---|---|---|
| 0 | 1.928842e-19 | 3.0 | 6.0 | 17.0 |
| 1 | 1.442488e-02 | 4.0 | 6.0 | 17.0 |
| 2 | 1.804258e-02 | 5.0 | 6.0 | 17.0 |
| 3 | 6.466697e-01 | 6.0 | 6.0 | 17.0 |
| 4 | 9.980702e-01 | 8.0 | 6.0 | 17.0 |
| 5 | 9.990158e-01 | 10.0 | 6.0 | 17.0 |
| 6 | 5.316706e-19 | 3.0 | 6.0 | 18.0 |
| 7 | 3.877857e-02 | 4.0 | 6.0 | 18.0 |
| 8 | 4.820533e-02 | 5.0 | 6.0 | 18.0 |
| 9 | 8.345697e-01 | 6.0 | 6.0 | 18.0 |
| 10 | 9.992990e-01 | 8.0 | 6.0 | 18.0 |
| 11 | 9.996427e-01 | 10.0 | 6.0 | 18.0 |
| 12 | 8.460038e-17 | 3.0 | 4.0 | 23.0 |
| 13 | 8.652192e-01 | 4.0 | 4.0 | 23.0 |
| 14 | 8.896126e-01 | 5.0 | 4.0 | 23.0 |
| 15 | 9.987558e-01 | 6.0 | 4.0 | 23.0 |
| 16 | 9.999956e-01 | 8.0 | 4.0 | 23.0 |
| 17 | 9.999978e-01 | 10.0 | 4.0 | 23.0 |
| 18 | 4.039564e-18 | 3.0 | 6.0 | 20.0 |
| 19 | 2.346085e-01 | 4.0 | 6.0 | 20.0 |
| 20 | 2.778780e-01 | 5.0 | 6.0 | 20.0 |
| 21 | 9.745742e-01 | 6.0 | 6.0 | 20.0 |
| 22 | 9.999077e-01 | 8.0 | 6.0 | 20.0 |
| 23 | 9.999530e-01 | 10.0 | 6.0 | 20.0 |

您可以从前面输出表格的最后六行中获取 MPG_CITY = 20 的汽车的预测值：

```
Pr(Cylinders = 3|MPG_CITY = 20)=4.039564e-18 ≈ 0
Pr(Cylinders = 4|MPG_CITY = 20)=0.2346085-0 = 0.2346085
Pr(Cylinders = 5|MPG_CITY = 20)=0.2778780-0.2346085 = 0.04327
Pr(Cylinders = 6|MPG_CITY = 20)=0.9745742-0.2778780 = 0.696696
Pr(Cylinders > 6|MPG_CITY = 20)=1-0.9745742 < 0.03
```

使用多项模型，MPG_CITY = 20 的汽车最有可能是 6 缸车（69.7%）或 4 缸车（23.5%），其气缸数超过 6 个的概率小于 3%。

下表列出了 genmod 动作的输出结果表。使用 genmod 动作拟合广义线性模型时，您可以使用 display 选项包含或排除结果表。

| 表名 | 描述 |
|---|---|
| ModelInfo | 关于模型的基本信息，例如数据源、响应变量、分布和链接函数以及优化技术。 |
| NObs | 读取和使用的观测值数量。默认情况下，会排除缺失值。 |
| ConvergenceStatus | 参数估计的收敛状态。 |
| Dimension | 模型的维度，包括效应的数量和参数的数量。 |
| FitStatistics | 模型的拟合统计量，例如 log likelihood（乘以 -2）、AIC、AICC 和 SBC。 |
| ParameterEstimates | 模型参数的估计值。 |
| Timing | GLM 动作调用的子任务计时。 |

### 回归树

与决策树模型类似，回归树是一种机器学习算法，它使用递归分区来分割输入数据集，并在数据的每个分段内进行预测。本节简要介绍如何使用 decisiontree 动作集中可用的树模型来构建连续响应的预测模型。有关决策树和树家族模型的信息，请参见第 9 章。

回归树通常遵循以下步骤：

- 1. 基于分割准则和训练数据，尽可能深入地生长一棵树。
- 2. 基于验证数据上的误差函数，对树上的某些节点进行剪枝。
- 3. 对于每个叶子（终端节点），构建一个简单模型来预测连续因变量。最常见的方法是使用因变量的局部样本平均值。

首先加载 decisiontree 动作集：

```
In [4]: conn.loadactionset('decisiontree')
....: conn.help(actionset='decisiontree')
NOTE: Added action set 'decisiontree'.
Out[4]:
decisionTree
Name Description
```





- 0 dtreeTrain 训练决策树
- 1 dtreeScore 使用决策树对表进行评分
- 2 dtreesplit 拆分树节点
- 3 dtreePrune 剪枝决策树
- 4 dtreeMerge 合并树节点
- 5 dtreeCode 为决策树生成评分代码
- 6 forestTrain 训练森林
- 7 forestScore 使用森林对表进行评分
- 8 forestCode 为森林生成评分代码
- 9 gbtreeTrain 训练梯度提升树
- 10 gbtreeScore 使用梯度提升树对表进行评分
- 11 gbtreecode 为梯度提升树生成评分代码

dtreeTrain动作用于为分类因变量拟合决策树模型，或为连续因变量拟合回归树模型。

让我们使用MPG_City构建一个回归树模型来预测汽车的MSRP值。在本示例中，我们创建最简单的回归树，将根节点仅拆分为两个叶子节点（将整个数据拆分为两个分区）。

```
In [5]: cars = conn.CASTable('cars')
...:
...: output1 = conn.CASTable('treeModel1')
...: output1.replace = True;
...:
...: tree1 = cars.dtreeTrain()
...: tree1.target = 'MSRP'
...: tree1.inputs = ['MPG_City']
...: tree1.casout = output1
...: tree1.maxlevel = 2
...: tree1()
...:
...: output1[['_NodeID_',
'_Parent_','_Mean_','_NodeName_','_PBLower0_',
'_PBUpper0_']].head()
Out[5]:
[Fetch]
Selected Rows from Table TREEMODEL1
```

| _节点ID_ | _父节点_ | _均值_ | _节点名称_ | _下界0_ | _上界0_ |
|---|---|---|---|---|---|
| 0.0 | -1.0 | 32774.855140 | MPG_City | NaN | NaN |
| 1.0 | 0.0 | 22875.341584 | MSRP | 20.0 | 60.0 |
| 2.0 | 0.0 | 41623.092920 | MSRP | 10.0 | 20.0 |

在前面的示例中，决策树模型被保存到CAS表treeModel1中。该表存储在CAS服务器上。您必须使用fetch或head方法将表下载到Python客户端。树模型表包含三个观测值，每个节点一个，包括根节点。我们仅从树模型表中获取信息，例如节点和父节点的唯一ID（_节点ID_和_父节点_）、因变量的局部样本均值（_均值_）、拆分变量（_节点名称_）以及拆分点（_下界0_和_上界0_）。树模型表treeModel1还包含其他有用信息，例如节点大小、拆分准则等等。

我们可以从前面的表格中读取根节点是如何拆分的。第一行中_节点名称_列的值显示根节点由MPG_City拆分，而_下界0_和_上界0_列的值显示节点1包含MPG_City在(20,60]中的观测值，节点2包含MPG_City在[10,20]中的观测值。请注意，在CAS树模型中，例如MPG_City = 20这样的拆分点被分配给MPG_City值较小的子节点。

基于此信息，第一个决策树示例的树结构如下：

![](img/69849ce92238e837aae657650debea64_309_0.png)

CAS决策树模型的拆分准则列于下表：

| 参数 | 描述 |
|---|---|
| crit = 'ftest' | 使用F检验的p值来选择最佳拆分。 |
| crit = 'variance' | 使用产生平方误差和最大减少的最佳拆分。对于回归树，平方误差和等同于数据的方差。 |
| crit = 'chaid' | 使用调整后的显著性检验（Bonferroni检验）来选择最佳拆分。 |

对树模型进行剪枝是使用回归树模型对新数据（验证数据）进行评分时避免过拟合的必要步骤。在前面的示例中，我们仅生成最简单的树结构，因此无需对其进行剪枝。如果您已创建更深的树并且有验证数据，可以使用dtreePrune动作对给定的树模型进行剪枝。

```
data2 = conn.CASTable('your_validation_data')
output2 = conn.CASTable('pruned_tree')
data2.dtreePrune(modelTable=output1, casout=output2)
```

完成回归树模型的最后一步是使用剪枝后的树模型对数据进行评分。这是通过dtreeScore动作完成的。

```
data2.dtreeScore(modelTable=output2)
```

### 结论

在本章中，我们首先介绍了线性回归模型，并讨论了一些改进线性回归建模拟合的最佳实践。然后我们介绍了回归动作集中可用的广义线性模型以及决策树动作集中的动作，用于构建回归树模型。有关这些内容的更多信息，请参阅以下参考文献。

- [1] Neter, John, et al. 1996. 应用线性统计模型. 第4卷. 芝加哥: Irwin.
- [2] McCullagh, Peter, and John A. Nelder. 1989. 广义线性模型. 第37卷. CRC Press.

## 第9章：对分类变量建模

- 逻辑回归
- 决策树
- 梯度提升、森林和神经网络
- 结论

在第8章中，我们介绍了用于建模连续响应变量的线性回归、广义线性模型和回归树。在本章中，我们关注响应变量为分类变量的应用，例如在超市购买的有机食品（已购买，未购买）、血压状态（高，正常，低）以及信用卡申请状态（已接受，已拒绝）。前两个部分介绍了用于二元响应变量（即只有两个定性结果的响应变量）的逻辑回归和决策树。在最后一部分，我们介绍了随机森林、梯度提升树和神经网络，它们可以拟合具有两个以上不同结果的分类响应变量。

本章继续使用Organics数据集。同样，我们假设CAS服务器已设置好，数据集已加载到CAS服务器。

```
In [1]: organics.tableinfo()
Out[1]:
[TableInfo]
```

| 名称 | 行数 | 列数 | 编码 | 创建时间格式化 | 修改时间格式化 | Java字符集 | 创建时间 | 修改时间 |
|---|---|---|---|---|---|---|---|---|
| ORGANICS | 1688948 | 36 | utf-8 | 09Nov2016:10:32:06 | 09Nov2016:10:32:06 | UTF8 | 1.794307e+09 | 1.794307e+09 |

### 逻辑回归

与第8章中介绍的线性回归模型类似，逻辑回归使用一个或多个预测变量的线性组合来构建响应结果的预测模型。与线性回归不同，逻辑回归中感兴趣的预测不是从负无穷到正无穷的连续结果。相反，我们感兴趣的是预测响应变量结果水平的概率。例如，从超市购买或不购买有机食品的概率，或者信用卡申请被接受或拒绝的概率。对于二元响应变量，两个不同的结果水平通常称为事件水平和非事件水平。

$P_{event} + P_{non-event} = 1$

我们只需预测$P_{event}$，即响应变量的事件概率，其值始终在[0, 1]之间。逻辑回归源于逻辑变换，该变换将$(-\infty, \infty)$的连续输入映射到0到1之间的输出。

$f(x) = \frac{1}{1 + e^{-k(x-x_0)}}$

![](img/69849ce92238e837aae657650debea64_312_0.png)

同样，逻辑回归模型使用逻辑变换将一个或多个预测变量的线性组合与事件水平的概率关联起来，如下所示：

$$P_{event} = \frac{1}{1 + e^{-t}}$$

其中t是预测变量的线性组合：

$$t = a + b_1 x_1 + b_2 x_2 + ... + b_K x_K$$

变换的逆形式也表明逻辑回归是一个非线性模型：

$$G(P_{event}) = log\left(\frac{P_{event}}{1 - P_{event}}\right) = a + b_1 x_1 + b_2 x_2 + ... + b_K x_K$$

其中函数G(P_event)通常称为logit链接函数。比率P_event / (1 - P_event)也称为优势比。当使用logit链接函数时，我们假设预测变量与优势比的对数具有线性关系。逻辑回归还可以通过使用其他链接函数进行扩展，例如probit、cloglog和负cloglog。

逻辑回归模型可在回归动作集中使用。首先，必须加载该动作集。

```
In [2]: conn.loadactionset('regression')
```

现在让我们为Organics数据构建一个简单的逻辑回归，以预测消费者是否愿意购买有机食品。该数据中的响应变量称为TargetBuy。

```
In [2]: organics.logistic(
    ...:     target = 'TargetBuy',
    ...:     inputs = ['DemAge', 'Purchase_3mon',
    ...:             'Purchase_6mon']
    ...:     )
```

注：收敛准则（GCONV=1E-8）已满足。

```
Out[2]:
[ModelInfo]
Model Information
```



| RowId | Description |
|---|---|
| 0 | DATA 数据 |
| Source | ORGANICS |
| 1 | RESPONSEVAR 响应 |
| Variable | TargetBuy |
| 2 | DIST 分布 |
| 3 | LINK 链接 |
| Function | Logit |
| 4 | TECH 优化技术 带稜脊的牛顿-拉夫逊法 |

### [Nobs]
### 观测数量

| RowId | Description | Value |
|---|---|---|
| 0 | NREAD 读取的观测数量 | 1688948.0 |
| 1 | NUSED 使用的观测数量 | 1574340.0 |

### [ResponseProfile]
### 响应概况

| OrderedValue | Outcome TargetBuy | Freq | Modeled |
|---|---|---|---|
| 0 | 1 已购买 已购买 | 387600.0 | * |
| 1 | 2 否 否 | 1186740.0 | |

### [ConvergenceStatus]
### 收敛状态

| Reason | Status | MaxGrad |
|---|---|---|
| 0 | 收敛准则 (GCONV=1E-8) | 0 4.419888e-08 |

### [Dimensions]
### 维度

| RowId | Description | Value |
|---|---|---|
| 0 | NDESIGNCOLS 设计中的列数 | 4 |
| 1 | NEFFECTS 效应数量 | 4 |
| 2 | MAXEFCOLS 最大效应列数 | 1 |
| 3 | DESIGNRANK 设计秩 | 4 |
| 4 | OPTPARM 优化中的参数数量 | 4 |

### [GlobalTest]
### 检验全局零假设: BETA=0

| Test | DF | ChiSq | ProbChiSq |
|---|---|---|---|
| 似然比 | 3 | 149251.090674 | 0.0 |

### [FitStatistics]
### 拟合统计量

| RowId | Description | Value |
|---|---|---|
| 0 | M2LL -2 对数似然 | 1.608090e+06 |
| 1 | AIC AIC（越小越好） | 1.608098e+06 |
| 2 | AICC AICC（越小越好） | 1.608098e+06 |
| 3 | SBC SBC（越小越好） | 1.608147e+06 |

### [ParameterEstimates]
### 参数估计

| Effect | Parameter | ParmName | DF | Estimate | StdErr | ChiSq | ProbChiSq |
|---|---|---|---|---|---|---|---|
| Intercept | Intercept | Intercept | 1 | 1.755274 | 0.057092 | 945.232627 | 1.442299e-207 |
| DemAge | DemAge | DemAge | 1 | -0.057438 | 0.000158 | 131358.158671 | 0.000000e+00 |
| purchase_3mon | purchase_3mon | purchase_3mon | 1 | -0.000002 | 0.000055 | 0.000866 | 9.765250e-01 |
| purchase_6mon | purchase_6mon | purchase_6mon | 1 | 0.000035 | 0.000039 | 0.990883 | 3.195267e-01 |

### [Timing]

### 任务计时

| RowId | SETUP | Task | Time | RelTime |
|---|---|---|---|---|
| 0 | SETUP | 设置和解析 | 0.017694 | 0.058605 |
| 1 | LEVELIZATION | 水平化 | 0.027966 | 0.092627 |
| 2 | INITIALIZATION | 模型初始化 | 0.000611 | 0.002024 |
| 3 | SSCP | SSCP 计算 | 0.017766 | 0.058843 |
| 4 | FITTING | 模型拟合 | 0.233353 | 0.772892 |
| 5 | CLEANUP | 清理 | 0.002567 | 0.008502 |
| 6 | TOTAL | 总计 | 0.301922 | 1.000000 |

在前面的示例中，我们构建了一个逻辑回归，以使用三个连续预测器 Age、最近 3 个月购买金额和最近 6 个月购买金额来预测购买有机食品的概率（Pr(TargetBuy = Bought)）。您也可以将分类预测器添加到逻辑回归中。它们必须同时在 inputs 参数和 nominals 参数中指定。

```
In [3]: organics.logistic(
    ...:     target = 'TargetBuy',
    ...:     inputs = ['DemAge', 'Purchase_3mon',
    ...:             'Purchase_6mon', 'DemGender',
    ...:             'DemHomeowner'],
    ...:     nominals = ['DemGender', 'DemHomeowner'],
    ...:     display = {'names': ['ParameterEstimates']})
    ...: )
```

NOTE: 收敛准则 (GCONV=1E-8) 已满足。

Out[3]:

### [ParameterEstimates]
### 参数估计

| Effect | Parameter | ParmName | DF | Estimate | StdErr | ChiSq | ProbChiSq |
|---|---|---|---|---|---|---|---|
| Intercept | Intercept | Intercept | 1 | 0.353349 | 0.059586 | 35.165819 | 3.027918e-09 |
| DemAge | DemAge | DemAge | 1 | -0.056478 | 0.000162 | 120824.157416 | 0.000000e+00 |
| purchase_3mon | purchase_3mon | purchase_3mon | 1 | 0.000009 | 0.000057 | 0.024229 | 8.763032e-01 |
| purchase_6mon | purchase_6mon | purchase_6mon | 1 | 0.000037 | 0.000040 | 0.819283 | 3.653900e-01 |
| DemGender | F | DemGender_F | 1 | 1.817158 | 0.007381 | 60608.910532 | 0.000000e+00 |
| DemGender | M | DemGender_M | 1 | 0.857905 | 0.008216 | 10904.528993 | 0.000000e+00 |
| DemGender | U | DemGender_U | 0 | 0.000000 | NaN | NaN | NaN |
| DemHomeowner | No | DemHomeowner_No | 1 | 0.000320 | 0.004226 | 0.005725 | 9.396871e-01 |
| DemHomeowner | Yes | DemHomeowner_Yes | 0 | 0.000000 | NaN | NaN | NaN |

在前面的示例中，我们还使用 display 选项仅选择参数估计输出表。对于每个分类预测器，逻辑动作会为预测器的不同水平构建虚拟指示器，并将其用作线性项。例如，如果一位消费者年龄为 30 岁，过去六个月和三个月分别购买了 1,200 美元和 500 美元的商品，是男性，且目前没有拥有房屋，那么购买有机食品的预测概率为 39.65%。

$t=0.3533 - 0.056 \times 30 + 0.000008864 \times 500 + 0.000003651 \times 1200 + 0.857905 + 0.000320$

$P_{event} = \frac{1}{1+e^{-t}} = 39.65\%$

下表总结了逻辑动作返回的输出表。

| Table Name | Description |
| :--- | :--- |
| NObs | 读取和使用的观测数量。默认情况下，缺失值被排除。 |
| ResponseProfile | 响应变量的频数分布。事件水平用星号 (*) 标记。 |
| ConvergenceStatus | 参数估计的收敛状态。 |
| Dimension | 模型的维度，包括效应数量和参数数量。 |
| GlobalTest | 一种用于衡量整体模型拟合优度的似然比检验。 |
| FitStatistics | 模型的拟合统计量，例如对数似然（乘以 -2）、AIC、AICC 和 BIC。 |
| ParameterEstimates | 逻辑回归参数的估计。 |
| Timing | GLM 动作调用的子任务计时。 |

在 Python 中，您可以先定义逻辑模型，然后逐步添加选项，这样在只需更改逻辑模型中的少数几个选项时，可以重用大量代码。前面的逻辑动作代码可以重写如下：

```
In [4]: all_preds = ['DemAge', 'Purchase_3mon',
'Purchase_9mon', 'DemGender',
'DemHomeowner']
all_cats = ['DemGender', 'DemHomeowner']
```

```
model1 = organics.Logistic()
model1.nominals = all_cats
model1.target = 'TargetBuy'
model1.inputs = all_preds
model1.display.names = ['ParameterEstimates']

model1()
```

在前面的示例中，首先，我们定义一个新的逻辑模型 model1，然后逐步添加类效应列表（model1.nominals）、响应变量（model1.target）和效应列表（model1.inputs）。逻辑动作默认使用 logit 链接函数，但您始终可以使用自己的事件选择将其替换。在以下示例中，我们重用前面示例中的 model1 定义，并将链接函数更改为 PROBIT：

```
In [5]: model1.link = 'PROBIT'
model1.display.names = ['ResponseProfile',
'ParameterEstimates']
model1()
```

NOTE: 收敛准则 (GCONV=1E-8) 已满足。

Out[5]:

### [ResponseProfile]
### 响应概况

| | OrderedValue | Outcome | TargetBuy | Freq | Modeled |
|---|---|---|---|---|---|
| 0 | 1 | 已购买 | 已购买 | 387600.0 | * |
| 1 | 2 | 否 | 否 | 1186740.0 | |

### [ParameterEstimates]
### 参数估计

| Effect | Parameter | ParmName | DF | Estimate | StdErr | ChiSq | ProbChiSq |
|---|---|---|---|---|---|---|---|
| Intercept | Intercept | Intercept | 1 | 0.447991 | 0.072359 | 38.330834 | 5.971168e-10 |
| DemAge | DemAge | DemAge | 1 | -0.056478 | 0.000162 | 120823.996353 | 0.000000e+00 |
| purchase_3mon | purchase_3mon | purchase_3mon | 1 | 0.000071 | 0.000049 | 2.074100 | 1.498183e-01 |
| purchase_9mon | purchase_9mon | purchase_9mon | 1 | -0.000026 | 0.000029 | 0.811013 | 3.678210e-01 |
| DemGender | F | DemGender_F | 1 | 1.817162 | 0.007381 | 60609.158117 | 0.000000e+00 |
| DemGender | M | DemGender_M | 1 | 0.857905 | 0.008216 | 10904.528278 | 0.000000e+00 |
| DemGender | U | DemGender_U | 0 | 0.000000 | NaN | NaN | NaN |
| DemHomeowner | No | DemHomeowner_No | 1 | 0.000318 | 0.004226 | 0.005669 | 9.399814e-01 |
| DemHomeowner | Yes | DemHomeowner_Yes | 0 | 0.000000 | NaN | NaN | NaN |

迄今为止我们构建的逻辑回归模型仅训练模型，而不实际使用模型进行预测（即估计 P(event)）。您必须为逻辑动作指定一个输出表，以便对输入表中的观测进行评分。默认情况下，casout 表仅包含预测值，但您可以使用 copyvars 选项将输入表中的某些列复制到 casout 表。您可以使用 copyvars='all' 将所有列复制到 casout 表。

```
In [6]: result1 = conn.CASTable('predicted', replace=True)
```





```python
...: model.output.casout = result1
...: model.output.copyvars = 'all'
...: del model.display
...: model()
```

当创建 casout 表时，logistic 操作会生成一个额外的结果表。该表包含 casout 表的基本信息，例如名称、库以及表的维度。

[输出CasTables]

| | casLib | 名称 | 标签 | 行数 | 列数 |
|---|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | predicted | | 1688948 | 37 |

casTable

| | |
|---|---|
| 0 | CASTable('predicted', caslib='CASUSE... |

您可以打印输出表的列名，以查看添加了哪些新列。默认情况下，logistic 操作会为估计事件概率创建一个新列 _PRED_。

```python
In [7]: result1.columns
Out[7]:
Index([ '_PRED_', 'ID', 'DemAffl1', 'DemAge', 'DemGender',
'DemHomeowner', 'DemAgeGroup', 'DemCluster',
'DemReg',
'DemTVReg', 'DemFlag1', 'DemFlag2', 'DemFlag3',
'DemFlag4',
'DemFlag5', 'DemFlag6', 'DemFlag7', 'DemFlag8',
'PromClass',
'PromTime', 'TargetBuy', 'Bought_Beverages',
'Bought_Bakery',
'Bought_Canned', 'Bought_Dairy', 'Bought_Baking',
'Bought_Frozen', 'Bought_Meat', 'Bought_Fruits',
'Bought_Vegetables', 'Bought_Cleaners',
'Bought_PaperGoods',
'Bought_Others', 'purchase_3mon', 'purchase_6mon',
'purchase_9mon', 'purchase_12mon']),
dtype='object')
```

您可以使用 simple 动作集中的数据汇总操作来查看模型输出。例如，让我们比较不同 DemGender 级别下购买有机食品的平均预测概率：

```python
In [8]: result1.crosstab(row='DemGender', weight='_PRED_',
aggregators='mean')
```

输出[8]:

| | DemGender | |
|---|---|---|
| 0 | F | 0.343891 |
| 1 | M | 0.165559 |
| 2 | U | 0.076981 |

从前面的输出可以看出，女性客户更有可能购买有机食品，而未提供性别信息的客户对购买有机食品不感兴趣。这两组之间的比率（0.343891/0.076981）约为 5，这意味着女性客户购买有机食品的可能性是未提供性别信息的客户的五倍。

logistic 操作会生成额外的模型诊断输出。下表汇总了 logistic 操作可以作为输出生成的列。

| 选项 | 说明 |
|---|---|
| pred | 预测值。如果未指定任何输出统计量，则预测值默认命名为 _PRED_。 |
| resraw | 原始残差。 |
| xbeta | 线性预测值。 |
| stdxbeta | 线性预测值的标准误。 |
| lcl | 线性预测值置信区间的下限。 |
| ucl | 线性预测值置信区间的上限。 |
| lclm | 均值置信区间的下限。 |
| uclm | 均值置信区间的上限。 |

| 变量 | 说明 |
| :--- | :--- |
| h | 观测值的杠杆值。 |
| reschi | Pearson 卡方残差。 |
| stdreschi | 标准化的 Pearson 卡方残差。 |
| resdev | 偏差残差。 |
| reslik | 似然残差（似然位移）。 |
| reswork | 工作残差。 |
| difdev | 由于删除单个观测值而导致的偏差变化。 |
| difchisq | 由于删除单个观测值而导致的 Pearson 卡方统计量变化。 |
| cbar | 置信区间位移，用于衡量由于删除单个观测值而导致的全局回归估计的整体变化。 |
| alpha | 用于构建置信区间的显著性水平。 |

类似于线性回归中 glm 操作的 code 参数，SAS DATA 步代码也可用于保存 logistic 模型。您可以在 Python（使用 datastep 动作集中的 runcode 操作）或在 Base SAS 或 SAS Studio 等 SAS 语言环境中，使用 DATA 步代码对新数据集进行评分。

```python
In [9]: # example 4 score code
    ....: result = organics.logistic(
    ....:     target = 'TargetBuy',
    ....:     inputs = ['DemAge', 'Purchase_3mon',
    ....:             'Purchase_6mon'],
    ....:     code = {})
    ....: )
NOTE: Convergence criterion (GCONV=1E-8) satisfied.

In [10]: result['_code_']
```

```python
Out[10]:
Score Code

SASCode
0 /**************************************************...
1   Generated SAS Scoring Code
2   Date: 09Nov2016:13:33:15
3 ---------------------------------------------------*/
4
5 drop _badval_ _linp_ _temp_ _i_ _j_;
6   _badval_ = 0;
7   _linp_ = 0;
8   _temp_ = 0;
9   _i_ = 0;
10  _j_ = 0;
11
12 array _xrow_0_0_{4} _temporary_;
13 array _beta_0_0_{4} _temporary_ (...
14 -0.05743797902413
15 -1.6172314911858E-6
16 0.000003872414134);
17
18 if missing(purchase_3mon)
19 or missing(DemAge)
20 or missing(purchase_6mon)
21 then do;
22   _badval_ = 1;
23   goto skip_0_0;
24 end;
25
26 do _i_=1 to 4; _xrow_0_0_{_i} = ...
27
28 _xrow_0_0_[1] = 1;
29
30 _xrow_0_0_[2] = DemAge;
31

32 _xrow_0_0_[3] = purchase_3mon;
33

34 _xrow_0_0_[4] = purchase_6mon;
35

36 do _i_=1 to 4;
37 _linp_ + _xrow_0_0_{_i} * _be...
38         end;
39
40         skip_0_0:
41         label P_TargetBuy = 'Predicted: T...
42         if ( _badval_ eq 0) and not missin...
43             if (_linp_ > 0) then do;
44             P_TargetBuy = 1 / (1+exp(-_...
45             end; else do;
46             P_TargetBuy = exp(_linp_) /...
47             end; end;
48         end; else do;
49             _linp_ = .;
50             P_TargetBuy = .;
51         end;
52
```

CAS 还提供多个可与分析操作交互的有用数据集选项。例如，要构建多个 logistic 回归模型（每个分类变量级别一个模型），您可以直接对 Organics 数据集使用 groupby 选项。

```python
In [11]: organics.groupby = ['DemGender']
....: result = organics.logistic(
....:     target = 'TargetBuy',
....:     inputs = ['DemAge', 'Purchase_3mon',
....:             'Purchase_6mon'],
....:     )
```

注意：收敛准则 (GCONV=1E-8) 已满足。
注意：收敛准则 (GCONV=1E-8) 已满足。
注意：收敛准则 (GCONV=1E-8) 已满足。

针对女性客户、男性客户以及未提供性别信息的客户训练的三个 logistic 模型，会出现三条收敛消息。您可以遍历结果并生成参数估计：

```python
In [12]: for df in result:
....:     if 'ParameterEstimates' in df:
....:         print(result[df][['Effect','Parameter','Estimate']])
....:     print('')
....:
```

### 参数估计

| DemGender | 效应 | 参数 | 估计值 |
|---|---|---|---|
| F | Intercept | Intercept | 2.181055 |
| F | DemAge | DemAge | -0.057016 |
| F | purchase_3mon | purchase_3mon | 0.000023 |
| F | purchase_6mon | purchase_6mon | 0.000038 |

### 参数估计

| DemGender | 效应 | 参数 | 估计值 |
|---|---|---|---|
| M | Intercept | Intercept | 1.230455 |
| M | DemAge | DemAge | -0.056114 |
| M | purchase_3mon | purchase_3mon | -0.000091 |
| M | purchase_6mon | purchase_6mon | 0.000065 |

### 参数估计

| DemGender | 效应 | 参数 | 估计值 |
|---|---|---|---|
| U | Intercept | Intercept | 0.211336 |
| U | DemAge | DemAge | -0.052621 |
| U | purchase_3mon | purchase_3mon | 0.000139 |
| U | purchase_6mon | purchase_6mon | -0.000046 |

请注意，Python 中的 groupby 选项与 SAS 语言中用于重复分析内容分组处理的 BY 语句非常相似。但是，BY 语句要求数据集按 BY 语句中指定的变量进行排序。groupby 选项不需要预排序数据。当数据集是分布式时，groupby 选项也不会引入额外的数据混洗。

### 决策树

决策树是一种机器学习算法，它使用递归分区来对输入数据集进行分段，并在数据的每个分段内进行预测。决策树模型已广泛用于预测建模、数据分层、缺失值插补、异常值检测与描述、变量选择以及机器学习和统计建模的其他领域。在本节中，我们将重点介绍使用


用于构建预测模型的决策树。

下图展示了一个简单的决策树模型，该模型基于在城市公园收集的关于人们是否购买冰淇淋的数据。响应变量是二进制的：1 表示购买了冰淇淋的人，0 表示未购买冰淇淋的人。本示例中有三个预测变量：Sunny and Hot?、Have Extra Money? 和 Crave Ice Cream?。在本示例中，所有这些预测变量均为二进制，取值为 YES 和 NO。在本示例中，在晴热天气且有额外资金的人购买冰淇淋的概率为 80%。

![](img/69849ce92238e837aae657650debea64_327_0.png)

针对分类变量的典型决策树模型包含三个步骤：

- 1. 基于拆分准则和训练数据，尽可能深入地构建决策树。
- 2. 基于验证数据上的误差函数，修剪决策树上的某些节点。
- 3. 对每个叶子节点，使用样本频数表估计响应结果的概率。

CAS 决策树支持多种决策树拆分和修剪准则。决策树动作集包含树家族中的机器学习模型：决策树、随机森林和梯度提升。让我们先加载 decisiontree 动作集。

```
In [1]: conn.loadactionset('decisiontree')
...: conn.help(actionset='decisiontree')
NOTE: Added action set 'decisiontree'.
Out[1]:
decisionTree
```

| 名称 | 描述 |
|---|---|
| 0 dtreeTrain | 训练决策树 |
| 1 dtreeScore | 使用决策树对表进行评分 |
| 2 dtreeSplit | 拆分树节点 |
| 3 dtreePrune | 修剪决策树 |
| 4 dtreeMerge | 合并树节点 |
| 5 dtreeCode | 为决策树生成评分代码 |
| 6 forestTrain | 训练森林 |
| 7 forestScore | 使用森林对表进行评分 |
| 8 forestCode | 为森林生成评分代码 |
| 9 gbtreeTrain | 训练梯度提升树 |
| 10 gbtreeScore | 使用梯度提升树对表进行评分 |

前缀为 dtree 的动作集用于构建决策树模型。dtreeTrain 动作用于训练决策树。dtreeScore 和 dtreeCode 动作旨在使用决策树进行评分，并生成决策树模型作为输出，即 SAS DATA 步骤代码。其他前缀为 dtree 的动作用于交互式决策树修改，用户可以在其中手动拆分、修剪或合并树节点。

让我们从一个仅包含一个响应变量和一个预测变量的简单决策树模型开始。

```
In [2]: output1 = conn.CASTable('treeModel1',
replace=True)
...: tree1 = organics.DtreeTrain()
...: tree1.target = 'TargetBuy'
...: tree1.inputs = ['DemGender']
...: tree1.casout = output1
...: tree1()
...:
```

```
Out[2]:
```

```
[ModelInfo]
```

### ORGANICS 的决策树

| | 描述 | 值 |
|---|---|---|
| 0 | 树节点数 | 5.000000e+00 |
| 1 | 最大分支数 | 2.000000e+00 |
| 2 | 层级数 | 3.000000e+00 |
| 3 | 叶子数 | 3.000000e+00 |
| 4 | 分箱数 | 2.000000e+01 |
| 5 | 叶子最小大小 | 3.236840e+05 |
| 6 | 叶子最大大小 | 9.233240e+05 |
| 7 | 变量数 | 1.000000e+00 |
| 8 | 修剪置信水平 | 2.500000e-01 |
| 9 | 使用的观测数 | 1.688948e+06 |
| 10 | 错误分类率 (%) | 2.477163e+01 |

```
[OutputCasTables]
```

| | CAS 库 | 名称 | 行数 | 列数 |
|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | treeModel1 | 5 | 24 |

```
0 CASTable('treeModel1', caslib='CASUS...
```

dtree train 动作训练决策树模型并将其保存到 casout 表 treemodel1。该动作还生成一个模型信息表 (ModelInfo)，其中包含训练好的决策树模型的基本描述。请注意，ModelInfo 存储在本地 Python 客户端，仅包含关于树模型的基本信息，而 treemodel1 表是存储在 CAS 服务器上的 CAS 表。让我们查看树模型输出中包含的内容：

```
In [3]: output1.columns
Out[3]:
Index(( '_Target_', '_NumTargetLevel_', '_TargetVal1_',
'_TargetVal0_', '_TargetVal1_', '_CI0_', '_CI1_',
'_NodeID',
        '_TreeLevel_', '_NodeName_', '_Parent_',
        '_ParentName_',
        '_NodeType_', '_Gain_', '_NumObs_',
        '_TargetValue_',
        '_NumChild_', '_ChildID0_', '_ChildID1_',
        '_PBranches',
        '_PBName0_', '_PBName1_', '_PBName0_',
        '_PBName1_'],
    dtype='object')
```

决策树输出为每个节点包含一行，以总结树结构和模型拟合情况。让我们先获取一些与树结构和拆分值相关的列。

```
In [4]: output1[['_TreeLevel_', '_NodeID_', '_Parent_',
'_ParentName_',
'_NodeType_', '_PBName0_',
'_PBName1_']].sort_values(('_NodeID_')).head(2
```

Out[4]:
Selected Rows from Table TREEMODEL1

_TreeLevel_ _NodeID_ _Parent_ _ParentName_ _NodeType_ \
0 0.0 0.0 -1.0 1.0
1 1.0 1.0 0.0 DemGender 1.0
2 1.0 2.0 0.0 DemGender 3.0
3 2.0 3.0 1.0 DemGender 3.0
4 2.0 4.0 1.0 DemGender 3.0

_PBName0_ _PBName1_
0
1 M U
2 F
3 U
4 M

第一列 _TreeLevel_ 标识树节点的深度，其中深度 0 表示根节点。每个节点都有一个唯一的节点 ID (_NodeID_)，该 ID 基于节点在决策树中插入的顺序。默认情况下，CAS 决策树模型将一个节点拆分为两个分支，这解释了为什么这两个节点共享相同的父节点 (_Parent_)。

_ParentName_ 列指示选择哪个预测变量来拆分其父节点，前缀为 _PBName_ 的列指定拆分规则，说明如何从父节点拆分该节点。例如，第二行和第三行说明决策树的第一次拆分将 DemGender = M/U 的观测值和 DemGender = F 的观测值拆分为 _NodeID_ 为 1 和 2 的两个节点。此表中的 _NodeType_ 列指示节点是内部节点还是终端节点（叶子）。

下图根据先前获取的输出重建了决策树结构：

![](img/69849ce92238e837aae657650debea64_331_0.png)

接下来让我们查看目标变量的分布和拆分的度量。

```
In [5]: output1[['_TreeLevel_', '_NodeID_', '_Parent_',
' _CI1_', ' _TargetVal0_', '_TargetVal1_', '_CI0_',
' _CI1_',
' _Gain',
' _NumObs_']].sort_values('_NodeID_').head(20)
Out[5]:
Selected Rows from Table TREEMODEL1
_TreeLevel_ _NodeID_ _Parent_ _TargetVal0_
_TargetVal_ \
0       0.0     0.0     -1.0    No      Bought
1       1.0     1.0     0.0     No      Bought
2       1.0     2.0     0.0     No      Bought
3       2.0     3.0     1.0     No      Bought
4       2.0     4.0     1.0     No      Bought
```

```
_CI0_   _CI1_   _Gain_  _NumObs_
0 0.752284 0.247716 0.047713 1688948.0
1 0.870955 0.129045 0.012886 765624.0
2 0.653881 0.346119 0.000000 923324.0
3 0.921578 0.078422 0.000000 323684.0
4 0.833878 0.166122 0.000000 441940.0
```

第一行返回响应变量的总体频数分布。在此示例中，购买有机食品的总体样本百分比为 24.77%。然后，决策树算法评估将整个数据切分为两个部分的所有可能方式。由于我们只有一个具有三个级别的预测变量，因此只有三种方法可以将数据切分为两个部分：

- Gender = F 与 Gender = M, U 相比
- Gender = M 与 Gender = F, U 相比
- Gender = U 与 Gender = F, M 相比

dtree train 动作评估所有这三种可能的拆分，并根据某个准则选择最佳拆分。dtree train 使用的默认准则是信息增益，即父节点的熵与子节点熵的加权平均值之间的差异。换句话说，信息增益试图找到一种拆分，以最大化父节点和子节点之间目标分布的差异。dtree train 选择的最佳拆分是 Gender = F 与 Gender = M, U 相比，信息增益为 0.0477。节点 0 的两个子节点中购买有机食品的样本百分比分别为 12.90% 和 34.61%。

树模型继续评估两个部分上的拆分，并确定它们是否可以进一步拆分。对更多拆分的持续评估正是决策树也被称为递归分区的原因。树结构使用递归分区构建，直到满足以下某个标准为止：


- 当前分区已无法再拆分。
- 已达到最小叶子大小。
- 已达到树的最大深度。

下图显示了我们构建的最终决策树模型：

![](img/69849ce92238e837aae657650debea64_333_0.png)

下表列出了训练决策树模型的一些重要参数：

| 参数 | 描述 | 默认值 |
|---|---|---|
| maxbranch | 指定树中每个级别允许的子节点（分支）的最大数量。 | 2 |
| maxlevel | 指定树级别的最大数量。 | 6 |
| leafsize | 指定每个节点上的最小观测值数量。 | 1 |
| prune = True | 指定是否对分类树使用 C4.5 剪枝方法，或对回归树使用最小成本复杂度剪枝。 | False |

dtree train 操作支持以下用于评估决策树生长过程中的分割的准则：

| 参数 | 描述 |
|---|---|
| crit = chaid | CHAID（卡方自动交互检测器）技术 |
| crit = chisquare | 卡方检验 |
| crit = gain | 信息增益 |
| crit = gainratio | 信息增益比 |
| crit = gini | 每个叶子的 Gini 统计量 |

构建决策树模型通常在树生长后包含一个剪枝步骤。您必须启用 prune 选项，以请求 dtree train 在树生长后包含一个额外的剪枝步骤。

```
In [6]: tree1.prune = True
...: tree1()
Out[6]:
[ModelInfo]
```

### ORGANICS 的决策树

| | 描述 | 值 |
|---|---|---|
| 0 | 树节点数 | 3.000000e+00 |
| 1 | 最大分支数 | 2.000000e+00 |
| 2 | 层数 | 2.000000e+00 |
| 3 | 叶子数 | 2.000000e+00 |
| 4 | 箱数 | 2.000000e+01 |
| 5 | 最小叶子大小 | 7.656240e+05 |
| 6 | 最大叶子大小 | 9.233240e+05 |
| 7 | 变量数 | 1.000000e+00 |
| 8 | 剪枝置信水平 | 1.500000e-01 |
| 9 | 使用的观测值数量 | 1.688948e+06 |
| 10 | 错误分类率 (%) | 2.477163e+01 |

```
[OutputCasTables]
```

| | CAS 库 | 名称 | 行数 | 列数 |
|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | treeModel1 | 3 | 24 |

```
casTable
0 CASTable('treeModel1', caslib='CASUS...
```

```
In [7]: output1[['_TreeLevel_', '_NodeID_', '_Parent_',
'_ParentName_',
'_NodeType_', '_PBName0_',
'_PBName1_']].sort_values('_NodeID_').head(2)
```

```
Out[7]:
来自表 TREEMODEL1 的选定行
```

| _TreeLevel_ | _NodeID_ | _Parent_ | _ParentName_ | _NodeType_ | |
|---|---|---|---|---|---|
| 0 | 0.0 | 0.0 | -1.0 | | 1.0 |
| 1 | 1.0 | 1.0 | 0.0 | DemGender | 3.0 |
| 2 | 1.0 | 2.0 | 0.0 | DemGender | 3.0 |

| | _PBName0_ | _PBName1_ |
|---|---|---|
| 0 | | |
| 1 | M | U |
| 2 | F | |

与 In[2] 中的代码相比，节点 3 和节点 4 根据剪枝准则被剪回。默认剪枝准则是一种修改后的 C4.5 方法，它基于训练数据的分类错误率来估计验证数据的错误率。剪枝准则不是由 dtree train 操作生成的。但是，您可以使用未剪枝的树模型生成的信息增益输出，以了解为什么此分割不显著（信息增益为 0.0129），与第一个分割（信息增益为 0.0477）相比。

当使用决策树对新数据（验证数据）进行评分时，剪枝决策树用于避免模型过拟合。C4.5 方法不需要验证数据即可剪枝。如果您确实有保留数据，可以使用 dtreeprune 操作来剪枝给定的树模型。

```
data2 = conn.CASTable('your_validation_data')
output2 = conn.CASTable('pruned_tree')
data2.dtreeprune(model=output1, casout=output2)
```

接下来，让我们向决策树模型添加更多变量。

```
In [8]: varlist = ['DemGender', 'DemHomeowner',
'DemAgeGroup', 'DemCluster', 'DemReg',
'DemTVReg', 'DemFlag1', 'DemFlag2',
'DemFlag3', 'DemFlag4', 'DemFlag5',
'DemFlag6', 'DemFlag7', 'DemFlag8',
'PromClass']
...
...: output2 = conn.CASTable('treeModel2',
replace=True)
...
...: tree2 = organics.dtreetrain
...: tree2.target = 'TargetBuy'
...: tree2.inputs = varlist
...: tree2.casout = output2
...: tree2()
Out[8]:
[ModelInfo]
```

### ORGANICS 的决策树

| | 描述 | 值 |
|---|---|---|
| 0 | 树节点数 | 4.300000e+01 |
| 1 | 最大分支数 | 2.000000e+00 |
| 2 | 层数 | 6.000000e+00 |
| 3 | 叶子数 | 2.200000e+01 |
| 4 | 箱数 | 2.000000e+01 |
| 5 | 最小叶子大小 | 7.600000e+01 |
| 6 | 最大叶子大小 | 5.972840e+05 |
| 7 | 变量数 | 1.500000e+01 |
| 8 | 剪枝置信水平 | 2.500000e-01 |
| 9 | 使用的观测值数量 | 1.688948e+06 |
| 10 | 错误分类率 (%) | 2.389866e+01 |

### [输出 Cas 表]

| | CAS 库 | 名称 | 行数 | 列数 |
|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | treeModel2 | 43 | 130 |

```
0 CASTable('treeModel2', caslib='CASUS...
```

前面示例中的 ModelInfo 输出表明已生长出一棵更大的决策树。新树有 43 个节点，其中 22 个是终端节点（叶子）。该树有 6 层，最小的叶子有 76 个观测值。对于具有 170 万个观测值的数据，有时，我们可能对只有 76 个观测值的数据子集不感兴趣。您可以通过 leafsize 参数实际控制子集大小。您可以将 leafsize 设置为 1000，以生长一棵更小的树，如下所示：

```
In [9]: organics.dtree.train(
    ....: target = 'TargetBuy',
    ....: inputs = varlist,
    ....: casout = output2,
    ....: leafSize = 1000,
    ....: maxLevel = 4,
    ....: )
```

```
Out[9]:
[ModelInfo]
```

### ORGANICS 的决策树

| | 描述 | 值 |
|---|---|---|
| 0 | 树节点数 | 1.500000e+01 |
| 1 | 最大分支数 | 2.000000e+00 |
| 2 | 层数 | 4.000000e+00 |
| 3 | 叶子数 | 8.000000e+00 |
| 4 | 箱数 | 2.000000e+01 |
| 5 | 最小叶子大小 | 1.216000e+03 |
| 6 | 最大叶子大小 | 8.891240e+05 |
| 7 | 变量数 | 1.500000e+01 |
| 8 | 剪枝置信水平 | 2.500000e-01 |
| 9 | 使用的观测值数量 | 1.688948e+06 |
| 10 | 错误分类率 (%) | 2.393466e+01 |

### [输出 Cas 表]

| CAS 库 | 名称 | 行数 | 列数 |
|---|---|---|---|
| 0 | CASUSERHDFS(username) | treeModel2 | 15 | 130 |

```
casTable
0 CASTable('treeModel2', caslib='CASUS...
```

在前面的示例中，新决策树仅生成了 15 个节点，其中 8 个是叶子。使用此树模型对新观测值进行评分非常简单。您首先识别包含该观测值的叶子节点，并使用该节点的样本事件概率作为该观测值的估计事件概率。CAS decisiontree 动作集还提供 dtreescore 动作供您对数据集进行评分。

```
In [10]:
organics.dtreescore(modelTable=conn.CASTable('treeModel2'))
Out[10]:
[ScoreInfo]
Descr Value
0 Number of Observations Read 1688948
1 Number of Observations Used 1688948
2 Misclassification Error (%) 23.934662287
```

dtreescore 中的 model 选项指向我们在 CAS 服务器上训练并存储的树模型，并使用该模型对 ORGANICS CAS 表进行评分。本示例中的 dtreescore 动作并未实际将预测保存到新的 CAS 表。您必须使用 casout 选项来保存预测。

```
In [11]: output3 = conn.CASTable('predicted',
replace=True)
...: organics.dtreescore(modelTable=output2,
casout=output3)
...: output3.columns
Out[11]: Index(['DT_PredName', 'DT_PredP',
'DT_PredLevel', 'LeafID', 'MissIt', '_NumNodes_',
'_NodeList0_', '_NodeList1_', '_NodeList2_',
'_NodeList3_'], dtype='object')




```
In [12]: output3.head(10)
Out[12]:
Selected Rows from Table PREDICTED
```

| | _DT_PredName_ | _DT_PredP_ | _DT_PredLevel_ | _LeafID_ | _MissIt_ |
|---|---|---|---|---|---|
| 0 | No | 0.840345 | 0.0 | 8.0 | 1 |
| 1 | No | 0.667749 | 0.0 | 9.0 | 1 |
| 2 | No | 0.840345 | 0.0 | 8.0 | 1 |
| 3 | No | 0.667749 | 0.0 | 9.0 | 1 |
| 4 | No | 0.667749 | 0.0 | 9.0 | 1 |
| 5 | No | 0.559701 | 0.0 | 11.0 | 1 |
| 6 | No | 0.667749 | 0.0 | 9.0 | 1 |
| 7 | No | 0.840345 | 0.0 | 8.0 | 1 |
| 8 | No | 0.667749 | 0.0 | 9.0 | 1 |
| 9 | No | 0.923686 | 0.0 | 7.0 | 1 |

| | _NumNodes_ | _NodeList0_ | _NodeList1_ | _NodeList2_ | _NodeList3_ |
|---|---|---|---|---|---|
| 0 | 4.0 | 0.0 | 1.0 | 3.0 | |
| 1 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 2 | 4.0 | 0.0 | 1.0 | 3.0 | |
| 3 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 4 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 5 | 4.0 | 0.0 | 2.0 | 5.0 | |
| 6 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 7 | 4.0 | 0.0 | 1.0 | 3.0 | |
| 8 | 4.0 | 0.0 | 1.0 | 4.0 | |
| 9 | 4.0 | 0.0 | 1.0 | 3.0 | |

下表总结了 dtreescore 操作生成的输出列。

| 输出列 | 描述 |
|---|---|
| _DT_PredName_ | 预测值，即观测值所分配到的叶子中出现频率最高的级别。 |
| _DT_PredP_ | 预测概率，即观测值所分配到的叶子中预测值的样本频率。 |
| `_DT_PredLevel_` | 预测值的索引。如果响应变量有 $k$ 个级别，则该列取值为 0, 1, .., $k-1$ |
| `_LeafID_` | 观测值所分配到的叶子的节点 ID。 |
| `_MissIt_` | 错误分类指示器。 |
| `_NumNodes__NodeListK_` | `_NumNodes_` 指示叶子的深度。`_NodeListK_` 变量列表存储从根节点到当前叶子的路径。 |

### 梯度提升、随机森林和神经网络

decisiontree 操作集还包含用于构建梯度提升和随机森林模型的操作。与决策树不同，梯度提升和随机森林是基于树集成的机器学习技术，用于生成预测。梯度提升模型通常基于一组弱预测模型（小型决策树甚至树桩）。相比之下，随机森林通常基于子样本数据上的一组完全生长的树（深层树）。另一个主要区别是，梯度提升按顺序生长决策树，而随机森林并行生长决策树。有关树模型的更多详细信息，请参阅章末的 [1] 和 [2]。

梯度提升和随机森林模型均可通过 decisiontree 操作集中的三个不同操作获得，这些操作涵盖了机器学习流程的基本步骤：模型训练、评分和交付（评分代码生成）。

```
In [1]: conn.help(actionset='decisiontree')
NOTE: Added action set 'decisiontree'.
Out[1]:
decisionTree
```

| 名称 | 描述 |
|---|---|
| 0 dtreeTrain | 训练决策树 |
| 1 dtreeScore | 使用决策树对表进行评分 |
| 2 dtreeSplit | 拆分树节点 |
| 3 dtreePrune | 剪枝决策树 |
| 4 dtreeMerge | 合并树节点 |
| 5 dtreeCode | 为决策树生成评分代码 |
| 6 forestTrain | 训练森林 |
| 7 forestScore | 使用森林对表进行评分 |
| 8 forestCode | 为森林生成评分代码 |
| 9 gbtreeTrain | 训练梯度提升树 |
| 10 gbtreeScore | 使用梯度提升树对表进行评分 |
| 11 gbtreecode | 为梯度提升树生成评分代码 |

让我们先使用 Organics 数据集训练一个简单的随机森林模型，以预测购买有机食品的概率。

```
In [2]: varlist = ['DemGender', 'DemHomeowner',
'DemAgeGroup',
'DemCluster', 'DemReg', 'DemTVReg',
'DemFlag1',
'DemFlag2', 'DemFlag3', 'DemFlag4',
'DemFlag5',
'DemFlag6', 'DemFlag7', 'DemFlag8',
'PromClass']
...:
...: output = conn.CASTable('forest1', replace=True)
...:
...: forest1 = organics.Foresttrain()
...: forest1.target = 'TargetBuy'
...: forest1.inputs = varlist
...: forest1.casout = output
...: forest1()
```

Out[2]:
[模型信息]
ORGANICS 的森林

| | 描述 | 值 |
|---|---|---|
| 0 | 树的数量 | 50.000000 |
| 1 | 选定变量数量 (M) | 4.000000 |
| 2 | 随机数种子 | 0.000000 |
| 3 | 自助采样百分比 (%) | 63.212056 |
| 4 | 箱数 | 20.000000 |
| 5 | 变量数量 | 15.000000 |
| 6 | 剪枝置信水平 | 0.250000 |
| 7 | 树节点最大数量 | 57.000000 |
| 8 | 树节点最小数量 | 19.000000 |
| 9 | 分支最大数量 | 2.000000 |
| 10 | 分支最小数量 | 2.000000 |
| 11 | 层级最大数量 | 6.000000 |
| 12 | 层级最小数量 | 6.000000 |
| 13 | 叶子最大数量 | 29.000000 |
| 14 | 叶子最小数量 | 10.000000 |
| 15 | 叶子最大大小 | 927422.000000 |
| 16 | 叶子最小大小 | 10.000000 |
| 17 | 袋外 MCR (%) | NaN |

[输出 CAS 表]

| CAS 库 | 名称 | 行数 | 列数 |
|---|---|---|---|
| CASUSERHDFS(username) | forest1 | 2280 | 132 |

```
casTable
0 CASTable('forest1', caslib='CASUSERH...
```

foresttrain 操作向客户端返回两个结果表：ModelInfo 和 OutputCasTables。第一个表包含定义森林的参数、定义每棵单独树的参数，以及树统计信息，例如分支和层级的最小值和最大值。森林模型是一组同质树的集成，每棵树在数据的不同子集上生长（通常来自自助采样）。因此，即使您定义的树参数相同，树的大小和深度也可能彼此不同。森林的理念是在每个子样本上生长一棵深树，以便为本地数据生成“完美”预测（低偏差但高方差），然后使用集成技术来降低总体方差。

下表列出了定义随机森林模型的一些关键参数。foresttrain 操作还允许您配置单个树，其参数与 dtree train 操作中的参数相同。通常，您必须为每个自助样本生长深树，而且通常不需要剪枝。

| 参数 | 描述 |
|---|---|
| ntree | 森林集成中的树的数量，默认值为 50。 |
| m | 用于拆分节点时考虑的输入变量数量。这些变量从输入变量中随机选择。默认情况下，forest 使用所用输入变量数量的平方根，向上取整到最近的整数。 |
| vote='majority' | 使用多数投票将单个树收集到集成中。这是分类模型的默认集成。 |
| vote='prob' | 使用预测概率或值的平均值将单个树收集到集成中。 |
| seed | 用于随机数生成器自助采样的种子。 |
| bootstrap | 指定用于自助采样的数据比例。默认值为 0.63212055882。 |
| oob | 布尔值，用于控制在构建森林时是否计算袋外错误。 |

随机森林模型也常用于变量选择，这通常由训练森林模型时预测器的变量重要性决定。预测器对目标变量的重要性是衡量其对所有单个树的总体贡献的指标。在 foresttrain 操作中，此贡献定义为使用该预测器的所有拆分的基尼不纯度降低总量。

```
In [3]: forest1.varimp = True
    ....: result = forest1()
    ....: result['DTreeVarImpInfo']
    ...:
Out[3]:
Forest for ORGANICS
```

| | 变量 | 重要性 | 标准差 |
|---|---|---|---|
| 0 | DemGender | 16191.631365 | 7820.237986 |
| 1 | DemAgeGroup | 7006.819480 | 2827.738946 |
| 2 | PromClass | 2235.407366 | 1199.868546 |
| 3 | DemTVReg | 288.048039 | 68.934845 |
| 4 | DemFlag2 | 249.873589 | 253.060732 |
| 5 | DemFlag6 | 226.131347 | 309.079859 |
| 6 | DemCluster | 222.589229 | 70.478049 |
| 7 | DemFlag1 | 162.256557 | 177.508653 |
| 8 | DemReg | 114.090856 | 50.533349 |
| 9 | DemFlag7 | 40.931939 | 35.704581 |
| 10 | DemFlag5 | 8.986376 | 23.494624 |
| 11 | DemFlag4 | 8.583654 | 17.210787 |
| 12 | DemFlag8 | 6.291225 | 12.721568 |
| 13 | DemFlag3 | 5.888663 | 23.692049 |
| 14 | DemHomeowner | 0.446454 | 0.812748 |

foresttrain 操作还生成一个 OutputCasTables 结果表，其中包含存储实际森林模型的 CAS 表的名称。该 CAS 表存储在 CAS 服务器上，描述了所有单个树。此 CAS 表的每一行都包含单个树中单个节点的信息。当树的数量很多时，此表可能很大，因此存储在 CAS 服务器上而不是返回到客户端。在前面的示例中，森林模型包含 50 棵树和 2278 个节点，总共返回到客户端。

```
In [4]: result['OutputCasTables']
Out[4]:
   casLib       Name Rows Columns \
0 CASUSERHDFS(username) forest1 2278   132

   casTable

0 CASTable('forest1', caslib='CASUSERH...

   casLib       Name Rows Columns \
0 CASUSERHDFS(username) forest1 2278   132
```

要使用森林模型对训练数据或保留数据进行评分，可以使用 forestscore 操作。

```
scored_data = conn.CASTable('scored_output', replace=True)
organics.forestscore(modelTable=conn.CASTable('forest1'),
```


casout=scored_data)

与随机森林模型不同，梯度提升按顺序生长树，其中每棵树都基于前一棵树的残差生长。以下示例展示了如何使用与森林模型相同的目标和预测器来构建梯度提升模型。

```
In [5]: varlist = ['DemGender', 'DemHomeowner',
'DemAgeGroup', 'DemCluster',
'DemReg', 'DemTVReg', 'DemFlag1',
'DemFlag2', 'DemFlag3',
'DemFlag4', 'DemFlag5', 'DemFlag6',
'DemFlag7', 'DemFlag8',
'PromClass']

...:
...: output = conn.CASTable('gbtree1', replace=True)
...:
...: gbtree1 = organics.Gbtreetrain()
...: gbtree1.target = 'TargetBuy'
...: gbtree1.inputs = varlist
...: gbtree1.casout = output
...: gbtree1()
...:
...:
Out[5]:
[ModelInfo]
```

### ORGANICS 的梯度提升树

| | 描述 | 值 |
|---|---|---|
| 0 | 树的数量 | 50.0 |
| 1 | 分布 | 2.0 |
| 2 | 学习率 | 0.1 |
| 3 | 子采样率 | 0.5 |
| 4 | 选定变量数量 (M) | 15.0 |
| 5 | 箱数 | 20.0 |
| 6 | 变量数量 | 15.0 |
| 7 | 树节点最大数量 | 63.0 |
| 8 | 树节点最小数量 | 61.0 |
| 9 | 分支最大数量 | 2.0 |
| 10 | 分支最小数量 | 2.0 |
| 11 | 层数最大数量 | 6.0 |
| 12 | 层数最小数量 | 6.0 |
| 13 | 叶子最大数量 | 32.0 |
| 14 | 叶子最小数量 | 31.0 |
| 15 | 叶子最大大小 | 512468.0 |
| 16 | 叶子最小大小 | 33.0 |
| 17 | 随机数种子 | 0.0 |

### [输出CAS表]

| | CAS库 | 名称 | 行数 | 列数 |
|---|---|---|---|---|
| 0 | CASUSERHDFS(username) | gbtree1 | 3146 | 119 |

```
casTable
0 CASTable('gbtree1', caslib='CASUSERH...
```

以下表格列出了在梯度提升模型中生长一系列树的关键参数。gbtreetrain 操作还允许您配置单个树。这些参数与 dtreetrain 操作中的参数相同。

| 参数 | 描述 |
|---|---|
| ntree | 梯度提升模型中的树的数量。默认值为 50。 |
| m | 用于节点分割的输入变量数量。变量从输入变量中随机选择。默认情况下，使用所有输入变量。 |
| seed | 用于采样的随机数生成器的种子。 |
| subsamplerate | 用于构建每棵树的子样本数据的比例。默认值为 0.5。 |
| distribution | 要构建的梯度提升树的类型。值 0 用于回归树，值 1 用于二分类树。 |
| lasso | 预测上的 L1 范数正则化。默认值为 0 |
| ridge | 预测上的 L2 范数正则化。默认值为 0 |

要使用梯度提升模型对训练数据或保留数据进行评分，可以使用 gbtreescore 操作。

```
scored_data = conn.CASTable('scored_output', replace=True)
organics.gbtreescore(modelTable=conn.CASTable('gbtree1'),
casout=scored_data)
```

神经网络是机器学习模型，它将隐藏特征（神经元）作为预测器线性组合的非线性函数来推导，然后将目标变量建模为隐藏特征的非线性函数。此类非线性转换在神经网络中通常称为激活函数。以下图示说明了三个预测器与一个取 0 和 1 级别的二元目标之间的简单神经网络。在此例中，有四个隐藏特征。每个特征都是三个预测器线性组合的非线性函数。target = 1 和 target = 0 的概率被建模为隐藏特征的非线性函数。在神经网络中，此类隐藏特征称为神经元，通常会有多个隐藏神经元层。

![](img/69849ce92238e837aae657650debea64_347_0.png)

相关神经网络操作可在 neuralnet 操作集中使用。让我们加载该操作集，并继续使用 Organics 数据集来构建一个简单的神经网络。

```
In [6]: conn.loadactionset('neuralnet')
    ...: conn.help(actionset='neuralnet')
    ...:
NOTE: Added action set 'neuralNet'.
NOTE: Information for action set 'neuralNet':
NOTE: neuralNet
NOTE: annTrain - Train an artificial neural network
NOTE: annScore - Score a table using an artificial neural
network model
NOTE: annCode - Generate DATA step scoring code from an
artificial neural network model
```

```
In [7]: neural1 = organics.Anntrain()
    ...: neural1.target = 'TargetBuy'
    ...: neural1.inputs = ['DemAge','DemAffl','DemGender']
    ...: neural1.casout = output
    ...: neural1.hiddens = [4,2]
    ...: neural1.maxIter = 500
    ...: result = neural1()
    ...: list(result.keys())
```

```
Out[7]: ['OptIterHistory', 'ConvergenceStatus',
'ModelInfo', 'OutputCasTables']
```

在此例中，我们构建了一个具有两个层的神经网络。第一层有四个隐藏神经元，第二层有两个隐藏神经元。训练神经网络的最大迭代次数设置为 500。模型的迭代历史和收敛状态分别在 OptIterHistory 和 ConvergenceStatus 结果表中报告。ModelInfo 结果表包含有关神经网络模型的基本信息：

```
In [8]: result['ModelInfo']
Out[8]:
Neural Net Model Info for ORGANICS
```

| | 描述 | 值 |
|---|---|---|
| 0 | 模型 | 神经网络 |
| 1 | 使用的观测数量 | 1498264 |
| 2 | 读取的观测数量 | 1688948 |
| 3 | 目标/响应变量 | TargetBuy |
| 4 | 节点数量 | 13 |
| 5 | 输入节点数量 | 5 |
| 6 | 输出节点数量 | 2 |
| 7 | 隐藏节点数量 | 6 |
| 8 | 隐藏层数量 | 2 |
| 9 | 权重参数数量 | 30 |
| 10 | 偏置参数数量 | 8 |
| 11 | 架构 | MLP |
| 12 | 神经网络数量 | 1 |
| 13 | 目标值 | 1.7011968247 |

anntrain 操作的默认误差函数用于连续目标为 NORMAL，用于分类目标为 ENTROPY。anntrain 操作还提供用于自定义神经网络的参数，例如误差函数、激活函数和目标激活函数。anntrain 操作的一些关键参数在以下表格中列出：

| 参数 | 描述 |
|---|---|
| arch | 指定网络的架构。arch = ‘MLP’：标准多层感知网络。arch = ’GLIM’：没有隐藏层的神经网络。arch = ‘DIRECT’：从输入节点到目标节点具有额外直接链接的 MLP 网络。 |
| errorfunc | 指定训练神经网络的误差函数。ENTROPY 适用于分类目标。GAMMA、NORMAL 和 POISSON 适用于连续目标。 |
| targetact | 指定将最后一层隐藏神经元与目标节点相连的目标激活函数。LOGISTIC 和 SOFTMAX（默认）适用于分类目标。EXP、IDENTITY、SIN 和 TANH（默认）适用于连续目标。 |
| act | 指定将输入节点与第一层隐藏神经元相连，或将一层神经元与下一层神经元相连的激活函数。可用的激活函数包括 EXP、IDENTITY、LOGISTIC、RECTIFIER、SIN、SOFTPLUS 和 TAN。 |
| targetcomb | 指定在目标激活函数中组合神经元的方式。线性组合（LINEAR）是默认值。其他组合包括加法（ADD）和径向（RADIAL）。 |
| comb | 指定在激活函数中组合神经元或作为输入读取的方式。线性组合（LINEAR）是默认值。其他组合包括加法（ADD）和径向（RADIAL）。 |
| ntries | 权重参数随机初始值的尝试次数。 |
| includebias | 指示是否在组合函数中包含截距项（通常称为偏置）。如果使用加法组合，则忽略此参数。加法组合是组合（comb）和目标组合（targetComb）。 |

与 CAS 中的树模型类似，服务器上的 CAS 表可用于存储神经网络模型。在构建大型神经网络时，这非常方便，因为它避免了 Python 客户端与 CAS 服务器之间的 I/O 流量。要对使用 CAS 表且包含神经网络模型的数据集进行评分，可以使用 annscore 操作。

```
In [9]: organics.annscore(modelTable=output)
...
Out[9]:
[ScoreInfo]
```

| | 描述 | 值 |
|---|---|---|
| 0 | 读取的观测数量 | 1688948 |
| 1 | 使用的观测数量 | 1498264 |
| 2 | 错误分类率 (%) | 18.448818099 |

### 结论

在本章中，我们介绍了可在 CAS 服务器上用于建模分类变量的多种分析模型。这包括


回归动作集中的逻辑回归，决策树动作集中的树家族（决策树、随机森林、梯度提升），以及神经网络动作集中的简单神经网络。有关模型的更多信息，请参阅以下参考文献。

- [1] Friedman, Jerome, Trevor Hastie, and Robert Tibshirani. 2001. *统计学习基础*. 第 1 卷. Springer, Berlin: Springer Series in Statistics.
- [2] Breiman, Leo. 2001. "随机森林." In *机器学习* 45.1:5-32.

## 第 10 章：高级主题

- 二进制与 REST 接口
  - 二进制接口
  - REST 接口
  - 各接口的优缺点
- 结果处理工作流
  - 简便方法
  - 使用响应和结果回调函数
  - 同时处理多个会话的响应
- 连接到现有会话
- 安全通信
- 结论

使用 SWAT 与 CAS 交互时，有些主题并非必需，但理解它们可以帮助您应对可能遇到的情况。我们将探讨 CAS 使用的不同网络接口、处理 CAS 动作响应的不同方式以及其他杂项主题。

### 二进制与 REST 接口

如前几章所述，支持两种接口：二进制和 REST。二进制接口是一种专有协议，仅在有限数量的平台上受支持。这种通信需要在受支持的平台上随 SWAT 安装程序捆绑的 C 扩展。REST 接口允许 SWAT 使用标准 HTTP 或 HTTPS 协议与 CAS 服务器通信。使用 REST 接口时，SWAT 客户端仅依赖纯 Python 代码，因此可以在任何可以运行 Python 和 Pandas 的平台上使用。

我们将在以下各节中详细讨论每种接口。

#### 二进制接口

下图显示了通过二进制接口进行的通信。

![](img/69849ce92238e837aae657650debea64_353_0.png)

在此过程中，来自 Python 代码的 CAS 动作调用将转换为二进制参数结构，并使用专有协议传输到 CAS。在服务器端，参数结构被解包并执行动作。动作完成后，结果以二进制打包形式返回到客户端。客户端随后将二进制响应转换回 Python 对象。

这种通信形式非常快速且高效，但客户端运行它需要 Python C 扩展和来自 SAS（SAS TK 框架）的支持库。由于该协议的性能优势，如果您的平台可用，建议使用它。当您连接到 CAS 时，SWAT 客户端将尝试检测您正在连接的端口类型。默认值为二进制，但您也可以使用 CAS 对象的 protocol 参数显式指定协议。

```
In [1]: binconn = swat.CAS(cashost, casport,
protocol='cas')
```

#### REST 接口

下图显示了使用 REST 接口与 CAS 通信的过程。

![](img/69849ce92238e837aae657650debea64_354_0.png)

在此过程中，来自 Python 的 CAS 动作参数将转换为 JSON（JavaScript 对象表示法）。JSON 参数使用 HTTP 或 HTTPS 协议发送到 CAS。在服务器端，JSON 被转换为 CAS 动作所需的二进制形式并执行动作。然后，以二进制形式的结果将转换为 JSON 形式并发送回客户端。客户端随后必须将 JSON 转换为 Python 对象，以在 CASResults 对象中返回。

如您所见，使用 REST 接口的开销更大。但是，它也有使用纯 Python 代码的好处，因此比使用二进制接口更具可移植性。

要在建立连接时显式指定 REST 接口，请将 protocol 选项设置为 'http' 或 'https'（取决于服务器配置使用的协议）。

```
In [2]: restconn = swat.CAS(cashost, casrestport,
protocol='http')
```

#### 各接口的优缺点

我们将总结每种接口的优缺点，以便您更容易决定哪种最适合您的情况。

##### 二进制 (CAS) 接口

###### 优点

- 快速高效；数据转换较少
- 支持更多身份验证方法
- 支持使用数据消息处理程序的自定义数据加载器
- 所需的 SAS TK 系统还包括对 SAS 数据格式的支持

###### 缺点

- 并非在所有平台上都受支持
- 下载大小大得多

##### REST 接口

###### 优点

- 使用标准 HTTP / HTTPS 协议
- 使用纯 Python 代码，因此可以在任何可用 Python 和 Pandas 的地方运行
- 下载大小更小

###### 缺点

- 由于与二进制格式之间的转换，开销更大
- 通信效率较低
- 不支持数据消息处理程序

### 结果处理工作流

在本书中，我们一直使用 CAS 连接对象和 CASTable 对象上的方法来调用动作。这种调用动作的方式最简单，但也有一些局限性。它只有在所有服务器响应都返回后才会返回动作的结果。如果您希望在响应从服务器返回时即时处理它们，可能需要尝试此处描述的其他工作流之一。

#### 简便方法

我们要讨论的第一个工作流是最简单的一种；这是迄今为止本书中一直使用的方法。下图显示了所使用的过程。

![](img/69849ce92238e837aae657650debea64_356_0.png)

在此过程中，CAS 动作在 CAS 连接对象或 CASTable 对象上被调用。服务器执行动作并将多个响应返回到客户端。每个响应包含一个或多个键 / 值对的结果。SWAT 客户端处理来自服务器的每个响应，并将它们全部合并为单个 CASResults 对象。一旦收到所有响应，合并后的结果将被返回。

虽然这种方法非常简单方便，但如果您有一个返回大量响应的动作，或者有一个长时间运行的动作且希望在响应从服务器返回时即时处理它们，则它可能不是最佳选择。接下来两节中的结果处理方法可能更适合那些情况。

#### 使用响应和结果回调函数

处理来自 CAS 响应的下一种方法允许您在响应从服务器返回时即时处理每个响应，而不是等到动作完成。下图显示了如何处理此工作流。

![](img/69849ce92238e837aae657650debea64_356_1.png)

在此工作流中，您仍然使用 CAS 或 CASTable 对象上的 CAS 动作方法来执行动作。但是，在此情况下，您提供包含可调用对象（通常是函数）的 responsefunc 或 resultfunc 参数。

当指定 responsefunc 参数时，给定函数会针对来自服务器的每个响应被调用。传递给函数的参数是 CASResponse 对象、CAS 连接对象和用户指定的数据结构（用于在响应之间保持状态）。

当指定 resultfunc 参数时，给定函数会针对每个响应中的每个键 / 值对被调用。传递给函数的参数是结果键、结果值、CASResponse 对象、CAS 连接对象和用户指定的数据结构。

响应回调和结果回调都有一个用户指定的数据对象，可用于在调用之间存储状态。这通常是一个在 Python 中按引用传递的对象，例如列表或字典。如果使用用户指定的对象，它应该在每次调用时由响应 / 结果回调返回。响应 / 结果回调的返回值始终用作下次调用该函数时的用户数据对象。

让我们来看看使用每种回调类型的示例。我们将从结果回调开始。在此示例中，我们将简单地打印每个结果的键和值。

```
In [3]: def result_cb(key, value, response, connection,
   userdata):
   ...:     print('\n>>> RESULT %s\n' % key)
   ...:     print(value)
   ...:     return userdata
   ...:
```

```
In [4]:
tbl.groupby('Origin').summary(resultfunc=result_cb,
   ...:                         subset=['min',
   ...:                               'max'])
```

```
Out[4]:
>>> RESULT ByGroupInfo
```

ByGroupInfo

| | Origin | Origin_f | _key_ |
|---|---|---|---|
| 0 | Asia | Asia | Asia |
| 1 | Europe | Europe | Europe |
| 2 | USA | USA | USA |





### >>> RESULT ByGroup1.Summary

### 汽车描述性统计

| 来源 | 列 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| Asia | MSRP | 10280.0 | 89765.0 |
| Asia | Invoice | 9875.0 | 79978.0 |
| Asia | EngineSize | 1.3 | 5.6 |
| Asia | Cylinders | 3.0 | 8.0 |
| Asia | Horsepower | 73.0 | 340.0 |
| Asia | MPG_City | 13.0 | 60.0 |
| Asia | MPG_Highway | 17.0 | 66.0 |
| Asia | Weight | 1850.0 | 5590.0 |
| Asia | Wheelbase | 89.0 | 140.0 |
| Asia | Length | 153.0 | 224.0 |

### >>> RESULT ByGroup2.Summary

### 汽车描述性统计

| 来源 | 列 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| Europe | MSRP | 16999.0 | 192465.0 |
| Europe | Invoice | 15437.0 | 173560.0 |
| Europe | EngineSize | 1.6 | 6.0 |
| Europe | Cylinders | 4.0 | 12.0 |
| Europe | Horsepower | 100.0 | 493.0 |
| Europe | MPG_City | 12.0 | 38.0 |
| Europe | MPG_Highway | 14.0 | 46.0 |
| Europe | Weight | 2524.0 | 5423.0 |
| Europe | Wheelbase | 93.0 | 123.0 |
| Europe | Length | 143.0 | 204.0 |

### >>> RESULT ByGroup3.Summary

### 汽车描述性统计

| 来源 | 列 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| USA | MSRP | 10995.0 | 81795.0 |
| USA | Invoice | 10319.0 | 74451.0 |
| USA | EngineSize | 1.6 | 8.3 |
| USA | Cylinders | 4.0 | 10.0 |
| USA | Horsepower | 103.0 | 500.0 |
| USA | MPG_City | 10.0 | 29.0 |
| USA | MPG_Highway | 12.0 | 37.0 |
| USA | Weight | 2348.0 | 7190.0 |
| USA | Wheelbase | 93.0 | 144.0 |
| USA | Length | 150.0 | 238.0 |

可以看到，结果回调针对每个结果键被调用。现在让我们看看响应回调。

```
In [5]: def response_cb(response, connection, userdata):
    ...:     print ('\n>>> RESPONSE')
    ...:     for k, v in response:
    ...:         print ('\n>>> RESULT %s\n' % k)
    ...:         print (v)
    ...:     return userdata
```

```
In [6]:
tbl.groupby('Origin').summary(responsefunc=response_cb,
    ...:     subset=['min',
    'max'])
```

```
Out[6]:
>>> RESPONSE
```

```
>>> RESULT ByGroupInfo
```

ByGroupInfo

| 来源 | Origin_f | _key_ |
| --- | --- | --- |
| 0 | Asia | Asia | Asia |
| 1 | Europe | Europe | Europe |
| 2 | USA | USA | USA |

>>> RESPONSE

>>> RESULT ByGroup1.Summary

### 汽车描述性统计

| 来源 | 列 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| Asia | MSRP | 10280.0 | 89765.0 |
| Asia | Invoice | 9875.0 | 79978.0 |
| Asia | EngineSize | 1.3 | 5.6 |
| Asia | Cylinders | 3.0 | 8.0 |
| Asia | Horsepower | 73.0 | 340.0 |
| Asia | MPG_City | 13.0 | 60.0 |
| Asia | MPG_Highway | 17.0 | 66.0 |
| Asia | Weight | 1850.0 | 5590.0 |
| Asia | Wheelbase | 89.0 | 140.0 |
| Asia | Length | 153.0 | 224.0 |

>>> RESPONSE

>>> RESULT ByGroup2.Summary

### 汽车描述性统计

| 来源 | 列 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| Europe | MSRP | 16999.0 | 192465.0 |
| Europe | Invoice | 15437.0 | 173560.0 |
| Europe | EngineSize | 1.6 | 6.0 |
| Europe | Cylinders | 4.0 | 12.0 |
| Europe | Horsepower | 100.0 | 493.0 |
| Europe | MPG_City | 12.0 | 38.0 |
| Europe | MPG_Highway | 14.0 | 46.0 |
| Europe | Weight | 2524.0 | 5423.0 |
| Europe | Wheelbase | 93.0 | 123.0 |
| Europe | Length | 143.0 | 204.0 |

>>> RESPONSE

>>> RESULT ByGroup3.Summary

### 汽车描述性统计

| 来源 | 列 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| USA | MSRP | 10995.0 | 81795.0 |
| USA | Invoice | 10319.0 | 74451.0 |
| USA | EngineSize | 1.6 | 8.3 |
| USA | Cylinders | 4.0 | 10.0 |
| USA | Horsepower | 103.0 | 500.0 |
| USA | MPG_City | 10.0 | 29.0 |
| USA | MPG_Highway | 12.0 | 37.0 |
| USA | Weight | 2348.0 | 7190.0 |
| USA | Wheelbase | 93.0 | 144.0 |
| USA | Length | 150.0 | 238.0 |

>>> RESPONSE

此回调针对每个响应被调用。要从传入的每个 CASResponse 对象中检索结果，只需在 for 循环中对其进行迭代。对 CASResponse 对象的每次迭代都会返回一个包含结果键值对的二元组。你会注意到，末尾总是有一个额外的响应。该响应没有关联的结果，并指示操作的结束。

有时，服务器上会发生某些事情导致操作重新启动。在这种情况下，你已经处理的结果可能需要被丢弃。当操作发送重启事件时，这意味着它将重新开始，并将从头开始再次发送响应。此事件由响应上的 updateflags 属性指示。如果 updateflags 属性中包含的集合包含字符串 'action-restart'，则需要根据你的回调场景适当处理它。

虽然使用回调可以让你在服务器响应返回时进行处理，但你仍然只能处理来自单个会话的响应。为了绕过这一限制，我们将在下一节中使用另一种方法。

### 同时处理多个会话的响应

处理响应的最终方法与回调场景类似，区别在于操作的调用和结果处理解耦。这允许你触发多个操作（每个在单独的会话上），然后按结果返回的顺序处理它们。以下是使用多个连接对象的过程图示。

![](img/69849ce92238e837aae657650debea64_362_0.png)

要在不处理结果的情况下调用 CAS 操作，请在 CAS 连接对象或 CASTable 对象上使用 invoke 方法。该方法在调用操作后立即返回，你必须自行处理响应。要遍历响应，请在 for 循环中对连接对象进行迭代。

每次迭代都会返回一个 CASResponse 对象，然后可以对其进行迭代（类似于使用响应回调时）以获取结果的键/值对。让我们看一个示例。

```
In [7]: conn1 = tbl1.groupby('Origin').invoke('summary',
          subset=
          ['min', 'max']);
```

```
In [8]: for resp in conn1:
....:     print('\n>>> RESPONSE')
....:     for k, v in resp:
....:         print('\n>>> RESULT %s\n' % k)
....:         print(v)
```

```
Out[8]:
>>> RESPONSE

>>> RESULT ByGroupInfo

ByGroupInfo

| 来源 | Origin_f | _key_ |
| --- | --- | --- |
| 0 | Asia | Asia | Asia |
| 1 | Europe | Europe | Europe |
| 2 | USA | USA | USA |
```

>>> RESPONSE

>>> RESULT ByGroup1.Summary

### 汽车描述性统计

| 来源 | 列 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| Asia | MSRP | 10280.0 | 89765.0 |
| Asia | Invoice | 9875.0 | 79978.0 |
| Asia | EngineSize | 1.3 | 5.6 |
| Asia | Cylinders | 3.0 | 8.0 |
| Asia | Horsepower | 73.0 | 340.0 |
| Asia | MPG_City | 13.0 | 60.0 |
| Asia | MPG_Highway | 17.0 | 66.0 |
| Asia | Weight | 1850.0 | 5590.0 |
| Asia | Wheelbase | 89.0 | 140.0 |
| Asia | Length | 153.0 | 224.0 |

>>> RESPONSE

>>> RESULT ByGroup2.Summary

### 汽车描述性统计

| 来源 | 列 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| Europe | MSRP | 16999.0 | 192465.0 |
| Europe | Invoice | 15437.0 | 173560.0 |
| Europe | EngineSize | 1.6 | 6.0 |
| Europe | Cylinders | 4.0 | 12.0 |
| Europe | Horsepower | 100.0 | 493.0 |
| Europe | MPG_City | 12.0 | 38.0 |
| Europe | MPG_Highway | 14.0 | 46.0 |
| Europe | Weight | 2524.0 | 5423.0 |
| Europe | Wheelbase | 93.0 | 123.0 |
| Europe | Length | 143.0 | 204.0 |

>>> RESPONSE

>>> RESULT ByGroup3.Summary

### 汽车描述性统计

| 来源 | 列 | 最小值 | 最大值 |
| --- | --- | --- | --- |
| USA | MSRP | 10995.0 | 81795.0 |
| USA | Invoice | 10319.0 | 74451.0 |
| USA | EngineSize | 1.6 | 8.3 |
| USA | Cylinders | 4.0 | 10.0 |
| USA | Horsepower | 103.0 | 500.0 |
| USA | MPG_City | 10.0 | 29.0 |
| USA | MPG_Highway | 12.0 | 37.0 |
| USA | Weight | 2348.0 | 7190.0 |
| USA | Wheelbase | 93.0 | 144.0 |
| USA | Length | 150.0 | 238.0 |

>>> RESPONSE

上述形式相比使用回调并没有任何优势。但是，如果你想在多个会话中运行多个操作，它有一个明显的优势。你可以使用 SWAT 包的 getnext 函数在响应返回时进行处理。getnext 返回的响应按会话返回它们的顺序呈现。这允许你在客户端上不使用任何线程或子进程的情况下进行并行处理。让我们看一个示例。

```
In [9]: conn1 = tbl1.groupby('Origin').invoke('summary',
   ...:                         subset=
   ...:                         ['min', 'max']);
```

```
In [10]: conn2 = tbl2.groupby('Origin').invoke('topk',
   ....:                         topk=1,
   bottomk=1);
```

```
In [11]: for resp, conn in swat.getnext(conn1, conn2):
   ....:     print('\n>>> RESPONSE')
   ....:     for k, v in resp:
   ....:         print('\n>>> RESULT %s\n' % k)
   ....:         print(v)
```





### ByGroupInfo

| 来源 | Origin_f | _key_ |
|---|---|---|
| 亚洲 | 亚洲 | 亚洲 |
| 欧洲 | 欧洲 | 欧洲 |
| 美国 | 美国 | 美国 |

### ByGroup1.Summary

#### CARS2的描述性统计

| 来源 | 列 | 最小值 | 最大值 |
|---|---|---|---|
| 亚洲 | MSRP | 10280.0 | 89765.0 |
| 亚洲 | Invoice | 9875.0 | 79978.0 |

### ByGroup2.Summary

#### CARS2的描述性统计

| 来源 | 列 | 最小值 | 最大值 |
|---|---|---|---|
| 欧洲 | MSRP | 16999.0 | 192465.0 |
| 欧洲 | Invoice | 15437.0 | 173560.0 |

### ByGroup3.Topk

### CARS2的顶部和底部不同值

| 来源 | 列 | FmtVar | 排名 |
| :--- | :--- | :--- | :--- |
| 美国 | MSRP | 81795 | 1 |
| 美国 | MSRP | 10995 | 145 |
| 美国 | Invoice | 74451 | 1 |
| 美国 | Invoice | 10319 | 147 |

### CARS2不同值的杂项信息

| 来源 | 列 | N | 截断的Topk | 截断的Btmk | ScoreOthe |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 美国 | MSRP | 145 | 0 | 0 | NA |
| 美国 | Invoice | 147 | 0 | 0 | NA |

在上面的示例中，我们在两个不同的会话上调用了summary操作和topk操作。getnext函数在每次迭代中返回每个CASResponse及其关联的连接对象，直到所有连接的所有响应都被处理完毕。在此示例中，操作运行得足够快，结果仍然按我们执行它们的顺序显示。但是，对于运行时间较长的操作，输出可能会交错。您可以使用返回的CAS连接对象来跟踪响应和结果属于哪个连接。

与回调场景一样，您也可以在此处的响应对象的updateflags中获得‘操作重启’事件。如果需要，您的代码应检查此标志并相应地采取行动。

利用这三种从CAS处理结果的不同方式，您可以覆盖从返回所有合并结果的简单操作调用到一次性处理多个连接结果的全范围选项。

### 连接到现有会话

虽然一次只能在一个会话中运行一个操作，但可以多次连接到现有会话。如果您在工作时运行了一些操作，并且希望在它们完成后从家里继续工作，这会很方便。连接到现有会话非常简单，您只需要知道会话ID。虽然您可以记下会话ID并随身携带，但有一种更简单的方法。每个Python连接都标记有一个更用户友好的名称。当您显示CAS连接对象的字符串表示时，可以看到它。

```
In [12]: conn
Out[12]: CAS('server-name.mycompany.com', 5570,
             'username', protocol='cas',
             name='py-session-1',
             session='c4bbd504-d4a7-134f-af62-9340b3dc8048')
```

这个名称将比完整的会话ID容易记住得多。当您想从另一个位置连接到该会话时，可以使用listsessions操作来显示服务器上的所有当前会话。这将列出服务器上由您创建的所有会话。

```
In [13]: conn.listsessions()
Out[13]:
[Session]
SessionName \
0 py-session-1:Mon Oct 31 16:29:34 2016
1 py-session-88:Mon Oct 31 16:34:20 2016
UUID State \
0 c4bbd504-d4a7-134f-af62-9340b3dc8048 Connected
1 45b6ce2f-610f-e847-af87-78ee9a8523b9 Connected
Authentication Userid
0 Active Directory username
1 Active Directory username
+ Elapsed: 0.000429s, mem: 0.0904mb
```

现在，我们可以通过在SessionName列中查找用户友好的名称并复制相应的UUID值来获取完整的会话ID。有了它之后，我们可以在新连接的session参数中指定UUID。

```
In [14]: conn2 = swat.CAS('server-name.mycompany.com',
5570,
    session='c4bbd504-d4a7-134f-af62-9340b3dc8048')
```

您的新连接现在已连接到指定的会话。此外，由于会话与语言无关，您可以连接到从其他语言接口（例如Java或SAS）创建的现有CAS会话。

### 安全通信

如果您的服务器通过二进制接口或使用HTTPS的REST接口配置为使用TLS加密，则需要设置包含用于验证连接的证书链的文件路径。请参阅SAS关于创建用于CAS的证书文件的不同方法的文档。配置客户端是通过设置CAS_CLIENT_SSL_CA_LIST环境变量来完成的。设置环境变量的方法因平台而异（甚至因Linux上的命令行 shell 而异）。以下是在Linux上使用bash shell设置环境变量的方法。

```
export CAS_CLIENT_SSL_CA_LIST='/path/to/cacerts/trustedcerts.pem'
```

设置此变量后，您现在应该能够安全地连接到CAS服务器。

### 结论

本章的信息应该能帮助您做出明智的决定，选择要使用的接口（二进制或REST）。您可以根据自己的需求利用多种不同的响应处理方式。您还可以连接到现有会话，并使用加密通信连接到CAS。这些知识应该能让您处理CAS连接和工作流的更高级用法。

## 附录 A：Python速成课程

- IPython和Jupyter
- 数据类型和集合
  - 数值数据类型
  - 字符数据类型
  - 布尔值
  - 列表和元组
  - 其他类型
- 流程控制
  - 条件代码
  - 循环
- 函数
- 类和对象
- 异常
- 上下文管理器
- 使用Pandas包
  - 数据结构
  - 数据选择
- 创建图表
  - 从Pandas DataFrame方法绘图
  - 使用Plotly和Cufflinks绘制DataFrames
  - 使用Matplotlib创建图形
  - 使用Bokeh进行交互式可视化
- 结论

我们假设您对Python有一定的了解，或者至少有一些编程经验。我们不试图教您关于Python的所有内容，因为已经有很多好书可供此目的使用。但是，我们确实想简要介绍充分利用本书中涵盖的包所需的主要功能。

### IPython和Jupyter

我们的第一个主题是您希望使用哪种环境进行工作。使用Python，您有很多选择。您可以使用标准Python交互式解释器，与许多其他脚本语言解释器相比，它相当不错，但还有其他您可能觉得更好的选择。

比标准Python解释器更进一步的是IPython解释器。它像普通Python解释器一样从命令行启动，但包含一些增强交互式使用的良好功能。功能包括对象方法和属性的Tab补全、轻松访问文档字符串、自动显示结果以及输入和输出历史记录。以下是ipython shell的简要演示。

```
% ipython
Python 3.4.1 (default, Jun 3 2014, 16:31:42)
Type "copyright", "credits" or "license" for more
information.

IPython 3.0.0 -- An enhanced Interactive Python.
?       -> Introduction and overview of IPython's
features.
%quickref -> Quick reference.
help    -> Python's own help system.
object? -> Details about 'object', use 'object??' for
extra details.

In [1]: a = 'hello'

In [2]: b = 'world'

In [3]: a + ' ' + b
Out[3]: 'hello world'

In [4]: Out[3]
Out[4]: 'hello world'

In [5]: In[3]
Out[5]: 'hello world'

In [6]: a
Out[6]: 'hello'
```

IPython还有一个名为Jupyter的基于Web的笔记本界面，以前称为IPython notebook。此笔记本包含与IPython shell相同的行为，但带有吸引人的Web界面。Web界面使Python对象可以与代码一起在内联中以图形方式显示。此外，您还可以在笔记本中使用格式化文本、方程等来记录代码。笔记本可以保存为其自身格式以供以后使用或与他人共享，也可以导出为HTML等格式以在Web上发布。您可以使用命令jupyter notebook启动笔记本界面，也可以从Windows上的Anaconda菜单启动它。

![](img/69849ce92238e837aae657650debea64_371_0.png)

除了IPython和Jupyter之外，还有更正式的集成开发环境，例如Spyder、Canopy和Wing，它们包含



对编辑多个 Python 文件和调试提供更好的支持。随着你编写 Python 程序经验的增加，这些可能会更有用。对于本书，我们将主要使用 IPython shell。当进入对更图形化输出有益的章节时，我们将切换到使用 Jupyter。

### 数据类型和集合

在任何类型的数据科学中，数据类型都是一个重要话题。Python 拥有丰富的数据类型系统，该系统与我们在 CAS 中使用的矩形数据集匹配良好。

### 数值数据类型

我们使用的最常见的数据类型是整数、浮点数和字符数据。Python 为整数（int 和 long（在 Python 2 中））和浮点值（float）提供了对象。

```python
In [7]: type(100)
Out[7]: int
```

```python
In [8]: type(1.0)
Out[8]: float
```

当你开始使用 Pandas 或 NumPy 包时，可能会遇到数值的一些替代实现。它们作为 Python 数值透明工作，因此除非你在做更高级的事情，否则不需要担心它们。

```python
In [9]: import pandas as pd
```

```python
In [10]: ser = pd.Series([100, 200])
```

```python
# Pandas and Numpy use custom numeric types
```

```python
In [11]: type(ser[0])
Out[11]: numpy.int64
```

```python
# They still work as normal numeric values though
```

```python
In [12]: ser[0] + 1000
Out[12]: 1100
```

### 字符数据类型

Python 还为字符数据提供了两种不同的对象类型，具体取决于所使用的 Python 版本。在 Python 2 中，默认字符串类型是 str，是任意字节的字符串。unicode 对象用于包含文本的字符数据。

在 Python 3 中，默认字符串类型更改为 unicode，字节字符串使用 bytes 类型表示。在任一版本中，你可以通过在字符串前加上前缀“u”来强制将字面字符串表示为 Unicode。可以使用前缀“b”来强制字节字符串。这些前缀都必须是小写。在任一情况下，你都可以使用双引号或单引号来括起字符串。以下代码显示了各种字符串的 Python 3 类型。

```python
In [13]: type('hello')
Out[13]: str
```

```python
In [14]: type(u'hello')
Out[14]: str
```

```python
In [15]: type(b' world')
Out[15]: bytes
```

```python
In [16]: u'hello' + b' world'
----------------------------------------
----------------------------------------
TypeError
Traceback (most recent call last)
<ipython-input-64-0af8b45d0f72> in <module>()
----> 1 u'hello' + b' world'

TypeError: Can't convert 'bytes' object to str implicitly
```

```python
In [17]: u'hello' + b' world'.decode('utf-8')
Out[17]: 'hello world'
```

虽然这里两者的区别似乎不显著，且两种类型的行为看起来相同，但在字符串中包含非 ASCII 字符时可能会出现问题。如果将非 ASCII 文本放入字节字符串，Python 无法了解这些字节的编码。编码示例包括 latin-1、utf-8、windows-1252 等等。此外，你的系统默认编码可能会导致打印时显示与你预期不同的字符。因此，在将文本存储在变量中时，你应该始终使用 unicode 对象。字节字符串应仅用于二进制数据。

### 布尔值

虽然 Python 有一个系统可以使几乎每个变量都表现得像布尔值（例如，1 和 “hello” 为真，而 0 和 “” 为假），但尽可能使用显式的 True 和 False 值是最好的。在与 CAS 等其他系统交互时，使用显式值尤其重要，因为该系统可能有不同的将值转换为布尔值的规则。

### 列表和元组

我们要介绍的第一种集合类型是列表。列表是任何类型对象的有序集合。与许多语言中的数组类型不同，Python 列表可以包含混合的对象类型。列表的另一个优点是它们是可变的。

可以使用括号括起来的项目显式指定列表。它们也是从零开始索引的，这意味着列表的第一个索引是零。

```python
In [18]: items = ['a', 'b', 'c', 100]
```

```python
In [19]: items
Out[19]: ['a', 'b', 'c', 100]
```

```python
In [20]: items[0]
Out[20]: 'a'
```

```python
In [21]: items[2]
Out[21]: 'c'
```

列表的另一个优点是可以使用负数进行索引。负数表示从列表末尾开始的索引。因此，-1 索引返回列表中的最后一个项目，-3 返回列表末尾的第三个项目。

```python
In [22]: items[-1]
Out[22]: 100
```

```python
In [23]: items[-3]
Out[23]: 'b'
```

### 切片

除了检索单个项目外，你还可以检索列表的 *切片*。切片是通过指定一系列索引来完成的。

```python
In [24]: items[1:3]
Out[24]: ['b', 'c']
```

在前面的代码中，我们指定从 1 到 3 的切片。列表的切片包括从初始索引开始，直到（但不包括）最后一个索引的项目范围。因此，此示例返回一个新列表，其中包括项目 1 和 2。如果切片中的第一个索引为空，则切片包括一直到列表开头的所有内容。同样，如果切片中的最后一个索引为空，则包括一直到列表末尾的所有内容。

切片的第三个组件可以用于指定步长。例如，以下代码返回列表中从第一个项目开始的每隔一个项目。

```python
In [25]: items[::2]
Out[25]: ['a', 'c']
```

在以下示例中，我们获取列表中从第二个项目开始的每隔一个项目。

```python
In [26]: items[1::2]
Out[26]: ['b', 100]
```

也可以指定负步长以逆向步进。但是，将负步长与起点和终点一起使用可能会令人困惑。如果你需要逆向步进，最好在单独的步骤中完成。

### 元组

元组和列表的行为几乎相同。主要区别在于元组不可变。一旦创建了元组，就无法修改它。索引和切片的工作方式相同，只是切片返回一个新元组而不是列表。元组主要由 Python 内部使用，但你可以像列表一样显式指定它们，只是使用括号来括起项目。

```python
In [27]: items = ('a', 'b', 'c', 100)
```

```python
In [28]: items
Out[28]: ('a', 'b', 'c', 100)
```

你可能需要元组而不是列表的一个原因是，列表不能用作字典的键或集合的项目。这些数据类型将在下一节中讨论。

### 字典和集合

字典和集合用于保存无序的项目集合。字典同时包含键和值。键必须是唯一的，每个键都指向一个存储的值，该值不必是唯一的。集合只是唯一项目的集合。你可以将它们视为一组没有关联值的字典键。

可以使用以下任一方法构建字典：字典字面量语法、dict 构造函数，或一次一个键/值对。以下代码演示了每种方法。

```python
# Dictionary literal
In [29]: pairs = {'key1': 100, 'key2': 200, 'key3': 400}

In [30]: pairs
Out[30]: {'key1': 100, 'key2': 200, 'key3': 400}
```

```python
# Using the dict constructor
In [31]: pairs = dict(key1=100, key2=200, key3=400)

In [32]: pairs
Out[32]: {'key1': 100, 'key2': 200, 'key3': 400}
```

```python
# Adding key / value pairs one at a time
In [33]: pairs['key4'] = 1000

In [34]: pairs['key5'] = 2000

In [35]: pairs
Out[35]: {'key1': 100, 'key2': 200, 'key3': 400, 'key4': 1000, 'key5': 2000}
```

虽然我们在这些示例中为所有键都使用了字符串，但你可以使用任何不可变对象作为键。值可以是任何对象，可变或不可变。唯一的问题是，如果你像前面示例中那样使用带关键字的 dict 构造函数，那么你的键始终必须是有效的变量名，这些变量名会被转换为字符串。





访问键的值就像访问列表的索引一样。区别在于你指定的是键值而不是索引。

```
In [36]: pairs['key4']
Out[36]: 1000
```

除了显式访问键之外，你还可以分别使用 keys 和 values 方法获取字典中所有键或值的集合。

```
In [37]: pairs.keys()
Out[37]: dict_keys(['key1', 'key3', 'key2', 'key5', 'key4'])
```

```
In [38]: pairs.values()
Out[38]: dict_values([100, 400, 200, 2000, 1000])
```

根据你使用的 Python 版本，可能会看到略有不同的结果。Python 3 返回元素的可迭代视图，而 Python 2 返回元素的列表。每个 Python 版本都有与其他版本不同的行为，但大多数情况下，keys 和 values 方法的结果用于遍历字典中的元素，并且在该上下文中表现一致，我们将在下一节中看到。

### 集合

如前所述，集合的行为类似于一组没有值的字典键，包括每个元素必须是唯一的这一事实。事实上，集合的字面语法甚至看起来像是一个没有值的字典字面量。

```
In [39]: items = {100, 200, 400, 2000, 1000}
```

```
In [39]: items
Out[39]: {100, 200, 400, 1000, 2000}
```

你还可以使用 set 构造函数来构建集合，就像使用 dict 构造函数构建字典一样。set 构造函数接受一个可迭代对象（通常是列表）作为参数，而不是多个参数。或者，你可以使用 add 方法逐个添加项目。

```
In [40]: items = set(['key1', 'key2', 'key3'])
```

```
In [41]: items
```

```
Out[41]: {'key1', 'key2', 'key3'}
In [42]: items.add('key4')
In [42]: items.add('key5')
In [43]: items
Out[43]: {'key1', 'key2', 'key3', 'key4', 'key5'}
```

集合有许多有趣的操作，可用于查找它们与其他集合之间的共同元素或差异，但它们在迭代中也被相当频繁地使用。我们在这里不会深入探讨集合，但将在流程控制部分展示它们在循环上下文中的用法。

### 其他类型

Python 的类型系统非常丰富，因此我们不可能涵盖 Python 提供的所有内置类型，更不用说程序员自己创建的类型了。有关 Python 内置类型的更多信息，可以阅读 Python 类型包文档。

### 流程控制

流程控制包括条件语句和循环。Python 使用 if、elif 和 else 语句用于条件块。循环使用 for 或 while 语句。

### 条件代码

Python 的条件语句与其他编程语言中的条件语句工作方式非常相似。if 语句启动一个代码块，只有当 if 语句中指定的条件计算结果为 True 时才会执行。

```
In [44]: value = 50
```

```
In [45]: if value >= 30:
    ...:     print('value is sufficient')
    ...:
    ...:
value is sufficient
```

```
In [46]: value = 20
```

```
In [47]: if value >= 30:
    ....:     print('value is sufficient')
    ....:
```

请注意，在第二个 if 块中，没有打印任何内容，因为 if 块内的代码没有执行。你也可以添加一个 else 块，以便在条件不为真时执行代码。

```
In [48]: if value >= 30:
    ....:     print('value is sufficient')
    ....: else:
    ....:     print('value is not sufficient')
    ....:
value is not sufficient
```

对于有多个代码块且每个块都依赖于不同条件的情况，你在初始 if 之后使用 elif 语句。

```
In [49]: value = 26
```

```
In [50]: if value >= 30:
    ....:     print('value is sufficient')
    ....: elif value > 25:
    ....:     print('getting closer')
    ....: elif value > 22:
    ....:     print('not there yet')
    ....: else:
    ....:     print('value is insufficient')
    ....:
getting closer
```

无论如何，只有第一个条件为真的代码块会被执行。即使后续 elif 中的条件为真，它们也会被忽略。

除了前面示例中显示的简单条件之外，还可以通过使用 and 运算符和 or 运算符组合简单条件来构建复合条件。例如，要指定一个检查值是否在 20 到 30 范围内（包括端点）的条件，你使用 value >= 20 and value <= 30。此类条件也可以用于循环结构，我们将在下一部分展示。

### 循环

Python 有两个循环语句：while 和 for。while 循环很像 if 块，区别在于块中的代码会反复执行，直到 while 语句中的条件为假。for 循环用于遍历支持 Python 迭代器接口的集合或对象。让我们先看看 while 循环，因为它们与 if 块非常相似。

#### While 循环

关于 while 循环最重要的是要记住，你需要更新 while 循环条件中使用的变量，或者必须有另一种退出循环的方式。否则，你会陷入无限循环。下面是一个基本示例，它递增 value 直到达到指定值。

```
In [51]: value = 1
```

```
In [52]: while value < 5:
    ....:     print(value)
    ....:     value = value + 1
```

```
1
2
3
4
```

由于空列表（或字典或集合）被视为假值，你也可以使用 while 循环遍历列表中的元素。

```
In [53]: items = [100, 200, 300]
```

```
In [54]: while items:
    ....:     print(items.pop())
```

```
300
200
100
```

在这种情况下，我们在循环过程中通过在每次迭代中删除列表的最后一项来修改列表。要保留列表，可以在使用 while 循环之前复制它，或者可以使用 for 循环。我们将在下一节中查看这一点。

#### For 循环

与大多数其他语言中的 for 循环不同，Python 的 for 循环不使用指定条件来停止循环。它用于遍历支持 Python 迭代器接口的集合或其他对象。Python for 循环最基本的用法是遍历由 range 函数提供的一系列数字。

根据你的 Python 版本，range 函数返回整数列表（Python 2）或迭代一系列整数的可迭代对象（Python 3）。不过，它们在 for 循环的上下文中工作方式相同。下面是这种 for 循环的示例。

```
In [55]: for i in range(5):
    ....:     print(i)
    ....:
0
1
2
3
4
```

使用单个参数时，range 函数生成从零开始直到（但不包括）指定值的值。就像对集合进行切片一样，你可以在 range 函数中指定起始值、结束值和步长。

```
# Count from 2 up to 6
In [56]: list(range(2,6))
Out[56]: [2, 3, 4, 5]
```

```
# Count from 2 up to 6 with a step size of 2
In [57]: list(range(2,6,2))
Out[57]: [2, 4]
```

虽然遍历数字范围可能很有用，但遍历任意集合和迭代器是更常见的操作。要遍历列表中的所有项目，只需将该列表指定为循环变量即可。

```
In [58]: items = [100, 200, 300]
```

```
In [58]: for i in items:
    ....:     print(i)
    ....:
```

```
100
200
300
```

遍历字典和集合的工作方式相同。但是，对于字典，每次迭代中设置的值是键名。

```
In [59]: pairs = {'key1': 100, 'key2': 200, 'key3': 300}
```

```
In [59]: for key in pairs:
    .....:     print(key)
    .....:
key1
key3
key2
```

要遍历值，请将 pairs.values() 指定为循环变量。遍历字典的另一种常见方式是按键/值对进行遍历。这是通过 items 方法完成的。

```
In [60]: for key, value in pairs.items():
    .....:     print('%s : %s' % (key, value))
    .....:
key1 : 100
key3 : 300
key2 : 200
```

#### 循环控制

大多数情况下，循环时你会继续遍历集合中的所有对象。但是，有时你想跳出循环，或者只是想跳到循环中的下一项。这些分别由 break 和 continue 语句处理。

要完全跳出循环，你使用 break 语句。

```
In [61]: for value in items:
    .....:     if value > 150:
    .....:         break
    .....:     print(value)
100
```

如果在循环中遇到你只想跳到下一个的条件，


项，你使用 continue 语句。

```python
In [62]: for value in items:
    ....:     if value == 200:
    ....:         continue
    ....:     print(value)

100
300
```

### 循环辅助函数

除了循环控制语句，Python 还提供了几个迭代器辅助函数。最常见的有 enumerate 和 zip 函数。enumerate 函数允许你在遍历项目的同时返回迭代索引。这样你就不必自己跟踪迭代索引了。

```python
In [63]: for i, value in enumerate(items):
    ....:     print(i, value)

0 100
1 200
2 300
```

zip 函数允许你一次遍历多个并行迭代器。

```python
In [64]: labels = ['a', 'b', 'c']

In [65]: for label, value in zip(labels, items):
    ....:     print(label, value)

a 100
b 200
c 300
```

Python 中循环有许多细节我们在此不展开，但这里提供的信息应该足以涵盖本书中使用的情况。

### 函数

与许多其他编程语言一样，函数允许你将一组语句封装在一个对象中，在程序中多次调用。它们通常接受参数，以便传入数据或选项来修改操作的行为。Python 函数（以及我们稍后讨论的实例方法）使用 def 语句定义。def 语句接受一个函数名和零个或多个用括号括起来的参数。函数内容在 def 语句后的缩进块中指定。让我们看一个没有参数的简单函数：

```python
In [61]: def print_hello():
    ....:     print('hello')
    ....:
```

```python
In [62]: print_hello()
hello
```

在这个函数中，我们只是打印单词 “hello”。如果我们想自定义打印的消息，可以在函数定义中添加一个 name 参数。

```python
In [63]: def print_hello(name):
    ....:     print('hello %s' % name)
    ....:
```

```python
In [64]: print_hello('Kevin')
hello Kevin
```

除了位置参数，Python 还提供关键字参数。在以下示例中，我们使用关键字参数来控制函数内的一些可选行为。excited 关键字参数指定默认值为 False，并确定打印的消息是包含感叹号还是句号。

```python
In [65]: def print_hello(name, excited=False):
    ....:     if excited:
    ....:         print('hello %s!' % name)
    ....:     else:
    ....:         print('hello %s.' % name)
    ....:
```

```python
In [66]: print_hello('Kevin')
hello Kevin.
```

```python
In [67]: print_hello('Kevin', excited=True)
hello Kevin!
```

```python
In [68]: print_hello('Kevin', True)
hello Kevin!
```

前面代码中对 print_hello 的最后一次调用还演示了关键字参数值可以作为位置参数指定。关键字参数定义的顺序决定了它们在函数调用中必须指定的顺序。如果你想以任意顺序指定它们，也可以将所有参数都指定为关键字。

```python
In [69]: print_hello(excited=True, name='Kevin')
hello Kevin!
```

除了执行操作，函数还可以使用 return 语句返回值。

```python
In [70]: def print_hello(name):
    ....:     return 'hello %s' % name
    ....:
```

```python
In [71]: print_hello('Kevin')
Out[71]: 'hello Kevin'
```

如果不返回值，则返回 None 值。

关于函数的一个有趣方面是，它们就像我们之前讨论的其他变量类型一样是变量。这意味着函数定义本身可以作为参数传递，可以存储在集合中，等等。我们在书中的其他位置使用这种技术。为了演示函数是 Python 对象，我们在此显示函数的类型，将其添加到列表中，并直接从列表中调用它。

```python
In [72]: type(print_hello)
Out[72]: function
```

```python
In [73]: a = [print_hello]
```

```python
In [74]: a[0]
Out[74]: <function __main__.print_hello>
```

```python
In [75]: a[0]('Kevin')
Out[75]: 'hello Kevin'
```

### 动态构建参数

在使用我们的函数示例时，我们显式指定了所有参数（包括位置参数和关键字参数）。有时你希望以编程方式构建参数，然后使用动态构建的参数调用函数。Python 使用 * 和 ** 运算符来实现这一点。* 运算符将项目列表展开为位置参数。** 运算符将字典展开为一组关键字参数。让我们再看一遍前一节中的这个示例。

```python
print_hello('Kevin', excited=True)
```

与显式指定参数不同，让我们构建一个包含参数的列表和字典，并使用 * 和 ** 运算符将它们应用到函数上。

```python
In [76]: positional = ['Kevin']
```

```python
In [77]: keyword = {'excited': True}
```

```python
In [78]: print_hello(*positional, **keyword)
hello Kevin!
```

与循环一样，在本节关于函数的内容中，我们略过了许多细节。有关函数的更详细描述，请参考任何一本易于获取的关于 Python 的书籍或网页。

### 类和对象

类和对象是 Python 中的大主题，本书不会深入探讨。虽然我们在书中使用了许多类和对象，但定义类并不是使用 Python 接口访问 CAS 时通常需要的。Python 中的类定义使用 class 语句，通常包含由 def 语句创建的多个方法定义。以下是银行账户的示例类定义：

```python
class BankAccount(object):
    def __init__(self, name, amount=0):
        self.name = name
        self.balance = amount

def report(self):
    print('%s : $%.2f' % (self.name, self.balance))

def deposit(self, amount):
    self.balance = self.balance + amount

def withdraw(self, amount):
    self.balance = self.balance - amount
```

在这个类中，我们不继承除 Python 基础 object 之外的其他类，如类语句所示。我们定义了几个方法，用于对账户进行存款、取款等操作。这个示例中有一个名为 __init__ 的特殊方法。这是类的构造函数，通常用于初始化存储在 self 变量中的所有实例变量。如你在所有方法定义中所见，实例对象 self 必须显式指定。在 Python 中指定实例对象与一些其他编程语言不同，后者会为你隐式定义实例变量名。

创建 BankAccount 对象的实例，就像调用函数一样，同时提供构造函数中定义的参数。一旦你将实例存储到变量中，就可以使用定义的方法对其进行操作。以下是一个快速示例：

```python
In [76]: ba = BankAccount('Kevin', 1000)
```

```python
In [77]: ba.report()
Kevin : $1000.00
```

```python
In [78]: ba.deposit(500)
```

```python
In [79]: ba.report()
Kevin : $1500.00
```

```python
In [80]: ba.withdraw(200)
```

```python
In [81]: ba.report()
Kevin : $1300.00
```

这可能是你见过的关于 Python 类的最简要描述。但是，如前所述，使用 Python 客户端访问 CAS 时定义类并不常见。因此，不需要对它们有完全的了解。

### 异常

当程序中发生某些阻止程序继续执行的事件时，就会发生异常。此类事件的例子简单到比如除以零、网络连接失败或手动触发的键盘中断。Python 定义了几十种不同的异常类型，包编写者可以添加自己的异常。要快速演示异常发生时的情况，可以运行以下代码：

```python
In [82]: 100 / 0
---------------------------------------------------------------------------
ZeroDivisionError                         Traceback (most recent call last)
<ipython-input-72-a187b7beb4f1> in <module>()
----> 1 100 / 0

ZeroDivisionError: division by zero
```

在这种情况下，引发了 ZeroDivisionError 异常。Python 允许你在异常引发后捕获异常，以便更优雅地处理问题。这是使用 try 语句和 except 语句完成的。每个语句都包含一个代码块。try 块包含可能引发异常的代码。except 块包含在引发异常时执行的代码。以下是最基本的形式：

```python
In [83]: try:
    ....:     100 / 0
    ....: except:
    ....:     print('An error occurred')
    ....:

An error occurred
```

如你所见，我们阻止了 ZeroDivisionError 异常的继续，并改为打印一条消息。虽然这种捕获异常的方法有效，但通常不建议在不指定要处理的异常类型的情况下使用 except 语句，因为它可能会掩盖你不想掩盖的问题。让我们在示例中指定 ZeroDivisionError 异常：

```python
In [84]: try:
    ....:     100 / 0
```


....: except ZeroDivisionError:
....:     print('An error occurred')
....:
An error occurred

由此可见，此示例的工作方式与未指定异常类型时相同。此外，您可以根据需要指定任意数量的 except 块，每个块处理不同的异常类型。还有一个 finally 块，可用于 try/except 序列的末尾。无论序列中采用了哪种路径，finally 块都会在 try/except 序列结束时执行。

因为我们将在本书后面介绍一些自定义异常，因此了解 Python 的异常处理工作原理很有帮助。

### 上下文管理器

Python 的一个相对较新的特性是上下文管理器。上下文管理器通常用于在资源不再需要时清理资源。然而，它们也可用于其他目的，例如将选项和设置恢复到进入上下文之前的状态。

上下文管理器由 with 语句使用。下面是一个典型示例，它使用文件上下文管理器来确保在执行退出 with 块时立即关闭正在读取的文件。只需将 myfile.txt 替换为位于工作目录中的文件名即可。

```
In [85]: with open('myfile.txt') as f:
    ....:     print(f.closed)
    ....:
False
```

```
In [86]: f.closed
Out[86]: True
```

由此可见，在 with 块处于活动状态时，文件的 closed 属性为 False。这意味着文件仍然处于打开状态。但是，一旦退出 with 块，closed 就会被设置为 True。

本书中使用的各种包都支持上下文管理。我们主要使用它们来设置选项并将选项恢复到之前的设置。

现在我们已经介绍了你应该熟悉的所有常规 Python 主题和特性，接下来让我们介绍本书中使用的一些包。

### 使用 Pandas 包

Pandas 包是一个用于 Python 的数据分析库。它包含有助于创建具有混合数据类型的列式数据集的数据结构，以及数据分析工具和图形实用程序。Pandas 在底层使用其他包来完成一些繁重的工作。这些包包括但不限于 NumPy（一个快速的 N 维数组处理库）和 Matplotlib（一个绘图和图表库）。

Pandas 是一个功能众多的大型 Python 包，其许多特性在其他地方已有充分文档。此外，Pandas 网站 pandas.pydata.org 提供了详尽的文档。我们在此简要概述其特性，但更完整的内容请参阅其他资源。

在以下部分中，我们使用导入 Pandas 的惯用方式，如下所示：

```
In [87]: import pandas as pd
```

### 数据结构

Pandas 包中最基本的数据结构是 Series。Series 是单一类型数据的有序集合。您可以使用 Series 构造函数显式创建一个 Series。

```
In [88]: ser = pd.Series([100, 200, 300, 1000])
```

```
In [89]: ser
```

```
Out[89]:
0    100
1    200
2    300
3    1000
dtype: int64
```

您会注意到，这会创建一个 int64 类型的 Series。使用浮点数集合（或整数和浮点数的混合）会生成 float64 类型的 Series。字符数据会生成 object 类型的 Series（因为它包含 Python 字符串对象）。可能的数据类型有很多种，包括不同大小的整数和浮点数、布尔值、日期和时间等等。有关这些数据类型的详细信息，请参阅 Pandas 文档。

Series 对象的下一级是 DataFrame。DataFrame 对象与 SAS 数据集非常相似，因为它可以包含不同类型的数据列。DataFrame 可以以多种方式构建，但一种方法是为每一列构建一个 Series，然后将每一列添加到 DataFrame 中。在本示例中，我们通过将字典作为 DataFrame 构造函数的参数，在一步中完成这两个操作。我们还添加了 columns 参数，以便可以指定生成的 DataFrame 中列的顺序。

```
In [90]: df = pd.DataFrame({'name': pd.Series(['Joe',
    'Chris',
    'Mandy']),
    'age': pd.Series([18, 22,
    19]),
    'height': pd.Series([70., 68.,
    64.]}),
    columns=['name', 'age',
    'height'])
```

```
In [91]: df
Out[91]:
   name  age  height
0  Joe   18   70
1  Chris 22   68
2  Mandy 19   64
```

您会看到，所有数据现在都作为列出现在变量 df 中。让我们来看看列的数据类型：

```
In [92]: df.dtypes
Out[92]:
name     object
age      int64
height   float64
dtype: object
```

从这段代码可以看出，数据类型映射到了在讨论 Series 类型时提到的那些类型。

DataFrame 还可以带有索引，以帮助访问特定行的信息。让我们将 name 列转换为索引。我们还使用 inplace=True 参数来原地修改 DataFrame，而不是创建一个新对象。

```
In [93]: df.set_index('name', inplace=True)
```

```
In [94]: df
Out[94]:
name   age height
Joe    18  70
Chris  22  68
Mandy  19  64
```

现在我们可以根据索引值快速访问数据行。

```
In [95]: df.loc['Joe']
Out[95]:
age      18
height   70
Name: Joe, dtype: float64
```

在这种情况下，结果是一个 Series 对象，因为它只返回一行。如果索引值不唯一，您将得到一个包含所选行的另一个 DataFrame。让我们在下一节中查看其他选择数据的方法。

### 数据选择

子集化和选择数据是通过 Python 的索引和切片语法以及 DataFrame 上的几个属性完成的：at、iat、loc、iloc 和 ix。首先，让我们再次展示 DataFrame 的样子。

```
In [96]: df
Out[96]:
name   age height
Joe    18  70
Chris  22  68
Mandy  19  64
```

您可以使用与访问字典中的键相同的语法来访问 DataFrame 中的单个列。

```
In [97]: df['age']
Out[97]:
name
Joe     18
Chris   22
Mandy   19
Name: age, dtype: int64
```

如果将此语法与切片作为键一起使用，则它用于访问行。切片的端点可以是要切片的行的数字索引，也可以是 DataFrame 索引中的值。但是，请注意，使用数字索引时，起始点包含在内，但结束点不包含在内。使用标签时，两个端点都包含在内。

```
In [97]: df[1:3]
Out[97]:
     age  height
name
Chris   22     68
Mandy   19     64
```

```
In [98]: df['Chris':'Mandy']
Out[98]:
      age  height
name
Chris   22     68
Mandy   19     64
```

Python 的切片步长在此上下文中也适用。

```
In [99]: df[::2]
Out[99]:
      age  height
name
Joe     18     70
Mandy   19     64
```

虽然直接在 DataFrame 上使用切片语法很方便，但可能会造成混淆，因为切片的值决定了切片是指列还是行。因此，这种形式在交互式使用中没问题，但对于实际程序，建议使用数据选择访问器。让我们来看一些数据选择访问器的示例。

### loc 和 iloc DataFrame 访问器

我们已经看到了 loc 访问器，它使用 DataFrame 索引标签来定位行。

```
In [100]: df.loc['Chris']
Out[100]:
age    22
height  68
Name: Chris, dtype: float64
```

loc 访问器可以与列名结合使用，以按指定顺序返回列的子集。

```
In [101]: df.loc['Chris', ['height', 'age']]
Out[101]:
height   68
age      22
Name: Chris, dtype: float64
```

同样，如果标签只解析为单行，则会得到一个 Series，但如果解析为多行，则会得到一个 DataFrame。您可以通过在列表中指定标签来强制返回 DataFrame。

```
In [102]: df.loc[['Chris'], ['height', 'age']]
Out[102]:
     height  age
name
Chris   68   22
```

iloc 访问器的工作方式与 loc 相同，只是它在切片和值列表中使用行和列索引。

```
In [103]: df.iloc[:2, [0,1]]
Out[103]:
     age  height
name
Joe    18     70
Chris  22     68
```

### at 和 iat DataFrame 访问器





at 和 iat 访问器与 loc 和 iloc 访问器非常相似，只不过它们返回标量值。这也意味着它们只接受标量值键。与 iloc 和 loc 类似，iat 仅使用整数键，而 at 仅使用索引标签和列名。

```
In [104]: df.iat[2, 1]
Out[104]: 64.0
```

```
In [105]: df.at['Chris', 'age']
Out[105]: 22
```

### ix DataFrame 访问器

ix 访问器允许混合整数和标签数据访问。默认行为是查找标签，但如果需要，它会回退到整数位置。在大多数情况下，ix 接受与 loc 和 iloc 相同的参数。

```
In [106]: df.ix[:2, ['height', 'age']]
Out[106]:
    height  age
name
Joe   70   18
Chris  68   22
```

### 使用布尔掩码

之前的所有数据访问方法都要求显式指定位置和标签，或通过切片指定。还有一种更动态的子集数据方法：布尔掩码。布尔掩码只是一个布尔类型的 Series 对象，其包含的项目数与将其应用的 DataFrame 中的行数相同。将掩码应用于 DataFrame 会创建一个新 DataFrame，其中仅包含掩码中为 True 的行。让我们创建一个掩码并将其应用到我们的 DataFrame。

```
In [107]: mask = pd.Series([True, True, False])
```

```
In [108]: mask
Out[108]:
0    True
1    True
2   False
dtype: bool
```

为了使掩码生效，它必须具有与我们应用的 DataFrame 相同的索引标签。因此，我们将掩码索引标签设置为与 DataFrame 索引标签相等。

```
In [109]: mask.index = df.index
```

现在我们可以将掩码应用到我们的 DataFrame。

```
In [110]: df[mask]
```

| | 年龄 | 身高 |
|---|---|---|
| 乔 | 18 | 70 |
| 克里斯 | 22 | 68 |

前一种方法是手动创建掩码的方式，但它演示了在 DataFrame 上使用比较运算符时幕后发生的情况。我们可以使用 Python 比较运算符从 DataFrame 生成掩码。

```
In [111]: mask = df['age'] > 20
```

```
In [112]: mask
```

```
Out[112]:
name
Joe    False
Chris   True
Mandy  False
Name: age, dtype: bool
```

在这种情况下，我们从 DataFrame 生成掩码，因此不需要手动设置索引。现在我们将此掩码应用到我们的 DataFrame。

```
In [113]: df[mask]
```

| | 年龄 | 身高 |
|---|---|---|
| 克里斯 | 22 | 68 |

如果您不需要保存掩码或不需要预先生成掩码，可以将掩码创建和数据访问合并为一行。

```
In [114]: df[df['age'] > 20]
```

| | 年龄 | 身高 |
|---|---|---|
| 克里斯 | 22 | 68 |

如果使用 DataFrame 属性快捷方式访问列，可以进一步简化语法。

```
In [115]: df[df.age > 20]
Out[115]:

 age height
 name
 Chris 22 68
```

如本节开头所述，Pandas 是一个庞大的包，我们只是“初探皮毛”。我们尚未涉及合并 DataFrames、重塑、统计操作等主题。由于 Pandas 不是本书的重点，我们不得不将这些主题留给读者作为练习。在下一节中，我们将探讨如何从 DataFrame 中的数据创建图形。

### 创建图表和图形

Python 中有许多用于绘图和图表的包，但有几个包脱颖而出，成为首选工具。对于静态图像，Matplotlib 通常是首选工具。它可以处理多种不同类型的图表，并对图表的每个部分提供精细的细节控制。然而，由于其功能非常丰富，使用起来可能令人望而生畏。您可以使用基于 Matplotlib 构建的 Pandas DataFrame 绘图功能，快速轻松地进行绘图。

对于 Web 浏览器中的交互式可视化，Bokeh 正在成为 Python 程序员的首选工具。在本节中，我们将查看这些包中每个包的一些简单示例。我们使用 Jupyter 界面来演示图形，因此您可能希望运行 jupyter notebook 来创建看起来如下截图的输出。

### 从 Pandas DataFrame 方法进行绘图

Pandas DataFrame 对象具有用于创建简单图表和图形的内置方法。这些方法使用 Matplotlib 来创建图表，但这些方法为您提供了更易于快速绘图的 API。我们首先使用以下代码生成一些随机数据，然后使用 DataFrame 方法显示数据。

```
import pandas as pd
import numpy as np
%matplotlib inline
plotdata = pd.DataFrame(np.random.randn(10, 3), columns=['A', 'B', 'C'])
```

```
plotdata.plot()
```

<matplotlib.axes._subplots.AxesSubplot at 0x9b29e80>

![](img/69849ce92238e837aae657650debea64_398_0.png)

在截图中的代码中，我们使用了名为 %matplotlib inline 的 IPython 魔法命令。这会告诉 Matplotlib 在笔记本中自动显示输出。然后我们将一些随机数据生成到 DataFrame 中，并使用 plot 方法显示数据。您可以使用 kind 关键字参数更改图表类型。它接受 line、bar、barh、hist、box、kde、density、area、pie、scatter 和 hexbin 等值。如果您在笔记本中执行 plotdata.plot?，将看到该方法的帮助信息。

以下是同一数据绘制的水平堆叠条形图。

![](img/69849ce92238e837aae657650debea64_399_0.png)

Pandas DataFrame 提供的绘图界面适用于快速绘图，并提供相当多的自定义功能。但是，DataFrame 方法仅支持静态图表。对于 Jupyter 笔记本等交互式环境，请考虑使用 Plotly 和 Cufflinks。

### 使用 Plotly 和 Cufflinks 绘制 DataFrame

Plotly 是另一种流行的 Python 绘图包，也适用于多种其他语言。虽然您可以直接使用 Plotly Python 接口，但使用名为 Cufflinks 的附加包绘制 DataFrame 更加容易。Cufflinks 包为 DataFrame 添加了 iplot 方法，其工作方式与 plot 方法非常相似。请注意，在撰写本文时，Plotly 和 Cufflinks 未包含在 Anaconda Python 发行版中，因此您可能需要单独安装它们。

```
import cufflinks as cf
import numpy as np
import pandas as pd

cf.go_offline()

plotdata = pd.DataFrame(np.random.rand(10, 3), columns=['A', 'B', 'C'])
```

```
plotdata.iplot()
```

![](img/69849ce92238e837aae657650debea64_400_0.png)

在前一张截图中的代码中，我们导入 Cufflinks 并使用 go_offline 函数指示 Plotly 不要将图表发布到 Web。然后我们像前面的示例一样生成一些随机数据。在此示例中，我们在 DataFrame 上使用 iplot 方法来绘制数据。

与 plot 方法一样，我们可以使用 kind 参数更改图表类型。在以下代码中，您会看到我们将图表更改为启用堆叠的条形图。

```
import cufflinks as cf
import numpy as np
import pandas as pd
cf.set_config_file(offline=True)
plotdata = pd.DataFrame(np.random.randn(10, 3), columns=['A', 'B', 'C'])
```

```
plotdata.iplot(kind='bar', barmode='stack')
```

![](img/69849ce92238e837aae657650debea64_401_0.png)

对于更自定义的图表，Matplotlib 是大多数 Python 程序员的首选工具。让我们接下来看看它。

### 使用 Matplotlib 创建图形

虽然 Matplotlib 包功能强大，但确实有一定的学习曲线。我们在此进行简单介绍，但深入学习需要一些课后作业。让我们尝试创建与使用 DataFrame 的 plot 方法得到的相同的堆叠条形图。这样，我们可以看到 plot 方法幕后需要做什么。

### 使用 Matplotlib 创建图形

```
import matplotlib.pyplot as plt

width = 1
height = 0.5

p1 = plt.barh(plotdata.index + 0.2, plotdata['A'], height, color='b')
p2 = plt.barh(plotdata.index + 0.2, plotdata['B'], height, color='g')
p3 = plt.barh(plotdata.index + 0.2, plotdata['C'], height, color='r')

plt.yticks(plotdata.index + width / 2, ..., plotdata.index)
plt.legend([p1[0], p2[0], p3[0]], ('A', 'B', 'C'))
```

![](img/69849ce92238e837aae657650debea64_402_0.png)

在前面的代码中，您会看到我们需要分别绘制图表中的每组条形。我们在 Y 轴上使用数据的行标签，在 X 轴上使用每个列（A、B、C）的值。为了堆叠它们，我们必须在 left 关键字参数中给出每个后续条形的起始左侧点。最后，我们设置每个条形的颜色。完成绘图后，我们调整刻度，使索引值居中于条形上，并添加图例。

与 DataFrame plot 方法的简单一行代码相比，Matplotlib 需要更多工作。除非您有特殊要求，否则使用 plot 方法更容易。

如果您要为 Web 创建图形并希望使用交互式工具，请考虑使用 Bokeh。让我们在下一节中快速了解一下它。

### 使用 Bokeh 进行交互式可视化

与 Plotly 类似，Bokeh 是一个用于在 Web 浏览器中创建交互式可视化的 Python 包。我们将绘制折线图和条形图，如同我们



与其他示例中所做的一样。折线图相当简单直接。您可以将 DataFrame 传入 Line 对象，并使用 show 函数显示它。

![](img/69849ce92238e837aae657650debea64_403_0.png)

使用我们现有的数据格式创建堆叠条形图相当具有挑战性。您需要重构数据，使所有列的所有值都位于 DataFrame 的单个列中。列名称必须是另一列中的一个值。这样做的原因是 Bokeh 条形图主要用于进行分组和计算聚合值。因此，我们需要以适合该模型的方式构建数据。

### 结论

如果您过去很少使用 Python，这部分内容可能看起来信息量很大。但希望您已对本书其余部分中使用的 Python 部分有了良好的概览。如前所述，网上有许多 Python 资源，还有许多关于 Python 各个领域的书籍供您探索。

- 1 魔法命令是 IPython 的一部分。它们不包含在标准 Python 中。因此，它们只能在 IPython 解释器或 Jupyter 笔记本的上下文中使用。

## 附录 B：故障排除

- 软件版本问题
- 连接问题
  - 缺少 Linux 库依赖项
  - SAS 线程内核配置不正确
  - 无法导入 _pyXXswat
  - 连接被拒绝
  - 身份验证问题

与任何软件一样，尤其是基于网络的软件，您肯定会遇到问题。我们已在此概述最常见的问题，以便您能尽快开始工作。

### 软件版本问题

使用 SWAT 所需的 Python 包有最低版本要求。如果您从 Continuum Analytics 安装 Python，不应遇到任何问题。但如果您使用现有的 Python 安装，可能需要升级一些 Python 包。SWAT 安装程序定义了最低包版本要求，这应该可以防止软件安装问题。

### 连接问题

由于您需要通过网络连接到某些资源，在尝试入门时可能会遇到问题。还有 C 共享库的依赖项可能会导致一些问题。我们将在此介绍最常见的情况。

### 缺少 Linux 库依赖项

如果在 Linux 上使用 CAS 的二进制接口使用 SWAT，则有一个特定的共享库依赖项，许多 Linux 发行版会安装它，但并非全部：libnuma.so.1。如果缺少所需的共享库，在创建到 CAS 的连接时，您会看到类似以下的错误。

```
In [1]: conn = swat.CAS('server-name.mycompany.com', 5570)
tkBoot failed: Cannot dlopen [tkmk.so] : [libnuma.so.1:
cannot open shared object file: No such file or directory]
```

在这种情况下，可以通过安装 Linux 发行版的 numactl 包来解决依赖项。您也可以将 libnuma.so.1 的副本放入某个目录，并将环境变量 LD_LIBRARY_PATH 设置为指向包所在的目录。建议您请系统管理员安装它，以便随系统更新一起更新。

您的发行版可能未安装其他共享库依赖项。如果是这种情况，您必须确定 Linux 发行版的哪个包包含这些文件并安装它们。

### SAS 线程内核配置不正确

SWAT 包使用 SAS 线程内核系统来处理幕后的大部分繁重工作。它由许多共享库组成，SWAT 必须能够加载这些库才能运行。您的 SWAT 安装程序应将它们放在正确的位置。如果在尝试创建连接时无法找到所需的共享库，将显示以下消息：

```
In [1]: conn = swat.CAS('server-name.mycompany.com', 5570)
tkBoot failed: Cannot Locate [tkmk] in
[/usr/local/lib/swat-tk:
Could not get TK handle
----------------------------------------
----------------------------------------
...
SWATError                                 Traceback (most
recent call last)
<ipython-input-2-d18c0dfd66ee> in <module>()
----> 1 s = swat.CAS('my-cas', 12345)
connection.py in __init__(self, hostname, port, username,
password, session,
                         locale, nworkers, name,
authinfo, protocol, **kwargs)
225 self._sw_error =
clib.SW_CASEError(a2n(soptions)))
226 except SystemError:
--> 227 raise SWATError('Could not create CAS object. Check
your TK path
setting.')
228
229 # Make the connection
SWATError: Could not create CAS object. Check your TK path setting.
```

如果知道线程内核库的位置，可以将名为 TKPATH 的环境变量设置为它们安装所在的目录。请注意，线程内核库应已在 SWAT 包的 lib/platform 目录下为您安装。

### 无法导入 _pyXXswat

如果收到关于无法导入 _pyXXswat 的错误（其中 XX 是 Python 解释器的版本号），这可能意味着您正在尝试连接到 CAS 的二进制接口，但未安装 SWAT C 扩展。以下是错误输出示例：

```
In [1]: conn = swat.CAS('server-name.mycompany.com', 5570)
```

...

在处理上述异常时，发生了另一个异常：

```
ValueError Traceback (most recent call last)
<ipython-input-2-cb8d2ab92685> in <module>()
----> 1 swat.CAS('my-cas', 12345)

connection.py in __init__(self, hostname, port, username, password,
session,
locale, nworkers, name,
authinfo, protocol,
**kwargs)
223 self._sw_error =
rest.REST_CASEError(a2n(soptions))
224 else:
--> 225 self._sw_error =
clib.SW_CASEError(a2n(soptions))
226 except SystemError:
227 raise SWATError('Could not create CAS
object.
Check your TK path
setting.')
```

```
clib.py in SW_CASEError(*args, **kwargs)
84 """ Return a CASEError (importing _pyswat as
needed) """
85 if _pyswat is None:
--> 86 _import_pyswat()
87 return _pyswat.SW_CASEError(*args, **kwargs)
88
```

```
clib.py in _import_pyswat()
43 raise ValueError(('Could not import import
%s. This
is likely due to an '
44 'incorrect SAS TK path
or an error
while loading the SAS
TK
--> 45 subsystem. '
REST
'You can try using the
interface as an
alternative.') %
libname)
46
47
```

ValueError: 无法导入 _py34swat。这可能是由于 SAS TK 路径不正确或在加载 SAS TK 子系统时出错。您可以尝试使用 REST 接口作为替代方案。

并非所有平台都支持 CAS 的二进制接口。如果在安装 SWAT 时未看到特定于平台的安装程序，则只能使用 REST 接口连接到 CAS。要解决此问题，请将 CAS 的端口号更改为服务器的 HTTP 或 HTTPS 端口。

### 连接被拒绝

另一个常见问题是连接被拒绝。以下是此问题的典型消息示例：

```
In [1]: conn = swat.CAS('server-name.mycompany.com', 5570)
ERROR: The TCP/IP tcpSockConnect support routine failed
with error 61 (The connection was refused.).
ERROR: Failed to connect to host 'server-
name.mycompany.com', port 5570.

...

During handling of the above exception, another exception
occurred:

SWATError                         Traceback (most
recent call last)
<ipython-input-3-404a7919d58a> in <module>()
----> 1 conn = swat.CAS('server-name.mycompany.com', 5570)

cas/connection.py in __init__(self, hostname, port,
username,
password, session,
locale, nworkers, name,
authinfo,
protocol, **kwargs)
    259         raise SystemError
    260     except SystemError:
--> 261         raise
        SWATError(self._sw_error.getLastError()
    262
    263     errorcheck(
        self._sw_connection.setZeroIndexedParamet
        self._sw_connection)

SWATError: Could not connect to 'server-
name.mycompany.com' on port 5570.
```

此问题最常见的原因是您没有 CAS



在该主机或端口上运行的服务器。另一个可能的原因是，您的网络有防火墙设置，阻止您访问该主机或端口。

### 身份验证问题

身份验证问题可能由多种原因引起，包括忘记密码或系统管理员故意在计算机上禁用您的帐户。另一种解释是，您尝试使用的身份验证形式可能未在您的服务器上启用。

使用 Authinfo 文件对用户名和密码进行身份验证也可能导致问题。首先，对于 Linux，Authinfo 文件的权限必须设置为所有者可读。对于 Windows，权限必须设置为 Everyone 组不可读。如果文件权限不正确，出于安全原因，该文件无法使用。以下是典型的错误消息：

```
In [1]: conn = swat.CAS('server-name.mycompany.com', 5570)
WARNING: Incorrect permissions on netrc/authinfo file.
----------------------------------------
SystemError                             Traceback (most recent call last)
connection.py in __init__(self, hostname, port, username,
password,
                          session,
                          locale, nworkers, name, authinfo,
protocol, **kwargs)
    256
---> 257
    258         if self._sw_connection is None:
. . .
SWATError: Could not connect to 'server-name.mycompany.com' on port 5570.
```

要解决 Linux 上的问题，请使用 chmod 命令按如下方式分配正确的权限：

```
chmod 0600 ~/.authinfo
```

与 Authinfo 文件相关的另一个问题是，必须显式指定 CAS 服务器的名称（或 IP 地址）。域名无法展开。例如，如果在创建 CAS 连接时使用 server-name.mycompany.com，则 Authinfo 文件中的以下行会导致问题：

```
host server-name port 5570 user username password password
```

server-name 的规范与 server-name.mycompany.com 不匹配。必须在 Authinfo 文件和 CAS 连接参数中指定确切的主机名。

## 索引

### A

- act 参数 233
- 操作类 98-99
- 操作参数
  - 关于 19, 23
  - 嵌套 24-26
  - 移除 92-93
  - 检索 92-93
  - 指定 22-27
- 操作集 (CAS) 5-8, 35-37
- 操作
  - addtable 65-66, 68-70, 75-76
  - amtrain 233
  - bgtreescore 231
  - 检查返回状态 32-35
  - columninfo 54, 94
  - correlation 96
  - crosstab 172-176
  - datapreprocess 176-181
  - distinct 163-166
  - droptable 56
  - dtreescore 225
  - dtreetrain 203-205, 219, 223
  - echo 23-24
  - 异常 38-39
  - 在 CAS 表上执行 11-12
  - fetch 55, 85, 89, 94, 120
  - forestrain 228
  - freq 166-169
  - genmod 201-202
  - getsessopt 57-58
  - glm 188-190
  - histogram 153
  - impute 181-184
  - loadactionset 36
- logistic 212-214
- 解决参数问题 39-41
- save 120
- setsessopt 46-48, 58, 82-83
- summary 55-56, 95-96, 149-152
- tableinfo 54, 94
- topk 169-171
- actionset 参数 19, 23
- 激活函数 231
- 活动 caslib 57-58, 82-83
- activeonadd 参数 58
- add ( + ) 运算符 131
- addtable 操作 65-66, 68-70, 75-76
- alpha 选项 215
- amtrain 操作 233
- Anaconda Python 发行版 1
- & (and) 运算符 130
- arch 参数 233
- 属性接口，使用 105-106 管理参数
- 属性
  - dtypes 110
  - iloc 125, 127-128
  - loc 125, 127-128
  - message 39
  - reason 32
  - response 39
  - results 39
  - severity 32
  - shape 111
  - size 111
  - status 32
  - status_code 32
- 属性，将参数设置为 90-92
- 属性样式语法 31
- Authinfo 文件 16
- 自动类型转换 26

### B

- bgtreescore 操作 231
- 二进制数据类型 57
- 二进制接口，与 REST 接口相比 236-238
- Bokeh 12
- bootstrap 参数 228
- 括号表示法 90-91
- 带括号语法 31
- 分桶技术 179
- BY 语句 217
- 按组处理
  - 关于 136-138
  - 连接分组 139
  - 处理多组分组 143-145
  - 按表名选择结果键 139-142
  - 选择特定分组 142

### C

- CAS
  - 操作结果 28-35
  - 操作集 5-8, 35-37
  - 连接到 15-17
  - 中的数据管理 49-83
  - 数据类型 56-57
  - 在表上执行操作 11-12
  - 帮助 37
  - 安装 3
  - 将数据加载到 9-10
  - 运行操作 8-9, 17-22
  - 会话选项 46-48
- CAS 操作。另请参阅 操作
- CAS 接口。另请参阅 二进制接口
- CAS 表
  - 关于 50, 109
  - 数据处理 134-145
  - 在其中显示数据 55
  - 删除 56
  - 按排序顺序获取数据 120-122
  - 入门 51-58
  - 索引技术 125-134
  - 自省 109-112
  - 迭代 122-124
  - 将数据加载到 53-54
  - 选择数据 125-134
  - 从数据库流式传输数据到 75-77
  - 将数据文件上传到 58-61
  - 从 Pandas DataFrames 上传数据到 62-63
  - 从 URL 上传数据到 61-62
  - 使用类似 DataFrames 的对象 109-120
- 可见性 57
- CASAction 对象 85-93
- CASDataMsgHandler 类 63
- caslibinfo 操作 57
- caslibs
  - 关于 50
  - 活动 57-58, 82-83
  - 创建 82
  - 删除 83
  - 入门 51-58
  - 管理 82-83
  - 可见性 57
- casout 参数 27
- CASResults 类 29
- CASTable 数据，从中创建图表 116-119
- CASTable 对象
  - 入门 93-107
  - 手动创建 98
- CASTable 参数
  - 物化 106-107
  - 设置 99-102
- CASTables
  - 操作接口 98-99
  - 导出到其他格式 119-120
- 分类变量
  - 建模 207-233
  - 汇总 162-176
- cbar 选项 215
- cflev 参数 222
- Char 数据类型 56
- 图表类型 118-119
- 类
  - 操作 98-99
  - CASDataMsgHandler 63
  - CASResults 29
  - Clipboard 63
  - collections.OrderedDict 29
  - CSV 63
  - DBAPI 63
  - Excel 63
  - HTML 63
  - JSON 63
  - OrderedDict 94
  - PandasDataFrame 63
  - SQLQuery 63, 72
  - SQLTable 63, 72
  - Text 63
- "客户端视图" 100
- Clipboard 类 63
- cloglog 链接函数 208
- 关闭连接 14
- collections.OrderedDict 类 29
- 冒号 24
- columninfo 操作 54, 94
- 列
  - 计算列 134-136
  - 遍历 122-124
  - 按标签和位置选择 125-126
- columns 属性 110
- comb 参数 233
- 通信，安全 248
- 创建计算列 134-136
- computedvarsprogram 参数 100
- concat 函数 32
- concat_bygroups 方法 139, 152
- 按组连接 139
- conn 变量 16
- connection 属性 39
- 连接
  - 到 CAS 15-17
  - 关闭 14
  - 到现有会话 247-248
- conn.fetch(...) 87
- 连续变量
  - 建模 185-205
  - 汇总 148-162
- Continuum Analytics (网站) 1
- cooksd 选项 190
- correlation 操作 96
- 相关性 161-162
- count 方法 116
- covratio 选项 190
- crosstab 操作 172-176
- CSS 统计量 149
- CSV 类 63
- Cutpts 技术 179
- CV 统计量 116, 149

### D

- 数据
  - 在 CAS 表中显示 55
  - 动态选择 129-134
  - 按排序顺序获取 120-122
  - 加载 9-10, 53-54
  - 加载到 CAS 表 53-54
  - 在 CAS 中管理 49-83
  - 选择 125-134
  - 按标签和位置选择 127-129
  - 从数据库流式传输到 CAS 表 75-77
  - 从 Pandas DataFrames 上传到 CAS 表 62-63
  - 从 URL 上传到 CAS 表 61-62
- 数据文件，上传到 CAS 表 58-61
- 数据消息处理程序
  - Excel 69-71
  - HTML 64-69
  - PandasDataFrame 71-72
  - 使用 63-77
  - 与数据库一起使用 72-77
  - 编写您自己的 77-82
- 数据转换器，添加 79-82
- 数据类型 56-57
- 数据可视化 12-14
- 数据处理
  - 关于 134
  - 按组处理 136-145
  - 创建计算列 134-136
- 数据库
  - 从中将数据流式传输到 CAS 表 75-77
  - 与之一起使用数据消息处理程序 72-77
- DataFrame 方法 137
- DataFrames 30-32, 109-120
- datapreprocess 操作 176-181
- Date 数据类型 57
- Datetime 数据类型 57
- DATETIME 格式 68
- 日期/时间属性 133
- DBAPI 类 63
- 决策树 217-226





DecQuad 数据类型 56
DecSext 数据类型 56
del_param(s) 方法 104, 152
describe 方法 97, 112–113
describe_option 函数 41–45
描述性统计 148–153
dffits 选项 190
dict 构造函数 24, 27
字典转换 27
difchisq 选项 215
difdev 选项 215
维度约简 176–184
distinct 动作 163–166
分布参数 231
除 (/) 运算符 131
点语法 31
点分隔表示法 89
Double 数据类型 56
droptable 动作 56
dtreescore 动作 225
dtreetrain 动作 203–205, 219, 223
dtypes 属性 110
动态数据选择 129–134

### E

echo 动作 23–24
等距分箱 153
相等 (==) 运算符 131
错误处理 37–38
errorFunc 参数 233
Excel 类 63
Excel 数据消息处理程序 69–71
异常 38–39
在 CAS 表上执行动作 11–12
导出方法 119–120
将 CAS 表导出为其他格式 119–120

### F

fetch 动作 55, 85, 89, 94, 120
带排序顺序获取数据 120–122
森林 226–233

foresttrain 动作 228
freq 动作 166–169
FREQ 过程 173–176

### 函数
- activation 231
- cloglog 链接 208
- concat 32
- describe_option 41–45
- getnext 245
- get_option 41–45
- gridplot 158
- 链接 198
- log 链接 198
- logit 链接 208
- 负 cloglog 链接 208
- option_content 41–45
- probit 链接 208, 212–213
- reset_option 41–45
- set_option 41–45
- str2cas_datetime 实用程序 80
- str2cas_time 实用程序 80
- 实用程序 25
- v1 实用程序 25

### G

广义线性模型 197–202
genmod 动作 201–202
get_dtype_counts 方法 111
get_group 方法 142
getnext 函数 245
get_option 函数 41–45
get_param(s) 方法 88, 92–93
getrow 方法 77–78, 81–82
setsessopt 动作 57–58
GitHub 2
glm 动作 188–190
梯度提升 226–233
大于 (>) 运算符 131
大于或等于 (>=) 运算符 131
gridplot 函数 158
groupby 方法 142
groupby 参数 105, 138

### H

h 选项 190, 214
has_param(s) 方法 93
head 方法 111–112, 121–122

### 帮助
- 针对 CAS 37
- 显示 19

histogram 动作 153
直方图 153–159
HTML 类 63
HTML 数据消息处理程序 64–69

### I

iloc 属性 125, 127–128
导入 SWAT 5–8
impute 动作 181–184
includeBias 参数 233
索引技术 125–134
不等 (!=) 运算符 131
info 方法 97, 111
__init__ 构造函数 77, 81–82

### 安装
- CAS 3
- Python 1
- SAS SWAT 2–3

Int32 数据类型 56
Int64 数据类型 56
整数 26
invoke 方法 243–247
IPython 15–17, 20, 85–87
遍历列和行 122–124
iterrows 方法 124
ix 访问器 128–129

### J

JSON 类 63
Jupyter 笔记本 2

### K

**关键字参数** 参数 22

### L

标签
- 按标签选择列 125–126
- 按标签选择数据 127–129

lasso 参数 231
lcl 选项 190, 214
lclm 选项 190, 214
leafsize 参数 222
小于 (<) 运算符 131
小于或等于 (<=) 运算符 131
likedist 选项 190
线性回归 186–197, 197–205
链接函数 198
loadactionset 动作 36
加载数据 9–10
loadtable 动作 59, 67
loc 属性 125, 127–128
对数链接函数 198
logistic 动作 212–214
逻辑回归 207–217
logit 链接函数 208
Lua 编程语言 24

### M

m 参数 228, 231
Matplotlib 12–13, 117
Max 统计量 116, 149, 183
maxbranch 参数 222
maxlevel 参数 222
MEAN 技术 116, 183
MEDIAN 技术 183
message 属性 39
使用方法接口管理参数 102–104
methodcontinuous 选项 183
methodnominal 选项 183

### 方法
- concat_bygroups 139, 152
- count 116
- DataFrame 137
- del_param(s) 104, 152
- describe 97, 112–113
- export 119–120
- get_dtype_counts 111
- get_group 142
- get_param(s) 88, 92–93
- getrow 77–78, 81–82
- groupby 142
- has_param(s) 93
- head 111–112, 121–122
- info 97, 111
- invoke 243–247
- iterrows 124
- plot 12–13, 117
- probt 116
- set_params 88
- sort_values 121
- stack 150
- string 132–133
- tail 111–112, 121–122
- 与时间相关 134
- upload 53, 58–59, 61–62

MIDRANGE 技术 183
Min 统计量 149, 183
MODE 技术 183

### 建模
- 分类变量 207–233
- 连续变量 185–205

取模 (%) 运算符 131
乘 (*) 运算符 131

### N

N 统计量 149
负 cloglog 链接函数 208
嵌套参数 24–26, 89–90
Netrc 文件 16
神经网络 226–233
NMiss 统计量 116, 149
ntree 参数 228, 231
nTries 参数 233

### O

oob 参数 229
option_content 函数 41–45

### 选项
- alpha 215
- cbar 215
- cooksd 190
- covratio 190
- dffits 190
- difchisq 215
- difdev 215
- h 190, 214
- lcl 190, 214
- lclm 190, 214
- likedist 190
- methodcontinuous 183
- methodnominal 183
- pred 190, 214
- press 190
- reschi 215
- resdev 215
- resid 190
- reslik 215
- resraw 214
- reswork 215
- rstudent 190
- stats 115–116
- stdi 190
- stdp 190
- stdr 190
- stdreschi 215
- stdxbeta 214
- student 190
- ucl 190, 214
- uclm 190, 214
- xbeta 214

| (或) 运算符 130
OrderedDict 类 94
普通线性回归的扩展 197–205
out 变量 28–29

### P

Pandas DataFrame 9, 12, 62–63
PandasDataFrame 类 63
PandasDataFrame 数据消息处理程序 71–72

### 参数
- act 233
- action 19, 22–27, 92–93
- actionset 19, 23
- activeonadd 58
- arch 233
- bootstrap 228
- casout 27
- CASTable 99–102, 106–107
- cflev 222
- comb 233
- computedvarsprogram 100
- distribution 231
- errorFunc 233
- groupby 105, 138
- includeBias 233
- lasso 231
- leafsize 222
- m 228, 231
- 使用属性接口管理 105–106
- 使用方法接口管理 102–104
- maxbranch 222
- maxlevel 222
- nested 24–26, 89–90
- ntree 228, 231
- nTries 233
- oob 229
- pop 91
- prune=True|False 222
- responsefunc= 239–243
- resultfunc= 239–243
- ridge 231
- scalar 27
- seed 228, 231
- 作为属性设置 90–92
- sortby 91, 120
- subsamplerate 231
- targetAct 233
- targetComb 233
- varimp=True|False 222
- verbose 19, 23
- vote='majority' 228
- vote='prob' 228

百分位数 159–161
句点 (.) 90
pip 工具 2
平台 2
plot 方法 12–13, 117
从 CASTable 数据创建图表 116–119

pop 参数 91

### 位置
- 按位置选择列 125–126
- 按位置选择数据 127–129

幂 (**) 运算符 25–26, 66, 131
pred 选项 190, 214
press 选项 190
probit 链接函数 208, 212–213
probt 方法 116
ProbT 统计量 149
prune=True|False 参数 222
Python 1

### Q

分位数技术 179

### R

RANDOM 技术 183
reason 属性 32
回归树 202–205

### 回归
- 线性 186–197
- 线性，普通线性回归的扩展 197–205
- 逻辑回归 207–217

reschi 选项 215
resdev 选项 215
reset_option 函数 41–45
resid 选项 190
reslik 选项 215
解决 CAS 动作参数问题 39–41
response 属性 39
responsefunc= 参数 239–243
resraw 选项 214
REST 接口 63, 236–238
按表名选择结果键 139–142
结果处理工作流 238–247
resultfunc= 参数 239–243
results 属性 39
reswork 选项 215
检查 CAS 动作的返回状态 32–35
ridge 参数 231
遍历行 122–124

rstudent 选项 190
运行 CAS 动作 8–9, 17–22

### S

SAS SWAT，安装 2–3
save 动作 120
scalar 参数 27
安全通信 248
seed 参数 228, 231
SELECT 语句 74
set_option 函数 41–45
set_params 方法 88
setsessopt 动作 46–48, 58, 82–83
severity 属性 32
shape 属性 111
size 属性 111
带排序顺序获取数据 120–122
sortby 参数 91, 120
sort_values 方法 121
Spyder IDE 2
SQLite 数据库 75
SQLQuery 类 63, 72
SQLTable 类 63, 72
stack 方法 150
描述性统计 148–153
stats 选项 115–116
status 属性 32
status_code 属性 32
Std 统计量 116, 149
StdErr 统计量 116, 149
stdio 选项 190
stdp 选项 190
stdr 选项 190
stdreschi 选项 215
stdxbeta 选项 214
str2cas_datetime 实用函数 80
str2cas_time 实用函数 80
将数据库中的数据流式传输到 CAS 表 75–77
字符串方法 132–133
字符串 26
student 选项 190





- subsamplerate 参数 231
- subtract (-) 运算符 131
- Sum 统计量 116, 149
- 汇总
  - 类别变量 162-176
  - 连续变量 148-162
- 汇总操作 55-56, 95-96, 149-152
- SWAT
  - 导入 5-8
  - 选项 41-45
- swat.options 对象 44-45
- 语法 24

### T

- 表名，按结果键选择 139-142
- tableinfo 操作 54, 94
- 表。参见 CAS 表
- tail 方法 111-112, 121-122
- targetAct 参数 233
- targetComb 参数 233
- 测试连接 3
- Text 类 63
- Time 数据类型 57
- 与时间相关的方法 134
- topk 操作 169-171
- 转换变量 176-184
- TValue 统计量 116, 149

### U

- ucl 选项 190, 214
- uclm 选项 190, 214
- upload 方法 53, 58-59, 61-62
- URL，从 URL 上传数据到 CAS 表 61-62
- USS 统计量 116, 149
- 实用函数 25

### V

- VALUE 技术 183
- Var 统计量 116, 149
- Varbinary 数据类型 57
- Varchar 数据类型 57
- 变量分箱 177-181
- 变量填充 181–184
- 变量
  - 关于 79
  - 类别 162–176, 207–233
  - 连续 148–162, 185–205
  - 转换 176–184
- varimp=True|False 参数 222
- verbose 参数 19, 23
- 版本，Python 1
- 可见性，caslib 和 CAS 表的 57
- vl 实用函数 25
- vote = 'majority' 参数 228
- vote = 'prob' 参数 228

### W

- WHERE 子句 74

### X

- xbeta 选项 214

## 内容

- 1. 前言
- 2. 关于本书
- 3. 关于这些作者
- 4. 第 1 章：安装 Python、SAS SWAT 和 CAS
- 5. 安装 Python
- 6. 安装 SAS SWAT
- 7. 安装 CAS
- 8. 建立您的第一个连接
- 9. 结论
- 10. 第 2 章：从 Python 使用 CAS 的十分钟指南
- 11. 导入 SWAT 并建立连接
- 12. 运行 CAS 操作
- 13. 加载数据
- 14. 在 CAS 表上执行操作
- 15. 数据可视化
- 16. 关闭连接
- 17. 结论
- 18. 第 3 章：将 Python 与 CAS 结合使用的基础知识
- 19. 连接到 CAS
- 20. 运行 CAS 操作
  - 1. 指定操作参数
  - 2. CAS 操作结果
  - 3. 使用 CAS 操作集
- 21. 详细信息
  - 1. 获取帮助
  - 2. 处理错误
  - 3. SWAT 选项
  - 4. CAS 会话选项
- 22. 结论
- 23. 第 4 章：在 CAS 中管理您的数据
- 24. 概述
- 25. Caslibs 和 CAS 表入门
- 26. 将数据文件上传到 CAS 表
- 27. 从 URL 将数据上传到 CAS 表
- 28. 从 Pandas DataFrame 将数据上传到 CAS 表
- 29. 使用数据消息处理程序
  - 1. HTML 数据消息处理程序
  - 2. Excel 数据消息处理程序
  - 3. PandasDataFrame 数据消息处理程序
  - 4. 将数据消息处理程序与数据库结合使用
- 30. 编写您自己的数据消息处理程序
  - 1. 变量定义详细信息
  - 2. 添加数据转换器
- 31. 管理 Caslibs
  - 1. 创建 Caslib
  - 2. 设置活动 Caslib
  - 3. 删除 Caslib
- 32. 结论
- 33. 第 5 章：CASAction 和 CASTable 对象
- 34. CASAction 对象入门
  - 1. 设置嵌套参数
  - 2. 将参数设置为属性
  - 3. 检索和删除操作参数
- 35. CASTable 对象初步
  - 1. 手动创建 CASTable 对象
  - 2. CASTable 操作接口
  - 3. 设置 CASTable 参数
  - 4. 使用方法接口管理参数
  - 5. 使用属性接口管理参数
  - 6. 实体化 CASTable 参数
- 36. 结论
- 37. 第 6 章：使用 CAS 表
- 38. 将 CASTable 对象用作 DataFrame
  - 1. CAS 表内省
  - 2. 计算简单统计量
  - 3. 从 CASTable 数据创建图表
  - 4. 将 CASTables 导出为其他格式
- 39. 排序、数据选择和迭代
  - 1. 按排序顺序获取数据
  - 2. 遍历列和行
  - 3. 索引和选择数据的技术
- 40. 即时数据整理
  - 1. 创建计算列
  - 2. BY 组处理
- 41. 结论
- 42. 第 7 章：数据探索和汇总统计
- 43. 概述
- 44. 汇总连续变量
  - 1. 描述性统计
  - 2. 直方图
  - 3. 百分位数
  - 4. 相关性
- 45. 汇总类别变量
  - 1. 不同值计数
  - 2. 频数
  - 3. Top K
  - 4. 交叉表
- 46. 变量转换和降维
  - 1. 变量分箱
  - 2. 变量填充
- 47. 结论
- 48. 第 8 章：建模连续变量
- 49. 线性回归
- 50. 普通线性回归的扩展
  - 1. 广义线性模型
  - 2. 回归树
- 51. 结论
- 52. 第 9 章：建模类别变量
- 53. 逻辑回归
- 54. 决策树
- 55. 梯度提升、随机森林和神经网络
- 56. 结论
- 57. 第 10 章：高级主题
- 58. 二进制与 REST 接口
  - 1. 二进制接口
  - 2. REST 接口
  - 3. 各接口的优缺点
- 59. 结果处理工作流
  - 1. 简便方法
  - 2. 使用响应和结果回调函数
  - 3. 同时处理多个会话的响应
- 60. 连接到现有会话
- 61. 安全通信
- 62. 结论
- 63. 附录 A：Python 速成课程
- 64. IPython 和 Jupyter
- 65. 数据类型和集合
  - 1. 数值数据类型
  - 2. 字符数据类型
  - 3. 布尔值
  - 4. 列表和元组
  - 5. 其他类型
- 66. 流程控制
  - 1. 条件代码
  - 2. 循环
- 67. 函数
- 68. 类和对象
- 69. 异常
- 70. 上下文管理器
- 71. 使用 Pandas 包
  - 1. 数据结构
  - 2. 数据选择
- 72. 创建图表
  - 1. 从 Pandas DataFrame 方法绘图
  - 2. 使用 Plotly 和 Cufflinks 绘制 DataFrames
  - 3. 使用 Matplotlib 创建图形
  - 4. 使用 Bokeh 进行交互式可视化
- 73. 结论
- 74. 附录 B：故障排除
- 75. 软件版本问题
- 76. 连接问题
  - 1. 缺少 Linux 库依赖项
  - 2. SAS 线程内核配置不正确
  - 3. 无法导入 _pyXXSwat
  - 4. 连接被拒绝
  - 5. 身份验证问题
- 77. 索引

## 目录

- 前言 10
- 关于本书 12
- 关于这些作者 16
- 第 1 章：安装 Python、SAS SWAT 和 CAS 18
  - 安装 Python 18
  - 安装 SAS SWAT 19
  - 安装 CAS 21
  - 建立您的第一个连接 21
  - 结论 21
- 第 2 章：从 Python 使用 CAS 的十分钟指南 22
  - 导入 SWAT 并建立连接 22
  - 运行 CAS 操作 28
  - 加载数据 29
  - 在 CAS 表上执行操作 31
  - 数据可视化 34
  - 关闭连接 36
  - 结论 36
- 第 3 章：将 Python 与 CAS 结合使用的基础知识 38
  - 连接到 CAS 38
  - 运行 CAS 操作 41
  - 指定操作参数 50
  - CAS 操作结果 58
  - 使用 CAS 操作集 69
  - 详细信息 73
    - 获取帮助 73
    - 处理错误 74
    - SWAT 选项 79
    - CAS 会话选项 86
  - 结论 89
- 第 4 章：在 CAS 中管理您的数据 90
  - 概述 91
  - Caslibs 和 CAS 表入门 92
  - 将数据加载到 CAS 表中 95
  - 在 CAS 表中显示数据 98
  - 计算简单统计量 99
  - 删除 CAS 表 100
  - CAS 数据类型 100
  - Caslib 和 CAS 表可见性 101
  - 活动 Caslib 101
  - 将数据文件上传到 CAS 表 103
  - 从 URL 将数据上传到 CAS 表 107
  - 从 Pandas DataFrame 将数据上传到 CAS 表 108
  - 使用数据消息处理程序 110
    - HTML 数据消息处理程序 111
    - Excel 数据消息处理程序 117
    - PandasDataFrame 数据消息处理程序 120
    - 将数据消息处理程序与数据库结合使用 121
  - 编写您自己的数据消息处理程序 129
    - 变量定义详细信息 131
    - 添加数据转换器 132
  - 管理 Caslibs 136
    - 创建 Caslib 136
    - 设置活动 Caslib 137
    - 删除 Caslib 138
  - 结论 138
- 第 5 章：CASAction 和 CASTable 对象 139
  - CASAction 对象入门 140
    - 设置嵌套参数 145
    - 将参数设置为属性 146
    - 检索和删除操作参数 149
  - CASTable 对象初步 151
    - 手动创建 CASTable 对象 157
    - CASTable 操作接口 158
    - 设置 CASTable 参数 160
    - 使用方法接口管理参数 164
    - 使用属性接口管理参数 168
    - 实体化 CASTable 参数 170





## 结论 172

## 第 6 章：使用 CAS 表 173

### 将 CASTable 对象用作 DataFrame 173

### CAS 表内省 174

### 计算简单统计量 177

### 从 CASTable 数据创建图表 183

### 将 CASTable 导出为其他格式 187

### 排序、数据选择和迭代 189

#### 按排序顺序获取数据 189

#### 遍历列和行 192

#### 索引和选择数据的技术 195

### 即时数据处理 209

#### 创建计算列 209

#### BY 组处理 212

### 结论 224

## 第 7 章：数据探索和汇总统计 226

### 概述 226

### 汇总连续变量 227

#### 描述性统计 227

#### 直方图 234

#### 百分位数 243

#### 相关性 246

### 汇总分类变量 248

#### 不同值计数 248

#### 频数 253

#### Top K 257

#### 交叉表 261

### 变量转换和降维 268

#### 变量分箱 269

#### 变量插补 275

#### 结论 280

## 第 8 章：建模连续变量 281

### 线性回归 283

### 普通线性回归的扩展 299

### 广义线性模型 300

### 回归树 307

### 结论 311

## 第 9 章：建模分类变量 312

### 逻辑回归 313

### 决策树 327

### 梯度提升、随机森林和神经网络 341

### 结论 351

## 第 10 章：高级主题 353

### 二进制接口与 REST 接口 353

- 二进制接口 354
- REST 接口 354
- 各接口的优缺点 355

### 结果处理工作流 356

- 简单方法 356
- 使用响应和结果回调函数 357
- 同时处理多个会话的响应 362

### 连接到现有会话 367

### 安全通信 369

### 结论 369

## 附录 A：Python 速成课程 370

### IPython 和 Jupyter 371

### 数据类型和集合 373

- 数值数据类型 373
- 字符数据类型 373
- 布尔值 375
- 列表和元组 375
- 其他类型 379

### 流程控制 379

- 条件代码 379
- 循环 380

### 函数 384

### 类和对象 387

### 异常 389

### 上下文管理器 390

### 使用 Pandas 包 391

- 数据结构 391
- 数据选择 393

### 创建图表和图形 398

- 从 Pandas DataFrame 方法绘图 398
- 使用 Plotly 和 Cufflinks 绘制 DataFrames 400
- 使用 Matplotlib 创建图形 402
- 使用 Bokeh 进行交互式可视化 403

### 结论 405

## 附录 B：故障排除 406

### 软件版本问题 406

### 连接问题 406

- 缺少 Linux 库依赖项 406
- SAS 多线程内核配置不正确 407
- 无法导入 _pyXXswat 408
- 连接被拒绝 410
- 身份验证问题 411

## 索引 413

