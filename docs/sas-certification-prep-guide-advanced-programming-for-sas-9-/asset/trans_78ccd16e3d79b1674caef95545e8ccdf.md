
一般形式，带有 RENAME 语句的 PROC DATASETS：

```
PROC DATASETS LIBRARY=libref <NOLIST>;
MODIFY SAS-data-set-name;
RENAME old-var-name-1 = new-var-name-1
<...old-var-name-n = new-var-name-n>;
QUIT;
```

where

libref
指定存储数据集的 SAS 库。

SAS-data-set-name
包含要重命名的变量的数据集的名称。

old-var-name
原始变量名。

new-var-name
要分配给变量的新名称。

使用 RENAME 语句更改带有简单索引的变量名称时，该语句也会重命名索引。如果要重命名的变量用于复合索引，则复合索引会自动引用新变量名。但是，如果尝试将变量重命名为已用于复合索引的名称，则会收到一条错误消息。

## Example

```
proc datasets library=work nolist;
modify income;
rename flightid=FlightNum;
quit;
```

## Summary

## Contents

本部分包含以下主题。

- “文本摘要” 第 492 页
- “语法” 第 493 页
- “示例程序” 第 494 页
- “要点回顾” 第 496 页

## Text Summary

## Creating a Systematic Sample from a Known Number of Observations

有时，您可能希望从大型数据集中创建一个有代表性的样本。一种称为系统样本的有代表性的样本，包含以固定间隔从原始数据集中选择的观测值。您可以在 SET 语句中使用 POINT= 选项，使 SAS 将特定观测值读入样本。由于 SAS 在使用 POINT= 选项时采用直接访问读取模式，因此必须使用 STOP 语句来防止 DATA 步骤连续循环。

## Creating a Systematic Sample from an Unknown Number of Observations

您可能希望从包含未知数量观测值的数据集中创建系统样本。为了确保样本观测值是从整个原始数据集的固定间隔中选择的，您需要知道数据集中有多少个观测值。您可以在 SET 语句中使用 NOBS= 选项来确定输入数据集中有多少个观测值。您可以将 NOBS= 选项与 POINT= 选项结合使用，指示 SAS 读取将形成系统样本的特定观测值。

## Creating a Random Sample with Replacement

您可能希望创建的另一种有代表性的样本是随机样本，其中观测值是从原始数据集中随机选择的。您可以将 RANUNI 函数与 CEIL 函数结合使用来生成随机整数。使用随机整数，您可以指示 SAS 将特定（但随机）的观测值读入样本。创建带替换的随机样本时，原始数据集中的每个观测值在每次 SAS 选择观测值时，都有平等的机会被选中并包含在样本中。也就是说，在带替换的随机样本中，原始数据集中的一个观测值可能会被多次选中并包含在样本中。

## Creating a Random Sample without Replacement

您还可以创建不带替换的随机样本。这意味着一旦观测值已包含在样本中，它就不再有资格被再次选择。您可以使用 DO WHILE 循环来防止随机样本中的替换。

## Using Indexes

索引是与数据集关联的 SAS 文件，包含有关数据集中关键变量的位置和值的信息。索引使 SAS 能够直接访问特定观测值，而无需按顺序读取所有观测值。索引可以是简单索引或复合索引。

## Creating Indexes in the DATA Step

您可以在创建数据集的同时，通过在 DATA 语句中使用 INDEX= 选项来创建索引。如果数据集中任何关键变量没有重复值，则简单索引和复合索引都可以是唯一的。您可以在一个数据集上创建多个索引。您可以使用 MSGLEVEL= 系统选项将有关索引的信息性消息写入 SAS 日志。索引可以提高 SAS 的效率，但在某些情况下，索引不会提高效率，因此不会被使用。

## Managing Indexes with PROC DATASETS and PROC SQL

您可以在 PROC DATASETS 中使用 INDEX CREATE 语句或 INDEX DELETE 语句，在现有数据集上创建索引或从中删除索引。与在 DATA 步骤中重建数据集并更新索引相比，使用 PROC DATASETS 管理索引所需的系统资源更少。如果您想在同一个 PROC DATASETS 步骤中删除索引并创建索引，则应先删除旧索引，再创建新索引，以便 SAS 可以重用已删除索引的空间。您还可以使用 PROC SQL 在现有数据集上创建索引或从中删除索引。

## Documenting and Maintaining Indexes

为特定数据集创建的所有索引都存储在与数据集位于同一 SAS 库中的一个文件中。您可以使用 PROC CONTENTS 打印数据集中所有现有索引的列表，以及有关数据集的其他信息。PROC DATASETS 步骤的 CONTENTS 语句可以生成有关数据集的相同索引列表和其他信息。

您对数据集执行的许多维护任务都会影响与数据集关联的索引文件。当您使用 PROC DATASETS 中的 COPY 语句复制数据集时，会为您重建索引文件。当您使用 PROC DATASETS 重命名数据集或重命名变量时，索引文件会自动更新以反映此更改。

## Syntax

```
DATA SAS-data-set-name;
   point-variable=CEIL(RANUNI(seed) *nobs-variable);
   SET SAS-data-set-name POINT=point-variable NOBS=nobs-variable;
   STOP;
RUN;
OPTIONS MSGLEVEL=N | I;
DATA SAS-data-file-name (INDEX=
   (index-specification-1</UNIQUE><...index-specification-n</UNIQUE>>));
   SET SAS-data-set-name;
RUN;
RUN;
PROC DATASETS LIBRARY=libref <NOLIST>;
   MODIFY SAS-data-set-name;
   INDEX DELETE index-name;
   INDEX CREATE index-specification;
QUIT;
PROC SQL;
   CREATE <UNIQUE> INDEX index-name
      ON table-name(column-name-1<...,column-name-n>);
   DROP INDEX index-name FROM table-name;
QUIT;
PROC CONTENTS DATA=<libref>SAS-data-set-name;
RUN;
PROC DATASETS <LIBRARY=libref> <NOLIST>;
   CONTENTS DATA=<libref>SAS-data-set-name;
QUIT;
PROC DATASETS LIBRARY=old-libref< NOLIST>;
   COPY OUT=new-libref;
   SELECT SAS-data-set-name;
QUIT;
PROC COPY OUT=new-libref IN=old-libref< MOVE>;
   SELECT SAS-data-set-name(s);
RUN;
QUIT;
PROC DATASETS LIBRARY=libref< NOLIST>;
   CHANGE old-data-set-name = new-data-set-name;
QUIT;
PROC DATASETS LIBRARY=libref< NOLIST>;
   MODIFY SAS-data-set-name;
   RENAME old-var-name-1 = new-var-name-1
      <...old-var-name-n = new-var-name-n>;
QUIT;
```

## Sample Programs

### Creating a Systematic Sample from a Known Number of Observations

```
data sasuser.subset;
   do pickit=1 to 142 by 15;
      set sasuser.revenue point=pickit;
      output;
   end;
   stop;
run;
```

### Creating a Systematic Sample from an Unknown Number of Observations

```
data sasuser.subset;
   do pickit=1 to tobs by 10;
      set sasuser.revenue point=pickit
         nobs=tobs;
      output;
   end;
   stop;
run;
```

### Creating a Random Sample with Replacement

```
data work.rsubset (drop=i sampsize);
   sampsize=10;
   do i=1 to sampsize;
      pickit=ceil(ranuni(0)*tobs);
      set sasuser.revenue point=pickit
         nobs=tobs;
      output;
   end;
   stop;
run;

proc print data=work.rsubset label;
   title 'A Random Sample with Replacement';
   run;
```

### Creating a Random Sample without Replacement

```
data work.rsubset(drop=obsleft sampsize);
   sampsize=10;
   obsleft=tobs;
   do while(sampsize>0);
      pickit = ceil(ranuni(0)*tobs);
      if ranuni(0)<sampsize/obsleft then do;
         set sasuser.revenue point=pickit
         nobs=tobs;
         output;
         sampsize=sampsize-1;
      end;
      obsleft=obsleft-1;
   end;
   stop;
   run;

proc print data=work.rsubset heading=h label;
   title 'A Random Sample without Replacement';
   run;
```

### Creating an Index in the DATA Step

```
options msglevel=i;
data sasuser.sale2000(index=(origin FlightDate (flightid date)/unique));
   infile 'sale2000.dat';
   input FlightID $7. RouteID $7. Origin $3.
         Dest $3. CapList 8. CapBusiness 8.
         CapEcon 8. CapTotal 8. CapCargo 8.
         Date date9. Paygrt 8. /
         PgrsBusiness 8. PgrEcon 8.
         Revlist dollars15.2
         RevBusiness dollars15.2
         RevEcon dollars15.2 SaleMon $7.
         CargoWgt 8./ RevCargo dollars15.2;
   run;
```

### Managing Indexes with PROC DATASETS

```
proc datasets library=sasuser nolist;
   modify sale2000;
   index delete origin;
   index create flightid;
   index create ToFrom=(origin dest);
   quit;
```
