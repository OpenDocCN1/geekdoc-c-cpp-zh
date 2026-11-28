
public class Polygon : List<Point> { ... }

With this definition, Polygon is a subtype of List<Point>, but you cannot make polygons using anything besides Point. The generic-ness is gone.

Of course, you can close some generic types, leave others open, and simultaneously introduce additional generic type parameters. Tricky situations like these are rare, though.

## GENERIC METHODS

Sometimes, it isn't a type that needs to be generic but a single method. You can define generic methods by putting generic type parameters after a method's name but before its parentheses:

```
public static List<T> Repeat<T>(T value, int times) {
    List<T> collection = new List<T>();
    for (int index = 0; index < times; index++)
        collection.Add(value);
    return collection;
}
```

You can use generic type parameters for method parameters and return types, as shown above. You can then use this like so:

```
List<string> words = Repeat<string>("Alright", 3);
List<int> zeroes = Repeat<int>(0, 100);
```

Generic methods do not have to live in a generic type. They can, and often are, defined in regular non-generic types.

When using a generic method, the compiler can often infer the types you use based on the parameters you pass into the method itself. For example, because Repeat<string>("Alright", 3) passes in a string as the first parameter, the compiler can tell that you want to use string as your generic type argument, and you can leave it out:

```
List<string> words = Repeat("Alright", 3);
```

You usually only need to list the generic type argument when the compiler either can't infer the type or is inferring the wrong type.

## GENERIC TYPE CONSTRAINTS

By default, any type can be used as an argument for a generic type parameter. The tradeoff is that within the generic type, little is known about what type will be used, and therefore, the generic type can do little with it. For our List<T> class, this was not a problem. It was just a container to hold several items of the same type. On the other hand, if we constrain or limit the possible choices, we can know more about the type being used and do things with it.

To show an example, let's go back to our Asteroids type hierarchy. We had several different classes that all derived from a GameObject class. Let's say GameObject had an ID property used to identify each thing in the game uniquely:

![](img/9ce8c0e963fe8294e46e67b61b01d03b_256_0.png)

```csharp
public abstract class GameObject
{
    public int ID { get; }
    // ...
}
```

If we give it a generic type a constraint that it must be derived from **GameObject**, then we will know that it is safe to use any of the members **GameObject** defines:

```csharp
public class IDList<T> where T : GameObject
{
    private T[] items = new T[0];

    public T? GetItemByID(int idToFind)
    {
        foreach (T item in items)
        {
            if (item.ID == idToFind)
            {
                return item;
            }
        }
        return null;
    }

    public void Add(T newValue) { /* ... */ }
}
```

That `where T : GameObject` is called a **generic type constraint**. It allows you to limit what type arguments can be used for the given type parameter. **IDList** is still a generic type. We can create an **IDList<Asteroid>** that ensures only asteroids are added or an **IDList<Ship>** that can only use ships. But we can't make an **IDList<int>** since `int` isn't derived from **GameObject**. We reduce how generic the **IDList** class is but increase what we know about things going into it, allowing us to do more with it.

If you have several type parameters, you can constrain each of them with their own **where**:

```csharp
public class GenericType<T, U> where T : GameObject
                             where U : Asteroid
{
    // ...
}
```

There are many different constraints you can place on a generic type parameter. The above where you list another type that the argument must derive from, is perhaps the simplest.

You can also use the **class** and **struct** constraints to demand that the argument be either a class (or a reference type) or a struct (or a value type): `where T : class`. The **class** constraint will assume usages of the generic type parameter do not allow null as an option. By comparison, the **class?** constraint will assume usages of the generic type parameter allow null as an option.

There is also a **new()** constraint (`where T : new()`), which limits you to using only types that have a parameterless constructor. This allows you to create new instances of the generic type parameter (`new T()`). Interestingly, there is no option for other constructor constraints. The parameterless constructor is the only one.

You can also define constraints in relation to other generic type parameters if you have more than one: `public class Generic<T, U> where T : U { ... }`, or even `where T : IGenericInterface<U>`. This is rare but useful in situations that need it.

Three other constraints deal with future topics. The **unmanaged** constraint demands that the thing be an unmanaged type (Level 46). The **struct?** allows for nullable structs (Level 32). The **nonnull** constraint is like a combination of **class** and **struct** constraints (without the question marks), allowing for anything that is not null.

You don't need to memorize all of these different constraints. You'll spend far more time working with generic types than making them (Level 32). When you make a generic type, most of the time, you either won't have any constraints or use a simple **where T : Some Specific Type**. Just remember that there are many kinds of constraints, giving you control of virtually any important aspect of the types being used as a generic type argument.

## Multiple Constraints

You can define multiple constraints for each generic type parameter by separating them with commas. For example, the following requires `T` to have a parameterless constructor and to be a `GameObject`:

```
public class Factory<T> where T : GameObject, new() { ... }
```

Within this `Factory<T>` class, you would be able to create new instances of `T` because of the **new()** constraint and use any properties or methods on `GameObject`, such as `ID`, because of the `GameObject` constraint. Each constraint limits what types can be used for `T` and gives you more power within the class to do useful stuff with `T` because you know more about it.

Not every constraint can be combined with every other constraint. This limitation is either because two constraints conflict or one is made redundant by another. For example, you can't use both the **class** and **struct** constraints simultaneously. Also, you can't combine the **struct** and **new()** constraints because the **struct** constraint already guarantees you have a public, parameterless constructor.

The ordering of generic type constraints also matters. For example, calling out a specific type (like `GameObject` above) is expected to come first, while **new()** must be last. The rules are hard to describe and remember; it is usually easiest to just write them out and let the compiler point out any problems. In truth, you will only rarely run into issues like this; multiple generic type constraints are rare.

## Constraints on Methods

Generic type constraints can also be applied to methods by listing them after the method's parameter list but before its body:

```
public static List<T> Repeat<T>(T value, int times) where T : class { ... }
```

## THE DEFAULT OPERATOR

![](img/9ce8c0e963fe8294e46e67b61b01d03b_258_0.png)

When using generic types, you may find some uses for the **default** operator, which allows you to get the default value for any type. (This isn't just limited to generic types and methods, but it is perhaps the most useful place.)

The basic form of this operator is to place the name of the type in parentheses after it. The result will be the default value for that type. For example, `default(int)` will evaluate to `0`, `default(bool)` will evaluate to `false`, and `default(string)` will evaluate to `null`.
