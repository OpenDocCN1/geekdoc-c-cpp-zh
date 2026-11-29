
## 2.8 精选输入格式

| | 输入格式 | 定义 | 宽度范围 | 默认宽度 |
|---|---|---|---|---|
| **字符** | | | | |
| | $CHARw. | 读取字符数据——不去除前导或尾随空格 | 1–32,767 | 8 或变量长度 |
| | $UPCASEw. | 将字符数据转换为大写 | 1–32,767 | 8 |
| | $w. | 读取字符数据——去除前导空格 | 1–32,767 | 无 |
| **日期、时间和日期时间¹** | | | | |
| | ANYDTDTEw. | 以各种日期形式读取日期 | 5–32 | 9 |
| | DATEw. | 以 ddmmmyy 或<br>ddmmmyyyy 形式读取日期 | 7–32 | 7 |
| | DATETIMEw. | 以如下形式读取日期时间值：<br>ddmmmyy hh:mm:ss | 13–40 | 18 |
| | DDMMYYw. | 以 ddmmmyy 或<br>ddmmmyyyy 形式读取日期 | 6–32 | 6 |
| | JULIANw. | 以 yyyyddd 或<br>yyddd 形式读取儒略日期 | 5–32 | 5 |
| | MMDDYYw. | 以 mmddyy 或<br>mmddyyyy 形式读取日期 | 6–32 | 6 |
| | STIMERw. | 以 hh:mm:ss.ss<br>（或 mm:ss.ss，或 ss.ss）形式读取时间 | 1–32 | 10 |
| | TIMEw. | 以 hh:mm:ss.ss<br>（或 hh:mm）形式读取时间 | 5–32 | 8 |
| **数值** | | | | |
| | COMMAw.d | 去除嵌入的逗号和 $，将左<br>括号转换为负号 | 1–32 | 1 |
| | COMMAXw. | 与 COMMAw.d 类似，但逗号和句点的作用<br>相反 | 1–32 | 1 |
| | PERCENTw. | 将百分比转换为数值 | 1–32 | 6 |
| | w.d | 读取标准数值数据 | 1–32 | 无 |

| 输入格式 | 输入数据 | INPUT 语句 | 结果 |
|---|---|---|---|
| **字符** | | | |
| $CHARw. | my cat<br>my cat | INPUT Animal $CHAR10.; | my cat<br>my cat |
| $UPCASEw. | my cat | INPUT Name $UPCASE10.; | MY CAT |
| $w. | my cat<br>my cat | INPUT Animal $10.; | my cat<br>my cat |
| **日期、时间和日期时间** | | | |
| ANYDTDTEw. | 1jan1961<br>01/01/61 | INPUT Day ANYDTDTE10.; | 366<br>366 |
| DATEw. | 1jan1961<br>1 jan 61 | INPUT Day DATE10.; | 366<br>366 |
| DATETIMEw. | 1jan1960 10:30:15<br>1jan1961 10:30:15 | INPUT Dt DATETIME18.; | 37815<br>31660215 |
| DDMMYYw. | 01.01.61<br>02/01/61 | INPUT Day DDMMYY8.; | 366<br>367 |
| JULIANw. | 61001<br>1961001 | INPUT Day JULIAN7.; | 366<br>366 |
| MMDDYYw. | 01-01-61<br>01/01/61 | INPUT Day MMDDYY8.; | 366<br>366 |
| STIMERw. | 10:30<br>10:30:15 | INPUT Time STIMER8.; | 630<br>37815 |
| TIMEw. | 10:30<br>10:30:15 | INPUT Time TIME8.; | 37800<br>37815 |
| **数值** | | | |
| COMMAw.d | $1,000,001<br>(1,234) | INPUT Income COMMA10.; | 1000001<br>-1234 |
| COMMAXw. | $1.000.001<br>(1.234,25) | INPUT Value COMMAX10.; | 1000001<br>-1234.25 |
| PERCENTw. | 5%<br>(20%) | INPUT Value PERCENT5.; | 0.05<br>-0.2 |
| w.d | 1234<br>-12.3 | INPUT Value 5.1; | 123.4<br>-12.3 |

¹ SAS 日期值是从 1960 年 1 月 1 日起的天数。时间值是午夜后的秒数，日期时间值是 1960 年 1 月 1 日午夜后的秒数。

## 2.9 混合输入风格

三种主要输入风格各有优势。列表式最简单；列式稍微费些功夫；格式化输入是三者中最难的。然而，列式和格式化输入不要求变量之间有空格（或其他分隔符），并且可以读取嵌入的空格。格式化输入可以读取日期等特殊数据。有时你使用一种风格，有时使用另一种，而有时最简单的方法是组合使用多种风格。SAS 非常灵活，你可以为了方便而混合搭配任何输入风格。

**示例** 以下原始数据包含美国国家公园的信息：名称、州（或视情况而定的多个州）、建立年份以及以英亩为单位的面积：

```
    Yellowstone        ID/MT/WY 1872   4,065,493
    Everglades         FL 1934          1,398,800
    Yosemite           CA 1864            760,917
    Great Smoky Mountains NC/TN 1926     520,269
    Wolf Trap Farm     VA 1966                130
```

你可以用多种方式编写这些数据的 INPUT 语句——这正是本节的重点。以下程序展示了一种做法：

```
    * Create a SAS data set named nationalparks;
    * Read a data file NatPark.dat mixing input styles;
    DATA nationalparks;
       INFILE 'c:\MyRawData\NatPark.dat';
       INPUT ParkName $ 1-22 State $ Year @40 Acreage COMMA9.;
    RUN;
    PROC PRINT DATA = nationalparks;
       TITLE 'Selected National Parks';
    RUN;
```

注意，变量 ParkName 使用列式输入读取，State 和 Year 使用列表式输入读取，Acreage 使用格式化输入读取。以下是 PRINT 过程的结果。你也可以使用 Viewtable 查看数据。

**精选国家公园**

| 观测号 | ParkName | State | Year | Acreage |
| --- | --- | --- | --- | --- |
| 1 | Yellowstone | ID/MT/WY | 1872 | 4065493 |
| 2 | Everglades | FL | 1934 | 1398800 |
| 3 | Yosemite | CA | 1864 | 760917 |
| 4 | Great Smoky Mountains | NC/TN | 1926 | 520269 |
| 5 | Wolf Trap Farm | VA | 1966 | 130 |

有时程序员在混合输入风格时会遇到问题。当 SAS 读取一行原始数据时，它会使用一个指针来标记位置，但每种输入风格对指针的使用略有不同。使用列表式输入时，SAS 会自动扫描到下一个非空字段并开始读取。使用列式输入时，SAS 从你指定的确切列开始读取。但使用格式化输入时，SAS 直接开始读取——指针在哪里，SAS 就在哪里读取。

有时你需要显式移动指针，可以通过使用列指针 @n 来实现，其中 n 是 SAS 应移动到的列号。

在前面的程序中，列指针 @40 告诉 SAS 在读取 Acreage 的值之前移动到第 40 列。如果你从 INPUT 语句中移除列指针，如下所示，那么 SAS 会在 Year 之后立即开始读取 Acreage：

```
INPUT ParkName $ 1-22 State $ Year Acreage COMMA9.;
```

生成的输出将如下所示：

**精选国家公园**

| 观测号 | ParkName | State | Year | Acreage |
|---|---|---|---|---|
| 1 | Yellowstone | ID/MT/WY | 1872 | 4065 |
| 2 | Everglades | FL | 1934 | . |
| 3 | Yosemite | CA | 1864 | . |
| 4 | Great Smoky Mountains | NC/TN | 1926 | 5 |
| 5 | Wolf Trap Farm | VA | 1966 | . |

由于 Acreage 是使用格式化输入读取的，SAS 从指针所在的位置直接开始读取。以下是数据文件，顶部有用于计数列的列标尺，星号标出了 SAS 开始读取 Acreage 值的位置：

```
----+----1----+----2----+----3----+----4----+----5
Yellowstone        ID/MT/WY 1872 *  4,065,493
Everglades         FL 1934 *     1,398,800
Yosemite           CA 1864 *       760,917
Great Smoky Mountains NC/TN 1926 *     520,269
Wolf Trap Farm     VA 1966 *         130
```

COMMA9. 输入格式告诉 SAS 读取九列，即使这些列完全为空，SAS 也会照做。

列指针 @n 还有其他用途，只要你想让 SAS 在数据行内向后或向前跳过，就可以使用它。例如，你可以用它跳过不需要的数据，或使用不同的输入格式两次读取一个变量。

## 2.10 读取杂乱的原始数据

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_64_0.png)

有时你需要读取的数据根本无法整齐地排列成列，也没有可预测的长度。当你遇到这类杂乱的文件时，普通的列表式、列式或格式化输入根本不够用。你需要在工具箱中准备更多工具：比如 `@character` 列指针和冒号修饰符。

**`@character` 列指针** 在第 2.9 节中，我们向你展示了如何使用 `@` 列指针在读取数据之前移动到特定列。然而，有时你不知道数据的起始列，但你知道它总是出现在某个特定字符或单词之后。对于这类情况，你可以使用 `@character` 列指针。例如，假设你有一个包含养狗信息的数据文件。文件中的内容没有对齐，但你知道狗的品种总是跟在单词 Breed: 之后：你可以使用以下 INPUT 语句读取狗的品种：

```
INPUT @'Breed:' DogBreed $;
```

**冒号修饰符** 只要狗的品种名不超过 8 个字符（字符变量的默认长度），上述 INPUT 语句就能正常工作。因此，如果狗是牧羊犬，没问题；但如果狗是罗威纳犬，你只会得到 Rottweil。如果你在 INPUT 语句中为变量指定一个输入格式，例如 `$20.`，以告诉 SAS 该变量的字段为 20 个字符，那么无论这些列中是否有空格，SAS 都会读取 20 列。因此，DogBreed 变量可能包含数据行中狗的品种之后出现的不需要的字符。如果你只想让 SAS 读取到遇到空格或数据行末尾为止，可以在输入格式上使用冒号修饰符。要使用冒号修饰符，只需在输入格式前加一个冒号（:），例如用 `:$20.` 代替 `$20.`。

例如，给定以下这行原始数据，

```
My dog Sam  Breed: Rottweiler  Vet Bills: $478
```

下表显示了使用不同 INPUT 语句将得到的结果：

| 语句 | 变量 DogBreed 的值 |
| :--- | :--- |
| INPUT @'Breed:' DogBreed $; | Rottweil |
| INPUT @'Breed:' DogBreed $20.; | Rottweiler  Vet Bill |
| INPUT @'Breed:' DogBreed :$20.; | Rottweiler |

**示例** 每年，来自美国和加拿大各地的工程专业学生建造混凝土独木舟，并举办地区性和全国性比赛。比赛的一部分是划这些独木舟进行竞速。以下数据包含男子短距离比赛的最终结果。数据行以独木舟的名称开头，后面是学校和时间。
