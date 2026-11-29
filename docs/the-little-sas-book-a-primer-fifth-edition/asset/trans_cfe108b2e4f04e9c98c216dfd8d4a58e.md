

### **MISSOVER**

默认情况下，如果 SAS 已到达数据行的末尾，而 INPUT 语句中仍有变量尚未被赋值，SAS 就会转到下一数据行去读取更多数据。MISSOVER 选项告诉 SAS：如果数据已经用完，不要转到下一数据行；而是为所有剩余的变量赋缺失值。下面的数据文件说明了该选项可能很有用的情形。该文件包含一门自定进度课程的测验成绩。由于并非所有学生都完成了所有测验，有些人的成绩比其他人的多。

```
Nguyen    89  76  91  82
Ramos     67  72  80  76  86
Robbins   76  65  79
```

以下程序读取五次测验成绩的数据，并为未完成的测验赋缺失值：

```
DATA class102;
   INFILE 'c:\MyRawData\AllScores.dat' MISSOVER;
   INPUT Name $ Test1 Test2 Test3 Test4 Test5;
RUN;
```

### **TRUNCOVER**

当你使用列输入或格式化输入读取数据，而部分数据行比其他行短时，就需要 TRUNCOVER 选项。如果某个变量的字段超出了数据行的末尾，那么默认情况下 SAS 会转到下一行去开始读取该变量的值。此选项告诉 SAS 读取该变量的数据，直到到达数据行的末尾，或到达格式或列范围中指定的最后一列，以先到者为准。下一个文件包含地址，由于街道名称中含有内嵌空格，必须使用列输入或格式化输入来读取。注意各数据行的长度都不相同。

```
John Garcia      114  Maple Ave.
Sylvia Chung    1302  Washington Drive
Martha Newton     45  S.E. 14th St.
```

该程序使用列输入读取地址文件。由于有些地址在变量 Street 的字段（第 22 至 37 列）结束之前就终止了，因此你需要 TRUNCOVER 选项。若没有 TRUNCOVER 选项，SAS 会尝试转到下一行去读取第一条和第三条记录的 Street 数据。

```
DATA homeaddress;
   INFILE 'c:\MyRawData\Address.dat' TRUNCOVER;
   INPUT Name $ 1-15 Number 16-19 Street $ 22-37;
RUN;
```

**TRUNCOVER** 与 MISSOVER 类似。如果数据行在变量的字段开始之前就结束了，两者都会为该变量赋缺失值。但当数据行在变量字段的中间结束时，TRUNCOVER 会取走已有的那部分数据，而 MISSOVER 则会为该变量赋缺失值。

## 2.15 使用 DATA 步读取分隔文件

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_74_0.png)

分隔文件是原始数据文件，其中用一个特殊字符分隔各个数据值。许多程序都能将数据保存为分隔文件，通常使用逗号或制表符作为分隔符。SAS 为 INFILE 语句提供了两个选项，使读取分隔数据文件变得容易：DLM= 选项和 DSD 选项。

### **DLM= 选项**

如果你使用列表输入读取数据，DATA 步会期望你的文件中各数据值之间以空格分隔。INFILE 语句中的 `DELIMITER=` 或 `DLM=` 选项允许你读取使用其他分隔符的数据文件。逗号和制表符是数据文件中常见的分隔符，但你只需在 `DLM=` 选项后用引号把分隔符字符括起来，就能读取以任意分隔符字符分隔的数据文件（例如 `DLM=','`）。如果你的分隔符是一个字符串，则使用 `DLMS=` 选项。

### **示例**

下面的文件以逗号分隔，学生姓名后面跟着他们在暑期阅读计划中每周阅读的书籍数量：

```
Grace,3,1,5,2,6
Martin,1,2,4,1,3
Scott,9,10,4,8,6
```

该程序使用列表输入读取书籍数据文件，并指定逗号为分隔符：

```
DATA reading;
   INFILE 'c:\MyRawData\Books.dat' DLM = ',';
   INPUT Name $ Week1 Week2 Week3 Week4 Week5;
RUN;
```

如果同样的数据在各值之间用的是制表符而不是逗号，那么你可以使用下面的程序来读取该文件。该程序使用了 `DLM='09'X` 选项。在 ASCII 中，09 是制表符的十六进制等价表示，而记法 `'09'X` 表示十六进制的 09。如果你的计算机使用 EBCDIC（IBM 大型机）而非 ASCII，则使用 `DLM='05'X`。

```
DATA reading;
   INFILE 'c:\MyRawData\Books.txt' DLM = '09'X;
   INPUT Name $ Week1 Week2 Week3 Week4 Week5;
RUN;
```

默认情况下，SAS 会把连续两个或更多分隔符解释为单个分隔符。如果你的文件中有缺失值，且连续两个分隔符表示一个缺失值，那么你在 INFILE 语句中还需要 DSD 选项。

### **DSD 选项**

INFILE 语句的 DSD（分隔符敏感数据，Delimiter-Sensitive Data）选项会为你做三件事。第一，它会忽略用引号括起的数据值中的分隔符。第二，它不会把引号读作数据值的一部分。第三，它把连续两个分隔符视为一个缺失值。DSD 选项假定分隔符是逗号。如果你的分隔符不是逗号，那么你可以将 `DLM=` 选项与 DSD 选项一起使用来指定分隔符。例如，要读取一个以制表符分隔的 ASCII 文件，且缺失值由两个连续的制表符表示，可使用

```
INFILE 'file-specification' DLM = '09'X DSD;
```

### **CSV 文件**

逗号分隔值文件（即 CSV 文件）是一种可以用 DSD 选项读取的常见文件类型。许多程序（例如 Microsoft Excel）都能将数据保存为 CSV 格式。这类文件以逗号作为分隔符，以连续逗号表示缺失值；如果某个数据值中含有逗号，则该值会用引号括起来。

### **示例**

下面的示例说明如何使用 DSD 选项读取 CSV 文件。Jerry 的咖啡店雇用本地乐队来吸引顾客。Jerry 记录了每支乐队在他店里演出的每个夜晚的顾客数量。乐队名称后面依次是日期以及晚上 8 点、9 点、10 点和 11 点在场的顾客人数。

```
Lupine Lights,12/3/2012,45,63,70,
Awesome Octaves,12/15/2012,17,28,44,12
"Stop, Drop, and Rock-N-Roll",1/5/2013,34,62,77,91
The Silveyville Jazz Quartet,1/18/2013,38,30,42,43
Catalina Converts,1/31/2013,56,,65,34
```

注意，其中一支乐队的名称含有内嵌逗号，因此用引号括了起来。另外，最后一支乐队在晚上 9 点这一时段有一个缺失的数据点，由两个连续逗号表示。在 INFILE 语句中使用 DSD 选项来读取该数据文件。此外，使用 DSD 选项时，如果你的数据行末尾有可能出现缺失数据（如本数据文件的第一行），那么添加 MISSOVER 选项也是明智的做法。MISSOVER 选项告诉 SAS：如果数据已经用完，不要转到下一数据行继续读取。下面是读取该数据文件的程序：

```
DATA music;
  INFILE "c:\MyRawData\Bands.csv" DLM = ',' DSD MISSOVER;
  INPUT BandName :$30. GigDate :MMDDYY10. EightPM NinePM TenPM ElevenPM;
  RUN;
PROC PRINT DATA = music;
  TITLE 'Customers at Each Gig';
RUN;
```

注意，对于 BandName 和 GigDate，我们使用了带冒号修饰符的输入格式。冒号修饰符告诉 SAS 按输入格式的长度读取（BandName 为 30，GigDate 为 10），或直到遇到分隔符为止，以先到者为准。由于乐队名称的长度超过默认的 8 个字符，我们对 BandName 使用 $30. 输入格式，最多读取 30 个字符。下面是 PROC PRINT 的结果。你也可以在 Viewtable 窗口中查看数据。

### **每场演出的顾客人数**

| Obs | BandName | GigDate¹² | EightPM | NinePM | TenPM | ElevenPM |
|---|---|---|---|---|---|---|
| 1 | Lupine Lights | 19330 | 45 | 63 | 70 | . |
| 2 | Awesome Octaves | 19342 | 17 | 28 | 44 | 12 |
| 3 | Stop, Drop, and Rock-N-Roll | 19363 | 34 | 62 | 77 | 91 |
| 4 | The Silveyville Jazz Quartet | 19376 | 38 | 30 | 42 | 43 |
| 5 | Catalina Converts | 19389 | 56 | . | 65 | 34 |

¹² 注意，这些日期被打印为自 1960 年 1 月 1 日以来的天数。4.6 节讨论了如何将这些值格式化为可读的日期。

