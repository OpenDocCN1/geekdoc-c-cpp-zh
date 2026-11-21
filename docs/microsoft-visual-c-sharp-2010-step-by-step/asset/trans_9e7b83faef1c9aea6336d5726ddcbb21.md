

```csharp
private void RefreshTime(int hh, int mm, int ss)
{
    if (this.LocalClockTick == null)
    {
        this.LocalClockTick(String.Format("{0:D2}:{1:D2}:{2:D2}", hh, mm, ss));
    }
}
```

> **注意** 此示例中的格式字符串指定每个数字应显示为两位十进制值，如果需要，带前导零。

- 8. 在“代码和文本编辑器”窗口中显示 ClockWindow.xaml.cs 文件。在 ClockWindow 构造函数中，修改实例化 localClock 变量的语句，并从对构造函数的调用中删除参数。

```csharp
public ClockWindow()
{
    ...
    localClock = new LocalClock();
    ...
}
```

- 9. 在“调试”菜单上，单击“不启动调试”。当 WPF 窗体出现时，单击“启动”。你应该会看到伦敦、纽约和东京的时钟像以前一样正常工作，但本地时间的显示仍停留在 00:00:00。这是因为虽然 localClock 对象每秒都会引发事件，但你尚未订阅这些事件。关闭 WPF 窗体并返回到 Visual Studio。

- 10. 在 ClockWindow.xaml.cs 文件中，将以下方法添加到 ClockWindow 类的末尾：

```csharp
private void displayLocalTime(string time)
{
    localTimeDisplay.Text = time;
}
```

此方法将作为参数传入的字符串显示在窗体上的 localTimeDisplay 文本框中。

- 11. 在 startClick 方法中，添加下面以粗体显示的语句，该语句将 displayLocalTime 方法订阅到 localClock 对象的 LocalClockTick 事件：

```csharp
private void startClick(object sender, RoutedEventArgs e)
{
    controller.StartClocks();
    localClock.LocalClockTick += displayLocalTime;
    start.IsEnabled = false;
    stop.IsEnabled = true;
}
```

- 12. 在 stopClick 方法中，从 localClock.LocalClockTick 事件取消订阅 displayLocalTime 方法。

```csharp
private void stopClick(object sender, RoutedEventArgs e)
{
    controller.StopClocks();
    localClock.LocalClockTick -= displayLocalTime;
    start.IsEnabled = true;
    stop.IsEnabled = false;
}
```

- 13. 在“调试”菜单上，单击“不启动调试”。

- 14. 单击“启动”。这次，本地时钟显示正确的时间，并且每秒更新一次。

- 15. 单击“停止”，并验证本地时钟是否停止。然后关闭窗体，并返回到 Visual Studio 2010。

在本练习中，你更新了本地时钟，使其通过事件向窗体发出信号，指示其应更新显示，而其他时钟仍应自行显示时间。如果你有时间，可以以同样的方式修改其余的时钟类。

在本章中，你学习了如何使用委托来引用方法并调用这些方法。你了解了如何定义可由委托运行的匿名方法和 lambda 表达式。最后，你学习了如何定义和使用事件来触发方法的执行。

- 如果要继续学习下一章
  保持 Visual Studio 2010 运行，并转到第 18 章。

- 如果要立即退出 Visual Studio 2010
  在“文件”菜单上，单击“退出”。如果看到保存对话框，请单击“是”并保存项目。

## 第 17 章快速参考

| 要做什么 | 这样做 |
|---|---|
| 声明委托类型 | 写入关键字 `delegate`，后跟返回类型，后跟委托类型的名称，后跟任何参数类型。例如：<br>`delegate void myDelegate();` |
| 创建用单个特定方法初始化的委托实例 | 使用与类或结构相同的语法：写入关键字 `new`，后跟类型名称（委托的名称），后跟括号内的参数。参数必须是签名与委托签名完全匹配的方法。例如：<br>`delegate void myDelegate();`<br>`private void myMethod() { ... }`<br>`myDelegate del = new myDelegate(this.myMethod);` |
| 调用委托 | 使用与方法调用相同的语法。例如：<br>`myDelegate del1;`<br>`...`<br>`del1();` |
| 声明事件 | 写入关键字 event，后跟类型名称（类型必须是委托类型），后跟事件名称。例如：<br>`delegate void myDelegate();`<br>`class MyClass`<br>`{`<br>`    public event myDelegate MyEvent;`<br>`}` |
| 订阅事件 | 创建委托实例（与事件类型相同），并使用 += 运算符将委托实例附加到事件。例如：<br>`class MyEventHandlingClass`<br>`{`<br>`    private MyClass myClass = new MyClass();`<br>`    ...`<br>`    public void Start()`<br>`    {`<br>`        myClass.MyEvent += new myDelegate`<br>`        (this.eventHandlingMethod);`<br>`    }`<br>`    private void eventHandlingMethod()`<br>`    {`<br>`        ...`<br>`    }`<br>`}`<br>你还可以通过指定订阅方法，让编译器自动生成新委托：<br>`public void Start()`<br>`{`<br>`    myClass.MyEvent += this.eventHandlingMethod;`<br>`}` |
| 取消订阅事件 | 创建委托实例（与事件类型相同），并使用 -= 运算符将委托实例从事件分离。例如：<br><br>`class MyEventHandlingClass`<br>`{`<br>`    private MyClass myClass = new MyClass();`<br>`    ...`<br>`    public void Stop()`<br>`    {`<br>`        myClass.MyEvent -= new myDelegate`<br>`            (this.eventHandlingMethod);`<br>`    }`<br>`    ...`<br>`}`<br><br>或：<br><br>`public void Stop()`<br>`{`<br>`    myClass.MyEvent -= this.eventHandlingMethod;`<br>`}` |
| 引发事件 | 使用与方法调用相同的语法。你必须提供与事件引用的委托所期望的参数类型匹配的参数。不要忘记检查事件是否为 null。例如：<br><br>`class MyClass`<br>`{`<br>`    public event myDelegate MyEvent;`<br>`    ...`<br>`    private void RaiseEvent()`<br>`    {`<br>`        if (this.MyEvent != null)`<br>`            this.MyEvent();`<br>`    }`<br>`    ...`<br>`}` |

## 第 18 章

### 泛型简介

完成本章后，你将能够：

- 使用泛型定义类型安全的类。
- 根据指定为类型参数的类型创建泛型类的实例。
- 实现泛型接口。
- 定义泛型方法，该方法实现与其操作的数据类型无关的算法。

在第 8 章“了解值和引用”中，你学习了如何使用 `object` 类型来引用任何类的实例。你可以使用 `object` 类型来存储任何类型的值，并且在需要将任何类型的值传递给方法时，可以使用 `object` 类型定义参数。方法还可以通过将 `object` 指定为返回类型来返回任何类型的值。虽然这种做法非常灵活，但它要求程序员记住实际使用的是什么类型的数据，如果程序员出错，可能会导致运行时错误。在本章中，你将学习泛型，这是一项旨在帮助你防止此类错误的功能。

### 对象的问题

要理解泛型，值得详细了解它们旨在解决的问题，特别是在使用 `object` 类型时。

你可以使用 `object` 类型来引用任何类型的值或变量。所有引用类型都自动继承（直接或间接）自 Microsoft .NET Framework 中的 `System.Object` 类。你可以利用此信息创建高度通用的类和方法。例如，`System.Collections` 命名空间中的许多类利用了这一事实，因此你可以创建容纳几乎任何类型数据的集合。（你已在第 10 章“使用数组和集合”中了解过集合类。）通过以某个特定集合类作为详细示例进行深入探讨，你还会注意到在 `System.Collections.Queue` 类中，你可以创建包含几乎任何内容的队列。以下代码示例展示了如何创建和操作 `Circle` 对象的队列：

```csharp
using System.Collections;
...
Queue myQueue = new Queue();
Circle myCircle = new Circle();
myQueue.Enqueue(myCircle);
...
myCircle = (Circle)myQueue.Dequeue();
```

