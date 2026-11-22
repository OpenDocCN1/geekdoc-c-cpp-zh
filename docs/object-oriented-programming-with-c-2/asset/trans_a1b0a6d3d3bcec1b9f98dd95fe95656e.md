

运算符优先级。运算符优先级决定算术表达式的求值顺序，并确保表达式只产生一个值。以下是算术运算符的优先级和结合性。

| 优先级 | 运算符 | 结合性 |
|---|---|---|
| I | 一元 +, 一元 - | 从右到左 |
| II | *, /, % | 从左到右 |
| III | +, - | 从左到右 |

根据运算符优先级规则，上述表达式 a + b * c 的值为 4 + 30 = 34。因为先对 b 和 c 相乘，然后将乘积与 a 相加。

如果算术表达式中有多个同一优先级的运算符，则求值顺序由称为结合性的规则决定。对于算术运算符，它们将从左到右求值。

### 示例

```
int a = 4, b = 12, c = 6, d = 7;
a + b / c * d
```

在上述表达式中，由于同时存在 / 和 *，且它们处于同一优先级，先对 / 求值，然后对 * 求值。之后对 + 求值。因此，该表达式的值为：

```
4 + 12 / 6 * 7
= 4 + 2 * 7
= 4 + 14
= 18
```

然而，我们可以通过使用括号对来重写表达式的默认求值顺序。在这种情况下，括号内的子表达式在求值时被赋予最高优先级。

### 示例

```
int a = 4, b = 5, c = 6;
(a + b) * c
```

在这里，尽管 * 的优先级高于 +，但先对 a 和 b 相加。然后将 c 与和相乘。因此，表达式的结果为：

```
(4 + 5) * 6
= 9 * 6
= 54
```

## 程序 4.3 说明算术运算符的优先级 [一元 +, 一元 -, *, / 和 %]

```
#include <iostream.h>

int main(void)
{
   int a = 4, b = 6, c = 3, d, e, f, g;
   cout << "a=" << a << " b = " << b << " c = " << c << endl;
   d = -a + b * c;
   e = (a + b) * c;
   f = a * b / c;
   g = a * (b / c);
   cout << "\n-a + b * c = " << d << endl;
   cout << "(a + b) * c = " << e << endl;
   cout << "a * b / c = " << f << endl;
   cout << "a * (b / c) = " << g << endl;
   return 0;
}
```

### 输入-输出：

a = 4 b = 6 c = 3

-a + b * c = 14
(a + b) * c = 30
a * b / c = 8
a * (b / c) = 8

### 说明

在程序 4.3 中，语句 d = -a + b * c; 的求值过程如下：

```
d = -4 + 6 * 3       The value of a, i.e., 4 gets negated since the operator unary - enjoys the highest priority.
= -4 + 18            The values of b and c, 6 and 3 respectively are multiplied since the arithmetic operator * is at the next higher level
= 14                 The intermediate results are added and the sum is then assigned to the variable d.
```

语句 e = (a + b) * c; 的求值过程如下：

```
e = (a + b) * c
= (4 + 6) * 3        The sub-expression (4 + 6) gets evaluated first since it is enclosed within a pair of parentheses.
= 10 * 3
e = 30               10 and 3 are then multiplied to produce 30 which is then assigned to the variable e.
```

请注意，在上述表达式中，尽管乘法运算符 * 的优先级高于加法运算符 +，但先执行加法。这是因为子表达式 4 + 6 被括号括起来。

语句 f = a * b / c; 的求值过程如下：

```
f = a * b / c;
= 4 * 6 / 3          The subexpression 4 * 6 gets evaluated first to produce 24 since both * and / are at the same precedence level and the associativity of the operators is from left to right.
= 24 / 3
f = 8                24 is divided by 3 to produce 8, which is then assigned to the variable f.
```

请注意，在上述表达式中，尽管乘法运算符 * 的优先级高于加法运算符 +，但先执行加法。这是因为子表达式 4 + 6 被括号括起来。因此，使用括号重写了优先级规则。

语句 g = a * ( b / c ); 的求值过程如下：

```
g = a * ( b / c );
= 4 * ( 6 / 3 )
= 4 * 2
```

由于子表达式被括号括起来，因此先对子表达式 6/3 求值以产生 2。

g = 8

将 4 和 2 相乘得到 8，然后赋值给变量 g。

请注意，在上述表达式中，尽管乘法运算符 * 和除法运算符 / 处于同一级别且其结合性为从左到右，但先对子表达式 6 / 3 求值。这是因为子表达式被括号括起来。因此，使用括号重写了结合性规则。

## 4.4 关系运算符 [ <, <=, >, >=, ==, != ]

关系运算符用于构建关系表达式，关系表达式用于比较两个量。关系表达式的形式为 operand1 operator operand2，其中 operator 是任何关系运算符。operand1 和 operand2 是被比较的变量、常量或两者的组合。C++ 中关系表达式的值为 1 或 0。1 表示条件为真，0 表示条件为假。关系表达式也称为条件表达式或布尔表达式。

### 示例

```
a < b, a > 10, 5 == 10
```

都是有效的关系表达式。

关系表达式被大量用作决策和分支语句以及循环语句的一部分。我们将在后面看到这一点。关系运算符的详细信息见表 4.2。

### 表 4.2. 关系运算符

| 运算符 | 含义 | 示例 | 值 |
|---|---|---|---|
| < | 小于 | 4 < 5 | 1 |
| <= | 小于或等于 | 4 <= 5 | 1 |
| > | 大于 | 4 > 5 | 0 |
| >= | 大于或等于 | 4 >= 5 | 0 |
| == | 等于 | 4 == 5 | 0 |
| != | 不等于 | 4 != 5 | 1 |

### 程序 4.4 说明关系运算符 [ <, <=, >, >=, ==, != ]

```
#include <iostream.h>
int main(void)
{
    int a, b, c, d, e, f, g, h;
    cout << "Enter two numbers" <<endl;
    cin >> a >> b;
    cout << "a = " << a << " b = " << b << endl;
    c = a < b;
    d = a == b;
    e = a > b;
    f = a <= b;
    g = a >= b;
    h = a != b;
    cout << " a < b = " << c << endl;
    cout << " a == b = " << d << endl;
    cout << " a > b = " << e << endl;
    cout << " a <= b = " << f << endl;
    cout << " a >= b = " << g << endl;
    cout << " a != b = " << h << endl;
    return 0;
}
```

### 输入-输出：

Enter two numbers
5
6
a = 5 b = 6
a < b = 1
a == b = 0
a > b = 0
a <= b = 1
a >= b = 0
a != b = 1

### 说明

在程序 4.4 中，所有赋值语句的形式均为 Result = operand1 relational-operator operand2；在每个语句中，赋值运算符右侧的表达式会被求值，表达式的结果（即 1（真）或 0（假））会被赋值给赋值运算符左侧的变量。

### 4.4.1 关系运算符内的优先级和结合性

| 优先级 | 运算符 | 结合性 |
|---|---|---|
| I | <, <=, >, >= | 从左到右 |
| II | ==, != | 从左到右 |

## 4.5 逻辑运算符 [&&, ||, !]

这些逻辑运算符用于构建复合条件表达式。运算符 && 和 || 用于组合两个条件表达式，! 用于否定一个条件表达式。

### 逻辑 AND (&&) ：使用 && 构建的复合条件表达式的一般形式为：

```
c1 && c2
```

其中 c1 和 c2 是条件表达式。

&& 的工作原理如表 4.3 所示：

| c1 | c2 | c1 && c2 |
|---|---|---|
| T | T | T |
| T | F | F |
| F | - | F |

首先检查 c1。如果 c1 为真，则检查 c2。如果 c2 也为真，则 c1 && c2 求值为真。如果 c2 为假，则 c1 && c2 求值为假（仅当 c1 为真时才检查 c2）。如果 c1 本身为假，则无论 c2 为真还是假（c2 用 – 表示），c1 && c2 均求值为假。

> 注：仅当条件 c1 和 c2 都为真时，结果条件 (c1 && c2) 才为真。否则将为假。

### 逻辑 OR (||) ：使用 || 构建的复合条件表达式的一般形式为：

```
c1 || c2
```

其中 c1 和 c2 是条件表达式。

|| 的工作原理如表 4.4 所示。

| c1 | c2 | c1 || c2 |
|---|---|---|
| T | - | T |
| F | T | T |
| F | F | F |

首先检查 c1。如果 c1 为真，则无论 c2 为真还是假（c2 用 – 表示），c1 || c2 均求值为真。如果 c1 为假，则检查 c2。如果 c2 为真，c1 || c2 求值为真。另一方面，如果 c2 为假，c1 || c2 求值为假。仅当 c1 为假时才检查 c2。

> 注：仅当条件 c1 和 c2 都为假时，结果条件 (c1 || c2) 才为假。否则将为真。

### 逻辑 NOT (!) ：使用 ! 构建的复合条件表达式的一般形式如下：

```
!c
```

其中 c 是测试表达式。! 运算符的工作原理如表 4.5 所示。

