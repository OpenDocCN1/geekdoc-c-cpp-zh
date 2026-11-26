

## 示例程序

## 使用多维数组

```
data work.windchill (drop = column row);
 array WC{4,2} _temporary_
 (-22,-16,-28,-22,-32,-26,-35,-29);
 set sasuser.flights;
 row = round(wspeed,5)/5;
 column = (round(temp,5)/5)+3;
 WindChill = wc{row,column};
 run;
```

## 使用存储的数组值

```
data work.lookup1;
 array Targets{1997:1999,12} _temporary_;
 if _n_=1 then do i = 1 to 3;
 set sasuser.ctargets;
 array Mth{*} Jan--Dec;
 do j=1 to dim(mth);
 targets{year,j}=mth{j};
 end;
 end;
 set sasuser.monthsum(keep=salemon revcargo monthno);
 year=input(substr(salemon,4),4.);
 Ctarget=targets{year,monthno};
 format ctarget dollar15.2;
 run;
```

## 使用 PROC TRANSPOSE 和合并

```
proc transpose data=sasuser.ctargets
 out=work.ctarget2
 name=Month
 prefix=Ctarget;
 by year;
 run;
```

```
proc sort data=work.ctarget2;
 by year month;
 run;
```

```
data work.mthsum2;
 set sasuser.monthsum(keep=SaleMon RevCargo);
 length Month $ 8;
 Year=input(substr(SaleMon,4),4.);
 Month=substr(SaleMon,1,1)
 ||lowcase(substr(SaleMon,2,2));
 run;
```

```
proc sort data=work.mthsum2;
 by year month;
 run;
```

```
data work.merged;
merge work.mthsum2 work.ctarget2;
by year month;
run;
```

## 使用从硬编码值加载的哈希对象

```
data work.difference (drop= goalamount);
length goalamount 8;
if _N_ = 1 then do;
    declare hash goal();
    goal.definekey("QtrNum");
    goal.definedata("GoalAmount");
    goal.definedone();
    call missing(qtrnum, goalamount);
    goal.add(key:'qtr1', data:10 );
    goal.add(key:'qtr2', data:15 );
    goal.add(key:'qtr3', data: 5 );
    goal.add(key:'qtr4', data:15 );
end;
set sasuser.contrib;
goal.find();
Diff = amount - goalamount;
run;
```

## 使用从 SAS 数据集加载的哈希对象

```
data work.report;
if _N_ = 1 then do;
    if 0 then set sasuser.acities(keep=Code City Name);
    declare hash airports(dataset: "sasuser.acities");
    airports.definekey("Code");
    airports.definedata("City", "Name");
    airports.definedone();
end;
set sasuser.revenue;
rc=airports.find(key:origin);
if rc=0 then do;
    OriginCity=city;
    OriginAirport=name;
end;
else do;
    OriginCity='';
    OriginAirport='';
end;
rc=airports.find(key:dest);
if rc=0 then do;
    DestCity=city;
    DestAirport=name;
end;
else do;
    DestCity='';
    DestAirport='';
end;
run;
```

## 要点回顾

- 数组的名称必须是 SAS 名称，且不能与同一 DATA 步中的 SAS 变量同名。
- 数组元素必须全部是数值型或全部是字符型。
- 为数组指定的初始值可以是数字或字符串。必须将所有字符串用引号括起来。
- 在将 BY 语句与 PROC TRANSPOSE 一起使用之前，原始 SAS 数据集必须已排序或已建立索引，除非使用 NOTSORTED 选项。
- 哈希对象是使用可装入内存的无序数据进行查找的不错选择，因为它提供内存存储和检索，且不要求数据已排序。
- 哈希对象的大小是动态调整的，并在 DATA 步期间存在。

## 测验

为每个问题选择最佳答案。完成测验后，使用附录中的答案键检查您的答案。

1. 以下哪条 SAS 语句正确指定了如下表所示的数组 `Sales`？

表格表示的销售数组

| m1 | m2 | m3 | m4 |
|---|---|---|---|
| m5 | m6 | m7 | m8 |
| m9 | m10 | m11 | m12 |

- a. array Sales(3,4) m1-m12;
- b. array Sales(4,3) m1-m12;
- c. array (3,4) Sales m1-m12;
- d. array (4,12) Sales m1-m12;

2. 以下哪条语句创建临时数组元素？

- a. array new (*) _temporary_;
- b. array new {6} _temporary_;
- c. array new (*) _temporary_ Jan Feb Mar Apr May Jun;
- d. array _temporary_ new (6) Jan Feb Mar Apr May Jun;

3. 哪个 DO 语句处理 `Yearx` 数组中的所有元素？

```
array Yearx{12} Jan--Dec;
```

- a. do i=1 to dim(yearx);
- b. do i=1 to 12;
- c. do i=jan to Dec;
- d. a and b

4. 鉴于以下程序，数据集 Work.Results 中第五个观测值的 Points 值是多少？

```
data work.results;
array score{2,4} _temporary_
(40,50,60,70,40,50,60,70);
set work.contest;
Points=score(week,finish);
run;
```

| Obs | Name | Week | Finish |
|---|---|---|---|
| 1 | Tuttle | 1 | 1 |
| 2 | Gomez | 1 | 2 |
| 3 | Chapman | 1 | 3 |
| 4 | Venter | 1 | 4 |
| 5 | Vanduseen | 2 | 1 |
| 6 | Tuttle | 2 | 2 |
| 7 | Venter | 2 | 3 |
| 8 | Gomez | 2 | 4 |

- a. 40
- b. 50
- c. 60
- d. 70

5. 在以下何种情况下应将数组值存储在 SAS 数据集中？

- a. 数组中值太多，难以轻松初始化。
- b. 值经常更改。
- c. 相同值在多个程序中使用。
- d. 以上全部

6. 鉴于以下程序，哪条陈述不正确？

```
data work.lookup1;
array Targets{1997:1999,12} _temporary_;
if _n_=1 then do i=1 to 3;
    set sasuser.ctargets;
    array Month{*} Jan-Dec;
    do j=1 to dim(month);
        targets(year,j)=month(j);
    end;
end;
set sasuser.monthsum(keep=salemon revcargo monthno);
year=input(substr(salemon,4),4.);
Ctarget=targets(year,monthno);
run;
```

- a. IF-THEN 语句指定 Targets 数组只加载一次。
- b. 在 DATA 步的第一次迭代期间，外部 DO 循环执行三次。
- c. 在 DO 循环的第一次迭代后，指针移到第二条 SET 语句。
- d. 在 DATA 步的第二次迭代期间，条件 _N_=1 为假。因此，DO 循环不执行。

7. 鉴于以下程序，哪些变量名将出现在数据集 Work.New 中？

```
proc transpose
data=work.revenue
out=work.new;
run;
```

| Obs | Year | Jan | Feb | Mar | Apr |
|---|---|---|---|---|---|
| 1 | 2000 | 1.003.561 | 922.080 | 836.068 | 973.016 |
| 2 | 2001 | 1.078.552 | 1.013.798 | 1.047.812 | 1.005.575 |
| 3 | 2002 | 1.182.442 | 1.657.323 | 1.079.866 | 1.466.640 |

- a. Year, Jan, Feb, Mar, Apr
- b. Year, 2000, 2001, 2002
- c. _NAME_, Col1, Col2, Col3
- d. _NAME_, Jan, Feb, Mar, Apr

8. 哪个程序创建输出数据集 Work.Temp2？

| Obs | Month1 | Month2 | Month3 |
|---|---|---|---|
| 1 | 13604250 | 24901752 | 18166825 |
| 2 | 72551855 | 23048835 | 17804326 |
| 3 | 12540156 | 27572140 | 14152851 |
| 4 | 11241374 | 28684655 | 15156575 |

| Obs | Month | Quarter1 | Quarter2 | Quarter3 | Quarter4 |
|---|---|---|---|---|---|
| 1 | Month1 | 13604250 | 72551855 | 12540156 | 11241274 |
| 2 | Month2 | 24901752 | 23048835 | 27572140 | 28684655 |
| 3 | Month3 | 18166825 | 17804326 | 14152851 | 15156575 |

- a. 
```
proc transpose data=work.temp
   out=work.temp2
   prefix=Quarter;
   run;
```
- b. 
```
proc transpose data=work.temp
   out=work.temp2
   name=Month
   prefix=Quarter;
   run;
```
- c. 
```
proc transpose data=work.temp
   out=work.temp2
   prefix=Month
   name=Quarter;
   run;
```
- d. 
```
proc transpose data=work.temp
   out=work.temp2
   prefix=Month
   index=Quarter;
   run;
```

9. 以下程序创建数据集 Work.Sales2 的哪个版本？

```
proc transpose data=work.sales
out=work.sales2
name=Week;
by employee;
run;
```

### SAS 数据集 Work.Sales

| Obs | Employee | Week1 | Week2 |
|---|---|---|---|
| 1 | Almers | 3393.50 | 2192.25 |
| 2 | Bonaventure | 5093.75 | 2247.50 |
| 3 | Johnson | 1813.30 | 2082.75 |
| 4 | LaMance | 1572.50 | 2960.00 |

- a.

| Obs | Week | COL1 | COL2 | COL3 | COL4 |
|---|---|---|---|---|---|
| 1 | Week1 | 3393.50 | 5093.75 | 1813.30 | 1572.5 |
| 2 | Week2 | 2192.25 | 2247.50 | 2028.75 | 2960.0 |

- b.

| Obs | Employee | Week | COL1 |
|---|---|---|---|
| 1 | Almers | Week1 | 3393.50 |
| 2 | Almers | Week2 | 2192.25 |
| 3 | Bonaventure | Week1 | 5093.75 |
| 4 | Bonaventure | Week2 | 2247.50 |
| 5 | Johnson | Week1 | 1813.30 |
| 6 | Johnson | Week2 | 2028.75 |
| 7 | LaMance | Week1 | 1572.50 |
| 8 | LaMance | Week2 | 2960.00 |

- c.

| Obs | Week | Almers | Bonaventure | Johnson | LaMance |
|---|---|---|---|---|---|
| 1 | Week1 | 3393.50 | 5093.75 | 1813.30 | 1572.5 |
| 2 | Week2 | 2192.25 | 2247.50 | 2028.75 | 2960.0 |

