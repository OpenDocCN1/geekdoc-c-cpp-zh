Periodically, code written in a constructor wants to reference the object being instantiated. F# does not define a pre-existing “special name” identifying the object upon which methods, properties, or constructors are operating, like the this or Me references from C# or Visual Basic. Instead, F# uses a self-identifier declaration made explicitly on the constructor or member. In the case of a constructor, the self-identifier is done using an as clause after the constructor’s declaration but before its body:

```
[<Class>]
type Person =
    val firstName : string
    val mutable lastName : string
    new () as this = Person("", "") then
        System.Console.WriteLine("**")
    System.Console.WriteLine(this)
    new (fn, ln) = { firstName = fn; lastName = ln }
```

Code snippet Class.fs

The compiler will emit a warning if the as clause is present and the introduced name is never used (as is the case with the clause on the primary constructor in the preceding example). The names used are scoped to the constructor or class body, as appropriate, and need not be the same:

```
[<Class>]
type Person =
    val firstName : string
    val mutable lastName : string
    new () as this = Person("", "") then
        System.Console.WriteLine("**")
    System.Console.WriteLine(this)
    new (fn, ln) = { firstName = fn; lastName = ln }
    new (fn) = Person(fn, "")
    new (fn, ln) = { firstName = fn; lastName = ln }
```

In general, most classes will be defined in terms of one principal constructor to which all others defer, such as the two-argument version in the preceding example. To reflect this, F# encourages the definition of a primary constructor, whose signature appears on the type-definition line, above all the other members in the class:

```
// NOTE. This will not compile as-is
[<Class>]
type Person(fn, ln) =
    val firstName : string
    val mutable lastName : string
    new () as this = Person("", "") then
        System.Console.WriteLine("**")
    new (fn, ln) = { firstName = fn; lastName = ln }
```

When we do this, however, a couple of things suddenly kick in.

First , the compiler complains about the definitions of two val-declared fields — it will state that they need to be both made mutable and marked with the DefaultValue custom attribute, which we can easily do:

```
[<Class>]
type Person(fn, ln) =
```