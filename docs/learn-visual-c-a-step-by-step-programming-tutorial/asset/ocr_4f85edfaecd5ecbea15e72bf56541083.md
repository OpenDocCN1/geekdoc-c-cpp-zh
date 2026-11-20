```
ArmedWidget myArmedWidget;
myArmedWidget = new ArmedWidget();
myArmedWidget.WidgetColor = "white ";
myArmedWidget.WidgetSize = 33;
myArmedWidget.WidgetArms = 11;
txtWidget.Text += "\r\n\r\n" + myArmedWidget.DescribeWidget(); txtWidget.Text +=
"\r\nMy myArmedWidget has " + myArmedWidget.WidgetArms.ToString() + " arms.";
txtWidget.Text += "\r\n" + myArmedWidget.CompareWidget(); txtWidget.Text += "\r\n" +
myArmedWidget.CompareWidget(15);
}
```

Notice that when you type this new code, the Intellisense feature recognizes the inherited properties and methods of the new class.

Run the application to see:

![](bbox=[0.26, 0.35, 0.74, 0.62])

You see the descriptions of both the old ‘standard’ widget and the new, improved ‘armed’ widget.

You may have noticed a couple of drawbacks to this inherited class. First, the method used to describe the widget (**DescribeWidget**) only provides color and size information. We added an extra line of code to define the number of arms. It would be nice if this information could be part of the **DescribeWidget** method. That process is called **overriding** methods. Second, we need to know how to use the constructors developed for the **Widget** class in our new **ArmedWidget** class. Let’s attack both drawbacks.

If your new class is to use a method that has the same name (and same argument list) as a method in the base class (the class you inherit from), two things must happen. First, the base class method must be **overridable**. This simply means it is defined using the **virtual** keyword in its original definition. This requires a little thinking ahead when defining a class. That is, you must decide if a class inheriting the base class might redefine any method. Then, to use an overridable method in the new class, you redefine the method using the **override** keyword. An example will make this clear.

Return to the **Widget.cs** class file. We will make the **DescribeWidget** function overridable. Add