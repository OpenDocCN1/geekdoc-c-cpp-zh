

变量减1，得到的值为5、4、3、2和1。以下简短示例向您展示语法。

```
DO index-variable=5 to 1 by -1;
...more SAS statements...
END;
```

当使用负数BY子句值时，起始值必须始终大于结束值，以便在每次迭代期间减少索引变量。

```
DO index-variable=5 to 1 by -1;
...more SAS statements...
END;
```

## 指定一系列项目

您还可以通过列出一系列项目来指定DO循环执行的次数。

```
Syntax, DO loop with a variable list:
DO index-variable=value1, value2, value3...;
...more SAS statements...
END;
values can be character or numeric.
```

当DO循环执行时，它对系列中的每个项目执行一次。索引变量等于当前项目的值。必须使用逗号分隔系列中的项目。

要列出系列中的项目，必须按语法所示指定以下之一：

- 所有数值。
  ```
  DO index-variable=2,5,9,13,27;
  ...more SAS statements...
  END;
  ```

- 所有字符值，均用引号括起来。
  ```
  DO index-variable='MON', 'TUE', 'WED', 'THU', 'FRI';
  ...more SAS statements...
  END;
  ```

- 所有变量名。索引变量采用指定变量的值。
  ```
  DO index-variable=win,place,show;
  ...more SAS statements...
  END;
  ```

变量名必须表示全部数值或全部字符值。不要将变量名用引号括起来。

## 嵌套DO循环

### 缩进和嵌套DO组

您可以将DO组嵌套到任何级别，就像嵌套IF-THEN/ELSE语句一样。

注意：系统的内存功能可能会限制您可以使用的嵌套DO语句的数量。

以下是嵌套DO组的示例结构：

```
do;
...more SAS statements...;
    do;
    ...more SAS statements...;
    do;
    ...more SAS statements...;
    end;
    end;
end;
```

提示：将DO组中的语句缩进是良好的做法，如上述语句所示，以便其位置指示嵌套级别。

### 示例：嵌套DO循环

迭代DO语句可以在DO循环中执行。将一个DO循环放在另一个DO循环中称为嵌套。

```
do i=1 to 20;
...more SAS statements...
    do j=1 to 10;
    ...more SAS statements...
    end;
...more SAS statements...
end;
```

以下DATA步骤计算一年期投资的价值，年利率为7.5%，按月复利。

```
data work.earn;
Capital=2000;
do month=1 to 12;
Interest=capital*(.075/12);
capital+interest;
end;
run;
```

假设每年向投资中追加相同金额的资本，持续20年。新程序必须对20年中的每个月进行计算。为此，您可以将每月计算包含在另一个执行20次的DO循环中。

```
data work.earn;
do year=1 to 20;
Capital+2000;
do month=1 to 12;
Interest=Capital*(.075/12);
capital+interest;
end;
end;
run;
```

在外部DO循环的每次迭代期间，资本将额外增加2,000，嵌套DO循环执行12次。

```
data work.earn;
do year=1 to 20;
Capital+2000;
do month=1 to 12;
Interest=Capital*(.075/12);
capital+interest;
end;
end;
run;
```

请记住，为了使嵌套DO循环正确执行，必须执行以下操作：

- 在每个迭代DO语句中分配唯一的索引变量名。

```
data work.earn;
do year=1 to 20;
Capital+2000;
do month=1 to 12;
Interest=Capital*(.075/12);
capital+interest;
end;
end;
run;
```

- 用END语句结束每个DO循环。

```
data work.earn;
do year=1 to 20;
Capital+2000;
do month=1 to 12;
Interest=Capital*(.075/12);
capital+interest;
end;
end;
run;
```

如上所示，缩进每个DO循环中的语句，更容易管理嵌套DO循环。

## 迭代处理数据集中的观测值

之前的DATA步骤示例使用DO循环从DATA步骤的一次迭代中生成一个或多个观测值。也可以编写一个读取数据集并使用输入数据集中的变量来计算新变量值的DATA步骤。

SAS数据集Work.CDRates包含多家机构提供的定期存款（CD）利率。

假设您想比较每张CD在到期时以5,000美元投资能赚取多少。以下DATA步骤创建一个新数据集Work.Compare，其中包含新增变量Investment。

```
data work.compare(drop=i);
set work.cdrates;
Investment=5000;
do i=1 to years;
   investment=rate*investment;
end;
run;
proc print data=work.compare;
run;
```

索引变量仅用于执行DO循环，因此它从新数据集中删除。请注意，数据集变量Years在迭代DO语句中用作停止值。因此，DO循环执行的次数由Years的当前值指定。

DATA步骤的每次迭代期间会发生以下情况：

- 从Work.CDRates读取一个观测值。
- 将值5000赋给变量Investment。
- DO循环根据Years的当前值执行。
- Investment的值递增（每次DO循环执行时），使用Rate的当前值。

在DATA步骤的第一次迭代结束时，第一个观测值被写入Work.Compare数据集。控制返回到DATA步骤的顶部，并从Work.CDRates读取下一个观测值。这些步骤对Work.CDRates中的每个观测值重复。生成的数据集包含从Work.CDRates读取的所有观测值的计算Investment值。

**图 11.3** HTML输出：Work.Compare数据集

| 观测值 | 机构 | 利率 | 年限 | 投资额 |
|---|---|---|---|---|
| 1 | MBNA America | 0.0817 | 5 | 7404.64 |
| 2 | Metropolitan Bank | 0.0814 | 3 | 6323.09 |
| 3 | Standard Pacific | 0.0806 | 4 | 6817.57 |

## 有条件地执行DO循环

### 概述

迭代DO语句为DO循环指定固定次数的迭代。但是，有时您希望执行DO循环直到达到某个条件或在条件存在时执行，但不知道需要多少次迭代。

假设您想计算投资达到50,000美元所需的年数。在以下DATA步骤中，使用迭代DO语句不合适，因为您正在尝试确定Capital达到50,000美元所需的迭代次数。

```
data work.invest;
do year=1 to 2;
Capital+2000;
capital=capital*.10;
end;
run;
```

DO WHILE和DO UNTIL语句使您能够根据条件为真或假来执行DO循环。

### 使用DO UNTIL语句

DO UNTIL语句执行DO循环，直到表达式变为真。

```
Syntax, DO UNTIL statement:

DO UNTIL(expression);
...more SAS statements...

END;

expression is a valid SAS expression enclosed in parentheses.
```

表达式直到循环底部才被求值。因此，DO UNTIL循环至少执行一次。当表达式被求值为真时，DO循环停止。

假设您想知道，如果每年向年利率为10%的账户存入2,000美元，需要多少年才能赚取50,000美元。以下DATA步骤使用DO UNTIL语句执行计算，直到达到50,000美元。DO循环的每次迭代表表一年。

```
data work.invest;
do until(capital=50000);
capital+2000;
capital=capital*.10;
Year+1;
end;
run;
```

DO循环的每次迭代期间会发生以下情况：

- 向Capital的值添加2000，以反映每年2,000美元的存款。
- 向Capital添加10%的利息。
- Year的值递增1。

因为DO UNTIL语句中没有索引变量，变量Year在求和语句中创建以计算DO循环的迭代次数。该程序生成一个包含以下所示单个观测值的数据集。要累积超过50,000美元的资本，需要13年（以及13次DO循环迭代）。

**图 11.4** SAS数据集Work.Invest。累积超过50,000美元

| | 资本 | 年份 |
|---|---|---|
| 1 | 53949.97 | 13 |

### 使用DO WHILE语句

与DO UNTIL语句类似，DO WHILE语句有条件地执行DO循环。您可以使用DO WHILE语句在表达式为真时执行DO循环。

```
Syntax, DO WHILE statement:
DO WHILE(expression);
...more SAS statements...
END;
expression is a valid SAS expression enclosed in parentheses.
```

DO UNTIL和DO WHILE语句之间的一个重要区别是，DO WHILE表达式在DO循环顶部求值。如果第一次求值时表达式为假，则DO循环永远不会执行。例如，在以下程序中，DO循环不执行，因为Capital的值最初为零，小于50,000。

```
data work.invest;
do while(Capital<=50000);
   capital+2000;
   capital=capital*.10;
   Year+1;
end;
run;
```

假设您还想将投资资本的年限限制在10年。您可以将UNTIL或WHILE表达式添加到迭代DO语句中，以进一步控制迭代次数。此迭代DO语句使您能够执行DO循环，直到Capital大于或等于50000，或直到DO循环执行10次，以先发生者为准。

```
data work.invest;
do year=1 to 10 until (Capital>=50000);
   capital+2000;
   capital=capital*.10;
end;
run;

