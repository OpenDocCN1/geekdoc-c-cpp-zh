Calls in the other direction are not allowed except for events. The Model can define an event that the View Model handles for events, and the View Model can define an event that the View handles. Events allow the View Model (for example) to signal to the View that updated data is available. The View can then call into the View Model to obtain that updated data.

Most often, the View and View Model interact through data bindings and commands. Consequently, many of the method calls and event handling actually occurs under the covers. These data bindings and commands serve to allow three types of interactions:

+   - The View can transfer user input to the View Model.
+   - The View Model can notify the View when updated data is available.
+   - The View can obtain and display updated data from the View Model.

One of the goals inherent in MVVM is to minimize the code-behind file—at least on the page or window level. MVVM mavens are happiest when all the connections between the View and View Model are accomplished through bindings in the XAML file.

# Data Binding Notifications

In Chapter 5, “Control Interaction,” you saw data bindings that looked like this:

```
<TextBlock Text="{Binding ElementName=slider, Path=Value}" />
```

This is a binding between two FrameworkElement derivatives. The target of this data binding is the Text property of the TextBlock. The binding source is the Value property of a Slider identified by the name slider. Both the target and source properties are backed by dependency properties. This is a requirement for the binding target but not (as you’ll see) for the source.

Whenever the Value property of the Slider changes, the text displayed by the TextBlock changes accordingly. How does this work? When the binding source is a dependency property, the actual mechanism is internal to the Windows Runtime. Undoubtedly an event is involved. The Binding object installs a handler for an event that provides a notification when the Value property of the Slider changes, and the Binding object sets that changed value to the Text property of the TextBlock. This shouldn’t be very mysterious, considering that Slider has a public ValueChanged event that is also fired when the Value property changes.

When implementing a View Model, the data bindings are a little different: the binding targets are still elements in the XAML file, but the binding sources are properties in the View Model class. This is the basic way that the View Model and the View (the XAML file) transfer data back and forth.

A binding source is not required to be backed by a dependency property. But in order for the binding to work properly, the binding source must implement some other kind of notification