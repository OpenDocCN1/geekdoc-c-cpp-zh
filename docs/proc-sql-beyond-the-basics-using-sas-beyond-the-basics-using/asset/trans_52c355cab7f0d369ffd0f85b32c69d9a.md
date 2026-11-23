

```
QUIT;
NOTE: PROCEDURE SQL used (Total process time):
 real time 0.16 seconds
 user cpu time 0.04 seconds
 system cpu time 0.04 seconds
 memory 634.09k
 OS Memory 6768.00k
 Timestamp 06/03/2012 04:59:57 PM
```

要提高 UNION 性能，SQL 过程代码可以转换为在 WHERE 子句中使用 OR 条件的单个查询。下一个示例说明了如何通过将 UNION 转换为在 WHERE 子句中使用 OR 运算符的单个查询，使之前的 SQL 过程代码更高效。

## SQL 代码（高效）

```
OPTIONS FULLSTIMER;
PROC SQL;
SELECT DISTINCT *
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) = 'SOFTWARE' OR
UPCASE(PRODTYPE) = 'LAPTOP';
QUIT;
```

## SAS 日志结果

```
OPTIONS FULLSTIMER;
PROC SQL;
SELECT DISTINCT *
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) = 'SOFTWARE' OR
UPCASE(PRODTYPE) = 'LAPTOP';
QUIT;
NOTE: PROCEDURE SQL used (Total process time):
 real time 0.10 seconds
 user cpu time 0.04 seconds
 system cpu time 0.04 seconds
 memory 565.60k
 OS Memory 6768.00k
 Timestamp 06/03/2012 05:06:55 PM
```

下一个示例说明了如何通过将 UNION 转换为在 WHERE 子句中使用 IN 谓词的单个查询，使之前的 SQL 过程代码更高效。

## SQL 代码（高效）

```
OPTIONS FULLSTIMER;
PROC SQL;
SELECT DISTINCT *
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) IN ('SOFTWARE', 'LAPTOP');
QUIT;
```

## SAS 日志结果

```
OPTIONS FULLSTIMER;
PROC SQL;
SELECT DISTINCT *
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) IN ('SOFTWARE', 'LAPTOP');
QUIT;
NOTE: PROCEDURE SQL used (Total process time):
real time 0.07 seconds
user cpu time 0.01 seconds
system cpu time 0.04 seconds
memory 561.41k
OS Memory 6768.00k
Timestamp 06/03/2012 05:12:56 PM
```

另一种可以改进带有 SET 运算符的查询性能的方法是指定 ALL 关键字，前提是重复项不是问题，或者表中的行都是唯一的。因为 ALL 关键字防止 SQL 两次处理数据且不删除重复行，所以可能会改善 CPU 资源。下一个示例展示了 UNION ALL 编码结构的使用，它执行类似于追加操作的操作，从而完全绕过排序，因为未删除重复行。

## SQL 代码（效率较低）

```
OPTIONS FULLSTIMER;
PROC SQL;
SELECT *
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) = 'LAPTOP'

UNION ALL

SELECT *
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) = 'SOFTWARE';
QUIT;
```

## SAS 日志结果

```
OPTIONS FULLSTIMER;
PROC SQL;
SELECT *
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) = 'LAPTOP'
UNION ALL
SELECT *
FROM PRODUCTS
WHERE UPCASE(PRODTYPE) = 'SOFTWARE';
QUIT;
NOTE: PROCEDURE SQL used (Total process time):
      real time           0.06 seconds
      user cpu time       0.00 seconds
      system cpu time     0.04 seconds
      memory              226.42k
      OS Memory           6768.00k
      Timestamp         06/03/2012 05:22:14 PM
```

## 摘要

- 1. 性能调优涉及测量、评估和修改查询的执行，以在竞争的计算机资源之间实现最佳平衡（请参阅“了解性能调优”部分）。
- 2. 创建表或视图时，避免指定 ORDER BY 子句（请参阅“排序与性能”部分）。
- 3. 当需要排序时，请指定 SORTPGM= 系统选项，以指示 SAS 系统相对于数据库环境的大小使用最佳可能的排序实用程序（请参阅“用户指定的排序”部分）。
- 4. 建议使 GROUP BY 子句中的分组列数尽可能少（请参阅“拆分表”部分）。
- 5. 应谨慎仅将索引分配给表中的区分变量，并避免创建过多索引（请参阅“索引与性能”部分）。
- 6. 当表相对较小时（通常少于三页），创建或使用索引没有优势（请参阅“审查 CONTENTS 输出和系统消息”部分）。
- 7. 将 MSGLEVEL= 系统选项设置为“I”允许 SAS 显示有关一个或多个索引存在的重要信息（如果可用），用于优化 WHERE 子句处理（请参阅“审查 CONTENTS 输出和系统消息”部分）。
- 8. 应用 WHERE 子句处理以限制结果表的行数（请参阅“使用索引优化 WHERE 子句处理”部分）。
- 9. 在 WHERE 子句中构建 AND 条件链时，首先指定最具限制性的条件值（请参阅“构建高效逻辑条件”部分）。

## 索引

- A
- ADD 子句 210–211
- 加法 (+) 运算符 38–40
- 临时查询 280
- _AGGRR 选项 342
- 聚合函数
  - 使用聚合函数创建宏变量 152–153
  - 指定 257–258
- ALL 关键字 268
- ALTER TABLE 语句 193–202, 207, 210–211, 214–219, 338–340
- 歧义引用，列错误 347
- AND 运算符 36–38
- ANSI（美国国家标准学会）
  - 7–8
- APPEND 过程 276
- 算术数据 29–32
- 算术运算符 38–40
- AS 关键字 32–34
- _ASGN 选项 342
- 星号 (*) 通配符 59
- 自动宏变量，使用控制处理 156–158
- 自动排序 353
- AVG 函数 59

- B
- BEST 选项 353
- BETWEEN 谓词 63–65
- B-tree 223
- 错误 324
- 从 Microsoft Excel 批量加载数据 186–191
- Burlew, Michele M.
  - 输出传递系统：基础与进阶 114
- SAS 宏编程指南：轻松上手，第二版 148
- BY 语句 144

- C
- 计算列视图 298
- 计算列 299
- 基数 225
- Carpenter, Art
  - Carpenter 的 SAS 宏语言完全指南，第二版 148
- Carpenter 的 SAS 宏语言完全指南，第二版 (Carpenter) 148
- 笛卡尔积连接 242
- 笛卡尔积查询 257
- CASE 表达式
  - 关于 123–124
  - 分配标签和分组数据 143–146
  - 情况逻辑与 COALESCE 表达式 142–143
  - 逻辑和空值 146–148
  - 搜索式 137–142
  - 简单式 124–136
- 情况逻辑，COALESCE 表达式与之相比 142–143
- CAT 函数 41
- CATALOGS 字典表 73, 79
- CATS 函数 41
- CATX 函数 100
- Celko, Joe
  - SQL 高手之路：高级 SQL 编程 4, 47, 48, 298
- 变更控制，保留 202
- 字符数据 28
- 字符串
  - 串联 97–101
  - 运算符和函数 40–58
- 字符，对齐 43–44
- CHECK 约束 196–197
- CHECK_CONSTRAINTS 字典表 73
- COALESCE 表达式，情况逻辑与之相比 142–143
- COALESCE 函数 49, 142–143
- 代码大全：软件构建实践手册，第二版 (McConnell) 134
- 编码 参见复杂查询，编码
- 编码逻辑
  - 关于 123
  - CASE 表达式 123–148
  - 条件逻辑 122–123
  - 将 PROC SQL 与宏语言接口 148–161
- 列别名，创建 32–33
- 列约束 192
- 列名 7–8, 75–78
- 列定义列表，使用创建表 165–169
- 列
  - 在行中添加数据 176–185
  - 添加到表 210–211
  - 计算列 299
  - 更改格式 218–219
  - 更改标签 219
  - 更改长度 214–218
  - 控制在表中的位置 212–214
  - 交叉引用 158–159
  - 派生列 299
  - 在之间插入文本和常量 99–101
  - 修改包含索引的列 229
  - 按列排序输出 104–107
  - 重命名 219–221
  - 与选定列一起使用标量表达式 101–104
- COLUMNS 字典表 73, 79–80
- 逗号分隔值 (CSV) 文件 116
- 比较运算符 35–36
- 使用 SAS 索引完全指南 (Raithel) 224
- 复杂比较，使用搜索式 CASE 表达式 139–140
- 复杂查询，编码
  - 关于 234–235
  - 笛卡尔积连接 242
  - 复杂查询应用程序 280–292
  - 内连接 237, 242–255
  - 连接 235–255
  - 外连接 238, 255–260
  - 集合操作 238, 271–280
  - 子查询 238, 261–271
  - 类型 236–239
- 复杂查询应用程序
  - 关于 280
  - 确定输入表中的行数 290–291
  - 识别索引最多的表 291–292
  - 多对多关系 237, 280–285
  - 多对一关系 237, 280–285
  - 一对多关系 237, 280–285
  - 一对一关系 237, 280–285
  - 处理 BY 组的第一行、最后一行和中间行 285–290
- 复合索引 228–229
- 计算，在连接中执行 250–251
- 串联
  - 字符串 97–101
  - 两个查询的行 276–278
- 串联字符串 40–41
- 串联字符串运算符 (||) 97–101
- 概念数据库设计 2–3
- 条件逻辑 122–123
- 常量，在列之间插入 99–101
- CONSTRAINT_COLUMN_USAGE 字典表 73
- CONSTRAINT_TABLE_USAGE 字典表 73
- CONTENTS 过程 211–216, 218, 300–301, 355–358
- 相关子查询 238, 261, 269–271
- COUNT 函数 59, 60, 160–161

