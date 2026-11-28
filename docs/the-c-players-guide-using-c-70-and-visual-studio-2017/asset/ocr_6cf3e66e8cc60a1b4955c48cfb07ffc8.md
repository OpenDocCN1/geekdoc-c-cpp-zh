# 188 \ \u25a0\ Chapter 28 \ Methods Revisited

There is not just a single **Tuple** class, but a whole family of them. The **Tuple** classes are simple generic containers for a specific number of items. There is a 2-item tuple (**Tuple<T1, T2>**) a 3-item tuple (**Tuple<T1, T2, T3>**) and so on, up to 7 items.

Since these are generic, you can substitute in whatever type you need. So rather than creating the **DivRemResults** class in the last section, we could have used a **Tuple<int, int>**: 

```
```csharp
public static Tuple<int, int> DivRem(int divisor, int dividend)
{
    return new Tuple<int, int>(divisor / dividend, divisor % dividend);
}
```
```

Which could be called like this: 

```
```csharp
Tuple<int, int> results = DivRem(26, 5);
Console.WriteLine(results.Item1 + "+ remainder " + results.Item2);
```
```

In theory, you could almost get away with using **Tuple** for pretty much all of your data in your program. In practice, that’s a bad idea. Aside from the usefulness of being able to add your own methods, properties, etc., the naming going on inside the **Tuple** classes is awful. The type name, **Tuple**, tells you nothing about what kind of data it stores, and the properties for each individual item in the tuple (**Item1, Item2**, etc.) is worse. Giving names to your data is extremely beneficial, and **Tuple** doesn’t allow that.

There are places where it will make more sense to make custom classes with good names, while other places might be better off just using **Tuple**. There is a place for both of these options.

# ValueTuples and Language-Level Support of Tuples

Our final option for returning multiple values is a new feature of **C# 7**. Some changes were made to the language that give new syntax for creating and working with tuples. Of greatest importance is that the language now (mostly) has a way to directly return multiple values, or at least the appearance of that. Behind the scenes, a tuple is being created and returned instead, like we saw in the last section.

This language-level support for tuples was not applied to the existing **Tuple** classes, but to new **ValueTuple** structs instead. The language designers felt that it would be better to do multiple return values with a value type (hence the **ValueTuple** structs) instead of with a reference type (like the older **Tuple** classes).

Overall, **ValueTuple** functions the same as **Tuple**, just as a struct (value type) instead of a class (reference type). There are multiple versions with a different number of arguments, all of which are generic.

There is a rather significant catch to the **ValueTuple** structs. Your project does not reference the thing that contains **ValueTuple** by default. It has to be added before anything in this section will work.

Adding references to other packages like this is discussed in Chapter 46. In fact, that chapter specifically uses this **ValueTuple** package as its example. You should feel free to jump ahead and read Chapter 46 (or anything in Part 5, for that matter) whenever you want, including right now, so that you can get your hands on **ValueTuple** to explore and use it in your projects in the future. Specifically, you will want to read the section called "NuGet Packages", which will walk you through adding the System.ValueTuple package.

The simplest way to use the **ValueTuple** structs is just like the **Tuple** classes that we saw in the last section: 

```
```csharp
public static ValueTuple<int, int> DivRem(int divisor, int dividend)
{
    return new ValueTuple<int, int>(divisor / dividend, divisor % dividend);
}
```
```

Which could be called like this: