to public members of the class they are extending, just like any other method does.
Private and protected methods of the extended class can't be accessed (at least not
without resorting to reflection which can circumvent the accessibility restrictions).
They are just syntactic sugar, nothing more.

Extension methods also can't override existing instance methods, even if they have a
matching signature. Creating such a method is allowed:

```
public static bool Contains(this string instance, string substring)
{
    // use case insensitive comparison instead of case sensitive
    return instance.IndexOf(substring, StringComparison.
        OrdinalIgnoreCase) >= 0;
}
```

However, the compiler will always try to bind the called method to an instance
method first. Only if such a method doesn't exist, it will start searching for a matching
extension method. If we try to invoke the `Contains` method on a string variable after
defining the above extension method, the instance method will still be called, i.e. case
sensitive comparison will be used:

```
var input = "Hello, World!";
var contains = input.Contains("world"); // false
```

We can only call the extension method using the regular static method call syntax.
Of course, we could also do that even if it was just a regular static method, not an
extension method:

```
var input = "Hello, World!";
var contains = StringExtensions.Contains(input, "world"); // true
```

Extension methods can be used to seemingly add new instance methods even to types
which we can't modify otherwise, because we don't have access to their code.

They are also very useful for interfaces which can't have methods of their own.
Extension methods allow us to implement common code to be used with all types
implementing a specific interface. This is extensively used in LINQ (Language
INtegrated Query) which defines a large collection of extension methods for the
IEnumerable<T> interface. They can be used with any type implementing this