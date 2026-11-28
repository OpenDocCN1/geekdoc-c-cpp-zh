```
var dictionary = new Dictionary<int, string>();

var type = dictionary.GetType();

Console.WriteLine(type.FullName);
```

The response is more complex in this case:

```
System.Collections.Generic.Dictionary`2[[System.Int32, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089],[System.String, mscorlib, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089]]
```

The number after the grave accent symbol (`) indicates the number of generic type arguments (two in this case). The types of these arguments are listed inside square brackets and separated with commas. Each type is encapsulated in its own pair of square brackets. The fully qualified type name of a type argument is followed by the identification of the assembly in which it is declared.

This detailed information can also be accessed at run time using more specific APIs:

```
Console.WriteLine(type.IsGenericType); // True
Console.WriteLine(type.GenericTypeArguments.Length); // 2
Console.WriteLine(type.GenericTypeArguments[0].FullName); // System.Int32
Console.WriteLine(type.GenericTypeArguments[1].FullName); // System.String
```

It's also possible to create instances of types at run time based on a type name:

```
var type = Type.GetType("System.String");
var instance = Activator.CreateInstance(type, 'a', 5);
Console.WriteLine(instance); // aaaaa
```

The arguments of the CreateInstance method, except for the first one, are passed on as arguments for the constructor used to create the instance.

This also works for generic types, but the code gets more complicated because the