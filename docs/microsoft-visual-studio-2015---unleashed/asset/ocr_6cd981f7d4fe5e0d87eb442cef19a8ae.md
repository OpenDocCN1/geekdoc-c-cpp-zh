```
```
using (StringReader reader = new StringReader(code))
{
    string line;

    while ((line = reader.ReadLine()) != null)
    {
        if (line.TrimStart().StartsWith("//"))
        {
            count++;
        }
    }

    return count;
}
}
}
}
```
```