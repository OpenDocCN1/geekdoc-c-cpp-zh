| Method | Description |
| :--- | :--- |
| getClass | Every object in Java knows its own type at execution time. Method getClass (used in Sections 10.5, 14.5 and 24.3) returns an object of class Class (package java.lang) that contains information about the object's type, such as its class name (returned by Class method getName). |
| hashCode | Hashcodes are int values that are useful for high-speed storage and retrieval of information stored in a data structure that's known as a hashtable (discussed in Section 20.11). This method is also called as part of class Object's default toString method implementation. |
| wait, notify, notifyAll, toString | Methods notify, notifyAll and the three overloaded versions of wait are related to multithreading, which is discussed in Chapter 26. This method (introduced in Section 9.4.1) returns a String representation of an object. The default implementation of this method returns the package name and class name of the object's class followed by a hexadecimal representation of the value returned by the object's hashCode method. |

Fig. 9.12 | Object methods. (Part 2 of 2).

Recall from Chapter 7 that arrays are objects. As a result, like all other objects, arrays inherit the members of class Object. Every array has an overridden clone method that copies the array. However, if the array stores references to objects, the objects are not copied—a shallow copy is performed.

# 9.8 (Optional) GUI and Graphics Case Study: Displaying Text and Images Using Labels

Programs often use labels when they need to display information or instructions to the user in a graphical user interface. Labels are a convenient way of displaying GUI components on the screen and keeping the user informed about the current state of the program. In Java, an object of class JLabel (from package javax.swing) can display text, an image or both. The example in Fig. 9.13 demonstrates several JLabel features, including a plain text label, an image label and a label with both text and an image.

Lines 3–6 import the classes we need to display JLabels. BorderLayout from package java.awt contains constants that specify where we can place GUI components in the Frame. Class ImageIcon represents an image that can be displayed on a JLabel, and class JFrame represents the window that will contain all the labels.

```
1 // Fig. 9.13: LabelDemo.java
2 // Demonstrates the use of labels.
3
4 import java.awt.BorderLayout;
5 import javax.swing.ImageIcon;
6 import javax.swing.JLabel;
7 import javax.swing.JFrame;
```

Fig. 9.13 | JLabel with text and images. (Part 1 of 2).