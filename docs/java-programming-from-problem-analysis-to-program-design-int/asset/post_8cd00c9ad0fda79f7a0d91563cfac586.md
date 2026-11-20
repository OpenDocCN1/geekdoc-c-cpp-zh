
We can now repeat these four steps to create and register the action listener with the JButton exitB.

```java
private class ExitButtonHandler implements ActionListener
{
    public void actionPerformed(ActionEvent e)
    {
        System.exit(0);
    }
}
```

The following statements create the action listener object for the button exitB:

```java
ExitButtonHandler ebHandler;
ebHandler = new ExitButtonHandler();
exitB.addActionListener(ebHandler);
```

The interface ActionListener is contained in the package java.awt.event. Therefore, to use this interface to handle events, your program must include the statement:

```java
import java.awt.event.*;
```

or:

```java
import java.awt.event.ActionListener;
```

The complete program to calculate the perimeter and area of a rectangle is:

```java
//Given the length and width of a rectangle, this Java
//program determines its area and perimeter.

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class RectangleProgram extends JFrame
{
    private JLabel lengthL, widthL, areaL, perimeterL;

    private JTextField lengthTF, widthTF, areaTF, perimeterTF;

    private JButton calculateB, exitB;

    private CalculateButtonHandler cbHandler;
    private ExitButtonHandler ebHandler;

    private static final int WIDTH = 400;
    private static final int HEIGHT = 300;

    public RectangleProgram()
    {
        //Create the four labels
        lengthL = new JLabel("Enter the length: ",
        SwingConstants.RIGHT);
        widthL = new JLabel("Enter the width: ",
        SwingConstants.RIGHT);
        areaL = new JLabel("Area: ", SwingConstants.RIGHT);
        perimeterL = new JLabel("Perimeter: ",
        SwingConstants.RIGHT);
    }
```

```java
//Create the four text fields
lengthTF = new JTextField(10);
widthTF = new JTextField(10);
areaTF = new JTextField(10);
perimeterTF = new JTextField(10);
```

```java
//Create Calculate Button
calculateB = new JButton("Calculate");
cbHandler = new CalculateButtonHandler();
calculateB.addActionListener(cbHandler);
```

```java
//Create Exit Button
exitB = new JButton("Exit");
ebHandler = new ExitButtonHandler();
exitB.addActionListener(ebHandler);
```

```java
//Set the title of the window
setTitle("Area and Perimeter of a Rectangle");
```

```java
//Get the container
Container pane = getContentPane();
```

```java
//Set the layout
pane.setLayout(new GridLayout(5, 2));
```

```java
//Place the components in the pane
pane.add(lengthL);
pane.add(lengthTF);
pane.add(widthL);
pane.add(widthTF);
pane.add(areaL);
pane.add(areaTF);
pane.add(perimeterL);
pane.add(perimeterTF);
pane.add(calculateB);
pane.add(exitB);
```

```java
//Set the size of the window and display it
setSize(WIDTH, HEIGHT);
setVisible(true);
setDefaultCloseOperation(EXIT_ON_CLOSE);
}
```

```java
private class CalculateButtonHandler implements ActionListener
{
    public void actionPerformed(ActionEvent e)
    {
        double width, length, area, perimeter;

        length = Double.parseDouble(lengthTF.getText());
        width = Double.parseDouble(widthTF.getText());
        area = length * width;
        perimeter = 2 * (length + width);

        areaTF.setText("" + area);
        perimeterTF.setText("" + perimeter);
    }
}

private class ExitButtonHandler implements ActionListener
{
    public void actionPerformed(ActionEvent e)
    {
        System.exit(0);
    }
}

public static void main(String[] args)
{
    RectangleProgram rectObject = new RectangleProgram();
}
```

Sample Run: (Figure 6-8 shows the sample run.)

![](img/385f0ac1812333f7bf8ea10e955cbe13_391_0.png)

## PROGRAMMING EXAMPLE: Temperature Conversion

Write a program that creates the GUI shown in Figure 6-9, to convert the temperature from Fahrenheit to Celsius and from Celsius to Fahrenheit.

![](img/385f0ac1812333f7bf8ea10e955cbe13_392_0.png)

FIGURE 6-9 GUI for the temperature conversion program

When the user enters the temperature in the text field adjacent to the label Temp in Celsius: and presses the Enter key, the program displays the equivalent temperature in the text field adjacent to the label Temp in Fahrenheit: Similarly, when the user enters the temperature in Fahrenheit and presses the Enter key, the program displays the equivalent temperature in Celsius.

Input: Temperature in Fahrenheit or Celsius

Output: Temperature in Celsius if the input is Fahrenheit; the temperature in Fahrenheit if the input is Celsius

## PROBLEM ANALYSIS, GUI DESIGN, AND ALGORITHM DESIGN

Suppose that the variable celsius represents the temperature in Celsius and the variable fahrenheit represents the temperature in Fahrenheit. If the user enters the temperature in Fahrenheit, the formula for calculating the equivalent temperature in Celsius is:

```
celsius = (5.0 / 9.0) * (fahrenheit - 32)
```

For example, if fahrenheit is 98.6, then:

```
celsius = 5.0 / 9.0 * (98.6 - 32) = 37.00
```

Similarly, if the user enters the temperature in Celsius, then the formula for calculating the equivalent temperature in Fahrenheit is:

```
fahrenheit = 9.0 / 5.0 * celsius + 32
```

For example, if celsius is 20, then:

```
fahrenheit = 9.0 / 5.0 * 20 + 32 = 68.0
```

The GUI in Figure 6-9 contains a window, a container, two labels, and two text fields. The labels and text fields are placed in the container of the window. As we did in the rectangle program earlier in this chapter, we can create the window by making the application extend the class JFrame. To get access to the container, we will use a reference variable of the Container type. To create labels, we use objects of type JLabel; to create text fields, we use objects of type JTextField. Suppose that we have the following declarations:

```java
JLabel celsiusLabel;        //label Celsius
JLabel fahrenheitLabel;     //label Fahrenheit
JTextField celsiusTF;       //text field Celsius
JTextField fahrenheitTF;    //text field Fahrenheit
```

When the user enters the temperature in the text field celsiusTF and presses the Enter key, we want the program to show the equivalent temperature in the text field fahrenheitTF and vice versa.

Recall that when you click a JButton, it generates an action event. Moreover, the action event is handled by the method actionPerformed of the interface ActionListener. Similarly, when you press the Enter key in a text field, it generates an action event. Therefore, we can register an action event listener with the text fields celsiusTF and fahrenheitTF to take the appropriate action.

Based on this analysis and the GUI shown in Figure 6-9, you can design an event-driven algorithm as follows:

- 1. Have a listener in each text field.
- 2. Register an event handler with each text field.
- 3. Let each event handler registered with a text field do the following:
  - a. Get the data from the text field once the user presses Enter.
  - b. Apply the corresponding formula to perform the conversion.
  - c. Set the value of the other text field.

This process of adding an event listener and then registering the event listener to a text field is similar to the process we used to register an event listener to a JButton earlier in the chapter. (This process will be described later in this programming example.)

The input to the program is either the temperature in Celsius or the temperature in Fahrenheit. If the input is a value for Celsius, then the program calculates the equivalent temperature in Fahrenheit. Similarly, if the input is a value for Fahrenheit, then the program calculates the equivalent temperature in Celsius. Therefore, the program needs the following variables:

```java
double celsius;        //variable to hold Celsius
double fahrenheit;     //variable to hold Fahrenheit
```

Notice that these variables are needed in each event handler.

The formulas to convert the temperature from Fahrenheit to Celsius and vice versa use the special values 32, 9.0/5.0, and 5.0/9.0, which we will declare as named constants as follows:

```java
private static final double FTOC = 5.0 / 9.0;
private static final double CTOF = 9.0 / 5.0;
private static final int OFFSET = 32;
```

As in the GUI, you need two labels—one to label the text field corresponding to the Celsius value and another to label the text field corresponding to the Fahrenheit value. Therefore, the following statements are needed:

```java
private JLabel celsiusLabel; //label Celsius
private JLabel fahrenheitLabel; //label Fahrenheit
```

```java
celsiusLabel = new JLabel("Temp in Celsius: ",
SwingConstants.RIGHT); //object instantiation
fahrenheitLabel = new JLabel("Temp in Fahrenheit: ",
SwingConstants.RIGHT); //object instantiation
```

You also need two JTextField objects. The necessary Java code is:

```java
private JTextField celsiusTF; //text field Celsius
private JTextField fahrenheitTF; //text field Fahrenheit
```

```java
celsiusTF = new JTextField(7); //object instantiation
fahrenheitTF = new JTextField(7); //object instantiation
```

Now you need a window to display the labels and the text fields. Because a window is an object of type JFrame, the class containing the application program that we create will extend the definition of the class JFrame. We will set the width of the window to 500 pixels and the height to 50 pixels. We'll call the class containing the application program TempConversion. The application will look like this:

```java
//Java program to convert the temperature from Celsius to
//Fahrenheit and vice versa.
import javax.swing.*;
public class TempConversion extends JFrame
{
    private static final int WIDTH = 500;
    private static final int HEIGHT = 50;
    private static final double FTOC = 5.0 / 9.0;
    private static final double CTOF = 9.0 / 5.0;
    private static final int OFFSET = 32;
