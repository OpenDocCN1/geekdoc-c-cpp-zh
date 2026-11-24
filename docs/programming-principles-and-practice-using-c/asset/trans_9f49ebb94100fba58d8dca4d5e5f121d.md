
重解释转换用于重新解释位模式。它不保证可移植。事实上，最好假设每次使用 reinterpret_cast 都是不可移植的。一个典型的例子是 int 到指针的转换，以将机器地址放入程序中：参见 §17.8 和 §25.4.1。

C 风格转换和函数式转换可以执行 static_cast 或 reinterpret_cast 可实现的任何转换，并结合 const_cast。

最好避免使用转换。在大多数情况下，将其使用视为编程不良的迹象。此规则的例外在 §17.8 和 §25.4.1 中介绍。C 风格转换和函数式转换有一个讨厌的特性：你不必确切了解转换在做什么（§27.3.4）。当无法避免显式类型转换时，优先使用具名转换。

## A.6 语句

以下是 C++ 语句的语法（_opt 表示“可选”）：

```
statement:
    declaration
    { statement-list_opt }
    try { statement-list_opt } handler-list
    expression_opt ;
    selection-statement
    iteration-statement
    labeled-statement
    control-statement

selection-statement:
    if ( condition ) statement
    if ( condition ) statement else statement
    switch ( condition ) statement

iteration-statement:
    while ( condition ) statement
    do statement while ( expression ) ;
    for ( for-init-statement condition_opt ; expression_opt ) statement

labeled-statement:
    case constant-expression : statement
    default : statement
    identifier : statement

control-statement:
    break ;
    continue ;
    return expression_opt ;
    goto identifier ;

statement-list:
    statement statement-list_opt

condition:
    expression
    type-specifier declarator = expression

for-init-statement:
    expression_opt ;
    type-specifier declarator = expression ;

handler-list:
    catch ( exception-declaration ) ( statement-list_opt )
    handler-list handler-list_opt
```

请注意，声明是一条语句，且不存在赋值语句或过程调用语句；赋值和函数调用都是表达式。更多信息：

- 迭代（for 和 while）；参见 §4.4.2。
- 选择（if、switch、case 和 break）；参见 §4.4.1。break “跳出”最近的封闭 switch 语句、while 语句、do 语句或 for 语句；也就是说，接下来执行的语句将是该封闭语句之后的语句。
- 表达式；参见 §A.5、§4.3。
- 声明；参见 §A.6、§8.2。
- 异常（try 和 catch）；参见 §5.6、§19.4。

以下是一个仅为了演示各种语句而编造的示例（它有什么作用）：

```
int* f(int p[], int n)
{
    if (p==0) throw Bad_p(n);
    vector<int> v;
    int x;
    while (cin>>x) {
        if (x==terminator) break; // exit while loop
        v.push_back(x);
    }
    for (int i = 0; i<v.size() && i<cn; ++i) {
        if (v[i]=='*')
            return p;
        else
            ++p;
    }
    return 0;
}
```

## A.7 声明

声明由三部分组成：

- 被声明实体的名称
- 被声明实体的类型
- 被声明实体的初始值（在大多数情况下为可选）

我们可以声明

- 内置类型和用户定义类型的对象（§A.8）
- 用户定义类型（类和枚举）（§A.10–11，第 9 章）
- 模板（类模板和函数模板）（§A.13）
- 别名（§A.16）
- 命名空间（§A.15，§8.7）
- 函数（包括成员函数和运算符）（§A.9，第 8 章）
- 枚举值（枚举的值）（§A.11，§9.5）
- 宏（§A.17.2，§27.8）

### A.7.1 定义

初始化、分配内存或以其他方式为在程序中使用名称提供所有必要信息的声明称为定义。程序中的每种类型、对象和函数必须恰有一个定义。示例：

```
double f0;        // a declaration
double f() { /* ... */ }    // (also) a definition
```

```
extern const int x; // a declaration
int y; // (also) a definition
int z = 10; // a definition with an explicit initializer
```

const 必须初始化。这通过要求 const 具有初始化器来实现，除非其声明中有显式 extern（这样初始化器必须位于其他地方的定义中）或它是带有默认构造函数的类型（§A.12.3）。类中 const 成员必须在每个构造函数中使用成员初始化器进行初始化（§A.12.3）。

## A.8 内置类型

C++ 拥有大量基本类型以及使用修饰符从基本类型构造的类型：

| 内置类型 | |
|---|---|
| bool x | x 是布尔值（值为 true 和 false）。 |
| char x | x 是字符（通常为 8 位）。 |
| short x | x 是短整型（通常为 16 位）。 |
| int x | x 是默认整型。 |
| float x | x 是浮点数（“短双精度”）。 |
| double x | x 是（“双精度”）浮点数。 |
| void* p | p 是指向原始内存（未知类型的内存）的指针。 |
| T* p | p 是指向 T 的指针。 |
| T *const p | p 是指向 T 的常量（不可变）指针。 |
| T a[n] | a 是 n 个 T 组成的数组。 |
| T& r | r 是 T 的引用。 |
| T f(arguments) | f 是接受参数并返回 T 的函数。 |
| const T x | x 是 T 的常量（不可变）版本。 |
| long T x | x 是长 T。 |
| unsigned T x | x 是无符号 T。 |
| signed T x | x 是有符号 T。 |

这里，T 表示“某种类型”，因此你可以拥有 long unsigned int、long double、unsigned char 和 const char *（指向常量 char 的指针）。然而，此系统并不完全通用；例如，不存在 short double（那将是 float），不存在 signed bool（那将毫无意义），不存在 short long int（那将是多余的），也不存在 long long long long int。一些编译器预见了 C++0x 标准并接受 long long int（读作“非常长的整数”）。long long 保证至少能容纳 64 位。

浮点类型为 float、double 和 long double。它们是 C++ 对实数的近似。

整数类型（有时称为积分类型）为 bool、char、short、int、long 以及（在 C++0x 中）long long 及其无符号变体。请注意，枚举类型或值通常可以在需要整数类型或值的地方使用。

内置类型的大小在 §3.8、§17.3.1 和 §25.5.1 中讨论。指针和数组在第 17 章和第 18 章中讨论。引用在 §8.5.4–6 中讨论。

## A.8.1 指针

指针是对象或函数的地址。指针存储在指针类型的变量中。有效的对象指针保存对象的地址：

```
int x = 7;
int* pi = &x;     // pi points to x
int xx = *pi;     // *pi is the value of the object pointed to by pi, that is, 7
```

无效指针是不保存对象值的指针：

```
int* pi2;         // uninitialized
*pi2 = 7;         // undefined behavior
pi2 = 0;          // the null pointer (pi2 is still invalid)
*pi2 = 7;         // undefined behavior

pi2 = new int(7); // now pi2 is valid
int xxx = *pi2;   // fine: xxx becomes 7
```

我们尝试让无效指针保存空指针（0），以便可以对其进行测试：

```
if (p2 == 0) {    // “if invalid”
    // don’t use *p2
}
```

或者简单地

```
if (p2) {         // “if valid”
    // use *p2
}
```

参见 §17.4 和 §18.5.4。

对（非 void）对象指针的操作如下：

| 指针操作 |
|---|
| *p | 解引用/间接访问 |
| p[i] | 解引用/下标访问 |
| p=q | 赋值和初始化 |
| p==q | 相等 |
| p!=q | 不相等 |
| p+i | 加整数 |
| p-i | 减整数 |
| p-q | 距离：相减指针 |
| ++p | 前自增（向前移动） |
| p++ | 后自增（向前移动） |
| --p | 前自减（向后移动） |
| p-- | 后自减（向后移动） |
| p+=i | 向前移动 i 个元素 |
| p-=i | 向后移动 i 个元素 |

请注意，任何形式的指针运算（例如 ++p 和 p+=7）仅对指向数组的指针允许，且解引用指向数组外部的指针的效果是未定义的（且很可能不会被编译器或语言运行时系统检查）。

void* 指针的唯一操作是复制（赋值或初始化）和转换（类型转换）。

函数指针（§27.2.5）只能被复制和调用。例如：

```
typedef void (*Handle_type)(int);
void my_handler(int);
Handle_type handle = my_handler;
handle(10); // equivalent to my_handler(10)
```

## A.8.2 数组

数组是给定类型的对象（元素）的固定长度连续序列：

```
int a[10]; // 10 ints
```
