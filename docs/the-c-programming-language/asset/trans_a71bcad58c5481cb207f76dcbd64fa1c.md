
这不会引入任何新的开销。更好的是，标准库中的 `swap()` 使用了移动语义，因此我们可能会看到速度提升（§35.5.2）。

在这个例子中，`<` 运算符用于比较。然而，并非每个类型都有 `<` 运算符。这限制了该版本 `sort()` 的使用，但通过添加一个参数（见 §25.2.3），可以很容易地避免这种限制。例如：

```cpp
template<typename T, typename Compare = std::less<T>>
void sort(vector<T>& v)                 // 定义
    // 希尔排序（Knuth，第 3 卷，第 84 页）
{
    Compare cmp;                        // 创建一个默认的 Compare 对象
    const size_t n = v.size();

    for (int gap=n/2; 0<gap; gap/=2)
        for (int i=gap; i<n; i++)
            for (int j=i-gap; 0<=j; j-=gap)
                if (cmp(v[j+gap],v[j]))
                    swap(v[j],v[j+gap]);
}
```

现在，我们可以使用默认的比较操作（`<`）进行排序，或者提供自己的比较方式：

```cpp
struct No_case {
    bool operator()(const string& a, const string& b) const;    // 不区分大小写比较
};

void f(vector<int>& vi, vector<string>& vs)
{
    sort(vi);                           // sort(vector<int>&)
    sort<int,std::greater<int>>(vi);    // 使用 greater 的 sort(vector<int>&)

    sort(vs);                           // sort(vector<string>&)
    sort<string,No_case>(vs);           // 使用 No_case 的 sort(vector<string>&)
}
```

不幸的是，“只能指定尾部模板参数”这一规则导致我们在指定比较操作时，必须指定（而不是推导）元素类型。

显式指定函数模板参数的方法在 §23.5.2 中有解释。

### 23.5.1 函数模板参数

函数模板对于编写可应用于多种容器类型的通用算法（§3.4.2, §32.2）至关重要。根据函数参数推导调用中的模板参数的能力是非常关键的。

只要函数参数列表能唯一确定一组模板参数，编译器就可以从调用中推导类型和非类型参数。例如：

```cpp
template<typename T, int max>
struct Buffer {
    T buf[max];
public:
    // ...
};
```

```cpp
template<typename T, int max>
T& lookup(Buffer<T,max>& b, const char* p);

Record& f(Buffer<string,128>& buf, const char* p)
{
    return lookup(buf,p); // 使用 lookup()，其中 T 为 string，max 为 128
}
```

在这里，`lookup()` 的 `T` 被推导为 **string**，`max` 被推导为 **128**。

请注意，类模板参数永远不会被推导。原因是，类中多个构造函数提供的灵活性会使许多情况下的此类推导变得不可能，并在更多情况下变得模糊不清。相反，特化（§25.3）提供了一种机制，用于在模板的替代定义之间隐式进行选择。如果需要创建推导类型对象，我们通常可以通过调用一个执行推导（和创建）的函数来实现。例如，考虑标准库 **make_pair** 的一个简单变体（§34.2.4.1）：

```cpp
template<typename T1, typename T2>
pair<T1,T2> make_pair(T1 a, T2 b)
{
    return {a,b};
}
```

```cpp
auto x = make_pair(1,2);                // x 是 pair<int,int>
auto y = make_pair(string("New York"),7.7); // y 是 pair<string,double>
```

如果无法从函数参数推导模板参数（§23.5.2），我们必须显式指定它。这是以与类模板中显式指定模板参数相同的方式完成的（§25.2, §25.3）。例如：

```cpp
template<typename T>
T* create();                            // 创建一个 T 并返回指向它的指针

void f()
{
    vector<int> v;                      // 类模板参数 int
    int p = create<int>();              // 函数模板参数 int
    int q = create();                   // 错误：无法推导模板参数
}
```

使用显式指定为函数模板提供返回类型是非常常见的。它允许我们定义对象创建函数族（例如，**create()**）和转换函数（例如，§27.2.2）。**static_cast、dynamic_cast** 等的语法（§11.5.2, §22.2.1）与显式限定的函数模板语法相匹配。

默认模板参数可用于在某些情况下简化显式限定（§25.2.5.1）。

### 23.5.2 函数模板参数推导

编译器可以从由以下结构组成的类型中推导类型模板参数 `T` 或 `TT`，以及非类型模板参数 `I`（§iso.14.8.2.1）：

| T | const T | volatile T |
|---|---|---|
| T* | T& | T[constant_expression] |
| type[I] | class_template_name<T> | class_template_name<T> |
| TT<T> | T<> | T<> |
| T type::* | T T::* | type T** |
| T (*)(args) | type T (*)(args) | T (type::*)(args) |
| type (type::*)(args TI) | T (T::*)(args TI) | type T (*)(args TI) |
| T (type::*)(args TI) | type (*)(args TI) | T (type::*)(args TI) |

这里，`args TI` 是一个可以通过递归应用这些规则确定 `T` 或 `I` 的参数列表，而 `args` 是一个不允许推导的参数列表。如果无法通过这种方式推导所有参数，则调用是模糊的。例如：

```cpp
template<typename T, typename U>
void f(const T*, U(*)(U));

int g(int);

void h(const char* p)
{
    f(p,g);    // T 是 char，U 是 int
    f(p,h);    // 错误：无法推导 U
}
```

查看 `f()` 的第一个调用的参数，我们可以轻松推导模板参数。查看 `f()` 的第二个调用，我们发现 `h()` 不匹配模式 `U(*)(U)`，因为 `h()` 的参数和返回类型不同。

如果一个模板参数可以从多个函数参数中推导，那么每次推导的结果必须是相同的类型。否则，该调用是一个错误。例如：

```cpp
template<typename T>
void f(T, T* p);

void g(int i)
{
    f(i,&i);            // 正常
    f(i,"Remember!");   // 错误，模糊：T 是 int 还是 T 是 const char？
}
```

### 23.5.2.1 引用推导

对左值和右值采取不同的动作可能很有用。考虑一个用于保存 `{integer,pointer}` 对的类：

```cpp
template<typename T>
class Xref {
public:
    Xref(int i, T* p)        // 存储指针：Xref 是所有者
        :index(i), elem(p), owner(true)
    { }

    Xref(int i, T& r)        // 存储指向 r 的指针，由其他对象拥有
        :index(i), elem(&r), owner(false)
    { }

    Xref(int i, T&& r)       // 将 r 移动到 Xref，Xref 是所有者
        :index(i), elem(new T{move(r)}), owner(true)
    { }

    ~Xref()
    {
        if(owner) delete elem;
    }
    //...
private:
    int index;
    T* elem;
    bool owner;
};
```

因此：

```cpp
string x {"There and back again"};

Xref<string> r1 {7,"Here"};                  // r1 拥有 string{"Here"} 的副本
Xref<string> r2 {9,x};                       // r2 仅引用 x
Xref<string> r3 {3,new string{"There"}};     // r3 拥有 string{"There"}
```

在这里，`r1` 选择 `Xref(int,string&&)`，因为 "Here" 是一个右值。类似地，`r2` 选择 `Xref(int,string&)`，因为 `x` 是一个左值。

左值和右值通过模板参数推导来区分：类型为 `X` 的左值被推导为 `X&`，右值被推导为 `X`。这与值绑定到非模板参数右值引用的行为不同（§12.2.1），但对于参数转发（§35.5.1）特别有用。考虑编写一个工厂函数，在自由存储区创建 `Xref` 并返回指向它们的 `unique_ptr`：

```cpp
template<typename T>
T&& std::forward(typename remove_reference<T>::type& t) noexcept; // §35.5.1
template<typename T>
T&& std::forward(typename remove_reference<T>::type&& t) noexcept;
```

```cpp
template<typename TT, typename A>
unique_ptr<TT> make_unique(int i, A&& a) // make_shared 的简单变体（§34.3.2）
{
    return unique_ptr<TT>(new TT(i,forward<A>(a)));
}
```

我们希望 **make_unique**<> 从参数构造 `T` 而不产生任何多余的副本。为此，保持左值/右值的区分至关重要。考虑：

```cpp
auto p1 = make_unique<Xref<string>>(7,"Here");
```

"Here" 是一个右值，因此调用 `forward(string&&)`，传递一个右值，从而调用 `Xref(int,string&&)` 从持有 "Here" 的字符串中移动。

更有趣（细微）的情况是：

```cpp
auto p2 = make_unique<Xref<string>>(9,x);
```

这里，**x** 是一个左值，因此调用 `forward(string&)`，传递一个左值：`forward()` 的 `T` 被推导为 `string&`，因此返回值变成 `string&&`，这意味着 `string&`（§7.7.3）。因此，对于左值 **x**，调用 `Xref(int,string&)`，从而 **x** 被复制。

不幸的是，`make_unique()` 不是标准库的一部分，但尽管如此它得到了广泛支持。使用可变参数模板进行转发（§28.6.3），定义一个可以接受任意参数的 `make_unique()` 相对容易。

### 23.5.3 函数模板重载

我们可以声明几个具有相同名称的函数模板，甚至可以声明函数模板和普通函数的组合具有相同的名称。当调用重载函数时，需要进行重载解析以找到要调用的正确函数或函数模板。例如：

```cpp
template<typename T>
T sqrt(T);
template<typename T>
complex<T> sqrt(complex<T>);
double sqrt(double);

void f(complex<double> z)
{
    sqrt(2);    // 类似于 int(int)
    sqrt(2.0);  // 类似于 (double)
    sqrt(z);    // sqrt<double>(complex<double>)
}
```

就像函数模板是函数概念的泛化一样，在存在函数模板时解析的规则也是函数重载解析规则的泛化。基本上，对于每个模板，我们找到最适合函数参数集合的特化。然后，我们将通常的函数重载解析规则应用于这些特化和所有普通函数（§10.14.8.3）：
