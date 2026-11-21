
## CREATING AN APPLICATION WITH AN IMAGE AND SOUND

In the next steps, you will create an application that contains an image and sound as part of an advertisement for the Primrose School of Music.

To create an application that contains an image and sound:

- 1. Locate the **beethoven.png** and **beethoven5.mid** files in the Chapter.16 folder of your Student Disk. One file contains an image of Ludwig van Beethoven and the other contains part of a piece of music he composed.
- 2. Open Visual Studio and start a new Windows Forms Application named **MusicSchool**. Change the **Text** property of the **Form** to **Primrose School of Music**.
- 3. Drag a **Button** near the top center of the **Form**. Change its **Text** property to **Check us out**. Change the **Font** property to **Broadway, Regular, 10**. Adjust the size of the button to see all the text.
- 4. Drag a **Label** and position it below the **Button**. Change its **Text** property to **Become a superstar** and change its **Font** property to **Broadway, Bold, 12**. Set its **Visible** property to **false**. You will make the **Label** visible when the user clicks the button.
- 5. Examine your Toolbox. If it contains the Windows Media Player Control, drag it onto your **Form**. Otherwise, select **Tools** from the main menu, and select **Choose Toolbox Items**. This displays the **Choose Toolbox Items** dialog box. Click the **COM Components** tab, scroll down the alphabetic list to **Windows Media Player**, and select it. Click **OK**, and then click the **Form**. The Media Player appears.
- 6. Adjust the size and position of the Windows Media Player Control. See Figure 16-34 for guidance. Set its **Visible** property to **false**.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_775_0.png)

Figure 16-34 Creating the MusicSchool project

- 7. Click the **Windows Media Player** on the Form, and then click the **Property Pages** button in its property list. Browse for the **beethoven5.mid** file on your Student Disk. Select it, click **Open**, and then click **OK**.
- 8. Drag a `Label` to the lower-left portion of the `Form`. Change its `Text` property to the following:
  - Learn an instrument.
  - Learn composition.
  - World-renowned faculty.
  - Reasonable prices.
  - Call 1-800-555-1776.

  Change the `Font` of the `Label` to Century 12. Set its `Visible` property to `false`.
- 9. Double-click the button to expose the `button1_Click()` method and the rest of the code that goes with the `Form`. In the `Form1` class, before the constructor, add the following declarations. Change the reference to the `beethoven.png` file if you have stored it in a different location:

```
private Image image =
    Image.FromFile("C:\\Chapter.16\\beethoven.png");
private Graphics g;
```

- 10. Within the constructor, after the `InitializeComponent()` statement, add the following to get the graphics context for the `Form`

```
g = this.CreateGraphics();
```

- 11. Add the following statements within the `button1_Click()` method to display the previously invisible components and to add the image of Beethoven to the `Form`:

```
label1.Visible = true;
label2.Visible = true;
axWindowsMediaPlayer1.Visible = true;
g.DrawImage(image, 300, 220, 150, 150);
```

- 12. Save the project, and then execute it. When the `Form` appears, it contains only a button. Click the button to display the two labels, the media player, and the image. Figure 16-35 shows the program during execution.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_777_0.png)

Figure 16-35 The MusicSchool application

- 13. Experiment with the media player by pausing and restarting the music, and by seeking a new position. When you are done, exit Visual Studio.

## CHAPTER SUMMARY

> » In Microsoft Windows, you can use the Graphics Device Interface Plus (GDI+) Application Programming Interface (API) to paint and work with graphic objects on components such as windows and forms. The System.Drawing namespace in GDI+ provides the basic GDI+ functionality. The Graphics class contains methods you can use to draw strings, lines, and shapes on a control. Usually you use a Pen object (to make outlines) or Brush object (to make solid objects) to create the desired shape.

> » Programmers position text and shapes on a screen by using x- and y-coordinates. You can create a Point object to refer to a single screen position. The Pen class provides a tool for drawing lines, curves, and outlines. The DrawLine() method draws a line on the screen.

> » When painting a surface is required, a Paint event is triggered. A component's OnPaint() method is invoked when painting must occur. You can override the OnPaint() method in your programs when you want specific actions to take place when components must be rendered or when you want to use the PaintEventArgs parameter to the method.

> » A C# graphics context is a collection of attributes that determines how graphics operations affect components. A Graphics object manages a graphics context by controlling how much information is drawn. Graphics objects contain methods for drawing, manipulating fonts and color, and other graphics-related actions. You can extract the Graphics object from the PaintEventArgs parameter to the OnPaint() method. After you have obtained the Graphics object, you can use it with methods to draw on the Form. Instead of overriding the OnPaint() method, programmers can add an event handler for the Form's Paint event. The OnPaint() method is usually called automatically, but you can force a call to OnPaint() by calling a Control's Invalidate() method.

> » Besides the predefined colors in C#, you can create nearly 17 million custom colors from a combination of four components: alpha, red, blue, and green.

> » Brush objects are used to color the inside of graphical shapes. You can instantiate one of the classes that derives from Brush: SolidBrush, HatchBrush, TextureBrush, LinearGradientBrush, and PathGradientBrush.

> » The Graphics class contains many methods for drawing lines and shapes. Some methods draw hollow shapes, such as rectangles and ovals. These method names typically begin with Draw and require a Pen as the first argument. Other methods create filled shapes. These method names typically begin with Fill and require a Brush as the first argument.

> » Multimedia describes the use of sound, images, graphics, and video in computer programs. You can use the Image class to create an Image from an image file.

> » The Visual Studio IDE provides a wealth of tools to help you design Forms. It is easy to add Graphics methods to Forms you create using the IDE.

> » C# programs can play audio clips on computers that have speakers and a sound card. You can use the Windows Media Player to retrieve and play sound files that use various sound formats.

## KEY TERMS

The Graphics Device Interface Plus (GDI+) Application Programming Interface (API) is a set of classes that allows applications to use graphics and formatted text both on video displays and printers.

The Graphics class contains methods you can use to draw strings, lines, and shapes on a control.

A pixel is a picture element, or one tiny dot on a monitor.

The x-axis is the imaginary horizontal line that determines screen position.

The y-axis is the imaginary vertical line that determines screen position.

The x-coordinate is the first value in a screen position; its value increases as you travel from left to right across a window.

The **y-coordinate** is the second value in a screen position; its value increases as you travel from top to bottom in a window.

A **Point object** refers to a single screen position; it contains x- and y-coordinates.

The **Pen class** provides a tool for drawing lines, curves, and outlines.

The **DrawLine()** method draws a line on the screen.

**Painting** is the act of displaying or redisplaying a surface.

A **Paint event** is triggered when painting is required.

A **graphics context** is a collection of attributes that determines how graphics operations affect components.

A **Graphics object** manages a graphics context by controlling how much information is drawn.

The **ARGB values** of a color are its alpha, red, green, and blue components.

**Opacity** is the degree of transparency of a color.

**Brush objects** are used to color the inside of graphical shapes.

An **ellipse** is an oval shape.

**Foci** are two fixed points on an ellipse; every other point on an ellipse is the same distance from these foci.

An **arc** is a portion of an ellipse.

The **sweep angle** is the number of degrees over which an arc is drawn.

A **polygon** is a multisided shape.

**Animation** is the process of displaying slightly altered images, one at a time, to give the illusion of motion.

**Multimedia** describes the use of sound, images, graphics, and video in computer programs.

An **image** is a likeness of a person or thing.

**Graphics Interchange Format (GIF)** is an image format that can contain a maximum of 256 different colors.

**Joint Photographic Experts Group (JPEG)** is an image format that is commonly used to store photographs. JPEG is a sophisticated way to represent a color image.

**Portable Network Graphics (PNG)** is an image format that is more flexible than the GIF format and stores images in a lossless form.

**Lossless data compression** is a set of rules that allows an exact replica of data to be reconstructed from a compressed version.

The **Image class** holds images.

An **@-quoted string** is a string preceded with an @ sign and within which escape sequences are not processed.
