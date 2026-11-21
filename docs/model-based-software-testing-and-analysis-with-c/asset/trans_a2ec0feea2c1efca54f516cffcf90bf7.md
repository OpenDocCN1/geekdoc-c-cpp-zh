

## 6.4 练习

- 1. 使用 mpv 探索一个程序，将 MaxTransitions 设置得足够低，使得 FSM 未被完全探索。尝试几个不同的 MaxTransitions 值。mpv 是否似乎以深度优先、广度优先或其他方式探索 FSM？

## 7 使用特性和组合构建模型程序

在本章中，我们描述了两种大规模构建模型程序的机制：*特性*和*组合*。每种机制都提供了一种组合模型程序的方法，以创建新的模型程序，或者将模型程序编写为由若干部分组成的集合，这些部分本身就是完整（或近乎完整）的模型程序。

这两种机制都非常灵活，可以以多种方式使用。在第 14 章中，我们使用它们来建模交互特性。在本章中，我们使用它们将分析和测试限制在特定感兴趣的场景中。我们还展示了如何在分析中使用组合来检查由动作序列定义的*时序属性*。

### 7.1 场景控制

将分析和测试限制在特定感兴趣运行的问题称为*场景控制*。场景控制是必要的，因为我们通常编写模型程序作为规范或*契约*，因此它描述了实现必须执行、可能执行和不得执行的所有内容。因此，模型程序通常描述大量运行。在分析时，尤其是在测试时，我们通常不希望考虑所有这些运行。我们希望将考虑范围限制在特定的*场景*中：与某个问题相关的运行集合（可能只有一个）。

这里有一个例子说明为什么我们需要场景控制。图 7.1 显示了我们通过探索在第 5 章第 5.6 节中开发的客户端/服务器模型程序所获得的真实 FSM。这个 FSM 有许多路径；每条路径描述一个不同的运行。但是，考虑每个运行是否有用？换句话说，每个运行是否都有不同的效果？让我们仔细看一下。图 7.2 显示了所有运行的前几个转换，其中客户端和服务器各自执行第 2 章图 2.2 中所示协议的初始动作：服务器执行 `Socket`、`Bind`，

![](img/7e12713effe728945bb223d2587b52e8_133_0.png)

图 7.1. 客户端/服务器：真实 FSM。

and Listen，客户端执行 socket。有几个运行中，客户端 socket 动作穿插在不同的服务器动作之间。我们知道所有这些运行都必须是等价的，因为客户端和服务器直到客户端的 connect 动作才开始交互。在此之前，客户端和服务器动作的交错顺序不会产生任何影响。事实上，所有这些运行都到达相同的状态。还有几个其他运行，其中服务器在客户端连接之前执行 Close。之后不会发生任何有趣的事情，因此这些运行以死状态结束。在通常情况下，如果我们想查看客户端和服务器连接后发生的情况，我们可以用单个运行替换图 7.2 中的所有运行，而不会丢失任何有用信息。

![](img/7e12713effe728945bb223d2587b52e8_134_0.png)

图 7.2. 客户端/服务器：所有运行的前几个转换。

这个例子表明，我们通常在事先——在任何探索或测试之前——就知道不想考虑某些运行。我们需要一种方法在自动化分析和测试中使用这种事先知识——或其他偏好。但我们不想将限制放入模型程序本身。我们希望将描述所有允许行为的契约模型程序与场景控制（我们引入的用于关注有趣运行的限制）分开。然后，我们可以使用同一个契约模型程序来分析或测试许多不同的场景。特性和组合使这成为可能。

### 7.2 特性

特性是一组相关的状态变量和动作，可以选择性地包含在模型程序中或从中排除。特性使得可以在单个源程序文件（或文件集合）中为模型程序定义不同的配置，这些配置包含不同的特性子集。此外，特性可以组合用于场景控制。

#### 7.2.1 定义特性

要定义特性，请在类中声明其状态变量、动作方法和启用方法。特性名称是类名。使用 `[Feature]` 特性标记该类。

每个特性都可以选择性地包含在模型程序中或从中排除。未标记 `[Feature]` 特性的类始终包含。在特性中声明的状态变量应仅由该特性使用。由多个特性使用的状态变量应声明在不是特性的类中，因此它们始终会被包含。

图 7.3 显示了客户端/服务器模型程序的一个版本的摘录，其中客户端和服务器是独立的特性（与第 5 章图 5.7–5.10 中的原始版本相比）。所有状态变量都由客户端和服务器使用，因此它们保留在不是特性的 `ClientServer` 类中。状态变量声明为 `internal` 以便在特性类中可访问。客户端和服务器的动作方法和启用条件声明在新的 `Client` 和 `server` 类中，这些类是特性。

#### 7.2.2 包含或排除特性

特性通过在 `LibraryModelProgram` 构造函数（第 6 章，第 6.2.1 节）中命名它们来包含在模型程序中。此构造函数有一个可选的第三个参数，即一组命名要包含的特性的字符串。如果省略此参数，则包含所有特性。您可以编写多个工厂方法，每个方法命名特定的特性组合。调用工具时，使用命名您要包含的特性的工厂方法。

在图 7.3 中，工厂方法 `createServerOnly` 命名了服务器特性但未命名客户端。此命令在仅包含服务器特性的客户端/服务器模型程序上运行 `mpv`。

```
mpv /r:ClientServer.dll ClientServer.Factory.CreateServerOnly
```

图 7.4 显示了 `mpv` 显示的图表。客户端特性已从模型程序中排除，因此只有少数服务器动作被启用（即不涉及与客户端通信的那些动作）。

#### 7.2.3 组合特性

特性可以组合以建模实现中的交互特性，或实现场景控制。要组合特性，请将其中一些动作方法命名为相同的名称。非特性类（始终包含在模型程序中）中的动作方法也可以具有相同的名称。所有名称相同的动作方法都是同一动作的部分；它们一起执行。仅当所有启用条件都满足时，组合动作才被启用。

```csharp
namespace ClientServer
{
    ...
    static class ClientServer
    {
        // State variables used by all features
        internal static Socket serverSocket = Socket.None;
        ...
    }
    [Feature]
    static class Server
    {
        // Server action methods and enabling conditions
        ...
        public static bool ServerSocketEnabled()
        ...
        [Action]
        public static void ServerSocket()
        ...
    }
    [Feature]
    class Client
    {
        // Client action methods and enabling conditions
        ...
    }
    // Factory class, several factory methods select different features
    public static class Factory
    {
        // No features argument in constructor, include all features
        public static ModelProgram Create()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                "ClientServer");
        }
        // Features argument in constructor, include just that feature
        public static ModelProgram CreateServerOnly()
        {
            return new LibraryModelProgram(typeof(Factory).Assembly,
                "ClientServer",
                new Set<string>{"Server"}); //feature
        }
    }
}
```

图 7.3. 客户端/服务器：带有特性的模型程序（摘录）。

