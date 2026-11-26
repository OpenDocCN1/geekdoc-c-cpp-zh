

```sas
run;
data work.budget(keep=dept payroll); /* N2 */
set work.temp; /* N3 */
by dept; /* N4 */
if wagecat='S' then Yearly=wagerate*12; /* N5 */
else if wagecat='H' then Yearly=wagerate*2000; /* N6 */
if first.dept then Payroll=0;
payroll+yearly;
if last.dept; /* N7 */
run;
```

- 1. SORT 过程按 Dept 变量对 Cert.Usa 中的数据进行排序。SORT 过程的结果存储在 Work.Temp 中。

- 2. KEEP= 数据集选项将 Dept 和 Payroll 变量保留在输出数据集 Work.Budget 中。

- 3. DATA 步骤中的 BY 语句仅适用于 SET 语句。数据集 Work.Temp 必须按 Department 变量排序，以便 BY 语句设置分组变量。通过指定 Dept 作为变量，您可以识别每个 Dept 组的第一个和最后一个观测值。Dept 组为 ADM10、ADM20、ADM30、CAM10 和 CAM20。

- 4. IF 语句有条件地执行语句。如果 WageCat 的值为 S，则变量 Yearly 包含 WageRate 乘以 12 的值。如果 WageCat 的值为 H，则变量 Yearly 包含 WageRate 乘以 2000 的值。

- 5. 如果该观测值是变量 Dept 的第一个观测值，则将 Payroll 初始化为 0。注意：FIRST.Dept 变量不会写入数据集，也不会出现在输出中。

- 6. 将 Yearly 的值加到 Payroll 的值中。

- 7. 如果该观测值是变量 Dept 中的最后一个，则结束。否则，读取下一个观测值。注意：LAST.Dept 变量不会写入数据集，也不会出现在输出中。

下图说明了 SAS 如何处理 FIRST.Dept 和 LAST.Dept。请注意，随着 Dept 值的变化，FIRST.Dept 和 LAST.Dept 的值也会发生变化。

## Figure 8.1 按 Dept 分组的 BY 组

| 序号 | Dept | 年薪 | 工资汇总 | FIRST.Dept | LAST.Dept |
|---|---|---|---|---|---|
| 1 | ADM10 | 40710.0 | 40710.0 | 1 | 0 |
| 2 | ADM10 | 41040.0 | 81750.0 | 0 | 0 |
| 3 | ADM10 | 82350.0 | 164100.0 | 0 | 0 |
| 4 | ADM10 | 27300.0 | 191400.0 | 0 | 0 |
| 5 | ADM10 | 70929.6 | 262329.6 | 0 | 1 |
| 6 | ADM20 | 54270.0 | 54270.0 | 1 | 0 |
| 7 | ADM20 | 35520.0 | 89790.0 | 0 | 0 |
| 8 | ADM20 | 63120.0 | 152910.0 | 0 | 0 |
| 9 | ADM20 | 18870.0 | 171780.0 | 0 | 1 |
| 10 | ADM30 | 45830.4 | 45830.4 | 1 | 0 |
| 11 | ADM30 | 21759.6 | 67590.0 | 0 | 1 |
| 12 | CAM10 | 82270.8 | 82270.8 | 1 | 0 |
| 13 | CAM10 | 48549.6 | 130820.4 | 0 | 0 |
| 14 | CAM10 | 108885.6 | 239706.0 | 0 | 1 |
| 15 | CAM20 | 53766.0 | 53766.0 | 1 | 1 |

打印新数据集后，您现在可以按部门列出并汇总年度工资。

```sas
proc print data=work.budget noobs;
   sum payroll;
   format payroll dollar12.2;
run;
```

### Output 8.3 Work.Budget 的 PROC PRINT 输出：工资汇总

| 部门 | 工资汇总 |
|---|---|
| ADM10 | $262,329.60 |
| ADM20 | $171,780.00 |
| ADM30 | $67,590.00 |
| CAM10 | $239,706.00 |
| CAM20 | $53,766.00 |
| | **$795,171.60** |

## 示例：使用多个 BY 变量对观测值进行分组

假设您现在想按每位经理的职位类型计算年度工资。在以下示例中，您指定两个 BY 变量，Manager 和 JobType，创建两个组。Manager 组包含三个子组：Coxe、Delgado 和 Overby。JobType 子组包含九个子组：1、3、5、10、20、50、240、420 和 440。在这些子组中，您可以识别每个子组的第一个和最后一个观测值。

```sas
proc sort data=cert.usa out=work.temp2; /* *1*/
by manager jobtype;
run;
data work.budget2 (keep=manager jobtype payroll); /* *2*/
set work.temp2;
by manager jobtype; /* *3*/
if wagecat='S' then Yearly=wagerate*12; /* *4*/
else if wagecat='B' then Yearly=wagerate*2000; /* *5*/
if first.jobtype then payroll=0; /* *6*/
if last.jobtype; /* *7*/
run;
```

- 1 SORT 过程按 Manager 和 JobType 变量对 Cert.Usa 中的数据进行排序。SORT 过程的结果存储在 Work.Temp2 中。

- 2 KEEP= 数据集选项指定 Manager、JobType 和 Payroll 变量，并将变量写入新数据集 Work.Budget。

- 3 DATA 步骤中的 BY 语句仅适用于 SET 语句。数据集 Work.Temp2 必须按 Manager 和 JobType 变量排序，以便 BY 语句设置分组变量。数据集首先按 Manager 变量排序，然后按 JobType 排序。

- 4 IF 语句有条件地执行语句。如果 WageCat 的值为 S，则变量 Yearly 包含 WageRate 乘以 12 的值。如果 WageCat 的值为 H，则变量 Yearly 包含 WageRate 乘以 2000 的值。

- 5 如果该观测值是 JobType 的第一个，则将 Payroll 初始化为 0。

- 6 将 Yearly 的值加到 Payroll 的值中。

- 7 如果该观测值是变量 JobType 中的最后一个，则结束。否则，读取下一个观测值。

下图说明了 SAS 如何处理 FIRST.Manager、FIRST.JobType、LAST.Manager 和 LAST.JobType。请注意，FIRST.Manager 和 LAST.Manager 的值仅在 Manager 值发生变化时才会改变。但是，即使 Manager 值保持不变，FIRST.JobType 和 LAST.JobType 的值也会多次变化。

### Figure 8.2 多个 BY 组变量：Manager 和 JobType

| # | 经理 | 职位类型 | 工资率 | 年薪 | 工资汇总 | FIRST.Manager | LAST.Manager | FIRST.JobType | LAST.JobType |
|---|---|---|---|---|---|---|---|---|---|
| 1 | Coxe | 3 | 3392.50 | 40710.00 | 40710.00 | 1 | 0 | 1 | 1 |
| 2 | Coxe | 50 | 3420.00 | 41040.00 | 41040.00 | 0 | 0 | 1 | 0 |
| 3 | Coxe | 50 | 6662.50 | 82350.00 | 123390.00 | 0 | 0 | 0 | 1 |
| 4 | Coxe | 240 | 13.65 | 27300.00 | 27300.00 | 0 | 0 | 1 | 0 |
| 5 | Coxe | 240 | 4522.50 | 54270.00 | 81570.00 | 0 | 1 | 0 | 1 |
| 6 | Delgado | 240 | 2960.00 | 35520.00 | 35520.00 | 1 | 0 | 1 | 0 |
| 7 | Delgado | 240 | 5260.00 | 63120.00 | 98640.00 | 0 | 0 | 0 | 1 |
| 8 | Delgado | 420 | 1572.50 | 18870.00 | 18870.00 | 0 | 0 | 1 | 0 |
| 9 | Delgado | 420 | 3819.20 | 45830.40 | 64700.40 | 0 | 0 | 0 | 1 |
| 10 | Delgado | 440 | 1813.30 | 21759.60 | 21759.60 | 0 | 1 | 1 | 1 |
| 11 | Overby | 1 | 6855.90 | 82270.80 | 82270.80 | 1 | 0 | 1 | 1 |
| 12 | Overby | 5 | 4045.80 | 48549.60 | 48549.60 | 0 | 0 | 1 | 1 |
| 13 | Overby | 10 | 4480.50 | 53766.00 | 53766.00 | 0 | 0 | 1 | 1 |
| 14 | Overby | 20 | 5910.80 | 70929.60 | 70929.60 | 0 | 0 | 1 | 0 |
| 15 | Overby | 20 | 9073.80 | 108885.60 | 179815.20 | 0 | 1 | 0 | 1 |

您可以按每位经理的职位类型生成年度工资汇总。以下示例仅显示两位经理 Coxe 和 Delgado 的工资汇总。

```sas
proc print data=work.budget2 noobs;
   by manager;
   var jobtype;
   sum payroll;
   where manager in ('Coxe', 'Delgado');
   format payroll dollar12.2;
run;
```

### Figure 8.3 按职位类型和经理汇总的工资

### Manager=Coxe

| 职位类型 | 工资汇总 |
|---|---|
| 3 | $40,710.00 |
| 50 | $123,390.00 |
| 240 | $81,570.00 |
| 经理合计 | $245,670.00 |

### Manager=Delgado

| 职位类型 | 工资汇总 |
|---|---|
| 240 | $96,640.00 |
| 420 | $64,700.40 |
| 440 | $21,759.60 |
| 经理合计 | $185,100.00 |
| | $430,770.00 |

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 使用 SET 语句的 BY 语句时，以下哪项陈述是错误的？
  - a. SET 语句中列出的数据集必须按 BY 变量或变量的值建立索引或排序。
  - b. DATA 步骤会自动为 BY 语句中的每个变量创建两个变量，FIRST. 和 LAST.。
  - c. FIRST. 和 LAST. 分别标识每个 BY 组中的第一个和最后一个观测值。
  - d. FIRST. 和 LAST. 存储在数据集中。

- 2. 如果所有数据集中的观测值出现以下哪种模式，则您的数据不需要任何预处理？
  - a. 升序或降序字符顺序。
  - b. 升序或降序数字顺序。
  - c. 数据必须以某种方式分组。
  - d. 以上全部。

- 3. 在 BY 组处理期间，仅用于 DATA 步骤编程但不添加到数据集的临时变量是哪些？
  - a. FIRST.variable 和 LAST.variable。
  - b. _N_ 和 _ERROR_ 变量。
  - c. a 和 b 都是。
  - d. 以上都不是。

- 4. 以下哪个程序创建如下输出？

| 观测数 | 账户 | 姓名 | 类型 | 交易 |
|---|---|---|---|---|
| 1 | 7821 | MICHELLE STANTON | A | 304.45 |
| 2 | 1086 | KATHERINE MORRY | A | 64.98 |
| 3 | 6201 | MARY WATERS | C | 45.00 |
| 4 | 6621 | WALTER LUND | C | 234.76 |
| 5 | 7821 | ELIZABETH WESTIN | C | 188.23 |
| 6 | 0265 | JEFFREY DONALDSON | C | 78.90 |
| 7 | 1118 | ART CONTUCK | D | 57.69 |
| 8 | 2287 | MICHAEL WINSTONE | D | 145.89 |
| 9 | 0556 | LEE MCDONALD | D | 70.82 |
| 10 | 1010 | MARTIN LYNN | D | 150.55 |

