
- [1] 找出将参与重载解析的函数模板特化集（§23.2.2）。做法是考虑每个函数模板，并决定如果在作用域内没有其他同名函数模板或函数，将会使用哪些模板实参（如果有的话）。对于调用 `sqrt(2)`，这会使 `sqrt<double>(complex<double>)` 和 `sqrt<complex<double>>(complex<double>)` 成为候选。另见 §23.5.3.2。

- [2] 如果两个函数模板都可以调用，并且其中一个比另一个更特化（§25.3.3），则在后续步骤中只考虑最特化的模板函数。对于调用 `sqrt(2)`，这意味着 `sqrt<double>(complex<double>)` 优先于 `sqrt<complex<double>>(complex<double>)`；任何匹配 `sqrt<T>(complex<T>)` 的调用也匹配 `sqrt<T>(T)`。

- [3] 像处理普通函数一样（§12.3），对这一组函数以及任何普通函数进行重载解析。如果函数模板的某个实参已由模板实参推导（§23.5.2）确定，则不能对该实参再应用提升、标准转换或用户定义转换。对于 `sqrt(2)`，`sqrt<int>(int)` 是精确匹配，因此优先于 `sqrt(double)`。

- [4] 如果一个函数和一个特化是同等好的匹配，则优先选择该函数。因此，对于 `sqrt(2.0)`，`sqrt(double)` 优先于 `sqrt<double>(double)`。

- [5] 如果找不到匹配，则该调用是错误的。如果最终有两个或更多同等好的匹配，则该调用有歧义，并且是错误的。

例如：

```cpp
    template<typename T>
    T max(T,T);

    const int s = 7;

    void k()
    {
        max(1,2);       // max<int>(1,2)
        max('a','b');   // max<char>('a','b')
        max(2.7,4.9);   // max<double>(2.7,4.9)
        max(s,7);       // max<int>(int(s),7) (trivial conversion used)

        max('a',1);     // error: ambiguous: max<char,char>() or max<int,int>()?
        max(2.7,4);     // error: ambiguous: max<double,double>() or max<int,int>()?
    }
```

最后两个调用的问题在于，我们直到模板参数被唯一确定之后才应用提升和标准转换。没有规则告诉编译器优先选择一种解析而不是另一种。在大多数情况下，语言规则将微妙的决策留给程序员可能是好事。与令人惊讶的歧义错误相对的另一种选择，是意外解析带来的令人惊讶的结果。人们对重载解析的“直觉”差异很大，因此不可能设计出一套完全直观的重载解析规则。

### 23.5.3.1 歧义消解

我们可以通过显式限定来消解这两个歧义：

```cpp
void f()
{
    max<int>('a',1);        // max<int>(int('a'),1)
    max<double>(2.7,4);     // max<double>(2.7,double(4))
}
```

或者，我们可以添加合适的声明：

```cpp
inline int max(int i, int j) { return max<int>(i,j); }
inline double max(int i, double d) { return max<double>(i,d); }
inline double max(double d, int i) { return max<double>(i,d); }
inline double max(double d1, double d2) { return max<double>(d1,d2); }

void g()
{
    max('a',1);      // max<int>(a,1)
    max(2.7,4);      // max(2.7,4)
}
```

对于普通函数，适用普通的重载规则（§12.3），而使用 `inline` 可确保不会引入额外开销。

`max()` 的定义很简单，因此我们本可以直接实现比较，而不是调用 `max()` 的特化。不过，使用该模板的显式特化是定义这类解析函数的一种简便方法，并且可以通过避免在多个函数中几乎相同的代码来帮助维护。

### 23.5.3.2 实参替换失败

当为函数模板寻找一组实参的最佳匹配时，编译器会考虑这些实参能否按照完整函数模板声明（包括返回类型）所要求的方式使用。例如：

```cpp
template<typename Iter>
typename Iter::value_type mean(Iter first, Iter last);

void f(vector<int>& v, int* p, int n)
{
    auto x = mean(v.begin(),v.end());   // OK
    auto y = mean(p,p+n);               // error
}
```

这里，`x` 的初始化成功，因为实参匹配，并且 `vector<int>::iterator` 有一个名为 `value_type` 的成员。`y` 的初始化失败，因为即使实参匹配，`int*` 也没有名为 `value_type` 的成员，所以我们不能说：

```cpp
int::value_type mean(int, int);      // int* does not have a member called value_type
```

然而，如果还有另一个 `mean()` 的定义呢？

```cpp
template<typename Iter>
typename Iter::value_type mean(Iter first, Iter last);    // #1

template<typename T>
T mean(T*,T*);    // #2
```

```cpp
void f(vector<int>& v, int* p, int n)
{
    auto x = mean(v.begin(),v.end());    // OK: call #1
    auto y = mean(p,p+n);                // OK: call #2
}
```

这样可行：两个初始化都成功。但是，为什么在尝试将 mean(p,p+n) 与第一个模板定义匹配时没有出错呢？实参完全匹配，但通过代入实际模板实参（int*），我们得到函数声明：

```cpp
int*::value_type mean(int*,int*);    // int* does not have a member called value_type
```

当然，那是无意义的：指针没有成员 value_type。幸运的是，考虑这个可能的声明本身并不是错误。有一条语言规则（§iso.14.8.2）规定，这样的替换失败不是错误。它只是导致该模板被忽略；也就是说，该模板不会向重载集贡献一个特化。这样一来，mean(p,p+n) 匹配声明 #2，于是调用 #2。

如果没有“替换错误不是失败”这条规则，即使存在无错误的替代方案（例如 #2），我们也会得到编译时错误。更重要的是，这条规则给了我们一种在模板之间进行选择的一般工具。基于该规则的技术在 §28.4 中有描述。特别地，标准库提供了 enable_if 来简化模板的条件定义（§35.4.2）。

这条规则以一个难以发音的首字母缩略词 SFINAE 而闻名（Substitution Failure Is Not An Error，替换失败不是错误）。SFINAE 常被用作动词，其中“F”发音为“v”：“我用 SFINAE 把那个构造函数消掉了。”这听起来相当令人印象深刻，但我倾向于避免使用这种行话。“该构造函数被一次替换失败消掉了”对大多数人来说更清楚，并且对英语的破坏也更小。

因此，如果在为解析函数调用而生成候选函数的过程中，编译器发现自己在生成一个无意义的模板特化，那么该候选不会被加入重载集。如果一个模板特化会导致类型错误，就认为它是无意义的。在这一点上，我们只考虑声明；除非实际被使用，否则不考虑（或生成）模板函数定义和类成员定义。例如：

```cpp
template<typename Iter>
Iter mean(Iter first, Iter last)    // #1
{
    typename Iter::value_type = *first;
    // ...
}

template<typename T>
T* mean(T*,T*);    // #2
```

```cpp
void f(vector<int>& v, int* p, int n)
{
    auto x = mean(v.begin(),v.end());    // OK: call #1
    auto y = mean(p,p+n);                // error: ambiguous
}
```

`mean()` #1 的声明对于 `mean(p,p+n)` 是没问题的。编译器不会开始实例化该 `mean()` 的函数体，并因类型错误而将其消除。
这里，结果是一个歧义错误。如果 `mean()` #2 不存在，则会选择声明 #1，而我们将遭受实例化时错误。因此，一个函数可能被选为最佳匹配，但仍然无法编译。

### 23.5.3.3 重载与派生

重载解析规则确保函数模板与继承正确交互：

```cpp
template<typename T>
    class B { /* ... */ };
template<typename T>
    class D : public B<T> { /* ... */ };

template<typename T> void f(B<T>*);

void g(B<int>* pb, D<int>* pd)
{
    f(pb);        // f<int>(pb) of course
    f(pd);        // f<int>(static_cast<B<int>*>(pd));
                  // standard conversion D<int>* to B<int>* used
}
```

在这个例子中，函数模板 `f()` 接受任何类型 `T` 的 `B<T>*`。我们有一个类型为 `D<int>*` 的实参，因此编译器很容易推导出，通过选择 `T` 为 `int`，该调用可以唯一地解析为对 `f(B<int>*)` 的调用。

### 23.5.3.4 重载与非推导参数

不参与模板参数推导的函数实参，完全按照非模板函数的实参来处理。特别地，通常的转换规则适用。考虑：

```cpp
template<typename T, typename C>
T get_nth(C& p, int n);    // get the nth element
```

这个函数大概返回类型为 `C` 的容器的第 n 个元素的值。由于在调用中 `C` 必须从 `get_nth()` 的实际实参推导出来，因此转换不适用于第一个实参。然而，第二个实参完全是普通的，因此会考虑所有可能的转换。例如：
