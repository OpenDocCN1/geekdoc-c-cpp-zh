# # Adding a Class to a Visual C# Project

The first step in creating our own object is to define the class from which the object will be created. This step (and all following steps) is best illustrated by example. In the example here, we will be creating Widget objects that have two properties: a color and a size. Start a new project in Visual C# – name the project Widget Class. Place a text box control on the form. Set these properties:

+   Form1:
+   - Name: frmWidget
+   - FormBorderStyle: Fixed Single
+   - Starting Position: CenterScreen
+   - Text: Widget Class Example

+   textBox1:
+   - Name: txtWidget
+   - Font Size: 10
+   - Multiline: True
+   - ScrollBars: Vertical

Use WidgetExample.cs to save the form file. Your finished form should resemble this:

![](bbox=[0.015, 0.49, 0.51, 0.745])

We need to add a class to this project to allow the definition of our Widget objects. We could add the class in the existing form file. However, doing so would defeat a primary advantage of objects that being re-use. Hence, we will create a separate file to hold our class. To do this, go to Solution Explorer, right-click the project name (Widget Class), choose Add, then Add Class. The following window will appear: