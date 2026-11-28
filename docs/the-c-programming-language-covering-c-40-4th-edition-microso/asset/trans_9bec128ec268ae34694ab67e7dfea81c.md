

## 7.9 移位运算符

The `<<` 和 `>>` 运算符用于执行位移位操作。

```
*shift*-expression:
additive-expression
*shift*-expression `<<` additive-expression
*shift*-expression >> additive-expression
```

如果 *shift*-表达式的一个操作数的编译时类型为 `dynamic`，则该表达式将动态绑定（§7.2.2）。在这种情况下，表达式的编译时类型为 `dynamic`，下面描述的解析将在运行时使用具有编译时类型 `dynamic` 的那些操作数的运行时类型进行。

对于形式为 x `<<` count 或 x `>>` count 的操作，将应用二元运算符重载解析（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

在声明重载的移位运算符时，第一个操作数的类型必须始终是包含运算符声明的类或结构，第二个操作数的类型必须始终是 int。

预定义的移位运算符如下所示。

- 左移：

```
int operator `<<`(int x, int count);
uint operator `<<`(uint x, int count);
long operator `<<`(long x, int count);
ulong operator `<<`(ulong x, int count);
```

`<<` 运算符将 x 向左移动下面描述的计算出的位数。

x 结果类型范围之外的高位将被丢弃，剩余位向左移动，低位空位设置为零。

- 右移：

```
int operator `>>`(int x, int count);
uint operator `>>`(uint x, int count);
long operator `>>`(long x, int count);
ulong operator `>>`(ulong x, int count);
```

`>>` 运算符将 x 向右移动下面描述的计算出的位数。

当 x 的类型为 int 或 long 时，x 的低位将被丢弃，剩余位向右移动，如果 x 为非负数，则高位空位设置为零；如果 x 为负数，则设置为 1。

当 x 的类型为 uint 或 ulong 时，x 的低位将被丢弃，剩余位向右移动，高位空位设置为零。

对于预定义运算符，要移动的位数计算如下：

- 当 x 的类型为 int 或 uint 时，移位计数由 count 的低五位给出。换句话说，移位计数从 count & 0x1F 计算得出。

- 当 x 的类型为 long 或 ulong 时，移位计数由 count 的低六位给出。换句话说，移位计数从 count & 0x3F 计算得出。

如果得到的移位计数为零，移位运算符将简单地返回 x 的值。

```
JON SKEET Masking the shift count may be efficient, but it can make for some very confusing behavior:

for (int i = 0; i < 40; i++)
{
    Console.WriteLine(int.MaxValue >> 1);
}

This code prints values that are halved on each iteration—until they cycle back to int.MaxValue after reaching 0.
```

移位操作永远不会导致溢出，并在 checked 和 unchecked 上下文中产生相同的结果。

当 >> 运算符的左操作数为有符号整数类型时，运算符执行算术右移，即将操作数的最高位（符号位）的值传播到高位空位。当 >> 运算符的左操作数为无符号整数类型时，运算符执行逻辑右移，即高位空位始终设置为零。要执行与操作数类型推断相反的操作，可以使用显式转换。例如，如果 x 是 int 类型的变量，则操作 unchecked((int)((uint)x >> y)) 对 x 执行逻辑右移。

## 7.10 关系和类型测试运算符

==、!=、<、>、<=、>=、is 和 as 运算符称为关系和类型测试运算符。

```
relational-expression:
    shift-expression
    relational-expression < shift-expression
    relational-expression > shift-expression
    relational-expression <= shift-expression
    relational-expression >= shift-expression
    relational-expression is type
    relational-expression as type
```

```
equality-expression:
    relational-expression
    equality-expression == relational-expression
    equality-expression != relational-expression
```

`is` 运算符在 §7.10.10 中描述，`as` 运算符在 §7.10.11 中描述。

==、!=、<、>、<= 和 >= 运算符是 *比较运算符*。

如果比较运算符的一个操作数的编译时类型为 `dynamic`，则该表达式将动态绑定（§7.2.2）。在这种情况下，表达式的编译时类型为 `dynamic`，下面描述的解析将在运行时使用具有编译时类型 `dynamic` 的那些操作数的运行时类型进行。

对于形式为 `x op y` 的操作，其中 `op` 是比较运算符，将应用重载解析（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

预定义的比较运算符在以下部分中描述。所有预定义的比较运算符都返回类型为 `bool` 的结果，如下表所示。

| 操作 | 结果 |
| :--- | :--- |
| `x == y` | 如果 `x` 等于 `y`，则为真，否则为假 |
| `x != y` | 如果 `x` 不等于 `y`，则为真，否则为假 |
| `x < y` | 如果 `x` 小于 `y`，则为真，否则为假 |
| `x > y` | 如果 `x` 大于 `y`，则为真，否则为假 |
| `x <= y` | 如果 `x` 小于或等于 `y`，则为真，否则为假 |
| `x >= y` | 如果 `x` 大于或等于 `y`，则为真，否则为假 |

### 7.10.1 整数比较运算符

此处列出了预定义的整数比较运算符：

```
bool operator ==(int x, int y);
bool operator ==(uint x, uint y);
bool operator ==(long x, long y);
bool operator ==(ulong x, ulong y);

bool operator !=(int x, int y);
bool operator !=(uint x, uint y);
bool operator !=(long x, long y);
bool operator !=(ulong x, ulong y);

bool operator <(int x, int y);
bool operator <(uint x, uint y);
bool operator <(long x, long y);
bool operator <(ulong x, ulong y);

bool operator >(int x, int y);
bool operator >(uint x, uint y);
bool operator >(long x, long y);
bool operator >(ulong x, ulong y);

bool operator <=(int x, int y);
bool operator <=(uint x, uint y);
bool operator <=(long x, long y);
bool operator <=(ulong x, ulong y);

bool operator >=(int x, int y);
bool operator >=(uint x, uint y);
bool operator >=(long x, long y);
bool operator >=(ulong x, ulong y);
```

这些运算符中的每一个都比较两个整数操作数的数值，并返回一个 bool 值，指示特定关系是否为真或假。

### 7.10.2 浮点比较运算符

此处列出了预定义的浮点比较运算符：

```
bool operator ==(float x, float y);
bool operator ==(double x, double y);

bool operator !=(float x, float y);
bool operator !=(double x, double y);

bool operator <(float x, float y);
bool operator <(double x, double y);

bool operator >(float x, float y);
bool operator >(double x, double y);

bool operator <=(float x, float y);
bool operator <=(double x, double y);

bool operator >=(float x, float y);
bool operator >=(double x, double y);
```

这些运算符根据 IEEE 754 标准的规则比较操作数：

- 如果任一操作数为 NaN，则除了 `!=` 运算符外，所有运算符的结果均为 `false`，而 `!=` 运算符的结果为 `true`。对于任意两个操作数，`x != y` 始终产生与 `!(x == y)` 相同的结果。但是，当一个或两个操作数为 NaN 时，`<`、`<=`、`>` 和 `>=` 运算符产生的结果与相反运算符的逻辑否定 *not* 相同。例如，如果 `x` 或 `y` 为 `NaN`，则 `x < y` 为 `false`，但 `!(x >= y)` 为 `true`。

- 当两个操作数都不是 NaN 时，运算符根据以下顺序比较两个浮点操作数的值：

```
--< <- -max < ... < -min < -0.0 == +0.0 < +min < ... < +max < +-
```

其中 `min` 和 `max` 分别是给定浮点格式可表示的最小和最大正有限值。此顺序的显著影响如下：

- 负零和正零被视为相等。

- 负无穷被视为小于所有其他值，但等于另一个负无穷。

- 正无穷被视为大于所有其他值，但等于另一个正无穷。

> **PETER SESTOF** 根据 `Object.Equals`，正零和负零也相等，因此由 `Object.GetHashCode` 计算的哈希码也应相等。不幸的是，在所有当前实现中并非如此。

> **JOSEPH ALBAHARI** 两个 NaN 值，虽然根据 `==` 运算符不相等，但根据 `Equals` 方法相等：
> ```
> double x = double.NaN;
> Console.WriteLine(x == x);    // False
> Console.WriteLine(x != x);    // True
> Console.WriteLine(x.Equals(x)); // True
> ```

一般来说，类型的 `Equals` 方法遵循对象必须等于其自身的原则。如果没有此假设，列表和字典将无法运行，因为将无法测试元素成员身份。但是，`==` 和 `!=` 运算符无需遵循此原则。

> **PETER SESTOF** 即使负载不同的 NaN（参见 §7.8.1 上的注释）也通过 `Object.Equals` 相等。

