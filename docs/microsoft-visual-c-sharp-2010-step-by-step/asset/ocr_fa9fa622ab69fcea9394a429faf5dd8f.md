# Add cancellation functionality to the GraphDemo application

+   1. Using Visual Studio 2010, open the GraphDemo solution, located in the \\Microsoft Press\\Visual CSharp Step By Step(Chapter 27)\\GraphDemo Canceling Tasks folder in your Documents folder. This is a completed copy of the GraphDemo application from the previous exercise that uses tasks and threads to improve responsiveness.

+   2. In Solution Explorer, in the GraphDemo project, double-click GraphWindow.xaml to display the form in the Design View window.

+   3. From the Toolbox, add a Button control to the form under the duration label. Align the button horizontally with the plotButton button. In the Properties window, change the Name property of the new button to cancelButton, and change the Content property to Cancel. The amended form should look like the following image.

![](bbox=[0.23, 0.39, 0.81, 0.645])

+   4. Double-click the Cancel button to create a Click event handling method called cancelButton_Click.

+   5. In the GraphWindow.xaml.cs file, locate the getDataForGraph method. This method creates the tasks used by the application and waits for them to complete. Move the declaration of the Task variables to the class level for the GraphWindow class as shown in bold in the following code, and then modify the getDataForGraph method to instantiate these variables:

```
public partial class GraphWindow : Window
{
    ...
    private Task first, second, third, fourth;
    ...
    private byte[] getDataForGraph(int dataSize)
```