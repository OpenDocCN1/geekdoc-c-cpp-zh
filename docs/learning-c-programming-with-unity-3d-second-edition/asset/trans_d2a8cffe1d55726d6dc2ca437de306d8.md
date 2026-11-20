

这是一个相当简单的类。一旦创建或实例化了新的 MessageEventArgs 类，我们应该在构造函数中分配字符串消息。这里需要注意的是，自定义事件参数允许将特定事件信息传递给任何正在监听该事件的人。

要使用新的 MessageEventArgs 对象分发事件，我们需要更改委托签名以发送 MessageEventArgs 类型。

```
class ProperEventArgDispatcher
{
    public delegate void ProperEventHandler(object sender, MessageEventArgs args);
    public event ProperEventHandler ProperEvent;
    public void CallProperEvent()
    {
        ProperEvent?.Invoke(this, new MessageEventArgs("Listen to me."));
    }
}
```

在 ProperEventArgListener 类中，由事件调用的 OnProperEvent 函数必须与 ProperEventHandler 的签名匹配。

```
class ProperEventArgListener
{
    private string Name;
    public ProperEventArgListener(string name)
    {
        Name = name;
    }
    public void OnProperEvent(object sender, MessageEventArgs args)
    {
        Debug.Log(Name + "'s event from " + sender + " said: " + args.Message);
    }
}
```

现在，dispatcher 的 MyEvent 调用 EventListeners 的 CallMeMaybe 函数，而 ProperEvent 调用 CallMePlease 函数。最后，在 EventDispatcher 中，我们需要将 ProperEvent 添加到进行调用的 if 语句中。

```
ProperEventArgDispatcher dispatcher = new ProperEventArgDispatcher();
ProperEventArgListener listener = new ProperEventArgListener("Frasier");
dispatcher.ProperEvent += listener.OnProperEvent;
dispatcher.CallProperEvent();
// Frasier's event from Events+ProperEventArgDispatcher said: Listen to me.
```

MessageEventArgs() 对象是一个类，因此在使用前需要用 new 进行实例化。在 ProperEvent 参数列表中，我们使用 this 作为发送者，并将 new MessageEventArgs() 作为第二个参数。这两个值会被传递给监听器。

这里有一些我们可以使用的有趣概念。最理想的情况是拥有一个干净的事件驱动游戏。与其等待条件满足后执行某种任务，不如在事件发生前什么都不做。这种方法确保我们避免过多脚本同时更新。在 PC 上这可能不是问题；但是，一旦你想将游戏移植到移动设备上，处理器上限会低得多。

## 7.15.4 泛型 EventArgs

我们可以让多个事件派生自单个委托类型。要做到这一点，我们需要使用泛型类型来声明委托。

```
public delegate void EventHandler<TEventArgs>(object sender, TEventArgs args);
public event EventHandler<MessageEventArgs> MessageEvent;
public event EventHandler<NumberEventArgs> NumberEvent;
```

一旦在描述中使用 <TEventArgs> 创建了 EventHandler 委托，我们就使用泛型类型代替强类型作为参数列表。这意味着 MessageEvent 和 NumberEvent 都可以派生自委托 EventHandler。每个都将 TEventArgs 替换为其自身特定的 EventArg 类型。但为什么止步于此？

```
public event EventHandler<GenericEventArgs<string>> StringEvent;
public event EventHandler<GenericEventArgs<int>> IntEvent;

public class GenericEventArgs<T> : EventArgs
{
    public T Value;
    public GenericEventArgs(T arg)
    {
        Value = arg;
    }
}
```

在 GenericEventArgs 中使用泛型值允许我们使用 GenericEventArg 与委托 EventHandler 进行交互。创建事件时需要指定类型。创建参数时也必须包含匹配的类型。

```
public void CallGenericString()
{
    StringEvent?.Invoke(this, new GenericEventArgs<string>("Generic generic arg!"));
}

public void CallGenericInt()
{
    IntEvent?.Invoke(this, new GenericEventArgs<int>(42));
}
```

同样，泛型类型的监听器也必须包含具有匹配签名的事件监听器。

```
public void OnGenericMessage(object sender, MessageEventArgs message)
{
    Debug.Log(Name + " got message " + message.Message + " from " + sender);
}

public void OnGenericNumber(object sender, GenericEventDispatcher.NumberEventArgs number)
{
    Debug.Log(Name + " got number " + number.Number + " from " + sender);
}

public void OnGenericEvent(object sender, GenericEventDispatcher.GenericEventArgs<string> args)
{
    Debug.Log(Name + " got value " + args.Value + " from " + sender);
}

public void OnGenericEvent(object sender, GenericEventDispatcher.GenericEventArgs<int> args)
{
    Debug.Log(Name + " got value " + args.Value + " from " + sender);
}
```

使用事件时，仅通过少量类型定义就能获得相当大的灵活性。

```
GenericEventDispatcher dispatcher = new GenericEventDispatcher();
GenericListener sigmund = new GenericListener("Sigmund");
dispatcher.MessageEvent += sigmund.OnGenericMessage;
dispatcher.NumberEvent += sigmund.OnGenericNumber;
dispatcher.IntEvent += sigmund.OnGenericEvent;
dispatcher.StringEvent += sigmund.OnGenericEvent;

dispatcher.CallMessageEvent();
// Sigmund got message Generic Message from Events+GenericEventDispatcher

dispatcher.CallNumberEvent();
// Sigmund got number 3 from Events+GenericEventDispatcher

dispatcher.CallGenericInt();
// Sigmund got value 42 from Events+GenericEventDispatcher

dispatcher.CallGenericString();
// Sigmund got value Generic generic arg! from Events+GenericEventDispatcher
```

sigmund.OnGenericEvent 被分配给 IntEvent 和 StringEvent。为每个提供了适当的重载函数。GenericEventArgs<int> 和 GenericEventArgs<string> 允许分配找到在调用不同事件时调用哪个函数。

## 7.15.5 我们学到了什么

以直观的方式使用事件很重要。基于灵活的委托声明创建事件时，泛型增加了灵活性。使用事件而非委托的两个主要原因是：首先，事件增加了一层保护；其次，允许从单个委托类型派生出多个子类。

## 7.16 扩展函数

编写新类时，经典程序员的思维方式是编写一个单体类，在单个复杂算法中处理许多不同的任务。作为程序员，你可能会用单个复杂解决方案来应对许多不同的问题。更好的、更符合 Unity 风格的方法恰恰相反。

当我们考虑为复杂问题构建解决方案时，有时从通用解决方案开始更容易。例如，如果我们想要构建一个管理一群僵尸和人类互相追逐和吃掉对方的复杂行为，第一个想法可能是编写一个人群管理器类，跟踪每个僵尸和人类，然后根据一组参数移动每个个体。

这种方法可能会导致单一解决方案，因为我们了解场景中每个人的一切。编写这可能是一项艰巨的任务，但做对将是一项相当了不起的成就；不幸的是，有一些缺点。首先，现在你有一个需要调试的单一复杂算法，如果出现小问题。

接下来你会遇到不灵活的问题。为了获得不同的行为而重写任何东西，都会变成增加额外复杂性层。在已经复杂的类中增加额外层很容易引入更多错误，并使修复这些错误变得越来越困难。

单体方法最糟糕的部分在于，当其他人需要打开你的类并解释发生了什么时。你的代码越复杂，就越难解释。更糟糕的是，你的算法越长，就需要越多的解释。通常，没有人喜欢阅读每一个小注释，即使你在代码中写了详细的注释。

## 7.16.1 扩展

当使用 GameObject 等内置 Unity 3D 类型时，我们无法扩展这些类。如果尝试使用以下代码，我们会得到一个有趣的错误：

```
public class MyGameObject : GameObject
{
}
```

这会产生以下输出：'MyGameObject': 不能从密封类型 'GameObject' 派生。密封类意味着它是最终的，不允许任何人扩展或对 GameObject 类进行进一步修改。然而，这并不意味着我们不能给 GameObject 添加新函数。例如，如果我们想要 gameObject.NewTrick()，我们可以通过扩展方法来实现。

## 7.16.2 基本示例

让我们从 ExtensionFunctions_Scene 开始，打开同名类对象上的 ExtensionFunctions.cs 脚本。

在顶部添加 using Tricks;，以使 ExtensionFunctions : MonoBehaviour 类能够使用此类底部的命名空间内容。在更常规的情况下，你应该将命名空间放入另一个文件，但为了清晰起见，我们将在这一文件中将这两个对象合并在一起。

在命名空间中，我们需要添加一个新类，在其中使用我们的 GameObject 类。

```
namespace Tricks
{
    using UnityEngine;
    public static class GameObjectExtensions
    {
        public static void NewTrick(this GameObject gameObject)
        {
            /**
             *
             * reference this gameObject
             *
             */
            Debug.Log(gameObject.name + " has a new trick!");
        }
    }
}
```

这里我们使用静态类 GameObjectExtensions，但这可以是任何名称。只要名称能描述它将要做什么即可。命名空间 Tricks 表示一组新的函数或对象。.NET 库已经包含许多命名空间：System、System.Collections 和 Unity 3D 的 UnityEngine 命名空间。在静态 GameObjectExtensions 类中，我们添加一个新的静态函数，该函数将扩展密封的 GameObject 类。

