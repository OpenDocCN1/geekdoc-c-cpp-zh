
| Member Name | Description |
|---|---|
| MinimizeBox | Gets or sets a value indicating whether the Minimize button is displayed in the title bar of the form |
| MinimumSize | Gets the minimum size to which the form can be resized |
| Modal | Gets a value indicating whether this form is displayed modally |
| Name | Gets or sets the name of the control |
| Opacity | Gets or sets the opacity level of the form |
| Right | Gets the distance between the right edge of the control and the left edge of its container |
| RightToLeft | Gets or sets whether the alignment of the control's elements is reversed to support locales using right-to-left fonts |
| ShowInTaskbar | Gets or sets a value indicating whether the form is displayed in the Windows taskbar |
| Size | Gets or sets the size of the form |
| StartPosition | Gets or sets the starting position of the form at run time |
| TabStop | Gets or sets a value indicating whether the user can give the focus to this control using the Tab key |
| Text | Gets or sets the text associated with this control |
| Top | Gets or sets the top coordinate of the control |
| Visible | Gets or sets a value indicating whether the control is visible |
| Width | Gets or sets the width of the control |

Table 10-7 (continued)

Figure 10-11 shows a CreateForm2 class that instantiates a Form object and sets several of its properties: a caption and a Help button with a question mark are set in the title bar, and the Minimize and Maximize buttons that usually appear on a Form are removed. Figure 10-12 shows the output.

```
using System.Windows.Forms;
public class CreateForm2
{
    public static void Main()
    {
        Form form2 = new Form();
        form2.Text = "This is a Form2 Form";
        form2.HelpButton = true;
        form2.MaximizeBox = false;
        form2.MinimizeBox = false;
        form2.ShowDialog();
    }
}
```

![](img/eb7f478c8faf5839c481ed4df6f56c8b_455_0.png)

Figure 10-11 CreateForm2 class

Figure 10-12 Output of CreateForm2 program

## TWO TRUTHS AND A LIE: CREATING A Form

- 1. You cannot create an instance of the Form class because its constructor is private.
- 2. By default, a Form contains neither a caption nor components, but it does possess a title bar with an icon.
- 3. You can change the appearance, size, color, and window management features of a Form by setting its properties.

This is a false statement. You can create an instance of the Form class. This is different from the MessageBox class, in which you cannot create an instance but must use an instance of the Show() method.

## CREATING A Form THAT IS A PROGRAM'S MAIN WINDOW

You can instantiate a Form within an application and use the ShowDialog() method to display it, as in Figure 10-11. More frequently, you create a child class from Form that becomes the main window of an application. When you create a new main window, you must complete two steps:

- You must derive a new custom class from the base class System.Windows.Forms.Form.
- You must write a Main() method that calls the Application.Run() method, and you must pass an instance of your newly created Form class as an argument. This activity starts the program and makes the form visible.

Figure 10-13 shows the simplest program you can write that creates a new main window for a program. The class name is Window1; it extends the Form class, as you can see by the shaded colon and base class name in the class header.

```
using System.Windows.Forms;
public class Window1 : Form
{
    public static void Main()
    {
        Application.Run(new Window1());
    }
}
```

Figure 10-13 Window1 class

> Later in this chapter, you will learn to create a Form using Visual Studio IDE. Here, you learn to create one "by hand" so you better understand how Windows IDE works automatically.

> You learned about inheritance and the syntax of using the colon and the base class name in Chapter 8.

> The statement Application.Run(new Window1()); creates an unnamed instance of the Window1 class. Alternatively, you could instantiate a named window object using Window1 aWindow = new Window1(); and then call Application.Run(aWindow); However, because this application never needs to use the name aWindow, there is no need to provide the new Window1 object with a unique identifier.

The Window1 class in Figure 10-13 contains a single method: a Main() method that calls the Application.Run() method, passing a new instance of the Window1 class. Figure 10-14 shows the output. The Form created has no title and contains no components, but it has a title bar that displays an icon and Minimize, Restore, and Close buttons in the expected locations.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_457_0.png)

Figure 10-14 Output of Window1 program

The Application.Run() method processes messages from the operating system to the application. Without the call to Application.Run(), the program would compile and execute, but the program would end without displaying the window.

When you want to add property settings to a program's main window, you can do so within the class constructor. Figure 10-15 shows a Window2 class in which the Size and Text attributes of a Window are set. The keyword this in the constructor method refers to "this Form being constructed"; you could eliminate this, and the constructor would work in the same way. To set the Size property, you must instantiate a System.Drawing.Size object. Its constructor takes two parameters. The first indicates the horizontal size, or width, of a component; the second indicates the vertical size (or height) of a component. Setting the Size to System.Drawing.Size(500, 100) creates a window that is five times wider than it is tall. The Text property supplies the caption that appears in the window's title bar. Figure 10-16 shows the created Window2 object.

```
using System.Windows.Forms;
public class Window2 : Form
{
    public Window2()
    {
        this.Size = new System.Drawing.Size(500, 100);
        this.Text = "This is a Window2 Object";
    }
    public static void Main()
    {
        Application.Run(new Window2());
    }
}
```

Figure 10-15 Window2 class

![](img/eb7f478c8faf5839c481ed4df6f56c8b_458_0.png)

## TWO TRUTHS AND A LIE: CREATING A FORM THAT IS A PROGRAM'S MAIN WINDOW

- 1. When you create a new main window for a program, you must derive a new custom class from the base class System.Windows.Forms.Form and you must write a Main() method that calls the Application.Run() method.
- 2. The Application.Run() method processes messages from the operating system to the application, without the method call, a program would compile and execute, but the program would end without displaying the window.
- 3. The System.Drawing.Size() constructor takes two parameters; the first indicates the vertical size (or height) of a component, and the second indicates the ratio of the height to the width.

## PLACING A Button ON A Window

Although it has interesting dimensions, the window in Figure 10-16 is not yet as useful as a MessageBox. However, a window is more flexible than a MessageBox because you can place manipulatable Window controls wherever you like on the surface of the Window.

One type of control the user can manipulate is a Button. A Button is a GUI object you can click to cause some action. (Alternatively, you can press the Enter key if the Button has focus.) You can create your own Button objects by using the Button class. This class contains more than 60 properties; two of the most useful are its Text and Location properties. You use the Text property to set a Button's label. You can use the Location property to position a Button relative to the upper-left corner of the Form (or any other ContainerControl object) that contains it.

When you set the Location property, you instantiate a System.Drawing.Point object and supply two integer arguments to its constructor. The first argument represents a number of horizontal pixels to the right of the upper-left corner of a Form (or other container). The second argument represents the vertical position down from the top. For example, 0, 0 is the upper-left corner, and 10, 200 is a little to the right but much further down.

Figure 10-17 shows WindowWithButton class that descends from Form. The class declares a Button named button1. The class constructor sets the form size to 300 by 150—a size that is twice as wide as it is tall. The Form's Text property is set, as is the Button's Text property. The Button is located at Point (25, 50), not very far from the Form's left side. Figure 10-18 shows the resulting Form—a Window with Text in the title bar and a clickable Button with text.
