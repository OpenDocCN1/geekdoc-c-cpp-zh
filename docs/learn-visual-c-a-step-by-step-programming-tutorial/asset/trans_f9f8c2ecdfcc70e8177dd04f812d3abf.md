

## NumericUpDown 控件

### 在工具箱中：

![](img/da3db8c23c9184c7b36b2733f0aad18a_434_0.png)

### 在窗体上（默认属性）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_434_1.png)

NumericUpDown 控件用于获取数字输入。它看起来像一个带有两个小箭头的文本框控件。单击箭头会更改显示的值，该值范围从指定的最小值到指定的最大值。如果需要，用户甚至可以键入值。此类控件可用于提供月份中的日期，或在某些 Windows 多媒体应用程序中用作音量控件。

### NumericUpDown 属性：

- **名称**：获取或设置数字上下控件的名称（数字上下控件名称的三字母前缀为 nud）。
- **BackColor**：获取或设置数字上下控件的背景颜色。
- **BorderStyle**：获取或设置上下控件的边框样式。
- **Font**：获取或设置字体名称、样式和大小。
- **ForeColor**：获取或设置文本或图形的颜色。
- **Increment**：获取或设置单击上或下按钮时递增或递减上下控件的值。
- **Maximum**：获取或设置上下控件的最大值。
- **Minimum**：获取或设置上下控件的最小值。
- **ReadOnly**：获取或设置一个值，指示文本是否只能通过使用上或下按钮来更改。
- **TextAlign**：获取或设置数字上下控件中文本的对齐方式。
- **Value**：获取或设置分配给上下控件的值。

### NumericUpDown 方法：

- **DownButton**：递减上下控件的值。
- **UpButton**：递增上下控件的值。

### NumericUpDown 事件：

- **Leave**：当上下控件失去焦点时发生。
- **ValueChanged**：以某种方式更改了 Value 属性时发生（数字上下控件的默认事件）。

Value 属性可以通过单击任一箭头更改，或者可选地通过键入值来更改。如果使用箭头，值将始终介于 Minimum 和 Maximum 之间。如果用户可以键入值，则无法控制键入的值。但是，一旦控件失去焦点，键入的值将与 Minimum 和 Maximum 进行比较并进行任何调整。因此，如果允许键入的值，请仅在 Leave 事件中检查 Value 属性。

### NumericUpDown 控件的典型用法：

- 设置 Name、Minimum 和 Maximum 属性。初始化 Value 属性。确定 ReadOnly 的值。
- 监视 ValueChanged（或 Leave）事件以检测 Value 的变化。
- 你可能还想更改 Font、BackColor 和 ForeColor 属性。

## DomainUpDown 控件

### 在工具箱中：

![](img/da3db8c23c9184c7b36b2733f0aad18a_438_0.png)

### 在窗体上（默认属性）：

![](img/da3db8c23c9184c7b36b2733f0aad18a_438_1.png)

**DomainUpDown** 控件在外观上与 NumericUpDown 控件类似。区别在于 DomainUpDown 控件显示一系列字符串项（而非数字）作为潜在选择。它很像一个没有下拉列表的单行 ComboBox 控件。你会发现它共享许多 ComboBox 的属性。DomainUpDown 控件通常用于相对较小的列表。用法示例包括为通讯录选择美国州份、为日历输入选择月份或从短列表中选择名称。

### DomainUpDown 属性：

| 属性 | 说明 |
| :--- | :--- |
| Name | 获取或设置域上下控件的名称（域上下控件名称的三字母前缀为 **dud**）。 |
| BackColor | 获取或设置域上下控件的背景颜色。 |
| Font | 获取或设置字体名称、样式和大小。 |
| ForeColor | 获取或设置文本的颜色。 |
| Items | 获取域上下控件的 Items 对象。 |
| ReadOnly | 获取或设置一个值，指示文本是否只能通过使用上或下按钮来更改。 |
| SelectedIndex | 获取或设置当前选定项的从零开始的索引。 |
| SelectedItem | 获取或设置基于选定项索引值的选定项。 |
| Sorted | 获取或设置一个值，指示项是否按字母顺序排序。 |
| Text | 获取或设置上下控件中显示的文本。 |
| TextAlign | 获取或设置上下控件中文本的对齐方式。 |
| Wrap | 获取或设置一个值，指示如果用户继续超过列表末尾，项列表是否继续到第一个或最后一个项。 |

### DomainUpDown 方法：

| 方法 | 说明 |
| :--- | :--- |
| DownButton | 显示控件中的下一项。 |
| UpButton | 显示控件中的上一项。 |

### DomainUpDown 事件：

| KeyPress | 当域上下控件拥有焦点时按下按键时发生。 |
| Leave | 当控件失去焦点时发生。 |
| SelectedItemChanged | 当 SelectedItem 属性更改时发生（域上下控件的默认事件）。 |
| TextChanged | 当 Text 属性更改时发生。 |

与 ListBox 和 ComboBox 控件一样，Items 对象提供了控件中包含的内容以及如何从控件添加/删除信息的详细信息。名为 **dudExample** 的上下控件中的第一项是：**dudExample.Items.Item[0]**

列表中的最后一项是：

```
dudExample.Items.Item[dudExample.Items.Count - 1]
```

Items 可以在设计时或在代码中添加。要在设计模式下添加项，请单击 Items 属性，然后单击出现的省略号。将显示一个对话框控件，允许每行输入一项。完成后单击确定。

要在代码中添加项，请使用 **Add** 方法，要删除项，请使用 **Remove** 或 **RemoveAt** 方法，要清除它，请使用 **Clear** 方法。对于我们的示例：

```
Add Item:                 dudExample.Items.Add(StringToAdd)
Delete Item:              dudExample.Items.Remove(ItemToRemove)
                          dudExample.Items.RemoveAt(IndexOfItemToRemove)
Clear list box:           dudExample.Items.Clear
```

### DomainUpDown 控件的典型用法：

- 设置 **Name** 属性，确定 **ReadOnly** 是否应为 True，并填充 **Items** 对象（通常在窗体 **Load** 方法中）。
- 监视 **SelectedItemChanged**（或 **TextChanged**）事件以进行单个选择。
- 读取 **Text** 属性以标识选择。
- 与往常一样，你可能还想更改 **Font**、**BackColor** 和 **ForeColor** 属性。

## 日期输入设备

- 1. 启动新项目。在此项目中，我们将使用 NumericUpDown 控件，并与 DomainUpDown 控件配合使用，以选择年份中的月份和日期。

- 2. 在窗体上放置一个 NumericUpDown 控件、一个 DomainUpDown 控件和一个 Label 控件。窗体

![](img/da3db8c23c9184c7b36b2733f0aad18a_442_0.png)

应类似于此：

- 3. 设置这些属性：

**Form1：**

| 属性 | 值 |
|---|---|
| Name | frmDate |
| FormBorderStyle | FixedSingle |
| StartPosition | CenterScreen |
| Text | Date Input |

**domainUpDown1：**

| 属性 | 值 |
|---|---|
| Name | dudMonth |
| BackColor | White |
| Font Size | 14 |
| ReadOnly | True |
| Text | December |
| Wrap | True |

**numericUpDown1：**

| 属性 | 值 |
|---|---|
| Name | nudDay |
| BackColor | White |
| Font Size | 14 |
| Maximum | 31 |
| Minimum | 1 |
| ReadOnly | True |
| TextAlign | Center |
| Value | 1 |

**label1：**

| Name | lblDate |
|---|---|
| Font Size | 12 |
| Text | [Blank] |

![](img/da3db8c23c9184c7b36b2733f0aad18a_443_0.png)

完成后，窗体应如下所示：

无法看到标签控件。

- 4. 在 frmDate Load 方法中使用此代码，使用月份名称填充控件：private void frmDate_Load(object sender, EventArgs e) {

```
dudMonth.Items.Add(" January");
dudMonth.Items.Add("February");
dudMonth.Items.Add("March");
dudMonth.Items.Add("April");
dudMonth.Items.Add("May");
dudMonth.Items.Add("June");
dudMonth.Items.Add("July");
dudMonth.Items.Add("August");
dudMonth.Items.Add("September");
dudMonth.Items.Add("October");
dudMonth.Items.Add("November");
dudMonth.Items.Add("December");
dudMonth.SelectedIndex = 0;
}
```

- 5. 在 dudMonth SelectedItemChanged 事件中使用此代码，以便在月份更改时更新日期：private void dudMonth_SelectedItemChanged(object sender, EventArgs e) {

```
lblDate.Text = dudMonth.Text + " " + nudDay.Value.ToString(); }
```

- 6. 在 nudDay ValueChanged 事件中使用此代码，以便在日期更改时更新日期：private void nudDay_ValueChanged(object sender, EventArgs e) {

```
lblDate.Text = dudMonth.Text + " " + nudDay.Value.ToString(); }
```

