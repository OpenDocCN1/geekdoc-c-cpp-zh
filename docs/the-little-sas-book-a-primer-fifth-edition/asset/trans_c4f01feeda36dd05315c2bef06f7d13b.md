

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_301_0.png)

在下一个窗口中，您选择导出数据的保存位置。如果您正在导出 CSV、制表符分隔或其他类型的分隔文件，点击 **Options**（选项）... 按钮会打开“Delimited File Options”（分隔文件选项）窗口，您可以在其中选择更多选项。

对于分隔文件，请在“Delimiter”（分隔符）框中指定要使用的分隔符。对于 CSV 或制表符分隔文件，分隔符已经确定，因此该窗口的相应部分会被置灰。如果任何数据值包含分隔符，则该值将被双引号包围。此外，在此窗口中，您还可以选择将变量名或变量标签写入文件的第一行，或者仅写入数据。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_301_1.png)

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_301_2.png)

在最后一个窗口中，您可以选择保存通过“Export Wizard”（导出向导）生成的 PROC EXPORT 语句。

## 10.3 使用 EXPORT 过程编写分隔文件

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_302_0.png)

与“Export Wizard”（导出向导）一样，EXPORT 过程可用于 Windows 和 UNIX 操作系统环境。由于“Export Wizard”（导出向导）是 EXPORT 过程的接口，您可以使用 EXPORT 过程创建与使用“Export Wizard”（导出向导）相同类型的文件。使用过程而非向导的优势在于，您可以将过程代码整合到现有的 SAS 程序中，并且无需每次创建文件时都逐步通过所有的“Export Wizard”窗口。

**The EXPORT procedure** PROC EXPORT 的一般形式为

```sas
PROC EXPORT DATA = data-set OUTFILE = 'filename';
```

其中 *data-set* 是您要导出的 SAS 数据表，*filename* 是您为输出数据文件起的名称。以下语句指示 SAS 读取一个名为 HOTELS 的临时 SAS 数据表，并在 C 驱动器（Windows）名为 MyRawData 的目录中写入一个名为 Hotels.csv 的逗号分隔文件：

```sas
PROC EXPORT DATA = hotels OUTFILE = 'c:\MyRawData\Hotels.csv';
```

SAS 使用文件名的最后一部分（即文件扩展名）来决定创建什么类型的文件。您也可以通过在 PROC EXPORT 语句中添加 DBMS= 选项来指定文件类型。下表列出了当前可用于分隔文件的文件扩展名和 DBMS 标识符。如果您指定了 DBMS= 选项，则其优先级高于文件扩展名。

| 文件类型 | 扩展名 | DBMS 标识符 |
|---|---|---|
| 逗号分隔 | .csv | CSV |
| 制表符分隔 | .txt | TAB |
| 空格分隔 |  | DLM |

请注意，对于空格分隔文件，没有标准扩展名，因此您必须使用 DBMS= 选项。以下语句包含 DBMS= 选项，指示 SAS 创建一个名为 Hotels.spc 的空格分隔文件。REPLACE 选项指示 SAS 替换同名文件。

```sas
PROC EXPORT DATA = hotels OUTFILE = 'c:\MyRawData\Hotels.spc'
    DBMS = DLM REPLACE;
```

如果您想要创建一个使用逗号、制表符或空格以外的分隔符的文件，则可以添加 DELIMITER 语句。如果使用 DELIMITER 语句，则无论使用什么文件扩展名或指定什么 DBMS 标识符，文件都将具有您在 DELIMITER 语句中指定的分隔符。例如，以下代码将生成一个名为 Hotels.txt 的文件，其分隔符为和号（&）：

```sas
PROC EXPORT DATA = hotels OUTFILE = 'c:\MyRawData\Hotels.txt'
    DBMS = DLM REPLACE;
    DELIMITER='&';
```

**Example** 一家旅游公司维护一个包含高尔夫球场信息的 SAS 数据表。对于每个高尔夫球场，该文件包含其名称、洞数、标准杆、码数和果岭费。

| CourseName | NumberOfHoles | Par | Yardage | GreenFees |
| --- | --- | --- | --- | --- |
| Kapalua Plantation | 18 | 72 | 7263 | 125.00 |
| Pukalani | 18 | 72 | 6945 | 55.00 |
| Sandlewood | 18 | 72 | 6469 | 35.00 |
| Silversword | 18 | 71 | . | 57.00 |
| Waiehu Municipal | 18 | 72 | 6330 | 25.00 |
| Grand Waikapa | 18 | 72 | 6122 | 200.00 |

以下程序使用 INFILE 和 INPUT 语句读取数据并将其放入 C 驱动器（Windows）MySASLib 目录中名为 GOLF 的永久 SAS 数据表中。此示例使用 LIBNAME 语句来告诉 SAS 在哪里存储永久 SAS 数据表，但您也可以选择使用直接引用：

```sas
LIBNAME travel 'c:\MySASLib';
DATA travel.golf;
   INFILE 'c:\MyRawData\Golf.dat';
   INPUT CourseName $18. NumberOfHoles Par Yardage GreenFees;
RUN;
```

现在，假设您想给潜在客户写一封信并插入高尔夫数据。以下程序会写入一个纯文本制表符分隔文件，您可以使用任何文本编辑器或文字处理器读取该文件：

```sas
LIBNAME travel 'c:\MySASLib';
* Create Tab-delimited file;
PROC EXPORT DATA = travel.golf OUTFILE = 'c:\MyRawData\Golf.txt' REPLACE;
RUN;
```

由于输出文件名以 .txt 结尾且没有 DELIMITER 语句，SAS 将写入一个制表符分隔文件。如果您运行此程序，您的日志将包含以下关于输出文件的说明：

```text
NOTE: 7 records were written to the file 'c:\MyRawData\Golf.txt'.
```

请注意，虽然数据表包含六个观测值，但 SAS 写入了七条记录。多出的那条记录包含变量名。如果您将此文件读入文字处理器并设置制表符，它将看起来像这样：

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_303_0.png)

您在 SAS 数据表中为变量分配的任何格式都将在 PROC EXPORT 创建分隔文件时使用。如果您想更改格式，请在运行 PROC EXPORT 之前在一个 DATA 步骤中使用 FORMAT 语句（参见第 4.6 节）。

## 10.4 使用 EXPORT 过程编写 Microsoft Excel 文件

如果您使用的是 Windows 或 UNIX 操作系统环境，并且拥有 SAS/ACCESS Interface to PC Files，那么您可以使用 EXPORT 过程创建 Microsoft Excel 文件。

以下是用于编写 Excel 文件的 PROC EXPORT 一般形式：

```sas
PROC EXPORT DATA = data-set OUTFILE = 'filename' DBMS = identifier
             REPLACE;
```

其中 *data-set* 是您要导出的 SAS 数据表，*filename* 是您为输出数据文件起的名称。DBMS= 选项告诉 SAS 创建什么类型的 Excel 文件。REPLACE 选项告诉 SAS 如果文件已存在则替换该文件。

**DBMS identifiers** 您可以使用几个 DBMS 标识符来创建 Excel 文件。三个常用的标识符是 EXCEL、XLS 和 XLSX。EXCEL 标识符仅在 Windows 上可用。XLS 标识符创建旧式文件（.xls 扩展名），在 Windows 和 UNIX 上均可用。XLSX 标识符创建新式文件（.xlsx 扩展名），在 Windows 和 UNIX 上均可用。如果您的 Windows 计算机混合安装了 64 位和 32 位应用程序，这些标识符可能并非都对您有效。此外，某些计算机配置可能要求安装 PC Files Server。PC Files Server 使用 EXCELCS 标识符。更多信息请参阅 SAS Help and Documentation。

**Naming sheets** 默认情况下，Microsoft Excel 工作表的名称将与 SAS 数据表的名称相同。如果您希望工作表具有不同的名称，请在 SHEET= 语句中指定。工作表名称中的特殊字符将被转换为下划线，且工作表名称末尾不允许使用 $ 符号。以下语句创建一个名为 *Golf_Hotels* 的工作表：

```sas
SHEET = 'Golf Hotels';
```

您可以通过提交多个 EXPORT 过程来创建具有多个工作表的 Excel 文件，在 OUTFILE= 选项中指定相同的文件名，但在 SHEET= 语句中使用不同的名称。如果该文件中已经存在同名工作表，除非您也指定了 REPLACE 选项，否则它不会被覆盖。

**Example** 一家旅游公司维护一个包含高尔夫球场信息的 SAS 数据表。对于每个高尔夫球场，该文件包含其名称、洞数、标准杆、码数和果岭费。

| CourseName | NumberOfHoles | Par | Yardage | GreenFees |
| --- | --- | --- | --- | --- |
| Kapalua Plantation | 18 | 72 | 7263 | 125.00 |
| Pukalani | 18 | 72 | 6945 | 55.00 |
| Sandlewood | 18 | 72 | 6469 | 35.00 |
| Silversword | 18 | 71 | . | 57.00 |
| Waiehu Municipal | 18 | 72 | 6330 | 25.00 |
| Grand Waikapa | 18 | 72 | 6122 | 200.00 |

