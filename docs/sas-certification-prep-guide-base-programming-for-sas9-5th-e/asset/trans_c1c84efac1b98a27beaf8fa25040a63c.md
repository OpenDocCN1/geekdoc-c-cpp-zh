

被后续观测中同名变量的值覆盖。SAS 将合并后的观测写入新数据集，并在所有数据集的 BY 值发生变化之前保留 PDV 中的值。

```
data work.claims;
merge cert.clients
cert.amounts;
by name;
run;
```

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_181_0.png)

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |

- 如果 BY 值不匹配，SAS 会确定哪个 BY 值排在前面，并将包含该值的观测读入 PDV。然后将 PDV 的内容写入。

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 15OCT16 | 43 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |

- 当所有输入数据集中的 BY 值发生变化时，PDV 将初始化为缺失值。

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| | . | | |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |

DATA 步骤合并将继续处理每个数据集中的每个观测，直到处理完所有数据集中的所有观测。

## 处理未匹配观测和缺失值

默认情况下，所有读入 PDV 的观测（包括包含缺失数据且没有匹配 BY 值的观测）都会写入输出数据集。如果指定子集 IF 语句来选择观测，则只有满足 IF 条件的观测才会写入。

- 如果观测中某个变量包含缺失值，则输出数据集中的该观测也包含缺失值。BY 变量包含缺失值的观测会出现在输出数据集的顶部，因为缺失值在升序排序中排在最前面。

```
data work.claims;
merge cert.clients
cert.amounts;
by name;
run;
```

![](img/c0b5a0209cdbdb15fcaee0a79962dd9c_183_0.png)

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| MASTERS, T. | 33351 | . | 27 |

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |
| DAVIS, R. | 22298 | 04OCT16 | 16 |
| MASTERS, T. | 33351 | 13OCT16 | 18 |
| MASTERS, T. | 33351 | . | 27 |

- 如果输入数据集没有匹配的 BY 值，则输出数据集中的观测包含该输入数据集特有变量的缺失值。

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

程序数据向量

| Name | EmpID | Date | Amt |
|---|---|---|---|
| THOMAS, A. | | 21OCT16 | 15 |

Work.Claims

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |
| DAVIS, R. | 22298 | 04OCT16 | 16 |
| MASTERS, T. | 33351 | 13OCT16 | 18 |
| MASTERS, T. | 33351 | . | 27 |
| THOMAS, A. | . | 21OCT16 | 15 |

- Cert.Clients 中的最后一个观测将添加到 Cert.Amounts 中的最后一个观测之后。

| Name | EmpID |
|---|---|
| ANKERTON, L. | 11123 |
| DAVIS, R. | 22298 |
| MASTERS, T. | 33351 |
| WOLMER, B. | 44483 |

| Name | Date | Amt |
|---|---|---|
| ANKERTON, L. | 08OCT16 | 92 |
| ANKERTON, L. | 15OCT16 | 43 |
| DAVIS, R. | 04OCT16 | 16 |
| MASTERS, T. | 13OCT16 | 18 |
| MASTERS, T. | . | 27 |
| THOMAS, A. | 21OCT16 | 15 |

程序数据向量

| Name | EmpID | Date | Amt |
|---|---|---|---|
| WOLMER, B. | 44483 | . | . |

Work.Claims

| Name | EmpID | Date | Amt |
|---|---|---|---|
| ANKERTON, L. | 11123 | 08OCT16 | 92 |
| ANKERTON, L. | 11123 | 15OCT16 | 43 |
| DAVIS, R. | 22298 | 04OCT16 | 16 |
| MASTERS, T. | 33351 | 13OCT16 | 18 |
| MASTERS, T. | 33351 | . | 27 |
| THOMAS, A. | . | 21OCT16 | 15 |
| WOLMER, B. | 44483 | . | . |

PROC PRINT 输出如下所示。在 PRINT 过程中对日期变量使用 FORMAT 语句。要了解如何应用格式，请参见第 12 章“SAS 格式和输入格式”，第 211 页。

```
proc print data=work.claims noobs;
format date date9.;
run;
```

## 图 10.12 合并数据的 PROC PRINT 输出

| Obs | Name | EmpID | Date | Amount |
|---|---|---|---|---|
| 1 | ANKERTON, L. | 11123 | 08OCT2016 | 92 |
| 2 | ANKERTON, L. | 11123 | 15OCT2016 | 43 |
| 3 | DAVIS, R. | 22298 | 04OCT2016 | 16 |
| 4 | MASTERS, T. | 33351 | 13OCT2016 | 18 |
| 5 | MASTERS, T. | 33351 | . | 27 |
| 6 | THOMAS, A. | . | 21OCT2016 | 15 |
| 7 | WOLMER, B. | 44483 | . | . |

## 重命名变量

### 重命名变量的基础知识

DATA 步骤匹配合并会用后续数据集中同名变量的值，覆盖变量首次出现的第一个数据集中同名变量的值。

考虑包含变量 Date（出生日期）的 Cert.Demog 和也包含 Date（2009 年门诊就诊日期）的 Cert.Visit。下面的 DATA 步骤会用门诊就诊日期覆盖出生日期。

```
data work.merged;
   merge cert.demog cert.visit;
   by id;
run;
proc print data=work.merged;
run;
```

以下输出显示了在 Work.Merged 数据集中覆盖变量值的效果。在大多数观测中，日期现在是门诊就诊日期。在第 11 个观测中，日期仍然是出生日期，因为 Cert.Visit 不包含匹配的 ID 值且未对该观测做出贡献。

## 图 10.13 重命名变量

| Obs | ID | Age | Sex | Date | Visit | SysBP | DiasBP | Weight |
|---|---|---|---|---|---|---|---|---|
| 1 | A001 | 23 | M | 11/05/09 | 1 | 140 | 85 | 195 |
| 2 | A001 | 38 | M | 10/13/09 | 2 | 138 | 90 | 198 |
| 3 | A001 | 35 | M | 07/04/09 | 3 | 145 | 95 | 200 |
| 4 | A002 | 22 | M | 04/14/09 | 1 | 121 | 75 | 168 |
| 5 | A003 | 38 | F | 08/12/09 | 1 | 118 | 68 | 125 |
| 6 | A003 | 41 | F | 08/21/09 | 2 | 112 | 65 | 123 |
| 7 | A004 | 26 | | 03/30/09 | 1 | 143 | 86 | 204 |
| 8 | A005 | 33 | F | 02/27/09 | 1 | 136 | 76 | 174 |
| 9 | A005 | 31 | F | 07/11/09 | 2 | 112 | 65 | 175 |
| 10 | A005 | 29 | F | 04/16/09 | 3 | 134 | 78 | 176 |
| 11 | A007 | 39 | M | 11/11/66 | . | . | . | . |
| 12 | A008 | 26 | | 05/22/09 | 1 | 126 | 80 | 182 |

### RENAME 语句语法

为防止覆盖，可以在 MERGE 语句中使用 RENAME= 数据集选项来重命名变量。

```
Syntax, RENAME= data set option:
(RENAME=(old-variable-name=new-variable-name))
```

- RENAME= 选项（带括号）跟在包含一个或多个要重命名变量的每个数据集名称之后
- old-variable-name 指定要重命名的变量。
- new-variable-name 指定变量的新名称。

提示：使用 RENAME= 可以在 SET 语句中或在 DATA 语句中指定的输出数据集中重命名变量。

### 示例：重命名变量

在以下示例中，RENAME= 选项将 Cert.Demog 中的变量 Date 重命名为 BirthDate，并将 Cert.Visit 中的变量 Date 重命名为 VisitDate。

```
data work.merged;
   merge cert.demog (rename=(date=BirthDate))
        cert.visit (rename=(date=VisitDate));
   by id;
run;
proc print data=work.merged;
run;
```

以下输出显示了 RENAME= 选项的效果。

