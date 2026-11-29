
## 第25章 特化

### 第25.2.1节 类型作为实参

```cpp
template<typename T>
void f(T);
template<typename T>
class X {
    // ...
};
```

```cpp
f(1); // T deduced to be int
f<double>(1); // T is double
f<complex<double>>(1); // T is complex<double>
X<double> x1;
// T is double
X<complex<double>> x2;
// T is complex<double>
```

类型实参是不受约束的；也就是说，类的接口中没有任何东西将它约束为某种特定类型或类层次结构的一部分。实参类型的有效性完全取决于它在模板中的使用方式，这提供了一种鸭子类型的形式（§24.1）。你可以将一般约束实现为概念（§24.3）。

用作模板实参时，用户定义类型和内置类型会被等价处理。

这对于让我们能够定义对用户定义类型和内置类型都同样适用的模板至关重要。例如：

```cpp
vector<double> x1; // vector of doubles
vector<complex<double>> x2; // vector of complex<double>
```

特别地，与另一种相比，使用其中任何一种都不会带来空间或时间开销：

-   内置类型的值不会被“装箱”为特殊的容器对象。
-   所有类型的值都可以直接从 vector 中获取，而无需使用可能开销较大（例如虚）的“get() 函数”。
-   用户定义类型的值不会通过引用被隐式访问。

要用作模板实参，类型必须在作用域内且可访问。例如：

```cpp
class X {
    class M { /* ... */ };
    // ...
    void mf();
};

void f()
{
    struct S { /* ... */ };
    vector<S> vs; // OK
    vector<X::M> vm; // error : X::M is private
    // ...
}

void M::mf()
{
    vector<S> vs; // error : no S in scope
    vector<M> vm; // OK
    // ...
};
```

### 第25.2.2节 值作为实参

不是类型或模板的模板参数称为*值参数*，传递给它的实参称为*值实参*。例如，整数实参在提供大小和限制时非常方便：

```cpp
template<typename T, int max>
class Buffer {
    T v[max];
public:
    Buffer() {}
    // ...
};

Buffer<char,128> cbuf;
Buffer<int,5000> ibuf;
Buffer<Record,8> rbuf;
```

在运行时效率和紧凑性至关重要的场合，诸如 **Buffer** 这样简单且受约束的容器可能很重要。它们避免了使用更通用的*string*或*vector*所隐含的自由存储的使用，同时也不会像内置数组那样遭受到指针的隐式转换（§7.4）。标准库*array*（§34.2.1）实现了这一想法。

模板值参数的实参可以是（§iso.14.3.2）：

-   整型常量表达式（§10.4）
-   指向具有外部链接的对象或函数的指针或引用（§15.2）
-   非重载的成员指针（§20.6）
-   空指针（§7.2.2）

用作模板实参的指针必须采用 &of 的形式，其中 of 是对象或函数的名称；或者采用 f 的形式，其中 f 是函数的名称。成员指针必须采用 &X::of 的形式，其中 of 是成员的名称。特别地，字符串字面量不能作为模板实参：

```cpp
template<typename T, char* label>
class X {
    // ...
};

X<int,"BMW323Ci"> x1; // error : string literal as template argument
char lx2[] = "BMW323Ci";
X<int,lx2> x2; // OK: lx2 has external linkage
```

这一限制，如同禁止浮点模板值实参的限制一样，是为了简化分别编译的翻译单元的实现。最好将模板值实参视为传递整数和函数指针的机制。抵制尝试更聪明做法的诱惑。遗憾的是（没有根本原因），字面量（§10.4.3）不能用作模板值参数。值模板实参是某些更高级的编译期计算技术（第28章）的机制。

整数模板实参必须是常量。例如：

```cpp
constexpr int max = 200;

void f(int i)
{
    Buffer<int,i> bx; // error : constant expression expected
    Buffer<int,max> bm; // OK: constant expression
    // ...
}
```

反之，值模板参数在模板内是常量，因此尝试更改参数的值是错误的。例如：

```cpp
template<typename T, int max>
class Buffer {
    T v[max];
public:
    Buffer(int i) { max = i; } // error : attempt to assign to template value argument
    // ...
};
```

类型模板参数可以在模板参数列表中稍后用作类型。例如：

```cpp
template<typename T, T default_value>
class Vec {
    // ...
};

Vec<int,42> c1;
Vec<string,""> c2;
```

当与默认模板实参（§25.2.5）结合使用时，这变得特别有用；例如：

```cpp
template<typename T, T default_value = T{}>
class Vec {
    // ...
};

Vec<int,42> c1;
Vec<int> c11; // default_value is int{}, that is, 0
Vec<string,"for tywto"> c2;
Vec<string> c22; // default_value is string{}; that is, ""
```

### 第25.2.3节 操作作为实参

考虑标准库 map（§31.4.3）的一个稍微简化的版本：

```cpp
template<typename Key, class V>
class map {
    // ...
};
```

我们如何为 Key 提供比较准则？

-   我们不能将比较准则硬编码到容器中，因为容器（通常）不能将其需求强加于元素类型。例如，默认情况下，map 使用 < 进行比较，但并非所有 Key 都有我们希望使用的 <。
-   我们不能将排序准则硬编码到 Key 类型中，因为（通常）基于键对元素排序有许多不同方式。例如，最常见的 Key 类型之一是 string，而字符串可以基于各种准则排序（例如区分大小写和不区分大小写）。

因此，排序准则并未内置到容器类型或元素类型中。原则上，map 的排序准则概念可以表示为：

-   [1] 模板值实参（例如，指向比较函数的指针）
-   [2] 传递给 map 模板的模板类型实参，用于确定比较对象的类型

乍一看，第一种解决方案（传递特定类型的比较对象）似乎更简单。例如：

```cpp
template<typename Key, typename V, bool (*cmp)(const Key&, const Key&)>
class map {
public:
    map();
    // ...
};
```

这个 map 要求用户以函数形式提供比较：

```cpp
bool insensitive(const string& x, const string& y)
{
    // compare case insensitive (e.g., "hello" equals "HellO")
}

map<string,int,insensitive> m; // compare using insensitive()
```

然而，这不太灵活。特别地，map 的设计者必须决定是使用函数指针还是某种特定类型的函数对象来比较（未知的）Key 类型。此外，由于比较运算符的实参类型必须依赖于 Key 类型，因此很难提供默认比较准则。

因此，第二种替代方案（将比较的类型作为模板类型参数传递）更为常见，也是标准库中使用的方式。例如：

```cpp
template<typename Key, class V, typename Compare = std::less<Key>>
class map {
public:
    map() { /* ... */ } // use the default comparison
    map(Compare c) : cmp{c} { /* ... */ } // override the default
    // ...
    Compare cmp {}; // default comparison
};
```

最常见的情况，即使用小于比较，是默认情况。如果我们想要不同的比较准则，可以将其作为函数对象提供（§3.4.3）：

```cpp
map<string,int> m1; // use the default comparison (less<string>)
map<string,int,std::greater<string>> m2; // compare using greater<string>()
```

函数对象可以携带状态。例如：

```cpp
Complex_compare f3 {"French",3}; // make a comparison object (§25.2.5)
map<string,int,Complex_compare> m3 {f3}; // compare using f3()
```

我们也可以使用函数指针，包括可以转换为函数指针的 lambda（§11.4.5）。例如：

```cpp
using Cmp = bool (*)(const string&, const string&);
map<string,int,Cmp> m4 {insensitive}; // compare using a pointer to function
```
