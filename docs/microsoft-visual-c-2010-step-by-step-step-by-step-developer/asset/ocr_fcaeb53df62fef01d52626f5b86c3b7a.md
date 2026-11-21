# Understanding WPF User Interface Events

As mentioned earlier, the .NET Framework classes and controls used for building graphical user interfaces (GUIs) employ events extensively. You'll see and use GUI events on many occasions in the second half of this book. For example, the WPF Button class derives from the ButtonBase class, inheriting a public event called Click of type RoutedEventHandler. The RoutedEventHandler delegate expects two parameters: a reference to the object that caused the event to be raised and a RoutedEventArgs object that contains additional information about the event:

```
public delegate void RoutedEventHandler(Object sender, RoutedEventArgs e);
```

The Button class looks like this:

```
public class ButtonBase: ...
{
    public event RoutedEventHandler Click;
    ...
}

public class Button: ButtonBase
{
    ...
}
```

The Button class automatically raises the Click event when you click the button on-screen. (How this actually happens is beyond the scope of this book.) This arrangement makes it easy to create a delegate for a chosen method and attach that delegate to the required event. The following example shows the code for a WPF form that contains a button called okay and the code to connect the Click event of the okay button to the okayClick method:

```
public partial class Example : System.Windows.Window, System.Windows.Markup.IComponentConnector
{
    internal System.Windows.Controls.Button okay;

    void System.Windows.Markup.IComponentConnector.Connect(...)
    {
        ...
        this.okay.Click += new System.Windows.RoutedEventHandler(this.okayClick);
        ...
    }
    ...
}
```

This code is usually hidden from you. When you use the Design View window in Visual Studio 2010 and set the Click property of the okay button to okayClick in the Extensible Application Markup Language (XAML) description of the form, Visual Studio 2010 generates this code for you. All you have to do is write your application logic in the event handling