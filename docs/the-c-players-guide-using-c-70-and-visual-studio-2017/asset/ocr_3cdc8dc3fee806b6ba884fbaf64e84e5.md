We can also create an explicit cast in the same way. The following code defines an explicit cast from our `MagicNumber` type to `int`. (Any time we lose information in a conversion, we should always use an explicit cast.)

```
```c#
static public explicit operator int(MagicNumber magicNumber)
{
    return magicNumber .Number;
}
```
```

Now, elsewhere in our code, we can use this conversion, though this time, we'll need to use a typecast:

```
```c#
MagicNumber magicNumber = new MagicNumber() { Number = 3, IsMagic = true };
int iNumber = (int)magicNumber;
```
```

One gotcha with user-defined conversions is that they will always produce a new, separate instance. You can see the `new` keyword when doing up in our earlier implicit cast. The trick is that it's not always obvious that we've produced a new object, especially when the cast is implicit. For example:

```
```c#
TypeA a = new TypeA();
TypeB b = a; // Converted with an implicit user-defined conversion
b.DoSomething(); // Affects b, but not a, because b is a different object because of the implicit cast.
```
```

Because of weird errors like this, it may be easier to just use `ToWhatever()` methods (a la `ToString()`), which everything has). When you do this, it is much easier to see that you're working with a separate object:

```
```c#
TypeA a = new TypeA();
TypeB b = a.ToTypeB();
b.DoSomething();
```
```

User-defined conversions have their place, but it is always also worth considering if defining `ToWhatever()` methods or adding new constructors to do the conversion might be better in any particular case.

# # The Notorious ‘goto’ Keyword

C# has a `goto` keyword that allows the flow of execution to jump or "go to" an arbitrary other location in a method to continue execution. Before I go further, I should caution you that the second you mention using `goto`, you will literally have programmers crash through your wall yelling, "Don't use `goto`!"

Give it a try. When you near some other programmers, look at your code studiously for a few seconds, scratch your chin, and say, "Maybe I'll use a `goto` here."

As well, soon see, there are good reasons that programmers react so quickly and so harshly to `goto`. But if C# had hand grenades in it, I'd still want to teach you about C# hand grenades, so that if you stumble into a live one, you understand it well enough to react to it. For the same reason, I'm going to cover `goto` here.

# ## How ‘goto’ Works

Conceptually, `goto` is pretty straightforward. It is a statement that causes the flow of execution to jump to another location, with some limitations.

A `goto` requires two parts:

+   1.  A *label*, or a *labeled statement*. These are the targets for a `goto` statement.
+   2.  A `goto` statement that identifies which label to jump to.