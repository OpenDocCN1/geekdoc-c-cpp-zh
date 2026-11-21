```
CheckBox method = null;
foreach (string methodName in ringingMethods)
{
    method = new CheckBox();
    method.Margin = new Thickness(0, 0, 0, 10);
    method.Content = methodName;
    methods.Items.Add(method);
}
}
```

> **Note** Most WPF controls have a Content property that you can use to set and read the value displayed by that control. This property is actually an object, so you can set it to almost any type, as long as it makes sense to display it!

7. The isCaptain check box should default to false. To do this, you need to set the IsChecked property. Add the following statement shown in bold type to the Reset method:

```
public void Reset()
{
    ...
    isCaptain.IsChecked = false;
}
```

8. The form contains four radio buttons that indicate the number of years of bell-ringing experience the member has. A radio button is similar to a CheckBox in that it can contain a true or false value. However, the power of radio buttons increases when you put them together in a GroupBox. In this case, the radio buttons form a mutually exclusive collection—at most, only one radio button in a group can be selected (set to true), and all the others will automatically be cleared (set to false). By default, none of the buttons will be selected. You should rectify this by setting the IsChecked property of the novice radio button. Add the following statement shown in bold type to the Reset method:

```
public void Reset()
{
    ...
    novice.IsChecked = true;
}
```

9. You should ensure that the memberSince DatePicker control defaults to the current date. You can do this by setting the Text property of the control. You can obtain the current date from the static Today method of the DateTime class. Add the following code shown in bold type to the Reset method to initialize the DatePicker control:

```
public void Reset()
{
    ...
    memberSince.Text = DateTime.Today.ToString();
}
```