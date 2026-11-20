

```
//Use this for initialization
void Start ()
{
    MyDelegate del = new MyDelegate(FirstDelegate);
    int add = del(7, 3);
    Debug.Log(add);
    del = SecondDelegate;
    int sub = del(103, 3);
    Debug.Log(sub);
}
```

我们为委托 MyDelegate() 分配了一个返回值和两个参数。为了使用此签名，我们编写了两个使用相同签名的不同函数：第一个函数返回 a + b，第二个函数返回 a - b，正如你所料。

当 del 被指派为函数的委托时，它应当被视作一个函数。巧妙之处在于，现在我们被允许更改 del 委托的函数。委托有一个更重要的底层用途，但首先理解委托的基本设置和用法很重要。

使用委托首先涉及匹配所有签名以确保类型安全。完成此操作后，你可以在某些严格规则下做一些更改，但有一定的灵活性。我们将在后续章节中回到此话题。在到达那里之前，我们有大量内容可供使用。

到目前为止，我们使用 del = SecondDelegate 来分配在 Start() 函数内创建的委托。有一种更有趣的方法来分配和使用委托函数。

### 7.8.3 堆叠委托

首次声明委托时，在类作用域中添加一个变量来存储它很有用。这允许场景中的其他对象访问该委托。

```
delegate void MyDelegate(int a);
public MyDelegate del;
void FirstDelegate(int a)
{
    Debug.Log("first delegate: " + a);
}
void Start ()
{
    if (del == null)
    {
        del += FirstDelegate;
        del(3); //prints "first delegate: 3"
    }
}
```

一旦在 Start() 函数中，我们可以检查留给委托函数的变量是否为 null。如果是，则可以使用 += 符号将函数分配给 del。当 del 被另一个类调用时，FirstDelegate 函数将被执行。随着我们编写更多符合委托签名的函数，我们可以链式添加更多函数供 del 在被调用时执行。

```
delegate void MyDelegate(int a);
public MyDelegate del;
void FirstDelegate(int a)
{
    Debug.Log("first delegate: " + a);
}
void SecondDelegate(int a)
{
    Debug.Log("second delegate: " + a);
}
void Start ()
{
    if (del == null)
    {
        del += FirstDelegate;
        del += SecondDelegate;
        del(3); //prints "first delegate: 3"
        //and "second delegate: 3"
    }
}
```

此代码将更多函数堆叠到我们的委托上。运行此代码时，Unity 3D 的 Console 面板中将同时打印出 "first delegate: 3" 和 "second delegate: 3"。这个功能听起来很酷，但它在什么时候使用？更重要的是，这个功能如何使 C# 更加有用？

一旦进入事件和事件管理，我们将更清楚地了解委托函数的真正用途，但在了解事件之前，理解如何创建和分配委托很重要。事件基本上是在触发特定内容时调用其他函数的函数。通常，碰撞事件和输入事件需要触发用户定义的事件。

委托变得重要的地方就在于此。最初由 Unity 3D 程序员编写的事件没有特定任务，因为他们不知道当按下键或游戏对象上发生碰撞时你心中想的是什么。他们将事件上该做什么的定义留给你在自己的函数中定义。要使用事件，我们需要将事件的签名与我们自己的函数匹配。然后，我们将编写的函数分配给 Unity 3D 程序员编写的事件。

### 7.8.4 使用委托

委托基本上是一种类型，就像任何其他 int 或 float 一样。这也意味着我们可以像传递变量一样将它们传递给函数。这可能有些令人惊讶；C# 允许多种非常令人惊讶的行为。在函数中，你可以使用像 int AddNumbers(int a, int b) 这样简单的东西，但我们也可以做更复杂的事情，如下所示：

```
using UnityEngine;
using System.Collections;

public class Delegates : MonoBehaviour
{
    delegate int MyDelegate();
    //Use this for initialization
    void Start ()
    {
        UseDelegate(GetThree);
    }

    int GetThree()
    {
        return 3;
    }

    void UseDelegate(MyDelegate mDelegate)
    {
        int gotNumber = mDelegate();
        Debug.Log(gotNumber);
    }
}
```

上述代码声明了一个名为 MyDelegate() 的委托，然后它成为一种类型。它转换成的类型在声明时指明；其签名决定了如何使用它。MyDelegate() 必须返回一个类型且没有参数。这与函数 GetThree() 匹配，该函数返回一个 int（在此情况下为 3）且不接受参数。当我们在 Start() 函数中使用名为 UseDelegate() 的函数时，可以在 UseDelegate() 的参数列表中使用标识符 GetThree。

上述示例是人为构造的；委托的实际使用几乎从不如此简单。委托的基本思想允许你在函数之间进行选择，以将函数作为参数分配给另一个函数。这也意味着你可以像几乎任何其他数据类型一样将函数分配给变量。委托不需要在使用前声明其函数。

```
delegate void Del();
//Use this for initialization
void Start ()
{
    Del d = delegate()
    {
        Debug.Log("delegate calling");
    };
    d();
}
```

只需有一个名为 Del() 的函数，并使用 delegate void Del(); 将其声明为委托，就足以拥有一个可用的签名。在上述 Start() 函数中，我们使用 Del d 创建该委托的新实例。然后，我们为其分配一个任务，当调用 d(); 时执行该任务。

上述代码的格式看起来有点奇怪，但我们是在一个函数内部声明一个函数。这也意味着我们可以在使用后重新分配该函数。

```
delegate void Del();
//Use this for initialization
void Start ()
{
    int a = 10;
    Del d = delegate()
    {
        Debug.Log("delegate calling");
    };
    d();
    d = delegate()
    {
        Debug.Log("a/2 = " + a/2);
    };
}
```

委托 d 在 Start() 函数的作用域内声明和编写。这意味着在 Start() 函数开头声明的 int a 对委托() 的内容可见。如果 int a = 10，我们可以在委托的代码块中使用变量 a。因此，a/2 在委托内部是可计算的。从上述代码中，我们在 Console 中同时得到 "delegate calling" 和 "a/2 = 5"。

```
delegate void Del();
//Use this for initialization
void Start ()
{
    int a = 10;
    Del d = delegate()
    {
        Debug.Log("delegate calling");
    };
    d();
    d = delegate()
    {
        Debug.Log("a/2 = " + a/2);
    };
    HandlesDel(d);
}
void HandlesDel(Del del)
{
    del();
}
```

更奇怪的是，既然 Del 是一种类型，它也可以作为参数在函数之间传递。与其在 Start() 函数末尾处理 d();，不如将 d 传递给一个将 Del 类型作为参数变量的函数。

函数 void HandlesDel(Del del) 可以接受 d 作为参数。这意味着函数是一种类型。作为一种类型，它可以作为数据在函数之间传递。这种行为也会影响函数内部的数据。因此，数据也是一种能够执行工作、包含逻辑并能够执行任务的东西。

### 7.8.5 我们学到了什么

在 Unity 3D 中，委托通常用于更新场景中已创建对象的状态。这最好通过事件来完成。我们将在几个章节中了解更多相关内容。现在，我让你先玩玩一些委托；使用事件将占用一个章节，所以我们将其留到以后。

在函数和类之间传输数据是一回事。在函数之间发送函数是另一回事。

```
delegate int iDel();
```

此语句声明了一个返回值为 int 的委托。这意味着在分配委托代码时，你需要有一个返回值。

```
iDel id = delegate()
{
    return 12;
};
```

这不以同样的方式工作，因为主体仅作为值存储在 id 中。要使用 id()，你可以像以前一样，只需使用 id(); 来执行委托。同样，一个函数可以接受 iDel 作为一种类型。

```
void AddDel(iDel id)
{
    Debug.Log("adding iDels together: " + id() * 2);
}
```

上述代码仅在 Console 中打印 adding iDels together: 24。一旦你接受函数实际上就像任何其他数字或字母一样是数据类型，这就非常有趣了。这种考虑有深远的影响。这种灵活性也有许多用途。

## 7.9 接口

接口是一个承诺，即你的新类将实现来自其基类的函数。接口的实现可以针对任何方法、事件或委托。任何带有标识符和参数列表的签名的内容都可以转换为基类的接口。

