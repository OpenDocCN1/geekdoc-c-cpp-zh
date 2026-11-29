
对于每场主场比赛，他们都有以下信息：客队名称、特许经营摊位和看台的洋葱圈销量、每支球队的安打数，以及每支球队的最终得分。以下是名为 OnionRing.dat 的数据文件示例。为便于参考，数据上方放置了一个显示列号的列标尺：

```text
----+----1----+----2----+----3----+----4
Columbia Peaches     35  67   1  10   2   1
Plains Peanuts      210      2   5   0   2
Gilroy Garlics      151035 12  11   7   6
Sacramento Tomatoes 124  85  15   4   9   1
```

注意，该数据文件具有以下特点，所有这些都使它成为列输入的绝佳候选。所有值都对齐在列中，队名中包含内嵌空格，缺失值为空，并且有一处数据值之间没有空格。（那些 Gilroy Garlics 的球迷一定非常热爱洋葱圈。）

以下程序展示了如何使用列输入读取这些数据：

```sas
* Create a SAS data set named sales;
* Read the data file OnionRing.dat using column input;
DATA sales;
   INFILE 'c:\MyRawData\OnionRing.dat';
   INPUT VisitingTeam $ 1-20 ConcessionSales 21-24 BleacherSales 25-28
         OurHits 29-31 TheirHits 32-34 OurRuns 35-37 TheirRuns 38-40;
RUN;
* Print the data to make sure the file was read correctly;
PROC PRINT DATA = sales;
   TITLE 'SAS Data Set Sales';
RUN;
```

变量 VisitingTeam 是字符型（由 $ 指示），读取第 1 至第 20 列中的客队名称。变量 ConcessionSales 和 BleacherSales 分别读取第 21 至第 24 列和第 25 至第 28 列中的特许经营摊位销量和看台销量。主队安打数 OurHits 和客队安打数 TheirHits 分别读取第 29 至第 31 列和第 32 至第 34 列。主队得分数 OurRuns 读取第 35 至第 37 列，而客队得分数 TheirRuns 读取第 38 至第 40 列。

以下是 PRINT 过程的结果。你也可以使用 Viewtable 查看数据。

## SAS 数据集 Sales

| Obs | VisitingTeam | ConcessionSales | BleacherSales | OurHits | TheirHits | OurRuns | TheirRuns |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Columbia Peaches | 35 | 67 | 1 | 10 | 2 | 1 |
| 2 | Plains Peanuts | 210 | . | 2 | 5 | 0 | 2 |
| 3 | Gilroy Garlics | 15 | 1035 | 12 | 11 | 7 | 6 |
| 4 | Sacramento Tomatoes | 124 | 85 | 15 | 4 | 9 | 1 |

## 2.7 读取非标准格式的原始数据

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_58_0.png)

有时原始数据并不是直截了当的数值或字符。例如，我们人类很容易把数字 1,000,001 读作一百万零一，但你可信赖的计算机却把它看作一个字符串。虽然内嵌的逗号让我们更容易理解这个数字，但没有一些指令，计算机就无法识别这个数字。在 SAS 中，使用输入格式（informats）来告诉计算机如何解释这类数据。

只要你有非标准数据，输入格式就很有用。（标准数值数据只包含数字、小数点、正负号以及用于科学记数法的 E。）带有内嵌逗号或美元符号的数字是非标准数据的例子。其他例子包括十六进制或压缩十进制格式的数据。SAS 也有用于读取这类数据的输入格式。

日期也许是最常见的非标准数据。使用日期输入格式，SAS 会将诸如 10-31-2013 或 31OCT2013 这样的常规日期形式转换为一个数字，即自 1960 年 1 月 1 日以来的天数。这个数字被称为 SAS 日期值。（为什么是 1960 年 1 月 1 日？谁知道呢？也许 1960 年对 SAS 的创始人来说是美好的一年。）当你想要对日期进行计算时，这被证明极为有用。例如，你可以通过将一个日期减去另一个日期，轻松找出两个日期之间的天数。

输入格式通常有三种类型：字符、数值和日期。下一节将出现一个精选 SAS 输入格式的表格。这三种输入格式具有以下一般形式：

| 字符 | 数值 | 日期 |
|---|---|---|
| $informatw. | informatw. | informatw. |

$ 表示字符输入格式，informat 是输入格式的名称，w 是总宽度，d 是小数位数（仅限数值输入格式）。句点是输入格式名称中非常重要的部分。如果没有句点，SAS 可能会尝试将输入格式解释为变量名，而变量名默认不能包含除下划线以外的任何特殊字符。有两个输入格式没有名称：$w. 用于读取标准字符数据，w.d 用于读取标准数值数据。

使用输入格式的方法是在 INPUT 语句中将输入格式放在变量名之后；这称为格式化输入。以下 INPUT 语句是格式化输入的一个示例：

```sas
INPUT Name $10. Age 3. Height 5.1 BirthDate MMDDYY10.;
```

每个变量读取的列由起始点和输入格式的宽度决定。SAS 总是从第一列开始，因此第一个变量 Name 的数据值位于第 1 至第 10 列，其输入格式为 $10.。现在第二个变量的起始点是第 11 列，SAS 在第 11 至第 13 列读取 Age 的值。第三个变量 Height 的值位于第 14 至第 18 列。这五列包括小数位和小数点本身（例如 150.3）。最后一个变量 BirthDate 的值从第 19 列开始，并且是日期形式。

**示例** 这个例子说明了如何使用输入格式读取数据。以下数据文件 Pumpkin.dat 表示当地一场南瓜雕刻比赛的结果。每行包括参赛者的姓名、年龄、类型（雕刻或装饰）、南瓜参赛日期以及五位评委的评分。

```text
Alicia Grossman  13 c 10-28-2012 7.8 6.5 7.2 8.0 7.9
Matthew Lee      9 D 10-30-2012 6.5 5.9 6.8 6.0 8.1
Elizabeth Garcia 10 C 10-29-2012 8.9 7.9 8.5 9.0 8.8
Lori Newcombe    6 D 10-30-2012 6.7 5.6 4.9 5.2 6.1
Jose Martinez    7 d 10-31-2012 8.9 9.5 10.0 9.7 9.0
Brian Williams   11 C 10-29-2012 7.8 8.4 8.5 7.9 8.0
```

以下程序读取这些数据。请注意，输入这些数据有很多方法，所以如果你想象的是其他方法，那也没问题。

```sas
* Create a SAS data set named contest;
* Read the file Pumpkin.dat using formatted input;
DATA contest;
   INFILE 'c:\MyRawData\Pumpkin.dat';
   INPUT Name $16. Age 3. +1 Type $1. +1 Date MMDDYY10.
         (Score1-Score5) (4.1);
RUN;
* Print the data set to make sure the file was read correctly;
PROC PRINT DATA = contest;
   TITLE 'Pumpkin Carving Contest';
RUN;
```

变量 Name 的输入格式为 $16.，这意味着它是一个宽度为 16 列的字符变量。变量 Age 的输入格式为 3.，是数值型，宽度为三列，没有小数位。+1 跳过一列。变量 Type 是字符型，宽度为一列。变量 Date 的输入格式为 MMDDYY10.，读取形如 10-31-2013 或 10/31/2013 的日期，每个宽度为 10 列。其余变量 Score1 至 Score5 都需要相同的输入格式 4.1。通过将变量和输入格式放在单独的括号中，你只需列出一次输入格式。

以下是 PRINT 过程的结果。你也可以使用 Viewtable 查看数据。

## 南瓜雕刻比赛

| Obs | Name | Age | Type | Date¹ | Score1 | Score2 | Score3 | Score4 | Score5 |
|---:|---|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Alicia Grossman | 13 | c | 19294 | 7.8 | 6.5 | 7.2 | 8.0 | 7.9 |
| 2 | Matthew Lee | 9 | D | 19296 | 6.5 | 5.9 | 6.8 | 6.0 | 8.1 |
| 3 | Elizabeth Garcia | 10 | C | 19295 | 8.9 | 7.9 | 8.5 | 9.0 | 8.8 |
| 4 | Lori Newcombe | 6 | D | 19296 | 6.7 | 5.6 | 4.9 | 5.2 | 6.1 |
| 5 | Jose Martinez | 7 | d | 19297 | 8.9 | 9.5 | 10.0 | 9.7 | 9.0 |
| 6 | Brian Williams | 11 | C | 19295 | 7.8 | 8.4 | 8.5 | 7.9 | 8.0 |

¹ 第 3.8 节更详细地讨论了在 SAS 中使用日期。

² 注意，这些日期被打印为自 1960 年 1 月 1 日以来的天数。第 4.6 节讨论了如何将这些值格式化为可读日期。

