write the method. It is also less work if you later want to modify the method—for example, to change “Sincerely,” to “Best wishes,” or some other closing.

```
// Overloaded implementations of Closing()
public static void Closing()
{
    Console.WriteLine("Sincerely,");
    Console.WriteLine("James O'Hara");
}

public static void Closing(string name)
{
    Console.WriteLine("Sincerely,");
    Console.WriteLine(name);
}

// Single implementation of Closing() with optional parameter
public static void Closing(string name = "James O'Hara")
{
    Console.WriteLine("Sincerely,");
    Console.WriteLine(name);
}
```

**Figure 8-19** Two ways to implement Closing() to accept a name parameter or not

A disadvantage to using named arguments is that the calling method becomes linked to details within the method. This means that an important principle of programming—method implementation hiding—is compromised. If the parameter name in the called method is changed in the future, the client method also will have to change.

# Overload Resolution with Named and Optional Arguments

Named and optional arguments affect overload resolution. The rules for betterness on argument conversions are applied only for arguments that are given explicitly; in other words, omitted optional arguments are ignored for betterness purposes. For example, suppose you have the following methods:

```
public static void AMethod(int a, double b = 2.2)
public static void AMethod(int a, char b = 'H')
```

Both are applicable methods; in other words, if either method existed alone, the call AMethod(12) would work. When the two methods