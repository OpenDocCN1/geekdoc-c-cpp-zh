

您可以使用 MEANS 过程创建包含汇总统计量的新数据集。使用 NOPRINT 选项以抑制默认报告，并使用 OUTPUT 语句将 MEANS 过程的结果路由到新数据集。使用 VAR 语句将过程聚焦于输入数据集中的一个或多个特定变量。

7. 如果在下面所示的 DATA 步骤的第一次迭代结束时 Cargosum 的值为 $1000，那么当 DATA 步骤处于第三次迭代时，PDV 中 Cargosum 的值是多少？

```
data sasuser.percent1;
   if _n_=1 then set sasuser.summary (keep=cargosum);
   set sasuser.monthsum (keep=salemon revcargo);
   PctRev=revcargo/cargosum;
run;
```

- a. $1000
- b. $3000
- c. 值为缺失值。
- d. 如果不查看 Sasuser.Summary 中的数据，则无法确定该值。

正确答案：a

_N_ 变量记录 DATA 步骤迭代的次数。在上面所示的示例中，_N_ 用于确保仅从 Sasuser.Summary 读取第一个观测值。由于 PDV 中的值在每次 DATA 步骤迭代后不会重新初始化，因此只要 DATA 步骤继续迭代，该值就会保留。因此，如果 Cargosum 在第一次迭代中的值为 $1000，则在每次后续迭代中也将为 $1000。

8. 根据所示数据集，在 DATA 步骤的第四次迭代结束时，PDV 中 Totalrev 的值是多少？

```
data sasuser.percent2(drop=totalrev);
   if _n_=1 then do until(lastsobs);
      set sasuser.monthsum2(keep=revcargo);
      totalrev+revcargo;
   end;
   set sasuser.monthsum2 (keep=salemon revcargo);
   PctRev=revcargo/totalrev;
run;
```

| Obs | SaleMon | RevCargo |
|---|---|---|
| 1 | JAN1997 | $20.00 |
| 2 | JAN1998 | $20.00 |
| 3 | JAN1999 | $30.00 |
| 4 | FEB1997 | |

- a. 值为缺失值。
- b. $350.00
- c. $320.00
- d. $1100.00

正确答案：d

Totalrev 是 SUM 语句的累加器变量，会自动初始化为 0。如果 SUM 语句中的表达式生成缺失值

9. 以下哪个程序正确地使用索引来合并两个输入数据集中的数据？

- a. 
  ```
  data work.profit;
  set sasuser.sale2000 (keep=routeid flightid date
  revlast revbusiness revecon revcargo)
  key=flightdate;
  set sasuser.dndner;
  Profit=sum(revlast, revbusiness, revecon, revcargo,
  -expenses);
  run;
  ```

- b. 
  ```
  data work.profit;
  set sasuser.dndner;
  set sasuser.sale2000 (keep=routeid flightid date
  revlast revbusiness revecon revcargo)
  key=flightdate;
  where routeid='0000103';
  Profit=sum(revlast, revbusiness, revecon, revcargo,
  -expenses);
  run;
  ```

- c. 
  ```
  data work.profit;
  set sasuser.dndner;
  set sasuser.sale2000 (keep=routeid flightid date
  revlast revbusiness revecon revcargo);
  key=flightdate;
  Profit=sum(revlast, revbusiness, revecon, revcargo,
  -expenses);
  run;
  ```

- d. 
  ```
  data work.profit;
  set sasuser.dndner;
  set sasuser.sale2000 (keep=routeid flightid date
  revlast revbusiness revecon revcargo)
  key=flightdate;
  Profit=sum(revlast, revbusiness, revecon, revcargo,
  -expenses);
  run;
  ```

正确答案：d

在 SET 语句中使用 KEY= 选项可使 SAS 使用索引来合并多个数据集中的数据。当带有 KEY= 选项的 SET 语句执行时，程序数据向量中必须已包含索引变量的值。您不能在同一 DATA 步骤中对使用 KEY= 选项读取的数据集使用 WHERE 处理。

10. 关于 _IORC_ 变量的以下哪项陈述是错误的？

- a. 在 DATA 步骤中，当使用带有 KEY= 选项的 SET 语句或带有 KEY= 选项的 MODIFY 语句时，会自动创建该变量。
- b. _IORC_ 的值为零表示最近一次执行的带有 KEY= 选项的 SET 语句（或带有 KEY= 选项的 MODIFY 语句）未成功执行。
- c. _IORC_ 的值为零表示最近一次执行的带有 KEY= 选项的 SET 语句（或带有 KEY= 选项的 MODIFY 语句）已成功执行。
- d. 您可以使用 _IORC_ 变量来防止在使用索引合并多个数据集的数据时包含不匹配的数据。

正确答案：b

使用 KEY= 选项时，SAS 会创建一个名为 _IORC_ 的自动变量，代表 INPUT/OUTPUT 返回代码。如果 _IORC_ 的值为零，则索引搜索成功。在 DATA 步骤中使用 MODIFY 语句时，也会自动创建 _IORC_ 变量。

## 第 16 章：使用查找表匹配数据

1. 以下哪条 SAS 语句正确地指定了如下表所示的 Sales 数组？

Sales 数组的表格表示

| m1 | m2 | m3 | m4 |
|---|---|---|---|
| m5 | m6 | m7 | m8 |
| m9 | m10 | m11 | m12 |

- a. array Sales{3,4} m1-m12;
- b. array Sales{4,3} m1-m12;
- c. array {3,4} Sales m1-m12;
- d. array {4,12} Sales m1-m12;

正确答案：a

数组使用关键字 ARRAY 后跟数组名和数组维度来指定。在二维数组中，两个维度可以看作行和列的表格。ARRAY 语句中的第一个维度指定行数。第二个维度指定列数。

2. 以下哪条语句创建临时数组元素？

- a. array new {*} _temporary_;
- b. array new {6} _temporary_;
- c. array new {*} _temporary_ Jan Feb Mar Apr May Jun;
- d. array temporary_new {6} Jan Feb Mar Apr May Jun;

正确答案：b

要创建临时数组元素，请在数组名和维度后指定关键字 _TEMPORARY_。请记住，如果使用星号来计算数组元素，则必须列出数组元素。在 ARRAY 语句中，不能同时使用星号和 _TEMPORARY_ 关键字。

3. 哪个 DO 语句处理 Yearx 数组中的所有元素？
array Yearx{12} Jan--Dec;

- a. do i=1 to dim(yearx);
- b. do i=1 to 12;
- c. do i=Jan to Dec;
- d. a and b

正确答案：d

要处理数组中的所有元素，可以使用以数组名为参数的 DIM 函数，也可以指定数组维度。

4. 鉴于以下程序，数据集 Work.Results 中第五个观测值的 Points 值是多少？

```
data work.results;
array score{2,4} _temporary_ (40,50,60,70,40,50,60,70);
set work.contest;
Points=score[week, finish];
run;
```

| Obs | Name | Week | Finish |
|---|---|---|---|
| 1 | Tuttle | 1 | 1 |
| 2 | Gomez | 1 | 2 |
| 3 | Chapman | 1 | 3 |
| 4 | Venter | 1 | 4 |
| 5 | Vandeusen | 2 | 1 |
| 6 | Tuttle | 2 | 2 |
| 7 | Venter | 2 | 3 |
| 8 | Gomez | 2 | 4 |

- a. 40
- b. 50
- c. 60
- d. 70

正确答案：a

ARRAY 语句创建二维数组 score 并指定数组维度：两行四列。每个观测值的 Points 值通过根据 Work.Contest 数据集中 Week 和 Finish 的值引用数组来确定。数组引用的行号由 Week 的值确定。数组引用的列号由 Finish 的值确定。

5. 在以下何种情况下应将数组值存储在 SAS 数据集中？

- a. 数组中要初始化的值太多，不易轻松初始化。
- b. 值经常更改。
- c. 相同的值在许多程序中使用。
- d. 以上全部

正确答案：d

当数组中要初始化的值太多、不易轻松初始化，或者值经常更改，或者相同的值在许多程序中使用时，应将数组值存储在 SAS 数据集中。

6. 鉴于以下程序，哪项陈述不正确？

```
data work.lookup1;
 array Targets{1997:1999,12} _temporary_;
 if _n_=1 then do i=1 to 3;
 set sasuser.ctargets;
 array Mnth{*} Jan--Dec;
 do j=1 to dim(mnth);
 targets{year,j}=mnth{j};
 end;
 end;
 set sasuser.monthsum(keep=salemon revcargo monthiso);
 year=input(substr(salemon,4),4.);
 Ctarget=targets{year,monthiso};
 run;
```

- a. IF-THEN 语句指定仅加载一次 Targets 数组。
- b. 在 DATA 步骤的第一次迭代期间，外部 DO 循环执行三次。
- c. 在 DO 循环的第一次迭代之后，指针移至第二条 SET 语句。
- d. 在 DATA 步骤的第二次迭代期间，条件 _N_=1 为假。因此，DO 循环不执行。

正确答案：c

IF-THEN 语句指定 Targets 数组仅在 DATA 步骤的第一次迭代期间加载一次。在 DATA 步骤的第一次迭代期间，条件 _N_=1 为真，因此外部 DO 循环执行三次；每次对应 Sasuser.Ctargets 中的一个观测值。在 DO 循环的第三次迭代之后，指针移至第二条 SET 语句，并将 Sasuser.Monthsum 中第一个观测值的值读入程序数据向量。在 DATA 步骤的第二次迭代期间，条件 _N_=1 为假。因此，DO 循环不执行。

7. 鉴于以下程序，数据集 Work.New 中将出现哪些变量名？

