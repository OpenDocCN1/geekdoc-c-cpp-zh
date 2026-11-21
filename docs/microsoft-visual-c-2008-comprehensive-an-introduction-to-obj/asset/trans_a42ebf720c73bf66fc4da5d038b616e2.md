

## TWO TRUTHS AND A LIE: USING A LinkLabel

- 1. LinkLabel 类似于 Label 的子类，并提供将用户链接到其他来源的附加功能。
- 2. 控件的默认事件是指在 IDE 中设计项目时双击控件时自动创建其框架的方法。用户在运行中的应用程序中遇到控件时，最可能期望生成此事件。
- 3. 创建 LinkLabel 时，它显示为斜体下划线文本，当将鼠标指针移到 LinkLabel 上方时，指针会变为沙漏形状。

## ADDING COLOR TO A FORM

Color 类包含大量可与控件一起使用的预定义颜色（参见表 11-5）。

> 注意：Color 还允许您创建自定义颜色。如果表 11-5 中没有颜色符合您的需求，请在 Visual Studio 帮助中搜索“自定义颜色”以获取更多信息。

| AliceBlue | Chocolate | DarkOrchid | Fuchsia |
|---|---|---|---|
| AntiqueWhite | Coral | DarkRed | Gainsboro |
| Aqua | CornflowerBlue | DarkSalmon | GhostWhite |
| Aquamarine | Cornsilk | DarkSeaGreen | Gold |
| Azure | Crimson | DarkSlateBlue | Goldenrod |
| Beige | Cyan | DarkSlateGray | Gray |
| Bisque | DarkBlue | DarkTurquoise | Green |
| Black | DarkCyan | DarkViolet | GreenYellow |
| BlanchedAlmond | DarkGoldenrod | DeepPink | Honeydew |
| Blue | DarkGray | DeepSkyBlue | HotPink |
| BlueViolet | DarkGreen | DimGray | IndianRed |
| Brown | DarkKhaki | DodgerBlue | Indigo |
| BurlyWood | DarkMagenta | Firebrick | Ivory |
| CadetBlue | DarkOliveGreen | FloralWhite | Khaki |
| Chartreuse | DarkOrange | ForestGreen | Lavender |
| LavenderBlush | MediumAquamarine | PaleGoldenrod | SkyBlue |
| LawnGreen | MediumBlue | PaleGreen | SlateBlue |
| LemonChiffon | MediumOrchid | PaleTurquoise | SlateGray |
| LightBlue | MediumPurple | PaleVioletRed | Snow |
| LightCoral | MediumSeaGreen | PapayaWhip | SpringGreen |
| LightCyan | MediumSlateBlue | PeachPuff | SteelBlue |
| LightGoldenrodYellow | MediumSpringGreen | Peru | Tan |
| LightGray | MediumTurquoise | Pink | Teal |
| LightGreen | MediumVioletRed | Plum | Thistle |
| LightPink | MidnightBlue | PowderBlue | Tomato |
| LightSalmon | MintCream | Purple | Transparent |
| LightSeaGreen | MistyRose | Red | Turquoise |
| LightSkyBlue | Moccasin | RosyBrown | Violet |
| LightSlateGray | NavajoWhite | RoyalBlue | Wheat |
| LightSteelBlue | Navy | SaddleBrown | White |
| LightYellow | OldLace | Salmon | WhiteSmoke |
| Lime | Olive | SandyBrown | Yellow |
| LimeGreen | OliveDrab | SeaGreen | YellowGreen |
| Linen | Orange | SeaShell | |
| Magenta | OrangeRed | Sienna | |
| Maroon | Orchid | Silver | |

表 11-5 颜色属性

在设计窗体时，您可以从 IDE 属性列表中 BackColor 和 ForeColor 属性旁边的列表中选择颜色。创建的语句将类似于以下内容：

```
this.label1.BackColor = System.Drawing.Color.Blue;
this.label1.ForeColor = System.Drawing.Color.Gold;
```

> 注意 如果在文件顶部添加 using System.Drawing;，则可以消除前面几行中的引用，并简单地将颜色称为 Color.Blue 和 Color.Gold。

> 注意 为了在准备简历或大多数其他商务文档时获得专业外观的结果，商务高管建议您只使用一两种字体和颜色，尽管您的文字处理程序允许进行许多此类选择。在设计交互式 GUI 应用程序时也是如此。尽管有许多字体和颜色可用，但您可能应该在单个项目中只使用几种选择。

## TWO TRUTHS AND A LIE: ADDING COLOR TO A FORM

- 1. 因为 C# 中的颜色选择有限，因此许多 GUI 应用程序需要创建自定义颜色。
- 2. 在设计窗体时，颜色选择会出现在 IDE 属性列表中 BackColor 和 ForeColor 属性旁边的列表中。
- 3. C# 中粉色的完整名称是 System.Drawing.Color.Pink。

此表列出了陈述 #1。Color 类包含大量可与控件一起使用的预定义颜色。

## USING CHECKBOX AND RADIOBUTTON OBJECTS

在第 10 章中，您将 Button 对象放置在窗体上。Button 类派生自 ButtonBase 类。ButtonBase 类还有另外两个后代：CheckBox 和 RadioButton。

CheckBox 对象是用户可以单击以选择或取消选择选项的 GUI 小部件。当窗体包含多个 CheckBox 时，任何数量的 CheckBox 可以同时被选中或取消选中。RadioButton 与 CheckBox 类似，只不过当它们放置在窗体上时，一次只能选择一个 RadioButton——选择任何 RadioButton 都会自动取消选择其他 RadioButton。表 11-6 包含常用的 CheckBox 属性以及在 IDE 中双击 CheckBox 时生成方法框架的默认事件。表 11-7 包含 RadioButton 的属性和默认事件。

| 属性或方法 | 说明 |
|---|---|
| Checked | 指示 CheckBox 是否被选中 |
| CheckState | 指示 CheckBox 是否被选中，并带有 CheckState 枚举的值（Checked、Unchecked 或 Indeterminate） |
| Text | 显示在 CheckBox 右侧的文本 |
| CheckedChanged() | 当 Checked 属性更改时生成的默认事件 |

表 11-6 常用的 CheckBox 属性和默认事件

> 注意 如果在 ButtonBase 对象的 Text 属性值中某个字母前加上和号 (&)，则该字母充当访问键。例如，如果 Button 的文本定义为 &Press，则键入 Alt + P 的效果与单击 Button 相同。访问键也称为热键。

| 属性或方法 | 说明 |
|---|---|
| Checked | 指示 `RadioButton` 是否被选中 |
| Text | 显示在 `RadioButton` 右侧的文本 |
| CheckedChanged() | 当 `Checked` 属性更改时生成的默认事件 |

表 11-7 常用的 `RadioButton` 属性和默认事件

> 您可以通过使用 `GroupBox` 或 `Panel` 在窗体上放置多组 `RadioButtons`。例如，如果在窗体上放置多个 `GroupBox` 控件，并在每个 `GroupBox` 中放置多个 `RadioButtons`，那么任何时候都可以从每个 `GroupBox` 中选择一个 `RadioButton`；换句话说，每个 `GroupBox` 独立运行。您将在本章后面了解更多有关 `GroupBoxes` 和 `Panels` 的信息。

图 11-10 显示了一个包含多个 `Labels`、四个 `CheckBox` 对象和三个 `RadioButton` 对象的 `Form` 示例。使用 `CheckBoxes` 显示披萨配料选择很合理，因为用户可能会选择多种配料。但是，外送、自取和在店用餐的选项是互斥的，因此使用 `RadioButton` 对象来呈现。

![](img/eb7f478c8faf5839c481ed4df6f56c8b_510_0.png)

图 11-10 带有 `Labels`、`CheckBoxes` 和 `RadioButtons` 的 `Form`

当将 `CheckBox` 和 `RadioButton` 对象添加到窗体时，它们会自动使用与 `Buttons` 和 `Labels` 相同的命名约定进行命名。也就是说，第一个 `CheckBox` 默认名为 `checkBox1`，第二个名为 `checkBox2`，以此类推。使用 `Properties` 列表，您可以分配更有意义的名称，例如 `sausageCheckBox` 和 pepperoniCheckBox。适当命名对象可以使您的代码更易于他人理解，并使您的编程工作更加容易。

CheckBox 和 RadioButton 对象都具有一个值为 true 或 false 的 Checked 属性。例如，如果您创建一个名为 sausageCheckBox 的 CheckBox，并且希望在用户选中该框时向 pizzaPrice 值添加 $1.00，则可以编写以下内容：

```
if (sausageCheckBox.Checked)
    pizzaPrice = pizzaPrice + 1.00;
```

CheckBox 和 RadioButton 对象还具有一个 CheckedChanged() 方法，当用户单击任何 CheckBox 或 RadioButton 时会调用该方法。

假设披萨的总价应根据用户的选择进行更改。在此示例中，披萨的基础价格为 $12.00，每种选定的配料添加 $1.25。您可以为披萨的 BASE_PRICE 和 TOPPING_PRICE 声明常量，并声明一个初始化为披萨基础价格的变量，如下所示：

```
private const double BASE_PRICE = 12.00;
private const double TOPPING_PRICE = 1.25;
private double price = BASE_PRICE;
```

图 11-11 显示了您将添加到应用程序 Form.cs 文件中的一些代码。sausageCheckBox_CheckedChanged() 方法更改披萨价格。方法中的阴影语句由程序员编写；未阴影的语句由 IDE 生成。如果因为 sausageCheckBox 被选中而发生更改，则将 TOPPING_PRICE 添加到价格中。如果对 checkBox 的更改是取消选中它，则从价格中减去 TOPPING_PRICE。无论哪种情况，都会更改 Label 的 Text 属性以反映新价格。图 11-12 显示了用户选中一个框、选中另一个框，然后取消选中一个框后的窗体。图 11-13 显示了完整的 Form.cs 文件。

```
private void sausageCheckBox_CheckedChanged(object sender, EventArgs e)
{
    if (sausageCheckBox.Checked)
        price += TOPPING_PRICE;
    else
        price -= TOPPING_PRICE;
    totalLabel.Text = "Total is " + price.ToString("C");
}
```

图 11-11 sausageCheckBox_CheckedChanged() 方法

