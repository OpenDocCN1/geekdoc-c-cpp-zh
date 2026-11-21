

然后可以使用与之前相同的语法，将 FinishFolding 方法添加到 stopMachinery 委托中，以替代 StopFolding 方法：

```
this.stopMachinery += folder.FinishFolding;
```

当调用 stopMachinery 委托时，它会调用 FinishFolding，而 FinishFolding 又会调用 StopFolding 方法，并传入参数 0。

> 注意 FinishFolding 方法是适配器的经典示例——适配器是一种转换（或适配）方法以使其具有不同签名的方法。此模式非常常见，是 Erich Gamma、Richard Helm、Ralph Johnson 和 John Vlissides 所著书籍《设计模式：可复用面向对象软件的基础》（Addison-Wesley Professional，1994 年）中记录的一组模式之一。

在许多情况下，像这样的适配器方法很小，很容易在大量方法中淹没，尤其是在大型类中。此外，该方法不太可能被调用，除非是为了将 StopFolding 方法适配为委托使用。C# 为这种情况提供了 lambda 表达式。lambda 表达式在第 18 章中有所描述，本章前面也有更多示例。在工厂场景中，可以使用以下 lambda 表达式：

```
this.stopMachinery += () => folder.StopFolding(0);
```

当调用 stopMachinery 委托时，它会运行 lambda 表达式定义的代码，而该代码又会使用适当的参数调用 StopFolding 方法。

## 使用事件启用通知

你现在已经了解了如何声明委托类型、调用委托和创建委托实例。然而，这只是故事的一半。虽然可以使用委托间接调用任意数量的方法，但你仍然必须显式调用委托。

在许多情况下，当发生重大事件时，让委托自动运行会很有用。例如，在自动化工厂场景中，如果系统检测到机器过热，能够调用 stopMachinery 委托并停止设备可能至关重要。

.NET 库提供了事件，你可以使用事件来定义和捕获重要操作，并安排委托来处理情况。.NET 中的大多数类都公开了事件。UWP 应用中可放置在窗体上的大多数控件，以及 Windows 类本身，都使用事件来运行代码，例如，当用户选择按钮或在框中输入内容时。你也可以声明自己的事件。

## 声明事件

你在打算充当事件源的类中声明事件。_事件源_ 通常是监视其环境并在发生重大事件时引发事件的类。

在自动化工厂中，事件源可以是监视每台机器温度的类。如果温度监视类检测到机器已超过其热辐射边界（即变得过热），则会引发“机器过热”事件。

事件维护一个在引发时要调用的方法列表。这些方法有时称为订阅者。回到自动化工厂示例，这些方法应准备好处理“机器过热”事件并采取必要的纠正措施：关闭机器。

声明事件与声明字段类似。但是，因为事件旨在与委托一起使用，所以事件的类型必须是委托，并且必须在声明前加上 event 关键字。使用以下语法声明事件：

```
event delegateTypeName eventName;
```

作为示例，以下是来自自动化工厂场景的 StopMachineryDelegate 委托。它已重新定位到名为 TemperatureMonitor 的类，该类提供了与监视设备温度的各种电子探测器交互的接口。（与 Controller 类相比，这是事件更合理的位置。）

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    ...
}
```

可以像这样定义 MachineOverheating 事件，它将调用 stopMachineryDelegate：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
}
```

TemperatureMonitor 类中的逻辑（未显示）会根据需要引发 MachineOverheating 事件。（你将在即将到来的部分中了解如何引发事件。）此外，你是将方法添加到事件（这一过程称为订阅事件），而不是添加到事件所基于的委托。你将在下一部分了解事件的这一方面。

## 订阅事件

与委托类似，事件自带 += 运算符，你使用此运算符来订阅事件。在自动化工厂示例中，控制每台机器的软件可以安排在引发 MachineOverheating 事件时调用关闭方法，如下所示：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
}

TemperatureMonitor tempMonitor = new TemperatureMonitor();
...
tempMonitor.MachineOverheating += () => { folder.StopFolding(0); };
tempMonitor.MachineOverheating = welder.FinishWelding;
tempMonitor.MachineOverheating = painter.RainOff;
```

请注意，语法与向委托添加方法相同。你甚至可以使用 lambda 表达式进行订阅。当 tempMonitor.MachineOverheating 事件运行时，它将调用所有订阅的方法并关闭机器。

## 取消订阅事件

知道使用 += 运算符将委托附加到事件，你可能可以猜到使用 -= 运算符将委托从事件分离。调用 -= 运算符会从事件的内部委托集合中删除该方法。此操作通常称为取消订阅事件。

## 引发事件

可以通过像调用方法一样调用事件来引发事件。引发事件时，所有附加的委托都会按顺序被调用。例如，以下是带有私有 Notify 方法的 TemperatureMonitor 类，该方法引发 MachineOverheating 事件：

```
class TemperatureMonitor
{
    public delegate void StopMachineryDelegate();
    public event StopMachineryDelegate MachineOverheating;
    ...
    private void Notify()
    {
        if (this.MachineOverheating is not null)
        {
            this.MachineOverheating();
        }
    }
    ...
}
```

这是一种常见惯用法。`null` 检查是必要的，因为事件字段隐式为 null，只有在方法使用 `+=` 运算符订阅它时才会变为非 null。如果尝试引发 `null` 事件，你将得到 `NullReferenceException` 异常。如果定义事件的委托期望任何参数，则在引发事件时必须提供相应的参数。你将在稍后看到一些示例。

> 重要 事件具有一个非常有用的内置安全功能。公共事件（例如 `MouseOverEnter`）只能由定义它的类中的方法（即 `TemperatureMonitor` 类）引发。在类外部尝试引发事件会导致编译器错误。

## 了解用户界面事件

如前所述，用于构建 GUI 的 .NET 类和控件大量使用事件。例如，Button 类派生自 ButtonBase 类，继承了名为 `Click` 的公共事件，类型为 `RoutedEventHandler`。RoutedEventHandler 委托期望两个参数：引发事件的对象的引用，以及包含有关事件的其他信息的 RoutedEventArgs 对象：

```
public delegate void RoutedEventHandler(Object sender, RoutedEventArgs e);
```

Button 类如下所示：

```
public class ButtonBase:
{
    public event RoutedEventHandler Click;
    ...
}
```

```
public class Button: ButtonBase
{
    ...
}
```

当你在屏幕上选择按钮时，Button 类会自动引发 Click 事件。这种安排使为所选方法创建委托并将该委托附加到所需事件变得容易。

以下示例显示了包含名为 okay 的按钮的 UWP 窗体的代码，以及将 okay 按钮的 Click 事件连接到 okayClick 方法的代码：

```
partial class MainPage :
global::Windows.UI.Xaml.Controls.Page,
global::Windows.UI.Xaml.Controls.IComponentConnector,
global::Windows.UI.Xaml.Markup.IComponentConnector2
{
    ...
    public void Connect(int connectionId, object target)
```

