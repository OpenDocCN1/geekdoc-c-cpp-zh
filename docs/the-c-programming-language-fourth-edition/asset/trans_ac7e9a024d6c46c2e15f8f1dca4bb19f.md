

## 794 元编程

## 第 28 章

```cpp
return (i<2)?1:fac(i-1);
}
```

```cpp
constexpr int x6 = fac(6);
```

我觉得这比用函数模板来表达这一想法更清晰，不过各人品味不同，而且有些算法最好通过把终止情形与一般情形分开来表达。非模板版本对编译器来说处理起来略微容易一些。当然，运行时性能是完全相同的。

constexpr 版本既可用于编译期求值，也可用于运行期求值。模板（元编程）版本则只能用于编译期。

### 28.3.2.1 使用类进行递归

涉及更复杂状态或更精细参数化的迭代可以用类来处理。例如，阶乘程序就变成：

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

更贴近实际的例子见 §28.5.2。

### 28.3.3 何时使用元编程

使用这里描述的控制结构，你可以在编译期计算绝对任何东西（在翻译限制允许的范围内）。问题依然存在：你为什么想要这样做？只有当这些技术能比其他技术产生更清晰、性能更好、更易维护的代码时，我们才应该使用它们。元编程最明显的约束是，依赖于模板编译期用法的代码可能难以阅读、极难调试。非平凡的模板用法也会影响编译时间。如果你很难理解需要复杂实例化模式的代码中究竟发生了什么，编译器可能也是如此。更糟的是，来维护你代码的程序员也可能如此。

模板元编程吸引着聪明人：

-   部分原因是，元编程让我们能够表达那些在同等类型安全性和运行时性能下根本无法做到的事情。当改进显著且代码可维护时，这些都是好的理由——有时甚至是无可抗拒的理由。
-   部分原因是，元编程让我们可以炫耀自己的聪明。显然，这是应当避免的。

你怎么知道自己使用元编程已经走得太远了？我用到的一个警示信号是：有一种冲动想用宏（§12.6）来隐藏那些已经丑陋到无法直接处理的“细节”。请看：

```cpp
#define IF(c,x,y) typename std::conditional<(c),x,y>::type
```

这算走得太远吗？它让我们可以写

```cpp
IF(cond,Cube,Square) z;
```

而不是

```cpp
typename std::conditional<(cond),Cube,Square>::type z;
```

我使用非常短的名字 IF 和冗长的形式 std::conditional，已经使这个问题带有偏向性了。

### 第 28.3.3 节 何时使用元编程

同样，一个更复杂的条件几乎会使所用字符数持平。根本的区别在于，要使用标准的术语，我必须写出 typename 和 ::type。

这就把模板的实现技术暴露出来了。我想把它隐藏起来，而宏做到了这一点。

然而，如果许多人需要协作、程序变得庞大，那么稍微冗长一点也比记法出现分歧更可取。

反对 IF 宏的另一个严肃理由是它的名字有误导性：conditional 并不是传统 if 的“直接替代品”。那个 ::type 代表着一种重大差异：conditional 在类型之间进行选择；它并不直接改变控制流。有时它被用来选择一个函数，从而表示计算中的一个分支；有时则不是。IF 宏隐藏了其功能的一个本质方面。类似的反对意见也可以针对许多其他“明智的”宏：它们的命名依据的是某位程序员对其用途的特定想法，而不是反映根本的功能。

在这种情况下，冗长、实现细节泄漏以及命名不佳这些问题，都可以通过一个类型别名（**Conditional**；§28.2.1）轻松解决。一般来说，要努力寻找在不发明私人语言的前提下清理呈现给用户之语法的方法。相比宏的黑客手段，优先选择系统化的技术，例如特化和别名的使用。对于编译期计算，优先选择 **constexpr** 函数而非模板，并在可行时把模板元编程的实现细节隐藏在 **constexpr** 函数中（§28.2.2）。

或者，我们可以审视我们试图做的事情本身的根本复杂度：

-   [1] 它需要显式的测试吗？
-   [2] 它需要递归吗？
-   [3] 我们能为模板参数写出概念（§24.3）吗？

如果问题 [1] 或 [2] 的答案是“是”，或者问题 [3] 的答案是“否”，我们就应当考虑是否可能存在维护问题。也许某种形式的封装是可行的？

请记住，每当一次实例化失败时，模板实现的复杂性就会对用户可见（“泄漏出来”）。此外，许多程序员确实会去查看头文件，而元程序的每一个细节在那里都立即暴露无遗。

### 28.4 条件定义：Enable_if

当我们编写模板时，有时想为某些模板参数提供某个操作，而不为另一些提供。例如：

```cpp
template<typename T>
class Smart_pointer {
// ...
T& operator*(); // return reference to whole object
T* operator->(); // select a member (for classes only)
// ...
}
```

如果 T 是一个类，我们应当提供 operator->()，但如果 T 是内置类型，我们就根本无法这样做（按通常的语义）。因此，我们想要一种语言机制来表达：“如果这个类型具有这个属性，就定义下面这些。”我们可能会尝试显而易见的做法：

```cpp
template<typename T>
class Smart_pointer {
// ...
T& operator*(); // return reference to whole object
if (Is_class<T>()) T* operator->(); // syntax error
// ...
}
```

然而，那样行不通。C++ 并没有提供一种能基于一般条件在多个定义之间进行选择的 if。但是，就像 Conditional 和 Select（§28.3.1）一样，是有办法的。我们可以写一个有些奇特的类型函数，使 operator->() 的定义成为条件性的。标准库（在 <type_traits> 中）为此提供了 enable_if。Smart_pointer 示例变成：

```cpp
template<typename T>
class Smart_pointer {
 // ...
 T& operator*(); // return reference to whole object
 Enable_if<Is_class<T>(),T>* operator->(); // select a member (for classes only)
 // ...
}
```

像往常一样，我使用类型别名和 constexpr 函数来简化记法：

```cpp
template<bool B, typename T>
using Enable_if = typename std::enable_if<B,T>::type;
template<typename T> bool Is_class()
{
 return std::is_class<T>::value;
}
```

如果 Enable_if 的条件求值为 true，其结果就是它的第二个参数（这里是 T）。如果 Enable_if 的条件求值为 false，那么包含它的整个函数声明都会被完全忽略。在这种情况下，如果 T 是一个类，我们就得到一个返回 T* 的 operator->() 定义；如果不是，我们就不声明任何东西。

给定使用 Enable_if 的 Smart_pointer 定义，我们得到：

```cpp
void f(Smart_pointer<double> p, Smart_pointer<complex<double>> q)
{
auto d0 = *p; // OK
auto c0 = *q; // OK
auto d1 = q->real(); // OK
auto d2 = p->real(); // error : p doesn’t point to a class object
// ...
}
```

你也许觉得 Smart_pointer 和 operator->() 很奇特，但有条件地提供（定义）操作是非常常见的。标准库提供了许多条件定义的例子，例如 Alloc::size_type（§34.4.2），以及当 pair 的两个元素都可移动时 pair 才是可移动的（§34.2.4.1）。

语言本身只为指向类对象的指针定义 ->（§8.2）。

### 第 28.4 节 条件定义：Enable_if

在这种情况下，用 Enable_if 对 operator->() 声明的精细化，只是改变了我们从诸如以下的示例中得到的错误种类

