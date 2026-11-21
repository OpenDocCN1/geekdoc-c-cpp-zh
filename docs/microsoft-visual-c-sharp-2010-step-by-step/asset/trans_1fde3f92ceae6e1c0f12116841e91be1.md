

9. 在 Controller 类中，添加委托类型 startClocksDelegate 和 stopClocksDelegate，如下所示（加粗部分）。这些委托类型可以引用不带参数且返回类型为 void 的方法。此签名和返回类型与时钟类的各种启动和停止方法匹配。

```
class Controller
{
    public delegate void StartClocksDelegate();
    public delegate void StopClocksDelegate();
}
```

10. 使用这些委托类型，向 Controller 类添加两个名为 StartClocks 和 StopClocks 的公共委托，如下所示（加粗部分）。

```
class Controller
{
    public delegate void StartClocksDelegate();
    public delegate void StopClocksDelegate();
    public StartClocksDelegate StartClocks;
    public StopClocksDelegate StopClocks;
}
```

11. 向 Controller 类添加 StartClocksRunning 方法。该方法仅调用 StartClocks 委托。任何附加到此委托的方法都将运行。

```
class Controller
{
    ...
    public void StartClocksRunning()
    {
        this.StartClocks();
    }
}
```

12. 向 Controller 类添加 StopClocksRunning 方法。该方法与 StartClocksRunning 方法类似，只不过它调用 StopClocks 委托。

```
class Controller
{
    ...
    public void StopClocksRunning()
    {
        this.StopClocks();
    }
}
```

13. 返回“代码和文本编辑器”窗口中的 ClockWindow.xaml.cs 文件。向 ClockWindow 类添加一个名为 controller 的私有 Controller 变量并实例化它，如下所示：

```
public partial class ClockWindow : Window
{
    ...
    private Controller controller = new Controller();
    ...
}
```

14. 在 ClockWindow 构造函数中，添加如下所示（加粗部分）的语句。这些语句将启动和停止时钟的方法添加到 Controller 类公开的委托中。

```
public ClockWindow()
{
    InitializeComponent();
    localClock = new ClockClock(localTimeDisplay);
    londonClock = new EuropeanClock(londonTimeDisplay);
    newYorkClock = new AmericanClock(newYorkTimeDisplay);
    tokyoClock = new JapaneseClock(tokyoTimeDisplay);

    controller.StartClocks += localClock.StartLocalClock;
    controller.StartClocks += londonClock.StartEuropeanClock;
    controller.StartClocks += newYorkClock.StartAmericanClock;
    controller.StartClocks += tokyoClock.StartJapaneseClock;

    controller.StopClocks += localClock.StopLocalClock;
    controller.StopClocks += londonClock.StopEuropeanClock;
    controller.StopClocks += newYorkClock.StopAmericanClock;
    controller.StopClocks += tokyoClock.StopJapaneseClock;
}
```

15. 在 startClick 方法中，调用 controller 对象的 StartClocks 委托，禁用 Start 按钮，并启用 Stop 按钮，如下所示：

```
private void startClick(object sender, RoutedEventArgs e)
{
    controller.StartClocks();
    start.IsEnabled = false;
    stop.IsEnabled = true;
}
```

请记住，调用委托时，附加到该委托的所有方法都会运行。在此示例中，对 StartClocks 的调用将调用每个时钟的启动方法。

许多 WPF 控件公开名为 IsEnabled 的布尔属性。默认情况下，将控件添加到窗体时，控件处于启用状态。这意味着您可以单击它们，它们会执行某些操作。但是，在此应用程序中，Stop 按钮的 IsEnabled 属性设置为 false，因为在时钟启动之前尝试停止时钟没有意义。此方法中的最后两条语句禁用 Start 按钮并启用 Stop 按钮。

16. 在 stopClick 方法中，调用 controller 对象的 StopClocks 委托，启用 Start 按钮，并禁用 Stop 按钮：

```
private void stopClick(object sender, RoutedEventArgs e)
{
    controller.StopClocks();
    start.IsEnabled = true;
    stop.IsEnabled = false;
}
```

17. 在“调试”菜单上，单击“启动但不调试”。

18. 在 WPF 窗体上，单击“Start”。

窗体现在显示正确的时间，并每秒更新一次，如下图所示。（我位于英国，因此我的本地时间与伦敦时间相同。）

![](img/463ad6792591f4a313df4fe3bda5f9d3_368_0.png)

19. 单击“Stop”。

显示将停止更新时钟。

20. 再次单击“Start”。

显示将恢复处理，纠正时间，并每秒更新一次时间。

21. 关闭窗体，并返回到 Visual Studio 2010。

## Lambda 表达式和委托

到目前为止，您看到的所有将方法添加到委托的示例都使用方法的名称。例如，返回到前面描述的自动化工厂场景，您将 folder 对象的 StopFolding 方法添加到 stopMachinery 委托，如下所示：

```
this.stopMachinery += folder.StopFolding;
```

如果存在与委托签名匹配的便捷方法，此方法非常有用，但如果不是这种情况呢？假设 StopFolding 方法实际上具有以下签名：

```
void StopFolding(int shutDownTime); // Shut down in the specified number of seconds
```

此签名现在与 FinishWelding 和 PaintOff 方法的签名不同，因此您无法使用同一个委托来处理所有三个方法。那么，您该怎么办？

## 创建方法适配器

解决此问题的一种方法是创建另一个方法来调用 StopFolding，但该方法本身不带参数，如下所示：

```
void FinishFolding()
{
    folder.StopFolding(0); // Shut down immediately
}
```

然后，您可以使用与之前相同的语法，将 FinishFolding 方法添加到 stopMachinery 委托中，以替代 StopFolding 方法：

```
this.stopMachinery += folder.FinishFolding;
```

调用 stopMachinery 委托时，它会调用 FinishFolding，而 FinishFolding 反过来会调用 StopFolding 方法，并传入参数 0。

![](img/463ad6792591f4a313df4fe3bda5f9d3_369_0.png)

注意 FinishFolding 方法是适配器的经典示例：一种转换（或适配）方法以使其具有不同签名的方法。此模式非常常见，是 Gamma、Helm、Johnson 和 Vlissides 所著《设计模式：可复用面向对象软件的基础》（Addison-Wesley Professional，1994 年）中记录的一组模式之一。

在许多情况下，此类适配器方法很小，很容易在方法的大海中丢失，尤其是在大型类中。此外，除了用于将 StopFolding 方法调整为供委托使用之外，它不太可能在其他地方被调用。C# 提供了 lambda 表达式来处理此类情况。

### 将 Lambda 表达式用作适配器

Lambda 表达式是返回方法的表达式。这听起来有点奇怪，因为您迄今在 C# 中遇到的大多数表达式实际上都返回一个值。如果您熟悉 Haskell 等函数式编程语言，那么您可能对这个概念很熟悉。对于其余的人，请放心：Lambda 表达式并不特别复杂，一旦您习惯了新的语法，就会发现它们非常有用。

您在第 3 章“编写方法和应用作用域”中了解到，典型的方法包含四个元素：返回类型、方法名、参数列表和方法体。Lambda 表达式包含其中两个元素：参数列表和方法体。Lambda 表达式不定义方法名，返回类型（如果有）是从使用 Lambda 表达式的上下文中推断出来的。在 FoldingMachine 类的 StopFolding 方法中，问题在于该方法现在带有一个参数，因此您需要创建一个不带参数的适配器，以便可以将其添加到 stopMachinery 委托。您可以使用以下语句来实现此目的：

```
this.stopMachinery += (() => { folder.StopFolding(0); });
```

+= 运算符右侧的所有文本都是 Lambda 表达式，它定义了要添加到 stopMachinery 委托的方法。它具有以下语法项目：

- 用括号括起来的参数列表。与常规方法一样，如果您定义的方法（如前面的示例所示）不带参数，仍然必须提供括号。
- => 运算符，它向 C# 编译器指示这是一个 Lambda 表达式。
- 方法体。此处所示的示例非常简单，只包含一条语句。但是，Lambda 表达式可以包含多条语句，您可以按照自己觉得最易读的方式对其进行格式化。只需记住在每条语句后添加分号，就像在常规方法中一样。

严格来说，Lambda 表达式的主体可以是包含多条语句的方法体，也可以是单个表达式。如果 Lambda 表达式的主体只包含一个表达式，则可以省略花括号和分号（但仍需要一个分号来完成整个语句），如下所示：

```
this.stopMachinery += () => folder.StopFolding(0);
```

调用 stopMachinery 委托时，它将运行 Lambda 表达式定义的代码。

### Lambda 表达式的形式

Lambda 表达式可以采用多种略有不同的形式。Lambda 表达式最初是一种称为 Lambda 演算的数学记法的一部分，它提供了一种描述函数的记法。（您可以将函数视为返回值的方法。）尽管 C# 语言在其实现 Lambda 表达式时扩展了 Lambda 演算的语法和语义，但许多原始原则仍然适用。以下是一些示例，展示了 C# 中可用的不同形式的 Lambda 表达式：

```
x => x * x // A simple expression that returns the square of its parameter
// The type of parameter x is inferred from the context.

x => { return x * x ; } // Semantically the same as the preceding
expression, but using a C# statement block as
a body rather than a simple expression

(int x) => x / 2 // A simple expression that returns the value of the
// parameter divided by 2
// The type of parameter x is stated explicitly.

() => folder.StopFolding(0) // Calling a method
// The expression takes no parameters.
// The expression might or might not
// return a value.
```

