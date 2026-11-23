If you choose a Windows Forms Application project or Windows Forms Control Library project in VS.NET, a reference to System.Windows.Forms.dll is added by default. In some other cases, such as creating a library that will work with controls, you need to add that reference manually. (You can learn more about creating controls in Windows Forms in Chapter 15.)

# USING FORMS

A window on the desktop is created in Windows Forms by using a form. Thus, a form is the outer container for your application interface.

A form is just a special kind of class in Windows Forms. A class becomes a form based on inheritance. It must have the System.Windows.Forms class in its inheritance tree, which causes the form to have the behavior and object interface a form requires.

The preferred technique to create a form is to create an instance with the New keyword, just as you would with any other class. Typical code would look like this:

```
Dim f As New Form1
f.Show()
```

# Setting a Startup Form

If you create a new Windows Forms application in Visual Studio, by default it will contain a form class named Form1. The properties for the project will be set to use that form as the startup form for the application — that is, it will be the initial form displayed when the application begins.

To change the startup form, open the Properties dialog for the project. Do this using the Project Properties menu. You can also invoke the window by right-clicking the project name in the Solution Explorer and selecting Properties from the context menu. The Properties dialog for a Windows Forms application is shown in Figure 14-1.

![](bbox=[0.09, 0.53, 0.7, 0.92])

# FIGURE 14-1