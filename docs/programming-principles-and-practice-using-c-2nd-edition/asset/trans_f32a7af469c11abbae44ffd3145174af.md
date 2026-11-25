

把你的学习搞对。非常想冲 ahead，专注于编程中那些——如本章其余部分所述——具体且立即有用的部分，而忽视软件开发艺术中“较软”、更具概念性的部分。然而，优秀的程序员和系统设计师知道（往往是吃过苦头才明白）结构问题在于优秀软件的核心，忽视结构会导致昂贵的混乱。没有结构，你（比喻地说）正在用泥砖建造。这可以做到，但你永远无法建到第五层（泥砖缺乏那样的结构强度）。如果你有雄心建造某种相当持久的东西，你在过程中会关注代码结构和组织问题，而不是在失败后才回来学习它们。

## 4.3 表达式

程序中最基本的构建块是表达式。表达式从若干操作数计算出一个值。最简单的表达式就是一个字面量值，例如 10、‘a’、3.14 或 “Norah”。

变量名也是表达式。变量代表其名称所指的对象。请看：

```
```
// compute area:
int length = 20;    // a literal integer (used to initialize a variable)
int width = 40;
int area = length*width;  // a multiplication
```
```

这里字面量 20 和 40 用于初始化变量 length 和 width。接着，length 和 width 相乘；也就是说，我们将 length 和 width 中的值相乘。在这里，length 只是“名为 length 的对象中找到的值”的简写。另请考虑

```
length = 99; // assign 99 to length
```

在这里，作为赋值的左操作数，length 意为“名为 length 的对象”，因此赋值表达式读作“将 99 放入由 length 指名的对象中。”我们区分赋值或初始化左侧的 length（“length 的 lvalue”或“由 length 指名的对象”）和赋值或初始化右侧的 length（“length 的 rvalue”、“由 length 指名的对象的值”或简称“length 的值”）。在此语境下，我们发现将变量可视化为一个由其名称标记的盒子很有用：

![](img/aa7147a8c7a0970cf5a25dba4ca89db6_127_0.png)

也就是说，length 是包含值 99 的 int 类型对象的名称。有时（作为 lvalue）length 指代盒子（对象），有时（作为 rvalue）length 指代盒子中的值。

我们可以通过使用运算符（如 + 和 *）组合表达式来构建更复杂的表达式，方式与我们习惯的一样。在需要时，我们可以使用括号来对表达式进行分组：

```
int perimeter = (length+width)*2; // add then multiply
```

没有括号，我们本不得不说

```
int perimeter = length*2+width*2;
```

这很笨拙，我们甚至可能犯下这样的错误：

```
int perimeter = length+width*2; // add width*2 to length
```

最后这个错误是逻辑错误，编译器无法发现。编译器看到的只是一个名为 perimeter 的变量，由一个有效表达式初始化。如果该表达式的结果是胡说八道，那关你的事。你知道周长的数学定义，但编译器不知道。

通常的数学运算符优先级规则适用，因此 length+width*2 意味着 length+(width*2)。同样，a*b/c/d 意味着 (a*b)/(c/d)，而不是 a*(b+c)/d。优先级表请参见 §A.5。

使用括号的第一条规则很简单：“有疑问就加括号，”但请务必学习足够多的表达式知识，以至于对 a*b+c/d 不会存疑。过度使用括号，例如 (a*b)+(c/d)，会降低可读性。

你为什么要关心可读性？因为你和可能的其他人会阅读你的代码，而丑陋的代码会减慢阅读和理解速度。丑陋的代码不仅难以阅读，而且也更难写正确。丑陋的代码常常隐藏逻辑错误。它阅读起来更慢，也更难让你——以及其他人——相信丑陋的代码是正确的。不要编写荒谬复杂的表达式，例如

```
a*b+c/d*(e-fg)/h+7 // too complicated
```

并且始终尝试选择有意义的名称。

### 4.3.1 常量表达式

程序通常使用大量常量。例如，几何程序可能会使用 π，而英寸到厘米转换程序会使用诸如 2.54 之类的转换因子。显然，我们希望为这些常量使用有意义的名称（就像我们对 pi 所做的那样；我们没有说 3.14159）。同样，我们也不希望意外更改这些常量。因此，C++ 提供了符号常量的概念，即一个命名对象，在初始化后你不能为其赋予新值。例如：

```cpp
constexpr double pi = 3.14159;
pi = 7;              // error: assignment to constant
double c = 2 * pi * r; // OK: we just read pi; we don’t try to change it
```

这样的常量有助于保持代码可读性。如果你在某些代码中看到 3.14159，你可能会认出它是 pi 的近似值，但你会认出 299792458 吗？另外，如果有人要求你修改一些代码，以使用精度为 12 位的 pi 进行计算，你可以在代码中搜索 3.14，但如果有人不加谨慎地使用了 227，你可能找不到它。将 pi 的定义改为使用更合适的值会好得多：

```cpp
constexpr double pi = 3.14159265359;
```

因此，我们更倾向于在代码的大多数地方不使用字面量（除了非常明显的字面量，例如 0 和 1）。相反，我们使用带有描述性名称的常量。代码中不明显的字面量（在符号常量定义之外）被轻蔑地称为 *魔术常量*。

在某些地方，例如 case 标签（§4.4.1.3），C++ 要求一个 *常量表达式*，即完全由常量组成的具有整数值的表达式。例如：

```cpp
constexpr int max = 17;   // if a literal is a constant expression
int val = 19;

max+2                   // if a constant expression (a const int plus a literal)
val+2                   // not a constant expression: it uses a variable
```

顺便说一句，299792458 是宇宙的基本常数之一：以米每秒为单位的真空中光速。如果你没有立刻认出它，为什么还期望不会被代码中嵌入的其他字面量搞混并减慢速度呢？避免使用魔术常量！

constexpr 符号常量必须赋予在编译时已知的值。例如：

```cpp
constexpr int max = 100;

void use(int n)
{
    constexpr int c1 = max+7;    // OK: c1 is 107
    constexpr int c2 = n+7;      // error: we don't know the value of c2
    // ...
}
```

为了处理“变量”在初始化时使用的值在编译时未知，但初始化后永不改变的情况，C++ 提供了第二种形式的常量（const）：

```cpp
constexpr int max = 100;

void use(int n)
{
    constexpr int c1 = max+7;    // OK: c1 is 107
    const int c2 = n+7;          // OK, but don't try to change the value of c2
    // ...
    c2 = 7;                      // error: c2 is a const
}
```

这样的“const 变量”非常常见，原因有二：

- C++98 没有 constexpr，所以人们使用 const。
- “变量”不是常量表达式（其值在编译时未知），但初始化后值不改变，这类变量本身非常有用。

### 4.3.2 运算符

我们刚刚使用了最简单的运算符。然而，当你想要表达更复杂的操作时，很快就会需要更多运算符。大多数运算符都是常规的，因此我们将在需要时稍后解释，如果你需要，可以自行查询详细信息。以下是最常见的运算符列表：

| 名称 | 注释 |
| :--- | :--- |
| f(a) 函数调用 | 将 a 作为参数传递给 f |
| ++val 前递增 | 递增并使用递增后的值 |
| --val 前递减 | 递减并使用递减后的值 |
| !a 非 | 结果为 bool |
| -a 一元负号 | |
| a*b 乘法 | |
| a/b 除法 | |

