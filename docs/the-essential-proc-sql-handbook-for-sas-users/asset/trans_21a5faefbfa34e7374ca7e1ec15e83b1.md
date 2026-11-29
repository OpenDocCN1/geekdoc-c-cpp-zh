
## PROC SQL 实用手册

面向 SAS 用户

Katherine Prairie

![](img/7f8c1489153dfbbd285318e55a852e80_0_0.png)

## 在线示例——本书示例触手可及

### 配套网站

你可以通过链接到本书的配套网站来访问本书的示例程序：support.sas.com/companionsites。选择书名以显示其配套网站，然后选择“示例代码”以显示本书所含的 SAS 程序。

### 匿名 FTP

你可以使用匿名 FTP 下载 ASCII 文件和二进制文件（传输格式的 SAS 数据集库）。要使用匿名 FTP，请连接到 FTP.SAS.COM，并在提示时输入以下响应：

```
Name (ftp.sas.com:user-id): anonymous
Password: <your e-mail address>
```

登录后，将一个或多个示例程序文件下载到你的本地目录：

```
get /pub/publications/A##### <your-local-filename>
(for ASCII files) or
get /pub/publications/B##### <your-local-filename>
(for binary files)
```

其中 ##### 是出现在书籍封面上的 5 位订单号。如果你需要所有可用示例文件的列表，请下载文件 /pub/publications/index。

### SASDOC-L 邮件列表服务

通过 SASDOC-L 邮件列表服务，你可以下载本书示例程序的 ASCII 文件。订阅 SASDOC-L 后，当一本新书的示例程序可用时，你还会收到通知。

要订阅 SASDOC-L，请向 LISTSERV@VM.SAS.COM 发送一封主题行为空白的电子邮件。邮件正文应为

```
SUBSCRIBE SASDOC-L <firstname lastname>
```

要下载某本书的文件，请将此消息发送至 SASDOC-L@VM.SAS.COM：

```
get A##### examples sasdoc-l
```

其中 ##### 是出现在书籍封面上的 5 位订单号。

### 意见或问题？

如果你对本书有意见或问题，可以通过 SAS 联系作者：

**邮寄：** SAS Institute Inc.  
SAS Press  
收件人：<作者姓名>  
SAS Campus Drive  
Cary, NC 27513

**电子邮件：** saspress@sas.com

**传真：** (919) 531-9439

请在通信中附上书名。

请参阅本书最后几页，了解可通过 **SAS Press** 获得的完整书目，或访问 support.sas.com/pubs。

## 专家评价

> “Katherine 针对整个行业对 SAS® 的需求，贡献了一本备受期待的参考书，从初学者到专家都能从中受益。她以娴熟的技巧将复杂的主题简化为分步格式，同时用易于理解的示例令我们满意。我发现她的方法恰当、直接，且易于理解。……我强烈推荐这部优秀的书稿用于培训以及使用 SAS。”
>
> **Greg H. Smith，OCP DBA**  
> **首席讲师——DBA 与 DA 课程**  
> **SAIT（南阿尔伯塔理工学院）**

> “第 6 章中关于 SQL 优化器以及在查询中使用索引的部分，完美地展示了一个分析人员通常难以理解（因而常被忽视）、但对编写高效代码至关重要的概念。本书清晰地阐述了优化器和索引主题，并提供了良好的查询示例以及如何解读 SAS® 日志……Katherine 在书中说明 PROC SQL 对 SAS 有多么强大和重要，以及在执行数据库任务时，它通常比使用其他 SAS 代码更高效。”
>
> *《SAS® 用户 PROC SQL 实用手册》是 SQL 程序员（从新手到专家）初次在 SAS 环境中工作时的理想参考书。这本书将成为我们数据质量组内 PROC SQL 的唯一来源参考书。*
>
> **Sean O'Neill**  
> **副总裁——数据质量管理**  
> **Citi Cards，信息业务**

> “我认为这本书非常有趣且富于教育意义。它的逻辑递进很适合作为教育教科书。我可能会把这本书加入课程，但肯定会推荐它作为我 DBA 课程的另一本参考教科书。”
>
> **Mark Perry，Oracle 数据库管理员**  
> **（DBA）课程协调人**  
> **南阿尔伯塔理工学院（SAIT）**

## PROC SQL 实用手册

面向 SAS® 用户

Katherine Prairie

本手册的正确书目引用如下：Prairie, Katherine. 2005. *《SAS® 用户 PROC SQL 实用手册》*. Cary, NC: SAS Institute Inc.

## SAS® 用户 PROC SQL 实用手册

版权所有 © 2005，SAS Institute Inc.，美国北卡罗来纳州卡里

ISBN 1-59047-571-2

版权所有。美国制造。

对于纸质书：未经出版商 SAS Institute Inc. 事先书面许可，不得以任何形式或任何方式（电子、机械、影印或其他方式）复制、存储于检索系统或传播本出版物的任何部分。

对于网络下载或电子书：你使用本出版物应受你获取本出版物时供应商所确定的条款约束。

美国政府受限权利声明：美国政府使用、复制或披露本软件及相关文档，须遵守与 SAS Institute 的协议以及 FAR 52.227-19《商业计算机软件——受限权利》（1987 年 6 月）中规定的限制。

SAS Institute Inc.，SAS Campus Drive，北卡罗来纳州卡里 27513。

2005 年 3 月第 1 次印刷

SAS Publishing 提供完整的图书和电子产品系列，帮助客户充分发挥 SAS 软件的潜力。有关电子书的更多信息，请访问 SAS Publishing 网站 support.sas.com/pubs 或致电 1-800-727-3228。

SAS® 以及所有其他 SAS Institute Inc. 产品或服务名称均为 SAS Institute Inc. 在美国和其他国家注册的商标或商标。® 表示在美国注册。

其他品牌和产品名称是其各自公司的注册商标或商标。

## 目录

- 前言 vii
- 第 1 章 PROC SQL 简介 1
  - 一点历史 2
  - PROC SQL 语句 3
  - 为什么要学习 PROC SQL？ 3
  - 适应性 7
  - 何时不应使用 PROC SQL 9
  - PROC SQL 的优势 10
- 第 2 章 使用 PROC SQL 11
  - PROC SQL 概念 12
  - PROC SQL 与 SAS DATA 步 20
  - PROC SQL 命名约定 25
  - PROC SQL 注释 27
  - LIBNAME 语句 28
  - DESCRIBE 语句 30
  - 使用数据库 31
  - PROC SQL 选项 35
  - PROC SQL 输出选项 41
- 第 3 章 理解 SELECT 语句 45
  - SELECT 语句 46
  - SQL 直通功能 SELECT 语句 50
  - SELECT 和 FROM 子句 52
  - SELECT 子句 54
  - FROM 子句 69
  - WHERE 子句 72
  - ORDER BY 子句 97
  - GROUP BY 子句 102
  - HAVING 子句 115
  - ON 子句 123
  - USING 子句 125
  - INTO 子句 127
  - 综合应用 128
- 第 4 章 函数 131
  - SAS 函数与 PROC SQL 131
  - 单一函数 135
  - 汇总函数 150
- 第 5 章 使用两个或多个表 161
  - 连接操作 162
  - 集合运算符 210
  - 子查询 231
  - 综合应用 261
- 第 6 章 创建和管理表与视图 265
  - 为什么使用表和视图？ 266
  - 创建表 271
  - 创建视图 292
  - 有效使用索引 302
  - 修改表和视图 331
  - 综合应用 376
- 第 7 章 构建交互式应用程序 385
  - 验证 SQL 语句 386
  - 宏变量的使用 386
  - 用于用户输入的 SAS 组件语言（SCL） 411
  - htmSQL 419
  - 字典表 435
  - 综合应用 448
- 第 8 章 版本 9 中的 PROC SQL 增强功能 453
  - 使用 PROC SQL 454
  - 理解 SELECT 语句 461
  - 函数 462
  - 创建和维护表 462
  - 交互式应用程序 462
  - SAS/ACCESS 接口 465
- 附录 A Bluesky Publishing 表 469
- 附录 B Bluesky Publishing 表 481
- 附录 C 数据库用户信息 493
- 快速参考 525
- 参考文献 543
- 索引 545
