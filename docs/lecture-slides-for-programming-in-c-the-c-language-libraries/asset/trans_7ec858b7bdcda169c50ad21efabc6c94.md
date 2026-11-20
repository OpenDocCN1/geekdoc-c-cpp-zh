

## Expressions

- 表达式是运算符和操作数的序列，用于指定计算。
- 表达式有一个类型，如果类型不是 void，则有一个值。
- 常量表达式是可以在编译时求值的表达式（例如，1 + 1）。
- 示例：

```cpp
int x = 0;
int y = 0;
int* p = &x;
double d = 0.0;
// Evaluate some
// expressions here.
```

| Expression | Type | Value |
| :--- | :--- | :--- |
| x | int | 0 |
| y = x | int & | 对 y 的引用 |
| x + 1 | int | 1 |
| x * x + 2 * x | int | 0 |
| y = x * x | int & | 对 y 的引用 |
| x == 42 | bool | false |
| *p | int & | 对 x 的引用 |
| p == &x | bool | true |
| x > 2 * y | bool | false |
| std::sin(d) | double | 0.0 |

| Expression | Fully-Parenthesized Expression |
| --- | --- |
| `a + b + c` | `((a + b) + c)` |
| `a = b = c` | `(a = (b = c))` |
| `c = a + b` | `(c = (a + b))` |
| `d = a && !b || c` | `(d = ((a && (!b)) || c))` |
| `++*p++` | `(++(*(p++)))` |
| `a | ~b & c ^ d` | `(a | (((~b) & c) ^ d))` |
| `a[0]++ + a[1]++` | `(((a[0])++) + ((a[1])++))` |
| `a + b * c / d % -g` | `(a + (((b * c) / d) % (-g)))` |
| `++p[i]` | `(++(p[i]))` |
| `--*++p` | `(--(*(++p)))` |
| `a += b += c += d` | `(a += (b += (c += d)))` |
| `z = a == b ? ++c : --d` | `(z = ((a == b) ? (++c) : (--d)))` |

- 逻辑与运算符（即 &&）：
  - 从左到右结合
  - 如果两个操作数都为真，则结果为真，否则为假
  - 如果第一个操作数为假，则 *不求值* 第二个操作数（针对内置逻辑与运算符的情况）

- 逻辑或运算符（即 ||）：
  - 从左到右结合
  - 如果任一操作数为真，则结果为真，否则为假
  - 如果第一个操作数为真，则 *不求值* 第二个操作数（针对内置逻辑或运算符的情况）

- 示例：

```cpp
int x = 0;
bool b = (x == 0 || ++x == 1);
// b equals true; x equals 0
b = (x != 0 && ++x == 1);
// b equals false; x equals 0
```

- 上述行为称为短路求值

## The static_assert Statement

- `static_assert` 允许在编译时测试布尔条件
- 用于测试代码的合理性或测试代码所做假设的有效性
- `static_assert` 有两个参数：
  - 1 布尔常量表达式（要测试的条件）
  - 2 字符串字面量，用于在布尔表达式不为真时打印的错误消息
- 第二个参数是可选的
- 静态断言失败会导致编译错误
- 示例：

```cpp
static_assert(sizeof(int) >= 4, "int is too small");
static_assert(1 + 1 == 2, "compiler is buggy");
```

- `sizeof` 运算符用于查询对象或对象类型的大小（即所需的存储量）
- 对于对象类型 T，`sizeof(T)` 以字节为单位返回 T 的大小（例如，`sizeof(int)`、`sizeof(int[10])`）
- 对于表达式 e，`sizeof e` 以字节为单位返回保存 e 结果所需的对象大小（例如，`sizeof(&x)`，其中 x 是某个对象）
- `sizeof(char)`、`sizeof(signed char)` 和 `sizeof(unsigned char)` 保证为 1
- 字节至少为 8 位（通常正好为 8 位，除非在更异域的平台上）

- 对象类型可以对该类型对象的起始地址有限制，称为对齐要求
- 对于给定的对象类型 T，类型 T 对象的起始地址必须是 N 字节的整数倍，其中整数 N 称为类型的对齐
- 对齐为 1 对应于没有对齐限制（因为对象的起始地址可以是内存中的任何地址）
- 对齐为 2 限制对象的起始地址必须是偶数（即 2 的整数倍）
- 出于效率原因和由于硬件施加的限制，特定类型的对齐可能大于 1
- `alignof` 运算符用于查询类型的对齐
- 对于对象类型 T，`alignof(T)` 返回用于此类型对象的对齐
- `alignof(char)`、`alignof(signed char)` 和 `alignof(unsigned char)` 保证为 1
- 大小大于 1 的基本类型通常具有大于 1 的对齐

- 声明变量时，可以使用 alignas 说明符指定其在内存中的对齐

- 示例：

```cpp
alignas(4096) static char x[8192];
static_assert(alignof(x) == 4096);
// x is aligned on 4096-byte boundary
alignas(double) float f;
static_assert(alignof(f) == alignof(double));
// f has same alignment as double
```

- constexpr 限定符表示对象具有常量表达式的值（即可以在编译时求值）
- constexpr 意味着 const（但反之不一定成立）
- 以下定义 x 为类型为 const int、值为 42 的常量表达式：
  constexpr int x = 42;

- 示例：

```cpp
constexpr int x = 42;
int y = 1;
x = 0; // ERROR: x is const
const int& x1 = x; // OK
const int* p1 = &x; // OK
int& x2 = x; // ERROR: x const, x2 not const
int* p2 = &x; // ERROR: x const, *p2 not const
int a1[x]; // OK: x is constexpr
int a2[y]; // ERROR: y is not constexpr
```

## Section 2.3.4

### 控制流构造：选择和循环

- 允许条件执行代码

- 语法形式为：

```
if (expression)
statement1
else
statement2
```

- 如果表达式 expression 为真，则执行语句 statement1；否则，执行语句 statement2

- 可以省略 else 子句，从而得到更简单的形式：

```
if (expression)
statement1
```

- 可以使用类似下面的构造来基于多个条件进行条件执行：

```
if (expression1)
statement1
else if (expression2)
statement2
...
else
statementn
```

- 在 if 的分支中包含多个语句时，必须使用花括号将语句分组为单个语句

```
if (expression) {
    statement1,1
    statement1,2
    statement1,3
    ...
} else {
    statement2,1
    statement2,2
    statement2,3
    ...
}
```

- 即使不需要，也建议始终包含花括号，因为这可以避免以后在 if 分支中添加更多语句时忘记添加括号而导致的潜在错误

- if 语句可以包含初始化器：

```cpp
if (initializer; expression)
    statement1;
else
    statement2;
```

- 上述构造等价于：

```cpp
{
    initializer;
    if (expression)
        statement1;
    else
        statement2;
}
```

- 如果 if 语句中的条件是常量表达式，可以在 **if** 关键字后添加 **constexpr** 关键字，从而产生所谓的 **constexpr**-if 语句
- **constexpr**-if 语句在编译时求值，未选中的 if 语句分支会被丢弃

### 带 else 子句的示例：

```cpp
int x = someValue;
if (x % 2 == 0) {
  std::cout << "x is even\n";
} else {
  std::cout << "x is odd\n";
}
```

### 不带 else 子句的示例：

```cpp
int x = someValue;
if (x % 2 == 0) {
  std::cout << "x is divisible by 2\n";
}
```

### 测试多个条件的示例：

```cpp
int x = someValue;
if (x > 0) {
  std::cout << "x is positive\n";
} else if (x < 0) {
  std::cout << "x is negative\n";
} else {
  std::cout << "x is zero\n";
}
```

### 带初始化器的示例：

```cpp
int execute_command();
if (int ret = execute_command(); ret == 0) {
    std::cout << "command successful\n";
} else {
    std::cout << "command failed with status " <<
        ret << '\n';
}
```

### constexpr-if 语句示例：

```cpp
constexpr int x = 10;
if constexpr (x < 0) {
    std::cout << "negative\n";
} else if constexpr(x > 0) {
    std::cout << "positive\n";
} else {
    std::cout << "zero\n";
}
```

## The switch Statement

### switch 语句

- 允许基于整数/枚举值的条件执行代码

- 语法形式为：

```
switch (expression) {
  case const_expr1:
    statements1
  case const_expr2:
    statements2
  ...
  case const_exprn:
    statementsn
  default:
    statements
}
```

- expression 是整数或枚举类型的表达式，或可隐式转换为该类型的表达式；const_expr_i 是转换/提升后与 expression 类型相同的常量表达式
- 如果 expression 等于 const_expr_i，则跳转到 statements_i 的开头；如果 expression 对于任何 i 都不等于 const_expr_i，则跳转到 statements 的开头
- 然后，继续执行语句，直到遇到 break 语句

