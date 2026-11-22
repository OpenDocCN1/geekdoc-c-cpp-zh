
```java
LabelTextDemo()
{
    this.setLayout (null);
    lab = new Label ("Name");
    lab.setBounds (60, 60, 50, 50);
    tf = new TextField (30);
    tf.setBounds (130, 75, 120, 20);
    this.add (lab);
    this.add (tf);
    addWindowListener (new WindowAdapter()
    {
        public void windowClosing (WindowEvent e)
        {
            System.exit (0);
        }
    });
}
public static void main (String args [])
{
    LabelTextDemo c = new LabelTextDemo ();
    c.setTitle ("Adding Label and Text field ");
    // Setting the frame title
    c.setSize (300,300);// setting the frame size
    c.setVisible (true);
}
```

In Listing 8, a class named LabelTextDemo is created, which extends the Frame class to use its functionality. Inside this class, you first create the objects of the Label and TextField classes, similar to the way adopted to create the objects of the Button class in Listing 7, and then create the constructor of the LabelTextDemo class.

You have allocated memory to the objects inside the LabelTextDemo class constructor, and set the dimensions of the frame window. The objects are then added to the frame window by using the add() method. Figure 8 displays the output of Listing 8:

![](img/f9857ae7ef08568f471b41c07cb64954_333_0.png)

### Figure 8: Displaying a Label and a Text Field

Figure 8 shows a label and text box in a frame window. Let's learn how to add a check box and radio button in the next section.

## Adding Check Box and Radio Button

A check box is a square-shaped box, which displays an option to a user. When the user selects the check box, a visual indication of some kind, such as a check mark, appears to specify that the check box is selected. If the check box is selected again, then the check box is cleared.

A radio button, on the other hand, is a round-shaped button, and only one radio button can be selected from the given group of radio buttons as compared to check boxes, which you can select more than one at a time. Radio buttons are created by adding check boxes to a check box group. The class used to create the radio buttons is known as the CheckboxGroup class, while the class used to create a check box is the Checkbox class. Table 12 lists the noteworthy constructors of the Checkbox class:

| Constructor | Description |
|---|---|
| Checkbox() | Constructs a check box without a label. |
| Checkbox(String str) | Constructs a check box with a specified label. |
| Checkbox(String str, boolean state) | Constructs a check box with a specified label and also sets its state, that is, if the state is set to true, then the check box is selected; otherwise, it is not selected. |

Table 13 lists the noteworthy methods of the Checkbox Class:

| Method | Description |
|---|---|
| boolean getState() | Returns true if a check box is in the selected state; otherwise, it returns false. |
| void setState(boolean state) | Sets the state of a check box as either true or false. |
| void addItemListener(ActionListener al) | Adds the specified item listener to a check box component to receive item events. |
| void removeItemListener(ActionListener el) | Removes an item listener from a check box component so that it no longer receives events. |
| String getLabel() | Returns the label of a check box. |
| Object[] getSelectedObjects() | Returns an array of length 1, which contains the check box label, if the check box is selected, or returns null if the check box is not selected. |

The CheckboxGroup class has only one constructor, the CheckboxGroup(), which takes no parameter. Table 14 lists the noteworthy methods of the CheckboxGroup class:

| Method | Description |
| :--- | :--- |
| Checkbox getSelectedCheckbox() | Returns the current selected check box. |
| void setSelectedCheckbox(Checkbox box) | Sets the currently selected check box in a check box group. |

Now, let's create a simple frame window, which contains check boxes and radio buttons. Listing 9 shows how to add check boxes and radio buttons to a frame window (you can find the CheckRadioDemo.java file on the CD in the code\Appendix A folder):

## Listing 9: Adding Check Boxes and Radio Buttons

```java
import java.awt.*;
import java.awt.event.*;
class CheckRadioDemo extends Frame
{
 Label lab1, lab2;
 CheckboxGroup cb;
 Checkbox c1, c2, c3, c4;
 CheckRadioDemo ()
 {
 this.setLayout (null);
 lab1 = new Label ("gender");
 lab1.setBounds (60, 100, 50, 50);
 lab2 = new Label ("Items:");
 lab2.setBounds (60, 140, 50, 50);
 cb = new CheckboxGroup();
 c1 = new Checkbox ("Male", cb, true); /* passing cb object to
 checkbox class to make it radiobutton */
 c1.setBounds (130, 115, 60, 20);
 c2 = new Checkbox ("Female", cb,false);/* passing cb object to
 checkbox class to make it radiobutton */
 c2.setBounds (200, 115, 80, 20);
 c3 = new Checkbox ("Pen");
 c3.setBounds (130, 155, 50, 20);
 c4 = new Checkbox ("Book");
 c4.setBounds (200, 155, 50, 20);
 this.add (lab1);
 this.add (lab2);
 this.add (c1);
 this.add (c2);
 this.add (c3);
 this.add (c4);
 addWindowListener (new WindowAdapter()
 {
 public void windowClosing (WindowEvent e)
 { System.exit (0);
 }
 });
 }
}
```

```java
public static void main (String args [])
{
   CheckRadioDemo c = new CheckRadioDemo ();
   c.setTitle ("Adding Radio button and check box");
   c.setSize (300,300);
   c.setVisible (true);
}
```

In Listing 9, you create a class named CheckRadioDemo, which extends the Frame class to use the methods of this class. Inside the CheckRadioDemo class, you first create objects of the Label, CheckboxGroup, and Checkbox classes and then create the constructor of the CheckRadioDemo class.

Inside the constructor, memory is allocated to the objects and the CheckboxGroup object is passed to the c1 and c2 Checkbox objects to create radio buttons. The objects are then added to the frame window by using the add() method. Figure 9 shows the output of Listing 9:

![](img/f9857ae7ef08568f471b41c07cb64954_336_0.png)

### Figure 9: Displaying Radio Buttons and Check Boxes in a Frame Window

Figure 9 shows a group of radio button and check boxes in a frame window.

- Handling a Choice List

The Choice class helps you to create a drop-down list. This class has only one constructor, Choice(), which is used to create an empty choice list. Table 15 lists noteworthy methods of the Choice class:

| Method | Description |
| :--- | :--- |
| void add(String item) | Adds an item to a choice component. |
| void addItemListener(ActionListener al) | Adds the specified item listener to receive events from a choice component. |
| void removeItemListener(ActionListener al) | Removes the item listener from a choice component so that it no longer receives item events. |
| `int getItemCount()` | Returns the number of items in a choice component. |
| `String getItem(int index)` | Returns the string at the given index in a choice component. |
| `int getSelectedIndex()` | Returns the index of the currently selected item and returns -1 if no item is selected. |
| `void insert(String item, int index)` | Adds the specified item at the specified index in a choice component. |
| `void remove(int index)` | Deletes an item from a choice component at the specified index. |
| `void remove(String item)` | Deletes the first occurrence of the specified item from a choice component. |

Now, let's create a simple program to understand the use of the Choice class. Listing 10 shows the ChoiceDemo class that explains how to add a drop-down list by using the Choice class (you can find the ChoiceDemo.java file on the CD in the code\Appendix A folder):

## Listing 10: Creating a Drop-down List

```java
import java.awt.*;
import java.awt.event.*;
import java.awt.Choice;
class ChoiceDemo extends Frame implements ItemListener
{
    Label lab;
    Choice ch;
    ChoiceDemo()
    {
        this.setLayout (null);
        lab = new Label ("color");
        lab.setBounds (60, 130, 50, 50);
        ch = new Choice ();
        ch.add ("Red");
        ch.add ("Blue");
        ch.add ("Pink");
        ch.add ("White");
        ch.setBounds(130, 145, 100, 20);
        ch.addItemListener(this);
        this.add (lab);
        this.add (ch);
        addWindowListener (new WindowAdapter()
        {
            public void windowClosing (WindowEvent e)
            {
            System.exit (0);
            }
        });
    }
    public static void main (String args [])
    {
        ChoiceDemo c = new ChoiceDemo ();
    }
```
