

你需要仅替换 Phone 中包含 622 交换号的值。要从 Phone 中提取交换号，请在 DATA 步中添加一个赋值语句。注意，SUBSTR 函数用于赋值语句的右侧。

```
data work.temp2(drop=exchange);
   set cert.temp;
   Exchange=substr(phone,1,3);
   substr(phone,1,3)='433';
run;
proc print data=work.temp2;
run;
```

现在 DATA 步需要一个 IF-THEN 语句来验证变量 Exchange 的值。如果交换号是 622，则执行赋值语句以替换 Phone 的值。

```
data work.temp2(drop=exchange);
   set cert.temp;
   Exchange=substr(phone,1,3);
   if exchange='622' then substr(phone,1,3)='433';
run;
proc print data=work.temp2;
run;
```

执行 DATA 步后，Phone 的相应值将包含新的交换号。

### Figure 14.4 Work.Temp2 的 PROC PRINT 输出（部分输出）

| Obs | Address | Phone |
|---|---|---|
| 1 | 65 ELM DR | 4334549 |
| 2 | 11 SUN DR | 4333251 |
| 3 | 712 HARDWICK STREET | 9974749 |
| 4 | 5372 WHITEBUD ROAD | 6970540 |
| 5 | 11 TALYN COURT | 3633618 |
| 6 | 101 HYNERIAN DR | 9976732 |
| 7 | 11 RYGEL ROAD | 9972070 |
| 8 | 121 E. MOYA STREET | 3633020 |
| 9 | 1905 DOCK STREET | 6665303 |
| 10 | 1304 CRESCENT AVE | 4341557 |

总结一下，当 SUBSTR 函数位于赋值语句的右侧时，该函数提取子字符串。

```
MiddleInitial=substr(middlename,1,1);
```

当 SUBSTR 函数位于赋值语句的左侧时，该函数替换字符变量的内容。

```
substr(region,1,3)='NNN';
```

## SCAN 与 SUBSTR 函数

SUBSTR 函数与 SCAN 函数类似。以下是简要比较。SCAN 和 SUBSTR 函数都可以从字符值中提取子字符串：

- SCAN 提取由分隔符标记的值中的单词。
- SUBSTR 通过从指定位置开始来提取值的一部分。

当你知道要从字符值中提取的字符串的确切位置时，SUBSTR 函数最适合使用。无需用分隔符标记字符串。例如，变量 ID 的前两个字符标识大学生的班级级别。这些字符在 ID 的值中的位置不会变化。

SUBSTR 函数是从 ID 中提取班级级别信息的最佳选择。相比之下，SCAN 函数在以下操作中最适合使用：

- 你知道字符值中单词的顺序。
- 单词的起始位置各不相同。
- 单词由某个分隔符标记。

## LEFT 和 RIGHT 函数

### LEFT 和 RIGHT 函数概述

- LEFT 函数将字符表达式左对齐。
  LEFT 返回将前导空格移到值末尾的参数。
- RIGHT 函数将字符表达式右对齐。
  RIGHT 返回将尾随空格移到值开头的参数。

### LEFT 和 RIGHT 函数的语法：

```
LEFT(argument)
RIGHT(argument)
```

argument 指定字符常量、变量或表达式。

### 示例：LEFT 函数

以下示例使用 LEFT 函数将字符表达式左对齐。

```
data _null_;
a='DUE DATE';
b= ' DUE DATE';
c=left(a);
d=left(b);
put c $8.;
put d $12.;
run;
```

SAS 日志中显示以下内容。LEFT 函数返回将前导空格移到值末尾的参数。在示例中，b 有三个前导空格，在输出中，前导空格被移到 DUE DATE 的末尾。DUE DATE 左对齐。

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_275_0.png)

### 示例：RIGHT 函数

以下示例使用 RIGHT 函数将字符表达式右对齐。

```
data _null_;
a='DUE DATE';
b=' DUE DATE ';
c=right(a);
d=right(b);
put c $8.;
put d $12.;
run;
```

SAS 日志中显示以下内容。RIGHT 函数返回将前导空格移到值开头的参数。在示例中，b 有三个尾随空格，在输出中，尾随空格被移到 DUE DATE 之前。DUE DATE 右对齐。

| DUE DATE |
|----------|
| DUE DATE |
| DUE DATE |

## 连接运算符

连接运算符连接字符值。该运算符可以表示为 ||（两个竖线）、|!（两个断开的竖线）或 !!（两个感叹号）。

```
FullName = First || Middle || Last;
```

结果变量的长度是连接操作中每个变量或常量长度之和。你也可以使用 LENGTH 语句为新变量指定不同的长度。

连接运算符不会修剪前导或尾随空格。如果变量用尾随空格填充，请在连接之前使用 TRIM 函数从值中修剪尾随空格。

## TRIM 函数

### TRIM 函数概述

TRIM 函数从字符表达式中删除尾随空格，如果表达式包含缺失值，则返回一个空格。

```
FullName = trim(First) || trim(Middle) || Last;
```

TRIM 函数对于连接很有用，因为连接运算符不会删除尾随空格。

如果 TRIM 函数将值返回到尚未分配长度的变量，则默认情况下，变量长度由参数的长度确定。

### TRIM 函数的语法：

```
TRIM(argument)
```

argument 可以是任何字符表达式。示例如下：

- 字符变量：trim(address)
- 另一个字符函数：trim(left(id))

### 示例：TRIM 函数

```
data work.nametrim;
length Name $ 20 First Middle Last $ 10;
Name = 'Jones, Mary Ann, Sue';
First = left(scan(Name, 2, ', '));
Middle = left(scan(Name, 3, ', '));
Last = scan(name, 1, ',');
FullName = trim(First) || trim(Middle) || Last;
drop Name;
run;

proc print data=work.nametrim;
run;
```

### Figure 14.5 TRIM 函数

| Obs | First | Middle | Last | FullName |
|---|---|---|---|---|
| 1 | Mary Ann | Sue | Jones | Mary AnnSueJones |

## CATX 函数

### CATX 函数概述

CATX 函数使你能够连接字符串、删除前导和尾随空格，并插入分隔符。CATX 函数将值返回到变量，或将值返回到临时缓冲区。CATX 函数的结果通常等同于连接运算符与 TRIM 和 LEFT 函数组合产生的结果。

在 DATA 步中，如果 CATX 函数将值返回到之前未分配长度的变量，则该变量被赋予长度 200。为节省存储空间，你可以在 DATA 步中添加 LENGTH 语句，并为变量指定适当的长度。LENGTH 语句应放在包含 CATX 函数的赋值语句之前，以便 SAS 在首次遇到变量时即可指定其长度。

如果变量之前未分配长度，连接运算符 (||) 将值返回到变量。变量的给定长度是正在连接的值的长度之和。否则，你可以在包含 TRIM 函数的赋值语句之前使用 LENGTH 语句来分配长度。

回想一下，你可以将 TRIM 函数与连接运算符结合使用来创建一个地址变量。地址变量包含 Address、City 和 Zip 三个变量的值。要从新值中删除多余空格，请使用如下所示的 DATA 步：

```
data work.newaddress(drop=address city state zip);
   set cert.temp;
   NewAddress=trim(address)||' , '||trim(city)||' , '||zip;
   run;
```

你可以仅使用 CATX 函数来完成相同的连接。

### CATX 函数的语法：

```
CATX(separator,string-1 <,...,string-n>)
```

- separator 指定用作连接字符串之间分隔符的字符串
- string 指定 SAS 字符串。

### 示例：使用 CATX 函数创建新变量

你希望通过连接数据集 Cert.Temp 中 Address、City 和 Zip 变量的值来创建新变量 NewAddress。你希望删除旧变量值中的多余空格，并用逗号和空格分隔变量值。以下 DATA 步使用 CATX 函数创建 NewAddress。

```
data work.newaddress(drop=address city state zip);
   set cert.temp;
   NewAddress=cats(' ', address,city,zip);
   run;
   proc print data=work.newaddress;
   run;
```

修订后的 DATA 步创建了你期望的 NewAddress 值。

### Output 14.12 SAS 数据集 Work.NewAddress

| Obs | Phone | NewAddress |
|---|---|---|
| 1 | 6224549 | 65 ELM DR, CARY, NC, 27513 |
| 2 | 6223251 | 11 SUN DR, CARY, NC, 27513 |
| 3 | 9974749 | 712 HARDWICK STREET, CHAPEL HILL, NC, 27514 |
| ... | ... | ... |
| 4 | 6970540 | 5372 WHITEBUD ROAD, RALEIGH, NC, 27612 |
| 5 | 3633618 | 11 TALYN COURT, DURHAM, NC, 27713 |
| 6 | 9976732 | 101 HYNERIAN DR, CARRBORO, NC, 27510 |
| 7 | 9972070 | 11 RYGEL ROAD, CHAPEL HILL, NC, 27514 |
| 8 | 3633020 | 121 E. MOYA STREET, DURHAM, NC, 27713 |
| 9 | 6565303 | 1905 DOCK STREET, CARY, NC, 27513 |
| 10 | 4341557 | 1304 CRESCENT AVE, RALEIGH, NC, 27612 |

## INDEX 函数

### INDEX 函数概述

INDEX 函数使你能够在字符值中搜索指定字符串。INDEX 函数从左到右搜索值，查找字符串的第一次出现。它返回字符串第一个字符的位置。如果未找到字符串，则返回值 0。

