

### 代码 3.1 算术运算符示例

```
a = 5
b = 2
print(a + b)  # 7
print(a - b)  # 3
print(a * b)  # 10
print(a / b)  # 2.5
print(a // b) # 2
print(a % b)  # 1
print(a ** b) # 25
```

让我们看另一个示例：

### 代码 3.2 算术运算符示例

```
# Addition
x = 3 + 4
print(x) # Output: 7

# Subtraction
x = 3 - 4
print(x) # Output: -1

# Multiplication
x = 3 * 4
print(x) # Output: 12

# Division
x = 3 / 4
print(x) # Output: 0.75

# Modulus
x = 7 % 3
print(x) # Output: 1

# Exponentiation
x = 3 ** 4
print(x) # Output: 81

# Floor division
x = 7 // 3
print(x) # Output: 2
```

还需要注意的是，Python 在评估算术表达式时遵循运算顺序（PEMDAS）。

PEMDAS 代表括号、指数、乘法和除法、加法和减法。这是 Python（以及大多数其他编程语言和数学系统）评估表达式中算术运算的顺序。

- 1. 括号：括号内的表达式首先被评估。
- 2. 指数：接下来进行指数运算（即乘幂）。
- 3. 乘法和除法（从左到右）：接下来从左到右执行这些运算。
- 4. 加法和减法（从左到右）：最后从左到右执行这些运算。

## 3.1.2 比较运算符

比较运算符是任何编程语言的重要组成部分，Python 也不例外。这些运算符允许你比较值并确定它们之间的关系。比较的结果是一个布尔值，即 True 或 False，可用于在代码中做出决策。在 Python 中，可用的比较运算符有：“==”（等于）、“!=”（不等于）、“>”（大于）、“<”（小于）、“>=”（大于或等于）和“<=”（小于或等于）。这些运算符可用于比较数字、字符串甚至对象。需要注意的是，使用比较运算符是编程的基本方面，了解如何正确使用它们对于编写高效有效的代码至关重要。

### 表 3.2：比较运算符

| 运算符 | 含义 | 示例 | 结果 |
| :--- | :--- | :--- | :--- |
| == | 等于 | 3 == 2 | False |
| != | 不等于 | 3 != 2 | True |
| > | 大于 | 3 > 2 | True |
| < | 小于 | 3 < 2 | False |
| >= | 大于或等于 | 3 >= 2 | True |
| <= | 小于或等于 | 3 <= 2 | False |

这些运算符根据比较结果返回布尔值（True 或 False）。以下是使用这些运算符的一些示例：

### 代码 3.3 比较运算符示例

```
# Equal to
x = 3
y = 4
print(x == y) # Output: False

# Not equal to
x = 3
y = 4
print(x != y) # Output: True

# Greater than
x = 3
y = 4
print(x > y) # Output: False

# Less than
x = 3
y = 4
print(x < y) # Output: True

# Greater than or equal to
x = 3
y = 4
print(x >= y) # Output: False

# Less than or equal to
x = 3
y = 4
print(x <= y) # Output: True
```

## 3.1.3 赋值运算符

在 Python 中，赋值运算符是“=”符号。它用于将值赋给变量。例如，在语句“x = 5”中，变量“x”被赋值为 5。除了基本赋值运算符外，还有其他一些赋值运算符，可用于在单个语句中执行操作并将结果赋给变量。

例如：

### 代码 3.4 赋值运算符示例

```
x = 10
y = 5
z = x + y
```

在上面的示例中，变量 x 被赋值为 10，y 被赋值为 5，z 被赋值为 x + y 的值，即 15。下表总结了 Python 中的各种赋值运算符、其对应功能以及使用示例和变量的结果值：

### 表 3.3：赋值运算符

| 运算符 | 含义 | 示例 | 结果 |
| :--- | :--- | :--- | :--- |
| = | 基本赋值：将值赋给变量 | x = 5 | x = 5 |
| += | 加且赋：将右侧加到左侧变量并将结果赋给变量 | x += 5 | x = x + 5 |
| -= | 减且赋：从左侧变量减去右侧并将结果赋给变量 | x -= 5 | x = x - 5 |
| *= | 乘且赋：将左侧变量乘以右侧并将结果赋给变量 | x *= 5 | x = x * 5 |
| /= | 除且赋：将左侧变量除以右侧并将结果赋给变量 | x /= 5 | x = x / 5 |
| //= | 地板除且赋：对左侧变量执行地板除以右侧并将结果赋给变量 | x //= 5 | x = x // 5 |
| %= | 取模且赋：计算左侧变量除以右侧的余数并将结果赋给变量 | x %= 5 | x = x % 5 |
| **= | 幂且赋：将左侧变量乘以右侧的幂并将结果赋给变量 | x **= 5 | x = x ** 5 |
| &= | 按位与且赋：对左侧变量执行按位与右侧的与运算并将结果赋给变量 | x &= 5 | x = x & 5 |
| ^= | 按位异或且赋：对左侧变量执行按位异或右侧并将结果赋给变量 | x ^= 5 | x = x ^ 5 |
| >>= | 按位右移且赋：对左侧变量执行按位右移右侧并将结果赋给变量 | x >>= 5 | x = x >> 5 |
| <<= | 按位左移且赋：对左侧变量执行按位左移右侧并将结果赋给变量 | x <<= 5 | x = x << 5 |

需要注意的是，运算符右侧必须是一个可计算出值的有效表达式。此外，上表旨在让你了解正在执行的操作和结果值，但在实际操作中，你需要先将值赋给变量，然后再执行操作。

## 3.1.4 逻辑运算符

在 Python 中，逻辑运算符是 and、or 和 not。这些运算符允许你创建布尔表达式，其结果为 True 或 False。最常见的逻辑运算符如下：

- and：如果两个表达式都为真，则返回 True，否则返回 False
- or：如果至少一个表达式为真，则返回 True，否则返回 False
- not：如果表达式为假，则返回 True，否则返回 False

以下是每个运算符的示例：

### 代码 3.5 and、or 和 not 运算符示例

```
# and operator
if (x > 0) and (x < 10):
    print("x is a positive single-digit number.")
# or operator
if (x < 0) or (x > 10):
    print("x is a negative number or a number greater than 10.")
# not operator
if not (x == y):
    print("x is not equal to y.")
```

and 运算符在其两侧的表达式都为 True 时返回 True，否则返回 False。

or 运算符在其两侧的任一表达式为 True 时返回 True，否则返回 False。

not 运算符对其后表达式的布尔值取反。因此，如果表达式为 True，not 会将其变为 False；如果表达式为 False，not 运算符会将其变为 True。

让我们通过一个示例来理解，该示例展示了在 Python 中使用 and、or 和 not 运算符进行不同逻辑操作的结果，如表所示。

### 表 3.4：逻辑运算符

| 表达式 | 结果 |
| :--- | :--- |
| True and True | True |
| True and False | False |
| False and False | False |
| True or True | True |
| True or False | True |
| False or False | False |
| not True | False |
| not False | True |

你还可以在表达式中组合多个逻辑操作，例如：我们有两个变量 x 和 y，如表所示。

