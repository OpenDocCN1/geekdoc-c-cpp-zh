

- 1. Args 中使用的类型必须支持 + 操作。这是一个非常微妙的要求，一旦违反，它就会严厉地向我们发出警告。这也是 Add 实现者的一种设计选择。与其使用 operator+，不如要求类型带有一个名为 Addition 的成员函数。当然，这将排除内置类型。如果我们忽略了这一点，就会再次得到那些难以看清的冗长错误信息。此时只有文档能提供帮助，但文档随着时间的推移可能与实现不一致。在这种情况下，我更倾向于由编译器进行检查，而不是依赖文档。

- 2. 操作 + 应该是 noexcept 的，因为 Add 本身是 noexcept。你最初注意到了吗？第 21 页及之前的清单 1.5 中 Add 的实现一直标记为 noexcept。为什么？因为它主要用于添加数字，我不希望在 3 + 4 这样的操作周围包裹 try-catch 块。但是由于 Add 是一个泛型函数，它也可以用于例如 std::string，后者可能会抛出异常。在 C++17 之前编写 operator+ 的 noexcept 检查是一个有趣的练习。

- 3. 操作 + 的返回类型应与 Args 匹配。另一个有趣且常被忽略的要求。如果类型 T 的 operator+ 返回类型 U，这会令人惊讶。有时，这种行为有充分的理由，但在 Add 的情况下似乎不太合理。让我们也对此加以限制。

要实现上述所有要求，标准为我们提供了 requires-expression。第 25 页的图 1.2 展示了 requires-expression 的样子。我将其读作类型为 requires 的构造函数。你也可以将其视为没有返回类型的函数。在名称 requires（始终相同）之后，我们有一个可选的参数列表。与常规函数一样，此参数列表可以为空或包含条目。重要的是要理解，requires-expression 仅在编译时用于评估其带来的不同要求。它永远不会进入我们的二进制文件。

我们可以在 requires-expression 的参数列表中定义的参数可以由任何可用类型组成，例如 int、char、std::string 或自定义类如 MyClass。由于 requires-expression 始终用于某种模板上下文中，我们也可以引用模板参数，如第 25 页的图 1.2 所示，使用 T 和 U。

![](img/bbaff37bce544830ce49dff9e08d5e59_25_0.png)

Figure 1.2: Parts of a requires-expression.

在类型的限定符方面，我们完全自由。我们可以说 requires-expression 接受 const T& 或 const T*。嗯，我们甚至可以开始进入东 const 和西 const 的争论。塑造这些参数将在以后帮助我们，当我们在 requires-expression 的主体中引用它们时，我们将在 §1.12.1 第 40 页中看到。

> ### requires-clause 与 requires-expression 的区别
> 
> requires-clause（C3、C5）是一个布尔表达式。requires-expression 更加复杂。这很像我们从 noexcept 中了解到的情况。我们可以说一个函数是 noexcept，但也可以查询一个函数是否是 noexcept。我们可以将 requires-clause 视为评估布尔表达式的 if，而 requires-expression 返回这样的布尔值。

## 1.5 requires-expression 中的要求类型

requires-expression 的主体可以使用四种不同的要求：

- 简单要求（SR）
- 嵌套要求（NR）
- 复合要求（CR）
- 类型要求（TR）

括号中的字母对用于在以下代码示例中引用。
我们将使用 Add 来探索前三种要求，以及我们在 §1.4 第 23 页中建立的要求。类型要求对 Add 没有意义。它在不使用 Add 的情况下进行解释。

### 1.5.1 简单要求

顾名思义，简单要求检查一件简单的事情，即某个语句是否有效。对于 Add 示例，清单 1.6 说明了一个简单要求，用于检查 Add 主体中使用的折叠表达式是否有效。

```cpp
requires(Args... args)
{
    (... + args);  // SR: args provides +
}
```

此检查确保传递给 Add 的类型提供 operator+。我们只需检查第一个要求。

### 1.5.2 嵌套要求

成功检查我们的要求后，我们来到了下一个要求，即嵌套要求。使用这种要求类型，我们可以实现要求 A 和 B，如清单 1.7 所示。嵌套要求可以嵌套所有其他要求类型。你可以将其视为在 requires-expression 内部启动新 requires-clause 的一种方式。

```cpp
requires(Args... args)
{
    (... + args);          // SR: args provides +
    requires are_same_v<Args...>; // NR: All types are the same
    requires sizeof...(Args) > 1; // NR: Pack contains at least two elements
}
```

嵌套要求评估表达式的返回值。在 ⑤ 的情况下，嵌套要求确保参数包中至少有两个元素。每个嵌套要求前面的 requires 至关重要。没有这个 requires，我们看到的是一个简单要求。尽管简单要求很出色，但此时它是错误的工具。在 ⑥ 的情况下，简单要求将始终返回 true，无论参数包中有多少个元素。只有前面的 requires 才使其成为嵌套要求。这是一个你不应该掉进去的陷阱。

一个重要的说明是，我们在 requires-expression 的可选参数列表中定义的所有参数都应仅作为未求值的操作数出现。这意味着这些可选局部参数可以用于 sizeof 或 decltype 表达式。但是，我们不能将它们传递给例如 constexpr 函数，因为即使在这种情况下，它们也会被求值。

### 1.5.3 复合要求

Add 函数的最后两个要求可以使用复合要求进行检查。我们可以使用复合要求检查两件事：表达式的返回类型和该表达式的 noexcept 属性。清单 1.8 显示了 Add 的 ⑦ 和 ⑧ 要求的复合要求。

```
requires(Args... args)
{
    (... + args);
    requires are_same_v<Args...>;
    requires sizeof...(Args) > 1;
}
CR: ...args is noexcept and the return type is the same as the first argument type
// { (... + args) } noexcept;
// { (... + args) } -> same_as<first_arg_t<Args...>>;
{ (... + args) } noexcept -> same_as<first_arg_t<Args...>>;
}
```

可能不出所料，复合要求使用花括号来形成作用域或复合语句。在这里，我们再次看到了 Add 的折叠表达式。我不喜欢这种重复，但这主要是因为 Add 示例很简单。在复合语句中的折叠表达式旁边，我们看到了 noexcept。这告诉编译器检查花括号中的表达式是否是 noexcept。如果不是，复合要求将产生 false。有了这个，我们就有一个非常简单的方法来检查表达式的 noexcept 属性。

表 1.2：四种不同的 requires-expression 类型

| 代码 | Requires-expression 类型 | 描述 |
| :--- | :--- | :--- |
| `(... + args);` | 简单要求 | 断言操作 `a + b` 是可能的。 |
| `requires are_same_v<Args...>;` | 嵌套要求 | 断言包 `Args` 的所有类型都是相同的类型。 |
| `{ (... + args) } noexcept;` | 复合要求 | 断言加法操作是 `noexcept`。 |
| `{ (... + args) } -> same_as<U>;` | 复合要求 | 断言加法操作的返回类型与 `U` 相同。 |
| `{ (... + args) } noexcept -> same_as<U>;` | 复合要求 | 两个复合要求的组合。断言加法操作的返回类型与 `U` 相同且该操作是 `noexcept`。 |

在 noexcept 之后，我们看到一个看起来像后置返回类型的标记序列，我们可以将其读作如此。这个类似后置返回类型的箭头后面跟着一个概念。此时，我们必须使用一个概念。类型特征在这里不起作用。The con-

