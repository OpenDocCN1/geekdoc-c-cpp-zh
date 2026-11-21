
element and see those changes immediately take effect within the running application.

Let's see how this works using our button template example. Using Listing 21.2, run the WPF application, and then launch the Live Visual Tree window. With the window open, expand all the nodes within the tree and locate the node that corresponds to the button itself (button1). Right click that node, select Show Properties, and then examine the details within the Live Property Explorer window (see Figure 21.19).

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1052_0.png)

FIGURE 21.19 The Live Property Explorer window.

Because you see those properties displayed within the Local section of the Explorer window, it's easy to determine that the Height and Width properties of the button are being set within the Local scope. You can also quickly see those attributes of the button that are being overridden by the template that we attached to the button. For example, the default style for a button would use the system default template. We have replaced that with our own template, so that property within the Live Property Explorer has a line through it, showing that we have overridden with another value.

As mentioned, you can change any of these elements right within the window. For example, select the BaseRectangle element within the Live Visual Tree. In the Live Property Explorer, locate the RadiusX and RadiusY properties. (You can search for the properties using the Search Properties text box at the top of the window.) If you recall from Listing 21.2, we tweaked these properties in our template to create the oval structure for our button. In the Property Explorer, change both of these values to 0, and you should see the button instantly change to a rectangle with no rounded corners (see Figure

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1053_0.png)

FIGURE 21.20 Changing visual elements at runtime using the Live Property Explorer.

## Data Binding

Data binding, in its purest sense, is the capability of a control to be wired to a data source such that the control (a) displays certain items from that data source and (b) is kept in sync with the data source. After the connection is made, the runtime handles all the work necessary to make this happen. It doesn’t really matter where or how the data is stored. It could be a file system, a custom collection of objects, a database object, and so on.

Let’s look briefly at how we can establish a data binding connection using WPF. The key class here is `System.Windows.Data.Binding`. This is the mediator in charge of linking a control with a data source. To successfully declare a binding, we need to know three things:

- What UI control property do we want to bind?
- What data source do we want to bind to?
- And, within the data source, what specific element or property or such holds the data we are interested in?

We can bind to either single objects (such as binding a string property on an object to a text box) or to collections of objects (such as binding a `List<>` collection to a list box). Either way, the mechanics remain the same.

[Click here to view code image]

```
Binding binding = new Binding();
binding.Source = _stringList;

listBox1.SetBinding(ListBox.ItemsSourceProperty,
                    binding);
```

The preceding code snippet creates a `Binding` object, sets the source of the Binding object to our `List<string>` collection, and then calls `SetBinding` on our control (a list box), passing in the exact property on the control we want to bind to our data source and the `Binding` object instance.

We can also assign data sources into a special object called the data context. Every `FrameworkElement` object, and those that derive from that class, implements its own `DataContext` instance. You can think of this as a global area where controls can go to get their data when participating in a data binding arrangement.

This ends up simplifying our data binding code quite a bit. We can set the context in our Window constructor like this:

[Click here to view code image]

```
this.DataContext = _stringList;
```

Now, we just point our ListBox to this data context using a tag within the ListBox's XAML element.

[Click here to view code image]

```
<ListBox Name="listBox1" ItemsSource="{Binding}" />
```

The Binding object in this case automatically hunts for objects stashed within a data context somewhere within the object tree. When it finds one, it automatically binds the objects.

This works great for our simple List<string> example, but what if we are trying to bind a collection of custom objects to the list box? If we have a simple Employee class with a Name property and a PhoneNbr property, how could we bind to a collection of those objects and show the employee name? Our process would actually remain the same. If we create an Employee class and then create a List<Employee> collection, all this code still works. But there is a problem. Figure 21.21 highlights an issue we have to solve.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1054_0.png)

FIGURE 21.21 Binding a ListBox to a collection of custom objects.

We haven't yet told the binding engine how exactly we want our data to be represented within the list box. By default, the binding process simply calls ToString on every object.

One quick remedy is to simply override the ToString method.

[Click here to view code image]

```
public override string ToString()
{
    return _name;
}
```

This corrects the problem in this instance. But a more robust approach involves the use of a DataTemplate. We cover that approach a little later, in the section “Building a Simple Image Viewer Application.”

## Routed Events

The standard way that .NET classes and controls raise and handle events is essentially the way that you perform these tasks in WPF. But the WPF libraries bring an important improvement to standard events. We call these routed events.

Consider a simple scenario. You have a Button control that consists of a background image and some text (see Figure 21.22). If you recall from our discussion of a controls template and visual tree, this means we actually have a few discrete elements that make up the button: a TextBlock, an Image, and the basic frame and background of the button.

![](img/505bcd46a30c0c14db2ecd47c17ee6c5_1055_0.png)

FIGURE 21.22 A button made of multiple elements.

These are separate objects/elements unto themselves. So the event situation becomes a little complex. It isn't enough to react to a click on the button background; we also have to react to a click on the button's text or the button's image. This is where routed events come into play. Routed events are capable of calling event handlers up or down the entire visual tree. This means we are free to implement an event handler at the Button level and be confident that a click on the button's image or text will bubble up until it finds our event handler.

Routed events in WPF are broken down into three categories: bubbling events, tunneling events, and direct events:

- Bubbling events—These events travel up the visual tree starting at the initial receiving element.

- Tunneling events—These events start at the top of the control's visual tree and move down until they reach the receiving element.

- Direct event—These are the equivalent of “standard” .NET events: Only the event handler for the receiving element is called.

Events themselves, like nearly everything else in WPF, can be declared in XAML or in code. Here we have a Button control with a MouseEnter event defined.

[Click here to view code image]

```
<Button MouseEnter="button1_MouseEnter" Name="button1" >OK</Button>
```

The event handler itself, in C#, looks like any other .NET event handler.

[Click here to view code image]

```
private void button1_MouseEnter(object sender,
MouseEventArgs e)
{
    MessageBox.Show ("MouseEnter on button1") ;
}
```

We have only scratched the surface on many of the basic programming concepts within WPF, but you should now be armed with enough knowledge to be productive writing a simple WPF application. Let’s do just that, using the
