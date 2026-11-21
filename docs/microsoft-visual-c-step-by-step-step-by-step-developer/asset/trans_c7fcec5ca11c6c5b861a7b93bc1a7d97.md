

## 未赋值的局部变量

当你声明一个变量时，在为其赋值之前，它包含一个随机值。这种行为在 C 和 C++ 程序中是 bug 的丰富来源，这些程序创建了一个变量，并在赋值前意外地将其用作信息来源。

C# 不允许你使用未赋值的变量。在使用变量之前，必须先为其赋值；否则，你的程序将无法编译。此要求称为 *确定赋值规则*。例如，以下语句会生成编译时错误消息“使用未赋值的局部变量‘age’”，因为 `Console.WriteLine` 语句尝试显示未初始化变量的值：

```
int age;
Console.WriteLine(age); // compile-time error
```

## 显示原始数据类型值

在以下练习中，你将使用名为 PrimitiveDataTypes 的 C# 程序来演示几种原始数据类型的工作原理。

### 显示原始数据类型值

- 1. 如果 Visual Studio 2022 已在运行，在“文件”菜单上，选择“打开”，然后选择“项目/解决方案”。

![](img/9e8943a8ec32fe260d556824a524bdf0_83_0.png)

如果 Visual Studio 2022 未在运行，请启动它，然后选择 **打开项目或解决方案**。

![](img/9e8943a8ec32fe260d556824a524bdf0_84_0.png)

“打开项目”对话框将打开。

- 2. 导航到“文档”文件夹中的 \\Microsoft Press\\VCSBS\\Chapter 2\\PrimitiveDataTypes 文件夹。

- 3. 选择 PrimitiveDataTypes 解决方案文件，然后选择“打开”。

解决方案将加载，且“解决方案资源管理器”将显示 PrimitiveDataTypes 项目。

> **注意** 解决方案文件名带有 .sln 后缀，例如 PrimitiveDataTypes.sln。一个解决方案可以包含一个或多个项目。Visual C# 项目文件带有 .csproj 后缀。如果你打开的是项目而不是解决方案，Visual Studio 2022 会自动为其创建一个新的解决方案文件。如果你不了解此功能，这种情况可能会令人困惑，因为它可能导致你意外为同一项目生成多个解决方案。

- 4. 在“调试”菜单上，选择“开始调试”。这使应用程序能够比直接运行应用程序更轻松地捕获和报告错误。

![](img/9e8943a8ec32fe260d556824a524bdf0_85_0.png)

- 5. 在“选择数据类型”列表中，选择 **字符串**。

文本 _四十二_ 将出现在“示例值”框中。

- 6. 在“选择数据类型”列表中，选择 **整数**。

文本 _0_ 将出现在“示例值”框中，这表明显示 int 值的语句仍需编写。

- 7. 选择列表中的每种数据类型。确认 `double` 和 `bool` 类型的代码尚未实现；应用程序将结果显示为 _待办_。

- 8. 返回到 Visual Studio 2022，然后在“调试”菜单上选择“停止调试”。

或者，关闭窗口以停止调试。

## 在代码中使用原始数据类型

- 1. 在“解决方案资源管理器”中，展开 **PrimitiveDataTypes** 项目（如果尚未展开），然后双击 **MainPage.xaml**。

应用程序窗体将出现在“设计视图”窗口中。

> **提示** 如果屏幕不足以显示整个窗体，你可以在“设计视图”窗口中通过按 Ctrl+Alt-= 和 Ctrl+Alt+- 进行缩放，或者通过选择“设计视图”窗口左下角的“缩放”下拉列表中的大小来缩放。

- 2. 在 XAML 窗格中，向下滚动以找到 ListBox 控件的标记。此控件在窗体左侧显示数据类型列表。它如下所示（此文本中已删除某些属性以帮助提高可读性）：

```
<ListBox x:Name="type" ... SelectionChanged="typeSelectionChanged">
    <ListBoxItem:int/><ListBoxItem>
    <ListBoxItem:long/><ListBoxItem>
    <ListBoxItem:float/><ListBoxItem>
    <ListBoxItem:double/><ListBoxItem>
    <ListBoxItem:decimal/><ListBoxItem>
    <ListBoxItem:string/><ListBoxItem>
    <ListBoxItem:char/><ListBoxItem>
    <ListBoxItem:boolean/><ListBoxItem>
</ListBox>
```

ListBox 控件将每种数据类型显示为单独的 ListBoxItem。当应用程序运行时，如果用户在列表中选择一个项目，则会发生 SelectionChanged 事件（这有点类似于用户选择按钮时发生的 Click 事件，如第 1 章所示）。在这种情况下，ListBox 调用 typeSelectionChanged 方法。该方法在 MainPage.xaml.cs 文件中定义。

- 3. 在“视图”菜单上，选择“代码”。

“代码和文本编辑器”窗口将打开，显示 MainPage.xaml.cs 文件。

> **注意** 你也可以使用“解决方案资源管理器”访问代码。选择 MainPage.xaml 文件左侧的箭头以展开节点，然后双击 MainPage.xaml.cs。

- 4. 在“代码和文本编辑器”窗口中，找到 typeSelectionChanged 方法。

若要在项目中查找某个项，请打开“编辑”菜单，选择“查找和替换”，然后选择“快速查找”。一个快捷菜单将在“代码和文本编辑器”窗口的右上角打开。在此快捷菜单的文本框中，键入要查找的项的名称，然后选择“查找下一个”（文本框旁边的右箭头符号）。

![](img/9e8943a8ec32fe260d556824a524bdf0_87_0.png)

默认情况下，搜索不区分大小写。如果要执行区分大小写的搜索，请选择要搜索文本下方的 Aa（区分大小写）按钮。

而不是使用“编辑”菜单，你可以按 Ctrl+F 显示“快速查找”对话框。你还可以按 Ctrl+H 显示“快速替换”对话框。

作为使用“快速查找”的替代方法，你可以使用“代码和文本编辑器”窗口右上方的“类成员”下拉列表来查找类中的方法。此下拉列表显示类中的所有方法，以及类包含的变量和其他项。（你将在后面的章节中了解更多有关这些项的信息。）在下拉列表中，选择 typeSelectionChanged 方法；光标将直接移动到类中的 typeSelectionChanged 方法。

![](img/9e8943a8ec32fe260d556824a524bdf0_88_0.png)

如果你使用过其他语言进行编程，你可能可以猜出 typeSelectionChanged 方法的工作原理。如果不能，第 4 章“使用决策语句”将使此代码变得清晰。目前，你只需要理解的是，当用户在 ListBox 控件中选择一个项目时，该项目的详细信息会传递给此方法，然后该方法使用此信息来确定接下来发生什么。例如，如果用户选择 float 值，此方法会调用名为 showFloatValue 的另一个方法。

- 5. 向下滚动代码并找到 showFloatValue 方法，它如下所示：

```
private void showFloatValue()
{
    float floatVar;
    floatVar = 0.42F;
    value.Text = floatVar.ToString();
}
```

此方法的主体包含三条语句。

- 第一条语句声明一个名为 floatVar 的 float 类型变量。

- 第二条语句将值 0.42F 赋给 floatVar。

> **重要** 请记住，F 类型后缀指定 0.42 应被视为 float 值。如果忘记 F，则值 0.42 将被视为 double，你的程序将无法编译，因为在不编写额外代码的情况下，你不能将一种类型的值赋给另一种类型的变量。C# 在这方面非常严格。

- 第三条语句在窗体的值文本框中显示此变量的值。此语句需要你的关注。如第 1 章所示，在文本框中显示项的方法是设置其 Text 属性（你在第 1 章中通过使用 XAML 执行了此操作）。你也可以以编程方式执行此任务，这正是此处所做的。请注意，你可以使用与运行方法时相同的点表示法来访问对象的属性。（还记得第 1 章中的 Console.WriteLine 吗？）另外，你放入 Text 属性的数据必须是字符串而不是数字。如果尝试将数字赋给 Text 属性，你的程序将无法编译。幸运的是，.NET 库以 ToString 方法的形式提供了一些帮助。

.NET 库中的每种数据类型都有一个 ToString 方法。ToString 的目的是将对象转换为其字符串表示形式。showFloatValue 方法使用 float 变量 floatVar 对象的 ToString 方法来生成此变量值的字符串版本。然后，你可以安全地将此字符串赋给值文本框的 Text 属性。当你创建自己的数据类型和类时，可以定义自己的 ToString 方法实现来指定你的类应如何表示为字符串。你将在第 7 章“创建和管理类和对象”中了解更多有关创建自己的类的信息。

- 6. 在“代码和文本编辑器”窗口中，找到 showIntValue 方法：

```
private void showIntValue()
{
    value.Text = "to do";
}
```

当你在列表框中选择 int 类型时，将调用 showIntValue 方法。

- 7. 在 showIntValue 方法的开头，在左大括号后的新行上，添加以下以粗体显示的两条语句：

```
private void showIntValue()
{
    int intVar;
    intVar = 42;
    value.Text = "to do";
}
```

第一条语句创建一个名为 intVar 的变量，该变量可以保存 int 值。第二条语句将值 42 赋给此变量。

