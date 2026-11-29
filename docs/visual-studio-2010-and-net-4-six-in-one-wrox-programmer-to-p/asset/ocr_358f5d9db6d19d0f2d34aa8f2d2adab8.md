+   - Multiline lambda expressions — Lambda expressions now support subroutines and multiline functions.
+   - Working with dynamic objects — Visual Basic binds to objects from dynamic languages such as IronPython and IronRuby with the help of the Dynamic Language Run-time (DLR).
+   - Variance — .NET developers used to be constrained by the fact that an IEnumerable(of Object) could not be substituted with an IEnumerable(of String). Now, this substitution can be done. Visual Basic embraces type-safe covariance and contravariance. The common Base Class Library types (primarily generic collection interfaces) also have been updated to support this behavior.

# NEW PRODUCTIVITY-IMPROVING SYNTAX

There are a few new features of the language that neither change how you program with Visual Basic nor provide you brand-new paradigms. However, they are still very useful, because they make your code shorter and more readable and altogether improve your productivity. This section provides an overview of them.

# Implicit Line Continuation

For a very long time, the underscore (_) line continuation character at the end of code lines was a hallmark of Visual Basic, and often referred to by C# programmers as an example why Visual Basic is a “noisy” language. Even in Visual Basic 2008, you had to use underscores, as shown here:

```
Dim fruits() As String = {"Apple", "Peach", "Orange", "Banana", "Lemon", _
    "Pear", "Grapefruit", "Watermelon", "Plum"}
Dim filteredFruits = _
    From fruit In fruits _
    Where fruit.StartsWith("P") And fruit.Length < 20 _
    Order By fruit _
    Select fruit _
```

The explicit line continuation has several issues:

+   - It is cumbersome to use it.
+   - The underscore does not give real value to developers. (Some would question whether it gives any value at all.) It is rather about helping the language parser find out which consecutive lines form a statement. It probably originates from the era when Basic programs were analyzed, tokenized, and compiled to P-code, line by line.
+   - As the language evolves and moves toward functional principles, there is a natural wish of developers to break statements into separate lines to improve readability. (Take a look at the earlier filteredFruits query expression.) Typing an extra underscore at the end of the lines goes against this wish.