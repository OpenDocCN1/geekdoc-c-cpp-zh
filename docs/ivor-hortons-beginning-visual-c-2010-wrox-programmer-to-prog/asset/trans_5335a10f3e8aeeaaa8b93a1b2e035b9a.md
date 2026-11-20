
## 显示对话框并创建文本元素

在 Form1 类中，你需要一个额外的数据成员来帮助创建文本元素。向 Form1.h 添加 TextDialog.h 的 #include 指令，然后添加类型为 TextDialog* 的 textDialog 成员。你可以在 Form1 类构造函数的初始化列表中将其初始化为 gcnew TextDialog()。

创建文本元素的过程与创建几何元素的过程不同，因此为了理解代码中的事件顺序，让我们描述一下交互过程。当你选择“文本”菜单项或工具栏按钮时，文本元素模式生效。要创建元素，请在窗体上单击你希望文本字符串左上角所在位置。这将显示文本对话框；在文本框中键入所需文本，然后按 Enter 关闭对话框。鼠标移动处理程序完全不参与该过程。单击鼠标以定义元素位置贯穿整个过程。这意味着你必须在 MouseDown 事件处理程序中显示对话框并创建文本元素。执行此操作的代码如下：

```
private: System::Void Form1_MouseDown(System::Object^  sender,
        System::Windows::Forms::MouseEventArgs^  e)
{
    if(e->Button == System::Windows::Forms::MouseButtons::Left)
    {
        firstPoint = e->Location;
        if(mode == Mode::Normal)
        {
            if(elementType == ElementType::TEXT)
            {
                textDialog->TextString = L"";    // Reset the text box string
                textDialog->TextFont = textFont; // Set the font for the edit box
                if(textDialog->ShowDialog() == System::Windows::Forms::DialogResult::OK)
                {
                    tempElement = gcnew TextElement(color, firstPoint,
                        textDialog->TextString, textFont);
                    sketch += tempElement;
                    Invalidate(tempElement->bound); // The text element region
                    tempElement = nullptr;
                    Update();
                }
                drawing = false;
            }
            else
            {
                drawing = true;
            }
        }
    }
}
```

只有当窗体的 elementType 成员值为 ElementType::TEXT 且 mode 为 Mode::Normal 时，才会创建文本元素；第二个条件对于避免在移动模式下显示对话框至关重要。在创建文本元素时，第一个操作是通过将 TextString 属性设置为空字符串来重置 textBox1 控件的 Text 属性。你还将编辑框的字体设置为窗体 textFont 成员中存储的值。

你通过在 if 条件表达式中调用 ShowDialog() 来显示对话框。如果 ShowDialog() 函数返回 DialogResult::OK，则从对话框中检索字符串，使用它创建 TextElement 对象，并将该对象添加到 sketch。然后使新元素所占据的区域失效，并调用 Update() 来显示它。在使用完 tempElement 后，你还将其重置为 nullptr。最后，你将 drawing 设置为 false，以防止 MouseMove 处理程序尝试创建元素。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1161_0.png)

图 18-24

如果你重新编译 Sketcher，应该能够使用你选择的字体创建文本元素。不仅如此，你还可以移动和删除它们。图 18-24 显示了 Sketcher 正在显示文本元素。

## 摘要

在本章中，你已经看到了几种不同的对话框，它们使用了各种控件。虽然你尚未创建涉及多个不同控件的对话框，但处理它们的机制与你所见的相同，因为每个控件都可以独立于其他控件运行。对话框是管理应用程序中用户输入的基本工具。它们提供了一种管理多个相关数据项输入的方式。你可以轻松确保应用程序只接收有效数据。明智地选择对话框中的控件可以强制用户从特定选项集中进行选择。你还可以在对话框中输入数据后检查数据，并在数据无效时提示用户。

## 练习

你可以从 www.wrox.com 下载本书中示例的源代码以及以下练习的解答。

- 1. 在 MFC Sketcher 中使用单选按钮实现缩放对话框。
- 2. 在 MFC Sketcher 中使用列表框实现笔宽对话框。
- 3. 在 MFC Sketcher 中将笔宽对话框实现为组合框，并在属性框的“样式”选项卡中选择下拉列表类型。（下拉列表类型允许用户从下拉列表中选择，但不能在列表中输入备选条目。）

## 本章所学内容

| 主题 | 概念 |
| :--- | :--- |
| 对话框 | 对话框涉及两个组件：定义对话框及其控件的资源，以及用于显示和管理对话框的类。 |
| 从对话框中提取数据 | 可以通过 DDx 机制从对话框中的控件提取信息。可以使用 DDV 机制验证数据。要使用 DDx/DDV，只需使用“添加成员变量”向导的“添加控件变量”选项，在与控件关联的对话框类中定义变量即可。 |
| 模式对话框 | 模式对话框在对话框关闭前始终保持应用程序的焦点。只要显示模式对话框，应用程序中的所有其他窗口都处于非活动状态。 |
| 非模式对话框 | 非模式对话框允许焦点在对话框与应用程序中的其他窗口之间切换。如果需要，只要应用程序在运行，非模式对话框可以保持显示。 |
| 常用控件 | 常用控件是一组由 MFC 和开发人员工作室的资源编辑功能支持的标准 Windows 控件。 |
| 添加控件 | 虽然控件通常与对话框关联，但你可以将控件添加到任何窗口。 |
| 在 Windows Forms 应用程序中添加新窗体 | 你使用解决方案资源管理器窗格向 Windows Forms 应用程序添加窗体：右键单击项目名称，然后从菜单中选择“添加” -> “新建项”。 |
| 将窗体转换为模式对话框 | 你通过将 FormBorderStyle 属性的值更改为 FixedDialog，并将 MaximizeBox、MinimizeBox 和 ControlBox 属性的值更改为 false，将窗体转换为模式对话框窗口。 |
| 向对话框添加控件 | 你通过从工具箱窗口将控件拖动到设计窗格中的对话框来填充对话框中的控件。 |
| 显示对话框 | 你通过调用 ShowDialog() 函数显示对话框。 |
| 按钮的 DialogResult 属性 | 你为对话框中按钮设置的 DialogResult 属性值决定了当使用该按钮关闭对话框时 ShowDialog() 函数返回的值。 |
| 使用标准对话框 | 工具箱中有几个完整的标准对话框可用，包括用于选择字体的对话框。 |
| 在窗体上绘制文本 | 你可以通过调用封装窗体绘图表面的 Graphics 对象的 DrawString() 函数在窗体上绘制字符串。传递给该函数的 Font 对象参数决定所绘制字符的字体、样式和大小，而 Brush 对象参数决定颜色。 |

## 存储和打印文档

### 本章你将学到的内容：

- > 序列化的工作原理
- > 如何使类的对象可序列化
- > `CArchive` 对象在序列化中的作用
- > 如何在自己的类中实现序列化
- > 如何在 Sketcher 应用程序中实现序列化
- > MFC 中打印的工作原理
- > 可以使用哪些视图类函数来支持打印
- > `CPrintInfo` 对象包含的内容及其在打印过程中的使用方式
- > 如何在 Sketcher 应用程序中实现多页打印

到目前为止，在 Sketcher 程序中你已经完成的工作，可以创建一个包含不同比例视图的相当全面的文档，但信息是暂时的，因为你没有保存文档的方法。在本章中，你将了解如何将文档存储在磁盘上，以及如何将文档输出到打印机。

### 了解序列化

基于 MFC 的程序中的文档并不是一个简单的实体——它是一个可能非常复杂的类对象。它通常包含各种对象，每个对象可能包含其他对象，而这些对象又可能包含更多对象……这种结构可能持续多个层级。
