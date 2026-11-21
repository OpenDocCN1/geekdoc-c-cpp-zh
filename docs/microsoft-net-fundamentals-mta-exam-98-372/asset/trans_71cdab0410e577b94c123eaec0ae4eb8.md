

**认证就绪**
### .NET Framework 中的事件处理是如何工作的？1.2

事件使对象在发生感兴趣的事情时能够通知其他对象或类。事件驱动编程是创建基于用户界面的应用程序（例如 Windows 和 Web 应用程序）的流行方式，你可以编写方法来响应按钮和列表控件等控件引发的事件。

## 创建委托

委托是一种特殊类型，可以保存对方法的引用。委托通常用于提供事件处理功能。

委托是引用类型，但与其他引用类型不同，它保存的是对方法的引用，而不是对象。使用 delegate 关键字创建委托，后跟返回类型、新委托的名称以及委托可以引用的方法的签名，如下所示：

```
public delegate void MyDelegate (string param1, string param2);
```

此声明定义了一个名为 MyDelegate 的委托，它可以保存对任何不返回值且接受两个字符串参数的方法的引用，例如以下方法：

```
void Method1 (string param1, string param2)
{
    return;
}
```

委托类型可用于声明变量，该变量可以引用与委托具有相同签名的方法。例如，你可以说：

```
MyDelegate handler;
handler += Method1;
```

此时，handler 变量是一个带有对 Method1 引用的委托。请注意，语法使用加法赋值运算。这意味着你可以将多个方法（兼容签名）与委托对象关联，创建一个或多个方法的调用列表。

你可以通过使用 handler 委托间接调用此示例中的 Method1：

```
handler("string1", "string2");
```

当以这种方式调用委托时，它将调用其调用列表中的所有方法。在此特定示例中，handler 对象仅引用一个方法（Method1），因此，Method1 将以两个字符串对象作为参数被调用。

在许多其他应用中，委托构成了事件声明的基础，将在下一节中讨论。

## 定义事件

事件是对象在发生感兴趣的事情时通知其他类或对象的一种方式。发送通知的对象称为事件的发布者。接收通知的对象或类称为事件的订阅者。

在图形用户界面（GUI）的上下文中，事件易于理解。当用户单击按钮时，按钮控件上会发生 Click 事件。当用户将鼠标移动到图像控件上方时，会发生 MouseMove 事件。当用户按下鼠标按钮时，会发生 MouseDown 事件。这些只是事件的一些示例。.NET Framework 类库中的大多数类都定义了自己的事件。可以通过查看给定类的文档来找到该类定义的事件。多个用户界面元素可以订阅此事件并相应地更改其可视状态（例如，某些控件会被启用或禁用）。在这种事件通信中，事件发布者不需要知道哪些对象订阅了它们引发的事件。

事件不仅限于 GUI 编程。事实上，事件在 .NET Framework 类库中扮演着重要角色，作为对象发布其状态任何变化的方式，例如电子邮件消息的到达、文件的修改、时间的变化、进程的完成等等。你将在几乎所有程序中使用事件。

一个事件可以有多个订阅者，每个订阅者可以对事件做出不同的响应。当事件发生时，事件的发布者不一定知道哪个方法将处理该事件。.NET Framework 提供了一种通过特殊委托类型连接事件发布者和订阅者的机制。

事件基于委托。与事件对应的委托可以指定可以接收事件通知的方法的签名。

定义事件时，通常需要两个信息：

- 包含事件数据的类。此类通常派生自 EventArgs 类。
- 将事件与其处理程序方法连接起来的委托。

定义事件时，可以使用自定义委托。但在大多数情况下，如果你的事件不包含特定于事件的数据，则使用预定义的委托 (EventHandler) 就足够了。EventHandler 委托定义如下：

```
public delegate void EventHandler(object sender, EventArgs e);
```

在这里，sender 参数是引发事件的对象的引用，e 参数是包含无事件数据的事件数据对象的引用。

EventArgs 类用于在引发事件时不向事件处理程序传递任何事件相关信息的事件。如果事件处理程序需要事件相关信息，则应用程序必须从 EventArgs 类派生一个类来保存事件相关数据。

## 发布和订阅事件

准备就绪。在开始这些步骤之前，请务必启动 Microsoft Visual Studio 并打开一个名为 Lesson01 的新控制台应用程序项目。然后执行以下步骤：

- 1. 基于控制台应用程序模板创建新项目。将项目命名为 EventPubSub。
- 2. 向项目添加新类文件 (Rectangle.cs)。按如下方式修改 Rectangle 类的代码：

```
class Rectangle
{
    // Declare an event named Changed of
    // delegate type EventHandler
    public event EventHandler Changed;
    private double length;
    public double Length
    {
        get
        {
            return length;
        }
        set
        {
            Length = value;
            // Publish the Changed event
            Changed(this, EventArgs.Empty);
        }
    }
}
```

EventArgs.Empty 字段表示没有事件数据的事件。此字段相当于拥有 EventArgs 类的只读实例。

- 3. 按如下方式修改 Program 类的代码：

```
class Program
{
    static void Main(string[] args)
    {
        Rectangle rect = new Rectangle();
        // Subscribe to the Changed event
        rect.Changed += new EventHandler(Rectangle_Changed);
        rect.Length = 10;
    }

    static void Rectangle_Changed(object sender, EventArgs e)
    {
        Rectangle rect = (Rectangle)sender;
        Console.WriteLine(
            "Value Changed: Length = {0}",
            rect.Length);
    }
}
```

- 4. 单击“调试” > “启动但不调试”。将显示一个控制台窗口，指示 Length 属性的值已更改。

在这里，Rectangle 类定义了一个 Changed 事件，当 Rectangle 对象的 Length 属性更改时会调用该事件。Changed 事件的委托为 EventHandler 类型。在 Rectangle 类中，当调用 Length 属性的 set 访问器时，会调用 Changed 事件。

你在 Main 方法中通过将 Rectangle_Changed 方法作为事件的事件处理程序附加来订阅 Changed 事件，使用以下代码：

```
rect.Changed += new EventHandler(Rectangle_Changed);
```

Rectangle_Changed 方法的签名符合 EventHandler 委托的要求。一旦在 Main 方法中设置 Length 属性的值，就会调用 Rectangle_Changed 方法。

上述代码使用 += 运算符而不是简单的赋值运算符 (=) 来附加事件处理程序。通过使用 += 运算符，你可以确保此事件处理程序将被添加到已附加到事件的事件处理程序列表中。这种技术允许你拥有多个可能响应事件的事件处理程序。例如，当按下按钮时，一个事件处理程序可能打印文档，而另一个事件处理程序可能结束电子邮件。有时，事件处理程序可能定义为基类的一部分，因此即使你在自己的代码中看不到它们，对象上也可能附加了事件处理程序。如果使用赋值运算符 (=) 分配新的事件处理程序，它将覆盖附加到事件的任何现有事件处理程序；新附加的事件处理程序将是事件调用时唯一会触发的处理程序。在大多数情况下，你应避免使用赋值运算符分配新的事件处理程序，因为你可能会意外删除现有事件处理程序（例如基类中的事件处理程序）。

## 了解 .NET Framework 中的结构化异常处理

.NET Framework 支持标准异常处理来引发和处理运行时错误。在本节中，你将学习如何使用 try、catch 和 finally 关键字来处理异常。

**认证就绪**
### .NET Framework 中如何处理异常？1.3

异常是在 .NET 程序执行期间发生的错误条件。发生这种情况时，运行时会创建一个对象来表示错误并“抛出”它。除非你通过编写适当的异常处理代码来“捕获”异常，否则程序执行将终止。

例如，如果你尝试将整数除以零，将抛出 DivideByZeroException 类型的异常。在 .NET Framework 中，异常由 System.Exception 或其派生类之一的对象表示。有许多预定义的异常类表示常见的错误情况（例如 DivideByZeroException）。如果你正在设计需要抛出应用程序特定异常的应用程序，则应创建从 System.Exception 类派生的自定义异常类。

## 处理异常

要处理异常，请将抛出异常的代码放在 try 块中，并将处理异常的代码放在 try 块下方紧邻的一个或多个 catch 块中。

以下练习演示了如何使用 try-catch 块来处理异常。此练习使用 File.OpenText 方法打开磁盘文件。在正常情况下，此语句将正常执行，但如果文件丢失或缺少读取文件的权限，则会抛出异常。

## 处理异常

准备就绪。要处理异常，请执行以下步骤。

- 1. 创建名为 Exceptions 的新控制台应用程序项目。
- 2. 将以下 using 指令添加到 Program.cs 文件：
  - using System.IO;
- 3. 将以下代码添加到 Program 类的 Main 方法中：
  - ExceptionTest();

