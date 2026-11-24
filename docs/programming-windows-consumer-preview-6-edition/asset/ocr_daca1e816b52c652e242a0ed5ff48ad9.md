The hard part is the first row. This must accommodate a TextBlock to show the typed result as well as a delete button. I didn't want a very large delete button, so I made the whole first row of the Grid a separate Grid just for these two items. The attributes of the delete button override many of the properties set in the implicit style. Notice that the delete button is initially disabled. It should be enabled only when there are characters to delete.

The TextBlock was a little tricky. I wanted it to be left-justified during normal typing, but if the string got too long to be displayed, I wanted the TextBlock to be clipped at the left, not at the right. My solution was to enclose the TextBlock in a Border:

```
<Border Grid.Column="0"
        HorizontalAlignment="Left">

<TextBlock Name="resultText"
           HorizontalAlignment="Right"
           VerticalAlignment="Center"
           FontSize="24" />
</Border>
```

The Border has a fixed limit to its width: it cannot get wider that the width of the overall Grid minus the width of the delete button. But within that area the Border is aligned to the left, and the TextBlock fits entirely within that Border, also aligned at the left. As more characters are typed, the TextBlock gets wider until it becomes wider than the Border. At that point, the HorizontalAlignment setting of Right comes into play and the left part of TextBlock is what gets clipped.

After that top row, everything else is smooth sailing. The implicit style helps keep the markup for each of the nine buttons as small as possible.

The code-behind file handles the Click event from the delete button and has a shared handler for the other 12 buttons:

Project: SimpleKeypad | File: BlankPage.xaml.cs (excerpt)

```
public sealed partial class BlankPage : Page
{
    string inputString = "";

    char[] specialChars = { '*', '#' };

    public BlankPage()
    {
        this.InitializeComponent();
    }

    void OnCharButtonClick(object sender, RoutedEventArgs args)
    {
        Button btn = sender as Button;
        inputString += btn.Content as string;
        FormatText();
    }

    void OnDeleteButtonClick(object sender, RoutedEventArgs args)
    {
```