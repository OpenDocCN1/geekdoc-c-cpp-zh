almost always be circumvented by casting a variable to the object type first, and then to the target type. Using this trick, we can modify the code from our first example to make it compile:

```
string text = "String value";
int textLength = text.Length;
int textMonth = ((DateTime)(object)text).Month;

DateTime date = DateTime.Now;
int dateLength = ((string)(object)date).Length;
int dateMonth = date.Month;
```

Of course, thanks to dynamic type safety in C#, an InvalidCastException will still be thrown. .NET took advantage of this approach to implement common data structures before the introduction of generics while still preserving type safety, albeit only at runtime. These data structures are still available today, although their use is discouraged in favor of their generic alternatives.

```
var list = new ArrayList();
list.Add("String value");
int length = ((string)list[0]).Length;
int month = ((DateTime)list[0]).Month; // no compiler error
```

ArrayList is an example of a non-generic data structure in the .NET framework. Since it doesn't provide any type information about the values it contains, we must cast the values back to the correct type on our own before we can use them. If we cast the value to the wrong type as shown above on the line marked with a comment, the compiler can't detect that. The type checking will only happen at runtime.

By using generic data structures instead, the type information is preserved at compile time, allowing full static type checking.

```
var list = new List<string>();
list.Add("String value");
int length = list[0].Length;
int month = list[0].Month; // compiler error
```

There's no need to cast the values anymore, which prevents programmer mistakes and allows the compiler to detect errors.