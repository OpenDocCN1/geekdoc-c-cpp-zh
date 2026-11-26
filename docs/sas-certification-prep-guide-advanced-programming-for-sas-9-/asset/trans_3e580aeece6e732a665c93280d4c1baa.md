

```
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

PROC PRINT 输出显示了完成的数据集。请注意，在第 6 至第 8 个观察值中，DestCity 的值现在为空，日志中未出现任何错误消息。

```
proc print data=work.report;
  var origin dest flightid date origincity originairport
      destcity destairport;
run;
```

### 图 16.6 SAS 数据集 Work Report（所选变量的前八个观察值）

| 观察数 | 出发地 | 目的地 | 航班号 | 日期 | 出发城市 | 出发机场 | 目的城市 | 目的机场 |
|---|---|---|---|---|---|---|---|---|
| 1 | ANC | RDU | AA03400 | 02DEC1999 | 阿拉斯加州安克雷奇 | 安克雷奇国际机场 | 北卡罗来纳州罗利-达勒姆 | 罗利-达勒姆国际机场 |
| 2 | ANC | RDU | AA03400 | 14DEC1999 | 阿拉斯加州安克雷奇 | 安克雷奇国际机场 | 北卡罗来纳州罗利-达勒姆 | 罗利-达勒姆国际机场 |
| 3 | ANC | RDU | AA03400 | 26DEC1999 | 阿拉斯加州安克雷奇 | 安克雷奇国际机场 | 北卡罗来纳州罗利-达勒姆 | 罗利-达勒姆国际机场 |
| 4 | ANC | RDU | AA03401 | 09DEC1999 | 阿拉斯加州安克雷奇 | 安克雷奇国际机场 | 北卡罗来纳州罗利-达勒姆 | 罗利-达勒姆国际机场 |
| 5 | ANC | RDU | AA03401 | 21DEC1999 | 阿拉斯加州安克雷奇 | 安克雷奇国际机场 | 北卡罗来纳州罗利-达勒姆 | 罗利-达勒姆国际机场 |
| 6 | CBR | WLG | AA10500 | 04DEC1999 | 堪培拉，澳大利亚 | | | |
| 7 | CBR | WLG | AA10500 | 16DEC1999 | 堪培拉，澳大利亚 | | | |
| 8 | CBR | WLG | AA10500 | 26DEC1999 | 堪培拉，澳大利亚 | | | |

### 表 16.31 SAS 日志

注意：从数据集 SASUSER.CITIES 读取了 50 个观察值。
注意：从数据集 SASUSER.REVENUE 读取了 142 个观察值。
注意：数据集 WORK.REPORT2 包含 142 个观察值和 15 个变量。

## 摘要

## 内容

本节包含以下主题。

- “文本摘要”在第 614 页
- “语法”在第 615 页
- “示例程序”在第 617 页
- “要点”在第 619 页

## 文本摘要

### 简介

有时，您需要根据共同变量的值，将两个或多个数据集中的数据合并到新数据集中的单个观察值中。当数据源没有共同结构时，您可以使用查找表来匹配它们。

### 使用多维数组

当查找操作取决于多个数值因素时，您可以使用多维数组。您可以使用 ARRAY 语句创建数组。ARRAY 语句定义一组您计划作为一组处理的元素。

### 使用存储的数组值

在某些情况下，您可能需要将数组值存储在 SAS 数据集中，而不是在 ARRAY 语句中加载它们。在以下情况下，应将数组值存储在 SAS 数据集中：

- 数组中值太多，不易轻松初始化
- 值经常更改
- 相同的值在许多程序中使用

使用存储数组值的第一步是在目标数据集中创建一个数组来保存这些值。下一步是加载数组元素。完成此任务的一种方法是在 DO 循环中加载数组。最后一步是读取其他源数据集中存储的实际值。

### 使用 PROC TRANSPOSE

当数据集的方向不同时，TRANSPOSE 过程也可用于匹配数据。PROC TRANSPOSE 通过重构 SAS 数据集中的值来创建输出数据集，从而将所选变量转置为观察值。然后可以将转置（输出）数据集与其他数据集合并，以匹配数据。

输出数据集包含多个默认变量。

- _NAME_ 是 PROC TRANSPOSE 创建的默认变量名，用于标识输出数据集中每个观察值的值的来源。该变量是字符型变量，其值为从输入数据集转置而来的变量名。要覆盖默认名称，请使用 NAME= 选项。
- 其余转置变量默认命名为 COL1...COLn。要覆盖默认名称，请使用 PREFIX= 选项。

### 合并转置的数据集

您可能需要将 BY 语句与 PROC TRANSPOSE 一起使用，以便正确构建用于合并的数据。对于每个 BY 组，PROC TRANSPOSE 为其转置的每个变量创建一个观察值。BY 变量本身不转置。为了构建用于合并的数据，您可能还需要对输出数据集进行排序。任何其他源数据集也可能需要重新组织和排序。当数据结构正确时，即可合并数据集。

## 将哈希对象用作查找表

从 SAS 9 开始，哈希对象可用于 DATA 步。哈希对象提供了一种高效、便捷的机制，用于快速数据存储和检索。

哈希对象类似于带有行和列的表；它包含键组件和数据组件。与使用一系列连续整数来寻址数组元素的数组不同，哈希对象可以使用任何数值和字符值的组合作为地址。

哈希对象是 DATA 步组件选项。组件对象是由属性和方法组成的数据元素。要在 SAS 程序中使用 DATA 步组件对象，必须首先声明并创建（实例化）该对象。在定义哈希对象的键变量和数据变量后，可以从硬编码值或 SAS 数据集加载变量。

您使用 FIND 方法调用的返回码，该返回码是一个数值。该值指定方法是否成功。值为 0 表示方法成功。非零值表示方法失败。返回码变量的值可用于条件逻辑，以确保 FIND 方法在哈希对象中找到了与 PDV 中的 KEY 值匹配的 KEY 值。

## 语法

### 使用多维数组

```
LIBNAME libref 'SAS-data-library';
DATA libref.sas-data-set(DROP=variable(s));
ARRAY array-name {rows,cols,...} <$> <length>
<array-elements><(initial values)>;
SET <SAS-data-set(s)><(data-set-options(s))><options>;
variable=expression;
variable=array-name {rows,cols,...};
RUN;
```

### 使用存储的数组值

```
LIBNAME libref 'SAS-data-library';
DATA libref.sas-data-set;
ARRAY array-name1 {rows,cols,...} <$> <length>
array-elements><(initial values)>;
IF expression THEN DO index-variable=specification;
SET <SAS-data-set(s)><(data-set-options(s))><options>;
ARRAY array-name2 {rows,cols,...} <$> <length>
<array-elements><(initial values)>;
DO index-variable=specification;
array-name1 {rows,cols,...}=array-name2 {rows,cols,...};
END;
END;
RUN;
```

### 使用 PROC TRANSPOSE 和合并

```
LIBNAME libref 'SAS-data-library';
PROC TRANSPOSE <DATA=input-data-set>
<OUT=output-data-set>
<NAME=name>
<PREFIX=prefix>;
BY <DESCENDING> variable-1
<...DESCENDING>variable-n <NOTSORTED>;
RUN;
```

```
PROC SORT;
BY <DESCENDING> variable-1
<...DESCENDING>variable-n>;
RUN;
```

```
DATA libref.sas-data-set;
SET <SAS-data-set(s)><(data-set-option(s))>> <options>;
LENGTH variable(s)<$> length;
variable=expression;
variable=expression;
RUN;
```

```
PROC SORT;
BY <DESCENDING> variable-1 <...DESCENDING>variable-n>;
RUN;
```

```
DATA libref.sas-data-set;
MERGE SAS-data-set-1 <(data-set-options)>
SAS-data-set-2 <(data-set-options)>;
BY <DESCENDING> variable-1 <...DESCENDING>variable-n>;
RUN;
```

### 将哈希对象用作查找表

```
DATA libref.sas-data-set;
IF expression THEN statement;
DECLARE object variable <(argument_tag-1: value-1<,...argument_tag-n: value-n>);
variable = _NEW_object<(argument_tag-1: value-1<,...argument_tag-n: value-n>);
object.DEFINEKEY('keyname-1'<...,'keyname-n'>);
object.DEFINEDATA('datavarnname-1'<...,'datavarnname-n'>);
object.DEFINEDONE();
CALL MISSING(varname1<, varname2, ...>);
object.ADD(KEY:keyvalue-1<,...KEY:keyvalue-n>,DATA:datavalue-1 ...,DATA:datavalue-n>);
END;
SET <SAS-data-set(s)><(data-set-options(s))> <options>;
object.FIND(<KEY:keyvalue-1<,...KEY:keyvalue-n>>);
RUN;
```

