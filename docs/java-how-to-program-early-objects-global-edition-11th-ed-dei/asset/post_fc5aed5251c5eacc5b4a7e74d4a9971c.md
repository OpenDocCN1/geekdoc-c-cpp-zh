
### Adding a Label to the VBox

Expand the Scene Builder Library window's Controls section by clicking the right arrow (icon) next to Controls, then drag-and-drop a Label from the Controls section onto the VBox in Scene Builder's content panel. (You also can double-click Label in the Containers section to add the Label.) Scene Builder automatically centers the Label object horizontally and vertically in the VBox, based on the VBox's Alignment property (Fig. 3.14).

![](img/4280821619cd5e3c795c4b5e26f298e0_145_0.png)

Fig. 3.14 | Label centered in a VBox.

### Changing the Label's Text

You can set a Label's text either by double clicking it and typing the new text, or by selecting the Label and setting its Text property in the Inspector's Properties section. Set the Label's text to "Welcome to JavaFX!".

### Changing the Label's Font

For this app, we set the Label to display in a large bold font. To do so, select the Label, then in the Inspector's Properties section, click the value to the right of the Font property (Fig. 3.15). In the window that appears, set the Style property to Bold and the Size property to 30. The design should now appear as shown in Fig. 3.16.

![](img/4280821619cd5e3c795c4b5e26f298e0_145_1.png)

Fig. 3.15 | Setting the Label's Font property.

![](img/4280821619cd5e3c795c4b5e26f298e0_146_0.png)

**Fig. 3.16** | Welcome GUI's design after adding and configuring a Label1.

### 3.6.9 Adding and Configuring an ImageView

Finally, you'll add the ImageView that displays bug.png.

### Adding an ImageView to the VBox

Drag and drop an ImageView from the Library window's Controls section to just below the Label1, as shown in Fig. 3.17. You can also double-click ImageView in the Library window, in which case Scene Builder automatically places the new ImageView object below the VBox's current contents.

![](img/4280821619cd5e3c795c4b5e26f298e0_146_1.png)

**Fig. 3.17** | Dragging and dropping the ImageView below the Label1.

### Setting the ImageView's Image

Next you'll set the image you'd like to display:

- 1. Select the ImageView, then in the Inspector's Properties section click the ellipsis (...) button to the right of the Image property. By default, Scene Builder opens a dialog showing the folder in which the FXML file is saved. This is where you placed the image file bug.png in Section 3.6.5.

- 2. Select the image file, then click Open. Scene Builder displays the image and resizes the ImageView to match the image's aspect ratio—the ratio of the image's width to its height.

### Changing the ImageView's Size

We'd like to display the image at its original size. If you reset the ImageView's default Fit Width and Fit Height property values—which Scene Builder set for you when you dragged the ImageView onto the design—Scene Builder will resize the ImageView to the image's exact dimensions. To reset these properties:

- 1. Expand the Inspector's Layout section.

- 2. Hover the mouse over the Fit Width property's value. This displays the button to the right of the property's value. Click the button and select Reset to Default to reset the value. This technique can be used with any property value to reset its default.

- 3. Repeat Step 2 to reset the Fit Height property's value.

You're now completed the GUI. Scene Builder's content panel should now appear as shown in Fig. 3.18. Save the FXML file by selecting File > Save.

![](img/4280821619cd5e3c795c4b5e26f298e0_147_0.png)

Fig. 3.18 | Completed Welcome GUI in Scene Builder's content panel.

### 3.6.10 Previewing the Welcome GUI

You can preview what the design will look like in a running application's window. To do so, select Preview > Show Preview in Window, which displays the window in Fig. 3.19.

![](img/4280821619cd5e3c795c4b5e26f298e0_148_0.png)

Fig. 3.19 | Previewing the **Welcome** GUI on Microsoft Windows 10—only the window borders will differ on Linux, macOS and earlier Windows versions.

### GUI and Graphics Case Study Exercise

3.1 Find four images of famous landmarks using websites such as Flickr. Create an app similar to the Welcome app in which you arrange the images in a collage. Add text that identifies each landmark. You can use images that are part of your project or you can specify the URL of an online image.

### 3.7 Wrap-Up

In this chapter, you learned how to create your own classes and methods, create objects of those classes and call methods of those objects to perform useful actions. You declared instance variables of a class to maintain data for each object of the class, and you declared your own methods to operate on that data. You learned how to call a method to tell it to perform its task, how to pass information to a method as arguments whose values are assigned to the method’s parameters and how to receive the value returned by a method. You learned the difference between a local variable of a method and an instance variable of a class, and that only instance variables are initialized automatically. You also learned how to use a class’s constructor to specify the initial values for an object’s instance variables. You saw how to create UML class diagrams that model visually the methods, attributes and constructors of classes. Finally, you learned about floating-point numbers (numbers with decimal points)—how to store them with variables of primitive type double, how to input them with a Scanner object and how to format them with printf and format specifier %f for display purposes. [In Chapter 8, we’ll begin representing monetary amounts precisely with class BigDecimal.] You may have also begun the optional GUI and Graphics case study, learning how to write your first GUI applications. In the next chapter we begin our introduction to control statements, which specify the order in which a program’s actions are performed. You’ll use these in your methods to specify how they should order their tasks.

### Summary

### Section 3.2 Instance Variables, set Methods and get Methods

- Each class you create becomes a new type that can be used to declare variables and create objects.
- You can declare new classes as needed; this is one reason Java is known as an extensible language.

### Section 3.2.1 Account Class with an Instance Variable, a set Method and a get Method

- Each class declaration that begins with the access modifier (p. 122) public must be stored in a file that has the same name as the class and ends with the .java filename extension.
- Every class declaration contains keyword class followed immediately by the class’s name.
- Class, method and variable names are identifiers. By convention all use camel-case names. Class names begin with an uppercase letter, and method and variable names begin with a lowercase letter.
- An object has attributes that are implemented as instance variables (p. 123) and carried with it throughout its lifetime.
- Instance variables exist before methods are called on an object, while the methods are executing and after the methods complete execution.
- A class normally contains one or more methods that manipulate the instance variables that belong to particular objects of the class.
- Instance variables are declared inside a class declaration but outside the bodies of the class’s method declarations.
- Each object (instance) of the class has its own copy of each of the class’s instance variables.
- Most instance-variable declarations are preceded with the keyword private (p. 123), which is an access modifier. Variables or methods declared with access modifier private are accessible only to methods of the class in which they’re declared.
- Parameters are declared in a comma-separated parameter list (p. 124), which is located inside the parentheses that follow the method name in the method declaration. Multiple parameters are separated by commas. Each parameter must specify a type followed by a variable name.
- Variables declared in the body of a particular method are local variables and can be used only in that method. When a method terminates, the values of its local variables are lost. A method’s parameters are local variables of the method.
- Every method’s body is delimited by left and right braces ({ and }).
- Each method’s body contains one or more statements that perform the method’s task(s).
- The method’s return type specifies the type of data returned to a method’s caller. Keyword void indicates that a method will perform a task but will not return any information.
- Empty parentheses following a method name indicate that the method does not require any parameters to perform its task.
- When a method that specifies a return type (p. 124) other than void is called and completes its task, the method must return a result to its calling method.
- The return statement (p. 125) passes a value from a called method back to its caller.
- Classes often provide public methods to allow the class’s clients to set or get private instance variables.

### Section 3.2.2 AccountTest Class That Creates and Uses an Object of Class Account

- A class that creates an object of another class, then calls the object’s methods, is a driver class.
- Scanner method nextLine (p. 126) reads characters until a newline character is encountered, then returns the characters as a String.
