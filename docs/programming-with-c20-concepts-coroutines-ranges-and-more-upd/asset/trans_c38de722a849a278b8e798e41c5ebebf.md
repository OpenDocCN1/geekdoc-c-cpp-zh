

首先。为了使此解决方案更高效，我们可以在 getNamedLogger 返回的 lambda 内部使用完美转发。我们不必这样做，但可以在转发字符串或其他资源密集型对象时避免一些副本，从而节省额外的分配和副本。第 212 页的清单 7.15 是一种可能的 C++17 实现，它使用了完美转发。

现在，可以通过调用 getNamedLogger 并以“Steering”作为参数来使用它，为转向器创建一个日志记录器。我们将结果存储在 auto 变量 steeringLogger 中。之后，我们可以像使用普通函数一样使用和调用 steeringLogger。我们可以传递一个或多个值，这些值由 getNamedLogger 为我们创建的 lambda 内部的 print 函数处理。好处是，用户引用变量 steeringLogger 和 brakeLogger，而不需要知道 getNamedLogger 以及为哪个系统传递什么值作为 origin。

```
1  // Logger for steering
2  auto steeringLogger = getNamedLogger("Steering"s);
3  // Logger for brakes
4  auto brakeLogger = getNamedLogger("Brake"s);
5  
6  steeringLogger("angle"s, 90); // Log a steering-related message
```

## 7.4.3 转发可变参数 lambda 参数

请记住，auto 代表一个模板参数。我们可以对它应用 decltype 以获取类型，并将其提供给 std::forward。诚然，引入 decltype 付出的代价很小，但它仍然不像应该有的那样干净和简单。目标是像编写普通模板一样编写此代码，创建一个名为 Ts 的可变参数包，并将其与 std::forward 一起使用。不需要 decltype。在 C++20 中，我们只需要在模板头中添加内容，并将参数类型从 auto 切换为所选的 Ts：

```
1  auto getNamedLogger(const std::string origin)
2  {
3      return [=]<typename... Ts>(Ts... args)
4      {
5          print(origin, std::forward<Ts>(args)...);
6  };
7  }
```

现在，我们拥有一个将模板和 lambda 的所有功能集于一身的 getNamedLogger 版本。它简洁，易于编写和阅读。

## 7.5 lambda 初始化捕获中的包展开

在之前的 getNamedLogger 示例中，我们假设在创建日志记录函数 origin 时只传递一个参数。这对于许多用例来说是一个很好的模式，但如果 getNamedLogger 应该接受多个参数怎么办？如果参数数量不固定怎么办？没错，这听起来像是 getNamedLogger 的可变参数模板版本。如果 origin 包含多个项目，这可能很有用。例如，考虑为制动系统创建一个日志记录器。初始 origin 是 "brake"。如果我们想区分日志消息来自左侧还是右侧，以及来自前方还是后方，我们需要三个变量来创建一个日志记录器："brake"、"left"、"front"。还有其他组件，其中初始的单个参数 origin 就足够了。一辆车只有一个方向盘，因此，这可能是一个一个参数就足够的情况。

为了满足新要求，getNamedLogger 本身需要成为一个可变参数模板。然后，所有 origins 都由 getNamedLogger 内部的 lambda 捕获，并且包被展开到 lambda 执行的 print 函数中。这是一个可能的实现：

```
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [=]<typename... Ts>(Ts &&... args)
    {
        print(origins..., std::forward<Ts>(args)...);
    };
}
```

只需进行一些小调整，我们就成功将新要求添加到了 getNamedLogger 中。但是有个问题。在第 213 页的 §7.4.3 中，我们增强了 getNamedLogger 的旧解决方案，以完美转发传递给 lambda 的可变参数到 print 函数。这是针对 lambda 本身的参数。通过将 getNamedLogger 设为可变参数模板，并让 lambda 捕获 getNamedLogger 的参数包，就有另一个浪费资源或应用完美转发的机会。假设我们传递较大的 std::string 对象作为 origins，完美转发将节省额外的分配。对于任何必须分配其内部资源的类型也是如此。为了妥善管理资源，我们必须找到一种方法将 origins 移动到 lambda 中。或者更准确地说，转发参数，因为并非每个参数都可以有效地移动。

## 7.2 C++14: Lambda 初始化捕获

Lambda 初始化捕获是与 C++14 一起引入的。它们允许在使用捕获列表在创建 lambda 期间在其内部创建一个新变量。此类 init-capture 的类型由 auto 推导。没有必要为 init-capture 选择与用于初始化它的名称不同的名称。

```
int x = 3;

auto l1 = [y = x] // A lambda init-capture, creating a new variable y with x as value
{
    return y;
};

auto l2 = [x = x] // The same name of x inside the lambda
{
    return x;
};
// Here x refers to the x of the lambda, not to the x in the outer scope
```

在 C++20 之前，没有直接的解决方案。我们中的许多人自然而然地尝试使用 init-capture 将 std::forward 应用于 lambda 捕获列表中的参数包，如下所示：

```
return [_origins=std::forward<Origins>(origins...)]
    <typename... Ts>(Ts... args)
```

还有其他可能的变体。最终，一个可行的 C++17 解决方案是在 getNamedLogger 内部使用 std::tuple。lambda 使用 init-capture tup 来捕获一个包含移动后的 origins 的 std::tuple 1。在这个第一个 lambda 内部，还需要另一个 lambda 2。这个第二个 lambda 被提供给我们原始 lambda 内部的 std::apply，以展开包装 tuple 的所有值。它在其参数列表 _origins 中将 tuple 元素作为一个包接收。在代码中，这看起来像这样：

```cpp
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    // 1 Create an init-capture of tuple and move origins into it
    return [tup = std::make_tuple(std::forward<Origins>(origins)...)]<typename... Ts>(Ts&&... args)
    {
        std::apply(
            // 2 A second lambda which is applied to the tuple values
            [&](const auto&... _origins) {
                print(_origins..., std::forward<Ts>(args)...);
            },
            tup);
    };
}
```

它可以工作，但对于简单的用例来说，很难解释这个解决方案。C++20 允许使用我所说的自然语法。init-captures 中的包展开允许在 lambda 的情况下对参数和捕获进行绝对完美的转发。不需要额外的分散注意力的元素。这使得 lambda 更好地融入语言。我们可以像使用任何其他元素一样使用它们。

```cpp
template<typename... Origins>
auto getNamedLogger(Origins&&... origins)
{
    return [..._origins = std::forward<Origins>(origins)]<typename... Ts>(Ts&&... args)
    {
        print(_origins..., std::forward<Ts>(args)...);
    };
}
```

我们在 lambda 捕获列表中创建一个新包，并将可变参数函数包中的所有参数移动或转发到 lambda 中。与我在第 216 页的清单 7.21 中展示的自然代码的唯一区别是，我们必须告诉编译器 `__origins` 是一个包。为此，我们必须在 init-capturer 之前添加省略号，使其变为 `...__origins`。如果你记得 init-captures 是隐式 auto 变量，你可以将此视为编写 `auto...__origins`，这与我们在其他地方使用省略号的方式一致。

```cpp
auto steeringLogger = getNamedLogger("Steering"s);
steeringLogger("angle"s, 90);

auto brakeLogger = getNamedLogger("Brake"s, "Left"s, "Front"s);
brakeLogger("force", 49);
```

在第 216 页的清单 7.21 中，我们可以看到如何使用 `getNamedLogger`。使用 `steeringLogger`，我们为转向器创建一个日志记录器，并使用额外参数 `angle` 和 `90` 在下面使用它。第二个日志记录器对象是 `brakeLogger`。在这里，我们在创建期间看到多个参数被传递给 `getNamedLogger`。之后，我们可以使用多个参数调用 `brakeLogger`。

## 7.6 使用 Concepts 限制 lambdas

Concepts 既适用于 lambdas，也适用于模板。我们已经看到，C++20 为我们提供了带有模板头的 lambdas。就 Concepts 而言，这意味着有三个位置可以出现限制。带有模板头的 lambda 可以通过使用 concept 而不是 `typename` 或 `class` 来声明参数，从而限制模板参数。与模板一样，requires 子句可以出现在模板头之后，方式与普通模板相同。最后但同样重要的是，lambda 可以有一个尾随 requires 子句。

这如何应用于 `getNamedLogger`？例如，在调用 `getNamedLogger` 时构造日志记录器时传递的参数会存储在 lambda 中。当我们查看传递给 `getNamedLogger` 的变量和 `getNamedLogger` 本身的生命周期时，事情变得有趣起来。我们传递给 `getNamedLogger` 的参数必须比 `getNamedLogger` 具有更长的生命周期。否则，我们

