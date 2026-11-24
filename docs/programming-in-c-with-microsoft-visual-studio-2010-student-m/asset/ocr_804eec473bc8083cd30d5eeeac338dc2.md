```
... class TextFileOperations
{
    public static string ReadTextFileContents(string fileName)
    {
    }
} ...
```

+   4. In the ReadTextFileContents method, add code to return the entire contents of the text file whose path is specified in the fileName parameter.

Hint: Use the static ReadAllText method of the File class.

Your code should resemble the following code example.

```
... public static string ReadTextFileContents(string fileName)
{
    return File.ReadAllText(fileName);
} ...
```

+   5. Below the ReadTextFileContents method, add a public static method named WriteTextFileContents. The method should not return a value type, and should accept the following parameters:

+   a. A string parameter named fileName.

+   b. A string parameter named text.

Your code should resemble the following code example.

```
... return File.ReadAllText(fileName);
} public static void WriteTextFileContents
(string fileName, string text)
{
} ...
```