

4. 哪条语句打印名为 Area51 的库中所有文件的摘要？
a. proc contents data=area51._all_ nods;
b. proc contents data=area51 _all_ nods;
c. proc contents data=area51 _all_ noobs;
d. proc contents data=area51 _all_ .nods;

5. 以下哪个程序正确引用了存储在永久 SAS 库中名为 SalesAnalysis 的 SAS 数据集？
a. data saleslibrary.salesanalysis;
   set mydata.quartersales;
   if mydata>100000;
   run;
b. data mysales_totals;
   set sales2017.salesanalysis;
   if totalsales>50000;
   run;
c. proc print data=salesanalysis.quarter1;
   var sales salesrep month;
   run;
d. proc freq data=2017data.salesanalysis;
   tables quarter*sales;
   run;

6. CONTENTS 过程创建哪种类型的信息？
a. 库的内容
b. 单个 SAS 数据集的描述符信息
c. A 和 B 都是
d. 以上都不是

7. 假设你正在使用 SAS 代码，以下哪个陈述是错误的？
a. LIBNAME 语句可以与 SAS 程序一起存储，以便在提交程序时自动引用 SAS 库。
b. 当你删除 libref 时，SAS 将无法再访问库中的文件。但是，库的内容仍然存在于你的操作系统中。
c. libref 可以在一个 SAS 会话到另一个 SAS 会话之间持续存在。
d. 你可以通过提交 LIBNAME 语句来访问由其他供应商软件创建的文件。

8. 以下语句有什么作用？
libname states 'c:\mylibs\sasdata\popstats';
a. 使用 Popstats 引擎定义名为 States 的库
b. 使用 States 引擎定义名为 Popstats 的库
c. 使用默认引擎定义默认库
d. 使用默认引擎定义名为 States 的库

## 第 4 章 创建 SAS 数据集

- 引用外部数据文件 . . . . . . . . . . . . . . . . . . . . 34
- 使用 FILENAME 语句 . . . . . . . . . . . . . . . . . . . . . . . 34
- 定义完全限定文件名 . . . . . . . . . . . . . . . . . . . 34
- 引用完全限定文件名 . . . . . . . . . . . . . . . . . . 34
- IMPORT 过程 . . . . . . . . . . . . . . . . . . . . . . . . . . 35
- PROC IMPORT 基础 . . . . . . . . . . . . . . . . . . . . . . . 35
- PROC IMPORT 语法 . . . . . . . . . . . . . . . . . . . . . . . . 35
- 示例：导入带有 XLSX 扩展名的 Excel 文件 . . . . . . . . 37
- 示例：导入带有 TXT 扩展名的分隔文件 . . . . . . . . . . 38
- 示例：导入带有 TXT 扩展名的空格分隔文件 . . . . . . 39
- 示例：导入带有 CSV 扩展名的逗号分隔文件 . . . . . . 40
- 示例：导入制表符分隔文件 . . . . . . . . . . . . . . . . 41
- 读取和验证数据 . . . . . . . . . . . . . . . . . . . . . . . 42
- 验证读取数据的代码 . . . . . . . . . . . . . . . . . . . . 42
- 检查 DATA 步处理 . . . . . . . . . . . . . . . . . . . . . 42
- 打印数据集 . . . . . . . . . . . . . . . . . . . . . . . . . 43
- 读取整个外部文件 . . . . . . . . . . . . . . . . . . . . 44
- 在 DATA 步中使用导入的数据 . . . . . . . . . . . . . . . . 44
- 使用 DATA 语句命名数据集 . . . . . . . . . . . . . . . 44
- 使用 SET 语句指定导入的数据 . . . . . . . . . . . . . 44
- 读取单个 SAS 数据集以创建另一个 . . . . . . . . . . . . 45
- 示例：读取 SAS 数据集 . . . . . . . . . . . . . . . . . . . 45
- 指定 DROP= 和 KEEP= 数据集选项 . . . . . . . . . . . . . . 46
- 使用 XLSX 引擎读取 Microsoft Excel 数据 . . . . . . . . . . . 47
- 与 Microsoft Excel 一起运行 SAS . . . . . . . . . . . . . . . 47
- 读取 Excel 数据的步骤 . . . . . . . . . . . . . . . . . . . . 47
- LIBNAME 语句 . . . . . . . . . . . . . . . . . . . . . . . . 48
- 引用 Excel 工作簿 . . . . . . . . . . . . . . . . . . . . . 49
- 在 DATA 步中引用 Excel 工作簿 . . . . . . . . . . . . . 51
- 将 Excel 工作表作为 SAS 数据集打印 . . . . . . . . . . . . . 52
- 创建 Excel 工作表 . . . . . . . . . . . . . . . . . . . . . . . 53
- 显式写入观测值 . . . . . . . . . . . . . . . . . . . . . 54
- 章节测验 . . . . . . . . . . . . . . . . . . . . . . . . . . . . . . 55

## 引用外部数据文件

### 使用 FILENAME 语句

使用 FILENAME 语句指向包含数据的外部文件的位置。

fileref 执行与 libref 相同的功能：它们暂时指向数据的存储位置。但是，libref 引用 SAS 库，而 fileref 引用外部文件。

FILENAME 语句的语法：

```
FILENAME fileref 'filename';
```

- fileref 是你与外部文件关联的名称。名称长度必须为 1 到 8 个字符，以字母或下划线开头，并且只能包含字母、数字或下划线。
- 'filename' 是文件的完全限定名称或位置。

### 定义完全限定文件名

以下 FILENAME 语句暂时将 fileref Exercise 与包含运动压力测试数据的外部文件关联。在 Windows 操作环境中，完整文件名指定为 C:\Users\Student1\cert\exercise.txt。

```
filename exercise 'C:\Users\Student1\cert\exercise.txt';
```

### 引用完全限定文件名

当你将 fileref 与单个外部文件关联时，你在后续的 SAS 语句和命令中指定 fileref。

图 4.1 引用完全限定文件名

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_41_0.png)

## IMPORT 过程

### PROC IMPORT 基础

IMPORT 过程从外部数据源读取数据并将其写入 SAS 数据集。你可以使用 PROC IMPORT 导入结构化和非结构化数据。你可以导入分隔文件（空格、逗号或制表符）以及 Microsoft Excel 文件。如果你使用的是 SAS 9.4，还可以导入 JMP 7 或更高版本的文件。

运行 IMPORT 过程时，它读取输入文件并将数据写入指定的 SAS 数据集。默认情况下，IMPORT 过程期望变量名称出现在第一行。该过程扫描前 20 行以计算变量数量，并尝试确定每个变量的正确 informat 和 format。你可以使用 IMPORT 过程语句执行以下操作：

- 指示 SAS 扫描多少行以确定变量的类型和长度 (GUESSINGROWS=)
- 修改 SAS 是否从数据集的第一行提取变量名称 (GETNAMES=)
- 指示 SAS 从哪一行开始读取数据 (DATAROW=)

当 IMPORT 过程读取分隔文件时，它会生成一个 DATA 步来导入数据。你可以使用特定于输入数据源的选项和语句来控制结果。

IMPORT 过程生成指定的输出 SAS 数据集，并将导入信息写入 SAS 日志。日志显示由 IMPORT 过程生成的 DATA 步代码。

### PROC IMPORT 语法

IMPORT 过程将外部数据文件导入 SAS 数据集。

```
PROC IMPORT
DATAFILE="filename" | TABLE="tablename"
OUT=<libref.>SAS-data-set<SAS-data-set-options>
<DBMS=identifier>REPLACE>;
```

```
DATAFILE="filename" | "fileref"
```

指定输入 PC 文件、电子表格或分隔外部文件的完整路径和文件名或 fileref。fileref 是与输出文件的物理位置关联的 SAS 名称。要分配 fileref，请使用 FILENAME 语句。

如果你指定的 fileref、完整路径和文件名不包含特殊字符，则可以省略引号。

### 限制

IMPORT 过程不支持 FILENAME 语句的设备类型或访问方法，DISK 除外。例如，IMPORT 过程不支持 TEMP 设备类型，该类型创建临时外部文件。

IMPORT 过程仅在 SAS 支持该数据类型时才能导入数据。SAS 支持数值型和字符型数据，但不支持（例如）二进制对象。如果你想要导入的数据是一种类型

