
```csharp
CheckBox method = null;
foreach (string methodName in ringingMethods)
{
    method = new CheckBox();
    method.Margin = new Thickness(0, 0, 0, 10);
    method.Content = methodName;
    methods.Items.Add(method);
}
}
```

> **Note** Most WPF controls have a Content property that you can use to set and read the value displayed by that control. This property is actually an object, so you can set it to almost any type, as long as it makes sense to display it!

- The isCaptain check box should default to false. To do this, you need to set the IsChecked property. Add the following statement shown in bold type to the Reset method:

```csharp
public void Reset()
{
    ...
    isCaptain.IsChecked = false;
}
```

- The form contains four radio buttons that indicate the number of years of bell-ringing experience the member has. A radio button is similar to a CheckBox in that it can contain a true or false value. However, the power of radio buttons increases when you put them together in a GroupBox. In this case, the radio buttons form a mutually exclusive collection—at most, only one radio button in a group can be selected (set to true), and all the others will automatically be cleared (set to false). By default, none of the buttons will be selected. You should rectify this by setting the IsChecked property of the novice radio button. Add the following statement shown in bold type to the Reset method:

```csharp
public void Reset()
{
    ...
    novice.IsChecked = true;
}
```

- You should ensure that the memberSince DatePicker control defaults to the current date. You can do this by setting the Text property of the control. You can obtain the current date from the static Today method of the DateTime class. Add the following code shown in bold type to the Reset method to initialize the DatePicker control:

```csharp
public void Reset()
{
    ...
    memberSince.Text = DateTime.Today.ToString();
}
```

- Finally, you need to arrange for the Reset method to be called when the form is first displayed. A good place to do this is in the MainWindow constructor. Insert a call to the Reset method after the statement that calls the InitializeComponent method, as shown in bold type here:

```csharp
public MainWindow()
{
    InitializeComponent();
    this.Reset();
}
```

- On the Debug menu, click Start Without Debugging to verify that the project builds and runs.

- When the form opens, click the Tower combo box. You will see the list of bell towers, and you can select one of them.

- Click the icon on the right side of the Member Since date/time picker. You will be presented with a calendar of dates. The default value will be the current date. You can click a date and use the arrows to select a month. You can also click the month name to display the months as a list, and you can also click the year to display a list of years.

- Click each of the radio buttons in the Experience group box. Notice that you cannot select more than one radio button at a time.

- In the Methods list box, click some of the methods to select the corresponding check box. If you click a method a second time, it clears the corresponding check box, just as you would expect.

- Click the Add and Clear buttons. Currently, these buttons don't do anything. You will add this functionality in the final set of exercises in this chapter.

- Close the form, and return to Visual Studio 2010.

## Handling Events in a WPF Form

If you are familiar with Microsoft Visual Basic, Microsoft Foundation Classes (MFC), or any of the other tools available for building GUI applications for Windows, you are aware that Windows uses an event-driven model to determine when to execute code. In Chapter 17, “Interrupting Program Flow and Handling Events,” you saw how to publish your own events and subscribe to them. WPF forms and controls have their own predefined events that you can subscribe to, and these events should be sufficient to handle the requirements of most user interfaces.

## Processing Events in Windows Forms

The developer's task is to capture the events that are relevant to the application and write the code that responds to these events. A familiar example is the Button control, which raises a "Somebody clicked me" event when a user clicks it with the mouse or presses Enter when the button has the focus. If you want the button to do something, you write code that responds to this event. This is what you will do in the next exercise.

### Handle the Click events for the Clear and Add buttons

- Display the MainWindow.xaml file in the Design View window. Double-click the Clear button on the form.

> **Note** When you modify the code behind a WPF form and build the application, the next time you display the form in the Design View window it might display the following message at the top of the window: "An assembly or related document has been updated which requires the designer to be reloaded. Click here to reload." If this happens, click the message and allow the form to be reloaded.

The Code and Text Editor window appears and creates a method called clear_Click. This is an event method that will be invoked when the user clicks the Clear button. Notice that the event method takes two parameters: the sender parameter (an object) and an additional arguments parameter (a RoutedEventArgs object). The WPF runtime will populate these parameters with information about the source of the event and with any additional information that might be useful when handling the event. You will not use these parameters in this exercise.

WPF controls can raise a variety of events. When you double-click a control or a form in the Design View window, Visual Studio generates the stub of an event method for the default event for the control; for a button, the default event is the Click event. (If you double-click a text box control, Visual Studio generates the stub of an event method for handling the TextChanged event.)

- When the user clicks the Clear button, you want the form to be reset to its default values. In the body of the clear_Click method, call the Reset method, as shown here in bold type:

```csharp
private void clear_Click(object sender, RoutedEventArgs e)
{
    this.Reset();
}
```

Users will click the Add button when they have filled in all the data for a member and want to store the information. The Click event for the Add button should validate the information entered to ensure that it makes sense (for example, should you allow a tower captain to have less than one year of experience? and, if it is okay, arrange for the data to be sent to a database or other persistent store. You will learn more about validation and storing data in later chapters. For now, the code for the Click event of the Add button will simply display a message box echoing the data input.

- Return to the Design View window displaying the MainWindow.xaml form. In the XAML pane, locate the element that defines the Add button, and begin entering the following code shown in bold type:

```xaml
<Button Content="Add" ... Click= />
```

Notice that as you type the = character, a shortcut menu appears, displaying two items: <New Event Handler> and clear_Click. If two buttons perform a common action, you can share the same event handler method between them, such as clear_Click. If you want to generate an entirely new event handling method, you can select the <New Event Handler> command instead.

- On the shortcut menu, double-click the <New Event Handler> command.

The text add_Click appears in the XAML code for the button.

> **Note** You are not restricted to handling the Click event for a button. When you edit the XAML code for a control, the IntelliSense list displays the properties and events for the control. To handle an event other than the Click event, simply type the name of the event, and then select or type the name of the method that you want to handle this event. For a complete list of events supported by each control, see the Visual Studio 2010 documentation.

- Switch to the Code and Text Editor window displaying the MainWindow.xaml.cs file. Notice that the add_Click method has been added to the MainWindow class.

> **Tip** You don't have to use the default names generated by Visual Studio 2010 for the event handler methods. Rather than clicking the <New Event Handler> command on the shortcut menu, you can just type the name of a method. However, you must then manually add the method to the window class. This method must have the correct signature; it should return a void and take two arguments—an object parameter and a RoutedEventArgs parameter.

> **Important** If you later decide to remove an event method such as add_Click from the MainWindow.xaml.cs file, you must also edit the XAML definition of the corresponding control and remove the Click="add_Click" reference to the event; otherwise, your application will not compile.
