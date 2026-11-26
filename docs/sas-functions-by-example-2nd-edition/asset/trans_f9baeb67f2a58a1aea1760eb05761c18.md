

## 说明

VLENGTH 函数用于确定 SAS 数据集中变量的存储长度。接下来显示了发送到 SAS 日志的部分输出。请特别注意，PAD 的长度（5）是存储长度，而不是 LENGTH 函数返回的值。

```
L_x=8
L_y=4
L_char=3
L_long=33
L_pad=5
L_name=20
```

## 函数：VNAME

**用途：** 返回 SAS 变量的名称。当您想确定特定数组元素引用的是哪个变量时，它最有用。请注意，还有一个同名的 CALL 例程可完成相同的任务。

**语法：** `VNAME (variable-reference)`

`variable-reference` 通常是一个数组元素。您应使用 LENGTH 语句来保存此函数的结果。否则，结果将是一个长度为 200 的字符变量。

## 示例

对于这些示例，之前已提交语句 ARRAY NUMS[*] X2-X3 Y Z;。

| 函数 | 返回值 |
|---|---|
| VNAME (NUMS[4]) | "Y" |
| VNAME (NUMS[2]) | "X2" |

## 程序 15.4：将所有数值 999 替换为 SAS 缺失值，并提供更改所在变量名称列表的程序

```
**Primary functions: VNAME, SYMPUTX
**Other functions: DIM, MISSING;
**This data step determines the number of numeric
variables in the data set and assigns it to a macro variable (N);
```

```
data _null_;
set miss;
array nums{*} numeric_;
call symputx('n',dim(nums));
stop;
run;
```

```
data _null_;
set miss end=Last;
file print;
array nums{*} numeric_;
length Names1-Names&n $ 32;
array names{&n};
array howmany{&n};
retain Names1-Names&n;
do i = 1 to dim(nums);
if nums[i] = 999 then do;
nums[i] = .;
names[i] = vname(nums[i]);
howmany[i] + 1;
end;
end;
if Last then do i = 1 to &n;
if not missing(Names[i]) then
put howmany[i] "Values of 999 converted to missing for variable "
Names[i];
end;
run;
```

## 说明

第一个 DATA _NULL_ 数据步骤使用特殊名称 _NUMERIC_ 来引用 MISS 数据集中的所有数值变量。DIM 函数确定此数量，对 SYMPUTX 的调用将此值赋给宏变量 N。

下一个数据步骤设置一个名为 NUMS 的数组来表示 'N' 个数值变量，以及另一个名为 NAMES 的数组来保存这些变量的变量名。请注意，NAMES 的长度直接在 ARRAY 语句中设置（32），因此不需要 LENGTH 语句。随着 DO 循环的执行，每个数值变量都会被测试是否存在值 999，如果是，则该值将转换为 SAS 缺失值，并且计数器（HOWMANY[I]）会递增以跟踪进行了多少次替换。该程序生成的列表如下：

```
Listing of Data Set CHAR_NUM
2 Values of 999 converted to missing for variable X
1 Values of 999 converted to missing for variable Y
2 Values of 999 converted to missing for variable Z1
1 Values of 999 converted to missing for variable Z2
2 Values of 999 converted to missing for variable Z3
```

## 程序 15.5：编写一个通用宏，将特定值（例如 999）的所有出现替换为 SAS 缺失值，并生成显示每个变量替换次数的报告

```
;***Primary functions: VNAME, CALL SYMPUT
****Other functions: DIM, LEFT, PUT, MISSING;
%macro replace_missing (
    Dsn=, /* the sas data set name */
    Miss_value= /* the value of the missing value */
    );
title "Report on data set &Dsn";
data _null_;
    set &Dsn;
    array nums(*) _numeric_;
    call symput('n',dim(nums));
    stop;
run;
data _null_;
    set &Dsn end=Last;
    file print;
    array nums(*) _numeric_;
    array names{&n} $ 32 _temporary_ ;
    array howmany[&n] $ 32 _temporary_ ;
    do i=1 to dim(nums);
        if nums(i) = &Miss_value then do;
            nums(i) = .;
            Names[i] = vname(nums(i));
            howmany[i] + 1;
        end;
    end;
    if Last then do i = 1 to &n;
        if not missing(Names[i]) then
            put howmany[i]
        "Values of &Miss_value converted to missing for variable " names[i];
    end;
run;
%mend replace_missing;
```

## 说明

此宏基本上与前一个程序相同。唯一的区别是，数据集名称和要替换的值作为调用参数传递给宏。为了确保其正常工作，我这样调用了宏（注意：数据集 MISS 是在程序 14.1 中创建的）：

```
%replace_missing(Dsn=miss,Miss_value=999)
```

并生成了与前一个列表相同的输出。

## 函数：VLABEL

**用途：** 返回与 SAS 变量关联的标签。如果变量未关联标签，则该函数返回变量名。如果保存标签的变量未指定长度，则默认长度为 200。

**语法：** VLABEL (_变量_)

_变量_ 是 SAS 变量的名称。VLABEL 不接受用于变量名的表达式。为此目的请使用 VLABELX。

## 示例

对于这些示例，VAR1 = 'X' 且 VAR2 = 'Z'。

| 函数 | 返回值 |
|---|---|
| VLABEL(VAR1) | "The X variable" |
| VLABEL(VAR2) | "Z" |
| VLABEL ('X') | "The X variable" |

有关示例，请参见程序 15.8。

## 函数：CALL VNEXT

**用途：** 确定一个或多个数据步骤变量的名称、类型和长度。对该例程的每次连续调用都会返回 SAS 数据集中下一个变量的信息。

**语法：** CALL VNEXT (_名称_ <, _类型_ <,_长度_>>)

名称 是将保存变量名的变量的名称。您应在调用该例程之前使用 LENGTH 语句设置此变量的长度。如果 名称 的值为空白，或者该例程在数据步骤中第一次被调用，则 名称 将被替换为 SAS 数据集中第一个变量的名称。在后续调用中，名称 将按变量在 SAS 数据集中的顺序，依次获得每个变量的名称。在所有名称都返回后，VNEXT 将向 名称 返回一个空白值。

类型 是一个可选参数。如果包含，它是将保存变量类型的变量的名称（'C' = 字符，'N' = 数值）。在调用该例程之前，将此变量的长度设置为 1。

长度 是一个可选参数。如果包含它，则还必须提供一个变量名来保存类型值。此变量将是一个数值变量，并将是该变量的存储长度。

## 示例

这些示例中的变量取自程序 15.1。

| 函数 | 名称 | 类型 | 长度 |
| :--- | :--- | :--- | :--- |
| CALL VNEXT (NAME, TYPE, LENGTH) 第 1 次调用 | X | N | 8 |
| CALL VNEXT (NAME, TYPE, LENGTH) 第 2 次调用 | CHAR | C | 1 |

## 程序 15.6：确定 SAS 数据集中所有变量的名称、类型和长度

```
***Primary function: CALL VNEXT;

data var_info;
   if 0 then set var;
   length Var_name $ 32 Var_type $ 1;
   do until (missing(Var_name));
      call vnext(Var_name,Var_type,Var_length);
      if not missing(Var_name) then output;
   end;
   keep Var_;
run;

title "Listing of Data Set VAR_INFO";
proc print data=var_info noobs;
run;
```

## 说明

使用 IF 0（永远为假）的技巧使您可以在不实际读取数据集中任何数据值的情况下确定变量信息。在编译 SET 语句时，会打开数据集，并将数据集中的变量添加到数据步骤 PDV 中。在执行期间，SET 语句永远不会执行。但是，PDV 包含数据集的所有变量，因此我们现在可以使用 CALL VNEXT 枚举所有变量。

请注意，VAR_NAME 和 VAR_TYPE 在调用 VNEXT 之前都已分配长度。由于 VNEXT 在没有更多变量可读时，会向第一个参数中命名的变量返回一个空白值，因此它被用作测试，以确定何时停止 DO 循环的执行。以下是 VAR_INFO 的列表：

数据集 VAR_INFO 的列表

| Var_name | Var_type | Var_length |
| :--- | :--- | :--- |
| Char | C | 1 |
| y | N | 8 |
| z | N | 8 |
| Money | N | 8 |
| x | N | 8 |
| a1 | N | 8 |
| a2 | N | 8 |
| a3 | N | 8 |
| Date | N | 8 |
| Var_name | C | 32 |
| Var_type | C | 1 |
| Var_length | N | 8 |
| _ERROR_ | N | 8 |
| _N_ | N | 8 |

