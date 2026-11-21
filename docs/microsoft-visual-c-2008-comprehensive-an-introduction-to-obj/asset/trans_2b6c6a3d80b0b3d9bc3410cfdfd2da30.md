

10. 通过单击菜单栏上的 File，然后单击 Save All 来保存表单。或者，您可以单击工具栏上的 Save All 按钮；其图标是一叠软盘。将出现 Save Project 对话框，如图 10-36 所示。确认程序名称和磁盘位置正确。（您可以单击 Browse 按钮选择另一个存储位置，也可以直接输入位置。）

![](img/eb7f478c8faf5839c481ed4df6f56c8b_479_0.png)

Figure 10-36 Save Project 对话框

11. 虽然您设计的表单目前功能不多，但仍可执行程序。单击菜单栏上的 Debug，然后单击 Start Without Debugging，或按 Ctrl+F5。表单将出现。（参见图 10-37）您可以拖动、最小化和还原它，并可以单击其 Button。Button 尚未被编程执行任何操作，但单击它时看起来像是被按下。单击表单的 Close 按钮以关闭表单。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_479_1.png)

Figure 10-37 带有“Click here”按钮的 My First Form

12. 单击菜单栏上的 View，单击 Code，然后查看表单的一些代码。在屏幕右侧的 Solution Explorer 窗口中，单击 Form1.Designer.cs 并查看该代码。（您可能需要展开 Form1.cs 节点才能看到 Form1.Designer.cs。）最后，在 Solution Explorer 窗口中单击 Program.cs 并查看该部分代码。根据本章中介绍的代码描述，您能识别出多少个代码组件？例如，您应该能够识别注释、方法调用和 Form1 构造函数。对属性进行一些修改。例如，如果要更改表单上 Button 的位置，请通过在菜单栏上选择 **视图**，然后选择 **设计器** 来返回设计器视图。（您也可以单击代码区域顶部的 **Form1.cs [设计]** 页面选项卡。）单击 **按钮**，以便其属性窗口显示在屏幕右下角。接下来，更改属性窗口中的 **位置** 值。

> 请记住，进行任何更改后，Form1.Designer.cs 选项卡上会出现一个星号。星号表示已进行更改但尚未保存。保存项目后，星号将消失。

另请尝试更改 **按钮** 的 **字体**、**前景色** 和 **文本**。单击 **表单**，以便显示其属性，并修改其 **文本** 和 **大小**。您可以单击 **Form1.Design** 选项卡来预览任何更改，也可以保存程序并再次执行它；**按钮** 的外观将被修改。

13. 通过单击屏幕右上角的 **关闭** 按钮，或单击菜单栏上的 **文件** 然后单击 **退出** 来退出 Visual Studio。如果自上次保存以来您进行了更多更改，系统将提示您再次保存。选择 **是** 时，程序将关闭。

## 为按钮提供功能

在接下来的步骤中，您将使 **WindowCreatedWithIDE 表单**上的 **按钮** 具有功能；当用户单击它时，它将显示一个 **消息框**。

### 使按钮具有功能：

1. 启动 Visual Studio。单击菜单栏上的 **文件**，然后单击 **打开项目**。在 **打开项目** 窗口中，导航到存储 WindowCreatedWithIDE 项目的文件夹。

2. 双击 **WindowCreatedWithIDE** 文件夹。双击 **WindowCreatedWithIDE.sln** 文件。在 Solution Explorer 窗口中，双击 **Form1.cs** 条目。您创建的 **表单** 应该出现在设计器视图中。

3. 双击 **表单**上的 **按钮**。将出现一个包含程序代码的新窗口，显示一个新创建的 **button1_Click** 方法，其中没有语句：

```
private void button1_Click(object sender, EventArgs e)
{
```

4. 名为 **button1_Click()** 的方法将包含代码，用于标识用户单击 **button1** 时要执行的操作。该方法接收两个参数——名为 **sender** 的 **对象** 和名为 **e** 的 **EventArgs** 对象。您将在第 11 章中更彻底地检查这些对象。目前，添加一些代码，以便在用户单击 **button1** 时显示 **消息框**。如有必要，将插入点放在 **button1_Click()** 方法的花括号之间，并添加以下内容：

```
MessageBox.Show("Thank you");
```

5. 保存文件，然后通过单击菜单栏上的 Debug 并单击 Start Without Debugging 来运行程序，或按 Ctrl+F5。当 My First Form 出现时，单击 Click here 按钮。将显示包含“Thank you”的 **消息框**，如图 10-38 所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_481_0.png)

Figure 10-38 用户在 My First Form 上单击按钮后显示的消息框

6. 关闭消息框，然后关闭表单。

7. 在 Solution Explorer 中，单击 Form1.Designer.cs 并展开 Windows 窗体设计器生成的代码。在 InitializeComponent() 方法的第 12 行中，已添加一条新语句：
this.button1.Click += new System.EventHandler(this.button1_Click);

该语句将 button1_Click 方法与用户单击 button1 按钮时生成的 button1.Click 事件相关联。在第 12 章中，您将了解更多有关事件的信息。幸运的是，IDE 允许您在不了解事件运行所有细节的情况下使用事件。

8. 选择 **全部保存**，然后关闭 IDE。

## 向表单添加第二个按钮

表单通常包含多个按钮对象；一个表单可以包含您需要的任意数量的按钮。由于每个按钮都有唯一标识符，您可以提供在用户单击每个按钮时执行的唯一方法。

初次使用 IDE 时，生成的代码看起来令人生畏。然而，这只是 C# 代码。您已经熟悉创建有用且有趣的程序所需的许多语句。在接下来的步骤中，您将创建一个表单，允许客户选择两个按钮之一，这两个按钮分别标识两种披萨——奶酪或香肠。然后，表单将根据用户的选择显示两种披萨价格之一——$10 或 $12。

1. 启动 Visual Studio。单击菜单栏上的 File，单击 New Project，然后单击 Windows Forms Application。将项目名称更改为 WindowWithTwoButtons，如图 10-39 所示。单击 OK。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_482_0.png)

Figure 10-39 打开项目

2. 单击出现的表单设计器的标题栏。在表单的属性窗口中，将表单的 Text 属性从 Form1 更改为 **做出选择**。按 **Enter** 键后，“做出选择”将出现在表单的标题栏中。将一个按钮拖动到表单上。释放鼠标按钮以将按钮放置在表单上，然后将第二个按钮拖动到表单上。按钮自动包含文本标签 button1 和 button2，如图 10-40 所示。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_482_1.png)

Figure 10-40 表单上的两个按钮

3. 在属性窗口中，单击列表框并单击 button1。或者，单击表单上的 button1。无论哪种方式，button1 的属性窗口都会出现。将其 Text 属性设置更改为奶酪。在属性窗口中，单击 button2。将其 Text 属性更改为香肠。参见图 10-41。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_483_0.png)

Figure 10-41 更改了 Text 属性的表单上的两个按钮

4. 双击奶酪按钮以查看 button1_Click() 方法的代码。在花括号之间，键入以下内容：

```
MessageBox.Show("Price is $10");
```

5. 返回设计器视图。双击香肠按钮。在方法的花括号之间，添加以下内容：

```
MessageBox.Show("Price is $12");
```

6. 保存文件。（如果这是您第一次保存文件，将出现一个对话框提示您选择存储位置。）按 Ctrl+F5 或单击菜单栏上的 Debug 并单击 Start Without Debugging 来运行程序。当表单出现时，请注意奶酪按钮的轮廓比香肠按钮更暗；这意味着奶酪按钮具有焦点。当按钮具有焦点时，它看起来比其他按钮更暗，您可以通过单击它或按 Enter 键来激活它。默认情况下，您放置在表单上的第一个按钮具有焦点。用户可以按 Tab 键更改一个按钮到下一个按钮的焦点。尝试使用 Tab 键，然后单击任意一个按钮并确认显示正确的价格消息。

