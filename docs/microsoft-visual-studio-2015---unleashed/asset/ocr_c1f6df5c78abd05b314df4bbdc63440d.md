```
private bool IsValidPath(string path)
{
    try
    {
        string folder =
        System.IO.Path.GetFullPath(path);
        return true;
    }
    catch
    {
        return false;
    }
}
#endregion
}
}
```