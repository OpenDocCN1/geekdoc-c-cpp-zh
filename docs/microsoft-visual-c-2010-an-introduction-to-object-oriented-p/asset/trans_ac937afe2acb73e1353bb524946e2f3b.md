

在菜单条中的某个项目上，你可能会启动一个操作。更常见的是，你看到一个包含更具体选项的列表框。其中每个都可能启动一个操作或导向另一个菜单。你可以将 MenuStrip Control 对象添加到你创建的任何 Form 中。

- 如果你查看 Visual Studio IDE 或搜索 Visual Studio 文档，你会发现许多其他可用的 Controls。如果你在主菜单上单击 Project，然后单击 Add New Item，你可以向项目中添加额外的 Forms、Files、Controls 和其他元素。

## 关键术语

Widgets 是诸如标签、滚动条、复选框和单选按钮之类的交互式控件。

Control 类为 GUI 对象提供定义。

Component 类为其他对象提供容纳和清理功能。

在 Visual Studio 中，方法节点是出现在代码左侧的一个小框；你使用它来展开或折叠代码。

Font 类用于更改 Forms 上打印文本的外观。

逻辑 OR 运算符是管道符 (|)。

LinkLabel 类似于 Label，但它提供了将用户链接到其他来源（例如网页或文件）的额外功能。

Control 的默认事件是在 IDE 中设计时双击 Control 时生成的事件。默认事件是你使用 Control 时最可能修改的方法，也是用户在使用应用程序时遇到 Control 时最期望生成的事件。

Color 类包含大量可与 Controls 一起使用的预定义颜色。

CheckBox 对象是用户可以单击以选择或取消选择选项的 GUI 小部件。当 Form 包含多个 CheckBoxes 时，任意数量的它们可以同时被选中或取消选中。

RadioButtons 类似于 CheckBoxes，不同之处在于当它们放置在 Form 上时，一次只能选择一个 RadioButton——选择任何 RadioButton 都会自动取消选择其他 RadioButton。

PictureBox 是一个 Control，你可以在其中显示来自位图、图标、JPEG、GIF 或其他图像文件类型的图形。

ListBox Control 使你能够显示用户可以通过单击来选择的项目列表。

**ComboBox** 类似于 **ListBox**，不同之处在于它显示一个额外的编辑字段，允许用户从列表中选择或输入新文本。

**CheckedListBox** 也类似于 **ListBox**，每个所需项目的左侧出现复选框。

**MonthCalendar** 和 **DateTimePicker Controls** 允许你检索日期和时间信息。

**Snap lines** 出现在设计环境中，以帮助你将新的 **Controls** 与已就位的其他控件对齐。

**Control** 的 **Anchor property** 会导致它在用户调整容器大小时，保持与容器边缘的固定距离。

**Control** 的 **Dock property** 将其附加到容器的一边，以便在调整容器大小时 **Control** 会随之拉伸。

**Control** 的 **Padding property** 指定了停靠的 **Control** 与其容器边缘之间的距离。

**Control** 的 **MinimumSize property** 和 **MaximumSize property** 定义了用户可以调整 **Control** 大小的限制。每个属性都有两个值：**Width** 和 **Height**。

**GroupBox** 或 **Panel** 可用于在 **Form** 上对相关 **Controls** 进行分组。

**菜单条** 是出现在 **Form** 或 **Window** 标题栏下方的常规选项水平列表。

**MenuStrip Control** 是 **Form** 上包含菜单条的对象。

**模态窗口** 是从主窗口获取控制权的次要窗口。用户在继续之前必须处理模态窗口。

## 复习题

- 1. Labels、Buttons 和 CheckBoxes 都是 _______。
  - a. GUI 对象
  - b. Controls
  - c. widgets
  - d. 以上都是

- 2. 所有 Control 对象都派生自 _______。
  - a. Form
  - b. Component
  - c. ButtonBase
  - d. 以上都是

- 3. 以下哪项最类似于 RadioButton？
  - a. ListControl
  - b. CheckedListBox
  - c. PictureBox
  - d. Button

- 4. 以下哪项不是常用的 Control 属性？
  - a. BackColor
  - b. Language
  - c. Location
  - d. Size

- 5. 你经常用于为另一个 Control 对象提供描述性文本的 Control 是 _______。
  - a. Form
  - b. Label
  - c. CheckBox
  - d. MessageBox

- 6. 以下哪项正确创建了名为 firstLabel 的 Label？
  - a. firstLabel = new firstLabel();
  - b. Label = new firstLabel();
  - c. Label firstLabel = new Label();
  - d. Label firstLabel = Label();

- 7. 决定用户在 Label 上读取内容的属性是 _______ 属性。
  - a. Text
  - b. Label
  - c. Phrase
  - d. Setting

- 8. 以下哪项正确创建了一个 Font？
  - a. Font myFont = new Font("Arial", 14F, FontStyle.Bold);
  - b. Font myFont = new Font("Courier", 13.6);
  - c. myFont = new Font("TimesRoman", FontStyle.Italic);
  - d. Font myFont = new Font(20, "Helvetica", FontStyle.Underlined);

- 9. Control 的默认事件是 ________ 的事件。
  - a. 无论用户是否操作 Control 都会自动发生
  - b. 在 IDE 中设计时双击 Control 时生成
  - c. 不需要参数
  - d. 当用户用鼠标单击 Control 时发生

- 10. 假设你已创建一个名为 myLabel 的 Label。以下哪项将 myLabel 的背景颜色设置为绿色？
  - a. myLabel = BackColor.System.Drawing.Color.Green;
  - b. myLabel.BackColor = System.Drawing.Color.Green;
  - c. myLabel.Green = System.Drawing.Color;
  - d. myLabel.Background = new Color.Green;

- 11. CheckBox 和 RadioButton 对象之间的区别是 ________。
  - a. RadioButtons 派生自 ButtonBase；CheckBoxes 不派生
  - b. 一次只能选择一个 RadioButton
  - c. 一次只能在 Form 上出现一个 CheckBox
  - d. RadioButtons 不能放置在 GroupBox 中；CheckBoxes 可以

- 12. RadioButton 的 Checked 属性可以包含的值是 ________。
  - a. true 和 false
  - b. Checked 和 Unchecked
  - c. 0 和 1
  - d. Yes、No 和 Undetermined

- 13. 可以在其中显示位图或 JPEG 图像的 Control 是 ____________。
  - a. DisplayModule
  - b. ImageHolder
  - c. BitmapControl
  - d. PictureBox

- 14. ListBox、ComboBox 和 CheckedListBox 对象源自同一家族：____________。
  - a. ListControl
  - b. List
  - c. ButtonBase
  - d. ListBase

- 15. 以下哪个属性与 ListBox 相关但与 Button 无关？
  - a. BackColor
  - b. SelectedItem
  - c. Location
  - d. IsSelected

- 16. 使用 ListBox，你可以允许用户选择 ____________。
  - a. 仅单个选项
  - b. 多个选择
  - c. 两者皆可
  - d. 都不可

- 17. 你可以使用 ____________ 方法向 ListBox 添加项目。
  - a. AddList()
  - b. Append()
  - c. List()
  - d. AddRange()

- 18. ListBox 的 SelectedItem 属性包含 __________。
  - a. 当前选定项目的位置
  - b. 当前选定项目的值
  - c. 指示当前是否选定项目的布尔值
  - d. 当前选定项目数量的计数

- 19. 创建 ListBox 时，默认情况下其 SelectionMode 为 __________。
  - a. Simple
  - b. MultiExtended
  - c. One
  - d. false

- 20. 出现在 Form 或 Window 标题栏下方的常规选项水平列表是 __________。
  - a. 任务栏
  - b. 副标题栏
  - c. 菜单条
  - d. 列表框

## 练习

- 1. 创建一个包含两个 Buttons 的 Form，一个标记为 Stop，另一个标记为 Go。添加一个 Label，提示用户单击按钮。当用户单击 Stop 时，将 Form 的 BackColor 更改为 Red；当用户单击 Go 时，将 Form 的 BackColor 更改为 Green。将项目保存为 StopGo。

- 2. 创建一个包含至少五个 Button 对象的 Form，每个按钮都标记为一种颜色。当用户单击 Button 时，适当更改 Form 的 BackColor。将项目保存为 FiveColors。

- 3. 创建一个包含至少五个 RadioButton 对象的 Form，每个按钮都标记为一种颜色。当用户单击 RadioButton 时，适当更改 Form 的 BackColor。将项目保存为 FiveColors2。

