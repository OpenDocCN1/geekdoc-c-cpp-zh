

![](img/eb7f478c8faf5839c481ed4df6f56c8b_556_0.png)

图 12-1 带有标签和按钮的窗体

如果在 IDE 中双击窗体上的按钮，将在程序代码中生成以下空方法：

```csharp
private void changeButton_Click(object sender, EventArgs e)
{
}
```

changeButton_Click() 方法是一个事件处理程序。按照惯例，事件处理程序的命名使用控件的标识符（在此示例中为 changeButton）、下划线以及事件类型的名称（在此示例中为 Click）。你可以创建自己的方法来处理事件并为其提供任何名称，但名称应遵循这些约定。

假设当用户单击按钮时，你希望标签上的文本从“你好”更改为“再见”。你可以在事件处理程序中编写以下代码：

```csharp
private void changeButton_Click(object sender, EventArgs e)
{
    helloLabel.Text = "Goodbye";
}
```

然后，当你运行应用程序并单击按钮时，输出将如图 12-2 所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_556_1.png)

图 12-2 用户单击按钮后 EventDemo 应用程序的输出

事件处理程序方法也称为事件接收器。生成事件的控件是事件发送方。事件接收器方法参数列表中的第一个参数是名为 sender 的对象；它是对生成事件的对象的引用。例如，如果你按如下方式编写事件处理程序，输出将如图 12-3 所示。

```csharp
private void changeButton_Click(object sender, EventArgs e)
{
    helloLabel.Text = sender.ToString();
}
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_557_0.png)

图 12-3 修改为显示发送方信息的 EventDemo 应用程序

图 12-3 中的标签显示，事件的发送方是 System.Windows.Forms.Button 的一个实例，其 Text 属性为“更改标签”。

事件处理程序参数列表中的第二个参数是对类型为 EventArgs 的事件参数对象的引用；在此方法中，EventArgs 参数名为 e。EventArgs 是一个用于保存事件信息的 C# 类。如果将事件处理程序中的代码更改为以下内容，然后运行程序并单击按钮，你将看到图 12-4 中的输出：

```csharp
private void changeButton_Click(object sender, EventArgs e)
{
    helloLabel.Text = e.ToString();
}
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_557_1.png)

图 12-4 修改为显示 EventArgs 信息的 EventDemo 应用程序

在图 12-4 中，你可以看到 e 对象是一个 MouseEventArgs 对象。这很合理，因为用户使用鼠标单击了按钮。

如你在第 10 章中所学，你可以查看为创建图 12-4 所示窗体的应用程序生成的所有代码。在 IDE 中打开 Designer.cs 文件并展开 Windows 窗体设计器生成的代码时，你会看到注释以及语句

```
// changeButton
this.changeButton.Location = new System.Drawing.Point(21, 33);
this.changeButton.Name = "changeButton";
this.changeButton.Size = new System.Drawing.Size(75, 23);
this.changeButton.TabIndex = 1;
this.changeButton.Text = "Change Label";
this.changeButton.UseVisualStyleBackColor = true;
this.changeButton.Click += new
System.EventHandler(this.changeButton_Click);
```

图 12-5 Visual Studio 生成的涉及 changeButton 的代码

> **注意** 在设计器的设计模式下生成的代码可以通过键入进行更改。你应通过 IDE 中的“属性”窗口修改控件属性，而不是在 Designer.cs 文件中键入。

这些语句设置了控件的属性。例如，为 changeButton 生成的代码如图 12-5 所示。你可以识别出已设置按钮的 Location、Name 和 Size 等属性。

changeButton 代码段中最不寻常的语句在图 12-5 中被突出显示；该语句涉及 Click 事件，该事件在用户单击 changeButton 时生成。此语句是必要的，因为 changeButton 不会自动“知道”哪个方法将处理其事件——C# 及所有其他 .NET 语言允许你为 GUI 对象生成的事件选择自己的事件处理方法名称。换句话说，没有要求事件处理方法必须命名为 changeButton_Click()。你可以创建程序，使得当用户单击按钮时，事件处理方法名为 calculatePayroll()、changeLabel() 或你随后可以编写的任何其他方法标识符。当然，你不想做这样的更改；如果当 changeButton 被单击时执行的方法名为 changeButton_Click()，则更清晰。但是，编译器并不要求遵循该约定，因此图 12-5 中的突出语句是必要的，用于标识将处理 Click 事件的方法。突出语句表明，对于此程序，名为 changeButton_Click() 的方法是 changeButton 的 Click 事件的接收器。程序员说突出方法创建了一个委托，或者更具体地说，是一个组合委托。你将在本章的接下来两个部分中了解这些术语。

> **注意** 将事件与其结果操作连接称为事件连接。

- **真 真 假**
- **两个真相和一个谎言：事件处理**
- 1. 按键或单击按钮等操作会引发事件。
- 2. 响应事件执行任务的方法是事件处理程序。
- 3. 生成事件的控件是事件接收器。

## 了解委托

委托是包含对方法引用的对象；面向对象程序员会说委托封装了一个方法。在政府中，委托是你授权为你做出选择的代表。例如，你会选举一名代表参加总统提名大会。当人类代表到达大会时，他们可以根据当前情况自由做出选择。同样，C# 委托为程序在运行时采用替代方案提供了一种方式。当你编写方法时，你并不总是知道将发生哪些操作，因此你授权你的委托运行正确的方法。

> 注意 在第 1 章中，你了解到封装是面向对象编程的基本特征。回想一下，封装是将对象的属性和方法打包成一个内聚单元的技术，该单元随后可以作为不可分割的实体使用。

实例化 C# 委托后，你可以将此对象传递给一个方法，该方法随后可以调用委托中引用的方法。换句话说，委托提供了一种将对方法的引用作为参数传递给另一个方法的方式。例如，如果 del 是包含对方法 M1() 引用的委托，你可以将 del 传递给名为 MyMethod() 的新方法。或者，你可以创建一个名为 del 的委托，其中包含对名为 M2() 的方法的引用，然后将此版本传递给 MyMethod()。当你编写 MyMethod() 时，你不需要知道它将调用 M1() 还是 M2()；你只需要知道它将调用 del 中引用的任何方法即可。

> 注意 C# 委托类似于 C++ 中的函数指针。函数指针是保存方法地址的变量。在 C# 编程语言中，你使用指针变量将方法的地址传递给另一个方法。Java 不允许函数指针，因为它们很危险——如果程序更改了地址，你可能会无意中执行错误的方法。C# 在 C++ 指针的危险与 Java 对传递方法的禁令之间提供了一种折中方案。委托允许灵活的方法调用，但保持安全，因为你无法更改方法地址。

你使用关键字 delegate 声明委托，后跟一个包含返回类型、方法名和参数列表的普通方法声明。例如，通过输入以下语句，你可以声明一个名为 GreetingDelegate() 的委托，它接受一个 string 参数且不返回任何内容：

```
delegate void GreetingDelegate(string s);
```

GreetingDelegate 可以封装任何方法，只要该方法具有 void 返回类型和单个 string 参数。任何委托都可以封装与委托具有相同返回类型和参数列表的任何方法。如果你声明了委托，然后编写一个具有相同返回类型和参数列表的方法，你可以分配委托的实例来表示它。例如，以下 Hello() 方法是一个接受 string 参数的 void 方法：

```csharp
public static void Hello(string s)
{
    Console.WriteLine("Hello, {0}!", s);
}
```

