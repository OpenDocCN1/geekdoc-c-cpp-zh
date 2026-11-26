

## 指定 SAS 格式

下表描述了报告中常用的一些 SAS 格式。

### 表 12.2 常用 SAS 格式

| 格式 | 描述 | 示例 |
| :--- | :--- | :--- |
| COMMAw.d | 指定包含逗号和小数位的值 | comma8.2 |
| DOLLARw.d | 指定包含美元符号、逗号和小数位的值 | dollar6.2 |
| MMDDYYw. | 指定形式为 09/12/17 (MMDDYY8.) 或 09/12/2017 (MMDDYY10.) 的日期值 | mmddyy10. |
| w. | 指定在 w 个空格中四舍五入到最接近整数的值 | 7. |
| w.d | 指定在 w 个空格中四舍五入到 d 个小数位的值 | 8.2 |
| $w. | 指定在 w 个空格中作为字符值的值 | $12. |
| DATEw. | 指定形式为 16OCT17 (DATE7.) 或 16OCT2017 (DATE9.) 的日期值 | date9. |

## 字段宽度

所有 SAS 格式都指定用于在输出中显示值的总字段宽度 (w)。例如，假设变量 Net 的最长值是一个四位数，例如 5400。要为 Net 指定 COMMAw.d 格式，您需要指定 5 或更大的字段宽度，因为它在输出中占据一个位置。您必须计算逗号，因为它在输出中占据一个位置。

注意：使用 SAS 格式时，请指定足够宽的字段宽度 (w) 以容纳最大可能的值。否则，值可能无法正确显示。

### 图 12.2 使用 FORMAT 语句指定字段宽度 (w)

```
format net comma5.0;
5 , 4 0 0
1 2 3 4 5
```

## 小数位数

对于数值变量，您还可以指定要在输出中显示的小数位数 (d)（如果有）。数字将四舍五入到指定的小数位数。在上面的示例中，不显示小数位数。

将整数 2030 写为 2,030.00 需要八个打印位置，包括两个小数位和小数点。

### 图 12.3 整数小数位数

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_217_0.png)

将 15374 格式化为带有美元符号、逗号和两位小数需要 10 个打印位置。

### 图 12.4 指定 10 个小数位数

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_217_1.png)

## 示例：数据值和格式

本表展示了使用不同格式、字段宽度和小数位数规范时，数据值的显示方式。

### 表 12.3 使用格式显示数据值

| 存储值 | 格式 | 显示值 |
| :--- | :--- | :--- |
| 38245.3975 | COMMA9.2 | 38,245.40 |
| 38245.3975 | 8.2 | 38245.40 |
| 38245.3975 | DOLLAR10.2 | $38,245.40 |
| 38245.3975 | DOLLAR9.2 | $38245.40 |
| 38245.3975 | DOLLAR8.2 | 38245.40 |
| 0 | MMDDYY8. | 01/01/60 |
| 0 | MMDDYY10. | 01/01/1960 |
| 0 | DATE7. | 01JAN60 |
| 0 | DATE9. | 01JAN1960 |

**提示** 如果格式太小，以下消息将写入 SAS 日志：
NOTE: At least one W.D format was too small for the number to be printed. The decimal might be shifted by the 'BEST' format.

## FORMAT 过程

### 定义

SAS 格式根据数据类型（数值、字符、日期、时间或时间戳）确定变量值的打印方式。

SAS informat 根据数据类型（数值、字符、日期、时间或时间戳）确定数据值的读取和存储方式。

### 关于 PROC FORMAT 的说明

SAS 为您提供可用于读取和写入数据的格式和 informat。但是，如果 SAS 格式或 informat 不满足您的需求，您可以使用 FORMAT 过程定义自己的格式和 informat。PROC FORMAT 将用户定义的格式和 informat 存储为 SAS 目录中的条目。

Work.Carsurvey 的以下输出中，Sex 的值为 1 或 2，Color 的值为 B、G、w 和 Y。SAS 不提供用于使 Sex 和 Color 的值更易读的格式。您可以创建自己的格式来格式化这些值。您还可以将格式应用于 Income 的值。

### 图 12.5 Work.Carsurvey 数据集

| 观测数 | 年龄 | 性别 | 收入 | 颜色 |
| :--- | :--- | :--- | :--- | :--- |
| 1 | 19 | 1 | 14000 | Y |
| 2 | 45 | 1 | 65000 | G |
| 3 | 62 | 2 | 35000 | W |
| 4 | 31 | 1 | 44000 | Y |
| 5 | 58 | 2 | 83000 | W |
| 6 | 68 | 1 | 44000 | B |
| 7 | 17 | 2 | 15000 | G |
| 8 | 70 | 2 | 33000 | B |

## PROC FORMAT 语句

要开始 PROC FORMAT 步骤，请使用 PROC FORMAT 语句。

### 语法，PROC FORMAT 语句：

```
PROC FORMAT <options>;
```

options 包括以下内容：

- LIBRARY=libref 指定用于存储用户定义格式永久目录的 SAS 库的 libref。
- FMTLIB 显示目录中所有格式的列表，以及它们值的描述。

每次使用 PROC FORMAT 创建格式时，格式都存储在格式目录中。如果 SAS 库不包含格式目录，SAS 会自动创建一个。如果您未指定 LIBRARY= 选项，格式将存储在名为 Work.Formats 的默认格式目录中。

libref Work 表示存储在 Work.Formats 中的任何格式都是临时格式；它仅在当前 SAS 会话中存在。

## 永久存储您的格式

要将格式存储在名为 Fmtlib.Formats 的永久格式目录中：

- 指定一个 LIBNAME 语句，将 libref 与要存储格式目录的永久 SAS 库相关联。

```
libname fmtlib 'c:\sas\formats\lib';
```

- 在 PROC FORMAT 语句中指定 LIBRARY= 选项，并指定 libref fmtlib。

```
PROC FORMAT LIBRARY=fmtlib;
```

LIBRARY= 选项接受格式库中的 libref 和 catalog，格式为 library.format。当 LIBRARY= 选项指定 libref 而不指定 catalog 时，PROC FORMAT 使用目录 Formats。

在后续 DATA 或 PROC 步骤中将用户定义的格式与变量关联时，请使用 LIBRARY libref 引用格式目录的位置。

在此 PROC FORMAT 步骤中创建的任何格式现在都存储在名为 Fmtlib.Formats 的永久格式目录中。

```
libname fmtlib 'C:\Users\Student1\formats\lib';
proc format library=fmtlib;
...more SAS statements...
run;
```

在上面的程序中，目录 Fmtlib.Formats 位于 SAS 库 C:\Users\Student1\formats\lib 中，该库由 libref Fmtlib 引用。

请注意，LIB= 是 LIBRARY= 选项的可接受缩写。

```
proc format lib=fmtlib;
```

## 定义唯一格式

### VALUE 语句

使用 VALUE 语句定义用于显示一个或多个值的格式。

### 语法，VALUE 语句：

```
VALUE format-name
   range1='label1'
   range2='label2'
   ...more-format-names...;
```

关于 format-name，以下内容为真：

- 如果格式适用于字符数据，格式名称必须以美元符号 ($) 开头。
- 格式名称必须是有效的 SAS 名称。
- 格式名称不能是现有 SAS 格式的名称。
- 格式名称不能以数字结尾。
- 在 VALUE 语句中指定时，格式名称不以句点结尾。
- 数值格式名称最长可为 32 个字符。
- 字符格式名称最长可为 31 个字符。

提示：如果您运行的 SAS 版本早于 SAS9.9，格式名称必须是长度最多为八个字符的 SAS 名称，且不能以数字结尾。

请注意，该语句以关键字 VALUE 开头，并在定义所有标签后以分号结尾。以下 VALUE 语句创建了 GENDER、AGEGROUP 和 SCOL 格式，用于指定稍后分别分配给变量 Sex、Age 和 Color 的描述性标签：

```
proc format;
   value gender
      1 = 'Male'
      2 = 'Female';
   value agegroup
      13 -< 20 = 'Teen'
      20 -< 65 = 'Adult'
      65 - HIGH = 'Senior';
   value $col
      'W' = 'Moon White'
      'B' = 'Sky Blue'
      'Y' = 'Sunburst Yellow'
      'G' = 'Rain Cloud Gray';
run;
```

VALUE 范围指定以下类型的值：

- 单个值，例如 24 或 's'
- 数值范围，例如 0-1500
- 用引号括起来的字符值范围，例如 'A'-'M'

