

消息框，以及一个 MessageBoxButtons 值，用于确定要包含在消息框中的按钮。MessageBoxButtons 是一个枚举，包含成员 OK、OKCancel、AbortRetryIgnore、YesNoCancel、YesNo 和 RetryCancel。如果 MessageBox 类中 Show() 函数返回的值对应于单击了 Yes 按钮，则调用 SaveSketch() 函数以允许保存草图。

OpenFileDialog 类提供一个 OpenFile() 函数，用于返回封装对话框中所选文件的流的引用。你通过为格式化程序对象调用 Deserialize() 函数从文件中反序列化草图，并关闭流。草图显然位于文件中，因此将草图的 saved 成员设置为 true。你将文件名存储在 sketchFilePath 中以供后续保存操作使用，并调用 Invalidate() 以重新绘制窗体，从而显示刚刚加载的草图。

## 实现文件新建操作

“文件 > 新建”菜单项应创建一个新的空草图，但仅在检查当前草图已保存后才执行。为菜单项添加 Click 事件处理程序，并按如下方式实现：

```
private: System::Void newToolStripMenuItem_Click(
 System::Object^ sender, System::EventArgs^ e)
 {
 SaveSketchCheck();
 sketch = gcnew Sketch();
 sketchFilePath = nullptr;
 Invalidate();
 Update();
 }
```

实现非常简单。你调用 SaveSketchCheck() 来检查当前草图是否需要保存，并为用户提供保存的机会。然后创建一个新的 Sketch 对象，重置 sketchFilePath 成员，并通过调用 Invalidate() 重新绘制客户区，接着调用 Update()。

将 SaveSketchCheck() 作为 Form1 类的私有成员添加，并按如下方式实现：

```
void SaveSketchCheck()
 {
 if(!sketch->saved)
 {
 String^ message = L"The current sketch is not saved.\nSave the current sketch?";
 String^ caption = L"Sketch Not Saved";
 MessageBoxButtons buttons = MessageBoxButtons::YesNo;
 // Displays the MessageBox to warn about unsaved sketch
 // ( MessageBox::Show(this, message, caption, buttons) ==
 System::Windows::Forms::DialogResult::Yes)
 {
 SaveSketch();
 }
 }
 }
```

## 处理窗体关闭

目前，你可以通过单击窗体右上角的关闭图标来关闭应用程序。这将关闭应用程序并丢失当前草图（如果有）。你确实希望在应用程序关闭之前提供保存草图的可能性。通过显示窗体的“属性”窗口并双击 FormClosing 事件，为窗体添加 FormClosing 事件处理程序。你可以按如下方式实现事件处理程序：

```
private: System::Void Form1_FormClosing(
                         System::Object^  sender, System::Windows::Forms::FormClosingEventArgs^  e)
{
     SaveSketchCheck();
}
```

你只需调用 SaveSketchCheck() 以便在必要时保存草图。就这么简单。

## 支持工具栏按钮

目前，用于保存和打开文件以及创建新草图的工具栏按钮没有任何功能。但是，要使它们工作起来非常简单。你只需将与按钮对应的“文件”菜单项的 Click 事件处理程序选为按钮的事件处理程序即可。

现在，你拥有一个保存和检索草图功能完全可用的 CLR Sketcher 版本。

## 打印草图

由于“工具箱”提供了五个支持打印操作的组件（包括页面设置对话框以及打印和打印预览对话框），因此你在打印草图方面已经有了先机。要打印草图，你需要创建 PrintDocument 组件的实例，为 PrintDocument 实现 PrintPage 事件处理程序，并为 PrintDocument 对象调用 Print 函数以实际打印草图。当然，你还需要为涉及的菜单项创建 Click 事件处理程序，并在过程中显示几个对话框，但让我们先从 PrintDocument 组件开始。

## 使用 PrintDocument 组件

从“工具箱”窗口将 PrintDocument 组件拖动到“设计”窗口中的窗体上。这会向 Form1 类添加一个 PrintDocument 成员。如果显示 PrintDocument 对象的“属性”窗口，可以将其 (name) 属性的值更改为 PrintDocument。单击“事件”按钮并双击 PrintPage 事件以为其创建处理程序。PrintPageEventArgs^ 参数具有一个 Graphics 属性，该属性提供一个 Graphics 对象，你可以使用它来绘制准备打印的草图，如下所示：

```
private: System::Void printDocument1_PrintPage(
                         System::Object^  sender, System::Drawing::Printing::PrintPageEventArgs^  e)
{
     Sketch->Draw(e->Graphics);
}
```

真的，这难道不能再简单了吗，是吧？

## 实现打印操作

你需要一个打印对话框，以允许用户选择打印机并启动打印，因此从“工具箱”窗口将 PrintDialog 组件拖动到窗体上，并将 (name) 属性值更改为 printDialog。要将 printDocument 对象与对话框关联，请在值列的下拉列表中为对话框的 Document 属性选择 printDocument。为“文件 ➤ 打印”菜单项添加单击事件处理程序，并将此处理程序设置为打印工具栏按钮的处理程序。现在你只需在处理程序中添加代码以显示对话框以允许打印：

```
private: System::Void printToolStripMenuItem_Click(
                 System::Object^  sender, System::EventArgs^  e)
{
    if(printDialog->ShowDialog() == System::Windows::Forms::DialogResult::OK)
        printDocument->Print();
}
```

显示对话框，如果 ShowDialog() 返回的值是 DialogResult::OK，则为 printDocument 对象调用 Print() 函数以打印草图。就是这样！你在这里添加了两行代码，并在 PrintPage 事件处理程序中添加了一行代码，草图的基本打印功能现已可用。

显示打印对话框允许用户在打印开始之前选择打印机并更改打印作业的首选项。当然，你不必显示对话框即可打印草图。如果你想在不显示对话框的情况下立即打印草图，可以直接为 PrintDocument 对象调用 Print() 函数。

## 摘要

在本章中，你已实现将文档以磁盘格式存储的功能，该格式允许你读取文档并使用 MFC 和 CLR 支持的序列化过程重建其组成对象。你还实现了在 Sketcher 应用程序的本机 C++ 和 C++/CLI 版本中打印草图的功能。如果你熟悉两个版本的 Sketcher 中序列化和打印的工作原理，那么在任何 MFC 或 Windows Forms 应用程序中实现序列化和打印应该不会有太大困难。

## 练习

你可以从 www.wrox.com 下载本书中示例的源代码以及以下练习的解答。

- 1. 更新 Sketcher 中 OnPrint() 函数的代码，以便在文档的每一页底部以“第 n 页，共 m 页”的形式打印页码，其中 n 是当前页码，m 是总页数。
- 2. 作为对 Sketcher 中 CText 类的进一步增强，更改实现以使缩放与文本配合正常工作。（提示：在在线帮助中查找 CreatePointFont() 函数。）
- 3. 修改 CLR Sketcher，以便用户可以为元素选择自定义颜色。（提示：这将涉及添加新菜单项和工具栏按钮。在“工具箱”中查找有关自定义颜色选择的帮助。）
- 4. 向 CLR Sketcher 添加线条类型选项，用于线条样式模式：两条短划线，然后两个点，然后一条短划线，然后一个点。

## 本章所学内容

| 主题 | 概念 |
|---|---|
| 序列化 | 序列化是将对象传输到文件的过程。反序列化从文件中的数据重建对象。 |
| MFC 序列化 | 在 MFC 应用程序中序列化对象时，必须将类标识为可序列化。为此，请在类定义中使用 DECLARE_SERIALIZABLE() 宏，并在包含类实现的文件中使用 IMPLEMENT_SERIALIZABLE() 宏。 |
| MFC 应用程序中的可序列化类 | 要使类在 MFC 应用程序中可序列化，它必须以 CObject 作为基类，必须实现无参构造函数，并将 Serialize() 函数实现为类成员。 |
| C++/CLI 序列化 | 要将 C++/CLI 类标识为可序列化，必须使用 Serializable 特性对其进行标记。 |
| 序列化 C++/CLI 类 | 要使类在 C++/CLI 应用程序中可序列化，你必须：<br>- 使用 NonSerializable 特性标记任何不能或不应序列化的字段，<br>- 添加一个公共成员函数，用于在序列化对象时处理不可序列化的字段，该函数具有 void 返回类型和类型为 StreamingContext 的单个参数，并使用 OnSerializing 特性对其进行标记，<br>- 添加一个公共成员函数，用于在反序列化对象时处理未序列化的字段，该函数具有 void 返回类型和类型为 StreamingContext 的单个参数，并使用 OnDeserialized 特性对该函数进行标记，<br>- 向包含可序列化类的每个头文件添加 System::Runtime::Serialization 命名空间的 using 声明。 |
| 使用 MFC 打印 | 要在 MFC 应用程序中提供打印文档的功能，必须在文档视图类中实现 OnPreparePrint()、OnBeginPrinting()、OnPrepareDC()、OnPrint() 和 OnEndPrinting() 函数的版本。 |
| CPrintInfo 对象 | MFC 框架创建 CPrintInfo 对象以存储有关打印过程的信息。你可以将包含打印信息的自定义类对象的地址存储在 CPrintInfo 对象中的指针中。 |
| 在 C++/CLI 应用程序中打印 | 要在 Windows Forms 应用程序中实现打印，请向窗体添加 PrintDocument 组件，并实现 PrintPage 事件的处理程序以打印窗体。 |
| 在 C++/CLI 应用程序中实现打印用户界面 | 要在 Windows Forms 应用程序中实现打印 UI，请向窗体添加 PrintDialog 组件，并在启动打印的菜单项/工具栏按钮的 Click 处理程序中显示它。当使用 OK 按钮关闭打印对话框时，为 PrintDocument 对象调用 Print() 函数以打印窗体。 |

