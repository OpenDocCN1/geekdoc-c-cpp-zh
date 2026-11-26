

## 要读取的文件名的赋值

下一步是将要读取的三个文件的名称赋值给变量 `nextfile`：

```
data work.quarter;
   infile temp fileref=nextfile;
   input Flight $ Origin $ Dest $
      Date : date9. RevCargo : comma15.2;
```

在这种情况下，使用原始数据文件 Month9.dat、Month10.dat 和 Month11.dat。请注意，原始数据文件的标题非常相似。它们都以“Month”开头，后跟数字字符和文件扩展名 .dat：

- Month9.dat
- Month10.dat
- Month11.dat

您可以使用迭代 DO 循环和 PUT 函数来自动更改分配给 `nextfile` 的值。

## 示例

在以下代码中，DO 语句创建索引变量 `i` 并将其赋值为 9、10 和 11。然后，赋值语句使用 `i` 的当前值和 PUT 函数将原始数据文件的名称分配给 `nextfile`。

Month9.dat、Month10.dat 和 Month11.dat 存储在 Windows 操作环境的 C:\Sasuser 目录中。在赋值语句的右侧，文本字符串 c:\sasuser\month 使用双感叹号 (!!) 连接运算符与 `i` 的当前值进行连接。然后，c:\sasuser\month`i` 与文本字符串 .dat 进行连接。

```
data work.quarter;
   do i = 9, 10, 11;
      nextfile="c:\sasuser\month"
         ||put(i,2.)||".dat";
      infile temp filevar=nextfile;
      input Flight $ Origin $ Dest $
         Date : date9. RevCargo : comma15.2;
   end;
```

以下表格显示了 `i` 值变化时 `nextfile` 的值。

| 当 i= 时 | nextfile= |
| :--- | :--- |
| 9 | c:\sasuser\month 9.dat |
| 10 | c:\sasuser\month10.dat |
| 11 | c:\sasuser\month11.dat |

取决于键盘上可用的字符，您用作连接运算符的符号可以是双竖线 (||)、双断竖线 (¦¦) 或双感叹号 (!!)。

## 使用 COMPRESS 函数

请注意 c:\sasuser\month 9.dat 中 month 和 9 之间的空格。您可以使用 COMPRESS 函数来消除空格。

| 当 i= 时 | nextfile= |
|---|---|
| 9 | c:\sasuser\month9.dat |
| 10 | c:\sasuser\month10.dat |
| 11 | c:\sasuser\month11.dat |

COMPRESS 函数的一般形式：

```
COMPRESS(source, <characters-to-remove>);
```

其中

source 指定包含要删除的字符的源字符串。

characters-to-remove 指定 SAS 从源字符串中删除的字符或字符。

注意：如果省略 characters-to-remove，COMPRESS 函数将从源中删除空格。

## 示例

在以下代码中，COMPRESS 函数从 nextfile 的值中删除空格：

```
data work.quarter;
do i = 9, 10, 11;
nextfile='c:\sasuser\month'||put(i,2.)||'.dat';
nextfile=compress(nextfile,'');
infile temp fileref=nextfile;
input Flight $ Origin $ Dest $
Date : date9. RevCargo : comma15.2;
end;
```

COMPRESS 函数可以与赋值语句结合使用以提高效率：

```
data work.quarter;
do i = 9, 10, 11;
nextfile='c:\sasuser\month'||compress(put(i,2.)||'.dat',' ');
infile temp fileref=nextfile;
input Flight $ Origin $ Dest $
Date : date9. RevCargo : comma15.2;
end;
```

添加 COMPRESS 函数后，当 i 的值等于 9 时，nextfile 被分配正确的值 c:\sasuser\month9.dat。

| 当 i= 时 | nextfile= |
|---|---|
| 9 | 'c:\sasuser\month9.dat' |
| 10 | 'c:\sasuser\month10.dat' |
| 11 | 'c:\sasuser\month11.dat' |

您可以向程序中添加更多语句。DO 循环中的 OUTPUT 语句将每条记录输出到 SAS 数据集 Work.Quarter，而 STOP 语句可防止 DATA 步骤无限循环。

```
data work.quarter;
do i = 9, 10, 11;
nextfile='c:\sasuser\month'||compress(put(i,2.)||'.dat',' ');
infile temp fileref=nextfile;
input Flight $ Origin $ Dest $ Date : date9.
   RevCargo : comma12.;
output;
end;
stop;
```

程序几乎完成了。但是，为了读取所有输入数据，还需要添加几条其他语句。

## 使用 END= 选项

当读取原始数据文件中最后一条记录之后时，DATA 步骤通常会停止处理。在这种情况下，您需要读取前两个原始数据文件中的最后一条记录。但是，您不希望读取这两个文件中最后一条记录之后的内容，因为 DATA 步骤将停止处理。您可以将 END= 选项与 INFILE 语句一起使用，以确定何时正在读取最后一个原始数据文件中的最后一条记录。

带有 END= 选项的 INFILE 语句的一般形式：
INFILE _file-specification_ END=variable；
其中
variable

命名一个 SAS 设置为以下值的变量：

- 当当前输入数据记录不是输入文件中的最后一条记录时为 0
- 当当前输入记录是输入文件中的最后一条记录时为 1

注意：与自动变量一样，END= 变量不会写入 SAS 数据集。

END= 选项允许您命名一个由 SAS 控制其值的变量。当您不读取输入文件中的最后一条记录时，该变量的值为 0；当您读取输入文件中的最后一条记录时，该变量的值为 1。您可以测试 END= 变量的值，以确定 DATA 步骤是否应继续处理。

## 示例

END= 变量 lastobs 在 INFILE 语句中创建。DO UNTIL 语句会有条件地执行，直到 lastobs 的值等于 1。RUN 语句完成程序。

```
data work.quarter;
   do i = 9, 10, 11;
      nextfile='c:\sasuser\month'||compress(put(i,2.)||'.dat',' ');
      do until (lastobs);
         infile temp filevar=nextfile end=lastobs;
         input Flight $ Origin Dest $ Date : date9.
         RevCargo : comma15.2;
         output;
      end;
   end;
   stop;
run;
```

PROC PRINT 输出显示 SAS 数据集 Work.Quarter 中的一部分观测值。LABEL 语句用于为变量 i 分配描述性标签 Month。请注意，变量 nextfile 和 lastobs 不会写入数据集。

```
proc print data=work.quarter (firstobs=45 obs=55) label;
   label i='Month';
   format date date9.
      revcargo dollar11.2;
run;
```

| 观测数 | 月份 | 航班 | 始发地 | 目的地 | 日期 | 运输货物 |
|---|---|---|---|---|---|---|
| 45 | 9 | A04300 | LHR | CGD | 01SEP2000 | $1,750.00 |
| 46 | 9 | A08002 | LHR | LHR | 01SEP2000 | $1,859.00 |
| 47 | 9 | A08205 | BRU | LHR | 01SEP2000 | $2,197.00 |
| 48 | 9 | A08101 | LHR | GVA | 01SEP2000 | $3,741.00 |
| 49 | 9 | JA0502 | GVA | LHR | 01SEP2000 | $4,089.00 |
| 50 | 9 | JA0204 | GVA | LHR | 01SEP2000 | $3,741.00 |
| 51 | 10 | A10200 | SYD | HKG | 01OCT2000 | $182,457.00 |
| 52 | 10 | JA1201 | SYD | HKG | 01OCT2000 | $160,923.00 |
| 53 | 10 | JA10306 | CYD | CBR | 01OCT2000 | $1,530.00 |
| 54 | 10 | JA10301 | SYD | CBR | 01OCT2000 | $870.00 |
| 55 | 10 | JA10302 | SYD | CBR | 01OCT2000 | $770.00 |

## 使用日期函数

您可以通过消除在 SAS 语句中包含显式月份号的需求，使程序更加灵活。要创建一个始终读取当前月份和前两个月份的程序，可以使用日期函数来获取当天日期的月份号，以开始季度。

## 示例

在以下程序中，使用 MONTH 和 TODAY 函数来获取变量 monthnum 的值。TODAY 函数从系统时钟返回当前日期作为 SAS 日期值。然后使用 MONTH 函数从当前日期中提取月份号。

midmon 的值通过从 monthnum 的值中减 1 计算得出。然后，lastmon 的值通过从 midmon 的值中减 1 计算得出。如果当前日期是 2002 年 10 月 22 日，则以下表格显示了 monthnum、midmon 和 lastmon 的值。

| 变量 | 值 |
|---|---|
| monthnum | 10 |
| midmon | 9 |
| lastmon | 8 |

在前一个示例中，DO 语句创建了索引变量 i 并将其赋值为 9、10 和 11。在此示例中，DO 语句将 i 赋值为 monthnum、midmon 和 lastmon：

```
data work.quarter (drop=monthnum midmon lastmon);
   monthnum=month(today());
   midmon=monthnum-1;
   lastmon=midmon-1;
   do i = monthnum, midmon, lastmon;
      nextfile='c:\sasuser\month'||compress(put(i,2.)||'.dat',' ');
      do until (lastobs);
         infile temp filevar=nextfile end=lastobs;
         input Flight $ Origin $ Dest $ Date : date9.
            RevCargo : comma15.2;
         output;
      end;
   end;
   stop;
run;
```

以下 PROC PRINT 输出显示 Work.Quarter 中的一部分观测值。

```
proc print data=work.quarter
   (firstobs=45 obs=55) label;
   label i='Month';
   format date date9.
      revcargo dollar11.2;
run;
```

| 观测数 | 月份 | 航班 | 始发地 | 目的地 | 日期 | 运输货物 |
|---|---|---|---|---|---|---|
| 45 | 4 | IA02705 | RDU | MIA | 01APR2000 | $3,828.00 |
| 46 | 4 | IA02800 | MIA | RDU | 01APR2000 | $5,148.00 |
| 47 | 4 | IA02804 | MIA | RDU | 01APR2000 | $5,852.00 |
| 48 | 4 | IA02805 | MIA | RDU | 01APR2000 | $4,180.00 |
| 49 | 4 | IA03200 | ANC | SFO | 01APR2000 | $45,974.00 |
| 50 | 4 | IA03401 | ANC | RDU | 01APR2000 | $95,914.00 |
| 51 | 3 | IA10200 | SYD | HKG | 01MAR2000 | $181,293.00 |
| 52 | 3 | IA10201 | SYD | HKG | 01MAR2000 | $173,727.00 |
| 53 | 3 | IA10300 | SYD | CBR | 01MAR2000 | $1,150.00 |
| 54 | 3 | IA10301 | SYD | CBR | 01MAR2000 | $916.00 |
| 55 | 3 | IA10302 | SYD | CBR | 01MAR2000 | $1,170.00 |

## 使用 INTNX 函数

在前一个示例中，当前月份是 10 月。如果当前月份是 1 月或 2 月，会发生什么情况？

