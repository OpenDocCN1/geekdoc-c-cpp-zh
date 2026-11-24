```
red.
Project: XamlCrunchcr | File: BlankPage.xaml.cs (excerpt)
public sealed partial class BlankPage : Page
{
    Brush textBlockBrush, textBoxBrush, errorBrush;

    public BlankPage()
    {
    — // Set brushes
    textBlockBrush = Resources["ApplicationTextBrush"] as SolidColorBrush;
    textBoxBrush = Resources["TextBoxTextBrush"] as SolidColorBrush;
    errorBrush = new SolidColorBrush(Colors.Red);
    }
    —
    void OnRefreshAppBarButtonClick(object sender, RoutedEventArgs args)
    {
    ParseText();
    this.BottomAppBar.IsOpen = false;
    }
    —
    void OnEditBoxTextChanged(object sender, RoutedEventArgs e)
    {
    if (appSettings.AutoParsing)
    ParseText();
    }
    void ParseText()
    {
    object result = null;
    try
    {
    result = XmlReader.Load(editBox.Text);
    }
    catch (Exception exc)
    {
    SetErrorText(exc.Message);
    return;
    }
    if (result == null)
    {
    SetErrorText("Null result");
    }
    else if ((result is UIElement))
    {
    SetErrorText("Result is " + result.GetType().Name);
    }
    else
```