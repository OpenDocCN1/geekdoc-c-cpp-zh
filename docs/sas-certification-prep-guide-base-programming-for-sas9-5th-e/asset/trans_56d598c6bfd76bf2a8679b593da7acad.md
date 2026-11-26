

### Output 6.10 带有脚注且无标题的 PROC PRINT 输出

| Obs | RestHR | MaxHR | RecHR |
|---|---|---|---|
| 2 | 68 | 171 | 133 |
| 3 | 78 | 177 | 139 |
| 8 | 70 | 167 | 122 |
| 11 | 65 | 181 | 141 |
| 14 | 74 | 152 | 113 |
| 15 | 75 | 158 | 108 |
| 20 | 78 | 189 | 138 |

跑步机测试数据

第一季度入院人数

### Output 6.11 无脚注且无标题的 PROC MEANS 输出

| Variable | N | Mean | Std Dev | Minimum | Maximum |
|---|---|---|---|---|---|
| RestHR | 7 | 72.5714286 | 5.0284903 | 65.0000000 | 78.0000000 |
| MaxHR | 7 | 170.7142857 | 12.9449383 | 152.0000000 | 189.0000000 |

## 分配描述性标签

### 临时为变量分配标签

要通过为列添加标签来增强 PROC PRINT：

- 使用 LABEL 语句为变量分配描述性标签。
- 在 PROC PRINT 语句中使用 LABEL 选项以指定显示标签。

语法，LABEL 语句：

```
LABEL variable1='label1'
variable2='label2'
... ;
```

标签长度可达 256 个字符。将标签用引号括起来。

提示：LABEL 语句仅适用于其出现的 PROC 步骤。

### 示例：在 PROC PRINT 语句中使用 LABEL 选项

在以下 PROC PRINT 步骤中，变量名 WalkJogRun 将以标签 Walk/Jog/Run 显示。请注意，LABEL 选项位于 PROC PRINT 语句中。

```
proc print data=cert.therapy label;
   label walkjogrun='Walk/Jog/Run';
run;
```

### Output 6.12 带有 LABEL 选项的 PROC PRINT 输出（部分输出）

| Obs | Date | AerClass | Walk/Jog/Run | Swim |
|---|---|---|---|---|
| 1 | JAN2012 | 56 | 78 | 14 |
| 2 | FEB2012 | 32 | 109 | 19 |
| ... more observations. ... | | | | |
| 20 | AUG2013 | 63 | 65 | 53 |
| 21 | SEP2013 | 60 | 49 | 68 |
| 22 | OCT2013 | 78 | 70 | 41 |
| 23 | NOV2013 | 82 | 44 | 58 |
| 24 | DEC2013 | 93 | 57 | 47 |

如果在 PROC PRINT 语句中省略 LABEL 选项，PROC PRINT 将使用列标题的名称 walkjogrun，即使您为变量指定了值。

### 示例：使用多个 LABEL 语句

以下示例说明了多个 LABEL 语句的用法。

```
proc print data=cert.admit label;    /*1*/
   var age height;
   label age='Age of Patient';       /*2*/
   label height='Height in Inches';  /*3*/
run;
```

- 1. 将 LABEL 选项与 PROC PRINT 语句一起使用。如果在 PROC PRINT 语句中省略 LABEL 选项，PROC PRINT 将使用变量名。
- 2. 您可以在单独的 LABEL 语句中分配标签。在此示例中，将变量 Age 标记为 Age of Patients。
- 3. 这是本示例中的第二个 LABEL 语句。将变量 Height 标记为 Height in Inches。

### Output 6.13 带有多个 LABEL 语句的 PROC PRINT 输出（部分输出）

| Obs | Age of Patient | Height in Inches |
|---|---|---|
| 1 | 27 | 72 |
| 2 | 34 | 66 |
| ... more observations... | | |
| 17 | 43 | 65 |
| 18 | 25 | 75 |
| 19 | 22 | 63 |
| 20 | 41 | 67 |
| 21 | 54 | 71 |

### 示例：使用单个 LABEL 语句分配多个标签

您也可以使用单个 LABEL 语句分配多个标签。

```
proc print data=cert.admit label;        /* 41 */
   var actlevel height weight;
   label actlevel='Activity Level',      /* 42 */
         height='Height in Inches',
         weight='Weight in Pounds';
run;
```

- 1. 将 LABEL 选项与 PROC PRINT 语句一起使用。
- 2. 单个 LABEL 语句为三个不同的变量分配三个标签。请注意，在准备关闭 LABEL 语句之前，标签末尾不需要分号。在此示例中，分号位于 Weight 标签的末尾。

### Output 6.14 带有单个 LABEL 语句的 PROC PRINT 输出（部分输出）

| Obs | Activity Level | Height in Inches | Weight in Pounds |
|---|---|---|---|
| 1 | HIGH | 72 | 168 |
| 2 | HIGH | 66 | 152 |
| ... more observations... | | | |
| 17 | MOD | 65 | 123 |
| 18 | HIGH | 75 | 188 |
| 19 | LOW | 63 | 139 |
| 20 | HIGH | 67 | 141 |
| 21 | MOD | 71 | 183 |

## 使用永久分配的标签

当在 PROC 步骤中使用 LABEL 语句时，标签仅适用于该步骤的输出。

但是，在 PROC 步骤中，您也可以使用永久分配的标签。永久标签可以在 DATA 步骤中分配。这些标签与数据集一起保存，并可供引用该数据集的过程重复使用。

例如，以下 DATA 步骤创建数据集 Cert.Paris 并为变量 Date 定义标签。因为 LABEL 语句位于 DATA 步骤内部，所以标签被写入 Cert.Paris 数据集，并可供后续的 PRINT 过程使用。

```
data cert.paris;
   set cert.laguerdia;
   where dest='PAR' and (boarded=155 or boarded=146);
   label date='Departure Date';
run;

proc print data=cert.paris label;
   var date dest boarded;
run;
```

### Output 6.15 使用永久标签

| Obs | Departure Date | Dest | Boarded |
|---|---|---|---|
| 1 | 04MAR2012 | PAR | 146 |
| 2 | 07MAR2012 | PAR | 155 |
| 3 | 04MAR2012 | PAR | 146 |
| 4 | 07MAR2012 | PAR | 155 |

请注意，PROC PRINT 语句仍然需要 LABEL 选项才能显示永久标签。其他 SAS 过程无需其他语句或选项即可显示永久分配的标签。

有关永久分配标签的更多信息，请参见第 9 章“创建和管理变量”，第 141 页。

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

1. 以下哪个 PROC PRINT 步骤创建了下面的输出？

| Date | On | Changed | Flight |
|---|---|---|---|
| 04MAR12 | 232 | 18 | 219 |
| 05MAR12 | 160 | 4 | 219 |
| 06MAR12 | 163 | 14 | 219 |
| 07MAR12 | 241 | 9 | 219 |
| 08MAR12 | 183 | 11 | 219 |
| 09MAR12 | 211 | 18 | 219 |
| 10MAR12 | 167 | 7 | 219 |

- a. 
   ```
   proc print data=cert.laguerdia noobs;
   var on changed flight;
   where on>=160;
   run;
   ```
- b. 
   ```
   proc print data=cert.laguerdia;
   var date on changed flight;
   where changed=3;
   run;
   ```
- c. 
   ```
   proc print data=cert.laguerdia label;
   id date;
   var boarded transferred flight;
   label boarded='On' transferred='Changed';
   where flight='219';
   run;
   ```
- d. 
   ```
   proc print cert.laguerdia noobs;
   id date;
   var date on changed flight;
   where flight='219';
   run;
   ```

2. 如果标签未与数据集一起存储，以下哪个 PROC PRINT 步骤是正确的？

- a. 
   ```
   proc print data=cert.totals label;
   label region='Region 8 Yearly Totals';
   run;
   ```
- b. 
   ```
   proc print data=cert.totals;
   label region='Region 8 Yearly Totals';
   run;
   ```
- c. 
   ```
   proc print data cert.totals label noobs;
   run;
   ```
- d. 
   ```
   proc print cert.totals label;
   run;
   ```

3. 以下哪个语句从数据集中仅选择变量 Style 的值为 RANCH、SPLIT 或 TWOSTORY 的观测值？

- a. where style='RANCH' or 'SPLIT' or 'TWOSTORY';
- b. where style in 'RANCH' or 'SPLIT' or 'TWOSTORY';
- c. where style in (RANCH, SPLIT, TWOSTORY);
- d. where style in ('RANCH', 'SPLIT', 'TWOSTORY');

4. 如果要对数据进行排序并创建名为 Calc 的临时数据集来存储排序后的数据，应提交以下哪个步骤？

- a. 
   ```
   proc sort data=work.calc out=finance.dividend;
   run;
   ```
- b. 
   ```
   proc sort dividend out=calc;
   by account;
   run;
   ```
- c. 
   ```
   proc sort data=finance.dividend out=work.calc;
   by account;
   run;
   ```
- d. 
   ```
   proc sort from finance.dividend to calc;
   by account;
   run;
   ```

5. 可以在 PROC PRINT 步骤中使用以下哪个语句来创建此输出？

| Month | Instructors | AerClass | WalkJogRun | Swim |
|---|---|---|---|---|
| 1 | 1 | 37 | 91 | 83 |
| 2 | 2 | 41 | 102 | 27 |
| 3 | 1 | 52 | 98 | 19 |
| 4 | 1 | 61 | 118 | 22 |
| 5 | 3 | 49 | 88 | 29 |
| 6 | 2 | 24 | 101 | 54 |
| 7 | 1 | 45 | 91 | 69 |
| 8 | 2 | 63 | 65 | 53 |
| 9 | 1 | 60 | 49 | 68 |
| 10 | 1 | 78 | 70 | 41 |
| 11 | 3 | 82 | 44 | 58 |
| 12 | 2 | 93 | 57 | 47 |
| | 20 | 685 | 974 | 570 |

- a. var month instructors aerclass walkjogrun swim;
   sum instructors aerclass walkjogrun swim;
- b. var instructors aerclass walkjogrun swim;
   sum instructors aerclass walkjogrun swim;
- c. var month instructors aerclass;
   sum instructors aerclass walkjogrun swim;
- d. 以上全部

6. 如果提交以下程序，会发生什么情况？

```
proc sort data=cert.diabetes;
run;
proc print data=cert.diabetes;
   var age height weight pulse;
   where sex='F';
run;
```

- a. PROC PRINT 步骤运行成功，按排序顺序打印观测值。
- b. PROC SORT 步骤会永久排序输入数据集。
- c. PROC SORT 步骤生成错误并停止处理，但 PROC PRINT 步骤运行成功，按原始（未排序）顺序打印观测值。
- d. PROC SORT 步骤运行成功，但 PROC PRINT 步骤生成错误并停止处理。

7. 如果提交以下程序，它会创建哪个输出？

```
proc sort data=cert.loans out=work.loans;
   by months amount;
run;
```

