FontSize, FontStretch, FontStyle, FontWeight, and Foreground) and Border (Background, BorderBrush, BorderThickness, and Padding). Not every Control derivative has text or a border, but if you need those properties when creating a new control or creating a new template for an existing control, they are conveniently provided. Control also provides two new properties named HorizontalContentAlignment and VerticalContentAlignment for purposes of defining control visuals.

A Control derivative often defines a few of its own properties and its own events. Commonly, a Control derivative will process user-input events from the pointer, mouse, stylus, and keyboard and will convert that input into a higher-level event. For example, the ButtonBase class (from which all the buttons derive) defines a Click event. The Slider defines a ValueChanged event indicating when its Value property changes. The TextBox defines a TextChanged event indicating when its Text property changes.

It turns out that in real life, Control derivatives really do interact more with users, so the title of this chapter is accurate. For the convenience of working with user input, Control provides protected virtual methods corresponding to all the user-input events defined by UIElement. For example, UIElement defines the Tapped event, but Control defines the protected virtual method OnTapped. Control also defines an IsEnabled property so that controls can avoid user input if it is not currently applicable, and it defines an IsEnabledChanged event that is fired when the property changes. This is the only public event actually defined by Control.

The idea of a control having “input focus” is still applicable in Windows 8. When a control has the input focus, the user expects that particular control to get most keyboard events. (Of course, some keyboard events, such as the Windows key, transcend input focus.) For this purpose, Control defines a Focus method, as well as OnGotFocus and OnLostFocus virtual methods.

In connection with keyboard focus is the idea of being able to navigate among controls by using the keyboard Tab key. Control provides for this by defining IsTabStop, TabIndex, and TabNavigation properties.

Many Control derivatives are in the Windows.UI.Xaml.Controls namespace, but a few are in the Windows.UI.Xaml.Controls.Primitives namespace. The latter namespace is generally reserved for those controls that usually appear only as parts of other controls, but that’s a suggestion rather than a restriction.

Most Control derivatives derive directly from Control, but four important classes derive from Control to define their own subcategories of controls. Here they are:

+   - Object
+     - DependencyObject
+       - UIElement
+         - FrameworkElement
+           - Control
+             - ContentControl
+             - ItemsControl