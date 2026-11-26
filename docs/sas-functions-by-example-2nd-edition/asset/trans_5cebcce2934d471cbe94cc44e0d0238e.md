
### 说明

由于 GAMMA 函数不仅限于整数，该程序计算从 1 到 5、增量为 .05 的 GAMMA 函数值。GPLOT 过程用于显示此图。

![](img/19a00b98cdaf1315f5049f842ec24c13_308_0.png)

## 其他函数

### 函数：IFN

**用途：** 根据逻辑表达式为真、假或缺失来选择一个数值。（有关处理字符数据的相应函数 IFC 的说明，请参见第 1 章“字符函数”。）

**语法：** **IFN** (*逻辑表达式*, *如果为真*, *如果为假*, *<如果缺失>*)

*逻辑表达式* 是一个数值常量、值或表达式。请记住，任何不为零或非缺失的 SAS 数值都被视为真。

### 示例

对于这些示例，X=100，Y = .（缺失）。

| 函数 | 返回值 |
|---|---|
| IFN(X gt 90,5,6) | 5 |
| IFN(X lt 90,5,6) | 6 |
| IFN(Y,1,2,3) | 3 |

### 程序 8.9：演示 IFN 函数

```
***Primary function: IFN;
***Other function: MISSING;
data bonus;
   input Name : $10. Sales;
   if not missing(Sales) then Bonus = ifn(Sales > 5000, 200, 100);
   datalines;
   Ron 6000
   John 4000
   Fred .
   ;
   title "Listing of data set BONUS";
   proc print data=bonus noobs;
run;
```

### 说明

当 SALES 的值大于 5,000（使表达式为真）时，BONUS 设置为 200。对于小于 5,000 的非缺失 SALES 值，BONUS 等于 100。如果不测试 SALES 的缺失值，则对于缺失的 SALES 值，IFN 函数将返回 100 的 BONUS 金额，因为该表达式将被评估为假。IFN 函数中的最后一个（可选）参数仅在逻辑表达式的值为缺失时被选中。

### 函数：COALESCE

**用途：** 在数值参数列表中选择第一个非缺失值。此函数类似于接受字符参数的 COALESCEC 函数。

**语法：** `COALESCE (<of> Num-1 <,Num-2, ...>)`

_数值 1_ , _数值 n_ 是数值或表达式。COALESCE 函数返回第一个非缺失参数的值。如果所有参数都有缺失值，则该函数返回缺失值。如果您使用 Var1–Varn 形式的变量列表，则需要在列表前加上单词 "of"。

### 示例

对于这些示例，X=100，Y = .（缺失），Z = 300
Ques1 = .，Ques2 = 5，Ques3 = 8

| 函数 | 返回值 |
|---|---|
| COALESCE(X,Y,Z) | 100 |
| COALESCE(Y,Z,X) | 300 |
| COALESCE(of Ques1-Ques3) | 5 |

### 程序 8.10：演示 COALESCE 函数

```
***Primary Function: COALESCE
data weigh_in;
   input Name $ Time1-Time3;
   Weight = coalesce(of Time1-Time3);
   datalines;
John 180 . .
Fred . 250
Gary . . 350
Peter 200 . .
;
title "Listing of data set WEIGH_IN";
proc print data=weigh_in noobs;
run;
```

### 说明

在此示例中，每个受试者在时间 1、时间 2 或时间 3 称重。与其使用逻辑表达式来测试每个值以找到第一个非缺失值，不如使用 COALESCE 函数，这是一个更优雅的解决方案。以下是列表：

```
Listing of data set WEIGH_IN

Name       Time1   Time2   Time3   Weight
John       180     .       .       180
Fred       .       250     .       250
Peter      200     .       .       200
```

## 第 9 章

### 随机数函数

- 简介 287
- 生成均匀随机数的函数 290
  - RANUNI 290
  - CALL RANUNI 302
- 生成正态分布数的函数 303
  - RANNOR 303
  - CALL RANNOR 308
- 从多种概率分布生成随机数的函数 310
  - RAND 310

### 简介

本章重点介绍随机数函数——即根据特定分布生成伪随机值的函数。（由于计算机无法生成真正的随机数，因此伪随机数一词是对任何计算机生成的数字序列在技术上正确的描述。但是，在本章中，我们将直接称这些数字为随机数。）

在此处描述的众多较旧的随机数函数中，只有两个，以及新的（SAS 9）RAND 函数，RAND 函数可以生成遵循许多广为人知的概率分布（如均匀分布、正态分布、二项分布和泊松分布）的随机数。随着 RAND 函数的引入，大多数较旧的随机数函数已不再需要。RAND 函数也被认为优于较旧的函数，因为它生成具有长周期（序列重复的位置）和良好统计特性的随机数。如果您想阅读这些较旧函数的说明，请参见知识库中的产品文档，网址为 http://support.sas.com/documentation。

注意：本书中参数的措辞可能与产品文档中参数的措辞不同。

虽然大多数程序侧重于统计应用程序，但无论您是统计学家还是非统计学家，都可能发现随机抽取 SAS 数据集的子集或随机生成测试数据集很有用。

### 关于随机数种子的说明

理解 SAS 如何使用随机数函数和 CALL 例程生成一系列随机数非常重要。这里存在一些重要差异。

所有随机数函数共享一组通用的种子。随机数函数可以使用您提供的种子（在这种情况下，每次运行相同的 DATA 步骤时，您都会得到相同的随机数系列），或者使用 0（或任何负值种子），在这种情况下，第一个种子是使用计算机时钟生成的。无论您为 DATA 步骤中随后使用的任何随机函数指定什么种子，在随机数函数中，只有第一个种子才重要。

如果您选择使用随机数 CALL 例程之一，您可以随时选择新的种子值。此外，您可以为程序中的多个随机数生成器分别设置种子流。

为了澄清种子值如何影响一系列随机数，请查看以下两个程序：

### 程序 9.1：演示随机函数和 CALL 例程之间的差异（函数示例）

```
****Primary function: RANUNI;
data ran_function;
   do n = 1 to 3;
      x = ranuni(1234);
      y = ranuni(0);
      output;
   end;
run;

title "Listing of data set RAN_FUNCTION - First run";
proc print data=ran_function noobs;
run;
```

```
title "Listing of data set RAN_FUNCTION - Second run";
proc print data=ran_function noobs;
run;
```

### 说明

此程序演示种子值如何影响随机数函数的结果。请注意，在以下列表中，当此程序运行两次时，X 和 Y 都会得到相同的随机数系列，即使您为 Y 的种子使用了值 0。

```
Listing of data set RAN_FUNCTION - First run

n   x   y
1   0.24381   0.089475
2   0.38319   0.097928
3   0.25758   0.088250

Listing of data set RAN_FUNCTION - Second run

n   x   y
1   0.24381   0.089475
2   0.38319   0.097928
3   0.25758   0.088250
```

### 程序 9.2：演示随机函数和 CALL 例程之间的差异（CALL 例程示例）

```
data ran_call;
   Seed1 = 1234;
   Seed2 = 0;
   do n = 1 to 3;
      call ranuni(Seed1,x);
      call ranuni(Seed2,y);
      output;
   end;
run;
```

```
title "Listing of data set RAN_CALL - First run";
proc print data=ran_call noobs;
run;
```

```
title "Listing of Data Set RAN_CALL - Second Run";
proc print data=ran_call noobs;
run;
```

### 说明

请注意，在此示例中，Y 的随机数系列每次运行程序时都不同。这演示了使用随机数 CALL 例程而不是随机数函数的一个优势：您可以完全控制种子值。如果您仔细查看以下列表中 X 的值，您会注意到，前三个观测值中的三个 X 值对应于程序 9.1 中生成的前三个随机数（观测值 1 中的 X；观测值 1 中的 Y；观测值 2 中的 X）。

```
Listing of data set RAN_CALL - First run

Seed1      Seed2      n    x        y

523580480  911504187  1    0.24381  0.42445
192146343  1784774646 2    0.08948  0.83110
822902235  166306989  3    0.38319  0.07744

Listing of Data Set RAN_CALL - Second Run

Seed1      Seed2      n    x        y

523580480  911504187  1    0.24381  0.42445
192146343  1784774646 2    0.08948  0.83110
822902235  166306989  3    0.38319  0.07744
```

### 生成均匀随机数的函数

### 函数：RANUNI

**用途：** 生成一个随机数，其中每个值的可能性均等。该函数生成 0 到 1 之间的均匀随机数（请注意，值 0 和 1 永远不会出现）。通过适当的缩放，您可以生成所选范围内的任何随机数。

**注意：** UNIFORM 是此函数的另一个名称。

**语法：** RANUNI ( 种子 )

种子是小于 2,147,483,647 (2^31 - 1) 的数字。每个随机数函数都需要以一个种子开始，该种子用于生成第一个随机数，并在下次执行函数时生成一个新种子。如果种子小于或等于 0，您将获得不同的系列
