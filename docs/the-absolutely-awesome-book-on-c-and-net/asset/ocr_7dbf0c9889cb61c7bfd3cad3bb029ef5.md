It's great for avoiding the use of strings in code which can easily go out of sync when symbols are renamed:

```
public void Method(string input)
{
    if (input == null)
    {
        throw new ArgumentNullException("input");
    }
    // method implementation
}
```

The null conditional operator (?) reduces the ceremony around checking for null values:

```
var length = input?.Length ?? 0;
```

Not only is there more code required to achieve the same without it, it's much more likely that we will forget to add such a check altogether:

```
int length;
if (input == null)
{
    length = 0;
}
else
{
    length = input.Length;
}
```

The using static directive allows direct invoking of static methods:

```
using static System.Math;
```

```
var sqrt = Sqrt(input);
```

Before it was introduced, it was necessary to always reference the static class containing it: