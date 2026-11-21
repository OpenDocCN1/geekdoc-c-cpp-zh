

```
Console.ReadKey()
End Sub

Public Event OverDraft As EventHandler

Public Sub AccountOverdraft (ByVal sender As Object, ByVal e As EventArgs)
Console.WriteLine("Overdraft Occurred")
End Sub
End Module
```

清单 4-1 中有一个名为 OverDraft 的事件。OverDraft 事件是公共的，并使用 event 关键字声明。EventHandler 是一个委托，我们很快就会讨论它，但它基本上允许你定义事件可以调用的方法类型。它定义了任何希望监听事件触发的代码都必须遵守的通信协议。

查看 CurrentBalance 属性的 set 访问器，在判断 value 是否小于 0 的 if 语句内部。C# 示例中有另一个 if 语句来检查 OverDraft 事件是否等于 null。

在 C# 中，当事件等于 null 时，表示没有任何代码订阅以在事件触发时接收通知——本质上，没有其他代码在监听。但是，当 C# 事件不为 null 时，这表明某处的代码已将一个方法挂钩到事件，以便在事件触发时调用。该方法被认为正在监听该事件。因此，假设调用者已挂钩一个方法，则会触发 OverDraft 事件。这个 null 检查很重要。如果没有任何代码监听该事件（当事件为 null 时，我们的代码知道这种情况），并且我们通过调用 OverDraft(this, EventArgs.Empty) 引发或触发事件，那么每当向 CurrentBalance 属性设置值时，都会在运行时发生错误（null reference 异常）。传递给 C# 事件的参数意味着，当前对象（即 Program 类实例）this 和一个空的 EventArgs 将作为事件消息传递给任何挂钩到该事件的其他方法。值得注意的是，许多方法可以挂钩到你的事件（或者一个也没有），并且每个方法都会在事件触发时依次收到通知。你应该开始看到，事件实际上是程序内部一种近乎自发的通信形式。

在 VB 中，你不需要检查 Nothing（相当于 C# 中的 null）。

前面的讨论介绍了一个挂钩到事件并在事件触发时执行（接收消息）的方法。下一节将解释如何使用委托来指定这个方法是什么。

## 委托

委托允许你将方法作为接收器挂钩到事件。委托指定了作为监听器或处理程序挂钩到事件的方法允许的签名、参数数量及其类型。OverDraft 事件的 EventHandler 委托类型指定了方法的签名应如下：

```
C#:

public event EventHandler OverDraft;
```

```
VB:

Public Event OverDraft As EventHandler
```

这个 EventHandler 是 .NET Framework 类库中的一个类，按定义，它指定任何挂钩到 OverDraft 事件的方法都必须定义两个参数：一个任意类型的 object 和一个 EventArgs 类。EventHandler 还指定该方法不显式返回值。下面的方法 account_OverDraft（VB 中为 AccountOverdraft）与预定义的 EventHandler 签名匹配：

```
C#:

static void account_OverDraft(object sender, EventArgs e)
{
    Console.WriteLine("Overdraft Occurred");
}
```

```
VB:

Public Sub AccountOverdraft(ByVal sender As Object, ByVal e As EventArgs)
    Console.WriteLine("Overdraft Occurred")
End Sub
```

请注意，C# 中的 account_OverDraft（VB 中为 AccountOverdraft）不返回值，并且有两个参数，类型分别为 object 和 EventArgs。account_OverDraft（VB 中为 AccountOverdraft）方法在清单 4-1 的 Main 方法中挂钩到 OverDraft 事件，为方便起见，再次列出如下：

```
C#:

account.OverDraft += new EventHandler(account_OverDraft);
account.CurrentBalance = -1;
```

```
VB:

AddHandler OverDraft, AddressOf AccountOverdraft
CurrentBalance = -1
```

在 C# 示例中，+= 语法用于将委托分配给事件（使用一点程序员俚语，这种语法通常被称为“连接事件”）。VB 示例使用 AddHandler 和 AddressOf 将 AccountOverDraft 方法分配给 OverDraft 事件。在 C# 示例中，委托是 EventHandler 的新实例，事件是 OverDraft。如果你记得，OverDraft 的委托类型是 EventHandler，它定义了精确的消息协议。

拼图的下一部分是事件发生时要通知的方法。此方法被传递给新的 EventHandler 委托实例。你之前看到过，account_OverDraft（VB 中为 AccountOverDraft）方法具有 EventHandler 类指定的签名，这使得我们的方法可以作为新的 EventHandler 参数来指定。通过那一行代码（即包含 += 语句的那行），account_OverDraft（VB 中为 AccountOverDraft）现在已挂钩到 OverDraft 事件。这意味着，当通过 CurrentBalance 的 set 访问器将 CurrentBalance 的值设置为小于零时，OverDraft 事件会被触发，因为会调用 OverDraft(this, EventArgs.Empty)，然后调用 account_OverDraft（VB 中为 AccountOverDraft）方法（我们连接到事件的方法），进而执行其代码。

关于事件的另一点说明：你会在图形用户界面（GUI）代码中广泛看到它们的使用。考虑具有可重用组件（如按钮和列表框）的 GUI 代码。每当用户单击按钮或在列表框中选择某个项目时，你都希望代码执行并做一些事情，例如将用户的数据保存到某个位置。你通过事件来实现这一点：按钮的 Click 事件和列表框的 SelectedItemChanged 事件。这是编程 GUI 的标准方式；你有一个事件，并定义一个方法挂钩到该事件，以便你的运行程序可以对用户的操作做出响应并执行一些工作。

## 事件、委托和处理程序代码补全

虽然并没有专门用于创建事件或委托的代码片段，但在 C# 中，IntelliSense 代码补全支持将委托挂钩到事件，同时也会生成处理程序方法。该过程分两步：创建委托和处理程序。要开始，请键入事件所在实例的引用、事件名称和 +=。一旦键入 = 号，你就会看到类似图 4-1 中的提示。

![](img/57f8685d8b653269d84a489497e4dd61_118_0.png)

图 4-1 委托分配的代码补全

![](img/57f8685d8b653269d84a489497e4dd61_119_0.png)

图 4-2 处理程序方法创建的代码补全

如你所见，编辑器会弹出一个提示，指导你键入 TAB 以创建新的委托实例。键入 TAB 后，代码补全会弹出另一个提示用于创建处理程序方法，如图 4-2 所示。

在图 4-2 中，你可以看到代码补全正在为你建议一个方法名称。你可以选择按 TAB，或者更改方法名称后再按 TAB。无论哪种方式，你都有一种通过事件的委托类型快速将处理程序方法挂钩到事件的快捷方式。

正如委托为方法提供了一个接口，基本上是一个描述如何通信的协议一样，你也可以为类定义接口，以便以指定的方式与它们通信，这些接口直观地命名为……接口。

## 实现接口

另一种赋予你灵活性的语言特性是接口。如果你想要一组可以随时互换的类，但又需要为每个类编写相同的操作，那么接口会很有用。本质上，你只想编写一次使用类的代码，但仍然可以切换实际的类是什么。接口正是为此而生。接口创建了每个可互换类都必须遵守的协议。因此，如果接口规定所有实现该接口的类都具有方法 A 和属性 B，那么每个实现该接口的类都必须具有方法 A 和属性 B；编译器会像执行不可违反的协议一样强制执行这一点。接下来的几节将向你展示如何编写接口，然后构建几个实现该接口的类。最后，你将看到如何针对接口编写代码。

关于接口需要记住的一个重要事实是，它们除了成员定义之外没有任何代码。这种成员定义就是接口的协议。你必须编写一个包含接口成员的类，并且必须编写提供接口成员实现的代码。一个常见的混淆点是，接口没有任何可执行代码，但实现接口的类有。

接下来的几节将向你展示如何创建接口，如何创建一个包含代码（由你编写）以实现接口协议的类，以及如何编写针对实现（保证协议的）接口的类的代码。

