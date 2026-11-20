# Building a Custom Control

As a start, we'll build a text box control with the desired background color (Yellow), foreground color (Blue), and font (Size 10, Arial). Start a new Visual C# project. In the New Project window, choose Visual C#, Windows, Classic Desktop. Select Windows Forms Control Library and name the project NumericTextBox (put the project in a folder of your choice – here we use LearnVCS/VCS Code\Class

![](bbox=[0.01, 0.15, 0.7, 0.48])

3):

By default, when you create a new Windows Control Library project, a new blank user control, and associated code, will be created as a starting point and saved as a file named UserControl1.cs. Rename this file NumericTextBox.cs. Go to the Solution Explorer window, click the Show All Files button and delete the NumericTextBox.Designer.cs file.

![](bbox=[0.3, 0.6, 0.7, 0.82])

We do not need this file since our control has no separate interface (it uses the TextBox interface).

Open the code window in the NumericTextBox.cs file and make the shaded changes: namespace NumericTextBox

```
{
```