

## 一个常见错误

COPY TO 语句允许使用 WHERE= 选项语句，就像 REPLAY 语句一样。它们在此处的工作方式完全相同；所有变量（包括下划线变量和 BY 组变量，如果适用）都可以在 WHERE= 语句中使用。

如果在同一文档内进行复制，请小心不要将源设置为目标文件夹的祖先。虽然你不太可能故意这样做，但在处理顶级文件夹时，很容易犯这种错误。程序 6.13 演示了此错误。

```
Program 6.13: Attempting to Copy a Folder to a Subfolder of Itself
proc document name=mylib.firstdoc;
   make graphs_only;
  * problem *
  copy where=(_type_ = (Graph)) to graphs_only;
  /* OK - source path (univariate) is not an ancestor to
     destination graphs_only*/
  copy univariate#1(where=(_type_='Graph')) to graphs_only#1;
  quit;
```

虽然看起来我们似乎只在传输文件而不是文件夹，但 SAS 会生成一条错误消息：

![](img/5e72b5a251c4c39180ac865deb58499c_171_0.png)

发生此错误是因为 ^ 文件夹是 make_graph 文件夹的祖先。

有时你可能希望将文档中的输出复制到同一文档中的新文件夹。但这样做会违反源路径不能是目标路径祖先的规则。如何解决此问题？一种预防措施是从一开始就养成将输出存储在子文件夹中的习惯，如程序 6.14 所示。

使用第 3 章中的示例，如果程序 3.1 按以下方式编写，那么将信息从文件夹 chapter3#1 移动到文件夹 graphs_only#1 将变得容易，因为源路径 \chapter3 不再是祖先路径“graphics_dir”的目标。

```
Program 6.14: Storing Output In a Subfolder
ods document name=mylib.betterdoc path=(dir^chapter3 label='Redone');
* code from program 3.1 */
ods document close;
```

将每次代码运行存储在单独文件夹中的另一个好处是，管理变得更加容易，因为你可以为每个文件夹赋予其自己的描述性标签。然后，可以将文件夹作为一个独立单元进行复制、移动、删除或一般管理，而不会无意中影响你的其他分析。

另一种可能性是在另一个文档中创建目标文件夹，如程序 6.15 所示。然后，源文件夹和目标文件夹之间就不会有冲突。

```
Program 6.15: Creating the Target Folder in Another Document
proc document name=mylib.allgraphs(write);
   label='Graphics Objects from Mylib.firstdoc';
   graphics_dir;
   run;
copy mylib.firstdoc(where=(_type_='Graph')) to graphics_dir#1;
run;
quit;
```

如果需要，你可以随后将 `graphics_dir` 文件夹复制回原始文档，或者决定将新文件夹作为新文档的一部分单独维护。程序 6.16 演示了将文件夹复制到文档 mylib.firstdoc 的根级目录。

### 程序 6.16：复制到根级目录

```
proc document name=mylib.allgraphs(read);
copy graphics_dir to mylib.firstdoc /levels=all;
run;
quit;
```

COPY TO 语句还接受其作为参数的所有源路径名上的 WHERE= 选项。源路径名是 TO 语句之前的那些路径名。程序 6.17 创建一个仅包含图表的文档。仅包含输出对象的文件（这包括第 10 章“使用链接”中讨论的链接）在创建自定义报告时可能很有用。

### 程序 6.17：使用 WHERE= 选项根据条件有选择地复制

```
title 'Backup using a WHERE statement';
proc document name=sasuser.archive(write);
list mylib.firstdoc / details;
run;

make january;
make february;
make march;

copy mylib.firstdoc(where=(_cdate_ >'01Mar2012'd)) to march#1;
run;
list / levels=2;
run;
quit;
```

### 输出 6.6：基于日期的有条件复制

![](img/5e72b5a251c4c39180ac865deb58499c_172_0.png)

你还可以从当前文档复制到外部文档。程序 6.18 显示了此版本的 COPY 语句。

### 程序 6.18：COPY 的目标位于当前文档之外

```
title 'Outbound Style:';
proc document name=mylib.firstdoc;
copy ^(where=(_cdate_ >'01Mar2012'd)) to sasuser.archive\march#1;
run;
quit;
```

你可以在文档内部以及文档之间进行复制。程序 6.19 创建与 UNIVARIATE 过程相关的所有表对象的副本。本节其余示例的重点是将文档中的文件夹复制到当前文档中的另一个文件夹。

### 程序 6.19：将文件夹复制到当前路径

```
ods html file='program_6.19.html';
proc document name=mylib.firstdoc;
copy univariate#1 to / ^last;
setlabel univariate#2 'Copy of Univariate Folder';
list / details;
run;
quit;
ods html close;
```

### 输出 6.7：创建文件夹的副本

| Obs | 路径 | 类型 | 字节大小 | 创建时间 | 修改时间 | 符号链接 | 模板 | 标签 | 分页 |
|---|---|---|---|---|---|---|---|---|---|
| 1 | \Univariate#1 | 目录 | | 29MAR2012:21:59:04 | 29MAR2012:21:59:04 | | | 单变量过程 | |
| 2 | \Freq#1 | 目录 | | 29MAR2012:21:59:04 | 29MAR2012:21:59:04 | | | 频数过程 | |
| 3 | \Reg#1 | 目录 | | 29MAR2012:21:59:04 | 29MAR2012:21:59:04 | | | 回归过程 | |
| 4 | \Reg#2 | 目录 | | 29MAR2012:21:59:04 | 29MAR2012:21:59:04 | | | 回归过程 | |
| 5 | \Univariate#2 | 目录 | | 11APR2012:21:20:03 | 11APR2012:21:20:03 | | | 单变量文件夹的副本 | |

程序 6.20 的输出可能不是你所期望的，但如果你理解程序 6.19 的工作原理，解释就会更加直接。

### 程序 6.20：将文件夹中的对象复制到当前路径

```
ods html file='program_6.20.html';
proc document name=mylib.firstdoc;
copy univariate#1(where=(_type_ = 'Table')) to / levels=all;
setlabel univariate#3 'Output Objects from Univariate Only.';
No Subfolders (seqno=#3);
run;
list;
run;
quit;
ods html close;
```

理解此 COPY 语句的工作原理至关重要。它在根目录中创建 Univariate#1 文件夹的一个版本，将其命名为 univariate#3，并将输出对象放入此目录。如果你想象输出会像显示 6.2 那样，将输出对象直接放在根目录下，那你就错了。要了解原因，最好想象一下没有 WHERE 子句的 COPY TO 语句。

```
COPY univariate#1 to ^ / first;
```

你以前见过这个。这正是程序 6.16 中的 COPY TO 语句。在那种情况下，目录结构看起来像显示 6.2 也不足为奇。

### 显示 6.2：有条件复制的实际工作原理

![](img/5e72b5a251c4c39180ac865deb58499c_174_0.png)

有了这个设置，应该更清楚 univariate#1 文件夹被复制到当前目录。由于当前目录中已经存在名为 univariate#1 和 univariate#2 的文件夹，系统必须创建一个序列号更高的新文件夹。这将是 univariate#3。

在带有 WHERE= 子句的 COPY TO 语句之后，文档将具有相同的结构，但文件夹 univariate#3 将仅包含满足 WHERE= 子句的对象。与此讨论相关的清单部分显示在输出 6.8 中。Univariate#3 具有扁平结构，由 UNIVARIATE 过程的所有表组成。这种类型的文件夹有一些优势，将在程序 6.34 和下一章中进一步探讨。使用它们不是强制性的。

### 输出 6.8：UNIVARIATE 过程输出

| Obs | 路径 | 类型 |
|---|---|---|
| 12 | \Univariate#2\ByGroup#1 | 目录 |
| 13 | \Univariate#2\ByGroup#1 | 目录 |
| 14 | \Univariate#3 | 目录 |
| 15 | \Univariate#3\Moments#1 | 表 |
| 16 | \Univariate#3\BasicMeasures#1 | 表 |
| 17 | \Univariate#3\TestsForLocation#1 | 表 |
| 18 | \Univariate#3\Quantiles#1 | 表 |
| 19 | \Univariate#3\ExtremeObs#1 | 表 |
| 20 | \Univariate#3\Moments#2 | 表 |
| 21 | \Univariate#3\BasicMeasures#2 | 表 |
| 22 | \Univariate#3\TestsForLocation#2 | 表 |
| 23 | \Univariate#3\Quantiles#2 | 表 |

