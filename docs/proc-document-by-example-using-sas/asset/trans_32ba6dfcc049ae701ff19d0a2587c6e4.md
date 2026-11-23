

## 调试 WHERE= 子句

如前所述，如果从带有 BYGROUP 选项的 LIST 语句中删除 LEVELS=ALL 选项，该语句可能不产生任何输出。同样，在使用 WHERE= 子句时，使用 LEVELS=ALL 选项更安全，以便将整个文档包含在搜索中。

在程序 4.19 中，用户希望列出 WORK.CARS 中与 WEIGHT 变量相关的所有目录（此数据集由快速入门指南中的程序 1.1 生成）。

```
Program 4.19: When WHERE= Statements Fail
proc document name=mylib.quickstart;
/* type here refers to a data set variable, NOT the document variable object type. */
/* the lack of underscore means data set variables */
/* list unrestricted where=(type='Weight'); */
run;
quit;
```

程序 4.20 不产生任何输出。要查看问题，请删除 WHERE= 子句以查看列出的路径名的不受限制目录。程序 4.20 演示了这一点。

```
Program 4.20: Debug by Removing the WHERE= Clause
proc document name=mylib.quickstart;
list unrestricted /levels=1;
run;
```

| 调试 |
|---|
| 列出的内容: Mylib.Quickstart\Univariate#1 |
| 排序方式: 插入 |
| 层级数: 1 |
| 观察数 | 路径 | 类型 |
| 1 | ByGroup#1 | 目录 |
| 2 | ByGroup#2#1 | 目录 |
| 3 | ByGroup#3#1 | 目录 |
| 4 | ByGroup#4#1 | 目录 |
| 5 | ByGroup#5#1 | 目录 |
| 6 | ByGroup#6#1 | 目录 |

如果没有 WHERE= 子句，LIST 语句显示此级别没有输出对象，因此无可测试的内容。数据集变量仅可在输出对象上的 WHERE 子句中进行测试。

如果您想获取与变量 WEIGHT 相关的所有输出对象列表，一种方法是使用程序 4.21。

```
Program 4.21: Corrected Version
proc document name=mylib.quickstart;
list unrestricted where=(upcase(_path_) ? 'WEIGHT') / levels=all;
run;
quit;
```

另一种思考方式是，_path_ 变量仅会创建到 LEVELS= 命令指定的深度，而 LEVELS=1 未指定足够深的层级以查看任何输出对象。

使用 WHERE= 语句时需谨慎。为确保子句搜索整个文档树，通常明智的做是将 LEVELS=ALL 与 WHERE= 子句结合使用。

## WHERE= 子句与 ODS 名称

在第 2 章中，您了解到 ODS 创建的每个对象都有一个名称。此 ODS 名称位于每个路径的最右侧部分，可以直接进行测试，而无需对整个路径使用 Contains 运算符。程序 4.22 列出所有名为或包含标记 FitStatistics 或 ParameterEstimates 的条目。

```
Program 4.22: Two Equivalent Ways of Searching for an Output Object
proc document name=mylib.firstdoc;
/* tomahawk */
list reg2 / where=(_NAME_ in ('FitStatistics','ParameterEstimates'));
/* tomahawk */
list reg2 / where=(_path ? 'FitStatistics' || _path ? 'ParameterEstimates'));
run;
quit;
```

在此代码中测试 _NAME_ 时，您实际上只是在测试路径名的最右侧组件。上述两种版本均可找到名为 FitStatistics 和 ParameterEstimates 的输出对象。但是，直接测试 _NAME_ 在语法上更简单。

## 与 ODS SELECT 和 EXCLUDE 语句的比较

程序 4.20 展示了另一种选择和排除输出的方法。回顾第 3 章“ODS DOCUMENT 语句”中提到的以下语句：

```
ODS DOCUMENT SELECT fitstatistics parameterestimates;
```

在运行 REG 过程时，如果在开放代码中执行此语句，它将限制输出到文档，并且只有 ODS 名称为 FitStatistics 或 ParameterEstimates 的输出才会被存储。REG 过程运行后，您必须记住重置 SELECT 和 EXCLUDE 列表，以确保包含其他过程的所有输出。

与其承受记住哪些 SELECT 和 EXCLUDE 列表生效的负担，不如直接将所有输出保存到文档，然后稍后使用 WHERE= 语句限制输出？使用 WHERE= 子句的重放会产生相同的输出，且不会丢失任何工作。

## _LABELPATH_ - 自行承担风险

_LABELPATH_ 文档变量非常实用，但请注意其在不同区域设置内部及之间的局限性。

ODS 文档对区域设置敏感。如果在单个区域设置中创建和重放文档，这不应构成问题。但是，如果将文档传递给另一区域设置的团队成员，他们可能无法始终可靠地在其上进行搜索。

如《Output Delivery System: The Basics and Beyond》中所述，_LABELPATH_ 中的标签可能因国家和区域设置而异。例如，UNIVARIATE 过程的 moments 对象在法语中会有一个名称，在中文中会有另一个名称。但是，moments 的 ODS 名称无论区域设置如何均为英文。因此，作者建议，如果您计划与不同区域设置的 SAS 用户共享文档，请使用 _PATH_ 进行子集化，而不是使用 _LABELPATH_。_LABEL_ 变量将在本章后面介绍 SETLABEL 语句的部分中讨论。程序 4.23 演示了在 _LABELPATH_ 变量上进行子集化。

```
Program 4.23: Searching on _LABELPATH_
ods document name=explorer(write);
/* write mode used because the aim is to start
from scratch with an empty document */
proc univariate data=sashelp.retail;
run;
ods document close;
proc document name=explore;
list ^(where=(_labelpath_ ? "The Univariate Procedure"));
run;
quit;
```

避免在标签上搜索的原因是，标签在不同区域设置中不保证相同。但是，如果阅读文档的所有人都在同一国家，那么应该问题不大。

有关更多信息和 WHERE= 子句处理的示例，请参阅 ODS 文档技巧表，该技巧表出现在 SAS 支持网站的知识库聚焦领域部分中。技巧表还提供了用于 WHERE= 子句处理的所有特殊文档变量的完整列表。

## SETLABEL 语句

现在您已经学会了如何使用 WHERE 语句在大型文档列表中导航，但这只赢得了一半的战斗。另一半是记住最初为什么保存输出！SETLABEL 可以通过为您提供空间来添加关于创建输出文件夹的原因，或一个报告的输出可能与另一个报告的输出有何不同的注释，从而提供帮助。

SETLABEL 语句通过提供描述性标签使您的列表更易于阅读。标签遵循 SAS 其他区域中标签的相同规则。长度限制为 256 个字符。

由 SETLABEL 语句创建的标签可以通过使用 _LABEL_ 文档变量作为 WHERE= 选项语句的输入。

### SETLABEL 语句的语法

```
SETLABEL path quoted-string;
```

引用的字符串可以是单引号或双引号，因此如果需要，可以使用宏变量替换。

下面的程序 4.24 分配了一些更具描述性的标签并显示列表。

```
Program 4.24: Assigning Labels
ods html file='program4_24.html';
proc document name=mylib.firstdoc;
setlabel reg1 'Model is weight = height + error, by sex ';
setlabel reg2 'Same Model as Reg1 but includes all tables';
list / details _levels=1;
run;
ods html close;
```

- 必须使用 DETAILS 选项才能在列表中查看标签。为简洁起见，输出中省略了一些列。如果您想知道如何修改文档列表中显示的列，请注意宏 %thin_list 会创建类似于输出 4.16 中的详细列表。%restore_list 恢复原始列。这些宏的代码包含在本书作者页面的示例代码和数据中。

使用 DOCUMENT 过程而不是电子表格文件等外部方法来管理输出的一个原因是，大多数操作系统不会自动提供目录或单个输出的标签。

输出 4.16: 带标签的文档详细列表

