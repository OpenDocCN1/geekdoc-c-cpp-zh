

## 6.6 将汇总统计量与原始数据合并

有时你需要把汇总统计量与你的数据结合起来，比如你想把每个观测与组均值作比较，或者你想用组合计来计算百分比。为此，你可以使用 PROC MEANS 对数据进行汇总，并把结果放入一个新的数据集。然后使用一对一多（one-to-many）的匹配合并（match merge），把汇总后的数据与原始数据合并回去。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_204_0.png)

### 示例

一家运动鞋经销商正在考虑为最畅销的款式做特别促销。市场部副总裁要求你生成一份报告。报告应按运动类型（跑步、步行或交叉训练）划分，并显示每种款式在其所属类型内的销售百分比。对于每款鞋，原始数据文件包含款式名称、运动类型以及上一季度的总销售额：

```text
Max Flight      running 1930
Zip Fit Leather walking 2250
Zoom Airborne   running 4150
Light Step      walking 1130
Max Step Woven  walking 2230
Zip Sneak       c-train 1190
```

下面是程序：

```sas
DATA shoes;
   INFILE 'c:\MyRawData\Shoesales.dat';
   INPUT Style $ 1-15 ExerciseType $ Sales;
RUN;
PROC SORT DATA = shoes;
   BY ExerciseType;
RUN;
* Summarize sales by ExerciseType and print;
PROC MEANS NOPRINT DATA = shoes;
   VAR Sales;
   BY ExerciseType;
   OUTPUT OUT = summarydata SUM(Sales) = Total;
RUN;
PROC PRINT DATA = summarydata;
   TITLE 'Summary Data Set';
RUN;
* Merge totals with the original data set;
DATA shoesummary;
   MERGE shoes summarydata;
   BY ExerciseType;
   Percent = Sales / Total * 100;
RUN;
PROC PRINT DATA = shoesummary;
    BY ExerciseType;
    ID ExerciseType;
    VAR Style Sales Total Percent;
    TITLE 'Sales Share by Type of Exercise';
RUN;
```

这个程序虽然长，但很直观。它首先在一个 DATA 步中读取原始数据，并用 PROC SORT 对其排序。然后用 PROC MEANS 按变量 ExerciseType 对数据进行汇总。OUTPUT 语句告诉 SAS 创建一个名为 SUMMARYDATA 的新数据集，其中包含一个名为 Total 的变量，其值等于变量 Sales 的总和。NOPRINT 选项告诉 SAS 不要打印 PROC MEANS 的标准报告。取而代之的是，汇总数据集由 PROC PRINT 打印出来。

### 汇总数据集

| Obs | ExerciseType | _TYPE_ | _FREQ_ | Total |
|-----|--------------|--------|--------|-------|
| 1   | c-train      | 0      | 1      | 1190  |
| 2   | running      | 0      | 2      | 6080  |
| 3   | walking      | 0      | 3      | 5610  |

在程序的最后一部分，原始数据集 SHOES 与 SUMMARYDATA 合并，生成一个新数据集 SHOESUMMARY。这个 DATA 步计算了一个名为 Percent 的新变量。然后最后一个 PROC PRINT 输出最终报告，其中按 ExerciseType 列出每个款式的销售百分比。同时使用 BY 语句和 ID 语句会让这份报告呈现出略微不同的外观：

### 按运动类型划分的销售份额

| ExerciseType | Style  | Sales | Total | Percent |
|--------------|--------|-------|-------|---------|
| c-train      | Zip Sneak | 1190 | 1190 | 100.000 |

| ExerciseType | Style          | Sales | Total | Percent |
|--------------|----------------|-------|-------|---------|
| running      | Max Flight     | 1930  | 6080  | 31.743  |
|              | Zoom Airborne  | 4150  | 6080  | 68.257  |

| ExerciseType | Style            | Sales | Total | Percent |
|--------------|------------------|-------|-------|---------|
| walking      | Zip Fit Leather  | 2250  | 5610  | 40.107  |
|              | Light Step       | 1130  | 5610  | 20.143  |
|              | Max Step Woven   | 2230  | 5610  | 39.750  |

## 6.7 将总计与原始数据结合

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_206_0.png)

你可以使用 MEANS 过程创建一个包含总计（grand total）而不是 BY 组小计的数据集。但你不能用 MERGE 语句把总计与原始数据合并，因为没有一个共同的变量可用于合并。幸运的是，还有另一种办法。你可以像这样使用两个 SET 语句：

```sas
DATA new-data-set;
   IF _N_ = 1 THEN SET summary-data-set;
   SET original-data-set;
```

在这个 DATA 步中，original-data-set 是包含多个观测的数据集（即原始数据），而 summary-data-set 是只包含单个观测的数据集（即总计）。SAS 通过一个普通的 SET 语句读取 original-data-set，只是以直接的方式依次读取各个观测。SAS 也用 SET 语句读取 summary-data-set，但只在 DATA 步的第一次迭代中读取（即 _N_ 等于 1 时）。随后 SAS 会为 new-data-set 中的所有观测保留来自 summary-data-set 的变量值。

之所以可行，是因为用 SET 语句读取的变量会被自动保留。通常你不会注意到这一点，因为保留的值会被下一个观测覆盖。但在本例中，来自 summary-data-set 的变量只在 DATA 步的第一次迭代时被读取一次，然后为其余所有观测保留下来。其效果类似于 RETAIN 语句（见 3.10 节讨论）。当你想要把一个单观测与许多观测结合起来、而又没有共同变量时，都可以使用这一技巧。

### 示例

为了说明这与把 BY 组汇总统计量与原始数据合并有何不同，我们将使用与上一节相同的数据。一家运动鞋经销商正在考虑为最畅销的款式做特别促销。市场部副总裁要求你生成一份报告，显示每个款式占总销售额的百分比。对于每款鞋，原始数据文件包含款式名称、运动类型以及上一季度的销售额：

| Style | Type | Sales |
|---|---|---|
| Max Flight | running | 1930 |
| Zip Fit Leather | walking | 2250 |
| Zoom Airborne | running | 4150 |
| Light Step | walking | 1130 |
| Max Step Woven | walking | 2230 |
| Zip Sneak | c-train | 1190 |

下面是程序：

```sas
DATA shoes;
   INFILE 'c:\MyRawData\Shoesales.dat';
   INPUT Style $ 1-15 ExerciseType $ Sales;
RUN;
* Output grand total of sales to a data set and print;
PROC MEANS NOPRINT DATA = shoes;
   VAR Sales;
   OUTPUT OUT = summarydata SUM(Sales) = GrandTotal;
RUN;
PROC PRINT DATA = summarydata;
   TITLE 'Summary Data Set';
RUN;
* Combine the grand total with the original data;
DATA shoesummary;
   IF _N_ = 1 THEN SET summarydata;
   SET shoes;
   Percent = Sales / GrandTotal * 100;
RUN;
PROC PRINT DATA = shoesummary;
   VAR Style ExerciseType Sales GrandTotal Percent;
   TITLE 'Overall Sales Share';
RUN;
```

这个程序以一个 DATA 步开始，用于输入原始数据。然后 PROC MEANS 创建一个名为 SUMMARYDATA 的输出数据集，其中包含一个观测，含有一个名为 GrandTotal 的变量，其值等于 Sales 的总和。由于没有 BY 或 CLASS 语句，这将是一个总计。第二个 DATA 步使用两个 SET 语句把原始数据与总计结合起来，然后利用总计数据计算变量 Percent。

输出结果如下所示：

### 汇总数据集

| Obs | _TYPE_ | _FREQ_ | GrandTotal |
| --- | --- | --- | --- |
| 1 | 0 | 6 | 12880 |

### 总体销售份额

| Obs | Style | ExerciseType | Sales | GrandTotal | Percent |
| --- | --- | --- | --- | --- | --- |
| 1 | Max Flight | running | 1930 | 12880 | 14.9845 |
| 2 | Zip Fit Leather | walking | 2250 | 12880 | 17.4689 |
| 3 | Zoom Airborne | running | 4150 | 12880 | 32.2205 |
| 4 | Light Step | walking | 1130 | 12880 | 8.7733 |
| 5 | Max Step Woven | walking | 2230 | 12880 | 17.3137 |
| 6 | Zip Sneak | c-train | 1190 | 12880 | 9.2391 |

⁵关于 _N_ 的说明见 6.15 节。

## 6.8 用事务更新主数据集

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_208_0.png)

UPDATE 语句的使用远不如 MERGE 语句频繁，但对于那些需要用零散的新信息来更新主数据集的场合，它正合适。银行账户就是这类面向事务的数据的一个好例子，因为它会被定期地存入和支出所更新。

UPDATE 语句与 MERGE 语句类似，因为两者都是通过公共变量匹配观测来合并数据集。⁶ 然而，它们之间有一些关键区别：

-   第一，使用 UPDATE 时，结果主数据集对每个公共变量的唯一取值始终只有一个观测。这样，你每次存入工资时，银行账户就不会新增一个观测。
-   第二，事务数据集中的缺失值不会覆盖主数据集中已有的值。这样，你就不必在每次取款时都重新输入你的地址和税号。

UPDATE 语句的基本形式是

```sas
DATA master-data-set;
  UPDATE master-data-set transaction-data-set;
  BY variable-list;
```

关于 UPDATE 语句，有几点需要记住。你只能指定两个数据集：一个主数据集和一个事务数据集。两个数据集都必须按其公共变量排序。此外，这些 BY 变量的值在主数据集中必须是唯一的。以银行为例，一个账户可以有许多笔事务，但在主数据集中每个账户只能有一个观测。

### 示例

一家医院维护着一个包含患者信息的主数据库。下面是一个样例。每条记录包含患者的账号、姓、地址、出生日期、性别、保险代码，以及该患者信息最后一次更新的日期。

```
620135 Smith 234 Aspen St. 12-21-1975 m CBC 02-16-1999
645722 Miyamoto 65 3rd Ave. 04-03-1936 f MCR 05-30-1999
645739 Jensvold 505 Glendale Ave. 06-15-1960 f HLT 09-23-2006
874329 Kazoyan 76-C La Vista . 0000 . MCD 01-15-2011
```

每当有患者入院时，入院处的工作人员都会核对该患者的数据。他们为每位新患者，以及任何状态发生变化的复诊患者，创建一条事务记录。这里有三条事务：

```
620135 . . HLT 06-15-2012
874329 . . 04-24-1954 m . 06-15-2012
235777 Harmon 5656 Land Way 01-18-2000 f MCD 06-15-2012
```

第一条事务针对的是一位保险信息发生变化的复诊患者。第二条事务为一位复诊患者补全缺失的信息。最后一条事务针对的是一位必须添加到数据库中的新患者。

