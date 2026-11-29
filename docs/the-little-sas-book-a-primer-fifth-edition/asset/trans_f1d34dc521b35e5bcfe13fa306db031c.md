

## 4.10 使用 PROC MEANS 汇总数据

人们在读取数据并确认其正确之后，通常想做的第一件事就是查看一些简单的统计量。诸如均值、标准差以及最小值和最大值这样的统计量能让你对数据有个直观感受。这类信息还能提醒你注意数据中的错误（例如，一场篮球比赛中出现 980 分这样的得分就很可疑）。MEANS 过程为数值型变量提供简单的统计量。

MEANS 过程以关键字 PROC MEANS 开头，后跟选项：

```
PROC MEANS options;
```

有些选项控制数据的汇总方式。

- MAXDEC = n | 指定显示的小数位数
- MISSING | 将缺失值视为有效的汇总分组

其他选项用于请求特定的汇总统计量：

- MAX | 最大值
- MIN | 最小值
- MEAN | 均值
- MEDIAN | 中位数
- MODE | 众数
- N | 非缺失值的个数
- NMISS | 缺失值的个数
- RANGE | 极差
- STDDEV | 标准差
- SUM | 总和

如果你没有指定任何汇总统计量，SAS 将打印每个变量的非缺失值个数、均值、标准差以及最小值和最大值。PROC MEANS 的更多选项列在第 9.3 节中。

如果你只使用 PROC MEANS 语句而不使用其他语句，那么你会得到数据集中所有数值型变量的统计量。以下是用于控制使用哪些变量的可选语句：

- BY variable-list; | BY 语句针对列表中变量的每个水平分别进行分析。数据必须先按这些变量排序。（你可以使用 PROC SORT 来完成排序。）
- CLASS variable-list; | CLASS 语句同样针对列表中变量的每个水平分别进行分析，但其输出比 BY 语句更紧凑，而且数据不必事先排序。
- VAR variable-list; | VAR 语句指定分析中要使用哪些数值型变量。如果省略该语句，SAS 将使用所有数值型变量。

**示例** 一家批发苗圃销售花园花卉，他们想按月汇总销售数据。下面的数据文件包含客户 ID、销售日期以及卖出的矮牵牛、金鱼草和金盏花的数量：

```
756-01	05/04/2013	120	80	110
834-01	05/12/2013	90	160	60
901-02	05/18/2013	50	100	75
834-01	06/01/2013	80	60	100
756-01	06/11/2013	100	160	75
901-02	06/19/2013	60	60	60
756-01	06/25/2013	85	110	100
```

下面的程序读取数据；计算一个新变量 Month，即销售的月份；使用 PROC SORT 按 Month 对数据排序；然后使用带 BY 语句的 PROC MEANS 按 Month 汇总数据。MAXDEC 选项被设为 0，因此不会打印小数位。

```sas
DATA sales;
   INFILE 'c:\MyRawData\Flowers.dat';
   INPUT CustID $ @9 SaleDate MMDDYY10. Petunia SnapDragon
             Marigold;
   Month = MONTH(SaleDate);
PROC SORT DATA = sales;
   BY Month;
* Calculate means by Month for flower sales;
PROC MEANS DATA = sales MAXDEC = 0;
   BY Month;
   VAR Petunia SnapDragon Marigold;
   TITLE 'Summary of Flower Sales by Month';
RUN;
```

以下是 PROC MEANS 的结果：

### 按月份汇总的花卉销售情况

**MEANS 过程**

**Month=5**

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Petunia | 3 | 87 | 35 | 50 | 120 |
| SnapDragon | 3 | 113 | 42 | 80 | 160 |
| Marigold | 3 | 82 | 26 | 60 | 110 |

**Month=6**

| 变量 | N | 均值 | 标准差 | 最小值 | 最大值 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Petunia | 4 | 81 | 17 | 60 | 100 |
| SnapDragon | 4 | 98 | 48 | 60 | 160 |
| Marigold | 4 | 84 | 20 | 60 | 100 |

## 4.11 将汇总统计量写入 SAS 数据集

有时你想把汇总统计量保存到一个 SAS 数据集中以便进一步分析，或与其它数据合并。例如，你可能想绘制办公室每小时的温度图，以说明它每天下午是如何升温并让你昏昏欲睡的，但你手上的仪器是每分钟记录一次数据。MEANS 过程可以压缩数据，计算每小时的平均温度，然后把结果保存到一个 SAS 数据集中，以便绘图。

在 PROC MEANS 中，有两种方法可以把汇总统计量保存到 SAS 数据集。你可以使用 OUTPUT 目标（在第 5.3 节中介绍），也可以使用 OUTPUT 语句。OUTPUT 语句的形式如下：

```
OUTPUT OUT = data-set output-statistic-list;
```

这里，data-set 是包含结果（可以是临时的，也可以是永久的）的 SAS 数据集名称，output-statistic-list 定义你想要哪些统计量以及相应的变量名。你可以使用多个 OUTPUT 语句和多个输出统计量列表。以下是 output-statistic-list 的一种可能形式：

```
statistic(variable-list) = name-list
```

这里，statistic 可以是 PROC MEANS 中可用的任何统计量（例如 SUM、N、MEAN），variable-list 定义你想输出 VAR 语句中的哪些变量，name-list 定义这些统计量的新变量名。新变量名必须与 variable-list 中相应变量的顺序一致。例如，下面的 PROC MEANS 语句生成一个名为 ZOOSUM 的新数据集，其中包含一条观测，变量为 LionWeight（狮子体重的均值）和 BearWeight（熊体重的均值）：

```
PROC MEANS DATA = zoo NOPRINT;
   VAR Lions Tigers Bears;
   OUTPUT OUT = zooosum MEAN(Lions Bears) = LionWeight BearWeight;
RUN;
```

PROC MEANS 语句中的 NOPRINT 选项告诉 SAS 无需产生任何打印结果，因为我们把结果保存到了 SAS 数据集中。§

OUTPUT 语句创建的 SAS 数据集将包含 output-statistic-list 中定义的所有变量；BY 或 CLASS 语句中列出的任何变量；再加上两个新变量 _TYPE_ 和 _FREQ_。如果没有 BY 或 CLASS 语句，那么该数据集只有一条观测。如果有 BY 语句，那么该数据集对 BY 组的每个水平都有一条观测。CLASS 语句对类变量交互的每个水平产生一条观测。_TYPE_ 变量的值取决于交互的水平。_TYPE_ 值为零的那条观测是总计。

**示例** 以下是某批发苗圃的销售数据，包含客户 ID；销售日期；以及卖出的矮牵牛、金鱼草和金盏花的数量：

```
756-01 05/04/2013 120 80 110
834-01 05/12/2013 90 160 60
901-02 05/18/2013 50 100 75
834-01 06/01/2013 80 60 100
756-01 06/11/2013 100 160 75
901-02 06/19/2013 60 60 60
756-01 06/25/2013 85 110 100
```

苗圃想汇总数据，使每个客户对应一条观测，其中包含售出植物数量的总和与均值，然后把结果保存到一个 SAS 数据集中以便进一步分析。下面的程序从文件中读取数据；按变量 CustID 排序；然后使用带 NOPRINT 选项的 MEANS 过程按 CustID 计算总和与均值。结果在 OUTPUT 语句中保存到一个名为 TOTALS 的 SAS 数据集。总和沿用原变量名 Petunia、SnapDragon 和 Marigold，均值则赋予新变量名 MeanP、MeanSD 和 MeanM。使用 PROC PRINT 显示 TOTALS 数据集：

```sas
DATA sales;
   INFILE 'c:\MyRawData\Flowers.dat';
   INPUT CustID $ @9 SaleDate MMDDYY10. Petunia SnapDragon Marigold;
   PROC SORT DATA = sales;
   BY CustID;
* Calculate means by CustomerID, output sum and mean to new data set;
PROC MEANS NOPRINT DATA = sales;
   BY CustID;
   VAR Petunia SnapDragon Marigold;
   OUTPUT OUT = totals
      MEAN(Petunia SnapDragon Marigold) = MeanP MeanSD MeanM
      SUM(Petunia SnapDragon Marigold) = Petunia SnapDragon Marigold;
PROC PRINT DATA = totals;
   TITLE 'Sum of Flower Data over Customer ID';
   FORMAT MeanP MeanSD MeanM 3.;
RUN;
```

结果如下：

### 按客户 ID 汇总的花卉数据

| Obs | CustID | _TYPE_ | _FREQ_ | MeanP | MeanSD | MeanM | Petunia | SnapDragon | Marigold |
|---:|---|---:|---:|---:|---:|---:|---:|---:|---:|
| 1 | 756-01 | 0 | 3 | 102 | 117 | 95 | 305 | 350 | 285 |
| 2 | 834-01 | 0 | 2 | 85 | 110 | 80 | 170 | 220 | 160 |
| 3 | 901-02 | 0 | 2 | 55 | 80 | 68 | 110 | 160 | 135 |

5 在 PROC MEANS 中使用 NOPRINT 选项与在 PROC SUMMARY 中使用该选项的效果相同。

6 关于 _TYPE_ 变量的更详细说明，请参阅 SAS 帮助与文档。

