
## 11.7 注释：生成了缺失值

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_324_0.png)

当 SAS 由于数据中已有的缺失值而无法计算变量的值时，会出现缺失值注释。这不一定是问题。可能你的数据包含合理的缺失值，并且将新变量设为缺失是可取的处理方式。但也可能缺失值是由错误导致的，你需要修正程序或数据。一个好规则是将缺失值注释视为一个标志，提醒你检查错误。

**示例** 这里再次给出蟾蜍跳远比赛的数据，包括蟾蜍的名字、体重以及三次试跳中每次跳跃的距离：

```
Lucky 2.3 1.9 . 3.0
Spot 4.6 2.5 3.1 .5
Tubs 7.1 . . 3.8
Hop 4.5 3.2 1.9 2.6
Noisy 3.8 1.3 1.8 1.5
Winner 5.7 . . .
```

注意有几只蟾蜍在一次或多次跳跃中存在缺失值。为了计算平均跳跃距离，以下 SAS 日志中的程序读取原始数据，将三次跳跃的值相加，然后除以三：

```
1   DATA toads;
2      INFILE 'c:\MyRawData\ToadJump.dat';
3      INPUT ToadName $ Weight Jump1 Jump2 Jump3;
4      AverageJump = (Jump1 + Jump2 + Jump3) / 3;
5   RUN;
NOTE: The infile 'c:\MyRawData\ToadJump.dat' is:
      FILENAME=c:\MyRawData\ToadJump.dat,
      RECFM=V,LRECL=256
NOTE: 7 records were read from the infile 'c:\MyRawData\ToadJump.dat'.
      The minimum record length was 3.
      The maximum record length was 19.
NOTE: SAS went to a new line when INPUT statement reached past the end of
      a line.
NOTE: ❶ Missing values were generated as a result of performing an
      operation on missing values.
      ❷ Each place is given by: (Number of times) at (Line):(Column)
         3 at 4:25
NOTE: The data set WORK.TOADS has 6 observations and 6 variables.
```

由于数据中存在缺失值，SAS 无法为某些蟾蜍计算 AverageJump。作为响应，SAS 打印了缺失值注释，该注释有两个部分：

- 1. ❶ 注释的第一部分说明 SAS 被迫将一些值设为缺失。
- 2. ❷ 第二部分有点隐晦。SAS 列出值被设为缺失的次数。这通常对应于生成缺失值的观测数，除非问题发生在 DO 循环内。接下来 SAS 说明它在程序中遇到问题的位置。在前面的示例中，SAS 将三个值设为缺失；在第 4 行，第 25 列。查看程序，你可以看到第 4 行是计算 AverageJump 的行，第 25 列包含第一个加号。查看原始数据，你可以看到三个观测的 Jump1、Jump2 或 Jump3 存在缺失值。这些观测就是缺失值注释中提到的三次。

**查找缺失值** 在这种情况下，很容易找到具有缺失值的观测。但如果你有包含数百或数百万个观测的数据集，就不能只是瞥一眼数据。在这种情况下，你可以使用如下的子集 IF 语句来筛选有问题的观测：

```
DATA missing;
   INFILE 'c:\MyRawData\ToadJump.dat';
   INPUT ToadName $ Weight Jump1 Jump2 Jump3;
   AverageJump = (Jump1 + Jump2 + Jump3) / 3;
   IF AverageJump = .;
RUN;
```

一旦你只选择了具有缺失值的观测，就可以使用 Viewtable 或 PROC PRINT 检查它们。下面是 Viewtable 显示 AverageJump 具有缺失值的观测：

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_325_0.png)

**使用 SUM 和 MEAN 函数** 在计算总和或均值时，通过使用 SUM 或 MEAN 函数而不是算术表达式，你可能能够规避这个问题。在前面的程序中，你可以删除这一行：

```
AverageJump = (Jump1 + Jump2 + Jump3) / 3;
```

并替换为这一行：

```
AverageJump = MEAN(Jump1, Jump2, Jump3);
```

SUM 和 MEAN 函数在计算时只使用非缺失值。在这个示例中，你仍然会为一只蟾蜍 Winner 得到缺失值注释，因为它三次跳跃都有缺失值。

## 11.8 注释：数值已转换为字符（或反之）

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_326_0.png)

即使只有两种数据类型——数值型和字符型，SAS 程序员有时也会把变量弄混。当你意外混用数值变量和字符变量时，SAS 会尝试通过按需将变量从数值转换为字符或反之来修正你的程序。程序员有时会忽略这个问题，但这不是一个好主意。如果你忽略这条消息，它可能会反过来困扰你，因为修正会导致新的不兼容。如果确实需要转换变量，你应该自己显式地进行转换，这样你就知道你的变量在做什么。

**示例** 为了展示 SAS 如何处理这种不兼容，下面是某个班级的数据。每行数据包含学生的 ID 号、姓名和两次考试的分数。

```
110 Linda 53 60
203 Derek 72 64
105 Kathy 98 82
224 Michael 80 55
```

教师运行以下程序来读取数据并创建名为 SCORES 的永久 SAS 数据集。

```
LIBNAME students 'c:\MySASLib';
DATA students.scores;
   INFILE 'c:\MyRawData\TestScores.dat';
   INPUT StudentID Name $ Score1 Score2 $;
RUN;
```

创建永久 SAS 数据集后，教师运行一个程序来计算总分并截取 StudentID 的第一位数字。（班级第 1 部分的学生 ID 以 1 开头，而第 2 部分的学生 ID 以 2 开头。）以下是该程序的日志：

```
2    DATA grades;
3       SET students.scores;
4       TotalScore = Score1 + Score2;
5       Class = SUBSTR(StudentID,2,1);
6    RUN;

NOTE: Character values have been converted to numeric values at the places given by: (Line):(Column).
      4:26
NOTE: Numeric values have been converted to character values at the places given by: (Line):(Column).
      5:19
NOTE: There were 4 observations read from the data set STUDENTS.SCORES.
NOTE: The data set WORK.GRADES has 4 observations and 6 variables.
NOTE: DATA statement used (Total process time):
      real time           0.04 seconds
      cpu time            0.04
```

该程序产生两个“值已转换”注释。第一次转换发生在第 4 行第 26 列。查看日志的第 4 行，你可以看到变量名 Score2 出现在第 26 列。Score2 被意外输入为字符变量，因此 SAS 必须将其转换为数值，然后才能将其加到 Score1 中以计算 TotalScore。

第二次转换发生在第 5 行第 19 列。查看日志的第 5 行，你可以看到变量 StudentID 出现在第 19 列。StudentID 被输入为数值变量，但 SUBSTR 函数要求字符变量，因此 SAS 被迫将 StudentID 转换为字符。

### 转换变量

你可以回去用正确的类型重新输入原始数据，但转换原始数据并不实际。相反，你可以将变量从一种类型转换为另一种类型。要将变量从字符转换为数值，使用 INPUT 函数。要从数值转换为字符，使用 PUT 函数。最常见的是，你会在赋值语句中使用这些函数，语法如下：

```
newvar = INPUT(oldvar, informat); newvar = PUT(oldvar, format);
```

这两个略显古怪的函数是 PUT 和 INPUT 语句的近亲。正如 INPUT 语句使用输入格式（informats），INPUT 函数也使用输入格式；正如 PUT 语句使用输出格式（formats），PUT 函数也使用输出格式。这些函数可能令人困惑，因为它们相似——但不同。对于 INPUT 函数，输入格式必须是你正在转换成的类型——数值。相比之下，PUT 函数的输出格式必须是你正在转换的类型——数值。要转换前面程序中有问题的变量，你可以使用以下语句：

```
NewScore2 = INPUT(Score2, 2.); NewID = PUT(StudentID, 3.);
```

以下是显示包含转换 Score2 和 StudentID 语句的程序的日志：

```
7        DATA grades;
8        SET students.scores;
9        NewScore2 = INPUT(Score2, 2.);
10       NewID = PUT(StudentID, 3.);
11       NewID = PUT(StudentID, 3.);
12       Class = SUBSTR(NewID,2,1);
13       RUN;
NOTE: There were 4 observations read from the data set STUDENTS.SCORES.
NOTE: The data set WORK.GRADES has 4 observations and 8 variables.
NOTE: DATA statement used (Total process time):
real time        0.03 seconds
cpu time         0.03 seconds
```

注意，这个版本的程序运行时没有任何可疑消息。

3 在本讨论中，我们讨论的是将变量从数值转换为字符或反之，但你也可以使用 PUT 函数将一个字符值更改为另一个字符值。当你这样做时，oldvar 和 newvar 将是字符变量，格式将是字符格式。
