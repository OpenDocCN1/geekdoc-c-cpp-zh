
## Figure 9-26 The MainForm form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_609_0.png)

As shown in Figure 9-27, a new form named MessageForm will appear in the Designer. Notice that an entry for MessageForm.cs appears in the Solution Explorer.

## Figure 9-27 MessageForm added to the project

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_609_1.png)

Step 5: In the Designer, set up the MessageForm as shown in Figure 9-28.

## Figure 9-28 MessageForm

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_609_2.png)

**Step 6:** Next, you create the Click event handler for the `closeButton` control. In the Designer, double-click the `closeButton` control. This displays the MessageForm.cs file in the code editor, and you will see an empty event handler named `closeButton_Click`. Complete the event handler by typing the code shown in lines 22–23 in Program 9-8. When the user clicks the `closeButton` control, this event handler closes the form.

**Step 7:** Use the tabs at the top of the Designer to switch to `MainForm.cs [Design]`. This brings up the MainForm in the Designer.

**Step 8:** Now you create the Click event handler for the `displayFormButton` control. Double-click the `displayFormButton` control. This displays the MainForm.cs file in the code editor, and you will see an empty event handler named `displayFormButton_Click`. Complete the event handler by typing the code shown in lines 22–26 in Program 9-9. Let’s review this code:

Line 23: This statement does the following:
- It declares a MessageForm reference variable named `myMessageForm`.
- It creates a MessageForm object in memory.
- It assigns a reference to the MessageForm object to the `myMessageForm` variable.

After this statement executes, the `myMessageForm` variable will reference a MessageForm object.

Line 26: This statement displays the MessageForm on the screen and transfers control of the application to the form.

**Step 9:** Switch your view back to the MainForm in the Designer and double-click the `exitButton` control. In the code editor you will see an empty event handler named `exitButton_Click`. Complete the event handler by typing the code shown in lines 31–32 in Program 9-9.

**Step 10:** Save the project. Then, press `F5` on the keyboard or click the `Start Debugging` button (▶) on the toolbar to compile and run the application. When the application runs, the MainForm should appear, as shown on the left in Figure 9-29. Click the `Display Form` button. The MessageForm form should appear, as shown on the right in Figure 9-29.

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_610_0.png)

**Step 11:** On the MessageForm, click the `Close` button. This should close the MessageForm. Next, click the `Exit` button on the MainForm to end the application.

## Program 9-8 Completed code for the MessageForm form

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 namespace Multiform_Practice
12 {
13     public partial class MessageForm : Form
14     {
15         public MessageForm()
16         {
17             InitializeComponent();
18         }
19
20         private void closeButton_Click(object sender, EventArgs e)
21         {
22             // Close the form.
23             this.Close();
24         }
25     }
26 }
```

## Program 9-9 Completed code for the MainForm form

```
1 using System;
2 using System.Collections.Generic;
3 using System.ComponentModel;
4 using System.Data;
5 using System.Drawing;
6 using System.Linq;
7 using System.Text;
8 using System.Threading.Tasks;
9 using System.Windows.Forms;
10
11 namespace Multiform_Practice
12 {
13     public partial class MainForm : Form
14     {
15         public MainForm()
16         {
17             InitializeComponent();
18         }
19
20         private void displayFormButton_Click(object sender, EventArgs e)
21         {
22             // Create an instance of the MessageForm class.
23             MessageForm myMessageForm = new MessageForm();
24
25             // Display the form.
26             myMessageForm.ShowDialog();
27         }
28
29         private void exitButton_Click(object sender, EventArgs e)
30         {
31             // Close the form.
32             this.Close();
33         }
34     }
35 }
```

## Modal and Modeless Forms

A form can be either modal or modeless. The ShowDialog method displays a form in modal fashion. When a modal form is displayed, no other form in the application can receive the focus until the modal form is closed. The user must close the modal form before he or she can work with any other form in the application. A modeless form, on the other hand, allows the user to switch focus to another form while it is displayed. The user does not have to close a modal form to switch focus to another form. If you want to display a form in modeless fashion, call its Show method.

There is another important difference between modal and modeless forms. When you call the ShowDialog method to display a modal form, control of the program is transferred to the form, and no statements appearing after the ShowDialog method call will execute until the form is closed. Figure 9-30 illustrates this concept.

## Figure 9-30 Execution of statements after displaying a modal form

```
statement;
statement;
messageForm.ShowDialog();
statement;
statement;
statement;
statement;
These statements will not
execute until the messageForm
is closed.
```

When you call the Show method to display a modeless form, however, the statements that appear after the Show method call continue to execute while the form is displayed. The application does not wait until the modeless form is closed before executing these statements. Figure 9-31 illustrates this concept.

## Figure 9-31 Execution of statements after displaying a modeless form

```
statement;
statement;
messageForm.Show();
statement;
statement;
statement;
statement;
These statements will execute
immediately after the messageForm
form is displayed.
```

> TIP: Modeless forms are typically used in special situations. In most multifrom applications, you will want to display forms in modal fashion.

## Accessing Controls on a Different Form

The controls that you place on a form have private access by default. This means that a control that exists on a particular form can be accessed only by code that is written in that form's class. With private access, you cannot write code in one form that accesses a control on another form.

You can change the access of a control by changing its Modifiers property in the Properties window. If you change a control's Modifiers property to Public, the control can be accessed by code outside the form's class.

For example, suppose an application has a form named GreetingsForm, and GreetingsForm has a Label control named messageLabel. Furthermore, let's assume that the messageLabel control's Modifiers property has been set to Public. The following code shows how you can create an instance of GreetingsForm, assign a value to the messageLabel control's Text property, and then display the form:

```
1 GreetingsForm greetingsForm = new GreetingsForm();
2 greetingsForm.messageLabel.Text = "Good day!";
3 greetingsForm.ShowDialog();
```

The statement in line 1 creates an instance of the GreetingsForm class, referenced by the greetingsForm variable. At this point, the form exists in memory, but it has not been displayed on the screen. The statement in line 2 assigns the string "Good day!" to the messageLabel control's Text property. Notice that the control's name is preceded by greetingsForm followed by a dot. This indicates that the control is not on the current form, but on the form that is referenced by the greetingsForm variable. The statement in line 3 calls the form's ShowDialog method to display the form on the screen. When the form appears on the screen, the messageLabel control will display the text Good Day!

In Tutorial 9-6, you get a chance to create a multiform application in which code on one form creates an instance of another form and assigns values to controls on that form.

## Tutorial 9-6: Accessing a Control on a Different Form

In this tutorial, you will create an application that allows the user to select a food from the application's main form, and then display a second form that shows the selected food's nutritional information.

- VideoNote Tutorial 9-6: Accessing a Control on a Different Form

- Step 1: Start Visual Studio. Create a new Windows Forms Application project named Food Facts.

- Step 2: In the Solution Explorer window, rename the Form1.cs file to MainForm.cs. (Right-click Form1.cs, and then select Rename from the pop-up menu.) Changing the form's file name to MainForm.cs changes the form's name to MainForm.

- Step 3: In the Designer, set up the MainForm form as shown in Figure 9-32.

## Figure 9-32: The MainForm form

![](img/4f9f7fa1fbb3eb0f7ef1ee109178dc40_613_0.png)

- Step 4: Perform the following steps to create another form named NutritionForm in the project:

- Click Project on the menu bar, then select Add Windows Form...

- The Add New Item window will appear. Enter NutritionForm.cs as the name.

- Click the Add button.
