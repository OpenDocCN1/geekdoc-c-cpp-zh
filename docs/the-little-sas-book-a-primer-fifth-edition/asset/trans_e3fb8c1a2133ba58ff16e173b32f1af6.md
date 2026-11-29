

由于主数据集会频繁更新，因此它们通常被保存为永久 SAS 数据集。为使这个例子更贴近实际，本程序把主数据放入 C 盘（Windows）上 MySASLib 目录中一个名为 PATIENTMASTER 的永久数据集里。

```sas
LIBNAME perm 'c:\MySASLib';
DATA perm.patientmaster;
   INFILE 'c:\MyRawData\Admit.dat';
   INPUT Account LastName $ 8-16 Address $ 17-34
         BirthDate MMDDYY10. Sex $ InsCode $ 48-50 @52 LastUpdate MMDDYY10.;
RUN;
```

下一个程序读取事务数据，并用 PROC SORT 对其排序。然后通过 UPDATE 语句把事务数据添加到 PATIENTMASTER 中。主数据集已经按 Account 排好序，因此不需要再次排序：

```sas
LIBNAME perm 'c:\MySASLib';
DATA transactions;
   INFILE 'c:\MyRawData\NewAdmit.dat';
   INPUT Account LastName $ 8-16 Address $ 17-34 BirthDate MMDDYY10.
         Sex $ InsCode $ 48-50 @52 LastUpdate MMDDYY10.;
RUN;
PROC SORT DATA = transactions;
   BY Account;
RUN;
* Update patient data with transactions;
DATA perm.patientmaster;
   UPDATE perm.patientmaster transactions;
   BY Account;
RUN;
PROC PRINT DATA = perm.patientmaster;
   FORMAT BirthDate LastUpdate MMDDYY10.;
   TITLE 'Admissions Data';
RUN;
```

PROC PRINT 的输出结果如下：

### Admissions Data

| 观测 | Account | LastName | Address | BirthDate | Sex | InsCode | LastUpdate |
|---:|---:|---|---|---|---|---|---|
| 1 | 235777 | Harman | 5656 Land Way | 01/18/2000 | f | MCD | 06/15/2012 |
| 2 | 620135 | Smith | 234 Aspen St. | 12/21/1975 | m | HLT | 06/15/2012 |
| 3 | 645722 | Miyamoto | 65 3rd Ave. | 04/03/1936 | f | MCR | 05/30/1999 |
| 4 | 645739 | Jensvold | 505 Glendale Ave. | 06/15/1960 | f | HLT | 09/23/2006 |
| 5 | 874329 | Kazoyan | 76-C La Vista | 04/24/1954 | m | MCD | 06/15/2012 |

⁶ MODIFY 语句是更新主数据集的另一种方式。更多信息请参见 SAS 帮助与文档。

## 6.9 使用 OUTPUT 语句写出多个数据集

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_210_0.png)

到目前为止，本书中所有 DATA 步都只创建一个数据集，只有 DATA _NULL_ 语句例外，它根本不产生任何数据集。通常你希望每个 DATA 步只创建一个数据集。然而，有时在单个 DATA 步中创建多个数据集会更高效或更方便。你只需在 DATA 语句中放入多个数据集名即可做到这一点。下面的语句告诉 SAS 创建三个数据集，分别命名为 LIONS、TIGERS 和 BEARS：

```sas
DATA lions tigers bears;
```

如果你只做这些，那么 SAS 会把所有观测写入所有数据集，结果你将得到三个完全相同的数据集。当然，通常你想要创建不同的数据集。这可以通过 OUTPUT 语句来实现。

每个 DATA 步在末尾都有一个隐含的 OUTPUT 语句，它告诉 SAS 把当前观测写入输出数据集，然后返回 DATA 步的开头去处理下一个观测。你可以用自己的 OUTPUT 语句覆盖这个隐含的 OUTPUT 语句。OUTPUT 语句的基本形式是

```sas
OUTPUT data-set-name;
```

如果省略数据集名，那么该观测将被写入 DATA 语句中列出的所有数据集。OUTPUT 语句可以单独使用，也可以用在 IF-THEN 或 DO 循环处理中。

```sas
IF family = 'Ursidae' THEN OUTPUT bears;
```

**示例** 当地一家动物园维护着一个关于动物喂食的数据库。数据的一部分如下所示。对每一组动物，数据包括其科学分类、这些动物所在的围栏，以及它们在上午、下午还是两者都喂食：

| 动物 | 分类 | 围栏 | 喂食 |
|---|---|---|---|
| bears | Mammalia | E2 | both |
| elephants | Mammalia | W3 | am |
| flamingos | Aves | W1 | pm |
| frogs | Amphibia | S2 | pm |
| kangaroos | Mammalia | N4 | am |
| lions | Mammalia | W6 | pm |
| snakes | Reptilia | S1 | pm |
| tigers | Mammalia | W9 | both |
| zebras | Mammalia | W2 | am |

为帮助完成喂食工作，下面的程序创建了两个清单，一个用于上午喂食，一个用于下午喂食。

```sas
DATA morning afternoon;
    INFILE 'c:\MyRawData\Zoo.dat';
    INPUT Animal $ 1-9 Class $ 11-18 Enclosure $ FeedTime $;
    IF FeedTime = 'am' THEN OUTPUT morning;
       ELSE IF FeedTime = 'pm' THEN OUTPUT afternoon;
       ELSE IF FeedTime = 'both' THEN OUTPUT;
RUN;
PROC PRINT DATA = morning;
   TITLE 'Animals with Morning Feedings';
RUN;
PROC PRINT DATA = afternoon;
   TITLE 'Animals with Afternoon Feedings';
RUN;
```

这个 DATA 步创建了两个数据集，分别命名为 MORNING 和 AFTERNOON。随后 IF-THEN/ELSE 语句告诉 SAS 把哪些观测放入每个数据集。由于最后一个 OUTPUT 语句没有指定数据集，SAS 会把这些观测同时添加到两个数据集中。日志中包含如下注释，说明 SAS 读取了一个输入文件并写出了两个数据集：

NOTE: 从输入文件 'c:\MyRawData\Zoo.dat' 中读取了 9 条记录。
NOTE: 数据集 WORK.MORNING 有 5 个观测和 4 个变量。
NOTE: 数据集 WORK.AFTERNOON 有 6 个观测和 4 个变量。

下面是两份报告，每个数据集一份：

### Animals with Morning Feedings

| 观测 | Animal | Class | Enclosure | FeedTime |
| :--: | :-- | :-- | :-- | :-- |
| 1 | bears | Mammalia | E2 | both |
| 2 | elephants | Mammalia | W3 | am |
| 3 | kangaroos | Mammalia | N4 | am |
| 4 | tigers | Mammalia | W9 | both |
| 5 | zebras | Mammalia | W2 | am |

### Animals with Afternoon Feedings

| 观测 | Animal | Class | Enclosure | FeedTime |
| :--: | :-- | :-- | :-- | :-- |
| 1 | bears | Mammalia | E2 | both |
| 2 | flamingos | Aves | W1 | pm |
| 3 | frogs | Amphibia | S2 | pm |
| 4 | lions | Mammalia | W6 | pm |
| 5 | snakes | Reptilia | S1 | pm |
| 6 | tigers | Mammalia | W9 | both |

除了在一个 DATA 步中写出多个数据集之外，OUTPUT 语句还有其他用途；任何时候只要你想要显式控制 SAS 何时把观测写入数据集，都可以使用它。

## 6.10 使用 OUTPUT 语句从一个观测生成多个观测

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_212_0.png)

通常 SAS 在 DATA 步结束时把一个观测写入数据集，但你可以使用 OUTPUT 语句覆盖这一默认行为。如果你希望在每次通过 DATA 步时写出多个观测，可以在 DO 循环中放入一个 OUTPUT 语句，或者直接使用多个 OUTPUT 语句。OUTPUT 语句让你能够控制观测何时被写入 SAS 数据集。如果你的 DATA 步中没有 OUTPUT 语句，那么它会在该步末尾被隐含执行。一旦你在 DATA 步中放入了 OUTPUT 语句，它就不再被隐含执行，SAS 只有在遇到 OUTPUT 语句时才写出观测。

**示例** 下面的程序演示了如何在 DO 循环中使用 OUTPUT 语句来生成数据。这里我们有一个数学方程（y=x²），我们想生成一些数据点以便后续绘图：

```sas
* Create data for variables x and y;
DATA generate;
   DO x = 1 TO 6;
      y = x ** 2;
      OUTPUT;
   END;
   PROC PRINT DATA = generate;
      TITLE 'Generated Data';
   RUN;
```

这个程序没有 INPUT 或 SET 语句——因此整个 DATA 步只迭代一次——但它有一个包含六次迭代的 DO 循环。由于 OUTPUT 语句位于 DO 循环内部，每次循环都会创建一个观测。如果没有 OUTPUT 语句，SAS 只会在 DATA 步结束、到达隐含的 OUTPUT 时写出一个观测。以下是 PROC PRINT 的结果：

### Generated Data

| 观测 | x | y |
| --- | --- | --- |
| 1 | 1 | 1 |
| 2 | 2 | 4 |
| 3 | 3 | 9 |
| 4 | 4 | 16 |
| 5 | 5 | 25 |
| 6 | 6 | 36 |

**示例** 下面说明如何使用 OUTPUT 语句在一次 DATA 步执行中创建多个观测。以下数据是三家电影院在一个月内的售票情况。月份之后依次是三家影院的名字和销售额：

```
Jan Varsity 56723 Downtown 69831 Super-6 70025
Feb Varsity 62137 Downtown 43901 Super-6 81534
Mar Varsity 49982 Downtown 55783 Super-6 69800
```

