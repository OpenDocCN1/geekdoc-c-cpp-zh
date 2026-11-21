```
Handles MyBase.Load

Dim emp As New Employee()

'dowork ...

End Sub

End Class
```

Notice in the preceding example that the C# code has a number of additional using (or imports) statements at the top of the file. This is because VB files automatically import many of the default namespaces in .NET. The latest version of the IDE indicates which using statements are not necessary by fading their color. The IDE also provides a quick action to remove these if you want. Figure 3.2 shows an example.

![](bbox=[0.12, 0.32, 0.88, 0.66])

FIGURE 3.2 You can easily eliminate unnecessary using statements in your code.

# Types, Variables, and Constants

All classes, structures, and interfaces you create in .NET are considered types. That is, they define a specific type of data. The underlying .NET Framework Base Class Library also provides strong types. In fact, the .NET languages of both C# and VB are based on strongly typed objects. This means when you define a variable you create an instance of a strongly typed class. The .NET runtime can then rely on this type information for handling casting, comparisons, and other rules.