the PropertyChanged handler sets the Text property of the TextBox to the string “5”, replacing “05”. But the cursor location is not changed, so it’s between the 0 and the 5 instead of being after the 5.

Perhaps the best way to prevent this problem is to ignore PropertyChanged events from the View Model while setting a property in the View Model from the TextChanged handler. You can do this with a simple flag:

```
bool bLockViewModelUpdates;

...

void OnRgbViewModelPropertyChanged(object sender, PropertyChangedEventArgs args)
{
    if (bLockViewModelUpdates)
        return;
    ...
}

...

void OnTextBoxTextChanged(object sender, TextChangedEventArgs args)
{
    bLockViewModelUpdates = true;
    ...
    bLockViewModelUpdates = false;
}
```

You'll probably also want to clean up the displayed values when each TextBox loses input focus.

# Buttons and MVVM

At first, the idea that you can use MVVM to eliminate most of the code-behind file seems valid only for controls that generate values. The concept starts to crumble when you consider buttons. A Button fires a Click event. That Click event must be handled in the code-behind file. If a View Model is actually implementing the logic for that button (which is likely), the Click handler must call a method in the View Model. That might be architecturally legal, but it’s still rather cumbersome.

Fortunately, there’s an alternative to the Click event that is ideal for MVVM. This is sometimes informally referred to as the “command interface.” ButtonBase defines properties named Command (of type ICommand) and CommandParameter (of type object) that allow a Button to effectively make a call into a View Model. Command and CommandParameter are both backed by dependency properties, which means they can be binding targets. Command is almost always the target of a data binding. CommandParameter is optional. It’s useful for differentiating between buttons bound to the same Command object, and it’s usually treated like a Tag property.

Perhaps you’ve written a calculator application where you’ve implemented the engine as a View Model that’s set as the DataContext. The calculator button for the + (plus) command might be instantiated in XAML like so:

```
<Button Content="+ " />
```