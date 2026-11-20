

## 实现事件处理程序

遵循 MFC 版本 Sketcher 的模型，你需要一种方法来识别 CLR 版本中的不同元素类型。枚举类非常适合此目的。将以下代码行添加到 Form1.h 文件中，位于文件开头的 using 指令之后，以及紧跟在 Form1 类定义前的注释之前：

```
enum class ElementType { LINE, RECTANGLE, CIRCLE, CURVE };
```

这定义了你需要的四个常量，用于指定 Sketcher 中的四种元素类型。输入此代码后，你将看到新类作为 CLR Sketcher 的一部分出现在“类视图”窗口中。

要识别颜色，可以使用表示颜色的 System::Drawing::Color 类型的对象。System::Drawing 命名空间定义了用于绘图操作的多种类型，在 CLR Sketcher 完成之前，你将使用其中的相当多。Color 结构定义了许多标准颜色，包括 Color::Black、Color::Red、Color::Green 和 Color::Blue，因此你拥有所需的一切。

元素类型和绘图颜色都是模态的，因此你应该向 Form1 类添加变量来存储当前元素类型和颜色。你可以手动执行此操作，也可以使用代码向导。要使用代码向导，在“类视图”中右键单击 Form1，然后从弹出菜单中选择“添加 ➤ 添加变量...”。将访问权限设置为 private，双击默认变量类型并输入 ElementType，并将变量名输入为 elementType。如果需要，也可以添加注释。当前元素类型，然后单击“完成”以将变量添加到类中。为类型为 Color 且名为 color 的私有变量重复此过程。

当调用 Form1 构造函数时，需要初始化新变量，因此双击“类视图”窗口下半部分中的构造函数名称 Form1(void)。(要显示 Form1 的成员，必须在“类视图”中选择 Form1。) 将构造函数中的代码修改为以下内容：

```
Form1(void) : elementType(ElementType::LINE), color(Color::Black)
{
    InitializeComponent();
    //
    //TODO: Add the constructor code here
    //
}
```

新变量在第一行中初始化。在键入初始化列表时，你应该会看到 ElementType 和 color 类型的可能值的 IntelliSense 提示。你现在已具备实现菜单事件处理程序所需的一切。你可以在 Form1.h 代码末尾附近找到 Line 菜单项处理程序，或者双击“设计”窗口中的 Line 菜单项直接转到它。将处理程序代码修改为以下内容：

```
private: System::Void lineToolStripMenuItem_Click(
    System::Object^ sender, System::EventArgs^ e)
{
    elementType = ElementType::LINE;
}
```

这只是适当地设置当前元素类型。你可以对其他三个 Element 菜单处理程序做同样的操作。简单，不是吗？

第一个 Color 菜单处理程序应按以下方式修改：

```
private: System::Void blackToolStripMenuItem_Click(
    System::Object^ sender, System::EventArgs^ e)
{
    color = Color::Black;
}
```

其他颜色菜单处理程序应将 color 的值适当地设置为 Color::Red、Color::Green 或 Color::Blue。

## 设置菜单项选中标记

目前，选择元素和颜色菜单项会设置程序中的模式，但菜单上的选中标记不会被设置。与 MFC 不同，CLR 程序没有 COMMAND 和 COMMAND_UI 消息类型，因此你需要一种不同的方法来为生效的元素和颜色菜单项设置选中标记。你可以在选择其中一个时处理菜单条上 Element 和 Color 菜单项的消息，并且方便的是，其中一条消息的处理程序会在显示相应的下拉菜单之前被调用。在“设计”窗口中右键单击 Element 菜单项，然后从弹出菜单中选择“属性”。当你在“属性”窗口中选择“事件”按钮时，窗口应如图 15-21 所示。

“操作”组显示与单击菜单项相关的事件。在“操作”组中双击 DropDownOpening 事件以为其创建处理程序。此处理程序将在显示下拉 Element 菜单之前执行，因此你可以通过按如下方式修改函数来在其中设置选中标记：

![](img/cd2ccde59e96c04ece6f9813fb59cffa_978_0.png)

### 图 15-21

```
private: System::Void elementToolStripMenuItem_DropDownOpening(
    System::Object^ sender, System::EventArgs^ e)
{
    lineToolStripMenuItem->Checked = elementType == ElementType::LINE;
    rectangleToolStripMenuItem->Checked = elementType == ElementType::RECTANGLE;
    circleToolStripMenuItem->Checked = elementType == ElementType::CIRCLE;
    curveToolStripMenuItem->Checked = elementType == ElementType::CURVE;
}
```

你添加的这四行代码会为下拉列表中的每个菜单项设置 Checked 属性。当 elementType 中存储的值与菜单项设置的元素类型匹配时，Checked 属性将设置为 true，其他所有项都将为 `false`。然后将显示下拉菜单，其中相应的菜单项已被选中。

你可以为 Color 菜单项创建 DropDownOpening 事件处理程序，并按如下方式实现：

```
private: System::Void colorToolStripMenuItem_DropDownOpening(
    System::Object^ sender, System::EventArgs^ e)
{
    blackToolStripMenuItem->Checked = color == Color::Black;
    redToolStripMenuItem->Checked = color == Color::Red;
    greenToolStripMenuItem->Checked = color == Color::Green;
    blueToolStripMenuItem->Checked = color == Color::Blue;
}
```

如果你重新编译 CLR Sketcher 并运行它，你应该会看到菜单项选中标记按预期工作。

## 添加工具栏

你可以添加一个带有与 Element 和 Color 菜单项对应的按钮的工具栏。要向应用程序添加工具栏，请返回“设计”窗口和工具箱。工具栏按钮位于工具条上，因此从工具箱窗口的“菜单和工具栏”组中拖动一个 ToolStrip 控件到窗体上；工具条将附加到窗体顶部，位于菜单条下方。你可以通过右键单击工具条并从弹出菜单中选择“插入标准项”来添加一组标准工具栏按钮。你得到的比需要的多，并且因为你将添加八个更多按钮，请删除左侧控制创建新文档、打开文件、保存文件和打印的四个按钮之外的所有按钮。要删除按钮，只需右键单击它，然后从弹出菜单中选择“删除”。

你需要位图图像来显示在新工具栏按钮上，因此最好先创建这些图像。选择“资源视图”选项卡并展开窗口中的树，以便显示 app.rc 文件名。app.rc 文件包含应用程序使用的图标和位图等资源，因此你将向此文件添加位图。在“资源视图”窗口中右键单击 app.rc，然后从弹出菜单中选择“添加资源...”。在显示的对话框中选择“位图”并单击“新建”按钮。然后你将看到一个带有默认 48 x 48 像素图像的窗口，你可以对其进行编辑，并且将显示图像编辑器工具栏用于编辑位图和图标图像。

位图将在“资源视图”窗口中以默认 ID IDB_BITMAP1 标识。将位图的 ID 和文件名更改为更有意义的名称会很方便，因此在资源窗格中展开 app.rc，右键单击 IDB_BITMAP1 资源 ID，然后从弹出菜单中选择“属性”。在“属性”窗口中，你可以将 Filename 属性值更改为 line.bmp，将 ID 属性值更改为 IDB_LINE。此处的 Filename 属性包含位图资源文件的完整路径，因此只需将属性值中的文件名部分更改为你之前输入的 line.bmp。然后你可以单击显示位图本身的窗格，并将 Height 和 Width 属性值分别更改为 16 而不是 48。你也可以将 Colors 属性值更改为 24 位，但我将坚持使用四位颜色值。新 ID 将使你能够在“资源视图”中识别位图，以防你想要编辑它。新文件名将使你能够轻松为给定的工具栏按钮选择正确的位图。

