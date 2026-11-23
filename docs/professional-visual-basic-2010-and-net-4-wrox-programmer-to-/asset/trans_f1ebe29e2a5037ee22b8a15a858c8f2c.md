

## 声明和引发自定义事件

事实上，RaiseEvent 语句会将事件传递给所有使用 WithEvents 关键字并为该事件带有 Handles 子句声明对象的代码，以及任何使用过 AddHandler 方法的代码。AddHandler 方法将在稍后讨论。

如果有多个方法将接收该事件，则事件会逐个传递给每个接收者。默认情况下，传递顺序未定义——这意味着你无法预测接收者接收事件的顺序——但事件会传递给所有处理程序。请注意，这是一个串行、同步过程。事件一次传递给一个处理程序，并且在当前处理程序完成之前，不会传递给下一个处理程序。一旦你调用 RaiseEvent 方法，事件就会一个接一个地传递给所有侦听器，直到完成；你无法在中间介入并停止该过程。

如前所述，默认情况下你无法控制事件的引发方式。你可以通过为事件本身使用更显式的声明形式来克服这一限制。与使用简单的 Event 关键字不同，你可以声明自定义事件。这适用于更高级的场景，因为它要求你为事件本身提供实现。

委托的概念将在本章后面详细介绍，但为了声明自定义事件，此处有必要简要了解一下。委托是方法签名的定义。当你声明事件时，Visual Basic 会根据事件的签名在幕后为事件定义一个委托。例如，Walked 事件的委托如下：

```vb
Public Delegate Sub WalkedEventHandler(ByVal distance As Integer)
```

请注意，此代码声明了一个接受 Integer 且没有返回值的“方法”。这正是你为事件定义的内容。通常，你不需要编写这段代码，因为 Visual Basic 会自动完成；但是，如果你想声明自定义事件，则需要手动声明事件委托。

你还需要在类中声明一个变量，用于跟踪任何正在侦听或处理该事件的代码。事实证明，你可以为此目的利用委托的预构建功能。通过声明 WalkedEventHandler 委托，你已定义了一种自动跟踪事件处理程序的数据类型，因此可以这样声明该变量：

```vb
Private mWalkedHandlers As WalkedEventHandler
```

你可以使用前面的变量在自定义事件声明中存储和引发事件：

```vb
Public Custom Event Walked As WalkedEventHandler
    AddHandler(ByVal value As WalkedEventHandler)
        mWalkedHandlers = _
            CType([Delegate].Combine(mWalkedHandlers, value), WalkedEventHandler)
    End AddHandler

    RemoveHandler(ByVal value As WalkedEventHandler)
        mWalkedHandlers = _
            CType([Delegate].Remove(mWalkedHandlers, value), WalkedEventHandler)
    End RemoveHandler

    RaiseEvent(ByVal distance As Integer)
        If mWalkedHandlers IsNot Nothing Then
            mWalkedHandlers.Invoke(distance)
        End If
    End RaiseEvent
End Event
```

在此示例中，你使用了 Custom Event 关键字短语，而不仅仅是 Event 来声明事件。Custom Event 声明是一个块结构，包含三个子块：AddHandler、RemoveHandler 和 RaiseEvent。

## 使用 WithEvents 接收事件

每当有新处理程序想要接收该事件时，就会调用 AddHandler 块。传递给此块的参数是将处理该事件的方法的引用。由你决定如何存储对该方法的引用，你可以随意选择。在此实现中，你将其存储在委托变量中，就像 Visual Basic 提供的默认实现一样。

每当有处理程序想要停止接收你的事件时，就会调用 RemoveHandler 块。传递给此块的参数是正在处理该事件的方法的引用。由你决定如何删除对该方法的引用，你可以随意选择。在此实现中，你通过让委托变量删除该元素来复制默认行为。

最后，每当引发事件时，就会调用 RaiseEvent 块。通常，当类中的代码使用 RaiseEvent 语句时会调用它。传递给此块的参数必须与委托为事件声明的参数匹配。由你决定遍历处理该事件的方法列表并调用每个方法。在所示示例中，你允许委托变量为你执行此操作，这与使用普通事件时获得的默认行为相同。

此语法的价值在于，你可以选择将处理程序方法列表存储在不同类型的数据结构中，例如 Hashtable 或集合。然后，你可以异步调用它们，或根据应用程序要求的其他行为按特定顺序调用它们。

现在你已在 Person 类中实现了事件，可以编写客户端代码来使用 WithEvents 关键字声明对象。例如，在项目的 Form1 代码模块中，你可以编写以下代码：

```vb
Public Class Form1
    Private WithEvents mPerson As Person
```

通过使用 WithEvents 声明变量，你表示希望接收此对象引发的任何事件。你也可以选择不使用 WithEvents 关键字来声明变量，但在这种情况下，你将无法像这里描述的那样从对象接收事件。相反，你将使用 AddHandler 方法，该方法将在 WithEvents 之后讨论。

然后，在创建窗体时，可以通过添加以下代码来创建对象的实例：

```vb
Private Sub Form_Load(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles MyBase.Load

    mPerson = New Person()

End Sub
```

来自 Form1 的代码片段

此时，你已使用 WithEvents 声明了对象变量并创建了 Person 类的实例，因此你实际上有了一个可用的对象。现在可以通过向窗体添加以下代码来编写处理对象 Walked 事件的方法。你可以随意命名此方法；重要的是 Handles 子句，因为它将对象的事件直接链接到此方法，因此在引发事件时会调用它：

```vb
Private Sub OnWalk(ByVal distance As Integer) Handles mPerson.Walked
    MsgBox("Person walked " & distance)
End Sub
```

你正在使用 Handles 关键字来指示此方法应处理哪个事件。你还在接收一个 Integer 参数。如果方法的参数列表与事件的参数列表不匹配，则会收到指示不匹配的编译器错误。

最后，你需要在 Person 对象上调用 Walk 方法。向窗体添加一个按钮，并为其 Click 事件编写以下代码：

```vb
Private Sub Button1_Click(ByVal sender As System.Object, _
    ByVal e As System.EventArgs) Handles button1.Click
    mPerson.Walk(42)
End Sub
```

单击按钮时，你只需调用 Walk 方法并传递一个 Integer 值。这会导致类中的代码运行，包括 RaiseEvent 语句。结果是事件会回传到窗体，因为你使用 WithEvents 关键字声明了 mPerson 变量。OnWalk 方法将运行以处理该事件，因为它具有将其链接到该事件的 Handles 子句。

图 2-15 说明了控制流，展示了按钮的 Click 事件中的代码如何调用 Walk 方法，导致其添加总行走距离并引发其事件。RaiseEvent 会导致窗体的 OnWalk 方法被调用；完成后，控制权返回到对象中的 Walk 方法。因为你在 Walk 方法中调用 RaiseEvent 之后没有代码，所以控制权返回到窗体中的 Click 事件，然后你就完成了。

![](img/855329d412afe94041d9d66af91073f1_160_0.png)

> 许多人假设事件使用多个线程来完成工作。事实并非如此。该过程中只涉及一个线程。引发事件就像进行方法调用一样，因为现有线程用于运行事件处理程序中的代码。因此，应用程序的处理将挂起，直到事件处理完成。

## 使用 AddHandler 接收事件

现在你已经了解了如何使用 WithEvents 和 Handles 关键字来接收和处理事件，请考虑一种替代方法。你可以使用 AddHandler 方法通过代码动态添加事件处理程序，并使用 RemoveHandler 动态删除它们。

WithEvents 和 Handles 子句要求你在构建代码时声明对象变量和事件处理程序，从而有效地创建直接编译到代码中的链接。相反，AddHandler 在运行时创建此链接，这可以为你提供更多灵活性。但是，在深入探讨之前，让我们先看看 AddHandler 的工作原理。

在 Form1 中，你可以更改代码与 Person 对象的交互方式，首先是删除 WithEvents 关键字：

```vb
Private mPerson As Person
```

然后还要删除 Handles 子句：

```vb
Private Sub OnWalk(ByVal distance As Integer)
    MsgBox("Person walked " & distance)
End Sub
```

