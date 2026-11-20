
TABLE 6-1 Some Methods Provided by the class JFrame

| Method / Description / Example |
| :--- |
| `public JFrame()`<br>// This is used when an object of type JFrame is<br>// instantiated and the window is created without any title.<br>// Example: JFrame myWindow = new JFrame();<br>// myWindow is a window with no title |
| `public JFrame(String s)`<br>// This is used when an object of type JFrame is<br>// instantiated and the title specified by the string s.<br>// Example: JFrame myWindow = new JFrame("Rectangle");<br>// myWindow is a window with the title Rectangle |
| `public void setSize(int w, int h)`<br>// Method to set the size of the window.<br>// Example: The statement<br>myWindow.setSize(400, 300);<br>// sets the width of the window to 400 pixels and<br>// the height to 300 pixels. |
| `public void setTitle(String s)`<br>// Method to set the title of the window.<br>// Example: myWindow.setTitle("Rectangle");<br>// sets the title of the window to Rectangle. |
| `public void setVisible(boolean b)`<br>// Method to display the window in the program. If the value of b is<br>// true, the window will be displayed on the screen.<br>// Example: myWindow.setVisible(true);<br>// After this statement executes, the window will be shown<br>// during program execution. |
| `public void setDefaultCloseOperation(int operation)`<br>// Method to determine the action to be taken when the user clicks<br>// on the window closing button, X, to close the window.<br>// Choices for the parameter operation are the named constants –<br>// EXIT_ON_CLOSE, HIDE_ON_CLOSE, DISPOSE_ON_CLOSE, and<br>// DO_NOTHING_ON_CLOSE. The named constant EXIT_ON_CLOSE is defined<br>// in the class JFrame. The last three named constants are defined in<br>// javax.swing.WindowConstants.<br>// Example: The statement<br>setDefaultCloseOperation(EXIT_ON_CLOSE);<br>// sets the default close operation of the window closing to close the<br>// window and terminate the program when the user clicks the<br>// window closing button, X. |
| `public void addWindowListener (WindowEvent e)`<br>//Method to register a window listener object to a JFrame. |

> > **NOTE** The class JFrame also contains methods to set the color of a window. Chapter 12 describes these methods.

There are two ways to make an application program create a window. The first way is to declare an object of type `JFrame`, instantiate the object, and then use various methods to manipulate the window. In this case, the object created can use the various applicable methods of the class.

The second way is to create the class containing the application program by *extending* the definition of the class `JFrame`; that is, the class containing the application program is built “on top of” the class `JFrame`. In Java, this way of creating a class uses the mechanism of **inheritance**. Inheritance means that a new class can be derived from or based on an already existing class. The new class “inherits” features such as methods from the existing class, which saves a lot of time for programmers. For example, we could define a new class `RectangleProgram` that would extend the definition of `JFrame`. The class `RectangleProgram` would be able to use the variables and methods from `JFrame`, and also add some functionality of its own (such as the ability to calculate the area and perimeter of a rectangle).

When you use inheritance, the class containing your application program will have more than one method. In addition to the method `main`, you will have at least one other method that will be used to create a window object containing the required GUI components (such as labels and text fields). This additional method is a special type of method called a **constructor**. A constructor is a method of a class that is automatically executed when an object of the class is created. Typically, a constructor is used to initialize an object. The name of the constructor is always the same as the name of the class. For example, the constructor for the class `RectangleProgram` would be named `RectangleProgram`.

> > **NOTE** Chapter 10 discusses the principles of inheritance in detail. Constructors are covered in detail in Chapter 8.

Because inheritance is an important concept in programming languages such as Java, we will use the second way of creating a window. We will extend the definition of the class `JFrame` by using the modifier `extends`. For example, the definition of the class RectangleProgram, containing the application program to calculate the area and perimeter of a rectangle, is as follows:

```
public class RectangleProgram extends JFrame
{
   public RectangleProgram()        //constructor
   {
      //Necessary code
   }

   public static void main(String[] args)
   {
      //Code for the method main
   }
}
```

In Java, extends is a reserved word. The remainder of this section describes the necessary code to create a window.

An important property of inheritance is that the class (called a subclass) that extends the definition of an existing class (called a superclass) inherits all the properties of the superclass. For example, all public methods of the superclass can be directly accessed in the subclass. In our example, the class RectangleProgram is a subclass of the class JFrame, so it can access the public methods of the class JFrame. Therefore, to set the title of the window to Area and Perimeter of a Rectangle, you use the method setTitle of the class JFrame as follows:

```
setTitle("Area and Perimeter of a Rectangle");        //Line 1
```

Similarly, the statement:

```
setSize(400, 300);                    //Line 2
```

sets the window's width to 400 pixels and its height to 300 pixels. (A pixel is the smallest unit of space on your screen. The term pixel stands for picture element.) Note that since the pixel size depends on the current monitor setting, it is impossible to predict the exact width and height of a window in centimeters or inches.

Next, to display the window, you must invoke the method setVisible. The following statement accomplishes this:

```
setVisible(true);                     //Line 3
```

To terminate the application program when the user closes the window, use the following statement (as described in Table 6-1):

```
setDefaultCloseOperation(EXIT_ON_CLOSE);   //Line 4
```

The statements in Lines 1, 2, 3, and 4 will be placed in the constructor (that is, in the method whose heading is public RectangleProgram()). Thus, you can write the constructor as follows:

```
public RectangleProgram()
{
   setTitle("Area and Perimeter of a Rectangle");
   setSize(400, 300);
   setDefaultCloseOperation(EXIT_ON_CLOSE);
   setVisible(true);
}
```

You could create a window by using an object of type JFrame. However, for our program, if we do so, then the window created will not have a title or the required size unless we specify the necessary statements similar to the ones in the preceding code. Because RectangleProgram is also a class, we can create objects of type RectangleProgram. Because the class RectangleProgram extends the definition of the class JFrame, it inherits the properties of the class JFrame. If we create an object of type RectangleProgram, not only do we create a window, but the created window will also have a title and a specific size, and the window will be displayed when the program executes.

Consider the following statement:

```
RectangleProgram rectObject = new RectangleProgram(); //Line 5
```

This statement creates the object rectObject of type RectangleProgram.

The statement in Line 5 causes the window shown in Figure 6-4 to appear on the screen.

![](img/385f0ac1812333f7bf8ea10e955cbe13_373_0.png)

FIGURE 6-4 Window with the title Area and Perimeter of a Rectangle

You can close the window in Figure 6-4 by clicking the “close” button, the button containing the x, in the upper-right corner. The window in Figure 6-4 is empty because we have not yet created labels, text fields, and so on.
