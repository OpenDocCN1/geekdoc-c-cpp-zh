# C++20 编程：概念、协程、范围及更多





谢谢，布里吉特和卡尔！你们为我打开了世界。你们一直都在那里，支持我，让我找到自己的道路，塑造了今天的我。

致弗兰齐斯卡，没有她，我无法完成这个项目。她从不厌倦提醒我自己的才华，在我疲惫时激励我，让我保持专注。这里还可以写很多。我想以此结束：谢谢！

## 使用代码示例

本书旨在协助您在日常工作或爱好中。本书中的所有示例均根据 MIT 许可证发布。

采用 MIT 许可证的主要原因是为了避免不确定性。这是一个广泛确立的开源许可证，且限制不多。这应该使其即使在闭源项目中也易于使用。如果您需要专用许可证或有任何疑问，欢迎随时联系我。

### 代码下载

本书示例的源代码可在 https://github.com/andreasfertig/programming-with-cpp20 获取

### 使用的编译器

- g++ 11.1.0
- clang version 13.0.0

## 关于作者

**安德烈亚斯·费蒂格**，Unique Code GmbH 首席执行官，是 C++ 标准 11 至 20 的资深培训师和讲师。

安德烈亚斯参与 C++ 标准化委员会，该委员会负责开发新标准。在国际会议上，他介绍如何将代码写得更好。他发表专业文章，例如为 iX 杂志撰写，并出版了多本 C++ 教材。

通过 C++ Insights (https://cppinsights.io)，安德烈亚斯创建了一种国际公认的工具，使用户能够窥探 C++ 的内部工作原理，从而更好地理解各种构造。

在担任培训师和顾问之前，他曾在 Philips Medizin Systeme GmbH 工作十年，担任 C++ 软件开发人员和架构师，专注于嵌入式系统。

您可以在 andreasfertig.info 以及他的博客 andreasfertig.blog 上找到他。

## 关于本书

《使用 C++20 进行编程》教授具有 C++ 经验的程序员 C++20 的新特性以及如何应用它们。它假设读者具备 C++11 知识。如有必要，将简要介绍 C++11 和 C++20 之间标准的元素。

您将从所谓的四大特性开始学习：概念（Concepts）、协程（Coroutines）、std::ranges 和模块（modules）。四大特性之后是更多虽小却同样重要的特性。您将了解 std::format，这是 C++ 中格式化字符串的新方式。在第 6 章，您将了解一种新运算符，即所谓的飞船运算符（spaceship operator），它能让您编写更少代码。

随后，您将探索语言的各种改进，以确保更一致性并减少意外。您将了解 C++20 中 lambda 表达式的改进，以及现在可以作为非类型模板参数传递的新元素。您的下一站是 STL 的改进。

当然，在学习 constexpr 世界的最新动态之前，您不会结束这本书。

### 风格与约定

以下展示了程序的执行。我在此使用了 Linux 方式，并省略了提供所需输出名称，因此程序名为 .out。

```
$ ./a.out
Hello, Programming with C++20!
```

- <string> 表示名为 string 的头文件

- [[xyz]] 标记名为 xyz 的 C++ 属性。

不时，我会使用 C++11 之后标准中的元素。我会在专门的标准框中解释这些元素，如下所示：

| 0.1 C++14: 示例元素 | :--- |
| 来自 C++14 的示例元素。 |

这些框携带引入该元素的标准，并编号，以便我可以像这样引用它们：标准框 0.1。

所有清单均有编号，有时带有我这样引用的注释 Ⓐ。

如果引用不在同一页，参考文献会携带页码。例如，标准框 0.1 没有页码，因为它出现在同一页。

### 反馈

本书在 Leanpub (https://leanpub.com/programming-with-cpp20) 上以数字版形式出版。全彩和平装黑白版可在 Amazon 上购买。如果您注明所指的书籍类型，将不胜感激。

无论如何，我非常感谢您的反馈。无论是拼写错误、语法问题、变量和函数命名还是逻辑问题，请向我报告。您可以将反馈发送至 books@andreasfertig.info。

### 致谢

我想感谢所有审阅本书草稿并给予我宝贵反馈的人。谢谢！所有这些反馈都帮助改进了本书。以下是提供反馈的人员名单：弗拉基米尔·克里波瓦洛夫、赫里斯蒂扬·内韦利诺夫、约翰·普莱斯、彼得·索默拉德、萨利姆·帕姆库克 等人。

特别感谢弗兰·布翁特彭，ACCU 的 Overload 杂志编辑。她从一开始就提供了详尽的反馈，并从不厌倦指出一些语法问题，同时仔细审视我的代码示例，帮助我使它们更好。

## 修订历史

- 2021-01-30：首个版本 (Leanpub)
- 2021-04-22：根据反馈进行各种拼写和语法更新。添加第 9 章。(Leanpub)
- 2021-10-01：添加第 3 章。(Leanpub)
- 2021-10-15：添加第 10 章。(Leanpub)
- 2021-10-18：根据反馈进行各种拼写和语法更新。修正清单编号。改进框的样式 (Leanpub)
- 2021-10-25：添加第 4 章。各种布局改进。(Leanpub)
- 2021-10-27：添加第 11 章。各种布局改进。(Leanpub)
- 2021-11-10：添加第 12 章，重写第 1 章。各种布局改进。(Leanpub)
- 2021-11-26：全面发布 (Leanpub, Amazon)


# 第 1 章

# 概念：强类型泛型代码的谓词

模板自 C++ 早期起就已存在。最近的标准更新添加了新特性，例如可变参数模板。模板支持泛型编程（GP），即抽象具体算法以获得泛型算法的理念。然后可以将它们与不同类型组合使用，从而产生各种各样的软件，而无需为每种类型提供专用算法。GP 或模板元编程（TMP）是强大的工具。例如，标准模板库（STL）大量使用它们。

然而，模板代码一直有点，嗯，笨拙。当我们编写泛型函数时，只需编写一次函数；然后它可以应用于各种不同的类型。遗憾的是，当使用不支持的类型使用模板时，查找任何错误都需要很好地理解编译器的错误信息。我们面对这种编译器错误信息所需要的只是一个针对该类型未定义的缺失 operator<。问题在于我们无法指定要求来防止误用，同时又能给出清晰的错误信息。

## Concepts vs 概念 vs concept

本章还带来一个额外的挑战。本章将讨论的语言特性称为 Concepts。我们也可以自己定义一个概念，并且有一个 concept 关键字。当我指代特性本身时，它拼写为大写 C，即 Concepts。小写版本用于指代单个概念定义，而代码字体版本 concept 指代关键字。

## 1.1 Concepts 之前的编程

让我们考虑一个简单的泛型 Add 函数。该函数应能够对传递给它的任意数量的值求和并返回结果。大致如下：

```
const int x = Add(2, 3, 4, 5);
const int y = Add(2, 3);
const int z = Add(2, 3.0); // A This should not compile
```

虽然 Add 的前两次调用（x 和 y）没问题，但第三次调用应导致编译错误。当我们考虑隐式转换时，即因为 3.0 而从 int 到 double 的提升。隐式转换可能是件好事，但在这种情况下，我更倾向于显式性而非精度丢失的风险。此处 Add 应仅接受相同数据类型的任意数量的值。

为了让实现稍微具有挑战性，假设我们不希望在 Add 中使用 static_assert 来检查所有参数是否为相同类型。我们希望能够为 Add 提供一个重载，以处理某些整数提升的情况。

要了解 Concepts 的威力，我们从 C++17 中的实现开始。对于 Add 的实现，我们显然需要一个可变参数函数模板以及一些辅助函数。我在此展示的实现需要两个辅助函数，are_same_v 和 first_arg_t。你可以在清单 1.1 中看到实现。

```
template<typename T, typename... Ts>
constexpr inline bool are_same_v =
    std::conjunction_v<std::is_same<T, Ts>...>;
```





```
template<typename T, typename...>
struct first_arg {
using type = T;
};

template<typename... Args>
using first_arg_t = typename first_arg<Args...>::type;
```

are_same_v 的工作是，借助类型萃取 std::is_same 和 std::conjunction_v，确保传递给 are_same_v 的参数包中的所有类型都相同。为此，该变量模板使用了常见的技巧：从参数包中分离出第一个参数，并将所有其他参数与此第一个参数进行比较。

## 1.1 C++14：变量模板

变量模板是随 C++14 引入的。它们允许我们定义一个本身就是模板的变量。这一特性使我们能够定义像 π 这样的泛型常量：

```
template<typename T>
constexpr T pi = 3.14;
```

另一个用例是让 TMP 更易读。在 C++14 之前，每当我们有一个想要访问其值的类型萃取时，都需要这样做：std::is_same<T, int>::value。诚然，:value 部分并不十分吸引人。变量模板允许将 :value 的值存储在一个变量中。

```
template<typename T, typename U>
constexpr bool is_same_v = std::is_same<T, U>::value;
```

如此一来，更简短、更易读的版本就是 is_same_v<T, int>。每当你看到一个 v 与类型萃取连在一起时，你看到的就是一个变量模板。

我们的第二个辅助工具 first_arg_t 使用了类似的技巧。它从参数包中提取第一个类型，并将其存储在一个 using 别名中。这样一来，我们就可以访问参数包中的第一个数据类型，并且由于我们稍后会确保参数包中的所有类型都相同，这个第一个类型与参数包中任何其他索引选择的类型一样有效。

太好了，现在我们已经准备好辅助工具，来实现 Add 吧。清单 1.4 提供了一个使用 C++17 的实现。

```
template<typename... Args>
std::enable_if_t<are_same_v<Args..., first_arg_t<Args...>>, first_arg_t<Args...>>
Add(const Args&... args) noexcept
{
    return (... + args);
}
```

在此实现中，如承诺所示，Add 是一个可变参数函数模板，从模板头部一眼就能看出来。如果再往下看两行，可以看到函数名 Add，以及它以 const & 的形式接受参数包。

Add 的函数体显示，我使用了 C++17 的折叠表达式（Std-Box 1.2）来对参数包中的所有元素应用加法运算。

## 1.2 C++17：折叠表达式

在 C++17 之前，每当我们有一个参数包时，都需要递归调用打包参数包并拆分第一个参数的函数。这样一来，我们就可以遍历参数包。C++17 允许我们对参数包中的所有元素应用一个运算。例如，int result = (... + args); 会对参数包中的所有元素应用 + 运算。假设参数包包含三个对象，此示例将生成 int result = arg0 + arg1 + arg2;。这比递归版本要短得多。递归版本需要在某个时刻终止。使用折叠表达式，这由编译器自动完成。我们可以使用 + 以外的其他运算，例如 -、/、* 等等。

关于折叠表达式需要意识到的重要一点是：只有当参数包扩展被括号包围并带有类似 + 的运算符时，它才是折叠表达式。

到目前为止，我希望这一切都能理解。尽管这是我自己的代码，但我强烈反对的部分是带有 enable_if_t 的那一行。是的，这是最先进的 enable_if，因为有了 _t 后缀，我们不需要在前面加上 typename。然而，这一行非常难以阅读和理解。取决于你对 C++ 的了解程度，这可能很简单，但请记住你刚开始学习 C++ 的日子。要理解这一行，有很多东西需要学习。

第一部分，或者说参数，是条件。这里我们传递 are_same_v。如果此条件为真，则下一个参数被启用，即 first_arg_t。这随后成为 Add 的返回类型。对吧，你最初也漏掉了返回类型吗？

如果条件为假，则整个表达式无法实例化，我们称这里使用的技术为替换失败不是错误（SFINAE），编译器不会将此版本的 Add 用于查找。结果是，我们可能会得到冗长的错误消息，编译器会告知我们它尝试过的 Add 的每一个重载。

还有一个微妙之处是，在此情况下，enable_if 做的事情与仅仅启用或禁用事物略有不同。它告诉我们这个函数的要求。然而，enable_if 这个名称并没有提供太多这方面的线索。

所有这些都是人们可能会觉得模板极难处理的原因。但是，是的，我知道，那些坚持下来的人已经适应了所有这些缺陷。

现在是时候看看 C++20 带来了哪些变化了。

## 1.2 开始使用概念

沿用最初的示例，我们忽略辅助工具，因为它们保持不变。清单 1.5 展示了 Add 的 C++20 实现。

```
1 template<typename... Args>
2 // Requires clause using are_same_v to ensure all Args are of the same type.
3 requires are_same_v<Args...>
4 auto Add(Args&&... args) noexcept
5 {
6     return (... + args);
7 }
```

这里可以看到，Add 仍然是一个可变参数函数模板，这可能不是最大的惊喜。让我们再次跳过两行，来到 Add 的定义。首先映入眼帘的是返回类型。我选择了 auto。但重要的是，返回类型存在了！函数签名的其余部分以及函数体都保持不变。我将这个返回类型视为第一个胜利。之前 enable_if 遮蔽了返回类型。

最大的改进是那行 requires。这不正是这里实际发生的事情吗？这个函数 Add 要求 are_same_v 为真。仅此而已。我觉得这相当易读。意图表达清晰，没有遮蔽任何内容，也不需要奇怪的技巧。好吧，也许我们需要查一下 are_same_v 做什么，但我可以接受。

我们正在查看第 21 页清单 1.5 中概念的一个构建块，即 requires 子句。

## 1.3 概念的应用领域

在讨论概念有多棒之前，让我们先看看可以在哪里应用它们。第 23 页的图 1.1 列出了模板声明中可以应用概念的所有位置。

我们在 C1 中看到一个类型约束。在此位置，我们只能使用概念。我们可以在模板头中使用类型约束，而不是 class 或 typename，以尽早说明该模板接受编译器推导的类型，但该类型必须满足某些要求。

下一个选项是 C2，使用 requires 子句。我们已经在第 21 页清单 1.5 的 Add 示例中应用了它。在 requires 子句中，我们可以使用概念或类型萃取。requires 后面的表达式必须在编译时返回一个布尔值。如果该值为真，则要求已满足。

C3 和 C4 两个位置类似。它们都应用于占位符类型以对其进行约束。我们还可以使用概念来约束 auto 变量，稍后将看到。受约束的占位符类型仅适用于概念。不允许使用类型萃取。在 C4 中，我们看到的东西可能你已经从 C++14 的泛型 lambda 中了解过了。第 210 页的 Std-Box 7.1，auto 作为参数类型。自 C++20 以来，它们不再局限于泛型 lambda。

最后，我们有尾随 requires 子句。这个与 requires 子句类似。我们可以使用概念或类型萃取，并可以使用布尔逻辑将它们组合起来。第 23 页的表 1.1 提供了何时使用哪种约束形式的指导。

![](img/bbaff37bce544830ce49dff9e08d5e59_23_0.png)

图 1.1：可以约束模板或模板参数的不同位置。

表 1.1：何时使用哪种约束形式

| | 类型 | 何时使用 |
|---|---|---|
| C1 | 类型约束 | 当你已经知道模板类型参数具有某个约束时使用此项。例如，并非所有类型都允许。在图 1.1 中，类型被限制为浮点类型。 |
| C5 | 尾随 requires 子句 | 使用此项为类模板中的方法约束，以基于类模板参数对其进行约束。 |

## 1.4 requires 表达式：概念的跑道

我们已经看过 requires 子句的两种形式。是时候再次审视我们的 Add 示例，看看在概念的帮助下可以改进什么了。

Add 的当前实现仅防止混合类型。让我们称此为 Add 的第 4 个要求。因此，该实现留下了许多未指定的内容：

- Add 可以荒谬地只用一个参数调用。另一方面，函数名暗示事物是相加在一起的。如果 Add 还要求至少用两个参数调用，那就更合理了。其他一切都是性能浪费。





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



你所看到的全部是来自 STL 的 same_as。它的目的是比较两种类型并检查它们是否相同。如果你仔细看第 27 页的清单 1.8，你会发现我只向 same_as 传递了一个参数，即 first_arg_t 的结果类型。那么，第二个参数在哪里？答案是，编译器将行首复合语句的结果类型作为第一个参数注入。很方便，对吧？

基本上，这里呈现的复合要求形式一次性完成两项检查。它检查表达式的 noexcept 状态和结果类型。我们可以将其拆分为两个步骤，只需省略 noexcept 之后的所有内容来检查 noexcept。然后，通过从所示行中删除 noexcept，在第二个检查中执行返回类型检查。我更倾向于将两个检查合并在一个语句中。

第 28 页的表 1.2 以紧凑的方式概括了所有四种 requires 表达式。

好了，到此为止，我们已经创建了一个 requires 表达式，用于检查我们在第 23 页 §1.4 中确立的 Add 的所有要求。接下来，我们来看看如何将这个 requires 表达式附加到函数 Add 上。

### 1.5.4 类型要求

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





嗯，至少模拟部分到此结束。有了这些，我们就拥有开始编写测试所需的一切，清单 1.13 展示了这一点。

```
1  A Assert that mixed types are not allowed
2
3  static_assert(not Addable<int, double>);
4
5
6  B Assert that Add is used with at least two parameters
7
8  static_assert(not Addable<int>);
9
10
11  C Assert that type has operator+
12
13  static_assert(Addable<int, int>);
14  static_assert(Addable<ValidClass, ValidClass>);
15  static_assert(not Addable<NoAdd, NoAdd>);
16
17
18  D Assert that operator+ is noexcept
19
20  static_assert(not Addable<NotNoexcept, NotNoexcept>);
21
22
23  E Assert that operator+ returns the same type
24
25  static_assert(
26      not Addable<DifferentReturnType, DifferentReturnType>);
```

这里使用 `static_assert` 来测试 `Addable` 的所有有效和无效类型组合。太棒了，不是吗？全部使用我们喜爱的语言，全部不使用宏，全部不使用任何外部测试框架。

## 1.9 将 auto 作为泛型参数的缩写函数模板

我们已经看到，可以在函数模板的三个位置使用概念来约束模板参数。C++20 为泛型编程（GP）打开了大门，使其看起来更像常规编程。我们可以在所谓的缩写函数模板语法中使用概念。这种语法没有模板头，使函数简洁。相反，我们声明一个看起来像常规函数的函数，将概念用作参数类型，并与 `auto` 一起使用。

### 1.9.1 这种结构有什么作用？

在后台，编译器为我们创建一个函数模板。每个概念参数都会变成一个独立的模板参数，并将关联的概念作为约束应用于它。这使得这种语法成为编写函数模板的简写。缩写函数模板语法使函数模板不再令人生畏，并且看起来更像常规编程。此类函数签名中的 `auto` 是一个信号，表明我们正在查看一个模板。

缩写函数模板语法可以更加简洁。约束概念是可选的。我们确实可以声明一个仅带有 `auto` 参数的函数。这样一来，C++20 允许我们以非常全面的方式创建函数模板。

### 1.9.2 示例用例：要求参数类型为可调用对象

缩写语法与 Concepts 结合，使我们能够编写更少但更精确的代码。假设一个系统，其中某些操作在执行操作之前需要获取锁。一个示例是文件系统操作，多个进程尝试将数据写入文件系统。由于必须维护的控制结构，一次只能有一个进程写入，因此此类写入操作通常由互斥量或自旋锁锁定。得益于 C++11 的 lambda 表达式，我们可以编写一个 `DoLocked` 函数模板，它将 lambda 作为参数。在其函数体中，`DoLocked` 首先获取全局互斥量 `globalIoMutex`，使用 `std::lock_guard` 在离开作用域后释放互斥量。然后在下一行，lambda 本身被执行，安全地加锁，而每个用户都不需要知道使用哪个互斥量。此外，作用域是有限的，并且得益于 `std::lock_guard`，互斥量会自动释放。死锁不应该再发生。

```
template<typename T>
void DoLocked(T&& f)
{
    std::lock_guard lck{globalIoMutex};
    f();
}
```

我在许多地方以不同的变体使用过这种模式，但有一点我一直不喜欢。你能猜到是什么吗？没错，`typename T`。对于用户来说，并不明显 `DoLocked` 需要某种可调用对象、lambda、函数对象或函数。此外，出于某种原因，在这种情况下，模板头添加了一些我不喜欢的样板代码。

通过结合新的 C++20 特性，Concepts 和缩写函数模板，我们可以摆脱整个模板头。作为此函数的参数，我们将缩写语法与概念 `std::invocable` 一起使用。现在函数的要求清晰可见。

```
void DoLocked(std::invocable auto&& f)
{
    std::lock_guard lk{globalMutex};

    f();
}
```

这只是一个示例，展示缩写模板如何将代码减少到必要部分。得益于 Concepts，类型被必要地限制。我经常声称，尤其是对于初学者来说，这比之前的版本更容易理解。考虑到更复杂示例的更大图景，这种语法对专家也很有用。清晰度是关键。

> > **更加简洁**
> >
> > 在 Concepts 特性的早期提案中，缩写函数模板语法甚至更加简洁，没有 `auto`，仅将概念用作类型。然而，有些人声称新特性必须具有表达性并且需要输入大量类型，否则用户后来会抱怨必须输入的所有开销。也许，在未来的标准中，我们将能够编写不带 `auto` 的简洁语法。

## 1.10 在概念中使用 constexpr 函数

说到 Concepts 的要求，`constexpr` 函数会浮现在脑海中，问题是：我们可以使用它们，或者更好的是，将它们的结果作为 Concept 中要求的一部分吗？答案是肯定的，但前提是函数不使用在 requires 表达式中创建的参数，或者我们使用一些技巧。听起来很复杂，对吧？确实如此。清单 1.16 提供了一个示例。

```
// A helper function with a default parameter
constexpr auto GetSize(const auto& t = {})
{
    return t.size(); // Call the size function of the container
}

// A concept which uses T.size
template<typename T, size_t N>
concept SizeCheck = (GetSize<T>() == N);

// A function that uses SizeCheck
void SendOnePing(const SizeCheck<1> auto& cont);
```

在 4 中，我们看到一个 `constexpr` 函数模板，或者更准确地说，是一个缩写函数模板。它接受一个参数，并假设其背后的类型是默认可构造的。在其函数体中，`GetSize` 调用 `t.size()` 6。默认参数在这里是关键。但让我们先看看全貌。

在 8 中，通过 `SizeCheck`，我们看到一个使用 `GetSize` 并将其返回值与 `N` 进行比较的概念。在那里，我们看到两件有趣的事情。首先，`SizeCheck` 是一个接受类型和非类型模板参数（NTTP）的概念。顺序也很重要，稍后我们会看到。在其要求中，`SizeCheck` 调用 `GetSize`，并用 `T`（概念的类型参数）显式实例化它。结果与 `N`（`SizeCheck` 的 NTTP）进行比较。

10 说明了一个示例用法。函数 `SendOnePing` 将 `1` 作为 NTTP 使用 `SizeCheck`，以确保传入的任何容器的大小都正好为 1。我希望 `SendOnePing` 是缩写函数模板这一点不是这里最有趣的部分，而是 `SizeCheck` 的调用方式。编译器足够智能，可以推断函数参数的类型，并将其作为第一个参数传递给概念 `SizeCheck`。第二个参数由我们显式指定。酷，对吧？

第 38 页的清单 1.17 显示，`SendOnePing` 可以使用大小为 1 的 `std::array<int>` 进行调用。概念不允许其他大小。

```
std::array<int, 1> a{};

SendOnePing(a);
```

我们必须使用的技巧是，将概念中的 `T` 作为概念内部使用的 `constexpr` 函数的一部分。我们不能使用

```
requires(T t) { requires t.size() == N; };
```

因为 `t` 被求值，而 requires 表达式的参数必须是未求值的。因此，使用带有默认函数参数的蹦床跳转。

总结一下，我们可以在概念或嵌套要求中调用并使用 `constexpr` 函数的结果，但不能将 requires 表达式中的参数传递给 `constexpr` 函数。

## 1.11 Concepts 与受约束的 auto 类型

多年来，至少我们中的一些人一直为形式为 `auto x = something;` 的占位符变量而苦恼。我经常听到反对使用 `auto` 而非具体类型的一个论点是，使用这种语法，如果没有合适的集成开发环境（IDE），很难知道变量的类型。我同意这一点。此时，有些人告诉我和其他人使用合适的 IDE，问题就解决了。但是，根据我的经验，这并不能完全解决问题。例如，考虑代码审查。它们通常在显示差异的浏览器或另一个 diff 工具中进行，往往不提供上下文。话虽如此，使用 `auto` 变量也有一个很好的论点。它们帮助我们获得正确的类型，防止隐式转换或精度丢失。多年前，Herb Sutter 展示了 [1]，在许多情况下，我们可以将类型放在右边，从而留下线索。让我们看一个示例，其中 `auto` 使我们的代码正确。

### 1.11.1 受约束的 auto 变量

假设我们有一个填充了几个元素的 `std::vector v`。在某个时候，我们需要知道这个向量中有多少个元素。获取此信息很容易。我们在 `v` 上调用 `size()`。通常，生成的代码看起来像这样。





```
1 auto v = std::vector<int>{3, 4, 5};
2 const int size = v.size(); // int is the wrong type
```

此示例使用 `int` 来存储大小。代码可以编译，在大多数情况下也能正常工作。尽管如此，代码是不正确的。`std::vector` 的 size 函数不会返回 `int`。size 函数通常返回 `size_t`，但这并不保证。正因为如此，vector 中有一个 `size_type` 定义，告诉我们正确的类型。特别是当你的代码在使用不同编译器和标准库的不同目标上运行时，这些小细节很重要。代码的正确版本是使用 `size_type` 而不是 `int`。要访问它，我们需要拼写出完整的 vector，包括其参数，这会使语句变得很长，可能对初学者不太友好。

```
1 auto v = std::vector<int>{3, 4, 5};
2 // Using the correct type
3 const std::vector<int>::size_type size = v.size();
```

目前为止的替代方案是使用 `auto`，如下所示，从而让编译器推导类型，并保持代码简短易写易读。现在代码在功能方面更易读，但更难知道类型是什么。很可能，推导出的类型不是浮点类型，但只有了解 STL 才能断言这一点。

```
1 auto v = std::vector<int>{3, 4, 5};
2 const auto size = v.size(); // Let the compiler deduce the type
```

Concepts 正好可以帮助我们兼得两者之长。想想我们通常在这些地方需要知道什么。未必是精确的类型，而是该类型提供的接口。我们期望，且下面的代码可能要求，该类型是某种整型。你还记得简化的函数模板语法吗？在那里，我们可以用一个概念作为前缀来约束参数的类型。我们可以对 C++20 中的 `auto` 变量做完全相同的事情。

```
auto v = std::vector<int>{3, 4, 5};
const std::integral auto size = v.size(); // Limit the type's properties
```

受限占位符类型允许我们限制类型及其属性，而无需指定确切类型。

### 1.11.2 受限的 auto 返回类型

使用 Concepts，我们不仅可以约束占位符变量，还可以对返回类型使用此语法。为 auto 返回类型添加注解，与为 auto 变量添加注解的好处相同；或者，用户可以查看或查找接口定义，而无需使用 typename。

## 1.12 Concepts 的威力：使用 requires 而非 enable_if

Concepts 不仅仅是 SFINAE 的替代品，也是 enable_if 的更优语法。虽然这两个元素多年来让我们能够编写优秀的泛型代码，但 Concepts 扩大了应用领域。我们可以在比 enable_if 更多的地方使用 Concepts。

### 1.12.1 基于 requires 调用方法

使用 Concepts，一件变得相当容易的事情是检查对象是否具有某个函数。结合 constexpr if，可以在函数存在时有条件地调用它。一个示例是通过网络发送数据的函数模板。某些对象可能具有用于一致性检查的验证函数。其他对象，可能是更简单的类型，不需要这样的函数，因此也不提供它。在 Concepts 出现之前，它们可能会提供一个虚拟实现。从运行时效率和二进制大小来看，这无关紧要，多亏了先进的优化器。然而，对我们开发者来说，这意味着要编写和阅读这个毫无意义的函数。多年来，我们一直在维护这些函数，只是为了……什么也不做。有使用 C++11、在尾返回类型中使用 decltype 以及使用逗号运算符来测试方法是否存在的解决方案。问题是，编写这些代码需要大量样板代码，并且需要深入理解所有这些元素及其组合。使用 C++20，我们可以定义一个包含简单要求的 requires-expression 的概念，命名为 SupportsValidation，然后就完成了。

```
template<typename T>
concept SupportsValidation = requires(T t)
{
    t.validate();
};
```

## 1.3 C++17：constexpr if

这种 if 语句在编译时求值。只有一个分支会保留。另一个分支会在编译时根据条件被丢弃。条件需要是编译时常量，例如来自类型萃取或 constexpr 函数。

与其将概念作为 requires 子句、尾随 requires 或类型约束应用于类型，不如在函数模板内部将 SupportsValidation 与 constexpr if 结合使用，仅在方法存在时对 T 调用 validate。

```
template<typename T>
void Send(const T& data)
{
    if constexpr(SupportsValidation<T>) { data.validate(); }
    // actual code sending the data
}
class ComplexType {
public:
    void validate() const;
};
class SimpleType {};
```

这样我们就可以提供没有虚拟函数和代码的类型。这样它们会更加整洁且可移植。

### 1.12.2 有条件的复制操作

当我们创建任何包装器时，就像 C++17 中的 std::optional（第 45 页的 Std-Box 1.4）一样，该包装器应该表现得像被 std::optional 包装的对象。wrapper<T> 应该表现得像 T。标准规定，如果 T 可复构造，std::optional 应当具有复制构造函数；如果 T 可平凡析构，它应当具有平凡析构函数。这很合理。如果 T 不可复制，像 optional 这样的包装器如何复制其内容？即使你找到了方法，问题是，这样的包装器为什么应该表现得不同？让我们只考虑第一个要求，并尝试使用 C++17 实现这一点：optional 只有在 T 可复构造时才具有复制构造函数。这个任务相当容易。甚至还有 std::is_copy_constructible 和 std::is_default_destructible 这样的类型萃取来完成这项工作。

我们创建一个带有单个模板参数 T 的类模板，T 为 optional 包装的类型。存储值的一种方法是在对齐缓冲区中使用定位 new。由于这不应该是 optional 的完整实现，让我们忽略存储 T 的值。无论其包装类型的属性如何，optional 都是可默认构造的。否则，optional 就不是 optional 了，因为它总是需要一个值。对于受限的复制构造函数，我们需要应用 enable_if 并检查 T 是否可复构造，以及传递给复制构造函数的参数是否为 optional 类型。由于这是该方法的模板版本，我们需要进行这个额外检查。生成的代码比解释所需的文本更短。

```
template<typename T>
class optional {
public:
    optional() = default;

template<
    typename U,
    typename = std::enable_if_t<std::is_same_v<U, optional> and
std::is_copy_constructible_v<T> >>
optional(const U&);

private:
storage_t<T> value;
};
```

之后，我们可以试用我们光鲜亮丽（诚然是精简）的实现。我们创建一个名为 NotCopyable 的结构体。在该结构体中，我们将复制构造函数和复制赋值运算符都设置为 deleted。到目前为止，我们只看了复制构造函数，但这没关系。复制赋值运算符的行为相同。使用 NotCopyable，我们可以测试我们的实现。一个快速测试是创建 optional<NotCopyable> 对象，并尝试用第一个对象作为参数来复制构造第二个对象。

```
// A struct with delete copy operations
struct NotCopyable {
    NotCopyable(const NotCopyable&) = delete;
    NotCopyable& operator=(const NotCopyable&) = delete;
};

optional<NotCopyable> a{};
optional<NotCopyable> b = a; // This should fail
```

太棒了！代码编译通过了！哦，等等，这不是预期的结果，是吗？我们犯了错误吗？是的，不幸的是，这是一个很容易犯的错误。标准具体规定了什么是复制构造函数以及它的样子。复制构造函数永远不是模板。它严格遵循 T(const T&) 的语法，就是这样。现在的问题是，我们做了什么，或者更具体地说，我们创建了什么？我们创建了一个转换构造函数。从另一个角度看代码，预期的复制构造函数接受一个 U。编译器无法知道，除了 optional<T> 之外，对每种类型实例化此构造函数都会失败。在 C++17 及之前，正确实现此功能的方法是让 optional 派生自具有 deleted 复制构造函数和复制赋值运算符的类，或者派生自两者都默认的类。我们可以使用 std::


条件化以实现此目的。这样一来，如果基类将其删除，编译器就会删除 optional 的复制操作。否则，它们将被默认。

```cpp
struct copyable {};

struct notCopyable {
    notCopyable(const notCopyable&) = delete;
    notCopyable operator=(const notCopyable&) = delete;
};

template<typename T>
class optional
    : public std::conditional_t<std::is_copy_constructible_v<T>,
                                copyable,
                                notCopyable> {
public:
    optional() = default;
};
```

把这个教给一个 C++ 新手。我们又为一个简单的任务写了大量代码。在 C++20 中这看起来怎么样？好多了。这是 trailing requires-clause 展现其威力的一个案例。在 C++20 中，我们可以像往常一样直接编写一个复制构造函数。不需要模板。类本身已经是一个模板了。但我们可以将 trailing requires 应用于甚至非模板方法。这对我们有帮助，因为 trailing requires-clause 不会让复制构造函数变成其他东西。这个方法仍然是一个复制构造函数。这更好。我们可以直接将要求（以类型特征 std::is_copy_constructible_v<T> 的形式）放入 trailing requires-clause 中。绝对优美，且比任何之前的方法都易读得多。另一个优点是，这不需要任何额外代码，而这些额外代码通常看起来不相关，同事可以使用，并且需要维护。

```cpp
template<typename T>
class optional {
public:
    optional() = default;
};
```

```cpp
optional(
    const optional&) requires std::is_copy_constructible_v<T>;
};
```

> ### 1.4 C++17: std::optional
> 
> 使用 `std::optional`，我们来看一个具有两种状态的类型。它可以包含一个值，也可以不包含。在无法在函数返回值中保留一个专用值来表示值无法计算的情况下，这是一个巨大的胜利。各种访问函数（如 `value_or` 或 `has_value`）使其使用简洁易行。每当你有一个函数可能并不总是返回有效结果时，例如，外围设备不可用，`std::optional` 就是首选。

### 1.12.3 条件析构函数

`optional` 的第二个要求是析构函数。为了尽可能高效，只有当类型不是平凡可析构的时，析构函数才应存在。否则，析构函数应被默认，使这个 `optional` 实例保持平凡可析构。这只是复制包装类型行为的另一种变体。总的来说，条件析构函数与我们之前讨论的条件复制操作非常相似。有一个重要的区别。编译器根本不允许我们创建模板化的析构函数。这使我们免于犯之前那样的错误，即通过将复制构造函数设为模板而未能禁用它。无论如何，C++17 版本看起来与条件复制操作非常相似，但包含大量额外代码。

好消息是，我们也可以将 trailing requires-clause 放在析构函数上。尽管这是个好消息，但条件析构函数（如 `optional` 的情况）有点不同。对于复制操作，启用或禁用它们就足够了。析构函数的情况则不同。在这里，如果包装类型是平凡可析构的，析构函数应被默认；但在 `T` 不是平凡可析构的情况下，我们需要一个析构函数，它为 `optional` 的内部存储调用 `T` 的析构函数。

```cpp
template<typename T>
class optional {
public:
    optional() = default;

// The real constructor is omitted here because it
// doesn't matter

~optional() requires(not std::is_trivially_destructible_v<T>)
{
    if(has_value) { value.as()->~T(); }
}

~optional() = default;

optional(
    const optional& requires std::is_copy_constructible_v<T>
    = default;

private:
    storage_t<T> value;
    bool has_value{};
};
```

### 1.12.4 条件方法

迄今为止，我们对复制操作和析构函数所看到的内容，适用于所有方法，包括默认构造函数等特殊成员，只要我们有一个类模板。

## 1.13 概念排序

不时，我们会遇到需要知道编译器选择哪个函数或方法的情况，而编译器需要一种方式来做出该决定。我们在上一个清单中已经看到过一个案例。在最终解决方案中，两个析构函数中只有一个受约束，即针对非平凡可析构类型生效的那个。默认析构函数是未约束的。那么编译器如何决定选择哪一个呢？规则是，重载集中的匹配查找从最受约束的函数开始，一路向下到最不受约束的

![](img/bbaff37bce544830ce49dff9e08d5e59_47_0.png)

图 1.4：编译器从最受约束到最不受约束，评估可能的受约束重载函数。

函数。没有约束的函数也被视为最不受约束。在 optional 示例中，我们也可以为默认析构函数添加限制，要求它仅对平凡可析构类型生效。我的建议是避免这样做。不要使用反向 requires-clause！应用最小约束原则。

在当前的 optional 示例中，对我们和编译器来说，确定最不受约束和最受约束的析构函数非常容易。如果事情变得更复杂怎么办？例如，有时，我们会有在析构函数中不释放数据的类型，因为它们是共享的。微软 Windows 中的 COM 类对象就是一个例子。这样的类的粗略草图可能是这样的：

```cpp
struct COMlike {
    ~COMlike() {       // Make it not default destructible
        void Release(); // Release all data
    }
    // Some data fields
};
```

现在，我们假设 optional 应该对带有 Release 方法的类型表现不同。在析构函数中，如果类型有这样的方法，optional 应该始终调用 Release。对于没有 Release 方法的类型，适用之前的行为。如果 optional 中的类型不是平凡可析构的，则在 optional 的析构函数中调用该类型的析构函数。否则，提供默认的默认析构函数。

用于检测类型是否具有 Release 方法的概念 HasRelease，凭我们目前的知识，可以快速编写：

```cpp
template<typename T>
concept HasRelease = requires(T t)
{
    t.Release();
};
```

接下来，我们向 optional 添加一个新析构函数，其 requires-clause 中使用新的 HasRelease 概念，加上将析构函数限制为非平凡可析构类型的检查。在这个析构函数中，如果 optional 在析构时包含一个值，我们调用 Release。

```cpp
// A Only if not trivially destructible
~optional() requires(not std::is_trivially_destructible_v<T>)
{
    if(has_value) { value.as()->~T(); }
}

// B If not trivially destructible and has Release method
~optional() requires(not std::is_trivially_destructible_v<T> and HasRelease<T>)
{
    if(has_value) {
        value.as()->Release();
        value.as()->~T();
    }
}
~optional() = default;
```

不幸的是，这无法编译。编译器最终找到了两个析构函数 4 和 5。原因是两个 requires-clause 都返回 true，且两个析构函数都受约束。之前，我们有一个受约束和一个未约束的案例。处理这种情况的一种方法是编写互斥的 requires-clauses。我们在析构函数 4 的 requires-clause 中添加 not HasRelease<T>。对于这个示例，这可能是一种可行的方法，因为约束的数量仍然较少。对于更复杂的示例，这肯定会变得难以处理。

但是还有这个最受约束和最不受约束的概念，所以让我们深入了解一下。对于约束求值，一个约束可以涵盖另一个约束。考虑概念 a 和 b，以及它们的最不受约束和最受约束组合。使用布尔代数，我们可以制定如下内容：

\( a \land (a \lor b) = a \lor b \) (1.1)
\( a \lor (a \land b) = a \) (1.2)

在等式 (1.1) 中，a ∨ b 涵盖 a，而在等式 (1.2) 中，a 涵盖 a ∧ b。约束涵盖仅适用于概念。这是定义命名概念而不是应用 requires-clauses 的有力理由。为了解决析构函数的情况，我们需要定义第二个概念 NotDefaultDestructible，并用它替换析构函数 requires-clause 中的类型特征。现在 requires-clause 中有了概念，这使编译器能够执行约束涵盖。如果编译器现在处理两个析构函数（下面的 2 和 3），它会遇到以下约束：

NotTriviallyDestructible<T> (1.3)
NotTriviallyDestructible<T> ^ HasRelease<T> (1.4)

现在最受约束规则适用，因为两个析构函数的约束都只有概念。现在编译器看到两个子句都包含 NotTriviallyDestructible，但等式 (1.4) 还额外包含 HasRelease。这导致等式 (1.4) 涵盖等式 (1.3)，从而为这种类型给出最终的析构函数。即左边的那个。默认的默认析构函数是未约束的，使其成为最不受约束的方法。

```cpp
1  2 Only if not trivially destructible
2 ~optional() requires NotTriviallyDestructible<T>;
3
4  3 If not trivially destructible and has Release method
5 ~optional() requires NotTriviallyDestructible<T> and
6 HasRelease<T>;
7
```



```
~optional() = default;
```

还有更多。这个解决方案现在可以通过另一个析构函数轻松扩展。目前，`optional` 处理带有 Release 但平凡错误的类。这样的类会导致调用默认析构函数，但随后 `Release` 永远不会被调用。想想我们从一开始就必须用类型特性版本编写的长 requires 子句。我们需要说这个第四个析构函数仅用于具有 `Release` 方法的平凡可析构类型。当然可行，但这种方法开始变得复杂。有了目前为止的概念版本，我们可以简单地添加一个带有 `HasRelease<T>` 约束的新析构函数，然后就完成了。

```
1  Only if not trivially destructible
2  ~optional() requires NotTriviallyDestructible<T>;
3
4  If not trivially destructible and has Release method
5  ~optional() requires NotTriviallyDestructible<T> and
6          HasRelease<T>;
7
8  Trivial and has Release method
9  ~optional() requires HasRelease<T>
10
11     if(has_value) { value.as()->Release(); }
12
13 }
14
15 ~optional() = default;
```

总结一下，优先使用具名概念，而非临时约束或类型特性。这一点在更复杂的基于概念的方法重载中尤其适用，如果你希望从概念子含中受益的话。

### 1.13.1 子含规则详情

有了目前为止的规则，我们就可以开始了。不过，我们不时需要了解更多细节。概念的子含规则可能会变得非常复杂。之前，我们得出结论，在 requires 子句中优先使用具名概念，而不是其他任何东西。现在，让我们深入了解更多细节。考虑一下我们之前为可变参数 add 示例开发的 `AreSame` 概念。这次我们将概念简化为 IsSame，仅比较两种类型。

为了说明，我们创建另一个概念 AlwaysTrue，其值设置为 true。这个概念的唯一目的是拥有一个与 IsSame 不同的第二个概念。我们重用之前的 add 函数，并将其限制为两个模板参数。我们使用这个函数并创建两个方法。两者都称为 add，具有相同的参数和模板头。只有一个比另一个更受约束，这是由于 AlwaysTrue 概念，而之前还具有 IsSame 概念。

```
template<typename V, typename W>
concept IsSame = std::is_same_v<V, W>;

template<typename T>
concept AlwaysTrue = true;

template<typename T, typename U>
requires IsSame<T, U>
auto add(const T& t, const U& u)
{
    return t + u;
}

template<typename T, typename U>
requires IsSame<T, U> and AlwaysTrue<T>
auto add(const T& t, const U& u)
{
    return t + u;
}
```

然后使用两个类型为 int 的变量 a 和 b 调用此代码。此时值本身无关紧要。重点在于子含，它关乎类型，而非值。

```
int a = 1;
int b = 2;
```

```
const auto res = add(a, b);
```

如所示的代码目前可以编译并产生正确结果。将选择第二个 add 函数，因为它是更受约束的那个。到目前为止，这与我们之前看到的 optional 的多个析构函数相同。那么，如果为第一个 add 函数的 IsSame 约束交换 T 和 U 呢？IsSame 仍然会产生 true，因为所有参数都是 int 类型。两个函数都仅使用概念，所以可能出问题吗？

```
template<typename T, typename U>
// The arguments are swapped T, U vs U, T
requires IsSame<U, T>
auto add(const T& t, const U& u)
{
    return t + u;
}

template<typename T, typename U>
// The arguments remain unchanged
requires IsSame<T, U> && AlwaysTrue<T>
auto add(const T& t, const U& u)
{
    return t + u;
}
```

嗯，如果你尝试这样做，并且你的代码看起来像清单 1.36 中的那样，其中第一个 add 的 IsSame 参数被交换 [A]，而第二个保持不变 [B]，我们的朋友编译器会告诉我们以下内容：

```
error: call to 'add' is ambiguous
const auto res = add(a, b);
          ^~~~
note: candidate function [with T = int, U = int]
auto add(const T& t, const U& u)
          ^
note: candidate function [with T = int, U = int]
and AlwaysTrue<T> auto add(const T& t, const U& u)
^
1 error generated.
```

有趣的是，现在对 add 的调用是歧义的。这意味着在进行这个小小的参数交换后，编译器不再能检测出两个 add 函数中哪一个更受约束。这可能有点出乎意料。让我们了解一下编译器处理此问题的方式。

在这种情况下，编译器将模板参数视为我们使用的文本值，而不是实例化后或期间的类型。因此，我们有 IsSame<U, T> 与 IsSame<T, U>。为了评估两个概念是否相同，编译器会查看它们的定义，即 is_same_v<U, T> 和 is_same_v<T, U>。再次，文本名称被保留，不涉及类型。到目前为止，编译器认为 IsSame 是不同的。深入查看概念定义会发现特性 is_same_v。这再次按文本名称处理，导致编译器眼中有两个不同的 is_same_v 组件。它们不相同，因此不是同一个概念，这样一来，编译器无法将两个 add 函数中的 IsSame 视为相同，并使用 AlwaysTrue 来查找最受约束的函数。这个微小的文本更改让编译器认为两个概念不同。编译器在此处检查歧义。图 1.5 提供了更直观的解释。

![](img/bbaff37bce544830ce49dff9e08d5e59_53_0.png)

图 1.5：两个 is_same_v 的参数顺序不同，因此被编译器视为不同。

为了使多参数概念无论参数顺序如何都能工作，我们需要添加一个执行该交换的概念。在此例中，IsSameHelper，它

![](img/bbaff37bce544830ce49dff9e08d5e59_54_0.png)

与之前一样调用 std::is_same_v。区别在于 IsSame 对 IsSameHelper 进行两次调用，一次使用参数顺序 <V, W>，另一次使用 <W, V>。

```
template<typename V, typename W>
concept IsSameHelper = std::is_same_v<V, W>;

template<typename V, typename W>
concept IsSame = IsSameHelper<V, W> and IsSameHelper<W, V>;
```

通过引入此辅助概念，我们在 IsSame 中借助 IsSameHelper 添加了参数交换。后者是一个概念。请记住，只有概念才能参与子含。我们还在 IsSame 中以两种形式调用 IsSameHelper。这样一来，编译器可以像以前一样消除 IsSame。这种消除留下了带有 AlwaysTrue 的第二个 add 函数。该函数现在是最受约束的，并子含了不带 AlwaysTrue 的 add 定义。不再有歧义。

我们可以得出结论，使用间接辅助概念来处理交换的参数，对于多参数概念可以产生相同的结果。

### 1.13.2 还有一件事，永远不要说非

在上一部分中，我们了解到编译器在子含评估期间对概念的处理与通常不同。子含评估更多是基于文本驱动的。还有另一部分需要考虑，这次是在应用概念时。

假设我们想要一个 add 函数，其要求与之前相反。两个参数不能是相同类型。修改上一个示例很容易。我们将 IsSame<T, U> 更改为 not IsSame<T, U>。这样做确实很简单，但只会再次产生编译错误。消息与之前大致相同，只不过这次我们使用 int 和 double 作为 add 的参数。我描述的内容在下面的代码中显示。

```
template<typename T, typename U>
// Inverting IsSame with not
requires(not IsSame<T, U>) auto add(const T& t, const U& u)
{
    return t + u;
}

template<typename T, typename U>
// Inverting IsSame with not
requires((not IsSame<T, U>) and AlwaysTrue<T>) auto add(
    const T& t,
    const U& u)
{
    return t + u;
}
```

为了完整性，以下是 add 及其调用时使用的参数：

```
int a = 1;
double b = 2;

// Call to add is again ambiguous
// const auto res = add(a, b);
```

使用如清单 1.40 所示的代码并应用参数后，我们会从编译器得到以下错误消息：

```
error: call to 'add' is ambiguous
   const auto res = add(a, b);
       ^~~~
note: candidate function [with T = int, U = double]
auto add(const T& t, const U& u)
       ^
```





```
note: candidate function [with T = int, U = double]
and AlwaysTrue<T> auto add(const T& t, const U& u)
^
note: similar constraint expressions not considered equivalent;
constraint expressions cannot be considered equivalent unless
they originate from the same concept
requires (not IsSame<T,
^~~~~~~~~~~~~~~~~~~~~~~~~~~
note: similar constraint expression here
requires (not IsSame<T, U>)
^~~~~~~~~~~~~~~~~~~~~~~~~~~
1 error generated.
```

我们现在做了什么？我们之前使用过辅助概念；我们甚至没有交换参数，所以辅助概念是多余的。我们使用概念，所以子含应该适用。如你在最后一部分所见，是的，参数是 int 和 double，这是两种不同的类型，所以应该能够编译，而且和之前一样，第二个 add 函数是受约束最多的那个，至少从我的角度来看。然而，编译器不同意。编译器不同意的原因是 (not IsSame<T, U>)。当我们对概念应用 not 或 ! 时，操作数就成为表达式的一部分。在这个上下文中，表达式可以被视为源位置。只有当两个概念源自相同的书写源（位置）时，它们才相等。通过添加 not 并将整个部分变为表达式，两个被否定的 IsSame 在编译器看来是不同的概念。

这里有一条指导原则：在使用概念时保持积极，并尽量避免对它们取否。对于那些好奇的人，这就是为什么我在可选示例中选择了 NotTriviallyDestructible，而不是 not TriviallyDestructible。

## 1.14 改进的错误消息

到目前为止，我们已经了解了如何编写和应用概念。通过此，我们也看到了它们在编写泛型代码时带来的改进。我经常指出，Concepts 也会影响函数模板或类模板的使用。使用具名概念代替 typename，接口会更加清晰。Concepts 的另一个隐含目标是，当你为模板提供无效参数时，改进你从心爱的编译器那里得到的错误消息。为了说明，让我们思考一下函数模板 PrintSorted。这个函数希望做的就是其名称所暗示的。PrintSorted 接受一个容器作为参数，并对容器中的值进行排序。该函数通过使用 STL 算法 std::sort 来实现。之后，PrintSorted 打印容器中的每个元素。总的来说，PrintSorted 是一个相当直接的函数，它是模板是因为该函数应该适用于任何容器。

此外，我们还有另一个函数 sortedVector，它声明了一个带有多个值的 std::vector<int>。然后该函数调用前面的函数 PrintSorted。总的来说，只有几行代码。

```cpp
template<typename T>
void PrintSorted(T c) // By copy to be able to sort it
{
    std::sort(c.begin(), c.end());
    for(const auto& e : c) { std::cout << e << ' '; }
    std::cout << '\n';
}

void sortedVector()
{
    std::vector<int> v{30, 4, 22, 5};
    PrintSorted(v);
}
```

清单 1.42 展示了一个示例实现。对你们中的一些人来说，这可能看起来很简单，你们可能会想，他现在想要什么？请跟我耐心等一下。可能还有其他人需要思考更久。我们共同的一点是，在某个时刻，我们都写过这样的代码。使用容器并对其应用 STL 算法的泛型代码。那些觉得清单 1.42 中的示例很简单的人，试着回想一下你第一次实现它的时候。

你们中较新的读者可能很容易记住那个时刻。既然我们现在都在同一页面上，在某个时刻，有人使用了出色的 PrintSorted，并将另一个 STL 容器作为参数传递——例如，std::list。为了保持一致性，我们假设还有另一个函数 sortedList，它声明了一个 std::list 并用多个未排序的值初始化该列表。之后，sortedList 将列表传递给 PrintSorted。我知道，这很简单。在代码中，我们有这个：

```cpp
void sortedList()
{
    std::list<int> l{36, 2, 5};

    PrintSorted(l);
}
```

现在诚实地问问自己，你是否认为这段代码能编译？别费劲找缺少的分号了。代码在语义上是正确的。然而，这段代码无法编译。为什么？嗯，因为 std::sort 要求容器满足 random_access_iterator 概念。std::vector 满足，遗憾的是 std::list 不满足。这只是我们必须学习的东西，无论我们喜不喜欢。std::list 自带一个名为 sort 的类方法来对其数据进行排序。如果你尝试用 std::list 调用 PrintSorted 来编译示例，你会得到大量的错误输出。在我机器上有 520 行！最后一行说生成了 8 个错误，然而错误输出却需要 519 行来告诉我这一点。输出包含 32520 字节。公平地说，到编译器的路径长短会对此产生一些影响。以下是前 13 行作为示例：

```
In file included from
/usr/local/gcc/10.2.0/include/c++/10.2.0/algorithm:62
from main17.cpp:1:
/usr/local/gcc/10.2.0/include/c++/10.2.0/bits/stl_algo.h: In
instantiation of
'void std::sort(_RandomAccessIterator,
_RandomAccessIterator, _Compare)
[with _RandomAccessIterator = std::_List_iterator<int>;
_Compare = __gnu_cxx::__ops::_Iter_less_iter]'
/usr/local/gcc/10.2.0/include/c++/10.2.0/bits/stl_algo.h:4859:18:
required from 'void std::sort(_RAIter, _RAIter) [with
_RAIter = std::_List_iterator<int>]'
printSorted0.cpp:4:12: required from 'void PrintSorted(T)
[with T = std::list<int>::iterator]'
printSorted0.cpp:22:16: required from here
/usr/local/gcc/10.2.0/include/c++/10.2.0/bits/stl_algo.h:1975:22:
error: no match for 'operator-' (operand types are
'std::_List_iterator<int>' and 'std::_List_iterator<int>'
1975 | std::__lg(__last - __first) * 2,
| ~~~~~~^~~~~~~~~~~~~~~~~~~~~~~~~~~
In file included from
/usr/local/gcc/10.2.0/include/c++/10.2.0/bits/
stl_algobase.h:67
from
/usr/local/gcc/10.2.0/include/c++/10.2.0/algorithm:61
from main7.cpp:1:
/usr/local/gcc/10.2.0/include/c++/10.2.0/bits/
stl_iterator.h:590:5
note: candidate: 'template<class _Iteratorl, class
_IteratorR> constexpr
decltype ((__y.base()) - __x.base()))
std::operator-(const std::reverse_iterator<_Iterator>&,
const std::reverse_iterator<_IteratorR>&
...
```

我们中的一些人习惯了这样的错误，并能迅速理解问题所在。我已经透露了，std::list 不满足 random_access_iterator 概念。嗯，我们可以在错误中看到大量的 iterator...。问题是，概念在这里有帮助吗？

标准库自带 random_access_iterator 概念。我们可以使用它，并替换 PrintSorted 中的 typename。仅此一项就能让函数对用户更清晰，但我之前已经提到过了。

### 试试这个

```cpp
template<random_access_iterator T>
void PrintSorted(T c)
{
    std::sort(c.begin(), c.end());

    for(const auto& e : c) { std::cout << e << ' '; }
    std::cout << '\n';
}

void sortedVector()
{
    std::vector<int> v{30, 4, 22, 5};
    PrintSorted(v);
}
```

这样做并保持其他内容不变后，错误输出减少到 26 行（请注意书籍格式不同），指出有一个错误。

```
<source>:22:3: error: no matching function for call to
'PrintSorted(v);'
^
<source>:9:6: note: candidate template ignored: constraints not
satisfied [with T = std::vector<int>]
void PrintSorted(T c)
^
<source>:8:15: note: because 'std::vector<int>' does not
satisfy 'random_access_iterator'
template<std::random_access_iterator T>
^
/usr/include/c++/bits/iterator_concepts.h:62:38: note: because
'std::vector<int>' does not satisfy 'bidirectional_iterator'
concept random_access_iterator =
bidirectional_iterator<_Iter
^
concept bidirectional_iterator = forward_iterator<_Iter>
^
/usr/include/c++/bits/iterator_concepts.h:647:32: note: because
'std::vector<int>' does not satisfy 'forward_iterator'
concept forward_iterator = input_iterator<_Iter>
^
/usr/include/c++/bits/iterator_concepts.h:636:38: note: because
'std::vector<int>' does not satisfy 'input_or_output_iterator'
concept input_iterator = input_or_output_iterator<_Iter>
^
/usr/include/c++/bits/iterator_concepts.h:615:33: note: because
"'_i'" would be invalid: indirection requires pointer
operand ('std::vector<int>' invalid
requires(iterator<_I>) { { *_i } ->
__detail::__can_reference;
^
1 error generated.
Compiler returned: 1
```

为了使示例工作，我们为 PrintSorted 提供了一个重载，它检查类型是否具有 sort 方法。在这种情况下，而不是调用 std::sort，这个版本的 PrintSorted 调用该类型的 sort 方法。

```cpp
template<typename T>
concept HasSortMethod = requires(T t)
{
    t.sort();
};

template<HasSortMethod T>
void PrintSorted(T c)
{
    c.sort();
    for(const auto& e : c) { std::cout << e << ' '; }
    std::cout << '\n';
}
```



```
15 }
```

接口很清晰。错误信息切中要害。我与之交谈过的很多人都说，概念的重要之处在于它们能缩短错误信息。我同意。对我来说，最令人信服的理由是能够表达类型必须遵守的接口，从而消除大量这些小错误，这些小错误会导致按页膨胀的错误输出。但是，如果我们在某个地方搞错了接口，错误信息比以往任何时候都更有帮助。第 61 页的清单 1.47 示例可能是我会一遍又一遍犯的错误，有了概念，我会对简短的错误信息感到高兴。还有其他用例，我将不再需要猜测，并且第一次就能把接口做对。那么我就不需要简短的错误信息了。

## 1.15 现有概念

既然你已经学习了如何定义自己的概念，我想指出，没有必要自己发明所有概念。STL 自带 31 个预定义的常用概念。它们是 <concepts> 头文件的一部分。其中大部分是现有类型萃取的概念定义，same_as 使用 std::is_same_v。这些预定义概念考虑了子含规则，如我们在 §1.13.1（第 50 页）中讨论的那样，并带有 requires 辅助工具，以避免因参数交换而产生不同的结果。第 63 页的表 1.3 列出了标准中定义的并随 STL 提供的概念。

### 表 1.3：C++20 中的现有概念

| 算术概念 | 类型概念 | 构造概念 |
|---|---|---|
| integral | same_as | assignable_from |
| signed_integral | derived_from | swappable_with |
| unsigned_integral | convertible_to | destructible |
| floating_point | common_reference_with | constructible_from |
| | common_with | default_initializable |
| | | move_constructible |
| | | copy_constructible |

| 对象概念 | 可调用概念 | 比较概念 |
|---|---|---|
| movable | invocable | equality_comparable |
| copyable | regular_invocable | equality_comparable_with |
| semiregular | predicate | totally_ordered |
| regular | relation | strict_weak_order |
| | equivalence_relation | |

## 速记

- constexpr 函数可以在嵌套要求中调用，但参数不得来自 requires 表达式的参数列表。
- 概念始终产生布尔值，而非类型。
- 如果编译器能从左到右推导，编译器会注入缺失的模板实参。
- constexpr 函数可以在嵌套要求中调用，但参数不得来自 requires 表达式的参数列表。
- 请记住，requires 子句和 requires 表达式是两回事。
- 始终测试你的要求。否则，你得到的错误很难追溯到根本原因。

- C++20 允许 auto 作为函数参数。这样的函数将成为函数模板。参数可以受概念约束。这种语法称为简洁语法。
- 尾随 requires 子句有助于创建条件方法，甚至特殊成员，而无需代码开销。
- 有了 C++20，我们可以给所有 auto 出现的地方加上概念前缀。
- 模板头中的每个 typename 或 class 都可以用概念替换。
- 概念可以是对象的接口定义。
- 子含规则仅适用于概念。它们可以互相消费。然而，所有表达式都是原子约束。

# 第 2 章：协程：可挂起函数

协程是一种可以挂起自身的函数。协程一词自 1958 年由 Melvin Conway [2] 首次提出以来，在计算机科学中已被广泛采用。只是 C++ 花了很长时间才将协程作为语言特性加入。在本章中，我们将探讨协程是什么，以及它们如何影响和改变我们（可以）编写代码的方式。

## 2.1 常规函数及其控制流

在探讨协程之前，让我们先看看常规函数及其控制流。因为，说实话，我们在 C++ 中编写了大量没有协程的代码，所以为了理解协程的用途以及它们在哪些方面可以改进我们的代码，我们需要先了解常规函数的局限性。

请考虑以下示例，并简要思考一下这段小代码有什么问题？

```
for(int i = 0; i < 5; ++i) { UseCounterValue(i); }
```

我们都可能得出各种不同的结论，各自会有不同的做法。但是，我希望你同意，这段代码的一个问题是在创建数字和将它们传递给函数之间缺乏分离。换句话说，我们将生成和使用混合在一起了。通过观察更广泛的图景，即 UseCounterValue 稍后再次被调用的情况，问题会更加明显：

```
for(int i = 0; i < 5; ++i) { UseCounterValue(i); }

// other code

for(int i = 5; i < 10; ++i) { UseCounterValue(i); }
```

现在我们不得不写两次 for 循环，并且必须正确设置边界。考虑到计算机科学中最常见的问题是 off-by-one 错误，这听起来并不容易。

从更一般的角度来看，这段代码揭示了我们有一个从 1 到 N 生成数字的算法。然后，我们在 UseCounterValue 中使用生成的数据。这种分离将改进我们的代码，因为我们可以重用 for 循环。此外，分离会使代码更健壮。

我们有哪些替代方案？嗯，我们可以使用带 init-capture 的 lambda，但要让 lambda 只运行到 5 很困难。另一种替代方案是编写一个将可调用对象作为参数的函数模板。这样我们就可以将使用部分传递给生成器。但那时不容易看出这个可调用对象接受什么参数。另一种方法是使用一个带有静态变量的函数，该变量存储当前计数器值并在返回期间递增该值。然后我们使用这个 counter 函数，并将返回值传递给 UseCounterValue。下面是一个可能的实现：

```
int counter()
{
    static int i{0};
    return i++;
}

void UseCounter()
{
    for(int i = 0; i < 5; ++i) { UseCounterValue(counter()); };

    // other code
    for(int i = 0; i < 5; ++i) { UseCounterValue(counter()); };

}
```

这可行，但这个解决方案远非理想。我们只能将 counter 用于一个算法，因为它单调递增，并且我们无法重置 counter 的内部值。即使我们添加某种重置机制，counter 在多线程上下文中也永远无法使用。理想情况下，算法的生成器应该能够在挂起处恢复，并保留其状态。我们还可以生成同一生成器的成千上万个实例，它们都从相同的初始值开始，并跟踪各自的状态。这种带状态保留的挂起与恢复正是协程所提供的。

## 2.2 什么是协程

我们刚刚了解了常规函数及其局限性。现在是时候看看协程能为我们做什么，换句话说，什么是可恢复函数。第 68 页的图 2.1 显示了常规函数和协程控制流之间控制流的差异。如我们所见，常规函数总共只执行一次。相比之下，协程可以挂起自身并返回给调用者。这可以发生多次，协程还可以调用另一个协程。

### 2.2.1 使用协程生成序列

与其拥有一种不可中断的控制流（其中需要某种回调机制来向调用者发出变化信号），不如使用协程来挂起和恢复它们。下面是这样一个实现：

```
IntGenerator Returning a coroutine object
counter(int start, int end)
```

![](img/bbaff37bce544830ce49dff9e08d5e59_68_0.png)

### 图 2.1：常规函数与协程之间控制流的差异。

```cpp
{
while(start < end) {
    co_yield start; // Yielding a value and giving control back to the caller
    ++start;
}
}

void UseCounter()
{
    auto g = counter(1, 5);
}
// This sequence runs from 1 to 5
    for(auto i : g) { UseCounterValue(i); }
}
```

如我们所见，A 并不简单地返回一个 int。IntGenerator 返回某个协程对象。我们稍后会讨论这一点。首先，还有其他事情我们需要理解。在 B 中，我们可以看到协程为我们带来了新关键字，在这里是 co_yield。通过这种将生成与使用分离的编写方式，我们甚至可以使用一个很好的基于范围的 for 循环来遍历 counter 给我们的值。那些已经熟悉其他已支持协程语言的人



## 2.3 C++ 中协程的元素

在准备好编写和理解 C++ 中的协程之前，我们需要了解协程包含的元素以及一些术语。在此过程中，我们将探讨 C++ 中使用的协程的实现策略。

### 2.3.1 C++ 中的无栈协程

协程分为两种类型：有栈协程和无栈协程。C++20 为我们带来了无栈协程。其含义如下：协程可以被视为将协程函数转换为有限状态机（FSM）的过程。FSM 维护内部状态，记录协程先前返回时停止的位置，以及创建协程时传递给协程的值。FSM 的这些内部状态，以及传递给协程的值，需要存储在某个位置。这个存储部分称为协程帧（coroutine-frame）。

C++20 实现的方法是以无栈方式存储协程帧，即帧在堆上分配。如我们稍后将看到，每次创建协程时，堆分配都会由编译器自动完成。

### 2.3.2 新成员：co_await、co_return 和 co_yield

在我们之前的协程示例中，我们看到了一个新关键字 co_yield。除此之外，还有另外两个：co_return 和 co_await。每当在函数中使用其中一个关键字时，该函数会自动成为协程。在 C++ 中，这三个关键字是协程的语法标记。

这三个关键字之间的区别总结在第 70 页的表 2.1 中。

表 2.1：协程关键字

| 关键字 | 动作 | 类型 | 状态 |
|---|---|---|---|
| co_yield | 输出 | promise | 挂起 |
| co_return | 输出 | promise | 结束 |
| co_await | 输入 | awaitable | 挂起 |

### 2.3.3 生成器

当我们查看最初的协程示例时，可以看到其中有一个名为 IntGenerator 的类型。其背后隐藏着协程所需的一种特殊类型。在 C++ 中，我们不能使用 int 或 std::string 这样的普通返回类型。我们需要将类型包装在所谓的生成器中。原因是 C++ 中的协程是对有限状态机（FSM）的一种非常小的抽象。生成器为我们提供了实现自由度，以及我们喜欢用来建模协程的选择。要使类或结构体成为生成器类型，该类需要满足使 FSM 工作所需的应用程序编程接口（API）。计数器示例中有一个新关键字 co_yield，它会挂起协程并向调用者返回一个值。然而，在挂起期间，协程的状态需要存储在某个位置，此外，我们还需要一种机制从协程外部获取生成的值。生成器负责这项工作。下面是计数器的生成器。

```cpp
template<typename T>
struct generator {
    using promise_type =
        promise_type_base<T, generator>; ⑤ The PromiseType
    using PromiseTypeHandle = std::coroutine_handle<promise_type>;

    ⑥ Make the generator iterable
    using iterator = coro_iterator::iterator<promise_type>;
    iterator begin() { return {mCoroHandle}; }
    iterator end() { return {}; }

    generator(generator const&) = delete;
    generator(generator&& rhs)
        : mCoroHdl(std::exchange(rhs.mCoroHdl, nullptr))
    {}

    ~generator()
    {
        if(mCoroHdl) { mCoroHdl.destroy(); }
    }

private:
    friend promise_type;  As the default ctor is private
    promise_type needs to be a friend

    explicit generator(promise_type* p)
        : mCoroHdl(PromiseTypeHandle::from_promise(*p))
    {
    }

    PromiseTypeHandle mCoroHdl;   The coroutine handle
};
```

在最顶部的 1 处，我们看到 using `promise_type`。这是编译器查找的一个名称。promise 类型与我们已知的 `std::future` 的 `std::promise` 部分略有可比性。不过，更好的视角可能是将 `promise_type` 视为协程的状态控制器。因此，其 `promise_type` 不一定只给我们一个值。我们将在生成器之后查看 `promise_type`。

在 2 处，我们看到一个迭代器。这是因为我们的基于范围的 for 循环需要 begin 和 end。迭代器的实现并无特殊之处，如我们在 `promise_type` 之后将看到的。

接下来，我们来看 3 和 4，因为它们属于同一组。在 5 处，我们看到协程句柄。这个句柄是我们访问协程机器的密钥。这个类型 `std::coroutine_handle<T>` 来自新头文件 `<coroutine>`，可以被视为指向协程帧的指针的包装器。关于协程帧的一个特殊之处是，每当创建协程（以及随之而来的生成器和 `promise_type`）时，编译器都会为我们调用 new。这块内存就是 `coroutine-frame`。编译器知道协程何时启动。然而，编译器至少不容易知道协程何时结束或不再需要。这就是为什么我们必须自己释放协程帧的内存。最简单的方法是让生成器在其析构函数中释放协程帧，如我们所见。内存资源也是生成器是移动专属的原因。

迄今为止，我们省略了生成器的构造函数和友元声明。如果你仔细观察，会发现生成器的构造函数是私有的。这是因为生成器是 promise_type 的一部分，或者更准确地说是 promise_type_base，如你所见。在分配协程帧期间，会创建 promise_type。让我们来看看 promise_type_base。

### 2.3.4 promise_type

生成器实现中使用的 promise_type 是编译器的一个钩子。一旦编译器在类中看到 promise_type，它就会使用 using 别名来查找其背后的类型，检查该类型是否满足 promise-type 接口。首先，这里是 promise_type_base 的一个实现：

```cpp
template<typename T, typename G>
struct promise_type_base {
    T mValue; // The value yielded or returned from a coroutine

    auto yield_value(T value) // Invoked by co_yield or co_return
    { // Store the yielded value for access outside the coroutine
        mValue = std::move(value);

    return std::suspend_always(); // Suspend the coroutine here
    }

    G get_return_object() { return G(this); }; // Return generator

    std::suspend_always initial_suspend() { return {}; }
    std::suspend_always final_suspend() noexcept { return {}; }
    void
    return_void() {}
    unhandled_exception()
    { std::terminate(); }

    static auto get_return_object_on_allocation_failure()
    {
        return G(nullptr);
    };
};
```

我们首先可以在 4 处看到，`promise_type_base` 存储了一个值。这是我们可以从协程体通过 `co_yield` 或 `co_return` 向调用者生成的值。在 5 处，我们看到作为 promise-type API 一部分的函数 `yield_value`。每次调用 `co_yield` 或 `co_return` 时，都会使用与 `co_yield` 或 `co_return` 一起使用的值调用此函数 `yield_value`。在 `promise_type_base` 中，我们使用此钩子将值存储在 `mValue` 中，因为此时我们仍在协程和协程帧内部。6 确保在我们从 `yield_value` 返回后，协程会被挂起。

我们可以在第 72 页的清单 2.6 中看到许多其他 promise-type API 方法。目前，重要的是 `get_return_object`。在这里，我们可以看到 promise-type 如何与生成器交互。函数 `get_return_object` 在创建协程时被调用。这就是我们存储为 `IntGenerator` 的内容。你可以将 `IntGenerator` 视为进入协程 FSM 的通信通道。此处创建通道的方式是 `promise_type_base` 将其 this 指针传递给生成器的构造函数。有一种方法可以通过 `std::coroutine_handle<>::from_promise` 从 promise-type 获得 `std::coroutine_handle`，这正是生成器在构造函数中所做的。如你所见，通过此实现，将生成器的构造函数设为公共没有意义。

协程不同部分之间的所有这些交互都在第 74 页的图 2.2 中描绘，以计数器示例为基础。

### 2.3.5 生成器的迭代器

迄今为止我们尚未查看的最后部分是 `iterator` 的实现，现在让我们来看看。

```cpp
namespace coro_iterator {
template<typename PT>
struct iterator {
std::coroutine_handle<PT> mCoroHdl{nullptr};
}
```





![](img/bbaff37bce544830ce49dff9e08d5e59_74_0.png)

图 2.2：不同协程元素之间的交互方式。

```cpp
void resume()
{
    if(not mCoroHd1.done()) { mCoroHd1.resume(); }
}

iterator() = default;
iterator(std::coroutine_handle<PT> hco)
    : mCoroHd1(hco)
{
    resume();
}

void operator++() { resume(); }
bool operator==(const iterator&) const
{
    return mCoroHd1.done();
}

const auto& operator*() const
{
    return mCoroHd1.promise().mValue;
}
};
} // namespace coro_iterator
```

可以看到，iterator 的实现并无特殊之处。此实现与其他任何迭代器无异。这里需要指出的一点是，iterator 不会在协程句柄上调用 destroy。其原因是 generator 控制协程句柄的生命周期。iterator 只被允许对数据持有临时视图。

### 2.3.6 协程自定义点

第 76 页的图 2.3 展示了协程的流程及自定义点。我们在示例计数器中已经见过并使用了其中大部分。可能还有两个重要的额外自定义点。我们从 get_return_object_on_allocation_failure 开始。此静态方法的存在控制调用哪个 operator new。对于带有该函数的 PromiseType，会调用 operator new(size_t, nothrow_t) 的重写版本。若 operator new 返回 nullptr，则会调用 get_return_object_on_allocation_failure 以获取某种备份对象。这可防止程序因 nullptr 访问而崩溃。不过，协程当然不会运行。相反，这样的协程看起来就像已经结束一样。如果没有 get_return_object_on_allocation_failure 且 new 调用返回 nullptr，我们会遇到 nullptr 访问，可以将其作为异常捕获。通过这种方式，我们可以控制分配失败时的行为。

我们尚未讨论的第二个自定义点是 unhandled_exception。我们将在 §2.9（第 104 页）中介绍。

由于所有自定义点都有很大的实现自由度，第 78 页的表 2.2 汇总了所有自定义点及其返回类型。

### 2.3.7 协程限制

关于哪些函数可以是协程以及它们应当是什么样子，存在一些限制。

- constexpr 函数不能是协程。随后，这也适用于 consteval 函数，我们稍后将看到。

![](img/bbaff37bce544830ce49dff9e08d5e59_76_0.png)

图 2.3：协程状态机和 PromiseType 自定义点。

- 构造函数和析构函数都不能是协程。
- 使用 varargs 的函数。可变参数函数模板可行。
- 返回类型为 plain auto 或带有概念类型的函数不能是协程。带有后置返回类型的 auto 可行。

- 此外，协程不能使用 plain return，必须使用 co_return 或 co_yield。

- 最后但同样重要的是，main 不能是协程。

另一方面，lambda 可以是协程。

## 表 2.2：协程自定义点

| 名称 | 是否必需 | 类型 | 返回值 |
|---|---|---|---|
| get_return_object_on_allocation_failure() | | Ps | Generator |
| get_return_object() | 是 | P | Generator |
| initial_suspend() | 是 | P | std::suspend_always / std::suspend_never |
| final_suspend() noexcept | 是 | P | std::suspend_always / std::suspend_never |
| unhandled_exception() | 是 | P | void |
| return_void() / return_value(T) | 是 | P | void |
| yield_value(T) | 是^a | P | std::suspend_always / std::suspend_never |
| await_transform(T) | | P | Awaiter |
| T::operator co_await() | | Co | Awaiter |
| operator co_await(T) | | Go | Awaiter |
| operator new(size_t) | | Pg | void* |
| operator new(size_t, std::nothrow) | | Pg^b | void* |
| template<typename ... Ts> operator new(size_t, Ts ...) | | P | void* |
| operator delete(void*, size_t) | | Pg | void |
| await_ready() | 是 | A | bool |
| await_suspend(std::coroutine_handle<>) | 是 | A | bool / void |
| await_resume()^c | 是 | A | bool / void |

P = Promise  
Ps = Promise 中的静态成员  
Pg = Promise 或全局  
A = Awaitable  
Go = T 的全局运算符  
Co = T 的类运算符  
a 适用于 co_yield。  
b 当存在 get_return_object_on_allocation_failure() 时使用。  
c 将其标记为 noexcept 会更改代码生成。

![](img/bbaff37bce544830ce49dff9e08d5e59_79_0.png)

图 2.4：字节流解析器协议的状态机图。

## 2.4 以旧方式编写字节流解析器

既然已经了解了协程的元素，让我们将其应用于一个示例。我们将看到协程如何改进我们的代码，以编写解析器为例。

假设我们想要解析一个包含字符串“Hello World”的数据流，以此为例。

过去，我经常编写数据流解析器。任务是解析分为帧的任意数据流。关键在于检测帧的开始和结束。大多数时候，我使用 Tanenbaum 在其著作《计算机网络》[3] 中描述的某些变体来实现解析器和协议。

那么，我们这里有什么呢？一种包含特殊 ESC 字节的协议（不要与美国信息交换标准代码（ASCII）ESC，0x1B 混淆），它代表转义。ESC 的作用是转义所有其他协议字节。在有效载荷中，每个与 ESC 值相同的字节也会用 ESC 进行转义。这样，协议就可以包含字节的完整宽度，而不仅仅是可打印字符。借助此标记，我们可以在字节流中搜索帧的开头。帧以 ESC + SOF 开头，其中 SOF 代表 Start Of Frame。图 2.4 显示了该协议解析器的状态图和控制流。

两个协议标志的编码方式如下：

![](img/bbaff37bce544830ce49dff9e08d5e59_80_0.png)

图 2.5：解析器的输入流。

```cpp
static const byte ESC('H');
static const byte SOF(0x10);
```

使用 'H' 作为 ESC 是一个刻意的选择。这样，当我们假设将解析器与图 2.5 所示的输入流一起使用时，就需要转义 ASCII 数据。这正是我们想要处理的字符串 Hello World 的情况。

我们该如何实现此协议？有多种方法。最可能的是，我们倾向于创建一个类来跟踪状态。文献也告诉我们可以应用各种模式，例如状态模式。下面，我展示一种可能更不寻常的方法：使用静态变量在单个函数中实现。

```cpp
template<typename T>
void ProcessNextByte(byte b, T& frameCompleted)
{
    static std::string frame{};
    static bool inHeader{false};
    static bool wasESC{false};
    static bool lookingForSOF{false};

    if(inHeader) {
        if((ESC == b) && !wasESC) {
            wasESC = true;
            return;
        } else if(wasESC) {
            wasESC = false;

            if((SOF == b) || (ESC != b)) {
                // if b is not SOF discard the frame
                if(SOF == b) { FrameCompleted(frame); }

                frame.clear();
                inHeader = false;
                return;
            }
        }

        frame += static_cast<char>(b);

    } else if((ESC == b) && !lookingForSOF) {
        lookingForSOF = true;
    } else if((SOF == b) && lookingForSOF) {
        inHeader = true;
        lookingForSOF = false;
    } else {
        lookingForSOF = false;
    }
}
```

对此实现的一种看法是，代码有些丑陋。我这里并未真正使用 C++。它更像 C。没有类，还有讨厌的静态变量。我们无法同时运行两个 Parse 例程。事实上，我们甚至无法在函数第一次被调用后重置 Parse。这一切都在呼唤类！我知道。但如果你看看 Parse，你会发现一切都已具备。在类设计中，状态是否真的更容易追踪并不总是如此。我特意选择此实现，并非因为丑陋，而是因为此实现是且应当是我们所需的全部。然而，使用普通函数，结果就是这样。随后面向对象编程（OOP）出现，我们开始使用类



在 C++ 中。那是很多年前的事了。现在我们有了 C++20 和协程。让我们看看如果将此代码转换为协程，在下一节中会是什么样子。

## 2.5 带协程的字节流解析器

本节的任务是通过使用协程来改进前一节中的解析器。我们已经了解了将字节流解析器从常规函数重构为协程所需的一些组件。这次，让我们先看看如何使用协程实现 Parse 函数。完成后，我们将开发使 Parse 工作所需的相关组件。

### 2.5.1 将 Parse 函数编写为协程

整个字节流解析器的核心是 Parse 函数。当然，Parse 是一个协程。Parse 返回类型 FSM，这是一种不同的生成器。此时，我们可以看到协程赋予我们的强大能力。但在我带你浏览代码之前，请亲自看看。以下是 Parse 的实现：

```
FSM Parse()
{
    while(true) {
        byte b = co_await byte{};
        if(ESC != b) { continue; }

        b = co_await byte{};
        if(ESC != b) { continue; } // A not looking at a start sequence

        std::string frame{};
        while(true) { // B capture the full frame
            b = co_await byte{};

            if(ESC == b) {
                // C skip this byte and look at the next one
                b = co_await byte{};
            }

            if(SOF == b) {
                co_yield frame;
                break;
            } else if(ESC != b) { // out of sync
                break;
            }
            frame += static_cast<char>(b);
        }
    }
}
```

请记住，在之前的纯函数实现中，我们需要跟踪一些，或者更准确地说，大量的状态。这些状态以 frame 的形式存在，以及我们是否已经在头部中。跟踪上一个字节是否为 ESC 也是必要的。所有这些状态现在都由编译器在协程帧中自动维护。得益于 co_await，我们可以简单地挂起 Parse 并等待下一个字节到来。如你所见，我们在四个地方使用了 co_await。第一个是在外部 while 循环开始时，以及后来当我们接收到第一个 ESC 字节时。剩下的两个调用是在解析器处于帧中并处理数据时。得益于 co_await，处理帧内 ESC 的情况简单直接。在所有这些我们需要额外变量来跟踪状态的地方，我们现在可以简单地在相同的点上挂起和恢复协程，并保持完全相同的状态。不需要额外的状态保持，除了帧中的数据，完成后当然会 co_yield 给 Parse 的调用者。调用者现在可以通过 Parse 返回的协程句柄来请求结果。

在我看来，这个实现比纯函数实现可读性好得多。特别是当你看到 Parse 中的控制流现在多么清晰易读时。一切都在一个地方。不需要可疑的回调来向调用者发送状态变更信号。像重置保存帧数据的 std::string 这样的简单事情，现在由于 while 循环，由 C++ 生命周期自动管理。

这个实现的另一个巨大好处是，Parse 现在可以被多次使用。得益于每次新调用 Parse 时存储在协程帧中的状态，我们可以轻松地让几十个或几百个 Parse 协程并行活跃，解析不同的数据流。这一切都不需要编写类。我希望此时你能理解为什么之前我选择了那个丑陋的函数方法。

### 2.5.2 创建可等待类型

在 Parse 的实现中（第 82 页的清单 2.10），我们首次看到了 `co_await`，用于在协程中等待来自协程外部的数据。这些数据是异步提供的。按清单所示调用时，编译器会检查我们的 PromiseType 是否也提供了可等待类型的接口。PromiseType 必须提供一个名为 `await_transform` 的方法才能成为可等待类型。该方法以单个类型作为参数并返回一个 Awaiter。Awaiter 的工作方式与我们之前看到的 PromiseType 相同。编译器会尝试在该类型中查找几个符号，将 PromiseType 视为一个接口。如果找到，则该类型是一个 Awaiter。否则，我们将得到编译错误。表 2.3 提供了 Awaiter 接口的三个方法 `bool await_ready()`、`void await_suspend(coroutine_handle<>)` 和 `void await_resume()` 的概述。

表 2.3：协程 Awaiter 接口

| 方法 | 类型 |
| :--- | :--- |
| `bool await_ready()` | 信号 Awaiter 是否已有数据，如果没有，协程将被挂起。 |
| `void await_suspend(coroutine_handle<>)` | 当协程即将被挂起时调用。句柄允许 Awaiter 稍后唤醒协程，无条件挂起为 void。 |
| `bool await_suspend(coroutine_handle<>)` | 同上，但挂起取决于返回值。 |
| `T await_resume()` | 在恢复协程之前获取操作结果。注意，T 可以是 void。 |

你可能已经注意到，在 Parse 中，我们有 `co_await byte`。这告诉编译器查找 `operator co_await(byte)` 或 `await_transform(byte)`。区别在于我们的 PromiseType 是否也是一个 Awaiter，我们可以在协程中使用 `co_yield` 和 `co_await`，还是需要使用 `co_await` 调用另一个类型。目前，让我们使用 PromiseType 也是 Awaiter 的版本。我喜欢将此类型称为 async_generator。

async_generator，或者更准确地说，其可等待部分需要存储被等待的数据。从我们已经看到的 Awaiter 需要实现的接口中，我们知道有一个 `await_ready` 方法来检查值是否已存在。这听起来很像 `std::optional`（第 45 页的 Std Box 1.4）的用例。

```
template<typename T>
struct awaitable_promise_type_base {
  std::optional<T> mRecentSignal;
};

struct awaiter {
  std::optional<T>& mRecentSignal;

  bool await_ready() { return mRecentSignal.has_value(); }
  void await_suspend(std::coroutine_handle<> coroutine) {}

  T await_resume() {
    assert(mRecentSignal.has_value());
    auto tmp = mRecentSignal.value();
    mRecentSignal.reset();
    return tmp;
  }
};

[[nodiscard]] awaiter await_transform(T value) {
  return awaiter(mRecentSignal);
}
```

除了 Awaiter 接口之外，async_generator 还需要作为 PromiseType 的一部分提供 `await_transform`。除此之外，我们或多或少可以复制我们已经开发的 generator 实现。一个区别是 promise_type，现在它传递 `awaitable_promise_type_base`。第二是我们需要一种方法来检索协程产生的数据并向协程传递数据。以下是 async_generator 的一个可能实现。

```
template<typename T, typename U>
struct [[nodiscard]] async_generator
{
    using promise_type = promise_type_base<T>,
               async_generator,
               awaitable_promise_type_base<>>;
    using PromiseTypeHandle = std::coroutine_handle<promise_type>;

    T operator()()
    {
        // the move also clears the mValue of the promise
        auto tmp{std::move(mCoroHdl.promise().mValue)};

        // but we have to set it to a defined state
        mCoroHdl.promise().mValue.clear();

        return tmp;
    }

    void SendSignal(U signal)
    {
        mCoroHdl.promise().mRecentSignal = signal;
        if(!mCoroHdl.done()) { mCoroHdl.resume(); }
    }

    async_generator(const async_generator&) = delete;
    async_generator(async_generator&& rhs)
        : mCoroHdl(std::exchange(rhs.mCoroHdl, nullptr))
    {
    }

    ~async_generator()
    {
        if(mCoroHdl) { mCoroHdl.destroy(); }
    }

private:
    friend promise_type; // As the default ctor is private async_generator needs to be a friend
    explicit async_generator(promise_type* p)
        : mCoroHdl(PromiseTypeHandle::from_promise(*p))
    { }

    PromiseTypeHandle mCoroHdl;
};
```

async_generator 带有两个成员函数，GetResult 和 SendSignal。前者检索产生的值，后者设置被等待的值。有了这些，我们就有了所需的两个通信通道。还有一个更微妙的第三个变化。我省略了迭代器部分。正如我们为 Parse 需要的 async_generator，它不需要可迭代。这是一个设计选择。其他用例可能需要迭代器。

### 2.5.3 更灵活的 promise_type

有了我们在上一节中看到的 awaiter_promise_type，我们需要做出决定。现在有两个地方需要 PromiseType，分别在 async_generator 和 generator 中。一个选项是重新实现 promise_type_base 并将代码复制到 awaiter_promise_type，以使 awaiter_promise_type 成为一个完整的工作 PromiseType。我不是这种方法的爱好者。我们可以通过对 promise_type_base 进行轻微修改来做得更好。我们可以让 promise_type_base 从 awaiter_promise_type 派生。这样，我们可以保持两个独立的实现而没有任何重复。通过继承方法，promise_type_base 还可以从其他类型派生。我们需要做的是允许 promise_type_base 从多个基类派生。为什么是多个？只是为了未来的灵活性。可变参数模板使我们能够轻松做到这一点。我们需要做的就是向 promise_type_base 的模板头添加一个可变类型模板参数 Bases，并让 promise_type_base 从



这些基类（如果有的话）。得益于可变参数模板，这个参数包也可以为空，我们的代码可以编译。这是升级后的版本：

```cpp
template<typename T, typename G,
    typename... Bases> // Allow multiple bases for awaiter
struct promise_type_base : public Bases... {
    T mValue;

    auto yield_value(T value)
    {
        mValue = value;
        return std::suspend_always{};
    }

    G get_return_object() { return G(this); };

    std::suspend_always initial_suspend() { return {}; }
    std::suspend_always final_suspend() noexcept { return {}; }
    void return_void() {}
    void unhandled_exception()
    { std::terminate(); }
};
```

如你所见，我们只需更改 promise_type_base 的前两行，如上所述，就完成了。这比重复代码好得多。

### 2.5.4 用于 FSM 的另一个生成器

迄今为止，我们研究了一个在某个时刻产生值的简单生成器。这就是生成器之前的实现所做的。查看 Parse 可以发现，这次我们需要更多的功能。Parse 不仅在每个帧完成时产生一个值。Parse 还使用 co_await 来挂起并等待下一个可用字节。为了实现这一点，这次的生成器需要满足另一个接口，即 awaiter。

```cpp
using FSM = async_generator<std::string, byte>;
```

### 2.5.5 模拟网络字节流

为了让字节流解析器工作，我们再次需要某种模拟器。这次，我们不再只是使用 std::vector，而是引入另一个协程发送器，如下所示。

```cpp
generator<byte> sender(std::vector<byte> fakeBytes)
{
    for(const auto& b : fakeBytes) { co_yield b; }
}
```

![](img/bbaff37bce544830ce49dff9e08d5e59_89_0.png)

它返回现在众所周知的生成器类型，这里为 std::byte 类型。作为参数，sender 接受我们之前的 std::vector。在协程内部，使用基于范围的 for 循环遍历 vector 的元素并产生每个元素。这类似于一个持续运行直到连接终止的网络数据流。

查看这几行代码时，有一点非常重要需要注意。如你所见，sender 将 fakeBytes（即我们的 std::vector 参数）作为副本接受。这不是疏忽。这是故意的！为什么不是按 const & 传递？原因是传递给协程的数据不一定会被复制到协程中。例如，如果传递给协程的数据的生命周期长于协程，你可以按 const & 传递数据，协程帧中只会包含对该数据的引用。你可能知道，如果协程的生命周期长于该引用所指向的数据，那么我们就会遇到未定义行为（UB）。对于泛型协程来说，最安全的方式是按值接受参数，并在调用端使用移动语义以提高效率。除非你完全确定自己在做什么，并且你未来的自己和所有同事都永远确定，否则请按 const & 传递数据。

### 2.5.6 将各部分组装在一起

此时，我们拥有创建程序完整图景所需的所有部分。请记住，第 80 页的图 2.5 显示了我们想要模拟的数据。我们将它们放入两个 std::vector 中，使用我们之前的 sender 和 Parse 实现，基本上就完成了。下面是一个遍历字节流并将其馈送到 Parse 的函数。

```cpp
void ProcessStream(generator<byte>& stream, FSM& parse)
{
    for(const auto& b : stream) {
        A Send the new byte to the waiting Parse coroutine
        parse.SendSignal(b);
    }

    B Check whether we have a complete frame
    if(const auto& res = parse(); res.length()) {
        HandleFrame(res);
    }
}
```

在 A 中，我们看到每个字节都被馈送到 Parse。之后，我们通过调用调用运算符接收 p 的结果来检查帧是否已完成。我们知道结果是一个 std::string。有了这个知识，我们可以简单地检查返回值的长度是否大于零。一旦帧完成，在 B 中会调用 HandleFrame。有了这个函数，我们现在可以处理两个不同的数据流。

```cpp
std::vector<byte> fakeBytes1{
    0x70_B, ESC, SOF, ESC,
    'H'_B, 'e'_B, 'l'_B, 'l'_B, 'o'_B, ESC, SOF,
    0x7_B, ESC, SOF);

A Simulate the first
network stream
auto stream1 = sender(std::move(fakeBytes1));

B Create the Parse coroutine and store the handle in p
auto p = Parse();

ProcessStream(stream1, p); C Process the bytes

D Simulate the reopening of the network stream
std::vector<byte> fakeBytes2{
    'W'_B, 'o'_B, 'r'_B, 'l'_B, 'd'_B, ESC, SOF, 0x99_B);

// Simulate a second network stream
auto stream2 = sender(std::move(fakeBytes2));

// We still use the former p and feed it with new bytes
ProcessStream(stream2, p);
```

通过 4，我们创建发送器并将第一批字节作为 std::vector 传递给它。这创建了第一个协程，我们将其存储在 stream1 中。接下来，在 5 中，我们创建 Parse 协程并将 Parse 生成器的句柄保存在 p 中。我们将 stream1 和 p 传递给 ProcessStream 进行处理。这是网络字节流第一部分的模拟。假设此时连接被终止。

在 6 中，我们通过将第二部分字节传递给 sender 来重新打开流，并像 7 所示将协程存储在 stream2 中。现在有趣的部分是 8。我们可以重用 p，即我们的 Parse 协程。协程仍然保留了之前的状态，并能够在模拟流中断之前协程停止的地方继续。如果你仔细看，你会发现中断实际上发生在 p 已经看到 ESC + SOF 并且因此处于帧中的点。

## 2.6 Parse 生成器的不同策略

虽然我迄今展示的一切都很好且可行，但请记住，我们在谈论 C++？我让你在 generator 和 promise_type_base 中实现协程接口所承担的负担的一个原因是实现自由。如果我只向你展示一种实现我们字节流解析器示例的方法，那岂不是很遗憾吗？是的，会很遗憾！所以让我们看看实现 Parse 生成器的一种略有不同的方法。

一个可能看起来奇怪的地方是 Parse 中的 co_await byte 行。我们现在知道这些行有效，但乍一看很难说出 co_await 从哪里获取数据。如果我们有类似 co_await stream 的东西怎么样？请看下面 Parse 的替代实现：

```cpp
FSM Parse(DataStreamReader& stream)  ➊ Pass the stream a parameter
{
  while(true) {
    byte b = co_await stream;  ➋ Await on the stream
    if(ESC != b) { continue; }

    b = co_await stream;
    ➌ not looking at a end or start sequence
    if(SOF != b) { continue; }

    std::string frame;
    ➍ capture the full frame
    while(true) {
      b = co_await stream;

      if(ESC == b) {
        ➎ Skip this byte and look at the next one
        b = co_await stream;

        if(SOF == b) {
          co_yield frame;
          break;
        } else if(ESC != b) {
          break; ➏ Out of sync
        }
      }

      frame += static_cast<char>(b);
    }
  }
}
```

如在 ➊ 中所见，此实现中的 Parse 接受一个参数 DataStreamReader& stream。这次是按引用传递，这意味着我们必须确保 stream 的生命周期长于 Parse。在 ➋ 中，我们可以看到 co_await 的变体。我们现在等待流。这使得代码更清楚数据来自哪里，即 DataStreamReader。为了使这段代码工作，我们还需要更改什么？

让我们从 Parse FSM 的返回类型开始。返回类型现在使用 generator 而不是 async_generator。

```cpp
using FSM = generator<std::string, false>;
```

这移除了传递 Awaiter 类型，但还有一个参数 false。因此，generator 又稍微改变了一下。这是修改后的 generator：

```cpp
template<typename T,
         bool InitialSuspend = true>
struct generator {
    using promise_type = promise_type_base<
        T,
        generator,
        InitialSuspend>;
    InitialSuspend;
};
using PromiseTypeHandle = std::coroutine_handle<promise_type>;
using iterator = coro_iterator::iterator<promise_type>;
iterator begin() { return {mCoroHdl}; }
iterator end() { return {}; }
generator(generator const&) = delete;
generator(generator&& rhs)
    : mCoroHdl(std::exchange(rhs.mCoroHdl, nullptr))
{}
~generator()
{
    if(mCoroHdl) { mCoroHdl.destroy(); }
}
T operator()()



```cpp
{
    T tmp{};
    // Use swap for a potential move and defined cleared state
    std::swap(tmp, mCoroHdl.promise().mValue);
    return tmp;
}
```

```cpp
private:
    // As the default ctor is private we G needs to be a friend
    friend promise_type;
    explicit generator(promise_type* p)
        : mCoroHdl(PromiseTypeHandle::from_promise(*p))
    {}
protected:
    PromiseTypeHandle mCoroHdl;
};
```

新的模板参数 ④ 是一个名为 InitialSuspend 的非类型模板参数（NTTP）。该参数直接转发给 promise_type_base，如我们在 ⑤ 中所见。除此之外，generator 与之前相同。现在，让我们来看看 promise_type_base 中有什么新内容。以下是更新后的实现：

```cpp
template<typename T,
         typename G,
         bool InitialSuspend>  // Control the initial suspend
struct promise_type_base {
    T mValue;
    std::suspend_always yield_value(T value)
    {
        mValue = value;
        return {};
    }
    auto initial_suspend()
    {
        if constexpr(InitialSuspend) {  // Either suspend always or never
            return std::suspend_always{};
        } else {
            return std::suspend_never{};
        }
    }

    std::suspend_always final_suspend() noexcept { return {}; }
    G get_return_object() { return G(this); };
    void unhandled_exception();
    void return_void() {
    };
};
```

可以看出，promise_type_base 使用模板参数 InitialSuspend 来切换 initial_suspend 的返回类型。我们现在可以控制协程是在创建后直接挂起，还是运行直到遇到 co_yield、co_return 或 co_await 语句。切换的原因是，对于 Parse 的 generator，我们希望协程运行到第一个 co_nnn 语句；但在使用基于范围的 for 循环的 sender 的情况下，我们希望在创建时挂起协程，并在基于范围的 for 循环开始时恢复它。

但 co_await 部分在哪里？还记得我们之前有 awaitable_promise_type_base 吗？await_transform 告知协程状态机（FSM）对 co_await 应该做什么。到目前为止，我们不再看到那部分了。其原因是，在这种方法中，我们拆分了 generator。我们现在有一个只产生值的 generator，很像我们第一个示例 counter 中的实现。DataStreamReader 实现了 co_await 部分。以下是其实现：

```cpp
class DataStreamReader {  // Awaitable
public:
    DataStreamReader() = default;

    // Using DesDeMoVA to disable copy and move operations
    DataStreamReader&
    operator=(DataStreamReader&&) noexcept = delete;

    struct Awaiter { // Awaiter implementation
    Awaiter& operator=(Awaiter&&) noexcept = delete;
    Awaiter(DataStreamReader& event) noexcept
    : mEvent(event)
    {
    mEvent.mAwaiter = this;
    }

    bool await_ready() const noexcept
    {
    return mEvent.mData.has_value();
    }

    void await_suspend(std::coroutine_handle<> coroHdl) noexcept
    {
    mCoroHdl = coroHdl; // Stash the handle of the awaiting
    coroutine.
    }

    byte await_resume() noexcept
    {
    assert(mEvent.mData.has_value());
    return std::exchange(mEvent.mData, std::nullopt);
    }

    void resume() { mCoroHdl.resume(); }

    private:
    DataStreamReader& mEvent;
    std::coroutine_handle<> mCoroHdl{};
    };

    // Make DataStreamReader awaitable
    auto operator co_await() noexcept { return Awaiter{*this}; }

    void set(byte b)
    {
        mData.emplace(b);
        if(mAwaiter) { mAwaiter->resume(); }
    }

private:
    friend struct Awaiter;
    Awaiter* mAwaiter{};
    std::optional<byte> mData{};
};
```

在此实现中，类 DataStreamReader 是 Awaitable。这意味着 DataStreamReader 提供了 Awaiter 类型。我们可以在 6 中看到，DataStreamReader 既不可复制也不可移动。为了节省行数，我使用了 Peter Sommerlad 称为“析构函数定义的已删除移动赋值（Destructor defined Deleted Move Assignment，DesDeMoVA）”[4] 的方法来实现该行为。其思路是删除一个特殊成员函数——移动赋值运算符，从而使所有其他用于移动和复制的特殊成员函数都被隐式删除。继续。6 向我们展示了 Awaiter 的实现。该类型也既不可复制也不可移动，并且有一个接受 DataStreamReader 引用的构造函数。采用这种方法的原因是，在数据方面保持 Awaiter 类型较小。我们希望通过 co_await 提升的数据存储在 DataStreamReader 中。

另一个区别是 await_suspend。在这里的 7 中，我们缓存协程句柄。之前 generator 知道句柄，而这次 DataStreamReader 不知道。Awaiter 的其他部分已经众所周知，或者没有什么特别之处。

关键部分是 8，即 operator co_await 的实现。这使 DataStreamReader 成为一个 Awaitable。在这里，我们看到了另一个自定义点，可以控制我们的类型做什么以及如何做。第 98 页的表 2.4 展示了创建 Awaitable 的三种不同方式。我们尚未讨论的是提供全局 operator co_await。

如第 98 页的清单 2.23 所示，Parse 的使用代码随新的实现方法略有变化。这次，在没有字节定义的情况下，它们与之前保持相同。

## Table 2.4: co_await operator

| 关键字 | 动作 | 类型 |
| :--- | :--- | :--- |
| `T::operator co_await()` | T 的类运算符 | 有状态产出 |
| `operator co_await(T)` | T 的全局运算符 | 无状态产出 |
| `auto await_transform(T)` | `promise_type` | 产出并等待 |

```cpp
auto stream1 = sender(std::move(fakeBytes1));

DataStreamReader dr();
auto p = Parse(dr);

for(const auto& b : stream1) {
    dr.set(b);
    if(const auto& res = p(); res.length()) { HandleFrame(res); }
}

auto stream2 = sender(std::move(fakeBytes2));

for(const auto& b : stream2) {
    dr.set(b);
    if(const auto& res = p(); res.length()) { HandleFrame(res); }
}
```

在 A 处，创建了新类型 DataStreamReader 的对象，并在 B 处将其传递给 Parse。我们现在可以在 C 处看到用法上的区别。字节现在被传递给 Awaitable DataStreamReader。结果，即完整帧，仍然由 Parse 和变量 p 获得。在这里，我们可以看到这种实现方法所创建的分离。两部分现在已解耦。我们可以使用相同的 DataStreamReader，并将其传递给另一个 Parse 或类似的协程。

## 2.7 将协程与自定义 new / delete 一起使用

迄今为止我们研究和使用的协程运行完美。编译器为我们分配了它们的内存，我们需要在协程句柄上调用 destroy 以使编译器释放内存。但是，如果我们想要更精细的控制呢？如果我们想要提供自定义的 new 和 delete，因为我们的环境不允许从全局堆进行动态分配呢？好吧，多亏了自定义点，这很容易。我们只需要为我们的 PromiseType 提供所需的函数。无需任何魔法。即使对于 PromiseType，编译器也遵循通常的规则，在转向全局 operator new 之前先在类中查找 operator new。在清单 2.24 中，你可以看到我们之前的 promise_type_base 的实现，它包含这两个运算符。

```cpp
template<typename T, typename G, bool InitialSuspend>
struct promise_type_base {
    T mValue;
    std::suspend_always yield_value(T value)
    {
        mValue = value;
        return {};
    }
    auto initial_suspend()
    {
        if constexpr(InitialSuspend) {
            return std::suspend_always{};
        } else {
            return std::suspend_never{};
        }
    }
    std::suspend_always final_suspend() noexcept { return {}; }
    G get_return_object() { return G(this); };
    void unhandled_exception();
    void return_void() {}

    // A Custom operator new
    void* operator new(size_t size) noexcept
    {
        return Allocate(size);
    }

    // B Custom operator delete
    void operator delete(void* ptr, size_t size)
    {
        Deallocate(ptr, size);
    }

    // C Allow new to be noexcept
    static auto get_return_object_on_allocation_failure()
    {
        return G(nullptr);
    }
};
```

将协程与自定义 new 一起使用就像承诺的那样简单。我们在 A 处为 PromiseType 提供 operator new，以及 operator delete。我选择将 operator new 标记为 noexcept，因此在 C 处提供 get_return_object_on_allocation_failure 作为编译器的回退机制。

其他一切保持不变。无需更改使用代码。但是，还有更多，对吧？我们有时希望提供应使用的自定义分配器。我们目前的变体仍然使用单个分配器。





## 2.8 使用带自定义分配器的协程

假设我们想使用一个自定义分配器，它每次调用都不同，但 PromiseType 应保持不变。这样一来，我们可以接近有栈协程。好吧，也许我们要做的工作比真正的有栈协程稍多，但这是可行的。再次强调，对于这个任务，我们需要更新 promise_type_base。我们可以提供一个 operator new 模板，然后选择正确的分配器。清单 2.25 展示了这样做的 promise_type_base 实现。

```
template<typename T, typename G, bool InitialSuspend>
struct promise_type_base {
    T mValue;

    std::suspend_always yield_value(T value)
    {
        mValue = value;
        return {};
    }

    auto initial_suspend()
    {
        if constexpr(InitialSuspend) {
            return std::suspend_always{};
        } else {
            return std::suspend_never{};
        }
    }

    std::suspend_always final_suspend() noexcept { return {}; }
    G get_return_object() { return G(this); };
    void unhandled_exception();
    void return_void() {}
};
```

### 自定义 operator new

```
template<typename... TheRest>
void*
operator new(size_t size, arena& a, TheRest&&...) noexcept
{
    return a.Allocate(size);
}

void operator delete(void* ptr, size_t size)
{
    arena::GetFromPtr(ptr, size)->Deallocate(ptr, size);
}

static auto get_return_object_on_allocation_failure()
{
    return G(nullptr);
}
};
```

如你所见，这是一个模板。如果你愿意，我们在这里采用的技巧是，operator new 的第二个参数是我们分配器的类型。模板是为了可能存在的其余参数。这个 new 在调用时会使用与我们在设置期间调用协程时完全相同的参数类型和顺序。我们可以使用对 arena 的引用来在该 arena 上调用 Allocate。

![](img/bbaff37bce544830ce49dff9e08d5e59_102_0.png)

operator delete 部分稍微棘手一些。此时，我们手头没有 arena 的引用。我们在 operator delete 中释放内存的方法是在 Allocate 期间将指向原始 arena 的指针存储在数据后面的隐藏内存部分中。这正是 Allocate 为我们做的事情。在 delete 中，我们也知道内存块的大小，因为我们使用一个将大小作为第二个参数的 delete 重载。这使我们能够跳转到正确的偏移量并检索匹配 arena 的指针，并使用它来调用 Deallocate。

```
arena a1{};
arena a2{};

// Pass the arena to sender
auto stream1 = sender(a1, std::move(fakeBytes1));

DataStreamReader dr{}; // Create a DataStreamReader Awaitable
auto p = Parse(a2, dr); // Create the Parse coroutine and pass
// the DataStreamReader

for(const auto& b : stream1) {
    dr.set(b); // Send the new byte to the waiting DataStreamReader
    if(const auto& res = p(); res.length()) { HandleFrame(res); }
}

auto stream2 =
sender(a1, std::move(fakeBytes2)); // Simulate a
// second network stream

for(const auto& b : stream2) {
    dr.set(b); // We still use the former dr and p and feed it with new
    // bytes
    if(const auto& res = p(); res.length()) { HandleFrame(res); }
}
}
```

使用部分略有变化。我们现在需要将 arena 传递给 sender 和 Parse，如你在 A 和 C 中所见。除此之外，代码的其余部分对 arena 一无所知，可以像以前一样使用。

## 2.9 协程中的异常

迄今为止，我们一直在研究协程的“快乐路径”，这意味着我们忽略了异常。然而，由于异常是 C++ 的支柱之一，我们不能忽略它们，即使在协程中也是如此。我们已经看到了以 PromiseType 的函数 void unhandled_exception() 形式出现的异常自定义点。

这个自定义点允许我们控制协程在发生异常时的行为。异常可能发生在两个不同的阶段：

- 1 在协程设置期间，即创建 PromiseType 和 Generator 时。
- 2 在协程设置完成后，即将运行或已经运行时。

这两个阶段根本不同。在第一阶段，我们的 PromiseType 和 Generator 尚未完全设置。该阶段发生的异常会直接传递给我们的调用代码。为了捕获任何异常，让我们首先在解析器的核心部分周围添加一个 try-catch 块。

```
try {          // Wrap it in a try-catch block
    auto stream1 = sender(std::move(fakeBytes1));

    DataStreamReader dr{};
    auto p = Parse(dr);

    for(const auto& b : stream1) {
        dr.set(b);

        if(const auto& res = p(); res.length()) {
            HandleFrame(res);
        }
    }
} catch(std::runtime_error& rt) {
    PrintException(rt);
}
```

如你所见，实现是一个略微精简的版本。此时，我们不关心流的模拟重新连接。除此之外，所有这些代码现在都包装在一个 try-catch 块中，该块针对 `std::runtime_error` 异常起作用。这是自由选择的，也是我在以下示例中将抛出的异常。当然，其他异常也是可能的。

现在，如果在第一阶段发生异常，我们会直接结束在第 6 点。与其他任何异常一样，try 块中已分配的所有对象都会被销毁。此时我们的协程无法使用。我们在这个阶段大约持续到 `initial_suspend` 的求值完成为止。之后，我们进入第 2 阶段。

### 选项 1：让它崩溃

现在自定义点 `unhandled_exception` 发挥作用了。发生在我们协程主体或 `PromiseType` 的其他自定义点中的每个异常都会导致对 `unhandled_exception` 的调用。在这里我们可以决定该做什么。无代码方法是将 `unhandled_exception` 留空。如果 `unhandled_exception` 返回到我们的协程 FSM，编译器会通过调用 `final_suspend` 来关闭协程。对 `final_suspend` 的这个调用位于编译器生成的 try-catch 块之外，这就是为什么 `final_suspend` 必须标记为 `noexcept` 的原因。总结一下，留空 `unhandled_exception` 会掩盖异常，你的程序很可能在不久之后崩溃。

### 选项 2：受控终止

这引出了 `unhandled_exception` 的第二种可能实现，在主体中调用 `std::terminate` 或 `abort`。这会有效终止程序，并给你机会使用调试器设置断点来查看调用堆栈。

### 选项 3：重新抛出异常

第三种方法是在 `unhandled_exception` 的主体中重新抛出异常。这样，异常就会到达我们在先前示例中添加的外部 `try`-`catch` 块。这允许我们在协程之外处理异常。与之前一样，协程仍然无法使用，所有对象都会被销毁，但我们有机会使用不同的输入值重新运行等等。

当然，无论我们实现哪个选项，也可以在 unhandled_exception 中做更多事情。我们可以始终写一条专用的日志消息或类似的东西，之后做任何最适合我们环境的事情。这要归功于自定义点，我们拥有这种自由。

### 要点

- 向协程传递参数时要小心。带有 const & 的参数在协程帧中不会延长其生命周期。在这种情况下，你必须确保数据的生命周期比协程长，或在协程参数中使用复制语义。
- C++ 中的协程是无栈协程。协程帧存储在堆上。
- 协程帧的堆分配由编译器为我们处理。
- 我们有一个新的运算符 co_await，它由 co_await 表达式调用。
- 自定义点允许我们实现非常灵活的协程。
- 具有空 unhandled_exception 的 PromiseType 会无法控制地崩溃。
- 使用带自定义分配器的协程是可能的。
- 很可能，C++23 将为我们带来带预定义生成器和 PromiseTypes 的协程 STL。
- 在未挂起的协程上调用 destroy() 是未定义行为（UB）。





# 第 3 章

# 范围：

# 下一代 STL

在本章中，我们将看到 Concepts（见第 1 章，第 17 页）的第一个也是最大的用户：范围。范围是 STL 的一个新元素，它使使用算法更加简洁，并增加了以函数式风格编写代码的能力。

## 3.1 动机

C++ 最强大的部分之一可能是 STL。尽管在某些嵌入式项目中 STL 没有被完全使用，但该库被频繁使用，为我们用户节省了大量重复造轮子的时间。范围以多种方式改进了 STL，我们将在本节中看到。

### 3.1.1 避免代码重复

使用范围的第一个动机可能也是最明显的一个。<algorithm> 头文件为我们提供了诸如 equal 之类的好用工具，用于检查两个容器是否相等。下面是两个字符串的示例：

```
1 const std::string firstText("Hello");
2 const std::string secondText("Bello");
3
4 const bool equal = std::equal(firstText.begin(),
5                               firstText.end(),
6                               secondText.begin());
```

这个例子说明了两点：重复带来的丑陋，以及这段代码比较的是整个容器，但我们每次使用算法时都要写出 begin 和 end。第一个出现了两次，一次是 firstText，另一次是 secondText。我只需要对容器的一部分应用算法的次数微乎其微。使用整个容器是一种更常见的模式。

示例 Listing 3.1 带来了第二个缺点。代码难以阅读。意图不立即清晰。为了确定发生了什么，我们需要解析完整的 equal 调用并检查 begin 和 end 迭代器是否未被修改。这意味着我们实际上只遍历了容器的一部分，如 Listing 3.2 所示。

```
1 const std::string firstText("Hello");
2 const std::string secondText("Bello");
3
4 const bool equal = std::equal(firstText.begin() + 3,
5                               firstText.end(),
6                               secondText.begin());
```

表达性以及写作和阅读量的减少是范围给我们的一项好处。下面的代码与之前做的是同一件事。唯一的区别是这段代码使用了范围：

```
1 const bool equal = std::ranges::equal(firstText, secondText);
```

正如你所见，正如名称所暗示的，范围始终期望遍历整个容器。因此，它们将容器作为参数，而不是迭代器。这消除了重复编写 begin 和 end 的需要。额外的好处是，我们可以轻松看出该操作属于两个容器的整个范围。使用范围时，信噪比要好得多。

至此我们可以总结，范围正如其名称所暗示的，与容器的整个范围（或者更准确地说是一组项目）一起工作，因为我们可以对它们应用过滤器和其他操作。通过这种方式，它们帮助我们避免重复，而以前我们需要显式地将它们与 begin 和 end 一起使用。

### 3.1.2 一致性

下一个动机稍微不那么明显，因为它对应于有时令人困惑甚至错误的情况。请看 Listing 3.4：

```
struct Container {};
int* begin(Container);

struct OtherContainer {
  int* begin();
};

void Use(auto& c)
{
  begin(c);
  std::begin(c);
}
```

在那里，我们有一个在 A 中建模容器的类。注意，这个容器没有 begin 成员函数。相反，有一个带有 B 的自由函数 begin。但我们还有 OtherContainer，它在 C 中带有一个 begin 成员函数。现在，在 Use 中，我们不知道传递给函数的是哪种容器变体。因此，我们不知道哪个 begin 实际上存在。现在的问题是，在这种情况下，调用 begin 的正确方式是什么？如 D 所示，对 begin 的调用始终调用自由函数。这对 Container 没问题，但对 OtherContainer 则不行。另一方面，std::begin 期望容器有一个 begin 成员函数，所以对 OtherContainer 是正确的，但遗憾的是对 Container 则不是。如所示的代码对任一容器类型都无法编译。

这种情况通过所谓的 using-声明两步法得到解决，如 Listing 3.5 所示。

```cpp
void Use(auto& c)
{
    using std::begin;  // Bring std::begin in the namespace

    // Now both functions are in scope
    begin(c);
}
```

在那里，我们看到区别在于在 ⑤ 中我们使用 using 将 std::begin 带入 begin 的重载集。如果我们现在稍后在 ⑥ 中对 begin 进行非限定调用，编译器会考虑两个 begin 函数。在所示的情况下，我们最终调用的是自由函数。代码现在行为正确。对于 Container 对象，调用 ::begin，而对于 OtherContainer，std::begin 调用 OtherContainer::begin。

第一个问题是，你必须知道这一点。代码不一定显而易见。第二个问题稍微微妙一些。假设 std::begin 会对类型执行一些检查。例如，有一条规则规定 begin 不应与临时对象一起使用，怎么样？返回此类对象的 begin 迭代器，一旦我们开始使用该指针，就会导致未定义行为。STL 可以引入此类要求并相应地实现检查。然而，我们手写的 ::begin 仍然不会有这样的检查。这导致我们的代码行为不同，取决于调用哪个 begin。这种微妙的不一致性是浪费一周调试时间的绝佳机会，直到意识到两个 begin 函数有不同的要求。这不好。最佳情况是所有调用都通过单个 begin 函数路由，该函数在将调用转发到适当的 begin 版本（无论是自由函数还是成员函数）之前执行所有必要的检查。

除了减少重复，范围还为我们带来一致性，有助于刚才描述的情况。在第 111 页的 Listing 3.6 中，我们可以摆脱 using-声明两步法以及对 begin 的调用，改用 std::ranges::begin 作为替代。

```cpp
void Use(auto& c)
{
    // Use ranges
    std::ranges::begin(c);
}
```

通过使用 `std::ranges::begin`，我们获得 STL 可能对 begin 函数执行的一致性潜在检查，此外，此版本适用于自由函数和成员函数，并调用适当的一个。

### 3.1.3 安全性

让我们转到使用范围的下一个动机，即安全性。考虑 Listing 3.7。好吧，你在现实中不会这样做，但让我们关注大局，因为这些事情有时会偶然发生。在这里，我们传递一个临时对象，并意外地将此临时对象传递给 `std::begin` 是可能的。

```
auto it = std::begin(std::string("Urq"));
```

现在的问题是，一旦我们开始使用它，我们就会面临未定义行为。我在上一节中描述了对这种检查的需求。像这样的运行时发生的错误非常糟糕。我们需要额外的测试来捕获这个错误。毫无疑问，它们应该存在，但对于快速开发来说，运行时太晚了。

这就是范围为我们做的事情。Listing 3.8 中的代码停止编译，因为我使用了 `std::ranges::begin`：

```
auto it = std::ranges::begin(std::string("Urq"));
```

这个版本的 begin 附带了这样的检查，确保我们不会意外传递一个临时对象。如果我们这样做，我们会得到一个编译时错误。这不是你能得到的最佳错误，当然，除了没有错误。现在，你希望能明白为什么之前的动机，一致性，如此重要。我们希望为我们手写的 begin 函数以及未来标准中的每个其他潜在检查获得相同的检查、相同的安全级别。

我们在这里看到了所谓的自定义点。自定义点的另一个例子是 std::swap，我们可以为我们的类型提供高效的实现。多亏了范围，我们获得了一致的约束检查。是的，这种约束检查通常由 Concepts 完成。

### 3.1.4 可组合性

使用范围的还有一个动机，即可组合性。考虑 Listing 3.9 中的代码。你能快速说出这段代码的作用吗？

```
1 std::vector<int> numbers{2, 3, 4, 5, 6};  A
2
3 std::vector<int> oddNumbers{};             B
4 std::copy_if(begin(numbers),               C
5             end(numbers),
6             std::back_inserter(oddNumbers),
7             is_odd);
8
9 std::vector<int> results{};                D
10 std::transform(begin(oddNumbers),         E
11             end(oddNumbers),
12             std::back_inserter(results),
13             [](int n) { return n * 2; });
14
15 F
16 for(int n : results) { std::cout << n << ' '; }
```

在这段代码中，我们使用了 STL。所以代码应该很棒，可能也是，但不幸的是，这段代码也难以阅读。A 中的 vector numbers，包含奇数和偶数的集合，是起点。接下来，在 B 中，我们声明另一个 vector oddNumbers。这个 vector 在 C 中被填充为 numbers 中所有奇数。这需要 STL 中的一个算法（copy_if）、关于 std::back_inserter 的知识，当然，还有已经提到的冗长，即将 begin 和 end 传递给该算法。仅仅为了过滤奇数，就需要相当多的知识。

代码在 D 中继续使用另一个 vector results。这个 vector 然后由下一个算法 transform 使用。我们再次看到 begin / end 的重复，因为


此外，还有一个 std::back_inserter，后面跟着一个将提供的元素乘以二的 lambda 表达式。

然后，向量 results 在一个基于范围的 for 循环中被使用，用于打印出所有奇数。

除了我们需要了解的 STL 中的一些算法之外，这段代码创建了两个中间向量。这意味着我们要想出两个好名字。此外，这些向量确实会分配内存。在实际代码中，奇数过滤和乘法可能更分散，导致难以看出它们之间的关系。

虽然 STL 算法非常出色，但它们不可组合，这导致了如第 112 页清单 3.9 所示的代码。一般来说，STL 算法难以组合。Ranges 解决了这个问题，如下一个示例（清单 3.10）所示。

```cpp
1 std::vector<int> numbers(2, 3, 4, 5, 6);  A
2
3 B
4 auto results =
5 numbers | std::views::filter(is_odd) |
6 std::views::transform([](int n) { return n * 2; });
7
8 B
9 for(int n : results) { std::cout << n << ' '; }
```

可以看到 A 保持不变。现在，numbers 也是这段代码中唯一声明的向量。在声明 numbers 之后，我们在 B 中看到了 ranges 的使用。这种语法可能很熟悉。它看起来像 Unix 下的管道操作。首先，numbers 被管道传入 filter，它过滤出奇数。然后结果被管道传入 transform，它执行乘法。这段代码比之前的版本好得多。没有中间向量。没有可能分散他人注意力的名称。过滤和转换这两个操作都在一条语句中。得益于 ranges 的另一个动机，即第 107 页 §3.1.1 中提到的减少代码重复，即使不深入了解 STL，这段代码也立即变得非常易读。

要使用 ranges，我们需要下面介绍的一些术语，这将有助于澄清问题并防止后续内容中的误解。

## 3.2 ranges 的关键角色

使用 ranges 时，我们会得到一些新术语，现在我们会查看这些术语，以便以后对所指内容有相同的理解。

## 3.3 范围

范围是一个由 begin 和 end 函数组成的迭代器对的类型：

```cpp
struct Range {
    T begin();
    T end();
};
```

清单 3.11 中的代码是一个经典的迭代器对。对于至少某些范围，我们需要略有不同的东西。上面的范围模拟了一个有限范围。在这里，我们通常比较 begin 和 end 是否相等，一旦条件为真就停止迭代。对于无限范围（ranges 中也是可能的），end 的类型通常与 begin 不同。STL 为方便起见带来了一个新类型，std::default_sentinel_t：

```cpp
struct Range {
    T begin();
    std::default_sentinel_t end();
};
```

你可以将 std::default_sentinel_t 视为一个标记类型，它只是让 end 具有一个类型，并稍后捕获 operator== 的正确重载。

### 3.3.1 什么是 common_range？

如 §3.3 中所确立的，ranges 由一个提供哨兵的 end 成员函数组成。另一方面，common_range 是 begin(r) 和 end(r) 返回相同类型的范围。这意味着 common_range 的 end 不返回哨兵。所有经典迭代器都是 common_range。大多数 STL 类型都有 common_range 构造函数。

请查看清单 3.13。这个示例展示了 C++20 的 ranges 与 std::accumulate（一个尚未范围化的算法）的共同使用。

```cpp
auto v = std::vector{3, 5, 6, 7, 9};
auto rng =
    v | std::views::take_while([](int x) { return x > 5; });
const auto res = std::accumulate(rng.begin(), rng.end(), 0);
std::cout << res << '\n';
```

这段代码看似合理，但无法编译。原因是 take_while 返回一个带有 end 哨兵类型的 C++20 范围。然而，std::accumulate 期望一个 common_range。在这种情况下，我们需要使用 std::views::common 来帮助从 C++20 范围创建一个 common_range，如清单 3.14 所示。

```cpp
auto v = std::vector{3, 5, 6, 7, 9};
auto rng =
    v |
    std::views::take_while([](int x) { return x > 5; })
    | std::views::common;
auto res = std::accumulate(rng.begin(), rng.end(), 0);
std::cout << res << '\n';
```

这里可以看到，我们只需要将 take_while 的结果管道传入 std::views::common。

### 3.3.2 一个 sized_range

sized_range 使用 size 成员函数在常数时间内知道其大小。

## 3.4 范围算法

范围算法是专门用于操作范围的算法。在 C++20 中，我们为许多在 C++20 之前存在的算法提供了范围特化版本。然而，截至 C++20，例如 <algorithm> 中的并非所有算法都是范围就绪的。<numeric> 中的算法在 C++20 中也未范围化。

我们需要通过使用 std::ranges 命名空间中的版本来特定地使用算法的范围版本。我们稍后将看到不同新命名空间的概览。

原因之一是某些范围算法不是即插即用的替换品。它们带有不同的复杂度或执行参数。

关于范围算法还有一件重要的事情。它们会立即执行。这一点很重要，因为我们接下来要看的 views 则不会。

### 3.4.1 范围算法的投影

范围化算法的一个强大新特性是它们的投影参数。你可以将它们视为算法内置的 transform。

假设我们有一个像清单 3.15 中的 Book 这样的数据结构。该数据结构有几个数据成员，并且该数据结构的一堆项目存储在一个 std::vector 中。

```cpp
struct Book {
  std::string title;
  std::string isbn;
};

std::vector<Book> books{
  {"Functional Programming in C++", "978-3-20-148410-0"},
  {"Effective C++", "978-3-16-148410-0"}};
```

我们的任务是使用一个成员作为键来对这个向量进行排序。假设在这种情况下是 title。我知道这并不复杂，但是一项非常无聊的任务。结果往往要么冗长，要么隐藏了意图。

```cpp
std::sort(books.begin(),
          books.end(),
          [](const auto& a, const auto& b) {
            return a.title < b.title;
          });
```

当然，我们可以将 lambda 移出 std::sort 并给那个东西起个名字。这使意图清晰，但我们现在让 lambda 变得可访问，这不是我们想要的。此外，我们需要想出一个名字，并且不要忘记编写和阅读一大堆代码。

请看 C++20 版本，我们使用对 Book title 的投影 &Book::title 调用 std::ranges::sort，而无需手动编写 lambda。我们可以直接将此传递给排序算法，并附带一个排序规则，默认为 less，如下所示：

```cpp
std::ranges::sort(books, {}, &Book::title);
```

当然，我们可以自由提供另一个比较操作，而不是默认的 std::less。

## 3.5 范围中的视图

得益于一个名为 view 的组件，ranges 既廉价又快速，并可以减少内存分配。你可能已经从 C++17 了解过一种视图类型。在那里我们有 std::string_view。类型名本身已经带有这个名称，但这种数据类型与 ranges 无关。尽管如此，基本思想是相同的，即对某些数据的廉价视图。虽然 std::string_view 针对字符串进行了特化，但 ranges 中的视图是泛型的。

![](img/bbaff37bce544830ce49dff9e08d5e59_117_0.png)

![](img/bbaff37bce544830ce49dff9e08d5e59_118_0.png)

图 3.1：如第 113 页清单 3.10 所示的拉取模型。首先 transform 从 filter 拉取一个数字，而 filter 本身又从变量 numbers 中获取数字。

因为 std::string_view 带有不同的构造函数，它可以从 C 风格字符串、std::string 或指针和长度构造。

使用常见的成员，我们可以通过 data 访问数据，通过 size 访问长度。当然，std::string_view 可用于基于范围的 for 循环。

视图仅在需要时拉取数据，使视图成为创建成本低的惰性范围。它必须具有常数时间的移动构造、移动赋值和析构。因此，所有这些方法都应该具有 O(1)。可选地，如果复制构造函数和复制赋值运算符也满足 O(1)，视图可以拥有它们。视图的主要目标是廉价且快速，使得所有操作都具有常数时间。有时人们将此称为拉取模型，因为数据在需要时被拉取。图 3.1 通过一个短管道说明了拉取过程。

关于视图最重要的是名字所暗示的含义。它们只是对其他数据的视图。视图不拥有其元素！我们必须确保视图使用的数据比视图本身存活时间更长。否则，我们将有 UB（未定义行为）。

## 3.6 范围适配器

ranges 需要的最后一种成分是范围适配器。它们的目的是将范围转换为视图，从而允许我们创建我们在第 113 页清单 3.10 中已经看到的漂亮的函数式编程风格管道。在那里，我们已经以 filter 和 transform 的形式看到了第一个范围适配器。

虽然管道语法是最常用的，但还有另一种方式。我们可以创建像对象一样的范围适配器并将它们相互传递。直接传递所需的范围也是可能的：



```cpp
auto filter = std::views::filter(numbers, is_odd);
auto transform =
    std::views::transform([](int n) { return n * 2; });
auto results = transform(filter);
```

在 3 中，我们创建一个传递范围 numbers 和过滤条件的 `std::views::filter` 对象 filter。接下来，我们在 6 中创建一个 `std::views::transform` 对象。如第 113 页的清单 3.10 所示，该 transform 将值乘以二。我们可以一起使用这两个视图对象，如 8 所示。你甚至可以在这里使用管道语法。

创建范围适配器有三种不同的语法。没错，三种。我是否已经告诉过你我们在这里讨论的是 C++？不管怎样，它们如下：

- range | adaptor(args...): 我们在第 113 页的清单 3.10 的 8 中看到的内容。
- adaptor(range, args...): 这是清单 3.18 A 所示的内容。
- adaptor(args...)(range): 该变体用于第 113 页的清单 3.10 的 6。

第 120 页的表 3.1 提供了 STL 中现有范围适配器的概述。

**表 3.1：现有范围适配器。**

| 适配器 | 描述 |
| :--- | :--- |
| views::all | 包含范围的所有元素。 |
| views::counted | 从迭代器和计数创建子范围。 |
| ranges::common_view | 将视图转换为 common_range（参见第 114 页的 §3.3.1）。 |
| ranges::drop_view | 跳过前 N 个元素。 |
| ranges::drop_while_view | 只要谓词函数返回 true，就跳过所有元素。 |
| ranges::elements_view | 获取一个类元组的视图和模板参数 N，以创建每个元组的第 N 个元素的视图。 |
| ranges::filter_view | 使用谓词进行过滤，仅包含匹配的元素。 |
| ranges::join_view | 将多个范围的元素合并为单个视图。 |
| ranges::ref_view | 引用其他范围的元素。 |
| ranges::reverse_view | 按逆序处理视图。 |
| ranges::split_view | 基于分隔符将视图拆分为多个子范围。 |
| ranges::take_view | 仅获取前 N 个元素并丢弃其余元素。 |
| ranges::take_while_view | 只要谓词函数返回 true，仅从开头获取元素。 |
| ranges::transform_view | 对视图中的所有元素应用转换函数。 |
| ranges::keys_view | 获取类键值对视图的键的视图。 |
| ranges::values_view | 获取类键值对视图的值的视图。 |

### 3.6.1 自定义范围适配器

我们通常致力于减少重复。假设我们有在多个地方使用某个转换的代码。例如，假设我们有一个存储在 `std::vector` 中的价格列表。我们希望为它们提供各种过滤器。其中一个是过滤所有小于 10.00 的价格。

```cpp
const std::vector<double> prices(3.95, 6.0, 95.4, 10.95, 12.90, 5.50);
auto subView =
    prices |
    std::views::filter([](auto e) { return e < 10.00; }) |
    std::views::transform(
        [suffix](auto i) { return std::to_string(i) + suffix; });
```

但这并不是我们对价格值进行过滤的唯一地方。然而，我们始终需要重复货币符号。也许我们需要处理不同的货币并因此更改符号，但逻辑是相同的。在第 119 页的清单 3.19 中，很难看出那里的 `transform` 添加了后缀。

使用 `addCurrency`，我们有一个承载信息的名称。这非常有价值。该函数接受一个带有货币符号的 `std::string`。你可能需要更精巧的格式化，因为对于某些货币，符号位于数字之前。让我们忽略这一点，讨论如何实现 `addCurrency`。清单 3.21 显示了一个实现。

```cpp
1 // A function returning a callable
2 auto addCurrency(const std::string& suffix)
3 {
4 // Make sure you capture by copy!
5 return std::views::transform(
6 [suffix](auto i) { return std::to_string(i) + suffix; });
7 }
```

我们正在查看一个接受一个参数（货币符号）的函数。在这个函数 `addCurrency` 内部，在 ⑤ 中，有之前见过的 `std::views::transform` 的实际范围适配器。`addCurrency` 与之前做同样的工作，只是货币符号现在是 lambda 的捕获。请务必在此按值捕获，因为此 lambda 由 `addCurrency` 返回。就这样。我们刚刚创建了一个自定义范围适配器，封装了对 `std::views::transform` 的调用，它使用额外参数向转换后的范围元素添加数据。当然，如果我们的应用程序需要多次过滤小于 10.00 的值，我们也可以对 `filter` 做同样的事情。

## 3.7 新的 ranges 命名空间

所有 ranges 部分都在 std 内的新命名空间中组织。它们的组织方式如下：

```
namespace std {
namespace ranges { /* ... */ // improved algorithms and views
namespace views { /* ... */
} // namespace views
} // namespace ranges

namespace views = ranges::views; // shortcut for the adaptors
} // namespace std
```

主命名空间是 `ranges`。在那里，我们找到所有新的 ranges 元素以及与范围兼容的算法。在这个命名空间中，还有另一个名为 `views` 的命名空间。所有范围适配器都位于此处。第三个命名空间 `std::views` 是访问范围适配器的快捷方式。这意味着 `std::ranges::views` 和 `std::views` 包含相同的元素，只是拼写略有不同。

例如，`std::ranges::take_view` 变为 `std::views::take`。在一个已经名为 `view` 的命名空间中，给 `take` 加上 `view` 后缀有点多余。因此，命名模式是在 `std::ranges` 中的适配器上去掉 `_view`。

> ### 为什么要为 ranges 引入新命名空间？
>
> 当你看到 ranges，尤其是现在每次都必须输入的新命名空间时，常常会产生“为什么要一个新命名空间”这样的问题。答案是，使用 ranges 时，某些算法的行为和保证有所不同。如今，C++ 保持向后兼容，我们不想破坏现有代码。即使这里的破坏意味着代码仍然可以编译，但运行时行为或结果会发生变化。你可能会问，为什么不提供额外的重载？关于这一点，请参见第 124 页的 §3.10，简而言之，范围算法是函数对象，而算法是函数。如果这还不够，在某些情况下，参数被删除了，即使没有函数对象，重载也变得困难。这实际上是错误的根源。

![](img/bbaff37bce544830ce49dff9e08d5e59_123_0.png)

图 3.2：迭代器类别及其关系。

**表 3.2：范围概念。**

| 概念 | 描述 |
| :--- | :--- |
| ranges::range | 确保类型提供 begin 迭代器和 end 哨兵以构成范围。 |
| ranges::borrowed_range | 一种范围类型，其迭代器从其表达式中获得，可以安全返回而不会有悬空危险。 |
| ranges::sized_range | 提供常数时间大小函数的范围。 |
| ranges::view | 是视图的范围，具有常数时间复制/移动/赋值。 |
| ranges::input_range | 满足 input_iterator 的范围。 |
| ranges::output_range | 满足 output_iterator 的范围。 |
| ranges::forward_range | 满足 forward_iterator 的范围。 |
| ranges::bidirectional_range | 满足 bidirectional_iterator 的范围。 |
| ranges::random_access_range | 满足 random_access_iterator 的范围。 |
| ranges::contiguous_range | 满足 contiguous_iterator 的范围。 |
| ranges::common_range | begin 和 end 具有相同类型的范围（参见第 114 页的 §3.3.1）。 |
| ranges::viewable_range | 这样的范围可以安全转换为视图。 |

## 3.8 范围概念

Ranges 是 Concepts 的首个用途（参见第 17 页的第 1 章）。第 123 页的表 3.2 提供了我们拥有的各种范围概念的概述，此外还包括我们之前在第 63 页的表 1.3 中看到的内容。

## 3.9 视图

视图是我们使用 STL 算法方式的一种根本性变化。它们提供按需计算。它们生成自己的元素（iota）或从其他地方引用它们。

## 3.10 创建自定义范围

让我们花点时间揭开 ranges 的帷幕。在本节中，我们将探讨如何创建自定义视图，包括其相应的范围适配器。为了简单起见，我们将（重新）实现 take_view，它也存在于 STL 中。

目标是以下代码可以编译并给出正确结果，就像使用 std::views::take 时一样：

```cpp
const std::vector<int> n{2, 3, 5, 6, 7, 8, 9};
auto v = n | rv::filter(is_even) | views::custom_take(2);
std::ranges::copy(v,
    std::ostream_iterator<int>(std::cout, " "));
```

### 3.10.1 实现视图

第一步是实现范围的实际视图。在这个视图中，我们需要存储范围以及该视图应从范围中处理的元素数量。在实现过程中，我们应用 C++20 中可用的范围概念。





第128页的清单3.28展示了一个实现，我们将在下面逐步讲解。

```cpp
template<std::ranges::view R>  // A Using ranges::view concept
class custom_take_view
: public std::ranges::view_interface<custom_take_view<R>> {
  // B Necessary data members
  R base_;
  std::ranges::range_difference_t<R> count_{};

public:
  // C Default constructible
  custom_take_view() = default;

  // D Constructor for range and count
  constexpr custom_take_view(
      R base,
      std::ranges::range_difference_t<R> count)
  : base_{std::move(base)}
  , count_{count}
  {}

  // E view_interface members
  constexpr R base() const& { return base_; }
  constexpr R base() && { return std::move(base_); }

  // F Actual begin and end
  constexpr auto begin() { return std::ranges::begin(base_); }
  constexpr auto end() {
      return std::ranges::next(std::ranges::begin(base_), count_);
  }
}

template<std::ranges::range R>  // G Deduction guide
custom_take_view(R&& base, std::ranges::range_difference_t<R>)
->custom_take_view<std::ranges::views::all_t<R>>;
```

在类模板 custom_take_view 的模板头中，我们直接开始应用概念 1。这个类应该只能与视图类型一起使用。这个概念检查 R 是一个可移动、可默认初始化且为视图的范围。最后一个概念检查 R 是否派生自 view_base。我们的 custom_take_view 在 view_interface 的帮助下派生自 view_base，使用奇异递归模板模式（CRTP）。

在头部之后，我们声明所需的数据成员 2。在 3 中，我们确保 custom_take_view 是可默认构造的。下一个在 4 中的构造函数用于从范围和计数创建我们的视图时。这是第118页 §3.6 中列表的第二项。

view_interface 需要几个成员，它们在 5 中实现。begin 和 end 的实际实现在 6 中展示。这里我们使用范围的 begin 版本。在 end 中你可以看到实际实现，这是这里唯一不只是设置默认值的部分。使用 std::ranges::next，我们获取 begin 之后偏移 count 的下一个迭代器元素。有了这个，我们就已经有了 custom_take_view 的工作实现。

请注意，这是一个简化版本。STL 必须处理不同的范围类型，这取决于 R 是 simple_view 还是 sized_range。我们在此省略此内容。

还需要 6 中的类模板参数推导（CTAD）推导指南。没有这个推导指南，我们无法仅通过传递一个范围和一个计数来创建 custom_take_view。

我们现在有了 custom_take_view 的基础。让我们使我们的视图很好地适配所有其他范围，并添加缺失的范围适配器。

### 3.10.2 custom_take_view 的范围适配器

custom_take_view 接下来需要的是一个范围适配器。让我们添加这个。你在下面看到的代码在实际中应该包装在像 details 这样的专用命名空间中。我们在此省略此内容。

```cpp
template <std::integral T>  // Only integrals
struct custom_take_range_adaptor_closure {
    T count_;               // Store the count
    constexpr custom_take_range_adaptor_closure(T count)
    : count_(count)
    {
    }
// Allow it to be called with a range
template<std::ranges::viewable_range R>
constexpr auto operator()(R&& r) const
{
    return custom_take_view(std::forward<R>(r), count_);
}
};
```

我们首先创建一个范围适配器闭包类型 ①。当前实现有点冗长，闭包类型可以是一个 lambda，但我认为现在看到各个单独的部分更容易。

与 custom_take_view 类似，custom_take_range_adaptor_closure 存储计数，并在调用运算符中返回一个 custom_take_view，其中范围和内部存储的计数被传递给构造函数 ②。有了这个，我们已经有了实际范围适配器所需的一些粘合代码，如你在清单 3.26 中所见。

```cpp
struct custom_take_range_adaptor {
    template<typename... Args>
    constexpr auto operator()(Args&&... args)
    {
        if constexpr(sizeof...(Args) == 1) {
            return custom_take_range_adaptor_closure(args...);
        } else {
            return custom_take_view(std::forward<Args>(args)...);
        }
    }
};
```

范围适配器不存储任何数据。适配器的目的是在被调用时创建一个 custom_take_view。这个类型只带有一个调用运算符，它是一个可变模板。这次我使用了简化。使用可变模板，custom_take_range_adaptor 只需要一个调用运算符。在内部，custom_take_range_adaptor 使用 constexpr if 在单参数和双参数情况之间切换。如果只提供一个参数，那就是计数。因此返回一个闭包类型对象。带有两个参数的调用传递一个范围和计数，允许我们直接创建一个 custom_take_view。

到目前为止，一切顺利。这是所需的范围适配器。

### 3.10.3 为 custom_take_view 添加管道语法

我看到你也希望为 custom_take_view 拥有漂亮的管道语法。好吧，我们如何构建它？当然，使用 operator|。

```cpp
template <std::ranges::viewable_range R, typename T>
constexpr auto
operator|(R&& r, const custom_take_range_adaptor_closure<T>& a)
{
    return a(std::forward<R>(r));
}
```

再次，该函数由概念保护，要求一个 viewable_range。该运算符将范围作为第一个参数，custom_take_range_adaptor_closure 类型作为第二个参数。在内部，闭包类型以范围作为参数被调用。这实际上返回一个 custom_take_view。

有了这个，我们的 custom_take_view 支持管道语法。很简单，对吧？

为了保持一致性，剩下要做的是创建我们自己的命名空间 views，并在这个命名空间中放置一个名为 custom_take 的缩写 custom_take_range_adaptor 对象。

```cpp
namespace views {
inline details::custom_take_range_adaptor custom_take;
}
```

完美！现在我们的 custom_take_view 的行为与 std::views::take 完全一样。好吧，除了实现是简化的，省略了一些特殊情况。

### 3.10.4 更通用的管道语法实现

如果你发现自己更频繁地实现自定义视图，你可能会寻找方法来减少为每个视图编写的代码量。

你可以做的一件事是泛化 `operator|` 的实现。我们已经广泛使用了范围概念。这有助于我们提供一个通用的 `operator|` 实现，如你在清单 3.29 中所见。

```cpp
template< std::ranges::viewable_range R,
          std::invocable<R&>>
constexpr auto operator|(R&& r, const Adaptor& a)
{
    return a(std::forward<R>(r));
}
```

我们知道第一个参数必须是一个范围。我们甚至让编译器推断第二个模板类型，然后我们用它来实例化 `custom_take_range_adaptor_closure`。在这里不使用这个显式类型，我们可以使用 `std::invocable` 概念来确保第二个模板参数是一个可调用对象。这样，我们不需要显式命名类型，同时仍然保留要求。

这不算多，但它节省了你为每种类型实现 `operator|` 的工作。

- 减少重复：使用 `std::ranges::sort(v);` 而不是 `std::sort(v.begin(), v.end());`
- 使用 `std::ranges::begin` 而不是 `std::begin` 时，我们始终获得约束检查，即使此调用最终归结为用户提供的 begin。
- 范围防止我们传递临时对象，当它们最终会成为悬空引用时。
- 请注意，使用范围时，将临时对象传递给算法成为可能。看起来方便的事情未必是好事。
- 如果你从自定义范围适配器返回一个 lambda，请务必按值捕获。

# 第 4 章

# 模块：更优的包含方式

模块是 C++ 中备受期待的功能之一。在某些平台上，我们可以使用预编译头，但它们从未被标准化。C++20 通过标准化什么是模块，最终改变了这一状况。在本章中，我希望让你对模块的工作原理有个良好的了解，并还会向你展示如何在旧系统中引入模块。在开始之前，我想先解释一下没有模块的世界，这自然引出了为什么你想要使用模块。

## 4.1 关于模块需求的背景

根据我的经验，在讨论模块时经常提出的一点是编译速度提升。虽然这可能是事实，但还有其他使模块受欢迎的方面。

### 4.1.1 包含地狱

让我们先考虑以下头文件 <StrCat.h>，完全没有模块：



#ifndef STRCAT_H
#define STRCAT_H

#include <string>
#include <type_traits>

namespace details {
inline std::string ConvertToBoolString(bool b)
{
    return b ? std::string("true") : std::string("false");
}
} // namespace details

template<class T>
inline decltype(auto) Normalize(const T& arg)
{
    // Handle bools first, we like their string representation.
    if constexpr(std::is_same_v<std::remove_cvref_t<T>, bool>) {
        return details::ConvertToBoolString(arg);
    } else if constexpr(std::is_integral_v<T>) {
        return std::to_string(arg);
    } else {
        return (arg);
    }
}
#endif /* STRCAT_H */

此外，假设还有另一个头文件 <String> 包含 <StrCat.h>。

该示例至少会引发两个问题。我们通常会有包含依赖项，例如 <string> 或 <type_traits>。然后，使用 <String> 时，<StrCat.h> 的所有头文件都会被再次包含。观察 STL，它通常需要包含 <stdint> 等头文件才能获取 std::size_t 和其他基本类型。例如，std::vector 需要 std::size_t 以及 std::string。

这些重复包含引发的问题是它们会损害编译时间。每次包含头文件时，该头文件都必须在编译器的包含路径列表中查找。然后，文件必须从文件系统读取。接下来，开始解析。尽管我们使用包含保护（include-guards）来防止重复符号和其他问题，但编译器仍需完全解析该头文件，即使有包含保护。如果头文件存储在网络位置，访问时间可能会进一步增加编译时间。反复这样做会进一步损害编译时间。因此，为了获得更好的编译时间，首先要避免的，当然是加快这部分。

### 4.1.2 我喜欢保留秘密

还有更多。请看 Normalize。这里我们看到一个经常出现的典型案例。其意图是提供一个在内部执行某些操作的函数。在此例中，Normalize 做了两件内部的事情。首先，Normalize 使用类型萃取（type-traits）来查询类型的一些属性；其次，ConvertToBoolString 位于 details 命名空间中。由于 Normalize 是一个模板，我们无法将这部分私有内容移至实现文件。对于非模板函数，我们可以这样做，并且我们常常正因如此而这样做，即为了隐藏实现细节。

遗憾的是，使用给定代码时，我们别无选择，只能用 <type_traits> 头文件污染头文件 <string> 以及所有其他头文件（包括 <StrCat.h>）。对于 <string>，情况略有不同，因为这里的目的是将所有内容转换为字符串。但我们可以提出一个问题：<StrCat.h> 是否应该负责为包含它的文件提供 <string>，还是 <String.h> 是更好的选择。

这使我们不仅面临之前提到的潜在性能损失，还面临一个设计问题。隐藏细节及其所有内容是不可能的。这会导致编译器需要解析更多代码，从而再次损害编译时间。

让我们看看模块能为我们做什么。我们开始探讨不同类型的模块以及创建它们的语法。

## 4.2 创建模块

总的来说，我认为创建模块很简单。你只需要学习两个新关键字，其中一个是上下文相关关键字：

- `module` 声明一个模块或说明文件是模块的一部分。这是上下文相关的。
- `import` 一个模块或头文件单元。

第三个关键字你已经知道：`export`。正如其名称所暗示的那样，`export` 允许我们控制从模块导出哪些符号。

创建模块时，我们可以先稍微“作弊”一下，通过创建所谓的头文件单元（header unit）来获得快速、廉价的解决方案。头文件单元是通过 `import` 导入的旧式头文件。它与 `#include` 的区别在于，`import` 语句开头没有井号字符，并且以分号结尾。编译器可以自动将头文件转换为模块，并将其内容作为模块编译。这让你立即获得模块的速度，以及其他好处，例如隐藏宏定义。

另一个、好得多的选择是创建一个命名模块。这种命名模块就是我们所说的模块。命名模块使用新语法并使用模块的所有功能。请将头文件单元视为过渡工具。

### 4.2.1 头文件单元

头文件可以转换为头文件单元，但这不会拥有模块的所有好处。例如，使用头文件单元时，我们无法控制导出哪些符号。对头文件单元的一个非常简单的看法是，它们就是预编译头文件。

回到第 132 页清单 4.1 中的示例，要将 <StrCat.h> 变成头文件单元，我们使用 `import` 而不是 `#include`：

```
import "StrCat.h";
```

![](img/bbaff37bce544830ce49dff9e08d5e59_134_0.png)

引号或尖括号的表示法与包含文件相同。第一种语法在本地文件夹中查找，而第二种语法期望文件位于编译器的系统包含路径中。

开始使用头文件单元时，有趣的部分是构建系统。正如我所说，它们基本上是预编译头文件。这意味着我们需要一个步骤来预编译这样的头文件，其次，结果需要存储在已知位置。我在此处跳过详细信息，因为它们在很大程度上取决于你的编译器和工具链。此外，在撰写本文时，一些主要编译器尚未完全支持模块。

### 4.2.2 命名模块

处理模块并获得模块全部功能的更好方法是创建一个命名模块。

让我们看看模块的骨架，或者更准确地说，模块接口。

```cpp
module;  ① Starts the module, only required, if we have legacy
includes / Global module fragment, legacy #includes go here

[export] module AwesomeModule;  ② Export if it is an
interface / Module Purview, imports go here

import x;  ③ Import something only visible in the module
export import y;  ④ Import something and export it

export
{
  ⑤ Export everything in here
}

export void Fun();  ⑥ Export individual symbol
void Bun();  ⑦ This symbol stays in the module
```

命名模块在 ① 处以全局模块片段开始。这部分是可选的。当我们需要包含旧式头文件时，需要全局模块片段。

接下来，④ 启动名为 AwesomeModule 的命名模块的模块接口。没有 export，我们处理的是模块实现。这是一个可选步骤。与以前的头文件一样，我们可以决定拆分接口和实现，这可能更多是代码组织问题。在启动命名模块后，所谓的 Purview 开始。我们在此处所做的一切默认都是私有的。所有需要在模块外可见的符号都需要在前面加上 export。

### 模块有新的后缀名吗？

一旦你开始编写模块，可能会问自己命名模块的正确文件扩展名是什么？

人们希望为模块接口文件设置专用的文件扩展名。原因之一是能够快速知道项目是否包含模块，或者编写快速搜索命令以仅在模块接口文件中查找符号。

两大编译器 Clang 和 MSVC 支持不同的模块接口文件扩展名

- Clang: .cppm or .cxxm
- MSVC: .ixx

GCC 似乎可以在没有扩展名提示的情况下检测文件是否为模块接口。

然而，对于可选的模块实现文件，没有编译器提供新的后缀。原因是这些文件或多或少就像常规 C++ 文件，因此你可以为这些文件使用常用的文件扩展名。

我们可以在 ⑤ 中看到，可以创建一个完整的导出作用域。替代方案是在符号前加上 export，如 ② 所示。没有该 export 且在导出作用域之外，符号仅在模块内可见，如 ⑦ 所示。

命名模块与头文件单元之间有一个非常关键的区别：后者保留宏，而模块不保留。

### 模块名称中的点号

与你可能了解的其他语言不同，在其他语言中名称中的点号暗示某种包结构，但 C++ 模块名称中的点号纯粹是出于美观考虑。它们对编译器的结果没有任何影响，只影响我们人类的可读性。

太好了！有了这些新知识，我们可以将第 132 页的清单 4.1 打磨成一个闪闪发光的命名模块，并获得模块的所有好处。





## 4.3 将模块应用于现有代码库

在我们介绍完模块的基础知识后，现在是时候看看它们在代码中如何工作，以及如何将它们应用到现有代码库中了。

### 4.3.1 别再纠结命名空间细节

作为第一个示例，我想考虑一下我们在之前第 132 页的清单 4.1 中见过的 Normalize 函数。该代码最初来自 C++ Insights。这里再次给出代码，以方便参考。

```cpp
namespace details {
    inline std::string ConvertToBoolString(bool b)
    {
        return b ? std::string("true") : std::string("false");
    }
} // namespace details

template<class T>
inline decltype(auto) Normalize(const T& arg)
{
    // Handle bool's first, we like their string representation.
    if constexpr(std::is_same_v<std::remove_cref_t<T>, bool>) {
        return details::ConvertToBoolString(arg);
    } else if constexpr(std::is_integral_v<T>) {
        return std::to_string(arg);
    } else {
        return (arg);
    }
}
```

还有更多可用的转换函数，在 Normalize 中，你可以看到当类型 T 为 bool 或其他类型时，函数会做不同的事情。今天我们先关注 bool 的情况。

要将 bool 转换为 std::string，我有一个名为 ConvertToBoolString 的函数。如果你查看 ConvertToBoolString 的函数定义，或者更确切地说，这个定义所在的位置，你会发现我把 ConvertToBoolString 放在了一个名为 details 的命名空间中。其他人有不同的名称。有时我把那个命名空间称为 helper。我曾经见过 hands_off。它们都旨在传达相同的意图，即：这是内部实现的一部分，请不要在这里使用这些符号。是的，有时我确实有东西要隐藏。

然而，这种方法非常脆弱。首先，没人知道 details 是什么意思。是在整个项目中？仅在这个头文件中？你想告诉我，这是只有我知道的实现细节，但我可以随处使用这个命名空间中的符号吗？

对于我们人类来说，有更多的解读方式。对于编译器来说，这个命名空间仅仅意味着我们需要写 details:: 才能访问 ConvertToBoolString。仅此而已。每次包含这个头文件时，代码都会被处理，如果需要，也会被编译。当然，只要有人能在函数名前输入 details::，就可以使用 ConvertToBoolString，就编译器而言。

再看一遍代码，我们可以说，在没有更好选择的情况下，我们惨败了。我们无法让编译器检查并遵守我们为那个命名空间选择的名称所代表的含义。

但那是过去的事了。让我们看看模块如何改善一切。

### 4.3.2 现在我可以向你隐藏我的秘密了……

借助 C++20 的模块，我们可以以更好、更强健的方式塑造 API 设计。请看下面的 C++20 版本。

```cpp
export module strcat;  Declare and export a module strcat

import <type_traits>;
import <string>;

The namespace is gone
std::string ConvertToBoolString(bool b)
{
    return b ? std::string{"true"} : std::string{"false"};
}
}
    Note that I say export here
export template<class T>
inline decltype(auto) Normalize(const T& arg)
{
    // Handle bools first, we like their string representation.
    if constexpr(std::is_same_v<std::decay_t<T>, bool>) {
        return ConvertToBoolString(arg);  Again, namespace is gone
    } else if constexpr(std::is_integral_v<T>) {
        return std::to_string(arg);
    } else {
        return (arg);
    }
}
```

首先，我在 1 中声明该文件是一个名为 strcat 的具名模块。接下来，就像在头文件中一样，我为这个模块导入所需的头文件，<type_traits> 和 <string>。这里我使用头单元以获得最佳性能。

然后在 2 中，我们又看到了 ConvertToBoolString。实现保持不变，只是该函数不再位于专用命名空间中。为什么？仅仅因为命名空间不再必要了。如前所述，这个命名空间的名称并没有帮助。其意图是将该命名空间中的元素标记为私有。借助模块，对于不声明 export 的符号，我们就能获得这种含义，编译器会自动理解并免费遵守。不需要在这里为命名空间想出一个名字，这让我们有精力去处理真正重要的名称。就整洁代码而言，我认为这种方法也更好。我们成功将代码简化到了本质。

继续看 3，我们看到 Normalize，它和 ConvertToBoolString 一样，保持不变，只是函数声明以 export 开头。通过此，我们告诉编译器和我们的开发同行，Normalize 是该模块导出的函数，供导入模块或文件使用。所有未标记 export 的内容在模块外均不可用。

### 4.3.3 你能获得什么

借助新的将函数标记为私有（或未导出）的能力，如果我们是库供应商，我们就有更好的方法为客户保证稳定的应用程序二进制接口（ABI）。为什么？因为我们现在可以明确命名应导出的符号，并隐藏其他符号。这样，我们就不再暴露以后可能想要更改的内部实现。例如，假设有一天我能够将 ConvertToBoolString 设为 constexpr。这不是我的库客户应该看到的东西。另一方面，我可能决定移除 inline。在旧世界中，这会有 ABI 中断的风险，因为编译器有权内联此函数，但不是必须的。添加或移除 inline 可能导致 ABI 中断。对于导出函数，情况仍然如此，但对于私有函数则不再如此。

能够表达私有符号和公共符号之间的区别，我认为这是模块迄今为止最有价值的部分。第一次，我们有机制来声明希望导出哪些符号——从而让我们有选择拥有模块私有符号来在内部塑造代码，没有任何顾虑，因为其他人不再被允许调用内部部分。在某种意义上，模块给予我们的控制权，类似于我们长期以来对类所拥有的控制权。

我们刚才看到的内容也适用于与模块无关的其他模式。例如，指向实现的指针（PIMPL）惯用法常用于加快编译时间。借助模块，我们可以编写正常代码，而无需 PIMPL 要求的间接层。

### 4.3.4 模块中的模板

它一直都在那里，但让我指出，在 Normalize 中，我们始终在看一个函数模板。这回答了我们是否可以在模块中拥有模板的问题。是的，可以。因为模块被编译成类似于抽象语法树（AST）的东西，定义被保留，允许我们从编译后的模块中实例化模板。

### 4.3.5 别再纠结 DEBUG

还记得我告诉过你，只有头单元保留宏，而具名模块不保留吗？这是一件好事！是的，仍然有需要它们的地方。但让我们检查一下，我们可以使用模块将一个 define 移得更远的情况。

考虑以下情况。我们有一些代码，应该仅在二进制文件以调试模式编译时执行。

```
#ifdef DEBUG
std::cout << "Debugging is enabled\n";
#endif
```

承认这很简单。但是代码库中到处都是 define，会使代码分析和使用变得更加困难。假设有人不小心删除了分号。你发现这个错误的速度取决于你是否总是以调试模式编译，还是仅在需要时编译。在后一种情况下，可能要过几个星期才会注意到有错误，然后追踪错误来源会困难得多。虽然删除分号很少见，但函数 API 的变化是在这里遇到麻烦的更常见来源。

一种更好的方法，目前与模块无关，是切换到 constexpr if（参见第 41 页的 Std-Box 1.3）：

```
if constexpr(DEBUG) { std::cout << "Debugging is enabled\n"; }
```

这样，即使在发布模式下，有问题的代码也会被编译，但会被丢弃。这段代码片段可以进一步改进，将 define 移得更远：

```
if constexpr(IsDebugEnabled()) {
std::cout << "Debugging is enabled\n";
}
```

我们将 define 隐藏在 constexpr 之后，或者，如果你想查看第 301 页的第 12 章，甚至是一个 constexpr 函数：

```
constexpr bool IsDebugEnabled()
{
return DEBUG;
}
```

我们确保 IsDebugEnabled 返回一个 bool，从而使代码在此处类型安全。虽然这已经是一个非常好的方法，但它与模块无关，对吗？嗯，长期以来困扰我的一件事是，DEBUG



在二进制文件中仍然可访问。每个人仍然可以使用旧方案，编写如第一个或第二个示例中的代码。我想做的是向所有人隐藏 DEBUG，并使该符号仅通过 IsDebugEnabled 可访问。此时，我们正在讨论模块。

让我们将整个 IsDebugEnabled 函数移动到一个名为 config 的新创建模块中。我们预计随着时间的推移，会有更多这样的项目。为此，我们以 export module 开头，后跟模块名称 config。剩下要做的就是给 IsDebugEnabled 加上 export 前缀，瞧，你就得到了一个完美隐藏的 DEBUG 宏定义。

```
export module config;

export constexpr bool IsDebugEnabled()
{
    return DEBUG;
}
```

现在我们只需要将 DEBUG 宏传递给 config 模块的编译。世界上其他部分不需要该宏。现在每个人都必须使用 IsDebugEnabled。

### 4.3.6 类成员函数的内联定义

让我向你介绍模块带来的另一个细微变化。请看清单 4.11。

```
struct CppIsGreat {
CppIsGreat();
};
```

在那里，我们看到一个名为 CppIsGreat 的类，它有一个定义在类外的构造函数。通常这样做的原因是，内联成员函数被隐式声明为内联。然而，如果一个成员函数有很多行代码，我们不希望这段代码被内联。实现这一点的唯一方法是进行类外定义。有时你可以看到实现直接位于类定义下方。

由于模块的工作方式不同，它们只被解析和编译一次，无论被包含多少次，因此在那里不需要这种系统。事实上，模块的系统是不同的。

在模块中定义的类的成员函数*不*被隐式声明为内联。我们有自由即使实现较大的成员函数为内联，并且如果希望该函数为内联，必须显式指定。

### 4.3.7 存在一些限制

虽然我很高兴模块允许我隐藏更多宏，但这也有其缺点。

有时，我真的很遗憾不得不写下这些行，但宏可能很有帮助。一个流行的例子是来自 <cassert> 的 assert，它由标准定义如下：

```
#ifdef NDEBUG
### #define assert(condition) ((void)0)
#else
### #define assert(condition) /*+implementation defined+*/
#endif
```

现在，如果我们将 <cassert> 作为头单元导入，宏会被保留。那里没有问题。然而，在仅模块的世界中，通过使用命名模块，默认的 assert 会丢失。看起来即使在未来，我们也会以老式方式保留一些头文件。

### 要点笔记

- 你可以使用 `import` 导入命名模块或头单元。
- 在命名模块中，符号必须使用 `export` 导出，如果它们应该在命名模块外可见。
- 使用模块的简单入门是使用头单元。
- 头单元确实保留宏，命名模块不保留。
- 命名模块允许我们将实现细节保持在模块内部私有。

# 第 5 章

# std::format：

# 现代且类型安全的文本格式化

文本格式化通常是编程中必不可少的一部分。一个示例用例是文本用户界面（UI）的本地化，其中本地化意味着将单词从一种语言翻译成另一种语言，并更改小数分隔符等符号。我们经常在格式参数中有重复，例如多个相同货币的货币值。其他用例是格式化日志或调试消息。

在本章中，让我们假设我们正在从事金融相关的工作，因此需要格式化股票指数信息。首先，让我们看看 C++20 之前我们有哪些选项。

## 5.1 C++20 之前格式化字符串

C++20 之前的字符串格式化意味着要么使用 iostreams，要么使用 snprintf，要么使用库，后者并不真正符合 C++ 风格。两者都有各自的优缺点，我们将在本节中看到。假设我们即将创建一个花哨的股票市场横幅，显示不同的股票指数值及其变化，就像所有新闻频道所显示的那样。

我们将使用三个不同的指数：DAX、道琼斯和标准普尔 500。输出包含当前股票指数点数、相对于昨天的点数变化以及百分比变化。每个指数都打印在专用行上，所有列都完美对齐。这是所需输出的示例：

| DAX | 13108.50 | 55.55 | 0.43% |
| --- | --- | --- | --- |
| Dow | 29298.06 | 209.83 | 0.72% |
| S&P 500 | 3561.50 | 24.49 | 0.69% |

在开始格式化之前，我们需要格式化的数据。因此我们创建一个 StockIndex 类来存储

- 指数名称，
- 上一个点数，
- 当前点数。

每当我们通过 setPoints 设置当前点数时，方法会自动更新上一个点数。除此之外，StockIndex 有一些访问函数：

- setPoints 如前所述，更新点数；
- points 返回当前点数；
- pointsDiff 返回上一个点数和当前点数之间的差值（以点数计）；
- pointsPercent 返回上一个点数和当前点数之间的差值（以百分比计）。

一个可能的实现如下所示。

```
class StockIndex {
std::string mName{};
double mLastPoints{};
double mPoints{};

public:

StockIndex(std::string name)
    : mName(name)
{
}

const std::string& name() const { return mName; }

void setPoints(double points)
{
    mLastPoints = mPoints;
    mPoints     = points;
}

double points() const { return mPoints; }

double pointsDiff() const { return mPoints - mLastPoints; }

double pointsPercent() const
{
    if(0.0 == mLastPoints) { return 0.0; }
    return (mPoints - mLastPoints) / mLastPoints * 100.0;
}
};
```

有了这个类，我们就可以创建一些股票指数并用我们稍后要格式化的值填充它们。为了创建股票指数，我们实现一个名为 GetIndices 的方法。这使我们能够使用相同的股票指数配合不同的格式化方法。

```
std::vector<StockIndex> GetIndices()
{
    StockIndex dax{"DAX"};
    dax.setPoints(13'052.95);
    dax.setPoints(13'108.50);

    StockIndex dow{"Dow"};
    dow.setPoints(29'088.17);
    dow.setPoints(29'290.00);

    StockIndex sp("S&P 500");
    sp.setPoints(3'537.01);
    sp.setPoints(3'561.50);

    return {dax, dow, sp};
}
```

太好了，现在一切就绪，我们可以开始格式化数据了。由于这是一本 C++ 书，让我们从 C++ 的方式开始，使用 iostreams。

## 5.1 C++14：数字分隔符

数字分隔符 ' 是在 C++14 中引入的。它允许我们让数字对人类来说更易读。数字分隔符不影响编译器如何看待或处理数字。我们也可以自由地放置分隔符的位置。

```
auto x = 2'000'000;
auto y = 2'00'00'00;
```

### 5.1.1 使用 iostreams 格式化股票指数

小菜一碟，对吧？所有数据都在那里。我们只需要将其传递给 std::cout。很好，简单，正如字符串格式化应该有的那样。代码如下：

```
for(const auto& index : GetIndices()) {
 std::cout << index.name() << " " << index.points() << " "
 << index.pointsDiff() << " "
 << index.pointsPercent() << " %" << '\n';
}
```

但是等等，如果我们在终端中执行程序（a.out），输出看起来会怎样？并不完全如预期：

```
$ ./a.out
DAX 13108.5 55.55 0.425574%
Dow 29298.00 209.83 0.721557%
S&P 500 3561.5 24.49 0.692393%
```

结果有多糟糕？嗯，这取决于情况。你发现与所需格式有多少不同之处？

首先，名称没有对齐。S&P 500 比 DAX 或 Dow 长。其次，Dow 的点数没有任何小数位。所有其他点数只显示一位，但期望两位，百分比差异除外。如果你愿意，我们可以说百分比差异有足够的小数位来覆盖缺失的位数。它们每个都带有六位小数。遗憾的是，比期望多了四位。首先，每列的对齐也被打乱了。但我们都是经验丰富的 iostream 用户，对吧？老实说，我更倾向于 printf 阵营，并且不得不不断查阅 iostreams 的所有特性。以下是一个按期望格式化的版本：

```
for(const auto& index : GetIndices()) {
    std::cout << std::fixed;
    // We need <iomanip> for this
    std::cout << std::setprecision(2);
    std::cout << std::setw(10) << std::left << index.name()
        << " " << std::setw(8) << std::right
        << index.points() << " " << std::setw(6)
        << index.pointsDiff() << " "
        << index.pointsPercent() << "%\n";
}
```

如你所见，我们必须设置 std::fixed，然后为后续所有内容将 setprecision 设置为 2。后者需要一个额外的头文件，如 A 所示。然后，为了格式化名称，我们需要 std::setw 和 std::left。等等，std::setw 是做什么的？当然是设置所需的宽度。你问，为什么是 std::setw 而不是 std::setwidth？嗯，因为标准如此规定，并且我们多年来一直使用 std::setw。为了对齐数字，我们使用 std::right，从而得到所需的输出。好吧，承认，我们需要知道一些关于格式化的知识才能做到这一点。





函数命名是否最佳始终有争议。但你觉得这种格式可读吗？你或你的同事能否快速看出那条 iostream 语句的输出是什么？当然，不是指实际数字，只是大致会打印什么。至少我做不到。对我来说，看清我们在这里格式化什么以及结果应该是什么样子非常困难。至于有趣的函数命名选择，暂且不提。

哦，是的，我们中的专家都知道我们刚刚干扰了 `std::cout`。所有后续对 `std::cout` 的调用也将只使用两位小数。这可能不是他们想要的。此刻，我不想深入探讨如何先备份再恢复 `std::cout` 配置的细节。姑且说，需要一些额外工作，而忽略备份和恢复细节可能会给你带来有趣的麻烦。如果你并不总是写入 `std::cout`，而是有时写入不同的 iostream，情况会更有趣。这可能会暂时掩盖备份/恢复的需求，并使由于缺乏备份/恢复而导致的调试和错误更加复杂。

还有更多。如果我们想在项目中多次进行这种格式化打印怎么办？当然，我们可以创建一个命名函数，让所有人都使用它。但在这里 iostream 要好得多。我们可以为 operator<< 提供自己的重载。这样，我们就可以将 StockIndex 对象传递给 `std::cout`，而 operator<< 负责统一格式。这样一来，用户不必记住格式化函数，我认为这是一件好事。实现与之前非常相似，只不过这次，基于范围的 for 循环体被移到了 operator<< 中。由于该操作符要写入的流被作为参数传递给 operator<<，我们需要将 `std::cout` 改为输出流参数的名称，下面代码中是 `os`。以下是这样的实现：

```cpp
std::ostream& operator<<(std::ostream& os,
const StockIndex& index)
{
os << std::fixed;
os << std::setprecision(2);

os << std::setw(10) << std::left << index.name() << " "
<< std::setw(8) << std::right << index.points() << " "
<< std::setw(6) << index.pointsDiff() << " "
<< index.pointsPercent() << " %" << '\n';
return os;
}

void WithOstreamOperator()
{
    for(const auto& index : GetIndices()) { std::cout << index; }
}
```

### 本地化格式化

现在，如果我们再加把劲呢。假设我们想要依赖区域设置的小数点分隔符？我们想要德国表示法。在德语中，小数分隔符是逗号而不是句号。为了实现这一点，我们需要像下面代码中的 4.8 那样设置相关 iostream 的区域设置：

```cpp
for(const auto& index : GetIndices()) {
    std::cout << std::fixed;
    std::cout << std::setprecision(2);
    Apply the desired locale
    std::cout.imbue(std::locale("de_DE.UTF-8"));
    std::cout << std::setw(10) << std::left << index.name()
    << " " << std::setw(8) << std::right
    << index.points() << " " << std::setw(6)
    << index.pointsDiff() << " "
    << index.pointsPercent() << " %" << '\n';
}
```

如果我们更改区域设置，这意味着更改整个流的区域设置。如果有必要，我们需要备份和恢复区域设置。进一步的设计选择是是否在 operator<< 中封装区域设置更改，还是留给用户在调用 operator<< 之前更改流的区域设置。

### 使用 iostreams 进行格式化 - 总结

总结 iostreams 体验：这种格式化方法中的一些部分需要敏锐的眼睛以及关于调用哪些函数的知识。拥有 operator<< 也有利于统一格式化。然而，一旦涉及本地化，事情就会变得稍微复杂一些。

我们没有直接讨论过，但经常看到的一件事是，iostream 带来一个巨大的好处。Iostreams 是类型安全的。我们不能意外地将字符串打印为 int。这是我们不需要提供格式字符串的情况。然而，格式字符串能让我们更好地了解输出的样子。这直接引导我们走向 printf。

### 5.1.2 使用 printf 格式化股票指数

我们继续使用打印股票指数的示例。所需输出将与之前相同。以下是使用 printf 的实现：

```cpp
for(const auto& index : GetIndices()) {
    printf("%-10s %8.2f %6.2f %4.2f%%\n",
           index.name().c_str(),
           index.points(),
           index.pointsDiff(),
           index.pointsPercent());
}
```

主要区别在于我们有一个所谓的格式字符串，它是 printf 的第一个参数，后面跟着我们想要打印的值。我个人觉得那个格式字符串比之前的 iostream 版本好读得多。所有格式都在一个地方。虽然实际值未知，但我们可以看到第一个参数是左对齐且宽度为 10。然后是三个浮点数，每个都有两位小数和不同的宽度。是的，要看清这一点，我们需要知道 s 或 f 代表什么。哦，我们还必须转义百分号，因为这个字符用于发出格式参数信号。这就是结尾处两个百分号的原因。写两个，得到一个。我们可以得出结论，与 iostreams 相比，需要关于格式参数的不同知识。

但 printf 还带来另一个优势，即原子性。printf 是一个可变参数函数，并在单次调用中获取所有参数。这样，我们可以更容易地以原子方式写入它们，而不会有 iostream 中那种交错输出的风险。printf 的可移植操作系统接口（POSIX）版本规定该操作必须是线程安全的。使用 iostreams 时，这不可能，因为我们面对的是多次调用 operator<<。不幸的是，printf 是一个古老的 C 函数，使用 varargs 来管理可变参数。那里的格式字符串和格式参数用于将参数强制转换为格式参数中编码的类型。无法进行检查来确定参数是否与格式参数匹配。缺乏类型安全性或检查使得意外将字符串打印为 int 变得非常容易。

### 使用 printf 进行格式化 - 总结

回顾一下，iostream 有类型安全的优势，而 printf 提供可读的格式字符串并且只需一次函数调用。让我们疯狂一点，说我们可以结合这两种方法！多么狡猾！但 Victor Zverovich 正是这么做的。他是 fmtlib 的作者，也是 C++ 标准中 `std::format` 的幕后推手。

## 5.2 使用 std::format 格式化字符串

事实上，C++20 以 std::format 的形式为我们带来了 iostream 和 printf 的结合。正如名称所暗示的，std::format 是一个纯格式化设施。与使用 varargs 不同，std::format 是一个可变参数模板。与 printf 类似，std::format 将格式字符串作为第一个参数。这是一个 `std::string_view`（Std-Box 3.1，第 117 页），以获得最佳性能。格式字符串有点像 printf，但请自行查看。在清单 5.10 中，你可以看到使用 std::format 打印股票指数。

```cpp
for(const auto& index : GetIndices()) {
    std::cout << std::format(
        "{:10} {:>8.2f} {:>6.2f} {:.2f}\n",
        index.name(),
```

![](img/bbaff37bce544830ce49dff9e08d5e59_153_0.png)

```
index.points(),
index.pointsDiff(),
index.pointsPercent();
}
```

如本示例所示，std::format 使用花括号来指定格式参数。因为 std::format 是一个可变参数模板，所以每个参数的类型都被保留。这使得在最简单的情况下，我们只需写一个左花括号和右花括号。库会推断类型并为该类型应用默认格式化。默认值列在表 5.1（第 156 页）中。自动类型推断和格式化是我们从 iostream 所知的优势。在我们的例子中，我们需要指定字符串的宽度，我们通过花括号内的 :10 来实现。我们仍然省略类型，让库来推断它。

对于后续参数，我们需要指定类型，因为我们需要在指定宽度的同时指定小数位数。我们还可以在那里看到，对齐是通过 > 控制的。std::format 还为我们提供哪些其他选项？

### 5.2.1 std::format 格式说明符

我们已经确定，std::format 使用花括号来指定格式参数。在这些花括号中，我们可以指定期望的类型及其格式。上一个代码示例（清单 5.10，第 153 页）中已经展示了几个示例。如果在显式命名类型时对系统撒谎，我们会得到一个 format_error 异常。我们还可以进一步控制对齐、填充、填充字符，以及格式化是否使用当前系统区域设置。图 5.1（第 155 页）详细概述了选项及其顺序。我们将在以下部分介绍这些选项。

默认情况下，std::format 自带 17 个不同的格式说明符，让我们对所需输出有完全控制。我们现在有一个选项可以打印整数的二进制表示。浮点数允许各种不同的输出格式，例如科学计数法或定点表示法。包括可用前缀在内的完整列表在表 5.1（第 156 页）中提供。





![](img/bbaff37bce544830ce49dff9e08d5e59_155_0.png)

图 5.1: std::format 的标准格式说明符。

### 5.2.2 转义

使用格式字符串时，我们会遇到这样一种情况：希望格式字符串中包含一个作为格式说明符标记的字符。例如，使用 printf 时，需要通过将 % 翻倍来对其进行转义。这当然是像 iostream 这样没有格式字符串的系统的一个优势。由于 std::format 使用花括号来标记格式说明符，因此只要我们希望在格式字符串中包含这样的字符，就需要对其进行转义。这种做法与 printf 类似，即将起始和结束标记简单地复制一份。

```
std::format("Having the }} in a {}.", "string");
```

### 5.2.3 本地化

默认情况下，std::format 的所有格式化都与区域设置无关。这意味着更改系统的区域设置不会改变浮点数的数字分隔符。千位分隔符也是如此。

如果希望某个参数以本地化格式打印，需要在类型之前向格式说明符添加 L。这样，系统当前的区域设置将用于格式化该参数。如果只需要针对某一次格式化更改区域设置，并且该区域设置是特定的，可以使用 std::format 的一个重载，该重载将 std::locale 作为第一个参数。

下面是一个简短的程序，演示了将本地化应用于 double π 和整数 1024 的不同方式。

```
const double pi = 3.14;
const int i = 1'024;
```

```
// A Create a German locale
const auto locDE = std::locale("de_DE.UTF-8"s);
// B Create a US locale
const auto locUS = std::locale("en_US.UTF-8"s);

std::cout << "double with format(loc, ...)\n";
std::cout << std::format(locUS, " in US: {:L}\n", pi);
std::cout << std::format(locDE, " in DE: {:L}\n", pi);

std::cout << "\nint with format(loc, ...)\n";
std::cout << std::format(locUS, "1'024 in US: {:L}\n", 1);
std::cout << std::format(locDE, "1'024 in DE: {:L}\n", 1);

// C Simulate a different system locale
std::locale::global(locUS);
std::cout
<< "\nint with format(...) after setting global loc\n";
std::cout << std::format("1'024 in US: {:L}\n", 1);
```

在 [A] 和 [B] 中，我们创建了两个区域设置，一个用于德语，一个用于英语（美国）。然后将这两个区域设置与 std::format 和 :L 一起用于格式化 π 和整数。之后，在 [C] 中模拟了不同的系统区域设置，并再次打印整数。这次使用的是不带专用区域设置的 std::format。该程序的输出如下：

```
$ ./a.out
double with format(loc, ...)
in US: 3.14
in DE: 3,14

int with format(loc, ...)
1'024 in US: 1,024
1'024 in DE: 1024

int with format(...) after setting global loc
1'024 in US: 1,024
```

总结一下，没有 L 时，std::format 的输出与区域设置无关。仅使用 L 时，std::format 使用系统区域设置。要创建特定的本地化格式，可以使用 std::locale 设置一个区域设置，并将该区域设置作为第一个参数传递给 std::format。

表 5.1: 支持的 std::format 说明符

| 类型 | 前缀 | 含义 | 可选 |
| :--- | :--- | :--- | :--- |
| b | 0b | 二进制表示 | |
| B | 0B | 二进制表示 | |
| c | | 单个字符 | ✓ |
| d | | 整数或字符 | ✓ |
| o | 0 | 八进制表示 | |
| x | 0x | 十六进制表示 | |
| X | 0X | 与 x 相同，但使用大写字母 | |
| s | | 将字符串复制到输出，或对 bool 输出 true/false | ✓ |
| a | 0x | 将浮点数打印为十六进制表示 | |
| A | 0X | 与 a 相同，但使用大写字母 | |
| e | | 以科学格式打印浮点数，默认精度为 6 | |
| E | | 与 e 相同，只是指数用 E 表示 | |
| f | | 固定格式的浮点数，精度为 6 | |
| F | | 与 f 相同，只是指数用 E 表示 | |
| g | | 浮点数的标准格式，精度为 6 | ✓ |
| G | | 与 g 相同，只是指数用 E 表示 | |
| p | 0x | 指针地址的十六进制表示 | ✓ |

### 5.2.4 格式化浮点数

std::format 对浮点数的默认格式化很有趣。其理念是保留提供的值，但仅显示所需部分。这是什么意思？例如，如果你有一个小数点后带有尾随零的浮点数，这些零会被删除。但是，如果小数点后只有一位，则会保留后面的零。下面是一些说明我观点的代码：

```
const double pi = 3.1400;
const double num = 2.0;

std::string s = std::format("pi {}, num {}", pi, num);
```

下面是完整的输出：

```
$ ./a.out
pi 3.14, num 2.0
```

如我们所见，数字的输出则为 3.14 和 2.0。这正是我们提供的内容，分隔符后没有添加额外的零。

## 5.3 格式化自定义类型

让我们进一步探索 std::format 的强大功能。std::format 的示例缺乏可重用性。对于 iostream，我们可以为我们的类型提供 operator<< 的重载。printf 确实允许在 GNU libc 中注册自定义转换函数，但这有些笨拙。std::format 在那里为我们提供了什么？

好消息是，std::format 为自定义格式化程序提供了定义良好的 API，类似于 iostream。由于 std::format 没有流运算符，因此有一个结构模板 std::formatter<T>，我们需要为我们的类型对其进行特化。此类型提供了我们必须实现的两个方法：

- constexpr auto parse(format_parse_context& ctx)
- auto format(const T& t, format_context& ctx)

### 5.3.1 编写自定义格式化程序

第一个是 parse，它允许我们解析格式说明符。目前，我们假设不想在那里做任何特殊的事情。

第二个方法 format 执行数据的实际格式化。作为第一次尝试，我们只需将现有的 std::format 行移动到此方法中。在 format 中，我们使用 std::format_to 将数据格式化到现有的 format_context ctx 中。在代码中，我们有如下内容：

```
template<>
struct std::formatter<StockIndex> {
    constexpr auto parse(format_parse_context& ctx)
    {
        return ctx.begin();
    }

    auto format(const StockIndex& index, format_context& ctx)
    {
        return std::format_to(ctx.out(),
            "{{:10}} {:8.2f} {:>6.2f} {:.2f}%",
            index.name(),
            index.points(),
            index.pointsDiff(),
            index.pointsPercent());
    }
};
```

现在我们要做的就是将空花括号和一个 StockIndex 对象传递给 std::format。就像之前的 iostream 一样，我们现在有了一种可重用且一致的方式来格式化我们的股票指数数据：

```
for(const auto& index : GetIndices()) {
    std::cout << std::format("{}\n", index);
}
```

现在，你是否好奇我们是否能比 iostream 做得更好？作为一位细心的读者，你已经注意到了我迄今未详细介绍的 parse 方法。

### 5.3.2 解析自定义格式说明符

parse 方法为我们提供了对所需输出的精细控制。在这个练习中，假设我们想要的不仅仅是打印股票指数中的所有信息。我们希望有以下选项：

- 与之前一样打印所有信息，使用空花括号。
- 与之前一样打印所有信息，但在点数和百分比差值前加上加号，使用 p 作为格式说明符。
- 打印指数名称和当前点数，使用 s 作为格式说明符。

通过解析 parse 中作为 format_parse_context 提供的格式说明符，我们可以根据此信息更改 std::format 的行为。

```
template<>
struct std::formatter<StockIndex> {
    enum class IndexFormat { Normal, Short, WithPlus };
    IndexFormat indexFormat{IndexFormat::Normal};
    constexpr auto parse(format_parse_context& ctx)
    {
        auto it = ctx.begin();
        auto end = ctx.end();
        if((it != end) && (*it == 's')) {
            indexFormat = IndexFormat::Short;
            ++it;
        }
```





```cpp
} else if((it == end) && (*it == 'p')) {
    indexFormat = IndexFormat::WithPlus;
    ++it;
}
// Check if reached the end of the range
if(it == end && *it == '}') {
    throw format_error("invalid format");
}
// Return an iterator past the end of the parsed range
return it;
}

auto format(const StockIndex& index, format_context& ctx)
{
    if(IndexFormat::Short == indexFormat) {
        return std::format_to(ctx.out(),
            "{:10} {:>8.2f}",
            index.name(),
            index.points());
    } else {
        const std::string fmt =
            (IndexFormat::WithPlus == indexFormat)
            ? "{:10} {:>8.2f} {:+7.2f} {:+.2f}%"
            : "{:10} {:>8.2f} {:>6.2f} {:.2f}%";

        return std::format_to(ctx.out(),
            fmt,
            index.name(),
            index.points(),
            index.pointsDiff(),
            index.pointsPercent());
    }
}
};
```

由于最后一种情况 s 在参数数量上有所不同，我们需要在那里专门调用 `std::format_to`，如 if 分支所示。然后，在 else 分支中，我们处理空花括号和 p。这两种格式仅在加号的存在与否上有所不同。正是因为加号，p 格式需要 7 个字符而不是 6 个字符。我们通过引用一个保存格式字符串的变量 `fmt` 来保持代码简洁。`fmt` 包含默认格式或带加号的格式。

```cpp
for(const auto& index : GetIndices()) {
    std::cout << std::format("{}\n", index);
}

for(const auto& index : GetIndices()) {
    std::cout << std::format("{:s}\n", index);
}

for(const auto& index : GetIndices()) {
    std::cout << std::format("{:p}\n", index);
}
```

在我看来，这比通过不祥的函数篡改 iostream 要好得多，如果不重置配置，可能会损坏流。

重新添加 L 选项以获取当前系统区域设置来格式化浮点数也是可能的：

```cpp
template<>
struct std::formatter<StockIndex> {
    enum class IndexFormat { Normal, Short, WithPlus };
    IndexFormat indexFormat{IndexFormat::Normal};
    // A new member to track whether the formatting is localized
    bool localized = false;

    constexpr auto parse(format_parse_context& ctx)
    {
        auto it = ctx.begin();

        // Helper to search for a character
        auto isChar = [&](char c) {
            if((it != ctx.end()) && (*it == c)) {
                ++it;
                return true;
            }
            return false;
        };

        // Localized formatting
        if(isChar('L')) { localized = true; }

        if(isChar('s')) {
            indexFormat = IndexFormat::Short;
        } else if(isChar('p')) {
            indexFormat = IndexFormat::WithPlus;
        }

        if(it != ctx.end() && *it != '}') {
            throw format_error("invalid format");
        }

        return it;
    }
}

auto format(const StockIndex& index, format_context& ctx)
// Add localized
const auto locFloat = localized ? "L" : "";
const auto plus = (IndexFormat::WithPlus == indexFormat) ? "+" : "";

if(IndexFormat::Short == indexFormat) {
    const auto fmt =
        std::format("{:10} {:>{8}.2{f}}", locFloat);
    return std::format_to(
        ctx.out(), fmt, index.name(), index.points());
} else {
    const auto fmt =
        std::format("{:10} {:>{8}.0{f}} {:>{1}7.2{0}f} "
                    "{:({1}.2{0}f)}%",
                    locFloat,
                    plus);
    return std::format_to(ctx.out(),
        fmt,
        index.name(),
        index.points(),
        index.pointsDiff(),
        index.pointsPercent());
}
};
```

编写自定义格式化程序仍然很简单，只是这次代码多了一些。由于这种方法是生成不同的格式字符串，并为所有不同的组合简单地调用 `std::format_to`，我们需要覆盖所有这些情况。

现在我们可以使用 L 来调用自定义格式化程序以进行本地相关格式化，或使用 p 在数字前加上加号，而 s 控制格式是否简短。

```cpp
for(const auto& index : GetIndices()) {
    std::cout << std::format("{:Ls}\n", index);
}

for(const auto& index : GetIndices()) {
    std::cout << std::format("{:Lp}\n", index);
}
```

## 5.4 引用格式参数

作为 `std::format` 的下一个元素，假设我们有一些需要格式化的股票。每只股票都有一个名称、当前价格和相对于上次报告的价格差额。所有价格均为欧元。与之前一样，我们希望每行显示一只股票。输出应如下所示：

| Apple | €119.26 | €+23.40 |
| Alphabet | €1777.02 | €-18.21 |
| Facebook | €276.95 | €+5.32 |
| Tesla | €408.50 | €-31.50 |

这些也是我们将使用的数据。我们只需稍微修改之前的版本，最终得到如下结果：

```cpp
for(const auto& share : GetShares()) {
    std::cout << std::format("{:10} {:>8.2f} {:>+8.2f}\n",
                               share.name(),
                               share.price(),
                               share.priceDelta());
}
```

我知道这项任务很简单。然而，过去有一件事经常困扰着我，即欧元符号的重复。幸运的是，`std::format` 也处理了这个问题。你注意到我从未告诉过你格式说明符为什么以冒号开头吗？冒号前面可以是什么？答案是参数索引。我们不再受限于按照格式字符串列出的相同顺序提供参数。我们可以混合使用，更重要的是，可以重复使用它们！看看这如何改变我们之前的实现：

```cpp
for(const auto& share : GetShares()) {
    std::cout << std::format(
        "{0}{1:10} {0}{2:>8.2f} {0}{3:>+8.2f}\n",
        "€",
        share.name(),
        share.price(),
        share.priceDelta());
}
```

我们可以看到，我将索引为 0 的参数（即欧元符号）重复用于价格和价格差额。我还将欧元符号作为第一个参数，并为其他格式说明符添加了匹配的索引。

现在，一旦我们为某个格式说明符使用参数索引，就需要为所有格式说明符提供参数索引。我认为这很合理。我们正在告诉库按非顺序方式执行操作。只对完整顺序负责是公平的。

## 5.5 使用自定义缓冲区

对于 iostream 和 printf，一种选择是将格式化字符串写入现有缓冲区。有一些特殊类型，如 `std::stringstream` 或 `snprintf`，可以完成这些格式化选项的工作。

### 5.5.1 格式化到动态大小缓冲区

使用 `std::format`，有一个 `std::format_to`，它允许我们直接将字符串格式化到动态缓冲区，例如 `std::vector`：

```cpp
std::vector<char> buffer{};
std::format_to(std::back_inserter(buffer),
               "{}, {}",
               "Hello",
               "World");
for(const auto& c : buffer) { std::cout << c; }
std::cout << '\n';
```

使用 `std::vector` 等动态缓冲区的这种方法的缺点是，我们会为每个字符获得一次新分配。由于 `std::vector` 的设计，现有数据必须被复制，旧内存被释放。像这样格式化大字符串时，性能损失会显现出来。但是有 `std::formatted_size` 来解救。该函数返回结果字符串将占用的字符数。当然，在检查期间不需要分配。之前的示例现在变成了：

```cpp
const std::string fmt{"{}, {}"}; // A The format string

// Lookahead the resulting size in bytes
const auto size = std::formatted_size(fmt, "Hello", "World"); // B Preallocate the required memory

std::vector<char> buffer(size); // C Preallocate the required memory
std::format_to(buffer.begin(), fmt, "Hello", "World");
```

我们首先将格式字符串存储到专用变量 `fmt` 中，如 1 所示。然后我们将 `fmt` 与参数一起用于调用 `std::formatted_size`，如 2 所示。结果用于让 `std::vector` 预分配所需的元素，如 3 所示。之后，我们在 `buffer` 中得到了相同的结果，但分配和复制次数少得多。

有一个注意事项；我们只传递 `buffer.begin()`。`std::format` 无法检查缓冲区大小是否被超出。还有一个 `std::format_to_n`，我们将在下一节讨论。

但让我们暂时关注 `std::format_to`。我们可以将格式化字符串写入空缓冲区，或者将字符串追加写入像 `std::vector` 这样的现有动态增长缓冲区。为此，我们使用另一个库设施，`std::back_inserter`：

```cpp
std::vector<char> buffer{'H', 'e', 'l', 'l', 'o', ' ', 'W', 'o', 'r', 'l', 'd'};
std::format_to(std::back_inserter(buffer), " {}", "World");
```

现在的区别是，`std::back_inserter` 在容器上调用 `push_back`，如果需要会在容器中造成一次分配。

### 5.5.2 格式化到固定大小缓冲区

前一个示例有其价值，但如果我们想避免所有内存分配怎么办？在这种情况下，我们可以使用例如 `std::array`，这次与 `std::format_to_n` 一起使用。





```cpp
std::array<char, 10> buffer;
std::format_to_n(buffer.data(),
    buffer.size() - 1,
    "{}",
    "Hello",
    "World");
std::cout << buffer.data() << '\n';
```

使用 `std::format_to_n` 的方法不仅能让我们获得在边界内的安全格式化，还能确保没有内存分配。`std::format_to_n` 也是将字符串格式化到预分配的 `std::vector` 中的安全方式，只需传递 `begin()` 作为迭代器。

在 C++20 中，`std::formatted_size` 不是 `constexpr`。例如，如果 `std::format_size` 在 C++23 中变成 `constexpr`，那么我们也可以在编译时确定用作缓冲区的 `std::array` 的大小。当然，前提是所有参数在编译时也都可用。

## 5.6 编写我们自己的日志函数

假设对于我们的金融系统，我们需要记录一些系统状态以供调试。我们首先创建每个日志记录器都需要的东西，即日志级别。我们使用类枚举来定义它们。得益于 `std::format` 的能力，我们可以提供自己的格式化程序，以一种一致且简便的方式格式化枚举 `LogLevel`。

```cpp
enum LogLevel { Info, Warning, Error };
template<>
struct std::formatter<LogLevel> : std::formatter<const char*> {
    inline static const char* LEVEL_NAMES[] = {"Info",
    "Warning",
    "Error"};

    auto format(LogLevel c, std::format_context& ctx)
    {
        return std::formatter<const char*>::format(LEVEL_NAMES[c],
                                             ctx);
    };
};
```

这次我们的 `std::formatter` 比之前的示例更简单。原因是我们可以从 `std::formatter<const char*>` 派生。这个预定义的格式化程序已经带有 parse 方法，只要我们不需要自定义格式说明符，就可以使用现有的内容。

我们的日志函数应该命名为 `Log`，第一个参数传递日志级别，接着是格式字符串和格式参数。第一个版本可以如下代码所示。

```cpp
void log(LogLevel level,
         std::string_view fmt,
         const auto&... args)
{
    std::clog << std::format("{}: ", level)
              << std::format(fmt, args...) << '\n';
}
```

这是一个可工作的版本，易于创建，并且得益于 `std::formatter`，枚举也会作为字符串打印。然而，仍有优化空间。`Log` 当前的编写方式可能会导致更大的二进制文件。对于 `args` 的每种组合，编译器都会创建一个新的 `Log` 函数及其 `std::format` 对应项。这使得编译器更难进行内联。好消息是 `std::format` 提供了工具，通过 `std::make_format_args` 帮助我们摆脱这种困境。

### 5.6.1 转发参数包时优先使用 make_format_args

每当我们有一个要转发给 `std::format` 的参数包时，可以做两件事来改善二进制文件大小。首先，我们使用 `std::make_format_args` 创建一个类型擦除包装器。其次，将 `std::make_format_args` 的结果传递给 `std::vformat` 或其替代方案之一（例如 `std::vformat_to`）。`std::vformat` 版本期望在格式字符串之后有一个 `std::format_args` 作为参数。这是我们使用 `std::make_format_args` 创建的参数的类型擦除版本。因此，`std::vformat` 不是可变模板，也不依赖于参数组合。代码如下：

```cpp
void vlog(LogLevel level,
    std::string_view fmt,
    std::format_args& args)
{
    std::clog << std::format("{}: ", level)
        << std::vformat(fmt, args) << '\n';
}

constexpr void
log(LogLevel level, std::string_view fmt, const auto&... args)
{
    vlog(level, fmt, std::make_format_args(args...));
}
```

有了这个补充，我们帮助编译器为我们获得最佳的二进制文件大小。现在，使用我们的 Log 函数与使用 std::format 类似：

```cpp
void Use()
{
    const std::string share("Amazon");
    const double price(3'117.02);

    log(LogLevel::Info,
        "Share price {} very high: {}",
        share,
        price);

    errno = 4;
    log(LogLevel::Error, "Unknown stock, errno: {}", errno);
}
```

还有一件事可以考虑优化，即格式字符串。

### 5.6.2 在编译时创建格式说明符

在这种情况下，问题是我们是否真的需要格式说明符？我们到处都要输入空花括号，只是为了让 std::format 为该类型应用默认格式化程序。那一个可以这样使用的日志函数怎么样：

```cpp
void Use()
{
    const std::string share("Amazon");
    const double price{3'117.02};

    log(LogLevel::Info, "Share price", share, "very high.", price);
    errno = 4;
    log(LogLevel::Error, "Unknown stock, errno.", errno);
}
```

我们只需按希望写入的顺序传递参数，并省略花括号。要创建这个 Log 函数需要什么，可行吗？答案是肯定的。可行。但是，std::format 需要两个花括号；无法避免。这就留给我们创建所需数量花括号的任务。我们知道需要的花括号数量。它们等于 sizeof...(Args)，即参数包中的元素数量。另一个好消息是，这个值在编译时已知。因此，我们可以编写一个 constexpr 函数，在编译时为我们生成格式字符串。让我们将花括号生成函数命名为 makeBraces。实现如下：

```cpp
template<size_t Args>
constexpr auto makeBraces()
{
    // Define a string with empty braces and a space
    constexpr std::array<char, 4> c{'{', '}'};
    // Calculate the size of c without the string-terminator
    constexpr auto brace_size = c.size() - 1;
    // Reserve 2 characters for newline and string-terminator
    constexpr auto offset{2u};

    std::array<char, Args * brace_size + offset> braces{};

    constexpr auto bracesLength = (braces.size() - offset);

    auto i{0u};
    std::for_each_n(
        braces.begin(), bracesLength, [&](auto& element) {
            element = c[i % brace_size];
            ++i;
        });

    braces[bracesLength] = '\n'; // Add the newline

    return braces;
}
```

请注意，makeBraces 接受一个单一的 NTTP Args，表示参数总数。这样，makeBraces 就独立于参数组合。这为我们节省了编译时间。参数计数可以在调用点轻松通过 sizeof...(Args) 获取。太棒了！

Log 的实现需要稍作更改。我们需要调用 makeBraces：

```cpp
void vlog(LogLevel level,
          std::string_view fmt,
          std::format_args& args)
{
    std::clog << std::format("{}: ", level)
              << std::vformat(fmt, args);
}

constexpr void log(LogLevel level, const auto&... args)
{
    // Make the format string
    constexpr auto braces = makeBraces<sizeof...(args)>();

    vlog(level,
        std::string_view(braces.data()),
        std::make_format_args(args...));
}
```

这使我们可以依赖类型的默认格式化程序。对于日志函数，尤其是调试日志，这是一件好事。变量可以快速记录，而无需承担生成格式字符串的负担。然而，可能有些情况下特殊格式更好。你目前对 std::format 的看法如何？我们还能做更多吗？

### 5.6.3 格式化时间

到目前为止我们做得很好，但没有时间戳的日志消息会是什么样子呢？根据你目前看到的内容，使用 std::format 添加时间戳有多难？答案是，小菜一碟。下面是添加时间戳的代码。

```cpp
void vlog(std::string_view fmt, std::format_args&& args)
{
    const std::time_t t = GetTime();
    std::clog << std::format("[{:%Y-%m-%d %H:%M:%S}] ",
                            *std::localtime(&t))
        << std::vformat(fmt, args);
}
```

是的，我们可以使用 chrono 类型并向这些类型提供格式说明符，以便使用 std::format 格式化输出。

```
$ ./a.out
[2020-11-18-19:09:07] Info Share price Amazon very high: 3117.02
[2020-11-18-19:09:07] Error Unknown stock, errno 4
```




那里使用的日期/时间格式说明符与其他语言中的兼容。我假设你们中的一些人发现整个 `std::format` 语法很熟悉。原因是该语法大部分借鉴自 Python，但 C# 也有等效的字符串格式化方式。

## Cliff notes

- `std::format` 为我们提供了带有格式字符串清晰度的类型安全格式化。我们可以使用 iostream 输出结果。
- 格式化参数可以重复使用。
- 借助 `std::format_to_n`，我们可以将字符串格式化到现有缓冲区中，无需额外内存分配。
- 仅在配合 `std::back_inserter` 使用 `std::format_to_n` 以防止缓冲区溢出。
- 可通过特化 `std::formatter<T>` 将自定义类型注册到 `std::format`。
- 我们可以拥有一组丰富的自定义说明符。

# 第 6 章

# 三向比较：简化你的比较

前几章展示了 C++20 带来的一些巨大改进。在本章中，我将介绍新的飞船运算符，它在定义比较时帮助我们编写更少代码。编写比较变得更加容易，并且默认更加正确。

“飞船”这个名称来源于该运算符的外观：<=>。该运算符看起来像某个著名太空电影系列中的星际战斗机。该运算符并非全新事物；其他语言中也有类似运算符。对于 C++，它有助于遵循编写更少代码并让编译器完成工作的原则。

C++ 是一种允许开发者编写更少代码的语言。例如，我们无需在每个方法前或每个成员访问时编写 this。构造函数和析构函数的调用会根据某些规则在后台自动发生。借助 C++11 的 = default，我们可以请求编译器为特殊成员函数提供默认实现，即使在通常情况下编译器不会这样做。无需编写特殊成员函数（即使只是简单的默认构造函数），是我认为非常有价值的一点。

至少有一个阴暗角落，编译器未能同样帮助我们。过去，每当有一个类需要比较运算符时，我们都必须提供实现。当然，如果存在某种特殊业务逻辑，那么这样做是合理的，编译器无法知晓。然而，考虑一个基本情况：你需要提供一个执行特殊操作的 operator==。出于一致性考虑，你通常也会提供 operator !=。但其实现是什么呢？嗯，在我记得的所有情况下，实现都是这个：

```
bool operator==(const T& t) { return !(*this == t); }
```

这难道不有点令人遗憾吗？这不是什么特殊代码。它绝对平凡，但仍需编写、审查和维护。让我们看看 C++20 如何处理这个角落。

## 6.1 编写带有相等比较的类

让我们先假设我们要编写某种医疗应用程序。每当你进入医院，就会由一个唯一的医疗记录号（MRN）来识别你。在你住院期间，这个号码都会用于识别你，因为你的全名可能不是唯一的。即使是我的名字在德语中也不常见，我的兄弟也是如此。我们专注于 MRN 类的实现。此时，我们不关心所有访问函数，只关心一个带有保存实际值的数据成员的类。它应当支持默认构造，并支持通过 uint64_t 构造，uint64_t 是存储 MRN 值的内部类型。实现 MedicalRecordNumber 类可以如下所示：

```
class MedicalRecordNumber {
public:
	MedicalRecordNumber() = default;
	explicit MedicalRecordNumber(uint64_t mrn)
		: mMRN(mrn)
	{}

private:
	uint64_t mMRN;
};
```

当然，我们希望两个 MRN 可以相互比较。它们要么相等（意味着是同一患者），要么不相等（如果两个号码属于不同患者）。不同 MRN 之间不应有顺序，因为它们是以未知顺序生成的，以防止恶意行为。目前为止定义的类对象无法与任何东西进行比较。下面这段测试两个对象是否代表同一人的平凡代码无法编译：

```
1 MedicalRecordNumber mrn0{};
2 MedicalRecordNumber mrn1{3};
3 const bool sameMRN = mrn0 == mrn1;
```

编译器不知道如何比较 MedicalRecordNumber 与 MedicalRecordNumber。在类内添加成员函数 operator== 可使前面的示例正常工作。

```
1 bool operator==(const MedicalRecordNumber& other) const
2 {
3    return other.mMRN == mMRN;
4 }
```

这样一来，之前的比较就可以工作了。但为了让不等于（!=）也能工作，我们还需要为其提供一个运算符：

```
1 bool operator!=(const MedicalRecordNumber& other) const
2 {
3    return !(other == *this);
4 }
```

## 6.1 比较不同类型

目前为止我们所做的（添加并实现 operator==）仍然很简单。现在，假设 MRN 还应能与普通的 uint64_t 进行比较。这要求我们再编写一对相等运算符。然而，这还不是全部。让我们思考一下可能存在哪些比较组合。我们希望将 MRN 对象与普通类型 uint64_t 进行比较。反过来呢？当然，那也应该可以工作。这是一致的行为。用代码来说，下面的内容应该可以编译：

```cpp
const bool sameMRNA = mrn0 == 3ul;
const bool sameMRNB = 3ul == mrn0;
```

这意味着我们需要向类中添加 4 个额外函数（2 个用于 ==，2 个用于 !=），总共 6 个专门用于相等比较的方法。2 个用于 ==，2 个用于 !=。我们最终得到如下内容：

```
A The initial member functions
bool operator==(const MedicalRecordNumber& other) const
{
    return mMRN == other.mMRN;
}

bool operator!=(const MedicalRecordNumber& other) const
{
    return !(*this == other);
}

B The additional overloads for uint64_t
friend bool operator==(const MedicalRecordNumber& rec,
                 const uint64_t&      num)
{
    return rec.mMRN == num;
}

friend bool operator!=(const MedicalRecordNumber& rec,
                 const uint64_t&      num)
{
    return !(rec == num);
}

C The additional overloads with swapped arguments for uint64_t
friend bool operator==(const uint64_t&      num,
                 const MedicalRecordNumber& rec)
{
    return (rec == num);
}

31 friend bool operator!=(const uint64_t& num,
32 const MedicalRecordNumber& rec)
33 {
34 return !(rec == num);
35 }
```

除了最初的两个方法 ①，我们还需要定义为友元函数的两个额外重载，加上两个参数互换的额外重载 ②。样板代码大幅增加了。

![](img/bbaff37bce544830ce49dff9e08d5e59_179_0.png)

### 6.1.2 借助运算符反转、重写和 =default 减少手写代码

你喜欢编写这样的代码吗？此时，我们有 6 个比较函数，其中 4 个是简单的重定向。C++20 允许我们在此处也应用 `=default`（这是 C++11 引入的），请求编译器填空。这使代码变得短得多：

```
1 bool operator==(const MedicalRecordNumber& other) const =
2 default;
3 bool operator==(const uint64_t& other) const
4 {
5 return other == mMRN;
6 }
```

这是我认为绝对值得的减少。但等等，我作弊了吗？operator!= 不见了，所以我显然作弊了，我们本应需要四个函数，那也不是什么大幅减少。此外，友元技巧也没了，显然这段代码不应该像之前那样工作。好消息是，我没有作弊，代码的工作方式与之前完全一样。在 C++20 中，我们只需要第 179 页的清单 6.5 中提供的两个函数，就够了。原因是编译器具有两项新能力：运算符反转和重写，这些将在第 192 页的 §6.6 中详细说明。无需了解更多关于这两项能力的内容，你就可以开始编写精简的相等比较了。

## 6.2 编写带有顺序比较的类（C++20 之前）

在之前的章节中，我们探讨了相等比较，这是其中一部分。有时我们不仅需要检查相等性，还希望对事物进行排序。每当需要对类的唯一对象进行排序时，都涉及 <、>、<=、>= 运算符以及 == 和 != 相等比较，以在排序对象之间建立顺序。

继续以编写医疗应用程序为例，考虑一个表示患者姓名的类。姓名可以相互比较。它们可以相等（或不相等）并按字母顺序排序。在我们的例子中，姓名存储在一个名为 String 的类中，该类是 char 数组的封装，并且应提供顺序比较。它通过指向包含姓名的实际字符串及其长度的指针来完成工作。我们的类称为 String 类，带有一个接受 char 数组的构造函数。长度由一个构造函数模板确定。为了满足患者姓名的要求，这个类应支持相等比较并提供顺序比较，以便对于两个 String 实例，我们可以判断哪个更大，或者它们是否相同。

如你所见，并且可能自己也经历过，为了实现这一点，我们需要实现所有六个比较函数。这里的常见做法是拥有一个执行实际比较的函数，我们将其命名为 Compare。它返回 Ordering，一种具有三个不同值的类型：less（-1）、equal（0）或 greater（1）。这三个值也是飞船运算符的另一个名称的原因，这就是


有时被称为三向比较。事实上，标准将“三向比较”一词用于太空船运算符。

回到 String 类。所有六个比较运算符 ==、!=、<、>、<=、>= 都会调用 Compare，并根据其返回值创建结果。

此时，String 没有 C++20 太空船运算符，但 Compare 给出的结果以及 String 提供所有六个比较的事实，使得 String 的工作方式仿佛拥有了 C++20 和太空船运算符。

这里使用 C++20 之前的代码进行模拟，就像我们多年来不得不做的那样。

```cpp
class String {
public:
    template<size_t N>
    explicit String(const char (&src)[N])
    : mData(src)
    , mLen(N)
    {}

    // Helper functions which are there for completeness.
    const char* begin() const { return mData; }
    const char* end() const { return mData + mLen; }

    // The equality comparisons.
    friend bool operator==(const String& a, const String& b)
    {
        if(a.mLen != b.mLen) {
            return false; // Early exit for performance
        }

        return Ordering::Equal == Compare(a, b);
    }

    friend bool operator!=(const String& a, const String& b)
    {
        return !(a == b);
    }

    // The ordering comparisons.
    friend bool operator<(const String& a, const String& b)
    {
        return Ordering::LessThan == Compare(a, b);
    }

    friend bool operator>(const String& a, const String& b)
    {
        return Ordering::GreaterThan == Compare(a, b);
    }

    friend bool operator<=(const String& a, const String& b)
    {
        return Ordering::GreaterThan != Compare(a, b);
    }

    friend bool operator>=(const String& a, const String& b)
    {
        return Ordering::LessThan != Compare(a, b);
    }

private:
    const char* mData;
    const size_t mLen;

    // The compare function which does the actual comparison.
    static Ordering Compare(const String& a, const String& b);
};
```

String 拥有等价比较（== 和 !=）和顺序比较（<、>、<=、>=）。Compare 方法是私有的。Compare 返回 Ordering，如前所述，可以将其视为一个包含三个值 Equal、LessThan 和 GreaterThan 的干净枚举。

可能最难的部分是 Compare 本身的实现。其余部分只是噪音。

我们暂时忽略实现 Compare，专注于比较运算符，以及为启用此类和任何其他类的比较而需要编写多少代码。

如果 String 也应该可以与 std::string 进行比较怎么办？比较运算符的数量将增加 12 个！

原因是我们需要提供两个运算符对：

- const String& a, const std::string& b
- const std::string& a, const String& b

这会产生大量样板代码。事实上，对于我们希望此类可与之比较的每种类型，运算符数量都会增加 12 个。

假设我们还希望它可以与 C 风格字符串进行比较，那么最终将有 30 个运算符！

它们都只是重定向到 Compare 函数。好吧，std::string 版本会在对象上调用 .c_str。

太空船运算符正是为此而生，用于一致的比较。

## 6.3 在 C++20 中编写带有顺序比较的类

C++ 中的太空船运算符写作 operator<=>，并有一个专用的返回类型，可以表示小于（-1）、等于（0）或大于（1），这或多或少与第 181 页清单 6.6 中 Compare 返回的 Ordering 相同。

该类型定义在头文件 <compare> 中，仅用于等价比较函数 == 和 != 时不需要，但一旦我们需要顺序比较，就需要它。

我们将在第 186 页的 §6.4 中讨论不同的比较类型。

使用 =default，我们可以为太空船运算符请求编译器提供的默认实现，就像我们之前看到的特殊成员函数和等价运算符一样。

就 String 示例而言，这意味着扔掉所有 operator@，用单个 operator<=> 替换它，并像这样包含 compare 头文件：

```cpp
#include <compare>

auto operator<=>(const String& other) const = default;
```

这不是很棒吗？从六个函数减少到一个，我们就完成了。

### 6.3.1 使用 =default 进行成员逐个比较

事实是，我们还没有完成。请求默认的太空船运算符或等价运算符会导致编译器为我们进行成员逐个比较。

我们的 String 类包含一个指针，在成员逐个比较期间，该指针不会进行深度比较。

只是比较两个指针地址。

这是否正确取决于你的应用程序。

例如，在指针背后的数据不相关的场景中，仅指针地址的 =default 可能就足够了。

像 shared_ptr 这样的内存管理类就是一个例子。

当比较两个 shared_ptr 时，只需知道两个指针不同，就知道我们正在查看两个独立的分配。

这两个指针的数据是否相同是另一个问题。

只要需要比较指针所指向的数据，=default 就是错误的解决方案。

在这种情况下，两个指针地址可能不同，但它们背后的数据可能相同。

例如，对于我们的 String 类，两个不同的指针仍然可以指向两个字符串，每个字符串都包含值 "Franziska"，因此会被视为相等。

成员逐个比较按从上到下的声明顺序遍历成员变量。

这与特殊成员函数的行为完全相同。

对于我们的 String 类，这意味着还有更多工作要做。

最终版本如下所示：

```cpp
class String {
public:
    template<size_t N>
    explicit String(const char (&src)[N])
    : mData(src)
    , mLen(N)
    {}

    const char* begin() const { return mData; }
    const char* end() const { return mData + mLen; }

    auto operator<=>(const String& other) const
    {
        return Compare(*this, other);  // A We already had this
    }

    bool operator==(const String& other) const
    {
        if(mLen != other.mLen) { return false; }  // B We already had this
        return Compare(*this, other) == 0;  // C Compare does the work
    }

private:
    const char* mData;
    const size_t mLen;

    static std::weak_ordering  // D
    Compare(const String& a, const String& b);
};
```

在太空船运算符的实现中，我们调用 Compare 函数 A。

与 C++20 之前的实现相同。

因为 String 中有指针 mData，所以除了太空船运算符外，还需要用户提供的 operator==。

默认 operator== 不是一个选项，因为它会执行成员逐个比较。

在 String 中，我们想要比较 mData 的内容，而不仅仅是指针。

operator== 的实现是什么样子的？一个选项是它调用太空船运算符，从而调用 Compare。

这可行。

但是，考虑一下这是否是正确的做法。

该操作本身可行，因为太空船运算符毕竟返回了等价结果。

然而，Compare 背后的实现也必须考虑其他情况，即小于和大于。

这些额外的情况可能会对等价检查造成性能劣化。

为什么？因为如果调用 Compare，一些等价检查的优化就不可能实现。

一个例子是，对于等价检查，如果两个对象的大小不同，我们可以快捷检查。

这就是 D 所做的。

此优化从一开始就存在。

如果一个字符串比另一个短，两个字符串不可能相等。

等价运算符是唯一可以执行此快捷方式并在 a.mLen != b.mLen 时返回 false 的运算符。

在太空船运算符中，在我们的例子中是 Compare，无法执行此快捷方式。

在知道两个字符串长度不同后，要确定 Compare 的结果，问题是哪一个在词典顺序上小于或大于。

始终默认使用 `Compare` 或 `operator<=>` 意味着，即使在 `a.mLen != b.mLen` 为真的情况下，Compare 也会处理两个字符串的部分，直到找到小于或大于的结果。

对于长字符串，你可以测量时间差异。

这就是为什么，在我们的示例中，`operator==` 在快捷检查后调用底层函数 `Compare`。

还有一个区别，即 `Compare` 的返回类型。

它现在返回 `std::weak_ordering`，这是 `<compare>` 头文件中的新标准类型之一。

根据类型，我们喜欢选择不同的类型。

例如，如果数据遵循强顺序，我们可能希望具有该强度。

但让我们先讨论不同的比较类别。

## 6.4 不同的比较类别

`<compare>` 头文件提供的不同比较类别类型建立了一套系统，用于为太空船运算符或你自己的函数选择正确的类型。

标准提供的类型由强度和类别组成。

类型的命名约定遵循 `strength_category` 方案。

### 6.4.1 比较类别

我们首先确定类别。

这里的类别意味着一种类型应该支持哪些比较操作。

我们之前见过这些类别，一个只有等价比较的类 `MRN` 和 `String` 一个带有顺序比较的类。

`MRN` 的初始版本两者都没有，这也是类型的一个有效用例。

为了良好的类型设计，你可以参考以下规则。

这里的问题是，类型应该仅可比较等价，还是也应该提供顺序？

之前我们有一个使用仅等价的 `MRN` 类型。

因为两个 `MRN` 之间没有关系，所以它们完全无序。

我们只能检查两个 `MRN` 对象是否代表同一个人。

然后还有其他情况，比较应该导致值的顺序。

这是



我们之前看到的String的情况。没有比较运算符的类型是另一种选择。此类类型是无序的且不可相等比较。

在弄清楚类应该如何行为后，我们可以决定类需要哪些比较操作。一般来说，每种类型都应该要么只重载

- **相等** 运算符operator==和operator!=；
- **排序** 所有比较运算符；
- **都不** 任何比较运算符。

这样一来，我们就有了比较类别和所需的运算符，它们是否可以默认是另一个问题。

### 6.4.2 比较强度：强或弱

下一个问题是类别强度，是强还是弱。只有在之前决定类提供排序时，这才相关。对于我们的类型，问题是，如果比较两个对象，它们是相等还是等价？例如，之前的String是相等的，因此强度是强。如果String仅以不区分大小写的方式比较存储的名称，强度将是弱，两个字符串相同的结果将不是相等，而是等价。另一个类，例如，可以访问存储的名称并执行区分大小写的比较，这将导致另一个结果。

对于比较强度决策，可以使用以下经验法则。如果在拷贝构造函数中拷贝的所有内容也都是比较的一部分，则使用强。如果只比较拷贝内容的子集，则使用弱。子集也意味着，如果比较以特殊方式进行，例如字符串的不区分大小写比较，那么强度也是弱。类型strong_ordering对应数学中的全序（total ordering）一词。

以strong_ordering为例的现实例子是俄罗斯套娃（Matrjoschka dolls）。它们由木头制成，通常色彩鲜艳。它们呈蛋形且可以嵌套。你要么从一个包含所有其他娃娃的单件开始，要么以此结束。它们完美地相互嵌套。按大小排序它们只有一种顺序。在不损坏娃娃的情况下无法更改此顺序，且一套中永远不会有两个相同大小的娃娃。这代表了强排序。

类型strong_ordering和weak_ordering有三种不同的可能值：greater、equivalent和less。

### 6.4.3 另一种比较强度：部分排序

还有一个第三类别，partial_ordering。它与weak_ordering具有相同的三个值：greater、equivalent和less。但它有一个额外的值，unordered。每当我们有一个无法完全排序的类型时，都应该使用它。一个例子是带有float的类。对于float的值0和–0，它们之间没有排序关系。同样，float的值Not a Number（NaN）无法与任何东西比较。当需要所有六个比较运算符，但某些值中a < b、a == b和a > b都不需要为真时，选择partial_ordering。这意味着这三个检查可以同时都为假。因此，请记住，没有STL算法适用于带有返回std::partial_ordering的飞船运算符的类型。std::set或std::map也是如此。这意味着对于这些任务，返回值仅仅是无序的。

如果使用相等比较，我们谈论的是equal。当使用排序比较时，这是equivalence。

这些类型可以与数值进行比较。第189页的表6.1列出了所有类型及其对应的值。

除了数值，你还可以使用比较函数，如第189页的表6.2所示。

部分排序的一个现实例子是穿衣。我们必须先穿内裤才能穿裤子。那部分是可排序的。当谈到何时穿袜子时，事情就开始变得困难。我们可以在穿裤子之前或之后穿袜子。而且是从哪只开始，左脚还是右脚？即使我们建立了像“袜子在裤子之前”这样的系统，也无法帮助决定先穿哪只袜子。但是，先穿鞋再穿袜子不是正确的做法。在这个例子中，服装集合中有部分是无序的。

### 6.4.4 命名比较函数

如前一节所示，std::weak_ordering的可能值是小于（–1）、等于（0）或大于（1）。在第184页的§6.3.1中的String类示例中，我们将Compare的结果（类型为std::weak_ordering）与零进行了比较。当然，检查飞船运算符的结果也是如此。

### 表6.1：比较类型及其值

| 类别 | -1 | 0 | +1 | 非数值 |
|---|---|---|---|---|
| strong_ordering | 小于 | 等于 | 大于 | |
| weak_ordering | 小于 | 等价 | 大于 | |
| partial_ordering | 小于 | 等价 | 大于 | 无序 |

这是检查值的一种方法，在这里是std::weak_ordering。还有一种替代方法，使用std命名空间中的新命名比较函数之一，如is_eq。命名比较函数也可从compare头文件获得。表6.2提供了完整列表。

### 表6.2：命名比较函数

| 函数 | 操作 |
|---|---|
| is_eq(partial_ordering cmp) | cmp == 0 |
| is_neq(partial_ordering cmp) | cmp != 0 |
| is_lt(partial_ordering cmp) | cmp < 0 |
| is_lteq(partial_ordering cmp) | cmp <= 0 |
| is_gt(partial_ordering cmp) | cmp > 0 |
| is_gteq(partial_ordering cmp) | cmp >= 0 |

应用于String示例，operator==的实现使用is_eq而不是与零比较：

```
bool operator==(const String& other) const
{
    if(MLen != other.MLen) { return false; }

    // Using a named comparison function
    return std::is_eq(Compare(*this, other));
}
```

![](img/bbaff37bce544830ce49dff9e08d5e59_190_0.png)

图6.1：不同的比较类别及其相互关系。箭头显示is-a隐式转换能力。

```
}
```

使用命名比较函数使代码表达得更清楚一些。除此之外，两种方式是等价的。你可以自由选择更适合你的代码库或编码风格的方式。

## 6.5 在比较类别之间转换

不同类别之间存在转换规则。仔细看第189页的表6.2显示，所有命名比较函数只期望partial_ordering。这是因为不同类别能够转换为不那么严格的类别。例如，strong_ordering可以转换为weak_ordering。这样一来，我们放宽了一些要求。当然，反过来是不可能的，因为无法向类型添加要求。

图6.1以图形方式说明了不同类别是如何相互转换的。它们遵循自然顺序。具有strong_ordering的东西可以转换为较弱的东西，在这里是weak_ordering。具有顺序的东西也有等价检查。两个等价的对象可以转换为相等比较。无论数据集是否包含等价元素，这都独立成立。飞船运算符有一个用于相等的值。对于某个数据集，这可能永远不会为真。

从strong_ordering，我们可以推导出weak_ordering，甚至partial_ordering。这就是为什么这些类型在这个方向上可以相互隐式转换。反过来则不行。

这些隐式转换会自动发生，例如，当我们默认operator<=>并让编译器推断返回类型时。下面是一个更具体的例子。

```
struct Weak {
    std::weak_ordering operator<=>(const Weak&) const = default;
};

struct Strong {
    std::strong_ordering
        operator<=>(const Strong&) const = default;
};

struct Combined {
    Weak w;
    Strong s;

    auto operator<=>(const Combined&) const = default;
}
```

我们有两种类型Weak和Strong。它们都定义了一个默认的飞船运算符。Weak为运算符返回weak_ordering，而Strong返回strong_ordering。第三种类型Combined将前两种类型作为成员。Combined声明了一个返回类型为auto的默认飞船运算符。问题是，推断出的类型是什么？答案是，编译器自动确定所有类型之间的共同比较类别。然后将此类型用作推断的返回类型。还有一个类型特征可以为你识别共同比较类别：std::common_comparison_category。

例如，如果你为Combined的飞船运算符指定strong_ordering作为返回类型，编译器将拒绝编译它。





## 6.6 新运算符能力：反转和重写

先前的示例有效，尽管我们只指定过 operator==，我认为这是件好事。那么编译器如何也能处理 operator != 呢？很简单，在 C++20 中，编译器可以反转或重写比较。如果只有一个用户提供的 operator==，编译器假设 operator != 的实现仅仅是 == 操作结果的取反。因此，当我们说“不相等（not ==）”时，我们现在得到的正是所要求的，这要归功于编译器将 ! 重写为 operator== 的能力。这是一种比较重写。

C++20 编译器比重写更强大——它还可以反转操作数，如果在重载集中有匹配项。这就是为什么只需提供成员版本就足够了，即使是之前 MedicalRecordNumber 示例中的 uint64_t。例如：可以像这样更改比较中的操作数：

```
1 const bool sameMRN = mrn0 == 3ul;
2 const bool sameMRN = 3ul == mrn0;
```

这里唯一需要注意的是，在 C++20 之前，我们需要提供一个专用的 operator== 才能使后一种版本工作。请记住，我们需要在第 177 页 §6.1.1 的示例中通过 friend 技巧提供这些重载。在 C++20 中，无论我们选择哪种变体，编译器都被允许反转操作数，这样两种变体最终都会变成这样：

```
1 const bool sameMRN = mrn0.operator==(3ul);
```

好处是我们不再需要 friend 函数技巧。

对于每个主比较，如第 193 页表 6.3 中形式 a. operator@(b) 所示，如果这是最佳匹配，编译器可以将其反转为 b.operator@(a)。

对于每个次要比较，如第 193 页表 6.3 所示，它允许编译器重写表达式，a.operator!=(b) 则变为 ! a.operator==(b)。

这两种操作也可以组合出现。例如，如果我们像之前一样有 a.operator!=(b)，但假设 a 只是一个 int，那么编译器可以执行反转和重写，导致这种转换：变为 ! b.operator==(a)。它假设 b 中没有匹配的 operator!=。

你现在可以明白为什么这个功能也被称为一致比较。我们自动为 a @ b 和 b @ a 得到相同的结果，即使 a 和 b 是不同类型的情况也是如此。

### 表 6.3：运算符类别

| | 相等 | 排序 |
|---|---|---|
| 主 | == | <=> |
| 次要 | != | <, >, <=, >= |

### 飞船运算符如何工作

我们基本上需要两个比较操作：

- 相等 (==);
- 大于 (>)，或者小于 (<)，见下文。

有了这两个操作，我们可以构建其他操作：

- 不相等 (!=)，是相等的相反；
- 小于 (<)，是不相等且不大于；
- 大于或等于 (>=)，是小于的相反；
- 小于或等于 (<=)，是大于的相反。

这是编译器也可以拥有的知识，在 C++20 中它确实拥有，可以反转操作数并重写比较表达式。

## 6.7 默认飞船运算符的威力

如前所述，我们可以默认飞船运算符。这对于像聚合体一样的简单类或结构体非常有帮助。它们包含一个或多个类型，并将其封装在内部，因为它们提供了额外功能。一旦我们定义了一个只包含单个 int 的结构体，我们就无法比较该结构体类型的两个对象。但额外功能可能更多是关于限制读写访问，或提供边界检查。取决于我们希望我们的类型建模什么，我们需要提供 2 个或 6 个比较运算符。然后实现就很简单了。几乎不值得编写。即使对于新手，也有更好、更有意义的任务可做。我们可能会忘记或混淆 const、constexpr 等等。

还有更多。每次你编写一个封装一个或多个类型的包装器类时，如果包装器应该添加访问控制或边界检查之类的功能，你就必须提供比较运算符。假设我们建模一个二进制编码数字（BCD）数：

```
class BCD {
public:
    BCD(int v)
        : mValue(Adjust(v))
    {}

    // A Make BCD convertible to int
    operator int() const { return mValue; }

    // B Provide at least equality comparison
    bool operator==(const BCD& rhs) const
    {
        return rhs.mValue == mValue;
    }

    bool operator!=(const BCD& rhs) const
    {
        return not(*this == rhs);
    }

private:
    int mValue;

    static int Adjust(int v);
};
```

A 只是为了让 BCD 可以转换回 int。你还可以设想更多额外方法，也许你也提供 operator+ 等等。然而，关键点是，如果没有 ①，这段代码无法工作。它无法编译，因为没有相等比较运算符。所以我们添加它们。你可以想象其他运算符（>, <, ...）的实现会是什么样子。很简单。现在，如果我们添加另一个成员，再次是 int，用于存储数字的有效位数，会发生什么？当然，过程又很简单，只需添加额外成员。哦，是的，请不要忘记调整所有比较运算符。如果你忘了，这种情况时有发生，代码会编译，但无法按预期工作。那这个呢：

```
class BCD {
public:
    BCD(int v, int significance)
        : mSignificance(significance)
        , mValue(Adjust(v))
    {}

    operator int() const { return mValue; }

    // Provide at least equality comparison
    auto operator<=>(const BCD&) const = default;

private:
    int mSignificance;  // The additional member just works
    int mValue;

    static int Adjust(int v);
};
```

我们添加了新成员并默认了飞船运算符，完成。我们摆脱了荒唐的样板代码。然而，还有更多。我们的代码现在更安全，并且默认正确。添加额外成员根本不需要触及比较运算符。

此外，考虑在旧世界中将类设为 constexpr。将 constexpr 复制粘贴到所有比较运算符。使用飞船运算符，你所做的是：

```
constexpr auto
operator<=>(const BCD&) const = default;  // Add constexpr
```

剩下要做的就是一次性添加 constexpr，运算符就搞定了。

## 6.8 应用自定义排序顺序

我们已经看到，我们可以自己实现飞船运算符，也可以默认它。有时我们需要一点混合。考虑这个示例：

```
struct Address {
    std::string city;
    std::string street;
    uint32_t street_no;
    auto operator<=>(const Address&) const = default;
};
```

它建模了一个包含城市、街道名称和编号的地址。当比较两个城市对象时，选择默认的飞船实现，我们会得到城市和街道名称的字典序。然后它将街道编号按降序排列。通常，我们按升序处理街道编号。我们可以通过为 operator<=> 提供自己的实现来纠正这一点：

```
struct Address {
    std::string city;
    std::string street;
    uint32_t street_no;
    auto operator<=>(const Address& rhs) const
    {
        // Sort city and street using their <=>
        if (const auto& cmp = city <=> rhs.city; cmp != 0) {
            return cmp;
        } else if (const auto& scmp = street <=> rhs.street;
                   scmp != 0) {
            return scmp;
        }

        // Next, sort_street_no ascending
        return rhs.street_no <=> street_no;
    }

    // The default should be good enough here
    bool operator==(const Address&) const = default;
};
```

得益于 STL 容器中飞船运算符的可用性，我们可以为 std::string 调用它们。通过与 C++17 的 if-with-init 结合，我们可以在 if 的头部声明比较结果，并直接将其用作 if 条件。如果结果不相等，我们就有了排序顺序，并返回先前获得的值 comp。

在对两个 std::string 成员这样做之后，我们可以按升序而不是降序对街道名称进行排序。如 5 所示，这是通过交换 <=> 的参数实现的。你还可以看到，飞船运算符也为内置类型定义。

这是一个可以默认 operator== 的情况，因为它不依赖于我们更改的排序条件。

## 6.9 飞船运算符与现有代码的交互

假设你有一个 C++20 之前的旧结构体。它由一些成员以及相等和小于运算符组成。这样的结构体可能是这样的：

```
1  struct Legacy {
2
3    int a;
4
5    These define a weak order
6    bool operator==(const Legacy&) const;
7    bool operator<(const Legacy&) const;
8  };
```





两个运算符 ① 定义了一个弱序。但是，由于它是在 C++20 之前编写的，因此没有飞船运算符。当然，有时候这完全没问题。现在，如果我们必须编写一个名为 ShinyCpp20Class 的新类，它包含类型为 Legacy 的字段。它应该支持排序比较，最好使用飞船运算符。问题是，我们该怎么做？编写它最高效且最省力的方式是什么？我们可以实现一个飞船运算符，对结构体的每个字段进行三向比较。这需要编写样板代码。得益于标准的最后时刻更新，我们可以直接将飞船运算符默认化：

```cpp
class ShinyCpp20Class {
    Legacy mA;
    Legacy mB;

public:
    ShinyCpp20Class(int a, int b);

    std::weak_ordering ①
    operator<=>(const ShinyCpp20Class&) const = default;
};
```

唯一特别的是，我们必须明确 operator<=> 的返回类型。不能只说 auto。② 表明在这种情况下我们将 weak_ordering 作为返回类型。这是 Legacy 允许我们做的。这使我们能够将 pre-C++20 代码纳入新代码，并在那里应用飞船运算符。

## 关于升级到 C++20 的一些话

当我们说一致比较时，我们是认真的。这是一件妙事。一致比较使语言更强大，并减少了我们可能出错的地方。C++20 确实清理了一些我们在 C++20 之前可能编写的糟糕代码，遗憾的是这导致了一些有趣的情况。请看下面的代码：

```cpp
struct A {
    bool operator==(B&) const { return true; } ①
};

struct B {
    bool operator==(const A&&) const { return false; } ②
};
```

清单 6.18 中的代码片段值得商榷。并不是因为愚蠢的返回 true 和 false。请看参数签名。① 接受一个非 const 参数，这非常值得商榷。另一方面，② 看起来就像它应该有的签名。尽管 ④ 缺少 const，只要不使用类型 B 的 const 对象调用，这段代码就能正常工作。这种情况发生的概率有多大？嗯，如果存在 const B 对象，代码将停止编译。假设它在 C++17 中编译通过，这意味着它在 C++17 中工作正常，无论是否缺少 const。记住在 C++20 中我们有了一致比较吗？即使没有飞船运算符，它们也是一致的。为什么？因为对于相等运算符，它允许编译器反转参数。当它对清单 6.18 中的代码这样做时，① 在重载集中成为更好的匹配，因为它没有 const。使用 ② 要求编译器对对象 A 进行内部 const 转换。这些额外操作使 ① 成为更好的匹配，因为不需要任何操作。现在，代码是在 C++17 中编译的，但原因不对。还有像这样的更多边界情况示例。它们都揭示了不一致之处。通过将代码升级到 C++20，编译器会向你指出所有这些不一致之处。假设这种情况只会非常、非常罕见地发生。

## 速记

- 一致比较是一项宝贵的功能，可以从我们手中拿走大量样板代码。同时，它确保我们的比较是异构的，从而保持一致。
- 编译器可能会反转每种形式为 a.operator@(b) 的比较：如果这是最佳匹配，编译器可能会将其更改为 b.operator@(a)。
- 出于这个原因，你不再需要 friend 技巧，只需将比较运算符声明为成员函数。
- 编译器还执行重写，其中 a.operator != (b) 可以重写为 !a.operator == (b)。
- 我们可以对所有以类本身作为参数的比较运算符使用 =default。
- 使用 =default 时，可以添加或删除 constexpr。
- 记住，=default 执行成员逐一比较。这对比较运算符的含义与拷贝构造函数等特殊成员函数相同。
- 成员逐一比较按声明顺序从上到下遍历所有成员。
- 默认化比较运算符时，优先使用主要运算符。因为它们提供了所有比较的完整集合，并且编译器可以重写它们，这足够了。
- 当你默认化 operator<=> 时，你会自动获得相等比较运算符。但是，如果你提供了自己的 operator<=> 实现，也请提供自己的 operator== 版本。在这种情况下，请勿默认化 operator==，因为它仍然默认为成员逐一比较。
- 你需要包含 <compare> 头文件才能获得新的 std 类型。
- 请求比较时调用 <=>，请求相等时使用 ==。

# 第 7 章
C++20 中的 Lambda：
新功能

自 C++11 首次将 Lambda 引入 C++ 以来，它们在随后的每个标准中都有所改进。C++20 也不例外。其中有几项更改使 Lambda 更加强大。

## 7.1 作为 Lambda 捕获的 [=, this]

Lambda 的妙处之一在于，Lambda 可以从周围上下文中捕获值。当我们需要创建一个仅包含部分值和特定操作的新类型时，Lambda 是一个方便的助手。正确或最佳的捕获方式是什么，这是一个难题。你们中有些人喜欢显式列出 Lambda 内部使用的每个变量及其捕获形式。这确保 Lambda 只捕获预期的变量。一旦有人使用了不属于显式捕获列表的其他变量，就会导致错误并终止编译。这种策略存在风险：如果我们要求编译器捕获某个东西，它就会被捕获，无论我们最终是否使用它。我们最终可能会在 Lambda 中得到未使用的变量，它们会给系统带来压力，因为复制它们代价高昂。

另一种策略是使用捕获默认值，= 或 &，并让编译器弄清楚 Lambda 主体中使用的变量。这样，就没有未使用的、可能代价高昂的变量。不过，缺点是不应该被捕获的变量最终可能会被捕获。

捕获默认值还带来另一个担忧。我们不仅需要知道 = 表示按值捕获，而 & 表示按引用捕获，还需要知道按值捕获究竟意味着什么。在这种情况下，这意味着某个变量 c 被复制到 Lambda 中，从而得到原始 c 的独立精确副本。

让我们看一个简单的示例，为按值捕获可能出错的情况做铺垫。这是一个名为 twice 的 Lambda，它将 c 的值乘以两。

```cpp
int c{3};
auto twice = [=] { return c * 2; };
```

这里没有什么可质疑的。但是，如果该 Lambda 在类方法内部，而 c 是这个类的成员，会怎样？假设我们用相同的捕获编写相同的 twice Lambda，它实际上捕获了什么？这样的场景可能如下所示：

```cpp
class SomeClass {
    int c{3};

public:
    void SomeCleverMethod()
    {
        auto twice = [=] {
            // Implicitly capturing this here instead of just c
            return c * 2;
        };

        // ...
        const auto v = twice();
    }
};
```

### C++ Insights

C++ Insights 是一个基于 clang 的工具，以编译器的视角展示 C++ 代码。使隐式转换或模板实例化可见只是它所做的众多事情中的两项。提供命令行版本，Web 前端位于 https://cppinsights.io

这是相同的 Lambda，做着完全相同的事情。但是，在这种情况下，= 复制的是 this 而不是 c，这使得 Lambda 指向类，而不是单个整数。C++ Insights 可以可视化关于此的详细信息。

Lambda 现在有两个 this 指针。它自己的（每个类都有），以及 SomeClass 的副本。让我们把捕获的那个称为 __this。对 c 的访问随后通过 Lambda 内部的 __this 指针进行。问题是，在这种情况下，Lambda 持有的是 this 指针的副本，而不是 c 的副本。但是，这是一个指针，因此我们只有第二个指针实例。它不复制其背后的数据。下面是代码的 C++ Insights 转换，可视化了详细信息。在转换后的代码中，你可以看到编译器首先为我们创建了一个类，即闭包类型，它只有一个字段 __this。这个字段是类型为 SomeClass 的指针。后来，当创建 Lambda 实例时，编译器将 this 传递给构造函数。

```cpp
class SomeClass {
int c;

public:
void SomeCleverMethod()
{
    // Lambda internals created by the compiler
    class __lambda_8_18 {

public:
    int operator()() const { return __this->c * 2; }

private:
    // The captured object, a pointer to SomeClass
    SomeClass* __this;
};
```




public:
    __lambda_8_18(SomeClass* _this)
    : _this(_this)
    {
    }
};

__lambda_8_18 twice = __lambda_8_18(this);  // Passing this
const int v     = twice.operator()();
};
};

这种对 this 指针的隐式捕获可能会带来问题，例如，如果我们意外返回了这个 lambda，而类本身已超出作用域。this 指向的数据不再有效。lambda 此时就是一颗定时炸弹。一旦访问 lambda 的内容，就是未定义行为（UB）。C++17 通过添加一种新的捕获变体 *this 来缓解这种情况，*this 表示捕获解引用后的 this。lambda 包含 this 的深拷贝，而不仅仅是指针的复制。这使意图明确，并为我们提供了一种捕获 this 实际副本的方式，这很棒。然而，现在存在一种不对称性。考虑一种代码审查场景，你正要审查类中带有 lambda 的代码。你无法确定代码是否按我们的意图运行。作为程序员，你无法表达：是的，我只想复制 this 指针，而不想复制整个对象。如果存在 *this 捕获，审查会更容易。那么我们可以假设作者知道自己在做什么。缺失本身并不带有同样的明确含义。

C++20 通过添加一个额外的捕获选项 this 来补充这一缺失部分。现在我们可以表达 this 的捕获是仅指针还是深拷贝。在之前的示例中，我们需要将捕获子句从 [= 更新为 [=, this]，以确保可以使用变量 c，并且 this 以指针方式被捕获。

```cpp
auto twice = [=, this]  // Explicit capture this as pointer
{ return c * 2; };
```

在 C++20 中，= 隐式捕获 this 的行为已被弃用。这是出于兼容性考虑，以便用户有时间升级代码而不会直接破坏代码。隐式 this 捕获很可能会在（例如）C++23 中被移除。现在升级不仅可以避免以后的中断，还能使这样的代码更加精确和有意义。

## 7.2 可默认构造的 lambda

现在让我们考虑可默认构造的 lambda 以及它们如何改进我们的代码。如果 lambda 没有捕获，则被视为可默认构造。

假设我们要为一家图书出版社编写一个应用程序。一个非常简单的应用。我们有图书，包含标题和国际标准书号（ISBN）。然后有两个价格，一个是 34.95 的正常价格，一个是 24.95 的折扣价格。Book 和 Price 是我们代码中两个独立的结构体。我们被要求在图书和相关价格之间创建一个映射。此映射应按 ISBN 排序。该应用程序可能会多次使用此映射。我们创建一个名为 MapBookSortedByIsbn 的 using 别名。该别名将键类型定义为 Book。用户只需提供值的类型，即可实现不仅仅是将图书映射到价格的功能。

为了使此 std::map 工作，我们需要为 Book 定义一个自定义比较函数，或提供一个飞船运算符。由于我们可能希望有不同的图书排序方式，因此我们使用自定义比较函数。这本质上是一行代码，所以我们选择 lambda 并将其命名为 cmp。为了使 std::map 与自定义比较函数一起工作，我们需要先定义它，然后在模板参数列表中告诉 std::map 其类型。我们可以使用 decltype 获取 cmp 的类型。下面是一个可能的实现列表：

```cpp
struct Book {
    std::string title;
    std::string isbn;
};

struct Price {
    double amount;
};

auto cmp = [](const Book& a, const Book& b) {
    return a.isbn > b.isbn;
};
```

```cpp
template<typename VALUE>
using MapBookSortedByIsbn =
std::map<Book,
VALUE,
decltype(cmp)
>;
```

创建 MapBookSortedByIsbn 的 using 别名的想法是，潜在用户需要输入的内容更少，并且我们可以提供一个类似类型的一致元素。但是 MapBookSortedByIsbn 使用起来有多容易呢？我们首先需要将值类型（本例中为 Price）传递给映射以创建类型。然后可以使用初始化列表添加一些项。棘手的部分是，我们需要在构建映射时将 cmp 函数作为参数传递。不仅如此，用户需要将 cmp 作为构造函数参数传递，因此他们也需要知道函数的名称。最初拥有一个表示“我是按 ISBN 排序的图书映射”的类型的概念意味着用户不需要知道排序函数的名称。在这种情况下，传递不同于 cmp 的函数会导致编译器错误。如果我们选择函数而不是 lambda，传递完全不同的函数是可能的。只需函数签名匹配即可。那样做会违背类型名称的承诺。幸运的是，我们选择了 lambda，使编译器能够向用户指出错误。

下面是一个使用两本书、一个正常价格和一个折扣价格的示例。在创建映射 A 时，我们添加两本书 B，但随后需要知道并传递比较函数 C。

```cpp
const Book effectiveCpp("Effective C++", "978-3-16-148410-0");
const Book fpCpp("Functional Programming in C++",
"978-3-20-148410-8");

const Price normal(34.95);
const Price reduced(24.95);
```

```cpp
MapBookSortedByIsbn<Price> book2Price{
{{effectiveCpp, reduced},
{fpCpp, normal}}, // Add some items to it
cmp // Sadly we have to know and pass the cmp function
};
```

问题是，为什么这必须如此困难？为什么我们需要将 cmp 不仅作为类型传递给 std::map，还要作为构造函数参数？我们应该能够跳过构造函数参数，因为 std::map 应该能够创建 cmp 类型的对象。答案是，如果我们不提供自定义比较函数，std::map 可以默认构造比较类型的对象。现在，问题在于，在 C++17 及之前，lambda 不是可默认构造的。这一限制在 C++20 中被解除了。我们可以从构造函数的参数列表中删除比较函数的名称。这样一来，用户不再需要知道比较函数的名称，也不需要输入它。这使我们能够从之前的示例中删除它。改进版如下所示。

```cpp
MapBookSortedByIsbn<Price> book2Price{
{{effectiveCpp, reduced},
{fpCpp, normal}}
// cmp is gone
};
```

我们现在有一个干净的映射，用户只需提供自己的数据即可。

## 7.3 未求值上下文中的无捕获 lambda

你对之前的示例有什么看法，还有其他可以改进的地方吗？我认为有。比较函数 cmp，或者更准确地说是 lambda。到目前为止，我们创建了一个可调用对象，但我们用它做了什么？我们使用 decltype 将其类型传递给 std::map。所以我们从不需要可调用对象，我们只需要 lambda 的类型并将其存储在 cmp 中。结果，我们在作用域中有一个名为 cmp 的变量。我们可以对此做什么呢？脑海中浮现出两种不同的解决方案。第一种，也是最明显的一种，是不要创建变量 cmp，而是在定义别名时将 lambda 的定义直接移动到 decltype 表达式中。

```cpp
template<typename VALUE>
using MapBookSortedByIsbn =
    std::map<Book,
             VALUE,
             decltype([](const Book& a, const Book& b) {
                 return a.isbn > b.isbn;
             })>;
```

这似乎是最干净的方法。比较定义现在位于 MapBookSortedByIsbn 内部，没有额外的符号。它不包含在周围作用域中。每当我们只需要一次比较定义时，这就是最干净的方法。

还有一种替代方案，假设我们需要多次使用 cmp 的类型。我们之前说过我们需要该类型。借助 using 别名和 decltype 的使用，我们可以创建一个类型，并稍后将其用作 std::map 的模板参数：

```cpp
// Define a using alias with the compare lambda which can be reused
using cmp = decltype([](const Book& a, const Book& b) {
    return a.isbn > b.isbn;
});

template<typename KEY, typename VALUE>
using MapSortedByIsbn = std::map<KEY,
                                VALUE,
                                cmp>; // Use the using-alias cmp
```

这两种方法似乎都是问题的自然解决方案。然而，在 C++20 之前，它们是不允许的，因为我们无法在未求值上下文中定义 lambda。这是 C++20 解除的另一项限制，由此使 lambda 成为一等公民。

请注意，decltype 表达式或一般未求值上下文中的 lambda 仅适用于无捕获 lambda。带有捕获的 lambda 需要参数argu-

构建期间的成员，其捕获在未求值上下文中不可用。

## 7.4 泛型代码中的 Lambda

现在，图书出版商可能不仅仅出版图书。他们还出版杂志和其他材料，所有这些都有 ISBN。由于它们是不同的出版类型，我们希望为它们拥有不同的类型。我们不仅希望有 Book，还希望有例如 Magazine：

```cpp
struct Magazine {
    std::string name;
    std::string isbn;
};
```

有了这个额外的类型，新的用例是拥有一个更通用的映射，它可以与 Book 和 Magazine 一起工作，使得以下代码可以正常运行。

```cpp
const Book effectiveCpp{"Effective C++", "978-3-16-148410-0"};
const Book fpCpp{"Functional Programming in C++",
                 "978-3-20-148410-0"};

const Magazine ix{"IX", "978-3-16-148410-0"};
const Magazine overload{"overload", "978-3-20-148410-0"};

const Price normal{34.95};
const Price reduced{24.95};

MapSortedByIsbn<Book, Price> book2Price{{effectiveCpp, normal},
                                         {fpCpp, normal}};
MapSortedByIsbn<Magazine, Price> magazine2Price{
    {ix, reduced},
    {overload, normal}
};
```

要使清单 7.11 中的代码成为可能，需要对 MapBookSortedByIsbn 进行一些更新，因为它目前仅适用于图书。为了使 MapBookSortedByIsbn 更加灵活，一部分是要求将键的类型作为模板参数。有了这一点，我们可以用新名称反映这种新的灵活性，将 MapBookSortedByIsbn 重命名为 MapSortedByIsbn，因为我们现在可以为 Book 和 Magazine 创建映射：

为了使代码编译，我们还需要更改第二部分，即比较 lambda。在之前的版本中，它接受两个参数，两者都是 Book 类型。不用说，当类型为 Magazine 时，这将无法编译。为了使之前的版本工作，我们可以回退到 C++14 泛型 lambda。通过将之前的 Book 参数改为 auto，代码可以编译：

```cpp
template<typename KEY, typename VALUE>
using MapSortedByIsbn = std::map<
KEY,
VALUE,
decltype([](const auto& a,
const auto& b) { return a.isbn > b.isbn; }>);
```

## 7.1 C++14：泛型 lambda

泛型 lambda 是 C++14 的一项特性。它们允许将 auto 用作参数类型。在 C++20 之前，lambda 是 auto 作为参数类型有效的唯一位置。它本质上生成一个模板化的调用运算符，其中每个 auto 参数成为模板类型参数，从而允许 lambda 以任何类型调用。

### 7.4.1 带模板头的 lambda

我们在上一节中创建的版本目前工作正常。然而，还有改进的空间。我们之前定义比较 lambda 接受的两个参数为相同类型，即 Book。现在它们都是 auto，因此可以是独立的类型。std::map 不会用不同类型实例化它们，但代码可能会给人不同的印象。有使用 decltype 的丑陋变通方法来使两个参数为相同类型。不要这样做。我们也可以决定放弃 lambda，改用函数模板。在那里，我们可以表达两个参数必须为相同类型。

C++20 为 lambda 添加了带模板头的功能，类似于函数或方法。这使我们不仅可以为 lambda 提供类型参数，还可以提供 NTTP。

我们还可以拥有接受多个参数的 lambda，所有参数都为相同的模板参数类型。这与常规模板一样。语法与其他模板相同，只是我们不需要拼写出 template。模板头本身位于捕获列表之后：

```cpp
template<typename KEY, typename VALUE>
using MapSortedByIsbn =
    std::map<KEY,
             VALUE,
             decltype([]<typename T>
                      (const T& a,
                       const T& b) { return a.isbn > b.isbn; }>));
```

如您所见，通过模板头，我们可以定义模板参数 T 并将其用于 lambda 的两个参数 a 和 b。现在两个参数必须为相同类型。编译器会检查这一点，我们作为用户在查看定义时也可以看到。

### 7.4.2 可变参数 lambda

还有更多。既然我们现在有了模板头，就可以将模板的常规功能应用于 lambda。假设我们有一个具有可变数量参数的泛型 lambda。没错，这也适用于 C++14 的泛型 lambda。请记住，在底层它们是模板。auto 参数对此是一个提示。这个可变参数泛型 lambda 应该现在将其参数转发到另一个函数。为什么？因为我们需要先插入另一个参数，然后是传递的参数：一种 lambda 技术，通常称为偏函数应用。

让我们为车辆编写一个 print 函数，允许转向和制动系统记录诊断信息。我们将这个 print 函数设为可变模板，接受任意数量的参数。这个函数可以直接使用。但是，为了识别日志来源（转向系统或制动系统），我们希望将来源作为第一个参数插入。直接的解决方案是将我们需要的来源作为每个 print 调用的第一个参数。这有效，但隐藏了一些风险。

在最简单的解决方案中，我们反复复制来源名称。存在非零的可能性，即人们最终会以不同的方式拼写来源。一种缓解措施是创建一个全局变量，例如 originSteering，将来源放在其中，以便可以使用该变量。更好，但现在我们有一个全局变量，它有自己的缺点，例如初始化顺序。此外，print 仍然可以在没有来源的情况下被调用。当你获得一个跟踪并需要识别其来源时，你想打赌只有一个地方发生了这种情况吗？根据我的经验，很可能不止一个地方。

```cpp
 Passing differently spelled origins
 print("Steering's", "angle's", 90);
 print("steering's", "angle's", 75);

 Declaring a global variable for the steering origin
 static const auto originSteering("Steering's");

 Ok, use of the global variable
 print(originSteering, "angle's", 90);

 Passing steering instead of Steering
 print("steering's", "angle's", 75);
```

所有这些方法都有缺点。即使有用于来源的全局变量，用户仍然可以传递一个普通字符串。print 的 API 并不明显。即使在用户传递全局来源变量的情况下，第二个参数仍然是来源的一部分，还是日志消息的一部分？在这里，lambda 可以是一个解决方案。

```cpp
 auto getNamedLogger(const std::string origin)
 {
     return [=](auto... args) {
         print(origin,
             Forward the arguments using decltype to retrieve the type
             std::forward<decltype(args)>(args)...);
     };
 }
```

### 完美转发

由于我们有 C++11 的移动操作，我们可以完美转发对象。这个术语归结为这样一个事实：副本（以及随之而来的潜在分配和释放）被减少，无论是针对临时对象，还是针对我们不再打算使用的对象。

如您所见，我们有一个名为 getNamedLogger 的函数，它接受来源作为参数，并返回一个泛型可变 lambda，该 lambda 将来源作为副本捕获。这样，用户可以创建一个命名日志记录器，传递来源，并稍后以不同数量的参数调用返回的对象。来源始终首先打印。为了使此解决方案更高效，我们可以在 getNamedLogger 返回的 lambda 内部使用完美转发。我们不必这样做，但可以在转发字符串或其他资源密集型对象时避免一些副本，节省额外的分配和副本。第 212 页上的清单 7.15 是一个可能的 C++17 实现，它使用完美转发。

现在，可以通过调用 getNamedLogger 并传入例如 "Steering" 作为参数来使用 getNamedLogger，为转向齿轮创建一个日志记录器。我们将结果存储在 auto 变量 steeringLogger 中。之后，我们可以像常规函数一样使用和调用 steeringLogger。我们可以传递一个或多个值，这些值由 getNamedLogger 为我们创建的 lambda 内部的 print 函数处理。好处是，用户引用变量 steeringLogger 和 brakeLogger，而不需要知道 getNamedLogger 以及为哪个系统传递什么值作为来源。

```cpp
// Logger for steering
auto steeringLogger = getNamedLogger("Steering"s);
// Logger for brakes
auto brakeLogger = getNamedLogger("Brake"s);

steeringLogger("angle"s, 90); // Log a steering-related message
```

### 7.4.3 转发可变参数 lambda 参数

请记住，auto 代表一个模板参数。我们可以对其应用 decltype 以获取类型，并将其提供给 std::forward。诚然，这是一个小代价


为引入 decltype 付出了代价，但它仍然不如应有的那样简洁简单。目标是像编写普通模板一样编写此代码，创建名为 Ts 的可变参数包，并将其与 std::forward 配合使用。无需 decltype。在 C++20 中，我们只需添加模板头，并将参数类型从 auto 切换为所选的 Ts：

```
auto getNamedLogger(const std::string origin)
{
    return [=]<typename... Ts>(Ts... args)
    {
        print(origin, std::forward<Ts>(args)...);
    };
}
```

现在，我们拥有了一个将模板和 lambda 的所有功能集于一身的 getNamedLogger 版本。它简洁，易于编写和阅读。

## 7.5 lambda 初始化捕获中的包展开

在之前的 getNamedLogger 示例中，我们假设创建日志函数 origin 时只传递一个参数。这种模式适用于许多用例，但如果 getNamedLogger 应该接受多个参数怎么办？如果参数数量不固定怎么办？没错，这听起来像是 getNamedLogger 的可变参数模板版本。如果 origin 包含多个项目，这可能很有用。例如，考虑为刹车系统创建一个日志记录器。初始 origin 是“brake”。如果我们想区分日志消息来自左侧还是右侧，以及来自前方还是后方，我们需要三个变量来创建一个日志记录器：“brake”、“left”、“front”。还有其他组件，初始的单个参数 origin 就足够了。一辆车只有一个方向盘，因此这可能是一个一个参数就足够的情况。为了满足新要求，getNamedLogger 本身需要成为一个可变参数模板。然后，所有 origin 都由 getNamedLogger 内部的 lambda 捕获，并将包展开到 lambda 执行的 print 函数中。下面是一个可能的实现：

```
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [=]<typename... Ts>(Ts&... args)
    {
        print(origins..., std::forward<Ts>(args)...);
    };
}
```

只需进行少量调整，我们就将新要求添加到了 getNamedLogger 中。但是有个问题。在第 213 页的 §7.4.3 中，我们增强了 getNamedLogger 的先前解决方案，以完美转发传递给 lambda 的可变参数到 print 函数。这是针对 lambda 本身的参数。通过将 getNamedLogger 变为可变参数模板，并让 lambda 捕获 getNamedLogger 的参数包，就有另一个机会来浪费资源或应用完美转发。假设我们传递较大的 std::string 对象作为 origins，完美转发将节省额外的分配。对于任何需要分配内部资源的类型也是如此。为了妥善管理资源，我们必须找到一种方法将 origins 移动到 lambda 中。或者更准确地说，转发参数，因为并非每个参数都可以有效地移动。

## 7.2 C++14：Lambda 初始化捕获

C++14 引入了 Lambda 初始化捕获。它们允许在创建 lambda 时，使用捕获列表在 lambda 内部创建一个新变量。此类初始化捕获的类型由 auto 推导。无需为初始化捕获选择与用于初始化它的名称不同的名称。

```
int x = 3;

auto l1 = [y = x] // A A lambda init-capture, creating a new
             // variable y with x as value
            { return y; };

auto l2 = [x = x] // B The same name of x inside the lambda
            {
            return x;
            }; // Here x refers to the x of the lambda, not
               // to the x in the outer scope
```

在 C++20 之前，没有直接的解决方案。我们中的许多人自然尝试使用初始化捕获将 std::forward 应用于 lambda 捕获列表中的参数包，如下所示：

```
return [origins=std::forward<Origins>(origins)...]
         <typename... Ts>(Ts... args)
```

还有其他可能的变体。最终，一个可行的 C++17 解决方案是在 getNamedLogger 内部使用 std::tuple。lambda 使用初始化捕获 tup 来捕获包含移动后的 origins 的 std::tuple ①。在这个第一个 lambda 内部，还需要另一个 lambda ②。这个第二个 lambda 被提供给原始 lambda 内部的 std::apply，以展开包装元组的所有值。在其参数列表 origins 中，它将元组元素作为一个包接收。在代码中，这看起来像这样：

```
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    // Create an init-capture of tuple and move origins into it
    return [tup = std::make_tuple(std::forward<Origins>(origins)...)] <typename... Ts>(Ts&... args)
    {
        std::apply(
            [](const auto&... _origins) {
                print(_origins..., std::forward<Ts>(args)...);
            }
        );
    };
}
```

它可以工作，但对于简单的用例来说，很难解释这个解决方案。C++20 允许我们使用我所说的自然语法。初始化捕获中的包展开允许在 lambda 中对参数和捕获进行绝对完美的转发。不需要额外的干扰元素。这使得 lambda 更好地融入语言。我们可以像使用其他任何元素一样使用它们。

```
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [...origins = std::forward<Origins>(origins)]<typename... Ts>(Ts&... args)
    {
        print(_origins..., std::forward<Ts>(args)...);
    };
}
```

我们在 lambda 捕获列表中创建一个新包，并将可变参数函数包中的所有参数移动或转发到 lambda 中。与我在清单 7.21 中展示的自然代码的唯一区别是，我们需要告诉编译器 _origins 是一个包。为此，我们需要在初始化捕获前添加省略号，使其变为 ... _origins。如果你记得初始化捕获是隐式 auto 变量，你可以将其视为编写 auto ... _origins，这与我们在其他地方使用省略号的方式一致。

```
auto steeringLogger = getNamedLogger("Steering"s);
steeringLogger("angle"s, 90);
auto brakeLogger = getNamedLogger("Brake"s, "Left"s, "Front"s);
brakeLogger("force", 40);
```

在第 217 页的清单 7.21 中，我们看到如何将 getNamedLogger 与 steeringLogger 一起使用，我们为转向创建一个日志记录器，并使用额外参数 angle 和 90 在下方使用它。第二个日志记录器对象是 brakeLogger。在这里，我们在创建期间看到传递给 getNamedLogger 的多个参数。之后，我们可以使用多个参数调用 brakeLogger。

## 7.6 使用 Concepts 限制 lambda

Concepts 既适用于 lambda 也适用于模板。我们已经看到，C++20 为我们提供了带有模板头的 lambda。关于 Concepts，这意味着有三个位置可以出现限制。带有模板头的 lambda 可以使用 concept 而不是 typename 或 class 来声明参数，从而限制模板参数。与模板一样，requires 子句可以出现在模板头之后，与普通模板的方式相同。最后，lambda 可以带有尾随 requires 子句。

这如何应用于 getNamedLogger？例如，调用 getNamedLogger 时构造日志记录器时传递的参数，会被存储在 lambda 中。当我们查看传递给 getNamedLogger 和 getNamedLogger 本身的变量的生命周期时，事情变得有趣了。我们传递给 getNamedLogger 的参数必须比 getNamedLogger 具有更长的生命周期，否则会出现未定义行为（UB）。然而，这只有在参数是指针或引用，或者 getNamedLogger 将参数存储为指针或引用时才重要。

getNamedLogger 的实现按传入的方式存储参数。指针将作为指针存储，依此类推。为了减少由于指针或引用导致的未定义行为的风险，我们可以禁止将它们作为 getNamedLogger 的参数。我们可以将此限制放在 getNamedLogger 本身或 lambda 中。在这里，我们将其放在最窄的范围内，即 lambda 本身。更具体地说，我们希望在 lambda 的尾随 requires 子句中限制 Origins。要检查的类型特征是 is_pointer。在这种情况下，Origins 是一个包，因此我们需要将检查应用于包中的每个参数。因此，我们可以使用 std::disjunction，这是一个自 C++17 起可用的类型特征。它对传递给它的所有参数执行逻辑 OR 操作。





```cpp
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [...origins = std::forward<Origins>(
    origins)]<typename... Ts>(Ts &... args)
    A Trailing requires with disjunction and is_pointer to limit Origins
    to no pointers
    requires(
    not std::disjunction_v<std::is_pointer<Origins>...>)
    {
    print(_origins..., std::forward<Ts>(args)...);
    };
}
```

日志记录通常需要快速，然而格式化浮点数通常不是。出于这个原因，让我们将 getNamedLogger 限制为仅接受非浮点数的参数。不同之处在于，这次限制必须应用于调用 lambda 时传递给它的参数，即 Ts。这次我们也必须将限制放在 lambda 上，因为在创建时它的参数是未知的。这仍然给我们留下了两个选择。别忘了，我们说的是 C++。我们可以用类型约束来约束 Ts，或者使用 requires 子句。

```cpp
return [..._origins = std::forward<Origins>(origins)]
<typename... Ts>
A Requires-clause with disjunction of is_floating_point to limit Ts
requires(not std::disjunction_v<
std::is_floating_point<Ts>...>) (
Ts&... args)
B Trailing requires with disjunction and is_pointer to limit Origins to
no pointers
requires(not std::disjunction_v<std::is_pointer<Origins>...>)
{
print(_origins..., std::forward<Ts>(args)...);
};
```

另一种方案，使用类型约束，也是可行的。STL 中有一个名为 floating_point 的概念，这几乎就是我们想要的。不幸的是，我们需要一个 not_floating_point 概念。让我们创建一个并将其命名为 NotFloatingPoint。我们可以使用 floating_point 概念并对其取反，或者使用我们之前在 requires 子句中使用的 is_floating_point。不过，这次使用概念更简单。该概念会自动应用于参数包中的每个参数，因此我们无需亲自处理，可以舍弃 std::disjunction。

```cpp
template<typename T>
concept NotFloatingPoint = not std::is_floating_point_v<T>;
```

一旦有了 NotFloatingPoint 概念，剩下要做的就是将 lambda 模板头中的 typename 替换为该概念，就完成了。

```cpp
return [..._origins = std::forward<Origins>(origins)]
Type-constraint NotFloatingPoint to restrict all parameters not to be floats
<NotFloatingPoint... Ts>(Ts &... args) requires(
not std::disjunction_v<std::is_pointer<Origins>...>)
{
print(_origins..., std::forward<Ts>(args)...);
};
```

如你所见，我们可以像对待普通模板一样将 Concepts 应用于 lambda。有了它们，我们可以约束 lambda，禁止浮点类型和指针作为参数。多亏了 Concepts，我们不需要承诺使用单一类型或基类。

C++20 使 lambda 更加强大。一些限制被解除了，这使得 lambda 越来越像一等公民。捕获被改进，而 Concepts 与它们集成良好。第 221 页的表 7.1 总结了可能的捕获及其引入的标准。

## Table 7.1: Lambda Captures

| 捕获 | 描述 | 11 | 14 | 17 | 20 |
|---|---|---|---|---|---|
| `[]` | 空 lambda | ✓ | ✓ | ✓ | ✓ |
| `[foo]` | 拷贝 foo | ✓ | ✓ | ✓ | ✓ |
| `[&foo]` | foo 作为引用 | ✓ | ✓ | ✓ | ✓ |
| `[=]` | 拷贝 lambda 体中使用的所有变量 | ✓ | ✓ | ✓ | ✓ |
| `[&]` | lambda 体中使用的所有变量作为引用 | ✓ | ✓ | ✓ | ✓ |
| `[this]` | 周围类的数据和成员作为引用 | ✓ | ✓ | ✓ | ✓ |
| `[*this]` | 周围类的数据和成员作为深拷贝 | | ✓ | ✓ | |
| `[=, *this]` | 拷贝 lambda 体中使用的所有变量，this 作为深拷贝 | | ✓ | ✓ | |
| `[&, this]` | 拷贝 lambda 体中使用的所有变量，this 按引用 | | | ✓ | |
| `[y = x]` | 创建 y 作为由 x 初始化的新变量 | ✓ | ✓ | ✓ | |
| `[&y = x]` | 创建 y 作为由 x 初始化的新引用变量 | ✓ | ✓ | ✓ | |
| `[...y = pack]` | 创建 y 作为新包，由一个包初始化 | | | | ✓ |

### Cliff notes

- C++20 使 lambda 更好地融入语言。
- 多亏了带有模板头的 lambda，lambda 参数的完美转发非常简洁。
- 由于 lambda 初始化捕获中允许包展开，甚至捕获包也可以完美转发。
- lambda 与 Concepts 的交互方式与 C++ 中的其他每个元素相同。

# 第 8 章
聚合：指定初始化器及其他

初始化是 C++ 中一个庞大的话题。初始化对象的方式有时似乎无穷无尽。在课堂上关于如何正确初始化对象的讨论同样广泛。C++11 旨在通过引入所谓的统一初始化（使用花括号）来解决这个问题。遗憾的是，有些事情仍然行不通或导致令人惊讶的结果。C++20 又迈出了一步，使初始化形式更加一致，并且希望对初学者更友好。

## 8.1 什么是聚合

聚合是一个数组或主要由其他类型组成的类。由于这是主要目的，根据 C++20，它只能具有：

- 用户声明的构造函数。请注意，根据此规则，也无法创建带有默认转换构造函数的聚合，该构造函数标记为 `explicit`；
- 仅公共非静态数据成员；
- 仅非虚函数的基类和函数。

聚合可以有基类，这是 C++17 带给我们的更新。

C++14 又带来了一项放宽。从那时起，聚合可以为非静态数据成员提供等式或花括号初始化器，允许我们直接在聚合中初始化成员，如下面的清单所示：

```cpp
struct Aggregate {
int a = 5;
int b{7};
};
```

## 8.1 C++11：用户提供的 vs. 用户声明的

用户提供的特殊成员和用户声明的特殊成员有什么区别？如果我们只是使用 =default 来保留默认构造函数，则它是用户声明的。一旦我们也提供了实现，则它被称为用户提供的。

```cpp
struct UserProvided {
UserProvided()
{ /* ... */ }
};

struct UserDeclared {
UserDeclared() = default;
};
```

## 8.2 指定初始化器

现在我们重申了什么是聚合，让我们来谈谈 C++20 做的一个有趣的更改。在某种程度上，指定初始化器是 C 兼容性修复，用于 C 和 C++ 一直存在差异的领域。

请看下面的示例：

```cpp
struct Point {
    int y;
    int x;
    int z;
};
const Point p1{3, 0, 4};
```

在这个示例中，Point 是一个聚合。我们可以使用花括号初始化来初始化它，如 p1 所示。清单 8.3 将 Point 的定义和 p1 的声明与初始化放得很近，但在实际代码中，这种局部性很少见。现在想象一下，Point 定义在头文件中，而你只遇到了 p1。你能说出哪个值初始化了哪个成员吗？或者更准确地说，p1 中 y 的值是多少？所有认为是 0 的人，请再看一眼代码。我骗了你！我没有按通常的 x、y、z 顺序声明成员，而是使用了 y、x、z。为什么？因为我可以，而且这种事情在现实生活中会发生。我的观点是，仅通过查看提供的初始化，我们无法知道初始化了什么。在技术上，类也是如此，但我们通常使用构造函数，并可以修复成员的初始化顺序。

那我们能做什么呢。编写编码指南是一步，但并不十分有帮助。清单 8.3 的示例只是一个自然假设未得到满足的例子。还有成百上千个这样的例子。

### 8.2.1 C 中的指定初始化器

对于所有曾经用 C 编程的人来说，你们知道一个解决方案。C 为结构体提供了指定初始化器。在那里我们可以写如下内容：

```cpp
struct Point {
    int y;
    int x;
    int z;
};
```





const Point p1{.y = 3, .x = 0, .z = 4};

`.x = 0` 这部分被称为指定初始化器。它让我们能够明确地命名希望初始化的成员。对于所有在想这有什么新内容的人来说，我在我的 C++ 代码中一直都在使用它。编译器将此功能作为编译器扩展提供，但它并不是 C++ 标准的一部分。我记得几年前，我参与一个新的 C++ 项目，几乎一直都在使用指定初始化器，直到遇到一个花了我一段时间才理解的编译错误。新项目中的编译器不支持指定初始化器。嗯，由于那个编译器刚刚上市，名字叫 Clang，我以为其实现不完整。花了我一段时间才明白，GCC 提供的指定初始化器是编译器扩展，并非 C++ 标准的一部分。

### 8.2.2 C++20 中的指定初始化器

好消息是，C++20 为我们带来了 C++ 中的指定初始化器。我在第 225 页的清单 8.4 中分享的示例在 C++20 中无需任何编译器扩展即可工作。对于那些了解它们在 C 中如何工作的人来说，有一些区别，主要是因为 C++ 带有构造函数的对象。

- 全或无。如果我们选择使用指定初始化器来初始化聚合体，那么我们提供的所有值都必须使用指定初始化器语法。
- 指定初始化器必须按照数据成员的声明顺序出现。编译器从左到右对它们进行求值。
- 指定符必须唯一。在 C 中，你可以多次列出相同的指定符，这在 C++ 中似乎没有好处，只会引发诸如该指定符的类型的构造函数被调用多少次等问题。
- 在 C++ 中，我们可以使用花括号或等号初始化，而 C 只允许等号初始化。
- 当我们需要嵌套指定符时，需要使用等号或花括号初始化。

请注意，无论我们是否使用指定初始化器，围绕所有初始化器的花括号都构成花括号初始化，禁止收窄转换。

### 花括号初始化

花括号初始化的一个优点是它在编译时防止收窄转换。这样一来，我们就不会意外丢失精度。第二个特性是它始终执行默认初始化或零初始化。这意味着要么为对象及其子对象调用默认构造函数，要么将其初始化为零或等效值。例如，指针中 0 的等效值是 nullptr。花括号初始化的第三个特性是它防止最令人恼火的语法分析问题。下面是最令人恼火的语法分析问题的一个示例。

```
const Point p1();
```

这里我们看到试图使用圆括号初始化 p1。然而，编译器将其视为一个名为 p1、返回 Point 且不接受任何参数的函数声明。没有办法使用圆括号来表达我们希望对象被默认初始化或零初始化。

在 C 中有效但在 C++ 中无效的一个元素是为数组元素使用指定初始化器。

让我们来看看代码中可以使用的不同形式。我们重用 Point 并添加另一个聚合体 NamedPoint，它包含一个 std::string 和一个 Point。

```
struct Point {
 int y;
 int x = 2;  // Using in-class member initialization
 int z;
 };

 struct NamedPoint {
 std::string name;

 Point pt;
 };

 // Initializing with designated initializers
 const Point p0{3, 0, 4};

 // Initializing all members with designated initializers
 const Point p1{.y = 3, .x = 0, .z = 4};
 const Point p2{.y{3}, .x{0}, .z = 4};

 Initializing a subset with designated initializers
 const Point p3{.y = 3, .z = 4};
 Different order as defined in Point will not compile
 // const Point p4{.x = 0, .y = 3, .z = 4};
 Designated initializers appears more than once, will not compile
 // const Point p5{.y = 3, .ay = 4};
 Nested designated initializers
 const NamedPoint p6{.name = "zero", .pt({.0{}, .z{}})};
 Designated initializers for the outer aggregate
 const NamedPoint p7{.name = "zero", .pt(0, 0, 0)};
```

首先，这次我们为 A 中的成员 x 使用类内成员初始化。我们记得，自 C++14 以来，这对聚合体是允许的。

现在，我们的第一个初始化是 B 中希望最不令人惊讶的 p0。在这里，我们不使用指定初始化器来初始化聚合体。

在 C 中，我们首先使用等号和指定初始化器为 p1 初始化 Point 的所有成员。然而，我们也可以使用花括号初始化，如 p2 所示。混合使用这两种初始化形式也是可能的。

接下来，在 D 中，p3 仅使用指定初始化器初始化其部分成员。如果聚合体为其成员提供默认值，这尤其有帮助。在这种情况下，x 通过类内成员初始化被默认初始化为 2。指定初始化器允许我们省略 x，只初始化所有其他成员。与早期标准相比，这是一个巨大的改进，最终，聚合体的类内成员初始化器变得更加有意义。

在 E 和 F 中，我们看到两个无法编译的示例。在 E 的情况下，指定初始化器的顺序与 Point 中的顺序不匹配。请记住，我选择将 y 放在 x 之前，并保持了此顺序。因此，不幸的是，我们无法使用指定初始化器以我们自然的顺序（无论那是什么）来编写初始化。我们必须与类中的定义顺序匹配。然后 F 说明了一个成员被命名两次的情况。这段代码也无法编译。我个人的看法是，这没什么问题。重复到底意味着什么？因为用户希望 y 为 3 而导致错误的风险是非零的。

最后，在 F 中，我们来看嵌套指定初始化器。因为我们以 `.name` 开始指定初始化，所以也需要为 `pt` 使用它。你可以这样理解：我们初始化 `pt`，然后再次在 `pt` 中使用指定初始化器来仅初始化可用成员的一个子集。当然，我们不需要为 `pt` 使用指定初始化器，正如 F 所示。

### 8.2.3 使用指定初始化器初始化聚合体的子集

拥有新的语言特性总是很棒，但常常会出现这样的问题：这个特性有什么好处，我能用它做什么。在前一节中，我们已经看到它们可以帮助我们使用类内成员初始化器来初始化聚合体。让我们更仔细地看看这意味着什么。我们再次重用前一示例中展示的 `Point` 聚合体，它为其成员 `x` 使用类内成员初始化。在那个前示例中，我们看到了 `p3`，它仅初始化 `y` 和 `z`，将 `x` 留给类内成员初始化值。你可能已经注意到，`p3` 是 `const` 的。如果没有指定初始化器来达到相同的结果，我们必须这样写代码：

```
1 Point p3 {};
2 p3.y = 3;
3 p3.z = 4;
```

我们需要创建 `p3` 的非 const 版本，然后初始化所需的成员。这样一来，我们不仅失去了 const 属性，而且也不再可能将此变量完全作为静态变量创建在全局作用域中，例如。当然，另一个解决方案是保持 const 属性，并通过指定所有成员来复制类内成员初始化的值：

```
1 const Point p3{ 0, 4 };
```

如果我们初始化聚合体的所有成员，我们就能达到与指定初始化器相同的结果，如清单 8.8 所示。因此，只有一个微小的优势。哦，等等！你发现了吗？我当然将 `x` 初始化为 0，但类内成员初始化使用的是 2！现在哪个是正确的？每当我们遇到这样的代码片段时，都不容易判断。在这种情况下，我故意犯了 *错误*。代码会编译通过，但值是错误的。我的观点是，指定初始化器帮助我们仅列出 *所需* 的成员，并让其他成员使用它们的默认值。通过列出指定初始化器，这样的错误可以得到有效减少。

### 8.2.4 在没有类内成员初始化器的情况下使用指定初始化器初始化子集

默认值是一个很好的下一个问题。如果我没有为 x 提供类内成员初始化器的默认值，并且在指定初始化器中省略了该成员，会怎样？像这样：

```
struct Point {
    int y;
    int x;  // No in-class member initializer
    int z;
};

// Initializing a subset with designated initializers
const Point p3{.y = 3, .z = 4};
```

p3 中 x 的值是多少？答案是，由于周围的花括号是花括号，我们正在看花括号初始化，它确保所有未命名的成员都使用默认初始化或零初始化。在这里，我们有一个 int，它是零初始化。即使使用指定初始化器，我们也没有未初始化的成员。未命名成员在初始化后的值是否符合我们的预期是另一个问题。

### 归功于指定初始化器利用返回值优化

> **返回值优化**
> 
> 返回值优化（Return value optimization，RVO）一词指的是编译器的一种旧优化技术。请看下面的示例：



```cpp
struct NonCopyableOrMoveable {
    NonCopyableOrMoveable() = default;
    NonCopyableOrMoveable(const NonCopyableOrMoveable&) = delete;
    NonCopyableOrMoveable(NonCopyableOrMoveable&&) = delete;
    NonCopyableOrMoveable& operator=(const NonCopyableOrMoveable&) = delete;
    NonCopyableOrMoveable& operator=(NonCopyableOrMoveable&&) = delete;
    ~NonCopyableOrMoveable() = default;
};
```

NonCopyableOrMoveable RVO()
{
    return {}; // This is where RVO happens
}

void Use()
{
    // The return-object is created directly at myValue
    auto myValue = RVO();
}

我们有一个名为 NonCopyableOrMoveable 的结构体，正如其名称所示，它既不可复制也不可移动，因为我们删除了所需的特殊成员。然而，这段代码可以正常编译。原因是编译器执行了一项优化。编译器没有在函数 RVO 的栈上创建返回对象，而是在返回对象被赋值的位置直接创建它。这样就为我们节省了一次可能代价高昂的赋值操作。自 C++17 起，此项优化是强制性的。

我们可以利用指定初始化器在返回语句中创建对象，从而获得 RVO 的优势，如 所示。

```cpp
Point GetThePoint()
{
    return {.y = 3, .z = 4};
}
```

另一种应用场景是将元素推入 `std::vector` 或其他 STL 容器时。

```cpp
auto GetVectorOfPoints()
{
    std::vector<Point> points{};

    points.emplace_back(Point{.y = 5, .z = 6});

    return points;
}
```

4 中的模式与返回语句中的相同。得益于指定初始化器，我们可以直接在 `emplace_back` 调用中仅初始化对象的部分成员来创建该对象。

另一个优势是可读性。通过显式命名成员及其值，代码可以变得更易读且更不容易出错。

### 8.2.5 C++ 中的具名参数：带有指定初始化器的聚合体

我们之前看到，借助指定初始化器，可以用单条语句创建并初始化聚合体，这种优势不仅适用于 const 对象，还有更多好处。此前，我只讨论了对象的 const，但实际上有更多场景中，用单条语句创建对象是有益的。

请考虑以下 `FileAccess` 函数，它可以打开文件进行写入或仅读取，并可以关闭文件：

```cpp
void FileAccess(bool open, bool close, bool readonly);
void Use()
{
    FileAccess(true, false, true);
}
```

在清单 8.13 中，连同该函数，我们通过 Use 看到了调用该函数的样子。我怀疑是否有人能分辨哪个 bool 对应什么含义，以及这些值是否合理。请设想一个代码审查场景，你需要审查这段代码并批准其用于生产。有些编码风格要求你将参数名作为注释写在值旁边。LLVM 就是如此。使用代码则如下所示：

```cpp
FileAccess(/*open*/ true, /*close*/ false, /*readonly*/ true);
```

编译器会忽略注释。注释可能会随着时间的推移而变得错误。维护所有调用点并确保其中的参数注释仍然反映当前情况是困难的。对我来说，阅读如前面的清单所示的此类内联注释很困难，但这可能只是因为我不习惯这种风格。更重要的是，注释可能会随着时间的推移而变得错误。

如果我们不提供三个各自的 bool 类型参数，而是提供一个名为 FileAccessParameters 的聚合体，将所有参数作为其成员，那会怎样？然后 FileAccess 将该聚合体作为参数，如下所示：

```cpp
struct FileAccessParameters {
    bool open;
    bool close;
    bool readonly;
};
void FileAccess(const FileAccessParameters& params);
```

在调用方，我们当然可以直接传递一个作为函数参数创建的临时 FileAccessParameters 对象。这样一来，我们并没有获得任何好处。不过，现在我们可以在创建对象时使用指定初始化器。以下是此版本：

```cpp
FileAccess({.open = true, .close = false, .readonly = true});
```

代码变得清晰明了。代码中没有可能出错的不必要注释。将聚合体作为函数参数并配合指定初始化器使用，可以被视为 C++ 中具名参数的“穷人方案”。

带有指定初始化器的聚合体可以是为函数建模可选参数的一种不错方式。与默认参数不同，默认参数总是需要从左到右填充，无论我们是否想要设置第一个参数，我们都可以像之前看到的那样省略聚合体的成员。这在某些情况下增加了灵活性。

对于参数数量较多的情况，我认为带有指定初始化器的聚合体是一个不错的选择。不过，我也想在此指出，到处使用强类型而非 bool 可以进一步提高代码的健壮性。

### 8.2.6 重载决议与指定初始化器

C++ 具有而 C 没有的另一个元素是重载决议。当我们有一个接受聚合体的函数，并且决定只使用花括号而不显式指定类型时，就会发生这种情况。以下示例说明了这种情况：

```cpp
struct Point2D {
    int X;  // Note that this is a capital X
    int y;
};

// Two functions which overload
void Add(const Point& p, int v);
void Add(const Point2D& p, int v);

void Use() {
    Add({.X = 3, .y = 4}, 3);  // Fine, selects Point2D
    Add({.y = 4, .x = 3}, 3);  // Fine, selects Point

    // Will not compile as solely .y is ambiguous
    // Add({.y = 4}, 3);
}
```

此处 Point 之前已定义，包含三个成员 y、x、z。两个 Add [A] 函数分别用于 Point 或新的聚合体 Point2D。后者使用大写 X [A]。如果我们现在使用如 [B] 和 [C] 所示的三种不同方式调用 Add，它们都能正常工作，因为有 X 和 x 的区别。这有助于编译器解析我们所指的类型。如果没有这种区别，重载将是歧义的，正如 [C] 所说明的那样。仅使用 .y（作为指定初始化器是有效的），编译器在调用 Add 时会将 Point 和 Point2D 都视为可能的创建类型。这是编译器无法解决的歧义。简化来说，如果我们通过查看初始化就能区分所指的类型，编译器也能做到。

出现这种行为的原因是，在重载决议期间，指定符的顺序无关紧要。这就是为什么以 .x=3, .y=4 开始并不能帮助我们告诉编译器我们希望创建一个 Point2D。

## 8.3 聚合体的直接初始化

C++20 使初始化更加一致，尽管这仍然是一个可以轻易填满整本书的 C++ 话题。自 C++11 起，除了圆括号外，我们还拥有用于许多情况的花括号初始化。自那时起，关于应该使用哪种方式以及哪种方式最好，始终存在争论。有点遗憾的是，花括号初始化也被称为统一初始化。当时的梦想是为程序员提供一种仅有的初始化形式，它取代所有其他形式且可以统一使用。结果证明这只是一个梦想。

### 8.3.1 初始化形式：花括号或圆括号初始化

花括号初始化的好处是防止缩窄转换并执行默认或零初始化。但它也有一些缺点。以下是一个常见的例子：

- `std::vector<int> v1(35);` [A] 使用圆括号
- `std::vector<int> v2(35);` [B] 使用花括号

在示例中，我们看到在 [A] 中尝试使用圆括号初始化 `std::vector`，在 [B] 中使用花括号。第一种初始化创建一个包含 35 个元素（全部设置为零）的 `std::vector`。第二种形式创建一个包含 1 个元素（值为 35）的 `std::vector`。我们可以得出结论，对于示例程序流程来说，这是一个小缺陷。原因是花括号初始化也被称为列表初始化。它能够触发一个构造函数，从而导致 `std::initializer_list`。`std::vector` 只是其中一个例子，这种情况会导致巨大的混淆，并且难以看清。

还有一个稍微更微妙的情况。我们已经操作过 Point 聚合体了。现在假设我们想要创建一个指向 Point 的 unique_ptr。作为知识渊博的程序员，我们都知道应该始终使用 `std::make_unique`。好吧，这对你来说可能有点无聊，请再跟我走一分钟。以下是我相信你们都熟悉并写过几十遍的代码：

```cpp
auto pt = std::make_unique<Point>(4, 5);
```

现在的问题是，不是它做什么，而是它是否能编译？不要去找缺少的分号之类的东西。C++ 语法是正确的。然而，你心爱的编译器在 pre-C++20 模式下给出的答案是一条不错但难以阅读的错误消息：

In file included from <source>:1:
include/c++/v1/memory:2799:32: error: no matching constructor
for initialization of 'Point'
return unique_ptr<Tp>(new
    _Tp(_VSTD::forward<_Args>(__args)...)))
    ^
<source>:11:18: note: in instantiation of function template
specialization 'std::make_unique<Point, int, int>' requested
here
auto pt = std::make_unique<Point>(4, 5);
^
<source>:3:8: note: candidate constructor (the implicit copy
constructor) not viable: requires 1 argument, but 2 were provided
struct Point {
^



多次回想自己哪里做错了，这让我困惑不已。造成此错误的原因是，在内部初始化 Point 时，make_unique 使用圆括号来初始化新创建的对象。你可以将其简化为以下代码行：

```
const auto* pt = new Point(4, 5);
```

问题在于，C++17 及更早版本的规则不允许对聚合体初始化使用圆括号，而这里正好是一个聚合体。初始化列表缺少圆括号，使得难以轻松编写泛型完美转发函数。

> # 泛型完美转发
> 
> 如果你希望在 C++17 之前编写泛型完美转发函数，可以在 constexpr if 中使用 std::is_constructible。在 true 分支中可以使用圆括号，在 false 分支中则使用花括号。然而，缺点是现在很难判断调用的是哪个构造函数，是常规构造函数还是接受 std::initializer_list 的构造函数。

我见过一些案例，人们错误地根据该消息得出结论，认为应该为其类型提供构造函数。这虽然有效，但原因不对。带有用户提供构造函数的类型不再是聚合体。

C++20 增加了对带圆括号列表的聚合体初始化的支持，使得 Listing 8.21 中的代码无需额外调整即可工作。它确实几乎像带花括号的初始化列表一样初始化聚合体。唯一例外是允许收窄转换。我们可以说，圆括号初始化的行为保持不变。我们只是获得了更多可以使用它的地方。话虽如此，最令人困惑的声明解析问题在 C++20 中仍然存在。

在 Listing 8.22 中，你可以看到 C++20 中不同初始化形式及其结果的概述。

```cpp
struct Point {
    int y;
    int x;
    int z;
};

struct Nested {
    int i;
    Point pt;
};

struct LifeTimeExtension {
    int&& r;  // Notice the r-value reference
};

// Initialization of an aggregate
Point bPt{2, 3, 5};
Point Pt({2, 3, 5});  // Since C++20

// Initialization of an array
int bArray[]{2, 3, 5};
int pArray[]{2, 3, 5};  // Since C++20

Nested bNested{
    9,
    {3, 4, 5};  // Initialization of nested aggregate with nested braces
// Nested pNested(9, {3, 4, 5});  // Nested parentheses are a different thing

Point bDesignated{.y = 3};  // Designated initializers works
// Point pDesignated(.y=3);  // Designated initializers are not supported

// Point bBorrowing{3.5};  // Does not allow narrowing
Point pNarrowing(3.5);  // Allows narrowing
```

| Code | Label | Description |
|------|-------|-------------|
| `Point bValueInit{};` | L | 默认或零初始化 |
| `Point pValueInit();` | M | 仍然是函数声明 |
| | A | 内置类型的初始化 |
| `int bBuiltIn(4);` | | |
| `int pBuiltIn();` | | |
| `LifeTimeExtension bTemporary(4);` | O | 正常 |
| `LifeTimeExtension pTemporary(4);` | P | 悬空引用 |

### 8.3.2 带用户声明构造函数的聚合体

本章开头我们看到了 C++20 中聚合体的定义，因此你可能会好奇本小节。细心的读者已经注意到，在 C++20 中，带有用户声明构造函数的结构体或类，以及联合体，不再符合聚合体的条件。这里我们面临一个破坏性变更。在 C++17 中，带有用户声明构造函数的类、结构体和联合体曾被归类为聚合体。请参考以下代码，并记住我们讨论的是 C++17 以及你现有的代码库：

```cpp
struct NotDefaultConstructible {
    int x;
    // A Prevent default construction
    NotDefaultConstructible() = delete;
};
```

结构体 NotDefaultConstructible 通过其名称和 A 中的已删除默认构造函数向我们表明，此类型的对象不可默认构造。这里名称与行为保持一致。编写此类代码的一个原因是，防止用户在栈上创建未初始化的对象，打算稍后再正确初始化对象。然而，随后某些值被遗忘，你会花上一天或更多时间去追踪一个非常奇怪的 bug，其行为会随栈上的随机值而略有变化。这可不是时间的合理利用。经过这样的追踪后，我们提出了 NotDefaultConstructible。在现实中，我们无法将所有类型都命名为这个名字，但我在这里稍微夸张一下。比类型名称更重要的是 4 中的已删除默认构造函数。以下是在栈上创建 NotDefaultConstructible 类型对象而不显式初始化 x 的两种尝试。看看它，并回答问题：你认为它的作用是什么？

```
1 // NotDefaultConstructible ndc1;  This statement does not compile
2     as intended
3
4   What do you think does this statement does?
5   NotDefaultConstructible ndc2();
```

举手吧，谁认为 ndc2 理应不应编译通过？我们竭尽全力让它在编译时失败，还可能出什么问题呢？嗯，根据 C++17 中聚合体的规则，带花括号的初始化找到了一种方式来默认初始化 ndc2。但是，你可能会说，总有 C++98 的技巧，将特殊成员设为私有。下面的代码现在肯定不编译了，对吧？

```
1 struct NotDefaultConstructible {
2   int x;
3
4 private:
5   // Prevent default construction
6   NotDefaultConstructible() = delete;
7 };
8
9 // NotDefaultConstructible ndc1;  This statement does not compile
10    as intended
11
12   What do you think does this statement does?
13   NotDefaultConstructible ndc2();
```

好吧，你真的认为它不编译，还是说这更像是一种愿望？是后者。即使带有已删除的私有构造函数，6 也会初始化 ndc2。你问为什么？因为在 C++17 中，聚合体的带花括号初始化可以绕过已删除的构造函数。我就不赘述全部规则了。就当我说的没错。情况就是如此。类型名称对编译器无关紧要这一点是公认的，但我们尝试删除默认构造函数，对圆括号有效而对带花括号的初始化无效，这实在令人遗憾。这种 C++17 行为在我之前的培训课上引发了许多惊讶的表情或笑声。

这种行为尤其不幸，因为曾有声音主张人人都应该使用带花括号的初始化，也称为统一初始化，并且应该始终有效。嗯，从某种角度看，我们可以说它在 C++17 中确实如此。C++20 采取了措施修复了这个奇怪的情况，但这不向后兼容。如果你不小心在代码库中有这样的代码，它将在 C++20 中停止工作，并且你会得到一个编译错误。

C++20 的行为使两种初始化形式产生相同的结果，这更加一致。此外，C++20 缩小了圆括号与带花括号初始化之间的差距。其做法是，NotDefaultConstructible 类型在 C++20 中不再是聚合体。

## 8.4 聚合体的类模板参数推断

CTAD 是 C++17 引入的一项功能，它使编译器能够像推断函数模板参数一样推断类模板参数。在下面的示例中，我们可以创建一个 std::vector 而无需自己指定向量的类型。编译器会从用于初始化 std::vector 的参数中推断类型：

```
1  Using std::vector without specifying a type
2  const std::vector a{2, 3, 4};
```

想象一下，你正在从 C++ 代码中使用 POSIX 函数。假设我们想使用 open 打开一个文件。open 调用可能因各种原因失败，包括文件不存在，或进程没有权限打开它。所有这些情况都通过返回值来指示，如果 open 调用失败则返回 -1，否则返回有效的文件描述符。如果 open 调用失败，有些情况下我们想知道确切原因。如果是这样，我们需要检查全局变量



errno。自 C++11 起，errno 是线程安全的，这减少了多线程程序中的问题数量。

但是，如果我们不想在代码库中到处使用 POSIX API，那么如何将结果和调用栈上当时的 errno 值一起传递上去呢？假设我们想创建一个名为 Open 的抽象函数，在 POSIX 平台上调用 open。Open 返回类型的一种方法是提供一个聚合体，包含一个 errno 条目和一个保存实际返回值的条目。我们将这个聚合体称为 ReturnCode。

```cpp
struct ReturnCode {
    int ReturnCode;
    int err;
};

auto Open(std::string_view fileName)
{
    return ReturnCode(open(fileName.data()), errno);
}
```

看起来不错。既然我们已经为 POSIX open 创建了抽象，那么让我们再为 read 创建一个。read 的接口与 close 非常相似，只是它接受一个文件描述符而不是文件名，以及一个用于读取数据的缓冲区。哦，还有一个细微的区别：open 的返回类型是 ssize_t，而不是 int。两者的大小可能不同。为了在此处保持类型安全，我们需要为 read 创建另一个聚合体。如果我们继续看，例如 lseek，我们会发现另一个返回类型 off_t。当然，我们可以为每个函数创建一个新的聚合体，但更通用的方法会更好。让我们将 ReturnCode 中的返回值设为类型模板参数，并据此将 ReturnCode 变为一个模板。更改很简单：

```cpp
template<typename T>
struct ReturnCode {
    T returncode;   // Make the return code's type generic
    int err;
};
```

```cpp
auto Open(std::string_view fileName)
{
  // We need to specify the type of the template parameter
  return ReturnCode<int>{open(fileName.data()), errno};
}
```

虽然更改本身很简单，但你可以在第 242 页的清单 8.28 中看到另一个更改。我们现在需要指定该模板参数的类型。如果不这样做，我们会从编译器得到以下错误：

```
<source>:18:10: error: no viable constructor or deduction guide
for deduction of template arguments of 'ReturnCode'
return ReturnCode(open(fileName), errno);
^
<source>:10:8: note: candidate function template not viable:
requires 1 argument, but 2 were provided
struct ReturnCode {
^
<source>:10:8: note: candidate function template not viable:
requires 0 arguments, but 2 were provided
1 error generated.
ASM generation compiler returned: 1
```

显式指定类型当然是一种方法，但如果我们在编写泛型代码，而该类型可能随平台的 open 等价物而变化，那么在包装器中命名类型并不是我想要的。我们在寻找一个简单的解决方案，所以不使用 decltype。这是 CTAD 适用的场景。我们可以编写自己的所谓推导指南，告诉编译器如何推导类型。在错误消息中，我们看到编译器已经提到了推导指南。这有助于编译器做与处理函数模板时完全相同的事情。在那里，编译器可以自行推导函数模板参数。对于简单情况和类，编译器可以生成所谓的隐式推导指南。这使我们作为用户更加容易。大多数开箱即用。然而，在此例中，我们有一个聚合体，而 C++17 中的 CTAD 仅自动适用于类：以下是带有用户提供的推导指南的 C++17 版本：

```cpp
template<typename T>
struct ReturnCode {
  T returncode;
  int err;
};

// Deduction guide
template<typename T>
ReturnCode(T, int) -> ReturnCode<T>;

auto Open(std::string_view fileName)
{
  // Works without specifying a type
  return ReturnCode(open(fileName.data()), errno);
}
```

如你在 4 中所见，我们现在可以省略类型。这使得整个构造更加通用。

## 8.3 C++17：类模板参数推导指南

推导指南告诉编译器如何实例化类模板。它是编译器需要执行的类模板参数推导的提示，就像 C++17 之前对函数模板参数所做的那样。语法是
`TypeName(Parameters) -> TypeName<Parameters>`

> 我省略了模板头以使其更易读。你可以将其读作带有后置返回类型的函数声明。或者，你可以将第一部分视为类的构造函数，它告诉箭头如何实例化该类，前提是构造函数按该顺序调用一组参数。

然而，我们需要编写这个显式推导指南这一事实与类不同。让我们尝试一个练习。假设我们不使用聚合体，而是使用一个带有私有成员的类，并提供一个构造函数。为了完整起见，我们还提供现在必要的访问函数：

```cpp
template<typename T>
struct ReturnCode {
  ReturnCode(T t, int e)
    : returnCode(t)
    , err(e)
  {}

  auto GetReturnCode() const { return returnCode; }
  int GetErrno() const { return err; }

private:
  T returnCode;
  int err;
};

auto Open(std::string_view fileName)
{
  // Works without specifying a type
  return ReturnCode(open(fileName.data()), errno);
}
```

我们付出所有努力，编译器的回报是它现在为建模为类的 ReturnCode 版本生成了一个隐式推导指南。你不能说所有这些努力都没有回报！但你可以说，为了让编译器现在免费提供支持，我们不得不更改整个设计，这简直是疯狂。嗯，所呈现的两种方法是我们在 C++17 中拥有的选项。与类版本相比，提供显式推导指南似乎是一个更好的选择。如果没有这种情况，可能没有人会抱怨或为我们必须为该推导指南编写的两行代码而苦恼。还有另一个论点：少即是多，我们能转移给编译器的代码越多，就需要维护的代码就越少，代码中携带的错误就越少。如果你考虑未来的维护、错误修复等等，这大有裨益。让编译器为我们生成这些是一件好事，而这正是我们现在在 C++20 中可以获得的。以下是 C++20 版本，再次使用聚合体。

```cpp
template <typename T>
struct ReturnCode {
    T returnCode;
    int err;
};

auto Open(std::string_view fileName)
{
    return ReturnCode(open(fileName.data()), errno);
}
```

它看起来与我们之前看到的带有推导指南的初始版本完全一样，只不过这次编译器为我们提供了一个隐式推导指南，就像它对类所做的那样。

### 要点速览

- C++ 指定初始化器与 C 中可用的略有不同。
- 指定初始化器帮助我们保持变量为 const，并通过使用现有的类内成员初始化器作为默认值来减少代码重复。
- 指定初始化器来自带花括号的初始化，这始终为所有没有类内成员初始化器的未命名成员提供默认或零初始化。
- C++ 要求指定初始化器的顺序与聚合体中成员声明的顺序一致。
- 指定初始化器不适用于聚合体的新括号初始化。它们始终必须在外部使用花括号。
- 指定初始化器可用于在 C++ 中模拟命名参数。
- C++17 的推导指南可以帮助我们像函数模板一样省略类模板的类型。在 C++20 中，编译器以相同的方式为类和聚合体生成隐式推导指南。





# 第 9 章

# 作为非类型模板参数的类类型

在本章中，我们将首先回顾什么是 NTTP 以及在之前的标准中我们可以用它们做什么。有了这些知识，我们将探讨 C++20 放宽限制后带来的新应用领域。

## 9.1 非类型模板参数又是什么

C++ 有三种不同的模板参数：

- 类型模板参数
- 非类型模板参数 NTTP
- 模板模板参数

可能最常见的类型是第一种，即类型模板参数。我们在多个地方已经见过它们。例如，在第 1 章第 17 页，我们在 Add 示例开头就使用了它们。我们后来在 §5.6 第 168 页再次使用它们，当时我们构建了自己的日志函数。正如名称所暗示的那样，我们为它们提供类型，并可以稍后使用这些类型。编译器也可以推断参数的类型，例如，在函数模板的情况下。我们在 §8.4 第 241 页看到，自 C++17 起，这对于类也是可能的，而 C++20 增加了对聚合体的支持。

NTTP 是我们提供值作为模板参数的形式。数字是参数化模板的常见方式。下面是一个同时使用类型和非类型模板参数的示例。该示例展示了你可能从标准库中知道的 std::array 的简短版本。

```cpp
template<typename T,
         size_t N>
struct Array {
    T data[N];
};

Array<int,
     5> myArray{};
```

![](img/bbaff37bce544830ce49dff9e08d5e59_250_0.png)

此示例展示了一个类模板 Array，它接受一个类型和一个非类型模板参数。Array 使用这两个参数来创建类型为 T、大小为 N 的数组。在 ① 中，我们将 int 作为类型参数传递。这里我们只能传递类型。然后在 ② 中，我们将 5 作为 NTTP 传递。正如我们所见，这是一个值，或者更准确地说，是一个常量。由于模板在编译时实例化，我们传递给它们的所有参数都必须在编译时已知。

由于本章不需要模板模板参数，我在此处跳过对它们的解释。

## 9.2 作为非类型模板参数的类类型的要求

NTTP 总是需要是某种常量。在 C++20 之前，我们可以使用整型或枚举类型。两者都是编译时已知的值。指向对象的指针或指向函数的指针也是允许的。这些对象及其指针在编译时已知。我们也可以传递对象或函数的引用。

对于第一种情况，对象必须具有静态存储持续时间。`std::nullptr_t` 也是允许的。在 C++20 之前，缺失的形式是浮点数和类。

限制的原因是编译器需要比较两个模板实例化并确定它们是否相等。

随着时间的推移和技术的改进，现在对编译器厂商来说，在类模板名称中编码浮点数是可行的。对我们程序员来说，这意味着我们现在可以像以前使用 `int` 一样使用浮点数作为 NTTP。

多年来保留的一个原因是识别两个模板参数何时等效。这种等效性是识别两个模板实例化是否相同所必需的。对于整数，这种相等性很简单，与浮点数相比。如果两个整数具有相同的值，则它们相等。整数的相同值也始终意味着相同的位模式。对于浮点数则不同。差异从浮点数可以表示的正零和负零开始。此外，浮点数是近似值。在某些情况下，如果以不同方式计算值，则值会略有不同。例如：

```
0.6 - 0.2 ≠ 0.4
```

此外，浮点数可以表示无穷大和 NaN。复杂的地方在于，不存在一个表示 NaN 的单一值。多个值可以表示 NaN。另一方面，无穷大可以是正或负，因此是两个不同的值。

浮点数的所有这些属性使得将其用作模板参数，并就两个模板实例化是否相等获得一致答案变得困难。一个例子是数字零，它可以是正或负。假设你的应用程序根据符号推导出一个操作，那么符号很重要，即使对于数字零也是如此。

在 C++ 中，浮点数模板参数的定义现在是：如果两个模板参数的值相同，则被视为等效。在这里，值意味着位模式。以下是代码中的一些示例：

```cpp
template<double x>
struct A; // A type which uses double as NTTP

// Different bit pattern results in different type
static_assert(not std::is_same_v<A<+0.6 - 0.2>, A<0.4>>);

// Different bit pattern results in different type
static_assert(not std::is_same_v<A<+0.0>, A<-0.0>>);

static_assert(+0.0 == -0.0); // IEEE 754 says they are equal

// Same bit pattern
static_assert(std::is_same_v<A<0.1 + 0.1>, A<0.2>>);
```

在顶部的 4 中，我们声明一个用于比较的模板类型。在 5 中，我们看到同样的示例，其中 0.6 – 0.2 不等于 0.4。static_assert 与应用于我们的模板类型 A 的 std::is_same 一起验证了这一点。对于 6 中的负零和正零也是如此。它们具有不同的位模式和值。我们正在看一些可能会让你们有些人感到惊讶的东西，因为电气和电子工程师学会（IEEE）标准定义 –0.0 == +0.0，正如我们在 6 中看到的那样。最后，在 7 中，我们看到如果两个计算产生相同的值，并且因此具有相同的位模式，则它们被视为相同。

在将浮点类型用作 NTTP 时请牢记这一点。

## 9.3 类类型作为非类型模板参数

现在我们可以将类类型作为 NTTP 了，让我们看看可以用它们做哪些漂亮的新事情。我们需要一个字面类型，或者在我们的例子中，更恰当地说，一个字面类。如果一个类具有以下特征，则它是字面类：

- 一个 constexpr 析构函数。自 C++20 起，隐式析构函数是 constexpr；
- 至少一个不是拷贝或移动构造函数的 constexpr 构造函数。没有构造函数的闭包类型或聚合体也是可能的；
- 仅具有非 volatile 非静态数据成员和基类，且这些成员和基类都是字面类型。

我们可以通过例如一个包含 char 数组并具有 constexpr 构造函数来初始化该数组的类来满足这些要求。如下所示：

```cpp
struct fixed_string {
char data[5];
constexpr fixed_string(const char* str)
{
std::copy_n(str, 5, data);
}
};
```

类型 fixed_string 是一个字面类类型。然而，我们可以说 fixed_string 是一个相当无用的类型。如所示，数组的大小是固定的。构造函数接受参数的方式不允许我们检查提供的字符串是否小于我们的 5 个字符数组。虽然这是一个字面类的示例，但结果相当无用且不安全。

### 9.3.1 首次接触作为 NTTP 的类类型

为了使 fixed_string 可用，我们需要将类型本身设为模板。我们仍然可以提供一个作为字面类的类模板作为 NTTP。这仍然在规则范围内。这个版本怎么样：

```cpp
template<typename CharT, std::size_t N>
struct fixed_string {
CharT data[N];
constexpr fixed_string(const CharT (&str)[N])
{
std::copy_n(str, N, data);
}
};
```

这看起来好多了。我们的 fixed_string 现在，得益于编译器，推断了我们在构造函数中传递的数组的类型和大小。fixed_string 的一个潜在初始化可以是这样：

```cpp
fixed_string fs{"Hello, C++20"};
```

得益于 CTAD，我们在 §8.4 第 241 页了解过，我们不需要更多代码。编译器会弄清楚如何实例化 fixed_string 对象。

现在我们有了基准。让我们看看新部分，并将 fixed_string 作为 NTTP 传递给模板。我们使用一个名为 FixStringContainer 的类模板，它接受一个 fixed_string 并包含一个名为 print 的方法。猜猜看？这个方法打印字符串的内容。如下所示：

```cpp
template<fixed_string Str>  // Here we have a NTTP
struct FixedStringContainer {
    void print() {
        std::cout << Str.data << '\n';  // Use Str
    }
};

void Use() {
    // 1 We can instantiate the template with a string
    FixedStringContainer<"Hello, C++20"> fc{};
    fc.print(); // 2 For those who believe it only if they see it
}
```

在 4 中，我们看到一个 NTTP。而且第一次，这个 NTTP 是一个类。我们可以在 FixStringContainer 中使用 Str，这个 NTTP，就像使用任何其他 NTTP 一样。Str 就像是一个存在于 FixStringContainer 内部的变量。

我们可以直接创建 FixStringContainer 类型的对象，如 1 所示。在尖括号之间看到一个字符串可能很不熟悉。最后，在 2 中，print 函数被调用，打印字符串。现在这展示了编译时和运行时的有趣混合。虽然 NTTP Str 在编译时提供，但我们稍后在运行时通过 print 访问其内容。





在转到 fixed_string 的实际应用示例之前，我先简要谈谈编译时数据。

### 9.3.2 我们有哪些编译时数据

我经常被问到为什么要将事物声明为 constexpr。提问者都是了解并掌握了 constexpr 基础的人。他们知道编译器可以在某些位置在编译时求值构造函数，并据此在编译时构建整个实体。问题不在于这些细节，人们询问的是在哪里应用 constexpr。有人说，如果一切都是 constexpr 且编译器在编译时对其求值，我们就永远不需要运行该程序。我们已经有答案了。完全正确。我们永远不会遇到这种情况。这就是为什么人们在寻找 constexpr 有意义的应用场景。

在寻找可以有意义地应用 constexpr 的位置时，我们通常最终会得到宏的类型安全替代品。常量计算是另一个例子。有时这会导致整个对象在编译时被创建。根据我的经验，人们似乎经常忽略的一点是，我们代码中存在的所有数据，有时这些数据直接就在那里。无需计算。我们已经见过多个这样的案例。第 5 章第 145 页中的所有格式字符串都是可在编译时使用的数据的示例。让我们以增值的方式使用这些数据。

## 9.4 带格式说明符数量检查的格式函数构建

长期以来，我一直想要一个类型安全的格式或打印函数，它在编译时检查提供的格式说明符数量是否与参数数量匹配。我希望与你一起构建这样的函数。

为什么要在编译时？因为编译时是最佳位置！在运行时，我们需要确保测试用例覆盖打印函数的每一次使用。尽管 std::format 非常出色，但当前设计在运行时进行检查，并通过异常报告错误。我希望尽可能避免异常，而是尽早发现这类错误。

有了 fixed_string，我们已经为静态格式说明符检查打印函数打下了良好的基础。

构建这样的函数需要什么？类似于我们之前看到的 FixStringContainer 以及一个计数标识符的函数。为了使此实现适合本书，我们使用了一些简化。我们假设以百分号开头的 printf 风格标识符。我们进一步定义格式字符串中没有转义序列。根据这些要求，我们可以构建以下类模板 FormatString：

```cpp
template<fixed_string Str> // A Takes the fixed string as NTTP
struct FormatString {
    // B Store the string for easy access
    static constexpr auto fmt = Str;

    // C Use ranges to count all the percent signs.
    static constexpr auto numArgs =
        std::ranges::count(fmt.data(), '%');

    // D For usability provide a conversion operator
    operator const auto*() const { return fmt.data(); }
};
```

在这几行代码中我们有什么？首先，我们在 A 中再次看到作为 NTTP 的 fixed_string。然后，类模板 FormatString 将 fixed_string 的实例作为静态成员以静态 constexpr 变量的形式存储，如 B 所示。针对简化的格式说明符规范，要获取字符串中提供的说明符数量，我们只需计算百分号的数量。还有什么比使用 STL 中的算法更好的选择呢？使用 ranges 听起来也不错吗？好吧，那我们就用它们。如 C 所示，numArgs 用于计算字符串中百分号的数量。

我们还看到一个目前不重要但为了可用性而存在的内容，即转换运算符，如 D 所示。这是一个良好的基础。那么，print 函数长什么样呢？

### 9.4.1 第一个 print 函数

我们的 print 函数必须是一个可变参数函数模板，这毫无疑问。print 将格式字符串作为第一个参数，与往常一样。只不过在我们的情况中，它的类型不是 const char* 而是 FormatString。该格式字符串后面跟着可选参数。为了简化我们的工作，我们使用 Concepts 中的简写函数语法。我们在 §1.9 第 34 页见过这些，并用 auto 声明第一个参数。否则，我们就不得不编写推导 FormatString 的代码。然后在 print 的第一个版本中，我们简单地调用 printf。print 的样子如下

```cpp
void print(auto fmt, const auto&... args)
{
    printf(fmt, args...);
}
```

在清单 9.8 中，我们现在可以看到 FormatString 到 const char* 的转换运算符的使用。没有转换运算符，我们就不得不传递 fmt。使用 print 的方式如下：

```cpp
print(FormatString<"%s, %s">(), "Hello", "C++20");
```

除此之外，到目前为止我们只写了一堆尚未带来任何改进的代码，现在在向 print 传递格式字符串时还要多输入很多内容。这很烦人。改进是好的，但如果带来太多复杂性，就不那么好了。每次都要拼写出创建 FormatString 对象的过程，就是这样的复杂性。因此，在继续其他任何事情之前，让我们先看看是否可以改进这一点。否则，我们的解决方案可能不会被用户接受。

### 9.4.2 优化格式字符串创建

一个明显的解决方案是将 FormatString 的名称缩短为一个或两个字母的类型名。当然可以做到，但很可能与另一个出于同样的缩短需求而创建的类型冲突。不，我们不这么做。名称承载着信息。我们只是不喜欢在调用端看到和输入这些信息。

自 C++11 以来有一个更好的解决方案，并且得益于 C++20 的改进，该解决方案在此可用。我指的是用户定义字面量（UDLs）。_fs 似乎是一个合适的简短 UDL。

## 9.1 C++11：用户定义字面量

自 C++11 起，用户定义字面量允许用用户定义字面量作为后缀来修饰数据。这会导致调用特殊运算符 operator"" _myLiteral，它转换或构造一个对象。它们仅适用于数字或字符等常量。

```cpp
template<fixed_string Str>
constexpr auto operator"" _fs()
{
    return FormatString<Str>{};
}
```

这里我们可以看到，我们再次使用了将类类型作为 NTTP 提供的新能力。对于 UDL _fs，我们定义了一个接受 fixed_string 并返回 auto 的运算符模板。在运算符内部，我们返回一个新的 FormatString 实例，它将 NTTP Str 作为模板参数传入。

```cpp
print("%s, %s"_fs, "Hello", "C++20");
```

这样看起来好多了。长类型名和花括号都不见了。使用 UDL 的解决方案现在看起来像是可以展示给用户的东西。目前为止，很好。接口看起来不错。现在让我们看看如何添加增值部分。

### 9.4.3 检查格式字符串中的说明符数量

有了 FormatString 和 UDL，我们现在有了 _fs，一种创建此类对象的好方法，还有 print，一个可变参数模板，它接受格式参数。有了 FormatString 中的 numArgs，我们也已经拥有了此类对象中格式说明符的计数。是时候使用这些信息了。在编译时进行此类检查，还有什么比 static_assert 更好的选择呢：

```cpp
void print(auto fmt, const auto&... args)
{
    // Use the count of arguments and compare it to the size of the pack
    static_assert(fmt.numArgs == sizeof...(args));
    printf(fmt, args...);
}
```

在 6 中，我们看到一个 static_assert，它使用 FormatString 中的静态成员 numArgs，并将 numArgs 与 print 的参数包中的元素数量进行比较。为什么这个检查有效，而直接传递一个字符串在 static_assert 中却不行？如你所见，fmt 是一个函数参数。你可能也知道，参数永远不是 constexpr。因此它们不能用于 static_assert。然而，我声称第 258 页清单 9.12 中的代码可以编译。代码能够编译的原因是，fmt 看起来像是一个函数参数，好吧，它确实也是，但在 static_assert 中，我们使用的不是参数的运行时值。我们使用的是参数类型的静态成员！这就是这里的区别。你可以将 fmt 的静态成员与类型特征（如 value 或 type）中的静态信息进行比较。多亏了 FormatString 的设计，我们需要的所有信息都存储为静态 constexpr 值。这太棒了！它看起来像函数参数，可以像函数参数一样传递，但它还包含可在 static_assert 中使用的静态数据成员。这种技术并不新鲜。正如我所指出的，它与类型特征相同。很棒的是，我们可以在 C++20 中将这种现有技术与字符串结合。但是，在我过于兴奋之前，让我们继续。

### 9.4.4 检查类型和说明符是否匹配

尽管上一节的成就已经很出色，至少在我看来是这样，但我们还可以做得更多。从 std::format 我们知道，验证给定说明符是否带有匹配类型是可能的。我们的 print 函数也应该有此检查。

我们在这里再次走捷径，以使示例适合本章。编写检查所需的第一件事是一个辅助函数，它知道哪个说明符属于哪个类型。有更好的方法来做到这一点，不需要在单个函数中如此静态地处理，但我在这里将展示的内容能让你了解大致情况。

```cpp
template<typename T, typename U>
```



```
constexpr bool plain_same_v = // Helper type-trait to strip the type
std::is_same_v<std::remove_cvref_t<T>,
std::remove_cvref_t<U>>;
template<typename T>
constexpr static bool match(const char c)
{
switch(c) { // Our specifier to type mapping table
case 'd': return plain_same_v<int, T>;
case 'c': return plain_same_v<char, T>;
case 'f': return plain_same_v<double, T>;
case 's': // Character strings are a bit more difficult
return (plain_same_v<char,
std::remove_all_extents_t<T>> and
std::is_array_v<T>) or
(plain_same_v<char,
std::remove_all_extents_t<T>> and
std::is_pointer_v<T>);
default: return false;
}
}
```

在第 259 页的清单 9.13 中，有一个函数模板，它接受一个类型模板参数和一个 const char 字符作为说明符。类型特征 plain_same_v（在 4 中）是一个辅助工具，它在底层使用 std::is_same_v，但会从类型中移除所有 cv-限定符，因为此时我们只关心不带任何其他限定符的基础类型。如果格式说明符和类型这一对匹配，函数 match 返回 true，否则返回 false。这就是我们可以添加其他说明符-类型映射的地方。std::format 使用类模板进行此检查的方式要灵活得多，但我希望保持此示例简短。

有了这种映射函数后，我们需要一种方法来获取给定索引处的说明符。这是在格式字符串中查找百分号字符。我们再次使用新的 ranges 配合 find 在格式字符串中查找目标。我们在一个循环中执行此操作，次数等于提供的索引。

```cpp
template<int I, typename CharT>
constexpr auto get(const std::span<const CharT>& str)
{
    auto     start = std::begin(str);
    const auto end = std::end(str);

    for(int i = 0; i < I; ++i) {  // Do it I-times
        // Find the next percent sign
        start = std::ranges::find(start, end, '%');
        ++start;  // Without this we see the same percent sign
    }

    return *start;  // Return the format specifier character
}
```

函数 get 同样并无特别之处。我们可以在 C++11 模式下实现 get，将 std::ranges::find 替换为 std::find。

现在我们手头有一些零件，接下来需要的是使用它们的代码。另一个名为 IsMatching 的函数模板，用于检查说明符-类型对是否匹配。

和 C++ 中一贯的情况一样，编写函数 IsMatching 有很多种方法。我将使用带有模板头的 lambda，如第 210 页 §7.4.1 中介绍的，并配合 std::index_sequence。这种组合允许我使用折叠表达式，并为参数包中的每个参数展开 match<Ts>(get<I>(str))。下面是实现：

```cpp
template<typename CharT, typename... Ts>
constexpr bool IsMatching(std::span<const CharT> str)
{
    return [&]<size_t... I>(std::index_sequence<I...>)
    {
        return ((match<Ts>(get<I>(str))) && ...);
    }
    (std::make_index_sequence<sizeof...(Ts)>{});
}
```

![](img/bbaff37bce544830ce49dff9e08d5e59_262_0.png)

图 9.1：递归与折叠表达式，用于查找第一个不匹配的项。

我在这里更喜欢 lambda 方式并使用折叠表达式。或者，我们可以编写一个递归函数，每次拆分一个参数并进行检查。然后参数会从最内层递归向外层进行检查，对于大量参数来说，这比折叠表达式方案耗时更长。在这里，检查实际上会在从最外层到最内层的第一个不匹配元素出现时立即结束。图 9.1 说明了这两种方法。

太棒了，我们拥有所需的所有构建块。我们说明符-类型检查所剩下的就是在 print 中使用这些部分：

```
template<typename... Args>
void print(auto fmt, const Args&... ts)
{
    // Use the count of arguments and compare it to the size of the pack
    static_assert(fmt.numArgs == sizeof...(Args));
}
// cannot pass ts... because that is run-time
static_assert(
    IsMatching<std::decay_t<decltype(fmt.fmt.data[0])>,
    Args...>(fmt.fmt.data));
}
printf(fmt, ts...);
}
```

如你所见，说明符-类型检查是通过第二个 static_assert 完成的。这个 static_assert 有点难读。首先，当我们调用 IsMatching 时，需要获取 fixed_string 的基础类型。但这次，使用 fmt 时，我们手头没有类型。我们需要 decltype 来获取 FormatString 中 fixed_string 第一个元素的类型。然后，我们再次需要从类型中剥离限定符和数组属性。这就是我们在 ➋ 中看到的部分。如果我们满足于例如将 char 作为类型，就可以省略所有这些。然而，我选择使用泛型方法。弄清楚该类型后，我们在 ➌ 中向 IsMatching 提供展开的格式参数包。最后，我们将 fixed_string 数据传递给 IsMatching。之所以必须将展开的格式参数作为非函数参数提供，是因为参数是运行时值。然而，它们的类型不是。请记住，此时关注的是类型，而不是它们的内容。

恭喜，我们有一个 print 函数，它在编译时检查：

- 格式说明符的数量与参数数量匹配；
- 所有格式说明符都与相应提供的参数匹配。

如果搞混了什么，编译器会立即提供帮助。这个解决方案还有另一个好处。我们现在不再需要为每个使用 print 的函数构建测试用例，以检查使用特定参数集调用是否会抛出异常。得益于编译时部分，每次使用 print 时，所有内容都会在每个位置自动检查。编译器在实例化 print 时必须这样做。当然，这并不意味着你应该停止编写单元测试。

### 9.4.5 启用更多用例并防止错误

目前为止我们拥有的非常出色。不过，在更大的项目中，可能需要提供来自例如 char 缓冲区的格式字符串，或者有人尝试用 const char* 调用 print。使用当前实现，这两种情况都可能导致难以解释的编译错误。让我们改进这一点。我们先从较简单的一个开始，为 char 缓冲区提供 print。当格式字符串在运行时创建时，这很有用。

```
void print(char* s, const auto&... ts)
{
```

```cpp
printf(s, ts...);
}
```

这里没有什么特别的。我们只是为 print 提供一个重载，同样是一个可变参数模板，将所有数据直接传递给 printf。需要简要考虑的部分是，对于那个 print 重载，我们接受什么类型的格式字符串？如你在第 263 页的清单 9.17 中已经看到的，print 接受一个 char*。此时我们假设所有在运行时创建的格式字符串都不是 const。

下一步是为人们忘记添加 _f/s 或我们的 UDL 的情况实现另一个重载。我们希望通过有用的错误消息来防止这些意外。下面是我选择的实现。

```cpp
// Helper, returns always false
template<typename...>
constexpr bool always_false_v = false;

template<typename... Ts>
void print(const char* s, const Ts&...)
{
    // Use the helper to trigger the assert whenever this template is instantiated
    static_assert(always_false_v<Ts...>, "Please use _fs");
}
```

在 4 中，我们看到一个辅助变量模板 always_false_v，我真希望 STL 中有它。always_false_v 确保无论我们向其传递什么类型的模板参数，该变量始终设置为 false。我知道这听起来有点疯狂。我们马上就会看到 always_false_v 的用法。

这个 print 重载，同样是一个可变参数模板，接受 const char* 作为格式参数。这个重载的函体只包含一个 static_assert，它告知用户将 UDL 添加到他们的常量格式字符串中。在这个 static_assert 中，我们也看到了我们的 always_false_v 辅助工具，可变参数包被传递给它。我们在这里需要 always_false_v，因为否则，即使编译器只是解析包含这个 print 的文件，static_assert 也会始终触发。always_false_v 确保 static_assert 仅在 print 获得



instantiated. 我们需要在此处创建一个类型依赖，这正是 always_false_v 所做的。

这就完成了！我们现在手头有一个打印函数，它可以在编译时检查格式说明符是否与提供的类型匹配，以及格式说明符的数量是否与提供的参数数量匹配。

> **速查笔记**
>
> - C++20 中的 NTPP 限制较少。我们可以将字面类类型以及浮点数作为 NTPP 传递。
> - 字面类与 UDL 共同允许我们创建作为 NTPP 传递的编译时字符串。
> - 作为 NTPP 的浮点类型按位进行相等性比较。

# 第 10 章

# 新增 STL 元素

本章将介绍 C++20 带来的各种较小的库改进。我们将看到可靠的方法，在不改变底层位表示的情况下将一种类型按位转换为另一种类型；一种现代的方式来检索源位置信息，取代我们大多数人习惯使用的 __FUNCTION__ 和 __LINE__ 的旧方式；当我们想知道某个键是否存在时，容器的一个不错的改进；以及对 std::string 的增补，终于允许我们检查一个字符串是否以另一个字符串开头或结尾。

## 10.1 bit_cast：重新解释你的对象

使用底层代码时，我们常常需要将一种类型按位转换为另一种类型，而不改变底层的位表示。一个示例是网络数据的序列化，数据以字节流形式传入，我们需要将数据转换回对象，或者反之亦然。我们有时也需要将一种类型转换为另一种类型。展示 float 的位表示就是一个示例。在那里，我们将 float 转换为 int 来显示底层表示。以下清单展示了 C++20 之前我们可用的选项：

```
float pi = 3.14f;

uint32_t a = static_cast<uint32_t>(pi);  ① Does not do what we want
//uint32_t b = reinterpret_cast<uint32_t>(pi);  ② Does not compile
// Uses type-punning, can result in UB
uint32_t c = *reinterpret_cast<uint32_t*>(&pi);

union FloatOrInt {
    float f;
    uint32_t i;
};

FloatOrInt u(pi);

uint32_t d = u.i;  ③ A lot of code just for a simple cast

uint32_t f();
memcpy(&f, &pi, sizeof(f));  ④ Copying the value
```

乍一看，它们都看起来不错。我们从工具箱中最安全的转换开始，即 ① 中的 static_cast。看起来不错的东西在这里并不能按我们想要的方式工作。static_cast 执行从 float 到 int 的正确转换，在此例中，这意味着转换后 a 包含值 3，而不是 pi 的浮点表示。

接下来的合理选择是 ②，其中使用 reinterpret_cast 将一个值转换为另一个值。然而，这段代码甚至无法编译，因为在此处使用 reinterpret_cast 是无效的。

这引出了尝试 ③，其中我们对 pi 的指针使用 reinterpret_cast，然后解引用结果。不好的地方是，这种方法似乎有效。然而，取决于编译器和编译器的优化级别，结果可能不是我们想要的。在这种情况下，我们看到了类型擅自使用，即通过另一种类型的指针对一种类型的指针进行别名。编译器可能会将其优化掉，最终我们会得到一个意外的结果。如果警告级别足够高，编译器确实会对此发出警告。

是的，在 C++ 中以可靠的方式完成这项任务很难。那么，让我们来看看方法 ④，即需要编写最多代码的方法。我们使用一个包含 float 和 int 成员的 union。然后用 pi 设置 float 成员，并读回 int 成员。

对于如此简单的任务来说，代码量很大，而且我们仍然处于 UB 的领域！在 C 中有效且取决于优化级别的做法在 C++ 中是不允许的。在 C++ 中，我们只能读取 union 的活动成员。因此，在我们的例子中，只能读回 f，而不能读回 i。

这让我们只能选择一个看起来不可行的方案，即使用 memcpy 将 float 复制到 int 中，如 2 所示。这实际上可以可靠工作，并且是定义良好的行为。只是代码看起来不太吸引人。互联网上的搜索表明，其他人也遇到过这种情况，并围绕该 memcpy 编写了一个名为 bit_cast 的函数模板包装器。当然，bit_cast 还执行一些额外检查，例如确保源和目标具有相同的大小。

在 C++20 中，无需自己实现 bit_cast，因为标准库现在在头文件 <bit> 中提供了该类型：

```
const float pi = 3.14f;
const uint32_t pii = std::bit_cast<uint32_t>(pi);
```

除了无需实现和维护 bit_cast 之外，这种新类型确保执行各种检查以确保转换有效。两种类型不仅需要具有相同的大小，还需要是平凡可复制的。保持不变的是，bit_cast 不执行任何舍入。在示例中，.14 被截断，只有 3 最终出现在 pii 中。

对于那些拥有大量 constexpr 代码的人来说，好消息是 STL 的 bit_cast 是 constexpr 的。前提是两种类型及其子对象应具备：

- 没有 union
- 没有指针或成员指针
- 没有 volatile
- 没有作为引用的非静态数据成员

C++20 首次使我们能够以标准化的方式将一种类型的位值转换为另一种类型，如果类型满足上述要求，bit_cast 也是 constexpr 的。

![](img/bbaff37bce544830ce49dff9e08d5e59_270_0.png)

图 10.1：数字 1 在小端和大端格式中的布局可视化。

## 10.2 endian：编译时字节序检测

使用传输数据或需要保存到磁盘的文件格式的网络代码时，你可能已经不得不调整数据的字节。例如，网络流量被定义为网络字节序，即大端序。然而，今天大多数计算机使用小端序作为字节序。例如，Intel 芯片和 ARM 芯片是小端序，尽管 Motorola 使用大端序。为了能够从小端主机向大端主机传输数据，小端主机必须将数据交换为大端字节序。在 Linux 上，我们有 C 函数 htons 和 htonl，分别用于交换 uint16_t 或 uint32_t 值的字节序。让我一直感到困扰的是，我必须根据相应的类型记住并应用正确的函数。例如，我可以轻松使用 htons 来交换 uint32_t，只交换 uint32_t 的一半字节。在重构或协议更改期间，这尤其令人痛苦，因为对于我们来说，仅更改数据的类型是不够的，还需要仔细检查所有字节交换。

> > htons
>
> 该名称代表 host to network。这些函数也有反向版本，通常用于 Linux 或其他类 POSIX 系统。

因此，我们通常在这两个 C 函数周围编写一个 C++ 包装函数，并让它们在类型上重载。但还有另一个缺点。C 函数不是 constexpr 的。诚然，大多数需要交换的数据是动态的，在编译时未知，但有些数据在编译时是已知的。例如，协议修订版或类似的静态内容。能够在编译时交换此类数据将是很好的。

编写我们自己的 hton 函数并不难。每次编写 hton 时麻烦的部分是找出我们是否实际上需要在特定机器上进行交换。hton 的作用是在小端主机上交换，而在大端主机上什么都不做。我们需要使用一些预定义的编译器常量来在编译时获取此信息。当然，它们在不同编译器之间可能略有不同。

C++20 将类枚举 std::endian 添加到 <bit> 头文件中。很棒的是，由于类枚举的性质，std::endian 是一个编译时值。这现在允许我们实现，例如，一个 ByteSwap 函数，使用 if constexpr，并且如果我们手动实现交换逻辑，可以使整个函数成为 constexpr：

```
constexpr auto ByteSwap(std::integral auto value)
{
    if constexpr((std::endian::native == std::endian::big) ||
        (sizeof(value) == 1)) {  // chars don't need swapping
        return value;
    } else {
        return ReverseBytes(value);
    }
}
```

![](img/bbaff37bce544830ce49dff9e08d5e59_271_0.png)

该实现假设存在一个实际执行交换的 ReverseBytes 函数。这允许，例如，为 8、16、32 和 64 位提供四个不同的重载。我们将 if constexpr 与 std::endian 一起使用，仅在我们处于小端机器且类型大小大于一时才调用 ReverseBytes。否则，ByteSwap 返回传递给它的值。ByteSwap 使用我们在 §1.9 第 34 页已经讨论过的简写函数模板语法。使用 concept std::integral，我们确保仅交换整数类型。我更喜欢这种方式，因为这样我们就能围绕 ByteSwap 编写泛型代码。我们也可以将 uint8_t 传递给 ByteSwap，实现确保此类类型永远不会被交换。




std::endian 有三个枚举值：

- 小端
- 大端
- 本地

虽然 std::endian 是一个较小的新增内容，但这种新类型消除了对宏的需求，从而使我们的代码更加健壮且具有跨平台兼容性。

## 10.3 to_array

我们在本书中已经多次看到 std::array，你在日常工作中可能更了解 std::array。这种数据类型为我们提供了一种高效的方式来拥有一个数组，当将此类对象传递给函数时，该数组不会退化为指针。std::array 还消除了对 sizeof 的需求，而 sizeof 容易出错。在 C++17 之前，std::array 还有另一个差异，这可以被视为缺点。我们始终需要指定 std::array 的大小：

```cpp
const char cArray[]{"Hello, C++20"};       Compiler deduces the size
// We need to specify the size
const std::array<char, 13> array{"Hello, C++20"};
```

我们可以从两个方面来看待这一点。你们中的一些人可能会说，显式指定是正确的做法。另一些人则喜欢隐式方式。就我而言，我认为隐式方式没问题。为什么？因为无论字符串有多少个字符，我都需要那个精确的字符串。不得不显式写出大小会让我提前数字符，而且，猜猜看，我在第一次尝试时忘记了字符串终止符。在本文提出的情况中，拥有该大小值对我没有用处，就像我不想指定 std::string 或 std::vector 的大小一样。来自 C++17 的 CTAD 消除了这种差异。得益于 CTAD，我们可以在 C++17 中以这种方式编写相同的代码：

```cpp
const char cArray[]{"Hello, C++20"};       Compiler deduces the size
// Compiler deduces the size and type
const std::array array{"Hello, C++20"};
```

我们可以省略类型和大小，让编译器从初始化器中推断出这两个值。这现在可以被视为优于普通 C 风格数组。但是，有了 CTAD，我们现在可能会遇到一个问题：第 6 行中的 array 不会按我们希望的方式执行代码，至少在典型情况下是这样。生成的 std::array 的元素类型是 const char*，大小为 1，这显然不像 C 风格数组版本。这对于字符串来说是一个很可能发生的错误。对于 int 等其他类型，我们以逗号分隔的方式传递数组元素，并可以正确使用 CTAD。这个问题主要源于这样一个事实：在这一点上，我们无法表达我们想要的内容。例如，我们也可能想要一个指向某些字符串的指针数组。

即使有了 CTAD，也没有办法只提供类型并让编译器只推断大小。如果我们想用比 std::array 的元素类型更小的类型来初始化 std::array，有时这是必需的。

有了 C++20，我们有了一个新函数 std::to_array，它为我们创建一个 std::array。区别在于，在这种情况下，std::to_array 为数组推断一个 C 风格数组，并且我们可以指定类型并让编译器计算大小：

```cpp
// Compiler deduces the size and type
const auto array = std::to_array("Hello, C++20");

// Compiler deduces the size and specify the type
const auto array2 = std::to_array<const char>("Hello, C++20");

// Create the array inline
const auto arrayFromList = std::to_array({3, 4, 5});

int intArray[]{3, 4, 5};
// Move the values
const auto movedArray = std::to_array(std::move(intArray));
```

正如你所见，我们可以在 auto 模式下使用 std::to_array，让它推断类型和大小，如第 4 行所示，或者只指定类型，如第 6 行所示，而编译器处理其余部分。我们还可以内联创建数组，如第 8 行所示。对于只能移动的类型，如果我们想将现有数组的值移动到 std::array 中，我们也可以使用 std::to_array。

尤其是在处理 C 风格数组时，下次遇到此类代码片段时，记住 std::to_array 是值得的。

## 10.4 span: 连续内存的视图

在本节中，我们假设我们正在编写一部分软件，用于发送和读取数据。对于本示例来说，该软件是否是我们用来通信的网络协议并不重要。Linux 主机上的常见函数是来自 C 的 read 和 write。它们都带有值长度 API，通常如下所示：

```cpp
bool Send(const char* data, size_t size);
void Read(char* data, size_t size);

void Use()
{
    char buffer1[1'024]{};

    Read(buffer1, sizeof(buffer1));
    Send(buffer1, sizeof(buffer1));

    // some code in-between

    char buffer2[2'048]{};
    Read(buffer1, sizeof(buffer2));
    Send(buffer1, sizeof(buffer2));
}
```

在顶部，我们看到两个函数 Send 和 Read。如我所说，它们的实际实现对于本示例并不重要。在它们下面，我们看到了它们的使用方式，有两个不同的 char 类型数组。想象在 Read 和 Send 的两个示例调用之间有一些代码。停下来片刻，问问自己这段代码是否包含一个 bug。

答案是肯定的。代码确实包含一个 bug。在第二个 Read/Send 对中，buffer1 作为第一个参数传递，sizeof(buffer2) 作为长度。buffer2 的大小！但 buffer2 的大小是 buffer1 的两倍。是的，更好的名称可以避免这个 bug，但我们无法保证这一点。我个人非常不喜欢 sizeof 的调用。我们有更多内容需要读取和写入，代码要求一致性。我们也可以说，这样的代码不是 C++，所以让我们通过使用 std::array 使此示例更具 C++ 风格：

```cpp
template<size_t SIZE>
bool Send(const std::array<char, SIZE>& data);

template<size_t SIZE>
void Read(std::array<char, SIZE>& data);

void Use()
{
    std::array<char, 1'024> buffer{};
    Read(buffer);
    Send(buffer);

    // some code in-between

    std::array<char, 2'048> buffer2{};
    Read(buffer2);
    Send(buffer2);
}
```

正如你所见，Send 和 Read 现在都接受 std::array 并且是模板。每个都需要成为 std::array 的模板大小以便推断，因为我们使用了两个不同大小的数组。我们的使用端变得更加干净和健壮。sizeof 的调用完全消失了。我们现在唯一可能搞错的是传递错误的数组，但这不会像之前那样导致缓冲区溢出。在 C++17 及之前，这是一种很好的方法。唯一可能出现的问题是 Send 和 Read 现在是模板。每个不同大小缓冲区的实例化都有非零的机会在代码的二进制大小中创建开销，这是我们不希望的。如果函数复杂或较长，这开始成为一个问题。优化器很出色，但它们有局限性。在大型代码库中的另一个劣势是编译时间。为每个大小实例化两个函数确实需要一些时间。这是否可接受取决于你的项目的各种因素。不必担心或考虑这些劣势会好得多。

这就是 C++20 中一种新类型发挥作用的地方：std::span。你可以在同名的新头文件中找到 std::span。让我们先看看当我们应用 std::span 时代码是什么样子：

```cpp
bool Send(std::span<const char> data);
void Read(std::span<char> data);

void Use()
{
    std::array<char, 1'024> buffer{};

    Read(buffer);
    Send(buffer);

    // some code in-between

    char buffer2[2'048]{};

    Read(buffer2);
    Send(buffer2);
}
```

我们可以看到，在这个版本中，我们将 std::span 替换到了 Read 和 Send 的函数签名中。模板头也消失了。在 Use 中，我们可以看到 span 既可以从 std::array 构造，也可以从 char 数组构造。

std::span 提供了一个名为 data 的成员来访问其数据，以及 size 来获取数据的大小。我们可以询问 span 类型的对象是否为空，访问第一个（front）或最后一个（back）元素，并可以通过下标运算符访问元素。std::span 看起来和感觉上非常像 STL 中的任何其他容器，但 std::span 是不同的。std::span 就像 std::string_view（第 117 页的 Std-Box 3.1）一样，只是对数据的视图。这与 std::ranges::view 没有任何关系。std::span 只存储指向数据的指针和数据的长度。这意味着 std::span 引用的数据必须比 span 本身生存得更久。否则，我们会有未定义行为，因为 span 指向的内存不再有效。非常重要的是要注意，std::span 是一个非拥有容器！

下面我们看看 std::span 在内部是什么样子：

```cpp
template<typename T>
class Span {
    T* mData;
    size_t mSize;
public:
    // constructors
};
```

如已经所说，std::span 只存储指向数据的指针。超过 std::array 的技巧在于，大小在构造函数中在运行时确定。我在这里省略了构造函数，因为有很多个。但基本的重要点是，std::span 只存储来自其他地方的内存的指针。只要你记住这一点并尊重它，std::span 就是我们在 Send 和 Read 中看到的那种 API 的绝佳类型。

## 10.5 source_location: __FUNCTION__ 的现代方式

当我们编写某种调试或日志函数时，通常希望也能获取调用调试或日志函数的文件名、行号和函数名方面的信息。为了简化本示例，我将把日志函数用作调试和日志函数的同义词。我们在 §5.6 第 168 页已经见过一个实现，但该实现没有额外的源信息。这样的函数最流行的例子可能是 assert。每当条件不满足时，assert 会宣布此违规行为并包含


发生错误的函数名和行号。那些不得不实现过此类日志函数的人都知道，获取这些额外信息（如行号等）需要一个技巧。

### 10.5.1 编写自定义 assert 函数

假设我们即将编写一个自定义 Assert 函数。这个 assert 应该显示触发 assert 时的函数名和行号，以及一条留下线索说明出了什么问题的消息。Assert 还有一个条件，即只有当该条件不为真时，才会发送 assert 消息。下面是一个可能的实现。

```cpp
// Assert function taking function, line, condition, and message
void Assert(bool condition,
            std::string_view msg,
            std::string_view function,
            int line)
{
    if(not condition) {
        std::clog << function << ':'
                << line << ' '  // followed by function and line
               << ": " << msg  // and the message
               << '\n';
    }
}
```

这个实现能完成任务。从易用性角度来看，代码并不理想。用户每次使用时都必须重复输入静态信息，例如函数名和行号。我们可以通过预定义的编译器宏 __FUNCTION__ 和 __LINE__ 获取这些信息。这些信息在每次调用 assert 时都需要重复。该实现还存在意外提供错误信息的风险。例如，可能会将硬编码的当前行号传递给 Assert。重构后，这会导致指向错误的位置。当我们查看 STL 和 C 标准库提供的 assert 时，这里并没有这两个参数。原因是 assert 是一个宏，它会为我们添加这些信息。我们可以为自己的 Assert 重建此功能：

```cpp
// Macro wrapper to call Assert
#define ASSERT(condition, msg)
Assert(condition,
       msg,
       __FUNCTION__,
       __LINE__)
```

此处需要宏的原因是，宏是我们能够使用 __FUNCTION__ 和 __LINE__ 来获取调用者值的唯一方式。宏在编译器看到源代码之前，就会被预处理器替换。经过这一预处理步骤后，ASSERT 宏会被替换为对 Assert 的调用，就像我们直接编写的那样。这是一种非常有用的技术。然而，这种技术也带来了一些缺点。例如，用户必须了解 ASSERT 宏。他们仍可能无意中使用 Assert 函数。宏不是类型安全的，因此可能出现各种难以检测的错误。STL 的 assert 宏利用了宏会被预处理的事实。如果未定义 NDEBUG，STL assert 可以在编译时被禁用。这样一来，整个表达式就会消失。如果你希望在发布模式下移除 assert 语句，这非常好。然而，在测试运行后移除代码并不总是可接受的。例如，移除会改变软件的时序。在某些项目中，assert 会永久保留，以确保时序保持不变，并且潜在的 bug 导致一致的行为。在这种情况下，宏消失的好处就变成了零。我们真正想要的只是 Assert 函数，但能自动插入函数名和行号。

使用默认参数似乎可以解决自动插入函数名和行号参数的问题。但这种方法有两个障碍。首先，__FUNCTION__ 仅在函数上下文中有效，不能作为默认参数。其次，将 __LINE__ 作为函数签名中的默认参数，会使用函数的定义行号，而不是调用函数的行号。因此，这种方法是死胡同。这就是为什么我们多年来不得不使用宏方法的原因。

### 10.5.2 使用 C++20 编写自定义 assert 函数

现在我们有了 C++20，它带来了一个新的头文件 <source_location>，定义了一个同名类型。

```cpp
// Assert function taking condition, message, and source location
void Assert(bool condition,
            std::string_view msg,
            std::source_location location =
                // current() is special
                std::source_location::current())
{
    if(not condition) {
        std::clog << location.function_name() << ":"
                  << location.line() << ": " << msg << '\n';
    }
}

void Use()
{
    // A call to Assert with information of Use
    Assert(1 != 2, "Not met");
}
```

乍一看，我们可以看到，在 C++20 中，不再需要用两个参数传递 __FUNCTION__ 和 __LINE__，而是可以使用 source_location，它同时提供这两者的信息。我们可以默认构造一个空的 source_location 对象，也可以使用构造方法 current()。这种方法在 C++ 世界中非常特殊，是首屈一指的。std::source_location::current 完成了我们以前需要宏才能做到的事情。这个函数从调用者处获取信息！假设我们像清单 10.13 所示那样为 Use 调用 Assert。location 携带的信息是函数名 Use 以及在 Use 中调用 Assert 的行号。这个新元素使我们能够在不使用宏的情况下构建 Assert 函数。额外的好处是，这样的 Assert 是类型安全的，并且信息包含在单个对象中。除了函数名和行号，source_location 还提供文件名。第 281 页的表 10.1 显示了所有成员及其与宏的关系。

### 表 10.1：std::source_location 的成员函数

| 方法 | 功能 | 宏 |
|---|---|---|
| current() | 一个静态成员，使用调用处的信息创建一个新的 source_location 对象。 | N/A |
| column() a | 创建对象时的列号。 | N/A |
| file_name() | 创建对象时的文件名。 | __FILE_NAME__ |
| function_name() | 创建对象时的函数名。 | __FUNCTION__ |
| line() | 创建对象时的行号。 | __LINE__ |

a 这是一个实现定义的值，无论实际列号如何，都可以是零 (0)。

### 10.5.3 使用 C++20 编写自定义日志函数

每当需要文件和行号信息时，std::source_location 都是一个绝佳工具，就像我们在上一节中看到的那样。我们如何在自定义日志函数中使用 std::source_location？目标与之前相同。我们希望在不需要宏的情况下编写这个日志函数。C++20 之前的尝试可能如下所示：

```cpp
void Log(LogLevel level,
         std::string_view functionName,
         int line,
         std::string_view fmt,
         const auto&... args)
{
    std::clog << std::format("{0}:{1}:{2} ",
                             static_cast<unsigned int>(level),
                             functionName,
                             line)
    << std::vformat(fmt, std::make_format_args(args...))
    << '\n';
}

B Macro wrapper to call Log
#define LOG(level, fmt, ...)
Log(level, __FUNCTION__, __LINE__, fmt, __VA_ARGS__)
```

我们可以看到，Log 接受日志级别以及以函数名和行号形式的源信息。这些参数后面跟着格式字符串和格式参数。std::format 用于格式化输出，std::clog 用于管理输出。我们与之前的 Assert 处于相同的情况：需要宏来获取源信息，或者用户必须手动填写这些信息。然而，这次我们看到的是一种略有不同的模式。请看一个可能的实现：

```cpp
A Log function taking function, line, and variadic arguments
void Log(LogLevel level,
         std::source_location location,
         std::string_view fmt,
         const auto&... args)
{
    std::clog << std::format("{}:{}:{} : ", static_cast<unsigned int>(level),
                             location.function_name(),
                             location.line())
    << std::vformat(fmt, std::make_format_args(args...))
    << '\n';
}

B Macro wrapper to call Log
#define LOG(level, fmt, ...)
Log(level, std::source_location::current(), fmt, __VA_ARGS__)
```

与 Assert 的区别在于，Log 期望可变数量的参数。因此，我们不能将 std::source_location 放在最后一个参数位置，并且



默认此参数。如您所见，仍有一个 LOG 宏将 `std::source_location` 转发给 Log 函数。这种方法可能仍然比 C++17 中的好一点点，但有了宏，这并不是我们想要的。

让我们先考虑一下情况。我们知道 `std::source_location::current()` 从函数被调用的位置检索源信息。我们在 Assert 中通过默认参数解决了这个问题，该参数在调用 Assert 的位置生效。对于 Log，我们需要类似的东西，但可变参数阻碍了我们之前的解决方案。我们可以使用（或滥用）C++ 的另一个特性来实现我们想要的效果。隐式转换允许我们就地创建临时对象，并且我们可以在构造函数中使用默认参数。在深入细节之前，让我先展示这段代码：

```
struct Format {
    std::string_view fmt;
    std::source_location loc;
};

// Constructor allowing implicit conversion
Format(
    const char* _fmt,
    std::source_location _loc = std::source_location::current())
    : fmt(_fmt)
    , loc(_loc)
    {}
);

// Log now takes Format which implicitly adds source location information
void Log(LogLevel level, Format fmt, const auto&... args)
{
    std::clog << std::format("{0}:{1}:{2} ",
        static_cast<unsigned int>(level),
        fmt.loc.file_name(),
        fmt.loc.line())
    << std::vformat(fmt.fmt,
        std::make_format_args(args...))
    << '\n';
}
```

这里有一个新类型 Format，它包含一个 `std::string_view` 和一个 `std::source_location`。Format 的构造函数允许隐式转换，并将 `std::source_location` 作为第二个参数，默认值为 `std::source_location::current()`。每次编译器仅用一个 `const char*` 创建 Format 的临时对象时，该对象也包含其创建位置的源信息。

Log 现在将 Format 作为第二个参数，`std::source_location` 从参数列表中消失了。Log 的内部也有轻微修改。我们现在需要使用 `fmt`，它包含格式和源信息。除此之外，代码保持不变，只是宏不见了。

## 10.6 所有关联容器的 contains

STL 自带各种容器。以键值对形式组织数据的容器称为关联容器。我们可以进一步区分有序关联容器和无序关联容器。在 C++ 中，我们有以下关联容器：

- std::set
- std::map
- std::multiset
- std::multimap
- std::unordered_set
- std::unordered_multiset
- std::unordered_map
- std::unordered_multimap

在本节中，我将以 `std::map` 作为关联容器的示例。当我们使用这种容器时，一个常见的任务是检查某个键是否已存在于容器中。我不是指插入后检查操作是否成功。我指的是我们只想知道某个键是否存在的情况。基于该信息，例如，如果键不存在，我们会提示用户输入一个值。在 C++17 中，检查键是否存在通常通过 find 完成：

```
const std::map<int, std::string> cppStds = {{11, "C++11"},
                                            {14, "C++14"},
                                            {17, "C++17"},
                                            {20, "C++20"}};

const int key = 20;

if(cppStds.find(key) != cppStds.end()) {
    std::cout << "Found\n";
} else {
    std::cout << "Not found\n";
}
```

有时人们使用 count 方法来解决同样的任务。然而，这仅对 `std::map` 和 `std::set` 工作良好。在这两者中，find 和 count 对容器大小都具有对数复杂度。对于 `std::multimap` 和 `std::multiset`，情况不同。多容器的 count 具有对数复杂度，外加与找到的元素数量成线性的复杂度。count 的好处是它返回一个可转换为布尔值的整数。我们可以直接在 if 中使用 count 的结果，而无需编写我们在清单 10.17 中与 find 一起看到的否定形式，find 返回一个迭代器。从性能方面来看，find 是更通用的方法，对所有容器都有相同的性能。从教学角度来看，find 是教学的噩梦。从程序员的角度来看，我们无法在代码中表达意图是噩梦。C++20 让我们摆脱了痛苦。我们终于有了适用于所有关联容器的 contains 方法。

```
const std::map<int, std::string> cppStds = {{11, "C++11"},
                                            {14, "C++14"},
                                            {17, "C++17"},
                                            {20, "C++20"}};
const int key = 20;
if(cppStds.contains(key)) {
    std::cout << "Found\n";
} else {
    std::cout << "Not found\n";
}
```

C++20 中的代码简短、干净，并表达了我们的意图。通过使用 contains，我们还确保在测试容器是否包含某个键时始终获得最佳性能。

## 10.7 std::string 的 starts_with 和 ends_with

STL 中一个常用的类型是 `std::string`。这个可爱的数据类型带有大量有用的方法来修改和搜索字符串。然而，一个非常常见的任务是检查字符串是否以某个字符串开头或结尾。这里有一个示例，我们检查字符串 "Hello, C++20" 是否以 "Hello" 开头：

```
const std::string s("Hello, C++20");
if(s.find("Hello") != std::string::npos) { printf("Found!\n"); }
```

我隐约记得第一次需要解决这个，嗯，任务时。我惊讶地发现 C++ 中 `std::string` 没有 starts_with 函数。过了一会儿，我意识到 `string::npos` 存在。还有一个次优的地方。在正例中，我们找到了字符串，但条件读取为不等于 (!=)。我们在第 10.6 节第 284 页见过这种模式。阅读代码时，不等于部分令人困惑。我有时收到反馈说我的代码是错的，因为我不小心可能切换了正例和负例。我完全理解这种反馈。我自己也要看两遍。我写过几个封装该代码并称为 starts_with 的实现。在互联网上快速搜索表明，我并不孤单。starts_with 可能是最常被实现的函数之一。

C++20 现在终于通过向 `std::string` 添加两个备受期待的成员函数 starts_with 和 ends_with 来解决这个问题。之前的代码变成了这样：

```
const std::string s{"Hello, C++20"};
if(s.starts_with("Hello")) { printf("Found!\n"); }
if(s.ends_with("C++20")) { printf("Found!\n"); }
```

![](img/bbaff37bce544830ce49dff9e08d5e59_287_0.png)

这段代码对我来说现在清晰多了。我们可以在代码中表达意图。不需要说 find 并将结果与另一个（可能不太常用）常量不等进行比较。我们现在可以不带任何否定地说出我们的意思。有时，如果不总是，小事情非常重要。遗憾的是，同样备受期待的 contains 函数错过了 C++20 的发布时间窗口。

## 速记

- 当您需要以明确定义的行为将一种类型按位转换为另一种类型时，请使用 `std::bit_cast`。
- 我们可以使用 `std::endian` 在编译时检测字节序。
- 当您想从 C 风格字符串创建 `std::array` 时，请使用 `std::to_array`。
- `source_location::current` 是一个特殊的新函数，它提供调用者的源位置信息。
- 请记住，`std::source_location::column` 可以返回零，因为该值是实现定义的。
- 为了获得最佳性能，在测试容器是否包含某个键时，始终优先使用所有关联容器的 contains。
- 对于 `std::string`，请使用 starts_with 或 ends_with 来表达您的意图。





# 第 11 章

# 语言更新

现在我们已经了解了四大特性以及一些较小但仍有用的特性，即三向比较运算符、C++ 中字符串格式化的新方式、lambda 的更新，当然还有 STL 的改进，是时候来看一些较小的语言更新了，它们有可能比适应更大的特性更快地影响你的日常编码。

## 11.1 带初始化器的基于范围的 for 循环

我们从某个东西开始。我认为每个程序都包含循环。关于循环最重要的是要小心编写，以避免不想要的无限循环。另一个良好实践是为所有变量使用窄作用域。这一直是选择 for 循环而非 while 循环的原因。直到 C++11 之前缺少的一个部分是遍历（例如）std::vector 的简单方式。有了基于范围的 for 循环，我们自 C++11 起就拥有了这种能力。这样的循环使我们的代码紧凑且易于阅读，并在许多情况下防止错误。这可能都不是新闻了。

### 11.1.1 在基于范围的 for 循环中使用计数器变量

仍缺少一部分。请看以下代码：

```cpp
std::vector<int> v{2, 3, 4, 5, 6};
size_t idx{0};
// 1 Belongs to the for but is in outer scope
for(const auto& e : v) {
    // Show the position using idx
    printf("[%zd] %d\n", idx++, e);
}
```

我们声明一个 std::vector v，在 1 中并用一些数字填充它。然后，在 2 中，我们声明变量 idx 并将其初始化为零。请注意，idx 在紧随 idx 声明之后的基于范围的 for 循环之外声明。在这个基于范围的 for 循环中，我们遍历整个向量 v，打印值及其位置。位置就是我们需要 idx 的地方。如你在 4 中所见，idx 也被后递增以反映迭代步骤。

现在这段代码还算可以。一个问题是 idx 属于基于范围的 for 循环，但这种关系并不明显。想象这段代码片段是大型代码库的一部分。随着时间的推移，idx 很可能不再直接位于基于范围的 for 循环之前。那么这种关系就会变得更加模糊。如果中间的某些代码将 idx 设置为非零值，情况会更加糟糕。

我们可以在此应用的一个务实解决方案是将 idx 和基于范围的 for 循环都放在一个作用域中，如下面的 5 所示。

```cpp
std::vector<int> v{2, 3, 4, 5, 6};

// The scope ties idx and the loop together
{
    size_t idx{0};
    for(const auto& e : v) { printf("[%zd] %d\n", idx++, e); }
}
```

额外的作用域使代码意图清晰，并应该防止我们在两者随时间分离时陷入麻烦。然而，我们必须编写作用域，并且像往常一样，将作用域内的语句再缩进一级。我们的代码因此变得有点难以阅读，因为自然流程被打断了。取决于最大行长度和缩进的规则，我们最终可能比之前有更多行。

C++20 再次在此帮助我们保持简单事物的简单。在传统的 for 循环中，我们总是有在循环头部声明变量的选项。在基于范围的 for 循环中，这种能力丢失了，但现在在 C++20 中可用了：

```cpp
std::vector<int> v{ 2, 3, 4, 5, 6 };

for(size_t idx{0}; const auto& e : v) {
    printf("[%zd] %d\n", idx++, e);
}
```

太棒了！我们不仅不再需要添加额外的作用域，基于范围的 for 循环现在也更接近常规 for 循环，从而省去了记住它们之间差异的需要。

仍有一部分可以改进。我喜欢 for 循环的地方在于，在 for 循环的头部我们通常可以看到所有正在发生的事情：声明的循环变量、终止条件以及后置操作（迭代表达式）。计数器是递增 1、2 还是 10？我认为如果我们也能在基于范围的 for 循环中拥有后置操作，那将很好。

### 11.1.2 临时对象的变通方法

基于范围的 for 循环的新能力在另一种情况下帮了我们，尽管这是一种变通方法，而不是实际修复。假设我们有以下代码：

```cpp
class Keeper {
    std::vector<int> data{ 2, 3, 4 };

public:
    ~Keeper() { std::cout << "dtor\n"; }

    auto& items() { return data; }
};

Keeper GetKeeper()
{
    return {};
}

void Use()
{
  // D Use the result of GetKeeper and return over items
  for(auto& item : GetKeeper().items()) {
    std::cout << item << '\n';
  }
}
```

Keeper 类存储一个 std::vector，并通过 items 提供一个访问函数。值得注意的是，items 返回其内部数据的引用。然后我们有 GetKeeper，一个返回 Keeper 对象的函数。注意，是一个对象，而不是对它的引用或指针。这些就是我们在 D 中使用的部分。我们的用途是遍历 Keeper 中向量的所有元素。我们通过在基于范围的 for 循环的头部调用 GetKeeper().items() 来实现这一点。完全合理的代码，可以编译。好消息是，它也能运行。不，实际上，事实并非如此。如果它能运行，那才是坏消息，因为我们现在正在看未定义行为（UB）。

什么是 UB？它在于基于范围的 for 循环如何绑定到其范围初始化器。在我们的例子中是 GetKeeper().items()（你可以使用 C++ Insights 来窥探其背后的实现）：
std::vector<int>& __range1 = GetKeeper().items();

我们最终得到一个对 std::vector 的引用。然而，这是一个普通引用，而不是 const 引用，这意味着没有生命周期延长。GetKeeper 返回的临时对象在我们到达基于范围的 for 循环体之前就被销毁了。这个错误很可能不被注意到，因为内容会留在栈上，但它仍然是一个错误。

使用 C++20 的带初始化器的基于范围的 for 循环，我们可以像这样变通并拆分 GetKeeper 和 items 的调用：

```cpp
for(auto& items = GetKeeper(); auto& item : items.items()) {
  std::cout << item << '\n';
}
```

通过这种拆分，GetKeeper 获得了生命周期延长。因此，items() 的绑定正在使用一个有效对象。

如我所说，请将其视为一种变通方法。在不想抱有太大希望的情况下，这有可能在 C++23 中得到修复。

## 11.2 新属性

C++20 继续为我们统一编译器特定的属性。我们有三个新属性 [[likely]]、[[unlikely]] 和 [[no_unique_address]]，用于编写无需宏的编译器独立代码。

### 11.2.1 likely / unlikely

使用 likely 和 unlikely 这两个属性，我们正在看一种向编译器提供优化提示的方式。各种编译器已经有过这种方式，但语法不同。请考虑清单 11.6。

```cpp
switch(value) {
case 0: printf("Hello\n"); break;
case 1: printf("World\n"); break;
case 2: printf("C++\n"); break;
}
```

这里我们看到一个带有三个不同 case 标签的 switch。如你所见，它们是数字，并且已排序。有时，以某种方式对数字或元素进行排序而不是使用随机系统，会使我们的代码更易读。例如，以这种方式很容易发现缺失的 case。

虽然清单 11.6 中的代码完全没问题，但如果我们知道 1 是最可能的值，使用了 90% 的时间，那该怎么办？那么它应该是第一个标签，因为编译器会先检查它，对吧？那么，我们的排序系统就变得随机了。

[[likely]] 和 [[unlikely]] 就在此处发挥作用。我们可以保持排序顺序，只标记最可能的 case，如第 294 页的清单 11.7 所示。

```cpp
switch(value) {
    case 0: printf("Hello\n"); break;
    [[likely]] case 1: printf("World\n"); break;
    case 2: printf("C++\n"); break;
}
```

没有理由将其他 case 标记为 unlikely。这些属性类似于布尔值，要么设置，要么不设置。无法在两个或多个 [[likely]] 或 [[unlikely]] 属性之间指定顺序。因此，仅在控制流路径中用该属性标记主导语句。

作为一般规则，尝试使用属性标记通向最可能语句或语句的 *路径*。

### 11.2.2 no_unique_address

此时，我希望你记住我们在第 235 页的 §8.3 中讨论过的内容，即聚合体不再可以具有用户声明的构造函数。否则，它们就不再是聚合体了。如果我们想要一个默认可构造但不可复制的聚合体，该怎么办？

```cpp
struct Resources {
    int fileDescriptor;
    std::string messageID;

    // Ensure not copyable, but move works
    Resources() = default;
    Resources(const Resources&) = delete;
    Resources(Resources&&) = default;
};

int main() {
    {
    Resources r1{3, "buffer"};

    //Resources r2{r1}; // Does not compile
    }
}
```





在第 294 页的清单 11.8 中，我们有聚合 Resources，嗯，在 C++17 中 Resources 是一个聚合，但随着新的 C++20 规则，它不再是了。但让我们先看看 Resources 背后的理念是什么。正如类型名称所指示的，Resources 持有一些独占资源。因此 Resources 不应该被复制。复制一个文件描述符意味着什么？绝对不是个好主意，允许在这种情况下进行复制。在 A 中，我们看到 C++17 及之前的典型模式，即删除复制操作，并默认默认构造函数和移动构造函数。这样一来，我们保持移动操作可用。这是一种合理的方法。我经常看到使用宏来达到这个效果并减少重复。我们不能创建一个基类 NotCopyable 并让 Resources 从它派生，因为在创建对象时我们需要列出 NotCopyable 的初始化器。

### 空基类优化 (EBO)

术语 EBO 指的是一种技术，其中类 A 从另一个类 B 派生。如果 B 不包含任何数据成员且这些成员不需要内存，编译器可以优化掉 B 的大小。通常，在 C++ 中，每个对象的大小至少为一。EBO 是一种特殊情况，常用于泛型代码中，当一个类应当能够由用户提供的类型实例化以反映该类型的属性而不占用额外空间时。传递分配器就是一个这样的示例。

按照 C++20 规则，Resources 不再是一个聚合。它包含一个用户声明的复制构造函数，根据 C++20 规则，这使得它不再是聚合。这意味着我们在 C++20 中不再能创建不可复制的聚合了吗？嗯，不再以同样的方式，但还是有办法的。有一个新来的有趣家伙，以新属性 no_unique_address 的形式出现。它是为这种情况设计的。其目的是我们可以在类中拥有一个不占用内存的类型。因此没有唯一地址。这意味着标记为 no_unique_address 的类型可以具有零大小。有一种称为 EBO 的技术，它自 C++ 初期就存在，与 no_unique_address 相比有其缺点。

```cpp
struct NotCopyable {
    NotCopyable() = default;
    NotCopyable(const NotCopyable&) = delete;
    NotCopyable(NotCopyable&&) = default;
};
```

```cpp
struct Resources {
    int fileDescriptor;
    std::string messageID;

    [[no_unique_address]] NotCopyable
    nc; // Ensure not copyable, but move works
};

int main()
{
    Resources r1{3, "buffer"};

    //Resources r2{r1}; // Does not compile
}
```

对于 EBO，我们必须从空基类派生。在很多情况下这说不通。在第 295 页的清单 11.9 中，Resources 可以从 NotCopyable 派生，而不是拥有一个 NotCopyable 类型的数据成员 nc。在这种情况下，EBO 是可能的。然而，现在我们说 NotCopyable 是 Resources 的基类，而实际上并非如此。我们出于效率原因做出继承决策，而不是因为存在实际的继承建模。因此我们错过了 EBO，而使用 [[no_unique_address]] 我们不再需要这样做了。

## 11.3 using 枚举

作用域枚举自 C++11 起就是一项有价值的特性。与普通枚举不同，它们的值定义在枚举的命名空间中。这有助于我们保持全局命名空间的整洁。作用域枚举带来的一个要求是，枚举常量需要加上枚举名称作为前缀，从而构建命名空间。在很多情况下这是正确的做法。但是，想象一下你需要编写一段代码，在狭窄的作用域中需要访问这样一个作用域枚举的多个甚至所有枚举常量。假设你有一个包含 Read、Write 和 Execute 值的作用域枚举 Permission。对于一个简单的 to_string 函数，你需要重复三次枚举名称。清单 11.10 展示了这样的实现。

```cpp
constexpr std::string_view to_string(Permission permission)
{
    switch(permission) {
    case Permission::Read: return "Read";
    case Permission::Write: return "Write";
    case Permission::Execute: return "Execute";
    }

    return "unknown";
}
```

仅有三个值，这就已经不太令人高兴了，如果有更多枚举常量，就会变得非常烦人。与作用域枚举的其他用法的主要区别在于，这次作用域非常狭窄，仅限于 switch 内部。通常在 C++ 中，你可以在这里使用 using 来使命名空间的所有元素在该作用域中可见。不幸的是，直到 C++17，这对作用域枚举是不允许的。现在在 C++20 中允许了，它允许你将清单 11.10 中所示的代码重构为使用新设施的代码，通过将所有枚举常量拉入 switch 的作用域，如清单 11.11 所示。

```cpp
constexpr std::string_view to_string(Permission permission)
{
    switch(permission) {
    using enum Permission;  // New use of using
    case Read: return "Read";
    case Write: return "Write";
    case Execute: return "Execute";
    }

    return "unknown";
}
```

一如既往，使用 using 时要小心，并确保只拉入真正需要的内容。作用域枚举的巨大优势在于枚举常量位于专用命名空间中。

## 11.4 条件式 explicit

C++20 消除的另一个不平衡是 explicit 的使用。在 C++20 之前，我们只能声明某个构造函数或转换运算符是 explicit 的。回顾一下，noexcept 接受一个条件来表达函数是否是 noexcept 的。虽然这听起来有点奇怪，但在泛型代码中非常有帮助，例如，函数的 noexcept 行为取决于参数类型。让我们探讨一下在 C++20 中可以用 explicit 做什么。

### 11.4.1 编写行为良好的包装器

请看清单 11.12 中的代码。它展示了两个类 A 和 B。在 A 中，你可以看到它带有一个 explicit 转换构造函数和一个非 explicit 转换运算符，两者都使用 B。现在，如果有一个接受类型 A 的函数 Fun，则该函数可以用 A 对象调用，但不能用 B 对象调用。

```cpp
struct B {};

struct A {
A() = default;
explicit A(const B&); // Marked explicit
operator B() const;
};

void Fun(A a);

void Use() {
Fun(A{});
// Fun(B{}); // Will not compile due to explicit ctor
}
```

继续以泛型代码为例，想象你正在编写一个 Wrapper，它应该包装任何类型并模拟被包装类型的行为。第 299 页的清单 11.13 展示了这种方法。

```cpp
template<typename T>
struct Wrapper {
  template<typename U>
  Wrapper(const U&);
};

void Fun(Wrapper<A> a); // Takes Wrapper<A> now

void Use()
{
  Fun(A{});
  Fun(B{}); // Does compile!
}
```

首先，Wrapper 是一个类模板，带有一个转换构造函数，允许使用可转换为被包装类型的类型来创建 Wrapper。为了测试这个解决方案，Fun 现在接受 Wrapper<A> 而不是普通的 A，如清单 11.14 所示。

乍一看，这可能不像能通过测试，但现在 Fun 可以用 B 对象调用。问题是，即使有 Concepts，我们也需要编写两个转换构造函数，一个标记为 explicit，另一个不标记。通过使用 std::is_convertible_v，我们可以指向匹配的转换构造函数。然而，这需要糟糕的代码重复，每种情况都需要，这也意味着转换运算符也是如此。C++20 使得这变得清晰且易于编写，如清单 11.14 所示。

```cpp
template<typename T>
struct Wrapper {
  template<typename U>
  explicit(not std::is_convertible_v<U, T>) Wrapper(const U&);
};
```

借助条件式 explicit 的威力，只需要 std::is_convertible_v。无需 Concepts，无需代码重复。同样的方法也适用于转换构造函数。

### 11.4.2 明确传达你的意图

除了你刚才看到的，能够轻松创建行为良好的包装器之外，新的条件式 explicit 还有一个额外的角度。考虑清单 11.5 中的代码。想想你在代码审查中会对这段代码说什么。

```cpp
struct A {
A() = default;
explicit A(int);
};

struct B {
B() = default;
B(int);
};
```

我的回答是，我不得不询问 B 中接受 int 的构造函数是否故意未标记 explicit。按所呈现的代码，这并不清楚。也许源代码或提交消息中某处有注释。无论如何，它不在需要的地方。这时我们可以使用条件式 explicit，而不带任何条件部分，就像一个静态 false 一样。

```cpp
struct B {
B() = default;
explicit(false) B(int);
};
```

清单 11.16 中的代码现在承载了作者的意图。你仍然可以在代码审查中质疑这是否是正确的决定，但决定是明确可见的。

- **速记笔记**
  - 请记住，你可以使用条件式 explicit 来声明你的意图，即某个构造函数不应是 explicit 的。
  - 仅使用 [[likely]] 或 [[unlikely]] 标记主导控制流路径。





# 第 12 章

# 在编译时做（更多）事情

C++11 为 C++ 引入了一个非常有趣的特性：constexpr 函数和变量。constexpr 允许我们通过 constexpr 函数在编译时执行代码，并通过 constexpr 变量在编译时计算变量的值。

随着每个新标准的发布，constexpr 函数的功能都在不断改进。C++20 也不例外。更多限制已被解除，constexpr 和 constinit 这两位“新面孔”也加入其中。

在深入探讨 C++20 在编译时能做的所有激动人心的新事情之前，让我们先回顾一下 constexpr 的含义，以及在 C++20 之前 constexpr 函数有哪些限制。

## 12.1 两个世界：编译时 vs. 运行时

编译器能够在编译时请求函数调用的结果，这对语言来说是一个有趣的转折。使用 C++11 编写的 constexpr 函数仅限于单个 return 语句。在进行编译时计算时，这通常会导致递归函数调用。

```
// Define a constexpr function
constexpr size_t StrLen(const char* str)
{
    // Use a single return and recursion with the ternary operator
    return *str ? 1 + StrLen(str + 1) : 0;
}

int main()
{
    constexpr char name[]{"Scott"};
    auto    len = StrLen(name);
    printf("%zd\n", len);
}
```

本示例展示了一个在编译时获取 C 字符串长度的函数实现。因此 StrLen 被标记为 constexpr。现在了解 constexpr 函数的规则很重要。其中一条是：constexpr 函数可以在编译时求值。重点在于“可以”！在清单 12.1 中，StrLen 很可能在运行时执行。每当我们想确保某个 constexpr 函数在编译时执行时，就需要通过将结果赋给 constexpr 变量来强制常量求值。因此，为了确保 StrLen 在编译时执行，我们需要将变量 len 改为 constexpr：

```
constexpr char name[]{"Scott"};
constexpr auto len = StrLen(name); // constexpr now
printf("%zd\n", len);
```

现在，编译器被迫在编译时求值该变量的初始化器，以便在编译时为 len 赋值。我们现在处于编译时路径上。因此，传递给 StrLen 的所有数据也必须是 constexpr。关于 constexpr 函数的重要一点是，我们需要强制一个 constexpr 上下文，在标准中这被称为常量表达式。

幸运的是，随着语言的进步，某些限制已被解除。表 12.1 概述了 constexpr 函数直到 C++20 为止所获得的所有解除的限制。

表 12.1：从 C++11 到 C++20 对 constexpr 函数的更新。

| 功能 | 11 | 14 | 17 | 20 |
|---|---|---|---|---|
| void 作为返回类型 | | ✓ | ✓ | ✓ |
| 不止一个 return 语句 | | ✓ | ✓ | ✓ |
| 使用 throw a | | ✓ | ✓ | ✓ |
| try/catch 块 b | | | | ✓ |
| constexpr 成员函数隐式为 const | ✓ | | | |
| 带 constexpr 的静态成员 inline | | ✓ | ✓ | ✓ |
| Lambda 可以隐式为 constexpr | | | ✓ | ✓ |
| 使用 new / delete | | | | ✓ |
| constexpr 虚拟成员函数 | | | | ✓ |
| 内联汇编 | | | | ✓ |

a 在 constexpr 路径上不可调用。

b 由于无法抛出异常，我们在 constexpr 路径上永远无法到达 catch 块。

我们可以在表 12.1 中看到一些有趣的变化。在 C++14 中，constexpr 函数不能返回 void 的限制已被解除。但是为什么呢？正如我在 StrLen 示例中所示，我们需要将结果赋给 constexpr 变量，如果函数不返回任何内容，这是不可能的。原因在于类。假设我们有一个 Point 类：

```
constexpr Point move(Point p, double x, double y)
{
    p.SetX(p.GetX() + x);
    p.SetY(p.GetY() + y);

    return p;
}
}
void Use()
{
    constexpr Point p = move({2, 2}, {3, 2});
    printf("%x:lf y:%lf\n", p.GetX(), p.GetY());
}
```

该代码清单中有两个返回 void 的 constexpr 方法：SetX 和 SetY。在 C++14 之前，不允许这两个方法，因为 void 不是字面量类型。随着 C++14 的变化，我们可以在 constexpr 上下文中使用更常规的结构。

自 C++14 起，允许使用多个 return 语句。这消除了对递归函数的需求，并使 constexpr 函数看起来更像常规运行时函数。现在我们也可以在 constexpr 函数中使用 throw，但仅限于运行时路径。这是什么意思？请先看下面的示例。

```
constexpr double divide(int a, int b)
{
    if (b == 0) {
    // If not 0 at compile-time, it is fine
    throw std::overflow_error("Divide by zero");
    }

    return a / b;
}

int main()
{
    constexpr auto goodConstexpr = divide(3, 2);
    auto badRunTime = divide(3, 0);
}
```

我们有一个名为 divide 的函数，用于除以两个数字 a 和 b。众所周知，只有查克·诺里斯能做除以零的运算，但我不是查克。divide 中会捕获潜在的除以零情况，如果有人用零调用 divide，就会抛出异常。由于 divide 的双重性质，输入值（更准确地说是 b 的值）控制我们是否在 constexpr 上下文中到达 throw。代码中的示例在 constexpr 路径上不会到达 throw，但在运行时路径上会到达。现在，如果我们在 constexpr 上下文中为 b 传递值 0，编译将终止。

仔细想想，这是合理的。异常在编译时意味着什么？给定输入时，那个异常路径总会被触达。这显然不好。这是所有编译时操作的经验法则。只要在编译时不触达任何错误语句，我们就可以在 constexpr 函数中拥有越来越多的语句。简单原因是，constexpr 函数的双重性质再次使我们能够编写一个既可在编译时又可在运行时执行的单一函数。

### 12.1.1 编译时执行的好处

在编译时计算事物的好处是，我们不需要用运行时来为此付费。此外，如果该函数从未在运行时上下文中被调用，其代码不会出现在生成的二进制文件中。为什么要出现呢？该函数仅在编译时需要。

拥有可能更快、更精简的二进制文件对用户和供应商都有好处。更快可能意味着某个应用程序现在可以做更多事情。例如，设备的电池可以持续更久，因为现在需要更少的计算才能达到相同的结果。

更小的二进制文件大小可以使供应商向应用程序或设备添加更多功能。用户也能从中受益。

## 12.2 is_constant_evaluated：这是一个 constexpr 上下文吗？

在 C++20 之前，没有可用的机制在函数中检测求值是发生在编译时还是运行时。这些信息很有趣，因为某些结构在 constexpr 求值路径的 constexpr 函数中是不允许的。

一个早期示例是 throw。自 C++14 起，我们可以在 constexpr 函数中使用 throw 表达式，只要该表达式在常量求值期间不被触达即可。一旦在编译时触达这样的表达式，编译器就会报错，指出该函数不满足 constexpr 函数的要求。

```
constexpr bool Fun(bool b)
{
if(b) { throw int(42); }

return true;
}

static_assert(Fun(false)); // A OK
static_assert(Fun(true)); // B Leads to compile error due to throw
```

清单 12.5 演示了一个包含 throw 的非常简单的函数。根据参数 b，Fun 要么抛出异常，要么不抛出。一旦函数抛出异常，编译时求值就会失败。

在实际中，我们有很多像清单 12.5 这样的情况，一切都很好。对 constexpr 的各种放宽允许 constexpr 函数中包含越来越多的元素。但是，有时我们需要知道区别来做各种事情。

请考虑清单 12.6，它说明了另一个 constexpr 函数。区别在于这个 Fun 包含对 Log 函数的调用。请将此代码视为基于第 170 页清单 5.29 中所见内容的非常松散的改编。在底层，Log 可能使用 std::format、printf 或 std::clog；其中并非全部在 C++20 中都是 constexpr。当然，在编译时打印或日志记录引发了值最终去向的问题。但是，如果我不关心编译时的日志输出，却希望在运行时获得输出呢？就像清单 12.6 中那样？

```
constexpr bool Fun()
{
Log("%s\n", "hello");

return true;
}
```





嗯，第306页的清单12.6无法编译。Log必须是constexpr，但如果Log包含对printf的调用，这是不可能的。所以让我向你介绍std::is_constant_evaluated。这个新的类型特性告诉我们你或你的函数处于哪个求值上下文中。有了这个新工具，我们可以编写一个包装器或准备Log，如清单12.7所示，将非constexpr调用包装在检查上下文的if中。

```
template<typename... Args>
constexpr void Log(std::string_view fmt, const Args&... args)
{
    if(not std::is_constant_evaluated()) {
        printf(fmt.data(), args...);
    }
}
```

清单12.7中的代码现在允许我们在两种上下文中调用Log。在编译时Log什么也不做，在运行时该函数执行其常规日志工作。这个改变可能不大，但它允许更多函数成为constexpr，只要你能接受有些函数在编译时什么也不做的事实。

### 12.2.1 编译时和运行时的不同事项

借助第270页§10.2中第271页的清单10.3，我们已经讨论过字节交换。如第271页清单10.3所示的解决方案做了三件事：

- 允许将字符传递给ByteSwap以保持一致性。对它们什么都不发生；
- 在大端机器上什么都不做；
- ByteSwap是constexpr。

借助当时讨论过的特性，这是我们所能做到的最好的了，而且我认为泛型ReverseBytes非常棒，但我喜欢模板和lambda。实际上，尽管第271页清单10.3中的ByteSwap很出色，但该解决方案有一个缺陷：代码在运行时的性能可能不如直接使用htonl等函数。原因是编译器有用于字节交换的特殊内置函数。例如，LLVM提供__builtin_bswap32。手动实现这个内置函数存在编译器可能不再理解我们在做什么的风险。让我们在这里做得更好。htonl等函数在运行时一直足够好，所以为什么要移除它们？std::is_constant_evaluated正是为此而来。有了这个设施，我们可以为编译时和运行时调用不同的函数，如清单12.8所示。

```
template<std::integral T>
constexpr T ByteSwap(T value)
{
    if constexpr(std::endian::native == std::endian::big ||
        sizeof(value) == 1) {
        return value;
    } else {
    if(std::is_constant_evaluated()) {
        return ReverseBytes(value);
    } else {
    if constexpr(std::same_as<T, uint64_t>) {
        return htonl(value >> 32) |
        (static_cast<uint64_t>(htonl(value)) << 32);
    } else if constexpr(std::same_as<T, uint32_t>) {
        return htonl(value);
    } else if constexpr(std::same_as<T, uint16_t>) {
        return htons(value);
    }
    }
}
}
```

清单12.8中的代码与第271页清单10.3中的代码略有不同。原因是，因为类型需要多次使用，函数模板比简化的函数模板更好。除此之外，唯一的改变是使用std::is_constant_evaluated来决定是否应使用ReverseBytes，或者htons及其家族。这样你可以确保始终获得最佳性能。

顺便说一句，在我的测试中，Clang和GCC都能够在-O1下将ReverseBytes优化为bswap指令。现代编译器非常出色。

### 12.2.2 `is_constant_evaluated` 是一个运行时值

虽然我可能已经向你介绍了`std::is_constant_evaluated`，但有一个重要的事情需要理解：这个函数根据某事是否在常量求值中生成值，但在编译时这总是为真。让我使用之前展示的Log实现来给你一个例子。某个聪明人可能会站出来说，为什么不使用`constexpr` if来求值`is_constant_evaluated`。这种方法在清单12.9中展示。

```
template<typename... Args>
constexpr void Log(std::string_view fmt, const Args&... args)
{
    if constexpr(not std::is_constant_evaluated()) {
        printf(fmt.data(), args...);
    }
}
```

编写这样的代码可能很诱人。但仔细想一想，你可能会意识到，在`始终`常量求值的上下文中询问求值是否为常量并不是正确的做法。在`constexpr` if中，`std::is_constant_evaluated`将始终返回`true`，因为该函数始终在编译时求值。由于这个`constexpr` if在编译时始终失败，`if`块内的代码甚至不会被编译，因此你永远看不到日志输出，甚至在运行时也看不到。

## 12.3 限制较少的`constexpr`函数要求

与之前的现代C++标准一样，C++20取消了对`constexpr`函数的几项限制，如第303页的表12.1所示。其中包括一些常见的候选项，例如在`constexpr`函数中使用内联汇编，以及允许try-catch块。所有这些仅在运行时路径中允许，因此在编译时实际上没有影响。

在`constexpr`函数中允许动态分配，我们面临着一项全新的能力，这为各种新应用打开了大门。

### 12.3.1 new / delete：编译时的动态分配

对constexpr潜在最大的变化是允许在这些函数中进行动态分配。不仅在运行时路径中，不，我们也可以在编译时使用它们！通常constexpr允许越来越多的语句，但仅限于运行时路径。在你过于兴奋之前，让我们看看这些动态分配是如何工作的。

规则是，在编译时分配的所有内存也必须在编译时释放。这对这类动态分配的使用方式是一个巨大的约束。理由是，在编译时分配的动态内存在运行时会到哪里去呢？一个答案是，编译时动态内存可以转换为栈上的内存。这样的对象则必须是不可变的，这样没有人能释放这块内存。虽然在标准化过程中讨论过这一点，但该方法被放弃了，相反，我们将从只能在两个世界中恰好一个中生存的分配开始。

以下动态分配元素在constexpr函数中是允许的：

- new表达式；
- delete表达式；
- 对std::allocator<T>::allocate实例的调用；
- 对std::allocator<T>::deallocate实例的调用；
- construct_at；
- destroy_at。

请注意，目前不允许使用定位new。你也不能在类中使用重载的new运算符。只允许使用全局new。

### 12.3.2 一个constexpr std::vector

在编译时使用动态分配的选项带来了全新的应用。在C++20中，这一解除的限制为我们带来了constexpr std::vector，以及constexpr std::string。两者都因为动态分配而成为可能。还有constexpr函数内的try-catch块。要完成所有这些技巧，std::is_constant_evaluated也是必需的。

## 12.4 利用新的编译时世界：绘制赛车游戏草图

现在我们已经看到了各种constexpr改进，让我们探索一下可以用它们做什么。为此，假设我们正在创建一个赛车游戏。嗯，只是一个草图。

```
struct Car { // Base class for all cars
    virtual ~Car() = default;
    virtual int speed() const = 0;
};

// Various concrete cars with individual speed
struct Mercedes : Car {
    int speed() const override { return 5; }
};
struct Toyota : Car {
    int speed() const override { return 6; }
};
struct Tesla : Car {
    int speed() const override { return 9; }
};

// A factory function to create a car
Car* CreateCar(int i)
{
    switch(i) {
    case 0: return new Mercedes{};
    case 1: return new Toyota{};
    case 2: return new Tesla{};
    }
    return nullptr;
}
```

我们赛车游戏中的所有汽车都从➊中的基类汽车派生。每个具体汽车都必须重写speed，这是基类Car中的一个纯虚函数。在➋中你



看到几辆不同的汽车，整个游戏自然会提供更多。接下来，在 6 中，你会看到一个工厂函数 CreateCar，它可以根据索引创建不同的汽车。此方法对我们的示例至关重要。它了解各种具体汽车类型。基于一个整数值，CreateCar 返回在堆上分配的具体汽车。也许此方法由构建环境创建，具体取决于我们赛车游戏的版本。

有了游戏的这部分最小内容，让我们假设游戏中有一个显示最快可用汽车的对话框。一个专用函数 FastestCar，通过实例化每个可用汽车的对象并比较速度来确定汽车。显然，速度最高的就是最快的汽车。清单 12.11 显示了一个实现。

```cpp
int FastestCar()
{
   int max = -1;
   int maxId = -1;
   for(int i = 0; i < 3; ++i) {
      auto car = CreateCar(i);
      if(car->speed() > max) {
         max = car->speed();
         maxId = i;
      }
      delete car;
   }
   return maxId;
}
```

该方法非常简单，但它给出了我们想要的数字，以后可以用来显示最快的汽车。这种方法的缺点是，哪辆汽车最快的信息在编译时就已确定。无需浪费运行时间。正是在这里，我们可以应用 C++20 提供的所有新编译时元素，正如清单 12.12（第 313 页）所展示的那样。

```cpp
struct Car { // Base class for all cars
    virtual ~Car() = default;
    constexpr virtual int speed() const = 0;
};

// Various concrete cars with individual speed
struct Mercedes : Car {
    constexpr int speed() const override { return 5; }
};
struct Toyota : Car {
    constexpr int speed() const override { return 6; }
};
struct Tesla : Car {
    constexpr int speed() const override { return 9; }
};

// A factory function to create a car
constexpr Car* CreateCar(int i)
{
    switch(i) {
    case 0: return new Mercedes();
    case 1: return new Toyota();
    case 2: return new Tesla();
    }
    return nullptr;
}
```

我们首先在基类 Car 的虚拟抽象方法 speed 中添加 constexpr。与构造函数类似，当编译器提供实现时，析构函数是隐式 constexpr 的。因此，无需更改虚拟默认析构函数。

同样，对于基类中的 speed，所有派生类中重写的方法也都标记为 constexpr。

剩下要做的是将 CreateCar 和 FastestCar 标记为 constexpr。后者在清单 12.13（第 314 页）中显示，尽管这一更改不言而喻。

```cpp
constexpr int FastestCar()
{
    int max = -1;
    int maxId = -1;
    for(int i = 0; i < 3; ++i) {
        const auto* car = CreateCar(i);
        if(car->speed() > max) {
            max = car->speed();
            maxId = i;
        }
        delete car;
    }
    return maxId;
}
```

就这样。我们现在可以在编译时使用 FastestCar 并确定最快汽车的索引。存储此索引，并在运行时准备好该值，无需额外开销或计算时间。

之所以可能，是因为在 C++20 中我们可以拥有

- constexpr 析构函数；
- constexpr 的虚拟函数；
- constexpr 函数中的动态内存分配。

唯一的警告是 CreateCar 返回的原始指针。令人遗憾的是，std::unique_ptr 在 C++20 中不是 constexpr 的。在生产代码中，我可能会编写一个微小的自定义 unique_ptr 来整理我的代码。清单 12.14 展示了这如何更改代码。

```cpp
constexpr unique_ptr<Car> CreateCar(int i)
{
    switch(i) {
        case 0: return new Mercedes{};
        case 1: return new Toyota();
        case 2: return new Tesla();
    }

    return nullptr;
}

constexpr int FastestCar()
{
    int max = -1;
    int maxId = -1;
    for(int i = 0; i < 3; ++i) {
    if(auto car = CreateCar(i); car->speed() > max) {
        max = car->speed();
        maxId = i;
    }
    }

return maxId;
}
```

我非常希望在 C++23 中，你可以编写如清单 12.14（第 314 页）所示的代码。

## 12.5 consteval：在编译时保证执行操作

C++20 为编译时世界带来了一个新关键字：consteval。此关键字可用于标记函数，强制编译器始终在编译时对其求值。如果输入值不允许这样做，你会得到编译器错误。总的来说，consteval 的工作方式与 constexpr 完全相同，那里不允许的所有语句在 consteval 函数中也不允许。与 constexpr 的重大区别在于，consteval 没有双重性质。我们现在有能力区分三种情况：

- 1 consteval：仅编译时。如果函数无法在编译时求值，或函数在编译时路径中包含禁止的语句，则会出现编译错误。

- 2 constexpr：编译时或运行时。取决于输入值以及结果值是否在编译时使用，它会在编译时求值，但也可以在运行时执行。

- 3 无属性：常规运行时函数。仅在运行时执行。

![](img/bbaff37bce544830ce49dff9e08d5e59_316_0.png)

图 12.1：不同编译时修饰符的分类。

图 12.1 显示了上述描述的可视化表示。

在希望确保某个函数的代码永远不会进入二进制文件，或希望值在编译时计算的场景中，使用 consteval 非常有用。

### 12.5.1 as_const：consteval 的一个用例

从 constexpr 中，你可能知道，拥有一个 constexpr 函数只是其中一部分。要强制在编译时执行，函数需要被强制进行编译时求值。实现此目的的方法是将函数的结果赋给一个 constexpr 变量，如清单 12.15 所示。

```cpp
constexpr int ExpensiveCalculation(int base)
{
    return base + 1; // Well, ... expensive
}
```

```cpp
void Use()
{
    auto        value1 = ExpensiveCalculation(2);  // run-time
    constexpr auto value2 = ExpensiveCalculation(2); // compile-time

    //++value2;   Doesn't compile, value2 is const
}
```

在清单 12.15（第 316 页）中，① 是运行时调用，因为该值在编译时不需要。你的编译器和优化器可能会持不同意见并无论如何给出结果，但从标准角度来看，且不押注于优化能力，② 在运行时被调用。

这就是为什么我们通常将变量设为 constexpr，正如 ③ 所示。我们实际上强制编译器在编译时评估变量的值。除了变量上 constexpr 关键字的额外字符外，这种方法没问题……只要你不需要以后更改变量。这就是 ④ 所示的内容，由于递增无法编译，这行代码只是一个注释。原因是 constexpr 变量隐含 const。你可以使用 C++ Insights 来查看这里发生了什么。

借助 consteval 和缩写函数模板（参见第 1.9 节，第 34 页），我们可以构建一个方便的小助手 as_constant：

```cpp
consteval auto as_constant(auto v)
{
    return v;
}
```

使用此助手，我们拥有超能力，可以做到以下几点：

```cpp
auto value2 = as_constant(ExpensiveCalculation(2)); // compile-time
++value2;   Compiles
```

因为 consteval 始终在编译时求值，我们可以将任何 constexpr 函数或常量值传递给 as_constant，从而强制对其进行编译时求值。可爱的结果是，我们可以摆脱变量的 constexpr，这使我们能够以后修改 value2，因为该变量不再是隐式 const。

as_const 有一个警告。此助手不仅要求构造函数是 constexpr，析构函数也必须是 constexpr。

### 12.5.2 为编译时检查强制编译时求值

虽然 as_constant 助手有其好处，但我希望进一步探讨如何使用 consteval 来改进你的代码。让我们假设我们想要构建一个字符串格式化函数 format，如清单 12.18 所示。

```cpp
template<class... Args>
string format(std::string_view fmt, const Args&... args);
```

format 函数是一个典型的可变参数模板，帮助我们保持类型安全。我们面临的一个问题是如何确保格式字符串与参数匹配。对于像 printf 这样的标准化元素，编译器会在编译时进行此类检查，并在发现格式说明符与类型不匹配时发出警告。问题在于，它们只能对已知的函数和类型执行此操作。对于我们的自定义 format 函数，它们无法做到，因为它们无法知道这里的 std::string_view（标准框 3.1，第 117 页）是否真正表示格式字符串。此外，当我们添加自定义格式说明符时，它们也会丢失。我们可以使用各种编译器特定属性来教会编译器这一点。这种方法需要额外的知识，并使代码依赖于编译器。更关键的是，我们必须记住这一步！难道不应该告诉编译器这种无人会注意的检查吗？

能够在我们用来编写其余代码的语言中编写此类检查是有益的，代码共享也是如此。如果我们仍然需要运行时检查，为什么要费心编写编译时检查呢？让我们通过稍微修改 format 的签名，或者更准确地说是格式字符串来解决这个问题，如清单 12.19 所示。

```cpp
template<class... Args>
string format(format_string<Args...> fmt, const Args&... args);
```




是的，这不算什么。我们所做的只是将 `std::string_view` 改为名为 `format_string` 的类型。`format` 的参数包 `Args` 被转发到 `format_string`，但只转发类型，不转发值。这看似是一个小改动，但正是这个改动使得其余机制成为可能。现在，`format_string` 知道格式字符串和类型。请记住，此时我们不需要关心实际值。检查仅关乎格式说明符是否与给定类型匹配。`format_string` 背后是什么？请自行查看清单 12.20。

```cpp
template<class... Args>
struct basic_format_string {
  std::string_view str; // A Holds the actual format string
};

template<class T>
requires std::is_convertible_v<const T&, std::string_view>
consteval basic_format_string(
  const T& s) // B A consteval constructor
: str(s)
{
  string out();
  // C Use the regular format function
  Formatter(out, str, Args{...});
}
};

// D Make constructor working without arguments
template<class... Args>
using format_string =
  basic_format_string<type_identity_t<Args>...>;
```

你可以看到，`format_string` 是一个存储 `std::string_view` 的结构体模板。这个 `std::string_view` 之前在 `format` 的签名中被暴露出来。`basic_format` 额外拥有的只是一个 consteval 构造函数。但这正是关键。得益于其他放宽限制，即 `constexpr` 函数中的动态分配，我们可以将 `std::string` 与常规 `Formatter` 函数一起使用。在运行时执行实际格式化的代码与利用格式化错误时触发的抛出的编译时代码共享，从而产生编译时错误。

这是各种看似独立的特性如何结合在一起的示例。constexpr 的威力帮助我们将构造函数强制在编译时执行。然后，编译时的动态分配允许 constexpr std::string。这样的编译时 std::string 使我们能够在编译时共享格式化器代码。完全不需要专门的检查函数。

我想指出的一个注意事项在于 6。整个机制仅适用于默认可构造的类型。仔细观察会发现，在 7 中我使用 Args 通过花括号初始化创建所有必要参数。

### 12.5.3 is_constant_evaluated 并不能使其成为编译时

从上一节我们学到只能在常规 if 中使用 std::is_constant_evaluated。这带来了另一个注意事项。我们不能在 std::is_constant_evaluated 路径中调用 constexpr 函数。请参考清单 12.21 中的示例。

```cpp
constexpr int CompileTime(int i)
{
    return i;
}

constexpr int Dual(int i)
{
    if(std::is_constant_evaluated()) {
        return CompileTime(i) + 1;
    } else {
        return 42;
    }
}
```

我们有一个 constexpr 函数 Dual。在这个函数内部，使用 std::is_constant_evaluated() 来确定模式。我们希望在编译时调用 CompileTime。这是一个 constexpr 函数，因此必须在编译时执行。乍一看代码看起来合理，但如果你将其交给编译器，它会拒绝这段代码。问题在于机制内部的工作方式，特别是针对运行时。`std::is_constant_evaluated()` 用于运行时 if。正如我们在 §12.2.2 第 309 页中学到的那样。对于运行时路径，`std::is_constant_evaluated()` 返回 `false`，使得代码看起来像这样：

```cpp
constexpr int Dual(int i)
{
    if(false) {
        return CompileTime(i) + 1;
    } else {
        return 42;
    }
}
```

现在，它始终为 false，但其函数体仍然存在。优化器或编译器会在某个时刻将其移除，因为它们理解那段代码对运行时来说是死代码。然而，这发生在 `if` 函数体被求值之后。但这次求值会触发对 `CompileTime`（我们的 constexpr 函数）的调用。调用这个函数需要传递参数 `i`，而此时 `i` 是一个运行时值。这是一个运行时值，这使得在编译时上下文之外对 `CompileTime` 进行求值变得不可能，从而导致编译器错误。

## 12.6 constexpr：在编译时初始化非 const 对象

本节讨论的新关键字 `constinit` 与 `constexpr` 或 `consteval` 略有不同。虽然 `constexpr` 和 `consteval` 都直接导致变化，但 `constinit` 是一种断言，用于断言变量是通过常量初始化进行初始化的。

因此，`constexpr` 的范围仅限于具有静态存储期的变量，例如全局变量或静态变量。第 322 页的表 12.2 提供了不同编译时关键字及其应用领域的概述。

表 12.2：constexpr、consteval 和 constinit 的应用领域。

| 关键字 | 功能 | 局部变量 | 全局变量 | 局部静态变量 |
|---|---|---|---|---|
| constexpr | ✓ | ✓ | ✓ | ✓ |
| consteval | ✓ | | | |
| constinit | | | ✓ | ✓ |

### 12.6.1 静态初始化顺序问题

断言变量在编译时初始化在你正在与所谓的静态初始化问题作斗争时非常有价值。请参考清单 12.23 中的代码。

```cpp
struct Air {
Air(int amount)
: _amount{amount}
{
}

void Consume(int v) { _amount -= v; }
int Available() const { return _amount; }

private:
int _amount;
};

struct Human {
Human(int breath);
};

Air air(9); 4 Create global air object
Human human(5); 5 Create global human object

Human::Human(int breath)
{
air.Consume(breath); 6 Depends on air
}
```

这里有两个数据结构，Air 和 Human。每当创建 Human 对象时，该对象会消耗空气。因此，在 Human 的构造函数中有一个对 air.Consume 的调用。当然，处理全局变量时你无论如何都应该小心，但有时这就是我们（不得不）编写的代码。

我首先要指出的是，Air 在声明中完全实现。它也可能是这些仅头文件类型之一。出于某种原因，Human 只声明了其构造函数，但实现是外联的。想象它在一个 cpp 文件中。

第二点是，在 A 和 B 中，每种数据类型都创建了两个对象。Air 对象最初包含足够供单个 Human 对象使用的空气。

现在的问题是，如果我们在 main 中检查 air.Available，返回的数字是多少？好吧，数学很简单，9 - 5 = 4。我们是否同意 4 是……我们的预期？就所呈现的代码而言，这个预期是正确的。

那么，如果代码稍作更改，如清单 12.24 所示，会怎样？

```cpp
1 Human human(5);   B Create global human object
2 Air air(9);   A Create global air object
```

这里的区别在于，Human 对象在 Air 对象之前被创建。你还认为 air.Available 的结果是 4 吗？如果不是，结果是什么？

答案是 9。因为在 human 构造时 air 尚未构造。这就是所谓的静态初始化问题。代码可能会运行一段时间，直到某次重构移动了这两个变量的位置。也许它们位于两个不同的翻译单元中，而新的构建系统选择了不同的编译顺序。砰，我们的程序就毫无明显原因地开始表现不同了。

将 Air 的构造函数设为 constexpr 是修复这种情况的一种方法。清单 12.25 中显示的代码可以正常工作，无论 air 和 human 两个对象的声明顺序如何。

```cpp
struct Air {
    constexpr Air(int amount)
        : _amount(amount) {
}
void Consume(int v) { _amount -= v; }

int Available() const { return _amount; }

private:
int _amount;
};
```

### 12.6.2 确保编译时初始化

constexpr 通过引入常量初始化帮助我们修复这种情况，这很棒，但我们如何确定呢？答案是我们不能。只需一些重构，从构造函数中移除 constexpr 即可。这就是 constinit 发挥作用的地方。constinit 的任务是断言发生了常量初始化。一旦应用于必须在编译时初始化的变量，如清单 12.26 所示，如果条件不满足，编译器将返回错误。

```cpp
Human human(5); B Create global human object
constinit Air air(9); A Create global air object
```

你可以说 constinit 所做的一切就是检查对象的构造函数是 constexpr 或 consteval。

表 12.3：constexpr 和 constinit 的含义。

| 关键字 | 含义 |
|---|---|
| constexpr | 在编译时求值，运行时为 const |
| constexpr const | 冗余，仅使用 constexpr，它隐含 const |
| consteval | 在编译时求值，运行时可更改 |
| consteval const | 代码异味。仅使用 constexpr |


在这里应用 constinit 正是所需要的。我们不能对变量 air 使用 constexpr。这隐含了一个 const，使得无法从 air 中深呼吸。你可以将 constexpr 视为 constinit 加上 const。这使我们能够进行区分。

第 324 页的表 12.3 概述了 constexpr 和 constinit 的含义。表中还列出了应避免的内容。

## 要点速览

- 在 constexpr if 中永远不要使用 std::is_constant_evaluated。
- 使用 constinit 来断言常量初始化，从而防止静态初始化问题。

## 缩写词

- ABI 二进制应用接口。
- ADL 参数依赖查找。
- API 应用程序编程接口。
- ASCII 美国信息交换标准代码。
- AST 抽象语法树。
- BCD 二进制编码数字。
- CRTP 奇异递归模板模式。
- CTAD 类模板参数推导。
- DesDestructor 定义已删除移动赋值。
- EBO 空基类优化。
- FSM 有限状态机。
- GP 泛型编程。
- IDE 集成开发环境。
- IEEE 电气和电子工程师学会。

- ISBN 国际标准书号。
- MRN 医疗记录号。
- NaN 非数字。
- NTTP 非类型模板参数。
- OOP 面向对象编程。
- PIMPL 指向实现的指针。
- POSIX 可移植操作系统接口。
- RVO 返回值优化。
- SFINAE 替换失败不是错误。
- STL 标准模板库。
- TCP/IP 传输控制协议 / 互联网协议。
- TMP 模板元编程。
- UB 未定义行为。
- UDL 用户定义字面量。
- UI 用户界面。

## 参考文献

- [1] H. Sutter, "GotW #94 解决方案：AAA 风格（几乎总是使用 auto）"。[在线]。可用：https://herbsutter.com/2013/08/12/gotw-94-solution-aaa-style-almost-always-auto/
- [2] D. Knuth, 《计算机程序设计艺术：第 1 卷：基本算法》。Pearson Education, 1997。[在线]。可用：https://books.google.de/books?id=x9AsAwAAQBAJ
- [3] A. S. Tanenbaum, 《计算机网络》，第 5 版。Prentice Hall PTR, 2011。
- [4] P. Sommerlad, "C++Now 2019: Peter Sommerlad "DesDeMovA 法则""。[在线]。可用：https://www.youtube.com/watch?v=f4iIHN3_IIA
- [5] V. Zverovich, "std::format 改进"，2021 年 2 月。[在线]。可用：http://wg21.link/p2216r3

## 索引

### A

- ABI ........................ 140
- ADL ........................ 179
- 聚合 ...... 193, 223–227, 229, 323, 234–237, 239, 241, 242, 244, 246, 250, 252, 254, 294, 295
- API ..... 70, 73, 138, 141, 158, 212, 242, 274
- ASCII ...................... 79
- AST ........................ 140

### B

- BCD ........................ 194

### C

- C++11
  - 用户定义字面量 ..... 258
  - 用户提供 vs. 用户声明 ... 224
- C++14
  - 数字分隔符 ......... 148
  - 示例元素 .......... 10
  - 泛型 Lambda ........... 210
  - Lambda 初始化捕获 ....... 215
  - 变量模板 ........ 19
- C++17
  - constexpr if .............. 41
  - std::optional ............. 45
  - std::string_view .......... 117
  - 类模板参数推导 ... 241
- 类模板参数推导指南 . . . . . . . . . . 244
- 折叠表达式 ............ 20
- concept ..................... 18
- consteval ................... 301, 321
- constexpr ................... 301, 317
  - 函数 .................... 301, 317
  - if .......................... 309
  - 变量 .................... 301, 303, 316
- constinit ................... 301, 325
- constrained
  - auto 返回类型 ........ 40
  - auto 类型 .............. 38
  - auto 变量 .......... 38
  - 析构函数 .............. 47
- constraint
  - 临时 .................. 30, 50
  - 占位符类型 ........ 22
  - 占位符变量 .... 40
  - 类型 .................... 22, 23, 41
- 协程 ................... 65, 67–77, 83, 84, 86, 89, 91, 95, 97, 99–102, 104–106
  - 异步生成器 ............. 85, 87, 93
  - 生成器 ................... 70, 72, 73, 82, 88, 91, 95, 97
  - 有栈 .................... 69, 101
  - 无栈 ................... 69
- CRTP ........................ 126
- CTAD ........................ 126, 241, 244, 254, 272, 273

### D

- 指定初始化器 . . . . . . . . . . 225-232, 234, 246
- DesDeMovA ................... 97

### E

- EBO . . . . . . . . . . . . . . . . . . . . 295, 296

### F

- fmtlib . . . . . . . . . . . . . . . . . . 153
- 折叠表达式 . . . . . . . . . . . 20, 28, 261, 262
- FSM . . . . . . . . . . . . . . . . . . . 69, 70, 73, 95
- 函数模板
  - 可变参数 . . . . . . . . . . . . . . . . 18

### G

- 全局模块片段 . . . . . . . . . 135
- GP . . . . . . . . . . . . . . . . . . . 17, 34

### H

- 头文件单元 . . . . . . . . . . . . . . 134-136, 143

### I

- IDE . . . . . . . . . . . . . . . . . . . 38
- IEEE . . . . . . . . . . . . . . . . . . 252
- iostream . . . . . . . . . . . . 148-155, 159, 162, 166, 174
- ISBN . . . . . . . . . . . . . . . . . 205, 206, 209
- 迭代器
  - 双向 . . . . . . . . . . . . 123
  - 连续 . . . . . . . . . . . . . 123
  - 正向 . . . . . . . . . . . . . . . 123
  - 输入 . . . . . . . . . . . . . . . . 123
  - 输出 . . . . . . . . . . . . . . . 123
  - 随机访问 . . . . . . . . . . . . 123

### L

- Lambda
  - 无捕获 . . . . . . . . . . . . . 208
  - 泛型 . . . . . . . . . . . . . . . 210, 211
  - 泛型可变参数 . . . . . . . . . . . 213

### M

- 模块 . . . . . . . . . . . . . . . . . 134, 143
  - 实现 . . . . . . . . . . . 135, 136
  - 接口 . . . . . . . . . . . . . . 135, 136
  - 命名 . . . . . . . . . . . . . . . 134-136, 139, 140, 143
- MRN . . . . . . . . . . . . . . . . . . 176, 177, 186

### N

- NaN . . . . . . . . . . . . . . . . . . 188, 251
- NTTP . 31, 33, 37, 94, 172, 210, 249-254, 256, 258, 265

### O

- OOP . . . . . . . . . . . . . . . . . . 81
  - 外部定义 . . . . . . . . . . . . . 142

### P

- 参数包展开 . . . . . . . . . . . . 20
- 参数包 . . . . . . . . . . . . 20
- PIMPL . . . . . . . . . . . . . . . . . 140
- POSIX . . . . . . . . . . . . . . . 153, 241, 242, 270
- Promise 类型 . . . . . . . . . . . . . 71
- 拉取模型 . . . . . . . . . . . . . . 118
- Purview . . . . . . . . . . . . . . . . 136

### R

- 范围 . . . . . . . . . . . . . . . . . 114
  - 适配器 . . . . . . . . . . 118-122, 124, 126-129
  - 算法 . . . . . . . . . . . . . 116, 122
  - 通用 . . . . . . . . . . . . . . 114, 120
  - 概念 . . . . . . . . . . . . . . 124
  - 惰性 . . . . . . . . . . . . . . . . 118
  - 带大小 . . . . . . . . . . . . . . . 115
  - 视图 . . . . . . . . . . . . . . . . 117, 124
- requires
  - 子句 . . 22, 23, 26, 41, 44, 45, 47-50, 63, 64
  - 表达式 . . . . . . . . . . . 23-29, 38, 41, 63
- RVO .................... 230, 231

### S

- s ........................ 139, 140, 143
- 哨兵类型 ............ 115
- SFINAE ................... 21, 40
- STL . 17, 29, 39, 57, 58, 62, 106, 107, 110–115, 119, 124, 126, 132, 188, 197, 220, 232, 256, 269, 277–279, 284, 286, 289

### T

- 模板
  - 简化函数 34, 36, 39, 271, 308, 317
  - 类 .................... 56, 299
  - 函数 ..... 34, 35, 40, 41, 56, 57, 64, 66, 244, 247, 250, 256, 260, 261, 269, 308
  - 变量 ................. 264
  - 变量 ..... 17, 88, 127, 153, 154, 170, 211, 214, 215, 258, 264, 318
  - 可变参数函数 ........ 20, 21, 76
- TMP ...................... 17, 19

### U

- UB ..... 89, 106, 110, 111, 118, 204, 218, 269, 277, 292
- UDL ...................... 257, 258, 264, 265
- UI ....................... 145

