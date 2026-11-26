

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_672_0.png)

When you modify data, it's often essential to safeguard your data and track the changes that are made. In this chapter you learn how to create integrity constraints to protect your data. You will also learn two different methods of tracking changes — audit trails and generation data sets. You use audit trails to track changes that are made to a data set in place, and you use generation data sets to track changes that are made when the data set is rebuilt.

当您修改数据时，保护数据并跟踪所做的更改通常至关重要。在本章中，您将学习如何创建完整性约束以保护数据。您还将学习两种不同的跟踪更改方法——审计跟踪和生成数据集。您使用审计跟踪来跟踪对原位数据集所做的更改，并使用生成数据集来跟踪在重建数据集时所做的更改。

## Objectives

## 目标

- In this chapter, you learn to
- 在本章中，您将学习如何

- use the MODIFY statement to update all observations in a SAS data set
- 使用 MODIFY 语句更新 SAS 数据集中的所有观测值

- use a transaction data set to make modifications to a SAS data set
- 使用事务数据集对 SAS 数据集进行修改

- use an index to locate observations to modify in a SAS data set
- 使用索引定位 SAS 数据集中要修改的观测值

- place integrity constraints on variables in a SAS data set
- 在 SAS 数据集的变量上放置完整性约束

- initiate and manage an audit trail file
- 启动和管理审计跟踪文件

- create and process generation data sets.
- 创建和处理生成数据集。

## Using the MODIFY Statement

## 使用 MODIFY 语句

When you submit a DATA step to create a SAS data set that is also named in a MERGE, UPDATE, or SET statement, SAS creates a second copy of the input data set. Once execution is complete, SAS deletes the original copy of the data set. As a result, the original data set is replaced by the new data set. The new data set can contain a different set of variables than the original data set and the attributes of the variables in the new data set can be different from those of the original data set.

当您提交一个 DATA 步骤来创建一个在 MERGE、UPDATE 或 SET 语句中也命名的 SAS 数据集时，SAS 会创建输入数据集的第二个副本。执行完成后，SAS 会删除数据集的原始副本。结果，原始数据集被新数据集取代。新数据集可以包含与原始数据集不同的变量集，并且新数据集中变量的属性可以与原始数据集不同。

In contrast, when you submit a DATA step to create a SAS data set that is also named in the MODIFY statement, SAS does not create a second copy of the data but instead updates the data set in place. Any variables can be added to the program data vector (PDV), but they are not written to the data set. Therefore, the set of variables in the data set does not change when the data is modified.

相比之下，当您提交一个 DATA 步骤来创建一个在 MODIFY 语句中也命名的 SAS 数据集时，SAS 不会创建数据的第二个副本，而是原位更新数据集。可以将任何变量添加到程序数据向量 (PDV)，但它们不会写入数据集。因此，在修改数据时，数据集中的变量集不会更改。

![](img/ea7716ce68438c0a4e0a9f5fa8354f08_673_1.png)

When you use the MODIFY statement, there is an implied REPLACE statement at the bottom of the DATA step instead of an OUTPUT statement. Using the MODIFY statement, you can update

当您使用 MODIFY 语句时，DATA 步骤底部有一个隐含的 REPLACE 语句，而不是 OUTPUT 语句。使用 MODIFY 语句，您可以更新

- every observation in a data set
- 数据集中的每个观测值

- observations using a transaction data set and a BY statement
- 使用事务数据集和 BY 语句的观测值

- observations located using an index.
- 使用索引定位的观测值。

> **CAUTION:**
> If the system terminates abnormally while a DATA step that is using the MODIFY statement is processing, you can lose data and possibly damage your master data set. You can recover from the failure by

> **注意：**
> 如果在使用 MODIFY 语句的 DATA 步骤处理过程中系统异常终止，您可能会丢失数据并可能损坏主数据集。您可以通过以下方式从故障中恢复

- restoring the master file from a backup and restarting the step, or
- 从备份恢复主文件并重新启动该步骤，或

- keeping an audit trail file and using it to determine which master observations have been updated.
- 保留审计跟踪文件并使用它来确定哪些主观测值已被更新。

First we will consider using the MODIFY statement to modify all the observations in the data set.

首先，我们将考虑使用 MODIFY 语句修改数据集中的所有观测值。

## Modifying All Observations in a SAS Data Set

## 修改 SAS 数据集中的所有观测值

### Overview

### 概述

When every observation in a SAS data set requires the same modification, you can use the MODIFY statement and specify the modification using an assignment statement.

当 SAS 数据集中的每个观测值都需要相同的修改时，您可以使用 MODIFY 语句，并使用赋值语句指定修改。

General form, MODIFY statement with an assignment statement:

MODIFY 语句的一般形式，带有赋值语句：

```
DATA SAS-data-set;
MODIFY SAS-data-set;
existing-variable = expression;
```

RUN:
where:
SAS-data-set
is the name of the SAS data set that you want to modify.
existing-variable
is the name of the variable whose values you want to update.
expression
is a function or other expression that you want to apply to the variable.

RUN：
where：
SAS-data-set
是您要修改的 SAS 数据集的名称。
existing-variable
是您要更新其值的变量的名称。
expression
是您要应用于变量的函数或其他表达式。

### Example

### 示例

Suppose an airline has decided to give passengers more leg room. To do so the airline must decrease the number of seats in the business and economy classes. The SAS data set Capacity has the variables CapEcon and CapBusiness that hold values for the number of seats in the economy and business classes.

假设一家航空公司决定为乘客提供更多腿部空间。为此，航空公司必须减少商务舱和经济舱的座位数。SAS 数据集 Capacity 包含变量 CapEcon 和 CapBusiness，用于存储经济舱和商务舱的座位数值。

In the program below, the assignment statement for CapEcon reduces the number of seats in the economy class to 95% of the original number, and the assignment statement for CapBusiness reduces the number of seats in the business class to 90% of the original number. The INT function is used in both assignment statements to return the integer portion of the result.

在以下程序中，CapEcon 的赋值语句将经济舱的座位数减少到原始数量的 95%，CapBusiness 的赋值语句将商务舱的座位数减少到原始数量的 90%。两个赋值语句都使用 INT 函数来返回结果的整数部分。

Note: If you choose to run this example, you must copy the data set Capacity from the Sasuser library to the Work library.

注意：如果您选择运行此示例，必须将 Sasuser 库中的数据集 Capacity 复制到 Work 库。

```
proc print data=capacity (obs=4);
run;

data capacity;
modify capacity;
CapEcon = int(CapEcon * .95);
CapBusiness = int(CapBusiness * .90);
run;

proc print data=capacity (obs=4);
run;
```

The following output shows the data before the MODIFY statement.

以下输出显示 MODIFY 语句之前的数据。

| Obs | FlightID | RouteID | Origin | Dest | Cap1st | CapBusiness | CapEcon |
|---|---|---|---|---|---|---|---|
| 1 | IA00100 | 0000001 | RDU | LHR | 14 | 30 | 163 |
| 2 | IA00201 | 0000002 | LHR | RDU | 14 | 30 | 163 |
| 3 | IA00300 | 0000003 | RDU | FRA | 14 | 30 | 163 |
| 4 | IA00400 | 0000004 | FRA | RDU | 14 | 30 | 163 |

The following output shows the data after the MODIFY statement. You can see that the values in CapBusiness and CapEcon have been reduced.

以下输出显示 MODIFY 语句之后的数据。您可以看到 CapBusiness 和 CapEcon 中的值已减少。

| Obs | FlightID | RouteID | Origin | Dest | Cap1st | CapBusiness | CapEcon |
|---|---|---|---|---|---|---|---|
| 1 | IA00100 | 0000001 | RDU | LHR | 14 | 27 | 154 |
| 2 | IA00201 | 0000002 | LHR | RDU | 14 | 27 | 154 |
| 3 | IA00300 | 0000003 | RDU | FRA | 14 | 27 | 154 |
| 4 | IA00400 | 0000004 | FRA | RDU | 14 | 27 | 154 |

## Modifying Observations Using a Transaction Data Set

## 使用事务数据集修改观测值

### Overview

### 概述

You can use a MODIFY statement to update all observations in a data set, but there are times when you only want to update selected observations. You can modify a master SAS data set with values in a transaction data set by using the MODIFY statement with a BY statement to apply updates by matching observations.

您可以使用 MODIFY 语句更新数据集中的所有观测值，但有时您只想更新选定的观测值。您可以使用带有 BY 语句的 MODIFY 语句，通过匹配观测值来应用更新，从而使用事务数据集中的值修改主 SAS 数据集。

General form, MODIFY statement with a BY statement:

带有 BY 语句的 MODIFY 语句的一般形式：

```
DATA SAS-data-set;
   MODIFY SAS-data-set transaction-data-set;
   BY key-variable;
RUN;
```

where
SAS-data-set
is the name of the SAS data set that you want to modify (also called the master data set).
transaction-data-set
is the name of the SAS data set in which the updated values are stored.
key-variable
is the name of the variable whose values will be matched in the master and transaction data sets.

where
SAS-data-set
是您要修改的 SAS 数据集的名称（也称为主数据集）。
transaction-data-set
是存储更新值的 SAS 数据集的名称。
key-variable
是在主数据集和事务数据集中匹配其值的变量的名称。

Note: In the MODIFY statement, you must list the master data set followed by the transaction data set.

注意：在 MODIFY 语句中，必须先列出主数据集，然后列出事务数据集。

The BY statement matches observations from the transaction data set with observations in the master data set. When the MODIFY statement reads an observation from the transaction data set, it uses dynamic WHERE processing (SAS internally generates a WHERE statement) to locate the matching observation in the master data set. The matching observation in the master data set can be replaced, deleted, or appended. By default, the observation is replaced.

BY 语句将事务数据集中的观测值与主数据集中的观测值进行匹配。当 MODIFY 语句从事务数据集读取一个观测值时，它使用动态 WHERE 处理（SAS 内部生成一个 WHERE 语句）来定位主数据集中的匹配观测值。主数据集中的匹配观测值可以被替换、删除或追加。默认情况下，观测值会被替换。

Note: Because the MODIFY statement uses WHERE processing to locate matching observations, neither data set requires sorting. However, having the master data set sorted or indexed and the transaction data set sorted reduces processing overhead, especially for large files.

注意：由于 MODIFY 语句使用 WHERE 处理来定位匹配的观测值，因此两个数据集都不需要排序。但是，如果主数据集已排序或已建立索引，并且事务数据集已排序，则可以减少处理开销，尤其是对于大型文件。

### Example

### 示例

Suppose you have a master data set, Capacity, which has route numbers for an airline. Some of the route numbers have changed, and the changes are stored in a transaction data set, Newrtnum. The master data set is updated by matching values of the variable FlightID.

假设您有一个主数据集 Capacity，其中包含航空公司的航线号。一些航线号已更改，更改存储在事务数据集 Newrtnum 中。主数据集通过匹配变量 FlightID 的值进行更新。

```
proc print data=capacity(obs=5);
run;
data capacity;
modify capacity sasuser.newrtnum;
by flightid;
run;
proc print data=capacity(obs=5);
run;
```

The following PROC PRINT output displays the first five rows of the data set Capacity before updates were applied.

以下 PROC PRINT 输出显示应用更新之前数据集 Capacity 的前五行。

| Obs | FlightID | RouteID | Origin | Dest | Cap1st | CapBusiness | CapEcon |
|---|---|---|---|---|---|---|---|
| 1 | IA00100 | 0000001 | RDU | LHR | 14 | 30 | 163 |
| 2 | IA00201 | 0000002 | LHR | RDU | 14 | 30 | 163 |
| 3 | IA00300 | 0000003 | RDU | FRA | 14 | 30 | 163 |
| 4 | IA00400 | 0000004 | FRA | RDU | 14 | 30 | 163 |
| 6 | IA00500 | 0000005 | RDU | JFK | 16 | . | 251 |

As you can see in this PROC PRINT output, three values of FlightID in Newrtnum have matches in Capacity. For each matching observation, the values for RouteID are updated.

如您在此 PROC PRINT 输出中所见，Newrtnum 中的三个 FlightID 值在 Capacity 中有匹配项。对于每个匹配的观测值，RouteID 的值都会被更新。

