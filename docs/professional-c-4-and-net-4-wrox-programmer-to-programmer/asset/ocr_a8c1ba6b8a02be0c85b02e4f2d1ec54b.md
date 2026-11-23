```
set { SetValue(ValueProperty, value); }
}
```

```
public static readonly DependencyProperty ValueProperty = DependencyProperty.Register("Value", typeof(int), typeof(MyDependencyObject), new PropertyMetadata(0, null, CoerceValue));
```

```
public int Minimum
{
    get { return (int)GetValue(MinimumProperty); }
    set { SetValue(MinimumProperty, value); }
}
```

```
public static readonly DependencyProperty MinimumProperty = DependencyProperty.Register("Minimum", typeof(int), typeof(MyDependencyObject), new PropertyMetadata(0));
```

```
public int Maximum
{
    get { return (int)GetValue(MaximumProperty); }
    set { SetValue(MaximumProperty, value); }
}
```

```
public static readonly DependencyProperty MaximumProperty = DependencyProperty.Register("Maximum", typeof(int), typeof(MyDependencyObject), new PropertyMetadata(100));
```

```
private static object CoerceValue(DependencyObject element, object value)
{
    int newValue = (int)value;
    MyDependencyObject myDependencyObject = (MyDependencyObject)element;
    newValue = Math.Max(control.Minimum, Math.Min(control.Maximum, newValue));
    return newValue;
}
}
```

code snippet DependencyObjectDemo/MyDependencyObject.cs

# Value Changed Callbacks and Events

To get some information on value changes, dependency properties also support value change callbacks. You can add a DependencyPropertyChanged event handler to the DependencyProperty.Register() method that is invoked when the property value changes. In the sample code, the handler method OnValueChanged() is assigned to the PropertyChangedCallback to the PropertyMetadata object. In the OnValueChanged method, you can access the old and new values of the property with the DependencyPropertyChangedEventArgs e argument.

```
using System;
using System.Windows;
namespace Wrox.ProCSharp.XAML
{
    class MyDependencyObject : DependencyObject
    {
        public int Value
        {
            get { return (int)GetValue(ValueProperty); }
            set { SetValue(ValueProperty, value); }
        }
    }
}
```