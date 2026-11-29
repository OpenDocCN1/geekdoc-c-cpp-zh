

```
x+y // plus
x-y // minus
x*y // multiply
x/y // divide
x%y // remainder (modulus) for integers
+x // unary plus
-y // unary minus
```

因此，比较运算符为：

```
x==y // equal
x!=y // not equal
x<y // less
x>y // greater
x<=y // less than or equal
x>=y // greater than or equal
```

在赋值和算术运算中，C++ 会在基本类型之间执行所有有意义的转换（§10.5.3），以便它们可以自由混合使用：

```
void some_function() // function that doesn't return a value
{
    double d = 2.2; // initialize floating-point number
    int i = 7; // initialize integer
    d = d+i; // assign sum to d
    i = d*i; // assign product to i (truncating the double d to an int)
}
```

请注意，`=` 是赋值运算符，而 `==` 用于测试相等性。

C++ 提供了多种表示初始化的符号，例如上面使用的 `=`，以及基于花括号分隔的初始化列表的通用形式：

```
double d1 = 2.3;
double d2 {2.3};

complex<double> z = 1; // a complex number with double-precision floating-point scalars
complex<double> z2 {d1,d2};
complex<double> z3 = {1,2}; // the = is optional with (...)

vector<int> v {1,2,3,4,5,6}; // a vector of ints
```

`=` 形式是传统的，可以追溯到 C，但如果不确定，请使用通用的 `{}` 列表形式（§6.3.5.2）。除此之外，它还能避免导致信息丢失的转换（缩小转换；§10.5）：

```
int i1 = 7.2; // i1 becomes 7
int i2 {7.2}; // error: floating-point to integer conversion
int i3 = {7.2}; // error: floating-point to integer conversion (the = is redundant)
```

常量（§2.2.3）不能被留下未初始化状态，而变量只有在极罕见的情况下才应保持未初始化状态。在拥有适合的值之前，不要引入名称。用户定义类型（例如 `string`、`vector`、`Matrix`、`Motor_controller` 和 `Orc_warrior`）可以被定义为隐式初始化（§3.2.1.1）。

在定义变量时，如果可以从初始化器中推导类型，实际上不需要显式声明其类型：

```cpp
auto b = true;        // a bool
auto ch = 'x';        // a char
auto i = 123;         // an int
auto d = 1.2;         // a double
auto z = sqrt(y);     // z has the type of whatever sqrt(y) returns
```

使用 `auto` 时，我们使用 `=` 语法，因为不涉及可能引起问题的类型转换（§6.3.6.2）。

当我们没有特定原因需要显式提及类型时，我们使用 `auto`。“特定原因”包括：

- 定义位于一个大作用域中，我们希望让代码阅读者清晰地看到类型。
- 我们希望明确变量的范围或精度（例如使用 `double` 而不是 `float`）。

使用 `auto` 可以避免冗余并编写长类型名称。这在泛型编程中尤为重要，因为对象的确切类型可能很难被程序员知晓，并且类型名称可能非常长（§4.5.1）。

除了传统的算术和逻辑运算符（§10.3）之外，C++ 还提供了更具体的运算符来修改变量：

```cpp
x+=y // x = x+y
x++ // increment: x = x+1
x-=y // x = x-y
--x // decrement: x = x-1
x*=y // scaling: x = x*y
x/=y // scaling: x = x/y
x%=y // x = x%y
```

这些运算符简洁、方便且使用非常频繁。

### 2.2.3 常量

C++ 支持两种不可变性概念（§7.5）：

- `const`：大致意味着“我承诺不改变此值”（§7.5）。这主要用于指定接口，以便可以将数据传递给函数而不必担心其被修改。编译器会强制执行由 `const` 作出的承诺。
- `constexpr`：大致意味着“在编译时求值”（§10.4）。这主要用于指定常量，允许将数据放置在内存中不太可能被损坏的位置，以及为了性能。

例如：

```cpp
const int dmv = 17;             // dmv is a named constant
int var = 17;                   // var is not a constant
constexpr double max1 = 1.4*square(dmv); // OK if square(17) is a constant expression
constexpr double max2 = 1.4*square(var); // error: var is not a constant expression
const double max3 = 1.4*square(var);     // OK, may be evaluated at run time
double sum(const vector<double>&); // sum will not modify its argument (§2.2.5)
vector<double> v {1, 2, 3.4, 4.5}; // v is not a constant
const double s1 = sum(v); // OK: evaluated at run time
constexpr double s2 = sum(v); // error: sum(v) not constant expression
```

如果一个函数要能在 *常量表达式* 中使用，即在由编译器求值的表达式中使用，它必须被定义为 *constexpr*。例如：

```cpp
constexpr double square(double x) { return x*x; }
```

为了成为 *constexpr*，函数必须相当简单：仅是一个计算值的 *return* 语句。可以在非常量参数上使用 *constexpr* 函数，但这样做时结果不是常量表达式。我们允许在不需要常量表达式的上下文中使用非常量表达式参数调用 *constexpr* 函数，这样我们就不必定义本质上相同的函数两次：一次用于常量表达式，一次用于变量。

在某些地方，语言规则要求常量表达式（例如，数组边界（§2.2.5，§7.3）、case 标签（§2.2.4，§9.4.2）、某些模板参数（§25.2）以及使用 *constexpr* 声明的常量）。在其他情况下，编译时求值对性能很重要。独立于性能问题，不可变性的概念（具有不可变状态的对象）是一个重要的设计考虑因素（§10.4）。

### 2.2.4 测试和循环

C++ 提供了一组传统的语句来表达选择和循环。例如，下面是一个简单的函数，它提示用户并返回一个布尔值表示响应：

```cpp
bool accept1()
{
    cout << "Do you want to proceed (y or n)?\n"; // write question
    char answer = 0;
    cin >> answer; // read answer
    if (answer == 'y') return true;
    return false;
}
```

为了匹配 `<<` 输出运算符（“放入”），使用 `>>` 运算符（“取出”）进行输入；*cin* 是标准输入流。`>>` 右操作数的类型决定了接受什么输入，并且其右操作数是输入操作的目标。输出字符串末尾的 `\n` 字符代表换行符（§2.2.1）。

通过考虑 `\n`（代表“否”）的回答，示例可以得到改进：

```cpp
bool accept2()
{
    cout << "Do you want to proceed (y or n)?\n"; // write question
    char answer = 0;
    cin >> answer; // read answer
    switch (answer) {
        case 'y':
            return true;
        case 'n':
            return false;
        default:
            cout << "I'll take that for a no.\n";
            return false;
    }
}
```

switch 语句测试一个值是否属于一组常量。case 常量必须不同，如果测试的值与其中任何一个都不匹配，则选择 default。如果没有提供 default，并且值不匹配任何 case 常量，则不执行任何操作。

很少有程序不写循环。例如，我们可能会给用户几次尝试机会以产生可接受的输入：

```cpp
bool accept3()
{
    int tries = 1;
    while (tries<4) {
        cout << "Do you want to proceed (y or n)?\n"; // write question
        char answer = 0;
        cin >> answer; // read answer
        switch (answer) {
        case 'y':
            return true;
        case 'n':
            return false;
        default:
            cout << "Sorry, I don't understand that.\n";
            ++tries; // increment
        }
    }
    cout << "I'll take that for a no.\n";
    return false;
}
```

while 语句执行直到其条件变为 false。

### 2.2.5 指针、数组和循环

char 类型的元素数组可以这样声明：

```cpp
char v[6]; // array of 6 characters
```

类似地，指针可以这样声明：

```cpp
char* p; // pointer to character
```

在声明中，`[]` 意味着“...的数组”，而 `*` 意味着“指向...的指针”。所有数组的下限都是 0
