
由单个 return 语句组成；不允许循环和局部变量。此外，constexpr 函数不能有副作用。也就是说，constexpr 函数是一个纯函数。例如：

```cpp
int glob;

constexpr void bad1(int a)    // error: constexpr function cannot be void
{
    glob = a;                 // error: side effect in constexpr function
}

constexpr int bad2(int a)
{
    if (a>=0) return a; else return -a;   // error: if-statement in constexpr function
}

constexpr int bad3(int a)
{
    sum = 0;                  // error: local variable in constexpr function
    for (int i=0; i<a; ++i) sum += fack(i); // error: loop in constexpr function
    return sum;
}
```

constexpr 构造函数的规则有所不同（§10.4.3）；在那里，只允许对成员进行简单初始化。

constexpr 函数允许递归和条件表达式。这意味着，如果你真的想要，几乎可以将任何东西都表达为 constexpr 函数。但是，除非将 constexpr 函数的使用限制在其预期用于处理的相对简单任务中，否则你会发现调试变得不必要地困难，编译时间也比你希望的更长。

通过使用字面量类型（§10.4.3），可以定义 constexpr 函数以使用用户定义的类型。

与内联函数一样，constexpr 函数遵守 ODR（“一次定义规则”），因此不同翻译单元中的定义必须相同（§15.2.3）。你可以将 constexpr 函数视为内联函数的一种受限形式（§12.1.5）。

## 12.1.6.1 constexpr 和引用

constexpr 函数不能有副作用，因此无法写入非局部对象。但是，只要不写入非局部对象，constexpr 函数可以引用它们。

```cpp
constexpr int fibl[] { 1, 2, 3, 5, 8, 13 };

constexpr int fibl(int n)
{
    return (n<=sizeof(fibl)/sizeof(*fibl)) ? fibl[n] : fibl(n);
}
```

constexpr 函数可以接受引用参数。当然，它不能通过此类引用进行写入，但 const 引用参数和以前一样有用。例如，在标准库（§40.4）中我们发现：

```cpp
template<> class complex<float> {
public:
    ...
    explicit constexpr complex(const complex<double>&);
    ...
};
```

这使我们可以编写：

```cpp
constexpr complex<float> z(2.0);
```

逻辑上构建用于保存 **const** 引用参数的临时变量，简单地变成编译器内部的一个值。

constexpr 函数可以返回引用或指针。例如：

```cpp
constexpr const int* addr(const int& r) { return &r; } // OK
```

但是，这样做会使我们偏离 **constexpr** 函数作为常量表达式求值一部分的基本角色。特别是，确定此类函数的结果是否为常量表达式可能非常棘手。请考虑：

```cpp
static const int x = 5;
constexpr const int* p1 = addr(x); // OK
constexpr int xx = *p1; // OK

static int y;
constexpr const int* p2 = addr(y); // OK
constexpr int yy = *p2; // error: attempt to read a variable
constexpr const int* tp = addr(5); // error: address of temporary
```

## 12.1.6.2 条件求值

在 **constexpr** 函数中，未被选中的条件表达式分支不会被求值。这意味着，未被选中的分支可能需要运行时求值。例如：

```cpp
constexpr int check(int i)
{
    return (low<=i && i<high) ? i : throw out_of_range{};
}
```

```cpp
constexpr int low = 0;
constexpr int high = 99;

// ...
// constexpr int val = check(f(x,y,z));
```

你可以把 **low** 和 **high** 想象成在编译时已知但设计时未知的配置参数，而 f(x,y,z) 计算出一些与实现相关的值。

## 12.1.7 [[noreturn]] 函数

[[...]] 构造称为 **属性**，可以放置在 C++ 语法的几乎任何位置。通常，属性指定其前面的语法实体的某些与实现相关的属性。此外，属性可以放置在声明前面。只有两个标准属性（§iso.7.6），[[noreturn]] 是其中之一。另一个是 [[carries_dependency]](§41.3)。

将 [[noreturn]] 放置在函数声明的开头，表示该函数不预期返回。例如：

```cpp
[[noreturn]] void exit(int); // exit will never return
```

了解函数不返回对于理解和代码生成都很有用。如果带有 [[noreturn]] 属性的函数仍然返回，则行为未定义。

## 12.1.8 局部变量

在函数中定义的名称通常称为 **_局部名称_**。当执行线程到达其定义时，局部变量或常量会被初始化。除非声明为 **static**，否则函数的每次调用都有其自身的变量副本。如果局部变量声明为 **static**，则在函数的所有调用中都将使用单个静态分配的对象（§6.4.2）来表示该变量。它仅在执行线程第一次到达其定义时初始化。例如：

```cpp
void f(int a)
{
    while (a--) {
        static int n = 0; // initialized once
        int x = 0; // initialized 'a' times in each call of f()
        cout << "\n" << n++ << ", x = " << x++ << "\n";
    }
}

int main()
{
    f(3);
}
```

这将打印：

```
n = 0, x = 0
n = 1, x = 0
n = 2, x = 0
```

一个 **static** 局部变量允许函数在调用之间保留信息，而无需引入可能被其他函数访问和损坏的全局变量（另请参见 §16.2.12）。

初始化 **static** 局部变量不会导致数据竞争（§5.3.1），除非你以递归方式进入包含它的函数或发生死锁（§iso.6.7）。也就是说，C++ 实现必须使用某种无锁构造（例如 **call_once**；§42.3.3）来保护局部 **static** 变量的初始化。以递归方式初始化局部 **static** 变量的效果是未定义的。例如：

```cpp
int fn(int n)
{
    static int n1 = n;        // OK
    static int n2 = fn(n+1);  // undefined
    return n;
}
```

静态局部变量有助于避免非局部变量之间的顺序依赖（§15.4.1）。

不存在局部函数；如果你觉得需要一个，请使用函数对象或 lambda 表达式（§3.4.3，§11.4）。

标签（§9.6）的作用域是整个函数，与其所处的嵌套作用域无关，前提是你足够大胆去使用一个。

## 12.2 参数传递

当调用函数时（使用后缀 ()，称为调用运算符或应用运算符），会为其实参（也称为形参）分配存储空间，并且每个形参由其对应的实参初始化。参数传递的语义与初始化的语义相同（准确地说是复制初始化；§16.2.6）。特别是，实参的类型会与对应形参的类型进行检查，并执行所有标准和用户定义的类型转换。除非形参（参数）是引用，否则会将实参的副本传递给函数。例如：

```cpp
int* find(int* first, int* last, int v) // find x in [first:last)
{
    while (first!=last && *first!=v)
        ++first;
    return first;
}

void g(int* p, int* q)
{
    int* pp = find(p,q,'x');
    ...
}
```

在这里，调用者的参数副本 p 不会被 find() 操作其副本（称为 first）所修改。指针是按值传递的。

数组传递有特殊规则（§12.2.2），传递未检查参数有一个设施（§12.2.4），指定默认参数有一个设施（§12.2.5）。初始化列表的用法在 §12.2.3 中描述，向模板函数传递参数的方式在 §23.5.2 和 §28.6.2 中描述。
