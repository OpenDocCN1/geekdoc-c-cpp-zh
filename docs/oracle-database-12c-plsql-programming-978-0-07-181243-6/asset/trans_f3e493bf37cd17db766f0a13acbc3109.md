

它显示以下内容：

| Column ID # | Table Name | Column Name | Data Type | Column Size |
| :--- | :--- | :--- | :--- | :--- |
| 1 | CONTACT | CONTACT_ID | NUMBER | 22 |
| 2 | CONTACT | MEMBER_ID | NUMBER | 22 |
| 3 | CONTACT | CONTACT_TYPE | NUMBER | 22 |
| 4 | CONTACT | FIRST_NAME | VARCHAR2 | 20 |
| 5 | CONTACT | MIDDLE_NAME | VARCHAR2 | 20 |
| 6 | CONTACT | LAST_NAME | VARCHAR2 | 20 |
| 7 | CONTACT | CREATED_BY | NUMBER | 22 |
| 8 | CONTACT | CREATION_DATE | DATE | 7 |
| 9 | CONTACT | LAST_UPDATED_BY | NUMBER | 22 |
| 10 | CONTACT | LAST_UPDATE_DATE | DATE | 7 |

column_id 值标识 INSERT 语句中列的位置。当您使用 CREATE TABLE 语句定义表时，会设置有序列表；当使用 ALTER TABLE 语句修改表时，会重置该列表。当您更改列的名称或数据类型时，列会保留其位置。当您从表定义中删除列时，列会丢失其位置；重新添加时，它们会出现在位置值列表的末尾。在 Oracle 数据库中，除非删除并重新创建表，否则无法移动列的位置。

每个列都有一个定义其物理大小的数据类型。前面的示例显示，NUMBER 数据类型最多占用 22 个字符，字符串占用 20 个字符，日期占用 7 个字符。如在第 4 章中所学，数字还可以有一个规格（小数点右侧的值），该规格在数据类型的最大长度（或精度）范围内。

USER_CONSTRAINTS 和 USER_CONS_COLUMNS 视图包含关于约束的信息。USER_CONSTRAINTS 视图包含关于约束类型的描述性信息，USER_CONS_COLUMNS 视图包含参与约束的列列表。

您可以使用类似下面的查询来发现约束和列（格式由 SQL*Plus 命令提供）：

```
SQL> COLUMN table_name FORMAT A12 HEADING "Table Name"
SQL> COLUMN constraint_name FORMAT A16 HEADING "Constraint Name|Name"
SQL> COLUMN position FORMAT A8 HEADING "Position"
SQL> COLUMN column_name FORMAT A18 HEADING "Column Name"
SQL> SELECT
   2    ucc.table_name,
   3   , ucc.constraint_type || '|' || ucc.position AS position
   4   , ucc.column_name
   5   FROM
   6   user_constraints uc JOIN user_cons_columns ucc
   7   AND uc.table_name = ucc.table_name
   8   AND uc.constraint_name = ucc.constraint_name
   9   WHERE ucc.table_name = 'CONTACT'
  10   ORDER BY ucc.constraint_name
  11   , ucc.position;
```

它将生成以下输出：

| Table Name | Constraint Name | Position | Column Name |
|---|---|---|---|
| CONTACT | PK_CONTACT_1 | P:1 | CONTACT_ID |
| CONTACT | UNIQUE_NAME | U:1 | MEMBER_ID |
| CONTACT | UNIQUE_NAME | U:2 | FIRST_NAME |
| CONTACT | UNIQUE_NAME | U:3 | MIDDLE_NAME |
| CONTACT | UNIQUE_NAME | U:4 | LAST_NAME |

输出的第一行报告单列主键，这通常是代理主键。您可以从 constraint_type 列的值中判断这一点，该值代表主键约束的代码，如表 B-5 所述。在查询中，position 列是与列名相关的约束类型代码和位置号的连接结果。其余行报告跨越四列的唯一约束，这是表的自然键。它是表主题的不完美的第三范式（3NF）键，但对于我们的演示目的来说，是一个足够的自然键。

本节内容介绍了如何查找表和约束的定义。当您需要更改定义或从表中删除定义时，这些信息将很有帮助。

## 添加、修改和删除列

数据库表应设计为保存单个主题，当它们保存单个主题时，有助于规范化支持业务、研究或工程流程的信息。在现实世界中，需求会发生变化，最终修改表变得必要。其中一些更改相对简单，例如更改列名或数据类型。有些更改则不那么简单，例如当某个描述性项目（列）被忽略、某个列不足以容纳大数字或字符串，或某个数据列需要重命名或移动到另一个列时。您可以使用 ALTER TABLE 语句进行任何这些更改。

更复杂的更改发生在三种情况下：

- 当必须更改包含数据行的列的数据类型时
- 当重命名列且现有 SQL 语句已使用旧列名时
- 当移动共享相同数据类型的相邻列的位置时

| Constraint Code | Constraint Meaning |
|---|---|
| C | 表示检查或非空约束 |
| P | 表示主键约束 |
| R | 表示外键，即表之间的参照完整性，这就是 R 作为代码值的原因 |
| U | 表示唯一约束 |

表 B-5. 约束代码和类型

当需要更改包含数据的列的数据类型时，需要制定数据迁移计划。小规模数据迁移可能涉及添加新列、将内容从一个列移动到另一个列，然后删除原始列。除非数据库支持从当前数据类型到未来数据类型的隐式转换操作，否则您需要一条 SQL 语句来显式更改数据类型并将其放入新列中。更改表中列的名称看似微不足道，但当应用程序在 SQL 语句中使用该列名时，这并非无关紧要。对列名的任何更改都会中断应用程序。您需要识别所有依赖的代码工件，并确保在对表中的列进行更改的同时对其进行更改。当支持正在运行的应用程序的表中的列被重命名时，需要执行完整的回归测试计划。您可以先查询 ALL_TAB_COLUMNS 或 USER_DEPENDENCIES 视图，这些视图保留了关于表和存储程序单元的依赖关系。移动列的位置可能会产生两种不同的影响。一种潜在影响是，您会中断在 VALUES 子句或子查询之前未使用列列表的 INSERT 语句。当列具有不同数据类型时会发生这种情况，因为 INSERT 语句会失败并引发错误。另一种潜在影响要糟糕得多，因为它会产生损坏的数据。当您更改共享相同数据类型的两个列的位置时会发生这种情况。该更改不会以易于检测的方式中断 INSERT 语句，不像另一种情况那样，因为它只是将数据颠倒到错误的列中。修复方法与更改具有不同数据类型的列的位置时相同，但修复取决于您何时发现问题以及需要清理（修复）多少损坏的数据。

## 发布工程

发布工程是软件工程的一个组成部分，它关注如何规划和控制软件的创建和演进——换句话说，如何设置、强制执行、评估和管理软件标准。您花在避免问题上的时间越多，花在修复问题上的时间就越少。

在正常产品发布周期中，发布工程师管理多个代码分支和依赖树。优秀的发布工程师会主动投资于软件配置管理，因为他们知道这有助于识别问题所在。在主动模型中，您会检查流程和软件依赖关系以识别和管理风险敞口。在这种方法中，您会在事件发生前采取纠正措施，这要求您设置和强制执行防止错误的标准。

例如，在以数据库为中心的应用程序中，您会在进行表定义更改之前检查其影响。这是因为这类更改可能会使您的应用程序不稳定。您会标记所有依赖现有表和视图定义的代码模块，以便在项目中同时对其进行更改。在质量保证团队进行回归测试之前识别错误成本更低。

这种良好的发布工程需要一个跟踪依赖关系并防止会中断其他代码模块的签入的代码仓库。您需要了解软件流程中的依赖关系才能创建有效的流程，并且需要流程自动化来管理它。就像任何防止用户输入垃圾数据的优秀应用程序一样，发布管理应防止依赖关系失效。有时这意味着在您了解更改的全部影响之前不允许进行更改。

