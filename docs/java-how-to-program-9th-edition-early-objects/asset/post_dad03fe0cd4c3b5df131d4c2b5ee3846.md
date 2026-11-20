
method should simply call paint()). Declare an instance variable of type Timer called timer in your class. In the constructor for your class, write the following statements:
timer = new Timer(1000, this);
timer.start();

This creates an instance of class Timer that will call this object's actionPerformed method every 1000 milliseconds (i.e., every second).

15.20 (Screen Saver for a Random Number of Lines) Modify your solution to Exercise 15.19 to enable the user to enter the number of random lines that should be drawn before the application clears itself and starts drawing lines again. Use a TextField to obtain the value. The user should be able to type a new number into the JTextField at any time during the program's execution. Use an inner class to perform event handling for the JTextField.

15.21 (Screen Saver with Shapes) Modify your solution to Exercise 15.19 such that it uses random-number generation to choose different shapes to display. Use methods of class Graphics.

15.22 (Screen Saver Using the Java 2D API) Modify your solution to Exercise 15.21 to use classes and drawing capabilities of the Java 2D API. Draw shapes like rectangles and ellipses, with randomly generated gradients. Use class GradientPaint to generate the gradient.

15.23 (Turtle Graphics) Modify your solution to Exercise 7.21—Turtle Graphics—to add a graphical user interface using TextFields and JButtons. Draw lines rather than asterisks (*). When the turtle graphics program specifies a move, translate the number of positions into a number of pixels on the screen by multiplying the number of positions by 10 (or any value you choose). Implement the drawing with Java 2D API features.

15.24 (Knight's Tour) Produce a graphical version of the Knight's Tour problem (Exercise 7.22, Exercise 7.23 and Exercise 7.26). As each move is made, the appropriate cell of the chessboard should be updated with the proper move number. If the result of the program is a full tour or a closed tour, the program should display an appropriate message. If you like, use class Timer (see Exercise 15.19) to help animate the Knight's Tour.

15.25 (Tortoise and Hare) Produce a graphical version of the Tortoise and Hare simulation (Exercise 7.28). Simulate the mountain by drawing an arc that extends from the bottom-left corner of the window to the top-right corner. The tortoise and the hare should race up the mountain. Implement the graphical output to accurately print the tortoise and the hare on the arc for every move. [Hint: Extend the length of the race from 70 to 800 to allow yourself a larger graphics area.]

15.26 (Drawing Spirals) Write an application that uses Graphics method drawPolyline to draw a spiral similar to the one shown in Fig. 15.33.

![](img/7bdfb16b216e105fe58410de9f72b932_706_0.png)

Fig. 15.33 | Spiral drawn using method drawPolyline.

15.27 (Pie Chart) Write a program that inputs four numbers and graphs them as a pie chart. Use class Arc2D.Double and method fill of class Graphics2D to perform the drawing. Draw each piece of the pie in a separate color.

15.28 (Selecting Shapes) Write an application that allows the user to select a shape from a JComboBox and draws it 20 times with random locations and dimensions in method paintComponent. The first item in the JComboBox should be the default shape that is displayed the first time paintComponent is called.

15.29 (Random Colors) Modify Exercise 15.28 to draw each of the 20 randomly sized shapes in a randomly selected color. Use all 13 predefined Color objects in an array of Colors.

15.30 (JColorChooser Dialog) Modify Exercise 15.28 to allow the user to select the color in which shapes should be drawn from a JColorChooser dialog.

## (Optional) GUI and Graphics Case Study: Adding Java 2D

15.31 Java 2D introduces many new capabilities for creating unique and impressive graphics. We'll add a small subset of these features to the drawing application you created in Exercise 14.17. In this version, you'll enable the user to specify gradients for filling shapes and to change stroke characteristics for drawing lines and outlines of shapes. The user will be able to choose which colors compose the gradient and set the width and dash length of the stroke.

First, you must update the MyShape hierarchy to support Java 2D functionality. Make the following changes in class MyShape:

- a) Change abstract method draw's parameter type from Graphics to Graphics2D.
- b) Change all variables of type Color to type Paint to enable support for gradients. [Note: Recall that class Color implements interface Paint.]
- c) Add an instance variable of type Stroke in class MyShape and a Stroke parameter in the constructor to initialize the new instance variable. The default stroke should be an instance of class BasicStroke.

Classes MyLine, MyBoundedShape, MyOval and MyRectangle should each add a Stroke parameter to their constructors. In the draw methods, each shape should set the Paint and the Stroke before drawing or filling a shape. Since Graphics2D is a subclass of Graphics, we can continue to use Graphics methods drawLine, drawOval, fillOval, and so on, to draw the shapes. When these methods are called, they'll draw the appropriate shape using the specified Paint and Stroke settings.

Next, you'll update the MyPanel to handle the Java 2D features. Change all color variables to first declare an instance variable currentStroke of type Stroke and provide a set method for it. Update all the individual shape constructors to include the Paint and Stroke parameters. In method paintComponent, use the Graphics2D reference to type graphic2D and use the Graphics2D reference in each call to MyShape method draw.

Next, make the new Java 2D features accessible from the GUI. Create a JPanel of GUI components for setting the Java 2D options. Add these components at the top of the DrawFrame below the panel that currently contains the standard shape controls (see Fig. 15.34). These GUI components should include:

- a) A check box to specify whether to paint using a gradient.
- b) Two JButtons that each show a JColorChooser dialog to allow the user to choose the first and second color in the gradient. (These will replace the JComboBox used for choosing the color in Exercise 14.17.)
- c) A text field for entering the Stroke width.
- d) A text field for entering the Stroke dash length.
- e) A check box for selecting whether to draw a dashed or solid line.

If the user selects to draw with a gradient, set the Paint on the DrawPanel to be a gradient of the two colors chosen by the user. The expression

![](img/7bdfb16b216e105fe58410de9f72b932_708_0.png)

Fig. 15.34 | Drawing with Java 2D.

```
new GradientPaint(0, 0, color1, 50, 50, color2, true)
```

creates a GradientPaint that cycles diagonally from the upper-left to the bottom-right every 50 pixels. Variables color1 and color2 represent the colors chosen by the user. If the user does not select to use a gradient, then simply set the Paint on the DrawPanel to be the first Color chosen by the user.

For strokes, if the user chooses a solid line, then create the Stroke with the expression

```
new BasicStroke(width, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND)
```

where variable width is the width specified by the user in the line-width text field. If the user chooses a dashed line, then create the Stroke with the expression

```
new BasicStroke(width, BasicStroke.CAP_ROUND, BasicStroke.JOIN_ROUND, 30, dashes, 0)
```

where width again is the width in the line-width field, and dashes is an array with one element whose value is the length specified in the dash-length field. The Paint and Stroke objects should be passed to the shape object's constructor when the shape is created in DrawPanel.

## Making A Difference

### 15.32 (Large-Type Displays for People with Low Vision)

Internet to all people, regardless of disabilities, is becoming more important as these tools play increasing roles in our personal and business lives. According to a recent estimate by the World Health Organization (www.who.int/mediacentre/factsheets/fs282/en/), 124 million people worldwide have low vision. To learn more about low vision, check out the GUI-based low-vision simulation at www.webaim.org/simulations/lowvision.php. People with low vision might prefer to choose a font and/or a larger font size when reading electronic documents and web pages. Java has five built-in “logical” fonts that are guaranteed to be available in any Java implementation, including Serif, Sans-serif and Monospaced. Write a GUI application that provides a TextArea in which the user can type text. Allow the user to select Serif, Sans-serif or Monospaced from a JComboBox. Provide a Bold JCheckBox, which, if checked, makes the text bold. Include Increase Font Size and Decrease Font Size buttons that allow the user to scale the size of the font up or down, respectively, by one point at a time. Start with a font size of 18 points. For the purposes of this exercise, set the font size on the JComboBox, JButtons and JCheckBox to 20 points so that a person with low vision will be able to read the text on them.
