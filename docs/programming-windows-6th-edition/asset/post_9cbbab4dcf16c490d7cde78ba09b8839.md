
## The Application Bar

The two MetroPad programs coming up might represent a first step in creating a Metro Style Notepad application. Rather than a menu, these programs expose their commands using an application bar. To keep the programs reasonably short, I've eliminated some features that might be expected in a real Notepad-like application. MetroPad1 and MetroPad2 are functionally equivalent but use different methods for asynchronous file I/O. Here's the BlankPage.xaml file for MetroPad1:

```
<Page >

<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <TextBox Name="textBox"
             FontSize="24"
             AcceptsReturn="True" />
</Grid>

<Page.BottomAppBar>
    <AppBar Padding="10 0">
        <Grid>
            <StackPanel Orientation="Horizontal"
                        HorizontalAlignment="Left">

                <Button Style="{StaticResource AppBarButtonStyle}"
                        Content="&#xE11E;"
                        AutomationProperties.Name="Wrap options"
                        Click="OnWrapOptionsAppBarButtonClick" />
            </StackPanel>

            <StackPanel Orientation="Horizontal"
                        HorizontalAlignment="Right">

                <Button Style="{StaticResource AppBarButtonStyle}"
                        Content="&#xE184;"
                        AutomationProperties.Name="Open"
                        Click="OnOpenAppBarButtonClick" />

                <Button Style="{StaticResource SaveAppBarButtonStyle}"
                        AutomationProperties.Name="Save As"
                        Click="OnSaveAsAppBarButtonClick" />
            </StackPanel>
        </Grid>
    </AppBar>
</Page.BottomAppBar>
</Page>
```

I've given the TextBox a little larger font so that it's easier to experiment with scrolling and word wrapping. In the constructor of the code-behind file, the handler for the Loaded event gives TextBox input focus so the program is ready for your typing:

```
public BlankPage()
{
    this.InitializeComponent();

    Loaded += (sender, args) =>
    {
        textBox.Focus(FocusState.Keyboard);
    };
}
```

As you can see in the XAML file, an application bar is added to the page by splitting out the BottomAppBar property of Page as a property element and setting it to an AppBar element. The Padding value of '10 0' is standard and puts 10 pixels of padding at the left and right to prevent the contents from getting too close to the edge.

Generally an application bar has some buttons on the left and some on the right. When holding a tablet, these are more convenient than buttons in the middle. You can use XAML in a couple ways to divide the buttons between left and right. Perhaps the easiest approach is to put two horizontal StackPanel elements in a single-cell Grid and align them on the right and left.

It's recommended that a New (or Add) button be on the far right, and although this program does not have a New button, the other file-related buttons should also appear on the right side because they are related to New. I was able to use the predefined SaveAppBarButtonStyle, but I had to specify my own symbols and text for the other two items.

When you run MetroPad, it might not be obvious that anything is happening because the program consists entirely of a TextBox with an off-white background. But you can type some poetry (or other text) into the TextBox and when you sweep your finger on the top or bottom of the screen, here's what you'll see:

![](img/9d61d99743d35bdf4f16b955a5508be2_239_0.png)

Do not specify a RequestedTheme of Light when using an application bar. The AppBar has a black background regardless, and the dark outline and text of the buttons will be nearly invisible.

AppBar defines an IsOpen property that you can initialize to true if you want the application bar to be visible when the user first runs the program. This might make sense if the program is not usable unless a user executes one of the commands.

Clicking one of the buttons does not automatically dismiss the application bar. That must be done in code by setting IsOpen to false. However, the user can manually dismiss the application bar in one of two ways: by sweeping a finger again on the top or bottom, or by touching anywhere outside the application bar. The first type of dismissal always works. The second is called light dismiss and you can override the default behavior by setting the IsSticky property to true.

AppBar also defines Opened and Closed events if you need to initialize an application bar when it's opening or save settings when it closes.

## Popups and Dialogs

When the Button in the MetroPad1 application bar labeled “Wrap options” is clicked, the program displays a little dialog with “Wrap” and “No wrap” items. Such a dialog is normally defined as a UserControl, and I’ve called mine WrapOptionsDialog. The XAML file represents the two options with RadioButton controls:

```
Project: MetroPad1 | File: WrapOptionsDialog.xaml (excerpt)
<UserControl ... >
<Grid Background="{StaticResource ApplicationPageBackgroundBrush}">
    <StackPanel Name="StackPanel"
        Margin="724">
        <RadioButton Content="Wrap"
            Checked="OnRadioButtonChecked">
            <RadioButton.Tag>
                <TextWrapping>Wrap</TextWrapping>
            </RadioButton.Tag>
        </RadioButton>
        <RadioButton Content="No wrap"
            Checked="OnRadioButtonChecked">
            <RadioButton.Tag>
                <TextWrapping>NoWrap</TextWrapping>
            </RadioButton.Tag>
        </RadioButton>
    </StackPanel>
</Grid>
</UserControl>
```

A few words on color. You’ll notice that this Grid has the standard background brush. It needs to have some kind of brush or the background will be transparent. I mentioned earlier that you can’t set RequestedTheme to Light when you implement an application bar or the buttons fade into the background. Because a dark theme is in effect here, this dialog will have a black background with a white foreground.

All of the dialogs that I've seen in Metro style applications have a white background and black foreground. However, I've had frustrating experiences trying to flip the colors in the dialog box. You can set the Grid background to ApplicationBrush or explicitly to white, but setting the Foreground on the root element does not propagate to the RadioButton controls, and even explicitly setting Foreground on the individual controls (or using a style) does not color them properly.

This means that the dialogs in this book will have a black background and white foreground until the controls are fixed or more guidance comes from above.

The code-behind file for the dialog defines a dependency property named TextWrapping of type TextWrapping. The property-changed handler checks a RadioButton when this property is set, and the property is set when a user checks a RadioButton:

```
Project: MetroPad | File: WrapOptionsDialog.xaml.cs (excerpt)
public sealed partial class WrapOptionsDialog : UserControl
{
    static WrapOptionsDialog()
    {
        TextWrappingProperty = DependencyProperty.Register("TextWrapping",
        typeof(TextWrapping),
        typeof(WrapOptionsDialog),
        new PropertyMetadata(TextWrapping.NoWrap, OnTextWrappingChanged));
    }

    public static DependencyProperty TextWrappingProperty { private set; get; }

    public WrapOptionsDialog()
    {
        this.InitializeComponent();
    }

    public TextWrapping TextWrapping
    {
        set { SetValue(TextWrappingProperty, value); }
        get { return (TextWrapping)GetValue(TextWrappingProperty); }
    }

    static void OnTextWrappingChanged(DependencyObject obj,
        DependencyPropertyChangedEventArgs args)
    {
        (obj as WrapOptionsDialog).OnTextWrappingChanged(args);
    }

    void OnTextWrappingChanged(DependencyPropertyChangedEventArgs args)
    {
        foreach (UIElement child in stackPanel1.Children)
        {
```
