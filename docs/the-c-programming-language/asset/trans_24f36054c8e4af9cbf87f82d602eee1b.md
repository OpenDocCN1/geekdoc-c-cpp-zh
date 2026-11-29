

因此，如果一个函数调用满足以下条件之一，则称该函数调用*依赖于*一个模板参数：

- [1] 根据类型推导规则（§23.5.2），实参的类型依赖于模板参数 **T**，例如，假设 **i** 是一个 **T**，则 **f(T(1)), f(i), f(g(i)),** 和 **f(&i)** 均满足此条件。

- [2] 被调用的函数有一个根据类型推导规则（§23.5.2）依赖于 **T** 的参数，例如，**f(T), f(list<T>&),** 和 **f(const T*)**。

基本上，如果一个被调用函数的名称通过观察其参数或其形式参数可以明显看出是依赖于模板参数的，那么该名称就是依赖名称。例如：

```cpp
template<typename T>
T ff(T a)
{
    return gg(a); // OK: a 是一个依赖名称，因此 gg 也是
}

class Quad { /* ... */ };
void gg(Quad);

int zz = ff(Quad(2)); // 如果 gg 绑定到 gg(Quad)
```

如果某个调用恰好有一个实参匹配实际的模板参数类型，那么该调用不是依赖性的。例如：

```cpp
class Quad { /* ... */ };

template<typename T>
T ff(T a)
{
    return gg(Quad(1)); // 错误：作用域内没有 gg()，且 gg(Quad(1)) 不依赖于 T
}

int gg(Quad);

int zz = ff(Quad(2));
```

如果 **gg(Quad(1))** 被被认为是依赖性的，那么对于阅读该模板定义的读者来说，其含义将会非常神秘。如果程序员希望调用 **gg(Quad)**，应该将 **gg(Quad)** 的声明放置在 **ff()** 的定义之前，以便在分析 **ff()** 时 **gg(Quad)** 在作用域内。这与非模板函数定义（§26.3.2）的规则完全相同。

默认情况下，假设依赖名称表示的不是类型。因此，要将依赖名称用作类型，必须使用关键字 **typename** 显式说明。例如：

```cpp
template<typename Container>
void fct(Container& c)
{
    Container::value_type v1 = c[7]; // 语法错误：value_type 被假设为非类型名称
    typename Container::value_type v2 = c[9]; // OK: value_type 被假设为类型名称
    auto v3 = c[11]; // OK: 让编译器去判断
    // ...
}
```

通过引入类型别名（§23.6），我们可以避免这种 **typename** 的笨拙用法。例如：

```cpp
template<typename T>
using Value_type = typename T::value_type;
```

```cpp
template<typename Container>
void fct2(Container& c)
{
    Value_type<Container> v1 = c[7];  // OK
    // ...
}
```

在点（.）、-> 或 :: 之后命名成员模板时，需要类似地使用关键字 **template**。例如：

```cpp
class Pool {    // 某种分配器
public:
    template<typename T> T* get();
    template<typename T> void release(T*);
    // ...
};
```

```cpp
template<typename Alloc>
void f(Alloc& all)
{
    int* p1 = all.get<int>();        // 语法错误：get 被假设为非模板名称
    int* p2 = all.template get<int>(); // OK: get() 被假设为模板
    // ...
}
```

```cpp
void user(Pool& pool)
{
    f(pool);
    // ...
}
```

与使用 **typename** 显式声明某名称假设表示类型相比，使用 **template** 显式声明某名称假设表示模板的情况很少见。请注意消除歧义的关键字位置差异：**typename** 出现在限定名称之前，而 **template** 紧挨在模板名称之前。

### 26.3.2 定义点绑定

当编译器看到一个模板定义时，它会确定哪些名称是依赖的（§26.3.1）。如果一个名称是依赖的，查找其声明的过程将推迟到实例化时进行（§26.3.3）。不依赖于模板参数的名称将被视为不在模板中的名称处理；它们必须在定义点的作用域内（§6.3.4）。例如：

```cpp
int x;

template<typename T>
T f(T a)
{
    ++x; // OK: x 在作用域内
    ++y; // 错误：作用域内没有 y，且 y 不依赖于 T
    return a; // OK: a 是依赖名称
}

int y;
int z = f(2);
```

如果找到了一个声明，即使后来可能找到“更好”的声明，也会使用该声明。例如：

```cpp
void g(double);
void g2(double);

template<typename T>
int f(T a)
{
    g2(2); // 调用 g2(double);
    g3(2); // 错误：作用域内没有 g3()
    g(2); // 调用 g(double); g(int) 不在作用域内
    // ...
}

void g(int);
void g3(int);

int x = f(2);
```

在这里，f() 将调用 g(double)。g(int) 的定义出现得太晚，无法被考虑——就好像 f() 不是模板，或者 g 是一个变量名一样。

### 26.3.3 实例化点绑定

用于确定依赖名称（§26.3.1）含义的上下文，由使用给定参数集的模板决定。这被称为该特化的实例化点（§iso.14.6.4.1）。对于给定的一组模板参数，模板的每次使用都定义了一个实例化点。对于函数模板，该点位于包围其使用的最近的全局作用域或命名空间作用域中，且位于包含该使用的声明之后。例如：

```cpp
void g(int);

template<typename T>
void f(T a)
{
    g(a); // g 在实例化点绑定
}

void h(int i)
{
    extern void g(double);
    f(i);
}
// f<int> 的声明点
```

**f\<int\>()** 的实例化点在 **h()** *外部*。这对于确保在 **f()** 中调用的 **g()** 是全局的 **g(int)** 而不是局部的 **g(double)** 至关重要。在模板定义中使用的非限定名称永远不能绑定到局部名称。忽略局部名称对于防止许多令人讨厌的类似宏的行为至关重要。

为了允许递归调用，函数模板的声明点位于实例化它的声明*之后*。例如：

```cpp
void g(int);

template<typename T>
void f(T a)
{
    g(a);            // g 在实例化点绑定
    if (a) h(a-1);   // h 在实例化点绑定
}

void h(int i)
{
    extern void g(double);
    f(i);
}
// f<int> 的声明点
```

在这里，将实例化点放在 **h()** 定义*之后*是必要的，以允许（间接递归的）调用 **h(a-1)**。

对于模板类或类成员，实例化点位于包含其使用的声明*之前*。

```cpp
template<typename T>
class Container {
    vector<T> v;    // 元素
    // ...
public:
    void sort();    // 对元素排序
    // ...
};
// Container<int> 的实例化点
void f()
{
    Container<int> c; // 使用点
    c.sort();
}
```

如果实例化点在 **f()** 之后，那么调用 **c.sort()** 将找不到 **Container<int>** 的定义。

依赖模板参数使依赖关系变得明确，简化了我们对模板代码的思考，甚至允许我们访问局部信息。例如：

```cpp
void fff()
{
    struct S { int a; b; };
    vector<S> vs;
    // ...
}
```

在这里，**S** 是一个局部名称，但由于我们将其用作显式参数，而不是试图将其名称埋在 **vector** 的定义中，因此没有潜在令人惊讶的细微差别。

那么，为什么我们不完全避免在模板定义中使用非局部名称呢？这当然可以解决名称查找的技术问题，但——就像普通的函数和类定义一样——我们希望能够在代码中自由地使用“其他函数和类型”。将每个依赖项都变成参数可能会导致代码非常混乱。例如：

```cpp
template<typename T>
void print_sorted(vector<T>& v)
{
    sort(v.begin(), v.end());
    for (const auto& x : v) cout << x << "\n";
}
```

```cpp
void use(vector<string>& vec)
{
    // ...
    print_sorted(vec); // 使用 std::sort 排序，然后使用 std::cout 打印
}
```

在这里，我们只使用了两个非局部名称（**sort** 和 **cout**，均来自标准库）。要消除这些名称，我们需要添加参数：

```cpp
template<typename T, typename S>
void print_sorted(vector<T>& v, S sort, ostream& os)
{
    sort(v.begin(), v.end());
    for (const auto& x : v) os << x << "\n";
}
```

```cpp
void fct(vector<string>& vec)
{
    // ...
    using iter = decltype(vec.begin()); // vec 的迭代器类型
    print_sorted(vec, std::sort<int>, std::cout);
}
```

