

你想考察打击率与薪水之间的关系。为此，薪水和打击率必须是变量。下面的程序将原始数据读入一个 SAS 数据集，并按球队和球员对数据排序。然后使用 PROC TRANSPOSE 对数据进行转置。

```sas
DATA baseball;
   INFILE 'c:\MyRawData\Transpos.dat';
   INPUT Team $ Player Type $ Entry;
RUN;

PROC SORT DATA = baseball;
   BY Team Player;
RUN;

PROC PRINT DATA = baseball;
   TITLE 'Baseball Data After Sorting and Before Transposing';
RUN;

* Transpose data so salary and batavg are variables;
PROC TRANSPOSE DATA = baseball OUT = flipped;
   BY Team Player;
   ID Type;
   VAR Entry;
RUN;

PROC PRINT DATA = flipped;
   TITLE 'Baseball Data After Transposing';
RUN;
```

在 PROC TRANSPOSE 步骤中，BY 变量是 Team 和 Player。你希望这些变量保留在数据集中，并且它们定义新的观测（你希望每个球队与球员的组合只有一个观测）。ID 变量是 Type，其值（salary 和 batavg）将成为新的变量名。要转置的变量 Entry 在 VAR 语句中指定。注意，它的名称 Entry 现在作为变量 _NAME_ 下的一个值出现。TRANSPOSE 过程会自动生成 _NAME_ 变量，但在本应用中它意义不大，可以删除。结果如下：

### 排序后、转置前的棒球数据

| Obs | Team | Player | Type | Entry |
| :---: | :--- | :---: | :--- | :---: |
| 1 | Garics | 10 | salary | 43000.00 |
| 2 | Garics | 10 | batavg | 0.28 |
| 3 | Garics | 21 | salary | 51000.00 |
| 4 | Garics | 21 | batavg | 0.27 |
| 5 | Peaches | 8 | salary | 38000.00 |
| 6 | Peaches | 8 | batavg | 0.25 |
| 7 | Peaches | 10 | salary | 47500.00 |
| 8 | Peaches | 10 | batavg | 0.30 |

### 转置后的棒球数据

| Obs | Team | Player | _NAME_ | salary | batavg |
| :---: | :--- | :---: | :--- | :---: | :---: |
| 1 | Garics | 10 | Entry | 43000 | 0.281 |
| 2 | Garics | 21 | Entry | 51000 | 0.265 |
| 3 | Peaches | 8 | Entry | 38000 | 0.252 |
| 4 | Peaches | 10 | Entry | 47500 | 0.301 |

### 6.15 使用 SAS 自动变量

除了你在 SAS 数据集中创建的变量之外，SAS 还会创建一些所谓的自动变量。你通常看不到这些变量，因为它们是临时的，不会随数据一起保存。但它们在 DATA 步中可用，你可以像使用自己创建的任何变量一样使用它们。

**_N_ 和 _ERROR_**

在 DATA 步中，_N_ 和 _ERROR_ 变量始终可用。_N_ 表示 SAS 循环执行 DATA 步的次数。这不一定等于观测号，因为一个简单的子集 IF 语句就可能改变观测号与 DATA 步迭代次数之间的关系。如果某个观测存在数据错误，_ERROR_ 变量的值为 1，否则为 0。可能导致数据错误的情况包括无效数据（例如数值字段中出现字符）、转换错误（如除以零）以及函数中的非法参数（包括对零取对数）。

**FIRST._variable_ 和 LAST._variable_**

其他自动变量只在特殊情况下可用。只有在使用 DATA 步中的 BY 语句时，FIRST._variable_ 和 LAST._variable_ 自动变量才可用。当 SAS 处理某个变量新值第一次出现的观测时，FIRST._variable_ 的值为 1，其他观测为 0。对于某个变量值最后一次出现的观测，LAST._variable_ 的值为 1，其他观测为 0。

**示例**

你的家乡正在组织一场绕镇广场的步行活动，为图书馆募集资金。你有以下数据：参赛编号、年龄组和完成时间。（注意每行数据包含不止一个观测。）

```text
54 youth 35.5 21 adult 21.6 6 adult 25.8 13 senior 29.0
38 senior 40.3 19 youth 39.6 3 adult 19.0 25 youth 47.3
11 adult 21.9 8 senior 54.3 41 adult 43.0 32 youth 38.6
```

你想做的第一件事是创建一个表示总名次的新变量并打印结果。下面程序的第一部分读取原始数据，并按完成时间（Time）对数据排序。然后另一个 DATA 步创建新的 Place 变量，并给它赋予 _N_ 的当前值。PRINT 过程生成完成者名单：

```sas
DATA walkers;
   INFILE 'c:\MyRawData\Walk.dat';
   INPUT Entry AgeGroup $ Time @@;
RUN;

PROC SORT DATA = walkers;
   BY Time;
RUN;

* Create a new variable, Place;
DATA ordered;
   SET walkers;
   Place = _N_;
RUN;

PROC PRINT DATA = ordered;
   TITLE 'Results of Walk';
RUN;
```

```sas
PROC SORT DATA = ordered;
   BY AgeGroup Time;
RUN;

* Keep the first observation in each age group;
DATA winners;
   SET ordered;
   BY AgeGroup;
   IF FIRST.AgeGroup = 1;
RUN;

PROC PRINT DATA = winners;
   TITLE 'Winners in Each Age Group';
RUN;
```

该程序的第二部分生成每个年龄类别中成绩最好者的名单。包含新 Place 变量的 ORDERED 数据集按 AgeGroup 和 Time 排序。在 DATA 步中，SET 语句读取 ORDERED 数据集。DATA 步中的 BY 语句生成 FIRST.AgeGroup 和 LAST.AgeGroup 临时变量。子集 IF 语句 IF FIRST.AgeGroup = 1 只保留 BY 组中的第一个观测。由于 winners 数据集按 AgeGroup 和 Time 排序，每个 BY 组中的第一个观测就是该组的优胜者。

下面是两个 PRINT 过程的结果。第一页显示按 Time 排序并包含新变量 Place 之后的数据。注意 _N_ 临时变量不会出现在输出中。第二页显示程序第二部分的结果——每个年龄类别的优胜者及其总名次：

### 步行活动结果

| Obs | Entry | AgeGroup | Time | Place |
|---:|---:|---|---:|---:|
| 1 | 3 | adult | 19.0 | 1 |
| 2 | 21 | adult | 21.6 | 2 |
| 3 | 11 | adult | 21.9 | 3 |
| 4 | 6 | adult | 25.8 | 4 |
| 5 | 13 | senior | 29.0 | 5 |
| 6 | 54 | youth | 35.5 | 6 |
| 7 | 32 | youth | 38.6 | 7 |
| 8 | 19 | youth | 39.6 | 8 |
| 9 | 38 | senior | 40.3 | 9 |
| 10 | 41 | adult | 43.0 | 10 |
| 11 | 25 | youth | 47.3 | 11 |
| 12 | 8 | senior | 54.3 | 12 |

### 各年龄组的优胜者

| Obs | Entry | AgeGroup | Time | Place |
|---:|---:|---|---:|---:|
| 1 | 3 | adult | 19.0 | 1 |
| 2 | 13 | senior | 29.0 | 5 |
| 3 | 54 | youth | 35.5 | 6 |

> 没有人因太老而不能学习——但很多人总是把它一拖再拖，
>
> —— 威廉·奥尼尔

## 第 7 章

# 使用 SAS 宏功能编写灵活的代码

- 7.1 宏概念 210
- 7.2 用宏变量替换文本 212
- 7.3 将宏变量与其他文本连接 214
- 7.4 用宏创建模块化代码 216
- 7.5 为宏添加参数 218
- 7.6 编写带条件逻辑的宏 220
- 7.7 使用 CALL SYMPUT 编写数据驱动的程序 222
- 7.8 调试宏错误 224

### 7.1 宏概念

不久之前，SAS 宏功能还被认为是一个只有经验丰富的 SAS 用户才需要涉及的高级主题。然而随着时间推移，宏变得越来越普遍，如今即使是 SAS 新手也最好对 SAS 宏功能有所了解。幸运的是，基本的宏概念并不难理解。本章介绍 SAS 宏语言最常用的特性。

由于宏的编写和调试比标准 SAS 代码更耗时，对于只运行几次的程序，你通常不会想用宏。但如果使用得当，宏可以让生产程序的开发和维护变得容易得多。它们通过几种方式做到这一点。第一，使用宏，你可以在程序中做一处小改动，并让 SAS 在整个程序中同步反映这一改动。第二，宏允许你编写一次代码，然后反复使用，无论是在同一个程序中还是在不同程序中。你甚至可以把宏存放在一个中心位置——自动调用库（autocall library）——并在程序之间和程序员之间共享。第三，你可以让程序由数据驱动，让 SAS 根据实际数据值决定做什么。

**宏处理器**

当你提交一个标准 SAS 程序时，SAS 会先编译然后立即执行它。但当你编写宏时，会多出一个步骤。在 SAS 能够编译并执行你的程序之前，SAS 必须先把你的宏语句传给宏处理器，由它“解析”你的宏，生成标准 SAS 代码。因为你是在编写一个用来编写程序的程序，这有时被称为元编程（meta-programming）。

![](img/e65992a034df9c29e9ceb3e6fb6cd9a5_226_0.png)

**宏与宏变量**

SAS 宏代码由两个基本部分组成：宏和宏变量。宏变量的名称以 & 符号为前缀，而宏的名称以百分号（%）为前缀。宏变量类似于标准数据变量，但它只有一个值，不属于任何数据集，并且其值始终是字符型。这个值可以是变量名、数字，或任何你想替换到程序中的文本。另一方面，宏是程序中更大的一段，可能包含复杂逻辑，包括完整的 DATA 和 PROC 步，以及 %DO、%END 和 %IF-%THEN/%ELSE 之类的宏语句。

当 SAS 用户谈论“macros（宏）”时，有时指的是宏本身，有时泛指宏处理。宏变量通常就称为*宏变量*。

