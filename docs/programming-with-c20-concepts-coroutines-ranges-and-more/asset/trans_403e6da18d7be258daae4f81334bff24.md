

你所看到的全部是来自 STL 的 same_as。它的目的是比较两种类型并检查它们是否相同。如果你仔细看第 27 页的清单 1.8，你会发现我只向 same_as 传递了一个参数，即 first_arg_t 的结果类型。那么，第二个参数在哪里？答案是，编译器将行首复合语句的结果类型作为第一个参数注入。很方便，对吧？

基本上，这里呈现的复合要求形式一次性完成两项检查。它检查表达式的 noexcept 状态和结果类型。我们可以将其拆分为两个步骤，只需省略 noexcept 之后的所有内容来检查 noexcept。然后，通过从所示行中删除 noexcept，在第二个检查中执行返回类型检查。我更倾向于将两个检查合并在一个语句中。

第 28 页的表 1.2 以紧凑的方式概括了所有四种 requires 表达式。

好了，到此为止，我们已经创建了一个 requires 表达式，用于检查我们在第 23 页 §1.4 中确立的 Add 的所有要求。接下来，我们来看看如何将这个 requires 表达式附加到函数 Add 上。

## 1.5.4 类型要求

在 requires 表达式中，我们可以拥有的最后一种要求变体是类型要求。这种要求断言某个类型是有效的。清单 1.9 定义了一个名为 containerTypes 的概念，用于检查给定类型 T 是否提供了 C++ 中 STL 分配容器通常提供的所有类型。

```
template<typename T>
concept containerTypes = requires(T t)
{
    // Testing for various types in T
    typename T::value_type;
    typename T::size_type;
    typename T::allocator_type;
    typename T::iterator;
    typename T::const_iterator;
};
```

在这里你可以看到，类型要求总是以 typename 开头。如果省略 typename，我们就回到了简单要求。

## 1.6 临时约束

最简单的形式是将在第 25 页 §1.5 中构建的 requires 表达式附加到 Add 的 requires 子句上，如清单 1.10 所示。

```
template<typename... Args>
requires requires(Args... args)
{
    (... + args);
    requires are_same_v<Args...>;
    requires sizeof...(Args) > 1;
    {
        (... + args) noexcept -> same_as<first_arg_t<Args...>>;
    }
}

auto Add(Args&&... args)
{
    return (... + args);
}
```

灰色部分是我们在第 25 页 §1.5 中开发的代码，即 requires 表达式。你可以看到，requires 表达式的第一行（即以 requires 开头的那一行）前面还有一个 requires。所以我们有了 requires requires。我们在这里寻找的是所谓的临时约束。第一个 requires 引入了 requires 子句，即第 23 页图 1.1 中的 C2，而第二个 requires 则启动 requires 表达式。当然，我们也可以将 requires 表达式附加到尾随 requires 子句上，即第 23 页图 1.1 中的 C5。

虽然临时约束很方便，但它也是代码异味的第一个迹象。我们刚花了一些时间开发 requires 表达式，但我们只能在一个地方使用它。是的，我认为复制粘贴是不可行的。Add 的 requires 表达式可能是某种仅适用于 Add 的特殊东西。在这种情况下，在临时约束中使用它是可以的，但这对大多数要求来说并不成立。在使用临时约束之前，请务必三思。

![](img/bbaff37bce544830ce49dff9e08d5e59_31_0.png)

图 1.3：概念的元素。

我们如何做得更好？你注意到我还没有向你展示 Concepts 吗？之前只展示了概念的构建块和应用领域。既然我们有了 requires 表达式，让我们开始用它来创建一个 Concept 吧。

## 1.7 定义一个概念

我们继续使用 Add，并使用第 25 页 §1.5 中的 requires 表达式来构建我们的第一个概念。图 1.3 说明了概念的组成部分。

概念总是以模板头开始。原因是概念是泛型代码中的谓词，这使它们成为模板。概念的模板头与任何其他函数或类模板的模板头具有相同的能力和限制。我们可以使用类型和非类型模板参数（NTTPs）、class 或 typename，或一个概念来声明模板类型参数。

在模板头之后，图 1.3 显示了新关键字 concept。这启动了概念，并告诉编译器这是一个概念的定义，而不是例如变量模板。

当然，概念必须有一个名称。我选了 MyConcept，是的，我知道，一个很棒的名字。在概念名称之后，我们看到等号后跟要求。我们将这些要求分配给我们的概念 MyConcept。正如你所看到的，这些要求可以使用布尔代数组合在一起。图 1.3 还显示，我们可以使用概念或类型特征作为要求。

有了这些知识，我们可以查看第 30 页的清单 1.10，它使用了 Add 的 requires 表达式，并这次将其附加到一个名为 Addable 的概念上。

```
template<typename ... Args>
concept Addable = requires(Args ... args)
{
    ( ... + args);
    requires are_same_v<Args...>;
    requires sizeof...(Args) > 1;
    { ( ... + args ) } noexcept -> same_as<first_arg_t<Args...>>;
}

template<typename ... Args>
requires Addable<Args...>
auto Add(Args&& ... args)
{
    return ( ... + args);
}
```

再次强调，灰色部分是第 25 页 §1.5 中的 requires 表达式。除了概念 Addable 之外，清单 1.11 显示了 Add 本身如何通过使用概念而发生变化。我们现在在 Add 的 requires 子句中使用 Addable。这有助于使 Add 更易读，我认为这是一项有价值的改进。另一部分是 Addable 现在可重用了。我们将它与其他具有类似要求的函数（而不是 Add）一起使用。

## 1.8 测试要求

到目前为止，我们已经了解了不同的要求类型、如何应用它们，以及它们如何适配 requires 子句或概念。是时候谈谈如何验证我们的要求或概念了。正如我之前所说，我们将在未来花大量时间开发概念，因此我们也应该能够像测试常规代码一样测试它们。

测试概念的好处是，我们已经具备了所有必要条件。请记住，概念只存在于编译时。我们有一个工具可以使用 static_assert 在编译时检查事物，无需检查测试框架。

我们继续使用 Add，或者更确切地说，使用我们创建的概念 Addable。要测试各种组合，一个类型必须对 Addable 有效（或者，当然，无效）。我更喜欢创建一个模拟不同类型的存根。这样的存根在清单 1.12 中所示。

```
// A Class template stub to create the different needed properties
template<bool nexcept, bool operatorPlus, bool validReturnType>
struct Stub {
    // B Operator plus with controlled nexcept can be enabled
    Stub& operator+(const Stub& rhs) noexcept(nexcept)
    requires(operatorPlus && validReturnType)
    { return *this; };

    // C Operator plus with invalid return type
    int operator+(const Stub& rhs) noexcept(nexcept)
    requires(operatorPlus && not validReturnType)
    { return {}; };
};

// D Create the different stubs from the class template
using NoAdd = Stub<true, false, true>;
using ValidClass = Stub<true, true, true>;
using NotNoexcept = Stub<false, true, true>;
using DifferentReturnType = Stub<true, true, false>;
```

在这里，Stub 是一个带有三个 NTTPs 的类模板。第一个 nexcept 控制 Stub 中 operator+ 的实现是否为 noexcept。第二个参数 operatorPlus 在 Stub 的 operator+ 上使用尾随 requires 子句来启用或禁用该运算符。最后，validReturnType 决定 operator+ 的返回类型是 Stub（根据我们对 Addable 的要求，这是有效的）还是 int。选择 int 是任意的。只需要一个不同于 Stub 的东西即可。

在清单 1.12 的底部（D 处），你可以看到 Stub 不同参数组合的更有意义的 using 别名。例如，我不容易记住 Stub<true, false, true> 的作用，但我明白 ValidClass 意味着该类型应被 Addable 接受。

