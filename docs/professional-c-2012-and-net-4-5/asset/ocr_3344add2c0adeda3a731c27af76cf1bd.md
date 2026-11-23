With WPF applications, the Properties window looks very different, as you can see in Figure 17-24. This window provides much more graphical feedback and allows graphical configuration of the properties. If it looks familiar, that might be because it originated in Expression Blend. As mentioned earlier, beginning with Visual Studio 2012, many aspects of Expression Blend and Visual Studio have been integrated.

![](bbox=[0.14, 0.19, 0.59, 0.48])

![](bbox=[0.63, 0.19, 0.93, 0.48])

> NOTE: Interestingly, the standard Properties window is implemented as a System.Windows.Forms.PropertyGrid instance, which internally uses the reflection technology described in Chapter 15, “Reflection,” to identify the properties and property values to display.

# Using the Class View Window

While the Solution Explorer can show classes and members of classes, that’s the normal job of the Class View (see Figure 17-25). To invoke the class view, select View ➤ Class View. The Class View shows the hierarchy of the namespaces and classes in your code. It provides a tree view that you can expand to see which namespaces contain what classes, and what classes contain what members. A nice feature of the Class View is that if you right-click the name of any item for which you have access to the source code, then the context menu displays the Go To Definition

![](bbox=[0.61, 0.65, 0.93, 0.96])