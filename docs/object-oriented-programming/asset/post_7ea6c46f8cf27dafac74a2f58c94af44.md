
commonly used components are the push buttons. The appearance of a frame window is determined by the combination of the components contained in the frame window and by the layout manager, which is used to position the components contained in the frame window. Here, you discuss how to add the following AWT components in a frame window:

- Push buttons
- Labels and text fields
- Check boxes and radio buttons
- Choice lists
- Lists
- Scroll bars
- Text area

These components are the subclasses of the Component class. Now, let's discuss implementation of each of these components in the next subsections.

## Handling Push Buttons

The Button class is used to create and add push buttons to a frame window that can be used to perform specific functions, such as calculating the sum of two numbers on pressing the button or changing the background color of the frame window.

Table 6 lists the constructors of the Button class:

| Constructor | Description |
|---|---|
| Button() | Constructs a button without a label. |
| Button(String str) | Constructs a button with the specific label. |

Table 7 lists the noteworthy methods of the Button class:

| Method | Description |
|---|---|
| String getLabel() | Returns the label of a button. |
| void setLabel(String str) | Sets the specified string as a button label. |
| void addActionListener(ActionListener al) | Adds a specified listener to a component to receive the events from a button. |
| void removeActionListener(ActionListener al) | Removes an action listener from a component so that it no longer receives the events from a button. |
| String getActionCommand() | Returns the command of the event caused by a button. |
| void setActionCommand(String command) | Sets the command name for the action of an event caused by a button. |

Now, let's create a simple class named the ButtonDemo, which shows how to add a push button in a frame window. The ButtonDemo class also handles the events of the button, such as clicking of the button. Listing 7 shows the ButtonDemo class (you can find the ButtonDemo.java file on the CD in the code\Appendix A folder).

- Listing 7: Adding Buttons to a Frame Window

```
import java.awt.*;
import java.awt.event.*;

class ButtonDemo extends Frame implements ActionListener
{
//Declaring buttons
private Button b1;
private Button b2;
ButtonDemo()
{
this.setLayout(null);// setting layout to null
//Instantiating Buttons
b1 = new Button("pink");
b2 = new Button("Blue");
//adding buttons to the frame
add(b1);
add(b2);
//setting labels for button
b1.setLabel("Pink Background");
b2.setLabel("Blue Background");
b1.setBounds(100, 200, 100, 40);
b2.setBounds(300, 200, 100, 40);
//handling button events
b1.addActionListener(this);
b1.setActionCommand("pink");
b2.addActionListener(this);
//setting second button disabled
b2.setEnabled(false);
}

public void actionPerformed(ActionEvent e)
{
String action;
action = e.getActionCommand();
if(action.equals("pink"))
{
setBackground(Color.pink);
b1.setEnabled(false);
b2.setEnabled(true);
}
else if(action.equals("Blue Background"))
{
setBackground(Color.blue);
b1.setEnabled(true);
b2.setEnabled(false);
}
}
public static void main(String args[])
{
ButtonDemo c = new ButtonDemo();
c.setTitle("Adding Button"); // setting frame title
c.setSize(300,300); // setting frame size
c.setVisible(true);
//Handling closing of window
c.addWindowListener(new WindowAdapter(){
public void windowClosing(WindowEvent e)
System.exit(0);
}); } }
}
```

In Listing 7, the java.awt.event package is imported along with the java.awt package to use their classes and methods. The ButtonDemo class extends the Frame class and implements the ActionListener interface. In the ButtonDemo class, two buttons, b1 and b2, are created. When a user clicks the buttons, the actionPerformed() method of the ButtonDemo class is invoked. The background color of the frame window is changed, depending on which button is clicked. Figure 6 shows the output when the Pink Background button is clicked:

![](img/f9857ae7ef08568f471b41c07cb64954_330_0.png)

Figure 6: Displaying the Action Performed on Clicking a Button

On clicking the Pink Background button, the background color of the frame window changes from white to pink. Moreover, the Pink Background button gets disabled and the Blue Background button gets enabled. Similarly, on clicking the Blue Background button, the background color changes from pink to blue, and the Pink Background button gets enabled, as shown in Figure 7:

![](img/f9857ae7ef08568f471b41c07cb64954_331_0.png)

Figure 7: Displaying the Change of the Background Color on Clicking a Button

Now, let's learn how labels and text fields are added to a frame window.

## Adding Labels and Text Fields

A label is a constant text, which is generally used to direct a user to do something. For example, in the form to create an e-mail address, you must have come across the text Name, in front of which you are provided blank space to enter your name. This Name text is known as the label and the blank space is known as a text field. The classes used to create a label and text field are `Label` and `TextField`, respectively. Table 8 lists the constructors of the `Label` class:

| Constructor | Description |
|---|---|
| `Label()` | Constructs an empty label. |
| `Label(String str)` | Constructs a label with the specified text. |
| `Label(String str, int alignment)` | Constructs a label with the specified string str, which is justified according to certain alignment constants, such as RIGHT, LEFT, or CENTER. Alignment constants are used with the class name, for example, `Label.Right`. |

Table 9 lists the noteworthy methods of the `Label` class:

| Method | Description |
|---|---|
| `String getText()` | Returns the text of a label. |
| `void setText(String str)` | Sets the specified string as the text of a label. |
| `void setAlignment(int Alignment)` | Sets a label to the specified alignment. |
| `int getAlignment()` | Returns the current alignment of a label. |

Table 10 lists the constructors of the `TextField` class:

| Constructor | Description |
| :--- | :--- |
| `TextField()` | Constructs an empty text field. |
| `TextField(String str)` | Constructs a text field with the specified text. |
| `TextField(int col)` | Constructs a text field with the specified number of columns. The number of columns represents the maximum number of characters that can be entered in the text field. |
| `TextField(String str, int col)` | Constructs a text field with the specified text and number of columns. |

Table 11 lists noteworthy methods of the `TextField` class:

| Method | Description |
| :--- | :--- |
| `String getText()` | Retrieves text from a text field. |
| `void setText(String str)` | Sets the specified string in a text field. |
| `void addActionListener(ActionListener al)` | Adds the specified listener to a component to receive events. |
| `void removeActionListener(ActionListener al)` | Removes the action listener from a component so that it no longer receives events. |
| `void setEchoChar(char c)` | Hides the text typed in a text field by a specified character. This method is used when you do not want to display the text to a user. For example, you must have noticed that whenever you login to your e-mail account, the password entered is displayed in a different format, such as *. |
| `void setColumns(int col)` | Sets the specified number of columns in a text field. |
| `int getColumns()` | Returns the number of columns in a text field. |

Now, let's create a simple frame window, which contains a label and a text field. Listing 8 shows the `LabelTextDemo` class that explains how to add a label and text field in a frame window (you can find the `LabelTextDemo.java` file on the CD in the code/Appendix A folder):

- Listing 8: Adding a Label and Text Field

```java
import java.awt.*;
import java.awt.event.*;
class LabelTextDemo extends Frame
{
    Label lab;
    TextField t1;
```
