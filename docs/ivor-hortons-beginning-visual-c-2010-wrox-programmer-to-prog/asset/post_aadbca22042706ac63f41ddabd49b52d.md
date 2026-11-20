
FontFamily^ family = gcnew FontFamily(L"Arial");
System::Drawing::Font^ font = gcnew System::Drawing::Font(family, 10,
FontStyle::Bold, GraphicsUnit::Point);

You create the FontFamily object by passing the name of the font to the constructor. The arguments to the Font constructor are the font family, the size of the font, the font style, and an enumerator from the GraphicsUnit enumeration that defines the units for the font size. The possible enumerator values are as follows:

| World | The world coordinate system is the unit of measure. |
| :--- | :--- |
| Display | The unit of measure is that of the display device: pixels for monitors, and 1/100 inch for printers. |
| Pixel | A device pixel is the unit of measure. |
| Point | The unit of measure is a point (1/72 inch). |
| Inch | The unit of measure is the inch. |
| Document | The unit of measure is the document unit, which is 1/300 inch. |
| Millimeter | The millimeter is the unit of measure. |

Thus, the previous code fragment defines a 10-point bold Arial font. Note that the Font type name is fully qualified in the fragment because a form object in a Windows Forms application inherits a property with the name Font from the Form base class that identifies the default font for the form. Windows Forms applications support TrueType fonts primarily, so it is best not to choose Open Type fonts. If you attempt to use a font that is not supported, or the font is not installed on your computer, the Microsoft Sans Serif font will be used.

## Creating Brushes

A System::Drawing::Brush object determines the color used to draw a string with a given font; it is also used to specify the color and texture used to fill a shape. You can't create a Brush object directly because Brush is an abstract class. You create brushes using the SolidBrush, the TextureBrush, and the LinearGradientBrush class types derived from Brush. A SolidBrush object is a brush of a single color, a TextureBrush object is a brush that uses an image to fill the interior of a shape, and a LinearGradientBrush is a brush defining a color gradient blend, usually between two colors, but also possibly among several colors. You will use a SolidBrush object to draw text, which you create like this:

```
SolidBrush^ brush = gcnew SolidBrush(Color::Red);
```

This creates a solid brush that will draw text in red.

## Choosing a Font

You can store a reference to the current Font object, to be used when CLR Sketcher is creating Text elements, by adding a private variable of type System::Drawing::Font^, and with the name textFont, to the Form1 class. You must use the fully qualified type name to avoid confusion with the inherited property with the name Font. Initialize textFont in the Form1 constructor to Font, which is a form property specifying the default font for the form. Be sure to do this in the body of the constructor following the // TODO: comment; if you attempt to initialize it in the initialization list, the program will fail because Font is not defined at this point.

You can add a toolbar button to allow the user to select a font for entering text, perhaps a button with a bitmap representation of F for font. Give the button a suitable value for the (name) property, such as toolStripFontButton, and add a Click event handler for it.

The Toolbox window has a standard dialog for choosing a font that will display all the fonts available on your system and allow selection of the font style and size. Select the Design window for Form1.h and drag a FontDialog control from the Toolbox window to the form. The Click event handler for the toolStripFontButton can display the font dialog:

```
private: System::Void toolStripButton_Click(
 System::Object^ sender, System::EventArgs^ e)
{
 if(fontDialog1->ShowDialog() == System::Windows::Forms::DialogResult::OK)
 {
 textFont = fontDialog1->Font;
 }
```

You display the dialog by calling its ShowDialog() function, as you did for the pen dialog. If the function returns DialogResult::OK, you know the dialog was closed with the OK button. In this case, you retrieve the chosen font from the Font property for the dialog object, and store it in the textFont variable in the Form1 class object. You can try this out if you want. The Font dialog will look like Figure 18-23.

![](img/cd2ccde59e96c04ece6f9813fb59cffa_1157_0.png)

## FIGURE 18-23

## Defining the Text Element Class

The TextElement element type will have Element as a base class like the other element types, so you can call the Draw() function polymorphically. Basic information about the location and color of the text element will be recorded in the members inherited from the base class, but you need to add extra members to store the text and information related to the font. Here's the initial definition of the class:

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

I chose the TextElement type name, rather than just Text, to avoid confusion with a member of the Form class with the name Text. A TextElement object has members to store the text string, the font, and the brush to used to draw the text.

Determining the bounding rectangle for a text element introduces a slight complication in that it depends on the point size of the font, and you have to figure out the width and height from the font size. The height is easy because the font object has a Height property that makes the font's line spacing available, which is a good estimate for the height of the text string. The Size property returns the em size of the font (which is the width of the letter M), so you can get a generous estimate of the width of the rectangle the string will occupy by multiplying the em size by the number of characters in the string. I have inflated the rectangle by two because the line spacing doesn't always result in a bounding rectangle that takes account of descenders such as in lowercase ps and qs.

## Creating the Text Dialog

You'll want to enter text from the keyboard when you create a TextElement element, so you need a dialog to manage this. Go to the Solution Explorer window, and add a new form to CLR Sketcher by right-clicking the project name and clicking Add -> New Item from the menu. Enter the name as TextDialog. Change the Text property for the form to Create Text Element, and change the properties to make it a dialog as you did for PenDialog; this involves changing the FormBorderStyle property to FixedDialog and setting MinimizeBox, MaximizeBox, ControlBox properties to false.

The next step is to add buttons to close the dialog. Add an OK button and a Cancel button to the text dialog with the DialogResult property values set appropriately. Change the (name) property values to textOKButton and textCancelButton respectively. Set the AcceptButton property value for TextDialog to textOKButton and the CancelButton property value to textCancelButton.

## Using a Text Box

A TextBox control allows a single line or multiple lines of text to be entered, so it certainly covers what you want to do here. Add a TextBox to the text dialog by dragging it from the Toolbox window to the dialog in the Design window. By default, a TextBox allows a single line of text to be entered, and you can stick with that here. When you want to allow multiple lines of input, you click the arrow to the right on the TextBox in the Design window, and click the checkbox to enable Multiline. The Text property for the TextBox provides access to the input and makes it available as a String object.

Ideally, you want the text dialog to open with the focus on the box for entering text. Then you can enter the text immediately after the dialog opens, and press enter to close it as if you had selected the OK button. The control that has the focus initially is determined by the tab order of the controls on the dialog, which depends on the value of the TabIndex property for the controls. If you set the TabIndex property for the text box to 0 and the OK and Cancel buttons to 1 and 2 respectively, this will result in the text box having the focus when the dialog initially displays. The tab order also defines the sequence in which the focus changes when you press the tab key. You can display the tab order for the controls in the Design window for the dialog by selecting View > Tab Order from the main menu; selecting the menu item again removes the display of the tab order.

The textBox1 control will store the string you enter, but because this is a private member of the dialog object, it is not accessible directly. You must add a mechanism to retrieve the string from the dialog object. Another problem is that the textBox1 control will retain the text you enter and display it the next time the dialog is opened. You probably don’t want this to occur, so you need a way to reset the Text property of textBox1. You can add a public property to the TextDialog class that will deal with both difficulties. Add the following code to the TextDialog class definition, following the #pragma endregion directive:

```
// Property to access the text in the edit box
public property String^ TextString
{
    String^ get() { return textBox1->Text; }
    void set(String^ text) { textBox1->Text = text; }
}
```

The get() function for the TextString property makes the string you enter available, and the set() function enables you to reset it.

It would be nice if the text appeared in the edit box in the current font so that the user could tell whether it’s what he or she wants. This will provide an opportunity to cancel the text entry and change to another font. Add the following property to the TextDialog class, following the preceding one:

```
// Set the edit box font
public property System::Drawing::Font^ TextFont
{
    void set(System::Drawing::Font^ font) { textBox1->Font = font; }
}
```

This is a set-only property that you can use to set the font for the edit box object textBox1.
