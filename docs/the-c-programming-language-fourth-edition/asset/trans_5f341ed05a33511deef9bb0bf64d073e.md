
<cstdint> 定义了一组类型（或者更准确地说，是类型别名；§6.5）。例如：

```cpp
int16_t x {0xaabb}; // 2 字节
int64_t xxxx {0xaaaaabbbbccccdddd}; // 8 字节
int_least16_t y; // 至少 2 字节（与 int 相同）
int_least32_t yy; // 至少 4 字节（与 long 相同）
int_fast32_t z; // 至少 4 字节的最快 int 类型
```

标准头文件 <cstddef> 定义了一个在标准库声明和用户代码中都非常广泛使用的别名：size_t 是一种实现定义的无符号整数类型，它可以存储每个对象的字节大小。因此，它被用于需要存储对象大小的地方。例如：

```cpp
void* allocate(size_t n); // 获取 n 个字节
```

类似地，<cstddef> 定义了有符号整数类型 ptrdiff_t，用于存储两个指针相减的结果，以得到元素的数量。

## 第 6.2.9 节

### 对齐

对象不仅需要足够的存储空间来保存其表示。此外，在某些机器架构上，用于保存对象的字节必须具有适当的对齐方式，硬件才能高效地访问它（在极端情况下，才能访问到它）。例如，一个 4 字节的 int 通常必须对齐到字（4 字节）边界，有时一个 8 字节的 double 必须对齐到字（8 字节）边界。当然，这一切都极具实现依赖性，对于大多数程序员来说是完全隐式的。你可以编写数十年的良好 C++ 代码而不需要显式处理对齐。对齐最经常显现的地方是在对象布局中：有时结构体包含“孔洞”以改善对齐（§8.2.1）。

alignof() 运算符返回其参数表达式的对齐要求。例如：

```cpp
auto ac = alignof('c'); // char 的对齐
auto ai = alignof(1); // int 的对齐
auto ad = alignof(2.0); // double 的对齐
int a[20];
auto aa = alignof(a); // int 的对齐
```

有时，我们必须在声明中使用对齐，此时表达式（如 alignof(x+y)）是不被允许的。相反，我们可以使用类型说明符 alignas：alignas(T) 意味着“像 T 一样对齐”。

例如，我们可以为某个类型 X 预留未初始化的存储空间，如下所示：

```cpp
void user(const vector<X>& vx)
{
    constexpr int bufmax = 1024;
    alignas(X) buffer[bufmax]; // 未初始化
    const int max = min(vx.size(), bufmax / sizeof(X));
    uninitialized_copy(vx.begin(), vx.begin() + max, buffer);
    // ...
}
```

## 6.3 声明

在 C++ 程序中使用一个名称（标识符）之前，它必须被声明。也就是说，必须指定其类型，以告知编译器该名称引用的是何种实体。例如：

```cpp
char ch;
string s;
auto count = 1;
const double pi {3.1415926535897};
extern int error_number;
const char* name = "Njal";
const char* season[] = { "spring", "summer", "fall", "winter" };
vector<string> people { name, "Skarphedin", "Gunnar" };
struct Date { int d, m, y; };
int day(Date* p) { return p->d; }
double sqrt(double);
template<class T> T abs(T a) { return a < 0 ? -a : a; }
constexpr int fac(int n) { return (n < 2) ? 1 : n * fac(n - 1); } // 可能进行编译时求值（§2.2.3）
constexpr double zz { ii * fac(7) }; // 编译时初始化
using Cmplx = std::complex<double>; // 类型别名（§3.4.5，§6.5）
struct User; // 类型名称
enum class Beer { Carlsberg, Tuborg, Thor };
namespace NS { int a; }
```

从这些例子可以看出，声明可以做的不仅仅是将类型与名称关联起来。其中大多数声明也是定义。定义是提供程序中实体使用所需的一切的声明。特别是，如果需要内存来表示某个东西，那么该内存是由其定义预留的。另一种术语将声明视为接口的一部分，将定义视为实现的一部分。采取这种观点时，我们试图由可以在不同文件中复制的声明组成接口（§15.2.2）；预留内存的定义不属于接口。

假设这些声明位于全局作用域（§6.3.4），我们有：

```cpp
char ch; // 为 char 预留内存并将其初始化为 0
auto count = 1; // 为初始化为 1 的 int 预留内存
const char* name = "Njal"; // 为指向 char 的指针预留内存
// 为字符串字面量 "Njal" 预留内存
// 使用该字符串字面量的地址初始化指针
struct Date { int d, m, y; }; // Date 是一个具有三个成员的结构体
int day(Date* p) { return p->d; } // day 是一个执行指定代码的函数
using Point = std::complex<short>; // Point 是 std::complex<short> 的名称
```

在上面的声明中，只有三个不是定义：

```cpp
double sqrt(double); // 函数声明
extern int error_number; // 变量声明
struct User; // 类型名称声明
```

也就是说，如果使用它们，所引用的实体必须在别处定义。例如：

```cpp
double sqrt(double d) { /* ... */ }
int error_number = 1;
struct User { /* ... */ };
```

在 C++ 程序中，每个名称必须恰好有一个定义（关于 `#include` 的效果，参见 §15.2.3）。但是，可以有很多声明。

同一实体的所有声明必须在其类型上达成一致。因此，以下片段有两个错误：

```cpp
int count;
int count; // 错误：重复定义

extern int error_number;
extern short error_number; // 错误：类型不匹配
```

以下没有错误（关于 `extern` 的使用，参见 §15.2）：

```cpp
extern int error_number;
extern int error_number; // 正确：重新声明
```

一些定义显式地为其定义的实体指定了“值”。例如：

```cpp
struct Date { int d, m, y; };
using Point = std::complex<short>; // Point 是 std::complex<short> 的名称
int day(Date* p) { return p->d; }
const double pi {3.1415926535897};
```

对于类型、别名、模板、函数和常量，“值”是永久的。对于非 const 数据类型，初始值之后可以更改。例如：

```cpp
void f()
{
    int count {1}; // 将 count 初始化为 1
    const char* name {"Bjarne"}; // name 是指向常量的变量（§7.5）
    count = 2; // 将 2 赋值给 count
    name = "Marian";
}
```

在定义中，只有两个没有指定值：

```cpp
char ch;
string s;
```

参见 §6.3.5 和 §17.3.3 了解变量何时以及如何被赋予默认值的解释。

任何指定值的声明都是定义。

### 6.3.1 声明的结构

声明的结构由 C++ 文法定义（§iso.A）。该文法经过四十年的演变，始于早期的 C 文法，相当复杂。然而，在没有太多激进简化的情况下，我们可以认为声明由五个部分组成（按顺序）：

- 可选的前缀说明符（例如 static 或 virtual）
- 基本类型（例如 vector<double> 或 const int）
- 声明符，可选地包含名称（例如 p[7]、n 或 *(*)[]）
- 可选的后缀函数说明符（例如 const 或 noexcept）
- 可选的初始化器或函数体（例如 ={7,5,3} 或 {return x;}）

除了函数和命名空间定义外，声明以分号结尾。考虑 C 风格字符串数组的定义：

```cpp
const char* kings[] = { "Antigonus", "Seleucus", "Ptolemy" };
```

这里，基本类型是 const char，声明符是 *kings[]，初始化器是 = 后跟随的 }-列表。

说明符是初始关键字，如 virtual（§3.2.3，§20.3.2）、extern（§15.2）或 constexpr（§2.2.3），它指定被声明实体的某些非类型属性。

声明符由名称和可选的一些声明符运算符组成。最常见的声明符运算符是：

### 声明符运算符

| 前缀 | 运算符 | 含义 |
| --- | --- | --- |
| 前缀 | * | 指针 |
| 前缀 | *const | 常量指针 |
| 前缀 | *volatile | volatile 指针 |
| 前缀 | & |  |

