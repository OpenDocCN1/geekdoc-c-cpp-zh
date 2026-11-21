

- 6. 保存项目，然后单击菜单栏上的 **调试**，并单击 **启动但不调试**，或按 **Ctrl+F5**。窗体将出现，如图 12-36 所示。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_606_0.png)

图 12-36 带有两个标签的 BedAndBreakfast 窗体

- 7. 通过单击窗体右上角的 **关闭** 按钮来关闭窗体。

## 检查 IDE 生成的代码

在接下来的步骤中，您将检查 IDE 生成的代码，原因至少有两个：

- 了解 IDE 创建的语句类型。
- 消除您可能对生成的代码产生的任何畏难情绪。您将从本书中已学习的内容中认识许多 C# 语句。

若要检查生成的代码：

- 1. 单击菜单栏上的 **视图**，然后单击 **代码**（或按 **F7**）以查看代码。如图 12-37 所示，您将看到多个 using 语句、BedAndBreakfast 命名空间头部、BaileysForm 类头部，以及调用 InitializeComponent() 方法的 BaileysForm 构造函数。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_607_0.png)

图 12-37 Form1.cs 代码

- 2. 在屏幕右侧的解决方案资源管理器中，双击 Form1.Designer.cs 文件名。滚动到包含 Windows 窗体设计器生成代码的灰色矩形，并单击其左侧的节点以显示隐藏的代码。（您可以拖动代码窗口的底部和侧边框以显示更多代码，也可以滚动以查看所有代码。）如图 12-38 所示，welcomeLabel1、rateLabel1 和 BaileysForm 已被声明并分配了您为它们提供的属性。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_608_0.png)

图 12-38 Form1.Designer.cs 代码的一部分

- 3. 接下来，更改 Bailey's Bed and Breakfast 窗体的 BackColor 属性。单击窗体，或单击“属性”窗口顶部的组件列表框并选择 BaileysForm。在其属性列表中，单击 BackColor 属性以查看其选项列表。选择“自定义”选项卡，并在可用颜色的第三行中选择 Yellow。单击窗体，注意颜色变化，然后查看 Form1.Designer.cs 文件中的代码。找到将窗体的 BackColor 更改为 Yellow 的语句。在继续设计窗体的过程中，定期检查代码以确认您的更改并更好地学习 C#。

- 4. 保存项目。

- 5. 如果您此时想休息，请关闭 Visual Studio。

## 向窗体添加复选框

在接下来的步骤中，您将向 BedAndBreakfast 窗体添加两个复选框。这些控件允许用户选择可用房间并查看其相关信息。

### 向窗体添加复选框：

- 1. 在 Visual Studio 中打开 BedAndBreakfast 项目，如果它尚未在您的屏幕上打开。

- 2. 在 Visual Studio IDE 的 Bed and Breakfast 项目的设计视图中，将一个复选框拖动到窗体上“查看我们的费率”标签下方。（有关其大致位置，请参见图 12-39。）将复选框的 Text 属性更改为 BelleAire Suite。将属性的 Name 更改为 belleAireCheckBox。将第二个复选框拖动到窗体上第一个复选框下方。将其 Text 属性更改为 Lincoln Room，Name 更改为 lincolnCheckBox。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_609_0.png)

图 12-39 带有两个复选框的 BedAndBreakfast 窗体

- 3. 接下来，您将创建两个新窗体：一个在用户选择 BelleAire 复选框时出现，另一个在用户选择 Lincoln 复选框时出现。单击菜单栏上的“项目”，然后单击“添加新项”。在“添加新项”窗口中，单击“Windows 窗体”。（您可能需要向下滚动才能找到 Windows 窗体。）在窗口底部的名称文本框中，键入 BelleAireForm。请参见图 12-40。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_610_0.png)

图 12-40 “添加新项”窗口

- 4. 单击“添加”按钮。将一个新窗体添加到项目中，其名称和文本（标题栏）属性包含 BelleAireForm。保存项目（并继续定期保存）。

- 5. 将窗体的 BackColor 属性更改为 Yellow，以匹配 BaileysForm 的颜色。

- 6. 将一个标签拖动到窗体上，使用图 12-41 作为指南来大致确定其位置。将标签的 Name 更改为 belleAireDescriptionLabel。将标签的 Text 属性更改为包含以下内容：BelleAire 套房有两个卧室、两个浴室和一个私人阳台。单击文本属性上的箭头，在两行上键入长标签消息。如有必要，调整标签的大小和位置，使其类似于图 12-41。将第二个标签拖动到窗体上，将其命名为 belleAirePriceLabel，并将价格作为 Text 属性键入：每晚 $199.95。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_611_0.png)

图 12-41 带有两个标签的 BelleAireForm

- 7. 从屏幕左侧的工具箱中选择指针工具。将其拖动以涵盖两个标签。在属性列表中，选择字体属性以一次更改两个控件的字体。选择一种悦目的字体。图 12-42 显示 9 磅 Bold Papyrus；您可以选择不同的字体。如有必要，调整标签的位置以达到悦目的效果。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_611_1.png)

图 12-42 标签的字体已更改

- 8. 单击设计器屏幕顶部的 **Form1.cs[Design]** 选项卡以查看 Bailey's Bed and Breakfast 窗体。双击 **BelleAire Suite 复选框**。程序代码（复选框默认事件的方法框架）将出现在 IDE 主窗口中。在 belleAireCheckBox_CheckedChanged() 方法中，添加一个 if 语句来确定 BelleAire 复选框是否被选中。如果选中，则创建 BelleAireForm 的新实例并显示它。

```
private void belleAireCheckBox_CheckedChanged(object sender,
EventArgs e)
{
    if (belleAireCheckBox.Checked)
    {
        BelleAireForm belleAireForm = new BelleAireForm();
        belleAireForm.ShowDialog();
    }
}
```

实例化新窗体（或其他 Windows 类）时，默认不可见。ShowDialog() 显示窗口并禁用应用程序中的所有其他窗口。用户必须在继续之前关闭新窗体。接管程序控制权的次要窗口是 **模态窗口**；用户在继续之前必须处理此窗口。

- 9. 保存并执行程序，方法是从主菜单中选择 **调试**，然后选择 **启动但不调试**。主 Bed and Breakfast 窗体将出现。单击 **BelleAire Suite 复选框**。BelleAire 窗体将出现。关闭窗体。单击 **Lincoln Room 复选框**。什么也不会发生，因为您尚未为该复选框编写事件代码。当您再次取消选中并选中 **BelleAire Suite 复选框** 时，BelleAire 窗体重新出现。关闭 BelleAire 窗体。

- 10. 关闭 BelleAire 窗体后，BelleAire 复选框仍保持选中状态。要在关闭其窗体后使其显示为未选中状态，请关闭程序的主窗体（Bailey's Bed and Breakfast），并在 CheckedChanged() 方法的 if 块中按如下方式添加第三条语句：

```
belleAireCheckBox.Checked = false;
```

这样，每当 belleAireCheckBox 被选中导致 CheckedChanged() 方法执行时，它都会变为未选中状态。

- 11. 保存项目，然后再次执行。当您选择 BelleAire 复选框、查看窗体并关闭它时，复选框将显示为未选中状态，并准备好再次选中。关闭 BedAndBreakfast 窗体。

- 12. 单击菜单栏上的“项目”，然后单击“添加新项”。单击“Windows 窗体”并输入其名称：LincolnInForm。当新窗体出现时，其名称和文本属性将设置为 LincolnInForm。将文本属性更改为 Lincoln Room。然后向窗体添加两个标签，并为它们提供适当的名称属性。将第一个标签上的文本更改为回到 1850 年代，在这个带私人浴室的可爱房间里。第二个标签应为每晚 $110.00。将窗体的 BackColor 属性更改为 White。将字体更改为与 BelleAire 窗体上的字体匹配。请参见图 12-43。

![](img/f1b4a785ba4bd1b5fcca58e87f49466a_613_0.png)

图 12-43 LincolnInForm

