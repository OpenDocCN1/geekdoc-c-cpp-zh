

## 向窗体添加控件

到目前为止，您已创建窗体、设置一些属性、添加几个控件并定义样式。要使窗体有用，您需要添加更多控件并编写自己的代码来实现一些有意义的功能。

WPF 库包含多种多样的控件。有些控件的用途显而易见——例如 TextBox、ListBox、CheckBox 和 ComboBox——而其他更强大的控件可能不太熟悉。

### 使用 WPF 控件

在下一个练习中，您将向窗体添加控件，用户可使用这些控件输入关于敲钟者协会成员的详细信息。您将使用各种控件，每种控件都适合特定类型的数据输入。

您将使用 TextBox 控件来输入成员的名和姓。每个成员属于一个“钟楼”（悬挂钟楼的地方）。Middleshire 地区有几个钟楼，但列表是静态的——新钟楼建得不多，希望旧钟楼也不会经常倒塌。处理此类数据的理想控件是 ComboBox。窗体还记录成员是否为钟楼“队长”（负责钟楼并指挥其他敲钟者的人）。CheckBox 是此用途的最佳控件类型；它可以是选中（True）或未选中（False）。

> 提示 如果 IsThreeState 属性设置为 True，CheckBox 控件实际上可以有三种状态。这三种状态为 true、false 和 null。如果您显示的是从关系数据库中检索的信息，这些状态非常有用。数据库表中的某些列允许 null 值，表示所持值未定义或未知。

该应用程序还会收集关于成员加入协会的时间以及他们拥有多少敲钟经验的统计信息（最多 1 年、1 到 4 年、5 到 9 年、10 年或更长时间）。您可以使用一组选项（即单选按钮）来指示成员的经验——单选按钮提供一组互斥的值。WPF 提供 DateTimePicker 控件用于选择和显示日期，该控件非常适合指示成员加入协会的日期。

最后，该应用程序记录成员能敲的曲调——令人困惑的是，敲钟者行将这些曲调称为“方法”。虽然敲钟者一次只敲一口钟，但在钟楼队长的指挥下，一组敲钟者可以按不同顺序敲响钟声并演奏简单的音乐。有多种敲钟方法，它们的名称听起来相当古雅，例如 Plain Bob、Reverse Canterbury、Grandsire、Stedman、Kent Treble Bob 和 Old Oxford Delight。新方法以惊人的频率被编写，因此方法列表会随时间而变化。在实际应用程序中，您会将此列表存储在数据库中。在本应用程序中，您将使用一小部分希望硬编码到窗体中的方法。（您将在第五部分“管理数据”中了解如何访问和检索数据库中的数据。）显示此信息并指示成员是否能敲某种方法的一个好控件是包含 CheckBox 控件列表的 ListBox。

当用户输入完成员详细信息后，Add 按钮将验证并存储数据。用户可以单击 Clear 以重置窗体上的控件并取消任何已输入的数据。

### 向窗体添加控件

- 1. 确保 MainWindow.xaml 在设计视图窗口中显示。从窗体中删除两个按钮控件和文本框控件。

> 提示 要从窗体中删除控件，请单击该控件，然后按 Delete 键。

- 2. 在 XAML 窗格中，将窗体的 Height 属性更改为 470，Width 属性更改为 600，如下面加粗所示：

```
<window x:Class="BellRingers.MainWindow"
    ...
    Title="..." Height="470" Width="600">
    ...
</window>
```

- 3. 在设计视图窗口中，单击 MainWindow 窗体。从工具箱中，将 Label 控件拖动到窗体上，并将其放置在左上角附近。无需担心精确定位和调整标签大小，因为您稍后将为多个控件执行此任务。

- 4. 在 XAML 窗格中，将标签的文本更改为 First Name，如下面加粗所示：

```
<Label Content="First Name" ... />
```

> 提示 您也可以通过在“属性”窗口中设置 Content 属性来更改标签和许多其他控件显示的文本。

- 5. 在设计视图窗口中，单击 MainWindow 窗体。从工具箱中，将 TextBox 控件拖动到窗体上，并将其放置在标签的右侧。

> 提示 您可以使用设计视图窗口显示的辅助线来帮助对齐控件。（将控件放置到窗体上后，将显示辅助线。）

- 6. 在 XAML 窗格中，将文本框的 Name 属性更改为 firstName，如下面加粗所示：

```
<TextBox ... Name="firstName" .../>
```

- 7. 向窗体添加第二个 Label 控件。将其放置在 firstName 文本框的右侧。在 XAML 窗格中，修改 Content 属性以将标签的文本更改为 Last Name。

- 8. 向窗体添加另一个 TextBox 控件，并将其定位在 Last Name 标签的右侧。在 XAML 窗格中，将此文本框的 Name 属性更改为 lastName。

- 9. 向窗体添加第三个 Label 控件，并将其直接放置在 First Name 标签下方。在 XAML 窗格中，将标签的文本更改为 Tower。

- 10. 向窗体添加 ComboBox 控件。将其放置在 firstName 文本框下方且 Tower 标签右侧。在 XAML 窗格中，将此组合框的 Name 属性更改为 towerNames。

- 11. 向窗体添加 CheckBox 控件。将其放置在 lastName 文本框下方且 towerNames 组合框右侧。在 XAML 窗格中，将复选框的 Name 属性更改为 isCaptain，并将此复选框显示的文本更改为 Captain。

- 12. 向窗体添加第四个 Label 控件，并将其放置在 Tower 标签下方。在 XAML 窗格中，将此标签的文本更改为 Member Since。

- 13. 在工具箱中，展开 Controls 部分。向窗体添加 DatePicker 控件，并将其放置在 towerNames 组合框下方。将此控件的 Name 属性更改为 memberSince。

- 14. 从工具箱的 Controls 部分向窗体添加 GroupBox 控件，并将其放置在 Member Since 标签下方。在 XAML 窗格中，将组框的 Name 属性更改为 yearsExperience，并将 Header 属性更改为 Experience。Header 属性会更改窗体上组框显示的标签。将 Height 属性设置为 200。

- 15. 向窗体添加 StackPanel 控件。在 XAML 窗格中，将此控件的 Margin 属性设置为 "0,0,0,0"。除 Name 属性外，删除所有其他属性的值。StackPanel 控件的代码应如下所示：

```
<StackPanel Margin="0,0,0,0" Name="stackPanel1" />
```

- 16. 在 XAML 窗格中，更改 yearsExperience GroupBox 控件的定义并删除 <Grid></Grid> 元素。将 StackPanel 控件的定义移动到 GroupBox 控件的 XAML 代码中，如下所示：

```
<GroupBox Header="Experience" ... Name="yearsExperience" ... >
  <StackPanel Name="stackPanel1" Margin="0,0,0,0" Name="stackPanel1" />
</GroupBox>
```

- 17. 向窗体添加 RadioButton 控件，并将其放置在 StackPanel 控件内部的顶部。向 StackPanel 控件添加三个更多 RadioButton 控件。它们应自动垂直排列。

- 18. 在 XAML 窗格中，更改每个单选按钮的 Name 属性及其在 Content 属性中显示的文本，如下面加粗所示：

```
<GroupBox ...>
  <StackPanel ...>
    <RadioButton ... Content="Up to 1 year" ... Name="novice" ... />
    <RadioButton ... Content="1 to 4 years" ... Name="intermediate" ... />
    <RadioButton ... Content="5 to 9 years" ... Name="experienced" ... />
    <RadioButton ... Content="10 or more years" ... Name="accomplished" ... />
  </StackPanel>
</GroupBox>
```

- 19. 向窗体添加 ListBox 控件，并将其放置在 GroupBox 控件的右侧。在 XAML 窗格中，将列表框的 Name 属性更改为 methods。

- 20. 向窗体添加 Button 控件，并将其放置在窗体底部左下方、GroupBox 控件下方附近。在 XAML 窗格中，将此按钮的 Name 属性更改为 add，并将 Content 属性显示的文本更改为 Add。

- 21. 向窗体添加另一个 Button 控件，并将其放置在底部 Add 按钮的右侧附近。在 XAML 窗格中，将此按钮的 Name 属性更改为 clear，并将 Content 属性显示的文本更改为 Clear。

您现在已将所有所需控件添加到窗体。下一步是整理布局。下表列出了应分配给每个控件的布局属性和值。在设计视图窗口中，依次单击每个控件，然后使用“属性”窗口进行这些更改。控件的边距和对齐方式旨在使用户调整窗体大小时保持控件位置不变。另请注意，为单选按钮指定的边距值是相对于包含它们的 StackPanel 控件中每个前一项的；第一个单选按钮距 StackPanel 控件顶部 10 个单位，其余单选按钮之间垂直方向间隔 20 个单位。

