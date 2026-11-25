

int y;          // (also) a definition
int z = 10;     // a definition with an explicit initializer

const 必须被初始化。通过要求 const 拥有一个初始化器来实现这一点，除非它的声明中包含显式的 extern（这样初始化器必须位于其它地方的定义中），或者它是带有默认构造函数的类型（§A.12.3）。作为 const 的类成员必须在每个构造函数中使用成员初始化器进行初始化（§A.12.3）。

## A.8 内置类型

C++ 拥有大量基本类型，以及使用修饰符从基本类型构造的类型：

| 内置类型 | |
|---|---|
| bool x | x 是布尔值（值为 true 和 false）， |
| char x | x 是字符（通常 8 位）， |
| short x | x 是 short int（通常 16 位）， |
| int x | x 是默认整数类型， |
| float x | x 是浮点数（“short double”）， |
| double x | x 是（“双精度”）浮点数， |
| void* p | p 是指向原始内存（未知类型的内存）的指针， |
| T* p | p 是指向 T 的指针， |
| T* const p | p 是指向 T 的常量（不可变）指针， |
| T a[n] | a 是 n 个 T 的数组， |
| T& r | r 是 T 的引用， |
| T (arguments) | f 是一个接受参数并返回 T 的函数， |
| const T x | x 是 T 的常量（不可变）版本， |
| long T x | x 是 long T， |
| unsigned T x | x 是 unsigned T， |
| signed T x | x 是 signed T， |

这里，T 表示“某种类型”，因此你可以拥有 long unsigned int、long double、unsigned char 和 const char*（指向常量 char 的指针）。然而，这个系统并不完全通用；例如，没有 short double（那将是 float），没有 signed bool（那将是没有意义的），没有 short long int（那将是多余的）；也没有 long long long long int。long long 保证能容纳至少 64 位。

浮点类型为 float、double 和 long double。它们是 C++ 对实数的近似。

整数类型（有时称为积分类型）包括 bool、char、short、int、long 和 long long 及其无符号变体。请注意，枚举类型或值通常可以在需要整数类型或值的地方使用。

内置类型的大小在 §3.8、§17.3.1 和 §25.5.1 中讨论。指针和数组在第 17 章和第 18 章中讨论。引用在 §8.5.4–6 中讨论。

### A.8.1 指针

指针是对象或函数的地址。指针存储在指针类型的变量中。有效的对象指针持有对象的地址：

```
int x = 7;
int* pi = &x; // pi points to x
int xv = *pi; // *pi is the value of the object pointed to by pi, that is, 7
```

无效指针是不持有对象值的指针：

```
int* pi2; // uninitialized
*pi2 = 7; // undefined behavior
pi2 = nullptr; // the null pointer (pi2 is still invalid)
*pi2 = 7; // undefined behavior
pi2 = new int(7); // now pi2 is valid
int xxx = *pi2; // fine: xxx becomes 7
```

我们尝试让无效指针持有空指针（nullptr），以便我们可以对其进行测试：

```
if (p2 == nullptr) { // "if invalid"
    // don't use *p2
}
```

或者更简单地

```
if (p2) { // "if valid"
    // use *p2
}
```

参见 §17.4 和 §18.6.4。

对（非 void）对象指针的操作如下：

| 指针操作 | |
|---|---|
| *p | 解引用/间接寻址 |
| p[i] | 解引用/下标 |
| p=q | 赋值和初始化 |
| p==q | 相等 |
| p!=q | 不等 |
| p+i | 加整数 |
| p-i | 减整数 |
| p-q | 距离：指针相减 |
| ++p | 前自增（向前移动） |
| p++ | 后自增（向前移动） |
| --p | 前自减（向后移动） |
| p-- | 后自减（向后移动） |
| p+=i | 向前移动 i 个元素 |
| p-=i | 向后移动 i 个元素 |

请注意，任何形式的指针运算（例如，++p 和 p+=7）仅允许用于指向数组的指针，并且解引用指向数组外部的指针的结果是未定义的（并且很可能不会由编译器或语言运行时系统检查）。比较 <、<=、>、>= 也可用于指向同一对象或数组中相同类型的指针。

void* 指针的唯一操作是复制（赋值或初始化）、强制转换（类型转换）和比较（==, !=, <, <=, >, >=）。
函数指针（§17.2.5）只能被复制和调用。例如：

```
using Handle_type = void (*)(int);
void my_handler(int);
Handle_type handle = my_handler;
handle(10); // equivalent to my_handler(10)
```

### A.8.2 数组

数组是给定类型的对象（元素）的固定长度连续序列：

```
int a[10]; // 10 ints
```

如果数组是全局的，其元素将被初始化为该类型的适当默认值。例如，a[7] 的值将为 0。如果数组是局部的（在函数中声明的变量）或使用 new 分配，则基本类型的元素将未初始化，而类类型的元素将按照类的构造函数要求进行初始化。

数组名会被隐式转换为指向其首元素的指针。

例如：

```
int* p = a; // p points to a[0]
```

数组或指向数组元素的指针可以使用 [ ] 运算符进行下标访问。例如：

```
a[7] = 9;
int xx = p[6];
```

数组元素从 0 开始编号；参见 §18.6。

数组不进行范围检查，并且由于它们通常作为指针传递，用于范围检查的信息对用户来说并不可靠。优先使用 vector。

数组的大小是其元素大小之和。例如：

```
int a[max]; // sizeof(a): that is, sizeof(int)*max
```

你可以定义和使用数组的数组（二维数组）、数组的数组的数组等（多维数组）。例如：

```
double da[100][200][300]; // 300 elements of type
// 200 elements of type
// 100 type double
da[7][9][11] = 0;
```

多维数组的非平凡用法微妙且容易出错；参见 §24.4。如果有选择，优先使用 Matrix 库（例如第 24 章中的库）。

### A.8.3 引用

引用是对象的别名（替代名称）：

```
int a = 7;
int& r = a;
r = 8; // a becomes 8
```

引用最常用作函数参数，用于避免复制：

```
void f(const string& s);
// ...
// this string could be somewhat costly to copy, so we use a reference
```

参见 §8.5.4–6。

## A.9 函数

_函数_ 是一段带有名称的代码，接受一组（可能为空）的参数，并可选择返回一个值。函数声明由返回类型、其名称和参数列表组成：

```
char f(string, int);
```

因此，f 是一个接受 _字符串_ 和一个 _int_ 并返回一个 _char_ 的函数。如果函数只是被声明，声明以分号结束。如果函数正在被定义，参数声明后跟随函数体：

```
char f(string s, int i) { return s[i]; }
```

函数体必须是一个块（§8.2）或 try-block（§5.6.3）。
声明返回值的函数必须返回一个值（使用 _return 语句_）：

```
char f(string s, int i) { char c = s[i]; } // error: no value returned
```

_main()_ 函数是该规则的例外（§A.1.2）。除了 _main()_，如果你不想返回值，请将函数声明为 _void_；即，使用 _void_ 作为“返回类型”：

```
void increment(int& x) { ++x; } // OK: no return value required
```

函数使用调用运算符（应用运算符）() 进行调用，并附带可接受的参数列表：

```
char x1 = f(1,2); // error: f()’s first argument must be a string
string s = "Battle of Hastings";
char x2 = f(s); // error: f() requires two arguments
char x3 = f(s,2); // Ok
```

有关函数的更多信息，请参见第 8 章。

函数定义可以以 constexpr 为前缀。在这种情况下，它必须足够简单，以便编译器在用常量表达式参数调用时进行求值。constexpr 函数可以用于常量表达式（§8.5.9）。

### A.9.1 重载解析

重载解析是根据一组参数选择要调用的函数的过程。例如：

```
void print(int);
void print(double);
void print(const std::string&);

print(123);     // use print(int)
print(1.23);    // use print(double)
print("123");   // use print(const string&)
```

编译器的工作是根据语言规则选择正确的函数。不幸的是，为了处理复杂的示例，语言规则相当复杂。这里我们提供一个简化版本。

从一组重载函数中找到要调用的正确版本，是通过在参数表达式的类型与函数的参数（形式参数）之间寻找最佳匹配来完成的。为了近似我们对合理的概念，按顺序尝试一系列标准：

- 1. 精确匹配，即不仅使用平凡转换（例如，数组名到指针、函数名到函数指针、T 到 const T）的匹配
- 2. 使用提升的匹配，即积分提升（bool 到 int、char 到 int、short 到 int 及其无符号对应项；参见 §A.8）和 float 到 double
- 3. 使用标准转换的匹配，例如，int 到 double、double 到 int、double 到 long double。Derived* 到 Base*（§14.3）。T* 到 void*（§17.8），int 到 unsigned int（§25.5.3）
- 4. 使用用户定义转换的匹配（§A.5.2.3）
- 5. 使用函数声明中的省略号 ... 的匹配（§A.9.3）

如果在找到匹配的最高级别中找到两个匹配，则调用因歧义而被拒绝。解析规则如此复杂，主要是为了考虑内置数值类型的复杂规则（§A.5.3）。

