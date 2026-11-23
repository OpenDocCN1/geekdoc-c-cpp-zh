

通过将调用转发给被包装的 Logger 实例的 log() 成员函数。在此调用中，给定的 string_view 被转换为字符串，日志级别被硬编码为 Info。

```
AdaptedLogger::AdaptedLogger() { println("AdaptedLogger constructor"); }

void AdaptedLogger::log(string_view message)
{
    m_logger.log(Logger::LogLevel::Info, string { message });
}
```

## 使用适配器

因为适配器的存在是为了为底层功能提供更合适的接口，所以它们的使用应该简单明了且针对特定情况。鉴于之前的实现，以下代码片段针对日志功能使用了新的简化接口：

```
AdaptedLogger logger;
logger.log("Testing the logger.");
```

它产生以下输出：

```
Logger constructor
AdaptedLogger constructor
2023-08-12 14:06:53.3694244: [INFO] Testing the logger.
```

## 代理模式

代理模式是几种将类的抽象与其底层表示分离的模式之一。代理对象充当真实对象的代用品。当使用真实对象会耗时或不可能时，通常会使用此类对象。例如，考虑一个文档编辑器。文档可能包含多个大对象，例如图像。在打开文档时，文档编辑器可以不加载所有这些图像，而是用代理对象替换所有图像。这些代理不会立即加载图像。只有当用户在文档中向下滚动并到达图像时，文档编辑器才会要求图像代理自行绘制。此时，代理将工作委托给真实的图像对象，后者加载图像。

代理还可以用于正确地向客户端屏蔽某些功能，同时确保客户端甚至无法使用强制类型转换来绕过屏蔽。

### 示例：隐藏网络连接问题

考虑一个联机游戏，其中 Player 类表示已加入游戏的互联网上的人员。Player 类包含需要网络连接的功能，例如即时消息功能。如果某个玩家的连接变得无响应，代表该人员的 Player 对象将不再能接收即时消息。

由于你不想向用户暴露网络问题，因此可能需要一个单独的类来隐藏 Player 的网络部分。这个 PlayerProxy 对象将替代实际的 Player 对象。要么该类的客户端始终使用 PlayerProxy 类作为真实 Player 类的守门人，要么系统会在 Player 变得不可用时替换为 PlayerProxy。在网络故障期间，`PlayerProxy` 对象仍然可以显示玩家的姓名和最后已知状态，并且在原始 `Player` 对象无法工作时仍能继续运行。因此，代理类隐藏了底层 `Player` 类的一些不良语义。

### 代理的实现

第一步是定义一个包含 `Player` 公共接口的 `IPlayer` 接口：

```
class IPlayer
{
public:
    virtual ~IPlayer() = default; // Always virtual destructor.
    virtual string getName() const = 0;
    // Sends an instant message to the player over the network and
    // returns the reply as a string.
    virtual string sendInstantMessage(string_view message) const = 0;
};
```

`Player` 类按如下方式实现 `IPlayer` 接口。假设在此示例中，`sendInstantMessage()` 需要网络连接才能正常工作，如果网络连接断开则会引发异常。

```
class Player : public IPlayer
{
public:
    string getName() const override;
    // Network connectivity is required.
    // Throws an exception if network connection is down.
    string sendInstantMessage(string_view message) const override;
};
```

`PlayerProxy` 类也实现 `IPlayer` 接口，并包含另一个 `IPlayer` 实例（“真实”的 `Player`）：

```
class PlayerProxy : public IPlayer
{
public:
    // Create a PlayerProxy, taking ownership of the given player.
    explicit PlayerProxy(unique_ptr<IPlayer> player);
    string getName() const override;
    // Network connectivity is optional.
    string sendInstantMessage(string_view message) const override;
private:
    bool hasNetworkConnectivity() const;
    unique_ptr<IPlayer> m_player;
};
```

构造函数获取给定 `IPlayer` 的所有权：

```
PlayerProxy::PlayerProxy(unique_ptr<IPlayer> player)
    : m_player { move(player) } { }
```

`getName()` 成员函数只是将调用转发给底层玩家：

```
string PlayerProxy::getName() const { return m_player->getName(); }
```

PlayerProxy 的 sendInstantMessage() 成员函数的实现会检查网络连接，并要么返回默认字符串，要么转发请求。这隐藏了底层 Player 对象的 sendInstantMessage() 成员函数在网络连接断开时会引发异常这一事实。

```
string PlayerProxy::sendInstantMessage(string_view message) const
{
    if (hasNetworkConnectivity()) { return m_player->sendInstantMessage(message); }
    else { return "The player has gone offline."; }
}
```

### 使用代理

如果代理编写良好，使用它应该与使用任何其他对象没有区别。对于 PlayerProxy 示例，使用代理的代码可能完全不知道它的存在。以下函数旨在在玩家获胜时调用，可能处理的是实际的 Player 或 PlayerProxy。代码能够以相同的方式处理这两种情况，因为代理确保了有效的结果。

```
bool informWinner(const IPlayer& player)
{
    auto result = player.sendInstantMessage("You have won! Play again?");
    if (result == "yes") {
        println("{} wants to play again.", player.getName());
        return true;
    }
    else
    // The player said no, or is offline.
    println("{} does not want to play again.", player.getName());
    return false;
}
```

## 迭代器模式

迭代器模式提供了一种机制，用于将算法或操作与其作用的数据结构分离。基本上，迭代器允许算法在不需要知道数据实际结构的情况下导航数据结构。乍一看，这种模式似乎与面向对象编程的基本原则相悖，即将数据和操作数据的行为组合在类中。虽然该论点在一定程度上是正确的，但迭代器模式并不主张从类中删除基本行为。相反，它解决了数据与行为紧密耦合时常见的两个问题。

数据与行为紧密耦合的第一个问题是，它排除了适用于多种数据结构的泛型算法。要编写泛型算法，你需要某种标准机制来导航/访问数据结构的内容，而无需了解具体结构。

数据与行为紧密耦合的第二个问题是，有时很难添加新行为。至少，你需要访问数据对象的源代码。但是，如果感兴趣的类层次结构是你无法更改的第三方框架或库的一部分呢？如果能在不修改保存数据的原始类层次结构的情况下，添加一个作用于数据的算法或操作，那将非常好。

你已经在标准库中见过迭代器模式的一个示例。从概念上讲，标准库迭代器提供了一种机制，用于操作或算法访问序列中的元素容器。名称来自英文单词 iterate，意思是“重复”。它适用于迭代器，因为它们重复在序列中向前移动的动作以到达每个新元素。在标准库中，泛型算法使用迭代器来访问其操作的容器中的元素。通过定义标准迭代器接口，标准库允许你编写可以在任何提供适当接口迭代器的容器上工作的算法。你甚至可以为单个数据结构提供多个不同的迭代器。这允许算法以不同的方式导航该数据，例如，对于树数据结构，可以自顶向下和自底向上遍历。因此，迭代器允许你编写泛型算法，这些算法可以遍历数据结构的内容而无需了解任何关于结构的信息。图 33.6 显示迭代器作为中央协调器；操作依赖于迭代器，数据对象提供迭代器。

![](img/1e3dba313b3eae12647163eeefc3f762_1248_0.png)

第 25 章“自定义和扩展标准库”详细示例说明了如何为数据结构实现符合标准库规范的迭代器，这意味着该迭代器可以被标准库的泛型算法使用。

## 观察者模式

观察者模式用于让观察者由可观察对象（= 主题）通知。具体观察者会注册到它们感兴趣的可观察对象上。当可观察对象的状态发生变化时，它会将此更改通知所有已注册的观察者。使用观察者模式的主要好处是降低耦合度。可观察类不需要知道正在观察它的具体观察者类型。

### 示例：从主题公开事件

此示例由带有可变数量参数的通用事件组成。主题可以公开特定事件，例如主题数据被修改时引发的事件、主题数据被删除时引发的事件，等等。

### 可观察对象的实现

首先，定义一个可变参数类模板 Event。可变参数类模板在第 26 章“高级模板”中讨论。该类存储一个带有可变数量参数的函数映射。提供了一个 addObserver() 成员函数，以便以函数形式注册新观察者，当引发此事件时应通知该函数。addObserver() 返回一个 EventHandle

