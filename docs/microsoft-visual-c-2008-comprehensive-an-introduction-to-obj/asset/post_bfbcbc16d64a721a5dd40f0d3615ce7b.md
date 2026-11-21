
![](img/eb7f478c8faf5839c481ed4df6f56c8b_591_0.png)

Figure 12-28 Typical execution of DemoBankEvent program

![](img/eb7f478c8faf5839c481ed4df6f56c8b_591_1.png)

Figure 12-29 Four Buttons on the Many Buttons Form

- 5. Click the **Save All** button and then run the program. When the **Form** appears, the Red button has focus. Press the **Tab** key, and notice that focus changes to the White button. When you press **Tab** again, focus changes to the Blue button. Press **Tab** several more times and observe that the focus rotates among the four buttons.

- 6. Dismiss the Form.

- 7. Change the `TabIndex` property of the Blue button to `0`, and change the `TabIndex` of the Red button to `2`. (The `TabIndex` of the White button remains `1` and the `TabIndex` of the My Favorite Color button remains `3`.) Save the program again and then run it. This time, the Blue button begins with focus. When you press `Tab`, the order in which the buttons receive focus is Blue, then White, then Red, then My Favorite Color. (Clicking the buttons or pressing Enter raises no event because you have not assigned events to the buttons.)

- 8. Dismiss the Form. Select the White button and change its `TabStop` property to `False`. Save the program and then execute it. This time, the Blue button has focus when the Form appears. When you press `Tab`, focus alternates among the Blue, Red, and My Favorite Color buttons, bypassing the White button, which is no longer part of the tabbing sequence.

- 9. Change the White button's `TabStop` value back to `True`. Change the `TabIndex` property for the Red button back to `0` and the `TabIndex` property for the Blue button back to `2`. Click the `Save All` button.

## ASSOCIATING ONE METHOD WITH MULTIPLE EVENTS

In the next steps, you will add three methods to the Many Buttons Form and cause one of the methods to execute each time the user clicks one of the four buttons.

### To associate methods with the application's events:

- 1. If it is not still open, open the **Many Buttons** project in the Visual Studio IDE. Drag a Label onto the Form and place it at the approximate location of the Label in Figure 12-30. Change the Label's `Text` property to **Click a button** and change its `Font` to **12**.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_592_0.png)

Figure 12-30 Many Buttons Form with Label.

- 2. Double-click the **Red** button on the Form to view the code for the shell of a `button1_Click()` method. Between the method's curly braces, insert a statement that will change the Form's background color to red as follows:
`this.BackColor = Color.Red;`

At first glance, you might think this refers to the Button that is clicked. However, if you examine the redButton_Click() code in the Form.cs file in the IDE, you will discover that the method is part of the Form1 class. Therefore, this.BackColor refers to the Form's BackColor property.

- 3. Select the **Form.cs [Design]** tab and then double-click the **White** button. Add the following code to the `whiteButton_Click()` method that is generated:
`this.BackColor = Color.White;`

- 4. On the Form, double-click the **Blue** button. In its `Click()` method, add the following statement:
`this.BackColor = Color.Blue;`

- 5. On the form, click the **My Favorite Color** button. In its Properties list, click the **Events** button (the lightning bolt). Select the **Click** event. From the list box next to the **Click** event, select one of the three events to correspond to your favorite color of the three.

- 6. Click the **Save All** button and then execute the program. As you click **Buttons**, the Form's background color changes appropriately.

- 7. Dismiss the form and exit Visual Studio.

## CHAPTER SUMMARY

- You use an event to notify a client program when something happens to a class object the program is using. GUI programs are event driven—an event such as a button click “drives” the program to perform a task. Programmers also say a button click raises an event, fires an event, or triggers an event. A method that performs a task in response to an event is an event handler. The Click event is the event generated when a button is clicked.

- A delegate is an object that contains a reference to a method. C# delegates provide a way for a program to take alternative courses when running; a delegate provides a way to pass a reference to a method as an argument to another method.

- You can assign one delegate to another using the = operator. You also can use the + and += operators to combine delegates into a composed delegate that calls the delegates from which it is built.

- To declare your own event, you use a delegate. An event provides a way for a class's clients to dictate methods that should execute when an event occurs. The clients identify methods to execute by providing delegates. When an event occurs, any delegate that a client has given or passed to the event is invoked.

The .NET Framework provides guidelines you should follow if you are developing a class that others will use. These guidelines indicate that the delegate type for an event should take exactly two parameters: a parameter indicating the source of the event, and an EventArgs parameter that encapsulates any additional information about the event. For events that do not use additional information, the .NET Framework has already defined an appropriate type named EventHandler.

When you use existing control components like Buttons and ListBoxes, they contain fields and public properties like Text, as well as events with names like Click. A Form can contain any number of Controls that might have events associated with them. Additionally, a single control might be able to raise any number of events.

Mouse events include all the actions a user takes with a mouse, including clicking, pointing, and dragging. Mouse events can be handled for any Control through an object of the class MouseEventArgs. The delegate used to create mouse event handlers is MouseEventHandler. Every mouse event-handling method must have two parameters: an object representing the sender and an object representing the event. Depending on the event, the type of the second parameter is EventArgs or MouseEventArgs.

Keyboard events, also known as key events, occur when a user presses and releases keyboard keys. Every keyboard event-handling method must have two parameters: an object representing the sender and an object representing the event. Depending on the event, the type of the second parameter is KeyEventArgs or KeyPressEventArgs.

When users encounter multiple GUI Controls on a Form, usually one Control has focus. That is, if the user presses Enter, the Control will raise an event. When a Form contains multiple Controls, you can create a separate event for each Control. However, you can also associate the same event with multiple Controls.

When you encounter a new control in the IDE, you probably can use it without understanding all the code generated in the background. However, when you do understand the background, your knowledge of C# is more complete.

## KEY TERMS

Event-driven programs contain code that causes an event such as a button click to drive the program to perform a task.

A button click raises an event, fires an event, or triggers an event.

An event handler is a method that performs a task in response to an event.

An event receiver is another name for an event handler.

An event sender is the control that generates an event.

EventArgs is a C# class designed for holding event information.

The Click event is the event generated when a Control is clicked.

Event wiring is the act of connecting an event to its resulting actions.

A delegate is an object that contains a reference to a method.

A composed delegate calls the delegates from which it is built.

Invoking the event occurs when you call an event method.

EventHandler is an appropriate type for events that do not use any information besides the source of the event and the EventArgs parameter.

Key events are keyboard events that occur when a user presses and releases keyboard keys.

When a Control has focus and the user presses Enter, the Control will raise an event.

## REVIEW QUESTIONS

- 1. A delegate is an object that contains a reference to a(n) ______.
- a. object    c. method
- b. class    d. Control

- 2. C# delegates provide a way for a program to ______.
- a. take alternative courses when running
- b. include multiple methods
- c. include methods from other classes
- d. include multiple Controls that use the same method

- 3. Which of the following correctly declares a delegate type?
- a. void aDelegate(int num);
- b. delegate void aDelegate(num);
- c. delegate void aDelegate(int num);
- d. delegate aDelegate(int num);

- 4. If you have declared a delegate instance, you can assign it a reference to a method as long as the method has the same ______ as the delegate.
- a. return type    c. parameter list
- b. identifier    d. two of the above

- 5. You can combine two delegates to create a(n) ______ delegate.
- a. assembled    c. artificial
- b. classified    d. composed
