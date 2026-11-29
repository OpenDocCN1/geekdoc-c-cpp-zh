

```
11 = Bold and Italic
01 = Bold
10 = Italic
```

这是一个简单示例。当我们考虑到有五个 FontStyle 值（Bold、Italic、Regular、Strikeout 和 Underline），从而产生 16 种 FontStyle 组合时，使用按位运算符组合 FontStyle 值的优势就更加明显了。使用按位运算符组合字体样式大大减少了检查所有可能字体组合所需的代码量。

在图 14.26 中，我们需要设置 FontStyle，使得如果文本原本不是粗体，则显示为粗体，反之亦然。第 23 行使用按位逻辑异或运算符来实现这一点。如果 outputLabel.Font.Style 是粗体，则生成的样式不是粗体。如果文本原本是斜体，则生成的样式是粗体和斜体，而不仅仅是粗体。第 32 行的 FontStyle.Italic 也是同样的情况。

如果不使用按位运算符来组合 FontStyle 元素，我们就必须测试当前样式并相应地更改它。在 boldCheckBox_CheckedChanged 中，我们可以测试常规样式并将其设为粗体，测试粗体样式并将其设为常规，测试斜体样式并将其设为粗体斜体，以及测试斜体粗体样式并将其设为斜体。这很麻烦，因为每添加一种新样式，组合数量就会翻倍。为删除线添加一个 CheckBox 将需要测试 16 种额外的样式。

## 14.7.3 RadioButtons

单选按钮（使用类 RadioButton 定义）与复选框类似，它们也有两种状态——选中和未选中（也称为取消选中）。但是，单选按钮通常以组的形式出现，在同一时间只能选择一个单选按钮。在组中选择一个单选按钮会强制其他所有按钮取消选中。因此，单选按钮用于表示一组互斥选项（即同一时间无法选择多个选项的集合）。

> 外观与行为观察 14.4
> 当用户应在组中只选择一个选项时，使用单选按钮；当用户应能够在组中选择多个选项时，使用复选框。

在容器中添加的所有单选按钮都属于同一组。要将单选按钮分为多个组，必须将它们添加到不同的容器中，例如 GroupBox 或 Panel。RadioButton 的常用属性和常见事件如图 14.27 所示。

| 单选按钮属性和事件 | |
|---|---|
| 常用属性 | 描述 |
| Checked | 指示单选按钮是否被选中。 |
| Text | 指定单选按钮的文本。 |

图 14.27 | 单选按钮属性和事件。（第 1 部分，共 2 部分。）

| 单选按钮属性和事件 | 描述 |
| --- | --- |
| 常见事件 CheckedChanged | 每次选中或取消选中单选按钮时都会生成该事件。在设计视图中双击单选按钮控件时，会为该事件生成一个空事件处理程序。 |

图 14.27 | 单选按钮属性和事件。（第 2 部分，共 2 部分。）

**软件工程观察 14.1** 窗体、GroupBox 和 Panel 可以作为单选按钮的逻辑组。每个组内的单选按钮彼此互斥，但与不同逻辑组中的单选按钮不互斥。

图 14.28 中的程序使用单选按钮使用户能够为 MessageBox 选择选项。在选择所需属性后，用户按下显示按钮来显示 MessageBox。左下角的标签显示 MessageBox 的结果（即用户单击了哪个按钮——是、否、取消等）。

```
1 // Fig. 14.28: RadioButtonsTestForm.cs
2 // Using RadioButtons to set message window options.
3 using System;
4 using System.Windows.Forms;
5
6 namespace RadioButtonsTest
7 {
8 // Form contains several RadioButtons--user chooses one
9 // from each group to create a custom MessageBox
10 public partial class RadioButtonsTestForm : Form
11 {
12 // create variables that store the user's choice of options
13 private MessageBoxIcon IconType { get; set; }
14 private MessageBoxButtons ButtonType { get; set; }
15
16 // default constructor
17 public RadioButtonsTestForm()
18 {
19 InitializeComponent();
20 }
21
22 // change Buttons based on option chosen by sender
23 private void buttonType_CheckedChanged(object sender, EventArgs e)
24 {
25 if (sender == okRadioButton) // display OK Button
26
27 ButtonType = MessageBoxButtons.OK;
28 }
29 // display OK and Cancel Buttons
30 else if (sender == okCancelRadioButton)
31 {
32 ButtonType = MessageBoxButtons.OKCancel;
33 }
34 // display Abort, Retry and Ignore Buttons
35 else if (sender == abortRetryIgnoreRadioButton)
36 {
37 ButtonType = MessageBoxButtons.AbortRetryIgnore;
38 }
39 // display Yes, No and Cancel Buttons
40 else if (sender == yesNoCancelRadioButton)
41 {
42 ButtonType = MessageBoxButtons.YesNoCancel;
43 }
44 // display Yes and No Buttons
45 else if (sender == yesNoRadioButton)
46 {
47 ButtonType = MessageBoxButtons.YesNo;
48 }
49 // only one option left--display Retry and Cancel Buttons
50 else
51 {
52 ButtonType = MessageBoxButtons.RetryCancel;
53 }
54 }
55
56 // change Icon based on option chosen by sender
57 private void iconType_CheckedChanged(object sender, EventArgs e)
58 {
59 if (sender == asteriskRadioButton) // display asterisk Icon
60 {
61 IconType = MessageBoxIcon.Asterisk;
62 }
63 // display error Icon
64 else if (sender == errorRadioButton)
65 {
66 IconType = MessageBoxIcon.Error;
67 }
68 // display exclamation point Icon
69 else if (sender == exclamationRadioButton)
70 {
71 IconType = MessageBoxIcon.Exclamation;
72 }
73 // display hand Icon
74 else if (sender == handRadioButton)
75 {
76 IconType = MessageBoxIcon.Hand;
77 }
// display information Icon
else if (sender == informationRadioButton)
{
   IconType = MessageBoxIcon.Information;
} // display question mark Icon
else if (sender == questionRadioButton)
{
   IconType = MessageBoxIcon.Question;
} // display stop Icon
else if (sender == stopRadioButton)
{
   IconType = MessageBoxIcon.Stop;
} // else one option left--display warning Icon
else
{
   IconType = MessageBoxIcon.Warning;
}
// display MessageBox and Button user pressed
private void displayButton_Click(object sender, EventArgs e)
{
   // display MessageBox and store
   // the value of the Button that was pressed
   DialogResult result = MessageBox.Show(
      "This is your Custom MessageBox.", "Custom MessageBox",
      ButtonType, IconType);
   // check to see which Button was pressed in the MessageBox
   // change text displayed accordingly
   switch (result)
   {
      case DialogResult.OK:
         displayLabel.Text = "OK was pressed.";
         break;
      case DialogResult.Cancel:
         displayLabel.Text = "Cancel was pressed.";
         break;
      case DialogResult.Abort:
         displayLabel.Text = "Abort was pressed.";
         break;
      case DialogResult.Retry:
         displayLabel.Text = "Retry was pressed.";
         break;
      case DialogResult.Ignore:
         displayLabel.Text = "Ignore was pressed.";
         break;
      case DialogResult.Yes:
         displayLabel.Text = "Yes was pressed.";
         break;
   }
}
case DialogResult.No:
    displayLabel.Text = "No was pressed.";
    break;
}
}
}
}
```

图 14.28 | 使用单选按钮设置消息窗口选项。（第 1 部分，共 4 部分。）

### a) 用于测试单选按钮的 GUI

![](img/0bb58a0bf8cd9ce396869b1f2d921360_613_0.png)

### b) AbortRetryIgnore 按钮类型

![](img/0bb58a0bf8cd9ce396869b1f2d921360_613_1.png)

### c) OKCancel 按钮类型

![](img/0bb58a0bf8cd9ce396869b1f2d921360_613_2.png)

### d) OK 按钮类型

![](img/0bb58a0bf8cd9ce396869b1f2d921360_613_3.png)

### e) AbortRetryIgnore 按钮类型

![](img/0bb58a0bf8cd9ce396869b1f2d921360_613_4.png)

### f) YesNoCancel 按钮类型

![](img/0bb58a0bf8cd9ce396869b1f2d921360_613_5.png)

### g) YesNo 按钮类型

![](img/0bb58a0bf8cd9ce396869b1f2d921360_613_6.png)

### h) RetryCancel 按钮类型

![](img/0bb58a0bf8cd9ce396869b1f2d921360_613_7.png)

