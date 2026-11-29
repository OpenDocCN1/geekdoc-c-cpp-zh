```
<EventSetter Event="GotMouseCapture" Handler="TextBox_GotFocus"/>
</Style>
</Window.Resources>

<StackPanel>
    <TextBox>Hallo</TextBox>
    <TextBox>User,</TextBox>
    <TextBox>wie</TextBox>
    <TextBox>geht</TextBox>
    <TextBox>es</TextBox>
    <TextBox>Dir?</TextBox>
</StackPanel>
</Window>
```

# Quelltext

Im eigentlichen Programm können wir uns auf den Aufruf der Methode SelectAll beschränken:

```
public partial class Window1 : Window
{
    ...
    private void TextBox_GotFocus(object sender, RoutedEventArgs e)
    {
        (sender as TextBox).SelectAll();
    }
}
```

# Test

Wechseln Sie mit Maus/Tastatur zwischen den einzelnen Textfeldern, um die neue Funktionalität auszuprobieren:

![](bbox=[0.12, 0.65, 0.48, 0.93])