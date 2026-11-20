
The client dimensions, ClientSize.Width and ClientSize.Height represent the “graphics” region of the control hosting the graphics object. Due to border space, they are not the same as the Width and Height properties.

ClientSize.Width is less than Width and ClientSize.Height is less than Height. For example, you won’t be able to draw in the title bar region of a form object.

Points in client coordinates will be referred to by a Cartesian pair, (x, y). In the diagram, note the x (horizontal) coordinate runs from left to right, starting at 0 and extending to ClientSize.Width - 1. The y (vertical) coordinate goes from top to bottom, starting at 0 and ending at ClientSize.Height - 1. All measurements are integers and in units of pixels. Later, we will see how we can use any coordinate system we want.

## Colors

Colors play a big part in Visual C# applications. We have seen colors in designing some of our previous applications. At design time, we have selected background colors (BackColor property) and foreground colors (ForeColor property) for different controls. Such choices are made by selecting the desired property in the properties window. Once selected, a palette of customizable colors appears for you to choose from.

Most of the graphics methods we study will use pen and brush objects (we’ll look at these objects soon). Both pen objects and brush objects have Color arguments that specify just what color they draw or paint in. Unlike control color properties, these colors cannot be selected at design time. They must be defined in code. How do we do this? There are two approaches we will take: (1) use built-in colors and (2) create a color.

The colors built into Visual C# are specified by the Color structure (from the Drawing namespace). A color is specified using: Color.ColorName

where ColorName is a reserved color name. There are many, many color names (I counted 141). To see a list, consult on-line help for the Color structure, click Members. There are colors like BlanchedAlmond, Linen, NavajoWhite, PeachPuff and SpringGreen. You don’t have to remember these names. Whenever you type the word Color, followed by a dot (.), in the code window, the Intellisense feature of the IDE will pop up with a list of color selections. Just choose from the list to complete the color specification. You will have to remember the difference between BlanchedAlmond and Linen though! Personally, as my lovely wife will attest, I can only distinguish a few colors (I’m a blue, red, yellow kind of guy).

If for some reason, the selection provided by the Color structure does not fit your needs, there is a method that allows you to create over 16 million different colors. The method (FromArgb) works with the Color structure. The syntax to specify a color is: Color.FromArgb(red, green, blue)

where red, green, and blue are integer measures of intensity of the corresponding primary colors. These measures can range from 0 (least intensity) to 255 (greatest intensity). For example, Color.FromArgb(255, 255, 0) will produce yellow. Sorry, but I can’t tell you what values to use to create PeachPuff.

It is easy to specify colors for graphics methods using the Color structure. Any time you need a color, just use one of the built-in colors or the FromArgb method. These techniques to represent color are not limited to just providing colors for graphics methods. They can be used anywhere Visual C# requires a color; for example, BackColor and ForeColor properties can also be set (at runtime) using these techniques. For example, to change your form background color to PeachPuff, use: this.BackColor = Color.PeachPuff;

If you want to allow your users the capability of changing colors at run-time, the ColorDialog control, examined next, is a very useful tool.

## ColorDialog Control

### In Toolbox:

![](img/da3db8c23c9184c7b36b2733f0aad18a_799_0.png)

### Below Form (Default Properties):

![](img/da3db8c23c9184c7b36b2733f0aad18a_799_1.png)

The ColorDialog control is a pre-configured dialog box that allows the user to select a color from a palette and to add custom colors to that palette. It is the same dialog box that you see in other Windows applications. The selected color can be used to set control properties or select colors needed by graphics objects and methods.

### ColorDialog Properties:

- **Name** Gets or sets the name of the color dialog (I usually name this control dlgColor).
- **AllowFullOpen** Gets or sets a value indicating whether the user can use the dialog box to define custom colors.
- **AnyColor** Gets or sets a value indicating whether the dialog box displays all available colors in the set of basic colors.
- **Color** Indicates selected color.
- **CustomColors** Gets or sets the set of custom colors shown in the dialog box.
- **FullOpen** Gets or sets a value indicating whether the controls used to create custom colors are visible when the dialog box is opened.
- **SolidColorOnly** Gets or sets a value indicating whether the dialog box will restrict users to selecting solid colors only.

### ColorDialog Methods:

- **ShowDialog** Displays the dialog box. Returned value indicates which button was clicked by user (OK or Cancel).

To use the ColorDialog control, we add it to our application the same as any control. It will appear in the tray below the form. Once added, we set a few properties. Then, we write code to make the dialog box appear when desired. The user then makes selections and closes the dialog box. At this point, we use the selected Color property for our tasks.

The ShowDialog method is used to display the ColorDialog control. For a control named dlgColor, the appropriate code is: dlgColor.ShowDialog();

And the displayed dialog box is:

![](img/da3db8c23c9184c7b36b2733f0aad18a_800_0.png)

The user selects a color by making relevant choices. Once complete, the **OK** button is clicked. At this point, the **Color** property is available for use. **Cancel** can be clicked to cancel the color change. The ShowDialog method returns the clicked button. It returns **DialogResult.OK** if OK is clicked and returns **DialogResult.Cancel** if Cancel is clicked.

### Typical use of ColorDialog control:

- Set the **Name** property (perhaps change defaults concerning what color options are displayed).
- Use **ShowDialog** method to display dialog box.
- Use **Color** property in appropriate place in code.

## Pen Object

As mentioned, many of the graphics methods we study require a **Pen** object. This virtual pen is just like the pen you use to write and draw. You can choose color, width and style of the pen. You can use pens built-in to Visual C# or create your own pen.

In many cases, the pen objects built into Visual C# are sufficient. The **Pens** class will draw a line 1 pixel wide in a color you choose (Intellisense will present the list to choose from). If the selected color is **ColorName** (one of the 141 built-in color names), the syntax to refer to such a pen is: **Pens.ColorName**

To create your own **Pen** object (in Drawing namespace), you first declare the pen using: `Pen myPen;`

The pen is then created using the **Pen** constructor: `myPen = new Pen(color, width);`

where **color** is the color your new pen will draw in and **width** is the integer width of the line (in pixels) drawn. This pen will draw a solid line. The **color** argument can be one of the built-in colors or one generated with the **FromArgb** function. Using some of the overloaded versions of the pen constructor allow you to create pens that can draw dashed and other line styles. Consult on-line help for details.

Once created, you can change the color and width at any time using the **Color** and **Width** properties of the pen object. The syntax is: `myPen.Color = newColor;` `myPen.Width = newWidth;`

Here, **newColor** is a newly specified color and **newWidth** is a new integer pen width.

When done drawing with a pen object, it should be disposed using the **Dispose** method: `myPen.Dispose();`
