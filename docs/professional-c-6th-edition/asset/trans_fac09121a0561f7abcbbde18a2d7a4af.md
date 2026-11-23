

移动事件会连续生成。如果用户按下鼠标上的一个按钮，会为该按钮按下操作生成一个“鼠标按下”事件。程序随后可以开始关注鼠标移动事件，允许用户“绘制”某个对象，并继续这样做，直到发生“鼠标释放”事件。每个操作系统都有自己命名和使用这些事件的方式，但总体思路是相同的：当事件发生时，它会以某种方式传播到不同的对象，以便采取适当的操作。

你可能会发现责任链模式与装饰器模式相似。然而，两者有所不同。你应该将责任链模式视为 if-else 级联的架构等价物，即找到第一个匹配项。而装饰器模式则用于扩展功能。

如你所知，C++ 没有任何用于图形编程的内置设施。它也没有事件、事件传输或事件处理的概念。责任链是一种合理的方法，可以让不同的对象有机会处理某些事件。

## 示例：事件处理

考虑一个绘图程序：一个带有窗口的应用程序，其中可以绘制形状。用户可以在应用程序窗口的某个位置按下鼠标按钮。如果发生这种情况，应用程序应该判断用户是否点击了一个形状。如果是，则要求该形状处理“鼠标按钮按下”事件。如果它决定不需要处理该事件，则将事件传递给窗口，窗口将有下一次机会处理该事件。如果窗口也对该事件不感兴趣，则将其转发给应用程序本身，应用程序是链中处理事件的最终对象。这是责任链，因为每个处理程序可以处理该事件，或将事件传递给链中的下一个处理程序。

## 责任链的实现

假设所有可能的事件都定义在如下枚举中：

```
enum class Event { LeftMouseButtonDown, LeftMouseButtonUp,
                   RightMouseButtonDown, RightMouseButtonUp };
```

接下来，定义了以下处理程序基类：

```
class Handler
{
public:
    virtual ~Handler() = default;
    // Omitted defaulted default ctor, copy/move ctor, copy/move assignment op.
    explicit Handler(Handler* nextHandler) : m_nextHandler { nextHandler } { }
    virtual void handleMessage(Event message) = 0;

protected:
    void nextHandler(Event message)
    {
        if (m_nextHandler) { m_nextHandler->handleMessage(message); }
    }

private:
    Handler* m_nextHandler { nullptr };
};
```

接下来，Application、Window 和 Shape 类是具体的处理程序，都继承自 Handler 类。在此示例中，Application 仅处理 RightMouseButtonDown 消息，Window 仅处理 LeftMouseButtonUp 消息，Shape 仅处理 LeftMouseButtonDown 消息。如果任何处理程序收到不认识的消息，它会调用链中的下一个处理程序。

```
class Application : public Handler
{
public:
    explicit Application(Handler* nextHandler) : Handler { nextHandler } { }

    void handleMessage(Event message) override
    {
        println("Application::handleMessage()");
        if (message == Event::RightMouseButtonDown) {
            println(" Handling message RightMouseButtonDown");
        } else { nextHandler(message); }
    }
};
```

```
class Window : public Handler
{
public:
    explicit Window(Handler* nextHandler) : Handler { nextHandler } { }

    void handleMessage(Event message) override
    {
        println("Window::handleMessage()");
        if (message == Event::LeftMouseButtonUp) {
            println(" Handling message LeftMouseButtonUp");
        } else { nextHandler(message); }
    }
};
```

```
class Shape : public Handler
{
public:
    explicit Shape(Handler* nextHandler) : Handler { nextHandler } { }

    void handleMessage(Event message) override
    {
        println("Shape::handleMessage()");
        if (message == Event::LeftMouseButtonDown) {
            println(" Handling message LeftMouseButtonDown");
        } else { nextHandler(message); }
    }
};
```

## 使用责任链

前一节实现的责任链可以按以下方式进行测试：

```
Application application { nullptr };
Window window { &application };
Shape shape { &window };
shape.handleMessage( Event::LeftMouseButtonDown );
println( "" );
shape.handleMessage( Event::LeftMouseButtonUp );
println( "" );
shape.handleMessage( Event::RightMouseButtonDown );
println( "" );
shape.handleMessage( Event::RightMouseButtonUp );
```

输出如下：

```
Shape::handleMessage()
Handling message LeftMouseButtonDown
Shape::handleMessage()
Window::handleMessage()
Handling message LeftMouseButtonUp
Shape::handleMessage()
Window::handleMessage()
Application::handleMessage()
Handling message RightMouseButtonDown
Shape::handleMessage()
Window::handleMessage()
Application::handleMessage()
```

当然，在实际应用中，必须有其他类将事件_分派_到正确的对象，即在正确的对象上调用 handleMessage()。由于此任务因框架或平台而异，以下示例显示了处理左鼠标按钮按下事件的伪代码，以代替特定于平台的 C++ 代码：

```
MouseLocation location { getMouseLocation(); };
Shape* clickedShape { findShapeAtLocation(location) };
if (clickedShape) {
  clickedShape->handleMessage( Event::LeftMouseButtonDown );
} else {
  window.handleMessage( Event::LeftMouseButtonDown );
}
```

链式方法很灵活，并且为面向对象层次结构提供了吸引人的结构。缺点是它要求程序员非常谨慎。如果一个类忘记将事件链给链中的下一个处理程序，事件将实际上丢失。更糟的是，如果你将事件链给了错误的类，可能会陷入无限循环！

## 单例模式

单例是最简单的设计模式之一。在英语中，单词 _单例_ 意为“独一无二”或“个体”。在编程中，它具有类似的含义。单例模式是一种策略，用于强制在程序中使一个类恰好存在一个实例。将单例模式应用于类，可保证该类类型只会创建一个对象。单例模式还规定，该对象可以从程序中的任何位置全局访问。程序员通常将遵循单例模式的类称为 *单例类*。

如果你的程序依赖于这样一个假设：一个类恰好有一个实例，你可以使用单例模式来强制执行该约定。从技术上讲，在 C++ 中，你可以使用某个命名空间中的全局变量和自由函数，而不是类，来实现同样的效果，但其他语言（如 Java）没有全局变量的概念。

然而，单例模式有许多你需要了解的缺点。如果有多个单例，在程序启动时不一定总能保证它们按正确顺序初始化。在程序关闭时，调用者需要单例时也不一定能确保单例仍然存在。除此之外，单例类引入隐藏依赖、导致紧密耦合，并使单元测试变得复杂。例如，在单元测试中，你可能希望编写一个访问网络或数据库的单例的模拟版本（参见第 30 章，“熟练掌握测试”），但鉴于典型单例实现的特性，这很难实现。

更合适的设计模式是本章前面讨论过的策略设计模式。使用策略设计模式，你为提供的每个服务创建一个接口，并将组件需要的接口注入到组件中。策略模式使引入不同的实现变得容易，这有助于单元测试的模拟（存根版本）。尽管如此，这里仍然讨论单例模式，因为你会遇到它，尤其是在旧版代码库中。

> **警告** 由于存在诸多问题，请避免在新代码中使用单例模式。优先使用其他模式，例如策略设计模式。

## 示例：日志机制

许多应用程序都有日志记录器的概念——一个负责将状态信息、调试数据和错误写入中心位置的类。日志类可能具有以下特征：

- 随时可用。
- 易于使用。
- 只有一个实例。

可以使用单例模式来满足这些要求。但是，同样地，在新代码中我建议避免引入新的单例。

## 单例的实现

在 C++ 中实现单例行为有两种方法。第一种方法是使用仅包含静态成员函数的类。这样的类无需实例化，并且可以从任何位置访问。这种技术的问题是它缺乏构造和销毁的内置机制。而且，从技术上讲，使用全静态成员函数的类并不真正遵循单例设计模式，而是遵循 *单状态* 设计模式；也就是说，这样的类可以有多个

