

## SelectedItem 属性

当用户在 ListBox 中选择一个项目时，该项目将存储在 ListBox 的 SelectedItem 属性中。例如，假设一个应用程序有一个名为 fruitListBox 的 ListBox 控件和一个名为 selectedFruit 的字符串变量。fruitListBox 控件包含项目 Apples、Pears 和 Bananas。如果用户选择了 Pears，则以下语句将字符串 "Pears" 赋值给变量 selectedFruit：

```
selectedFruit = fruitListBox.SelectedItem.ToString();
```

请注意，必须调用 SelectedItem 属性的 ToString 方法才能以字符串形式检索值。

## 确定是否选择了项目

如果在 ListBox 中未选择任何项目时尝试获取 ListBox 的 SelectedItem 属性的值，将发生异常。因此，在读取 SelectedItem 属性之前，应始终确保已选择一个项目。可以使用 SelectedIndex 属性来实现此目的。

存储在 ListBox 中的每个项目都有一个索引。索引只是一个标识项目在 ListBox 中位置的数字。第一个项目的索引为 0，下一个项目的索引为 1，依此类推。最后一个索引值为 n – 1，其中 n 是 ListBox 中的项目数。当用户在 ListBox 中选择一个项目时，该项目的索引将存储在 ListBox 的 SelectedIndex 属性中。如果 ListBox 中未选择任何项目，则 SelectedIndex 属性设置为 -1。

可以使用 SelectedIndex 属性，在尝试获取 SelectedItem 属性的值之前，确保 ListBox 中已选择一个项目。只需在尝试读取 SelectedItem 属性之前，确保 SelectedIndex 属性未设置为 -1 即可。以下是示例：

```
if (fruitListBox.SelectedIndex != -1)
{
    selectedFruit = fruitListBox.SelectedItem.ToString();
}
```

在教程 4-6 中，你将创建一个允许用户从 ListBox 控件中选择项目的应用程序。

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_275_0.png)

## 教程 4-6：创建时区应用程序

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_275_1.png)

视频笔记
教程 4-6：
创建
时区
应用程序

在本教程中，你将创建一个允许用户从 ListBox 控件中选择城市的应用程序。当用户单击按钮时，应用程序将显示该城市的时区名称。图 4-33 显示了应用程序的窗体，其中包含所有控件的名称。

- **步骤 1：** 启动 Visual Studio 并开始一个名为 Time Zone 的新 Windows 窗体应用程序项目。

- **步骤 2：** 按图 4-33 所示设置应用程序的窗体。请注意，窗体的 Text 属性设置为 Time Zone。图中显示了控件的名称。在将每个控件放置到窗体上时，请参考表 4-9 了解相关属性设置。

## 图 4-33 时区窗体

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_276_0.png)

## 表 4-9 控件属性设置

| 控件名称 | 控件类型 | 属性设置 |
| :--- | :--- | :--- |
| promptLabel | Label | Text: 选择一个城市，我将为你提供时区。 |
| cityListBox | ListBox | Items: Denver Honolulu Minneapolis New York San Francisco |
| outputDescriptionLabel | Label | Text: 时区： |
| timeZoneLabel | Label | AutoSize: False BorderStyle: FixedSingle Text: (Text 属性的内容已删除。) TextAlign: MiddleCenter |
| okButton | Button | Text: OK |
| exitButton | Button | Text: Exit |

步骤 3：在使用控件设置好窗体后，可以为按钮控件创建 Click 事件处理程序。在本教程结束时，程序 4-6 显示了窗体的完整代码。编写事件处理程序时，将被指导参考程序 4-6。

在设计器中，双击 okButton 控件。这将打开代码编辑器，你将看到一个名为 okButton_Click 的空事件处理程序。通过键入程序 4-6 中第 22–53 行显示的代码来完成 okButton_Click 事件处理程序。让我们仔细看看代码：

第 22 行：此行声明一个名为 city 的字符串变量。它用于保存用户从 ListBox 中选择的城市名称。

第 24 行：此 If 语句确定用户是否在 cityListBox 控件中选择了一个项目。如果选择了项目，则控件的 SelectedIndex 属性设置为项目的索引（值为 0 或更大），程序继续执行到第 26 行。如果未选择任何项目，则控件的 SelectedIndex 属性设置为 -1，程序跳转到第 49 行的 else 子句。第 27 行：此语句从 ListBox 中获取选定的项目并将其赋值给 city 变量。第 30 行：此 switch 语句测试 city 变量，并根据变量的值分支到其中一个 case 语句：

- 如果 city 变量等于 "Honolulu"，程序跳转到第 32 行的 case 语句。
- 如果 city 变量等于 "San Francisco"，程序跳转到第 35 行的 case 语句。
- 如果 city 变量等于 "Denver"，程序跳转到第 38 行的 case 语句。
- 如果 city 变量等于 "Minneapolis"，程序跳转到第 41 行的 case 语句。
- 如果 city 变量等于 "New York"，程序跳转到第 44 行的 case 语句。

**步骤 4：** 将视图切换回设计器并双击 exitButton 控件。在代码编辑器中，你将看到一个名为 exitButton_Click 的空事件处理程序。通过键入程序 4-6 中第 58–59 行显示的代码来完成 exitButton_Click 事件处理程序。

**步骤 5：** 保存项目并运行应用程序。在 ListBox 控件中选择一个城市，然后单击 OK 按钮以查看其时区。测试每个城市，完成后，单击 Exit 按钮，窗体应关闭。

## 程序 4-6 时区应用程序的完整 Form1 代码

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 namespace Time_Zone
12 {
13 public partial class Form1 : Form
14 {
15 public Form1()
16 {
17 InitializeComponent();
18 }
19
20 private void okButton_Click(object sender, EventArgs e)
21 {
22 string city; // To hold the name of a city
23
24 if (cityListBox.SelectedIndex != -1)
25 {
26 // Get the selected item.
27 city = cityListBox.SelectedItem.ToString();
// Determine the time zone.
switch (city)
{
    case "Honolulu":
        timeZoneLabel.Text = "Hawaii-Aleutian";
        break;
    case "San Francisco":
        timeZoneLabel.Text = "Pacific";
        break;
    case "Denver":
        timeZoneLabel.Text = "Mountain";
        break;
    case "Minneapolis":
        timeZoneLabel.Text = "Central";
        break;
    case "New York":
        timeZoneLabel.Text = "Eastern";
        break;
    }
}
else
{
    // No city was selected.
    MessageBox.Show("Select a city.");
}
}
private void exitButton_Click(object sender, EventArgs e)
{
    // Close the form.
    this.Close();
}
}
```

## 检查点

- 4.30 如何使用“属性”窗口向 ListBox 控件添加项目？
- 4.31 如何获取 ListBox 中选定的项目？
- 4.32 如何确定 ListBox 中是否已选择某个项目？

## 关键词

- ! 运算符
- && 运算符
- || 运算符
- bool 数据类型
- 布尔表达式
- 复选框
- CheckBox 控件
- Checked 属性
- CheckedChanged 事件
- 有条件执行
- 控制结构
- decimal.TryParse 方法
- 决策结构
- double.TryParse 方法
- 双备选决策结构
- 标志
- if-else 语句
- if-else-if 语句
- 索引
- 输入验证
- int.TryParse 方法
- Items 属性
- ListBox 控件
- 逻辑 AND 运算符
- 逻辑 NOT 运算符
- 逻辑运算符
- 逻辑 OR 运算符
- 多备选决策结构
- 互斥选择
- 嵌套决策结构
- out 关键字
- 输出变量
- 单选按钮
- RadioButton 控件
- 关系运算符
- SelectedIndex 属性
- SelectedItem 属性
- 选择结构
- 顺序结构
- 短路求值
- 单备选决策结构
- switch 语句
- TryParse 方法

## 复习问题

### 选择题

- 1. ______ 结构仅在特定情况下执行一组语句。
   - a. 顺序
   - b. 情境
   - c. 决策
   - d. 布尔

- 2. ______ 结构提供一条备选执行路径。
   - a. 顺序
   - b. 单备选决策
   - c. 单路径备选
   - d. 单执行决策

- 3. ______ 表达式的值为 true 或 false。
   - a. 二进制
   - b. 决策
   - c. 无条件
   - d. 布尔

- 4. ______ 运算符是一元运算符。
   - a. >
   - b. <
   - c. &&
   - d. !

