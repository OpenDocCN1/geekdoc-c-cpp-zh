```
CountCommentLines(_view);
    _displayControl.WhitespaceLines =
        CountWhitespaceLines(_view);
    }

    private int CountLOC(IWpfTextView view)
    {
        string code = view.TextSnapshot.GetText();

        int count = 1;
        int start = 0;
        while ((start = code.IndexOf('\n', start))
        != -1)
        {
            count++;
            start++;
        }

        return count;
    }

    private int CountWhitespaceLines(IWpfTextView
view)
    {
        string code = view.TextSnapshot.GetText();
        int count = 0;

        using (StringReader reader = new
StringReader(code))
        {
            string line;

            while ((line = reader.ReadLine()) !=
null)
            {
                if (line.Trim() == "")
                    count++;
            }

            return count;
        }
    }

    private int CountCommentLines(IWpfTextView
view)
    {
        string code = view.TextSnapshot.GetText();
        int count = 0;

        using (StringReader reader = new
StringReader(code))
        {
            string line;

            while ((line = reader.ReadLine()) != -
```