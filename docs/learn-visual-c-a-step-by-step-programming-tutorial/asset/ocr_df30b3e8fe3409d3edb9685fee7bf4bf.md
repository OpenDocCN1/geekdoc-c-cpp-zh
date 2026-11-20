# Adding Methods to a Class

Class methods allow objects to perform certain tasks. Class methods are written like any Visual C# general method. Like constructors, a class can have overloaded methods, similar to the overloaded methods we have seen with the built-in objects of Visual C#.

To add a method to a class description, first select a name and a type of information the method will return (if there is any returned value). The framework for a method named MyMethod that returns a type value is: public type MyMethod()

```
{
}
}
```

This code is usually placed following the accessor methods in a class description.

In our Widget example, say we want a method that describes the color and size of the widget. Such a method would look like this: public string DescribeWidget()

```
{
return ("My widget is colored " + widgetColor + "\\nMy widget size is " +
widgetSize.ToString()); }
```

Type the above code near the end of the Widget.cs file in our example.

To use an object's method in code, use the following syntax: objectName.MethodName(Arguments);

In this syntax, objectName is the name of the object, MethodName the name of the method and Arguments is a comma-delimited list of any arguments needed by the method.

To try the DescribeWidget method in our example, return to the WidgetExample.cs code and modify the shaded line as shown: private void frmWidget_Load(object sender, EventArgs e) {

```
Widget myWidget;
myWidget = new Widget("blue", 22);
txtWidget.Text = myWidget.DescribeWidget();
}
```

In this code, we now use the method to describe widget color and size. Note the method has been added to the Intellisense menu. Run the application to check that the method works as expected. The output