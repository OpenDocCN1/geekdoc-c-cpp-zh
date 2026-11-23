

![](img/4b094f2fedf2a850ca45ab75a3c83389_854_0.png)

### 图 28-1

在 Server Explorer 中的 Azure 节点下方，你会看到一个 HDInsight 节点。展开该节点将显示你订阅中的所有 HDInsight 部署。可以进一步展开每个部署，以显示与群集关联的数据库、存储和日志文件。

通过 Server Explorer 的管理功能相对有限。例如，你无法通过 Server Explorer 创建 HDInsight 群集，但如果你知道群集的连接 URL、存储名称、密钥和管理员凭据，可以连接到现有群集。此过程通过右键单击 HDInsight 节点，并从上下文菜单中选择“添加 HDInsight 群集”选项来启动。

如果右键单击现有群集，你有多种选择。从管理角度来看，可以选择通过 Azure Portal 管理群集，方法是选择“在 Azure Portal 中管理群集”选项。你可以运行 Hive 查询或查看群集中当前运行的作业。

对于单个 Hive 数据库，你可以通过 Server Explorer 创建表。右键单击数据库并选择“创建表”菜单选项。将显示图 28-2 中所示的脚本设计器。

![](img/4b094f2fedf2a850ca45ab75a3c83389_855_0.png)

### 图 28-2

此设计器用于创建在 Hive 中创建表的 HQL（Hive 查询语言）语句。如屏幕下半部分所示，HQL 的语法与 T-SQL 类似。屏幕上半部分为部分选项提供了可视参考，但如果你具备相关技能，始终可以直接编写 HQL。在顶部，你可以定义表中出现的列和数据类型，为表命名，并指示表是外部表（作为文件存储在文件系统中）还是仅保留在数据库中。在高级设置下，你可以选择文件格式（选项为文本文件），并指定字段（或列）、集合（或行）和映射键分隔符。创建新表后，它将出现在数据库的表列表中。如果右键单击其中任何表，可以在网格中查看表的前 100 行，如图 28-3 所示。

| hivesampletable.clientid | hivesampletable.querytime | hivesampletable.market | hivesampletable.deviceplatform | hivesampletable.devicemake | hivesampletable.devicemodel | hivesampletable.state |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 8 | 18:54:20 | en-US | Android | Samsung | SCH-i500 | 加利福尼亚 |
| 23 | 19:19:44 | en-US | Android | HTC | Incredible | 宾夕法尼亚 |
| 23 | 19:19:47 | en-US | Android | HTC | Incredible | 宾夕法尼亚 |
| 28 | 01:37:50 | en-US | Android | Motorola | Droid X | 科罗拉多 |
| 28 | 00:53:31 | en-US | Android | Motorola | Droid X | 科罗拉多 |
| 28 | 00:53:50 | en-US | Android | Motorola | Droid X | 科罗拉多 |
| 28 | 16:44:21 | en-US | Android | Motorola | Droid X | 犹他州 |
| 28 | 16:44:41 | en-US | Android | Motorola | Droid X | 犹他州 |
| 28 | 01:37:19 | en-US | Android | Motorola | Droid X | 科罗拉多 |
| 30 | 17:19:36 | en-US | RIM OS | RIM | 9650 | 马萨诸塞州 |
| 30 | 17:17:18 | en-US | RIM OS | RIM | 9650 | 马萨诸塞州 |
| 30 | 17:16:40 | en-US | RIM OS | RIM | 9650 | 马萨诸塞州 |
| 43 | 00:44:46 | en-US | RIM OS | RIM | 9330 | 马萨诸塞州 |
| 45 | 20:44:41 | en-US | RIM OS | RIM | 9330 | 马萨诸塞州 |
| 45 | 21:24:03 | en-US | Android | Samsung | SCH-i500 | 加利福尼亚 |
| 45 | 21:08:43 | en-US | Android | Samsung | SCH-i500 | 伊利诺伊州 |
| 45 | 20:01:50 | en-US | Android | Samsung | SCH-i500 | 新泽西州 |
| 49 | 03:05:50 | en-US | Android | LG | VS740 | 纽约州 |
| 59 | 01:23:42 | en-US | Android | LG | VS660 | 内华达州 |

### 图 28-3

## 创建 Hive 应用程序

数据分析和处理工作负载包含若干可供使用的项目模板。使用“文件” > “新建” > “项目”打开“新建项目”对话框。然后在左侧导航到 Azure Data Lake > HIVE (HDInsight)。你应该会看到图 28-4 中所示的对话框。

![](img/4b094f2fedf2a850ca45ab75a3c83389_857_0.png)

### 图 28-4

有一个 Hive 示例模板可供你试用，但对于此示例，请选择 Hive 应用程序。为项目指定名称和位置，然后单击“确定”。

生成的项目相当简陋，如图 28-5 所示。除了默认打开的 HQL 文件外，别无他物。

![](img/4b094f2fedf2a850ca45ab75a3c83389_858_0.png)

### 图 28-5

HQL 文件是工作所在之处。在大多数情况下，Hive 项目实际上是你希望针对特定 HDInsight 群集运行的脚本的容器。将以下脚本添加到 Script.Hql 文件中：

```
set hive.execution.engine=tez;
DROP TABLE log4jLogs;
CREATE EXTERNAL TABLE log4jLogs (t1 string, t2 string, t3
string,
t4 string, t5 string, t6 string, t7 string)
ROW FORMAT DELIMITED FIELDS TERMINATED BY ' '
STORED AS TEXTFILE LOCATION '/example/data/';
SELECT t4 AS sev, COUNT(*) AS count FROM log4jLogs
WHERE t4 = '[ERROR]' AND
INPUT__FILE__NAME LIKE '%.log'
GROUP BY t4;
```

此脚本将用于演示 Hive 查询的基本执行以及查看可用的不同输出。该查询的功能相对简单。首先，它会删除名为 log4jLogs 的表。接下来，它会创建同名的外部表。该表定义了多个字符串列，每个列由空格分隔。该表的源是 /example/data/ 中的文本文件。此目录随通用 HDInsight 群集一起提供，包含一个名为 sample.log 的文件，该文件由 log4j（一种 Java 日志记录引擎）生成。

为了明确起见，创建外部数据会将表的元数据添加到 HDInsight 中，该元数据包含对源链接的引用。外部表在此过程中不会被修改。相应地，`DROP TABLE` 语句仅删除元数据。底层文件保持不变。

要提交查询以执行，只需单击“提交”按钮。这会将语句作为批处理提交到 HDInsight 进行执行。可通过在“提交”按钮右侧的下拉列表中选择所需目标，更改作业提交到的特定群集。

如果查询稍微复杂一些，则不只是单击“提交”，你可以单击“提交”右侧的下拉列表。这将公开“高级”选项，为提交提供更多选项。图 28-6 中所示的对话框说明了可用选项。

![](img/4b094f2fedf2a850ca45ab75a3c83389_859_0.png)

### 图 28-6

你可以指定提供给 HDInsight 的脚本名称、命令行参数、脚本可访问的一组键/值对，以及用于存放作业状态信息的目录。

作业提交后，将出现作业摘要屏幕，类似于图 28-7 中所示的内容。

![](img/4b094f2fedf2a850ca45ab75a3c83389_860_0.png)

### 图 28-7

作业运行时，作业状态将从初始化变为运行，再变为完成。完成后，你可以访问多种不同的输出选项。首先，要查看批处理执行的结果，请单击底部的“作业输出”链接。示例查询的结果如图 28-8 所示。为了明确起见（因为输出中出现了单词“ERROR”），原始查询旨在解析日志文件，并统计字符串 [ERROR] 作为任何扩展名为 .log 的文件中任何行内第四个单词出现的次数。你可以单击“下载文件”按钮下载这些结果。

![](img/4b094f2fedf2a850ca45ab75a3c83389_861_0.png)

### 图 28-8

图 28-7 中的“作业查询”链接将带你进入作为此作业一部分执行的语句批次。“作业日志”链接显示批处理执行时生成的日志。“查看 YARN 日志”链接将生成 YARN 日志，并将其存储在与 HDInsight 群集关联的存储帐户中。

## 创建 Pig 应用程序

在创建不同的 HDInsight 应用程序时，你会发现基本流程是相同的。变化的是用于定义在 HDInsight 中执行的作业的语言。Apache Pig 应用程序是一个很好的示例，尽管它只有足够多的额外功能，即使你只编写 Hive 查询，也值得一看。

项目的创建与 Hive 应用程序几乎相同。区别在于，在“新建项目”对话框中，你不是选择 Hive > Hive 应用程序，而是选择 Pig > Pig 应用程序。生成的项目同样简陋，但生成的是 script.pig 文件，而不是 script.hql 文件。

将以下代码添加到文件中：

```
LOGS = LOAD 'wasbs://example/data/sample.log';
LEVELS = foreach LOGS generate
REGEX_EXTRACT($0, ' (TRACE|DEBUG|INFO|WARN|ERROR|FATAL) ',

```

