```
while ((line = reader.ReadLine()) != null)
{
    if (line.Trim() == "")
        count++;
    }
return count;
}
}

private int CountCommentLines(IWpfTextView view)
{
    string code = view.TextSnapshot.GetText();
    int count = 0;

    using (StringReader reader = new StringReader(code))
    {
        string line;

        while ((line = reader.ReadLine()) != null)
        {
            if (line.TrimStart().StartsWith("//"))
                count++;
        }

        return count;
    }
}
```