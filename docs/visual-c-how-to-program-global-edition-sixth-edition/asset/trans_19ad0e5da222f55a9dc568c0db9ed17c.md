

## 存储在单独文件中的自动生成代码

窗体是控件和组件的容器。当你从工具箱将某个项拖动到窗体上时，Visual Studio 会生成创建对象并设置其基本属性的代码。当在 IDE 中修改控件或组件的属性时，此代码会随之更新。从窗体中移除控件或组件会删除相应的生成代码。IDE 使用分部类（即拆分到多个文件中并由编译器组装成单个类的类）在单独的文件中维护生成的代码。你可以自己编写这些代码，但让 Visual Studio 处理细节要容易得多。我们在第 2.6 节中介绍了可视化编程概念。在本章和下一章中，我们使用可视化编程来构建更复杂的 GUI。

## 常见窗体属性、方法和事件

本章介绍的每个控件或组件都位于命名空间 System.Windows.Forms 中。要创建 Windows 窗体应用，通常需要创建一个 Windows 窗体，设置其属性，向窗体添加控件，设置它们的属性，并实现事件处理程序（方法）以响应用户与控件交互时生成的事件。图 14.4 列出了常见的窗体属性、常见方法和一个常见事件。

| 窗体属性、方法和事件 | 说明 |
| :--- | :--- |
| **常见属性** | |
| AcceptButton | 按 Enter 键时默认单击的按钮。 |
| AutoScroll | bool 值（默认为 false），用于在需要时允许或禁止滚动条。 |
| CancelButton | 按 Escape 键时单击的按钮。 |
| FormBorderStyle | 窗体的边框样式（默认为 Sizable）。 |
| Font | 窗体上显示的文本的字体，以及添加到窗体的控件的默认字体。 |
| Text | 窗体标题栏中的文本。 |
| **常见方法** | |
| Close | 关闭窗体并释放所有资源，例如用于窗体内容的内存。已关闭的窗体无法重新打开。 |
| Hide | 隐藏窗体，但不销毁窗体或释放其资源。 |
| Show | 显示隐藏的窗体。 |
| **常见事件** | |
| Load | 在向用户显示窗体之前发生。你将在下一节中了解事件和事件处理。 |

图 14.4 | 常见窗体属性、方法和事件。

## 14.3 事件处理

通常，用户与应用的 GUI 交互以指示应用应执行的任务。例如，当你在电子邮件应用中撰写电子邮件时，单击“发送”按钮会指示应用将电子邮件发送到指定的电子邮件地址。GUI 是事件驱动的。当用户与 GUI 组件交互时，这种交互（称为事件）会驱动程序执行任务。在 GUI 出现之前，程序会告诉用户下一步该做什么。使用 GUI 时，用户会告诉程序该做什么。可能导致应用执行任务的常见事件（用户交互）包括

- 单击按钮，
- 在文本框中输入，
- 从菜单中选择某个项，
- 关闭窗口，以及
- 移动鼠标。

所有 GUI 控件都有关联的事件。其他类型的对象也可以有关联的事件。响应事件执行任务的方法称为事件处理程序，响应事件的整体过程称为事件处理。

### 14.3.1 简单的事件驱动 GUI

图 14.5 中应用的窗体包含一个按钮，用户可以单击该按钮来显示消息框。在第 6 行，请注意命名空间声明，它会插入到你创建的每个类中——我们之前已从简单示例中删除这些声明。命名空间用于组织相关类的组。回顾第 7.4.3 节，每个类的名称实际上是其命名空间名称、一个点（.）和类名的组合——这再次被称为类的完全限定名。我们将在第 15 章和第 19 章中这样使用命名空间。如果另一个命名空间也包含同名类，则必须使用完全限定类名来区分应用中的类并防止名称冲突（也称为名称冲突）。

```
1 // Fig. 14.5: SimpleEventExampleForm.cs
2 // Simple event handling example.
3 using System;
4 using System.Windows.Forms;
5
6 namespace SimpleEventExample
7 {
8 // Form that shows a simple event handler
9 public partial class SimpleEventExampleForm : Form
10 {
11 // default constructor
12 public SimpleEventExampleForm()
13 {
14 InitializeComponent();
15 }
16
17 // handles click event of Button clickButton
18 private void clickButton_Click(object sender, EventArgs e)
19 {
20 MessageBox.Show("Button was clicked.");
21 }
22 }
23 }
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_590_0.png)

图 14.5 | 简单的事件处理示例。（第 2 部分，共 2 部分）。

### 重命名 Form1.cs 文件

使用第 2.6 节介绍的技术，创建一个包含按钮的窗体。首先，创建一个名为 SimpleEventExample 的新 Windows 窗体应用。然后：

- 1. 在解决方案资源管理器中将 Form1.cs 文件重命名为 SimpleEventExampleForm.cs。
- 2. 在设计器中单击窗体，然后使用“属性”窗口将窗体的 Text 属性设置为 "Simple Event Example"。
- 3. 将窗体的 Font 属性设置为 Segoe UI，9pt。为此，在“属性”窗口中选择 Font 属性，然后单击属性值字段中的省略号 (...) 按钮以显示字体对话框。

### 向窗体添加按钮

从工具箱将按钮拖动到窗体上。在“属性”窗口中，将 (Name) 属性（指定按钮的变量名）设置为 clickButton，将 Text 属性设置为 Click Me。按照惯例，控件的变量名以控件的类型结尾。例如，在变量名 clickButton 中，“Button”是控件的类型。

### 为按钮的 Click 事件添加事件处理程序

在本示例中，当用户单击按钮时，我们希望应用通过显示消息框来响应。为此，你必须为按钮的 Click 事件创建事件处理程序，方法是在窗体上双击按钮。这将打开包含以下空事件处理程序的文件，该处理程序位于程序代码中：

```
private void clickButton_Click(object sender, EventArgs e)
{
}
```

按照惯例，IDE 将事件处理程序方法命名为 objectName_eventName（例如，clickButton_Click）。当用户单击 clickButton 控件时，clickButton_Click 事件处理程序会执行。

### 事件处理程序参数

每个事件处理程序在被调用时都会接收两个参数。第一个参数（默认名为 sender）是对用户与之交互以生成事件的对象的引用。第二个参数是对 EventArgs 对象（或 EventArgs 派生类的对象）的引用，通常命名为 e。该对象包含有关所发生事件的其他信息。EventArgs 是表示事件信息的所有类的基类。

### 显示消息框

要响应事件显示消息框，请插入以下语句

```
MessageBox.Show("Button was clicked.");
```

在事件处理程序的主体中。生成的事件处理程序出现在图 14.5 的第 18–21 行。当你运行应用并单击按钮时，将显示一条文本为 "Button was clicked." 的消息框。

### 14.3.2 自动生成的 GUI 代码

Visual Studio 将自动生成的 GUI 代码放在窗体类的 Designer.cs 文件中——在本示例中，即文件 SimpleEventExampleForm.Designer.cs。你可以通过展开“解决方案资源管理器”窗口中窗体类的节点，然后双击以 Designer.cs 结尾的文件名来打开此文件。图 14.6 和 14.7 显示了此文件的内容。IDE 默认会折叠图 14.7 中第 23–57 行的代码——你可以单击

![](img/0bb58a0bf8cd9ce396869b1f2d921360_591_0.png)

图标以展开代码，然后单击

![](img/0bb58a0bf8cd9ce396869b1f2d921360_591_1.png)

该行旁边的图标以折叠它。

![](img/0bb58a0bf8cd9ce396869b1f2d921360_591_2.png)

图 14.6 | Visual Studio 生成的代码文件的前半部分。

