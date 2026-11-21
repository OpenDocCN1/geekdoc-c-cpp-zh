
## Chapter 23 Quick Reference

| To | Do this |
| :--- | :--- |
| Create a menu for a form | Add a DockPanel control, and place it at the top of the form. Add a Menu control to the DockPanel control. |
| Add menu items to a menu | Add MenuItem elements to the Menu control. Specify the text for a menu item by setting the Header property, and give each menu item a name by specifying the Name property. You can optionally specify properties so that you can display features such as icons and child menus. You can add an access key to a menu item by prefixing the appropriate letter with an underscore character. |
| Create a separator bar in a menu | Add a Separator element to the menu. |
| Enable or disable a menu item | Set the IsEnabled property to True or False in the Properties window at design time, or write code to set the IsEnabled property of the menu item to true or false at run time. |
| Perform an action when the user clicks a menu item | Select the menu item, and specify an event method for the Click event. Add your code to the event method. |
| Create a shortcut menu | Add a ContextMenu to the window resources. Add items to the shortcut menu just as you add items to an ordinary menu. |
| Associate a shortcut menu with a form or control | Set the ContextMenu property of the form or control to refer to the shortcut menu. |
| Create a shortcut menu dynamically | Create a ContextMenu object. Populate the Items collection of this object with MenuItem objects defining each of the menu items. Set the ContextMenu property of the form or control to refer to the shortcut menu. |
| Prompt the user for the name of a file to save | Use the SaveFileDialog class. Display the dialog box by using the ShowDialog method. When the dialog box closes, the FileName property of the SaveFileDialog instance contains the name of the file selected by the user. |
| Perform an operation on a background thread | Create a Thread object that references a method to run. Call the Start method of the Thread object to invoke the method. For example:<br>Thread workerThread = new Thread(() => doWork(...));<br>workerThread.Start(); |
| Enable a background thread to access controls managed by the user interface thread | Create an Action delegate that references a method that accesses the controls. Run the method by using the Invoke method of the Dispatcher object, and optionally specify a priority. For example:<br>Action action = new Action(() => {<br>    status.Items.Add("Member details added");<br>});<br>this.Dispatcher.Invoke(action,<br>    DispatcherPriority.ApplicationIdle); |

## Performing Validation

After completing this chapter, you will be able to:

- Verify the information entered by a user to ensure that it does not violate any application or business rules.
- Bind properties of one control on a form to properties of other controls.
- Use data binding validation rules to validate information entered by a user.
- Perform validation effectively but unobtrusively.

In the previous two chapters, you saw how to create a Microsoft Windows Presentation Foundation (WPF) application that uses a variety of controls for data entry. You created menus to make the application easier to use. You learned how to trap events raised by menus, forms, and controls so that your application can actually do something besides just look pretty. You also used threads to make the application responsive.

Although careful design of a form and the appropriate use of controls can help to ensure that the information entered by a user makes sense, you often need to perform additional checks. In this chapter, you will learn how to validate the data entered by a user running an application to ensure that it matches any business rules specified by the application’s requirements.

### Validating Data

The concept of input validation is simple enough, but it is not always easy to implement, especially if validation involves cross-checking data the user has entered into two or more controls. The underlying business rule might be relatively straightforward, but all too often, the validation is performed at an inappropriate time, making the form difficult (and infuriating) to use.

### Strategies for Validating User Input

You can employ many strategies to validate the information entered by the users of your applications. A common technique that many Microsoft Windows developers familiar with previous versions of the Microsoft .NET Framework use is to handle the LostFocus event of controls. The LostFocus event is raised when the user moves away from a control. You can add code to this event to examine the data in the control that the user is vacating and ensure that it matches the requirements of the application before allowing the cursor to move away. The problem with this strategy is that often you need to cross-check data entered into one control against the values in others, and the validation logic can become quite convoluted; you frequently end up repeating similar logic in the LostFocus event handler for several controls. Additionally, you have no power over the sequence in which the user moves from control to control. Users can move through the controls on a form in any order, so you cannot always assume that every control contains a valid value if you are cross-checking a particular control against others on the form.

Another fundamental issue with this strategy is that it can tie the validation logic of the presentation elements of an application too closely to the business logic. If the business requirements change, you might need to modify the validation logic, and maintenance can become a complex task.

With WPF, you can define validation rules as part of the business model used by your applications. You can then reference these rules from the Extensible Application Markup Language (XAML) description of the user interface. To do this, you define the classes required by the business model and then bind properties of the user interface controls to properties exposed by these classes. At run time, WPF can create instances of these classes. When you modify the data in a control, the data can be automatically copied back to the specified property in the appropriate business model class instance and validated. You will learn more about data binding in Part V, “Managing Data.” For the purposes of this chapter, I will concentrate on the validation rules you can associate with data binding.

### An Example—Order Tickets for Events

Consider a simple scenario. You have been asked to build an application that enables customers to order tickets for events. Part of the application needs to enable a customer to enter her details, specify an event, and select the number of tickets required. A customer has a privilege level (Standard, Premium, Executive, or Premium Executive), and the higher this level the more tickets a customer can order. (Standard customers can order at most two tickets for an event, Premium customers can order four tickets, Executive customers can order eight tickets, and Premium Executive customers can order 10 tickets.) You decide to create a prototype form like the one shown in the following graphic.

![](img/463ad6792591f4a313df4fe3bda5f9d3_540_0.png)

You need to ensure that the user's input is valid and consistent. Specifically, the customer must do the following:

- Select an event. The prototype application uses a hard-coded set of events. In a production application, you store the set of events in a database and use data binding to retrieve and display these events. You will see how to do this in Chapter 26, “Displaying and Editing Data by Using the Entity Framework and Data Binding.”
- Input a customer reference number. The prototype application does not verify this reference number.
- Specify a privilege level. Again, the prototype application does not verify that the customer actually has this privilege level.
- Pick a number of tickets greater than 0 and less than or equal to the value that the customer's privilege level allows.

When the user has completed entering data, the user clicks the Purchase item in the File menu. The real application takes the user to a screen that enables the user to enter her payment details. In this prototype application, all that happens is that the application displays a message box confirming the user's input.

### Performing Validation by Using Data Binding

In the following exercises, you will examine the Ticket Ordering application and add validation rules by using data binding. As a cautionary step, one of the exercises will show you how easy it is to get the validation timing wrong and render an application almost unusable!

### Examine the Ticket Orders form

- 1. Start Microsoft Visual Studio 2010 if it is not already running.
- 2. Open the OrderTickets project, located in the \Microsoft Press\Visual CSharp Step By Step\Chapter 24\OrderTickets folder in your Documents folder.
- 3. On the Debug menu, click Start Without Debugging to build and run the application.
- 4. When the form appears, do not enter any data, but on the File menu click Purchase immediately.
   The application displays a message box with the text "Purchasing 0 tickets for customer: for event!". The application currently enables the user to purchase tickets without specifying who they are for, the event, or even the number of tickets required.
- 5. Click OK and return to the Ticket Orders form.
- 6. In the Event combo box, click Little Mudford Festival.
