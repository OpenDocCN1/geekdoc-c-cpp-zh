It kind of feels like the **return** statement, but it throws exceptions instead of returning a value. You create the `Exception` object, just like any other object, with the **new** keyword, and away it goes.

You're not limited to using the `Exception` class. (It's preferable not to.) There are many options already defined. For instance, here's a small list of some common exceptions and what they're for:

+   *   **NotImplementedException**: Used to indicate that a method hasn't been implemented yet. Visual Studio will frequently put this in when you use it to automatically generate a method.
+   *   **IndexOutOfRangeException**: Used when you access an index beyond the size of a collection.
+   *   **InvalidCastException**: Used when you try to cast to a type that wasn't the right kind of object.
+   *   **FormatException**: Used when text was not in the right format for converting to something else.
+   *   **NotSupportedException**: You tried to do an operation that wasn't supported. For instance, make a method call at a time that didn't allow it.
+   *   **NullReferenceException**: A reference type contained **null** instead of an actual object.
+   *   **StackOverflowException**: You see this when you run out of space on the stack. This is usually a result of recursion that went bad.
+   *   **DivideByZeroException**: You tried to divide by zero and got caught.
+   *   **ArgumentNullException**: One of the arguments or parameters that you gave to a method was **null**, but the method requires something besides **null**.
+   *   **ArgumentOutOfRangeException**: An argument contained a value that the method couldn't intelligently deal with (e.g., it required a number between 1 and 10, but you gave it 13).

If you can't find an existing exception type that fits, you can create your own. All you need to do is create a class that is derived from `Exception` or from another exception class. This will look something like this:

```
```csharp
public class AteTooManyHamburgersException : Exception
{
    public int HamburgersEaten { get; set; }

    public AteTooManyHamburgersException(int hamburgersEaten)
    {
        HamburgersEaten = hamburgersEaten;
    }
}
```
```

With this class, you can now say:

```
```csharp
throw new AteTooManyHamburgersException(125);
```
```

And:

```
```csharp
try
{
    EatSomeHamburgers(32);
}
catch(AteTooManyHamburgersException e)
{
    Console.WriteLine($"{e.HamburgersEaten} is too many hamburgers.");
}
```
```

As a general rule, you should throw different exception types whenever the calling code would want to handle the errors in different ways. If your method could fail in two different ways, you should be throwing two different exception types. This allows people to use different **catch** blocks to handle them differently. If there's no good pre-made exception type for you to use, make your own.

I bring this up because it is really easy to get lazy and start always throwing just the plain old `Exception` type. Don't get lazy; use the right exception types, even if that means creating your own.