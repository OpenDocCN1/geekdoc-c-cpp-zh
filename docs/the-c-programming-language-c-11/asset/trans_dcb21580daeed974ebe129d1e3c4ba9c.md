

## 28.3.2.1 使用类的递归

涉及更复杂状态或更精细参数化的迭代可以使用类来处理。例如，阶乘程序变为：

```cpp
template<int N>
struct Fac {
    static const int value = N*Fac<N-1>::value;
};
```

```cpp
template<>
struct Fac<1> {
    static const int value = 1;
};
```

```cpp
constexpr int x7 = Fac<7>::value;
```

更现实的示例，请参见 §28.5.2。

## 28.3.3 何时使用元编程

使用这里描述的控制结构，你可以在编译时计算几乎所有内容（受翻译限制允许）。剩下的问题是：你为什么要这么做？只有当这些技术能产生比替代技术更清晰、性能更好、更易于维护的代码时，我们才应该使用它们。元编程最明显的限制是，依赖于模板复杂用法的代码可能难以阅读且非常难以调试。模板的非平凡用法也会影响编译时间。如果你难以理解需要复杂实例化模式的代码在做什么，编译器可能也难以理解。更糟的是，维护你代码的程序员也可能难以理解。

元编程吸引聪明的人：

- 部分原因是，元编程允许我们表达那些在相同的类型安全和运行时性能水平下根本无法实现的事情。当改进显著且代码可维护时，这些是很好的——有时甚至是充分的——理由。

- 部分原因是，元编程允许我们炫耀自己的聪明才智。显然，这应当避免。

你怎么知道自己在元编程方面走得太远了？我使用的一个警示信号是，想要使用宏（§12.6）来隐藏那些已经变得太丑陋、无法直接处理的“细节”。考虑：

```cpp
#define IF(c,x,y) typename std::conditional<(c),x,y>::type
```

这走得太远了吗？它允许我们写

```cpp
IF(cond,Cube,Square) z;
```

而不是

```cpp
typename std::conditional<(cond),Cube,Square>::type z;
```

我使用了非常短的名称 IF 和较长的形式 std::conditional，从而使问题产生了偏向。

同样，更复杂的条件几乎会使所用字符数相等。根本区别在于，我必须编写 `typename` 和 `::type` 才能使用标准的术语。这暴露了模板实现技术。我想隐藏它，而宏确实做到了。然而，如果许多人需要协作且程序变得庞大，一点冗长比记号的分歧更可取。

反对 IF 宏的另一个严重论点是，其名称具有误导性：`conditional` 并不是传统 `if` 的“即插即用替代品”。`type` 代表了显著的差异：`conditional` 在类型之间进行选择；它不会直接改变控制流。有时它用于选择函数，从而表示计算中的一个分支；有时则不是。IF 宏隐藏了其功能的一个基本方面。类似的反对意见可以针对许多其他“合理”的宏提出：它们是根据某个程序员对其用途的特定想法来命名的，而不是反映基本功能。

在这种情况下，冗长、实现细节泄露和命名不佳的问题可以通过类型别名（`Conditional`；§28.2.1）轻松解决。一般来说，要努力寻找清理向用户展示的语法的方法，而不必发明私有语言。优先使用系统化技术，如特化和别名的使用，而不是宏技巧。对于编译时计算，优先使用 `constexpr` 函数而非模板，并在可行时将模板元编程实现细节隐藏在 `constexpr` 函数中（§28.2.2）。

或者，我们可以审视我们试图完成的事情的根本复杂性：

- [1] 是否需要显式测试？
- [2] 是否需要递归？
- [3] 我们能为模板参数编写概念（§24.3）吗？

如果问题 [1] 或 [2] 的答案是“是”，或者问题 [3] 的答案是“否”，我们应该考虑是否可能存在维护问题。也许某种形式的封装是可能的？请记住，每当实例化失败时，模板实现的复杂性就会对用户可见（“泄露出”）。此外，许多程序员确实会查看头文件，其中元程序的每个细节都立即暴露出来。

## 28.4 条件定义：Enable_if

编写模板时，我们有时希望为某些模板参数提供操作，而不为其他参数提供。例如：

```cpp
template<typename T>
class Smart_pointer {
  // ...
  T& operator*(); // return reference to whole object
  T* operator->(); // select a member (for classes only)
  // ...
}
```

如果 T 是类，我们应该提供 `operator->()`，但如果 T 是内置类型，我们根本无法这样做（按照通常的语义）。因此，我们希望有一种语言机制来表达：“如果这个类型具有这个属性，则定义以下内容。”我们可能会尝试显而易见的方法：

```cpp
template<typename T>
class Smart_pointer {
  ...
  T& operator*();       // return reference to whole object
  if (is_class<T>()) T* operator->();  // syntax error
  ...
}
```

然而，这行不通。C++ 不提供基于一般条件在定义之间进行选择的 `if`。但是，与 `Conditional` 和 `Select`（§28.3.1）一样，是有办法的。我们可以编写一个有些古怪的类型函数，使 `operator->()` 的定义具有条件性。标准库（在 `<type_traits>` 中）为此提供了 `enable_if`。`Smart_pointer` 示例变为：

```cpp
template<typename T>
class Smart_pointer {
  ...
  T& operator*();       // return reference to whole object
  Enable_if<is_class<T>::value,T*> operator->();  // select a member (for classes only)
  ...
}
```

与往常一样，我使用了类型别名和 `constexpr` 函数来简化记法：

```cpp
template<bool B, typename T>
using Enable_if = typename std::enable_if<B,T>::type;
```

```cpp
template<typename T> bool is_class() {
    return std::is_class<T>::value;
}
```

如果 `Enable_if` 的条件求值为 `true`，其结果是其第二个参数（这里是 `T`）。如果 `Enable_if` 的条件求值为 `false`，则其所属的整个函数声明将被完全忽略。在这种情况下，如果 `T` 是类，我们将获得返回 `T*` 的 `operator->()` 定义；如果不是，则不声明任何内容。

鉴于使用 `Enable_if` 定义的 `Smart_pointer`，我们得到：

```cpp
void f(Smart_pointer<double> p, Smart_pointer<complex<double>> q)
```

```cpp
auto d0 = p;       // OK
auto c0 = q;       // OK
auto d1 = q->real(); // OK
auto d2 = p->real(); // error: p doesn't point to a class object
...
```

你可能认为 `Smart_pointer` 和 `operator->()` 很异国情调，但有条件地提供（定义）操作非常常见。标准库提供了许多条件定义的示例，例如 `Alloc::size_type`（§34.4.2）以及当两个元素都可移动时 `pair` 可移动（§34.2.4.1）。语言本身只为指向类对象的指针定义 `->`（§8.2）。

在这种情况下，使用 Enable_if 对 operator->() 声明的阐述只是改变了我们从 p->real() 等示例中得到的错误类型：

- 如果我们无条件地声明 operator->()，我们会在 Smart_pointer<double>::operator->() 的定义实例化时得到“-> 用于非类指针”错误：
- 如果我们使用 Enable_if 有条件地声明 operator->()，如果在 Smart_pointer<double> 上使用 ->，我们会在 Smart_pointer<double>::operator->() 的使用点得到“Smart_pointer<double>::operator->() 未定义”错误：

无论哪种情况，除非在 T 不是类的 Smart_pointer<T> 上使用 ->，否则我们不会得到错误。

我们将错误检测和报告从 Smart_pointer<T>::operator->() 的实现移到了其声明处。根据编译器以及特别是错误发生在模板实例化嵌套的多深层次，这可能会产生显著差异。一般来说，精确指定模板以便尽早检测错误，比依赖捕获错误的实例化更可取。从这个意义上说，我们可以将 Enable_if 视为概念（§24.3）思想的一种变体：它允许对模板要求进行更精确的规范。

## 28.4.4.1 使用 Enable_if

对于许多用途，enable_if 的功能相当理想。然而，我们必须使用的记法往往很别扭。考虑：

```cpp
Enable_if<is_class<T>::value,T> operator->();
```

实现细节相当明显地暴露出来。然而，实际表达的内容非常接近最小理想：

```cpp
declare_if<is_class<T>::value> T operator->(); // not C++
```

然而，C++ 没有用于选择声明的 declare_if 构造。

使用 Enable_if 修饰返回类型将其放在前面，你可以看到它，并且它逻辑上属于那里，因为它影响整个声明（而不仅仅是返回类型）。然而，有些声明没有返回类型。考虑 vector 的两个构造函数：

```cpp
template<typename T>
class vector<T> {
public:
    vector(size_t n, const T& val); // n elements of type T with value val
    template<typename Iter>
    vector(Iter b, Iter e); // initialize from [b,e)
    // ...
};
```

这看起来足够无害，但接受元素数量的构造函数会一如既往地造成混乱。考虑：

```cpp
vector<int> v(10,20);
```

这是 10 个值为 20 的元素，还是试图从 [10:20] 初始化？标准要求前者，但上面的代码会天真地选择后者，因为第一个构造函数需要 int 到 size_t 的转换，而 int 对则与模板完美匹配

