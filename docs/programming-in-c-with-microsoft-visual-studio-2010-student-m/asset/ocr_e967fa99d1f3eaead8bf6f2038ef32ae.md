```
public int MostRecentMeasure
{
    get
    {
        return mostRecentMeasure;
    }
}
```

+   10. Locate the LoggingFileName property get accessor, and then remove the default body that throws a NotImplementedException exception. Add code to the get accessor of the LoggingFileName property to return the loggingFileName field.

Your code should resemble the following code example.

```
public string LoggingFileName
{
    get
    {
        return loggingFileName;
    }
    set
    {
        throw new NotImplementedException();
    }
}
```

+   11. Modify the set accessor of the LoggingFileName property as shown in the following code example.

Note: A code snippet is available, called Mod10LoggingFileNamePropertySetAccessor, that you can use to add this code.

```
if (loggingFileWriter == null)
{
    // If the file has not been opened simply update the file name.
    LoggingFileName = value;
}
else
{
    // If the file has been opened close the current file first,
    // then update the file name and open the new file.
    loggingFileWriter.WriteLine("Log File Changed");
    loggingFileWriter.WriteLine("New Log File: {0}", value);
    loggingFileWriter.Close();
}
```