```
RadioButton radioButton = child as RadioButton;
        radioButton.IsChecked = (TextWrapping)radioButton.Tag == (TextWrapping)args.NewValue;
    }
}

void OnRadioButtonChecked(object sender, RoutedEventArgs args)
{
    this.TextWrapping = (TextWrapping)(sender as RadioButton).Tag;
}
```

The event handler for the "Wrap options" application bar button is in the BlankPage code-behind file. The event handler instantiates a WrapOptionsDialog object and initializes its TextWrapping property from the TextWrap property of the TextBox. It then defines a binding in code between the two TextWrapping properties. This allows the user to see the result of changing this property directly in the TextBox. The WrapOptionsDialog object is then made a child of a new Popup object:

Project: MetroPad | File: BlankPage.xaml.cs (excerpt)

```
void OnWrapOptionsAppBarButtonClick(object sender, RoutedEventArgs args)
{
    // Create dialog
    WrapOptionsDialog wrapOptionsDialog = new WrapOptionsDialog
    {
        TextWrapping = txtbox.TextWrapping
    };

    // Bind dialog to TextBox
    Binding binding = new Binding
    {
        Source = wrapOptionsDialog,
        Path = new PropertyPath("TextWrapping"),
        Mode = BindingMode.TwoWay
    };
    txtbox.SetBinding(TextBox.TextWrappingProperty, binding);

    // Create popup
    Popup popup = new Popup
    {
        Child = wrapOptionsDialog,
        IsLightDismissEnabled = true
    };

    // Adjust location based on content size
    wrapOptionsDialog.SizeChanged += (dialogSender, dialogArgs) =>
    {
        popup.VerticalOffset = this.ActualHeight - wrapOptionsDialog.ActualHeight -
            this.BottomAppBar.ActualHeight - 48;
        popup.HorizontalOffset = 48;
    };

    // Open the popup
    popup.IsOpen = true;
}
```