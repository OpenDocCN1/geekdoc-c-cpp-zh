

## 输出 7.2 FREQ 过程输出

| 性别 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| F | 10 | 66.67 | 10 | 66.67 |
| G | 2 | 13.33 | 12 | 80.00 |
| M | 3 | 20.00 | 15 | 100.00 |

| 年龄 | 频数 | 百分比 | 累计频数 | 累计百分比 |
|---|---|---|---|---|
| 16 | 1 | 6.67 | 1 | 6.67 |
| 18 | 1 | 6.67 | 2 | 13.33 |
| 39 | 2 | 13.33 | 4 | 26.67 |
| 40 | 1 | 6.67 | 5 | 33.33 |
| 42 | 1 | 6.67 | 6 | 40.00 |
| 48 | 1 | 6.67 | 7 | 46.67 |
| 56 | 1 | 6.67 | 8 | 53.33 |
| 57 | 1 | 6.67 | 9 | 60.00 |
| 59 | 1 | 6.67 | 10 | 66.67 |
| 60 | 1 | 6.67 | 11 | 73.33 |
| 63 | 1 | 6.67 | 12 | 80.00 |
| 64 | 1 | 6.67 | 13 | 86.67 |
| 116 | 1 | 6.67 | 14 | 93.33 |
| 202 | 1 | 6.67 | 15 | 100.00 |

MEANS 过程也可用于验证数据，因为它生成显示描述性统计量的汇总报告。例如，PROC MEANS 可以显示特定变量的值是否在预期范围内。

### MEANS 过程语法：

```
PROC MEANS DATA=SAS-data-set <statistics>;
VAR variable(s);
RUN;
```

- 可在 PROC MEANS 语句中以选项形式指定要显示的统计量。
- VAR 语句指定分析变量及其在结果中的顺序。

使用与前面示例相同的数据集，您可以提交 PROC MEANS 以确定所有测试对象的年龄是否在合理范围内。请注意，VAR 语句指定了该特定变量（Age），以获取数据值的统计信息或范围。

```
proc means data=cert.pats;
var Age;
run;
```

## 输出 7.3 MEANS 过程输出

| 观测数 | 均值 | 标准差 | 最小值 | 最大值 |
|---|---|---|---|---|
| 15 | 61.2666667 | 45.3375698 | 16.0000000 | 202.0000000 |

## 使用赋值语句清理无效数据

在识别到无效数据时，可以使用赋值语句或条件子句以编程方式清理无效数据。

例如，如果输入数据包含某个字段，而该字段包含无效值，则可以使用赋值语句清理数据。为避免覆盖原始数据集，可以使用 DATA 语句创建新数据集。新数据集包含原始数据集中的所有数据，以及无效数据的正确值。

以下示例假设输入数据中 Gender 具有无效值 'G'。此错误可能是数据录入错误造成的。如果 'G' 实际上应为 'M'，则可以使用赋值语句配合 IF-THEN 语句来纠正 Gender 的无效数据：

```
data work.pats_clean;
   set cert.pats;
   gender=upcase(Gender);
   if Gender='G' then Gender='M';
run;
proc print data=work.pats_clean;
run;
```

请注意，有两个观测值的 Age 包含无效值。这些值超过了最大值 100。可以通过指定变量 ID 来唯一标识每个观测值。在检查每个观测值中的出生日期并确定 Age 的正确值后，可以通过插入 IF-THEN-ELSE 语句来更改数据：

```
data work.clean_data;
   set cert.pats;
   gender=upcase(Gender);
   if Gender='G' then Gender='M';
   if id=1147 then age=65;
   else if id=5277 then age=75;
run;
proc print data=work.clean_data;
run;
```

## 输出 7.4 Work.Clean_Data 数据集的 PROC PRINT 输出

| 观测数 | ID | 性别 | 年龄 |
|---|---|---|---|
| 1 | 1129 | F | 48 |
| 2 | 1147 | M | 65 |
| 3 | 1387 | F | 57 |
| 4 | 2304 | F | 16 |
| 5 | 2486 | F | 63 |
| 6 | 4759 | F | 60 |
| 7 | 5277 | F | 75 |
| 8 | 5438 | F | 42 |
| 9 | 6745 | M | 18 |
| 10 | 6488 | F | 59 |
| 11 | 8045 | M | 40 |
| 12 | 8125 | M | 39 |
| 13 | 9012 | F | 39 |
| 14 | 9125 | F | 56 |
| 15 | 9968 | M | 64 |

确保输出数据集包含有效数据的另一种方法是，以编程方式识别无效数据，并从输出数据集中删除关联的观测值：

```
data work.clean_data;
   set cert.pats;
   gender=upcase(Gender);
   if Gender='G' then Gender='M';
   if Age>=110 then delete;
   run;
proc print data=work.clean_data;
run;
```

## 输出 7.5 删除观测值后的 Work.Clean_Data 数据集的 PROC PRINT 输出

| 观测数 | ID | 性别 | 年龄 |
|---|---|---|---|
| 1 | 1129 | F | 48 |
| 2 | 1387 | F | 57 |
| 3 | 2304 | F | 16 |
| 4 | 2486 | F | 63 |
| 5 | 4759 | F | 60 |
| 6 | 5438 | F | 42 |
| 7 | 6745 | M | 18 |
| 8 | 6488 | F | 59 |
| 9 | 8045 | M | 40 |
| 10 | 8125 | M | 39 |
| 11 | 9012 | F | 39 |
| 12 | 9125 | F | 56 |
| 13 | 9968 | M | 64 |

## 测试您的程序

## 限制观测值

请记住，可以在 SET 语句中使用 OBS= 选项，以限制 DATA 步骤执行期间读取或创建的观测值数量。

```
data work.limitobs;
   set cert.invent (obs=10);
   total=instock+backorder;
run;
```

处理时，此 DATA 步骤会创建带有变量但仅包含 10 个观测值的 Work.LimitObs 数据集。

## 示例：在 SAS 日志中查看执行过程

您可以在 SAS 日志中查看执行过程。使用 PUTLOG 语句在 SAS 日志中打印 PDV。这样，您可以在控制从一条记录转到下一条记录时查看执行过程。您还可以将 PUTLOG 语句放在 FORMAT 语句之前，以查看变量是如何被填充的。

```
data work.update;
   set cert.invent;
   putlog 'PDV After SET Statement';
   putlog _all_;
   Total=instock+backorder;
   SalePrice=(CostPerUnit*0.65)+CostPerUnit;
   format CostPerUnit SalePrice dollar 6.2;
run;
```

## 日志 7.2 SAS 日志

```
PDV After SET Statement
Item=Bird Feeder IDNum=LG088 InStock=3 BackOrd=20
CostPerUnit=$5.00 Totals= . SalePrices= . _ERROR_=0 _N_=1

PDV After SET Statement
Item=6 Glass Mugs IDNum=SB082 InStock=6 BackOrd=12
CostPerUnit=$1.50 Totals= . SalePrices= . _ERROR_=0 _N_=2

PDV After SET Statement
Item=Glass Tray IDNum=BQ049 InStock=12 BackOrd=6
CostPerUnit=$2.50 Totals= . SalePrices= . _ERROR_=0 _N_=3

PDV After SET Statement
Item=Padded Mugs IDNum=MN256 InStock=15 BackOrd=6
CostPerUnit=$20.00 Totals= . SalePrices= . _ERROR_=0 _N_=4

PDV After SET Statement
Item=Jewelry Box IDNum=AJ498 InStock=23 BackOrd=0
CostPerUnit=$6.50 Totals= . SalePrices= . _ERROR_=0 _N_=5

PDV After SET Statement
Item=Red Apron IDNum=AQ072 InStock=9 BackOrd=12
CostPerUnit=$1.00 Totals= . SalePrices= . _ERROR_=0 _N_=6

PDV After SET Statement
Item=Crystal Vase IDNum=AQ672 InStock=27 BackOrd=0
CostPerUnit=$7.00 Totals= . SalePrices= . _ERROR_=0 _N_=7

PDV After SET Statement
Item=Picnic Basket IDNum=LG930 InStock=21 BackOrd=0
CostPerUnit=$3.50 Totals= . SalePrices= . _ERROR_=0 _N_=8

PDV After SET Statement
Item=Brass Clock IDNum=AN910 InStock=2 BackOrd=10
CostPerUnit=$11.50 Totals= . SalePrices= . _ERROR_=0 _N_=9
```

## 章节测验

为每个问题选择最佳答案。使用附录中的答案键检查您的答案。

- 1. 以下哪项在编译阶段不会写入输出？
- a. 数据集描述符
- b. 第一个观测值
- c. 程序数据向量
- d. _N_ 和 _ERROR_ 自动变量

- 2. 在编译阶段，SAS 会扫描 DATA 步骤中的每条语句，查找语法错误。以下哪项不被视为语法错误？
- a. 值和格式不正确
- b. 无效的选项或变量名
- c. 缺失或无效的标点符号
- d. 缺失或拼写错误的关键字

- 3. 除非另有指示，否则 DATA 步骤如何执行？
- a. 每个编译阶段执行一次
- b. 每个 DATA 步骤语句执行一次
- c. 输入文件中的每条记录执行一次
- d. 输入文件中的每个变量执行一次

- 4. 在执行阶段开始时，_N_ 的值为 1，_ERROR_ 的值为 0，其余变量的值设置为以下内容：
- a. 0
- b. 1
- c. 未定义
- d. 缺失值

- 5. 假设您运行一个会导致三个 DATA 步骤错误的程序。在处理包含第三个错误的观测值时，自动变量 _ERROR_ 的值是多少？
- a. 0
- b. 1
- c. 2
- d. 3

- 6. 以下哪项操作发生在 DATA 步骤每次迭代开始时？
- a. 自动变量 _N_ 和 _ERROR_ 递增 1。
- b. DATA 步骤停止执行。
- c. 写入数据集的描述部分。
- d. 编程语句中创建的变量的值在程序数据向量中重置为缺失值。

- 7. 考虑以下 DATA 步骤。根据下面的示例输入文件，变量在新 SAS 数据集中的存储顺序是什么？

```
data work.fin2;
   set cert.finance;
   if Salary>25000 then Raise=0.03;
   else Raise=0.05;
   NewSalary=(Salary*Raise)+Salary;
run;
```

| | SSN | Name | Salary | Date |
|---|---|---|---|---|
| 1 | 029-46-9261 | Rudelich | 35000 | 02JAN17 |
| 2 | 074-53-8892 | Vincent | 35000 | 02JAN17 |
| 3 | 2288-9649 | Bento | 28000 | 15JAN17 |
| 4 | 442-21-8075 | Srigiano | 5000 | 06FEB17 |
| 5 | 446-93-2122 | Harbinger | 33900 | 06FEB17 |
| 6 | 776-84-5391 | Philipon | 29750 | 06JUN16 |
| 7 | 529-75-0218 | Gurtner | 27500 | 06JUN16 |

- a. SSN Name Salary Date Raise NewSalary

