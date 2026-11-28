Three other constraints deal with future topics. The **unmanaged** constraint demands that the thing be an unmanaged type (Level 46). The **struct?** allows for nullable structs (Level 32). The **nonnull** constraint is like a combination of **class** and **struct** constraints (without the question marks), allowing for anything that is not null.

You don't need to memorize all of these different constraints. You'll spend far more time working with generic types than making them (Level 32). When you make a generic type, most of the time, you either won't have any constraints or use a simple **where T : Some Specific Type**. Just remember that there are many kinds of constraints, giving you control of virtually any important aspect of the types being used as a generic type argument.

# Multiple Constraints

You can define multiple constraints for each generic type parameter by separating them with commas. For example, the following requires `T` to have a parameterless constructor and to be a `GameObject`:

```
public class Factory<T> where T : GameObject, new() { ... }
```

Within this `Factory<T>` class, you would be able to create new instances of `T` because of the **new()** constraint and use any properties or methods on `GameObject`, such as `ID`, because of the `GameObject` constraint. Each constraint limits what types can be used for `T` and gives you more power within the class to do useful stuff with `T` because you know more about it.

Not every constraint can be combined with every other constraint. This limitation is either because two constraints conflict or one is made redundant by another. For example, you can't use both the **class** and **struct** constraints simultaneously. Also, you can't combine the **struct** and **new()** constraints because the **struct** constraint already guarantees you have a public, parameterless constructor.

The ordering of generic type constraints also matters. For example, calling out a specific type (like `GameObject` above) is expected to come first, while **new()** must be last. The rules are hard to describe and remember; it is usually easiest to just write them out and let the compiler point out any problems. In truth, you will only rarely run into issues like this; multiple generic type constraints are rare.

# Constraints on Methods

Generic type constraints can also be applied to methods by listing them after the method's parameter list but before its body:

```
public static List<T> Repeat<T>(T value, int times) where T : class { ... }
```

# THE DEFAULT OPERATOR

![](bbox=[0.12, 0.8, 0.15, 0.86])

When using generic types, you may find some uses for the **default** operator, which allows you to get the default value for any type. (This isn't just limited to generic types and methods, but it is perhaps the most useful place.)

The basic form of this operator is to place the name of the type in parentheses after it. The result will be the default value for that type. For example, `default(int)` will evaluate to `0`, `default(bool)` will evaluate to `false`, and `default(string)` will evaluate to `null`.