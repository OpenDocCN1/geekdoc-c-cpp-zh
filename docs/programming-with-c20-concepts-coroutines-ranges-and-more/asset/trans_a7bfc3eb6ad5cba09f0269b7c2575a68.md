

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

