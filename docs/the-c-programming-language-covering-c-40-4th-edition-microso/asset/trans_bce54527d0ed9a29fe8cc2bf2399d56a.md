
当两个操作数均为 string 类型时，预定义的加法运算符会连接操作数的字符串表示形式。

- 整数加法:

```
int operator +(int x, int y);
uint operator +(uint x, uint y);
long operator +(long x, long y);
ulong operator +(ulong x, ulong y);
```

在 checked 上下文中，如果和超出结果类型的范围，则会引发 System.OverflowException。在 unchecked 上下文中，不会报告溢出，并且会丢弃超出结果类型范围的任何有效高位。

- 浮点数加法:

```
float operator +(float x, float y);
double operator +(double x, double y);
```

和按照 IEEE 754 算术规则计算。下表列出了非零有限值、零、无穷大和 NaN 的所有可能组合的结果。在表中，x 和 y 是非零有限值；z 是 x + y 的结果。如果 x 和 y 幅度相同但符号相反，则 z 为正零。如果 x + y 太大而无法在目标类型中表示，则 z 是与 x + y 符号相同的无穷大。

| | y | +0 | -0 | +∞ | -∞ | NaN |
|---|---|---|---|---|---|---|
| x | z | x | x | +∞ | -∞ | NaN |
| +0 | y | +0 | +0 | +∞ | -∞ | NaN |
| -0 | y | +0 | -0 | +∞ | -∞ | NaN |
| +∞ | +∞ | +∞ | +∞ | +∞ | NaN | NaN |
| -∞ | -∞ | -∞ | -∞ | NaN | -∞ | NaN |
| NaN | NaN | NaN | NaN | NaN | NaN | NaN |

- 十进制加法:

```
decimal operator +(decimal x, decimal y);
```

如果结果值太大而无法在 decimal 格式中表示，则会引发 System.OverflowException。在任何舍入之前，结果的精度是两个操作数精度中较大的一个。

decimal 加法等同于使用 System.Decimal 类型的加法运算符。

- 枚举加法。每个枚举类型隐式提供以下预定义运算符，其中 E 是枚举类型，U 是 E 的基础类型:

```
E operator +(E x, U y);
E operator +(U x, E y);
```

在运行时，这些运算符的求值结果完全等同于 (E)((U)x + (U)y)。

> BILL WAGNER 再次强调，枚举上的加法可能不会产生有效的枚举成员。所有算术运算符均适用此规则。

- 字符串连接:

```
string operator +(string x, string y);
string operator +(string x, object y);
string operator +(object x, string y);
```

这些二元 + 运算符的重载用于执行字符串连接。如果字符串连接的一个操作数为 null，则会替换为空字符串。否则，任何非字符串参数都会通过调用从类型 object 继承的虚拟 ToString 方法转换为其字符串表示形式。如果 ToString 返回 null，则会替换为空字符串。

```
using System;
class Test
{
    static void Main() {
        string s = null;
        Console.WriteLine("s =>" + s + "<"); // Displays s => <
        int i = 1;
        Console.WriteLine("i = " + i); // Displays i = 1
        float f = 1.2300E+15f;
        Console.WriteLine("f = " + f); // Displays f = 1.23E+15
        decimal d = 2.900m;
        Console.WriteLine("d = " + d); // Displays d = 2.900
    }
}
```

字符串连接运算符的结果是一个字符串，由左操作数的字符后跟右操作数的字符组成。字符串连接运算符永远不会返回 null 值。如果没有足够的可用内存来分配结果字符串，则可能会引发 System.OutOfMemoryException。

> JON SKEET 稍微令人惊讶的是，.NET 的 System.String 类型没有针对此情况的 + 运算符重载，直到你考虑到编译器可用的优化，因为它能够查看更多代码。诸如 a+b+c+d 这样的表达式不必产生三个中间字符串：对 String.Concat(a, b, c, d) 的单次调用允许更高效地执行连接。

- 委托组合。每个委托类型隐式提供以下预定义运算符，其中 D 是委托类型:

```
D operator +(D x, D y);
```

当两个操作数均为某个委托类型 D 时，二元 + 运算符执行委托组合。（如果操作数具有不同的委托类型，则会发生绑定时错误。）如果第一个操作数为 null，则操作的结果是第二个操作数的值（即使它也是 null）。否则，如果第二个操作数为 null，则操作的结果是第一个操作数的值。否则，操作的结果是一个新的委托实例，在调用时，它会先调用第一个操作数，然后调用第二个操作数。有关委托组合的示例，请参见 §7.8.5 和 §15.4。由于 System.Delegate 不是委托类型，因此未为其定义 operator +。

## 7.8.5 减法运算符

对于形式为 x - y 的操作，将应用二元运算符重载决议（§7.3.4）来选择特定的运算符实现。操作数将转换为所选运算符的参数类型，结果的类型是运算符的返回类型。

预定义的减法运算符如下所示。这些运算符都用 x 减去 y。

- 整数减法:

```
int operator -(int x, int y);
uint operator -(uint x, uint y);
long operator -(long x, long y);
ulong operator -(ulong x, ulong y);
```

在 checked 上下文中，如果差超出结果类型的范围，则会引发 System.OverflowException。在 unchecked 上下文中，不会报告溢出，并且会丢弃超出结果类型范围的任何有效高位。

- 浮点数减法:

```
float operator -(float x, float y);
double operator -(double x, double y);
```

差按照 IEEE 754 算术规则计算。下表列出了非零有限值、零、无穷大和 NaN 的所有可能组合的结果。在表中，x 和 y 是非零有限值；z 是 x - y 的结果。如果 x 和 y 相等，则 z 为正零。如果 x - y 太大而无法在目标类型中表示，则 z 是与 x - y 符号相同的无穷大。

| | y | +0 | -0 | +∞ | -∞ | NaN |
|---|---|---|---|---|---|---|
| x | z | x | x | -∞ | +∞ | NaN |
| +0 | -y | +0 | +0 | -∞ | +∞ | NaN |
| -0 | -y | -0 | +0 | -∞ | +∞ | NaN |
| +∞ | +∞ | +∞ | +∞ | NaN | +∞ | NaN |
| -∞ | -∞ | -∞ | -∞ | -∞ | NaN | NaN |
| NaN | NaN | NaN | NaN | NaN | NaN | NaN |

- 十进制减法:

```
decimal operator -(decimal x, decimal y);
```

如果结果值太大而无法在 decimal 格式中表示，则会引发 System.OverflowException。在任何舍入之前，结果的精度是两个操作数精度中较大的一个。

decimal 减法等同于使用 System.Decimal 类型的减法运算符。

- 枚举减法。每个枚举类型隐式提供以下预定义运算符，其中 E 是枚举类型，U 是 E 的基础类型:

```
U operator -(E x, E y);
```

该运算符的求值结果完全等同于 (U)((U)x - (U)y)。换句话说，该运算符计算 x 和 y 的序数值之差，结果的类型是枚举的基础类型。

```
E operator -(E x, U y);
```

该运算符的求值结果完全等同于 (E)((U)x - y)。换句话说，该运算符从枚举的基础类型减去一个值，产生一个枚举值。

- 委托移除。每个委托类型隐式提供以下预定义运算符，其中 D 是委托类型:

```
D operator -(D x, D y);
```

当两个操作数均为某个委托类型 D 时，二元 - 运算符执行委托移除。如果操作数具有不同的委托类型，则会发生绑定时错误。如果第一个操作数为 null，则操作的结果是 null。否则，如果第二个操作数为 null，则操作的结果是第一个操作数。否则，两个操作数都表示具有一个或多个条目的调用列表（§15.1），结果是一个新的调用列表，由第一个操作数的列表组成，并从中移除了第二个操作数的条目，前提是第二个操作数的列表是第一个列表的真连续子列表。（要确定子列表相等性，相应的条目将按委托相等运算符（§7.10.8）的方式进行比较。）否则，结果是左操作数的值。在此过程中，任一操作数的列表均不会更改。如果第二个操作数的列表与第一个操作数列表中的多个连续条目子列表匹配，则会移除最右侧的匹配连续条目子列表。如果移除导致列表为空，则结果为 null。例如：

```
delegate void D(int x);

class C
{
    public static void M1(int i) { /* ... */ }
    public static void M2(int i) { /* ... */ }
}

class Test
{
    static void Main() {
        D cd1 = new D(C.M1);
        D cd2 = new D(C.M2);
        D cd3 = cd1 + cd2 + cd2 + cd1; // M1 + M2 + M2 + M1
        cd3 -= cd1; // => M1 + M2 + M2
        cd3 = cd1 + cd2 + cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 -= cd1 + cd2; // => M2 + M1
        cd3 = cd1 + cd2 + cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 -= cd2 + cd2; // => M1 + M1
        cd3 = cd1 + cd2 + cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 -= cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 = cd1 + cd2 + cd2 + cd1; // => M1 + M2 + M2 + M1
        cd3 -= cd1 + cd1; // => M1 + M2 + M2 + M1
    }
}
