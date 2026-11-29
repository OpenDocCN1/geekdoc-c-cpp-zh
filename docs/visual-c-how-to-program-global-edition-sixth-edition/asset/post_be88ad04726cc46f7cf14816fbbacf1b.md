
## Auto-Generated Code Stored in Separate File

A Form is a container for controls and components. When you drag an item from the Toolbox onto the Form, Visual Studio generates code that creates the object and sets its basic properties. This code is updated when the control or component's properties are modified in the IDE. Removing a control or component from the Form deletes the corresponding generated code. The IDE maintains the generated code in a separate file using partial classes—classes that are split among multiple files and assembled into a single class by the compiler. You could write this code yourself, but it's much easier to allow Visual Studio to handle the details. We introduced visual programming concepts in Section 2.6. In this chapter and the next, we use visual programming to build more substantial GUIs.

## Common Form Properties, Methods and an Event

Each control or component we present in this chapter is located in namespace System.Windows.Forms. To create a Windows Forms app, you generally create a Windows Form, set its properties, add controls to the Form, set their properties and implement event handlers (methods) that respond to events generated when a user interacts with the control. Figure 14.4 lists common Form properties, common methods and a common event.

| Form properties, methods and an event | Description |
| :--- | :--- |
| **Common Properties** | |
| AcceptButton | Default Button that's clicked when you press Enter. |
| AutoScroll | bool value (false by default) that allows or disallows scrollbars when needed. |
| CancelButton | Button that's clicked when the Escape key is pressed. |
| FormBorderStyle | Border style for the Form (Sizable by default). |
| Font | Font of text displayed on the Form, and the default font for controls added to the Form. |
| Text | Text in the Form's title bar. |
| **Common Methods** | |
| Close | Closes a Form and releases all resources, such as the memory used for the Form's contents. A closed Form cannot be reopened. |
| Hide | Hides a Form, but does not destroy the Form or release its resources. |
| Show | Displays a hidden Form. |
| **Common Event** | |
| Load | Occurs before a Form is displayed to the user. You'll learn about events and event-handling in the next section. |

Fig. 14.4 | Common Form properties, methods and an event.

## 14.3 Event Handling

Normally, a user interacts with an app's GUI to indicate the tasks that the app should perform. For example, when you write an e-mail in an e-mail app, clicking the Send button tells the app to send the e-mail to the specified e-mail addresses. GUIs are event driven. When the user interacts with a GUI component, the interaction—known as an event—drives the program to perform a task. Before GUIs, the program told the user what to do next. With GUIs, the user tells the program what to do. Common events (user interactions) that might cause an app to perform a task include

- clicking a Button,
- typing in a TextBox,
- selecting an item from a menu,
- closing a window and
- moving the mouse.

All GUI controls have events associated with them. Objects of other types also can have associated events as well. A method that performs a task in response to an event is called an event handler, and the overall process of responding to events is known as event handling.

### 14.3.1 A Simple Event-Driven GUI

The Form in the app of Fig. 14.5 contains a Button that a user can click to display a MessageBox. In line 6, notice the namespace declaration, which is inserted for every class you create—we’ve been removing these from earlier simple examples. Namespaces organize groups of related classes. Recall from Section 7.4.3 that each class’s name is actually a combination of its namespace name, a dot (.) and the class name—again, this is known as the class’s fully qualified name. We’ll use namespaces like this in Chapters 15 and 19. If another namespace also contains a class with the same name, the fully qualified class names must be used to distinguish between the classes in the app and prevent a name conflict (also called a name collision).

```
1 // Fig. 14.5: SimpleEventExampleForm.cs
2 // Simple event handling example.
3 using System;
4 using System.Windows.Forms;
5
6 namespace SimpleEventExample
7 {
8 // Form that shows a simple event handler
9 public partial class SimpleEventExampleForm : Form
10 {
11 // default constructor
12 public SimpleEventExampleForm()
13 {
14 InitializeComponent();
15 }
16
17 // handles click event of Button clickButton
18 private void clickButton_Click(object sender, EventArgs e)
19 {
20 MessageBox.Show("Button was clicked.");
21 }
22 }
23 }
```

![](img/0bb58a0bf8cd9ce396869b1f2d921360_590_0.png)

Fig. 14.5 | Simple event-handling example. (Part 2 of 2).

### Renaming the Form1.cs File

Using the techniques presented in Section 2.6, create a Form containing a Button. First, create a new Windows Forms app named SimpleEventExample. Then:

- 1. Rename the Form1.cs file to SimpleEventExampleForm.cs in the Solution Explorer.
- 2. Click the Form in the designer, then use the Properties window to set the Form's Text property to "Simple Event Example".
- 3. Set the Form's Font property to Segoe UI, 9pt. To do so, select the Font property in the Properties window, then click the ellipsis (...) button in the property's value field to display a font dialog.

### Adding a Button to the Form

Drag a Button from the Toolbox onto the Form. In the Properties window, set the (Name) property (which specifies the Button's variable name) to clickButton and the Text property to Click Me. By convention, a control's variable name ends with the control's type. For example, in the variable name clickButton, "Button" is the control's type.

### Adding an Event Handler for the Button's Click Event

When the user clicks the Button in this example, we want the app to respond by displaying a MessageBox. To do this, you must create an event handler for the Button's Click event, which you can do by double clicking the Button on the Form. This opens the file containing the following empty event handler in the program code:

```
private void clickButton_Click(object sender, EventArgs e)
{
}
```

By convention, the IDE names the event-handler method as objectName_eventName (e.g., clickButton_Click). The clickButton_Click event handler executes when the user clicks the clickButton control.

### Event Handler Parameters

Each event handler receives two parameters when it's called. The first—an object reference named sender by default—is a reference to the object that the user interacted with to generate the event. The second is a reference to an EventArgs object (or an object of an EventArgs derived class), which is typically named e. This object contains additional information about the event that occurred. EventArgs is the base class of all classes that represent event information.

### Displaying a MessageBox

To display a MessageBox in response to the event, insert the statement

```
MessageBox.Show("Button was clicked.");
```

in the event handler's body. The resulting event handler appears in lines 18–21 of Fig. 14.5. When you execute the app and click the Button, a MessageBox appears displaying the text "Button was clicked.".

### 14.3.2 Auto-Generated GUI Code

Visual Studio places the auto-generated GUI code in the Form class's Designer.cs file—in this example, the file SimpleEventExampleForm.Designer.cs. You can open this file by expanding the Form class's node in the Solution Explorer window and double clicking the file name that ends with Designer.cs. Figs. 14.6 and 14.7 show this file's contents. The IDE collapses the code in lines 23–57 of Fig. 14.7 by default—you can click the

![](img/0bb58a0bf8cd9ce396869b1f2d921360_591_0.png)

icon next to line 23 to expand the code, then click the

![](img/0bb58a0bf8cd9ce396869b1f2d921360_591_1.png)

icon to that line to collapse it.

![](img/0bb58a0bf8cd9ce396869b1f2d921360_591_2.png)

Fig. 14.6 | First half of the Visual Studio generated code file.
