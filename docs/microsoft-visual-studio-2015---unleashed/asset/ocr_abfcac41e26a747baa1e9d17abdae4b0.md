```
private void Refresh()
{
    this.TextBlockComments.Text = _comments.ToString();
    this.TextBlockLOC.Text = _loc.ToString();
    this.TextBlockWhitespace.Text = _whitespace.ToString();
}
```