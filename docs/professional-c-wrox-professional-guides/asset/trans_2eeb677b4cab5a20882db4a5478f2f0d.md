

如果不知道如何处理它，它会将其传递给其超类，超类获得下一次机会。在此示例中，消息的最终接收者如果无法处理事件，则会抛出异常。你也可以让你的 `handleMessage()` 方法返回一个表示成功或失败的布尔值。

请注意，虽然事件链通常与类层次结构相关联，但并非必须如此。在前面的示例中，`CSquare` 类同样可以轻松地将消息传递给完全不同的对象。链式方法很灵活，并且对面向对象层次结构具有非常吸引人的结构。缺点是它要求程序员保持勤勉。如果你忘记从子类链式调用到超类，事件将实际上会丢失。更糟的是，如果你链式调用到了错误的类，你可能会陷入无限循环！

## 使用责任链模式

为了让责任链响应事件，必须有另一个类将事件 *分发* 到正确的对象。由于此任务因框架或平台而异，以下示例显示了处理鼠标按下事件的伪代码，以代替特定于平台的 C++ 代码：

```
MouseLocation loc = getClickLocation();
Shape* clickedShape = findShapeAtLocation(loc);
if (clickedShape)
    clickedShape->handleMessage(kMessageMouseDown);
```

## 观察者模式

事件处理的另一种常见模型称为 *观察者*、*监听器消息* 或 *发布和订阅*。这是一种更具规定性的模型，通常比消息链更不容易出错。使用发布和订阅技术，单个对象会将其能够理解的事件 *注册* 到中央事件处理注册表中。当收到事件时，它会被传输到订阅对象列表。

## 示例：事件处理

与之前的责任链模式一样，观察者通常用于处理事件。两种模式的主要区别在于，责任链最适合于需要找到正确类来处理事件的逻辑层次结构。当事件可以由多个对象处理，或与层次结构无关时，观察者效果最好。

## 观察者的实现

首先，定义了一个 *监听器* 混入类。任何想要订阅一个或多个事件的对象都应继承自此混入类：

```cpp
class Listener
{
    public:
        virtual void handleMessage(int inMessage) = 0;
};
```

![](img/54b594caaf7430c479dc1b5dd490a4e6_1040_0.png)

接下来显示了一个简单事件注册表类的定义。它允许任何扩展混入类 Listener 的对象订阅一个或多个事件。它维护一个 Listener 及其对应事件的目录。它还包含一个方法，供程序在收到事件时调用，该方法将把事件分发给所有订阅的 Listener。

为了简化此示例，做了一些假设。这些假设不一定在所有上下文中都有效。为了将示例聚焦于演示观察者模式，事件注册表仅使用静态方法和静态映射，这意味着在程序运行期间只有一个映射。如果你需要多个独立的事件注册表，则需要调整 EventRegistry 类。不包括对注销监听器的支持。通常，监听器的析构函数可能希望注销该对象的所有订阅。给定的实现还允许对象注册自身两次，这取决于你的用例，可能是不可取的。你可能还需要以隐含顺序注册对象（例如，图形对象的 Z 轴）来处理事件；在以下示例中，没有隐含顺序，因此使用 std::map，它会对事件处理施加其自身顺序。请注意，该模型有许多变体，具体取决于设计需求。因此，你应该阅读此代码以了解其整体结构，而不应将其视为在所有情况下都普遍适用的精确模型。

```cpp
#include "Listener.h"
#include <vector>
#include <map>

class EventRegistry
{
public:
    static void registerListener(int inMessage, Listener* inListener);
    static void handleMessage(int inMessage);

protected:
    static std::map<int, std::vector<Listener*> > sListenerMap;
};
```

代码片段来自 Observer\EventRegistry.h

EventRegistry 类的实现如下。当注册新的 Listener 时，它会被添加到给定事件的监听器映射中存储的 Listener 向量中。当收到事件时，注册表只需检索该向量并将事件传递给每个 Listener：

```cpp
// Define the static map.
map<int, vector<Listener*> > EventRegistry::sListenerMap;

void EventRegistry::registerListener(int inMessage, Listener* inListener)
{
    // Chapter 12 explains std::map. Note that if you specify a key
    // using [] to access it, and there is not yet an entry in the map for
    // that key, a new entry is created.
    sListenerMap[inMessage].push_back(inListener);
}

void EventRegistry::handleMessage(int inMessage)
{
    // Check to see if the message has *any* listeners. This check is required
    // because otherwise, accessing sListenerMap[inMessage] would create
    // a new entry when it's not yet in the map. See Chapter 12.
    if (sListenerMap.find(inMessage) == sListenerMap.end())
        return;
    for (auto iter = sListenerMap[inMessage].begin();
         iter != sListenerMap[inMessage].end(); ++iter) {
        (*iter)->handleMessage(inMessage);
    }
}
```

代码片段来自 Observer\EventRegistry.cpp

## 使用观察者

以下是一个非常简单的单元测试，演示如何使用 *发布和订阅* 技术。类 TestListener 在其构造函数中订阅消息 0。在构造函数中订阅消息是 Listener 对象的常见模式。该类包含两个标志，用于跟踪是否成功接收了消息 0，以及是否接收了任何未知消息。如果接收了消息 0 且未接收任何未知消息，则测试通过。

```cpp
class TestListener : public Listener
{
    public:
        TestListener();
        void handleMessage(int inMessage);
        bool bMessage0Received;
        bool bUnknownMessageReceived;
};
```

代码片段来自 Observer\TestListener.h

```cpp
TestListener::TestListener() :
    bMessage0Received(false),
    bUnknownMessageReceived(false)
{
    // Subscribe to event 0.
    EventRegistry::registerListener(0, this);
}

void TestListener::handleMessage(int inMessage)
{
    switch (inMessage) {
    case 0:
        bMessage0Received = true;
        break;
    default:
        bUnknownMessageReceived = true;
        break;
    }
}
```

代码片段来自 Observer\TestListener.cpp

```cpp
int main()
{
    TestListener tl;
    EventRegistry::handleMessage(0);
    EventRegistry::handleMessage(1);
    EventRegistry::handleMessage(2);
    EventRegistry::handleMessage(3);
    if (!tl.bMessage0Received)
        cout << "TEST FAILED: Message 0 was not received" << endl;
    else if (tl.bUnknownMessageReceived)
        cout << "TEST FAILED: TestListener received unknown message" << endl;
    else
        cout << "TEST PASSED" << endl;
    return 0;
}
```

代码片段来自 Observer/TestObserver.cpp

当然，你程序中的实际实现将基于环境提供的服务和你的个人需求，与此处所示的实现有所不同。

## 总结

本章只是让你尝鲜，了解模式如何帮助你将面向对象概念组织成高级设计。Portland Pattern Repository Wiki（www.c2.com）上有目录并讨论的设计模式，数量似乎无穷无尽。很容易沉迷其中，花费所有时间试图找到适用于你任务的特定模式。我们建议你专注于几个感兴趣的模式，并将学习重点放在模式是如何开发的，而不仅仅是类似模式之间的微小差异。毕竟，改编一句老话：“教我一个设计模式，我可以编码一天。教我如何创建设计模式，我可以编码一辈子。”

设计模式是结束你《Professional C++ Programming》之旅的绝佳方式，因为它们是优秀 C++ 程序员如何成为出色 C++ 程序员的完美示例。通过思考你的设计、在面向对象编程中尝试不同方法，并有选择地将新技术添加到你的编码技能库中，你将能够将你的 C++ 技能提升到专业水平。

