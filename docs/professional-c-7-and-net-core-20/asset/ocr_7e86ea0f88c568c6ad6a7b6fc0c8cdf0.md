# # CALLER INFORMATION

When dealing with errors, it is often helpful to get information about the error where it occurred. Earlier in this chapter, the `#line` preprocessor directive is used to change the line numbering of the code to get better information with the call stack. Getting the line numbers, filenames, and member names from within code, you can use attributes and optional parameters that are directly supported by the C# compiler. The attributes are in the namespace `CallerInfo.Path`, and `CallerInfo.Path` are defined within the namespace `System.Runtime.CompilerServices`, can be applied to parameters. Normally with optional parameters, the compiler assigns the default values on method invocation in case these parameters are not supplied with the call information. With caller information attributes, the compiler doesn't fill in the default values; it instead fills in the line number, file path, and member name.

The code sample CallerInformation makes use of the following namespaces:

+   - System
+   - System.Runtime.CompilerServices

The Log method from the following code snippet demonstrates how to use these attributes. With the implementation, the information is written to the console (code file CallerInformation/Program.cs):

```
```csharp
public void Log([CallerLineNumber] int line = -1,
    [CallerFilePath] string path = null,
    [CallerMemberName] string member = null)
{
    Console.WriteLine(line < 0 ? "No line" : "line " + line);
    Console.WriteLine(path == null ? "No file path" : path);
    Console.WriteLine(name == null ? "No member name" : name);
    Console.WriteLine();
}
```
```

Let's invoke this method with some different scenarios. In the following Main method, the Log method is called by using an instance of the Program class, within the set accessor of the property, and within a lambda expression. Argument values are not assigned to the method, enabling the compiler to fill it in:

```
```csharp
public static void Main()
{
    var p = new Program();
    p.Log();
    p.SomeProperty = 33;
    Action<int> a = i => p.Log();
    a(1);
}

private int _someProperty;
public int SomeProperty
{
    get => _someProperty;
    set
    {
        Log();
        _someProperty = value;
    }
}
```
```

The result of the running program is shown next. Where the Log method was invoked, you can see the line numbers, the filename, and the caller member name. With the Log inside the Main method, the member name is Main. The invocation of the Log method inside the set accessor of the property SomeProperty shows SomeProperty. The Log method inside the lambda expression doesn't show the name of the generated method, but instead the name of the method where the lambda expression was invoked (Main), which is more useful, of course.