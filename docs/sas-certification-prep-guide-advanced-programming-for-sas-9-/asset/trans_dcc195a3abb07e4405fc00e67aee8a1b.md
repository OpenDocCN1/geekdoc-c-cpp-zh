

## 表 24.2 SAS 日志

General form, TYPES statement:

```
TYPES request(s);
```

where

request(s)

specifies the combination(s) of class variables that PROC MEANS uses to create the types. A request includes one of the following:

- one class variable name
- several class variable names separated by asterisks
- ( ) to request the combination of all variables ( _TYPE_=0).

To request combinations of class variables more concisely, you can use a grouping syntax by placing parentheses around several variables and joining other variables or variable combinations. The following examples of TYPES statements illustrate the use of grouping syntax:

| 带分组语法的示例 | 不带分组语法的等效示例 |
|---|---|
| types a*(b c); | types a*b a*c; |
| types (a b)*(c d); | types a*c a*d b*c b*d; |
| types (a b c)*d; | types a*d b*d c*d; |
| types () a*(b c); | types a*b*c a*b a*c; |

## 示例：在 PROC MEANS 中使用 TYPES 语句

Suppose you want to calculate average employee salaries, as in the previous example. This time, you want to group results for the two combinations of class variables shown below:

- Employee_Country and Department
- Employee_Country and Employee_Gender.

To do this, you can add a TYPES statement to the PROC MEANS step:

```
proc means data=company.organization_dim mean;
class employee_country department
    employee_gender;
var salary;
types employee_country*department
    employee_country*employee_gender;
output out=summary mean=average;
run;
```

This PROC MEANS step generates both an output report and an output data set. The report, shown below, has a separate table for each of the two combinations that were specified in the TYPES statement:

| 员工国家 | 员工性别 | N Obs | Mean |
| :--- | :--- | :--- | :--- |
| 澳大利亚 | 女性 | 48 | 27961.25 |
| | 男性 | 60 | 33288.75 |
| 比利时 | 女性 | 27 | 32342.22 |
| | 男性 | 33 | 29754.39 |
| 德国 | 女性 | 45 | 34060.00 |
| | 男性 | 53 | 27761.76 |
| 丹麦 | 女性 | 23 | 27856.52 |
| | 男性 | 28 | 34693.75 |
| 西班牙 | 女性 | 29 | 33233.10 |
| | 男性 | 37 | 28323.11 |
| 法国 | 女性 | 44 | 28831.78 |
| | 男性 | 54 | 34143.24 |
| 英国 | 女性 | 50 | 26239.70 |
| | 男性 | 59 | 35207.88 |
| 意大利 | 女性 | 34 | 29634.66 |
| | 男性 | 42 | 30983.23 |
| 荷兰 | 女性 | 30 | 30834.63 |
| | 男性 | 35 | 31166.00 |
| 美国 | 女性 | 143 | 38152.45 |
| | 男性 | 173 | 42395.00 |

| 员工国家 | 部门 | N Obs | Mean |
| :--- | :--- | :--- | :--- |
| 澳大利亚 | 管理 | 13 | 29299.62 |
| | 工程 | 4 | 29415.00 |
| | 销售 | 78 | 27415.77 |
| | 销售管理 | 3 | 119756.67 |
| | 库存与运输 | 10 | 34321.00 |
| 比利时 | 管理 | 11 | 29474.55 |

The output data set summarizes and reports data for only the combinations (types) that are specified in the TYPES statement. A partial view of the output data set is shown below:

| Obs | Employee_Country | Department | Employee_Gender | _TYPE_ | _FREQ_ | average |
|---|---|---|---|---|---|---|
| 1 | AU | | F | 5 | 48 | $27,961 |
| 2 | AU | | M | 5 | 60 | $33,289 |
| 3 | BE | | F | 5 | 27 | $32,342 |
| 4 | BE | | M | 5 | 33 | $29,754 |
| 5 | DE | | F | 5 | 45 | $34,060 |
| 6 | DE | | M | 5 | 53 | $27,362 |
| 7 | DK | | F | 5 | 23 | $27,857 |
| 8 | DK | | M | 5 | 28 | $34,694 |
| 9 | ES | | F | 5 | 29 | $33,353 |
| 10 | ES | | M | 5 | 37 | $29,323 |

## 在 PROC MEANS 中使用 NWAY 选项组合类变量

Another way to specify a combination of class variables is to use the NWAY option in PROC MEANS:

General form, NWAY option in the PROC MEANS statement:

```
PROC MEANS NWAY;
```

where

NWAY specifies that the output will contain statistics for the combination of all specified class variables (the observations that have the highest _TYPE_ value).

The NWAY option enables you to generate summary statistics for _一个_ particular combination of class variables—_所有_ of the class variables—in a single PROC MEANS step. Therefore, to generate statistics for different combinations of class variables, you can specify a separate PROC MEANS step that contains the NWAY option for _每个_ combination.

## 示例：在多个 PROC MEANS 步骤中使用 NWAY 选项

Suppose you want to calculate average employee salaries and to group results for the following combinations of class variables:

- Employee_Country and Department.
- Employee_Country and Employee_Gender.

You can use two PROC MEANS steps, each containing the NWAY option, as shown below. The first PROC MEANS step generates statistics for the first combination of class variables, and the second PROC MEANS step generates statistics for the second combination of class variables.

```
proc means data=company.organization_dim nway;
   class employee_country department;
   var salary;
   output out=summary1
      n=employees
      mean=average;
run;
```

```
proc means data=company.organization nway;
class employee_country employee_gender;
var salary;
output out=summary2
    n=employees
    mean=average;
run;
```

When processing this program, SAS must read the data set once for each PROC MEANS step.

This program generates an output report and two output data sets. The report, shown in part below, has a separate table for each PROC MEANS step:

| 员工国家 | 部门 | N Obs | N | Mean | Std Dev | Minimum | Maximum |
|---|---|---|---|---|---|---|---|
| 澳大利亚 | 管理 | 13 | 13 | 29299.62 | 5325.55 | 28495.00 | 46239.00 |
| 澳大利亚 | 工程 | 4 | 4 | 29415.00 | 1986.72 | 27645.00 | 31670.00 |
| 澳大利亚 | 销售 | 78 | 78 | 27415.77 | 2120.26 | 24015.00 | 36865.00 |
| 澳大利亚 | 销售管理 | 3 | 3 | 119756.67 | 36631.75 | 87975.00 | 163040.00 |
| 澳大利亚 | 库存与运输 | 10 | 10 | 34321.00 | 11702.99 | 26160.00 | 60980.00 |
| 比利时 | 管理 | 11 | 11 | 29474.55 | 8954.34 | 25945.00 | 43280.00 |
| 比利时 | 工程 | 2 | 2 | 28532.50 | 1799.59 | 27260.00 | 29805.00 |
| 比利时 | 销售 | 45 | 45 | 27423.89 | 1499.26 | 25240.00 | 32470.00 |
| 比利时 | 销售管理 | 2 | 2 | 119775.00 | 51576.37 | 83305.00 | 156245.00 |
| 德国 | 管理 | 13 | 13 | 30798.85 | 7043.94 | 25705.00 | 48100.00 |

| 员工国家 | 员工性别 | N Obs | N | Mean | Std Dev | Minimum | Maximum |
|---|---|---|---|---|---|---|---|
| 澳大利亚 | 女性 | 48 | 48 | 27961.25 | 3460.40 | 24015.00 | 48230.00 |
| 澳大利亚 | 男性 | 60 | 60 | 33285.75 | 21946.96 | 24100.00 | 163040.00 |
| 比利时 | 女性 | 27 | 27 | 32342.22 | 24827.44 | 25240.00 | 156245.00 |
| 比利时 | 男性 | 33 | 33 | 29754.39 | 10099.16 | 25645.00 | 83305.00 |
| 德国 | 女性 | 45 | 45 | 34060.00 | 22157.71 | 24030.00 | 151940.00 |
| 德国 | 男性 | 53 | 53 | 27361.70 | 1922.61 | 24050.00 | 36240.00 |
| 丹麦 | 女性 | 23 | 23 | 27656.52 | 1625.54 | 25495.00 | 31495.00 |
| 丹麦 | 男性 | 28 | 28 | 34693.75 | 25677.45 | 25165.00 | 151265.00 |
| 西班牙 | 女性 | 29 | 29 | 33350.10 | 25481.59 | 22705.00 | 163315.00 |
| 西班牙 | 男性 | 37 | 37 | 29322.11 | 9620.27 | 21650.00 | 52680.00 |

Each output data set summarizes and reports data for one of the types that are specified in the TYPES statement. A partial view of each output data set is shown below:

## 图 24.2 SAS 数据集 Work.Summary1

| Obs | Employees_Country | Department | _TYPE_ | _FREQ_ | employees | average |
|---|---|---|---|---|---|---|
| 1 | Australia | Administration | 3 | 12 | 13 | $29,300 |
| 2 | Australia | Engineering | 3 | 4 | 4 | $29,415 |
| 3 | Australia | Sales | 3 | 78 | 78 | $27,416 |
| 4 | Australia | Sales Management | 3 | 3 | 3 | $119,757 |
| 5 | Australia | Stock & Shipping | 3 | 10 | 10 | $34,201 |
| 6 | Belgium | Administration | 3 | 11 | 11 | $29,475 |
| 7 | Belgium | Engineering | 3 | 2 | 2 | $28,533 |
| 8 | Belgium | Sales | 3 | 45 | 45 | $27,429 |
| 9 | Belgium | Sales Management | 3 | 2 | 2 | $119,775 |
| 10 | Germany | Administration | 3 | 13 | 13 | $30,709 |

## 图 24.3 SAS 数据集 Work.Summary2

| Obs | Employees_Country | Employee_Gender | _TYPE_ | _FREQ_ | employees | average |
|---|---|---|---|---|---|---|
| 1 | Australia | Female | 3 | 48 | 48 | $27,961 |
| 2 | Australia | Male | 3 | 60 | 60 | $33,289 |
| 3 | Belgium | Female | 3 | 27 | 27 | $32,342 |
| 4 | Belgium | Male | 3 | 33 | 33 | $29,754 |
| 5 | Germany | Female | 3 | 45 | 45 | $34,060 |
| 6 | Germany | Male | 3 | 53 | 53 | $27,362 |
| 7 | Denmark | Female | 3 | 23 | 23 | $27,857 |
| 8 | Denmark | Male | 3 | 28 | 28 | $34,694 |
| 9 | Spain | Female | 3 | 29 | 29 | $33,353 |
| 10 | Spain | Male | 3 | 37 | 37 | $29,323 |

## 在 PROC MEANS 中使用 WHERE= 选项组合类变量

Yet another way to specify a combination of class variables is to use the WHERE= data set option in the OUTPUT statement:

