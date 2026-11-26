

## 其他功能

除了本章前面讨论过的追加原始数据文件的方法外，您还可以使用包含要追加的原始数据文件名称的 SAS 数据集或外部文件来追加原始数据文件。

### 将原始数据文件名存储在 SAS 数据集中

在以下程序中，五个原始数据文件 Route1.dat、Route2.dat、Route3.dat、Route4.dat 和 Route5.dat 被连接以创建 SAS 数据集 Work.NewRoute。原始数据文件的名称存储在 SAS 数据集 Sasuser.Rawdata 中，该数据集通过 SET 语句引用。FILEVAR= 变量 readit 的名称是 Sasuser.Rawdata 中值为要读取的文件名的变量的名称。

```
data work.newroute;
set sasuser.rawdata;
infile in filevar= readit end = lastfile;
do while(lastfile = 0);
   input @1 RouteID $7. @8 Origin $3. @11 Dest $3
         @14 Distance 5. @19 Fareist 4.
         @23 FareBusiness 4. @27 FareEcon 4.
         @31 FareCargo 5.;
output;
end;
run;
```

| 观测数 | readit |
|---|---|
| 1 | route1.dat |
| 2 | route2.dat |
| 3 | route3.dat |
| 4 | route4.dat |
| 5 | route5.dat |

### 将原始数据文件名存储在外部文件中

在以下程序中，Route1.dat、Route2.dat、Route3.dat、Route4.dat 和 Route5.dat 也被连接以创建 SAS 数据集 Work.NewRoute。在此示例中，原始数据文件的名称存储在外部文件 Rawdatafiles.dat 中，该文件在第一个 INFILE 语句中引用。FILEVAR= 变量 readit 的名称是从 Rawdatafiles.dat 读取的变量的名称。readit 的值是要读取的原始数据文件的名称。

### 表 14.15 原始数据文件 Rawdatafiles.dat

1----+----10----+----20
route1.dat
route2.dat
route3.dat
route4.dat
route5.dat

```
data work.newroute;
infile 'rawdatafiles.dat';
input readit $10.;
infile in filevar=readit end=lastfile;
do while(lastfile = 0);
   input @1 RouteID $7. @8 Origin $3. @11 Dest $3.
       @14 Distance 5. @19 Farelast 4.
   @23 FareBusiness 4. @27 FareEcon 4.
   @31 FareCargo 5.;
   output;
end;
run;
```

## 摘要

## 内容

本节包含以下主题。

- "文本摘要" 第 523 页
- "语法" 第 524 页
- "示例程序" 第 525 页
- "要点" 第 526 页

## 文本摘要

## 使用 FILENAME 语句

您可以使用 FILENAME 语句通过将单个 fileref 分配给要合并的原始数据文件来连接原始数据文件。在 INFILE 语句中指定 fileref 时，每个已引用的原始数据文件都可以使用 INPUT 语句按顺序读入数据集。

## 使用 INFILE 语句

您可以通过将 FILEVAR= 选项与 INFILE 语句一起使用，使连接原始数据文件的过程更加灵活。FILEVAR= 选项使您能够将当前打开的输入文件动态更改为新的输入文件。当 INFILE 语句执行时，它将从 FILEVAR= 变量指定的文件中读取。

在某些情况下，您可能需要使用 COMPRESS 函数来消除生成的文件名中的空格。

当读取原始数据文件中的最后一条记录时，DATA 步骤通常会停止处理。在连接原始数据文件时，您不希望在到达最后一个输入文件的末尾之前读取超过最后一条记录。您可以通过将 END= 选项与 INFILE 语句一起使用来确定是否正在读取最后一个原始数据文件中的最后一条记录。然后，您可以测试 END= 变量的值以确定 DATA 步骤是否应继续处理。

如果您正在处理日期相关数据，您可能可以通过消除在 SAS 语句中包含显式月份号的需求来使程序更加灵活。要创建一个始终读取当前月份和前两个月份的程序，您可以使用 MONTH 和 TODAY 函数来获取当前日期的月份号以开始季度。在某些情况下，您可能需要将 INTNX 函数与 TODAY 和 MONTH 函数一起使用，以正确确定月份号。

## 追加 SAS 数据集

您可以使用 PROC APPEND 连接两个 SAS 数据集。PROC APPEND 只读取 DATA= SAS 数据集中的数据，而不读取 BASE= SAS 数据集中的数据。即使 BASE= 数据集中可能存在 DATA= 数据集中不存在的变量，PROC APPEND 也会连接数据集。

如果 DATA= 数据集包含以下变量，则必须使用 FORCE 选项：

- 不在 BASE= 数据集中
- 长于 BASE= 数据集中的变量
- 类型与 BASE= 数据集中的变量不同。

使用 FORCE 选项可能会因截断或丢弃变量而导致数据丢失。下表总结了使用 FORCE 选项的后果。

| DATA= 数据集包含的变量... | 是否需要 FORCE | 使用 FORCE 选项的后果 |
| :--- | :--- | :--- |
| 在 BASE= 数据集中，但 BASE= 数据集有更多变量 | 否 | 将缺失值分配给额外的 BASE= 数据集变量。 |
| 不在 BASE= 数据集中 | 是 | 将丢弃额外的 DATA= 数据集变量。 |
| 长于 BASE= 数据集中的变量 | 是 | DATA= 数据集变量值将被截断。 |
| 类型与 BASE= 数据集中的变量不同 | 是 | 将缺失值分配给数据类型不匹配的 DATA= 数据集变量。 |

## 其他功能

您还可以使用包含要追加的原始数据文件名称的 SAS 数据集或外部文件来追加原始数据文件。

### 语法

```
Combining Raw Data Files Using a FILENAME Statement
FILENAME fileref ('external-file-1' 'external-file-2' external-file');
DATA SAS-data-set;
INFILE file-specification;
INPUT variable <$> <&>|<informat>;
RUN;
```

## 使用 INFILE 语句合并原始数据文件

```
DATA SAS-data-set;
DO index-variable=variable1, variable2, variablen;
   variable = "text-string" !"PUT(index-variable,format)!!"text-string";
   variable = COMPRESS (variable,"");
DO UNTIL (variable);
   INFILE file-specification FILEVAR=variable END=variable;
   INPUT variable <$><&><:informat>;
   OUTPUT;
END;
END;
STOP;
RUN;
```

## 使用 PROC APPEND 合并 SAS 数据集

```
PROC APPEND BASE=SAS-data-set DATA=SAS-data-set <FORCE>;
RUN;
```

## 示例程序

### 使用 FILENAME 语句合并原始数据文件

```
filename qtr1 ('c:\data\month1.dat''c:\data\month2.dat'
   'c:\data\month3.dat');
data work.firstqtr;
   infile qtr1;
   input Flight $ Origin $ Dest $
      Date : Date9. RevCargo : comma15.2;
run;
```

### 使用 INFILE 语句合并原始数据文件

```
data quarter (drop=monthnum midmon lastmon);
   monthnum=month(today());
   midmon=month(intnx('month',today(),-1));
   lastmon=month(intnx('month',today(),-2));
   do i = monthnum, midmon, lastmon;
      nextfile='c:\sasuser\month'
      !compress(put(i,2.))!!".dat",' ');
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

### 使用 PROC APPEND 合并 SAS 数据集

```
proc append base=work.activities
       data=work.airports force;
run;
```

## 要点

- 将 FILEVAR= 选项与 INFILE 语句一起使用时，文件规范只是一个占位符，而不是实际文件名或先前分配给文件的 fileref。
- 与自动变量一样，FILEVAR= 变量和 END= 变量不会写入数据集。
- 将 FORCE 选项与 PROC APPEND 一起使用可能会因截断或丢弃变量而导致数据丢失。
- 使用 FORCE 选项时，BASE= 数据集的结构用于追加的数据集。

## 测验

为每个问题选择最佳答案。完成测验后，使用附录中的答案键检查您的答案。

1. 以下哪条语句将 fileref OnSale 与原始数据文件 London.dat、Paris.dat 和 Zurich.dat 关联？这些文件存储在 Windows 操作环境的 C:\Routes New 目录中。

- a. filename onsale (c:\routes\new\london.dat,
   c:\routes\new\paris.dat,
   c:\routes\new\zurich.dat);
- b. filename onsale 'c:\routes\new\london.dat'
   'c:\routes\new\paris.dat'
   c:\routes\new\zurich.dat';
- c. filename onsale ('c:\routes\new\london.dat'
   'c:\routes\new\paris.dat'
   'c:\routes\new\zurich.dat');
- d. filename onsale 'c:\routes\new\london.dat'
   c:\routes\new\paris.dat
   c:\routes\new\zurich.dat';

2. 以下哪项陈述是正确的？

- a. FILEVAR= 选项可用于将当前打开的输入文件动态更改为新的物理文件。
- b. FILEVAR= 变量不会写入数据集。
- c. FILEVAR= 变量必须包含是物理文件名的字符串。
- d. 以上全部

3. 鉴于以下程序，哪个表正确显示了变量 x 和 readfile 的相应值？

