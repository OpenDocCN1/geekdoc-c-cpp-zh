Within the grid, add six TextBlock objects—three to hold the labels, and three to hold the actual counts.

Click here to view code image

```
<TextBlock Grid.Column="0" Grid.Row="0"
    VerticalAlignment="Center"
    x:Name="TextBlockLOC"
    Padding="5">Total Lines of Code:
</TextBlock>
<TextBlock Grid.Column="0" Grid.Row="1"
    x:Name="TextBlockComments"
    VerticalAlignment="Center"
    Padding="5">Comment Lines:</TextBlock>
<TextBlock Grid.Column="0" Grid.Row="2"
    x:Name="TextBlockWhitespace"
    VerticalAlignment="Center"
    Padding="5">Whitespace Lines:</TextBlock>
<TextBlock Grid.Column="1" Grid.Row="0"
    VerticalAlignment="Center"><0</TextBlock>
<TextBlock Grid.Column="1" Grid.Row="1"
    VerticalAlignment="Center"><0</TextBlock>
<TextBlock Grid.Column="1" Grid.Row="2"
    VerticalAlignment="Center"><0</TextBlock>
```

Within the CodeMetricDisplayControl class, add a property for each of these integers as well.

Click here to view code image

```
public partial class CodeMetricDisplayControl :
    UserControl
{
    private int _loc = 0; //total lines of code
    private int _whitespace = 0; //whitespace (empty)
    lines
    private int _comments = 0; //total lines that are
    comments

    public int LinesOfCode
    {
        get { return _loc; }
        set { _loc = value; Refresh(); }
    }

    public int CommentLines
    {
        get { return _comments; }
        set { _comments = value; Refresh(); }
    }

    public int WhitespaceLines
    {
        get { return _whitespace; }
        set { _whitespace = value; Refresh(); }
    }
}
```