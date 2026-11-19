Both web applications and WS need to reside on a web server. However, they are different. The former refers to an application with a need to user interface. Users can use a browser to access the functions of the application. Examples of web applications include online banking, online shopping, web gaming, and online examination. The latter refers to a piece of executable code that is accessed through a programming interface. Any WS equipped with a human interface is considered a web application. A web application may use all local functions, all WS, or both as its components.

After linking the remote WS into the Windows Forms Application, we can now design the GUI. Figure 6.14 shows the GUI defined in the `Form1.cs`. We can drag and drop the GUI controls (components) in the system toolbox (button, label, textbox, etc.) on the left-hand side of the diagram into the blank area of `Form1` and add the strings for them. In this example, we added four buttons and named them, respectively:

+   1. **Invoke String Service**: This button will be linked to the WS function HelloWorld() and the returned string will be displayed in the Label area named "Print String Value Here."
+   2. **Get Pi Value**: This button will be linked to the WS function PiValue() that returns the pi value and the returned value will be displayed in the Label area named "Print Pi Value Here."
+   3. **Get Absolute Value**: This button will be linked to the WS function abs() that returns the absolute value. The returned value will be displayed in the Label area named "Print Return Value Here."
+   4. **Add Pi and Abs Value**: This button will be linked to the WS functions that are composed of PiValue() plus abs(). The sum will be displaced in the Label area named "Print Result Here."

Each function above can be considered an independent application. The first three applications use one web operation each, while the fourth application uses two web operations.

![](bbox=[0.09, 0.45, 0.86, 0.65])

Figure 6.14. Using the toolbox to design the GUI.

While adding the GUI controls (button, label, textbox) into the form, the default names are button1, button2, label1, label2, textbox1, textbox2, etc. To make the code more readable, we have renamed buttons to btnString, btnPi, btnAbs, and btnPiAbs. We have renamed the labels to lblString, lblPi, lblAbs, and lblPiAbs. We leave textbox1 and textbox2 unchanged. Notice that renaming is done in the Property list, and it must be done before we click the button and add the code for the button.

Once the graphic interface is designed, the code that draws the graphic items such as buttons, labels, and textboxes is automatically generated from the library functions, so that we can focus on the part of the code that performs the functions we want to perform. In the code below, we have highlighted the part of the code we added into the template in boldface text.

To add your code, double click each button in the form. After each click, a method template (an empty method) will be created. All you need to do is to add code in the template to perform the task the button is supposed to perform. The C# code below shows the completed code after all the buttons are programmed.