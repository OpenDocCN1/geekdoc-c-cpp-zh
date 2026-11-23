

在导致验证错误的控件旁边有一个闪烁的图标，错误消息显示为工具提示。您可以再次调用 SetError 并传入空错误字符串来移除错误条件。

## ImageList

ImageList 组件正如其名所示——是一个图像列表。通常，此组件用于保存用作工具栏图标或 TreeView 控件中图标的图像集合。许多控件都有 ImageList 属性。ImageList 属性通常伴随 ImageIndex 属性。ImageList 属性设置为 ImageList 组件的实例，而 ImageIndex 属性设置为 ImageList 中表示应在控件上显示的图像的索引。您可以通过使用 ImageList.Images 属性的 Add 方法将图像添加到 ImageList 组件。Images 属性返回一个 ImageCollection。

最常用的两个属性是 ImageSize 和 ColorDepth。ImageSize 使用 Size 结构作为其值。默认值为 16×16，但可以是 1 到 256 之间的任何值。ColorDepth 使用 ColorDepth 枚举作为其值。颜色深度值从 4 位到 32 位不等，默认值为 ColorDepth.Depth8Bit。

## Label

标签通常用于向用户提供描述性文本。该文本可能与其他控件或当前系统状态相关。您通常会看到标签与文本框一起出现。标签为用户提供了关于应在文本框中输入的数据类型的描述。Label 控件始终是只读的——用户无法更改 Text 属性的字符串值。但是，您可以在代码中更改 Text 属性。UseMnemonic 属性允许您启用访问键功能。当在字符前加上和号 (&) 时，Windows 会下划线该字母，并允许用户按下 Alt 键结合下划线字母将焦点移至制表顺序中的下一个控件。如果要在文本中显示和号，需要用另一个和号对其进行转义。例如，如果标签文本应为“Nuts & Bolts”，请将属性设置为“Nuts && Bolts”。因为 Label 控件是只读的，所以无法获得焦点；这就是为什么焦点会发送到下一个控件。因此，请务必记住，如果启用了助记符，必须确保在窗体上正确设置制表顺序。

AutoSize 属性是一个布尔值，用于指定 Label 是否将根据其内容自动调整大小。这对于多语言应用程序非常有用，因为 Text 属性的长度可能会根据当前语言而变化。

## ListView

ListView 控件允许您以四种不同的方式之一显示项目。您可以显示带有可选大图标的文本、带有可选小图标的文本，或者在垂直列表或详细视图中显示文本和小图标，详细视图允许您在列中显示项目文本以及任何子项。如果这听起来很熟悉，那应该是，因为这与 Windows 资源管理器右侧类似。ListView 包含一组 ListViewItems。ListViewItems 允许您设置用于显示的 Text 属性。ListViewItem 具有一个名为 SubItems 的属性，其中包含详细视图中出现的文本。

ListView 控件是 .NET Framework 中最灵活的控件之一，有许多选项可供设置以更改项目的外观。例如，您可以通过将 CheckBoxes 属性设置为 true 来模拟带复选框的列表框。您可以向项目添加图像、更改视图、更改列标题的排序行为，甚至可以将项目分组到不同的组中。

## PictureBox

PictureBox 控件用于显示图像。图像可以是 BMP、JPEG、GIF、PNG、元文件或图标。SizeMode 属性使用 PictureBoxSizeMode 枚举来确定图像在控件中的大小和位置。SizeMode 属性可以是 AutoSize、CenterImage、Normal 和 StretchImage。

您可以通过设置 ClientSize 属性来更改 PictureBox 的显示大小。加载 PictureBox 之前，需先创建一个基于 Image 的对象。例如，要将 JPEG 文件加载到 PictureBox 中，可以执行以下操作：

```
Bitmap myJpeg = Bitmap.FromFile("whatever.png") as Bitmap;
pictureBox1.Image = myJpeg;
```

## ProgressBar

ProgressBar 控件是漫长操作状态的视觉提示。它向用户指示正在进行某项操作，并且他们应该等待。ProgressBar 控件通过设置 Minimum 和 Maximum 属性来工作，这些属性分别对应进度指示器完全在左侧（Minimum）或完全在右侧（Maximum）。您设置 Step 属性以确定在调用 PerformIncrement 方法时值递增的数量。您也可以使用 Increment 方法，并按方法调用中传递的值递增值。Value 属性返回 ProgressBar 的当前值。

## TextBox, RichTextBox, 和 MaskedTextBox

TextBox 控件是工具箱中使用最多的控件之一。TextBox、RichTextBox 和 MaskedTextBox 控件均派生自 TextBoxBase。TextBoxBase 提供 MultiLine 和 Lines 等属性。MultiLine 是一个布尔值，允许 TextBox 控件显示多行文本。文本框中的每一行都是字符串数组的一部分。该数组通过 Lines 属性公开。Text 属性将整个文本框内容作为单个字符串返回。TextLength 是文本将返回的字符串的总长度。MaxLength 属性将文本长度限制为指定的数量。

SelectedText、SelectedLength 和 SelectionStart 都涉及文本框中当前选定的文本。当控件拥有焦点时，选定的文本会被高亮显示。

TextBox 控件添加了几个有趣的属性。AcceptsReturn 是一个布尔值，允许 TextBox 捕获 Enter 键。如果该值设置为 false，Enter 键将单击窗体上的默认按钮。当 AcceptsReturn 设置为 true 时，按下 Enter 键会在 TextBox 中创建新行。CharacterCasing 确定文本框中文本的大小写。CharacterCasing 枚举包含三个值：Lower、Normal 和 Upper。Lower 会将所有文本转换为小写，无论其输入方式如何。Upper 会将任何文本转换为大写字母，并在输入时向用户显示。Normal 大小写用于输入密码和 PIN 码。Text 属性将返回实际输入的文本；仅受此属性影响的是显示。

RichTextBox 是一个文本编辑控件，可以处理特殊格式功能。正如其名所示，RichTextBox 控件使用富文本格式 (RTF) 来处理特殊格式。您可以通过使用 Selection 属性（SelectionFont、SelectionColor 和 SelectionBullet）以及使用 SelectionIndent、SelectionRightIndent 和 SelectionHangingIndent 进行段落格式设置来进行格式更改。所有 Selection 属性的工作方式相同。如果高亮显示了一段文本，更改 Selection 属性会影响选定的文本。如果未选定任何文本，更改将应用于插入点右侧插入的任何文本。

可以使用 Text 属性或 Rtf 属性检索控件的文本。Text 属性仅返回控件的文本，而 Rtf 属性返回格式化的文本。

LoadFile 方法可以以几种不同的方式从文件加载文本。它可以使用表示路径和文件名的字符串，也可以使用流对象。您还可以指定 RichTextBoxStreamType。下表列出了 RichTextBoxStreamType 的值。

| 值 | 说明 |
|---|---|
| PlainText | 无格式信息。在包含 OLE 对象的位置，使用空格。 |
| RichNoOleObjs | 富文本格式，但在 OLE 对象所在的位置使用空格。 |
| RichText | 带有就位 OLE 对象的格式化 RTF。 |
| TextTextOleObjs | 用文本替换 OLE 对象的纯文本。 |
| UnicodePlainText | 与 PlainText 相同，但采用 Unicode 编码。 |

SaveFile 方法使用相同的参数，将控件中的数据保存到指定文件。如果同名文件已存在，将被覆盖。在示例中，RTF 文件作为资源包含在应用程序中，并在加载窗体时将此文本加载到控件中。

MaskedTextBox 具有限制用户可向控件输入的内容的功能。它还允许对输入的数据进行自动格式化。使用多个属性来验证或格式化用户的输入。Mask 是包含掩码字符串的属性，该字符串类似于格式字符串。允许的字符数、允许字符的数据类型以及数据格式均使用 Mask 字符串设置。基于 MaskedTextProvider 的类也可以提供所需的格式和验证信息。MaskedTextProvider 只能通过将其传递给构造函数之一来设置。

三个不同的属性将返回 MaskedTextBox 的文本。Text 属性返回控件在当前时刻的文本。这可能会有所不同，具体取决于控件是否拥有焦点，而这取决于 HidePromptOnLeave 属性的值。提示是用户看到的字符串，用于指导他们应输入什么。InputText 属性始终仅返回用户输入的文本。OutputText 属性根据 IncludeLiterals 和 IncludePrompt 属性返回格式化的文本。例如，如果掩码用于电话号码，Mask 字符串可能包含括号和几个短划线。这些将是文本字符，如果 IncludeLiteral 属性设置为 true，则它们将包含在 OutputText 属性中。

MaskedTextBox 控件还有一些额外的事件。当 InputText 或 OutputText 更改时，将引发 OutputTextChanged 和 InputTextChanged 事件。

## Panel

Panel 只是一个包含其他控件的控件。将控件分组并将其放置在面板中，可以更轻松地管理它们。例如，您可以通过禁用面板来禁用面板中的所有控件。因为 Panel 控件派生自 ScrollableControl，所以您还可以获得 AutoScroll 属性的优势。如果可用区域中要显示的控件太多，请将它们放置在 Panel 中并将 AutoScroll 设置为 true——现在您可以滚动查看所有控件。

面板默认不显示边框，但通过将 BorderStyle 属性设置为 none 以外的值，您可以使用 Panel 通过边框在视觉上对相关控件进行分组。这使得用户界面更加用户友好。

Panel 是 FlowLayoutPanel、TableLayoutPanel、TabPage 和 SplitterPanel 的基类。使用这些控件，您可以创建非常精美且外观专业的窗体或窗口。FlowLayoutPanel 和 TableLayoutPanel 特别适用于创建调整大小合适的窗体。

## FlowLayoutPanel 和 TableLayoutPanel

FlowLayoutPanel 和 TableLayoutPanel 是 .NET Framework 中的较新成员。正如其名称所示，这些面板提供了使用与 Web 窗体相同的范例来布局窗体的功能。FlowLayoutPanel 是一个容器，允许包含的控件沿水平或垂直方向流动。与流动不同，它允许对控件进行裁剪。流方向使用 FlowDirection 属性和 FlowDirection 枚举进行设置。WrapContents 属性确定在调整窗体大小时控件是流动到下一行或下一列，还是控件被裁剪。

