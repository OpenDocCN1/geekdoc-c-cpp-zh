

如果显示调色板的“颜色”窗口不可见，请在显示位图的窗口中右键单击，并从弹出菜单中选择“显示颜色”窗口。与 Sketcher 的本机版本一样，在“颜色”窗口中右键单击一种颜色可设置背景色，左键单击一种颜色可设置前景色。使用图像编辑器工具时，在位图中绘制时按住左鼠标按钮不放会使用前景色，按住右鼠标按钮不放会使用背景色。使用图像编辑器工具栏按钮绘制自己的图像，以表示 Line 菜单项动作。然后可以在添加下一个位图之前保存文件。您可以添加三个与 Rectangle、Circle 和 Curve 菜单项动作对应的更多位图，以完成元素集。要添加每个位图，可以在资源视图窗口中右键单击 Bitmap 文件夹名称，并从弹出菜单中选择“插入位图”。您应该在资源视图的 Bitmap 文件夹中得到四个项目，如图 15-22 所示。

![](img/285328c3dc38864544b261ce1963585c_980_0.png)

在 app.rc 中为颜色工具栏按钮创建四个更多位图资源。文件名和 ID 可以采用与元素类型位图相同的原则，因此文件将是 black.bmp、red.bmp、green.bmp 和 blue.bmp，ID 将是 IDB_BLACK、IDB_RED、IDB_GREEN 和 IDB_BLUE。

现在可以返回设计窗口以添加工具栏按钮。单击工具条上 Add ToolStripButton 图标旁边的向下箭头，以显示图 15-23 所示的列表。

![](img/285328c3dc38864544b261ce1963585c_980_1.png)

选择列表顶部的 Button 项，向工具条添加按钮。然后可以右键单击新按钮，从弹出菜单中选择“设置图像”，并在显示的对话框中选择 line.bmp。在对话框中选择“打开”按钮，为工具栏按钮设置此图像。

右键单击新的线条按钮并显示其属性。在属性窗口中，将设计组中 (Name) 属性的值更改为 toolStripLineButton。还可以将 ToolTipText 属性的值更改为有用的内容，例如 Draw lines。

DisplayStyle 属性决定按钮在工具栏上的显示方式。默认值是 Image，这会导致仅显示位图图像。可以将其更改为 Text，这会导致仅显示 Text 属性的值而不显示图像。我们需要为 Text 属性的值提供简短且有意义的内容，因此我只选择了形状的名称，例如用于绘制圆形的按钮选择 Circles。将 DisplayStyle 的值设置为 ImageAndText 会导致同时显示图像和 Text 属性的值。

为了与标准按钮保持一致，您确实希望新按钮是透明的。要实现此目的，请将每个按钮的 ImageTransparentColor 属性值设置为 White。

选择“事件”按钮以显示按钮的事件。您不想为该按钮创建新的处理程序，因为 Line 菜单项的处理程序工作正常。单击按钮 Click 事件值列中的向下箭头，以显示可用的处理程序函数，如图 15-24 所示。

![](img/285328c3dc38864544b261ce1963585c_981_0.png)

### 图 15-24

从列表中选择 lineToolStripMenuItem_Click 处理程序，将此函数注册为按钮 Click 事件的委托。重复此过程以创建用于绘制矩形、圆形和曲线的元素工具栏按钮，并在每种情况下，将 Click 事件处理程序设置为相应菜单项的 Click 事件处理程序。

在添加元素颜色按钮之前，单击工具栏上 Add ToolStripButton 图标旁边的向下箭头，并从列表中选择 Separator；这将插入一个分隔符，用于将元素类型按钮组与颜色组分开。现在可以添加四个颜色按钮，其 Click 事件处理程序与相应菜单项的处理程序相同。不要忘记以与元素类型按钮相同的方式设置按钮属性。

当更改元素类型或绘制颜色时，工具栏按钮不会更新，因此需要为此添加一些代码。可以向 Form1 类添加两个私有函数，一个用于更新元素按钮的状态，另一个用于更新颜色按钮的状态。可以在类视图中右键单击 Form1，并从弹出菜单中选择“添加 > 添加函数...”来添加这些函数。以下是第一个函数的代码：

```
```
// Set the state of the element type toolbar buttons
void SetElementTypeButtonsState(void)
{
toolStripLineButton->Checked = elementType == ElementType::LINE;
toolStripRectangleButton->Checked = elementType == ElementType::RECTANGLE;
toolStripCircleButton->Checked = elementType == ElementType::CIRCLE;
toolStripCurveButton->Checked = elementType == ElementType::CURVE;
}
```
```

调用此函数将根据 elementType 的值设置所有四个元素类型按钮的状态。因此，与 elementType 匹配的按钮将被设置为选中。

设置颜色按钮选中状态的函数的工作方式完全相同：

```
// Set the state of the color toolbar buttons
void SetColorButtonsState(void)
{
toolStripBlackButton->Checked = color == Color::Black;
toolStripRedButton->Checked = color == Color::Red;
toolStripGreenButton->Checked = color == Color::Green;
toolStripBlueButton->Checked = color == Color::Blue;
}
```

要正确设置按钮的初始状态，必须在 Form1 类构造函数中调用这两个函数：

```
Form1(void) : elementType(ElementType::LINE), color(Color::Black)
{
InitializeComponent();
//
SetElementTypeButtonsState();
SetColorButtonsState();
}
```

还必须在元素类型或当前绘制颜色发生变化时更新按钮的状态。元素类型菜单项的每个 Click 事件处理程序都必须调用 SetElementTypeButtonsState() 函数，因此请像这样修改所有四个处理程序函数：

```
System::Void lineToolStripMenuItem_Click(
System::Object^ sender, System::EventArgs^ e)
{
elementType = ElementType::LINE;
SetElementTypeButtonsState();
}
```

可以以类似的方式向处理颜色菜单项 Click 事件的每个函数中添加一条语句：

```
System::Void blackToolStripMenuItem_Click(
System::Object^ sender, System::EventArgs^ e)
{
color = Color::Black;
SetColorButtonsState();
}
```

如果现在重新编译 CLR Sketcher 并执行它，您应该会看到类似于图 15-25 所示窗口的应用程序版本。

![](img/285328c3dc38864544b261ce1963585c_983_0.png)

### 图 15-25

图 15-25 显示了红色按钮的工具提示文本，您会发现无论使用工具栏还是菜单来选择元素类型和绘制颜色，菜单项的选中状态都能正常工作。您现在拥有一个 CLR 版本的 Sketcher，它与本章前面开发的 MFC 版本基本相同。两个版本的 Sketcher 在后续章节中不会完全对应，但主要功能将同时存在于两者中。

## 总结

在本章中，您学习了 MFC 如何将消息与类成员函数关联以进行处理，并编写了第一个消息处理程序。编写 Windows 程序的大部分工作是编写消息处理程序，因此很好地掌握此过程非常重要。当我们考虑其他消息处理程序时，您会发现添加它们的过程完全相同。

您还扩展了 MFC 应用程序向导生成的程序中的标准菜单和工具栏，这为下一章中添加的应用程序代码提供了良好的基础。尽管目前内部尚无功能，但菜单和工具栏的操作看起来非常专业，这要归功于应用程序向导生成的框架和事件处理程序向导。

您学习了如何在 Sketcher 程序的 CLR 版本中创建菜单和工具栏，以及如何处理事件以提供与 MFC 版本等效的功能。

在下一章中，您将添加两个版本的 Sketcher 所需的代码，以便在视图中绘制元素，并使用在此处创建的菜单和工具栏按钮来选择要绘制的内容和颜色。这是 Sketcher 程序开始名副其实的地方。

