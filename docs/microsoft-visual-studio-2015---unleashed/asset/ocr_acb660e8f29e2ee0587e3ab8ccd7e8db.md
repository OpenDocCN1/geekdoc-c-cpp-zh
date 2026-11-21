```
```csharp
private int CountLOC(IWpfTextView view)
{
    string code = view.TextSnapshot.GetText();
    int count = 1;
    int start = 0;
    while ((start = code.IndexOf('\\n', start)) != -1)
    {
        count++;
        start++;
    }
    return count;
}
```
```

```
```csharp
private int CountWhitespaceLines(IWpfTextView view)
{
    string code = view.TextSnapshot.GetText();
    int count = 0;
    using (StringReader reader = new StringReader(code))
    {
        string line;
```
```