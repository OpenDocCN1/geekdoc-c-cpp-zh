

- 7. 如果 BY 值不匹配，SAS 会读取具有最低 BY 值的输入数据集。如果 BY 值与前一条观测值的 BY 值匹配，SAS 不会重新初始化 PDV，并会覆盖 PDV 中的值。如果值与前一组 BY 值不匹配，SAS 会重新初始化 PDV。随后，PDV 和输出数据集中将包含其他数据集中特有变量的缺失值。

- 8. 如果某个输入数据集在特定 BY 组中不包含任何观测值，则 PDV 和输出数据集中将包含该输入数据集特有变量的缺失值。

- 9. SAS 将继续匹配合并观测值，直到两个输入数据集中的所有观测值都已读取并写入新数据集。在此示例中，Work.Data3 包含三个变量和四个观测值。

## PROC SQL Join

PROC SQL 连接与用于合并数据集的 DATA 步骤合并使用不同的过程。

从概念上讲，PROC SQL 首先会创建所有输入集的笛卡尔积。也就是说，PROC SQL 首先将每个观测值与其他输入数据集中的每个其他观测值进行匹配。然后，PROC SQL 会从结果集中删除不满足语句 WHERE 子句的任何观测值。PROC SQL 查询优化器包含用于尽量减少必须构建的笛卡尔积的方法。

## Execution of a PROC SQL Join

- 1. 此示例显示了以下 PROC SQL 步骤的执行过程。此 PROC SQL 步骤创建一个新数据集，用于保存两个输入数据集上内连接的结果。此动画提供了 PROC SQL 工作原理的概念视图，而非连接过程的字面描述。实际上，SAS 使用优化例程来使该过程更高效。

```
proc sql;
   create table work.data4 as
   select *
   from data1, data2
   where data1.x=data2.x;
quit;
```

- 2. 从概念上讲，PROC SQL 首先会创建两个输入数据集的笛卡尔积，其中第一个数据集中的每个观测值都与第二个数据集中的每个观测值相结合。PROC SQL 首先获取 Work.Data1 中的第一个观测值，并将其与 Work.Data2 中的第一个观测值相结合。

- 3. 接下来，PROC SQL 获取 Work.Data1 中的第一个观测值，并将其与 Work.Data2 中的第二个观测值相结合。

- 4. PROC SQL 以此方式继续，直到将 Work.Data1 中的每个观测值都与 Work.Data2 中的每个观测值相结合。这就是两个输入数据集的笛卡尔积。

- 5. 最后，PROC SQL 会从输出数据集中删除不满足程序 WHERE 子句条件的观测值。在此示例中，将删除 x 值不匹配的观测值，以便每个观测值的两个 x 列都具有相同的值。

- 6. 结果将写入输出数据集。在 SAS 数据集中，列名必须唯一。输出数据集 Work.Data4 中只有一个列 X。在此示例中，Work.Data4 包含三个变量和四个观测值。Work.Data4 中的任何观测值都不包含缺失值。

本章前面，您了解到，当要合并的数据源存在多对多匹配时，DATA 步骤匹配合并可能无法产生所需结果。您还了解到，默认情况下，当合并包含不匹配数据的数据源时，PROC SQL 与 DATA 步骤匹配合并不会产生相同的结果。现在您已了解 DATA 步骤匹配合并和 PROC SQL 连接的工作原理，请考虑使用这些技术中的每一种来合并来自多对多匹配且包含不匹配数据的数据。

## Example: Combining Data from a Many-to-Many Match

假设您要合并 Sasuser.Flightschedule 和 Sasuser.Flightattendants 的数据。Sasuser.Flightschedule 数据集包含为一家虚构航空公司安排的航班信息。数据集 Sasuser.Flightattendants 包含一家虚构航空公司的乘务员信息。下面显示了每个数据集的部分列表。

| 日期 | 目的地 | 航班号 | 员工ID |
| --- | --- | --- | --- |
| 01MAR2000 | YYZ | 132 | 1739 |
| 01MAR2000 | YYZ | 132 | 1478 |
| 01MAR2000 | YYZ | 132 | 1130 |
| 01MAR2000 | YYZ | 132 | 1390 |
| 01MAR2000 | YYZ | 132 | 1983 |
| 01MAR2000 | YYZ | 132 | 1111 |
| 01MAR2000 | YYZ | 182 | 1076 |
| 01MAR2000 | YYZ | 182 | 1118 |

| 员工ID | 职位代码 | 姓 | 名 |
| --- | --- | --- | --- |
| 1350 | FA3 | Arthur | Barbara |
| 1574 | FA2 | Cahill | Marshall |
| 1437 | FA3 | Carter | Dorothy |
| 1988 | FA3 | Dean | Sharon |
| 1983 | FA2 | Dunlap | Donna |
| 1125 | FA2 | Eaton | Alicia |
| 1475 | FA1 | Fields | Diana |
| 1422 | FA1 | Fletcher | Marie |

假设您要将 Sasuser.Flightschedule 数据集中的所有变量与每个航班上安排工作的每位乘务员的姓和名相结合。Sasuser.Flightschedule 包含 45 个航班的数据，每个航班安排三名乘务员。因此，您的输出数据集应包含 135 个观测值（每个航班三个）。

您可以使用以下 PROC SQL 步骤来合并 Sasuser.Flightschedule 与 Sasuser.Flightattendants。

```
proc sql;
   create table flightemps as
   select flightschedule.*, firstname, lastname
   from sasuser.flightschedule, sasuser.flightattendants
   where flightschedule.empid=flightattendants.empid;
quit;
```

生成的 Flightemps 数据集包含 135 个观测值。

现在，假设您使用以下 DATA 步骤匹配合并来合并这两个数据集。

```
proc sort data=sasuser.flightattendants out=fa;
   by empid;
run;
```

```
proc sort data=sasuser.flightschedule out=fs;
   by empid;
run;
```

```
data flightemps2;
   merge fa fs;
   by empid;
run;
```

生成的 Flightemps2 数据集包含 272 个观测值。DATA 步骤匹配合并无法产生正确结果，因为它按顺序合并数据。在正确结果中，Sasuser.Flightschedule 中的每个唯一航班都有三个观测值，并且任何观测值中都没有缺失值。相比之下，DATA 步骤匹配合并的结果中，每个唯一航班包含六个观测值，并且许多观测值包含缺失值。

在上一个示例中，合并了具有多对多匹配的两个数据集中的数据。PROC SQL 连接产生了正确结果，但 DATA 步骤匹配合并没有。但是，您可以在 DATA 步骤中产生正确结果。首先，考虑使用多个 SET 语句来合并数据。

## Using Multiple SET Statements

您可以使用多个 SET 语句来合并多个 SAS 数据集中的观测值。

例如，以下 DATA 步骤创建名为 Combine 的新数据集。Combine 中的每个观测值包含 Dataset1 中一个观测值的数据和 Dataset2 中一个观测值的数据。

```
data combine;
   set dataset1;
   set dataset2;
run;
```

### When you use multiple SET Statements

- 当 SAS 在任一数据集上遇到文件结束（EOF）标记时，处理将停止（即使另一个数据集中还有更多数据）。因此，输出数据集包含的观测值数量与最小输入数据集相同。
- 执行第二个 SET 语句时，程序数据向量（PDV）中的变量不会重新初始化。
- 对于两个输入数据集中共有的任何变量，第二个 SET 语句中的数据集的值或值将覆盖 PDV 中第一个 SET 语句中的数据集的值或值。

请记住，使用多个 SET 语句来合并来自不具有一对一匹配的多个输入源的数据可能会很复杂。默认情况下，将合并每个数据集中的第一个观测值，将合并每个数据集中的第二个观测值，以此类推，直到其中一个数据集中达到第一个 EOF 标记。因此，如果您使用的数据源不具有一对一匹配，或包含不匹配数据，则需要添加其他 DATA 步骤语法才能生成所需结果。

## Example: Using Multiple SET Statements with a Many-to-Many Match

请记住，在前一个示例中，您希望将 Sasuser.Flightschedule 与 Sasuser.Flightattendants 合并。生成的数据集应包含 Sasuser.Flightschedule 数据集中的所有变量，以及每个航班上安排工作的每位乘务员的姓和名。Sasuser.Flightschedule 包含 45 个航班的数据，每个航班安排三名乘务员。因此，您的输出数据集应包含 135 个观测值（每个航班三个）。

您可以使用以下 DATA 步骤来执行此查找操作。在此程序中，第一个 SET 语句从 Sasuser.Flightschedule 数据集读取一个观测值。然后 DO 循环执行，第二个 SET 语句读取 Sasuser.Flightattendants 中的每个观测值。Sasuser.Flightattendants 中的 EmpID 变量已重命名，因此不会覆盖从 Sasuser.Flightschedule 读取的 EmpID 值。相反，将使用这两个值进行比较，以控制应将 Sasuser.Flightattendants 中的哪些观测值包含在 Sasuser.Flightschedule 中的每个观测值的输出数据集中。

```
data flightemp3(drop=empnum jobcode);
   set sasuser.flightschedule;
   do i=1 to num;
      set sasuser.flightattendants
```
