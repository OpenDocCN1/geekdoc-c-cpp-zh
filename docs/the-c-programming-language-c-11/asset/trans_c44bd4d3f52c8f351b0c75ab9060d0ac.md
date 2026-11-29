

```cpp
template<typename T, int N>
struct Array_type {
    using type = T;
    static constexpr int dim = N;
    ...
};
```

这个 Array_type 既不是标准库函数，也不是特别有用的函数。我只是借此展示如何编写一个简单的多参数、多返回值类型函数。它可以这样使用：

```cpp
using Array = Array_type<int,3>;
Array::type x; // x is an int
constexpr int s = Array::dim; // s is 3
```

类型函数是编译时函数。也就是说，它们只能接受在编译时已知的参数（类型和值），并产生可在编译时使用的结果（类型和值）。

大多数类型函数至少接受一个类型参数，但也有一些有用的类型函数不需要。例如，下面是一个返回适当字节数的整数类型的类型函数：

```cpp
template<int N>
struct Integer {
    using Error = void;
    using type = Select<N,Error,signed char,short,Error,int,Error,Error,Error,long>;
};
```

```cpp
typename Integer<4>::type i4 = 8; // 4-byte integer
typename Integer<1>::type i1 = 9; // 1-byte integer
```

Select 在 §28.3.1.3 中定义并解释。当然，可以编写只接受值并只产生值的模板，但我不将其视为类型函数。此外，constexpr 函数（§12.1.6）通常是表达值的编译时计算的更好方式。我可以使用模板在编译时计算平方根，但既然可以使用 constexpr 函数（§2.2.3、§10.4、§28.3.2）更清晰地表达算法，为什么还要这样做呢？

因此，C++ 类型函数大多是模板。它们可以使用类型和值执行非常通用的计算。它们是元编程的基础。例如，我们可能希望在对象较小时将其分配在栈上，否则分配在自由存储区：

```cpp
constexpr int on_stack_max = sizeof(std::string); // max size of object we want on the stack

template<typename T>
struct Obj_holder {
    using type = typename std::conditional<sizeof(T)<on_stack_max,
        Scoped<T>,    // first alternative
        On_heap<T>    // second alternative
    >::type;
};
```

标准库模板 conditional 是两个备选方案之间的编译时选择器。如果其第一个参数求值为 true，结果（作为成员类型呈现）是第二个参数；否则，结果是第三个参数。§28.3.1.1 展示了 conditional 的实现。在此例中，如果 X 的对象较小，Obj_holder<X> 的类型定义为 Scoped<X>；如果较大，则定义为 On_heap<X>。Obj_holder 可以这样使用：

```cpp
void f()
{
    typename Obj_holder<double>::type v1; // the double goes on the stack
    typename Obj_holder<array<double,200>>::type v2; // the array goes on the free store
    // ...
    v1 = 7.7; // Scoped provides pointer-like access (* and [])
    v2[77] = 9.9; // On_heap provides pointer-like access (* and [])
    ...
}
```

Obj_holder 示例并非假设性的。例如，C++ 标准在其用于保存类函数实体的函数类型（§33.5.3）定义中包含以下注释：“鼓励实现避免为小型可调用对象使用动态分配的内存，例如，当 f 的目标是仅保存对象的指针或引用以及成员函数指针的对象时”（§iso.20.8.11.2.1）。如果没有类似 Obj_holder 的东西，很难遵循这条建议。

Scoped 和 On_heap 如何实现？其实现很简单，不涉及任何元编程，但如下所示：

```cpp
template<typename T>
struct On_heap {
    On_heap() {p=new T;} // allocate
    ~On_heap() {delete p;} // deallocate
    T& operator->() { return *p; }
    T* operator->() const { return p; }
    On_heap(const On_heap&) = delete; // prevent copying
    On_heap operator=(const On_heap&) = delete;
    private:
    T* p; // pointer to object on the free store
};
```

```cpp
template<typename T>
struct Scoped {
    T& operator->() { return x; }
    T* operator->() const { return &x; }
    Scoped(const Scoped&) = delete; // prevent copying
    Scoped operator=(const Scoped&) = delete;
    private:
    T x; // the object
};
```

On_heap 和 Scoped 提供了很好的示例，说明泛型编程和模板元编程要求我们为一般概念的不同实现（这里，对象分配的概念）设计统一接口。

On_heap 和 Scoped 既可以用作成员，也可以用作局部变量。On_heap 始终将其对象放在自由存储区，而 Scoped 包含其对象。

§28.6 展示了如何为接受构造函数参数的类型实现 On_heap 和 Scoped 的版本。

## 28.2.1 类型别名

请注意，当我们使用 typename 和 ::type 提取成员类型时，Obj_holder（如同 int 一样）的实现细节会暴露出来。这是语言指定和使用方式的后果，过去 15 年来模板元编程代码的编写方式也是如此，C++11 标准中也是这样呈现的。我认为这不够理想。这让我想起 C 语言糟糕的旧时代，那时每个用户定义类型的出现都必须加上 struct 关键字作为前缀。通过引入模板别名（§23.6），我们可以隐藏 ::type 的实现细节，使类型函数看起来更像返回类型的函数（或像一个类型）。例如：

```cpp
template<typename T>
using Holder = typename Obj_holder<T>::type;

void f2()
{
    Holder<double> v1;    // the double goes on the stack
    Holder<array<double,200>> v2;  // the array goes on the free store
    // ...
    *v1 = 7.7;    // Scoped provides pointer-like access * and []
    v2[77] = 9.9; // On_heap provides pointer-like access * and []
    // ...
}
```

除在解释实现或标准具体提供的内容时外，我会系统地使用此类类型别名。当标准提供一个类型函数（例如称为“类型属性谓词”或“复合类型类别谓词”），如 conditional 时，我会定义相应的类型别名（§35.4.1）：

```cpp
template<typename C, typename T, typename F>
using Conditional = typename std::conditional<C,T,F>::type;
```

请注意，不幸的是，这些别名并非标准的一部分。

### 28.2.1.1 何时不使用别名

有一种情况直接使用 ::type 而非别名非常重要。如果只有一个备选方案应该是有效类型，则不应使用别名。首先考虑一个简单的类比：

```cpp
if (p) {
    p->(7);
    // ...
}
```

重要的是，如果 p 是 nullptr，我们不应进入该块。我们使用测试来查看 p 是否有效。同样，我们可能希望测试一个类型是否有效。例如：

```cpp
conditional<
    is_integral<T>::value,
    make_unsigned<T>,
    Error<T>
>::type
```

在此，我们测试 T 是否为整型（使用 std::is_integral 类型谓词），如果是，则生成该类型的无符号变体（使用 std::make_unsigned 类型函数）。如果成功，我们得到一个无符号类型；否则，我们将不得不处理 Error 指示器。

```cpp
typename make_unsigned<T>::type
```

如果尝试将其用于非整型，例如 std::string，我们将试图创建一个不存在的类型（make_unsigned<std::string>::type）。结果将是编译时错误。

在极少数无法始终使用别名来隐藏 ::type 的情况下，我们可以回退到更显式、面向实现的 ::type 风格。或者，我们可以引入一个 Delay 类型函数，以推迟类型函数的求值直到其使用：

```cpp
Conditional<
    is_integral<T>::value,
    DelayMake_unsigned<T>,
    Error<T>
>
```

完美 Delay 函数的实现并非易事，但对于许多用途，以下方法足够了：

```cpp
template<template<typename...> class F, typename... Args>
using Delay = F<Args...>;
```

这使用了模板模板参数（§25.2.4）和可变参数模板（§28.6）。无论我们选择哪种解决方案来避免不希望的实例化，这都是我只有带着些许忐忑才会涉足的专家领域。

## 28.2.2 类型谓词

谓词是返回布尔值的函数。如果你想编写接受类型作为参数的函数，显然你会希望询问关于参数类型的问题。例如：这是一个有符号类型吗？这个类型是多态的吗（即，它是否至少有一个虚函数）？这个类型是否派生自那个类型？

许多此类问题的答案编译器都知道，并通过一组标准库类型谓词（§35.4.1）向程序员公开。例如：

