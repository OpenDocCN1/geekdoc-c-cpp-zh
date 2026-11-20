# Converting an Application Program to an Applet

At this point, you might wonder whether there is a simple scheme to convert GUI applications to applets. An applet class shares many features of a GUI application. The main differences are:

+   - An applet class is derived from the class `JApplet`, whereas a GUI application class is created by extending the class `JFrame`.
+   - Applets do not have the method `main`. Instead, an applet invokes the `init`, `start`, `paint`, `stop`, and `destroy` methods in sequence. Quite often, you place the initialization code in `init` and the output is produced by the method `paint`.
+   - Applets do not use constructors. Instead, they use the method `init` to initialize various GUI components and data members.
+   - Applets do not require methods such as `setVisible`. Applets are embedded in HTML documents, and it is the HTML document that displays the applet.
+   - Applets do not use the method `setTitle`; the HTML document sets the title.
+   - Applets do not use the method `setSize`; the HTML document specifies the size of the applet.
+   - Applets do not have to be closed. In particular, there is no `Exit` button. The applet closes when the HTML document closes.

Therefore, in most cases, you perform the following five steps to convert a GUI application to an applet:

+   1. Make your `class` extend the definition of the class `JApplet`. In other words, change `JFrame` to `JApplet`.
+   2. Change the constructor to the method `init`.
+   3. Remove method calls such as `setVisible`, `setTitle`, and `setSize`.
+   4. Remove the method `main`.
+   5. Remove the `Exit` button, if you have one, and all code associated with it, such as the action listener, and so on.

As an example, we modify the temperature conversion program presented in Chapter 6 as a GUI application. The statements changed to create an applet are shown as comments.

```
//Java program to convert the temperature between
//Celsius and Fahrenheit.
import java.awt.*;
import java.awt.event.*;
import javax.swing.*;
```