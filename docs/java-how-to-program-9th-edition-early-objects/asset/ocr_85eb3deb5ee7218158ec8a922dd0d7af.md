![](bbox=[0.22, 0.11, 0.77, 0.21])

# Fig. 23.9 | Applet that adds two double values entered via input dialogs. (Part 2 of 2.)

```
```html
<html>
<body>
<applet code = "AdditionApplet.class" width = "300" height = "50">
</applet>
</body>
</html>
```
```

# Fig. 23.10 | AdditionApplet.html loads class AdditionApplet of Fig. 23.9 into an applet container.

The applet requests that the user enter two floating-point numbers. In Fig. 23.9, line 9 declares instance variable sum of type double. The applet contains two methods—init (lines 12–27) and paint (lines 30–40). When an applet container loads this applet, the container creates an instance of class AdditionApplet and calls its init method—this occurs only once during an applet's execution. Method init normally initializes the applet's fields (if they need to be initialized to values other than their defaults) and performs other tasks that should occur only once when the applet begins execution. The first line of init always appears as shown in line 12, which indicates that init is a public method that receives no arguments and returns no information when it completes.

Lines 15–24 declare variables to store the values entered by the user, obtain the user input and convert the Strings entered by the user to double values. Line 26 adds the values stored in variables number1 and number2, and assigns the result to instance variable sum. At this point, the applet's init method returns program control to the applet container, which then calls the applet's start method. We did not declare start in this applet, so the one inherited from class JApplet is called here.

Next, the applet container calls the applet's paint method, which draws a rectangle (line 36) where the addition result will appear. Line 39 calls the Graphics object's drawString method to display the results. The statement concatenates the value of instance variable sum to the String "The sum is " and displays the concatenated String.

> **Software Engineering Observation 23.1**
> The only statements that should be placed in an applet's init method are those that should execute only once when the applet is initialized.

# 23.6 Sandbox Security Model

For security reasons, it's generally considered dangerous to allow applets or any other program that you execute from a web browser to access your local computer. So, you must