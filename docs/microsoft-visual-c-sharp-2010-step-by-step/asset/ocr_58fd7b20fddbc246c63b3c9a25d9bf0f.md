Note This example shows a class. Remember that the virtual keyword is not valid when creating a struct because structures are implicitly sealed.

You can also choose to implement a property by using the explicit interface implementation syntax covered in Chapter 13. An explicit implementation of a property is nonpublic and nonvirtual (and cannot be overridden). For example:

```
struct ScreenPosition : ISCreenPosition
{
    ...
    int ISCreenPosition.X
    {
        get { ... }
        set { ... }
    }

    int ISCreenPosition.Y
    {
        get { ... }
        set { ... }
    }
    ...
    private int x, y;
}
```

# Using Properties in a Windows Application

When you set property values of objects such as TextBox controls, Windows, and Button controls by using the Properties window in Microsoft Visual Studio 2010, you are actually generating code that sets the values of these properties at run time. Some components have a large number of properties, although some properties are more commonly used than others. You can write your own code to modify many of these properties at run time by using the same syntax you have seen throughout this chapter.

In the following exercise, you will use some predefined properties of the TextBox controls and the Window class to create a simple application that continually displays the size of its main window, even when the window is resized.

+   Use properties
+   
+   1. Start Visual Studio 2010 if it is not already running.
+   
+   2. Open the WindowProperties project, located in the \Microsoft Press\Visual CSharp Step By Step\Chapter 15\WindowProperties folder in your Documents folder.