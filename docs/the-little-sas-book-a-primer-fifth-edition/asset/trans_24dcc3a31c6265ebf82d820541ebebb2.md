

## 7.6 使用条件逻辑编写宏

将宏与宏变量结合使用提供了很大的灵活性，但通过添加诸如 %IF 等宏语句，你可以进一步提高这种灵活性。幸运的是，许多宏语句在标准 SAS 代码中有对应的平行语句，因此它们应该让您感到熟悉。以下是宏中用于条件逻辑的语句的一般形式：

```sas
%IF condition %THEN action;
    %ELSE %IF condition %THEN action;
    %ELSE action;

%IF condition %THEN %DO;
    SAS statements
%END;
```

这些宏语句只能在宏内部使用。

您可能在想，为什么任何人需要这些语句。为什么不直接使用标准的 IF-THEN？您确实可以在宏中使用标准的 IF-THEN 语句，但您会将其用于不同的操作。%IF 语句可以包含标准 IF 语句无法包含的操作，例如完整的 DATA 或 PROC 步骤，甚至其他宏语句。%IF-%THEN 语句不会出现在由您的宏生成的标准 SAS 代码中。请记住，您正在编写一个编写程序的程序。

例如，您可以将条件逻辑与 &SYSDAY 自动变量结合使用，如下所示：

```sas
%IF &SYSDAY = Tuesday %THEN %LET country = Belgium;
    %ELSE %LET country = France;
```

如果您在周二运行该程序，宏处理器会将语句解析为：

```sas
%LET country = Belgium;
```

如果您在其他任何一天运行该程序，则宏处理器会将语句解析为：

```sas
%LET country = France;
```

**示例** 再次使用热带花卉数据，此示例展示了一个具有条件逻辑的宏。种植者希望在周一打印一份报告，在周二打印另一份不同的报告。您可以编写一个程序，利用 &SYSDAY 自动宏变量来运行其中任一份报告。原始数据包含客户 ID、销售日期、花卉品种、销售数量和销售金额。

| ID | Date | Flower | Quantity | Amount |
|---|---|---|---|---|
| 240W | 02-07-2012 | Ginger | 120 | 960 |
| 240W | 02-10-2012 | Protea | 180 | 1710 |
| 356W | 02-10-2012 | Heliconia | 60 | 720 |
| 356W | 02-15-2012 | Anthurium | 300 | 1050 |
| 188R | 02-16-2012 | Ginger | 24 | 192 |
| 188R | 02-18-2012 | Anthurium | 24 | 96 |
| 240W | 02-21-2012 | Heliconia | 48 | 600 |
| 240W | 02-27-2012 | Protea | 48 | 456 |
| 356W | 02-29-2012 | Ginger | 240 | 1980 |

以下是该程序：

```sas
%MACRO dailyreports;
  %IF &SYS$DAY = Monday %THEN %DO;
     PROC PRINT DATA = flowersales;
        FORMAT SaleDate WORDDATE18. SaleAmount DOLLAR7.;
        TITLE 'Monday Report: Current Flower Sales';
     RUN;
  %END;
  %ELSE %IF &SYS$DAY = Tuesday %THEN %DO;
     PROC MEANS DATA = flowersales MEAN MIN MAX;
        CLASS Variety;
        VAR SaleQuantity;
        TITLE 'Tuesday Report: Summary of Flower Sales';
     RUN;
  %END;
%MEND dailyreports;

DATA flowersales;
   INFILE 'c:/MyRawData/TropicalFlowers.dat';
   INPUT CustomerID $4. @6 SaleDate MMDDYY10. @17 Variety $9.
          SaleQuantity SaleAmount;
RUN;

$dailyreports
```

如果在周二提交该程序，宏处理器将编写如下程序：

```sas
DATA flowersales;
   INFILE 'c:/MyRawData/TropicalFlowers.dat';
   INPUT CustomerID $4. @6 SaleDate MMDDYY10. @17 Variety $9.
          SaleQuantity SaleAmount;
RUN;

PROC MEANS DATA = flowersales MEAN MIN MAX;
   CLASS Variety;
   VAR SaleQuantity;
   TITLE 'Tuesday Report: Summary of Flower Sales';
RUN;
```

如果在周二运行此程序，输出结果将如下所示：

### Tuesday Report: Summary of Flower Sales

The MEANS Procedure

| Analysis Variable : SaleQuantity | N | Obs | Mean | Minimum | Maximum |
|---|---|---|---|---|---|
| Anthurium | 2 | 162.0000000 | 24.0000000 | 300.0000000 |
| Ginger | 3 | 128.0000000 | 24.0000000 | 240.0000000 |
| Heliconia | 2 | 54.0000000 | 48.0000000 | 60.0000000 |
| Protea | 2 | 114.0000000 | 48.0000000 | 180.0000000 |

## 7.7 使用 CALL SYMPUT 编写数据驱动的程序

![alt text](img/e65992a034df9c29e9ceb3e6fb6cd9a5_238_0.png)

当您提交包含宏的 SAS 程序时，它首先会被发送到宏处理器，该处理器从宏引用生成标准 SAS 代码。然后 SAS 编译并执行您的程序。直到执行阶段——最终阶段——SAS 才会看到任何实际的数据值。这是编写数据驱动程序的棘手部分：SAS 不知道您的数据值直到执行阶段，而到那时通常已经太晚了。然而，有一种方法可以既吃蛋糕又保留蛋糕——CALL SYMPUT。

CALL SYMPUT 从 DATA 步骤中获取一个值并将其分配给宏变量。然后您可以在后续步骤中使用此宏变量。要将值分配给单个宏变量，您使用具有此一般形式的 CALL SYMPUT：

```sas
CALL SYMPUT ("macro-variable-name", value);
```

其中，用引号括起来的 macro-variable-name 是宏变量的名称，可以是新的或旧的，而 value 是您要分配给该宏变量的值。Value 可以是 SAS 将使用的变量名称，也可以是包含在引号中的常数值。

CALL SYMPUT 经常用于 IF-THEN 语句中，如下例所示：

```sas
IF Age >= 18 THEN CALL SYMPUT ("status", "Adult");
    ELSE CALL SYMPUT ("status", "Minor");
```

这些语句创建一个名为 &STATUS 的宏变量，并根据变量 Age 的值将其分配为 Adult 或 Minor。以下 CALL SYMPUT 使用变量作为其值：

```sas
IF TotalSales > 1000000 THEN CALL SYMPUT("bestseller", BookTitle);
```

该语句指示 SAS 创建一个名为 &BESTSELLER 的宏变量，其值等于当 TotalSales 超过 1,000,000 时变量 BookTitle 的值。

**注意** 您不能使用 CALL SYMPUT 创建宏变量并在同一个 DATA 步骤中使用它，因为 SAS 直到 DATA 步骤执行时才会为宏变量赋值。DATA 步骤在 SAS 遇到步骤边界（如后续的 DATA、PROC 或 RUN 语句）时执行。

**示例** 以下是花卉销售数据，包括客户 ID、销售日期、花卉品种、销售数量和销售金额。

| | | | | |
|---|---|---|---|---|
| 240W | 02-07-2012 | Ginger | 120 | 960 |
| 240W | 02-10-2012 | Protea | 180 | 1710 |
| 356W | 02-10-2012 | Heliconia | 60 | 720 |
| 356W | 02-15-2012 | Anthurium | 300 | 1050 |
| 188R | 02-16-2012 | Ginger | 24 | 192 |
| 188R | 02-18-2012 | Anthurium | 24 | 96 |
| 240W | 02-21-2012 | Heliconia | 48 | 600 |
| 240W | 02-27-2012 | Protea | 48 | 456 |
| 356W | 02-29-2012 | Ginger | 240 | 1980 |

在此示例中，种植者希望有一个程序，该程序将找到单笔订单金额最大的客户，并打印该客户的所有订单。

```sas
* Read the raw data;
DATA flowersales;
INFILE "c:\MyRawData\TropicalFlowers.dat";
INPUT CustomerID $4. @6 SaleDate MMDDYY10. @17 Variety $9.
SaleQuantity SaleAmount;
PROC SORT DATA = flowersales;
BY DESCENDING SaleAmount;
RUN;
* Find biggest order and pass the customer id to a macro variable;
DATA _NULL_;
SET flowersales;
IF _N_ = 1 THEN CALL SYMPUT("selectedcustomer",CustomerID);
ELSE STOP;
RUN;
PROC PRINT DATA = flowersales;
WHERE CustomerID = "&selectedcustomer";
FORMAT SaleDate WORDATE18. SaleAmount DOLLAR7.;
TITLE "Customer &selectedcustomer Had the Single Largest Order";
RUN;
```

这个程序有很多步骤，但每个步骤都相当简单。第一个 DATA 步骤从原始数据文件中读取数据。然后 PROC SORT 按降序对 SaleAmount 进行排序。这样，最大的单笔订单将成为新排序数据集中的第一条观测值。

第二个 DATA 步骤然后使用 CALL SYMPUT，当 _N_ 等于 1（即 DATA 步骤的第一次迭代）时，将变量 CustomerID 的值分配给宏变量 &SELECTEDCUSTOMER。既然这是我们需要从这个 DATA 步骤中获取的全部信息，我们可以使用 STOP 语句告诉 SAS 结束此 DATA 步骤。STOP 语句并非必需，但它很高效，因为它阻止 SAS 毫无理由地读取剩余的观测值。

当 SAS 到达 RUN 语句时，SAS 知道 DATA 步骤已结束，因此 SAS 执行该 DATA 步骤。此时，宏变量 &SELECTEDCUSTOMER 的值为 356W（单笔订单金额最大的客户 ID），并可用于 PROC PRINT。输出结果如下所示：

### Customer 356W Had the Single Largest Order

| Obs | CustomerID | SaleDate | Variety | SaleQuantity | SaleAmount |
|---|---|---|---|---|---|
| 1 | 356W | February 29, 2012 | Ginger | 240 | $1,980 |
| 3 | 356W | February 15, 2012 | Anthurium | 300 | $1,050 |
| 5 | 356W | February 10, 2012 | Heliconia | 60 | $720 |

有关 CALL 例程的更多信息，请参阅 SAS Help and Documentation。

