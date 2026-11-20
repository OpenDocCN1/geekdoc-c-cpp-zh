
Consider the statements:

```
JLabel lengthL;
lengthL = new JLabel("Enter the length:", SwingConstants.RIGHT);
```

After these statements execute, the label in Figure 6-5 is created.

![](img/385f0ac1812333f7bf8ea10e955cbe13_378_0.png)

### FIGURE 6-5 JLabel with the text Enter the length:

Now consider the following statements:

```
private JLabel lengthL, widthL, areaL, perimeterL; //Line 1
lengthL =
new JLabel("Enter the length: ", SwingConstants.RIGHT); //Line 2
widthL =
new JLabel("Enter the width: ", SwingConstants.RIGHT); //Line 3
areaL = new JLabel("Area: ", SwingConstants.RIGHT); //Line 4
perimeterL =
new JLabel("Perimeter: ", SwingConstants.RIGHT); //Line 5
```

The statement in Line 1 declares four reference variables, lengthL, widthL, areaL, and perimeterL, of the JLabel type. The statement in Line 2 instantiates the object lengthL, assigns it the title Enter the length:, and sets the title alignment to right-justified. The statements in Lines 3 through 5 instantiate the objects widthL, areaL, and perimeterL with appropriate titles and text alignment.

Next, we add these labels to the pane declared at the beginning of this section. The following statements accomplish this. (Recall from the preceding section that we use the method add to add components to a pane.)

```
pane.add(lengthL);
pane.add(widthL);
pane.add(areaL);
pane.add(perimeterL);
```

Because we have specified a grid layout for the pane with four rows and one column, the label lengthL is added to the first row, the label widthL is added to the second row, and so on.

Now that you know how to add the components to the pane, you can put together the program to create these labels. RectangleProgramTwo builds on the RectangleProgramOne of the preceding section and, like RectangleProgramOne, is a subclass of JFrame.

```
//Java program to create a window and place four labels
import javax.swing.*;
import java.awt.*;

public class RectangleProgramTwo extends JFrame
{
   private static final int WIDTH = 400;
   private static final int HEIGHT = 300;

   private JLabel lengthL, widthL, areaL, perimeterL;

   public RectangleProgramTwo()
   {
      setTitle("Area and Perimeter of a Rectangle");

      lengthL =
         new JLabel("Enter the length: ", SwingConstants.RIGHT);
      widthL =
         new JLabel("Enter the width: ", SwingConstants.RIGHT);
      areaL = new JLabel("Area: ", SwingConstants.RIGHT);
      perimeterL =
         new JLabel("Perimeter: ", SwingConstants.RIGHT);

      Container pane = getContentPane();
      pane.setLayout(new GridLayout(4, 1));

      pane.add(lengthL);
      pane.add(widthL);
      pane.add(areaL);
      pane.add(perimeterL);

      setSize(WIDTH, HEIGHT);
      setVisible(true);
      setDefaultCloseOperation(EXIT_ON_CLOSE);
   }

   public static void main(String[] args)
   {
      RectangleProgramTwo rectObject = new RectangleProgramTwo();
   }
}
```

Sample Run: (Figure 6-6 shows a sample run.)

![](img/385f0ac1812333f7bf8ea10e955cbe13_380_0.png)

### FIGURE 6-6 Sample run for RectangleProgramTwo

Now you are ready to create and place the text fields and buttons. The techniques for creating and placing components, such as JTextField and JButton, in a container are similar to the ones used for JLabel, and are described in the next two sections.

## JTextField

As you may recall, text fields are objects belonging to the class JTextField. Therefore, you can create a text field by declaring a reference variable of type JTextField followed by an instantiation of the object.

Table 6-4 describes some of the methods of the class JTextField.

### TABLE 6-4 Some Methods of the class JTextField

| Method / Description |
|---|
| `public JTextField(int columns)` //Constructor to set the size of the text field. |
| `public JTextField(String str)` //Constructor to initialize the object with the text specified by str. |
| `public JTextField(String str, int columns)`<br>//Constructor to initialize the object with the text specified by str and to set the size of the text field. |
| `public void setText(String str)`<br>//Method to set the text of the text field to the string specified by str. |
| `public String getText()`<br>//Method to return the text contained in the text field. |
| `public void setEditable(boolean b)`<br>//If the value of the boolean variable b is false, the user cannot type in the text field.<br>//In this case, the text field is used as a tool to display the result. |
| `public void addActionListener(ActionListener obj)`<br>//Method to register a listener object to a JTextField. |

Consider the following statements:

```
private JTextField lengthTF, widthTF, areaTF,
                       perimeterTF;    //Line 1
lengthTF = new JTextField(10);    //Line 2
widthTF = new JTextField(10);     //Line 3
areaTF = new JTextField(10);      //Line 4
perimeterTF = new JTextField(10); //Line 5
```

The statement in Line 1 declares four reference variables, lengthTF, widthTF, areaTF, and perimeterTF, of type JTextField. The statement in Line 2 instantiates the object lengthTF and sets the width of this text field to 10 characters. That is, this text field can display no more than 10 characters. The meaning of the other statements is similar.

Placing these objects involves using the add method of the class Container as described in the previous section. The following statements add these components to the container:

```
pane.add(lengthTF);
pane.add(widthTF);
pane.add(areaTF);
pane.add(perimeterTF);
```

The container pane now would contain eight objects—four labels and four text fields. We want to place the object lengthTF adjacent to the label lengthL in the same row, and use similar placements for the other objects. So we need to expand the grid layout to four rows and two columns. The following statements create the required grid layout and the necessary objects:

```
pane.setLayout(new GridLayout(4, 2));
pane.add(lengthL);
pane.add(lengthTF);
pane.add(widthL);
pane.add(widthTF);
pane.add(areaL);
pane.add(areaTF);
pane.add(perimeterL);
pane.add(perimeterTF);
```

The following program, RectangleProgramThree, summarizes our discussion so far:

```
//Java program to create a window
//and place four labels and four text fields

import javax.swing.*;
import java.awt.*;

public class RectangleProgramThree extends JFrame
{
   private static final int WIDTH = 400;
   private static final int HEIGHT = 300;

   private JLabel lengthL, widthL, areaL, perimeterL;
   private JTextField lengthTF, widthTF, areaTF,
                      perimeterTF;

   public RectangleProgramThree()
   {
      setTitle("Area and Perimeter of a Rectangle");

      lengthL =
         new JLabel("Enter the length: ", SwingConstants.RIGHT);
      widthL =
         new JLabel("Enter the width: ", SwingConstants.RIGHT);
      areaL =
         new JLabel("Area: ", SwingConstants.RIGHT);
      perimeterL =
         new JLabel("Perimeter: ", SwingConstants.RIGHT);

      lengthTF = new JTextField(10);
      widthTF = new JTextField(10);
      areaTF = new JTextField(10);
      perimeterTF = new JTextField(10);

      Container pane = getContentPane();
      pane.setLayout(new GridLayout(4, 2));

      pane.add(lengthL);
      pane.add(lengthTF);
      pane.add(widthL);
      pane.add(widthTF);
      pane.add(areaL);
      pane.add(areaTF);
      pane.add(perimeterL);
      pane.add(perimeterTF);

      setSize(WIDTH, HEIGHT);
      setVisible(true);
      setDefaultCloseOperation(EXIT_ON_CLOSE);
   }

   public static void main(String[] args)
   {
       RectangleProgramThree rectObject =
           new RectangleProgramThree();
   }
}
```

Sample Run: (Figure 6-7 shows the sample run.)

![](img/385f0ac1812333f7bf8ea10e955cbe13_383_0.png)

### FIGURE 6-7 Sample run for RectangleProgramThree

To complete the design of the user interface, we will discuss how to create buttons.

## JButton

To create a button, Java provides the class JButton. Thus, to create objects belonging to the class JButton, we use a technique similar to the one we used to create instances of JLabel and JTextField. Table 6-5 shows some methods of the class JButton.

### TABLE 6-5 Commonly Used Methods of the class JButton

| Method / Description |
|---|
| `public JButton(Icon ic)`<br>//Constructor to initialize the button object with the icon specified by ic. |
| `public JButton(String str)`<br>//Constructor to initialize the button object to the text specified by str. |
| `public JButton(String str, Icon ic)`<br>//Constructor to initialize the button object to the text specified by str and the icon specified by ic. |
| `public void setText(String str)`<br>//Method to set the text of the button to the string specified by str. |
| `public String getText()`<br>//Method to return the text contained in the button. |
| `public void addActionListener(ActionListener obj)`<br>//Method to register a listener object to the button object. |

The following three lines will create two buttons, Calculate and Exit, shown earlier in Figure 6-2:

```
JButton calculateB, exitB; //Line 1
calculateB = new JButton("Calculate"); //Line 2
exitB = new JButton("Exit"); //Line 3
```

The statement in Line 1 declares calculateB and exitB to be reference variables of type JButton. The statement in Line 2 instantiates the button object calculateB and sets the text for the button to the string Calculate. Similarly, the statement in Line 3 instantiates the button object exitB and sets the text for exitB to the string Exit.
