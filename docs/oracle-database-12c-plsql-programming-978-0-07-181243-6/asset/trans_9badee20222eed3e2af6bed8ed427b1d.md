

| X 或 Y | Y 为真 | Y 为假 | Y 为空 |
| :--- | :--- | :--- | :--- |
| X 为真 | 真 | 真 | 真 |
| X 为假 | 真 | 假 | 假 |
| X 为空 | 真 | 假 | 假 |

TABLE 5-5. 包容性真值表—X 或 Y 表达式为 TRUE、FALSE 或 NULL

## IF 语句

IF 语句支持单分支和多分支语句。IF 语句是代码块。它们以起始标识符（或保留字）开始，以结束标识符和分号结束。所有语句块都至少需要一条语句，就像匿名块或命名块一样。

IF 语句用于求解条件。条件可以是任何比较表达式或比较表达式集合，其求解结果为逻辑真或假。你可以比较同一类型的两个文字值或变量。变量实际上可以具有不同的数据类型，只要其中一种类型隐式转换或你显式转换为与另一种类型匹配即可（有关隐式转换图表，请参见第 4 章中的图 4-2）。布尔变量可以替代比较操作。你还可以比较两个函数调用的结果，就像比较两个变量或一个变量与单个函数调用一样，前提是比较返回布尔变量。有效的比较运算符列于表 4-1 和表 5-1 中。

## if-then-else 语句

if-then-else 语句是单分支语句。它求解条件，并在条件满足时立即运行条件后面的代码。if-then-else 语句的原型为

```
IF [NOT] [comparison_expression | boolean_value] [AND | OR]
   true [comparison_expression | boolean_value] THEN
   true_execution_statements
[ELSE
   unmet_condition_statements ]
END IF;
```

你可以使用可选的 NOT（逻辑否定运算符）来检查错误的比较结果。虽然 IF 语句中只有一个 [AND | OR] 子句，但你可以求解的条件数量没有限制。ELSE 块是可选的。没有 ELSE 块的 IF 语句仅在条件满足时执行代码。

在最简单的形式中，以下是一个 if-then 语句。它演示了一个比较两个数字文字值的 if-then 语句：

```
SQL> BEGIN
2   IF 1 = 1 THEN
3      dbms_output.put_line('Condition met!');
4   END IF;
5  END;
6  /
```

请注意，第 2 行比较语句周围的括号不是必需的。与某些要求括号的其他编程语言（例如 JavaScript 和 PHP）相比，这是一种便利。使用布尔变量代替比较操作的等效逻辑是

```
SQL> DECLARE
  2   lv_equal BOOLEAN NOT NULL := TRUE;
  3   BEGIN
  4   IF lv_equal THEN
  5     dbms_output.put_line('Condition met!');
  6   END IF;
  7   END;
  8
  9 /
```

第 4 行使用“惰性”比较，因为它将变量求解为真。一些开发人员认为在 PL/SQL 中使用惰性比较不明智，但我不同意。冗长（或啰嗦）的比较会将第 4 行更改为以下内容，但不会改变结果：

```
4   IF lv_equal = TRUE THEN
```

当你求解返回空值的布尔变量或表达式时，IF 语句不能为真并返回假值。幸运的是，我们在第 2 行声明 lv_equal 变量以不允许空值，并为变量赋予真值。

## 作为表达式的函数调用

当你调用函数时，提供值或变量，函数返回结果。如果函数返回可变长度字符串，则称为字符串表达式，因为它产生字符串作为结果。结果类似于字符串文字值（在第 4 章中介绍）。或者，函数定义可以返回任何其他标量变量数据类型，它们成为产生这些数据类型值的表达式。

以下示例在第 16 行比较单个变量值和表达式返回值（或函数调用返回值）：

```
SQL> DECLARE
  2   -- Declare a local variable.
  3   lv_through_one VARCHAR2(5) := 'Three';
  4
  5   -- Declare a local function.
  6   FUNCTION ordinal (n NUMBER) RETURN VARCHAR2 IS
  7   /* Declare a local table collection type. */
  8   TYPE ordinal_type IS TABLE OF VARCHAR2(5);
  9
  10  /* Declare and initialize collection variable. */
  11  lv_ordinal ORDINAL_TYPE :=
  12  ordinal_type('One','Two','Three','Four');
  13  BEGIN
  14  RETURN lv_ordinal(3);
  15  END;
```

```
15 BEGIN
16 IF lv_thing_one = ordinal(3) THEN
17 dbms_output.put_line('' || ordinal(3) || '' );
18 END IF;
19 END;
20 /
```

比较适用于文字值、变量值和表达式返回值（或函数调用返回值）。lv_thing_one 变量值与 ordinal 函数返回的表达式值相等。程序打印以下内容（前提是已启用 SQL*Plus SERVEROUTPUT 环境变量）：

Three

任何函数调用的返回值都是表达式或运行时值，可以与变量值、文字值或另一个函数调用返回值的内容进行比较。你还可以将函数调用返回值作为调用参数值传递给另一个函数或过程。

你应预期运行时行为，例如接收可能为空值的变量或表达式结果，并在可能的情况下使用 NVL 内置函数来解决这些问题。这样可以避免意外结果。默认行为没问题，前提是你希望程序将空值视为假。

假设将 lv_equal 变量视为伪常量不可接受，因为该变量被动态赋值。这意味着你需要保护 if true 比较操作的行为，可以通过在第 4 行使用 NVL 函数调用来实现，如下所示

```
4 IF NVL(lv_equal,TRUE) THEN
```

NVL 函数保证，当 lv_equal 变量的值为空或假时，回答的问题为真。反过来，我们会提出一个否定问题，例如 if not false，第 4 行的语法如下：

```
4 IF NOT NVL(lv_equal,FALSE) THEN
```

在单分支逻辑中，这效果很好，但在多分支逻辑中，你可能需要在多个地方封装 lv_equal 变量。在多个地方编写解决方案在任何编程语言中都是不好的做法。

处理动态变量时，你有更好的解决方案。在应用业务逻辑之前，当 lv_equal 变量以空值到达时，为其赋予默认值。以下通过将默认值设置为真来实现这一点：

```
4 IF NOT lv_logic = TRUE AND NOT lv_logic = FALSE THEN
5 lv_logic := TRUE;
6 END IF;
```

第 4 行检查两个否定问题，*如果不为真* 和 *如果不为假*。只有当变量的值为空时，这两个问题才同时为真。第 5 行在变量的值为空时赋予真值，这保证了支持业务逻辑的比较逻辑正确求解。

在 SQL*Plus 中启用 SERVEROUTPUT 后（有关说明，请参见附录 A），这些匿名块中的任何一个都将比较求解为真并打印以下内容：

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_199_0.png)

分支方面，你可以构建如下的 if-then-else 语句：

```
SQL> BEGIN
  2   IF 1 = 2 THEN
  3     dbms_output.put_line('Condition met!');
  4   ELSE
  5     dbms_output.put_line('Condition not met!');
  6   END IF;
  7 END;
  8   /
```

匿名块将第 2 行的比较求解为假，并打印 ELSE 块语句。

![](img/c6a9fe25b56d6a929c5823c3d9577ddc_199_1.png)

你可以为这些示例中的文字值支持变量，或使用返回可匹配或可转换数据类型以供比较的函数调用。返回 BOOLEAN 数据类型的单个函数也可以代替布尔示例。

## if-then-elsif-then-else 语句

if-then-elsif-then-else 语句是多分支语句。它求解一系列条件，然后运行第一个成功满足条件后面的代码。它在处理块后退出块，并忽略随后任何成功的求解。

if-then-elsif-then-else 语句的原型为

```
IF [ NOT ] { (comparison_expression | boolean_value) [[AND | OR]
{comparison_expression | boolean_value)] [[AND | OR]
...] THEN
true_if_execution_statements
[ELSIF [NOT] {comparison_expression | boolean_value)] [[AND | OR]
...] THEN
true_elsif_execution_statements ]
[ELSE
all_unmet_condition_statements ]
END IF;
```

你可以使用可选的 NOT 运算符来检查错误的比较。虽然上述原型中只有两个 [AND | OR] 子句，但省略号表明你求解的连词或包容性条件数量没有限制。虽然 ELSE 块是可选的，但如果没有它，则必须满足条件，否则条件块中不执行任何操作。你应始终包含 ELSE 块，即使它只执行一条不执行任何操作的语句（例如 NULL;），因为这会告诉随后维护你代码的任何人，你已考虑到这种可能性。

