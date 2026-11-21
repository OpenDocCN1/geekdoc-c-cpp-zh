
Table 11-1 shows the 26 direct descendants of Control and some commonly used descendants of those classes. It does not show all the descendants that exist; rather, it shows only the descendants covered in this chapter. For example, the ButtonBase class is the parent of Button, a class you used in Chapter 10. In this chapter, you will use two other ButtonBase children—CheckBox and RadioButton. This chapter cannot cover every Control that has been invented; however, after you learn to use some Controls, you will find that others work in much the same way. You also can read more about them in the Visual Studio Help documentation.

| Class | Commonly Used Descendants |
| :--- | :--- |
| Microsoft.WindowsCE.Forms.DocumentList | |
| System.Windows.Forms.AxHost | |
| System.Windows.Forms.ButtonBase | Button, CheckBox, RadioButton |
| System.Windows.Forms.DataGrid | |
| System.Windows.Forms.DataGridView | |
| System.Windows.Forms.DateTimePicker | |
| System.Windows.Forms.GroupBox | |
| System.Windows.Forms.Integration.ElementHost | |
| System.Windows.Forms.Label | LinkLabel |
| System.Windows.Forms.ListControl | ListBox, ComboBox, CheckedListBox |
| System.Windows.Forms.ListView | |
| System.Windows.Forms.MdiClient | |
| System.Windows.Forms.MonthCalendar | |
| System.Windows.Forms.PictureBox | |
| System.Windows.Forms.PrintPreviewControl | |
| System.Windows.Forms.ProgressBar | |
| System.Windows.Forms.ScrollableControl | |
| System.Windows.Forms.ScrollBar | |
| System.Windows.Forms.Splitter | |
| System.Windows.Forms.StatusBar | |
| System.Windows.Forms.TabControl | |
| System.Windows.Forms.TextBoxBase | |
| System.Windows.Forms.ToolBar | |
| System.Windows.Forms.TrackBar | |
| System.Windows.Forms.TreeView | |
| System.Windows.Forms.WebBrowserBase | |

Table 11-1 Classes derived from System.Windows.Forms.Control

Because Controls are all relatives, they share many of the same attributes. Each Control has more than 80 public properties and 20 protected ones. For example, each Control has a Font and a ForeColor that dictate how its text is displayed, and each Control has a Width and Height. Table 11-2 shows just some of the public properties associated with Controls in general; reading through them will give you an idea of the Control attributes that you can change.

| Property | Description |
|---|---|
| AllowDrop | Gets or sets a value indicating whether the control can accept data that the user drags onto it |
| Anchor | Gets or sets the edges of the container to which a control is bound and determines how a control is resized with its parent |
| BackColor | Gets or sets the background color for the control |
| BackgroundImage | Gets or sets the background image displayed in the control |
| Bottom | Gets the distance, in pixels, between the bottom edge of the control and the top edge of its container's client area |
| Bounds | Gets or sets the size and location of the control, including its nonclient elements, in pixels, relative to the parent control |
| CanFocus | Gets a value indicating whether the control can receive focus |
| CanSelect | Gets a value indicating whether the control can be selected |
| Capture | Gets or sets a value indicating whether the control has captured the mouse |
| Container | Gets the IContainer that contains the Component (inherited from Component) |
| ContainsFocus | Gets a value indicating whether the control or one of its child controls currently has the input focus |
| Cursor | Gets or sets the cursor that is displayed when the mouse pointer is over the control |
| Disposing | Gets a value indicating whether the base Control class is in the process of disposing |
| Dock | Gets or sets which control borders are docked to its parent control and determines how a control is resized with its parent |
| Enabled | Gets or sets a value indicating whether the control can respond to user interaction |
| Focused | Gets a value indicating whether the control has input focus |
| Font | Gets or sets the font of the text displayed by the control |
| ForeColor | Gets or sets the foreground color of the control |
| HasChildren | Gets a value indicating whether the control contains one or more child controls |
| Height | Gets or sets the height of the control |
| IsDisposed | Gets a value indicating whether the control has been disposed of |
| Left | Gets or sets the distance, in pixels, between the left edge of the control and the left edge of its container's client area |
| Location | Gets or sets the coordinates of the upper-left corner of the control relative to the upper-left corner of its container |
| Margin | Gets or sets the space between controls |
| ModifierKeys | Gets a value indicating which of the modifier keys (Shift, Ctrl, and Alt) is in a pressed state |
| MouseButtons | Gets a value indicating which of the mouse buttons is in a pressed state |
| MousePosition | Gets the position of the mouse cursor in screen coordinates |
| Name | Gets or sets the name of the control |
| Parent | Gets or sets the parent container of the control |
| Right | Gets the distance, in pixels, between the right edge of the control and the left edge of its container's client area |
| Size | Gets or sets the height and width of the control |
| TabIndex | Gets or sets the tab order of the control within its container |
| TabStop | Gets or sets a value indicating whether the user can give focus to the control using the Tab key |
| Text | Gets or sets the text associated with this control |
| Top | Gets or sets the distance, in pixels, between the top edge of the control and the top edge of its container's client area |
| TopLevelControl | Gets the parent control that is not parented by another Windows Forms control; typically, this is the outermost Form in which the control is contained |
| Visible | Gets or sets a value indicating whether the control and all its parent controls are displayed |
| Width | Gets or sets the width of the control |

Table 11-2 (continued)

NOTE: The description of each property in Table 11-2 indicates whether the property is read-only; such properties only get values and do not set them.

NOTE: In Chapter 10, you learned about the Button Control and how to declare a Button. You learned that you could change Button properties such as its Text either by typing statements or using the Properties window in Visual Studio. All the other controls you learn about in this chapter can be manipulated in the same ways.

## TWO TRUTHS AND A LIE: UNDERSTANDING Controls

- 1. The Control class implements basic functionality required by GUI objects that a user sees on the screen.
- 2. Most Controls have Font and ForeColor properties.
- 3. Every Control has Width and Height properties.

## CREATING A Form WITH Labels

A Label is one of the simplest GUI Control objects you can place on a Form. The Label class descends directly from Control. Typically, you use a Label to provide descriptive text for another Control object (for example, to tell the user what pressing a Button will accomplish). You can also use a Label to display other text information on a Form.

Creating a Label is very similar to creating a Button. You can manually create a Label by using the class name and an identifier and then calling the class constructor. For example:

```
private Label label1;
label1 = new Label();
```

Alternatively, you could use the fully qualified class name and the this reference with the Label object, as in the following:

```
private System.Windows.Forms.Label label1;
this.label1 = new System.Windows.Forms.Label();
```

As when you created Button objects in Chapter 10, it is almost always more convenient to use the Visual Studio IDE to design Forms than it is to write the code statements. Figure 11-2 shows a Form created in the IDE. Three Labels have been dragged onto a Form. The Text property of the Form has been set to “Form With Three Labels”, and the Text property of each Label has been set. Additionally, a different Font has been selected for each Label.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_497_0.png)

Figure 11-2 Form generated by FormWithThreeLabels program

Within the Form1.Designer.cs file in Visual Studio, three lines of code are generated as follows:

```
private System.Windows.Forms.Label label1;
private System.Windows.Forms.Label label2;
private System.Windows.Forms.Label label3;
```

These lines declare the three Labels just as you could have by typing the statements yourself.

To create this Form, the programmer only had to drag three objects and type four strings—one for the Form caption and three for the contents of the Labels. Then the programmer selected a font for each Label from a drop-down list in the Properties window. These actions generate all the code in Figure 11-3. (You must expand the code to see it. To do so, you can click the + in the method node to the left of the gray box that contains Windows Form Designer generated code, or you can double-click the gray box.) More than 30 statements are generated. By using the Visual Studio Designer, you save lots of time and eliminate many chances for error.

When you hover your mouse over the gray box, you can preview the collapsed code.

```
private void InitializeComponent()
{
    this.label1 = new System.Windows.Forms.Label();
    this.label2 = new System.Windows.Forms.Label();
    this.label3 = new System.Windows.Forms.Label();
    //
    // SuspendLayout();
    //
    // label1
    //
    this.label1.AutoSize = true;
    this.label1.Font = new System.Drawing.Font
        ("Book Antiqua", 20.25F,
        System.Drawing.FontStyle.Regular,
        System.Drawing.GraphicsUnit.Point, ((byte)(0)));
    this.label1.Location = new
        System.Drawing.Point(72, 42);
    this.label1.Name = "label1";
    this.label1.Size = new System.Drawing.Size(207, 32);
    this.label1.TabIndex = 0;
    this.label1.Text = "C Sharp Optical";
    //
    // label2
    //
```

Figure 11-3 InitializeComponent() method for FormWithThreeLabels (continued)
