+   » A C# graphics context is a collection of attributes that determines how graphics operations affect components. A Graphics object manages a graphics context by controlling how much information is drawn. Graphics objects contain methods for drawing, manipulating fonts and color, and other graphics-related actions. You can extract the Graphics object from the PaintEventArgs parameter to the OnPaint() method. After you have obtained the Graphics object, you can use it with methods to draw on the Form. Instead of overriding the OnPaint() method, programmers can add an event handler for the Form's Paint event. The OnPaint() method is usually called automatically, but you can force a call to OnPaint() by calling a Control's Invalidate() method.

+   » Besides the predefined colors in C#, you can create nearly 17 million custom colors from a combination of four components: alpha, red, blue, and green.

+   » Brush objects are used to color the inside of graphical shapes. You can instantiate one of the classes that derives from Brush: SolidBrush, HatchBrush, TextureBrush, LinearGradientBrush, and PathGradientBrush.

+   » The Graphics class contains many methods for drawing lines and shapes. Some methods draw hollow shapes, such as rectangles and ovals. These method names typically begin with Draw and require a Pen as the first argument. Other methods create filled shapes. These method names typically begin with Fill and require a Brush as the first argument.

+   » Multimedia describes the use of sound, images, graphics, and video in computer programs. You can use the Image class to create an Image from an image file.

+   » The Visual Studio IDE provides a wealth of tools to help you design Forms. It is easy to add Graphics methods to Forms you create using the IDE.

+   » C# programs can play audio clips on computers that have speakers and a sound card. You can use the Windows Media Player to retrieve and play sound files that use various sound formats.

# KEY TERMS

The Graphics Device Interface Plus (GDI+) Application Programming Interface (API) is a set of classes that allows applications to use graphics and formatted text both on video displays and printers.

The Graphics class contains methods you can use to draw strings, lines, and shapes on a control.

A pixel is a picture element, or one tiny dot on a monitor.

The x-axis is the imaginary horizontal line that determines screen position.

The y-axis is the imaginary vertical line that determines screen position.

The x-coordinate is the first value in a screen position; its value increases as you travel from left to right across a window.