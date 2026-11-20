

FontFamily^ family = gcnew FontFamily(L"Arial");
System::Drawing::Font^ font = gcnew System::Drawing::Font(family, 10,
FontStyle::Bold, GraphicsUnit::Point);

通过将字体名称传递给构造函数来创建 FontFamily 对象。Font 构造函数的参数包括字体系列、字体大小、字体样式，以及来自 GraphicsUnit 枚举的枚举值，用于定义字体大小的单位。可能的枚举值如下：

| World | 世界坐标系作为度量单位。 |
| :--- | :--- |
| Display | 度量单位为显示设备的单位：显示器为像素，打印机为 1/100 英寸。 |
| Pixel | 设备像素作为度量单位。 |
| Point | 度量单位为磅（1/72 英寸）。 |
| Inch | 度量单位为英寸。 |
| Document | 度量单位为文档单位，即 1/300 英寸。 |
| Millimeter | 毫米作为度量单位。 |

因此，前面的代码片段定义了一个 10 磅粗体 Arial 字体。请注意，片段中 Font 类型名称是完全限定的，因为 Windows Forms 应用程序中的窗体对象从 Form 基类继承了名为 Font 的属性，该属性标识窗体的默认字体。Windows Forms 应用程序主要支持 TrueType 字体，因此最好不要选择 Open Type 字体。如果您尝试使用不受支持的字体，或者计算机上未安装该字体，则将使用 Microsoft Sans Serif 字体。

## 创建画笔

System::Drawing::Brush 对象决定使用给定字体绘制字符串时所用的颜色；它还用于指定填充形状所用的颜色和纹理。您无法直接创建 Brush 对象，因为 Brush 是抽象类。您使用从 Brush 派生的 SolidBrush、TextureBrush 和 LinearGradientBrush 类类型来创建画笔。SolidBrush 对象是单色画笔，TextureBrush 对象是使用图像填充形状内部的画笔，而 LinearGradientBrush 是定义颜色渐变混合的画笔，通常介于两种颜色之间，也可能介于多种颜色之间。您将使用 SolidBrush 对象来绘制文本，创建方法如下：

```
SolidBrush^ brush = gcnew SolidBrush(Color::Red);
```

这将创建一个实心画笔，用于以红色绘制文本。

## 选择字体

您可以通过向 Form1 类添加类型为 System::Drawing::Font^、名为 textFont 的私有变量，来存储当前 Font 对象的引用，以便在 CLR Sketcher 创建 Text 元素时使用。必须使用完全限定的类型名称，以避免与名为 Font 的继承属性混淆。在 Form1 构造函数中将 textFont 初始化为 Font，后者是指定窗体默认字体的窗体属性。请务必在构造函数体中 // TODO: 注释之后执行此操作；如果您尝试在初始化列表中对其进行初始化，程序将失败，因为此时 Font 尚未定义。

您可以添加一个工具栏按钮，以允许用户选择用于输入文本的字体，例如一个带有表示字体的 F 位图的按钮。为按钮的 (name) 属性指定合适的值，例如 toolStripFontButton，并为其添加 Click 事件处理程序。

工具箱窗口有一个用于选择字体的标准对话框，它将显示系统上可用的所有字体，并允许选择字体样式和大小。选择 Form1.h 的设计窗口，并从工具箱窗口将 FontDialog 控件拖动到窗体上。toolStripFontButton 的 Click 事件处理程序可以显示字体对话框：

```
private: System::Void toolStripButton_Click(
 System::Object^ sender, System::EventArgs^ e)
{
 if(fontDialog1->ShowDialog() == System::Windows::Forms::DialogResult::OK)
 {
 textFont = fontDialog1->Font;
 }
```

您通过调用其 ShowDialog() 函数来显示对话框，就像处理笔对话框一样。如果函数返回 DialogResult::OK，则表示对话框是通过单击确定按钮关闭的。在这种情况下，您从对话框对象的 Font 属性中检索所选字体，并将其存储在 Form1 类对象的 textFont 变量中。如果需要，可以尝试一下。字体对话框将如图 18-23 所示。

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1157_0.png)

## 图 18-23

## 定义文本元素类

TextElement 元素类型将像其他元素类型一样以 Element 作为基类，因此您可以多态地调用 Draw() 函数。文本元素的位置和颜色等基本信息将记录在从基类继承的成员中，但您需要添加额外成员来存储文本以及与字体相关的信息。以下是该类的初始定义：

```
public ref class TextElement : Element
{
protected:
 String^ text;
 SolidBrush^ brush;
 Font^ font;
```

```
public:
TextElement(Color color, Point p, String^ text, Font^ font)
{
	this->color = color;
	brush = gcnew SolidBrush(color);
	position = p;
	this->text = text;
	this->font = font;
	int height = font->Height; // Height of text string
	int width = static_cast<int>(font->Size * text->Length); // Width of string
	boundRect = System::Drawing::Rectangle(position, Size(width, height));
	boundRect.Inflate(2, 2); // Allow for descenders
}
```

```
virtual void Draw(Graphics^ g) override
{
	brush->Color = highlighted ? highlightColor : color;
	g->TranslateTransform(safe_cast<float>(position.X),
		safe_cast<float>(position.Y));
	g->DrawString(text, font, brush, Point(0, 0));
	g->ResetTransform();
}
```

我选择 TextElement 类型名称，而不是仅使用 Text，以避免与名为 Text 的 Form 类成员混淆。TextElement 对象具有用于存储文本字符串、字体以及用于绘制文本的画笔的成员。

确定文本元素的边界矩形会带来轻微的复杂性，因为它取决于字体的磅大小，并且需要从字体大小计算宽度和高度。高度很容易确定，因为字体对象具有 Height 属性，可提供字体的行间距，这对文本字符串的高度是一个很好的估计。Size 属性返回字体的 em 大小（即字母 M 的宽度），因此您可以通过将 em 大小乘以字符串中的字符数，来获取字符串所占矩形宽度的宽松估计。我将矩形膨胀了两个单位，因为行间距并不总能得出考虑下降字符（如小写 p 和 q）的边界矩形。

## 创建文本对话框

创建 TextElement 元素时，您需要从键盘输入文本，因此需要一个对话框来管理此操作。转到解决方案资源管理器窗口，右键单击项目名称，从菜单中单击添加 -> 新建项，向 CLR Sketcher 添加一个新窗体。将名称输入为 TextDialog。将窗体的 Text 属性更改为 Create Text Element，并更改属性使其成为对话框，就像处理 PenDialog 一样；这涉及将 FormBorderStyle 属性更改为 FixedDialog，并将 MinimizeBox、MaximizeBox、ControlBox 属性设置为 false。

下一步是添加用于关闭对话框的按钮。向文本对话框添加确定按钮和取消按钮，并适当设置其 DialogResult 属性值。分别将 (name) 属性值更改为 textOKButton 和 textCancelButton。将 TextDialog 的 AcceptButton 属性值设置为 textOKButton，将 CancelButton 属性值设置为 textCancelButton。

## 使用文本框

TextBox 控件允许输入单行或多行文本，因此它当然可以满足您在此处的需求。通过从工具箱窗口将 TextBox 拖动到设计窗口中的对话框，将其添加到文本对话框。默认情况下，TextBox 允许输入单行文本，您可以在此处保持此设置。当您想要允许多行输入时，请在设计窗口中单击 TextBox 右侧的箭头，并单击复选框以启用 Multiline。TextBox 的 Text 属性提供对输入的访问，并将其作为 String 对象提供。

理想情况下，您希望文本对话框打开时焦点位于用于输入文本的框上。然后，您可以在对话框打开后立即输入文本，并按 Enter 键将其关闭，就像选择了确定按钮一样。最初具有焦点的控件由对话框上控件的制表顺序决定，这取决于控件的 TabIndex 属性值。如果将文本框的 TabIndex 属性设置为 0，并将确定和取消按钮分别设置为 1 和 2，则当对话框最初显示时，文本框将获得焦点。制表顺序还定义了按 Tab 键时焦点更改的顺序。您可以通过从主菜单中选择 视图 > 制表顺序 来显示对话框设计窗口中控件的制表顺序；再次选择该菜单项将删除制表顺序的显示。

textBox1 控件将存储您输入的字符串，但由于它是对话框对象的私有成员，因此无法直接访问。您必须添加一种机制来从对话框对象中检索字符串。另一个问题是，textBox1 控件将保留您输入的文本，并在下次打开对话框时显示它。您可能不希望发生这种情况，因此需要一种方法来重置 textBox1 的 Text 属性。您可以向 TextDialog 类添加一个公共属性来处理这两个问题。在 #pragma endregion 指令之后，将以下代码添加到 TextDialog 类定义中：

```
// Property to access the text in the edit box
public property String^ TextString
{
    String^ get() { return textBox1->Text; }
    void set(String^ text) { textBox1->Text = text; }
}
```

TextString 属性的 get() 函数使您输入的字符串可用，而 set() 函数使您能够重置它。

如果文本以当前字体显示在编辑框中，那将很好，这样用户就可以判断它是否是自己想要的。这将提供一个机会来取消文本输入并更改为另一种字体。在前一个属性之后，向 TextDialog 类添加以下属性：

```
// Set the edit box font
public property System::Drawing::Font^ TextFont
{
    void set(System::Drawing::Font^ font) { textBox1->Font = font; }
}
```

这是一个仅设置属性，您可以使用它来设置编辑框对象 textBox1 的字体。

