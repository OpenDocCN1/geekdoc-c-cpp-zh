```
}
}
}
```

There are three details in this code worth mentioning:

+   - The outer curly braces define a block of code which ensures that the declared variable gets out of scope immediately after it is disposed.
+   - In the finally block, the variable value is first checked for null to avoid a NullReferenceException being thrown.
+   - The instance is cast to IDisposable before invoking the Dispose method to handle the case when the method is implemented explicitly.

If more than one instance of the same type is declared in a single using statement, the Dispose method will be called on all of them:

```
using (StreamReader reader1 = new StreamReader(filename1),
 reader2 = new StreamReader(filename2))
{
 // process the files
}
```

The same approach doesn't work if the instances are of different types. In this case, multiple nested using statements must be used:

```
using (var reader1 = new StreamReader(filename1))
using (var reader2 = XmlReader.Create(filename2))
{
 // process the files
}
```

No curly braces need to be used for the outer using statement because even without them the inner using statement is nested inside it. Code formatting in Visual Studio will keep both using statements at the same indentation level to make the code more readable.

Due to its nature, the using statement can only be used when an instance of a disposable type needs to be accessible only within a single block of code. If that