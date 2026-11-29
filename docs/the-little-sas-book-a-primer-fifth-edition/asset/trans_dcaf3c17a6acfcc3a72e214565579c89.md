

```
Bellatorum School: CSULA Time: 1:40.5
The Kraken School: ASU Time: 1:45.35
Black Widow School: UoA Time: 1:33.7
Koicrete School: CSUF Time: 1:40.25
Khaos School: UNLV Time: 2:03.45
Max School: UCSD Time: 1:26.47
Hakuna Matata School: UCLA Time: 1:20.64
Prospector School: CPSLO Time: 1:12.08
Andromeda School: CPP Time: 1:25.1
Kekoa... School: UHM Time: 1:24.49
```

你可以看到，由于独木舟名称的字符数并不总是相同，学校名称没有对齐在同一列上。此外，时间值有时是六个字符，有时是七个字符。下面的 SAS 程序只读取学校名称和时间：

```sas
DATA canoeresults;
   INFILE 'c:\MyRawData\Canoes.dat';
   INPUT @'School:' School $ @'Time:' RaceTime :STIMER8.;
RUN;
PROC PRINT DATA = canoeresults;
   TITLE "Concrete Canoe Men's Sprint Results";
RUN;
```

这个 INPUT 语句使用 @'School:' 和 @'Time:' 来定位列指针，从而读取学校名称和时间。由于时间的字符数并不总是相同，因此使用带有冒号修饰符的输入格式 :STIMER8. 来读取时间。如果没有冒号修饰符，当数据行上的字符用完时，SAS 就会转到新的数据行去尝试读取时间值。

以下是 PRINT 过程的结果。你也可以使用 Viewtable 查看数据。

### 混凝土独木舟男子短距离赛结果

| 观测号 | 学校 | RaceTime^11 |
| --- | --- | --- |
| 1 | CSULA | 100.50 |
| 2 | ASU | 105.35 |
| 3 | UoA | 93.70 |
| 4 | CSUF | 100.25 |
| 5 | UNLV | 123.45 |
| 6 | UCSD | 86.47 |
| 7 | UCLA | 80.64 |
| 8 | CPSLO | 72.08 |
| 9 | CPP | 85.10 |
| 10 | UHM | 84.49 |

9 也可以在 LENGTH 或 INFORMAT 语句中定义变量的长度，而不必在 INPUT 语句中定义。当变量的长度在 INPUT 语句之前就已定义时，SAS 会一直读取，直到遇到空格或达到该变量的长度为止——这与使用冒号修饰符的行为相同。INFORMAT 语句在第 2.21 节中介绍，LENGTH 语句在第 1.12 节中介绍。

10 空格是默认的分隔符。这种方法同样适用于使用其他分隔符的文件。有关读取分隔数据的更多信息，请参见第 2.15 节和第 2.16 节。

11 注意，时间是以秒为单位打印的。第 4.6 节讨论了如何把这些值格式化为分和秒。

## 2.11 每个观测读取多行原始数据

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_66_0.png)

在典型的原始数据文件中，每一行数据代表一个观测，但有时每个观测的数据会分散在多行上。由于 SAS 在 INPUT 语句尚未读取完所有变量而数据已经用完时会自动转到下一行，你完全可以放手让 SAS 自己判断何时转到新的一行。但如果你知道自己的数据文件中每个观测有多行原始数据，那么由你明确告诉 SAS 何时转到下一行，比让 SAS 自己去琢磨要好得多。这样，你的日志里就不会出现那条令人起疑的“SAS 转到了新行”的提示。要告诉 SAS 何时跳到新的一行，只需在 INPUT 语句中添加行指针。

行指针——斜杠（/）和井号加数字（#n）——就像路标一样告诉 SAS“走这条路”。要为单个观测读取多行原始数据，只需在 INPUT 语句中插入一个斜杠，就能跳到下一行原始数据。#n 行指针执行同样的操作，只是你需要指定行号。#n 中的 n 代表该观测所对应的原始数据行号；因此 #2 表示转到该观测的第二行，#4 表示转到第四行。你甚至可以用 #n 行指针往回跳，例如先读取第 4 行，再读取第 3 行。斜杠更简单，而 #n 更灵活。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_66_1.png)

**示例** 一位同事正打算规划他的下一个暑假，但他想去一个天气正合适的地方。他从气象数据库中获取了数据。遗憾的是，他还没完全弄明白如何从该数据库导出数据，结果生成了一个相当古怪的文件。

该文件包含阿拉斯加、佛罗里达和北卡罗来纳三州七月份的气温信息。（如果你的同事选择了最后一个州，说不定他还能去参观 SAS 总部。）第一行是城市和州，第二行列出正常最高气温和正常最低气温（以华氏度为单位），第三行是历史最高与最低气温：

```
Nome AK
55 44
88 29
Miami FL
90 75
97 65
Raleigh NC
88 68
105 50
```

以下程序从名为 Temperature.dat 的文件中读取天气数据：

```sas
* Create a SAS data set named highlow;
* Read the data file using line pointers;
DATA highlow;
   INFILE 'c:\MyRawData\Temperature.dat';
   INPUT City $ State $
         / NormalHigh NormalLow
         #3 RecordHigh RecordLow;
RUN;
PROC PRINT DATA = highlow;
   TITLE 'High and Low Temperatures for July';
RUN;
```

这个 INPUT 语句从第一行数据中读取 City 和 State 的值。接着斜杠告诉 SAS 先移到下一行数据的第 1 列，然后再读取 NormalHigh 和 NormalLow。同样，#3 告诉 SAS 先移到该观测第三行数据的第 1 列，然后再读取 RecordHigh 和 RecordLow。照例，编写这个 INPUT 语句的方式不止一种。你可以把斜杠换成 #2，或者把 #3 换成斜杠。

日志中会出现以下注释：

```
NOTE: 9 records were read from the infile 'c:\MyRawData\Temperature.dat'.
      The minimum record length was 9.
      The maximum record length was 10.
------------------------------------------------------------
NOTE: The data set WORK.HIGHLOW has 3 observations and 6 variables.
------------------------------------------------------------
```

注意，虽然从外部文件中读取了九条记录，但 SAS 数据集只包含三个观测。通常这会让你心里敲响警钟，但在这里它恰恰证实了：正如计划的那样，每个观测确实读取了三行数据。你应当始终检查日志，尤其是在使用行指针的时候。

以下是 PRINT 过程的结果。你也可以使用 Viewtable 查看数据。

### 七月的高低温

| 观测号 | 城市 | 州 | NormalHigh | NormalLow | RecordHigh | RecordLow |
|---|---|---|---|---|---|---|
| 1 | Nome | AK | 55 | 44 | 88 | 29 |
| 2 | Miami | FL | 90 | 75 | 97 | 65 |
| 3 | Raleigh | NC | 88 | 68 | 105 | 50 |

## 2.12 每行原始数据读取多个观测

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_68_0.png)

数据也该有一条墨菲定律：数据能呈现成什么形式，就一定会呈现成什么形式。通常 SAS 假定每行原始数据最多代表一个观测。当每行原始数据包含多个观测时，你可以在 INPUT 语句末尾使用双重的尾部 @ 符号（@@）。这个行保持说明符就像一块停车标志，告诉 SAS“停下，把这一行原始数据留住”。SAS 会保持该行数据，继续读取观测，直到数据用完，或者遇到一个不以双尾部 @@ 结尾的 INPUT 语句为止。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_68_1.png)

**示例** 假设你有一位同事正在规划假期，他拿到一个文件，里面包含他正在考虑的三个城市的降雨量（以英寸为单位）数据。该文件包含每个城市的名称、州、七月份的平均降雨量，以及七月份有可测量降水的平均天数。原始数据如下所示：

```
Nome AK 2.5 15 Miami FL 6.75
18 Raleigh NC . 12
```

注意，在这个数据文件中，第一行在第二个观测的中间就结束了。以下程序从名为 Precipitation.dat 的文件中读取这些数据，并使用 @@，使 SAS 不会为每个观测自动转到新的一行原始数据：

```sas
* Input more than one observation from each record;
DATA rainfall;
   INFILE 'c:\MyRawData\Precipitation.dat';
   INPUT City $ State $ NormalRain MeanDaysRain @@;
RUN;
PROC PRINT DATA = rainfall;
   TITLE 'Normal Total Precipitation and';
   TITLE2 'Mean Days with Precipitation for July';
RUN;
```

