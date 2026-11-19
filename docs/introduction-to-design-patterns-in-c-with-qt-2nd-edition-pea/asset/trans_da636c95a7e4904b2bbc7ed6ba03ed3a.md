
程序员常常利用这种系统，使用诸如下面的语句：

```
if ( x != 0 && y/x < z ) {
// do something ...
}
else {
// do something else ...
}
```

如果 x 等于 0，计算第二个表达式会产生运行时错误。幸运的是，这种情况不会发生。

逻辑表达式经常同时使用 && 和 ||。重要的是要记住，&& 的优先级高于 ||。换句话说，

```
expr1 || expr2 && expr3,
means
expr1 || (expr2 && expr3),
not
(expr1 || expr2) && expr3,
```

## 19.4 枚举

在第 2 章，“类之巅”中，我们详细讨论了如何通过定义类向 C++ 语言添加新类型。向 C++ 添加新类型的另一种方式值得进一步讨论。

关键字 enum 用于为 C++ 标识符赋予整数值。例如，在设计执行按位操作的数据结构时，为各种位掩码命名很方便。Qt 经常为此使用枚举。一个很好的例子可以在 QFileDialog::Option 中看到。枚举的主要目的是使代码更易读，从而更易于维护。例如：

```
enum { UNKNOWN, JAN, FEB, MAR };
```

定义三个常量标识符，按升序编号，从 0 开始。它等价于

```
enum { UNKNOWN=0, JAN=1, FEB=2, MAR=3 };
```

标识符 JAN、FEB 和 MAR 称为 **枚举常量**。它们可以定义并初始化为任意整数值。因为枚举常量是 `const` 项目，它们的名称通常用大写字母拼写。（然而，Qt 不遵循此惯例。）

```
enum Ages {MANNY = 10, MOE, JACK = 23,
    SCOOTER = JACK + 10};
```

如果第一个枚举常量 MANNY 未初始化，它将自动获得值 0。因为 MANNY 已初始化为 10，而 MOE 未赋值，所以 MOE 的值是 11。枚举常量的值不必互不相同。

为枚举命名定义了一个新类型。例如：

```
enum Winter {JAN=1, FEB, MAR, MARCH = MAR };
```

名称 Winter 称为 **标签名**。现在可以声明 Winter 类型的变量。

```
Winter m = JAN;
int i = JAN; // OK - enum can be implicitly converted to int.
m = i; // error - explicit cast is required.
m = static_cast<Winter>(i); // OK
i = m; // OK
m = 4; // error
```

标签名和枚举常量在其作用域内必须是不同的标识符。

枚举常量值可以隐式转换为普通整数类型，但如果没有显式强制转换，则反过来不可能。示例 19.3 演示了 enum 的用法，并显示枚举常量打印出来时的样子。

### 示例 19.3 src/enums/enumts.cpp

```
#include <iostream>
using namespace std;
int main(int, char** ) {
    enum Signal { off, on } sig;
    sig = on;
    enum Answer { no, yes, maybe = -1 };
    Answer ans = no;
    // enum Neg {no,false} c;
    enum { lazy, hazy, crazy } why;
    int i, j = on;
    sig = off;
    i = ans;
// ans = s
ans = static_cast<Answer>(sig);
ans = (sig ? no : yes);
sig = static_cast<Signal>(9);
Signal sig2(sig);
why = hazy;
cout << "sig2, ans, i, j, why "
<< sig2 << ans << i << j << why << endl;
return 0;
}
```

### 输出：

```
src/enums> ./enums
sig2, ans, i, j, why 91011
src/enums>
```

- 1 一个新类型、两个新的 `enum` 标识符和一个变量定义，全部在同一行。
- 2 仅类型/`enum` 定义。
- 3 一个 `enum` 的实例。
- 4 标识符的非法重定义。
- 5 一个无名的 `enum` 变量。
- 6 `enum` 总可以转换为 `int`。
- 7 `enum` 类型之间的转换不能隐式进行。
- 8 使用 `cast` 进行转换是可以的。
- 9 坏消息！
- 10 我们是否添加了一个无名的枚举常量？

## 19.5 有符号和无符号整数类型

本节解释有符号和无符号整数类型之间的差异。

任何整数类型的对象 x 的底层二进制表示如下（假设 n 位存储）：

```
d<sub>n-1</sub>d<sub>n-2</sub> · · · d<sub>1</sub>d<sub>0</sub>
```

其中每个 d<sub>i</sub> 都是 0 或 1。x 的十进制等效值的计算取决于 x 是无符号类型还是有符号类型。如果 x 是无符号的，十进制等效值为

```
d<sub>n-1</sub>∗2<sup>n-1</sup> + d<sub>n-2</sub>∗2<sup>n-2</sup> + ... + d<sub>2</sub>∗2<sup>2</sup> + d<sub>1</sub>∗2<sup>1</sup> + d<sub>0</sub>∗2<sup>0</sup>
```

因此，无符号整数可以表示的最大（正）值为

```
2<sup>n</sup> - 1 = 1∗2<sup>n-1</sup> + 1∗2<sup>n-2</sup> + ... + 1∗2<sup>2</sup> + 1∗2<sup>1</sup> + 1∗2<sup>0</sup>
```

如果 x 是有符号的，十进制等效值为

```
d<sub>n-1</sub>∗ -(2<sup>n-1</sup>) + d<sub>n-2</sub>∗2<sup>n-2</sup> + ... + d<sub>2</sub>∗2<sup>2</sup> + d<sub>1</sub>∗2<sup>1</sup> + d<sub>0</sub>∗2<sup>0</sup>
```

有符号整数可以表示的最大（正）值为

```
2<sup>n-1</sup> - 1 = 0∗ -(2<sup>n-1</sup>) + 1∗2<sup>n-2</sup> + ... + 1∗2<sup>2</sup> + 1∗2<sup>1</sup> + 1∗2<sup>0</sup>
```

这称为 **补码** 表示。要确定有符号整数负值的表示，

- 1. 计算该数的 **反码**（即，将每个位替换为其补码）。
- 2. 将第一步生成的反码加 1。

### 8 位整数示例

假设你有一个微型系统，仅使用 8 位来表示一个数字。在此系统中，最大的无符号整数将是

```
11111111 = 128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = 255
```

但同一个数字，如果被解释为有符号整数，则为

```
11111111 = -128 + 64 + 32 + 16 + 8 + 4 + 2 + 1 = -1
```

### 19.5.1 练习：有符号和无符号整数类型

你来充当计算机。
对于示例 19.4、示例 19.5 和示例 19.6，模拟计算机执行给定代码的操作，并说明你认为输出将是什么。然后亲自编译并运行代码，看看你的输出是否正确。如果你与计算机的输出不一致，尝试解释原因。

- 1. 示例 19.4 src/types/test1.cpp

```
#include <iostream>
using namespace std;
int main() {
    unsigned n1 = 10;
    unsigned n2 = 9;
    char *cp;
    cp = new char[n2 - n1];
    if (cp == 0)
        cout << "That's all!" << endl;
    cout << "bye bye!" << endl;
}
```

- 2. 示例 19.5 src/types/test2.cpp

```
#include <iostream>
using namespace std;
int main() {
    int x(7), y = 11;
    char ch = 'B';
    double z(1.34);
    ch += x;
    cout << ch << endl;
    cout << y + z << endl;
    cout << x + y * z << endl;
    cout << x / y * z << endl;
}
```

- 3. 示例 19.6 src/types/testct3.cpp

```
#include <iostream>
using namespace std;
bool test(int x, int y)
{
    return x / y;
}
int main()
{
    int m = 17, n = 18;
    cout << test(m,n) << endl;
    cout << test(n,m) << endl;
    m += n;
    n /= 5;
    cout << test(m,n) << endl;
}
```

- 4. 在任何计算或比较中混合使用有符号和无符号数通常是个坏主意。预测运行示例 19.7 的输出。

### 示例 19.7 src/types/unsigned.cpp

```
#include <iostream>
using namespace std;
int main()
{
    unsigned u(500);
    int i(-2);
    if (u > i)
        cout << "- u = " << i - u << endl;
    else
        cout << "u <= i" << endl;
    cout << "- u = " << i - u << endl;
    cout << "i + u = " << i + u << endl;
    cout << "u / i = " << u / i << endl;
    cout << "i + u = " << i + u << endl;
}
```

## 19.6 标准表达式转换

本节讨论表达式转换，包括通过提升或降级进行的隐式类型转换，以及通过各种强制转换机制进行的显式强制转换。

假设 x 和 y 是数值变量。形式为 x op y 的表达式既有值也有类型。在求值此表达式时，使用 x 和 y 的临时副本。如果 x 和 y 具有不同的类型，较短的类型可能需要在执行操作之前转换（扩展）。

保持数值不变的隐式转换称为提升。

### x op y 的自动表达式转换规则

- 1. 任何 bool、char、signed char、unsigned char、enum、short int 或 unsigned short int 都会提升到 int。这称为整型提升。

- 2. 如果在第一步之后，表达式是混合类型，则较小类型的操作数会提升到较大类型，表达式的值具有该类型。

- 3. 类型层次结构由图 19.1 中的箭头指示。

![](img/12fdd2321a174fc4308428425c32fe0d_601_0.png)

### 图 19.1 基本类型层次结构

无符号和 long 之间的关系取决于实现。例如，在将 int 实现为与 long 具有相同字节数的系统上，将无符号提升到 long 是不可能的，因此提升过程将跳过 long 并将无符号提升到 unsigned long。现在假设你有以下声明：

```
double d;
int i;
```

