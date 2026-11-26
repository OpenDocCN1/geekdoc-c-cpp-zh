

- a. Work.Formats ⇔ Abc.Newfmt ⇔ Sasuser.Formats ⇔ Library.Formats
- b. Work.Formats ⇔ Library.Formats ⇔ Abc.Newfmt ⇔ Sasuser.Formats
- c. Work.Formats ⇔ Abc.Newfmt ⇔ Sasuser.Format
- d. 默认搜索顺序

正确答案：b

SAS 将按照 FMTSEARCH= 选项中指定的顺序进行搜索。默认情况下，SAS 会先在 Work 和 Library 库中搜索，除非它们在选项中被指定。由于此处未指定 Library，因此它将在 Work 之后被搜索。

- 8. 与 PROC FORMAT 一起用于记录特定格式目录中格式的选项是什么？
- a. FMTSEARCH
- b. FMTERR
- c. CATALOG
- d. FMTLIB

正确答案：d

FMTLIB 关键字用于记录目录中的格式。您可以使用 SELECT 和 EXCLUDE 语句来处理特定格式，而不是整个目录。

- 9. 您会将哪组语句添加到 PROC CATALOG 代码中，以将 Sasuser.Formats 目录中的 LEVELS. 和 SPICKS. 格式复制到 Work.Formats 目录？
```
proc catalog cat=sasuser.formats;
?
?
run;
```
- a. copy out=sasuser.formats;
   select levels.format spicks.format;
- b. copy out=work.formats;
   select levels.spicks;
- c. copy out=work.formats;
   select levels.format spicks.formatc;
- d. copy out=work.formats;
   select levels.format spicks.format;

正确答案：c

在 COPY 语句中，OUT= 指定您要将格式目录项复制到的目录。在 SELECT 语句中，您按其完整名称指定目录项。请记住，数值格式的扩展名为 .FORMAT，字符格式的扩展名为 .FORMATC。

- 10. 鉴于以下 PROC FORMAT 步骤，当应用 SKICOND 格式时，值 6.1 如何显示？

```
proc format;
value skicond
0-3='Poor'
3<6='Fair'
6<9='Good'
9<-high='Excellent';
run;
```

- a. 6.1
- b. Fair
- c. Good
- d. .

正确答案：c

值 6.1 落在范围 6<9 中，该范围标记为 'Good'。非包含范围不包括值 6，但包括 6 以上的所有内容。

## 第 18 章：修改 SAS 数据集和跟踪更改

- 1. 您会在变量 StoreID 上放置哪种完整性约束，以确保没有缺失值且没有重复值？
- a. UNIQUE
- b. CHECK
- c. PRIMARY KEY
- d. NOT NULL

正确答案：c

PRIMARY KEY 完整性约束同时包含 NOT NULL 和 UNIQUE 约束。

- 2. 哪个代码在 SAS 数据集 Reports.Quarter1 上创建审计跟踪？
- a. proc datasets nolist;
   audit quarter1;
   initiate;
   quit;
- b. proc datasets lib=reports nolist;
   audit initiate reports.quarter1;
   quit;
- c. proc datasets lib=reports nolist;
   initiate audit quarter1;
   quit;
- d. proc datasets lib=reports nolist;
   audit quarter1;

```
initiate;
quit;
```

正确答案：d

要使用 DATASETS 过程对现有 SAS 数据集启动审计，您需要在 AUDIT 语句中指定数据集，然后指定 INITIATE 语句。您使用 LIB= 选项指定库。

- 3. 哪个 DATA 步骤使用事务数据集 Records.Overnight 通过 accumAmt 更新主数据集 Records.Snowfall？

```
a. data records.snowfall;
   modify records.snowfall records.overnight
   key=accumAmt;
   run;
```

```
b. data records.snowfall;
   modify records.overnight records.snowfall;
   by accumAmt;
   run;
```

```
c. data records.snowfall;
   modify records.snowfall records.overnight;
   by accumAmt;
   run;
```

```
d. data records.snowfall;
   modify records.snowfall records.overnight;
   update accumAmt;
   run;
```

正确答案：c

在 MODIFY 语句中，您先指定主数据集，然后指定事务数据集。然后在 BY 语句中指定变量。

- 4. 当您在 MODIFY 语句中使用 BY 语句或 KEY= 选项时，会创建自动变量 _IORC_。您如何使用 _IORC_ 的值？
- a. 确定 KEY= 选项上指定的索引是否为有效索引
- b. 确定在主数据集中更新了多少个观测值
- c. 确定 I/O 操作的状态
- d. 确定在主数据集中无法更新多少个观测值

正确答案：c

_IORC_ 的值是一个数值返回代码，指示最近执行的 I/O 操作的状态。检查此变量的值可以让您检测异常的 I/O 条件，并以特定方式指导执行。

- 5. 哪个 PROC DATASETS 步骤在数据集 Survey 上创建名为 val_age 的完整性约束，以确保变量 age 的值大于或等于 18？

```
a. proc datasets nolist;
   modify age;
   ic create val_age=check (where=(age>=18));
   quit;
```

```
b. proc datasets nolist;
modify Survey;
ic create val_age=check (age>=18);
quit;
```

```
c. proc datasets nolist;
modify survey;
integrity constraint
val_age=check (where=(age>=18));
quit;
```

```
d. proc datasets nolist;
modify survey;
ic create val_age=check (where=(age>=18));
quit;
```

正确答案：d

在 MODIFY 语句中，您列出要修改的 SAS 数据集。然后使用 IC CREATE 语句创建完整性约束。此完整性约束是一个 CHECK 约束，您使用 WHERE 子句来指定变量值必须满足的条件。

- 6. 关于在 DATA 步骤中使用 MODIFY 语句，以下哪项陈述是正确的？
- a. MODIFY 在使用 WHERE 子句将数据中的变量进行匹配时会创建数据的第二个副本，然后删除第二个副本。
- b. 您无法使用 MODIFY 语句修改数据集的描述部分。
- c. 您可以使用 MODIFY 语句更改变量的名称。
- d. 如果在使用 WHERE 语句的 DATA 步骤处理过程中系统异常终止，SAS 会自动保存未更改数据集的副本。

正确答案：b

DATA 步骤中的 MODIFY 语句只能用于修改数据集中的值。它不能用于修改数据集的描述部分。

- 7. 关于审计跟踪，以下哪项陈述是正确的？
- a. 它们创建数据的历史版本，以便每次替换数据时都会保存数据集的副本。
- b. 它们记录每次替换数据集时对数据集中观测值所做更改的信息。
- c. 它们记录每次就地修改数据时对数据集中观测值所做更改的信息。
- d. 审计跟踪文件与其监控的 SAS 数据文件同名，但在数据集名称末尾带有 #AUDIT。

正确答案：c

审计跟踪用于跟踪对数据集就地所做的更改。

- 8. 哪个代码在现有 SAS 数据集 Sasuser.Amounts 上启动生成数据集，并指定除了基版本之外还保存五个历史版本？
- a. proc datasets lib=sasuser nolist;
   modify Amounts (genmax=6);
   quit;
- b. proc datasets lib=sasuser nolist;
   modify Amounts (genmax=5);
   quit;
- c. proc datasets lib=sasuser nolist;
   modify Amounts (gennum=6);
   quit;
- d. proc datasets lib=sasuser nolist;
   modify Amounts (gennum=5);
   quit;

正确答案：a

您使用 DATASETS 过程和 MODIFY 语句为数据集指定生成数据集的数量。GENMAX= 选项用于指定要保存的版本数。您指定的数字包括基版本。

- 9. 关于在 MODIFY 语句中使用 KEY= 选项，以下哪项陈述是正确的？
- a. SAS 使用 KEY= 选项中指定的索引定位要更新的变量，然后在使用 MODIFY/BY 语句时自动覆盖非缺失事务值。
- b. 使用 KEY= 选项时，必须明确说明要进行的更新。SAS 不会自动覆盖非缺失事务值。
- c. KEY= 选项用于指定用于匹配以更新观测值的变量。
- d. KEY= 选项中命名的索引必须是简单索引。

正确答案：b

使用 KEY= 选项时，必须指定要对数据集进行的更新。

- 10. 哪个代码删除数据集 Sasuser.Amounts 的所有生成版本，包括基数据集？
- a. proc datasets lib=sasuser nolist;
   delete amounts (gennum=ALL);
   quit;
- b. proc datasets lib=sasuser nolist;
   delete amounts (gennum=HIST);
   quit;
- c. proc datasets lib=sasuser nolist;
   delete amounts (gennum=0);
   quit;

