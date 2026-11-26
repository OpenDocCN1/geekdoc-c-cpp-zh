

## 使用 PROC SQL 管理索引

```
proc sql;
   create index Tofrom on
   sasuser.sale2000(origin, dest);
   drop index origin from sasuser.sale2000;
quit;
```

您也可以使用 Dictionary.Indexes 表生成报告

```
proc sql;
   select *
   from dictionary.indexes
   where libname='SASUSER' and
   memname='SALE2000';
quit;
```

## 要点回顾

- 如果使用直接访问读取模式创建数据集的代表性样本，则必须使用 STOP 语句，以防止 DATA 步骤连续循环。
- 索引可以使 SAS 更高效地访问数据集中的特定观测值。但是，由于索引占用系统资源，应仅在 WHERE 条件中常用的变量或用于合并 SAS 数据集的变量上创建索引。
- 索引与数据集关联，但作为单独的文件存储。您可以使用 PROC DATASETS 或 CONTENTS 语句生成数据集索引的报告。您也可以在 SAS 资源管理器中右键单击数据集，然后选择“查看列”以查看数据集索引列表。在对数据集执行维护任务后，您应查看此信息，以确保索引文件已得到维护。

## 测验

为每个问题选择最佳答案。完成测验后，使用附录中的答案检查您的答案。

- 1. 由 POINT= 选项创建的变量被赋予一个值
  - a. 在 DATA 步骤编译期间自动赋值。
  - b. 在 DATA 步骤执行期间自动赋值。
  - c. 在 DATA 步骤编译期间，由程序语句赋值。
  - d. 在 DATA 步骤执行期间，由程序语句赋值。

- 2. 以下哪个程序能正确地从观测数未知的数据集中创建系统样本，并将这些样本观测值输出到名为 Sample 的数据集？
  - a. data sample;
     set sasuser.sale2000 point=thisone nobs=totnum;
     output;
     stop;
     run;
  - b. data sample;
     do thisone=100 to totnum by 100;
     set sasuser.sale2000 point=thisone nobs=totnum;
     output;
     end;
     stop;
     run;
  - c. data sample;
     do thisone=100 to 1000 by 100;
     set sasuser.sale2000 point=thisone;
     output;
     end;
     stop;
     run;
  - d. data sample;
     do thisone=100 to totnum by 100;
     set sasuser.sale2000 point=thisone nobs=totnum;
     end;
     run;

- 3. 以下哪个表达式会生成 1 到 50 之间的随机整数？
  - a. ceil(ranuni(50))
  - b. ranuni(50)
  - c. ceil(ranuni(0)*50)
  - d. ceil(ranuni(0))*50

- 4. 索引
  - a. 是与数据集关联的可选文件。
  - b. 根据一个或多个键变量的值，提供对数据集中特定观测值的直接访问。
  - c. 可分为简单索引或复合索引，两者都可以包含唯一值。
  - d. 以上全部

- 5. 以下哪项正确地从 Sasuser.Revenue 数据集创建名为 Flights 的数据集，创建基于 Origin 和 Dest 值的名为 Fromto 的复合索引，并将有关索引的信息性消息打印到 SAS 日志？
  - a. options msglevel=i;
     data flights index=(Fromto=origin dest);
     set sasuser.revenue;
     run;
  - b. options msglevel=n;
     data flights (index=(Fromto=origin dest));
     set sasuser.revenue;
     run;
  - c. options msglevel=i;
     data flights (index=(Fromto=(origin dest)));
     set sasuser.revenue;
     run;
  - d. options msglevel=i;
     data flights (index=Fromto);
     set sasuser.revenue;
     run;

- 6. 以下哪项是正确的？
  - a. 向数据集添加观测值时，索引会自动使用附加的值/标识符对进行更新。
  - b. 重命名用作简单索引键变量的变量时，必须重新创建索引。
  - c. 删除数据集时，索引文件会保留，直到您也将其删除。
  - d. 使用 COPY 语句复制数据集时，还必须在另一步中复制索引文件。

- 7. 在现有数据集上创建索引，您使用
  - a. PROC DATASETS。
  - b. PROC SQL。
  - c. 带有 INDEX= 选项的 DATA 步骤，以重建数据集。
  - d. 以上任一

- 8. 以下哪项正确地在 Revenue 数据集上创建名为 Origin 的简单索引？
  - a. proc sql;
     create index origin on revenue(origin);
     quit;
  - b. proc sql;
     modify revenue;
     index-origin;
     quit;
  - c. proc sql data=revenue;
     create index origin;
     quit;
  - d. proc sql;
     index-origin on revenue;
     quit;

- 9. 要查看与数据集关联的索引列表，您使用
  - a. PROC COPY 或 PROC DATASETS 中的 COPY 语句。
  - b. PROC CONTENTS 或 PROC DATASETS 中的 CONTENTS 语句。
  - c. MSGLEVEL= 系统选项和 PROC PRINT 步骤。
  - d. 以上任一

- 10. 假设 Sasuser.Revenue 数据集有一个名为 FlightID 的简单索引。以下哪个程序会使用该索引？
  - a. proc print data=sasuser.revenue;
     where flightid ne 'IA11200';
     run;
  - b. data someflights;
     set sasuser.revenue;
     where flightid > 'IA11200';
     run;
  - c. data someflights;
     set sasuser.revenue;
     if flightid > 'IA11200';
     run;
  - d. proc print data=sasuser.revenue;
     where origin='RDU' or flightid='IA03400';
     run;

## 第 14 章

## 垂直合并数据

## 概述 .................................................... 502

- 简介 .............................................. 502
- 目标 ................................................ 502

## 使用 FILENAME 语句 ............................ 503

- 概述 .................................................... 503
- 示例 ..................................................... 503

## 使用 INFILE 语句 ............................... 506

- 概述 .................................................... 506
- 示例 ..................................................... 506
- 分配要读取的文件名 ........... 508
- 示例 ..................................................... 508
- 使用 COMPRESS 函数 ............................. 509
- 示例 ..................................................... 509
- 使用 END= 选项 ................................... 510
- 示例 ..................................................... 510
- 使用日期函数 ...................................... 511
- 示例 ..................................................... 511
- 使用 INTNX 函数 ................................ 512
- 示例 ..................................................... 513

## 追加 SAS 数据集 ................................. 514

- 概述 .................................................... 514
- 示例 ..................................................... 514
- 使用 FORCE 选项 .................................. 516
- 示例 ..................................................... 516
- 追加长度不同的变量 ............ 517
- 示例 ..................................................... 517
- 追加类型不同的变量 .............. 519
- 示例 ..................................................... 520

## 其他功能 ....................................... 522

- 将原始数据文件名存储在 SAS 数据集中 .......... 522
- 将原始数据文件名存储在外部文件中 ........ 522

## 总结 ..................................................... 523

- 内容 .................................................... 523
- 文本摘要 .............................................. 523
- 语法 ...................................................... 524
- 示例程序 ........................................... 525
- 要点回顾 ........................................ 526

## 测验 ........................................................ 526

