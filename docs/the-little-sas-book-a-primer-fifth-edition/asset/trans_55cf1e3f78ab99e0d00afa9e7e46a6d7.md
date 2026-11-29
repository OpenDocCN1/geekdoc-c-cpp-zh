
## 4.4 更改字符数据的排序顺序

乍一看，对字符数据进行排序似乎很简单。毕竟，每个人都知道 “A” 排在 “B” 前面。然而，“A” 是否排在 “a” 前面就不那么明显了。SAS 提供了数十种选项来控制字符数据的排序顺序（也称为**排序序列**）。本节将介绍其中的一些。

### ASCII 与 EBCDIC

z/OS 操作系统的默认排序序列是 EBCDIC。大多数其他操作系统的默认排序序列是 ASCII。从最低到最高，字符数据的基本排序顺序如下：

| | ASCII | EBCDIC |
| :--- | :--- | :--- |
| **最低** | 空格 | 空格 |
| | 数字 | 小写字母 |
| | 大写字母 | 大写字母 |
| | 小写字母 | 数字 |
| **最高** | | |

*注意：原文中的表格结构略有畸形。标准的排序比较通常列出从低到高的序列。根据标准的 SAS 文档：*
*ASCII 顺序（从低到高）：*
*   空格
*   数字
*   大写字母
*   小写字母

*EBCDIC 顺序（从低到高）：*
*   空格
*   小写字母
*   大写字母
*   数字

如果您只在一种操作环境中工作，这可能对您并不重要。但是，如果您需要在 Windows 上创建一个将在 z/OS 上使用的数据集，或者反过来，那么您可能希望数据按照该环境预期的顺序排序。您可以使用 `SORTSEQ=EBCDIC` 和 `SORTSEQ=ASCII` 选项来更改排序顺序：

```sas
PROC SORT SORTSEQ = EBCDIC;
```

### 语言排序

默认情况下，大写和小写字母会分开排序，但这并不是人们通常的排序方式。您可以使用语言排序来生成更直观的顺序。带有 `STRENGTH=PRIMARY` 子选项的 `SORTSEQ=LINGUISTIC` 选项告诉 SAS 忽略大小写。要使用这些选项，请像这样将它们添加到 PROC SORT 语句中：

```sas
PROC SORT SORTSEQ = LINGUISTIC (STRENGTH = PRIMARY);
```

这里有一些未排序的数据、按默认 ASCII 顺序排序的数据以及忽略大小写排序后的数据：

| 未排序 | 默认排序 | 语言排序 (STRENGTH=PRIMARY) |
| :--- | :--- | :--- |
| eva | ANNA | amanda |
| amanda | Zenobia | ANNA |
| Zenobia | amanda | eva |
| ANNA | eva | Zenobia |

当数字作为字符数据排序时，“10” 排在 “2” 之前。`NUMERIC_COLLATION=ON` 子选项告诉 SAS 将数字作为其数值等价物处理。

```sas
PROC SORT SORTSEQ = LINGUISTIC (NUMERIC_COLLATION = ON);
```

这里有一些未排序的数据、按默认排序的数据以及使用数字排序的数据：

| 未排序 | 默认排序 | 语言排序 (NUMERIC_COLLATION=ON) |
| :--- | :--- | :--- |
| 1500m freestyle | 100m backstroke | 50m freestyle |
| 200m breaststroke | 1500m freestyle | 100m backstroke |
| 100m backstroke | 200m breaststroke | 200m breaststroke |
| 50m freestyle | 50m freestyle | 1500m freestyle |

### 示例

以下数据包含姓名和地址。

```text
Seiki 100 A St.        Juneau  alaska
Wong  2 A St.          Honolulu Hawaii
Shaw  10 A St. Apt. 10 Juneau  Alaska
Smith 10 A St. Apt. 2  honolulu hawaii
```

此程序读取原始数据，然后对数据进行两次排序。首先，使用数字排序对 Street（街道）字段进行排序，然后忽略大小写对 State（州）字段进行排序。

```sas
DATA addresses;
   INFILE 'c:\\MyRawData\\Mail.dat';
   INPUT Name $6. Street $18. City $9. State $6.;
RUN;

PROC SORT DATA = addresses OUT = sortone
   SORTSEQ = LINGUISTIC (NUMERIC_COLLATION = ON);
   BY Street;

PROC PRINT DATA = sortone;
   TITLE 'Addresses Sorted by Street';
RUN;

PROC SORT DATA = addresses OUT = sorttwo
   SORTSEQ = LINGUISTIC (STRENGTH = PRIMARY);
   BY State;

PROC PRINT DATA = sorttwo;
   TITLE 'Addresses Sorted by State';
RUN;
```

以下是结果：

#### 按街道排序的地址

| Obs | Name | Street | City | State |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Wong | 2 A St. | Honolulu | Hawaii |
| 2 | Smith | 10 A St. Apt. 2 | honolulu | hawaii |
| 3 | Shaw | 10 A St. Apt. 10 | Juneau | Alaska |
| 4 | Seiki | 100 A St. | juneau | alaska |

#### 按州排序的地址

| Obs | Name | Street | City | State |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Seiki | 100 A St. | juneau | alaska |
| 2 | Shaw | 10 A St. Apt. 10 | Juneau | Alaska |
| 3 | Wong | 2 A St. | Honolulu | Hawaii |
| 4 | Smith | 10 A St. Apt. 2 | honolulu | hawaii |

当您使用 `STRENGTH=PRIMARY` 选项时，BY 分组会忽略大小写。在此示例中，值 alaska 和 Alaska 在一个 BY 组中，而 hawaii 和 Hawaii 在第二个 BY 组中。

<sup>2</sup> `SORTSEQ=` 选项的其他可能值包括 DANISH、FINNISH、ITALIAN、NORWEGIAN、POLISH、SPANISH 和 SWEDISH。

## 4.5 使用 PROC PRINT 打印您的数据

PRINT 过程可能是使用最广泛的 SAS 过程。您在本书中已经多次看到该过程用于打印 SAS 数据集的内容。在最简单的形式下，PROC PRINT 打印 SAS 数据集中所有观察值的所有变量。SAS 会决定格式输出数据的最佳方式，因此您不必担心每页能容纳多少个变量等问题。但 PROC PRINT 还有一些其他功能，您可能希望使用。

PRINT 过程只需要一条语句：

```sas
PROC PRINT;
```

默认情况下，SAS 使用最近创建的 SAS 数据集。如果您不想打印最近的数据集，请使用 `DATA=` 选项指定数据集。为了程序的清晰度，我们建议始终使用 `DATA=` 选项，因为并不总是很容易快速确定最后创建的是哪个数据集。

```sas
PROC PRINT DATA = data-set;
```

另外，SAS 会打印观察值编号以及变量的值。如果您不想要观察值编号，请在 PROC PRINT 语句中使用 `NOOBS` 选项。如果您使用 LABEL 语句定义变量标签，并且希望打印标签而不是变量名称，请同时添加 `LABEL` 选项。以下语句显示了所有这些选项：

```sas
PROC PRINT DATA = data-set NOOBS LABEL;
```

以下是有时很有用的可选语句：

- **BY** *变量列表*；BY 语句为每个新的 BY 变量值在输出中开始一个新部分，并在每个部分的顶部打印 BY 变量的值。数据必须预先按 BY 变量排序。
- **ID** *变量列表*；使用 ID 语句时，不会打印观察值编号。相反，ID 变量列表中的变量会显示在页面的左侧。
- **SUM** *变量列表*；SUM 语句打印列表中变量的总和。
- **VAR** *变量列表*；VAR 语句指定要打印哪些变量以及它们的顺序。如果没有 VAR 语句，SAS 数据集中的所有变量都会按照它们在数据集中出现的顺序打印。

### 示例

两个四年级班级的学生正在卖糖果，为一次特殊的实地考察活动筹集资金。筹集更多资金的班级将获得一盒免费糖果。以下是糖果销售结果的数据。学生的名字后面跟着他们的班级编号、交钱日期、糖果类型（薄荷糖或巧克力恐龙）以及售出的盒数：

```text
Adriana 21 3/21/2012 MP 7
Nathan 14 3/21/2012 CD 19
Matthew 14 3/21/2012 CD 14
Claire 14 3/22/2012 CD 11
Ian 21 3/24/2012 MP 18
Chris 14 3/25/2012 CD 6
Anthony 21 3/25/2012 MP 13
Erika 21 3/25/2012 MP 17
```

每个售出的糖果盒班级可获得 $1.25。老师想要一份报告，显示每个班级的收益金额、每个学生获得的收益金额、销售的糖果类型以及学生交钱的日期。以下程序读取数据，计算收益金额（Profit），并使用 PROC SORT 按班级对数据进行排序。然后，PROC PRINT 步骤使用 BY 语句按班级打印数据，并使用 SUM 语句给出 Profit 的总和。VAR 语句列出了要打印的变量：

```sas
DATA sales;
   INFILE 'c:\\MyRawData\\CandySales.dat';
   INPUT Name $ 1-11 Class @15 DateReturned MMDDYY10. CandyType $
         Quantity;
   Profit = Quantity * 1.25;
RUN;

PROC SORT DATA = sales;
   BY Class;
RUN;

PROC PRINT DATA = sales;
   BY Class;
   SUM Profit;
   VAR Name DateReturned CandyType Profit;
   TITLE 'Candy Sales for Field Trip by Class';
RUN;
```

以下是结果。请注意，变量 DateReturned 的值是以 SAS 日期值的形式打印的。您可以使用下一节中介绍的方法，以可读的形式打印日期。

#### 按班级的实地考察糖果销售

**Class=14**

| Obs | Name | DateReturned | CandyType | Profit |
| :--- | :--- | :--- | :--- | :--- |
| 1 | Nathan | 19073 | CD | 23.75 |
| 2 | Matthew | 19073 | CD | 17.50 |
| 3 | Claire | 19074 | CD | 13.75 |
| 4 | Chris | 19077 | CD | 7.50 |
| **Class** | | | | **62.50** |

**Class=21**

| Obs | Name | DateReturned | CandyType | Profit |
| :--- | :--- | :--- | :--- | :--- |
| 5 | Adriana | 19073 | MP | 8.75 |
| 6 | Ian | 19076 | MP | 22.50 |
| 7 | Anthony | 19077 | MP | 16.25 |
| 8 | Erika | 19077 | MP | 21.25 |
| **Class** | | | | **68.75** |
| | | | | **131.25** |

