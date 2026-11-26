

> CLASS 语句比 BY 语句更易于使用，因为它不需要排序步骤。但是，当您的类别可能包含许多级别时，BY 组处理可能更高效。

## 使用 OUTPUT 语句创建汇总数据集

要将汇总统计量写入新数据集，请在 MEANS 过程中使用 OUTPUT 语句。

### OUTPUT 语句语法：

```
OUTPUT OUT=SAS-data-set statistic=variable(s);
```

- OUT= 指定输出数据集的名称。
- statistic= 指定要存储在输出数据集中的统计量。
- variable(s) 指定要创建的变量名称。这些变量表示 VAR 语句中列出的分析变量的统计量。

提示：您可以使用多个 OUTPUT 语句来创建多个 OUT= 数据集。

OUTPUT 语句将统计量写入新的 SAS 数据集。默认情况下，所有数值变量或 VAR 语句中指定的变量都会生成默认汇总统计量。要指定在新 SAS 数据集中生成的特定统计量，请在 OUTPUT 语句中指定 output-statistic-specification=variable-name。

以下示例创建 PROC MEANS 报告。

```
proc means data=cert.diabetes;
   var age height weight;       /* ** 41 ** */
   class sex;                   /* ** 42 ** */
   output out=work.diabetes_by_gender   /* ** 43 ** */
      mean=AvgAge AvgHeight AvgWeight
      min=MinAge MinHeight MinWeight;
run;
proc print data=work.diabetes_by_gender noobs;   /* ** 44 ** */
   title 'Diabetes Results by Gender';
run;
```

- 1. 指定分析变量。VAR 语句指定 PROC MEANS 对 Age、Height 和 Weight 变量计算默认统计量。
- 2. 指定分析的子组。CLASS 语句按 Sex 的值分隔分析。
- 3. 指定输出数据集选项。OUTPUT 语句创建 Work.Diabetes_By_Gender 数据集，并将均值写入新变量 AvgAge、AvgHeight 和 AvgWeight。该语句还将最小值写入新变量 MinAge、MinHeight 和 MinWeight。
- 4. 打印输出数据集 Work.Diabetes_By_Gender。NOBS 选项禁止显示观察编号。

以下输出来自 MEANS 过程的 Cert.Diabetes。

## 输出 15.7 Cert.Diabetes 的 PROC MEANS 输出

| 性别 | 观察数 | 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|---|---|---|
| F | 11 | Age | 11 | 48.9090909 | 13.3075508 | 16.0000000 | 63.0000000 |
| | | Height | 11 | 63.9090909 | 2.1191765 | 61.0000000 | 68.0000000 |
| | | Weight | 11 | 150.4545455 | 18.4464828 | 102.0000000 | 168.0000000 |
| M | 9 | Age | 9 | 44.0000000 | 12.3895117 | 15.0000000 | 54.0000000 |
| | | Height | 9 | 70.6666667 | 2.6457513 | 66.0000000 | 75.0000000 |
| | | Weight | 9 | 204.2222222 | 30.2893454 | 140.0000000 | 240.0000000 |

除您指定的变量外，PROC MEANS 还将以下变量添加到输出集中。

_FREQ_
包含给定输出级别所代表的观察数量。

_STAT_
如果您省略统计量关键字，则包含默认统计量的名称。

_TYPE_
包含关于类变量的信息。默认情况下，_TYPE_ 是数值变量。如果在 PROC 语句中指定 CHARTYPE，则 _TYPE_ 是字符变量。当使用超过 32 个类变量时，_TYPE_ 自动为字符变量。

以下输出来自 PRINT 过程的 Work.Diabetes_By_Gender。

## 输出 15.8 Work.Diabetes_By_Gender 的 PROC PRINT 输出

### 按性别划分的糖尿病结果

| 性别 | TYPE_ | FREQ_ | AvgAge | AvgHeight | AvgWeight | MinAge | MinHeight | MinWeight |
|---|---|---|---|---|---|---|---|---|
| | 0 | 20 | 46.7000 | 66.9500 | 174.650 | 15 | 61 | 102 |
| F | 1 | 11 | 48.9091 | 63.9091 | 150.455 | 16 | 61 | 102 |
| M | 1 | 9 | 44.0000 | 70.6667 | 204.222 | 15 | 66 | 140 |

提示：您可以在 PROC MEANS 语句中使用 NOPRINT 选项来禁止默认报告。

## FREQ 过程

### FREQ 过程有什么作用？

PROC FREQ 是一种用于提供 SAS 数据集描述性统计量的过程。该过程创建单向、双向和 n 向频数表。它还通过报告变量值的分布来描述数据。FREQ 过程创建交叉表，以通过显示每个变量值组合的观察数量来汇总两个或多个分类值的数据。

提示：最佳实践是将 TABLES 语句与 PROC FREQ 一起使用。

## FREQ 过程语法

FREQ 过程可以包含许多用于控制频数输出的语句和选项。

```
Syntax, FREQ procedure:
PROC FREQ <options>;
RUN;
```

以下表格列出了 PROC FREQ 语句中可用的选项。

### 表 15.4 PROC FREQ 语句选项

| 选项 | 描述 |
| :--- | :--- |
| COMPRESS | 如果有足够空间开始表格，则在与前一张单向表相同的页面上开始显示下一张单向频数表。默认情况下，仅当整个表格适合当前页面时，下一张单向表才开始在当前页面上。注意：COMPRESS 选项与 PAGE 选项不兼容。 |
| DATA=SAS-data-set | 为 PROC FREQ 要分析的 SAS 数据集命名。如果省略 DATA= 选项，则过程使用最近创建的 SAS 数据集。 |
| FORMCHAR(1,2,7)='formchar-string' | 定义用于构建交叉表显示单元格轮廓和分隔符的字符。formchar-string 应为三个字符长。这些字符用于绘制垂直分隔符（位置 1）、水平分隔符（位置 2）和垂直-水平交点（位置 7）。如果未指定 FORMCHAR= 选项，PROC FREQ 默认使用 `FORMCHAR(1,2,7)='|-+|'`。位置 1 默认值：`|` 这些字符用于绘制垂直分隔符。位置 2 默认值：- 这些字符用于绘制水平分隔符。位置 7 默认值：+ 这些字符用于绘制垂直和水平分隔符的交点。为 formchar-string 指定全空格会生成没有轮廓或分隔符的交叉表——例如，`FORMCHAR(1,2,7)=' '`。您可以在 formchar-string 中使用任何字符，包括十六进制字符。如果使用十六进制字符，必须在右引号后加上 x。 |
| NLEVELS | 显示“变量级别数”表，该表提供 TABLES 语句中每个变量的级别数量。 |
| NOPRINT | 禁止显示所有输出。当您只想创建输出数据集时，可以使用 NOPRINT 选项。 |
| `<ORDER=DATA | FORMATTED | FREQ | INTERNAL>=` | 指定在 TABLES 语句中请求的频数表和交叉表中变量级别的顺序。
ORDER= 选项可以采用以下值：
DATA
输入数据集中的出现顺序
FORMATTED
外部格式化值，但没有显式格式的数值变量除外，这些变量按其未格式化（内部）值排序
FREQ
按频数计数降序排列；观察数最多的级别在顺序中排在前面
INTERNAL
未格式化值
注意：ORDER= 选项不适用于缺失值，缺失值始终排在前面。 |
| PAGE | 每页仅显示一个表。否则，PROC FREQ 会在空间允许的情况下每页显示多个表。
注意：PAGE 选项与 COMPRESS 选项不兼容。 |

## 示例：创建单向频数表（默认）

默认情况下，FREQ 过程创建一个单向表，该表包含输入数据集中每个变量的每个值的频数、百分比、累积频数和累积百分比。在以下示例中，FREQ 过程为每个变量创建交叉表。

```
proc freq data=cert.usa;
run;
```

## 输出 15.9 Cert.Usa 的 PROC FREQ 输出

| 部门 | 频数 | 百分比 | 累积频数 | 累积百分比 |
| :--- | :--- | :--- | :--- | :--- |
| ADM10 | 5 | 33.33 | 5 | 33.33 |
| ADM20 | 4 | 26.67 | 9 | 60.00 |
| ADM30 | 2 | 13.33 | 11 | 73.33 |
| CAM10 | 3 | 20.00 | 14 | 93.33 |
| CAM20 | 1 | 6.67 | 15 | 100.00 |

