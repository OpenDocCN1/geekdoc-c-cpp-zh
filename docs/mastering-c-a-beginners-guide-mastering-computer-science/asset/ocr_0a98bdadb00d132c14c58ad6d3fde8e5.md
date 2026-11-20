type constraint requiring a type argument to derive from either.5

```
public class RequireDelegate<T>
    where T : Delegate
{
}
```

```
public class RequireEnum<T>
    where T : Enum
{
}
```

# Multiple Constraints

If you'd like to impose multiple constraints for a single type argument, you can just put them in a list. However, there are a few ordering restrictions: If you have a reference or value type constraint, the class or struct keyword must come first in the list. If the new() constraint is present, it must be last:

```
public class Spong<T>
    where T : IEnumerable<T>, IDisposable,
        new()
    ...
```

When your type has multiple type parameters, you add a clause for each type parameter you want to constrain.