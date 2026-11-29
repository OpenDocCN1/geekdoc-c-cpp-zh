
- 简单索引基于表中的单个列构建，并且**必须命名**得与该列一致。
- 复合索引基于表中的多个列构建，并且可以带有任何 SAS 允许的名称。

## SQL 优化器

- SQL 优化器将自动评估处理 SQL 查询的最具成本效益的方法。
- 当在 PROC SQL 调用语句中添加 _METHOD 时，SQL 优化器的执行计划会写入 SAS 日志。
- 当在 PROC SQL 调用语句中添加 MSGLEVEL=I 时，SQL 优化器选择的索引会写入 SAS 日志。
- 可以使用 IDXWHERE 选项指示 SQL 优化器使用索引。IDXNAME 选项指示 SQL 优化器使用特定索引。这些选项不能用于覆盖有关索引使用的规则。
- 会评估多种连接方法，包括哈希连接、合并连接和索引连接。只有当连接列中的一个或两个存在索引时，才会考虑索引连接。哈希连接要求至少一个表足够小，可以完全加载到内存中。连接方法会在执行计划中指明。
- 在复合索引中，列的顺序很重要，因为只有当此类索引的第一列包含在 WHERE 或 HAVING 子句中时，SQL 优化器才能选择该索引。

## ALTER 语句

- 表创建后，可以使用 ALTER 语句向其中添加其他列或列修饰符。表中的列也可以删除。

## INSERT 语句

- INSERT 语句用于向现有表添加一行或多行新数据。数据可以从现有表中选择，也可以直接添加。

## UPDATE 语句

- UPDATE 语句用于修改表中某列的现有值。可以使用相同的值或表达式更新整列。或者，更新操作可以仅对选定的行完成。

## DELETE 语句

- DELETE 语句用于删除表中的一行或多行。

## DROP 语句

- DROP 语句用于删除表、索引或视图。它会消除 SAS 系统内对该对象的所有引用。

## SAS/ACCESS 和 SQL Pass-Through Facility 用户

- 这里介绍的语句可应用于关系数据库系统中存储的表和视图。然而，并非所有 SQL 产品都支持所示的语法，也不允许相同的选项。本章包含有关在 RDBMS 中使用这些语句的部分详细信息。附录 C“数据库用户信息”包含更多信息。
- CREATE view 语句的 USING 子句可以引用数据库位置。每次访问该视图时都会建立与数据库的连接。
- 执行表维护语句需要适当的数据库权限。

## 第 7 章：构建交互式应用程序

### 验证 SQL 语句

- VALIDATE 语句可用于检查 PROC SQL SELECT 语句的语法，而无需运行该语句。

### 使用宏变量

- 可以将从 SELECT 语句检索到的变量赋给 INTO 子句中列出的一个或多个宏变量。然后，这些宏变量可用作宏程序的输入参数。

### 自动宏变量

- PROC SQL 会填充若干自动宏变量，这些变量可用于生成有意义的错误消息，或作为控制循环的输入参数。

### 屏幕控制语言（SCL）

- 可以从 SQL 生成的交互式窗口将参数传递给宏程序或 PROC SQL 语句。
- FRAME 组件（例如 SCL 列表）可以从 PROC SQL 语句或数据字典表中获取其值。

### htmsQL

- 使用 htmsQL 可以将 PROC SQL 语句并入 HTML 网页。
- 每个 htmsQL 输入文件包含一个或多个节，其中的 SQL 语句包含在查询节和更新节中。SAS/SHARE 服务器处理 htmsQL 输入文件中包含的所有 SQL 语句。

### 字典表

- SAS 维护一组动态视图作为数据字典，这些视图包含有关 SAS 会话期间可用的所有表、视图和数据集的信息。
- 可以查询字典表，以基于用户输入的参数为程序获取表或列的名称和属性。

### SAS/ACCESS 和 SQL Pass-Through Facility 用户

- 使用 SAS/ACCESS 和 SQL Pass-Through Facility 时，会为其他自动宏变量赋值。附录 C“数据库用户信息”中讨论了这些变量。
- 字典表还提供有关 SAS 会话期间可用的数据库中存储的表和视图的信息。

## 第 8 章：版本 9 中的 PROC SQL 增强功能

### PROC SQL 选项

- 已引入 THREADS 选项，以便在 PROC SQL 中对排序操作进行并行处理。
- 可以使用 BUFNO 选项设置可用于处理 SAS 数据集或表的缓冲区数量。可以使用 BUFSIZE 选项设置永久缓冲区页面大小。

### 输出交付系统（ODS）

- ODS 已得到增强，可为 PROC SQL 和其他 SAS 过程提供更多自定义报表格式。
- DOCUMENT 目标语句提供了一种能力，可以在不重新运行 SAS 过程的情况下，有选择地控制输出哪些结果以及输出格式的性质。
- TEMPLATE 过程可用于创建样式模板，这些模板应用于由 SQL 过程或其他 SAS 过程生成的报表。

### SELECT 子句

- 可以将 TRANSCODE 选项作为列修饰符添加，以转换或重新映射字符。

### FROM 子句

- FROM 子句现在可以包含物理文件名，而不是使用 libref 和 tablename 的传统两级限定符。

### 函数

- 提供了一种名为 SUBSTRN 的新子字符串函数，它允许结果长度为零。SUBSTR 函数仍然可用。

### 创建和管理表与视图

- 格式名称的长度已增加：字符格式和数值格式分别增加到 32 个字符和 31 个字符。

### 宏变量

- 宏变量名称现在可以包含前导零。

### 字典表

- 已引入若干新的字典表，其中许多包含有关约束的信息。

### SAS/ACCESS 接口

- 已引入两个新选项，用于协助优化连接。MULTI_DATASRC_OPT 和 DBMASTER 选项都旨在优化无法传递到数据库进行处理的连接。在每种情况下，用户都可以向 SQL 优化器提供信息，以帮助确定最具成本效益的处理方法。
- DBSLICE 和 DBSLICEPARM 选项提供线程化读取功能。

## 参考文献

- 美国国家标准学会。瑞士日内瓦。www.ansi.org。
- ANSI INCITS 135-1992 (R1998) *信息系统——数据库语言——SQL*（包括 ANSI X3.168-1989）（原 ANSI X3.135-1992 (R1998)）。
- Codd, E. F. 1970。“大型共享数据库的关系数据模型。” *ACM 通讯* 13(6): 377-387。
- INCITS/ISO/IEC 9075-2-2003 *信息技术——数据库语言——SQL——第 2 部分：基础（SQL/Foundation）*。
- INCITS/ISO/IEC 9075-2-1999-技术勘误 1 *信息技术——数据库语言——SQL——第 2 部分：基础（SQL/Foundation）——技术勘误 1:2000（原 ANSI/ISO/IEC 9075-2-1999：技术勘误 1:2000）*。
- INCITS/ISO/IEC 9075-2-1999/Amd1-2001 *信息技术——数据库语言——SQL——第 2 部分：基础（SQL/Foundation）——修正案 1：联机分析处理（SQL/OLAP）（ANSI/ISO/IEC 9075-2-1999 的补充）（原 ANSI/ISO/IEC 9075-2:1999/Amd1:2001）*。
- SAS Institute Inc. 1989。*SAS SQL 过程指南：用法与参考，版本 6*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 1990。*SAS 语言参考：概念，版本 8*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 1990。*SAS 过程指南，版本 8，第 3 版*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 2000。*SAS 技术支持文档 TS-320：深入 PROC SQL 的查询优化器*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 2000。*SAS 技术支持文档 TS-554：SQL 连接——详述与概述*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 2000。*SAS SQL 过程用户指南，版本 8*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 1999。*SAS/STAT 用户指南，版本 8*。北卡罗来纳州卡里：SAS Institute Inc.。
- SAS Institute Inc. 2000。*SAS SQL 查询窗口用户指南，版本 8*。北卡罗来纳州卡里：SAS Institute Inc.。

