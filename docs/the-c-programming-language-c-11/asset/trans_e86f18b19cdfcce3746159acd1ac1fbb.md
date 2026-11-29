

void print_square(double x)
{
    cout << "the square of " << x << " is " << square(x) << "\n";
}

int main()
{
    print_square(1.234);    // print: the square of 1.234 is 1.52276
}

返回类型 **void** 表示函数不返回值。

## 2.2.2 类型、变量和算术

每个名称和每个表达式都有一个类型，该类型决定了可以对其执行的操作。例如，声明
```c++
int inchi;
```
指定 **inchi** 的类型为 **int**；也就是说，**inchi** 是一个整型变量。

一个 *声明* 是将名称引入程序的语句。它为命名实体指定一个类型：

- 一个 *类型* 定义一组可能的值和一组操作（针对对象）。
- 一个 *对象* 是持有某种类型值的内存。
- 一个 *值* 是一组根据类型解释的位。
- 一个 *变量* 是一个命名对象。

C++ 提供多种基本类型。例如：

| 类型   | 描述                                                                                   |
| :----- | :-------------------------------------------------------------------------------------------- |
| **布尔型**   | // 布尔型，可能的值为 true 和 false                                      |
| **字符型**   | // 字符型，例如，'a'、'z' 和 '9'                                     |
| **整型**    | // 整型，例如，1、42 和 1066                                          |
| **双精度浮点型** | // 双精度浮点型，例如，3.14 和 299793.0 |

每种基本类型都直接对应硬件设施，并具有固定大小，该大小决定了可以在其中存储的值的范围：

![](img/998771956065977f4779cce408a47b13_54_0.png)

**char** 变量的大小足以在给定机器上容纳一个字符（通常为 8 位字节），其他类型的大小以 **char** 的大小的倍数表示。类型的大小是实现定义的（即，在不同机器上可能不同），可以通过 **sizeof** 运算符获取；例如，**sizeof(char)** 等于 **1**，而 **sizeof(int)** 通常为 **4**。

算术运算符可用于这些类型的适当组合：

```
x+y // plus
x++ // unary plus
x-- // unary minus
x*y // multiply
x/y // divide
x%y // remainder (modulus) for integers
```

比较运算符亦可：

```
x==y // equal
x!=y // not equal
x<y // less than
x>y // greater than
x<=y // less than or equal
x>=y // greater than or equal
```

在赋值和算术运算中，C++ 会在基本类型之间执行所有有意义的转换（§10.5.3），以便它们可以自由混合：

```
void some_function() // function that doesn't return a value
{
 double d = 2.2; // initialize floating-point number
 int i = 7; // initialize integer
 d = d+1; // assign sum to d
 i = d+1; // assign product to i (truncating the double 'd' to an int)
}
```

请注意，= 是赋值运算符，而 == 用于测试相等。

C++ 提供多种表示初始化的表示法，例如上面使用的 =，以及基于花括号分隔的初始化器列表的通用形式：

```
double d1 = 2.3;
double d2 {2.3};

complex<double> z = 1; // A complex number with double-precision floating-point scalars
complex<double> z2 {d1,d2};
complex<double> z3 = {1.2}; // The = is optional with { ... }

vector<int> v {1,2,3,4,5,6}; // A vector of ints
```

= 形式是传统的，可追溯至 C，但如果有疑问，请使用通用的 {}-列表形式（§6.3.5.2）。至少，它可以避免你进行丢失信息的转换（缩窄转换；§10.5.2）：

```
int i1 = 7.2; // it becomes 7
int i2 {7.2}; // error: floating-point to integer conversion
int i3 = {7.2}; // error: floating-point to integer conversion (the = is redundant)
```

常量（§2.2.3）不能留未初始化，变量仅在极少数情况下才应留未初始化。在拥有适合的值之前，不要引入名称。用户定义的类型（例如 string、vector、Matrix、Motor_controller 和 Orc_warrior）可以定义为隐式初始化（§3.2.1.1）。

定义变量时，如果可以从初始化器推断类型，则不需要显式声明其类型：

```
auto b = true;    // a bool
auto ch = 'x';    // a char
auto i = 123;     // an int
auto d = 1.2;     // a double
auto z = sqrt(y); // z has the type of whatever sqrt(y) returns
```

使用 auto 时，我们使用 = 语法，因为不涉及可能导致问题的类型转换（§6.3.6.2）。

当我们没有特定理由显式提及类型时，我们使用 auto。“特定理由”包括：

- 定义位于大作用域中，我们希望代码的读者能清楚地看到类型。
- 我们希望明确变量的范围或精度（例如，double 而非 float）。

使用 auto 时，我们希望冗余和编写长类型名。这在泛型编程中尤其重要，因为程序员可能难以知道对象的确切类型，且类型名可能相当长（§4.5.1）。

除了常规的算术和逻辑运算符（§10.3）之外，C++ 还提供更具体的运算符来修改变量：

```
x+=y    // x = x+y
++x     // increment: x = x+1
x--     // x = x-1
--x     // decrement: x = x-1
x*=y    // scaling: x = x*y
x/=y    // scaling: x = x/y
x %= y    // x %= y
```

这些运算符简洁、方便，且使用非常频繁。

## 2.2.3 常量

C++ 支持两种不可变性概念（§7.5）：

- **const**：大约意味着“我承诺不更改此值”（§7.5）。这主要用于指定接口，以便数据可以传递给函数而无需担心被修改。编译器强制执行 const 作出的承诺。
- **constexpr**：大约意味着“在编译时求值”（§10.4）。这主要用于指定常量，以允许将数据放置在不太可能被损坏的内存中，并出于性能考虑。

例如：

```
const int dmv = 17;          // dmv is a named constant
int var = 17;                // var is not a constant
constexpr double max1 = 1.4*square(dmv); // OK if square(17) is a constant expression
constexpr double max2 = 1.4*square(var); // error: var is not a constant expression
const double max3 = 1.4*square(var);     // OK, may be evaluated at run time
```

```
double sum(const vector<double>&);    // sum will not modify its argument (§2.5)
vector<double> v {1.2, 3.4, 4.5};     // v is not a constant
const double s1 = sum(v);              // OK: evaluated at runtime
constexpr double s2 = sum(v);          // Error: sum(v) not constant expression
```

为了使函数可用于 *常量表达式*，即由编译器求值的表达式，它必须定义为 `constexpr`。例如：

```
constexpr double square(double x) { return x * x; }
```

要成为 `constexpr`，函数必须相当简单：仅包含一个计算值的 `return` 语句。`constexpr` 函数可用于非常量参数，但在这种情况下，结果不是常量表达式。我们允许在不需要常量表达式的上下文中用非常量表达式参数调用 `constexpr` 函数，因此我们不必定义基本相同的函数两次：一次用于常量表达式，一次用于变量。

在少数几个地方，语言规则要求常量表达式（例如，数组边界（§2.2.5、§7.3））、case 标签（§2.2.4、§9.4.2）、某些模板参数（§25.2）以及使用 `constexpr` 声明的常量。在其他情况下，编译时求值对性能很重要。与性能问题无关，不可变性（具有不可更改状态的对象）的概念是一个重要的设计考量（§10.4）。

## 2.2.4 测试和循环

C++ 提供一组常规语句来表达选择和循环。例如，这里是一个简单的函数，它提示用户并返回一个布尔值以指示响应：

```
bool accept()
{
    cout << "Do you want to proceed (y or n)?\n";    // write question

    char answer = 0;
    cin >> answer;                                     // read answer

    if (answer == 'y') return true;
    return false;
}
```

要与 `<<` 输出运算符（“输出到”）相匹配，`>>` 运算符（“从...获取”）用于输入：`cin` 是标准输入流。`>>` 右侧操作数的类型决定了接受什么输入，其右侧操作数是输入操作的目标。输出字符串末尾的 `\n` 字符表示换行符（§2.2.1）。

该示例可以通过考虑 `n`（表示“否”）的答案来改进：

```
bool accept2()
{
    cout << "Do you want to proceed (y or n)?\n";    // write question

    char answer = 0;
    cin >> answer;                                     // read answer
```

