

可以通过以下更改修改函数的返回类型：

```sql
SQL> CREATE OR REPLACE FUNCTION add_avatar
2   ( pv_avatar_name VARCHAR2 ) RETURN NUMBER IS
   ...
6   lv_retval   NUMBER := 0;
7   BEGIN
   ...
13   /* Reset return value to true for complete. */
14   lv_retval := 1;
15   RETURN lv_retval;
16   END;
17   /
```

第 2 行将函数的返回类型更改为 NUMBER。第 6 行将局部返回变量的初始值设置为 0，这通常表示假值。第 14 行将其重置为 1，这作为我们的真值。

现在可以从 SQL SELECT 语句中调用修改后的悲观函数，如下所示：

```sql
SQL> SELECT CASE
2          WHEN add_avatar('Firebender') = 1 THEN 'Success' ELSE 'Failure'
3       FROM   DUAL
4       /
```

第 2 行在插入 Firebender 值后返回 Success 字符串。这是自治函数的一项非常强大的功能，当将此类查询封装在视图中时，它会变得更加强大。

## 递归函数

使用递归函数是解决某些复杂问题（例如高级解析）的有用工具。递归函数通过调用自身的一个或多个副本来收敛于结果，从而解决问题。递归函数回顾过去，而非递归函数展望未来。递归函数是按值传递函数的一种特殊形式。

非递归程序接受一些参数并开始处理，通常在循环中，直到获得结果。这意味着它们从某个东西开始，通过应用一组规则或评估来处理它，直到找到结果。这意味着非递归程序是向前在时间中解决问题。

递归函数具有基本情况和递归情况。基本情况是预期的结果。递归情况应用一个包含对同一函数的一个或多个回调的公式。一次递归调用称为线性或直线递归。进行两个或多个递归调用的递归情况是非线性的。线性递归比非线性递归快得多，递归调用越多，处理成本越高。递归函数仅在基本情况未满足时才使用递归情况。当递归函数调用返回基本情况值时，即找到结果。这意味着递归程序单元是向后在时间中解决问题，或一次递归接一次递归。

求解阶乘结果是线性递归的经典问题。以下函数返回任何数字的阶乘值：

```sql
SQL> CREATE OR REPLACE FUNCTION factorial
2   ( n BINARY_DOUBLE ) RETURN BINARY_DOUBLE IS
3   BEGIN
4   IF n < 1 THEN
5   RETURN 1;
6   ELSE
7   RETURN n * factorial(n - 1);
8   END IF;
9   END factorial;
10 /
```

当 IF 语句解析为 true 时，满足基本情况。递归情况仅对同一函数进行一次调用。潜在地，递归情况可以多次调用，直到它也返回基本情况值 1。然后，它沿着递归调用树向上回溯，直到第一次调用找到答案。

斐波那契数更难推导，因为它们在每个递归级别都需要两个递归调用。当递归程序进行两个或多个由运算符分隔的调用时，它是非线性的。之所以非线性，有两个原因：

- 数学运算符的优先级低于函数调用。这意味着函数始终首先被调用，然后其他运算符才执行各自的功能。

- 每个递归调用可能会生成零个或两个递归函数调用。线性递归在每个递归级别调用一个副本，而非线性递归在任何递归级别调用多个副本。

以下斐波那契函数由于引用标识符（一种专用分隔符，分隔符详情请参见表 4-1）而在数据库中保持标题大小写。毕竟，应该向一位伟大的数学家致敬！

```sql
SQL> CREATE OR REPLACE FUNCTION "Fibonacci"
2   ( n BINARY_DOUBLE ) RETURN BINARY_DOUBLE IS
3   BEGIN
4   /* Set the base case. */
5   IF n < 2 THEN
6   RETURN n;
7   ELSE
8   RETURN fibonacci(n - 2) + fibonacci(n - 1);
9   END IF;
10 END "Fibonacci";
11 /
```

第 6 行和第 8 行都有 RETURN 语句。作为编码实践，这确实是次优的，因为任何函数中都应该只有一个 RETURN 语句。这种设计的替代方案是向函数添加一个局部变量，然后将基本情况或替代情况的结果赋值给该局部变量。

第 8 行上的加法运算符的优先级低于函数调用。因此，左侧的递归调用首先被处理，直到它返回一个表达式。然后，右侧的递归调用被解析为一个表达式。加法在两个递归调用都返回表达式后发生。

调用保留大小写的函数需要一个技巧，如下所示。以下 FibonacciSequence 函数调用 Fibonacci 函数八次，这给了我们经典的斐波那契序列（与丹·布朗的 _《达芬奇密码》_ 中雅克·索涅尔在卢浮宫被西拉斯谋杀时留下的那个序列相同）：

```sql
SQL> CREATE OR REPLACE FUNCTION "FibonacciSequence"
  2  RETURN VARCHAR2 IS
  3  /* Declare an output variable. */
  4  lv_output VARCHAR2 (40);
  5  BEGIN
  6  /* Loop through enough for the Da Vinci Code myth. */
  7  FOR i IN 1..8 LOOP
  8  IF lv_output IS NOT NULL THEN
  9  lv_output := lv_output||', '||LTRIM(TO_CHAR("Fibonacci"(i),'999'));
 10  ELSE
 11  lv_output := LTRIM(TO_CHAR("Fibonacci"(i),'999'));
 12  END IF;
 13  END LOOP;
 14  RETURN lv_output;
 15  END;
 16  /
```

第 9 行和第 11 行获取双精度浮点数并将其格式化为没有前导空格的数字。请注意，双引号只括住函数名，不括住参数列表。这就是调用保留大小写函数名的技巧。第 11 行运行对 Fibonacci 程序的第一次调用，第 9 行用于所有后续调用。第 9 行将结果连接到原始字符串。

可以使用以下语法查询保留大小写的 FibonacciSequence：

```sql
SQL> SELECT "FibonacciSequence"
  2  FROM dual;
```

它产生以下输出：

| 斐波那契序列 |
|-------------------|
| 1, 1, 2, 3, 5, 8, 13, 21 |

此讨论已演示如何实现递归。应当注意，递归非常适合按值传递的函数，因为你只希望返回基本情况。虽然可以使用按引用传递语义调用递归函数，但不应该这样做。递归参数在执行期间不应被更改，因为这会在递归情况中创建突变行为。

当你想要解析字符串或检查语法规则时，应该探索递归。这比试图向前移动字符串要有效得多。

本节已解释如何使用按值传递的函数。下一节在此信息基础上展开，探讨按引用传递的函数。

## 按引用传递的函数

按引用传递的函数可以表现出本章前面讨论过的许多行为。如前所述，它们可以具有 IN、IN OUT 或 OUT 模式参数。IN 模式参数传入一个可以更改但会被完全消耗的值。IN OUT 模式参数传入一个可以更改并以新状态返回的引用。OUT 模式参数不传入任何内容，但可以返回某物。

当你想要执行操作、从函数返回值并更改一个或多个实际参数时，会使用按引用传递的函数。这些函数只能在另一个程序或环境的作用域内操作。SQL*Plus 环境允许你定义会话级变量（也称为绑定变量），在调用这类函数时可以使用它们。你不能将 *字面量*（如日期、数字或字符串）传入定义为 OUT 或 IN OUT 模式的参数中。

PL/SQL 按引用传递的函数由以下六条规则定义：

- 至少一个形式参数必须分别使用 OUT 模式或 IN OUT 模式定义为 *只读* 或 *读写* 变量。

- 所有形式参数都是局部作用域变量，可在函数内部操作期间更改。

- 任何形式参数都可以使用任何有效的 SQL 或 PL/SQL 数据类型。只有参数列表使用 SQL 数据类型的函数才能在 SQL 语句中工作。

- 任何 IN 模式形式参数都可以有默认初始值。

- 形式返回变量可以使用任何有效的 SQL 或 PL/SQL 数据类型，但流水线返回表必须在 SQL 语句中使用。你无法在另一个 PL/SQL 作用域中访问流水线表结果。

- 从 SQL 查询转换为函数的任何系统引用游标都不可写，因此必须通过 IN 模式参数传递。

以下按引用传递的 *计数器* 函数演示了返回更改后的参数变量值和离散返回变量。IN OUT 模式的 *pv_number* 变量提交一个数字，该数字在 *计数器* 函数内部递增。counter 函数的形式返回类型是 VARCHAR2，它包含关于 *pv_number* 参数传入和传出值的消息。

```sql
SQL> CREATE OR REPLACE FUNCTION counter
 2   ( pv_number    IN OUT INTEGER
 3   , pv_increment_by IN    INTEGER DEFAULT 1 )
 4   RETURN VARCHAR2 IS
 5   /* Declare a return value. */
 6   lv_return  VARCHAR2(50) := 'Inbound [';
 7   BEGIN
 8   /* Add inbound value. */
 9   lv_return := lv_return || pv_number || '] ';
10  /* Replace a null value to ensure increment. */
11  IF pv_number IS NOT NULL THEN
12    pv_number := pv_number + pv_increment_by;
13  ELSE
14

```

