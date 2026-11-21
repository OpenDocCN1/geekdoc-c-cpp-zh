
At first glance, you might think this refers to the Button that is clicked. However, if you examine the redButton_Click() code in the Form1.cs file in the IDE, you will discover that the method is part of the Form1 class. Therefore, this.BackColor refers to the Form's BackColor property.

## To associate methods with the application's events:

- 1. If it is not still open, open the ManyButtons project in the Visual Studio IDE.

- 2. Double-click the Red button on the Form to view the code for the shell of a redButton_Click() method. Between the method's curly braces, insert a statement that will change the Form's background color to red as follows:

```
this.BackColor = Color.Red;
```

- 3. Select the Form1.cs [Design] tab and then double-click the White button. Add the following code to the whiteButton_Click() method that is generated:

```
this.BackColor = Color.White;
```

- 4. On the Form, double-click the Blue button. In its Click() method, add the following statement:

```
this.BackColor = Color.Blue;
```

- 5. On the form, click the My favorite color button. In its Properties list, click the Events button (the lightning bolt). Select the Click event. From the list box next to the Click event, select one of the three events to correspond to your favorite color of the three.

- 6. Click the Save All button and then execute the program. As you click Buttons, the Form's background color changes appropriately.

- 7. Dismiss the form and exit Visual Studio.

When you double-click a component on a Form in Design View, you move to the default method code. Clicking the component, however, causes the correct set of properties to appear in the Properties list.

## Chapter Summary

- Programs use events to notify clients when something happens to an object. GUI programs are event driven—an event such as a button click “drives” the program to perform a task. Programmers also say a button click raises an event, fires an event, or triggers an event. A method that performs a task in response to an event is an event handler. The Click event is the event generated when a button is clicked.

- A delegate is an object that contains a reference to a method. C# delegates provide a way for a program to take alternative courses that are not predetermined; a delegate provides a way to pass a reference to a method as an argument to another method. You can assign one delegate to another using the = operator. You also can use the + and += operators to combine delegates into a composed delegate that calls the delegates from which it is built.

- To declare your own event, you use a delegate. A client identifies methods to execute by associating the delegate with the method that should execute when the event occurs. The .NET Framework provides guidelines that the delegate type for an event should take exactly two parameters: a parameter indicating the source of the event, and an EventArgs parameter that encapsulates any additional information about the event. For events that do not use additional information, the .NET Framework has already defined an appropriate type named EventHandler.

- When you use existing Control components like Buttons and ListBoxes, they contain fields and public properties like Text as well as events with names like Click. A Form can contain any number of Controls that might have events associated with them. Additionally, a single control might be able to raise any number of events.

- Every mouse or keyboard event-handling method must have two parameters: an object representing the sender and an object that holds event information. Mouse events include all the actions a user takes with a mouse, including clicking, pointing, and dragging. Mouse events can be handled for any Control through an object of the class MouseEventArgs. The delegate used to create mouse event handlers is MouseEventHandler. Depending on the mouse event, the type of the second parameter is EventArgs or MouseEventArgs. Keyboard events, also known as key events, occur when a user presses and releases keyboard keys. Depending on the key event, the type of the second parameter is KeyEventArgs or KeyPressEventArgs.

- When users encounter multiple GUI Controls on a Form, usually one Control has focus. That is, if the user presses Enter, the Control will raise an event. When a Form contains multiple Controls, you can create a separate event for each Control. However, you can also associate the same event with multiple Controls.

- When you encounter a new control in the IDE, you probably can use it without understanding all the code generated in the background. However, when you do understand the background, your knowledge of C# is more complete.

## Key Terms

An event is a reaction to an occurrence in a program.

“At runtime” describes actions that occur during a program’s execution.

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

## Review Questions

- 1. In C#, events are _______.
  - a. triggered by actions
  - b. handled by catch blocks
  - c. Boolean objects
  - d. only used in GUI programs

- 2. A delegate is an object that contains a reference to a(n) ______.
  - a. object
  - b. class
  - c. method
  - d. Control

- 3. C# delegates provide a way for a program to ______.
  - a. take alternative courses that are not determined until runtime
  - b. include multiple methods
  - c. include methods from other classes
  - d. include multiple Controls that use the same method

- 4. Which of the following correctly declares a delegate type?
  - a. void aDelegate(int num);
  - b. delegate void aDelegate(num);
  - c. delegate void aDelegate(int num);
  - d. delegate aDelegate(int num);

- 5. If you have declared a delegate instance, you can assign it a reference to a method as long as the method has the same ______ as the delegate.
  - a. return type
  - b. identifier
  - c. parameter list
  - d. two of the above

- 6. You can combine two delegates to create a(n) ______ delegate.
  - a. assembled
  - b. classified
  - c. artificial
  - d. composed

- 7. To combine two delegates using the + operator, the delegate objects must _______.
  - a. have the same parameter list
  - b. have the same return type
  - c. both of these
  - d. neither of these

- 8. In C#, a(n) _______ is triggered when specific changes to an object occur.
  - a. delegate
  - b. event
  - c. notification
  - d. instantiation

- 9. An event handler delegate requires _______ argument(s).
  - a. zero
  - b. one
  - c. two
  - d. at least one

- 10. In an event-handler method, the sender is the _______.
  - a. delegate associated with the event
  - b. method called by the event
  - c. object where the event was initiated
  - d. class containing the method that the event invokes

- 11. The EventArgs class contains a static field named _______.
  - a. Empty
  - b. Text
  - c. Location
  - d. Source
