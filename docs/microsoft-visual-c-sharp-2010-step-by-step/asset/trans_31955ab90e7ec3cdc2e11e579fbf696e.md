

| 控件 | 属性 | 值 |
| --- | --- | --- |
| label1 | Height | 28 |
| | Margin | 29, 25, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |
| firstName | Height | 23 |
| | Margin | 121, 25, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 175 |
| label2 | Height | 28 |
| | Margin | 305, 25, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |
| lastName | Height | 23 |
| | Margin | 380, 25, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 175 |
| label3 | Height | 28 |
| | Margin | 29, 72, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |
| towerNames | Height | 23 |
| | Margin | 121, 72, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 275 |
| isCaptain | Height | 23 |
| | Margin | 420, 72, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| label4 | Width | 75 |
| label4 | Height | 28 |
| label4 | Margin | 29, 134, 0, 0 |
| label4 | VerticalAlignment | Top |
| label4 | HorizontalAlignment | Left |
| memberSince | Width | 90 |
| memberSince | Height | 23 |
| memberSince | Margin | 121, 134, 0, 0 |
| memberSince | VerticalAlignment | Top |
| memberSince | HorizontalAlignment | Left |
| yearsExperience | Width | 275 |
| yearsExperience | Height | 200 |
| yearsExperience | Margin | 29, 174, 0, 0 |
| yearsExperience | VerticalAlignment | Top |
| yearsExperience | HorizontalAlignment | Left |
| stackPanel1 | Width | 258 |
| stackPanel1 | Margin | 0, 0, 0, 0 |
| novice | Height | 16 |
| novice | Margin | 0, 10, 0, 0 |
| novice | Width | 120 |
| intermediate | Height | 16 |
| intermediate | Margin | 0, 20, 0, 0 |
| intermediate | Width | 120 |
| experienced | Height | 16 |
| experienced | Margin | 0, 20, 0, 0 |
| experienced | Width | 120 |
| accomplished | Height | 16 |
| accomplished | Margin | 0, 20, 0, 0 |
| accomplished | Width | 120 |
| methods | Height | 200 |
| methods | Margin | 310, 174, 0, 0 |
| methods | VerticalAlignment | Top |
| methods | HorizontalAlignment | Left |
| methods | Width | 245 |
| add | Height | 23 |
| | Margin | 188, 388, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |
| clear | Height | 23 |
| | Margin | 313, 388, 0, 0 |
| | VerticalAlignment | Top |
| | HorizontalAlignment | Left |
| | Width | 75 |

作为收尾工作，您接下来将为控件应用样式。您可以对按钮和文本框等控件使用 bellRingersStyle 样式，但标签、组合框、组框和单选按钮可能不应显示在灰色背景上。

## 为控件应用样式并测试窗体

- 1. 在 XAML 窗格中，将以下代码中以粗体显示的 bellRingersFontStyle 样式添加到 <Window.Resources> 元素。保留现有的 bellRingersStyle 样式。请注意，此新样式仅更改字体。

```
<Window.Resources>
<Style x:Key="bellRingersFontStyle" TargetType="Control">
    <Setter Property="FontFamily" Value="Comic Sans MS"/>
</Style>
<Style x:Key="bellRingersStyle" TargetType="Control">
</Style>
</Window.Resources>
```

- 2. 在窗体上，单击显示文本 "First Name" 的 label1 标签控件。在“属性”窗口中，找到此控件的 Style 属性。单击该属性值显示的 Resource... 标签。窗体中可用作资源的样式列表将如下图所示出现。

![](img/463ad6792591f4a313df4fe3bda5f9d3_495_0.png)

- 3. 验证列表框右下角的下拉列表已设置为 Static，然后双击 bellRingersFontStyle。

- 4. 在 XAML 窗格中，验证 bellRingersFontStyle 样式已应用到 label1 控件，如下面以粗体显示：

```
<Label Content="First Name" ... Style="{StaticResource bellRingersFontStyle}"/>
```

- 5. 将相同的样式应用到以下控件。您可以使用属性资源编辑器，也可以通过编辑 XAML 定义手动将样式添加到每个控件：
  - label2
  - label3
  - isCaptain
  - towerNames
  - label4
  - yearsExperience
  - methods

> 注意 将样式应用到 yearsExperience 组框和 methods 列表框后，这些控件中显示的项目将自动使用该样式。

- 6. 将 bellRingersStyle 样式应用到以下控件：
  - firstName
  - lastName
  - add
  - clear

- 7. 在“调试”菜单上，单击“启动但不调试”。窗体运行后，应如下图所示：

![](img/463ad6792591f4a313df4fe3bda5f9d3_496_0.png)

请注意，methods 列表框当前为空。您将在后续练习中添加代码对其进行填充。

- 8. 单击 Tower 组合框中的下拉箭头。塔列表当前为空。同样，您将在后续练习中编写代码来填充此组合框。

- 9. 关闭窗体，然后返回到 Visual Studio 2010。

## 动态更改属性

您一直在使用“设计视图”窗口、“属性”窗口和 XAML 窗格来静态设置属性。窗体运行时，将每个控件的值重置为初始默认值会很有用。为此，您需要编写一些代码（终于要写代码了）。在以下练习中，您将创建一个名为 Reset 的私有方法。稍后，您将在窗体首次启动时以及用户单击 Clear 按钮时调用 Reset 方法。

> 创建 Reset 方法

- 1. 在“设计视图”窗口中，右键单击窗体，然后单击“查看代码”。代码和文本编辑器窗口将打开并显示 MainWindow.xaml.cs 文件，以便您可以向窗体添加 C# 代码。

- 2. 将以下以粗体显示的 Reset 方法添加到 MainWindow 类：

```
public partial class MainWindow : Window
{
    ...
    public void Reset()
    {
        firstName.Text = String.Empty;
        lastName.Text = String.Empty;
    }
}
```

此方法中的这两条语句通过向 firstName 和 lastName 文本框的 Text 属性分配空字符串，确保它们为空。

您还需要初始化窗体上其余控件的属性，并填充 towerNames 组合框和 methods 列表框。

如果您记得，towerName 组合框将包含 Midlands 地区所有钟楼的列表。此信息通常存储在数据库中，您将编写代码来检索塔列表并填充 ComboBox。对于此示例，应用程序将使用硬编码集合。ComboBox 具有一个名为 Items 的属性，其中包含要显示的数据列表。

- 3. 将以下名为 towers 的字符串数组（以粗体显示）添加到 MainWindow 类中，其中包含硬编码的塔名称列表：

```
public partial class MainWindow : Window
{
    private string[] towers = { "Great Shevington", "Little Mudford",
        "Upper Guntrée", "Dowley Hatch" };
    ...
}
```

- 4. 将以下以粗体显示的语句添加到 Reset 方法的末尾。此代码清除 towerNames 组合框（这一点很重要，否则列表中可能会出现许多重复值），并添加 towers 数组中找到的塔。组合框包含一个名为 Items 的属性，其中包含要显示的项集合。foreach 循环后面的语句会使第一个塔显示为默认值：

```
public void Reset()
{
    ...
    towerNames.Items.Clear();
    foreach (string towerName in towers)
    {
        towerNames.Items.Add(towerName);
    }
    towerNames.Text = towerNames.Items[0] as string;
}
```

注意 您也可以在设计时在组合框的 XAML 描述中指定硬编码值，如下所示：

```
<ComboBox Text="OwnerNames">
<ComboBox.Items>
<ComboBoxItem>
Great Shevington
</ComboBoxItem>
<ComboBoxItem>
Little Mudford
</ComboBoxItem>
<ComboBoxItem>
Upper Gumtree
</ComboBoxItem>
<ComboBoxItem>
Downley Hatch
</ComboBoxItem>
</ComboBox.Items>
</ComboBox>
```

- 5. 您必须使用一组敲钟方法填充 methods 列表框。与组合框一样，列表框具有一个名为 Items 的属性，其中包含要显示的值集合。同样，与 ComboBox 一样，它可以从数据库填充。但是，与之前一样，您可能需要为此示例提供一些硬编码值。将以下以粗体显示的字符串数组（其中包含方法列表）添加到 MainWindow 类中：

```
public partial class MainWindow : Window
{
    ...
    private string[] ringingMethods = { "Plain Bob", "Reverse Canterbury",
    "Grandsire", "Stedman", "Kent Treble Bob", "Old Oxford Delight",
    "Winchendon Place", "Norwich Surprise", "Crayford Little Court" };
    ...
}
```

- 6. 为了使用户能够指定成员可以敲响的方法，methods 列表框应显示复选框列表，而不是普通文本字符串。借助 WPF 模型的灵活性，您可以为列表框和组合框等控件指定不同类型的内容。将以下以粗体显示的代码添加到 Reset 方法，以使用 ringingMethods 数组中的方法填充 methods 列表框。请注意，这次每个项都是一个复选框。您可以通过设置其 Content 属性来指定复选框显示的文本，并可以通过设置 Margin 属性来指定列表中项之间的间距；此代码在每个项后插入 10 个单位的间距：

```
public void Reset()
{
    ...
    methods.Items.Clear();
```

