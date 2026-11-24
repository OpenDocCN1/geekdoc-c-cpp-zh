being clicked. FrameworkElement defines a Tag property of type object specifically for this purpose.
You can set Tag to an identifying string or object in the XAML file and check it in the event handler.

# Dependency Properties

Perhaps you're writing an application where you want all the Button controls to display text with a
gradient brush. Of course, you can simply define the Foreground property of each Button to be a
LinearGradientBrush, but the markup might start becoming a bit overwhelming. You could then try a
Style with the Foreground property set to a LinearGradientBrush, but then each Button shares the same
LinearGradientBrush with the same gradient colors, and perhaps you want more flexibility than that.

What you really want is a Button with two properties named Color1 and Color2 that you can set to
the gradient colors. That sounds like a custom control. It's a class that derives from Button that creates
a LinearGradientBrush in its constructor and defines Color1 and Color2 properties to control this
gradient.

Can these Color1 and Color2 properties be just plain old .NET properties with set and get accessors?
Yes, they can. However, defining the properties like that will limit them in some crucial ways. Such
properties cannot be the targets of styles, bindings, or animations. Only dependency properties can do
all that.

Dependency properties have a bit more overhead than regular properties, but learning how to
define dependency properties in your own classes is an important skill. In a new project, begin by
adding a new item to the project and select Class from the list. Give it a name of GradientButton, and in
the file, make the class public and derived from Button:

```
public class GradientButton : Button
{
}
```

Now let's fill up that class. You will need to add some using directives along the way.

The two new properties are named Color1 and Color2 of type Color. These two properties require
two dependency properties of type DependencyProperty named Color1Property and Color2Property.
They must be public and static but settable only from within the class:

```
public static DependencyProperty Color1Property { private set; get; }
public static DependencyProperty Color2Property { private set; get; }
```

These DependencyProperty objects must be created in the static constructor. The
DependencyProperty class defines a static method named Register for the job of creating
DependencyProperty objects:

```
static GradientButton()
{
    Color1Property =
```