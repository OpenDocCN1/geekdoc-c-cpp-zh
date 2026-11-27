

容量——且小于 REAL 类型指数容量的两倍。在另一种系统上，DOUBLE PRECISION 类型提供双倍的尾数容量，但与 REAL 类型具有相同的指数容量。在这种情况下，精度加倍，但范围不变。

SQL 规范并不试图武断地规定，或凭主观意志定义 DOUBLE PRECISION 的含义。该规范仅要求 DOUBLE PRECISION 数字的精度大于 REAL 数字的精度。尽管这一约束相当宽松，但考虑到硬件存在巨大差异，这可能是最佳方案。

## FLOAT 数据类型

如果您考虑将来可能将数据库迁移到寄存器大小与当前平台不同的硬件平台，则 FLOAT 数据类型最为有用。使用 FLOAT 数据类型，您可以指定精度——例如，FLOAT (5)。如果您的硬件通过其单精度电路支持指定的精度，则当前系统使用单精度算术。如果在迁移数据库后，指定的精度需要双精度算术，则系统使用双精度算术。

使用 FLOAT 而非 REAL 或 DOUBLE PRECISION 可以更轻松地将数据库移至其他硬件。这是因为 FLOAT 数据类型允许您指定精度，并让硬件决定是使用单精度还是双精度算术。（请记住，REAL 和 DOUBLE PRECISION 数字的精度取决于硬件。）

如果您不确定是使用精确 NUMERIC 数据类型（即 NUMERIC 和 DECIMAL）还是近似 NUMERIC 数据类型（即 FLOAT 和 REAL），请使用精确 NUMERIC 类型。精确数据类型占用的系统资源更少——并且，当然，会给出精确（而非近似）结果。如果您的数据可能取值范围足够大，以至于需要使用近似数据类型，您很可能可以预先判断这一点。

## 字符串

数据库存储多种类型的数据，包括图形图像、声音和动画。我预料气味将是下一个。您能想象吗，屏幕上显示一幅大块意大利辣香肠披萨的三维 1920-x-1080、24 位彩色图像，同时在 DiFulppi's Pizza Grotto 采集的气味样本通过您的超多媒体卡回放？这样的设置可能会让人沮丧——至少在您能负担得起向系统添加味觉类型数据之前是这样。唉，在气味和味觉成为标准 SQL 数据类型之前，您可能需要等很长时间。如今，您最常用的数据类型——当然，NUMERIC 类型之后——是字符串类型。

您有三种主要的 CHARACTER 数据类型：

- 固定字符数据（CHARACTER 或 CHAR）
- 可变字符数据（CHARACTER VARYING 或 VARCHAR）
- 字符大对象数据（CHARACTER LARGE OBJECT 或 CLOB）

您还有这三种字符数据类型的变体：

- NATIONAL CHARACTER
- NATIONAL CHARACTER VARYING
- NATIONAL CHARACTER LARGE OBJECT

详细内容马上介绍。

### CHARACTER 数据类型

如果将列的数据类型定义为 CHARACTER 或 CHAR，可以使用 CHAR (x) 语法指定列所容纳的字符数，其中 x 为字符数。例如，如果将列的数据类型指定为 CHAR (16)，则可在该列中输入的任何数据的最大长度为 16 个字符。如果不指定参数（即不提供值来替代 x），SQL 假定字段长度为一个字符。如果将数据输入到指定长度的 CHARACTER 字段中，且输入的字符数少于指定的数量，SQL 会用空格填充剩余空间。

### CHARACTER VARYING 数据类型

如果列中的条目长度可变，但您不希望 SQL 用空格填充字段，则 CHARACTER VARYING 数据类型非常有用。此数据类型允许您存储用户输入的精确字符数。此数据类型没有默认值。要指定此数据类型，请使用 CHARACTER VARYING (x) 或 VARCHAR (x) 形式，其中 x 为允许的最大字符数。

### CHARACTER LARGE OBJECT 数据类型

CHARACTER LARGE OBJECT (CLOB) 数据类型随 SQL:1999 引入。顾名思义，它用于处理过大而不适合 CHARACTER 类型的巨型字符串。CLOB 的行为与普通字符串非常相似，但对其可执行的操作有若干限制。

首先，CLOB 不得用于 PRIMARY KEY、FOREIGN KEY 或 UNIQUE 谓词。此外，它不得用于除等式或不等式以外的比较。由于体积庞大，应用程序通常不会将 CLOB 传入或传出数据库。相反，会使用一种称为 CLOB 定位器的特殊客户端数据类型来操作 CLOB 数据。它是一个参数，其值标识一个大型字符串对象。

谓词是一条可能在逻辑上为 True 或 False 的语句。

### NATIONAL CHARACTER、NATIONAL CHARACTER VARYING 和 NATIONAL CHARACTER LARGE OBJECT 数据类型

各种语言都有一些与其他语言中任何字符都不同的字符。例如，德语有一些英语字符集中不存在的特殊字符。有些语言（如俄语）的字符集与英语截然不同。例如，如果您将英语字符集指定为系统的默认字符集，则可以使用替代字符集，因为 NATIONAL CHARACTER、NATIONAL CHARACTER VARYING 和 NATIONAL CHARACTER LARGE OBJECT 数据类型的功能与 CHARACTER、CHARACTER VARYING 和 CHARACTER LARGE OBJECT 数据类型相同——唯一的区别在于您指定的字符集不同于默认字符集。

您可以在定义表列时指定字符集。如果需要，每个列可以使用不同的字符集。下面的表创建语句示例使用了多个字符集：

```
CREATE TABLE XLATE (
LANGUAGE_1 CHARACTER (40),
LANGUAGE_2 CHARACTER VARYING (40) CHARACTER SET GREEK,
LANGUAGE_3 NATIONAL CHARACTER (40),
LANGUAGE_4 CHARACTER (40) CHARACTER SET KANJI
);
```

在此示例中，LANGUAGE_1 列包含实现的默认字符集中的字符。LANGUAGE_3 列包含实现的国家字符集中的字符。LANGUAGE_2 列包含希腊字符。LANGUAGE_4 列包含汉字。经过长时间的缺失，亚洲字符集（如汉字）现在已在许多 DBMS 产品中提供。

## 二进制字符串

BINARY 字符串数据类型是在 SQL:2008 中引入的。考虑到自 20 世纪 30 年代阿塔纳索夫-贝里计算机以来，二进制数据一直是数字计算机的基础，SQL 对二进制数据重要性的这一认可似乎来得有点晚。（姑且认为，迟做总比不做好。）有三种不同的二进制类型：BINARY、BINARY VARYING 和 BINARY LARGE OBJECT。

### BINARY 数据类型

如果将列的数据类型定义为 BINARY，可以使用 BINARY (x) 语法指定列所容纳的字节数（八位字节），其中 x 为字节数。例如，如果将列的数据类型指定为 BINARY (16)，则二进制字符串必须为 16 字节长。BINARY 数据必须以字节形式输入，从第一个字节开始。

### BINARY VARYING 数据类型

当二进制字符串的长度是可变时，请使用 BINARY VARYING 或 VARBINARY 类型。要指定此数据类型，请使用 BINARY VARYING (x) 或 VARBINARY (x) 形式，其中 x 为允许的最大字节数。字符串的最小大小为零，最大大小为 x。

### BINARY LARGE OBJECT 数据类型

BINARY LARGE OBJECT (BLOB) 数据类型用于处理过大而不适合 BINARY 类型的巨型二进制字符串。图形图像和音乐文件是巨型二进制字符串的示例。BLOB 的行为与普通二进制字符串非常相似，但 SQL 对其可执行的操作有若干限制。

首先，不能在 PRIMARY KEY、FOREIGN KEY 或 UNIQUE 谓词中使用 BLOB。此外，除等式或不等式比较外，不允许在比较中使用 BLOB。由于 BLOB 体积庞大，应用程序通常不会将实际 BLOB 传入或传出数据库。相反，它们会使用一种称为 BLOB 定位器的特殊客户端数据类型来操作 BLOB 数据。定位器是一个参数，其值标识一个二进制大对象。

## 布尔值

BOOLEAN 数据类型由不同的真值 True 和 False 以及 Unknown 组成。如果将布尔 True 或 False 值与 NULL 或 Unknown 真值进行比较，结果将具有 Unknown 值。

## 日期时间

SQL 标准定义了五种处理日期和时间的数据类型，它们称为日期时间数据类型，或简称日期时间。这些数据类型之间存在相当大的重叠，因此您遇到的某些实现可能不支持全部五种。

