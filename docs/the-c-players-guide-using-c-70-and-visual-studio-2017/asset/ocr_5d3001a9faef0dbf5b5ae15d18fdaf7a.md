consists of two integers (systolic and diastolic pressures) a struct might be a good choice. On the other hand, if you think you’re going to have a lot of methods (or events or delegates, which we’ll talk about in Chapters 32 and 33) then you probably just want a class.

Also, structs don’t support inheritance which is something we’ll talk about in Chapter 22, so if that is something you may need, then go with classes.

In practice, classes are far more common, and probably rightly so, but it is important to remember that if you choose one way or the other, and then decide to change it later, it will have a huge ripple effect throughout any code that uses it. Methods will depend on reference or value semantics, and to change from one to the other means a lot of other potential changes. It’s a decision you want to make consciously, rather than just always defaulting to one or the other.

# # Prefer Immutable Value Types

In programming, we often talk about types that are _immutable_, which means that once you’ve set them up, you can no longer modify them. (As opposed to mutable types, which you can modify parts of its data on the fly.) Instead, you would create a new copy that is similar, but with the changes you want to make. All of the built-in types (including the `string` type, which is a reference type) are immutable.

There are definite benefits to making both value and reference types immutable, but especially so with structs. This is because we think of value types like structs as a cohesive specific value. Because it has value semantics (copies of the whole thing are made, rather than just making a second reference to the same actual bytes in memory) we end up duplicating value types all over the place.

If we aren’t careful, with a mutable, changeable value type, we might think we’re modifying the original, but instead modifying the original.

For example, what will the following code output?

```
struct S
{
    public int Value { get; set; }
}

class Program
{
    static void Main(string[] args)
    {
        S[] values = new S[10];     // New array of structs with default values is created here.
        S item = values[0];         // Danger! Copy is made here.
        item.Value++;               // Copy is modified here.
        Console.WriteLine(values[0].Value); // Original, unmodified value is printed here.
    }
}
```

It actually prints out 0. This might come as a surprise. This is because the line that says `S item = values[0];` produces a copy for the assignment. So when you do `item.Value++`, you are modifying the copy, not the original. (This would not be true if `S` were a class instead of a struct.)

If we make `S` immutably so you can’t modify its `Value` property at all, then the only way to produce a new version with the correctly incremented value would be to create a new `S` object, populated with the correct value at construction time. (You would want to define a constructor that allows you to specify value at creation time if you do this.)

At this point, that `item.Value++` line would have to become `item = new S(item.Value + 1);`, and the error becomes much more obvious to spot.