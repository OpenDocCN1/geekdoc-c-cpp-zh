method, okayClick, in the part of the code that you do have access to, in the Example.xaml.cs file in this case:

```
public partial class Example : System.Windows.Window
{
    ...
    private void okayClick(object sender, RoutedEventArgs args)
    {
        // your code to handle the Click event
    }
}
```

The events that the various GUI controls generate always follow the same pattern. The events are of a delegate type whose signature has a void return type and two arguments. The first argument is always the sender (the source) of the event, and the second argument is always an EventArgs argument (or a class derived from EventArgs).

With the sender argument, you can reuse a single method for multiple events. The delegated method can examine the sender argument and respond accordingly. For example, you can use the same method to subscribe to the Click event for two buttons. (You add the same method to two different events.) When the event is raised, the code in the method can examine the sender argument to ascertain which button was clicked.

You learn more about how to handle events for WPF controls in Chapter 22, “Introducing Windows Presentation Foundation.”

# Using Events

In the previous exercise, you completed a World Clock application that displays the local time as well as the time in London, New York, and Tokyo. You used delegates to start and stop the clocks. You might recall that each of the clocks had a constructor that expected the name of the field on the form in which to display the time. However, a clock should really concentrate on being a clock and should not necessarily be concerned with how to display the time—this functionality is best left to the logic in the WPF form itself. In this exercise, you will modify the local clock to raise an event every second. You will subscribe to this event in the WPF form and invoke an event handler that displays the new local time.

# Modify the World Clock application to use events

+   1. Return to the Visual Studio 2010 window displaying the Clock project.
+   2. Display the LocalClock.cs file in the Code and Text Editor window.