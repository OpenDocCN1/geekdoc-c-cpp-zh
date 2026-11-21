```
{
    switch(connectionId)
    {
        case 1:
        {
            this.okay = (global::Windows.UI.Xaml.Controls.Button)(target);
            ...
            ((global::Windows.UI.Xaml.Controls.Button)this.okay).Click += this.okayClick;
            ...
        }
        break;
        default:
        break;
    }
    this._contentLoaded = true;
}
```

This code is usually hidden from you. When you use the Design View window in Visual Studio 2022 and set the Click property of the okay button to okayClick in the Extensible Application Markup Language (XAML) description of the form, Visual Studio 2022 generates this code for you. All you have to do is write your application logic in the event-handling method, okayClick, in the part of the code you have access to, which is the MainPage.xaml.cs file in this case:

```
public sealed partial class MainPage : Page
{
    ...
    private void okayClick(object sender, RoutedEventArgs e)
    {
        // your code to handle the Click event
    }
}
```

The events that the various GUI controls generate always follow the same pattern. The events are of a delegate type whose signature has a void return type and two arguments. The first argument is always the sender (the source) of the event, and the second argument is always an EventArgs argument (or a class derived from EventArgs).

With the sender argument, you can reuse a single method for multiple events. The delegated method can examine the sender argument and respond accordingly. For example, you can use the same method to subscribe to the Click event for two buttons. (You add the same method to two different events.) When the event is raised, the code in the method can examine the sender argument to ascertain which button was selected.

# Using events

In the previous exercise, you amended the Wide World Importers application to decouple the auditing and shipping logic from the checkout process. The CheckoutController class that you built invokes the Auditing and Shipping components by using a delegate and has no knowledge about these components or the methods it’s running; this is the responsibility of the application that creates the