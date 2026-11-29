
仅由一个 return 语句组成；不允许有循环，也不允许有局部变量。此外，**constexpr** 函数不得有副作用。也就是说，**constexpr** 函数是纯函数。例如：

```cpp
int glob;

constexpr void bad1(int a)     // error: constexpr function cannot be void
{
    glob = a;                  // error: side effect in constexpr function
}

constexpr int bad2(int a)
{
    if (a == 0) return a; else return -a;  // error: if-statement in constexpr function
}

constexpr int bad3(int a)
{
    sum = 0;                   // error: local variable in constexpr function
    for (int i = 0; i < 4; i++) sum += fac(i);  // error: loop in constexpr function
    return sum;
}
```

**constexpr** 构造函数的规则有所不同（§10.4.3）；在那里，只允许对成员进行简单初始化。

**constexpr** 函数允许递归和条件表达式。这意味着，如果你真的愿意，几乎可以用 **constexpr** 函数表达任何事物。然而，除非你把 **constexpr** 函数的使用限制在其预期适用的相对简单的任务上，否则你会发现调试变得不必要地困难，编译时间也会比你希望的要长。

通过使用字面量类型（§10.4.3），可以定义 **constexpr** 函数来使用用户定义类型。

与内联函数一样，**constexpr** 函数遵守 ODR（“单一定义规则”），因此不同翻译单元中的定义必须相同（§15.2.3）。你可以将 **constexpr** 函数视为内联函数的一种受限形式（§12.1.5）。

### 12.1.6.1 **constexpr** 与引用

**constexpr** 函数不能有副作用，因此无法写入非局部对象。然而，只要 **constexpr** 函数不写入非局部对象，它就可以引用非局部对象。

```cpp
constexpr int tbl[] { 1, 2, 3, 5, 8, 13 };

constexpr int fib(int n)
{
    return n < sizeof(tbl) / sizeof(*tbl) ? tbl[n] : fib(n);
}
```

**constexpr** 函数可以接受引用参数。当然，它不能通过这些引用进行写入，但 **const** 引用参数一如既往地有用。例如，在标准库（§40.4）中我们看到：

```cpp
template<> class complex<float> {
public:
// ...
    explicit constexpr complex(const complex<double>&);
// ...
};
```

这允许我们编写：

```cpp
constexpr complex<float> z(2.0);
```

为了保存 **const** 引用参数而在逻辑上构造的临时变量，仅仅成为编译器内部的一个值。

**constexpr** 函数返回引用或指针是可能的。例如：

```cpp
constexpr const int* addr(const int& r) { return &r; }    // OK
```

然而，这样做会使我们偏离 **constexpr** 函数作为常量表达式求值组成部分的根本作用。特别地，确定此类函数的结果是否为常量表达式可能相当棘手。考虑：

```cpp
static const int x = 5;
constexpr const int* p1 = addr(x);        // OK
constexpr int xx = *p1;                   // OK

static int y;
constexpr const int* p2 = addr(y);        // OK
constexpr int yy = *p2;                   // error: attempt to read a variable

constexpr const int* tp = addr(5);        // error: address of temporary
```

### 12.1.6.2 条件求值

在 **constexpr** 函数中，条件表达式中未被采用的分支不会被求值。这意味着，未被采用的分支可能需要运行时求值。例如：

```cpp
constexpr int check(int i)
{
    return (low <= i && i < high) ? i : throw out_of_range();
}

constexpr int low = 0;
constexpr int high = 99;

// ...
constexpr int val = check(f(x, y, z));
```

你可以把 **low** 和 **high** 想象成在编译时已知、但在设计时尚不可知的配置参数，而 **f(x,y,z)** 计算某个依赖于实现的值。

### 12.1.7 [[noreturn]] 函数

构造 `[[...]]` 称为*属性*，它几乎可以放在 C++ 语法中的任何位置。一般而言，属性指定其前面的语法实体的某种依赖于实现的属性。此外，属性可以放在声明之前。标准属性只有两个（§iso.7.6），`[[noreturn]]` 是其中之一。另一个是 `[[carries_dependency]]`（§41.3）。

将 `[[noreturn]]` 放在函数声明开头表示该函数预期不会返回。例如：

```cpp
[[noreturn]] void exit(int);    // exit will never return
```

知道函数不会返回，对于理解和代码生成都很有用。如果函数在带有 `[[noreturn]]` 属性时仍然返回，会发生什么是未定义的。

### 12.1.8 局部变量

在函数中定义的名字通常称为*局部名*。局部变量或常量在执行线程到达其定义时初始化。除非声明为 *static*，否则函数的每次调用都拥有该变量自己的副本。如果局部变量被声明为 *static*，则在函数的所有调用中，将使用单个静态分配的对象（§6.4.2）来表示该变量。它只会在执行线程第一次到达其定义时初始化。例如：

```cpp
void f(int a)
{
    while (a--) {
        static int n = 0;    // initialized once
        int x = 0;           // initialized 'a' times in each call of f()

        cout << "n == " << n++ << ", x == " << x++ << '\n';
    }
}

int main()
{
    f(3);
}
```

这将打印：

```text
n == 0, x == 0
n == 1, x == 0
n == 2, x == 0
```

*static* 局部变量允许函数在调用之间保留信息，而无需引入可能被其他函数访问和破坏的全局变量（另见 §16.2.12）。

除非你递归进入包含它的函数，或者发生死锁（§iso.6.7），否则 *static* 局部变量的初始化不会导致数据竞争（§5.3.1）。也就是说，C++ 实现必须用某种无锁构造（例如 `call_once`；§42.3）来保护局部 *static* 变量的初始化。递归初始化局部 *static* 的效果是未定义的。例如：

```cpp
int fn(int n)
{
    static int n1 = n;        // OK
    static int n2 = fn(n - 1) + 1; // undefined
    return n;
}
```

`static` 局部变量有助于避免非局部变量之间的顺序依赖（§15.4.1）。

没有局部函数；如果你觉得需要局部函数，请使用函数对象或 lambda 表达式（§3.4.3，§11.4）。

如果你鲁莽到使用标签（§9.6），其作用域是整个函数，与它可能位于哪个嵌套作用域无关。

## 12.2 参数传递

当调用函数时（使用后缀 `()`，称为*调用运算符*或*应用运算符*），会为其*形式参数*（也称为*参数*）预留存储，并且每个形式参数由其对应的实际参数初始化。参数传递的语义与初始化的语义相同（准确地说，是复制初始化；§16.2.6）。特别地，会检查实际参数的类型是否与对应形式参数的类型一致，并执行所有标准类型和用户定义的类型转换。除非形式参数（参数）是引用，否则传递给函数的是实际参数的副本。例如：

```cpp
int* find(int* first, int* last, int v)   // find v in [first:last)
{
    while (first != last && *first != v)
        ++first;
    return first;
}

void g(int* p, int* q)
{
    int* pp = find(p, q, 'x');
    // ...
}
```

这里，调用者的实参 `p` 的副本不会被对 `find()` 的副本（称为 `first`）的操作修改。指针按值传递。

传递数组有特殊规则（§12.2.2），传递未检查参数有一种机制（§12.2.4），指定默认参数也有一种机制（§12.2.5）。初始化列表的使用在 §12.2.3 中描述，向模板函数传递参数的方式在 §23.5.2 和 §28.6.2 中描述。
