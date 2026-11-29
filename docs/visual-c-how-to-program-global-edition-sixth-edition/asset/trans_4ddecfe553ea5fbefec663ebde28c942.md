

我们将用户的选择存储在属性 IconType 和 ButtonType 中（在 13–14 行声明）。IconType 的类型为 MessageBoxIcon，可以具有值 Asterisk、Error、Exclamation、Hand、Information、None、Question、Stop 和 Warning。示例输出仅显示 Error、Exclamation、Information 和 Question 图标。

ButtonType 的类型为 MessageBoxButtons，可以具有值 AbortRetryIgnore、OK、OKCancel、RetryCancel、YesNo 和 YesNoCancel。名称指示在 MessageBox 中向用户呈现的选项。示例输出窗口显示了 MessageBoxButtons 枚举的所有值的 MessageBox。

我们创建了单独的 GroupBox——按钮类型和图标——包含用于相应枚举选项的 RadioButton。每个 GroupBox 中只能选择一个 RadioButton。当用户单击显示按钮时，将显示自定义的 MessageBox。标签 (displayLabel) 显示用户在 MessageBox 中按下了哪个按钮。RadioButton 的事件处理程序响应每个 RadioButton 的 CheckedChanged 事件。当按钮类型 GroupBox 中的 RadioButton 被选中时，事件处理程序（23–54 行——我们为该组中的所有 RadioButton 设置了该处理程序）会设置 ButtonType。同样，当图标 GroupBox 中的 RadioButton 被选中时，事件处理程序（57–98 行——我们为该组中的所有 RadioButton 设置了该处理程序）会设置 IconType。

displayButton 的 Click 事件处理程序（101–135 行）创建一个 MessageBox（105–107 行）。MessageBox 选项使用存储在 IconType 和 ButtonType 中的值指定。当用户单击 MessageBox 中的某个按钮时，消息框的结果将返回到应用。此结果是 DialogResult 枚举的一个值，该枚举包含 Abort、Cancel、Ignore、No、None、OK、Retry 或 Yes。111–134 行中的 switch 语句测试结果并相应地设置 displayLabel.Text。

## 14.8 PictureBoxes

PictureBox 显示图像。图像可以是多种格式之一，例如位图、PNG（可移植网络图形）、GIF（图形交换格式）和 JPEG（联合图像专家组）。PictureBox 的 Image 属性指定要显示的图像，SizeMode 属性指示图像的显示方式（Normal、StretchImage、AutoSize、CenterImage 或 Zoom）。图 14.29 描述了常见的 PictureBox 属性和常见事件。

| PictureBox 属性和事件 | 说明 |
| :--- | :--- |
| **常见属性** | |
| Image | 设置在 PictureBox 中显示的图像。 |
| SizeMode | 控制图像的大小和位置。值为 Normal（默认）、StretchImage、AutoSize、CenterImage 和 Zoom。Normal 将图像放在 PictureBox 的左上角，CenterImage 将图像放在中间。如果图像太大，两者都会截断图像。StretchImage 使图像适应 PictureBox。AutoSize 调整 PictureBox 的大小以适应图像。Zoom 调整图像的大小以适应 PictureBox，但保持原始宽高比。 |
| **常见事件** | |
| Click | 当用户单击控件时发生。在设计器中双击此控件时，将为该事件生成事件处理程序。 |

图 14.29 | PictureBox 属性和事件。（第 2 部分，共 2 部分。）

图 14.30 使用名为 imagePictureBox 的 PictureBox 显示三个位图图像之一——image0.bmp、image1.bmp 或 image2.bmp。这些图像位于本章示例目录的 Images 子目录中。每当用户单击“下一张图像”按钮时，图像会更改为序列中的下一张图像。当显示最后一张图像且用户单击“下一张图像”按钮时，将再次显示第一张图像。

图 14.30：PictureBoxTestForm.cs

```
1 // Fig. 14.30: PictureBoxTestForm.cs
2 // Using a PictureBox to display images.
3 using System;
4 using System.Drawing;
5 using System.Windows.Forms;
6 
7 namespace PictureBoxTest
8 {
9 // Form to display different images when Button is clicked
10 public partial class PictureBoxTestForm : Form
11 {
12 private int ImageNumber { get; set; } = -1; // image to display
13 
14 // default constructor
15 public PictureBoxTestForm()
16 {
17 InitializeComponent();
18 }
19 
20 // change image whenever Next Button is clicked
21 private void nextButton_Click(object sender, EventArgs e)
22 {
23 ImageNumber = (ImageNumber + 1) % 3; // cycles from 0 to 2
24 
25 // retrieve image from resources and load into PictureBox
26 imagePictureBox.Image =
27 (Image) (Properties.Resources.ResourceManager.GetObject(
28 $"image{ImageNumber}"));
29 }
30 }
31 }
```

图 14.30 | 使用 PictureBox 显示图像。（第 1 部分，共 2 部分。）

![](img/0bb58a0bf8cd9ce396869b1f2d921360_616_0.png)

图 14.30 | 使用 PictureBox 显示图像。（第 2 部分，共 2 部分）

## 以编程方式使用资源

在本示例中，我们将图像作为资源添加到项目中。这会导致 IDE 将图像复制到应用的可执行文件中，并使应用能够通过项目的 Properties 命名空间访问图像。执行此操作时，当将应用移动到其他位置或计算机时，无需担心随应用一起打包图像。

如果您要创建新项目，请使用以下步骤将图像添加到项目作为资源。

- 1. 创建项目后，在解决方案资源管理器中右键单击项目的 Properties 节点，选择“打开”以显示项目属性。
- 2. 在左侧选项卡中，单击“资源”选项卡。
- 3. 在“资源”选项卡顶部，单击“添加资源”旁边的下拉箭头，选择“添加现有文件...”以显示“将现有文件添加到资源”对话框。
- 4. 找到要作为资源添加的图像文件，然后单击“打开”按钮。我们在本章示例的 Images 文件夹中提供了三个示例图像。
- 5. 保存项目。

文件现在出现在解决方案资源管理器中名为 Resources 的文件夹中。在今后使用图像的大多数示例中，我们将使用此技术。

项目的资源可通过其 Resources 类（属于项目的 Properties 命名空间）供应用访问。Resources 类包含一个 ResourceManager 对象，用于以编程方式与资源交互。要访问图像，可以使用 GetObject 方法，该方法将资源名称（如在“资源”选项卡中显示，例如 "image0"）作为参数，并将资源作为对象返回。27–28 行使用字符串插值表达式的结果调用 GetObject：

```
"image{ImageNumber}"
```

该表达式通过将下一张图片的索引（ImageNumber，之前在第 23 行获取）放在单词 "image" 的末尾来构建资源名称。必须将此 Object 转换为 Image 类型（命名空间 System.Drawing），以便将其分配给 PictureBox 的 Image 属性（26–28 行）。

Resources 类还通过 Resources.resourceName 形式的表达式提供对您定义的资源的直接访问，其中 resourceName 是创建资源时提供的名称。使用此类表达式时，返回的资源已具有适当的类型。例如，Properties.Resources.image0 是表示第一张图像的 Image 对象。

## 14.9 ToolTips

在第 2 章中，我们演示了工具提示——当鼠标悬停在 GUI 中的某个项目上时出现的有用文本。请回顾，Visual Studio（以及大多数带有 GUI 的应用）中的工具提示可帮助您熟悉 IDE 的功能，并作为每个工具栏图标功能的有用提醒。本节演示如何使用 ToolTip 组件向应用添加工具提示。图 14.31 描述了 ToolTip 类的常见属性和常见事件。

| ToolTip 属性和事件 | 说明 |
|---|---|
| **常见属性** | |
| AutoPopDelay | 鼠标悬停在控件上时，工具提示显示的时间长度（以毫秒为单位）。 |
| InitialDelay | 鼠标必须悬停在控件上多长时间（以毫秒为单位）后，工具提示才会出现。 |
| ReshowDelay | 两个不同工具提示出现之间的时间长度（以毫秒为单位）（当鼠标从一个控件移动到另一个控件时）。 |
| **常见事件** | |
| Draw | 即将显示工具提示时引发。此事件允许程序员修改工具提示的外观。 |

图 14.31 | ToolTip 属性和事件。

当从工具箱添加 ToolTip 组件时，它会出现在组件托盘中——当窗体处于设计模式时位于窗口底部。将 ToolTip 添加到窗体后，窗体其他控件的属性窗口中会出现一个新属性。此属性在属性窗口中显示为“ToolTip on”，后跟 ToolTip 组件的名称。例如，如果窗体的 ToolTip 名为 helpfulToolTip，则可以设置控件的 ToolTip on helpfulToolTip 属性值来指定

