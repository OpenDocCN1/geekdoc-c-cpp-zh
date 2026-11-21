Note You can also specify hard-coded values at design time in the XAML description of a combo box, like this:

```
<ComboBox Text="OwnerNames">
    <ComboBox.Items>
        <ComboBoxItem>
            Great Shevington
        </ComboBoxItem>
        <ComboBoxItem>
            Little Mudford
        </ComboBoxItem>
        <ComboBoxItem>
            Upper Gumtree
        </ComboBoxItem>
        <ComboBoxItem>
            Downley Hatch
        </ComboBoxItem>
    </ComboBox.Items>
</ComboBox>
```

+   5. You must populate the methods list box with a list of bell-ringing methods. As with a combo box, a list box has a property called Items that contains a collection of values to be displayed. Also, like the ComboBox, it can be populated from a database. However, as before, you will likely supply some hard-coded values for this example. Add the following string array shown in bold type, which contains the list of methods, to the MainWindow class:

```
public partial class MainWindow : Window
{
    ...

    private string[] ringingMethods = { "Plain Bob", "Reverse Canterbury",
        "Grandsire", "Stedman", "Kent Treble Bob", "Old Oxford Delight",
        "Winchendon Place", "Norwich Surprise", "Crayford Little Court" };

    ...
}
```

+   6. To enable the user to specify which methods a member can ring, the methods list box should display a list of check boxes rather than ordinary text strings. With the flexibility of the WPF model, you can specify different types of content for controls such as list boxes and combo boxes. Add the following code shown in bold type to the Reset method to fill the methods list box with the methods in the ringingMethods array. Notice that this time each item is a check box. You can specify the text displayed by the check box by setting its Content property, and you can specify the spacing between items in the list by setting the Margin property; this code inserts a spacing of 10 units after each item:

```
public void Reset()
{
    ...

    methods.Items.Clear();
}
```